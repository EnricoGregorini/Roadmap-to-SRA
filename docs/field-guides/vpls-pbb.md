# VPLS & PBB — MD-CLI Field Guide

!!! info "SR OS MD-CLI Deep-Dive Reference"
    Complete hands-on reference covering LDP-VPLS, BGP-VPLS (RFC 4761), BGP-AD with auto-SDPs, FDB management & MAC Move, Routed VPLS, MAC Protection, m-VPLS (RSTP), MC-LAG, Active/Standby PWs with T-LDP MAC Flush, H-VPLS, and Provider Backbone Bridging (PBB).

---

## Decision Matrix: Requirement → MD-CLI Command

| Network / Lab Requirement | Key MD-CLI Command | Critical Gotcha |
|---|---|---|
| Full-mesh LDP-VPLS over RSVP-TE | `sdp <id> { delivery-type mpls; lsp "<name>" }` + `router ldp admin-state enable` + `mesh-sdp` | Link-layer LDP interfaces are NOT required when using RSVP-TE SDPs |
| BGP-VPLS (RFC 4761) over manual RSVP SDPs | `family l2-vpn true` + `sdp signaling bgp` + `pw-template { provisioned-sdp use; split-horizon-group name "mesh" }` + `bgp-vpls` | Cannot reuse T-LDP SDPs (`signaling bgp` required). Remote PE with 0 active SAPs signals `PWPeerFaultStatusBits` |
| BGP-AD + T-LDP auto-provisioned LDP SDPs | `pw-template { split-horizon-group name "mesh" }` (no `provisioned-sdp use`) + `bgp-ad vpls-id` + link-layer LDP | Must enable link-layer LDP on core interfaces; always configure `split-horizon-group` |
| Cap FDB size, watermarks, aging, block flooding | `fdb { table { size; high-wmark; low-wmark }; mac-learning { local-age 60; remote-age 60; aging; learning }; discard-unknown true }` | Min aging = **60s**. Watermarks are **%** of `size`. `discard-unknown` drops traffic when FDB is full/empty |
| Break dual-SAP L2 loops without STP | `fdb mac-move { admin-state enable; move-frequency 1; sap <pref> level primary }` | Default SAP level = `tertiary`; default `retry-timeout 10`, `number-retries 3` |
| Terminate L3 IES interface onto VPLS | `vpls "<name>" { service-id <id>; routed-vpls {} }` + `ies <id> interface "<if>" vpls "<name>"` | Delete any existing direct `sap` on the IES interface first |
| Block customer SAP from remote PE VPLS mgmt | `mac-protect mac <allowed>` + `sap fdb { auto-learn-mac-protect true; discard-unprotected-dest-mac true }` | Only drops **known** unprotected MACs (after FDB flush, packet #1 floods and populates FDB; packets #2+ drop) |
| Dual-homed MDU redundancy across VLANs | `m-vpls true` + `stp { admin-state enable; priority 0 }` + `sap { managed-vlan-list range "10..19" {}; stp path-cost 5 }` | Lowering `stp path-cost` below default (`10`) shifts m-VPLS and all managed u-VPLSs |
| LACP-only dual-homed MDU resiliency | `redundancy multi-chassis peer <ip> mc-lag lag lag-1 { lacp-key; system-id; system-priority }` | `lacp-key`, `system-id`, `system-priority` MUST match identically on both PEs |
| IP/MPLS MDU Active/Standby PWs + fast FDB flush | MDU: `endpoint "ep"` + `spoke-sdp ... precedence primary`; Agg PEs: `mac-flush tldp { propagate true; send-on-failure true }` | Without `mac-flush tldp propagate true` on agg PEs, remote core PEs retain stale FDB entries |
| Eliminate core/agg MAC explosion | PBB: `b-vpls` (`service-mtu 1532`, `source-bmac`) + `i-vpls` (`backbone-vpls <id> isid <id>`) | Core/agg PEs run B-VPLS only (learn PE B-MACs, 0 C-MACs). B-VPLS MTU must be **+18B** (`1532`) |

---

## 1. LDP-VPLS, BGP-VPLS & BGP-AD

```shell
# MP-BGP l2-vpn + PW-Templates
configure router "Base" {
    autonomous-system 65100
    bgp {
        group "mpbgp" { peer-as 65100; family { l2-vpn true }; cluster cluster-id 10.10.10.4 }
        neighbor "10.10.10.1" group "mpbgp"
    }
}
configure service {
    sdp 102 { admin-state enable; delivery-type mpls; signaling bgp; far-end ip-address 10.10.10.2; lsp "toPE2" }
    pw-template 1 { provisioned-sdp use; split-horizon-group name "mesh" }
    pw-template 2 { split-horizon-group name "mesh" }

    # BGP-VPLS (manual RSVP-TE SDP with signaling bgp)
    vpls "11" {
        admin-state enable; customer "100"
        bgp 1 {
            admin-state enable; route-distinguisher 65100:11
            route-target { export "target:65100:11"; import "target:65100:11" }
            pw-template-binding 1
        }
        bgp-vpls { admin-state enable; maximum-ve-id 10; ve name "PE-1" id 1 }
        sap 1/1/2:11 { }
    }

    # BGP-AD + T-LDP Auto-SDP (requires link-layer LDP on core interfaces)
    vpls "21" {
        admin-state enable; customer "100"
        bgp 1 {
            admin-state enable; route-distinguisher 65100:21
            route-target { export "target:65100:21"; import "target:65100:21" }
            pw-template-binding 2
        }
        bgp-ad { admin-state enable; vpls-id "65100:21" }
        sap 1/1/2:21 { }
    }
}
```

## 2. FDB Management, MAC Move, R-VPLS & MAC Protection

```shell
configure service vpls "10" {
    interface "VPLS-MGMT-PE1" {
        mac 00:00:00:00:01:01
        ipv4 primary { address 192.0.2.1 prefix-length 27 }
    }
    mac-protect { mac 00:00:00:00:01:06 }
    fdb {
        table { size 100; high-wmark 80; low-wmark 60 }
        mac-learning { local-age 60; remote-age 60 }
        discard-unknown true
        mac-move { admin-state enable; move-frequency 1; sap 1/1/2:10 level primary }
    }
    sap 1/1/2:10 {
        fdb { auto-learn-mac-protect true; discard-unprotected-dest-mac true }
    }
}
```

## 3. Resiliency & Scaling (m-VPLS, MC-LAG, Active/Standby PWs, H-VPLS & PBB)

```shell
# Management VPLS (Root PE1)
configure service vpls "1" {
    admin-state enable; customer "100"; m-vpls true
    stp { admin-state enable; priority 0 }
    mesh-sdp 12:1 { }
    sap 1/1/2:1 { managed-vlan-list { range "10..19" { } }; stp { path-cost 5 } }
}

# MC-LAG (PE1 <-> PE2 — identical lacp-key / system-id / system-priority on both)
configure redundancy multi-chassis peer 10.10.10.2 {
    admin-state enable
    mc-lag { admin-state enable; lag lag-1 { lacp-key 1; system-id 00:00:00:00:00:01; system-priority 1 } }
}

# Active/Standby PW (MDU) + T-LDP MAC Flush (Agg PE1 & PE2)
configure service vpls "rvpls-10" {
    endpoint "ep" { revert-time infinite }
    spoke-sdp 1:10 { endpoint name "ep" }
    spoke-sdp 2:10 { endpoint name "ep" precedence primary }
}
configure service vpls "10" mac-flush tldp { propagate true; send-on-failure true }

# PBB (Edge PE: B-VPLS MTU 1532 + I-VPLS; Core/Agg PE: B-VPLS only)
configure service {
    vpls "2"   { admin-state enable; customer "100"; service-mtu 1532; pbb-type b-vpls; pbb { source-bmac address 00:00:00:00:be:b1 }; stp { admin-state disable }; spoke-sdp 13:2 { } }
    vpls "701" { admin-state enable; customer "100"; pbb-type i-vpls; pbb { backbone-vpls 2 isid 701 }; sap 1/1/2:10 { } }
}
```

## Key Verification & OAM Tools

```shell
show service id <id> base
show service id <id> fdb detail
show service id <id> bgp-vpls
show service id <id> bgp-ad
show service id <id> stp detail
show service id <id> endpoint
show redundancy multi-chassis mc-lag
oam mac-populate <id> mac <mac> flood
oam mac-purge <id> mac <mac> flood
clear service id <id> fdb all
```

# 06 · VPLS (4 Cards)

---

## 1. LDP-VPLS, BGP-VPLS (RFC 4761) & BGP-AD with PW-Templates

**When to Apply**

- Deploying full-mesh L2 multipoint VPLS via T-LDP (`mesh-sdp`), MP-BGP VPLS (RFC 4761 over manual `signaling bgp` SDPs), or BGP Auto-Discovery (`bgp-ad` + T-LDP over auto-provisioned LDP SDPs).

**MD-CLI Config**

```shell
# 1. MP-BGP l2-vpn + PW-Templates (Template 1 = manual RSVP SDPs; Template 2 = auto LDP SDPs)
configure router "Base" bgp {
    group "mpbgp-l2vpn" {
        peer-as 65100
        family { l2-vpn true }
        cluster cluster-id 10.10.10.4      # On Route Reflector only
    }
    neighbor "10.10.10.4" group "mpbgp-l2vpn"
}
configure service {
    pw-template 1 { provisioned-sdp use; split-horizon-group name "mesh" }
    pw-template 2 { split-horizon-group name "mesh" }

    # 2. Classic LDP-VPLS (Full-Mesh over T-LDP SDPs)
    vpls "10" {
        admin-state enable; customer "100"
        mesh-sdp 12:10 { }; mesh-sdp 13:10 { }
        sap 1/1/2:10 { }
    }

    # 3. BGP-VPLS (RFC 4761 — requires SDP with signaling bgp + pw-template 1)
    vpls "11" {
        admin-state enable; customer "100"
        bgp 1 {
            admin-state enable
            route-distinguisher 65100:11
            route-target { export "target:65100:11"; import "target:65100:11" }
            pw-template-binding 1
        }
        bgp-vpls { admin-state enable; maximum-ve-id 10; ve name "PE-1" id 1 }
        sap 1/1/2:11 { }
    }

    # 4. BGP-AD + T-LDP Auto-SDP (requires link-layer LDP on core interfaces + pw-template 2)
    vpls "21" {
        admin-state enable; customer "100"
        bgp 1 {
            admin-state enable
            route-distinguisher 65100:21
            route-target { export "target:65100:21"; import "target:65100:21" }
            pw-template-binding 2
        }
        bgp-ad { admin-state enable; vpls-id "65100:21" }
        sap 1/1/2:21 { }
    }
}
```

**Verify**

```shell
show service id 11 bgp-vpls
show service id 21 bgp-ad
show service id 11 base
show service id 11 sdp 102:11 detail
```

!!! warning "Lab Gotcha"
    Always include `split-horizon-group name "mesh"` inside `pw-template` (auto-bound PWs behave like spokes without it). If a BGP-VPLS SDP shows Down with `PWPeerFaultStatusBits`, the remote PE has no operationally Up SAPs in that VPLS.

---

## 2. FDB Timers, Limits, Watermarks, Discard-Unknown & MAC Move

**When to Apply**

- Controlling VPLS FDB aging timers (60s minimum), capping MAC table size with percentage watermark alarms, suppressing unknown unicast flooding (`discard-unknown`), and breaking dual-SAP L2 loops without STP (`mac-move`).

**MD-CLI Config**

```shell
configure service vpls "10" fdb {
    table {
        size 100
        high-wmark 80                      # Percentage of size (alarm raises at 80%)
        low-wmark 60                       # Percentage of size (alarm clears at 60%)
    }
    mac-learning {
        local-age 60                       # Minimum configurable aging = 60 seconds
        remote-age 60
        aging true                         # Set false to disable aging
        learning true                      # Set false to freeze FDB learning
    }
    discard-unknown true                   # Drops unknown unicast instead of flooding
    mac-move {
        admin-state enable
        move-frequency 1                   # 5 re-learns in 5s blocks tertiary SAP
        sap 1/1/2:10 level primary         # Preferred SAP (others default to tertiary)
    }
}
```

**Verify**

```shell
show service id 10 fdb detail
show service id 10 sap 1/1/2:11 detail     # Check MacMove blocking flag
show log log-id 99                         # Check FDB watermark alarms
oam mac-populate 10 mac 00:00:00:00:aa:01 flood
oam mac-purge 10 mac 00:00:00:00:aa:01 flood
clear service id 10 fdb all
```

!!! warning "Lab Gotcha"
    `high-wmark` and `low-wmark` are **percentages** of `size`, not raw counts. With `discard-unknown true`, a full/cleared FDB or `learning false` causes unicast frames to unlearned destinations to be silently dropped.

---

## 3. Routed VPLS (R-VPLS), Mgmt Interface & MAC Protection

**When to Apply**

- Binding an L3 IES/VPRN interface to a VPLS broadcast domain (**Routed VPLS**), or deploying an in-band PE VPLS management interface while blocking customer SAPs from reaching remote PE management MACs (**MAC Protection**).

**MD-CLI Config**

```shell
# 1. Routed VPLS (remove any direct SAP from IES interface first)
configure service ies 100 interface "IES-GW" delete sap 1/1/2:10
configure service {
    vpls "rvpls-10" {
        admin-state enable
        service-id 10
        customer "100"
        routed-vpls { }                    # Enables L3 interface binding
        sap 1/1/2:10 { }
    }
    ies 100 interface "IES-GW" vpls "rvpls-10"
}

# 2. VPLS Management Interface + MAC Protection on PE1
configure service vpls "10" {
    interface "VPLS-MGMT-PE1" {
        mac 00:00:00:00:01:01
        ipv4 primary { address 192.0.2.1 prefix-length 27 }
    }
    mac-protect { mac 00:00:00:00:01:06 }  # Explicitly allow remote CE MAC
    sap 1/1/2:10 {
        fdb {
            auto-learn-mac-protect true
            discard-unprotected-dest-mac true
        }
    }
}
```

**Verify**

```shell
show router interface "IES-GW" detail | match Routed post-lines 8
show service id 10 fdb detail              # Verify Protected vs Learned MACs
clear service id 10 fdb all
```

!!! warning "Lab Gotcha"
    `discard-unprotected-dest-mac` only drops frames whose destination MAC is **known** in the FDB as unprotected. After clearing the FDB, packet #1 floods as unknown unicast and succeeds (populating the unprotected MAC); packets #2+ are dropped.

---

## 4. VPLS Resiliency & Scaling (m-VPLS, MC-LAG, Active/Standby PW, H-VPLS & PBB)

**When to Apply**

- Choosing the right VPLS resiliency & scaling architecture: **m-VPLS** (RSTP over managed VLANs), **MC-LAG** (LACP-only MDU), **Active/Standby PWs** (IP/MPLS MDU + T-LDP MAC flush), **H-VPLS** (spoke-SDP to agg PE), and **PBB** (eliminating core MAC explosion).

**MD-CLI Config**

```shell
# 1. Management VPLS (m-VPLS) with RSTP Root & Path-Cost Steering
configure service vpls "1" {
    admin-state enable; customer "100"; m-vpls true
    stp { admin-state enable; priority 0 }               # priority 0 on Root PE1
    mesh-sdp 12:1 { }
    sap 1/1/2:1 {
        managed-vlan-list { range "10..19" { } }
        stp { path-cost 5 }                              # Lower than default 10 to prefer
    }
}

# 2. Multi-Chassis LAG (Identical lacp-key / system-id / system-priority on PE1 & PE2)
configure redundancy multi-chassis peer 10.10.10.2 {
    admin-state enable
    mc-lag {
        admin-state enable
        lag lag-1 { lacp-key 1; system-id 00:00:00:00:00:01; system-priority 1 }
    }
}

# 3. Active/Standby PWs (MDU Endpoint) + T-LDP MAC Flush (Aggregation PE1 & PE2)
# On MDU:
configure service vpls "rvpls-10" {
    endpoint "ep" { revert-time infinite }               # Non-revertive with primary
    spoke-sdp 1:10 { endpoint name "ep" }
    spoke-sdp 2:10 { endpoint name "ep" precedence primary }
}
# On Aggregation PE1 & PE2:
configure service vpls "10" mac-flush tldp { propagate true; send-on-failure true }

# 4. PBB (Edge MDU: B-VPLS MTU 1532 + I-VPLS; Core/Agg PE runs B-VPLS ONLY)
configure service {
    vpls "2" {
        admin-state enable; customer "100"
        service-mtu 1532                                 # MANDATORY: 1514 + 18B PBB header
        pbb-type b-vpls
        pbb { source-bmac address 00:00:00:00:be:b1 }
        stp { admin-state disable }
        spoke-sdp 13:2 { }
    }
    vpls "701" {
        admin-state enable; customer "100"
        pbb-type i-vpls
        pbb { backbone-vpls 2 isid 701 }
        sap 1/1/2:10 { }
    }
}
```

**Verify**

```shell
show service id 1 stp detail
show redundancy multi-chassis mc-lag
show service id 10 endpoint
show service id 2 fdb detail               # On PBB agg PE: ONLY PE B-MACs (0 C-MACs)
```

!!! warning "Lab Gotcha"
    Three exam favorites: (1) MC-LAG needs identical `lacp-key`/`system-id`/`system-priority` on both PEs; (2) Active/Standby PWs require `mac-flush tldp propagate true` on agg PEs or remote PEs keep stale FDBs; (3) PBB B-VPLS `service-mtu` MUST be >= **1532**.

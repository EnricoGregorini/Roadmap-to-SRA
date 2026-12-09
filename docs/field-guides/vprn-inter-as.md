# VPRN & Inter-AS — MD-CLI Field Guide

!!! info "SR OS MD-CLI Deep-Dive Reference"
    Complete hands-on reference covering MP-iBGP (`vpn-ipv4`), `auto-bind-tunnel` vs explicit SDPs, PE–CE eBGP, `summary-only` aggregation, Extended-Community ORF, `as-override`, PE Hub-and-Spoke, Extranet (`vrf-import`/`vrf-export`), and Inter-AS Model B & Model C.

---

## Decision Matrix: Requirement → MD-CLI Command

| Network / Lab Requirement | Key MD-CLI Command | Critical Gotcha |
|---|---|---|
| Core PE-to-PE VPN-IPv4 peering | `router "Base" bgp group "mp-bgp" { peer-as 65100; family { vpn-ipv4 true } }` | Peer on system IP addresses for core link-failure resilience |
| Auto-resolve VPRN transport LSPs | `vprn "<id>" bgp-ipvpn mpls auto-bind-tunnel { resolution filter; resolution-filter { rsvp true } }` (or `ldp`) | Enable `admin-state enable` at **both** `vprn` and `bgp-ipvpn mpls`. Explicit VPRN SDPs use `signaling off` |
| Exchange routes between PE & CE via eBGP | PE port = `mode access` (`dot1q` SAP); CE port = `mode network` (`dot1q` intf); PE export matches `protocol name [bgp-vpn]` | Remote VPN routes enter VRF as `bgp-vpn` — explicit PE→CE export policy is mandatory |
| Summarize VPRN routes toward CE | `vprn "<id>" aggregate <prefix> { summary-only true }` + permit `protocol name [aggregate]` in PE→CE export | `summary-only` suppresses specifics immediately, **but won't advertise the summary** until export policy allows `aggregate` |
| Stop sending unneeded VPN routes to PEs | `router "Base" bgp group "mp-bgp" outbound-route-filtering extended-community { accept-orf true; send-orf true }` | Automatically derives RT filter from local VRF import RTs |
| Customer sites share the same ASN | On PE VPRN BGP group toward CE: `as-override true` | Rewrites `65100 65534` → `65100 65100` so CE accepts the route (zero change on CE) |
| PE Hub-and-Spoke VPRN (+ spoke-to-spoke via Hub) | Asymmetric `vrf-target { import-community ...; export-community ... }` + Hub PE `static-routes` summary (`admin-state enable` on `next-hop`) | Single RT per direction = **no community lists needed** |
| Extranet between selected sites of 2 VPRNs | 3 RTs total (Cust A, Cust B, Shared); `vrf-export` adds combined list; `vrf-import` uses **2 separate entries** | Separate `vrf-import` entries = logical **OR** (a combined community in one `from` = logical AND) |
| Inter-AS Model B (ASBR–ASBR `vpn-ipv4`) | ASBR: `inter-as-vpn true`, `vpn-apply-import true`, `vpn-apply-export true`, `mp-ebgp` `family vpn-ipv4` | Verify ASBR label swaps via `show router bgp inter-as-label` |
| Inter-AS Model C (`label-ipv4` + multihop `vpn-ipv4`) | ASBR↔ASBR `label-ipv4` (`advertise-inactive true`); ASBR→PE (`next-hop-self true`); PE↔PE multihop `vpn-ipv4` (`ebgp-default-reject-policy` false) | `advertise-inactive true` is mandatory on ASBR (IGP beats `bgp-label` in RTM). VPRN `auto-bind-tunnel` must allow `bgp` |

---

## 1. Core VPRN, PE–CE eBGP, Aggregation, ORF & `as-override`

```shell
# Core MP-iBGP + Extended-Community ORF
configure router "Base" {
    autonomous-system 65100
    bgp {
        group "mp-bgp" {
            peer-as 65100
            family { vpn-ipv4 true }
            outbound-route-filtering extended-community { accept-orf true; send-orf true }
        }
        neighbor "10.10.10.2" { group "mp-bgp" }
    }
}

# VPRN Service with auto-bind-tunnel, Aggregate & PE-CE eBGP (with as-override)
configure service vprn "100" {
    admin-state enable; service-id 100; customer "100"
    autonomous-system 65100; router-id 10.10.10.1
    bgp-ipvpn mpls {
        admin-state enable
        route-distinguisher "65100:100"
        vrf-target { community "target:65100:100" }
        auto-bind-tunnel { resolution filter; resolution-filter { rsvp true } }
    }
    aggregate 10.100.0.0/16 { summary-only true }
    interface "toCE1" {
        ipv4 primary { address 10.5.9.5 prefix-length 24 }
        sap 1/1/2:100 { }
    }
    bgp {
        group "toCE1" {
            peer-as 65534
            as-override true
            family { ipv4 true }
            import { policy ["ACCEPT-ALL"] }
            export { policy ["MPBGP-AND-AGG-TO-CE"] }
        }
        neighbor "10.5.9.9" { group "toCE1" }
    }
}
```

## 2. Hub-and-Spoke & Extranet VPRNs

```shell
# PE Hub-and-Spoke (Hub PE shown; Spoke PEs swap import/export RTs)
configure service vprn "200" {
    bgp-ipvpn mpls vrf-target {
        import-community "target:65100:202"
        export-community "target:65100:201"
    }
    static-routes {
        route 10.200.0.0/16 route-type unicast {
            next-hop "10.6.10.10" { admin-state enable }
        }
    }
}

# Extranet PE (3 RTs total: Blue=100, Yellow=200, Shared=500)
configure policy-options {
    community "BLUE"     { member "target:65100:100" }
    community "SHARED"   { member "target:65100:500" }
    community "EXP-BLUE" { member "target:65100:100"; member "target:65100:500" }
    policy-statement "VRF-EXP-BLUE" {
        entry 10 { action { action-type accept; community add ["EXP-BLUE"] } }
    }
    policy-statement "VRF-IMP-BLUE" {
        entry 10 { from community name "BLUE";   action action-type accept }
        entry 20 { from community name "SHARED"; action action-type accept }
    }
}
configure service vprn "100" bgp-ipvpn mpls {
    vrf-import { policy ["VRF-IMP-BLUE"] }
    vrf-export { policy ["VRF-EXP-BLUE"] }
}
```

## 3. Inter-AS Model B & Model C

```shell
# --- Model B: ASBR1 ---
configure router "Base" bgp {
    inter-as-vpn true; vpn-apply-import true; vpn-apply-export true
    group "toPE"   { peer-as 65100; family { vpn-ipv4 true } }
    group "toASBR" { peer-as 65200; family { vpn-ipv4 true }; import policy ["ACCEPT-ALL"]; export policy ["ACCEPT-ALL"] }
    neighbor "10.10.10.5" group "toPE"
    neighbor "172.16.1.2" group "toASBR"
}

# --- Model C: ASBR1 (label-ipv4) + PE1 (sys-to-label + multihop vpn-ipv4) ---
configure router "Base" bgp {
    group "asbr" { peer-as 65200; advertise-inactive true; family { label-ipv4 true }; import policy ["LABEL-ALL"]; export policy ["LABEL-ALL"] }
    group "toPE" { peer-as 65100; next-hop-self true; family { label-ipv4 true } }
    neighbor "172.16.1.2" group "asbr"
    neighbor "10.10.10.5" group "toPE"
}
# On PE1:
configure router "Base" bgp {
    group "toASBR"   { peer-as 65100; family { label-ipv4 true }; export policy ["SYS-TO-LABEL"] }
    group "remotePE" { multihop 10; peer-as 65200; family { vpn-ipv4 true }; ebgp-default-reject-policy { import false; export false } }
    neighbor "10.10.10.1" group "toASBR"
    neighbor "10.20.20.7" group "remotePE"
}
```

## Key Verification Commands

```shell
show router bgp summary
show router bgp routes vpn-ipv4
show router bgp routes <prefix> vpn-ipv4 hunt
show router bgp routes label-ipv4
show router bgp inter-as-label
show router tunnel-table
show router <vprn-id> route-table
```

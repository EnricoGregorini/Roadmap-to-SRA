# 07 · VPRN (4 Cards)

---

## 1. Core VPRN Service, auto-bind-tunnel, PE-CE eBGP & Aggregation

**When to Apply**

- Core MPLS L3 VPN setup: MP-iBGP (`vpn-ipv4`), VPRN service with `auto-bind-tunnel` (RSVP or LDP), PE–CE eBGP peering with `bgp-vpn` export policy, and `summary-only` VPRN aggregation.

**MD-CLI Config**

```shell
# 1. Core MP-iBGP (vpn-ipv4) on PE System IPs
configure router "Base" {
    autonomous-system 65100
    bgp {
        group "mp-bgp" { peer-as 65100; family { vpn-ipv4 true } }
        neighbor "10.10.10.2" { group "mp-bgp" }
    }
}

# 2. PE->CE Export Policy (exports remote bgp-vpn AND local aggregate routes to CE)
configure policy-options {
    policy-statement "ACCEPT-ALL" { default-action action-type accept }
    policy-statement "MPBGP-TO-CE" {
        entry 10 { from protocol name [bgp-vpn]; action action-type accept }
        entry 20 { from protocol name [aggregate]; action action-type accept }
    }
}

# 3. VPRN Service with auto-bind-tunnel, SAP, PE-CE eBGP & Aggregate
configure service vprn "100" {
    admin-state enable
    service-id 100; customer "100"
    autonomous-system 65100
    router-id 10.10.10.1
    bgp-ipvpn mpls {
        admin-state enable                 # Dual admin-state enable required
        route-distinguisher "65100:100"
        vrf-target { community "target:65100:100" }
        auto-bind-tunnel {
            resolution filter
            resolution-filter { rsvp true } # Or: { ldp true }
        }
    }
    aggregate 10.100.0.0/16 { summary-only true }
    interface "toCE1" {
        ipv4 primary { address 10.5.9.5 prefix-length 24 }
        sap 1/1/2:100 { }
    }
    bgp {
        group "toCE1" {
            peer-as 65501
            family { ipv4 true }
            import { policy ["ACCEPT-ALL"] }
            export { policy ["MPBGP-TO-CE"] }
        }
        neighbor "10.5.9.9" { group "toCE1" }
    }
}
```

**Verify**

```shell
show router bgp summary
show router bgp routes vpn-ipv4
show service id 100 base
show router 100 route-table
show router 100 bgp summary
```

!!! warning "Lab Gotcha"
    Always set `admin-state enable` at **both** `vprn` and `bgp-ipvpn mpls`. Adding `aggregate ... summary-only true` suppresses component routes immediately, **but the summary will NOT advertise to CE** until `protocol name [aggregate]` is added to the PE→CE export policy.

---

## 2. Extended-Community ORF & Same-ASN Loop Prevention (as-override)

**When to Apply**

- **Extended-Community ORF:** Stop core PEs from sending VPN-IPv4 routes to MP-iBGP neighbors that have no local VRF importing those Route Targets.
- **`as-override`:** Resolve BGP AS-Path loops when two customer sites of the same VPRN share the **same ASN** (e.g., both CE1 and CE2 use AS `65534`).

**MD-CLI Config**

```shell
# 1. Extended-Community Outbound Route Filtering (on Core MP-iBGP Group)
configure router "Base" bgp group "mp-bgp" {
    outbound-route-filtering {
        extended-community {
            accept-orf true
            send-orf true
        }
    }
}

# Remove ORF when no longer needed:
# configure router "Base" bgp group "mp-bgp" delete outbound-route-filtering

# 2. AS-Override on PE VPRN BGP Peer toward CE (zero config change needed on CE)
configure service vprn "100" bgp group "toCE1" {
    peer-as 65534
    as-override true
}
```

**Verify**

```shell
# ORF checks
show router bgp neighbor 10.10.10.2                    # Verify ORF capability negotiated
show router bgp neighbor 10.10.10.2 orf                # Inspect pushed RT filter list
show router bgp neighbor 10.10.10.2 advertised-routes vpn-ipv4

# AS-Override check (on CE)
show router bgp routes <remote-prefix> hunt            # AS_PATH: 65100 65100 (Valid/Used)
show router route-table
```

!!! warning "Lab Gotcha"
    Without `as-override true` on the PE, CE1 receives remote site routes with `AS_PATH: 65100 65534`, flags them **Invalid (AS-Path Loop)**, and refuses to install them in its route table. With `as-override`, PE rewrites it to `65100 65100`.

---

## 3. Hub-and-Spoke VPRN & Extranet (vrf-target vs vrf-import/export)

**When to Apply**

- **PE Hub-and-Spoke:** Isolate spokes so they only talk to the Hub (single RT per direction → use `vrf-target` directly), plus optional Hub PE static summary route for spoke-to-spoke via Hub CE without a default route.
- **Extranet VPRN:** Interconnect selected sites of two customer VPRNs without leaking to other sites (3 RTs total → requires `vrf-import` & `vrf-export` policies).

**MD-CLI Config**

```shell
# --- 1. PE Hub-and-Spoke (Single RT per direction = NO community lists needed) ---
# Hub PE (imports Spoke RT, exports Hub RT + active static summary pointing to Hub CE)
configure service vprn "200" {
    bgp-ipvpn mpls {
        vrf-target {
            import-community "target:65100:202"
            export-community "target:65100:201"
        }
    }
    static-routes {
        route 10.200.0.0/16 route-type unicast {
            next-hop "10.6.10.10" { admin-state enable }
        }
    }
}
# Spoke PEs (swap import/export RTs)
configure service vprn "200" bgp-ipvpn mpls vrf-target {
    import-community "target:65100:201"
    export-community "target:65100:202"
}

# --- 2. Extranet VPRN (3 RTs: CustA=100, CustB=200, Shared=500) ---
configure policy-options {
    community "BLUE"     { member "target:65100:100" }
    community "SHARED"   { member "target:65100:500" }
    community "EXP-BLUE" { member "target:65100:100"; member "target:65100:500" }

    policy-statement "VRF-EXP-BLUE" {
        entry 10 { action { action-type accept; community add ["EXP-BLUE"] } }
    }
    # CRITICAL: TWO SEPARATE ENTRIES = Logical OR (intranet OR extranet)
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

**Verify**

```shell
show router bgp routes 10.100.1.0/24 vpn-ipv4 hunt     # Verify BOTH RTs attached on export
show router 100 route-table                            # Verify intranet + extranet routes
show router 200 route-table                            # Verify spoke sees summary, not peers
```

!!! warning "Lab Gotcha"
    In Extranet `vrf-import`, NEVER put a multi-member community list in one `from` clause (that's logical **AND** and drops intranet routes). Always use **two separate entries** for logical **OR**. Remember `vrf-import`/`vrf-export` override `vrf-target`.

---

## 4. Inter-AS VPRN Model B & Model C (label-ipv4 + Multihop vpn-ipv4)

**When to Apply**

- **Inter-AS Model B:** ASBR–ASBR direct MP-eBGP (`vpn-ipv4`); ASBRs hold VPN routes and perform label swaps (no local VRFs on ASBRs, no PE–PE peering across ASes).
- **Inter-AS Model C:** Maximum scale — ASBRs hold **zero** VPN routes; ASBRs exchange PE `/32` `label-ipv4` BGP tunnels while PEs run direct multihop MP-eBGP (`vpn-ipv4`).

**MD-CLI Config**

```shell
# --- MODEL B: ASBR1 (AS 65100 <-> AS 65200) ---
configure router "Base" bgp {
    inter-as-vpn true                                   # MANDATORY: keeps VPN routes & swaps labels
    vpn-apply-import true                               # MANDATORY: applies group policies to vpn-ipv4
    vpn-apply-export true
    group "toPE"   { peer-as 65100; family { vpn-ipv4 true } }
    group "toASBR" {
        peer-as 65200; family { vpn-ipv4 true }
        import policy ["ACCEPT-ALL"]; export policy ["ACCEPT-ALL"]
    }
    neighbor "10.10.10.5" group "toPE"
    neighbor "172.16.1.2" group "toASBR"
}

# --- MODEL C: ASBR1 (label-ipv4 tunnels) + PE1 (sys-to-label + multihop vpn-ipv4) ---
# Policy on ASBR1:
configure policy-options policy-statement "LABEL-IPV4-ALL" {
    entry 10 { from protocol name [bgp-label]; to protocol name [bgp-label]; action action-type accept }
}
# On ASBR1:
configure router "Base" bgp {
    group "asbr" {
        peer-as 65200
        advertise-inactive true                         # MANDATORY: IGP beats bgp-label in RTM
        family { label-ipv4 true }
        import policy ["LABEL-IPV4-ALL"]; export policy ["LABEL-IPV4-ALL"]
    }
    group "toPE" { peer-as 65100; next-hop-self true; family { label-ipv4 true } }
    neighbor "172.16.1.2" group "asbr"
    neighbor "10.10.10.5" group "toPE"
}
# On PE1 (plus VPRN auto-bind-tunnel permitting bgp tunnels):
configure policy-options {
    prefix-list "MY-SYS" { prefix 10.10.10.5/32 type exact }
    policy-statement "SYS-TO-LABEL" {
        entry 10 { from prefix-list ["MY-SYS"]; to protocol name [bgp-label]; action action-type accept }
    }
}
configure router "Base" bgp {
    group "toASBR"   { peer-as 65100; family { label-ipv4 true }; export policy ["SYS-TO-LABEL"] }
    group "remotePE" {
        multihop 10; peer-as 65200
        family { vpn-ipv4 true }                        # MUST be vpn-ipv4
        ebgp-default-reject-policy { import false; export false }
    }
    neighbor "10.10.10.1" group "toASBR"
    neighbor "10.20.20.7" group "remotePE"
}
```

**Verify**

```shell
# Model B:
show router bgp inter-as-label                          # Verify ASBR label swap table
show router bgp neighbor 172.16.1.2 received-routes vpn-ipv4

# Model C:
show router bgp routes label-ipv4
show router tunnel-table                                # Confirm BGP tunnel to remote PE /32
show router bgp routes vpn-ipv4
```

!!! warning "Lab Gotcha"
    Model B checklist: `inter-as-vpn true` + `vpn-apply-import/export true`. Model C checklist: `advertise-inactive true` on ASBR→ASBR, `next-hop-self true` on ASBR→PE, `family { vpn-ipv4 true }` + `multihop` on PE↔PE, and `bgp true` in VPRN `auto-bind-tunnel`.

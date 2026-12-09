# BGP for Internet Routing — MD-CLI Field Guide

!!! info "SR OS MD-CLI Deep-Dive Reference"
    Complete hands-on reference covering iBGP mesh, prefix origination, eBGP policies, route aggregation, community-driven traffic engineering (AS-path prepend, MED, peer-restricted LP, `no-export`), Route Reflection & redundancy, `advertise-external`, and `add-paths`.

---

## Decision Matrix: Requirement → MD-CLI Command

| Network / Lab Requirement | Key MD-CLI Command | Critical Gotcha |
|---|---|---|
| Build iBGP mesh over loopbacks | `autonomous-system 65100` + `bgp group "iBGP" peer-as 65100` + `neighbor "<sys-ip>" group "iBGP"` | Neighbors sit directly under `bgp` (not nested under `group`). Requires IGP reachability |
| Originate customer subnets (exclude IGP `/16`) | `prefix-list` (`type longer`/`exact`) + `from protocol name [direct]` + `default-action action-type reject` | Split `/12` block so internal IGP `/16` is never advertised into BGP |
| Peer with external AS | `group "eBGP" { loop-detect discard-route; peer-as 65200; import policy [...]; export policy [...] }` | **SR OS eBGP denies all import/export by default** — explicit policies are mandatory |
| Make eBGP routes reachable inside AS | `group "iBGP" next-hop-self true` on border routers | Without it, internal routers mark eBGP prefixes **invalid** (NH unreachable) |
| Advertise summary without suppressing specifics | `configure router "Base" aggregates aggregate 10.16.0.0/12` + export `protocol name [aggregate]` | Omitting `summary-only` keeps specifics and avoids `Atomic Aggregate` |
| Filter bogons & peer AS on export | First policy in `export policy [...]`: reject `prefix-list` + `as-path ".* 65200 .*"` | Must be **first** with **no** `default-action reject` so valid routes continue to later policies |
| Steer inbound aggregate / external / CIDR traffic | Aggregate: `as-path-prepend`; External: `metric set <med>`; CIDR: `community replace` (`peer-LP` + `no-export`) | Always strip internal communities (`remove`/`replace`) before crossing eBGP |
| Protect import & restrict peer LP tags | First policy rejects own AS & bogons; second matches `as-path "65200+"` + LP community | `65200+` allows peer prepending while blocking downstream ASes from manipulating LP |
| Scale iBGP & eliminate client self-reflection | On RR only: `cluster cluster-id <ipv4>` + `split-horizon true` | Clients need zero RR config. Under `neighbor`, `split-horizon` must be `delete`d (cannot set `false`) |
| Redundant RRs | Two RRs with **distinct** `cluster-id` values + non-client iBGP between them | Non-client RRs do not reflect iBGP/eBGP routes back to each other |
| Expose backup ASBR exit to RR & clients | ASBRs: `advertise-external ipv4 true`; RR: `add-paths ipv4 send 2`; Client: `add-paths ipv4 receive true` | `advertise-external` fixes ASBR→RR hiding; `add-paths` fixes RR→Client hiding |

---

## 1. Base iBGP, Edge Origination, eBGP & Aggregation

```shell
# --- Border Router BR1 (AS 65100 <-> AS 65200) ---
configure router "Base" {
    autonomous-system 65100
    aggregates {
        aggregate 10.16.0.0/12             # No summary-only -> specifics allowed
    }
    bgp {
        group "iBGP" {
            peer-as 65100
            family { ipv4 true }
            next-hop-self true             # Mandatory for internal NH reachability
        }
        neighbor "10.10.10.2" { group "iBGP" }
        neighbor "10.10.10.5" { group "iBGP" }

        group "eBGP" {
            peer-as 65200
            loop-detect discard-route
            family { ipv4 true }
            import policy ["IMPORT-PROTECT" "IMPORT-LP"]
            export policy ["BLOCK-BAD" "ADV-AGG" "CIDR-OUT" "EXT-OUT"]
        }
        neighbor "172.16.0.2" { group "eBGP" }
    }
}
```

## 2. Ordered Inter-AS Export & Import Policy Engineering

```shell
configure policy-options {
    as-path "PEER-AS-ANY"  expression ".* 65200 .*"
    as-path "OWN-AS-ANY"   expression ".* 65100 .*"
    as-path "PEER-ORIGIN"  expression "65200+"

    prefix-list "BAD-OUT" { prefix 172.16.0.0/12 type longer; prefix 198.51.100.0/24 type longer }
    prefix-list "BAD-IN"  { prefix 10.0.0.0/16 type longer; prefix 10.16.0.0/12 type longer; prefix 172.16.0.0/16 type longer }

    community "CIDR-WEST"         { member "65100:100"; member "65100:2020" }
    community "EXT-WEST"          { member "65100:200"; member "65100:2020" }
    community "INTERNAL-ALL"      { member "65100:100"; member "65100:2010"; member "65100:2020" }
    community "PEER-LP110-NOEXP"  { member "65200:110"; member "no-export" }
    community "LP-80"             { member "65100:80" }
    community "LP-110"            { member "65100:110" }

    # Export Chain (left-to-right: BLOCK-BAD -> ADV-AGG -> CIDR-OUT -> EXT-OUT)
    policy-statement "BLOCK-BAD" {
        entry 10 { from prefix-list ["BAD-OUT"]; action action-type reject }
        entry 20 { from as-path name "PEER-AS-ANY"; action action-type reject }
    }
    policy-statement "ADV-AGG" {
        entry 10 {
            from protocol name [aggregate]
            action {
                action-type accept
                as-path-prepend as-path 65100 repeat 1
                community remove ["INTERNAL-ALL"]
            }
        }
    }
    policy-statement "CIDR-OUT" {
        entry 10 {
            from community name "CIDR-WEST"
            action { action-type accept; community replace ["PEER-LP110-NOEXP"] }
        }
    }
    policy-statement "EXT-OUT" {
        entry 10 {
            from community name "EXT-WEST"
            action { action-type accept; metric set 20; community remove ["EXT-WEST"] }
        }
    }

    # Import Chain (left-to-right: IMPORT-PROTECT -> IMPORT-LP)
    policy-statement "IMPORT-PROTECT" {
        entry 10 { from as-path name "OWN-AS-ANY"; action action-type reject }
        entry 20 { from prefix-list ["BAD-IN"]; action action-type reject }
    }
    policy-statement "IMPORT-LP" {
        entry 10 {
            from { as-path name "PEER-ORIGIN"; community name "LP-80" }
            action { action-type accept; local-preference 80 }
        }
        entry 20 {
            from { as-path name "PEER-ORIGIN"; community name "LP-110" }
            action { action-type accept; local-preference 110 }
        }
        default-action action-type accept
    }
}
```

## 3. Route Reflection, Advertise-External & Add-Paths

```shell
# Route Reflector (RR1 = 10.10.10.1; redundant RR2 = 10.10.10.2)
configure router "Base" bgp {
    group "iBGP" {
        peer-as 65100; family { ipv4 true }
        cluster cluster-id 10.10.10.1
        split-horizon true
    }
    add-paths ipv4 send 2
}

# ASBRs (ASBR1 primary with LP 200; BOTH ASBR1 & ASBR2 enable advertise-external)
configure router "Base" bgp {
    group "eBGP" local-preference 200      # On primary ASBR1
    advertise-external ipv4 true           # On BOTH ASBR1 and ASBR2
}

# Receiving Client (e.g., ASBR3)
configure router "Base" bgp {
    add-paths ipv4 receive true
}
```

## Key Verification & Path Selection Order

```shell
show router bgp summary
show router bgp routes <prefix> hunt
show router bgp routes community 65200:100
clear router bgp neighbor <ip> soft
```

!!! warning "SR OS BGP Best-Path Tie-Breaker Order"
    Highest LP (eBGP `None` = **100**) → Lowest AIGP+cost → Shortest AS-Path → Lowest Origin → Lowest MED → eBGP > iBGP → Lowest IGP cost to NH → Lowest NH type → Lowest BGP Router ID → Shortest Cluster List → Lowest Peer IP.

# 05 · BGP (5 Cards)

---

## 1. iBGP Full Mesh, Customer Prefix Origination & Next-Hop-Self

**When to Apply**

- Building an iBGP full mesh inside an AS on system/loopback IPs, advertising directly connected customer loopbacks while excluding IGP space, and making eBGP next-hops reachable internally (`next-hop-self true`).

**MD-CLI Config**

```shell
# 1. iBGP Full Mesh on System Addresses (Edge or Border Router in AS 65100)
configure router "Base" {
    autonomous-system 65100
    bgp {
        group "iBGP" {
            peer-as 65100
            family { ipv4 true }
            next-hop-self true             # Mandatory on ASBRs facing iBGP
        }
        neighbor "10.10.10.1" { group "iBGP" }
        neighbor "10.10.10.2" { group "iBGP" }
    }
}

# 2. Originate Customer Subnets on IP Edge (Split /12 to Omit 10.16.0.0/16 IGP Space)
configure policy-options {
    prefix-list "CLIENT-CIDR" {
        prefix 10.17.0.0/16 type longer
        prefix 10.18.0.0/16 type longer
        prefix 10.20.0.0/14 type longer
        prefix 10.24.0.0/13 type longer
    }
    prefix-list "CLIENT-EXT" {
        prefix 198.51.100.8/29 type exact
    }
    policy-statement "CLIENT-ROUTES" {
        entry 10 {
            from { prefix-list ["CLIENT-EXT"]; protocol name [direct] }
            action action-type accept
        }
        entry 20 {
            from { prefix-list ["CLIENT-CIDR"]; protocol name [direct] }
            action action-type accept
        }
        default-action action-type reject
    }
}
configure router "Base" bgp group "iBGP" export policy ["CLIENT-ROUTES"]
```

**Verify**

```shell
show router bgp summary
show router bgp routes
show router bgp routes 198.51.100.8/29 hunt
show router route-table
```

!!! warning "Lab Gotcha"
    Without `next-hop-self true` on border routers' iBGP group, internal routers mark eBGP routes **invalid** (next-hop unreachable). Locally originated `direct` routes appear in RIB-OUT (`hunt`) and RTM, **not** in `show router bgp routes` (RIB-IN).

---

## 2. eBGP Peering, Loop-Detect, Mandatory Policies & Aggregates

**When to Apply**

- Establishing eBGP sessions between border routers of different ASes with AS-path loop discarding, mandatory explicit import/export policies, and `/12` CIDR route aggregation.

**MD-CLI Config**

```shell
configure policy-options {
    policy-statement "IMPORT-EBGP" {
        entry 10 {
            from protocol name [bgp]
            action action-type accept
        }
    }
    policy-statement "EXPORT-AGG" {
        entry 10 {
            from protocol name [aggregate]
            action action-type accept
        }
    }
}

configure router "Base" {
    # Aggregate WITHOUT summary-only -> specifics remain allowed & no Atomic Aggregate
    aggregates {
        aggregate 10.16.0.0/12
    }
    bgp {
        group "eBGP" {
            peer-as 65200
            loop-detect discard-route
            family { ipv4 true }
            import policy ["IMPORT-EBGP"]
            export policy ["CLIENT-EXT-OUT" "EXPORT-AGG"]
        }
        neighbor "172.16.0.2" { group "eBGP" }
    }
}
```

**Verify**

```shell
show router bgp summary
show router bgp neighbor 172.16.0.2 advertised-routes
show router bgp neighbor 172.16.0.2 received-routes
show router bgp routes 10.16.0.0/12 hunt
```

!!! warning "Lab Gotcha"
    SR OS eBGP **denies all import and export by default** — explicit policies (or `ebgp-default-reject-policy { import false; export false }`) are mandatory. `LocalPref: None` on an eBGP route is internally evaluated as default **100** (confirmed in `hunt`), so it ties with iBGP LP 100 and wins via eBGP > iBGP.

---

## 3. Inter-AS Export Policies (Filtering, Prepend, MED & no-export)

**When to Apply**

- Ordered eBGP export chain on border routers to engineer **inbound** traffic: block bogons/peer-AS first, steer aggregates via AS-path prepend, steer transit clients via MED, and steer CIDR space via peer LP communities + `no-export`.

**MD-CLI Config**

```shell
configure policy-options {
    as-path "PEER-AS-ROUTES" expression ".* 65200 .*"
    prefix-list "BAD-NETS" {
        prefix 172.16.0.0/12 type longer
        prefix 198.51.100.0/24 type longer
    }
    community "PEER-LP110-NOEXP" { member "65200:110"; member "no-export" }
    community "PEER-LP80-NOEXP"  { member "65200:80";  member "no-export" }
    community "CIDR-WEST"        { member "65100:100"; member "65100:2020" }
    community "EXT-WEST"         { member "65100:200"; member "65100:2020" }
    community "ALL-INTERNAL"     { member "65100:100"; member "65100:2010"; member "65100:2020" }

    # 1. FIRST: Block bad prefixes & peer AS (NO default-action reject -> fall through)
    policy-statement "BLOCK-BAD" {
        entry 10 { from prefix-list ["BAD-NETS"]; action action-type reject }
        entry 20 { from as-path name "PEER-AS-ROUTES"; action action-type reject }
    }
    # 2. Aggregate: prepend on non-preferred border + strip internal communities
    policy-statement "ADV-AGG" {
        entry 10 {
            from protocol name [aggregate]
            action {
                action-type accept
                as-path-prepend as-path 65100 repeat 1
                community remove ["ALL-INTERNAL"]
            }
        }
    }
    # 3. CIDR: translate internal tags to peer LP + no-export
    policy-statement "CIDR-OUT" {
        entry 10 {
            from community name "CIDR-WEST"
            action { action-type accept; community replace ["PEER-LP110-NOEXP"] }
        }
    }
    # 4. External clients: steer with MED (lower wins) + strip internal tags
    policy-statement "EXT-OUT" {
        entry 10 {
            from community name "EXT-WEST"
            action { action-type accept; metric set 20; community remove ["EXT-WEST"] }
        }
    }
}
configure router "Base" bgp group "eBGP" export policy ["BLOCK-BAD" "ADV-AGG" "CIDR-OUT" "EXT-OUT"]
```

**Verify**

```shell
show router bgp neighbor 172.16.0.2 advertised-routes
show router bgp routes community 65200:110
clear router bgp neighbor 172.16.0.2 soft
```

!!! warning "Lab Gotcha"
    Standard BGP communities cross eBGP boundaries unless stripped (`community remove` / `community replace`). Always run a soft clear/refresh after editing an already-applied BGP policy.

---

## 4. Inter-AS Import Policies (Bogon/Loop Block & Peer-Restricted LP)

**When to Apply**

- Ordered eBGP import chain on border routers: reject own-AS loops and overlapping/bogon blocks first, then honor peer LP communities **only** for routes originated by the direct peer AS (`65200+`).

**MD-CLI Config**

```shell
configure policy-options {
    prefix-list "BAD-IMPORT" {
        prefix 10.0.0.0/16 type longer
        prefix 10.16.0.0/12 type longer
        prefix 172.16.0.0/16 type longer
    }
    community "LP-80"  { member "65100:80" }
    community "LP-110" { member "65100:110" }
    as-path "OWN-AS"      expression ".* 65100 .*"
    as-path "PEER-ORIGIN" expression "65200+"      # Peer AS only (allows prepending)

    # 1. FIRST: Reject loops & bogus/own space
    policy-statement "IMPORT-PROTECT" {
        entry 10 { from as-path name "OWN-AS"; action action-type reject }
        entry 20 { from prefix-list ["BAD-IMPORT"]; action action-type reject }
    }
    # 2. SECOND: Apply LP only to direct-peer originated prefixes; accept all others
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
configure router "Base" bgp group "eBGP" import policy ["IMPORT-PROTECT" "IMPORT-LP"]
```

**Verify**

```shell
show router bgp routes
show router bgp routes <prefix> hunt
show router bgp neighbor 172.16.0.2 received-routes
```

!!! warning "Lab Gotcha"
    Using regex `65200+` prevents third-party downstream ASes behind your peer from hijacking your internal Local Preference, while still letting your direct peer prepend its own AS. Never forget `default-action action-type accept` on the final import policy.

---

## 5. Route Reflection, Redundancy, Advertise-External & Add-Paths

**When to Apply**

- Scaling iBGP with Route Reflectors (and redundant RRs with distinct Cluster IDs), suppressing reflected-back invalid routes (`split-horizon`), exposing hidden backup exits on secondary ASBRs (`advertise-external`), and sending multiple paths from RR to clients (`add-paths`).

**MD-CLI Config**

```shell
# 1. Route Reflector (RR1 uses cluster-id 10.10.10.1; redundant RR2 uses 10.10.10.2)
# Clients require ZERO RR-specific configuration!
configure router "Base" bgp {
    group "iBGP-clients" {
        peer-as 65100
        family { ipv4 true }
        cluster cluster-id 10.10.10.1
        split-horizon true                 # Optional: stop reflecting back to sender
    }
    neighbor "10.10.10.5" { group "iBGP-clients" }
    neighbor "10.10.10.6" { group "iBGP-clients" }
}

# 2. Primary ASBR (higher LP) + Best External on BOTH ASBR1 & ASBR2 (ASBR -> RR visibility)
configure router "Base" bgp {
    group "eBGP" local-preference 200      # On primary ASBR1 only
    advertise-external ipv4 true           # On BOTH ASBR1 and ASBR2
}

# 3. Add-Paths (RR -> Client multi-path visibility; must configure BOTH ends)
# On Route Reflector:
configure router "Base" bgp {
    add-paths ipv4 send 2
}
# On Receiving Client (e.g., ASBR3):
configure router "Base" bgp {
    add-paths ipv4 receive true
}
```

**Verify**

```shell
show router bgp routes <prefix> detail     # Check Originator ID, Cluster List, Used/Valid
show router bgp neighbor 10.10.10.9 advertised-routes
show router bgp summary
```

!!! warning "Lab Gotcha"
    Know which half each feature solves: `advertise-external` fixes **ASBR → RR** path hiding; `add-paths` (`send` + `receive`) fixes **RR → Client** path hiding. Also, under a BGP neighbor, `split-horizon` cannot be set to `false` — you must `delete` it.

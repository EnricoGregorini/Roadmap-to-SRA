# 02 · IGP — IS-IS & OSPF (4 Cards)

---

## 1. IS-IS Single/Multi-Area, Summarization & Route Leaking

**When to Apply**

- Core IGP transport in single-area (`level-capability 1` or `2`) or multi-area (`1/2`) networks, plus L2→L1 route leaking and summary addresses.

**MD-CLI Config**

```shell
# Single-Area / Multi-Area IS-IS (P2P interfaces avoid DIS election)
configure router "Base" isis 0 {
    admin-state enable
    level-capability 1/2
    area-address [49.0001]
    traffic-engineering true
    summary-address 10.20.0.0/16 { level-capability 1/2 }
    interface "system" {
        admin-state enable
        interface-type point-to-point
    }
    interface "toR2" {
        admin-state enable
        interface-type point-to-point
    }
}

# L2 -> L1 Route Leaking Policy
configure policy-options {
    prefix-list "LEAK-TO-L1" { prefix 10.10.10.0/24 type longer }
    policy-statement "ISIS-L2-TO-L1" {
        entry 10 {
            from { level 2; prefix-list ["LEAK-TO-L1"] }
            to { level 1 }
            action action-type accept
        }
    }
}
configure router "Base" isis 0 export-policy ["ISIS-L2-TO-L1"]
```

**Verify**

```shell
show router isis 0 status
show router isis 0 interface
show router isis 0 adjacency detail
show router isis 0 routes
show router isis 0 database detail
show router route-table protocol isis
```

!!! warning "Lab Gotcha"
    Always include `interface "system"` inside IS-IS so PE loopbacks are advertised for LDP/RSVP/MP-BGP, and enable `traffic-engineering true` before configuring RSVP-TE CSPF.

---

## 2. IS-IS IPv6 (Native & Multi-Topology) + LFA / IP-FRR

**When to Apply**

- Adding IPv6 routing inside an IS-IS core (either `native` single-topology or `mt` multi-topology) and enabling sub-50ms IGP Loop-Free Alternate (LFA) IP Fast Reroute.

**MD-CLI Config**

```shell
# 1. IPv6 Addressing on System & Core Interface
configure router "Base" {
    interface "system" {
        ipv6 address 2001:db8:10::1 prefix-length 128
    }
    interface "toR2" {
        ipv6 { }
    }
}

# 2. IS-IS IPv6 — Native Mode (shared IPv4/IPv6 topology)
configure router "Base" isis 0 {
    ipv6-routing native
}

# OR: IS-IS IPv6 — Multi-Topology Mode (separate IPv6 SPF)
configure router "Base" isis 0 {
    ipv6-routing mt
    multi-topology { ipv6-unicast true }
}

# 3. Enable LFA Calculation (in IS-IS) + Activate IP-FRR in FIB
configure router "Base" isis 0 {
    loopfree-alternate { }
}
configure router "Base" ip-fast-reroute true
```

**Verify**

```shell
show router route-table ipv6
show router route-table alternative        # Shows computed LFA backup paths
show router fib 1                          # Confirms LFA paths installed in FIB for FRR
```

!!! warning "Lab Gotcha"
    Enabling `loopfree-alternate` alone only computes backups in the RTM (`show router route-table alternative`) — you MUST also set `ip-fast-reroute true` for backups to program into the FIB (`show router fib 1`).

---

## 3. OSPFv2/v3 Areas, P2P Interfaces, Summarization & Redistribution

**When to Apply**

- Core IGP transport using OSPFv2 (IPv4) or OSPFv3 (IPv6), multi-area ABR summarization (`area-range`), and external prefix redistribution.

**MD-CLI Config**

```shell
# OSPFv2 with TE enabled and P2P core interfaces
configure router "Base" ospf 0 {
    admin-state enable
    traffic-engineering true
    area 0.0.0.0 {
        interface "system" {
            interface-type point-to-point
        }
        interface "toR2" {
            interface-type point-to-point
        }
    }
    # ABR Area Summarization (Example: Area 1)
    area 0.0.0.1 {
        area-range 10.20.0.0/16 { advertise true }
        interface "toR3" {
            interface-type point-to-point
        }
    }
}

# Redistribute into OSPF (must enable asbr)
configure router "Base" ospf 0 {
    asbr { }
    export-policy ["REDIST-TO-OSPF"]
}

# OSPFv3 (IPv6)
configure router "Base" ospf3 0 {
    admin-state enable
    area 0.0.0.0 {
        interface "system" { interface-type point-to-point }
        interface "toR2" { interface-type point-to-point }
    }
}
```

**Verify**

```shell
show router ospf status
show router ospf interface
show router ospf neighbor detail
show router ospf database
show router ospf3 neighbor
show router route-table protocol ospf
```

!!! warning "Lab Gotcha"
    OSPF will NOT export external routes via `export-policy` until `asbr { }` is configured. Also remember `traffic-engineering true` is required on every OSPF router before RSVP-TE CSPF can compute paths.

---

## 4. Static Routing (IPv4/IPv6) & Core Logging / Debug

**When to Apply**

- Configuring IPv4/IPv6 static routes (in Base GRT or inside a VPRN) and setting up memory/console debug logs to diagnose ICMP, ARP/ND, or protocol events during troubleshooting.

**MD-CLI Config**

```shell
# IPv4 Static Route
configure router "Base" static-routes {
    route 198.51.100.0/24 route-type unicast {
        next-hop "10.1.2.2" { admin-state enable }
    }
}

# IPv6 Static Route (link-local next-hop requires %<if-name>)
configure router "Base" static-routes {
    route 2001:db8:99::/48 route-type unicast {
        next-hop "fe80::2%toR2" { admin-state enable }
    }
}

# Quick Memory Log for Debug Troubleshooting
configure log log-id 24 {
    description "Lab debug buffer"
    source { debug true }
    destination { memory { max-entries 500 } }
}

# Enable Debug (outside /configure, in /debug private)
/debug private
router "Base" ip icmp all-packets true
router "Base" ip neighbor all-events address-family ipv4
commit
```

**Verify**

```shell
show router static-route
show log log-id 24
show log log-id 99          # Built-in system/alarm log (FDB watermarks, interface events)
```

!!! warning "Lab Gotcha"
    In SR OS MD-CLI, a static route's `next-hop` is **administratively down by default** — always add `admin-state enable` inside the `next-hop` block.

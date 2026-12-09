# 03 · MPLS & RSVP-TE (4 Cards)

---

## 1. LDP Configuration, Loopback Export & Authentication

**When to Apply**

- Building hop-by-hop MPLS transport LSPs (required for LDP SDPs, `auto-bind-tunnel ldp`, and BGP-AD auto-provisioned SDPs), advertising extra loopback FECs, and securing LDP TCP sessions with MD5 auth.

**MD-CLI Config**

```shell
# 1. Link-Layer LDP on Core Interfaces (and T-LDP automatically for SDPs)
configure router "Base" ldp {
    admin-state enable
    interface-parameters {
        interface "toR2" {
            admin-state enable
            ipv4 { }
        }
        interface "toR3" {
            admin-state enable
            ipv4 { }
        }
    }
}

# 2. Export Non-System Loopbacks into LDP
configure policy-options {
    prefix-list "EXTRA-LO" { prefix 10.99.99.0/24 type longer }
    policy-statement "LDP-EXPORT-LO" {
        entry 10 {
            from { prefix-list ["EXTRA-LO"]; protocol name [direct] }
            action action-type accept
        }
    }
}
configure router "Base" ldp {
    export-policy ["LDP-EXPORT-LO"]
    aggregate-prefix-match { }
}

# 3. LDP TCP Session Authentication (per peer system IP)
configure router "Base" ldp {
    tcp-session-parameters {
        peer-transport 10.10.10.2 {
            authentication-key "ldp-secret"
        }
    }
}
```

**Verify**

```shell
show router ldp status
show router ldp discovery
show router ldp session detail
show router ldp interface
show router ldp bindings active
show router tunnel-table protocol ldp
oam lsp-trace prefix 10.10.10.2/32
```

!!! warning "Lab Gotcha"
    For RSVP-TE SDPs, you only need `configure router ldp admin-state enable` (T-LDP). For LDP transport or BGP-AD auto-provisioned SDPs, you MUST also add every core interface under `interface-parameters`.

---

## 2. RSVP-TE LSPs, CSPF, Strict/Loose Paths & Admin Groups

**When to Apply**

- Engineering explicit or constraint-based MPLS LSPs using CSPF, TE metrics, link coloring (`admin-group`), hop-limits, or strict explicit paths.

**MD-CLI Config**

```shell
# 1. Enable RSVP & MPLS on EVERY transit interface (head-end, transit, tail-end)
configure router "Base" rsvp {
    admin-state enable
    interface "toR2" { admin-state enable }
    interface "toR3" { admin-state enable }
}

# 2. Define Admin-Groups identically on ALL routers in the TE domain
configure router "Base" routing-options if-attribute {
    admin-group "red" { value 1 }
}

configure router "Base" mpls {
    admin-state enable
    interface "toR2" {
        admin-state enable
        te-metric 8000
        admin-group ["red"]
    }
    interface "toR3" { admin-state enable }

    # Loose path (no hops = let CSPF decide) & Strict path
    path "loose" { admin-state enable }
    path "strict-via-R3" {
        admin-state enable
        hop 10 { ip-address 10.10.10.3 type strict }
        hop 20 { ip-address 10.10.10.4 type strict }
    }

    # CSPF LSP with Admin-Group exclusion & TE metric
    lsp "toPE4-cspf" {
        admin-state enable
        type p2p-rsvp
        to 10.10.10.4
        path-computation-method local-cspf
        metric-type te
        exclude-admin-group ["red"]
        primary "loose" {
            bandwidth 300
            priority { setup-priority 3; hold-priority 3 }
        }
    }
}
```

**Verify**

```shell
show router mpls interface
show router rsvp session
show router mpls lsp
show router mpls lsp "toPE4-cspf" path path-name "loose" detail
oam lsp-ping "toPE4-cspf"
oam lsp-trace "toPE4-cspf"
```

!!! warning "Lab Gotcha"
    Every transit interface MUST be listed under **both** `mpls` and `rsvp`, and `traffic-engineering true` must be enabled in the IGP on every router. Read **Computed Hops**, **Actual Hops**, and **Failure Code** in `show router mpls lsp <name> path detail` to debug immediately.

---

## 3. RSVP-TE Fast Reroute (Facility / One-to-One) & SRLG

**When to Apply**

- Sub-50ms MPLS link/node protection on RSVP-TE LSPs (`facility` bypass or `one-to-one` detour), secondary standby paths, and SRLG diversity enforcement.

**MD-CLI Config**

```shell
# 1. Define Shared Risk Link Group (SRLG) on all routers & bind to shared-risk links
configure router "Base" routing-options if-attribute {
    srlg-group "fiber-duct-1" { value 10 }
}
configure router "Base" mpls {
    srlg-frr strict                       # Refuse bypass if no SRLG-disjoint path exists
    interface "toR2" {
        srlg-group ["fiber-duct-1"]
    }
    lsp "toPE4-protected" {
        admin-state enable
        type p2p-rsvp
        to 10.10.10.4
        path-computation-method local-cspf
        fast-reroute {
            frr-method facility           # Or: one-to-one
            node-protect true
        }
        primary "loose" { }
        secondary "backup-path" {
            standby true
            srlg true
        }
    }
}
```

**Verify**

```shell
show router mpls lsp "toPE4-protected" detail
show router mpls lsp "toPE4-protected" path detail
show router mpls bypass-tunnel detail
show router mpls srlg-group
```

!!! warning "Lab Gotcha"
    With `srlg-frr strict`, if no SRLG-disjoint path exists, the PLR will **not** establish a bypass tunnel at all (check `Oper FRR` flags in `show router mpls lsp ... path detail`).

---

## 4. IGP Shortcuts, BGP Shortcut Tunnels & 6PE

**When to Apply**

- Routing global IPv4 traffic over MPLS LSPs without BGP-free-core issues (`igp-shortcut`, BGP `shortcut-tunnel`), or carrying IPv6 prefixes across an IPv4-only MPLS core (**6PE**).

**MD-CLI Config**

```shell
# 1. BGP Next-Hop Shortcut Tunnel (resolve IPv4 BGP NH over MPLS tunnels)
configure router "Base" bgp next-hop-resolution shortcut-tunnel family ipv4 {
    resolution filter
    resolution-filter { rsvp true; ldp true }
}

# 2. IS-IS IGP Shortcut (route IGP prefixes over RSVP LSPs)
configure router "Base" isis 0 igp-shortcut {
    admin-state enable
    tunnel-next-hop family ipv4 {
        resolution filter
        resolution-filter { rsvp true }
    }
}

# 3. 6PE: Export IPv6 IGP Routes into MP-BGP label-ipv6 & Back to IGP
configure policy-options {
    policy-statement "IGP-TO-6PE" {
        entry 10 {
            from protocol name [isis]
            to protocol name [bgp-label]
            action action-type accept
        }
    }
    policy-statement "6PE-TO-IGP" {
        entry 10 {
            from { family [ipv6]; protocol name [bgp-label] }
            action action-type accept
        }
    }
}
configure router "Base" {
    bgp {
        group "mpbgp-6pe" {
            peer-as 65100
            family { label-ipv6 true }
            export policy ["IGP-TO-6PE"]
        }
        neighbor "10.10.10.4" group "mpbgp-6pe"
    }
    isis 0 export-policy ["6PE-TO-IGP"]
}
```

**Verify**

```shell
show router tunnel-table
show router route-table
show router bgp routes label-ipv6
show router route-table ipv6
```

!!! warning "Lab Gotcha"
    For 6PE, PEs advertise IPv6 prefixes over MP-BGP using `family { label-ipv6 true }` (explicit null / IPv6 label) resolved over IPv4 MPLS tunnels — core P routers do **not** need IPv6 enabled.

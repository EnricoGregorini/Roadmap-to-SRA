# 09 · Segment Routing (2 Cards)

---

## 1. SR-MPLS Fundamentals: SRGB, Node/Adj SIDs & SR-ISIS / SR-OSPF

**When to Apply**

- Enabling Segment Routing (SR-MPLS) in IS-IS or OSPF by reserving a uniform SRGB, assigning Node SID indexes to system loopbacks, and resolving VPN services over SR tunnels (`sr-isis` / `sr-ospf`) without LDP.

**MD-CLI Config**

```shell
# 1. Reserve SRGB Label Block (use identical range across all routers)
configure router "Base" mpls-labels sr-labels {
    start 20000
    end 30000
}

# 2. Enable Segment Routing in IS-IS + Node SID Index
configure router "Base" isis 0 {
    segment-routing {
        admin-state enable
        prefix-sid-range { global }
    }
    interface "system" {
        ipv4-node-sid { index 5 }          # Resulting label = 20000 + 5 = 20005
    }
}

# 3. OSPF Equivalent
configure router "Base" ospf 0 {
    segment-routing {
        admin-state enable
        prefix-sid-range { global }
    }
    area 0.0.0.0 interface "system" {
        node-sid { index 5 }
    }
}

# 4. Bind VPRN Service to SR-ISIS Tunnels
configure service vprn "100" bgp-ipvpn mpls auto-bind-tunnel {
    resolution filter
    resolution-filter { sr-isis true }
}
```

**Verify**

```shell
show router mpls-labels label-range
show router isis 0 segment-routing
show router isis 0 prefix-sids
show router isis 0 adjacency-sids
show router tunnel-table protocol sr-isis
```

!!! warning "Lab Gotcha"
    Effective Prefix/Node SID label = `SRGB start + index`. Always configure the **exact same SRGB** on every router so labels stay consistent across the domain and troubleshooting stays trivial.

---

## 2. SR-TE LSPs, TI-LFA Post-Convergence FRR & Flex-Algo Concepts

**When to Apply**

- Steering traffic across explicit or CSPF-computed Segment Routing Traffic Engineering (**SR-TE**) LSPs, delegating paths to a PCE, or enabling **TI-LFA** (100% topology-independent post-convergence FRR) and **Flex-Algo**.

**MD-CLI Config**

```shell
# 1. SR-TE LSP (Local CSPF or Strict SID Path)
configure router "Base" mpls {
    admin-state enable
    path "sr-loose" { admin-state enable }
    lsp "sr-toPE4" {
        admin-state enable
        type p2p-sr-te
        to 10.10.10.4
        path-computation-method local-cspf
        primary "sr-loose" { }
    }
}

# 2. TI-LFA (Topology-Independent Loop-Free Alternate) in IS-IS + IP-FRR
configure router "Base" isis 0 {
    loopfree-alternate {
        ti-lfa {
            max-sr-frr-labels 2
            node-protect true
        }
    }
}
configure router "Base" ip-fast-reroute true
```

**Verify**

```shell
show router mpls sr-te-lsp
show router mpls lsp "sr-toPE4" path detail
show router isis 0 topology
show router route-table alternative
show router fib 1
```

!!! warning "Lab Gotcha"
    Unlike classic LFA/RLFA, **TI-LFA** computes the exact **post-convergence path** using a repair SID stack (P-space / Q-space) — giving 100% single-link/node failure coverage with zero transient micro-loop bounce. Remember `ip-fast-reroute true` to install repairs into the FIB.

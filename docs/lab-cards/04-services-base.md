# 04 · Services Base (3 Cards)

---

## 1. Customers, MPLS SDPs (LDP vs RSVP vs BGP) & Access Ports

**When to Apply**

- Building Service Distribution Points (SDPs) to carry L2/L3 VPN services across an MPLS core, matching the exact signaling type (`tldp`, `bgp`, or `off`) to the service.

**MD-CLI Config**

```shell
# Create Customer (numeric name automatically sets customer-id)
configure service customer "100" { description "Customer A" }

# 1. LDP-Transport SDP with T-LDP Signaling (Epipe, LDP-VPLS)
configure service sdp 12 {
    admin-state enable
    delivery-type mpls
    far-end ip-address 10.10.10.2
    ldp true                              # Default signaling = tldp
}

# 2. RSVP-TE SDP with BGP Signaling (BGP-VPLS RFC 4761)
configure service sdp 102 {
    admin-state enable
    delivery-type mpls
    signaling bgp                         # Mandatory for BGP-VPLS
    far-end ip-address 10.10.10.2
    lsp "toPE2"
}

# 3. RSVP-TE SDP with Signaling OFF (Explicit VPRN Spoke-SDP)
configure service sdp 202 {
    admin-state enable
    delivery-type mpls
    signaling off                         # MP-BGP signals VPRN labels, not T-LDP
    far-end ip-address 10.10.10.2
    lsp "toPE2"
}
```

**Verify**

```shell
show service customer
show service sdp
show service sdp 12 detail
show service sdp-using
oam sdp-ping 12 resp-sdp 21
oam sdp-mtu 12 size-inc 1500 9000 step 64
```

!!! warning "Lab Gotcha"
    SDP signaling MUST match the service: `tldp` (default) for Epipe/LDP-VPLS/BGP-AD, `signaling bgp` for BGP-VPLS (cannot reuse T-LDP SDPs), and `signaling off` when binding explicit SDPs to VPRN.

---

## 2. Epipe (VPWS) & IES Service Configuration

**When to Apply**

- Deploying point-to-point L2 VPN circuits (**Epipe**) between two customer SAPs across an MPLS SDP, or L3 **IES** (Internet Enhanced Service) interfaces on access SAPs (also used on CEs for L2 testing with custom MACs).

**MD-CLI Config**

```shell
# 1. Distributed Epipe (VPWS) on PE1
configure service epipe "EPIPE-100" {
    admin-state enable
    service-id 100
    customer "100"
    sap 1/1/2:100 { }
    spoke-sdp 12:100 {
        admin-state enable
    }
}

# 2. IES Service with Explicit MAC (Great for CE Lab Testing & FDB Tracking)
configure service ies 100 {
    admin-state enable
    customer "100"
    interface "IES-CE1" {
        admin-state enable
        mac 00:00:00:00:01:01
        sap 1/1/2:100 { }
        ipv4 primary {
            address 192.0.2.1
            prefix-length 27
        }
    }
}
```

**Verify**

```shell
show service service-using
show service id 100 base
show service id 100 labels
show service sap-using
oam svc-ping 10.10.10.2 service 100 local-sdp remote-sdp
```

!!! warning "Lab Gotcha"
    Both ends of an Epipe must use the exact same `vc-id` (`12:100` ↔ `21:100`) and matching `service-mtu` (default 1514). A SAP MTU smaller than Service MTU keeps the Epipe operationally Down.

---

## 3. Local & Remote Mirroring + IP Filter Packet Sniffing

**When to Apply**

- Capturing live traffic on a local PE port or across the core from a remote P router (`remote-source`) and verifying captured packets on a CE router using an IP filter + memory log.

**MD-CLI Config**

```shell
# 1. On PE (Mirror Destination + Local/Remote Source)
configure mirror {
    mirror-dest "MIRROR-101" {
        admin-state enable
        service-id 101
        sap 1/1/2:101 { }
        remote-source {
            far-end 10.10.10.1 { vc-id 101 }     # Optional: receive from remote P router
        }
    }
    mirror-source "MIRROR-101" {
        admin-state enable
        port 1/1/1 { ingress true; egress true }
    }
}

# 2. On CE (IP Filter + Log to Inspect Mirrored Packets)
configure filter {
    log 101 { destination { memory { max-entries 500 } } }
    ip-filter "SNIFFER" {
        filter-id 1
        default-action accept
        entry 10 {
            log 101
            match { protocol udp }
            action { accept }
        }
    }
}
configure router "Base" interface "mirror" {
    port 1/1/2:101
    ingress { filter { ip "SNIFFER" } }
    ipv4 primary { address 192.168.101.1 prefix-length 24 }
}
```

**Verify**

```shell
show service service-using mirror
show filter ip "SNIFFER" counters
show log log-id 101
```

!!! warning "Lab Gotcha"
    For remote mirroring, configure `mirror-source` on the remote P router and reference the P router's system IP + matching `vc-id` under `mirror-dest ... remote-source far-end` on the destination PE.

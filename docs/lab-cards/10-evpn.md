# 10 · EVPN (2 Cards)

---

## 1. EVPN-MPLS & EVPN-VXLAN E-LAN / E-LINE Configuration

**When to Apply**

- Deploying modern BGP-signaled L2 Ethernet VPNs (**EVPN-MPLS** or **EVPN-VXLAN**) replacing T-LDP mesh SDPs with MP-BGP `family evpn` control-plane MAC learning (Route Types 1–3) and ingress replication BUM forwarding.

**MD-CLI Config**

```shell
# 1. Enable EVPN Address Family on Core MP-iBGP
configure router "Base" bgp {
    group "mpbgp-evpn" {
        peer-as 65100
        family { evpn true }
    }
    neighbor "10.10.10.4" { group "mpbgp-evpn" }
}

# 2. EVPN-MPLS E-LAN Service (Zero manual SDPs required)
configure service vpls "100" {
    admin-state enable
    customer "100"
    bgp 1 {
        route-distinguisher "65100:100"
        route-target { export "target:65100:100"; import "target:65100:100" }
    }
    bgp-evpn {
        evi 100
        mpls 1 {
            admin-state enable
            ingress-replication-bum-label true
            auto-bind-tunnel { resolution any }
        }
    }
    sap 1/1/2:100 { }
}

# 3. EVPN-VXLAN E-LAN Service (Data Center / IP Fabric)
configure service vpls "200" {
    admin-state enable
    customer "100"
    vxlan instance 1 { vni 200 }
    bgp 1 {
        route-distinguisher "65100:200"
        route-target { export "target:65100:200"; import "target:65100:200" }
    }
    bgp-evpn {
        evi 200
        vxlan 1 { admin-state enable }
    }
    sap 1/1/2:200 { }
}
```

**Verify**

```shell
show service id 100 evpn
show service id 100 fdb detail
show service id 200 vxlan
show router bgp routes evpn mac
show router bgp routes evpn inclusive-mcast
```

!!! warning "Lab Gotcha"
    In EVPN, MAC learning across the core happens in the **BGP control plane** (Route Type 2) instead of data-plane flood-and-learn, while Route Type 3 (IMET) builds the BUM ingress-replication list automatically. Confirm leaf names with `tree detail` across SR OS releases.

---

## 2. EVPN Multi-Homing (ESI / All-Active) & L3 EVPN (IRB / Type 5)

**When to Apply**

- Providing **All-Active Multi-Homing** (Ethernet Segment / ESI + DF election + split-horizon + aliasing) and **L3 EVPN** via **IRB** (Integrated Routing and Bridging) or **EVPN IP Prefix Route Type 5** in VPRN.

**MD-CLI Config**

```shell
# 1. All-Active Multi-Homing Ethernet Segment (Identical ESI on both leaf/PE peers)
configure service system bgp evpn ethernet-segment "ES-1" {
    admin-state enable
    esi 01:00:00:00:00:00:00:00:00:01
    multi-homing-mode all-active
    df-election { es-activation-timer 3 }
    association { lag "lag-1" { } }
}

# 2. EVPN IRB (Routed VPLS bound to VPRN L3 Interface)
configure service vpls "100" { routed-vpls { } }
configure service vprn "500" interface "irb-100" {
    ipv4 primary { address 10.1.1.1 prefix-length 24 }
    vpls "100" { }
}

# 3. EVPN L3VPN with Route Type 5 (IP Prefix Routes in VPRN)
configure service vprn "500" bgp-evpn {
    evi 500
    mpls 1 {
        admin-state enable
        route-distinguisher "65100:500"
        vrf-target { community "target:65100:500" }
        auto-bind-tunnel { resolution any }
    }
}
```

**Verify**

```shell
show service system bgp evpn ethernet-segment name "ES-1" all
show router bgp routes evpn auto-disc
show router bgp routes evpn eth-seg
show router bgp routes evpn ip-prefix
show service id 100 proxy-arp
```

!!! warning "Lab Gotcha"
    Know the 5 EVPN Route Types cold: **RT-1** (Ethernet A-D: aliasing + mass withdraw), **RT-2** (MAC/IP), **RT-3** (IMET: BUM flooding), **RT-4** (Ethernet Segment: DF election), **RT-5** (IP Prefix: pure L3 subnet routing without MAC dependency).

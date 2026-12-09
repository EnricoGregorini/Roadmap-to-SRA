# Networks and Services Fundamentals (4A0-111)

!!! info "NRS I Foundation Guide"
    Covers all 6 core modules: Networking & OSI/TCP-IP fundamentals, Nokia 7750 SR hardware & MD-CLI, Ethernet & VLAN encapsulation, IPv4/IPv6 addressing & packet forwarding, IP routing basics (static & dynamic), and Service Router L2/L3 services overview.

---

## 1. Networking Models & Packet Encapsulation

- **OSI (7 layers) vs TCP/IP (4 layers):** L2 handles hop-by-hop framing (`MAC`, `dot1q`/`qinq`), L3 handles end-to-end logical addressing (`IPv4`/`IPv6`), L4 handles process-to-process transport (`TCP` reliable/stateful vs `UDP` connectionless/low-latency).
- **Control Plane vs Data Plane:** Control plane (CPM) runs routing protocols, builds RTM/RIB, and programs the FIB. Data plane (IOM/FP) performs line-rate lookups in the FIB and forwards packets without involving the CPM.

```mermaid
flowchart LR
    CPM["Control Plane (CPM): IGP, BGP, LDP, RSVP -> RTM"] -->|"Downloads Best Routes"| IOM["Data Plane (IOM / FP): FIB Lookup & Line-Rate Forwarding"]
    IOM -->|"Switch Fabric (SFM)"| Egress["Egress MDA / Port"]
```

## 2. Nokia 7750 SR Hardware & MD-CLI Architecture

| Component | Role on 7750 SR | Key Exam Notes |
|---|---|---|
| **CPM / SFM** | Control Processor Module & Switch Fabric Module | Active/Standby CPM redundancy (`bof`, `cf3:\`, `config.cfg`). Runs SR OS control plane & management. |
| **IOM / IMM** | Input/Output Module (hosts MDAs) vs Integrated Media Module (fixed ports) | Houses FP (Fast Path) silicon for ingress/egress forwarding, QoS, and filters. |
| **MDA** | Media Dependent Adapter (inserted into IOM) | Provides physical optics/ports (`1/1/1` = slot/mda/port). Must match configured `mda-type`. |
| **BOF** | Boot Options File | Specifies primary/secondary SR OS image paths, config file location, and management IP (`A/1`). |
| **MD-CLI** | Model-Driven CLI (YANG-backed) | Uses candidate config (`edit-config private|global`), `compare`, `validate`, `commit`, `rollback`, `admin save`. |

## 3. Ethernet, Port Modes, Encapsulation & MTU

- **Ethernet Frame Structure:** `Dst MAC (6B) | Src MAC (6B) | [802.1Q Tag 4B] | EtherType (2B) | Payload (46–1500B) | FCS (4B)`.
- **SR OS Port Modes & Encapsulations:**
  - `mode network`: Connects router-to-router (hosts base router interfaces, IGP, MPLS). Encap: `null` (default) or `dot1q`.
  - `mode access`: Connects PE-to-CE (hosts service SAPs). Encap: `null`, `dot1q` (single VLAN tag `1/1/2:100`), or `qinq` (outer:inner tag `1/1/2:10.20`).
  - `mode hybrid`: Allows both network router interfaces and access SAPs on the same physical port (requires `dot1q` or `qinq`).
- **MTU Hierarchy:** `Port MTU (L2 max frame) >= IP MTU + L2 overhead (14B null / 18B dot1q / 22B qinq)`. Default network Ethernet port MTU on 7750 SR is jumbo (`9212B` on modern FP platforms); default access port MTU is `1514B` (`null`), `1518B` (`dot1q`), `1522B` (`qinq`).

## 4. IPv4 / IPv6 Addressing & Packet Forwarding

- **IPv4 Header Key Fields:** TTL (decremented per L3 hop, loop prevention), Protocol (ICMP=1, TCP=6, UDP=17, OSPF=89), DSCP/ToS (QoS marking), Fragmentation fields.
- **IPv6 Essentials:** 128-bit address; **Global Unicast** (`2000::/3`), **Link-Local** (`fe80::/10` — mandatory on every IPv6 interface, used as routing next-hop), **Multicast** (`ff00::/8`, replaces broadcast). No router fragmentation — relies on Path MTU Discovery (minimum IPv6 MTU = `1280B`).
- **Longest Prefix Match (LPM):** Routers always pick the most specific matching route (`/28` beats `/24` beats `0.0.0.0/0`), regardless of protocol preference or metric.

## 5. IP Routing Basics & SR OS Route Preference

| Route Source | SR OS Default Route Preference | Key Behavior |
|---|---|---|
| **Direct (Connected)** | `0` | Highest priority; local interface subnets |
| **Static** | `5` | Manually configured (`next-hop` requires `admin-state enable` in MD-CLI) |
| **OSPF Internal** | `10` | Intra-area and inter-area routes |
| **IS-IS Level 1 Internal** | `15` | Preferred over IS-IS L2 Internal (`18`) |
| **IS-IS Level 2 Internal** | `18` | Backbone inter-area IS-IS routes |
| **OSPF External** | `150` | Type 1 / Type 2 external routes |
| **IS-IS L1 / L2 External** | `160` / `165` | Redistributed external prefixes |
| **BGP (eBGP & iBGP)** | `170` | Same preference (`170`) for both eBGP and iBGP in SR OS |

## 6. Nokia Services Overview

- **Core Service Building Blocks:** `Customer` (subscriber ID), `SAP` (Service Access Point on access port), `SDP` (Service Distribution Point — unidirectional transport tunnel over GRE or MPLS to remote PE).
- **Service Types:** **Epipe / VPWS** (point-to-point L2), **VPLS** (multipoint L2 Ethernet LAN), **IES** (L3 Internet interface in Global Routing Table), **VPRN** (L3 MPLS VPN in isolated VRF).

!!! warning "High-Yield 4A0-111 Exam Traps"
    1. **Longest Prefix Match ALWAYS wins first:** Route preference and metric are only compared for identical prefix/mask lengths.
    2. **SR OS BGP Preference = 170 for BOTH eBGP and iBGP** (unlike Cisco's 20 vs 200).
    3. **Default Access vs Network Port MTU:** A `dot1q` access port defaults to `1518B` (1514 + 4B tag); `qinq` adds another 4B (`1522B`).
    4. **MD-CLI Candidate Config:** Changes do not take effect until `commit`; use `compare` to preview and `admin save` to survive reboot.

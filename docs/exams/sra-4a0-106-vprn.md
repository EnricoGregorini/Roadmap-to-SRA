# Virtual Private Routed Networks — VPRN (4A0-106)

!!! info "SRA Written Guide"
    Covers all 4 modules: VPRN architecture & control/data plane (RD, RT, MP-BGP, ORF, label modes, PE-CE protocols & loop prevention), advanced VPRN topologies (Hub-and-Spoke, Extranet, Internet Access, 6VPE), Inter-AS VPRN Models A/B/C, and Carrier Supporting Carrier (CSC) concepts.

---

## 1. VPRN Architecture, RD/RT & Label Allocation Modes

- **Route Distinguisher (RD — 8 bytes):** Prepended to IPv4 prefix to create a unique **96-bit VPN-IPv4** prefix (`RD:IPv4`). Allows overlapping customer IP spaces across VRFs. *Does NOT control import/export.*
- **Route Target (RT — 8-byte Extended Community):** Controls **which VRFs import/export which VPN routes** (defines topology: full-mesh, hub-and-spoke, extranet).
- **Data Plane Stack:** `Outer Transport Label (LDP/RSVP/SR/BGP)` + `Inner VPN Service Label (MP-BGP)`.
- **VPN Label Allocation Modes:**
  - `label-mode vrf` (**SR OS default**): One VPN label allocated per VRF (minimal label usage; egress PE performs an IP lookup in the VRF).
  - `label-mode next-hop`: One label per CE next-hop (direct L2 rewrite on egress).
- **Extended-Community ORF:** Stops PEs from sending VPN-IPv4 routes to MP-BGP peers that don't import those RTs (`outbound-route-filtering extended-community { accept-orf true; send-orf true }`).

## 2. PE–CE Routing Protocols & Loop Prevention

| PE–CE Protocol | Loop Risk Scenario | Loop Prevention Mechanism |
|---|---|---|
| **eBGP** | Customer sites share the **same ASN** (e.g., AS 65534 at Site 1 & Site 2) | **`as-override true`** on PE (replaces peer ASN with provider ASN) OR `allow-as-in` on CE. Add **SoO (Site of Origin)** extended community to stop dual-homed site loops. |
| **OSPF** | Dual-homed CE + MPLS Superbackbone + Backdoor link | **Down (DN) Bit** on Type 3/5/7 LSAs (prevents PE from re-importing VPN-originated LSAs); **Domain-ID** (matching Domain-ID → Type 3 Inter-Area; mismatched → Type 5 External); **Sham-Link** (unnumbered P2P intra-area link across MPLS core so MPLS beats an intra-area backdoor link). |
| **Static / Direct** | Simple stub sites | `static-routes` inside VPRN (`next-hop` needs `admin-state enable`). |

## 3. Advanced VPRN Topologies & 6VPE

- **PE Hub-and-Spoke:** Hub exports `RT_Hub` / imports `RT_Spoke`; Spokes export `RT_Spoke` / import `RT_Hub`. Single RT per direction → use `vrf-target { import-community ...; export-community ... }` directly. For spoke-to-spoke routing through Hub CE, advertise a default or active static summary route from the Hub.
- **Extranet VPRN (2 Customers = 3 RTs Total):** Intranet A (`RT_A`), Intranet B (`RT_B`), Shared (`RT_Shared`). Extranet PEs use `vrf-export` (adds combined `[RT_A, RT_Shared]`) and `vrf-import` with **two separate entries** (logical **OR**: match `RT_A` OR match `RT_Shared`).
- **Internet Access from VPRN:** (1) Dedicated IES/VRF-lite link, (2) GRT Leaking (`grt-lookup enable-grt` + `export-grt`), or (3) Centralized Internet VRF with NAT/firewall.
- **6VPE (IPv6 VPRN over IPv4 MPLS Core):** Uses MP-BGP `family vpn-ipv6`, IPv4-mapped IPv6 next-hop (`::ffff:10.10.10.x`), resolved over existing IPv4 LDP/RSVP/SR tunnels — core P routers stay IPv4-only.

## 4. Inter-AS VPRN Models (A, B, C) & CSC Overview

| Model | ASBR–ASBR Link | ASBR Stores VPN Routes? | Scalability | Mandatory SR OS Knobs |
|---|---|---|---|---|
| **Model A (Back-to-Back VRF)** | Per-customer sub-interface (IPv4/VLAN) | Yes (full VRFs on ASBR) | Lowest (most secure/isolated) | Standard per-customer VPRN on ASBR; plain IP between ASBRs |
| **Model B (ASBR MP-eBGP `vpn-ipv4`)** | Single IP link running MP-eBGP `vpn-ipv4` | Yes (no VRFs, holds VPN-IPv4 + label swap) | Medium | ASBR: `inter-as-vpn true`, `vpn-apply-import true`, `vpn-apply-export true`. Verify `show router bgp inter-as-label`. |
| **Model C (Multihop PE–PE `vpn-ipv4`)** | Single IP link running MP-eBGP **`label-ipv4`** | **NO (Zero VPN routes on ASBR)** | **Highest** | ASBR: `advertise-inactive true` (ASBR↔ASBR), `next-hop-self true` (ASBR→PE); PE: `sys-to-label`, `multihop` `family vpn-ipv4`, VPRN `auto-bind-tunnel bgp`. |

```mermaid
flowchart LR
    PE1["PE1 (AS 65100)"] <-->|"iBGP label-ipv4"| ASBR1["ASBR1"]
    ASBR1 <-->|"eBGP label-ipv4 (advertise-inactive)"| ASBR2["ASBR2"]
    ASBR2 <-->|"iBGP label-ipv4"| PE2["PE2 (AS 65200)"]
    PE1 <-.->|"Multihop eBGP vpn-ipv4 (Direct PE-PE)"| PE2
```

- **Carrier Supporting Carrier (CSC):** Backbone Carrier provides MPLS L3 transport to a Customer Carrier (ISP or L3VPN provider). Customer Carrier's CSC-CE exchanges **labeled IPv4 (`label-ipv4`)** with Backbone's CSC-PE (SR OS supports BGP `label-ipv4` on the CSC-PE↔CSC-CE link), creating a 3-label data plane stack (`Backbone Transport | Backbone CSC-VPN | Customer Carrier Transport/VPN`).

!!! warning "High-Yield 4A0-106 Exam Traps"
    1. **OSPF Sham-Link Purpose:** Intra-area backdoor links ALWAYS beat OSPF Superbackbone Type 3 routes — a **Sham-Link** makes the MPLS core appear intra-area so OSPF metric controls path selection.
    2. **OSPF Domain-ID Mismatch:** Matching Domain-ID produces Type 3 Summary LSAs; mismatched Domain-ID produces Type 5 External LSAs.
    3. **Extranet `vrf-import` Logical OR:** Always use **separate entries** per RT in `vrf-import`; a single multi-member community list is a logical AND.
    4. **Model C `advertise-inactive true`:** Mandatory on ASBRs because IGP beats `bgp-label` in the RTM for local PE `/32` addresses.
    5. **Unique RDs per PE in RR Topologies:** If two dual-homed PEs advertise the same prefix with the *same RD* to a Route Reflector, the RR only reflects 1 best path (breaks fast failover/ECMP); use **per-PE unique RDs**.

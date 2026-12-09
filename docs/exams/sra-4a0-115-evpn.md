# EVPN Services (4A0-115)

!!! info "SRA Written Guide"
    Covers all 6 modules: EVPN architecture & 5 BGP Route Types, EVPN for E-LAN (EVPN-MPLS & EVPN-VXLAN), EVPN for L3 Services (IRB, Symmetric vs Asymmetric IRB, Route Type 5 IP Prefix), Multi-Homing (ESI, Single-Active vs All-Active, DF Election, Aliasing, Split-Horizon, Mass Withdrawal), EVPN for E-LINE (VPWS), and Interworking with Traditional MPLS (VPLS/VPRN).

---

## 1. EVPN Architecture & The 5 BGP Route Types (AFI 25 / SAFI 70)

- **Why EVPN Replaces Traditional VPLS:** Moves remote MAC learning from data-plane flood-and-learn to the **MP-BGP control plane**, enabling native **All-Active Multi-Homing**, ARP/ND suppression (`proxy-arp`/`proxy-nd`), unified L2+L3 services (MPLS & VXLAN), and zero manual mesh SDPs.

| Route Type | Name | Key Fields | Primary Purpose |
|---|---|---|---|
| **Type 1** | **Ethernet Auto-Discovery (A-D)** | `per-ES` (ESI + MPLS ESI label) & `per-EVI` (ESI + Eth-Tag + service label) | **Aliasing** (ECMP across all-active PEs), **Mass Withdrawal** (fast failover without per-MAC withdraws), **Split-Horizon** label, and **EVPN-VPWS** signaling |
| **Type 2** | **MAC / IP Advertisement** | MAC, optional IP, ESI, MPLS/VXLAN label, Mobility ext-comm | Control-plane host MAC learning, Proxy-ARP/ND population, MAC Mobility (`seq#`), and Asymmetric/Symmetric IRB host routing |
| **Type 3** | **Inclusive Multicast Ethernet Tag (IMET)** | Originating PE IP, Eth-Tag, PMSI Tunnel Attribute (IR / P2MP) | Auto-discovers member PEs and builds the **BUM** flooding tree (Ingress Replication or P2MP) |
| **Type 4** | **Ethernet Segment (ES)** | ESI, Originating Router IP, ES-Import RT | Discovers peers sharing the same multi-homed ESI and drives **Designated Forwarder (DF) Election** |
| **Type 5** | **IP Prefix Route** | IP Prefix/Len, GW IP, ESI, Router MAC, L3 Label/VNI | Pure **L3 subnet routing** decoupled from L2 MACs (EVPN-L3VPN / Interface-less & Interface-ful IP-VRF) |

## 2. EVPN for E-LAN (EVPN-MPLS vs EVPN-VXLAN)

- **EVPN-MPLS:** Auto-binds over LDP, RSVP-TE, or Segment Routing (`auto-bind-tunnel`). Uses separate unicast & BUM labels (`ingress-replication-bum-label`).
- **EVPN-VXLAN:** Encapsulates L2 frames inside UDP `4789` with 24-bit **VNI** across pure IP fabrics; supports Assisted Replication (AR) for scalable BUM handling.
- **MAC Mobility & Duplication Detection:** When a MAC moves to a new PE, the new PE increments the **Sequence Number** in the MAC Mobility Extended Community (higher seq# wins). Rapid flapping triggers `mac-duplication` protection (black-holes/freezes offending MAC).
- **Proxy-ARP / Proxy-ND:** PEs cache IP↔MAC bindings from received Route Type 2 updates and answer local CE ARP/ND requests locally, dramatically cutting core BUM flooding.

## 3. EVPN for L3 Services: IRB & Route Type 5 (IP Prefix)

```mermaid
flowchart LR
    H1["Host A (Subnet 10.1.1.0/24)"] --> PE1["PE1 (L2 VPLS-100 -> IRB -> L3 VPRN-500)"]
    PE1 -->|"Symmetric IRB: L3 VNI / RT-5 or RT-2 with L3 Label + Router MAC"| PE2["PE2 (L3 VPRN-500 -> IRB -> L2 VPLS-200)"]
    PE2 --> H2["Host B (Subnet 10.2.2.0/24)"]
```

- **Asymmetric IRB:** Ingress PE performs L2 + L3 lookup into destination subnet's L2 bridge domain (requires **every PE** to instantiate **every** customer VLAN/BD).
- **Symmetric IRB (Recommended / Scalable):** Ingress PE routes from source BD into **IP-VRF (VPRN)**, forwards over a shared L3 transit tunnel/VNI (using Router MAC + L3 label/VNI), and egress PE routes into destination BD — PEs only instantiate locally attached VLANs.
- **EVPN Route Type 5 Models:**
  - **Interface-less (IP-VRF-to-IP-VRF):** Direct L3 VPRN peering via RT-5 + L3 VNI/Label + Router MAC (no intermediate SBD/IRB needed).
  - **Interface-ful (with SBD / IRB):** Uses Gateway IP or ESI overlay index resolved via RT-2 / RT-1.

## 4. Multi-Homing in EVPN (Highest Exam Weight)

- **ESI (Ethernet Segment Identifier — 10 bytes):** Unique non-zero ID shared across multi-homed PEs (`00:...` = single-homed).
- **Single-Active vs All-Active:**
  - **Single-Active:** Only the elected **DF** forwards unicast & BUM for the ES (no LAG required on CE).
  - **All-Active:** Both PEs forward unicast via CE LAG; **only the DF forwards BUM traffic** down to the CE.
- **4 Mandatory Multi-Homing Mechanics:**
  1. **DF Election (via RT-4):** Default `Modulus` (`V mod N` where `N` = PEs on ES) or **HRW (Highest Random Weight)** (minimizes disruption when a PE joins/leaves) or **Preference-based** (explicit admin preference).
  2. **Split-Horizon (via RT-1 per-ES ESI Label):** Prevents BUM traffic sourced by CE → PE1 → PE2 from looping back down to the same CE. *(In EVPN-MPLS, PE1 pushes the **ESI Label** at bottom of stack; PE2 sees its own ES and drops it. In EVPN-VXLAN, local-bias checks source VTEP IP.)*
  3. **Aliasing (via RT-1 per-EVI):** Allows remote PEs to load-balance unicast to PE1 AND PE2 even if only PE1 advertised Host MAC via RT-2.
  4. **Mass Withdrawal (via RT-1 per-ES withdraw):** If PE1's link to CE fails, PE1 withdraws **one** RT-1 per-ES route → remote PEs instantly invalidate all thousands of MACs on that ESI.

## 5. EVPN-VPWS (E-LINE) & Interworking with Traditional MPLS

- **EVPN-VPWS (RFC 8214):** Point-to-point L2 circuit using **only Route Type 1 (per-EVI)** — zero MAC learning, zero RT-2/RT-3. Matches endpoints using `local-attachment-circuit` and `remote-attachment-circuit` **Ethernet Tag IDs**; natively supports All-Active Multi-Homing.
- **EVPN ↔ Traditional MPLS Interworking:**
  - **EVPN-MPLS ↔ T-LDP VPLS:** Gateway/Border PE runs both `bgp-evpn mpls` and `spoke-sdp`/`mesh-sdp` inside the same VPLS (requires split-horizon/loop avoidance if dual-homed via PBB-EVPN or I-ES).
  - **EVPN RT-5 ↔ IP-VPN (`vpn-ipv4`):** Border PE imports/exports between `bgp-evpn` and `bgp-ipvpn` inside the same VPRN VRF.

!!! warning "High-Yield 4A0-115 Exam Traps"
    1. **RT-1 per-ES vs RT-1 per-EVI:** **per-ES** carries the **Split-Horizon ESI label** and triggers **Mass Withdrawal**; **per-EVI** enables **Aliasing** and signals **EVPN-VPWS**.
    2. **All-Active BUM Rule:** Even in All-Active mode, **ONLY the Designated Forwarder (DF)** forwards BUM traffic toward the CE (unicast is load-balanced by both PEs).
    3. **Split-Horizon Differs in MPLS vs VXLAN:** EVPN-MPLS uses an explicit bottom-of-stack **ESI Label**; EVPN-VXLAN uses **Local Bias** (filtering by source VTEP IP).
    4. **HRW vs Modulus DF Election:** HRW prevents unnecessary DF reshuffling across unaffected EVIs when a PE joins or fails.
    5. **EVPN-VPWS Uses Only Route Type 1:** No MAC learning, no FDB, no RT-2/RT-3 — endpoints match via local/remote Attachment Circuit Eth-Tag IDs.

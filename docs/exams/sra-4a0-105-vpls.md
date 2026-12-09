# Virtual Private LAN Services — VPLS (4A0-105)

!!! info "SRA Written Guide"
    Covers all 6 modules: Service fundamentals, VPLS architecture & signaling (LDP-VPLS, BGP-AD, BGP-VPLS), VPLS features (FDB limits, watermarks, discard-unknown, MAC move, MAC protect, R-VPLS), loop avoidance (split-horizon, RSTP, m-VPLS), redundancy (MC-LAG, Active/Standby PWs, T-LDP MAC Flush), and large-scale deployments (H-VPLS & PBB IEEE 802.1ah).

---

## 1. VPLS Architecture & Control-Plane Signaling Comparison

| Signaling Model | Discovery | PW Label Signaling | SDP Requirement | Critical SR OS Detail |
|---|---|---|---|---|
| **LDP-VPLS (FEC 128)** | Manual (`mesh-sdp` per peer) | T-LDP | Manual `signaling tldp` SDPs | Implicit mesh split-horizon across all `mesh-sdp` bindings |
| **BGP-AD (RFC 6074, FEC 129)** | **Automatic** via MP-BGP (`l2-vpn`) | T-LDP (AGI = `vpls-id`, SAII/TAII = `vsi-id`) | Auto LDP SDPs (or manual via `provisioned-sdp use`) | Requires `pw-template` with `split-horizon-group name "mesh"` + link-layer LDP for auto-SDPs |
| **BGP-VPLS (RFC 4761)** | **Automatic** via MP-BGP (`l2-vpn`) | **MP-BGP** (Label Blocks via `ve-id` & `ve-block-offset`) | Manual `signaling bgp` SDPs (or auto-SDP) | Cannot reuse `tldp` SDPs; remote PE with 0 active SAPs sets `D`-bit (`PWPeerFaultStatusBits`) |

- **Split-Horizon Rule:** Frames arriving on a `mesh-sdp` are NEVER flooded to another `mesh-sdp`, but ARE flooded to SAPs and `spoke-sdp`s. Frames arriving on a `spoke-sdp` ARE flooded to SAPs, `mesh-sdp`s, and other `spoke-sdp`s (unless in the same explicit `split-horizon-group`).

## 2. FDB Management, Security & Routed VPLS

- **Aging Timers:** `local-age` (default `300s`, min `60s`) for SAP-learned MACs; `remote-age` (default `900s`, min `60s`) for SDP-learned MACs.
- **Table Limits & Watermarks:** `fdb table size <n>` caps MACs; `high-wmark` / `low-wmark` are **percentages** of `size`. `discard-unknown true` drops unknown unicast instead of flooding (breaks unlearned traffic if FDB is full or `learning false`).
- **MAC Move:** Detects loops when a MAC flaps across SAPs/spokes (`move-frequency` in 5s window). Hierarchy: `primary` (never blocked) → `secondary` → `tertiary` (default; blocked first). Defaults: `retry-timeout 10s`, `number-retries 3`.
- **MAC Protection:** `mac-protect mac <addr>` whitelists remote MACs; `auto-learn-mac-protect` locks SAP-learned MACs against spoofing; `discard-unprotected-dest-mac` drops frames destined to **known** unprotected FDB entries (after an FDB flush, packet #1 floods as unknown unicast and populates the unprotected entry; packets #2+ are dropped).
- **Routed VPLS (R-VPLS):** Enables `routed-vpls {}` on a named VPLS so an IES or VPRN L3 interface binds to the entire L2 broadcast domain (`ies ... interface ... vpls "<name>"`).

## 3. Loop Avoidance & Resiliency Techniques

| Mechanism | MDU Requirement | How It Prevents Loops / Fails Over | Key Exam Caveat |
|---|---|---|---|
| **m-VPLS (RSTP)** | Ethernet-only MDU | Single Management VPLS runs RSTP and blocks/forwards redundant SAPs for all VLANs in `managed-vlan-list` | Lowering `stp path-cost` below default (`10`) shifts active path for m-VPLS + all managed u-VPLSs |
| **MC-LAG** | LACP-only MDU (zero IP/MPLS/STP) | Two PEs emulate a single LACP partner via multi-chassis peering | `lacp-key`, `system-id`, `system-priority` MUST match identically on both PEs |
| **Active/Standby PWs** | IP/MPLS MDU (OSPF + MPLS + T-LDP) | MDU groups 2 `spoke-sdp`s in a VPLS `endpoint`; LDP PW status bits signal active vs standby | Aggregation PEs MUST enable `mac-flush tldp { propagate true; send-on-failure true }` or remote PEs black-hole traffic on stale FDBs |

- **Two T-LDP MAC Flush Types:**
  - `flush-all-but-mine` (default on PW activation): Tells remote PEs *"flush all MACs for this VPLS EXCEPT those learned on the PW carrying this message"*.
  - `flush-all-from-me` (`send-on-failure`): Tells remote PEs *"flush all MACs previously learned from me"* (used when a local SAP/spoke fails).

## 4. Scaling: H-VPLS vs Provider Backbone Bridging (PBB — IEEE 802.1ah)

```mermaid
flowchart LR
    CE1["CE1 (C-MAC)"] --> PE1["MDU / PE1 (I-VPLS + B-VPLS: adds B-MAC + I-SID)"]
    PE1 -->|"Spoke-SDP (B-VPLS only, MTU >= 1532)"| PE3["Agg PE3 (B-VPLS ONLY: learns B-MACs, 0 C-MACs)"]
    PE3 <-->|"Core Mesh-SDPs (B-VPLS)"| PE2["Remote Edge PE2 (I-VPLS + B-VPLS)"]
    PE2 --> CE2["CE2 (C-MAC)"]
```

- **H-VPLS:** Connects access MDUs to an aggregation PE via a `spoke-sdp` (reducing core full-mesh size), **but causes 1:1 customer MAC explosion** on the aggregation PE (PE3 stores every C-MAC of every customer).
- **PBB (MAC-in-MAC):** Separates customer domain (**I-VPLS**, C-MACs, mapped via 24-bit `isid`) from backbone domain (**B-VPLS**, PE `source-bmac`). Aggregation/core routers run **B-VPLS only** and learn ONLY PE B-MACs.
- **PBB MTU Rule:** Adds **18 bytes** (12B B-DA/B-SA + 6B I-TAG) → B-VPLS `service-mtu` MUST be at least **`1532`** for a default `1514`-byte I-VPLS.

!!! warning "High-Yield 4A0-105 Exam Traps"
    1. **PW-Template Needs Explicit Split-Horizon Group:** BGP-VPLS and BGP-AD auto-created PWs act like spoke-SDPs unless `split-horizon-group name "mesh"` is configured in `pw-template`.
    2. **T-LDP MAC Flush Propagation:** With Active/Standby PWs, `mac-flush tldp propagate true` on aggregation PEs is mandatory so remote core PEs clear stale FDB entries immediately.
    3. **`flush-all-but-mine` vs `flush-all-from-me`:** Know which message triggers on link restoration/PW switchover (`flush-all-but-mine`) vs link failure (`flush-all-from-me`).
    4. **PBB Eliminates Core MAC Explosion (+18B MTU):** Core/aggregation routers never configure I-VPLS and never learn C-MACs; B-VPLS `service-mtu` must be >= `1532`.

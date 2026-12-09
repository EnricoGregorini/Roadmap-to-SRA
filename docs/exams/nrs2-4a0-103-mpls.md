# MultiProtocol Label Switching — MPLS (4A0-103)

!!! info "NRS II Core Guide"
    Covers all 6 modules: MPLS architecture & label stack, LSR roles & PHP, LDP operation & label modes, RSVP-TE signaling, CSPF Traffic Engineering constraints (admin groups, TE metric, bandwidth, priorities), and MPLS Resiliency (Secondary/Standby, FRR Facility & One-to-One, SRLG).

---

## 1. MPLS Architecture, Shim Header & LSR Roles

- **32-bit MPLS Shim Header:** `Label (20 bits)` | `TC / EXP (3 bits — QoS)` | `S (1 bit — Bottom of Stack)` | `TTL (8 bits)`. Placed between L2 header and L3 payload ("Layer 2.5").
- **Reserved Labels (0–15):** `0` = IPv4 Explicit Null (preserves EXP to egress), `2` = IPv6 Explicit Null, `3` = Implicit Null (requests **PHP** — Penultimate Hop Popping).
- **LSR Roles:** **iLER** (Ingress — pushes outer transport label), **LSR / Transit** (swaps outer label), **eLER** (Egress — pops label). **Nokia 7750 SR default:** PHP is **disabled** (`implicit-null-label` off by default) so eLER receives the transport label with its EXP bits intact.
- **Transport vs Service Labels:** Outer label = Transport LSP (LDP or RSVP-TE, swapped hop-by-hop). Inner label = Service/VC/VPN label (signaled end-to-end by T-LDP or MP-BGP, untouched by P routers).

## 2. Label Distribution Protocol (LDP)

| LDP Characteristic | SR OS Default Behavior |
|---|---|
| **Discovery & Transport** | Hello via **UDP 646** (`224.0.0.2`); Session via **TCP 646** (higher LSR-ID initiates TCP) |
| **FECs Originated** | **System `/32` loopback only** by default (use `export-policy` + `aggregate-prefix-match` for extra prefixes) |
| **Label Distribution Mode** | **Downstream Unsolicited (DU)** — advertises labels without waiting for requests |
| **Label Retention Mode** | **Liberal** — keeps labels from all peers for fast IGP failover |
| **LSP Control Mode** | **Ordered** — only advertises a label if it is egress or already received a downstream label |
| **Targeted LDP (T-LDP)** | Unicast UDP 646 / TCP 646 between non-adjacent PEs for service VC label signaling |

## 3. RSVP-TE Signaling & LSP Operations

- **Protocol:** IP Protocol `46`. Soft-state protocol requiring periodic `Path` / `Resv` refreshes (default 30s; optimized with `refresh-reduction`).
- **Path Setup Flow:** iLER sends `Path` downstream (carries ERO, Label Request, Session Attribute, Sender Tspec) → eLER allocates label and sends `Resv` upstream (carries Label, RRO, Filter Spec) → LSP comes Up.
- **Make-Before-Break (MBB):** Uses **Shared Explicit (SE)** reservation style so a newly re-optimized path shares bandwidth reservation with the old path before switching traffic (zero packet loss).

```mermaid
flowchart LR
    iLER["PE1 (iLER)"] -->|"PATH (ERO, Label Req)"| P1["P1 (LSR)"]
    P1 -->|"PATH"| eLER["PE2 (eLER)"]
    eLER -->|"RESV (Label L2, RRO)"| P1
    P1 -->|"RESV (Label L1, RRO)"| iLER
```

## 4. Traffic Engineering (CSPF) & Constraints

- **Prerequisite:** Enable `traffic-engineering true` in OSPF (Type 10 Opaque LSA) or IS-IS (Wide Metrics TLV 22/135) to populate the **TE Database (TED)**.
- **4 Steering Tools:**
  1. **Strict / Loose Explicit Paths:** Strict hop = must be directly adjacent; empty path = fully loose (CSPF decides).
  2. **TE Metric (`metric-type te`):** Overrides IGP cost for CSPF computation.
  3. **Admin Groups (Link Coloring):** 32-bit bitmask (`0..31`); `include-admin-group` (OR), `include-admin-group-all` (AND), `exclude-admin-group`. Same name/value must exist across all routers.
  4. **Bandwidth & Preemption:** `setup-priority` / `hold-priority` (`0` = highest, `7` = lowest; default `7/0`). Preemption occurs ONLY if new LSP's `setup-priority` is numerically **lower** than existing LSP's `hold-priority`.
- **Tunnel Table Preference (SR OS default):** `RSVP (7)` beats `SR-TE (8)` beats `LDP (9)` beats `SR-ISIS (11)` beats `BGP (12)`.

## 5. MPLS Resiliency: Secondary Paths, FRR & SRLG

| Protection Mechanism | Trigger & Recovery Point | Switchover Speed | Core Scaling |
|---|---|---|---|
| **Secondary (Non-Standby)** | Head-end signals backup only after primary fails | Slow (head-end signaling) | Low state |
| **Secondary (Hot Standby)** | Pre-signaled end-to-end backup path | Medium (head-end propagation) | 2× LSP state |
| **FRR One-to-One (Detour)** | Local **PLR** switches into per-LSP detour to **MP** | **<50 ms** (local) | High state (per-LSP detour) |
| **FRR Facility (Bypass)** | Local **PLR** pushes **bypass label** on top of protected LSP (label stacking) | **<50 ms** (local) | **Best scaling** (1 bypass protects many LSPs) |

- **SRLG (Shared Risk Link Group):** Prevents backup/bypass paths from sharing physical fate (e.g., same fiber duct). `srlg-frr strict` refuses to establish a bypass if no SRLG-disjoint path exists.

!!! warning "High-Yield 4A0-103 Exam Traps"
    1. **LDP Uses DU + Liberal + Ordered Control:** And originates a FEC for the **System `/32` only** by default.
    2. **Nokia Disables PHP by Default:** eLER receives a regular label (preserving MPLS EXP bits) unless `implicit-null-label` is explicitly enabled.
    3. **Tunnel Table Preference:** **RSVP (7)** beats **LDP (9)** when both exist to the same far-end system IP.
    4. **Facility vs One-to-One FRR:** Facility uses **label stacking** (one shared bypass tunnel); One-to-One creates a dedicated detour LSP per protected LSP.
    5. **Preemption Rule:** Setup priority must be strictly **numerically lower** than existing hold priority (0 is best, 7 is worst).

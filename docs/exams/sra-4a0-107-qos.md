# Quality of Service — QoS (4A0-107)

!!! info "SRA Written Guide"
    Covers all 5 modules: QoS architecture & 8 Forwarding Classes, Traffic Classification & Re-Classification (SAP & Network), Queues & Policers (CIR/PIR, CBS/MBS, drop-tail, WRED, priority vs profile mode, color-blind vs color-aware, queue-groups), Hierarchical Bandwidth Allocation (CFHP, H-QoS, Egress Port Scheduling, `otw` overhead), and Marking/Remarking (`remark-trusted` vs `tos-marking-state`).

---

## 1. SR OS 4-Step QoS Pipeline & Forwarding Classes

1. **Classification:** Maps incoming packet headers (DSCP, dot1p, MPLS EXP, IP/MAC criteria) to 1 of **8 Forwarding Classes (FCs)** + **Priority** (`high`/`low`) or **Profile** (`in`/`out`).
2. **Queuing / Policing:** Buffers/shapes (`queue`) or meters/drops (`policer`) using token buckets (CIR/PIR, CBS/MBS).
3. **Scheduling:** Determines dequeue order (Default 2-pass scheduler, CFHP arbiters, H-QoS schedulers, Egress Port Scheduler).
4. **Marking / Remarking:** Translates internal FC + Profile back into external header bits (`dot1p`, `DSCP`, `MPLS EXP`) on egress.

| Default FC Priority Order | FC Name | Default Type | Default Network MPLS EXP (In / Out) |
|---|---|---|---|
| **High (Network)** | `nc`, `h1` | Expedited | `nc` = 7 / 6 · `h1` = 6 / 6 |
| **Expedited (Real-Time)** | `ef`, `h2` | Expedited | `ef` = 5 / 5 · `h2` = 4 / 4 |
| **Assured / Best-Effort** | `l1`, `af`, `l2`, `be` | Best-Effort | `l1` = 3 / 3 · `af` = 3 / 2 · `l2` = 1 / 1 · `be` = 0 / 0 |

## 2. Classification, Queues & Policers Mechanics

- **Default Policies:**
  - `sap-ingress "default"`: `be` / `low` priority, Queue `1` (unicast) + Queue `11` (multipoint), `cir 0` → all forwarded traffic leaves **out-of-profile**.
  - `sap-egress "default"`: single Queue `1`.
- **Priority Mode vs Profile Mode Queues:**
  - **Priority Mode (default on SAP-ingress):** Queue `CIR` decides output profile (`in` vs `out`); `drop-tail low` (default 10% reduction = 90% MBS) checks **packet priority** (`low` vs `high`).
  - **Profile Mode (`queue-mode profile`):** Pre-assigned FC sub-class `profile in`/`out` **overrides CIR**. Undefined profile falls back to CIR AND can still access high-priority buffer space.
- **SAP-Ingress Policers (`stat-mode` & HPO):**
  - Default `stat-mode minimal` (no split). Use `offered-priority-cir` (color-blind) or `offered-profile-cir` (color-aware).
  - **CRITICAL DIFFERENCE:** Even in **color-aware** mode (`profile in`), a **SAP-ingress policer ALWAYS checks packet priority** (NOT profile) for `high-prio-only` PIR-bucket access.
- **Buffer Management & WRED:** `CBS` (committed buffer reserved for the queue from shared buffer pool), `MBS` (maximum buffer depth). **Slope Policies (WRED)** drop packets probabilistically before tail-drop using `high` (in-profile) and `low` (out-of-profile) slopes (`start-avg`, `max-avg`, `max-prob`).
- **Queue Groups:** Conserve per-SAP hardware queues via `queue-group-templates` instantiated on access/network ports + policy-based redirection (`queue-group-queue`). **Caveat:** Queue-group queues default to **best-effort** (NOT `auto-expedited`) — set `queue-type expedited` explicitly.

## 3. Scheduling: Default 2-Pass, CFHP, H-QoS & Port Scheduler

```mermaid
flowchart LR
    P1["Pass 1: Within-CIR (Expedited -> Best-Effort)"] --> P2["Pass 2: Above-CIR (Expedited -> Best-Effort)"]
```

- **Default 2-Pass Scheduler:** ANY queue in Pass 1 (`Within-CIR`, even Best-Effort with `cir max`) strictly preempts ANY queue in Pass 2 (`Above-CIR`, even `auto-expedited` with `cir 0`).

| Feature | Controls | Priority / Weight Model | Oversubscription Behavior |
|---|---|---|---|
| **CFHP (`policer-control-policy`)** | **Policers ONLY** (`root` → `tier 1` → `tier 2` arbiters; rates in **kbps**) | `level` (1–8) + `weight` (siblings); tracks **FIR** vs operational **PIR** | **Root arbiter actively drops** unfair/excess packets immediately when idle siblings resume |
| **H-QoS (`scheduler-policy`)** | **Queues + H-QoS-manageable Policers** (`policers-hqos-manageable true`) | Separate `cir-level`/`cir-weight` (Pass 1) and `level`/`weight` (Pass 2) | **Allows transient excess through** until the next rate recalculation interval |
| **Egress Port Scheduler** | H-QoS `root`, standalone queues & policers on a physical egress port | `port-parent` (`level`, `weight`, `cir-level`, `cir-weight`) | Unparented items become lowest-priority **orphans**. Accounts **on-the-wire (`otw`)** frame overhead (~102%) |

## 4. Network Marking, Remarking & Interface Trust State

| Ingress Network Interface `tos-marking-state` | Egress Network Policy `remark-trusted` | Transit P Router Action |
|---|---|---|
| `trusted` *(default)* | Disabled *(default)* | **Preserves** incoming MPLS EXP / DSCP |
| `trusted` *(default)* | **Enabled** | **Remarks** egress EXP / DSCP per egress network policy |
| **`untrusted`** | Disabled OR Enabled | **ALWAYS remarks** egress EXP / DSCP per egress network policy |

!!! warning "High-Yield 4A0-107 Exam Traps"
    1. **Profile-Mode Queue vs Color-Aware SAP-Ingress Policer:** With `100%` high-priority reservation, `profile in` + `low` priority sees **0 drops** in a profile-mode queue, but **100% drops** in a SAP-ingress policer.
    2. **Within-CIR Always Preempts Expedited Above-CIR:** Setting `cir max` on BE queues puts them ahead of expedited queues with `cir 0`.
    3. **CFHP vs H-QoS Oversubscription:** CFHP drops excess immediately at the root arbiter; H-QoS corrects at the next rate recalculation interval.
    4. **Port Scheduler `otw` Overhead:** Port-parented rates include L1/L2 frame overhead (~102%), making a 40 Mbps port-scheduler cap tighter (~39.2 Mbps payload) than a 40 Mbps H-QoS root cap.
    5. **Remarking Formula:** Egress network policy remarks if **EITHER** `remark-trusted` is enabled **OR** ingress interface is `tos-marking-state untrusted`.

# IS-IS Routing Protocol (4A0-112)

!!! info "NRS II Core Guide"
    Covers Link-State routing, ISO/NSAP addressing (NET), IS-IS Levels (L1/L2/L1-L2), DIS vs OSPF DR, PDU & TLV structure, wide metrics, multi-area design, route leaking & summarization, overload bit, LFA/IP-FRR, and IPv6 (Native vs Multi-Topology).

---

## 1. IS-IS Architecture & NSAP / NET Addressing

- **Layer 2 Encapsulation:** Runs directly over L2 (CLNP/ISO, not IP), making it inherently protocol-independent (carries IPv4, IPv6, and TE via extensible **TLVs**).
- **NET (Network Entity Title) Format:** `<AFI + Area ID> . <System ID (6 bytes)> . <NSEL = 00>` (e.g., `49.0001.0100.1001.0001.00`).
  - `49`: Private AFI (equivalent to RFC 1918).
  - **Area Boundary = ON THE LINK** between routers (unlike OSPF where ABR sits on the boundary). Every router belongs to a single area (up to 3 `area-address` values during area migration).
  - **System ID:** Must be unique across the entire IS-IS domain (SR OS derives it automatically from System IP if not specified).

## 2. IS-IS Levels & Adjacency Rules

| Router Level | Adjacency Rules | LSDB Held | Default Forwarding Behavior |
|---|---|---|---|
| **L1 (Intra-Area)** | Forms L1 adjacency **only** with L1 or L1/L2 in the **same Area ID** | L1 LSDB only | Routes inter-area traffic to nearest L1/L2 router setting the **ATT (Attached) bit** |
| **L2 (Backbone)** | Forms L2 adjacency with L2 or L1/L2 in **same or different areas** | L2 LSDB only | Contiguous L2 backbone interconnects all L1 areas |
| **L1/L2 (Area Border)** | L1 in same area; L2 in same/different area | Both L1 and L2 LSDBs | Automatically leaks **L1 → L2**; does **NOT** leak L2 → L1 by default (sets ATT bit instead) |

```mermaid
flowchart LR
    L1A["Area 49.0001: L1 Router"] <-->|"L1 Adjacency (Same Area)"| L12A["Area 49.0001: L1/L2 (ATT=1)"]
    L12A <-->|"L2 Adjacency (Backbone)"| L12B["Area 49.0002: L1/L2 (ATT=1)"]
    L12B <-->|"L1 Adjacency (Same Area)"| L1B["Area 49.0002: L1 Router"]
```

## 3. PDUs, DIS vs OSPF DR & Metrics

- **4 PDU Types:** `IIH` (IS-IS Hello — padded to MTU on broadcast), `LSP` (Link State PDU), `CSNP` (Complete Sequence Number PDU — full LSDB summary), `PSNP` (Partial Sequence Number PDU — request/ack specific LSPs).
- **DIS (Designated Intermediate System) vs OSPF DR:**
  - Highest priority (`0–127`, default `64`; `priority 0` CAN still become DIS if no higher priority exists), tie-breaker **highest SNPA (MAC address)**.
  - **Preemptive.** No Backup DIS (no BDR). Generates Pseudonode LSP (`SystemID.01-00`) and sends periodic **CSNPs every 10s** on broadcast links for synchronization.
  - All routers form full adjacencies with **every** neighbor on a broadcast LAN (not just DIS).
- **Metrics:** Default SR OS interface metric = **`10`** regardless of link speed.
  - **Narrow metrics** (legacy): max `63` per link / `1023` total path.
  - **Wide metrics** (`level-wide-metrics`, required for MPLS TE & IPv6): 24-bit per-link metric (`16,777,215`) using TLVs `22` (Extended IS Reachability) and `135` (Extended IP Reachability).

## 4. Multi-Area Route Leaking, Summarization & Overload Bit

- **L2 → L1 Route Leaking:** Solves suboptimal exit routing in L1 areas (when multiple L1/L2 routers exist, L1 otherwise picks the closest ATT-bit router blindly). Configure an `export-policy` matching `from level 2` → `to level 1`; leaked prefixes are marked with the **Up/Down bit = 1** so other L1/L2 routers never re-advertise them back into L2 (loop prevention).
- **Summarization:** `summary-address <prefix/mask> level-capability 1/2` (summarizes L1→L2 or L2→L1).
- **Overload Bit (`overload`):** Tells other routers *"do not transit traffic through me"* (still reaches my directly attached prefixes). Crucial during router boot (`overload-on-boot`) until BGP converges.

## 5. IPv6 in IS-IS (Native vs Multi-Topology) & LFA/IP-FRR

- **Native Mode (`ipv6-routing native`):** Single SPF tree shared by IPv4 and IPv6 (every link in the domain MUST support both IPv4 & IPv6 or black-holing occurs). Uses TLV `236` (IPv6 Reachability).
- **Multi-Topology (`ipv6-routing mt` + `multi-topology ipv6-unicast true`):** Separate SPF tree (MT-ID `2`) for IPv6 using TLV `222` & `237` — safe for incongruent IPv4/IPv6 topologies.
- **LFA / IP-FRR:** `isis 0 loopfree-alternate` + `router "Base" ip-fast-reroute true`.

!!! warning "High-Yield 4A0-112 Exam Traps"
    1. **DIS Is Preemptive & Has No BDR:** Unlike OSPF DR, a higher-priority router preempts the current DIS, and tie-breaker is highest **MAC (SNPA)** — not System ID.
    2. **Default Metric = 10 on Every Link:** IS-IS does NOT scale metric by interface bandwidth automatically.
    3. **Up/Down Bit Prevents L2→L1→L2 Loops:** Routes leaked down from L2 to L1 carry Up/Down bit = 1 so no other L1/L2 router reflects them back into L2.
    4. **Area Boundary Is on the Link:** L2 adjacencies form across different Area IDs; L1 adjacencies require identical Area IDs.
    5. **Native IPv6 Requires Congruent Topology:** Use Multi-Topology (`ipv6-routing mt`) whenever some links are IPv4-only.

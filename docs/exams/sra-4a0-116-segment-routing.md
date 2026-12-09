# Segment Routing (4A0-116)

!!! info "SRA Written Guide"
    Covers all 6 modules: Segment Routing architecture & SID taxonomy, SR-ISIS & SR-OSPF operation (SRGB/SRLB), SR-TE tunnels & constraints, SR-TE with PCE (PCEP & BGP-LS), Segment Routing Fast Reroute (TI-LFA), and Flexible Algorithms (Flex-Algo).

---

## 1. Segment Routing Architecture & SID Taxonomy

- **Core Idea (Source Routing):** The ingress head-end encodes the desired path as an ordered stack of **Segment Identifiers (SIDs)** (MPLS labels in SR-MPLS). Core transit routers maintain **zero per-LSP state** — no LDP, no RSVP signaling.
- **SRGB vs SRLB:**
  - **SRGB (Segment Routing Global Block):** Label range reserved for global Prefix/Node/Anycast SIDs (`Label = SRGB_start + SID_index`). Keep SRGB identical across all nodes.
  - **SRLB (Segment Routing Local Block):** Label range reserved for static local SIDs (e.g., static Adjacency SIDs or Binding SIDs).

| SID Type | Scope | Advertised By | Forwarding Semantics |
|---|---|---|---|
| **Prefix SID** | Global (SRGB) | IGP (IS-IS TLV 135 / OSPF Ext Prefix) | ECMP shortest path to a prefix |
| **Node SID** | Global (SRGB) | IGP (`N-flag = 1`, `/32` loopback) | ECMP shortest path to a specific router |
| **Adjacency SID** | Local (dynamic or SRLB) | IGP (per link) | Strict hop across one specific link (no ECMP) |
| **Anycast SID** | Global (SRGB) | Multiple routers sharing same loopback + index | Routes to the nearest node in the anycast group |
| **Binding SID (BSID)** | Local (SRLB / dynamic) | Head-end / PCE | Represents an entire SR-TE policy/path (keeps label stack shallow) |

## 2. Basic SR-MPLS Operation (SR-ISIS & SR-OSPF)

- **MPLS Operations:** `PUSH` (impose SID stack at head-end), `CONTINUE` (swap same global label — or translate across mismatched SRGBs), `NEXT` (pop top SID when reaching target node/adjacency).
- **PHP & Explicit Null Flags:** `P-flag` (No-PHP: set `1` by default on SR OS so egress keeps label/EXP), `E-flag` (Explicit Null).
- **SR-LDP Interworking:** A **Mapping Server (SRMS)** advertises Prefix-SIDs on behalf of legacy LDP-only routers so SR and LDP domains interoperate seamlessly.

## 3. SR-TE Tunnels & PCE Integration (PCEP + BGP-LS)

- **SR-TE Policy Identifiers:** `<Head-end, Color, Endpoint>`. Traffic steering uses BGP **Color Extended Community** (automated steering) or static/policy binding.
- **Label Stack Compression:** Mixing Node SIDs (loose ECMP segments) and Adjacency SIDs (strict link hops) minimizes the **MSD (Maximum SID Depth)** required by hardware.
- **PCE Architecture:**
  - **BGP-LS (Link-State):** Feeds multi-area / multi-AS IGP topology + TE attributes up to the centralized PCE (NSP).
  - **PCEP (TCP 4189):** Bidirectional control channel between PCC (router) and PCE (`PCReq`/`PCRep`, `PCRpt` stateful reporting, `PCUpd` update, `PCInitiate` PCE-initiated LSPs).

```mermaid
flowchart TB
    PCE["Centralized PCE (Path Computation Element)"]
    PCE <-->|"PCEP (TCP 4189): PCRpt / PCUpd / PCInitiate"| PCC1["PE1 (PCC)"]
    R2["Core Router"] -->|"BGP-LS (Topology & TE DB)"| PCE
    PCC1 -->|"SR-TE SID Stack [Node-P2, Adj-P2-P3, Node-PE4]"| R2 --> PE4["PE4 (Endpoint)"]
```

## 4. Segment Routing Fast Reroute: TI-LFA

- **LFA vs RLFA vs TI-LFA:**
  - Classic **LFA**: simple backup next-hop, limited topology coverage (~60–80%).
  - **Remote LFA (RLFA)**: tunnels to a PQ-node (intersection of P-space and Q-space), fails when P-space and Q-space don't overlap.
  - **TI-LFA (Topology-Independent LFA):** Guarantees **100% single-link/node failure coverage** in any topology by computing the exact **post-convergence path** and encoding a minimal repair SID stack (typically 1–2 extra labels: Node SID to P-node + Adj SID to Q-node).
- **Zero Transient Loop Bounce:** Because the repair path *is* the post-convergence path, traffic never whipsaws when IGP finishes reconverging.

## 5. Flexible Algorithms (Flex-Algo — RFC 9350)

- Allows defining custom IGP SPF slices (**FAD — Flex-Algo Definition**, Algo IDs **`128–255`**; Algo `0` = standard IGP, Algo `1` = Strict SPF).
- **FAD Parameters:** Metric type (`IGP`, `TE`, or `Min Unidirectional Delay`), Calculation type (SPF), Constraints (`include-any`, `include-all`, `exclude-any` admin groups).
- Each participating router advertises its Algo-specific Prefix-SID (e.g., Algo 128 = low-latency slice avoiding red links). Only nodes advertising participation in Algo `K` are included in Algo `K`'s SPF.

!!! warning "High-Yield 4A0-116 Exam Traps"
    1. **TI-LFA Follows the Post-Convergence Path:** Gives 100% coverage using P-space / Q-space SIDs (unlike RLFA which requires P and Q spaces to intersect).
    2. **SR OS Requires `ip-fast-reroute true`** in addition to `ti-lfa` to program repair stacks into the FIB.
    3. **Flex-Algo IDs Are 128–255:** Algo `0` is default SPF; every router participating in Algo `K` computes its own constrained SPF and advertises an Algo-`K` Prefix-SID.
    4. **BGP-LS vs PCEP:** **BGP-LS** exports topology/TE state to the PCE; **PCEP (TCP 4189)** delegates/updates/initiates SR-TE LSPs on PCC routers.
    5. **Binding SID (BSID):** Compresses deep label stacks to respect hardware **MSD** limits and enables multi-domain stitching.

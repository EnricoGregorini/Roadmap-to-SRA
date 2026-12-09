# BGP for Internet Routing (4A0-102)

!!! info "SRA Written Guide"
    Covers all 6 modules: Inter-domain routing & BGP attributes, SR OS BGP implementation & path selection, advanced BGP routing policies (AS-Path regex, communities, MED, LP, aggregation), scaling iBGP (Route Reflectors & Confederations), and advanced BGP features (Best External, Add-Paths, Route Flap Damping, Prefix-Limit, BGP PIC / FRR, Graceful Restart, FlowSpec).

---

## 1. SR OS BGP Route Selection & Next-Hop Resolution

- **Eligibility First:** A BGP route is NEVER considered for best-path selection if its `NEXT_HOP` is unresolvable, its `AS_PATH` contains the local ASN (loop), or its `ORIGINATOR_ID`/`CLUSTER_LIST` matches local router/cluster.
- **SR OS Best-Path Tie-Breaker Order:**
  1. Highest **Local Preference** (default `100`; eBGP `None` = `100`)
  2. Lowest **AIGP metric + IGP cost**
  3. Shortest **AS_PATH** (AS_SET counts as 1; AS_CONFED_* segments count as **0**)
  4. Lowest **Origin** (`IGP < EGP < Incomplete`)
  5. Lowest **MED** (compared only across paths from the **same neighbor AS**, unless `always-compare-med` is enabled; missing MED = `0`)
  6. **eBGP** preferred over **iBGP**
  7. Lowest **IGP cost** to BGP Next-Hop (hot-potato routing)
  8. Lowest **Next-Hop type** (if equal)
  9. Lowest **BGP Router ID** (or `ORIGINATOR_ID` if reflected)
  10. Shortest **Cluster List** length
  11. Lowest **Peer IP address**

## 2. Routing Policy Mechanics: Regex, Communities & Aggregation

| Policy Tool | Purpose & Direction | Key SR OS / Exam Behavior |
|---|---|---|
| **Local Preference** | Steer **outbound** traffic from your AS (iBGP-wide) | Higher wins (default `100`). Applied on eBGP **import**. |
| **MED (`metric set`)** | Hint **inbound** preference across dual links to same neighbor AS | Lower wins (default `0`). Optional non-transitive; applied on eBGP **export**. |
| **AS-Path Prepending** | Discourage **inbound** traffic globally across multiple ASes | Prepend own ASN on eBGP **export** (`as-path-prepend`). |
| **AS-Path Regex** | Filter/match transit vs originated routes | `.* 65200 .*` (anywhere); `65200+` (originated by 65200 only, allowing prepends); `^$` (locally originated). |
| **Well-Known Communities** | Standard propagation control | `no-export` (do not send to eBGP peers); `no-advertise` (do not send to any BGP peer); `no-export-subconfed` (keep inside sub-AS). |
| **Aggregation** | Summarize prefixes (`aggregates aggregate <p>`) | Without `summary-only`, specifics remain and `ATOMIC_AGGREGATE` is NOT set. With `as-set`, preserves contributing ASNs as an unordered set (length = 1). |

## 3. Scaling iBGP: Route Reflectors vs Confederations

| Criterion | Route Reflection (RFC 4456) | BGP Confederations (RFC 5065) |
|---|---|---|
| **How It Scales** | Clusters with RR + clients (`cluster cluster-id`) | Splits AS into private **Member ASes** (sub-ASes) with intra-confed eBGP |
| **Client Migration** | **Zero** config needed on clients | Requires reconfiguring all routers into member ASes |
| **Loop Prevention** | `ORIGINATOR_ID` + `CLUSTER_LIST` | `AS_CONFED_SEQUENCE` / `AS_CONFED_SET` (stripped when exiting to external eBGP) |
| **Attribute Preservation** | Preserves LP, MED, NH | Preserves LP, MED, NH across intra-confed eBGP boundaries |
| **Best-Path Impact** | Can hide alternate paths (solve with `add-paths` + `advertise-external`) | Member-AS paths have length 0 in AS_PATH tie-breaker |

## 4. Advanced BGP Features & Resiliency

- **Best External (`advertise-external`):** Forces a secondary ASBR (whose best path is an iBGP path with higher LP) to still advertise its best **external** path to the RR/iBGP peers → eliminates ASBR→RR path hiding.
- **Add-Paths (`add-paths send <n>` / `receive`):** Allows an RR (or peer) to advertise up to `n` paths per prefix by attaching a 4-byte **Path Identifier** to each NLRI → eliminates RR→Client path hiding and enables BGP ECMP / PIC Edge.
- **BGP Fast Reroute / PIC (Prefix-Independent Convergence):** Pre-installs a backup next-hop in the FIB (`backup-path ipv4`) so failover time is independent of the number of prefixes (e.g., 1M routes switch in sub-second time when an edge link/ASBR fails).
- **Route Flap Damping (`damping`):** Penalizes unstable eBGP routes (+1000 per flap); suppresses when penalty >= `suppress` (`3000`), reuses when decayed <= `reuse` (`750`), half-life `15 min`, max-suppress `60 min`.
- **Prefix-Limit & Graceful Restart:** `prefix-limit` protects memory from route leaks (warning threshold + teardown or `log-only`); Graceful Restart preserves forwarding plane during CPM switchover (`End-of-RIB` marker).

!!! warning "High-Yield 4A0-102 Exam Traps"
    1. **`advertise-external` vs `add-paths`:** `advertise-external` exposes backup exits from **ASBR → RR**; `add-paths` propagates multiple paths from **RR → Client**.
    2. **MED Comparison Rule:** MED is only compared between paths from the **same neighboring AS** unless `always-compare-med` is configured.
    3. **Confederation Segments Count as Length 0:** `AS_CONFED_SEQUENCE` prevents loops inside the confederation without inflating `AS_PATH` length, and is stripped before leaving to external eBGP peers.
    4. **Standard Communities Are Transitive:** Strip internal communities on eBGP export (`remove`/`replace`) or they leak across the Internet.
    5. **BGP PIC Needs Alternate Path Visibility:** In an RR core, BGP PIC Edge requires `advertise-external` + `add-paths` (or distinct RDs in VPRN) so backup paths actually reach edge routers.

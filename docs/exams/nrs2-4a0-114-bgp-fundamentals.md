# BGP Fundamentals for Services (4A0-114)

!!! info "NRS II Core Guide"
    Covers all 3 modules: BGP fundamentals (sessions, FSM, attributes, iBGP vs eBGP, policies), Multi-Protocol BGP (`MP_REACH_NLRI` / `MP_UNREACH_NLRI` for VPN-IPv4, L2-VPN, Label-IPv4/IPv6, EVPN), and BGP Route Reflectors (Cluster ID, Originator ID, redundancy).

---

## 1. BGP Fundamentals: Sessions, FSM & Path Attributes

- **Transport:** TCP Port **179** (reliable, incremental updates, keepalives default `30s`, hold-time `90s`).
- **4 Message Types:** `OPEN` (ASN, Hold Time, BGP ID, Capabilities like MP-BGP/ORF/Add-Paths), `UPDATE` (withdrawn routes + path attributes + NLRI), `NOTIFICATION` (error → tears down session), `KEEPALIVE`.
- **FSM States:** `Idle` → `Connect` → `Active` → `OpenSent` → `OpenConfirm` → `Established`. *(Stuck in `Active` = TCP unreachable, wrong peer IP/AS, TTL=1 on multihop eBGP, or firewall/CPM filter.)*

| Attribute Category | Examples | Behavior |
|---|---|---|
| **Well-Known Mandatory** | `ORIGIN`, `AS_PATH`, `NEXT_HOP` | Must appear in every UPDATE message |
| **Well-Known Discretionary** | `LOCAL_PREF`, `ATOMIC_AGGREGATE` | Recognized by all BGP speakers; `LOCAL_PREF` sent in iBGP only (default `100`) |
| **Optional Transitive** | `AGGREGATOR`, `COMMUNITY`, `EXTENDED_COMMUNITY` | Passed along even if an intermediate router doesn't understand it |
| **Optional Non-Transitive** | `MED`, `ORIGINATOR_ID`, `CLUSTER_LIST` | Not propagated outside the local AS (or dropped if unrecognized) |

- **iBGP vs eBGP Golden Rules:**
  - **eBGP:** Prepends own ASN to `AS_PATH`, rewrites `NEXT_HOP` to self, TTL=1 by default (`multihop` for loopbacks), **SR OS rejects all import & export by default** unless policies are applied (or `ebgp-default-reject-policy` disabled).
  - **iBGP:** Does **NOT** change `AS_PATH`, does **NOT** change `NEXT_HOP` (use `next-hop-self true` on ASBRs), enforces **iBGP Split-Horizon** (never re-advertises an iBGP-learned route to another iBGP peer → requires full mesh or Route Reflectors).

## 2. Multi-Protocol BGP (MP-BGP — RFC 4760)

- Negotiated in `OPEN` via **Capabilities** (`AFI` + `SAFI`).
- Uses two Optional Non-Transitive attributes: **`MP_REACH_NLRI`** (advertises AFI/SAFI, Next-Hop, NLRI + labels) and **`MP_UNREACH_NLRI`** (withdraws prefixes).

| SR OS `family` Keyword | AFI / SAFI | Primary Service Use Case |
|---|---|---|
| `ipv4` / `ipv6` | 1/1, 2/1 | Standard global IPv4 / IPv6 Internet routing |
| `label-ipv4` / `label-ipv6` | 1/4, 2/4 | RFC 8277 labeled unicast — **Inter-AS Model C** BGP tunnels & **6PE** |
| `vpn-ipv4` / `vpn-ipv6` | 1/128, 2/128 | **VPRN** (IPv4 L3 VPN) & **6VPE** (IPv6 L3 VPN) with RD + RT + VPN Label |
| `l2-vpn` | 25/65 | **BGP-VPLS** (RFC 4761) & **BGP-AD** (RFC 6074) |
| `evpn` | 25/70 | **EVPN-MPLS / EVPN-VXLAN** (L2 E-LAN/E-LINE & L3 Route Type 5) |

## 3. BGP Route Reflection (RFC 4456)

- Solves the `N*(N-1)/2` iBGP full-mesh scaling limit by allowing a **Route Reflector (RR)** to relax iBGP split-horizon for its **Clients** (`cluster cluster-id <ipv4>`). **Clients need zero RR configuration.**

```mermaid
flowchart TB
    RR1["RR1 (Cluster 10.10.10.1)"] <-->|"Non-Client iBGP"| RR2["RR2 (Cluster 10.10.10.2)"]
    RR1 <-->|"Client"| PE1["PE1 (Client)"]
    RR1 <-->|"Client"| PE2["PE2 (Client)"]
    RR2 <-->|"Client"| PE1
    RR2 <-->|"Client"| PE2
```

- **3 Reflection Rules:**
  1. Learned from **eBGP** → advertise to **All** (clients, non-clients, eBGP).
  2. Learned from **Client** → reflect to **All** (other clients, non-clients, eBGP).
  3. Learned from **Non-Client** → reflect to **Clients & eBGP ONLY** (NEVER to another non-client).
- **2 Loop-Prevention Attributes (created only when reflecting):**
  - `ORIGINATOR_ID`: BGP Router ID of the iBGP originator; if a router sees its own Router ID → drops/marks route invalid.
  - `CLUSTER_LIST`: List of Cluster IDs traversed; if an RR sees its own Cluster ID → discards route.
- **Redundancy Best Practice:** Give redundant RRs **distinct Cluster IDs** (usually their own System IP) so they can exchange routes as non-clients without dropping each other's updates if a client link fails.

!!! warning "High-Yield 4A0-114 Exam Traps"
    1. **RR Never Modifies NEXT_HOP:** Reflected routes keep the original PE's next-hop, so full IGP reachability across the AS is still mandatory.
    2. **SR OS Default eBGP Policy = Reject All:** Always bind `import`/`export` policies or disable `ebgp-default-reject-policy`.
    3. **Non-Client to Non-Client Is Blocked:** Two RRs peered as non-clients will reflect client-learned routes to each other, but will NOT reflect non-client/iBGP-learned routes back to each other.
    4. **MP-BGP Uses Capabilities in OPEN:** If a required family (e.g., `vpn-ipv4` or `l2-vpn`) isn't enabled on both peers, the session comes up for `ipv4` only and zero VPN routes are exchanged.

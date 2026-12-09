# Services Architecture (4A0-104)

!!! info "NRS II Core Guide"
    Covers all 5 modules: Service model & MTU math, VPWS (Epipe), VPLS fundamentals, Service OAM & Mirroring (local/remote), and L3 Services (IES & VPRN overview + spoke-SDP termination).

---

## 1. Nokia Service Model & Encapsulation Mechanics

- **Building Blocks:** `Customer` (subscriber grouping), `SAP` (local customer attachment `port:vlan`), `SDP` (unidirectional transport tunnel to far-end PE over MPLS or GRE), `Mesh-SDP` vs `Spoke-SDP` (pseudowire bindings with `sdp-id:vc-id`).
- **Two-Label Stack in Data Plane:**
  - **Outer Label (Transport):** LDP or RSVP-TE label swapped across P routers.
  - **Inner Label (Service / VC):** Signaled via T-LDP (for Epipe/VPLS) or MP-BGP (for VPRN/BGP-VPLS); identifies the specific customer service on the egress PE.
- **SAP Tag Handling:**
  - `null` encap: Accepts all frames (tagged or untagged), strips nothing.
  - `dot1q` encap (`1/1/2:100`): Matches VLAN `100`, **strips** outer tag on ingress, **pushes** VLAN `100` on egress. (`1/1/2:*` wildcard matches unmatched VLANs and preserves their tag.)
  - `qinq` encap (`1/1/2:10.20`): Strips/pushes both outer (`10`) and inner (`20`) tags; `1/1/2:10.*` strips/pushes only outer tag `10` while keeping customer inner tag intact.

## 2. Service MTU & Path MTU Rules

| Parameter | Default Value | Hard Operational Rule |
|---|---|---|
| **Service MTU (Epipe / VPLS)** | `1514` bytes (Ethernet payload + 14B header) | Must match **identically** on both ends of a pseudowire (signaled in T-LDP) |
| **Access Port / SAP MTU** | `1514` (`null`), `1518` (`dot1q`), `1522` (`qinq`) | `SAP MTU (after stripping SAP tags) >= Service MTU` — otherwise SAP stays operationally **Down** |
| **SDP Path MTU** | Auto-derived from network port MTU minus transport overhead | **`SDP Path MTU >= Service MTU`** — if violated, SDP binding fails operationally |
| **VC-Type (`ether` vs `vlan`)** | `ether` (default) | `ether` strips SAP VLAN tag before PW; `vlan` (RFC 4448) inserts a service-delimiting VLAN tag inside the PW (`vc-type vlan`) |

## 3. VPWS (Epipe) vs VPLS vs IES vs VPRN

| Service | Layer | Topology | Control Plane / Signaling | Key Notes |
|---|---|---|---|---|
| **Epipe (VPWS)** | L2 | Point-to-Point (2 SAPs or SAP + 1 Spoke-SDP) | T-LDP (no MAC learning) | Transparent L2 circuit; no FDB; fastest/simplest |
| **VPLS** | L2 | Multipoint-to-Multipoint (Full-Mesh or H-VPLS) | T-LDP (`mesh-sdp`/`spoke-sdp`) or MP-BGP | Per-service FDB, MAC learning/aging, flooding, mesh split-horizon |
| **IES** | L3 | Routed access interface in **GRT (Base)** | Base Router RTM | Direct Internet access; shares global routing table |
| **VPRN** | L3 | Isolated per-customer L3 VPN (**VRF**) | MP-BGP (`vpn-ipv4`) + RD/RT | Supports overlapping customer IP spaces across VRFs |

- **Spoke-SDP Termination on L3 Services (IES / VPRN):** Allows an Epipe at an access PE to terminate directly into an L3 IES or VPRN interface at an aggregation PE (`interface ... spoke-sdp <sdp:vc>`).

## 4. Service OAM Diagnostics & Mirroring

```mermaid
flowchart LR
    LSP["1. oam lsp-ping / lsp-trace (Transport LSP)"] --> SDP["2. oam sdp-ping & sdp-mtu (SDP Tunnel & MTU)"]
    SDP --> SVC["3. oam svc-ping local-sdp remote-sdp (Service VC End-to-End)"]
    SVC --> MAC["4. oam mac-ping / mac-trace (VPLS FDB Data Plane)"]
```

- **Key OAM Tools:**
  - `oam sdp-ping <id> resp-sdp <remote-id>`: Tests round-trip SDP transport health.
  - `oam sdp-mtu <id> size-inc <start> <end> step <n>`: Discovers exact usable SDP Path MTU.
  - `oam svc-ping <far-end> service <id> local-sdp remote-sdp`: Verifies service ID, VC-ID, and labels end-to-end along the actual data-plane SDPs.
  - `oam mac-ping` / `oam mac-trace` / `oam mac-populate` / `oam mac-purge`: VPLS FDB data-plane diagnostics.
- **Mirroring:** `mirror-source` (captures ingress/egress packets from port, SAP, IP/MAC filter) → `mirror-dest` (outputs to local SAP or across an MPLS SDP via `remote-source far-end <ip> vc-id <id>`).

!!! warning "High-Yield 4A0-104 Exam Traps"
    1. **SDP Is Unidirectional:** Every PE needs an outbound SDP toward the remote PE; bidirectional services require SDPs configured in both directions.
    2. **One T-LDP Session Per Peer Pair:** Even with 100 Epipe/VPLS services between PE1 and PE2, only **one** T-LDP session is established to signal all 100 service labels.
    3. **MTU Mismatch Kills Services:** If `SAP MTU (1514) < Service MTU (1518)` or `SDP Path MTU < Service MTU`, the service stays operationally **Down**.
    4. **`oam svc-ping` Without `local-sdp remote-sdp`:** Tests control-plane / IP path instead of forcing the probe through the actual service SDPs.

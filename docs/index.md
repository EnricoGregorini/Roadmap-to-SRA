# Roadmap to SRA — Nokia SRC Complete Study System

!!! info "NRS I → NRS II → SRA (Theory + 100% SR OS MD-CLI Lab)"
    End-to-end preparation hub covering the entire **Nokia Service Routing Certification (SRC)** track: **12 Master Written Exam Guides** (NRS I, NRS II, SRA), **36 lean MD-CLI Lab Cards** (including Segment Routing & EVPN), and **4 Deep-Dive MD-CLI Field Guides** for the practical SRA Lab Exam.

    *Independent study resource distilled from original engineering notes and verified SR OS MD-CLI syntax. Not affiliated with, endorsed by, or reproducing official Nokia courseware, slide graphics, or exam questions.*

---

## What's Inside

1. **[Written Exam Guides (12 Exams)](exams/index.md)** — One dense, copyright-clean master study guide per exam (`4A0-111` through `4A0-116`) with protocol tables, original Mermaid diagrams, SR OS defaults, and high-yield exam traps.
2. **[MD-CLI Lab Cards (36 Cards)](lab-cards/index.md)** — One-screen, copy-paste-ready SR OS MD-CLI blocks (*When to Apply → MD-CLI Config → Verify → Lab Gotcha*) covering Foundation transport, Core SRA Lab, Segment Routing, and EVPN.
3. **[Deep-Dive MD-CLI Field Guides (4 Guides)](field-guides/index.md)** — Complete decision matrices and end-to-end configuration templates for **BGP**, **VPLS & PBB**, **VPRN & Inter-AS**, and **QoS**.

---

## Complete SRC Certification Roadmap

| Certification | Written Exams Included | Practical Lab Coverage |
|---|---|---|
| **NRS I** | [`4A0-111` Networks & Services Fundamentals](exams/nrs1-4a0-111-fundamentals.md) | [Foundation SR OS & MD-CLI cards](lab-cards/01-sros-base.md) |
| **NRS II** | [`4A0-113` OSPF](exams/nrs2-4a0-113-ospf.md) · [`4A0-112` IS-IS](exams/nrs2-4a0-112-isis.md) · [`4A0-103` MPLS](exams/nrs2-4a0-103-mpls.md) · [`4A0-104` Services Architecture](exams/nrs2-4a0-104-services-architecture.md) · [`4A0-114` BGP Fundamentals](exams/nrs2-4a0-114-bgp-fundamentals.md) | 14 Foundation MD-CLI cards (IGP, LDP/RSVP-TE, Epipe/IES/OAM/Mirror) |
| **SRA** | [`4A0-116` Segment Routing](exams/sra-4a0-116-segment-routing.md) · [`4A0-102` BGP Internet](exams/sra-4a0-102-bgp-internet.md) · [`4A0-105` VPLS](exams/sra-4a0-105-vpls.md) · [`4A0-106` VPRN](exams/sra-4a0-106-vprn.md) · [`4A0-107` QoS](exams/sra-4a0-107-qos.md) · [`4A0-115` EVPN](exams/sra-4a0-115-evpn.md) | 22 Core SRA, SR, EVPN & Verify cards + [4 Deep-Dive Field Guides](field-guides/index.md) |

---

## 8-Week Hands-On Lab Drill Plan

| Week | Focus Domain | Practical Drill Target |
|---|---|---|
| **1** | SR OS & Base | MD-CLI workflow (`compare`, `validate`, `commit`, `rollback`), cards/MDAs/ports, MTU math, routing policy framework — build a 6-router base topology in <25 min |
| **2** | IGP (IS-IS & OSPF) | Single/multi-area IS-IS & OSPF, summarization, route leaking, IPv6 (native & MT), LFA + IP-FRR |
| **3** | MPLS & RSVP-TE | LDP (+ loopback export & auth), RSVP-TE with CSPF, admin groups, TE metric, strict/loose paths, FRR + SRLG, IGP/BGP shortcuts |
| **4** | Services Base & OAM | MPLS SDPs, Epipe, IES, local/remote mirroring, `oam sdp-ping` / `sdp-mtu` / `svc-ping` troubleshooting |
| **5** | VPLS & PBB | LDP-VPLS, BGP-VPLS, BGP-AD + `pw-template`, FDB limits & MAC move, R-VPLS, MAC protect, m-VPLS, MC-LAG, Active/Standby PWs + T-LDP MAC flush, H-VPLS & PBB |
| **6** | VPRN & Inter-AS | `auto-bind-tunnel`, PE–CE eBGP, `summary-only` aggregation, Extended-Community ORF, `as-override`, Hub-and-Spoke, Extranet, Inter-AS Model B & Model C |
| **7** | BGP & QoS | Ordered eBGP export/import chains (prepend, MED, peer LP + `no-export`), RR + redundancy, `advertise-external`, `add-paths`; SAP-ingress/egress, queues vs policers, queue-groups, CFHP, H-QoS, port scheduler, EXP remarking |
| **8** | Timed Full-Build Mocks | Two full 3.5-hour blank-to-verified builds + rapid fault isolation drills |

!!! warning "Exam-Day Execution Rules (2 × 3.5 Hours)"
    - **Read the whole section first** and map task dependencies — a services or QoS task scores zero if the underlying IGP/MPLS transport is broken.
    - **Build in layers:** Ports & IPs → IGP → verify → MPLS/LDP/RSVP → verify → MP-BGP → verify → Services (VPLS/VPRN) → verify → QoS & Policies → final verification.
    - **Always `compare` and `validate` before `commit`**, and `admin save` after every verified milestone.
    - **Never leave a half-broken config** that could break dependent tasks — use `rollback` cleanly if needed.

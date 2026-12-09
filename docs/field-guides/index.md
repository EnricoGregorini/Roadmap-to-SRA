# Deep-Dive MD-CLI Field Guides (4 Core SRA Lab Domains)

End-to-end decision matrices, multi-step MD-CLI configuration blueprints, and verification references for the four core domains of the **Nokia SRA Practical Lab Exam**.

| Field Guide | Scope |
|---|---|
| **[BGP for Internet Routing](bgp-internet-routing.md)** | iBGP mesh, edge origination, eBGP policies, `/12` aggregation, ordered Inter-AS export/import chains (prepend, MED, peer LP + `no-export`), RR & redundancy, `advertise-external`, `add-paths` |
| **[VPLS & PBB](vpls-pbb.md)** | LDP-VPLS, BGP-VPLS (RFC 4761), BGP-AD + auto-SDPs, FDB limits & MAC move, R-VPLS, MAC protection, m-VPLS (RSTP), MC-LAG, Active/Standby PWs + T-LDP MAC flush, H-VPLS & PBB |
| **[VPRN & Inter-AS](vprn-inter-as.md)** | MP-iBGP (`vpn-ipv4`), `auto-bind-tunnel`, PE–CE eBGP, `summary-only` aggregation, Extended-Community ORF, `as-override`, Hub-and-Spoke, Extranet (`vrf-import`/`vrf-export`), Inter-AS Model B & Model C |
| **[Quality of Service (QoS)](qos.md)** | SAP-ingress/egress classification & re-classification, queue shaping (CIR/PIR/MBS/drop-tail/profile mode/default scheduling), SAP-ingress policers, queue-group redirection, CFHP, H-QoS, egress port scheduler (`otw`), network EXP remarking |

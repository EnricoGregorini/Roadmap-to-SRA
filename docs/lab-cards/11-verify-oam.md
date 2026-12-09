# 11 · Master Show, OAM & Troubleshooting Reference

**When to Apply**

- Fast exam-day verification & top-down fault isolation across every layer (prefix any command with `/` when inside MD-CLI config mode).

**Verification Order**

Always verify in dependency order:
`1. Ports & IPs` → `2. IGP` → `3. MPLS & Tunnel-Table` → `4. MP-BGP` → `5. Services (Base / Routes / FDB)` → `6. QoS Stats`

**Master Command Cheat Sheet**

```shell
# --- LAYER 1/2 & BASE ---
show card state
show mda
show port
show port 1/1/2 detail
show router interface
show router arp

# --- IGP (IS-IS & OSPF) ---
show router isis 0 adjacency detail
show router isis 0 routes
show router ospf neighbor detail
show router route-table [protocol isis|ospf|bgp|static]
show router route-table alternative
show router fib 1

# --- MPLS (LDP & RSVP-TE) ---
show router ldp session detail
show router ldp bindings active
show router mpls lsp
show router mpls lsp "<name>" path detail
show router rsvp session
show router tunnel-table

# --- BGP (IPv4, VPN-IPv4, L2-VPN, Label-IPv4, EVPN) ---
show router bgp summary
show router bgp routes [vpn-ipv4|l2-vpn|label-ipv4|evpn]
show router bgp routes <prefix> hunt
show router bgp routes community <asn:val>
show router bgp neighbor <ip> received-routes [vpn-ipv4]
show router bgp neighbor <ip> advertised-routes [vpn-ipv4]
show router bgp neighbor <ip> orf
show router bgp inter-as-label
clear router bgp neighbor <ip> soft

# --- SERVICES (Epipe, VPLS, VPRN, PBB, EVPN) ---
show service service-using
show service sdp [detail]
show service id <id> base
show service id <id> fdb detail
show service id <id> stp detail
show service id <id> endpoint
show service id <id> bgp-vpls
show service id <id> bgp-ad
show service id <id> evpn
show redundancy multi-chassis mc-lag
show router <vprn-id> route-table
show router <vprn-id> bgp summary

# --- QoS ---
show service id "<svc>" sap "<sap-id>" stats
/clear service statistics sap "<sap-id>" counters
show pools <port> access-ingress service "<svc>"
show port "<port>" queue-group access egress "<name>" instance <id> statistics
show qos policer-hierarchy sap <sap-id> ingress detail
show qos scheduler-hierarchy sap <sap-id> egress detail

# --- OAM & DIAGNOSTICS ---
ping <ip> source-address <src> [router-instance <vprn>]
oam lsp-ping "<lsp>"
oam lsp-trace "<lsp>"
oam sdp-ping <sdp-id> resp-sdp <remote-sdp-id>
oam sdp-mtu <sdp-id> size-inc 1500 9000 step 64
oam svc-ping <far-end-ip> service <id> local-sdp remote-sdp
oam mac-populate <id> mac <mac> flood
oam mac-purge <id> mac <mac> flood
show log log-id 99
```

!!! warning "Lab Gotcha"
    Two highest-leverage debug commands on SR OS: `show router bgp routes <prefix> hunt` (exposes invalid next-hops, AS-path loops, RT tags, and effective LP=100 in one shot) and `show router mpls lsp "<name>" path detail` (exposes exact CSPF Failure Codes).

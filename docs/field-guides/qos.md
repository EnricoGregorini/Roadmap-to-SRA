# Quality of Service (QoS) — MD-CLI Field Guide

!!! info "SR OS MD-CLI Deep-Dive Reference"
    Complete hands-on reference covering SAP-ingress/egress classification & re-classification, queue shaping (CIR/PIR/MBS/drop-tail/profile mode/default scheduling), SAP-ingress policers (`stat-mode`/HPO/color-aware), queue-group redirection, CFHP, H-QoS, egress port scheduling (`port-parent`/orphans/`otw`), and network MPLS EXP remarking.

---

## Decision Matrix: Requirement → MD-CLI Command

| Network / Lab Requirement | Key MD-CLI Command | Critical Gotcha |
|---|---|---|
| Classify SAP-ingress traffic into per-FC queues | `qos sap-ingress "<name>" { ip-criteria ...; queue 2..5 {}; fc "<fc>" { queue <id> } }` | Queue 1 (`be`) exists implicitly; default CIR = `0` (all forwarded = out-of-profile); default priority = `low` |
| Split a sub-flow at SAP egress | `qos sap-egress "<name>" ip-criteria entry 10 match {...} action { fc be }` | Only matching packets are re-classified; non-matching preserve network-signaled FC |
| Shape queue & control in/out-of-profile split | `queue <id> rate { cir 25 megabps; pir 25 megabps }` | In priority mode, CIR controls in/out marking; PIR caps throughput |
| Reserve MBS buffer for high-prio / in-profile | `queue <id> drop-tail low percent-reduction-from-mbs <pct>` | Default = 10% reduction (90% MBS). `100` drops 100% of low-prio packets in priority mode |
| Preserve pre-colored ingress profile | `fc "<fc>.sub" { profile in \| out }` + `queue <id> queue-mode profile` | In profile mode: explicit `in`/`out` overrides CIR; undefined profile falls back to CIR & accesses high-prio buffer |
| Make BE queues beat Expedited under default scheduling | `queue 2/3 rate { cir max }` (while expedited queues stay `cir 0`) | Default 2-pass scheduler runs **Within-CIR** (Exp → BE) before **Above-CIR** (Exp → BE) |
| Police SAP ingress with detailed counters & HPO | `policer <id> { stat-mode offered-priority-cir \| offered-profile-cir; high-prio-only <pct> }` | **CRITICAL:** SAP-ingress policer HPO ALWAYS checks **packet priority**, even in color-aware mode |
| Share egress port queues across SAPs | `queue-group-templates egress` → `port ... access egress queue-group` → `sap-egress fc ... queue-group-queue` | Queue-group queues default to **best-effort** — set `queue-type expedited` explicitly |
| Hierarchical policing (strict aggregate cap) | `policer-control-policy` (`root max-rate` in **kbps**, `tier 1 arbiter`) + `policer arbiter-parent` | Under oversubscription, **root arbiter drops unfair/excess packets immediately** |
| Hierarchical scheduling (queues + policers) | `scheduler-policy` (`tier 1/2`) + `policers-hqos-manageable true` + `scheduler-parent` | Under oversubscription, H-QoS allows transient excess until next recalculation interval |
| Schedule H-QoS root + standalone queues on port | `port-scheduler-policy` on port egress + `port-parent` on root, queue, policer | Unparented items become lowest-prio **orphans**. Port scheduler accounts **on-the-wire (`otw`)** overhead (~102%) |
| Control transit P-router MPLS EXP remarking | `qos network "<pol>" egress [delete] remark-trusted` + `router interface "<in>" tos-marking-state untrusted` | Remarks if **EITHER** egress has `remark-trusted` **OR** ingress interface is `untrusted` |

---

## 1. Classification, Shaping, Policing & Queue-Group Redirection

```shell
# SAP-Ingress: Classification + Profile-Mode Queue + Color-Aware Policer
configure qos sap-ingress "CUST-IN" {
    policy-id 10
    ip-criteria {
        entry 10 { match { protocol udp; dst-port { eq 1234 } }; action { type accept; fc "ef" } }
        entry 20 { match { protocol icmp };                      action { type accept; fc "h2" } }
        entry 30 { match { protocol tcp };                       action { type accept; fc "af" } }
        entry 40 { match { protocol udp; dst-port { eq 4321 } }; action { type accept; fc "l2.sub" } }
    }
    queue 2 { queue-mode profile; rate { cir 25 megabps; pir 25 megabps }; drop-tail low percent-reduction-from-mbs 100 }
    policer 5 { stat-mode offered-priority-cir; rate { cir 5 megabps; pir 5 megabps }; high-prio-only 10 }
    fc "l2" { queue 2 }; fc "l2.sub" { profile in }; fc "ef" { policer 5 }
}

# Egress Queue-Group Template + Access Port Instantiation + Policy-Based Redirection
configure qos queue-group-templates egress queue-group "QG-ACCESS" {
    queue 2 { }; queue 3 { }
    queue 4 { queue-type expedited }; queue 5 { queue-type expedited }
}
configure port 1/1/2 ethernet access egress queue-group "QG-ACCESS" instance-id 1 { }
configure qos sap-egress "CUST-REDIR" {
    policy-id 10
    fc l2 { queue-group-queue { queue-group-name "QG-ACCESS"; queue 2; instance 1 } }
    fc af { queue-group-queue { queue-group-name "QG-ACCESS"; queue 3; instance 1 } }
    fc h2 { queue-group-queue { queue-group-name "QG-ACCESS"; queue 4; instance 1 } }
    fc ef { queue-group-queue { queue-group-name "QG-ACCESS"; queue 5; instance 1 } }
}
```

## 2. CFHP, H-QoS, Egress Port Scheduling & Network Remarking

```shell
# CFHP (Rates in kbps)
configure qos {
    policer-control-policy "CFHP-50M" {
        root { max-rate 50000 }
        tier 1 arbiter "tier-1" { rate 20000; arbiter-parent { arbiter-name "root"; level 3; weight 1 } }
    }
}

# H-QoS + Egress Port Scheduler (port-parent prevents orphans)
configure qos {
    port-scheduler-policy "PORT-SCHED" { }
    scheduler-policy "HQOS-EGRESS" {
        tier 1 scheduler "root" {
            rate { pir 40 megabps }
            port-parent { level 3; weight 1; cir-level 3; cir-weight 1 }
        }
    }
    sap-egress "OUT-HQOS" {
        policy-id 40
        policers-hqos-manageable true
        queue 2   { rate { pir max; cir 0 };                port-parent      { level 1; weight 1; cir-level 0; cir-weight 1 } }
        queue 3   { rate { pir 40 megabps; cir 10 megabps }; scheduler-parent { scheduler-name "root"; level 1; weight 1; cir-level 1; cir-weight 1 } }
        queue 4   { rate { pir 40 megabps; cir 10 megabps }; scheduler-parent { scheduler-name "root"; level 1; weight 1; cir-level 1; cir-weight 1 } }
        policer 5 { rate { pir 5 megabps;  cir 5 megabps  }; port-parent      { level 1; weight 1; cir-level 4; cir-weight 1 } }
        fc l2 { queue 2 }; fc af { queue 3 }; fc h2 { queue 4 }; fc ef { policer 5 }
    }
}
configure port 1/1/2 ethernet egress port-scheduler-policy { policy-name "PORT-SCHED" }
configure service epipe "EPIPE-10" sap 1/1/2:10 egress qos {
    sap-egress { policy-name "OUT-HQOS" }
    scheduler-policy { policy-name "HQOS-EGRESS" }
}

# Transit Network MPLS EXP Remarking Control
configure router "Base" interface "toR3" qos network-policy "MOD-NET-QOS"
configure qos network "MOD-NET-QOS" egress delete remark-trusted
configure router "Base" interface "toR1" tos-marking-state untrusted
```

## Key Verification Commands

```shell
/clear service statistics sap "1/1/2:10" counters
show service id "EPIPE-10" sap "1/1/2:10" stats
show pools 1/1/2 access-ingress service "EPIPE-10"
show port "1/1/2" queue-group access egress "QG-ACCESS" instance 1 statistics
show qos policer-hierarchy sap 1/1/2:10 ingress detail
show qos scheduler-hierarchy sap 1/1/2:10 egress detail
```

# 08 · Quality of Service — QoS (4 Cards)

---

## 1. SAP-Ingress & SAP-Egress Classification, Queues & Re-Classification

**When to Apply**

- Classifying customer SAP-ingress traffic into Forwarding Classes (`ef`, `h2`, `af`, `l2`) and dedicated queues (`2..5`), mapping network-preserved FCs to SAP-egress queues, and re-classifying a specific sub-flow at SAP egress.

**MD-CLI Config**

```shell
# 1. SAP-Ingress Classification + Multi-Queue
configure qos sap-ingress "CUST-IN-10" {
    policy-id 10
    ip-criteria {
        entry 10 { match { protocol udp; dst-port { eq 1234 } }; action { type accept; fc "ef" } }
        entry 20 { match { protocol icmp };                      action { type accept; fc "h2" } }
        entry 30 { match { protocol tcp };                       action { type accept; fc "af" } }
        entry 40 { match { protocol udp; dst-port { eq 4321 } }; action { type accept; fc "l2" } }
    }
    queue 2 { }; queue 3 { }; queue 4 { }; queue 5 { }
    fc "l2" { queue 2 }; fc "af" { queue 3 }; fc "h2" { queue 4 }; fc "ef" { queue 5 }
}

# 2. SAP-Egress Multi-Queue + Targeted Sub-Flow Re-Classification
configure qos sap-egress "CUST-OUT-10" {
    policy-id 10
    ip-criteria {
        entry 10 {
            match { protocol udp; dst-port { eq 4321 }; dst-ip { ip-prefix 198.51.100.5/32 } }
            action { fc be }               # Splits matching sub-flow into BE (Queue 1)
        }
    }
    queue 2 { }; queue 3 { }; queue 4 { }; queue 5 { }
    fc l2 { queue 2 }; fc af { queue 3 }; fc h2 { queue 4 }; fc ef { queue 5 }
}

# 3. Apply to SAPs
configure service epipe "EPIPE-10" sap 1/1/2:10 {
    ingress qos sap-ingress policy-name "CUST-IN-10"
    egress  qos sap-egress  policy-name "CUST-OUT-10"
}
```

**Verify**

```shell
/clear service statistics sap "1/1/2:10" counters
show service id "EPIPE-10" sap "1/1/2:10" stats
```

!!! warning "Lab Gotcha"
    Queue 1 (`be`) always exists implicitly. Default queue CIR is `0` (so all forwarded packets leave out-of-profile) and default ingress priority is `low`. On SAP egress, no classification rules are needed unless re-classifying — default network MPLS EXP preserves FCs end-to-end.

---

## 2. Queue Shaping (CIR/PIR, MBS/Drop-Tail, Profile Mode & Default Scheduling)

**When to Apply**

- Shaping queues with CIR/PIR, reserving MBS buffer via `drop-tail low`, preserving pre-colored ingress profiles via `queue-mode profile` + FC sub-class, and understanding default two-pass egress scheduling (`cir max` vs `auto-expedited`).

**MD-CLI Config**

```shell
# 1. Queue CIR/PIR, drop-tail low & Profile Mode (SAP-Ingress)
configure qos sap-ingress "CUST-IN-20" {
    policy-id 20
    ip-criteria {
        entry 40 { match { protocol udp; dst-port { eq 4321 } }; action { type accept; fc "l2.sub" } }
    }
    queue 2 {
        queue-mode profile                         # Preserves pre-assigned FC sub-class profile
        rate { cir 25 megabps; pir 25 megabps }    # CIR = in/out split (priority mode); PIR = hard cap
        drop-tail low percent-reduction-from-mbs 100
    }
    fc "l2" { queue 2 }
    fc "l2.sub" { profile in }                     # Options: profile in | profile out | delete profile
}

# 2. Default Two-Pass Egress Scheduling (Within-CIR beats Above-CIR)
configure port 1/1/2 ethernet egress rate 800 megabps
configure qos sap-egress "CUST-OUT-20" {
    policy-id 20
    queue 2 { rate { cir max } }                   # BE queue in Pass 1 (Within-CIR)
    queue 3 { rate { cir max } }                   # BE queue in Pass 1 (Within-CIR)
    queue 4 { }                                    # auto-expedited, CIR=0 (Pass 2 Above-CIR)
    queue 5 { }                                    # auto-expedited, CIR=0 (Pass 2 Above-CIR)
    fc l2 { queue 2 }; fc af { queue 3 }; fc h2 { queue 4 }; fc ef { queue 5 }
}
```

**Verify**

```shell
show pools 1/1/2 access-ingress service "EPIPE-10"     # Check Operational MBS & live queue depth
show service id "EPIPE-10" sap "1/1/2:10" stats
```

!!! warning "Lab Gotcha"
    (1) Default `drop-tail low` is 10% reduction (90% of MBS); `100` drops all low-priority packets in priority mode, but **0 drops** for `profile in` (or undefined profile) in `queue-mode profile`. (2) Under default scheduling, **Within-CIR** (even BE) ALWAYS preempts **Above-CIR** (even Expedited).

---

## 3. SAP-Ingress Policers, Stat-Modes, HPO & Queue-Group Redirection

**When to Apply**

- Hard rate-limiting on SAP ingress with zero buffering (`policer`), choosing the right `stat-mode` (color-blind vs color-aware), configuring `high-prio-only`, and conserving hardware egress queues via **Queue-Group Redirection**.

**MD-CLI Config**

```shell
# 1. SAP-Ingress Policers (Color-Blind vs Color-Aware)
configure qos sap-ingress "CUST-POL-30" {
    policy-id 30
    policer 2 {
        stat-mode offered-profile-cir      # Use offered-priority-cir for color-blind
        rate { cir 25 megabps; pir 25 megabps }
        high-prio-only 100                 # Reserves % of PIR bucket for HIGH-PRIORITY packets
    }
    fc "l2"     { policer 2 }
    fc "l2.sub" { profile in }             # Activates color-aware mode on policer 2
}

# 2. Egress Queue-Group Template + Access Port Instantiation + Policy-Based Redirection
configure qos queue-group-templates egress queue-group "QG-ACCESS" {
    queue 2 { }                            # Defaults to best-effort (NOT auto-expedited)
    queue 3 { }
    queue 4 { queue-type expedited }       # MUST explicitly set expedited
    queue 5 { queue-type expedited }
}
configure port 1/1/2 ethernet access egress {
    queue-group "QG-ACCESS" instance-id 1 { }
}
configure qos sap-egress "CUST-REDIR" {
    policy-id 30
    fc l2 { queue-group-queue { queue-group-name "QG-ACCESS"; queue 2; instance 1 } }
    fc af { queue-group-queue { queue-group-name "QG-ACCESS"; queue 3; instance 1 } }
    fc h2 { queue-group-queue { queue-group-name "QG-ACCESS"; queue 4; instance 1 } }
    fc ef { queue-group-queue { queue-group-name "QG-ACCESS"; queue 5; instance 1 } }
}
```

**Verify**

```shell
show service id "EPIPE-10" sap "1/1/2:10" stats
show port "1/1/2" queue-group access egress "QG-ACCESS" instance 1 statistics
/clear port "1/1/2" queue-group "QG-ACCESS" egress access instance 1 statistics
```

!!! warning "Lab Gotcha"
    Unlike profile-mode queues, a **SAP-ingress policer ALWAYS checks packet priority** (not profile) for `high-prio-only` — so `profile in` + `default-priority low` + `high-prio-only 100` drops **100%** of traffic. Queue-group queues default to best-effort, not auto-expedited.

---

## 4. CFHP, H-QoS, Egress Port Scheduling & Network EXP Remarking

**When to Apply**

- Hierarchical bandwidth sharing across **policers** (**CFHP**), across **queues + policers** (**H-QoS**), across an entire **egress port** (`port-scheduler-policy` + `port-parent`), and controlling transit MPLS EXP remarking (`remark-trusted` vs `tos-marking-state`).

**MD-CLI Config**

```shell
# 1. CFHP (Rates in kbps! Parent policers via arbiter-parent)
configure qos {
    policer-control-policy "CFHP-50M" {
        root { max-rate 50000 }
        tier 1 arbiter "tier-1" {
            rate 20000
            arbiter-parent { arbiter-name "root"; level 3; weight 1 }
        }
    }
    sap-ingress "IN-CFHP" {
        policy-id 40
        policer 3 { arbiter-parent { arbiter-name "tier-1"; level 1; weight 25 }; rate { pir 20 megabps } }
        policer 4 { arbiter-parent { arbiter-name "tier-1"; level 1; weight 75 }; rate { pir 20 megabps } }
        policer 5 { arbiter-parent { arbiter-name "root";   level 4; weight 1  }; rate { pir 5 megabps } }
    }
}
configure service epipe "EPIPE-10" sap 1/1/2:10 ingress qos {
    sap-ingress { policy-name "IN-CFHP" }
    policer-control-policy { policy-name "CFHP-50M" }
}

# 2. H-QoS + Egress Port Scheduler (port-parent prevents orphans)
configure qos {
    port-scheduler-policy "PORT-SCHED" { }
    scheduler-policy "HQOS-50M" {
        tier 1 scheduler "root" {
            rate { pir 50 megabps }
            port-parent { level 3; weight 1; cir-level 3; cir-weight 1 }
        }
        tier 2 scheduler "tier-2" {
            rate { pir 40 megabps }
            scheduler-parent { scheduler-name "root"; level 3; weight 1; cir-level 3; cir-weight 1 }
        }
    }
    sap-egress "OUT-HQOS" {
        policy-id 40
        policers-hqos-manageable true            # MANDATORY to parent policers
        queue 2   { rate { pir max; cir 0 };                port-parent      { level 1; weight 1; cir-level 0; cir-weight 1 } }
        queue 3   { rate { pir 40 megabps; cir 10 megabps }; scheduler-parent { scheduler-name "tier-2"; level 1; weight 25; cir-level 1; cir-weight 50 } }
        policer 5 { rate { pir 5 megabps;  cir 5 megabps  }; port-parent      { level 1; weight 1; cir-level 4; cir-weight 1 } }
    }
}
configure port 1/1/2 ethernet egress port-scheduler-policy { policy-name "PORT-SCHED" }
configure service epipe "EPIPE-10" sap 1/1/2:10 egress qos {
    sap-egress { policy-name "OUT-HQOS" }
    scheduler-policy { policy-name "HQOS-50M" }
}

# 3. Network MPLS EXP Remarking (Remarks if egress remark-trusted OR ingress untrusted)
configure router "Base" interface "toR3" qos network-policy "MOD-NET-QOS"
configure qos network "MOD-NET-QOS" egress delete remark-trusted
configure router "Base" interface "toR1" tos-marking-state untrusted
```

**Verify**

```shell
show qos policer-hierarchy sap 1/1/2:10 ingress detail
show qos scheduler-hierarchy sap 1/1/2:10 egress detail    # Check orphans, AvgFrmOv & otw rates
show qos port-scheduler-policy "PORT-SCHED"
```

!!! warning "Lab Gotcha"
    (1) Always set `policers-hqos-manageable true` when parenting policers to H-QoS/port schedulers. (2) Under oversubscription, **CFHP** root arbiter drops excess immediately; **H-QoS** lets transient excess pass until the next recalculation interval. (3) Port-parented items count **on-the-wire (`otw`)** overhead (~102%).

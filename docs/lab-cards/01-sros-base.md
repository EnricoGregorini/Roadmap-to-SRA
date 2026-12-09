# 01 · SR OS & Base (3 Cards)

---

## 1. MD-CLI Workflow, Candidate Config & Rollback

**When to Apply**

- Every single lab session: navigate candidate configuration safely, preview diffs before applying, and recover instantly from mistakes.

**MD-CLI Config**

```shell
# Disable terminal paging for faster show outputs
environment more false

# Enter candidate config (private = isolated per session; global = shared)
edit-config private
# or: edit-config global

# Inspect current context (active vs candidate, flat, or including defaults)
info
info flat
info detail

# Always diff and validate before committing
compare
validate
commit comment "Base IGP + MPLS verified"

# Abort uncommitted changes or revert to previous committed checkpoint
discard
rollback 1

# Persist running configuration across reboots
admin save
```

**Verify**

```shell
/show system rollback
/show system information
admin display-config
```

!!! warning "Lab Gotcha"
    In MD-CLI you can run any operational command from inside config mode by prefixing it with `/` (e.g., `/show router bgp summary`) — never waste time exiting config mode just to verify.

---

## 2. Cards, MDAs, Ports, Encapsulation & MTU Rules

**When to Apply**

- Initial router bring-up: provisioning cards/MDAs, setting port mode (`network` vs `access`) and encapsulation (`null` / `dot1q` / `qinq`), and matching MTU across core and services.

**MD-CLI Config**

```shell
# Provision Card and MDA
configure card 1 {
    card-type iom-1
    mda 1 { mda-type me10-10gb-sfp+ }
}

# Core / Network Port (hosts router interfaces & MPLS)
configure port 1/1/1 {
    admin-state enable
    ethernet {
        mode network
        encap-type null
        mtu 9212
    }
}

# Customer-Facing Access Port (hosts Service SAPs on PE)
configure port 1/1/2 {
    admin-state enable
    ethernet {
        mode access
        encap-type dot1q
        mtu 1560
    }
}

# Router Interface & System Loopback
configure router "Base" {
    interface "system" {
        ipv4 primary { address 10.10.10.1 prefix-length 32 }
    }
    interface "toR2" {
        port 1/1/1
        ipv4 primary { address 10.1.2.1 prefix-length 30 }
    }
}
```

**Verify**

```shell
show card state
show mda
show port
show port 1/1/2 detail
show router interface
```

!!! warning "Lab Gotcha"
    On a PE-CE link, the **PE** port is `mode access` + `encap-type dot1q` (for a SAP), while the **CE** port is `mode network` + `encap-type dot1q` (for a router interface). For services: `SDP Path MTU >= Service MTU` (and PBB B-VPLS needs `service-mtu 1532` = 1514 + 18B PBB header).

---

## 3. Routing Policy Framework (Prefix-Lists, Communities & Chains)

**When to Apply**

- Reusable building blocks for every BGP, IGP, LDP, and VPRN policy: `prefix-list`, `community`, `as-path`, and ordered `policy-statement` chains.

**MD-CLI Config**

```shell
configure policy-options {
    prefix-list "CUST-CIDR" {
        prefix 10.17.0.0/16 type longer      # Matches /16 and any more-specific mask
    }
    prefix-list "CUST-EXACT" {
        prefix 192.0.2.0/29 type exact       # Matches exact prefix/mask only
    }
    community "TAG-WEST" {
        member "65100:2020"
    }
    as-path "PEER-ORIGIN-ONLY" expression "65200+"
    as-path "CONTAINS-PEER" expression ".* 65200 .*"

    policy-statement "EXPORT-CUST" {
        entry 10 {
            from {
                prefix-list ["CUST-EXACT"]
                protocol name [direct]
            }
            action {
                action-type accept
                community add ["TAG-WEST"]
            }
        }
        default-action action-type reject
    }
}
```

**Verify**

```shell
show router policy
show router policy "EXPORT-CUST"
show router policy "EXPORT-CUST" admin
```

!!! warning "Lab Gotcha"
    Policy chains evaluate **left-to-right**. Put reject/block policies first with *no* `default-action reject` so non-matching routes fall through to the next policy. In MD-CLI, pass the full list `policy ["p1" "p2"]` — passing a single name overwrites existing bindings.

# Oracle RAC Automation Framework

> **End-to-end automation for Oracle Real Application Clusters — provisioning, configuration, validation, and lifecycle management.**

[![Status](https://img.shields.io/badge/status-production--implementation-blue)](https://github.com/gethepc/oracle-rac-automation-framework)
[![Stack](https://img.shields.io/badge/stack-Shell%20%7C%20Ansible%20%7C%20Python%20%7C%20Oracle%20Tools-red)](https://github.com/gethepc/oracle-rac-automation-framework)
[![DB](https://img.shields.io/badge/database-Oracle%20RAC%2011g%2F12c%2F19c-F80000)](https://github.com/gethepc/oracle-rac-automation-framework)

---

## The Problem

Oracle Real Application Clusters (RAC) is one of the most complex database technologies in enterprise infrastructure:

- **Multi-day manual setup** — a full RAC deployment can take 2–5 days of expert DBA time
- **High error rate** — interconnect misconfigs, ASM disk group errors, and OCR issues occur frequently in manual runs
- **No repeatability** — every setup is slightly different, making troubleshooting unpredictable
- **Scaling friction** — adding nodes requires re-running complex procedures manually
- **Patching risk** — rolling patch upgrades on RAC require precise sequencing to avoid split-brain
- **Zero automation** — most Oracle environments still rely on runbooks executed by hand

---

## The Solution

A comprehensive automation framework that handles the **full Oracle RAC lifecycle** — from OS-level prerequisites through cluster setup, ASM configuration, database creation, validation, and rolling patch management.

```
┌──────────────────────────────────────────────────────────────┐
│             Oracle RAC Automation Framework                  │
├─────────────────┬────────────────────┬───────────────────────┤
│  Pre-req Engine │  Provisioning Core │  Validation Layer     │
│  (OS config,    │  (Grid Infra,      │  (Health checks,      │
│   kernel params,│   ASM diskgroups,  │   cluster verify,     │
│   networking,   │   RAC install,     │   failover tests,     │
│   storage prep) │   DB creation)     │   perf baseline)      │
├─────────────────┴────────────────────┴───────────────────────┤
│              Lifecycle Management                            │
│  Node add/remove │ Rolling patch │ Backup/recovery config   │
├──────────────────────────────────────────────────────────────┤
│              Audit & Reporting                               │
│  Build log │ Deviation report │ Health dashboard             │
└──────────────────────────────────────────────────────────────┘
```

---

## Automation Scope

### Phase 1 — OS & Infrastructure Prerequisites
- Kernel parameter validation and remediation (`sysctl`, `limits.conf`)
- Required package installation and dependency resolution
- Network interface configuration for public, private (interconnect), and virtual IPs
- Shared storage discovery and udev rules for ASM disk persistence
- NTP synchronisation across all nodes
- OS user, group, and directory structure setup (oracle, grid)
- `/etc/hosts` and DNS configuration validation

### Phase 2 — Grid Infrastructure & Clusterware
- Silent install of Oracle Grid Infrastructure
- Cluster verification utility (`cluvfy`) pre-check with auto-remediation
- OCR and voting disk configuration on ASM
- Cluster Services (`crs`, `crsd`, `ocssd`) startup verification
- SCAN listener and VIP resource registration

### Phase 3 — ASM Configuration
```
Disk discovery
    │
    ▼
Disk group creation (DATA / FRA / REDO)
    │
    ▼
Redundancy and stripe configuration
    │
    ▼
Compatibility attribute validation
    │
    ▼
Disk rebalance verification
```

### Phase 4 — Database Installation & Creation
- Oracle RDBMS silent install across all nodes
- DBCA-based RAC database creation (silent mode)
- Redo log group configuration per node
- Undo tablespace per instance
- ARCHIVELOG mode and FRA setup
- Listener registration and service creation

### Phase 5 — Validation & Baseline
| Check | Method |
|---|---|
| Cluster health | `crsctl status res -t` |
| Instance status | `srvctl status database` |
| Interconnect latency | `oifcfg`, `traceroute` |
| ASM diskgroup status | `asmcmd lsdg` |
| Failover test | Simulated node eviction + re-join |
| Performance baseline | AWR snapshot capture |

### Phase 6 — Rolling Patch Automation
- PSU / RU identification and pre-patch OCM conflict check
- Node-by-node rolling patch with zero-downtime (with RAC services relocated)
- Post-patch validation per node before proceeding to next
- Full rollback path retained until all nodes confirmed healthy

---

## Technology Stack

| Component | Technology |
|---|---|
| Automation engine | Ansible |
| Scripting | Bash/Shell, Python |
| Oracle tooling | DBCA, NETCA, CLUVFY, SRVCTL, ASMCMD |
| Storage | ASM (Automatic Storage Management) |
| OS | RHEL / OEL 7/8 |

---

## Business Impact

| Metric | Outcome |
|---|---|
| Setup time | Reduced from 3–5 days to hours |
| Human error rate | Near-zero — automated pre-req checks catch issues before install |
| Repeatability | Identical builds across all environments |
| Scaling | Node addition automated — no DBA runbook execution |
| Patch safety | Rolling patch with automated failover — zero unplanned downtime |

---

## Repository Structure

```
oracle-rac-automation-framework/
├── docs/
│   ├── architecture.md
│   ├── prerequisite-checks.md
│   ├── grid-install-design.md
│   ├── asm-configuration.md
│   ├── rolling-patch-workflow.md
│   └── validation-framework.md
├── examples/
│   ├── cluvfy-pre-check-output.txt
│   ├── asm-diskgroup-layout.md
│   └── patch-workflow-example.yaml
├── assets/
│   └── rac-architecture-diagram.png
└── README.md
```

---

> ⚠️ **Note:** Abstracted implementation without sensitive configurations, hostnames, or production credentials.

---

## Author

**Prashant Chauhan** — Designed · Built · Operated at Enterprise Scale  
GitHub: [@gethepc](https://github.com/gethepc)  
LinkedIn: [prashant-chauhan-2b5a0b11](https://www.linkedin.com/in/prashant-chauhan-2b5a0b11/)

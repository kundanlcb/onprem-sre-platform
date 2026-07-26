# On-Premise SRE Infrastructure Platform

Production-grade, GitOps-governed automation for on-premise Apache Kafka, Apache HBase, Hadoop/HDFS, ZooKeeper, Ambari, OpenBao, AWX, VictoriaMetrics, and PostgreSQL HA.

## Non-negotiable principles

- **On-premise and open source:** no workload, secret, telemetry, or operational dependency is sent to a public cloud or SaaS.
- **Git is the source of truth:** production changes originate in reviewed, versioned pull requests.
- **Human and machine access differ:** humans use signed SSH certificates and PAM OTP for elevation; AWX service identities use short-lived OpenBao SSH certificates and narrowly constrained `NOPASSWD` sudo.
- **Idempotency and bounded blast radius:** playbooks must be safely repeatable, run in controlled batches, and stop if health gates fail.
- **Ambari is read-only for people:** configuration changes are versioned JSON and applied only by Ansible through Ambari's REST API.
- **Legacy is explicit:** Python 3.5 hosts are in `legacy_py35` and are managed only using `ansible.builtin.raw`.

## Repository map

| Path | Purpose |
| --- | --- |
| `docs/architecture/` | Platform architecture and service boundaries. |
| `docs/governance/` | Pull-request approval policy and release gates. |
| `docs/security/` | Identity, SSH, sudo, secret, and audit requirements. |
| `docs/operations/` | Runbooks, change procedures, SLOs, and recovery standards. |
| `inventory/` | Non-secret Ansible inventory and group variables. |
| `playbooks/` and `roles/` | Idempotent AWX-run Ansible automation. |
| `execution-environments/` | Pinned, reproducible AWX execution environments. |
| `.github/` | Pull-request templates, CODEOWNERS, and CI checks. |

## Delivery model

```text
Pull request → CI quality/security gates → 3 approvals → protected main
  → AWX workflow → OpenBao short-lived credential → canary → health gate
  → progressive rollout or automatic halt → auditable release evidence
```

Read [the architecture](docs/architecture/platform.md), [governance policy](docs/governance/pull-request-governance.md), and [operations standards](docs/operations/production-standards.md) before making a change.

## Explicit exclusions

This repository stores no OpenBao tokens, private keys, passwords, real hostnames, production IP addresses, or unencrypted backup material. Secrets belong only in OpenBao.

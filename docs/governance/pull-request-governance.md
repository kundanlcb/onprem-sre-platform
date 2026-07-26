# Pull Request Governance

`main` is protected. Direct pushes, force pushes, and unreviewed deployment triggers are prohibited.

## Required approvals

Every production-bound PR requires all three independent approvals:

1. **Peer reviewer:** code review plus passing Gitleaks and Ansible-Lint.
2. **Cluster SME / technical lead:** confirms service impact, rollout order, capacity, and rollback.
3. **SecOps / platform lead:** confirms access scope, secrets handling, audit, and policy compliance.

Use GitHub teams and CODEOWNERS so the roles cannot be satisfied by one person. Require review again after relevant commits change.

## Required status checks

- `validate` — YAML, Ansible syntax, `ansible-lint`, and policy checks.
- `security` — Gitleaks plus dependency/container scanning when applicable.
- `test` — role/playbook tests where available.
- `release-evidence` — confirms change ticket, risk tier, maintenance window, and rollback plan for production paths.

## Branch-protection settings

- Require a pull request and three approvals.
- Require CODEOWNER review, current approval after push, and resolved conversations.
- Require all named status checks.
- Restrict pushes to `main`; prohibit force pushes and deletion.
- Require signed commits where organizational policy supports it.

## Change risk tiers

| Tier | Examples | Deployment rule |
| --- | --- | --- |
| 0 | Documentation, dashboards without alert routing | Normal PR controls. |
| 1 | Read-only collection, non-paging metrics | Canary recommended. |
| 2 | Alert rules, service configuration, packages | Mandatory canary, health gate, documented rollback. |
| 3 | Cluster topology, PostgreSQL/Consul/OpenBao HA, authentication | Maintenance window, pre-flight and stop criteria, named incident commander. |

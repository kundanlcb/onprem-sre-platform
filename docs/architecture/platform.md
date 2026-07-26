# Platform Architecture

## Scope

This platform operates hundreds to thousands of on-premise nodes supporting Kafka, HBase, Hadoop/HDFS, ZooKeeper, Ambari, and supporting SRE services. It supports both modern Python 3.10/3.11 hosts and legacy Python 3.5 hosts.

## Control plane

| Domain | Standard |
| --- | --- |
| Automation | AWX on internal Kubernetes; dynamically scheduled execution nodes through Container Groups. |
| Desired state | Git repository, protected `main`, reviewed pull requests, versioned Ansible roles and Ambari JSON. |
| Secrets and SSH identity | OpenBao integrated Raft; short-lived SSH certificates and dynamic credentials. |
| Host source of truth | NetBox or approved dynamic inventory; records role, cluster, rack, environment, and Python capability. |
| Artifact provenance | Internal Harbor registry; signed execution-environment images and release artifacts. |

## Data and observability plane

```text
Host/JVM → vmagent + node_exporter/JMX Exporter → VictoriaMetrics Cluster → vmalert
                                                                  ↓
Grafana ← dashboards/recording rules                          Alertmanager mesh
                                                                  ↓
                                                   GoAlert → Mattermost/Asterisk
```

Z-score anomaly alerts are supplementary signals. Core availability, quorum, replication, capacity, and data-safety alerts remain explicit threshold/SLO alerts.

## Stateful control plane

```text
PostgreSQL nodes ← Patroni → Consul (3 or 5 voting nodes)
       ↓                         ↓
   HAProxy health checks ← Patroni REST API
```

Planned work uses Patroni switchover. Emergency failover requires a data-loss review. Use a watchdog and tested fencing strategy to reduce split-brain risk.

## Python routing contract

| Host class | Inventory group | Permitted execution |
| --- | --- | --- |
| Python 3.6+ | `modern_linux` | Standard Ansible modules and facts. |
| Python 3.5 | `legacy_py35` | `ansible.builtin.raw` only. No Python module transfer or fact gathering. |

Every new host must be classified before it can receive automation.

# Production Operations Standards

## Every mutating workflow must

- Be idempotent and safe to repeat.
- Use a serial/canary strategy aligned to cluster and rack failure domains.
- Check quorum, replication, disk/headroom, maintenance state, and active incidents first.
- Capture before/after versions and health evidence.
- Halt automatically if its health gate fails.
- Have a tested rollback or documented safe-stop procedure.
- Avoid concurrent mutation of one cluster without an approved coordination lock.

## Stateful change gates

| Platform | Minimum gate before each batch |
| --- | --- |
| Kafka | Controller health, ISR/under-replicated bounds, reassignment state, rack-aware batch size. |
| HDFS | NameNode HA healthy, safe mode off, DataNode headroom, replication health. |
| HBase | Active master, stable region assignment, RegionServer health, bounded compaction/GC load. |
| ZooKeeper | Quorum and leader stable; never take quorum risk. |
| PostgreSQL | Patroni leader lock healthy, replica lag within policy, current backup; planned work uses switchover. |
| OpenBao | Raft quorum healthy, recovery evidence available, audit delivery healthy. |

## Recovery practice

Backups are accepted only after automated restore tests. Schedule restores for PostgreSQL, OpenBao, Git service, Harbor, VictoriaMetrics, and critical configuration repositories.

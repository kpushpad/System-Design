# Consistency Models, CAP & ACID

> Sources: `SQL_DB_interview_questions.md`, `Topic_vise_System_design.md`, `Tagged_Document.md`

## 1. CAP theorem
During a **network Partition**, a system must choose **Consistency** (reject or stall some requests) or **Availability** (answer, possibly with stale data).
- **CP** examples: Spanner, etcd, ZooKeeper, HBase/Bigtable (single-row), MongoDB with majority concern.
- **AP** examples: Cassandra/Dynamo (tunable), Redis Cluster, DNS.
- **PACELC** extends CAP: if **P**artition → A vs C; **E**lse → **L**atency vs **C**onsistency. Cassandra = PA/EL; Spanner = PC/EC.
- Link: [CAP theorem](https://lnkd.in/g3hmVamx)

## 2. Consistency ladder (strongest → weakest)
```
Strict serializability  – txns appear serial AND respect real-time order (Spanner external consistency)
        ↓               (plain serializability does NOT guarantee real-time order)
Linearizability         – single-object ops, real-time order respected
        ↓
Sequential consistency  – one global order agreed by all, not necessarily real-time
        ↓
Causal consistency      – only cause→effect order preserved
        ↓
Eventual consistency    – replicas converge eventually
```
Client-centric guarantees between causal and eventual: **read-your-writes**, **monotonic reads**, **monotonic writes**, **writes-follow-reads**.

## 3. Strong vs weak vs eventual
| Model | Read after write | Example |
|---|---|---|
| Strong | Always sees latest | Spanner, single-leader sync replication |
| Weak | May never see it | Live video/VoIP frames, best-effort caches |
| Eventual | Sees it after propagation delay | DNS, Cassandra CL=ONE, async replicas |

Links: [Strong vs eventual](https://lnkd.in/gJ-uXQXZ) · [Consistency patterns](https://systemdesign.one/consistency-patterns/) · [Hazelcast JCache](https://hazelcast.com/blog/jcache/)

## 4. Quorum math (Dynamo-style)
- N = replicas, W = write acks, R = read replies.
- **R + W > N** → read and write sets overlap → you read the latest acknowledged write (absent sloppy quorum).
- Cassandra RF=3: QUORUM writes (2) + QUORUM reads (2) = 4 > 3.

## 5. ACID
| | Meaning |
|---|---|
| Atomicity | All or nothing |
| Consistency | Invariants/constraints hold before and after |
| Isolation | Concurrent txns don't interfere (see isolation levels in `05_Databases/00_Fundamentals/Concurrency_Control_and_Locking.md`) |
| Durability | Committed data survives crashes (WAL) |

**BASE** (NoSQL counterpart): Basically Available, Soft state, Eventually consistent.
Link: [ACID transactions](https://lnkd.in/gMe2JqaF)

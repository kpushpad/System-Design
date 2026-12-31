# Non-Functional Requirements (NFRs) & Reliability Metrics

> Sources: `Training.md`, `Mirco_service_Architecture.md`, `Topic_vise_System_design.md`, `Tagged_Document.md`, `Tagged_Document_#2.md`

## 1. Functional vs non-functional
- **Functional**: *what* the system does (upload file, book seat, send message).
- **Non-functional ("-ilities")**: *how well* it does it.

| NFR | Question it answers | Typical lever |
|---|---|---|
| Scalability | Can it handle 10× load? | Horizontal scaling, sharding, caching |
| Availability | % of time it serves requests (99.9% ≈ 8.7 h/yr down; 99.99% ≈ 52 min/yr) | Redundancy, failover, multi-region |
| Reliability | Does it do the right thing, even under faults? | Replication, idempotency, retries |
| Fault tolerance | Keeps working when parts fail | Replicas, circuit breakers, bulkheads |
| Latency | How fast is one request? (P50/P95/P99) | Caching, locality, async |
| Throughput | How many requests/sec (TPS, QPS, TPM)? | Parallelism, batching, partitions |
| Consistency | Do all readers see the same data? | Quorums, consensus (see `01_Distributed_Systems/01_...`) |
| Durability | Is acknowledged data ever lost? | WAL, sync replication, backups |
| Maintainability / Flexibility / Testability | Can we change it safely? | Modularity, clean architecture, contracts |
| Observability | Can we tell what it's doing? | Logs, metrics, traces |
| Security / Data isolation | Who can see what? | AuthN/Z, tenancy isolation, encryption |
| Cost | $ per request / per GB | Right-sizing, tiered storage |

## 2. Architecture characteristic categories
- **Operational**: availability, performance, scalability, recoverability.
- **Structural**: configurability, extensibility, maintainability, portability.
- **Cross-cutting**: security, privacy, legal/compliance, accessibility.
- Link: [Architecture characteristics](https://www.linkedin.com/posts/rocky-bhatia-a4801010_%3F%3F%3F%3F%3F%3F%3F%3F-%3F%3F%3F%3F%3F%3F%3F%3F%3F%3F%3F%3F-activity-7118558324484128770-4w8P/)

## 3. Latency vs throughput
- **Latency**: time per request. Track percentiles (P95, P99), not averages. SLAs are usually written on P99.
- **Throughput**: work per unit time, e.g. 100K TPM/QPM.
- Link: [Latency vs Throughput](https://lnkd.in/g_amhAtN)

## 4. SLI / SLO / SLA & error budgets
- **SLI**: measured indicator (e.g. % requests < 300 ms).
- **SLO**: internal target for the SLI (99.9%).
- **SLA**: contract with customers, usually looser than the SLO, with penalties.
- **Error budget** = 1 − SLO. Spend it on releases; freeze changes when it runs out (Google SRE practice).

## 5. Incident metrics (MTTx)
| Metric | Meaning |
|---|---|
| **MTTD** | Mean Time To Detect |
| **MTTR** | Mean Time To Repair/Recover |
| **MTTF** | Mean Time To Failure (non-repairable) |
| **MTBF** | Mean Time Between Failures (repairable) = MTTF + MTTR |

Link: [MTTD vs MTTF vs MTBF vs MTTR](https://alertops.com/mttd-vs-mttf-vs-mtbf-vs-mttr/)

## 6. Real-world scale reference points (from my notes)
Use these for back-of-envelope estimates.

| Service type | Load | Fleet |
|---|---|---|
| Light token/identity service | ~450M req/hr (~12B/day) | 2,500 boxes × 6 vCPU/32 GB |
| Light velocity/risk service | 700M–1B req/hr (~2M req/box/hr) | 2,000 boxes × 3 vCPU/16 GB |
| Heavy processing service | ~2M req/hr (~10K req/box/hr) | 800 boxes × ~3 vCPU/16 GB |
| Small compliance service | ~1M req/day | 20 boxes × 4 vCPU/8 GB |
| Kafka (company-wide) | ~15T messages/day | — |
| Logging/tracing (CAL) | ~30 PB/day | — |

**Takeaway:** requests per box per hour vary ~200× between "light" and "heavy" services. Always estimate cost per request, not just QPS.

## 7. Fallacies of distributed computing
The network is reliable, latency is zero, bandwidth is infinite, the network is secure, topology doesn't change, there is one administrator, transport cost is zero, the network is homogeneous.
Link: [Fallacies post](https://www.linkedin.com/posts/s245456_distributedsystems-resilientarchitecture-activity-7091424029676355584-wPyL/)

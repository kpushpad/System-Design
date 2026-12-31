# System-Design
# System Design · Distributed Systems · Microservices: Catalog

My hypernotes (43 files) reorganized into one catalog. The structure follows the topic flow of the System Design Primer, DDIA, and microservices.io: **foundations → distributed-systems theory → architecture patterns → scalability/resiliency → building blocks (DBs, messaging, networking, cloud) → case studies → interview prep**.

> Legend: each file starts with `> Sources:` naming the original note(s). Notes marked **Correction** fix earlier inaccuracies found while researching.

## Suggested learning path
1. `00_Foundations`: principles, NFRs, architectural styles
2. `01_Distributed_Systems`: CAP → partitioning → replication → consensus → clocks → locks → transactions
3. `02_Microservices`: fundamentals → pattern catalog → data/communication patterns
4. `03_Scalability` + `04_Resiliency`
5. `05_Databases` → `06_Messaging_and_Streaming` → `07_Networking_and_Realtime` → `08_Cloud_GCP`
6. `09_Case_Studies`: apply everything
7. `10_Interview_Prep`: framework, mock interviewer, DSA/LLD/Java

## Table of contents

### 00 · Foundations
- [Principles & Architect Mindset](00_Foundations/01_Principles_and_Mindset.md): KISS, YAGNI, SOLID; what top architects do
- [Non-Functional Requirements](00_Foundations/02_Non_Functional_Requirements.md): -ilities, SLO/SLA, MTTx, real scale numbers
- [Architectural Styles](00_Foundations/03_Architectural_Styles.md): monolith, modular monolith, clean, EDA, serverless, ArchiMate

### 01 · Distributed Systems
- [Consistency Models & CAP](01_Distributed_Systems/01_Consistency_Models_and_CAP.md)
- [Partitioning & Consistent Hashing](01_Distributed_Systems/02_Partitioning_and_Consistent_Hashing.md): token ring, vnodes, Redis slots, DHTs
- [Replication & Anti-Entropy](01_Distributed_Systems/03_Replication_and_Anti_Entropy.md): quorum, Merkle trees, gossip, erasure coding
- [Consensus & Coordination](01_Distributed_Systems/04_Consensus_and_Coordination.md): Paxos, Raft, ZAB, ZooKeeper, etcd, KRaft
- [Time, Clocks & Ordering](01_Distributed_Systems/05_Time_Clocks_and_Ordering.md): Lamport, vector, HLC, TrueTime
- [Distributed Locking](01_Distributed_Systems/06_Distributed_Locking.md): Redlock, fencing tokens, DB-as-lock
- [Distributed Transactions](01_Distributed_Systems/07_Distributed_Transactions.md): 2PC/3PC, Spanner, dual-write
- [CRDT & Collaborative Editing](01_Distributed_Systems/08_CRDT_and_Collaborative_Editing.md): Google Docs design
- [Unique ID Generation](01_Distributed_Systems/09_Unique_ID_Generation.md): Snowflake, UUIDv7
- [Probabilistic Data Structures](01_Distributed_Systems/10_Probabilistic_Data_Structures.md): Bloom math, CMS, HLL, Top-K

### 02 · Microservices
- [Fundamentals](02_Microservices/01_Microservices_Fundamentals.md): DDD, decomposition checklist, scale cube
- [Design Patterns Catalog](02_Microservices/02_Design_Patterns_Catalog.md): all patterns + problem→pattern lookup
- [Data Management Patterns](02_Microservices/03_Data_Management_Patterns.md): Saga, CQRS, event sourcing, outbox/CDC
- [Communication Patterns](02_Microservices/04_Communication_Patterns.md): REST/gRPC/GraphQL, API gateway, BFF, discovery
- [Migration Patterns](02_Microservices/05_Migration_Patterns.md): Strangler, ACL
- [Deployment & Observability](02_Microservices/06_Deployment_and_Observability.md): sidecar, mesh, tracing

### 03 · Scalability
- [Scaling Fundamentals](03_Scalability/01_Scaling_Fundamentals.md) · [Caching](03_Scalability/02_Caching.md) · [Rate Limiting & Traffic Control](03_Scalability/03_Rate_Limiting_and_Traffic_Control.md)

### 04 · Resiliency
- [Resiliency Patterns](04_Resiliency/01_Resiliency_Patterns.md): circuit breaker, retry, bulkhead, fail-open/closed, DR

### 05 · Databases ([index](05_Databases/README.md))
- Fundamentals: [Selection Guide](05_Databases/00_Fundamentals/Database_Selection_Guide.md) · [LSM vs B-Tree](05_Databases/00_Fundamentals/Storage_Engines_LSM_vs_BTree.md) · [Indexing](05_Databases/00_Fundamentals/Indexing.md) · [Concurrency, Isolation, OCC vs PCC](05_Databases/00_Fundamentals/Concurrency_Control_and_Locking.md)
- [SQL & ORM](05_Databases/Relational_SQL/SQL_and_ORM.md) · [Cassandra](05_Databases/Cassandra/Cassandra.md) · [MongoDB](05_Databases/MongoDB/MongoDB.md) · [Redis](05_Databases/Redis/Redis.md)
- GCP: [Spanner](05_Databases/Google_Cloud_Databases/Spanner.md) · [Bigtable](05_Databases/Google_Cloud_Databases/Bigtable.md) · [BigQuery](05_Databases/Google_Cloud_Databases/BigQuery.md)
- [Time-Series & InfluxDB](05_Databases/Time_Series/Time_Series_and_InfluxDB.md) · [Storage Architecture Comparison](05_Databases/Time_Series/Storage_Architecture_Comparison.md)
- [Elasticsearch / Lucene](05_Databases/Search_Elasticsearch/Elasticsearch_Lucene.md)

### 06 · Messaging & Streaming
- [Kafka](06_Messaging_and_Streaming/Kafka.md) · [Kafka vs RabbitMQ vs Redis](06_Messaging_and_Streaming/Messaging_Systems_Comparison.md) · [Stream & Batch Processing](06_Messaging_and_Streaming/Stream_and_Batch_Processing.md)

### 07 · Networking & Real-Time
- [Real-Time Protocols](07_Networking_and_Realtime/Realtime_Communication_Protocols.md): WebSocket, SSE, MQTT, WebRTC, gRPC
- [Video Streaming](07_Networking_and_Realtime/Video_Streaming.md) · [Geospatial Indexing](07_Networking_and_Realtime/Geospatial_Indexing.md)

### 08 · Cloud (GCP)
- [GCP Fundamentals](08_Cloud_GCP/GCP_Fundamentals.md)

### 09 · Case Studies ([index](09_Case_Studies/README.md))
- [Dropbox](09_Case_Studies/Dropbox_File_Storage.md) · [Instagram/TikTok](09_Case_Studies/Instagram_TikTok.md) · [Auction](09_Case_Studies/Auction_Bid_System.md) · [Seat Booking](09_Case_Studies/Ticket_Seat_Booking.md) · [Other systems](09_Case_Studies/Other_Systems_Links.md)

### 10 · Interview Prep
- [System Design Interview Framework](10_Interview_Prep/System_Design_Interview_Framework.md) · [Mock Interviewer Prompt](10_Interview_Prep/Principal_Engineer_Mock_Interviewer_Prompt.md)
- [Low-Level Design](10_Interview_Prep/Low_Level_Design.md) · [DSA Resources](10_Interview_Prep/DSA_Resources.md) · [Java 9→17](10_Interview_Prep/Java.md)

### 11 · Resources
- [Books, Papers & Blogs](11_Resources/Books_Papers_and_Blogs.md) · [Videos & Talks](11_Resources/Videos_and_Talks.md)

### Appendix
- [LLM & AI Notes](Appendix/LLM_and_AI_Notes.md) · [Linux Commands](Appendix/Linux_Commands.md)

---

## Original note → new location
| Original | Now in |
|---|---|
| Basic_notes, Training, What_Top-Tier_Software_Architects… | 00_Foundations |
| Archimate, All_Patterns_list | 00_Foundations/03, 02_Microservices/02 |
| Mirco_service_Architecture, Micro_service_design_pattern_details | 02_Microservices |
| Topic_vise_System_design, Tagged_Document, Tagged_Document_#2 | split across all sections by topic |
| Must_to_know, Misc_Read | split by topic (locking, Bloom, Redis, Kafka, ZooKeeper, OLAP…) |
| 31. (fencing token, Raft) | 01_Distributed_Systems/04 & 06 |
| Cassandra, Cassandra_consistent_hashing | 05_Databases/Cassandra, 01_Distributed_Systems/02 |
| Mongo_DB | 05_Databases/MongoDB |
| REDIS__ | 05_Databases/Redis (+ RocksDB → Storage Engines) |
| DataBase_Locking, Optimistic_vs_pessimistic_locking, SQL_DB_interview_questions | 05_Databases/00_Fundamentals/Concurrency…, Relational_SQL, Spanner |
| GCP_Architecture_Read | Bigtable, BigQuery |
| Time_series_Database, InfluxDB_vs_… | 05_Databases/Time_Series |
| Elastic_search… | 05_Databases/Search_Elasticsearch |
| Bloom_filter_calcution, CRDT | 01_Distributed_Systems/10, 08 |
| KAFKA | 06_Messaging_and_Streaming/Kafka |
| Design_system (geo) | 07_Networking_and_Realtime/Geospatial_Indexing |
| Instagram_Design | 07/Video_Streaming, 09/Instagram_TikTok |
| DropBox_Design, Design_Specific_system | 09_Case_Studies |
| GCP_Training | 08_Cloud_GCP |
| Interview_skill, Interview_new, DSA_interview_questions, Design_patterns_for_coding, Java_17_Training, Java_interview_questions, links.txt | 10_Interview_Prep |
| YouTube_Vedic_links | 11_Resources/Videos_and_Talks |
| 31._LLM, Linux_command | Appendix (secrets removed) |
| Kamal_Kumar_Pushpad_Resume… | *Not included* (personal document, not study material) |

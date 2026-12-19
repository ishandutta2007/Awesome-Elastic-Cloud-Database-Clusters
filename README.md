# Awesome-Elastic-Cloud-Database-Clusters

## Top Elastic Cloud Database Clusters Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Serverless & Auto-Scaling Database Clusters, Storage-Compute Disaggregation, Copy-on-Write Database Branching, Distributed SQL/NoSQL & Kubernetes Database Operators*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Elastic Cloud Database Clusters**. These database engines and cloud-native control planes decouple compute from storage, dynamically scale vCPUs and memory on traffic bursts (including scale-to-zero), support instant copy-on-write branching, and shard horizontally across multi-region clusters without downtime.



**Examples** include MongoDB Atlas Flex Clusters, Neon, PlanetScale, Turso, TiDB Serverless, Upstash, CockroachDB Serverless, Supabase, Fauna, and Amazon DynamoDB (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, decoupled storage-compute Postgres/MySQL/SQLite engines (Neon, OrioleDB, Vitess, TiDB, libSQL/sqld), distributed NewSQL/NoSQL clusters (YugabyteDB, CockroachDB, ScyllaDB, FerretDB), and self-healing Kubernetes database operators (CloudNativePG, Zalando Postgres Operator, Percona Operators, KubeBlocks) — ideal for database architects, platform engineers, SREs, and SaaS builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Paid Tier Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon DynamoDB](https://amazon.com)** | Fully managed serverless NoSQL key-value and document database offering on-demand auto-scaling throughput, single-digit millisecond latency, and multi-region Global Tables. | On-Demand: $0.125/M RRUs, $0.625/M WRUs; Provisioned: $0.00013/RCU-hr, $0.00065/WCU-hr; $0.25/GB-mo storage | Always-free: 25 GB storage, 25 WCU, 25 RCU, 2.5M Streams reads/mo | ~$2.8T–$3T market cap (Amazon; AWS ~$128.7B annual revenue) |
| **[MongoDB Atlas Flex Clusters & Serverless](https://mongodb.com)** | Elastic, dynamically scaling MongoDB Atlas tier that automatically bursts compute resources to handle unpredictable workloads while maintaining predictable, capped monthly costs. | Flex: ~$8/mo ($0.011/hr) up to $30/mo cap; Dedicated M10: ~$57/mo ($0.08+/hr) | M0 Free Forever: 512 MB storage, shared vCPU/RAM, 500 connections, 100 ops/sec (pauses after 30 days idle) | ~$20.8B–$27.3B market cap (MongoDB Inc.; $2.46B–$2.50B FY26 revenue) |
| **[Supabase](https://supabase.com)** | Cloud Postgres developer platform bundling auto-scaling compute add-ons, Supavisor connection pooling, read replicas, auth, storage, and real-time subscriptions. | Pro: $25/mo per org (includes $10 compute credit) | Free Forever: 2 active projects, 500 MB DB, 1 GB file storage, 5 GB egress, 50k MAUs, 500k Edge Function invocations/mo (pauses after 7 days idle) | ~$10.5B valuation ($150M–$395M est. ARR) |
| **[CockroachDB Serverless & Dedicated](https://cockroachlabs.com)** | Distributed, survivable SQL database offering elastic Request Unit (RU) auto-scaling, multi-region ACID transactions, and automated shard rebalancing. | Basic (Serverless): $0 base + usage; Standard: ~$0.18/hr per provisioned vCPU | Basic Free Tier: 50M Request Units (RUs)/mo, 10 GiB storage, scales to zero | ~$5B valuation (Cockroach Labs; $150M–$160M+ est. revenue) |
| **[TiDB Cloud Serverless (PingCAP)](https://pingcap.com)** | Elastic, MySQL-compatible distributed HTAP database automatically scaling compute and storage independently from zero to massive analytical and transactional throughput. | Starter (Serverless): ~$0.10/M RUs, ~$0.20/GiB-mo row storage, ~$0.05/GiB-mo columnar storage | Starter Free Tier: up to 5 free instances, 250M RUs/mo, 25 GiB row storage, 25 GiB columnar storage | ~$3B valuation (PingCAP; $340M–$640M+ funding) |
| **[Neon](https://neon.tech)** | Serverless PostgreSQL platform separating storage and compute to deliver instant auto-scaling, scale-to-zero idle suspension, and copy-on-write database branching in milliseconds. | Launch: $0.106/CU-hr compute, $0.35/GB-mo storage (pay-as-you-go) | Free Forever: 100 projects, 100 CU-hrs/mo, 1 GB storage/project (20 GB total) | $1B (acquired by Databricks; $25M–$46M est. ARR) |
| **[PlanetScale](https://planetscale.com)** | Cloud-native MySQL & Postgres platform powered by Vitess offering horizontal sharding, non-blocking schema migrations, read-only regions, and instant database branching. | Postgres Single Node: $5/mo (PS-5, 10 GB storage); Postgres HA: $15/mo; Vitess: $39/mo (PS-10) | Discontinued (no free tier or free trial; minimum $5/mo paid plan) | ~$1B est. private valuation ($105M–$185M funding) |
| **[Turso](https://turso.tech)** | Edge-hosted, multi-tenant SQLite database platform built on open-source `libSQL` supporting instant per-tenant database creation, embedded replicas, and global read replication. | Developer: $4.99/mo (annual billing) | Starter Free Forever: 100 databases, 5 GB total storage | ~$10M–$17M est. valuation prior to Oct 2026 Supabase acquisition (~$3.4M est. ARR) |
| **[Upstash](https://upstash.com)** | Serverless Redis, Kafka, Vector, and QStash data platform engineered specifically for edge and serverless runtimes with per-request pricing, HTTP/REST APIs, and multi-region replication. | Pay-As-You-Go: $0.20/100k commands, $0.25/GB-mo storage; Fixed: $10/mo (250 MB) | Free Forever: 1 database, 500k commands/mo, 250 MB data, 10 GB bandwidth/mo, 10k commands/sec | $11.9M funding ($1M+ ARR) |
| **[Fauna](https://fauna.com)** | Globally distributed serverless document-relational database delivering strict ACID consistency, multi-region active-active reads/writes, and zero-ops capacity management. | Historical: $25–$50/mo (Pro) or $150/mo (Startup); managed service shut down May 30, 2025 | Historical Free Tier: 5 databases, 1–5 GB storage, 100k TROs / 50k TWOs / 500k TCOs | $60M funding ($6M–$15M est. ARR; managed cloud sunset May 30, 2025) |



## Open-Source GitHub Projects



- **[Neon (`neondatabase/neon`)](https://github.com)**  

  Flagship open-source serverless PostgreSQL storage and compute engine written in Rust featuring Pageserver/Safekeeper cloud storage separation, instant branching, and scale-to-zero support.



- **[Vitess (`vitessio/vitess`)](https://github.com)**  

  CNCF graduated open-source database clustering system for horizontally scaling MySQL across Kubernetes and cloud regions with VTGate connection pooling and live resharding.



- **[TiDB (`pingcap/tidb`)](https://github.com)**  

  Cloud-native, MySQL-compatible open-source distributed HTAP database separating stateless SQL compute nodes from TiKV/TiFlash distributed storage for elastic scaling.



- **[libSQL & `sqld` (Turso)](https://github.com)**  

  Open-source, open-contribution fork of SQLite featuring an HTTP/gRPC server (`sqld`), primary-to-edge embedded replica sync, and multi-tenant database-per-user architecture.



- **[YugabyteDB (`yugabyte/yugabytedb`)](https://github.com)**  

  High-performance, Apache 2.0-licensed distributed SQL database built on PostgreSQL and Raft consensus offering elastic node scaling, geo-partitioning, and active-active multi-region writes.



- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  

  Resilient distributed SQL database engineered for horizontal scale, automated range splitting/rebalancing, and multi-datacenter survivability.



- **[CloudNativePG](https://github.com)**  

  CNCF open-source Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with rolling updates, automated failover, and PgBouncer pooling.



- **[KubeBlocks (`apecloud/kubeblocks`)](https://github.com)**  

  Unified open-source Kubernetes operator for managing elastic cloud database clusters across PostgreSQL, MySQL, MongoDB, Redis, Kafka, ClickHouse, and Qdrant with horizontal/vertical scaling.



- **[Zalando Postgres Operator](https://github.com)**  

  Battle-tested open-source Kubernetes operator automating Patroni-backed PostgreSQL clusters, volume auto-expansion, connection pooling, and S3 logical/WAL backups.



- **[Percona Operators (MongoDB, MySQL, PostgreSQL)](https://github.com)**  

  Production-hardened open-source Kubernetes operators automating sharded MongoDB clusters, Percona XtraDB MySQL clusters, and PostgreSQL with automated backups and scaling.



- **[FerretDB](https://github.com)**  

  Truly open-source (Apache 2.0) MongoDB-compatible document database proxy built on PostgreSQL/SQLite, enabling elastic document workloads over cloud-native Postgres clusters.



- **[OrioleDB](https://github.com)**  

  Next-generation open-source PostgreSQL storage engine introducing undo-log MVCC, lock-free page reads, and native S3 object-storage decoupling for cloud-native elastic Postgres.



- **[ScyllaDB](https://github.com)**  

  Ultra-fast, open-source C++ wide-column NoSQL database drop-in compatible with Apache Cassandra and Amazon DynamoDB (`Alternator`) APIs with shard-per-core elastic scaling.



- **[Apache Cassandra](https://github.com)**  

  Industry-standard open-source distributed NoSQL database delivering linear horizontal scalability, masterless ring architecture, and tunable multi-region consistency.



- **[Valkey](https://github.com)**  

  Linux Foundation-backed, BSD-licensed open-source distributed in-memory key-value datastore supporting multi-threaded throughput and elastic cluster slot resharding.



- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com)**  

  Modern, ultra-fast open-source in-memory datastore compatible with Redis and Memcached APIs designed to scale vertically across multi-core cloud instances with minimal memory overhead.



- **[Kvrocks (Apache Kvrocks)](https://github.com)**  

  Open-source Redis-compatible distributed key-value database backed by RocksDB SSD storage, enabling large, cost-elastic clusters without pure-RAM limits.



- **[Dolt (`dolthub/dolt`)](https://github.com)**  

  Open-source MySQL-compatible SQL database with Git-like branching, cloning, diffing, and merging for instant copy-on-write database environments.



- **[DBLab Engine (Postgres.ai)](https://github.com)**  

  Open-source thin-cloning engine using ZFS/LVM copy-on-write snapshots to provision multi-terabyte PostgreSQL branches in seconds.



- **[Supabase (Self-Hosted Stack)](https://github.com)**  

  Complete open-source Postgres platform bundling Supavisor connection pooling, PostgREST, Realtime, Storage, Auth, and Edge Functions for self-hosted cloud deployments.



### Additional Strong Open-Source Options



- **[Citus (`citusdata/citus`)](https://github.com)** — Open-source PostgreSQL extension transforming Postgres into a distributed database with transparent table sharding and parallel query execution.

- **[TiKV (`tikv/tikv`)](https://github.com)** — CNCF graduated distributed transactional key-value database written in Rust powering TiDB's elastic storage layer.

- **[FoundationDB (Apple)](https://github.com)** — Battle-tested open-source distributed transactional key-value store serving as the scalable storage layer behind Snowflake, Tigris, and CouchDB.

- **[Pigsty](https://github.com)** — Battery-included, open-source PostgreSQL distribution and RDS alternative featuring automated Patroni HA, Prometheus/Grafana observability, and PITR backups.

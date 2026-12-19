<p align="center">
  <img src="assets/banner.svg" alt="Awesome Elastic Cloud Database Clusters Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Elastic-Cloud-Database-Clusters/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Elastic-Cloud-Database-Clusters?style=flat-square&logo=github" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Elastic-Cloud-Database-Clusters/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Elastic Cloud Database Clusters

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects for Serverless Databases, Auto-Scaling Clusters, Storage-Compute Disaggregation, Copy-on-Write Database Branching, Distributed SQL/NoSQL & Kubernetes Database Operators.**

**Last updated: December 2026**

This repository tracks the leading **serverless database platforms**, **elastic cloud database clusters**, and **open-source distributed database engines**. Modern cloud-native data planes decouple compute from storage, dynamically scale vCPUs and memory on traffic bursts (including scale-to-zero), support instant copy-on-write branching, and shard horizontally across multi-region clusters without downtime.

Whether you are a **database architect**, **platform engineer**, **SRE**, or **SaaS builder** evaluating **MongoDB Atlas, Neon, PlanetScale, Turso, TiDB Serverless, Upstash, CockroachDB, Supabase, or Amazon DynamoDB**, or self-hosting with **Kubernetes database operators** and **open-source NewSQL/NoSQL engines**, this guide provides pricing, free-tier limits, company scale, and GitHub popularity in one place.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global cloud database and Database-as-a-Service (DBaaS) market is estimated at **$28.5B–$29.5B in 2026** (up from ~$24B–$25.5B in 2025), growing at a **16%–19.6% CAGR** driven by serverless adoption, real-time analytics, and AI/ML workloads. The sector exhibits a **dual market structure**: **concentrated** at the underlying hyperscaler infrastructure layer (AWS, Microsoft Azure, Google Cloud), yet **highly fragmented** at the specialized and multi-cloud DBaaS layer where independent vendors and open-source ecosystems compete on developer experience, storage-compute disaggregation, and workload-specific performance.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Paid Tier Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon DynamoDB](https://aws.amazon.com/dynamodb/)** | Fully managed serverless NoSQL key-value and document database offering on-demand auto-scaling throughput, single-digit millisecond latency, and multi-region Global Tables. | On-Demand: $0.125/M RRUs, $0.625/M WRUs; Provisioned: $0.00013/RCU-hr, $0.00065/WCU-hr; $0.25/GB-mo storage | Always-free: 25 GB storage, 25 WCU, 25 RCU, 2.5M Streams reads/mo | ~$2.8T–$3T market cap (Amazon; AWS ~$128.7B annual revenue) |
| **[MongoDB Atlas Flex Clusters & Serverless](https://mongodb.com)** | Elastic, dynamically scaling MongoDB Atlas tier that automatically bursts compute resources to handle unpredictable workloads while maintaining predictable, capped monthly costs. | Flex: ~$8/mo ($0.011/hr) up to $30/mo cap; Dedicated M10: ~$57/mo ($0.08+/hr) | M0 Free Forever: 512 MB storage, shared vCPU/RAM, 500 connections, 100 ops/sec (pauses after 30 days idle) | ~$20.8B–$27.3B market cap (MongoDB Inc.; $2.46B–$2.50B FY26 revenue) |
| **[Supabase](https://supabase.com)** | Cloud Postgres developer platform bundling auto-scaling compute add-ons, Supavisor connection pooling, read replicas, auth, storage, and real-time subscriptions. | Pro: $25/mo per org (includes $10 compute credit) | Free Forever: 2 active projects, 500 MB DB, 1 GB file storage, 5 GB egress, 50k MAUs, 500k Edge Function invocations/mo (pauses after 7 days idle) | ~$10.5B valuation ($150M–$395M est. ARR) |
| **[CockroachDB Serverless & Dedicated](https://cockroachlabs.com)** | Distributed, survivable SQL database offering elastic Request Unit (RU) auto-scaling, multi-region ACID transactions, and automated shard rebalancing. | Basic (Serverless): $0 base + usage; Standard: ~$0.18/hr per provisioned vCPU | Basic Free Tier: 50M Request Units (RUs)/mo, 10 GiB storage, scales to zero | ~$5B valuation (Cockroach Labs; $150M–$160M+ est. revenue) |
| **[TiDB Cloud Serverless (PingCAP)](https://pingcap.com)** | Elastic, MySQL-compatible distributed HTAP database automatically scaling compute and storage independently from zero to massive analytical and transactional throughput. | Starter (Serverless): ~$0.10/M RUs, ~$0.20/GiB-mo row storage, ~$0.05/GiB-mo columnar storage | Starter Free Tier: up to 5 free instances, 250M RUs/mo, 25 GiB row storage, 25 GiB columnar storage | ~$3B valuation (PingCAP; $340M–$640M+ funding) |
| **[Neon](https://neon.tech)** | Serverless PostgreSQL platform separating storage and compute to deliver instant auto-scaling, scale-to-zero idle suspension, and copy-on-write database branching in milliseconds. | Launch: $0.106/CU-hr compute, $0.35/GB-mo storage (pay-as-you-go) | Free Forever: 100 projects, 100 CU-hrs/mo, 1 GB storage/project (20 GB total) | $1B (acquired by Databricks; $25M–$46M est. ARR) |
| **[PlanetScale](https://planetscale.com)** | Cloud-native MySQL & Postgres platform powered by Vitess offering horizontal sharding, non-blocking schema migrations, read-only regions, and instant database branching. | Postgres Single Node: $5/mo (PS-5, 10 GB storage); Postgres HA: $15/mo; Vitess: $39/mo (PS-10) | Discontinued (no free tier or free trial; minimum $5/mo paid plan) | ~$1B est. private valuation ($105M–$185M funding) |
| **[Turso](https://turso.tech)** | Edge-hosted, multi-tenant SQLite database platform built on open-source `libSQL` supporting instant per-tenant database creation, embedded replicas, and global read replication. | Developer: $4.99/mo (annual billing) | Starter Free Forever: 100 databases, 5 GB total storage | ~$10M–$17M est. valuation prior to Oct 2026 Supabase acquisition (~$3.4M est. ARR) |
| **[Upstash](https://upstash.com)** | Serverless Redis, Kafka, Vector, and QStash data platform engineered specifically for edge and serverless runtimes with per-request pricing, HTTP/REST APIs, and multi-region replication. | Pay-As-You-Go: $0.20/100k commands, $0.25/GB-mo storage; Fixed: $10/mo (250 MB) | Free Forever: 1 database, 500k commands/mo, 250 MB data, 10 GB bandwidth/mo, 10k commands/sec | $11.9M funding ($1M+ ARR) |
| **[Fauna](https://fauna.com)** | Globally distributed serverless document-relational database delivering strict ACID consistency, multi-region active-active reads/writes, and zero-ops capacity management. | Historical: $25–$50/mo (Pro) or $150/mo (Startup); managed service shut down May 30, 2025 | Historical Free Tier: 5 databases, 1–5 GB storage, 100k TROs / 50k TWOs / 500k TCOs | $60M funding ($6M–$15M est. ARR; managed cloud sunset May 30, 2025) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Supabase (`supabase/supabase`)](https://github.com/supabase/supabase)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers)  
  Complete open-source Postgres platform bundling Supavisor connection pooling, PostgREST, Realtime, Storage, Auth, and Edge Functions for self-hosted cloud deployments.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Ultra-fast open-source columnar OLAP database management system supporting elastic cloud scaling, separated storage/compute, and real-time analytical queries.

- **[TiDB (`pingcap/tidb`)](https://github.com/pingcap/tidb)** [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Cloud-native, MySQL-compatible open-source distributed HTAP database separating stateless SQL compute nodes from TiKV/TiFlash distributed storage for elastic scaling.

- **[SurrealDB (`surrealdb/surrealdb`)](https://github.com/surrealdb/surrealdb)** [![GitHub_Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  Scalable, distributed, multi-model cloud-native database written in Rust supporting relational, document, graph, and vector workloads.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com/cockroachdb/cockroach)** [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  Resilient distributed SQL database engineered for horizontal scale, automated range splitting/rebalancing, and multi-datacenter survivability.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  Modern, ultra-fast open-source in-memory datastore compatible with Redis and Memcached APIs designed to scale vertically across multi-core cloud instances with minimal memory overhead.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  Linux Foundation-backed, BSD-licensed open-source distributed in-memory key-value datastore supporting multi-threaded throughput and elastic cluster slot resharding.

- **[Dolt (`dolthub/dolt`)](https://github.com/dolthub/dolt)** [![GitHub_Stars](https://img.shields.io/github/stars/dolthub/dolt?style=social&color=white)](https://github.com/dolthub/dolt/stargazers)  
  Open-source MySQL-compatible SQL database with Git-like branching, cloning, diffing, and merging for instant copy-on-write database environments.

- **[Neon (`neondatabase/neon`)](https://github.com/neondatabase/neon)** [![GitHub_Stars](https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white)](https://github.com/neondatabase/neon/stargazers)  
  Flagship open-source serverless PostgreSQL storage and compute engine written in Rust featuring Pageserver/Safekeeper cloud storage separation, instant branching, and scale-to-zero support.

- **[Vitess (`vitessio/vitess`)](https://github.com/vitessio/vitess)** [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated open-source database clustering system for horizontally scaling MySQL across Kubernetes and cloud regions with VTGate connection pooling and live resharding.

- **[QuestDB (`questdb/questdb`)](https://github.com/questdb/questdb)** [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  High-performance open-source time-series SQL database engineered for high-throughput ingestion, elastic object-storage tiering, and low-latency analytical queries.

- **[libSQL & `sqld` (`tursodatabase/libsql`)](https://github.com/tursodatabase/libsql)** [![GitHub_Stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white)](https://github.com/tursodatabase/libsql/stargazers)  
  Open-source, open-contribution fork of SQLite featuring an HTTP/gRPC server (`sqld`), primary-to-edge embedded replica sync, and multi-tenant database-per-user architecture.

- **[TiKV (`tikv/tikv`)](https://github.com/tikv/tikv)** [![GitHub_Stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  CNCF graduated distributed transactional key-value database written in Rust powering TiDB's elastic storage layer.

- **[FoundationDB (`apple/foundationdb`)](https://github.com/apple/foundationdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white)](https://github.com/apple/foundationdb/stargazers)  
  Battle-tested open-source distributed transactional key-value store serving as the scalable storage layer behind Snowflake, Tigris, and CouchDB.

- **[PGlite (`electric-sql/pglite`)](https://github.com/electric-sql/pglite)** [![GitHub_Stars](https://img.shields.io/github/stars/electric-sql/pglite?style=social&color=white)](https://github.com/electric-sql/pglite/stargazers)  
  Lightweight WebAssembly-compiled PostgreSQL engine enabling embedded, serverless, and local-first Postgres instances in Node.js, Bun, Deno, and browsers.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com/scylladb/scylladb)** [![GitHub_Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers)  
  Ultra-fast, open-source C++ wide-column NoSQL database drop-in compatible with Apache Cassandra and Amazon DynamoDB (`Alternator`) APIs with shard-per-core elastic scaling.

- **[Citus (`citusdata/citus`)](https://github.com/citusdata/citus)** [![GitHub_Stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  Open-source PostgreSQL extension transforming Postgres into a distributed database with transparent table sharding and parallel query execution.

- **[FerretDB (`FerretDB/FerretDB`)](https://github.com/FerretDB/FerretDB)** [![GitHub_Stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers)  
  Truly open-source (Apache 2.0) MongoDB-compatible document database proxy built on PostgreSQL/SQLite, enabling elastic document workloads over cloud-native Postgres clusters.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com/yugabyte/yugabyte-db)** [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  High-performance, Apache 2.0-licensed distributed SQL database built on PostgreSQL and Raft consensus offering elastic node scaling, geo-partitioning, and active-active multi-region writes.

- **[Apache Cassandra (`apache/cassandra`)](https://github.com/apache/cassandra)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers)  
  Industry-standard open-source distributed NoSQL database delivering linear horizontal scalability, masterless ring architecture, and tunable multi-region consistency.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF open-source Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with rolling updates, automated failover, and PgBouncer pooling.

- **[Pigsty (`Vonng/pigsty`)](https://github.com/Vonng/pigsty)** [![GitHub_Stars](https://img.shields.io/github/stars/Vonng/pigsty?style=social&color=white)](https://github.com/Vonng/pigsty/stargazers)  
  Battery-included, open-source PostgreSQL distribution and RDS alternative featuring automated Patroni HA, Prometheus/Grafana observability, and PITR backups.

- **[Zalando Postgres Operator (`zalando/postgres-operator`)](https://github.com/zalando/postgres-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/zalando/postgres-operator?style=social&color=white)](https://github.com/zalando/postgres-operator/stargazers)  
  Battle-tested open-source Kubernetes operator automating Patroni-backed PostgreSQL clusters, volume auto-expansion, connection pooling, and S3 logical/WAL backups.

- **[Apache Kvrocks (`apache/kvrocks`)](https://github.com/apache/kvrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kvrocks?style=social&color=white)](https://github.com/apache/kvrocks/stargazers)  
  Open-source Redis-compatible distributed key-value database backed by RocksDB SSD storage, enabling large, cost-elastic clusters without pure-RAM limits.

- **[OrioleDB (`orioledb/orioledb`)](https://github.com/orioledb/orioledb)** [![GitHub_Stars](https://img.shields.io/github/stars/orioledb/orioledb?style=social&color=white)](https://github.com/orioledb/orioledb/stargazers)  
  Next-generation open-source PostgreSQL storage engine introducing undo-log MVCC, lock-free page reads, and native S3 object-storage decoupling for cloud-native elastic Postgres.

- **[KubeBlocks (`apecloud/kubeblocks`)](https://github.com/apecloud/kubeblocks)** [![GitHub_Stars](https://img.shields.io/github/stars/apecloud/kubeblocks?style=social&color=white)](https://github.com/apecloud/kubeblocks/stargazers)  
  Unified open-source Kubernetes operator for managing elastic cloud database clusters across PostgreSQL, MySQL, MongoDB, Redis, Kafka, ClickHouse, and Qdrant with horizontal/vertical scaling.

- **[DBLab Engine (`postgres-ai/database-lab-engine`)](https://github.com/postgres-ai/database-lab-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/postgres-ai/database-lab-engine?style=social&color=white)](https://github.com/postgres-ai/database-lab-engine/stargazers)  
  Open-source thin-cloning engine using ZFS/LVM copy-on-write snapshots to provision multi-terabyte PostgreSQL branches in seconds.

- **[Percona Operators (`percona/percona-postgresql-operator`)](https://github.com/percona/percona-postgresql-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-postgresql-operator?style=social&color=white)](https://github.com/percona/percona-postgresql-operator/stargazers)  
  Production-hardened open-source Kubernetes operators automating sharded MongoDB clusters, Percona XtraDB MySQL clusters, and PostgreSQL with automated backups and scaling.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Elastic-Cloud-Database-Clusters&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Elastic-Cloud-Database-Clusters&type=date&legend=top-left)

---

## 🤝 How to Contribute

Contributions are welcome! Open a PR to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list format.

---

## 💖 Support

Thank you for exploring **Awesome Elastic Cloud Database Clusters**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and sharing it with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

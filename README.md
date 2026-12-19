# Awesome-Elastic-Cloud-Database-Clusters

# Top Elastic Cloud Database Clusters Ecosystem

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

- **[MongoDB Atlas Flex Clusters & Serverless](https://mongodb.com)**  
  Elastic, dynamically scaling MongoDB Atlas tier that automatically bursts compute resources to handle unpredictable workloads while maintaining predictable, capped monthly costs.

- **[Neon](https://neon.tech)**  
  Serverless PostgreSQL platform separating storage and compute to deliver instant auto-scaling, scale-to-zero idle suspension, and copy-on-write database branching in milliseconds.

- **[PlanetScale](https://planetscale.com)**  
  Cloud-native MySQL platform powered by Vitess offering horizontal sharding, non-blocking schema migrations, read-only regions, and instant database branching.

- **[Turso](https://turso.tech)**  
  Edge-hosted, multi-tenant SQLite database platform built on open-source `libSQL` supporting instant per-tenant database creation, embedded replicas, and global read replication.

- **[TiDB Cloud Serverless (PingCAP)](https://pingcap.com)**  
  Elastic, MySQL-compatible distributed HTAP database automatically scaling compute and storage independently from zero to massive analytical and transactional throughput.

- **[Upstash](https://upstash.com)**  
  Serverless Redis, Kafka, Vector, and QStash data platform engineered specifically for edge and serverless runtimes with per-request pricing, HTTP/REST APIs, and multi-region replication.

- **[CockroachDB Serverless & Dedicated](https://cockroachlabs.com)**  
  Distributed, survivable SQL database offering elastic Request Unit (RU) auto-scaling, multi-region ACID transactions, and automated shard rebalancing.

- **[Supabase](https://supabase.com)**  
  Cloud Postgres developer platform bundling auto-scaling compute add-ons, Supavisor connection pooling, read replicas, auth, storage, and real-time subscriptions.

- **[Fauna](https://fauna.com)**  
  Globally distributed serverless document-relational database delivering strict ACID consistency, multi-region active-active reads/writes, and zero-ops capacity management.

- **[Amazon DynamoDB](https://amazon.com)**  
  Fully managed serverless NoSQL key-value and document database offering on-demand auto-scaling throughput, single-digit millisecond latency, and multi-region Global Tables.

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

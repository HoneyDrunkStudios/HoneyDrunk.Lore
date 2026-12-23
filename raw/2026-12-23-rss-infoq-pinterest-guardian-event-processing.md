---
source: "https://www.infoq.com/news/2026/12/pinterest-guardian-v2-abuse/"
title: "Pinterest Rebuilds Guardian Abuse Platform, Reducing Indexed Data Scale from 20K to 1K Columns"
author: "Leela Kumili"
date_published: "2026-12-21"
date_clipped: "2026-12-23"
category: "Software Architecture"
source_type: "rss"
---

# Pinterest Rebuilds Guardian Abuse Platform, Reducing Indexed Data Scale from 20K to 1K Columns

Pinterest has rebuilt [Guardian, its real-time abuse detection platform](https://medium.com/pinterest-engineering/rebuilding-guardian-how-pinterest-upgraded-its-real-time-abuse-platform-to-modern-infrastructure-56e45ee8f471), replacing a monolithic architecture with independent execution paths for analytics, continuous event processing, and historical replay. Built on StarRocks, Apache Flink and Apache Iceberg, the redesign reduces the effective column scale of indexed datasets from 20K to 1K and brings selected feature-discovery queries down to sub-second latency.

Guardian enables Pinterest's Trust & Safety teams to detect suspicious activity in real-time event streams and translate findings into signals, policies, and downstream actions. The platform supports spam and fraud prevention, account takeover detection, and unsafe content enforcement.

Previously, Guardian combined interactive queries, continuous event processing, and historical backfills in one core. This made workloads difficult to scale independently, while query and indexing failures disrupted investigations and abuse evaluations. Its legacy asynchronous database had also grown to hundreds of terabytes outside standard data governance processes.

![](https://imgopt.infoq.com/fit-in/3000x4000/filters:quality%2885%29/filters:no_upscale%28%29/news/2026/12/pinterest-guardian-v2-abuse/en/resources/1pininterestabusev2-1795841127810.jpeg)

Guardian V2 Modular platform architecture (Source: [Pinterest Engineering Blog](https://medium.com/pinterest-engineering/rebuilding-guardian-how-pinterest-upgraded-its-real-time-abuse-platform-to-modern-infrastructure-56e45ee8f471))

Guardian V2 separates these workloads while retaining a unified query-to-action workflow through GSQL V2. A Java-based translation service using [ANTLR4](https://en.wikipedia.org/wiki/ANTLR#ANTLR_4) converts GSQL queries into backend-specific SQL, routing analytics to StarRocks and continuous processing to [FlinkSQL](https://en.wikipedia.org/wiki/Apache_Flink). This allows analysts to investigate suspicious patterns and operationalize detection logic without switching tools or writing queries for different execution engines.

The redesign also introduces stream splitting and pruning to reduce data sparsity and downstream processing overhead. Enriched events enter a unified stream before being divided into narrower event-family streams and specialized substreams for high-volume domains, allowing processing jobs to consume only relevant events.

The engineering team describes the architectural principle behind this change:

> Instead of pushing that complexity into every analytics query and every downstream processing job, Guardian V2 handles it once in the shared data plane.

For interactive analytics, Guardian V2 uses [StarRocks](https://www.starrocks.io/), a distributed SQL engine. Its implementation combines duplicate-key tables, optimized sort keys, partitioning and bucketing with Bloom filter indexes on selected columns. Pinterest reports that feature-discovery queries that previously took several seconds now execute in under a second in some cases.

Continuous action evaluation runs on FlinkSQL through Pinterest's Flink Unified Driver, which provides a common execution foundation for SQL applications. Actions use SQL templates to select qualifying events and write them to downstream sinks, reducing duplicated processing logic.

Historical replay uses [Apache Iceberg](https://iceberg.apache.org/)-backed datasets populated through Pinterest's Voracity V2 ingestion pipeline, which ingests Kafka events in near real time. The same FlinkSQL execution model supports live processing and replay against up to 30 days of historical data. Rewind jobs can also be automatically deployed against these datasets.

The engineers describe another architectural change in how replay fits into the platform:

> Replay was no longer treated as a special-case extension of the live system, but as a first-class part of the platform.

Guardian V2 establishes a common execution foundation for live enforcement and historical reprocessing while aligning the platform with Pinterest's broader data infrastructure. The team plans to focus on safer schema evolution, richer monitoring, and more advanced evaluation capabilities.

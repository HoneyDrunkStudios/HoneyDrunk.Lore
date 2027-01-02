# Distributed Systems Patterns

## Decision-useful summary
Gossip protocol is a useful distributed-systems pattern when large clusters need highly available, decentralized membership, failure detection, dissemination, or aggregation and can tolerate eventual/probabilistic consistency. It is not a generic replacement for strongly consistent coordination systems: network partitions, non-determinism, duplicated messages, and malicious nodes still require design controls. [source: raw/2026-06-04-web-high-scalability-gossip-protocol-explained-high-scalability.md]

## Claims
- Gossip protocol is a decentralized peer-to-peer communication technique where nodes periodically exchange state with a random subset of peers; over rounds, information reaches the whole system with high probability. confidence: 1 architecture explainer source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-high-scalability-gossip-protocol-explained-high-scalability.md]
- Gossip is commonly used for cluster membership, failure detection, database replication, information dissemination, aggregation, overlay networks, and leader-election support in systems that favor availability and eventual consistency. confidence: 1 architecture explainer source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-high-scalability-gossip-protocol-explained-high-scalability.md]
- Broadcast alternatives have different costs: point-to-point broadcast is simple but loses messages when producer and consumer fail together; eager reliable broadcast improves fault tolerance but can require O(n^2) messages; gossip bounds per-node load by spreading messages probabilistically over rounds. confidence: 1 architecture explainer source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-high-scalability-gossip-protocol-explained-high-scalability.md]
- Gossip variants include anti-entropy for replica repair, rumor-mongering/dissemination for recent updates, and aggregation for system-wide values; push, pull, and push-pull strategies trade bandwidth, latency, and convergence behavior. confidence: 1 architecture explainer source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-high-scalability-gossip-protocol-explained-high-scalability.md]
- Gossip's practical caveats include eventual consistency, partition unawareness, duplicate/bandwidth overhead, latency until the next round, debugging/testing difficulty, and corruption risk from malicious nodes unless data is authenticated or self-verifying. confidence: 1 architecture explainer source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-high-scalability-gossip-protocol-explained-high-scalability.md]

## Typed entities
- concept: gossip protocol
- concept: epidemic protocol
- concept: anti-entropy gossip
- concept: rumor-mongering gossip
- concept: aggregation gossip
- strategy: push model
- strategy: pull model
- strategy: push-pull model
- concept: fanout
- concept: gossip cycle
- data structure: Merkle tree
- system: Apache Cassandra
- system: Consul
- system: CockroachDB
- system: Riak
- system: Amazon Dynamo
- system: Redis Cluster
- system: Bitcoin
- coordination service: Apache ZooKeeper

## Explicit relationships
- Gossip protocol uses random peer selection and periodic state exchange to build a global view from local interactions.
- Anti-entropy gossip uses checksums, recent update lists, or Merkle trees to reduce replica differences without transferring full datasets every time.
- Gossip failure detection depends-on multiple nodes observing heartbeat/version changes rather than one client declaring failure.
- Gossip protocol complements strong coordination services when availability and scale matter more than immediate consistency.
- Malicious-node risk contradicts using unauthenticated gossip for security-sensitive state.

## HoneyDrunk implications
- Consider gossip for local agent/worker presence, health, or low-stakes telemetry where eventual convergence is acceptable and central coordination would be fragile or overbuilt.
- Do not use gossip alone for money, authority, secrets, permissions, or irreversible state. Those need stronger consistency, authenticated messages, and audit.
- If OpenClaw/Grid ever uses peer membership, define fanout, interval, state size, authentication, partition behavior, and observability before implementation.

## Confidence and quality notes
- Quality posture: useful as a stable architecture primer. The source is an explainer, not a primary paper or implementation manual.
- Weak spots: exact performance examples are secondary and should be validated in any HoneyDrunk implementation.
- Privacy filter: no private data or unsafe implementation payloads copied.

## 2026-06-29 compile additions: near-real-time fan reaction aggregation

### Source-backed claims
- High Scalability's Hotstar emoji architecture source describes a social-feed feature that ingested billions of fan emoji reactions, buffered low-latency HTTP submissions into Kafka-backed infrastructure, computed aggregates with Spark micro-batches, and delivered normalized top emoji streams to clients through PubSub. Source: `raw/2026-06-29-rss-high-scalability-capturing-a-billion-emo-j-i-ons.md`. confidence: 1 architecture case-study source, last-confirmed 2026-06-29.
- The source says Hotstar chose asynchronous write-to-buffer behavior for the emoji path because rare data loss was acceptable relative to latency, while noting synchronous writes are preferable when data is transactional or cannot tolerate loss. Source: `raw/2026-06-29-rss-high-scalability-capturing-a-billion-emo-j-i-ons.md`. confidence: 1 source, last-confirmed 2026-06-29.
- Hotstar reports the infrastructure later generalized from emoji swarms to voting, polls, and trivia contests because the shared problem was processing quantifiable user responses in near real time. Source: `raw/2026-06-29-rss-high-scalability-capturing-a-billion-emo-j-i-ons.md`. confidence: 1 source, last-confirmed 2026-06-29.

### Typed entities
- company/product: Hotstar
- system: Social Feed Emojis
- system: PubSub
- platform: Kafka
- platform: Spark Streaming
- language/runtime: Go
- concept: micro-batching
- concept: asynchronous ingestion
- feature: voting

### Explicit relationships
- Low-latency social reaction systems can trade rare data loss for responsiveness when the data is aggregate sentiment rather than transactional state.
- Kafka-backed ingestion complements Spark micro-batching when aggregate windows are small but not necessarily per-event synchronous.
- Voting, polls, trivia, and emoji reactions share a reusable pattern: collect quantifiable user responses, aggregate them over short windows, and broadcast summarized state.

### HoneyDrunk implications
- For audience/live-event features, decide up front whether each event is telemetry, sentiment, vote, purchase, or authority-bearing state; the allowed loss and consistency model differ.
- Do not copy the asynchronous loss-tolerant pattern into billing, auth, inventory, or moderation decisions.

### Quality notes
- Architecture case study is useful pattern evidence but older than the clip date; implementation details should be revalidated against current platform choices.

## 2026-08-17 compile additions: common system-design scaling patterns

### Source-backed claims
- System Design Newsletter describes cache-aside as a read-performance pattern where the application checks an in-memory cache before querying the database, populating cache entries on misses for data that can tolerate staleness. Source: `raw/2026-08-17-rss-system-design-newsletter-10-system-design-solutions-explained-in-15-mi.md`. confidence: 1 newsletter/explainer source, last-confirmed 2026-08-17.
- The same source frames read replicas as a read-scaling pattern where writes go to the primary database and acceptable eventually consistent reads are routed to replicas, with read-after-write operations kept on the primary when freshness is required. Source: `raw/2026-08-17-rss-system-design-newsletter-10-system-design-solutions-explained-in-15-mi.md`. confidence: 1 source, last-confirmed 2026-08-17.
- The source describes sharding as a write-scaling pattern that distributes records across database nodes by partition key, increasing write capacity but making resharding, cross-shard queries, hot partitions, and partition-key changes operationally expensive. Source: `raw/2026-08-17-rss-system-design-newsletter-10-system-design-solutions-explained-in-15-mi.md`. confidence: 1 source, last-confirmed 2026-08-17.
- The source describes message queues as an asynchronous buffering pattern where producers enqueue work and consumers process at their own pace, absorbing bursts and decoupling services but requiring idempotent consumers, dead-letter handling, queue-depth monitoring, and user-facing async status semantics. Source: `raw/2026-08-17-rss-system-design-newsletter-10-system-design-solutions-explained-in-15-mi.md`. confidence: 1 source, last-confirmed 2026-08-17.

### Typed entities
- pattern: cache-aside
- pattern: read replica
- pattern: database sharding
- pattern: message queue
- concept: Time-to-Live / TTL
- concept: read-after-write consistency
- concept: partition key
- concept: hot partition
- control: idempotent consumer
- control: dead-letter queue
- metric: queue depth

### Explicit relationships
- Cache-aside uses TTL and application-controlled population to trade freshness and memory cost for lower read latency.
- Read replicas complement primary databases when reads can tolerate replication lag.
- Read-after-write freshness contradicts blind replica routing immediately after writes.
- Sharding depends-on partition-key quality; bad keys cause hot partitions and expensive repartitioning.
- Message queues decouple producers and consumers but shift completion semantics from synchronous response to asynchronous state.

### HoneyDrunk implications
- For each HoneyDrunk service, classify the scaling bottleneck before choosing a pattern: repeated reads, high read volume, high write volume, or bursty asynchronous work.
- Do not introduce sharding until partition keys, cross-shard query requirements, resharding cost, and hot-key monitoring are understood.
- Require idempotency and dead-letter handling before queueing customer-impacting work.

### Quality notes
- The source is a concise newsletter primer and only exposes the first five sections of a paid article. Use it as basic architecture reinforcement, not as implementation guidance.

## 2026-08-21 compile additions: durable workflows and Git storage consistency

### Source-backed claims
- System Design Newsletter's durable-agent source reinforces that queues and workflows solve different problems: queues retry work delivery, while durable workflows remember completed steps, waits, retries, and what must happen next. Source: `raw/2026-08-21-rss-system-design-newsletter-how-to-build-ai-agents-that-don-t-start-over-.md`; page: [[ai-agent-harnesses]]. confidence: 1 newsletter/practitioner source, last-confirmed 2026-08-21.
- Cursor's Git storage source describes a WAL-backed object-store design where S3-compatible storage is the durable source of truth, local Git repositories are warm caches, and ETag freshness checks preserve read consistency even when gossip replication hints are lost. Source: `raw/2026-08-21-rss-tldr-ai-git-at-any-scale-27-minute-read.md`; page: [[git-storage-and-version-control-infrastructure]]. confidence: 1 primary-via-TLDR engineering source, last-confirmed 2026-08-21.

### Typed entities
- pattern: durable workflow
- pattern: checkpointing
- pattern: write-ahead log / WAL
- storage service: S3-compatible object storage
- consistency control: ETag freshness check
- routing method: rendezvous hashing
- replication mechanism: gossip

### Explicit relationships
- Durable workflows supersede simple whole-job retries when prior steps are expensive, nondeterministic, or side-effecting.
- Object-store WALs can complement local cache replicas when the source of truth must be durable, linearizable, and recoverable.
- Gossip replication depends-on a stronger freshness check when clients require consistent reads.

### HoneyDrunk implications
- Use queues for independent, idempotent background jobs; use durable workflow semantics when a run must survive waits, partial progress, or side effects.
- Treat gossip as an accelerator or health/membership mechanism, not a source of truth for security-sensitive or consistency-sensitive state.

### Quality notes
- Both sources are practitioner/product evidence. Validate exact platform semantics before adopting a durable workflow or WAL-backed storage design.

## 2026-08-23 compile additions: retry storms and sidecar capacity

### Source-backed claims
- GitHub's 2026-08-17 incident report shows optimistic gateway/client retries can amplify a partial service failure into a much larger load event, including Copilot Token Service traffic rising from normal 7-9K RPS to 70-100K RPS. Source: `raw/2026-08-23-rss-tldr-devops-github-com-incident-5-minute-read.md`; page: [[github-actions-platform-operations]]. confidence: 1 GitHub Status incident report, last-confirmed 2026-08-23.
- The same incident shows service-mesh sidecar concurrency can be the binding capacity limit when autoscaling policy observes host service limits but not sidecar limits. Source: `raw/2026-08-23-rss-tldr-devops-github-com-incident-5-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-23.

### Typed entities
- failure mode: retry storm
- component: Istio sidecar
- component: HAProxy
- service: Copilot Token Service
- control: retry budget
- control: backoff
- control: sidecar-aware autoscaling

### Explicit relationships
- Retry policy depends-on budgets, jitter, backoff, and client behavior; retries without limits can worsen the outage they try to mask.
- Autoscaling depends-on all constrained components in the request path, including sidecars and gateways, not only application pods.
- Incident recovery may require deliberately reducing or rejecting selected traffic before gradually ramping back to steady state.

### HoneyDrunk implications
- For HoneyDrunk services and agents, define retry budgets and backoff for token/auth/tool calls instead of letting clients loop indefinitely.
- If service mesh is introduced, include sidecar metrics in autoscaling and load tests before production rollout.

### Quality notes
- GitHub incident report is strong postmortem evidence for the pattern. Apply the lesson, not the exact GitHub topology, unless HoneyDrunk uses comparable components.

## 2026-09-14: Retry identity across workflow restarts

### Typed entities

project: n8n; concept: idempotency key; concept: business operation identity; concept: webhook deduplication.

### Claims and evidence

- The n8n capture distinguishes a workflow execution ID, stable for retries within that run, from a durable business operation ID needed across restarts or retriggers. It describes persisted webhook-delivery deduplication, bounded retries, and failure handling; downstream deduplication support is still required. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-n8n-blog-how-to-build-reliable-workflows-with-api-idempotency.md)

### Explicit relationships

Retry-safe side effects depends-on stable operation identity and receiving-end deduplication; automatic retries alone do not establish idempotency.

### Decision and quality notes

One vendor explanation refines the existing durable-workflow guidance. Define operation identity and separate delivery/run/side-effect boundaries before implementing retries. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which workflows can restart or retrigger the same business operation, and where are stable keys, atomic deduplication records, retention, and downstream retry guarantees enforced? See [[indexes/gaps]].

## 2026-09-15: Choosing workflow execution by recovery needs

### Typed entities

project: n8n; concept: orchestration; concept: choreography; concept: compensating action; concept: execution history.

### Claims and evidence

- n8n contrasts predefined, feedback-driven, and agent-assisted execution. Central orchestration coordinates state and dependencies while choreography distributes reactions; long processes, human handoffs, and complex recovery can justify coordination overhead. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-n8n-process-orchestration-models.md)
- Its production concerns include bottlenecks, partial completion, schema changes, and cross-service debugging. Proposed responses include event-oriented execution, compensation, versioned schemas, and correlation-rich history. Compensation is not a database rollback, and history alone does not prove recovery correctness. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-n8n-process-orchestration-models.md)

### Explicit relationships

Execution-model choice depends-on state, retries, failure isolation, and observability. Agent-assisted decisions use a larger controlled workflow; choreography uses distributed event reactions.

### Decision and quality notes

Vendor architecture guidance, not a formal guarantee. Simple pipelines may not benefit from extra coordination; recovery needs validation independently of editor choice. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which workflows justify central orchestration, and what partial-completion, compensation, schema-version, and correlation tests demonstrate recovery correctness? See [[indexes/gaps]].


## 2026-09-19: Outbound pacing and inbound admission are separate controls

### Typed entities

project: n8n; concept: token bucket; concept: sliding window; concept: retry pacing; concept: inbound traffic admission.

### Claims and evidence

- The n8n guide contrasts token buckets, leaky buckets, fixed windows, and sliding windows by burst tolerance, steady processing, reset spikes, and state complexity. It proposes batching, explicit cache refresh, and pacing retries using 429 responses and Retry-After information. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-api-rate-limiting-workflow-design.md)
- The captured guide describes retry settings, loops, waits, and explicit exhausted-retry failure paths, while saying exposed n8n webhooks lack built-in inbound rate limiting and need a gateway or reverse proxy for that protection. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-api-rate-limiting-workflow-design.md)

### Explicit relationships

Reliable outbound work depends-on provider quotas and bounded retries; inbound admission uses a separate gateway control. Retry pacing complements operation-identity guidance above.

### Decision and quality notes

Vendor workflow guidance. No current n8n installation or provider quota was verified, and retry settings alone do not establish idempotency. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which Lore providers require shared quota budgets, Retry-After handling, cache refresh, and exhausted-retry reporting, and which exposed workflows need inbound gateway limits? See [[indexes/gaps]].


## 2026-09-19: Outbox durability depends on relay and consumer contracts

### Typed entities

project: n8n; concept: transactional outbox; concept: relay; concept: change-data capture; concept: idempotent consumer.

### Claims and evidence

- n8n describes recording business state and the outbox event in one database transaction so the publication obligation survives the dual-write failure. A relay publishes committed records, retries transient failures, and marks records processed only after successful delivery; polling trades simplicity against CDC infrastructure and latency. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-transactional-outbox-relay-contract.md)
- The operational contract includes consumer idempotency for duplicate delivery, stalled-row alerts, processed-record retention/archival, and ordering where required. Atomic recording does not itself prove eventual delivery if the relay stops or failures remain hidden. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-transactional-outbox-relay-contract.md)

### Explicit relationships

Durable publication uses atomic outbox recording; delivery depends-on an operating relay and visible failure handling. Correct consumer effects depend-on idempotency and required ordering.

### Decision and quality notes

Vendor architecture guidance. Strong delivery wording in the title does not establish exactly-once processing or progress through permanent infrastructure failure. This extends existing retry-identity and recovery guidance without adding a guarantee. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which business events need atomic outbox recording, and how will HoneyDrunk test relay restart, duplicate delivery, ordering, stalled-row alerts, and retention without losing publication obligations? See [[indexes/gaps]].


## 2026-09-22: Definition restoration and execution replay are separate guarantees

### Typed entities

project: n8n; project: Temporal; concept: workflow definition; concept: execution history; concept: environment promotion; concept: restoration test.

### Claims and evidence

- n8n describes JSON workflow snapshots containing nodes, connections, and configuration without execution history or usable credential secrets. The article contrasts definition history with Temporal execution-history compatibility: recovering a definition does not establish safe replay of an existing execution. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-workflow-definition-versioning-boundaries.md)
- The guide separates development, staging, and protected production, with Git review and visual/JSON inspection before synchronization. Pulling can overwrite unpushed edits rather than merge them. Community exports are backups requiring restoration tests, not equivalent to the described paid native environment workflow. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-workflow-definition-versioning-boundaries.md)

### Explicit relationships

Definition recovery uses versioned configuration; execution recovery depends-on runtime history and compatible code. Environment promotion uses reviewed snapshots.

### Decision and quality notes

Vendor architecture guidance; current plan availability was not checked. Secret-free exports can still expose internal structure. Test recovery guarantees independently of successful Git checkout. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which workflow definitions, credentials, runtime histories, and compatible code must be restored together, and how will promotion prevent overwriting unpushed local changes? See [[indexes/gaps]].


## 2026-09-22: Latency improvements depend on the measured dependency graph

### Typed entities

project: n8n; concept: critical path; concept: bounded retry; concept: queue contention; concept: prompt-prefix cache; concept: answer cache.

### Claims and evidence

- n8n separates inference, external-tool, and orchestration delay. Independent requests can overlap while dependent work awaits inputs; timeouts and bounded retries protect the end-to-end response budget. Sub-workflow isolation does not make an external service faster. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-workflow-latency-critical-path-design.md)
- Concurrency limits and worker queues address load contention; routing and output limits target inference. Prompt-prefix caching reduces repeated input processing, while an appropriate answer-cache hit can avoid inference. Illustrative timing targets and vendor claims are not service guarantees. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-workflow-latency-critical-path-design.md)

### Explicit relationships

Latency budgeting uses dependency traces; parallel execution depends-on input independence. Cache selection depends-on which processing can safely be reused. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Vendor design guidance with workload-specific timing. Measure critical-path and queue behavior before choosing parallelism, isolation, cache policy, or model size. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which inference, tool, queue, and orchestration spans dominate HoneyDrunk workflow latency, and what retry budgets and cache-validity rules preserve correctness under load? See [[indexes/gaps]].


## 2026-09-22: Architecture comparisons need explicit workload and recovery assumptions

### Typed entities

person: Neo Kim; concept: task queue; concept: retained event log; concept: per-key ordering; concept: CQRS; concept: recovery objective.

### Claims and evidence

- Kim organizes fifty comparisons around latency, throughput, consistency, durability, cost, and recovery. Messaging distinctions include task distribution versus retained logs, global versus per-key ordering, and duplicate delivery versus stronger processing guarantees. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-system-design-workload-tradeoff-checklist.md)
- The guide connects deployment autonomy to coordination overhead, CQRS/event sourcing to synchronization work, retries to load amplification, large queues to stale work, and stronger recovery goals to replication/testing cost. These are design heuristics, not implementation guarantees. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-system-design-workload-tradeoff-checklist.md)

### Explicit relationships

Architecture selection depends-on workload assumptions and failure recovery. Ordering and delivery choices affect parallelism, replay, coordination, and idempotency.

### Decision and quality notes

Practitioner taxonomy. Use it as review prompts, then verify selected queue/database/runtime contracts and operational costs. Existing outbox and retry boundaries remain applicable. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which workload, ordering, replay, consistency, queue-age, and recovery assumptions justify each HoneyDrunk service boundary and messaging choice, and how are their costs verified? See [[indexes/gaps]].


## 2026-09-26: Local worker backpressure bounds concurrency without a shared coordinator

### Typed entities

project: Canva; concept: worker concurrency; concept: feedback controller; concept: backoff factor; concept: queue age.

### Claims and evidence

- Canva describes a worker-local feedback controller that lowers concurrency when processing failures exceed a configured set point. Outcomes update a backoff factor used to limit polling permits, leaving work queued instead of repeatedly calling an unhealthy dependency; this design needs no external coordinator. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-queue-worker-local-backpressure-tradeoffs.md)
- Two production incidents illustrate reduced dead-letter accumulation, but estimates for an unprotected fleet are counterfactual. Lower throughput and a simple success/failure signal are tradeoffs; recovery from complete backoff and tuning details are deferred to a later installment. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-queue-worker-local-backpressure-tradeoffs.md)

### Explicit relationships

Polling concurrency uses local outcome feedback; acceptance depends-on queue age, throughput, and recovery behavior as well as errors. This complements [[azure-service-bus-and-functions-messaging]]: a local concurrency controller does not establish shared circuit-breaker state across scaled Functions instances.

### Decision and quality notes

Firsthand engineering account with incomplete controller/recovery detail. The coordinator-free controller does not contradict the older scoped shared-breaker recommendation; these are different control contracts. No ready-to-copy algorithm or HoneyDrunk incident saving is inferred. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which HoneyDrunk worker failure signals and concurrency limits preserve queue-age objectives, and how will a local controller recover from complete backoff without masking persistent failure? See [[indexes/gaps]].


## 2026-09-30: How Uber Protects Against Retry Storms

### Typed entities

project: Uber; concept: error ownership; concept: retry budget; concept: service mesh.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-distributed-retry-error-ownership.md) records the following attributed summary:

Uber describes propagating error ownership through its service mesh to stop upstream retries from multiplying load on a failing dependency. Retry budgets still amplify across deep call chains; locating the originating error constrains retries to the useful edge. The design addresses coincidental failures, missing context, and paths without configured retries through dependency analysis and an at-least-once-retry flag. Uber reports avoiding millions of spurious requests during an incident.

### Capture interpretation for HoneyDrunk

For HoneyDrunk, evaluate retry behavior across the entire call graph, including correlated overload and lost metadata. The reported availability calculations assume independent failures, an assumption the article explicitly limits.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Retry placement uses originating-error context; useful retries depend-on call-graph and overload behavior.

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Do HoneyDrunk retry tests cover deep call chains, correlated overload, missing ownership metadata, and useful retry placement? See [[indexes/gaps]].


## 2026-10-16: Durable history preserves coordination while external effects need reconciliation

### Typed entities

library: Durable Task .NET SDK 1.26.0; project: Durable Task Scheduler; concept: operation journal; concept: immutable proposal; concept: revision fence; concept: authoritative ledger.

### Claims and evidence

- The Microsoft article distinguishes replay of recorded activity results from the failure window before acknowledgement. Activities can be redelivered after an external operation succeeds, so stable business identities, persisted intent, and provider reconciliation remain application responsibilities. Event notifications wake a workflow; authoritative approval or payment records decide the outcome. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-durable-task-in-the-real-world-what-problems-does-it-actually-solve.md)
- Its provisioning example separates resource readiness from tenant activation. A polling deadline does not cancel provider work; compensation first prevents new submissions, reconciles in-flight operations, and checks exclusive ownership. Uncertain cleanup remains an intervention case. The webhook example serializes entity counters but still needs destination-enforced generation/revision fencing and reliable follow-up admission. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-durable-task-in-the-real-world-what-problems-does-it-actually-solve.md)
- For incident agents, model generation is an activity that saves an immutable proposal with evidence, action fingerprint, and policy version. Approval binds to that proposal, and execution rechecks current authority and safety. Recomputing an unrecorded model result is not guaranteed to recover the same decision. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-durable-task-in-the-real-world-what-problems-does-it-actually-solve.md)

### Explicit relationships

Durable coordination uses recorded activity history; safe side effects depends-on external receipts and stable operation identity. Agent approval depends-on immutable proposal identity. See [[azure-agent-automation-and-identity]] and [[ai-agent-harnesses]].

### Decision and quality notes

Official design examples explicitly omit adapters and are not a compiled/tested sample. Existing queues, databases, or ARM reconciliation may suffice; no exactly-once guarantee or new runtime mandate is inferred. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk workflow needs durable coordination, and do worker-crash, lost-acknowledgement, late-approval, stale-revision, and in-flight-cleanup tests preserve authoritative state? See [[indexes/gaps]].


## 2026-10-16: Physical fleets require recovery and energy evidence in the development loop

### Typed entities

person: Kuldeep Singh; project: retail sensor fleet; concept: hardware-in-loop testing; concept: virtual device emulator; concept: resumable firmware update; concept: energy budget.

### Claims and evidence

- Singh describes modernizing a large battery-powered sensor fleet using a physical sensor farm, power/radio measurement, device diagnostics, and virtual devices/store simulation. Simulation exposed scale limits but did not replace physical validation of firmware, radio, or hardware behavior. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-when-software-meets-hardware.md)
- Intermittent connectivity and energy consumption shaped communication and diagnostics. Firmware deployment combined secure download, validation, partition swapping, stored progress, and staged rollouts with device/fleet visibility. Recovery must account for interruption and irreversible battery expenditure, not only reverting software. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-when-software-meets-hardware.md)
- The team captured experiments and operational discoveries alongside decisions. AI helped shorten experimentation and tooling cycles; the account does not supply a controlled productivity comparison. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-when-software-meets-hardware.md)

### Explicit relationships

Fleet confidence depends-on physical measurements, scale simulation, and recovery drills; firmware operations use durable progress and staged rollout. See [[robotics-foundation-models-and-embodied-ai]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

First-person engineering case study. Fleet counts and outcomes are author-reported, not independently audited. Its periodic-reboot workaround is not generalized memory-management guidance; operator interfaces need their own authority controls. No HoneyDrunk hardware acceptance is claimed. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk hardware pilot measures energy and radio behavior, interrupted-update recovery, offline command handling, diagnostic authority, and fleet-scale limits? See [[indexes/gaps]].


## 2026-10-18: D1 keeps routing near queries and reconciles lifecycle state asynchronously

### Typed entities

project: Cloudflare D1; project: Durable Objects; project: Workers KV; project: Hyperdrive; project: PostgreSQL; concept: creation checkpoint; concept: eventual enforcement.

### Claims and evidence

- Cloudflare describes initializing a SQLite Durable Object before committing its database mapping to PostgreSQL. That commit is the creation checkpoint even if the response is lost. Failed attempts use fresh database and object IDs; heartbeat reconciliation marks orphaned objects deleted and repairs best-effort KV metadata writes. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-under-the-hood-off-the-hot-path-how-d1-scales-to-millions-of-databases.md)
- HTTP queries normally resolve routing from durable Workers KV, with Hyperdrive/Postgres fallback on misses; bindings carry routing and scoped authorization. The object stores active/deleted state and rejects requests after learning deletion even if KV is stale. This reduces central dependence, not an absolute guarantee every query avoids it. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-under-the-hood-off-the-hot-path-how-d1-scales-to-millions-of-databases.md)
- Usage ingestion uses bounded consumers and buffered per-database deltas aggregated into account totals, avoiding repeated full scans and hot-row updates. Enforcement accepts delayed queues, replicas, caches, and heartbeats; analytical billing and row-limit flows use separate ClickHouse-backed paths. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-under-the-hood-off-the-hot-path-how-d1-scales-to-millions-of-databases.md)

### Explicit relationships

D1 uses authoritative PostgreSQL metadata and edge routing; eventual repair depends-on heartbeats and object-owned writes. See [[cloud-data-platforms-and-analytics]].

### Decision and quality notes

Vendor architecture description. Internal retries do not prove client-level create idempotency after a lost response, strict quotas, immediate revocation, or a bounded recovery SLA. No SQL snippets or cache-key tricks were adopted; current product limits are not refreshed. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk control-plane tests cover lost creation responses, orphan cleanup, stale delete routing, queue replay, bounded consumer load, and acceptable quota/revocation lag? See [[indexes/gaps]].


## 2026-10-18: Admission budgets make rejection an explicit application outcome

### Typed entities

project: PlanetScale Traffic Control; project: PostgreSQL; concept: leaky-bucket meter; concept: queue shaping; concept: token budget; concept: estimated query cost.

### Claims and evidence

- PlanetScale distinguishes a leaky-bucket meter admitting work immediately from a queue that delays work until it drains. Its Traffic Control account uses resource share and burst capacity, estimates cost before execution, and reconciles measured cost afterward; queries must satisfy every matching budget. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-what-today-s-software-owes-to-bronze-age-clocks.md)
- The article proposes observing warning-mode budgets and preparing application handling before blocking work. It distinguishes per-query resource caps and worker constraints from simple request counts; elapsed-time replenishment is not the same as waiting for work to finish. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-what-today-s-software-owes-to-bronze-age-clocks.md)

### Explicit relationships

Admission control uses explicit budgets; reliability depends-on bounded retry and rejection handling. See [[cloud-data-platforms-and-analytics]] and [[ai-coding-agent-security]].

### Decision and quality notes

Vendor explanation, not an exhaustive survey of database governors or a mandate for model-based admission. Its analogy between inference and deterministic gates does not override the wiki evidence that classifiers need independent authorization. Distributed atomicity, fairness, clock behavior, and refunds need implementation-specific evidence. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk workload has explicit rejection behavior, bounded retries, atomic concurrent budget accounting, clock-skew handling, and fair cost reconciliation? See [[indexes/gaps]].


## 2026-10-25: Compensation restores a valid business outcome rather than the original snapshot

### Typed entities

project: Azure Container Apps; project: Azure Service Bus; project: Azure Cosmos DB; concept: compensating transaction; concept: idempotent undo; concept: irreversible step; concept: durable progress.

### Claims and evidence

- The Microsoft pattern warns that restoring an original snapshot can overwrite concurrent changes. Compensation records forward progress and domain-specific undo information, preserves that evidence durably, resumes after failure, and makes repeatable undo commands idempotent. A compensated business outcome can differ from the pre-operation state, such as a partial refund. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-compensating-transaction-pattern.md)
- An introductory workflow/diagram rewinds steps in reverse order, but the explicit considerations allow another order or parallel undo when business dependencies demand it. Transient failures may be retried first, alternative forward paths may be preferable, and high-impact choices can pause for human review. Irreversible steps should follow critical validation rather than be assumed undoable. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-compensating-transaction-pattern.md)
- The reference Azure flow coordinates commands through Service Bus, persists execution/compensation state in Cosmos DB, and escalates repeated failures via dead letters, correlated telemetry, and operator intervention. It recommends managed identity and least privilege. This is an illustrative design, not an exactly-once or automatic cross-service transaction guarantee. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-compensating-transaction-pattern.md)

### Explicit relationships

Compensation depends-on durable undo evidence, domain rules, and idempotency; recovery uses retry, alternate progress, and explicit escalation. See [[azure-service-bus-and-functions-messaging]] and [[azure-agent-automation-and-identity]].

### Decision and quality notes

Official architecture capture with unknown publication date. superseded-by: [dependency-aware compensation interpretation](#2026-10-25-compensation-restores-a-valid-business-outcome-rather-than-the-original-snapshot), 2026-10-25T10:07:03-04:00; a universal strict-reverse-order reading of the introductory diagram is superseded by the source’s explicit exception allowing different order and parallel steps, with both statements retained above. The pattern is unsuitable where temporary inconsistency is unacceptable or no valid compensation is possible. No workflow or data store was changed. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which workflow proves concurrent-update-safe compensation, durable progress recovery, idempotent retries, uncertain-outcome reconciliation, irreversible-step ordering, and manual escalation? See [[indexes/gaps]].


## 2026-10-27: Range-cache composition requires representation identity and bounded missing-byte work

### Typed entities

project: Cloudflare Pingora; project: R2; concept: aligned cache chunk; concept: in-flight coalescing; concept: If-Range; concept: representation validator.

### Claims and evidence

- Cloudflare describes replacing customer-sized range slices with fixed cache chunks, serving cached bytes, joining suitable in-flight downloads, and fetching missing aligned coverage. A response can combine cached and upstream pieces while returning only the requested byte range; small requests can still fetch a whole chunk. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-origin-range-requests-serving-large-files-without-range-request-tuning.md)
- Composition checks range coverage, total size, and entity-tag consistency. If-Range mismatch falls back to the full representation; transformations that would invalidate compressed-byte ranges also use a full response. Ordinary cache eligibility and origin byte-range support still apply. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-origin-range-requests-serving-large-files-without-range-request-tuning.md)
- The engineering account reports roughly halved R2 p99 first-byte latency and about 6% less tiered-cache traffic after a later composition improvement. Those are deployment-specific observations rather than universal speed or bandwidth guarantees. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-origin-range-requests-serving-large-files-without-range-request-tuning.md)

### Explicit relationships

Safe range composition depends-on representation identity, range metadata, and coordinated ownership of cached/in-flight data. See [[cloud-data-platforms-and-analytics]].

### Decision and quality notes

Vendor production account. All-plan availability is the captured announcement state; no cache rule or origin was changed. Content mutation, abort handling, validators, and target workloads need independent tests. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which large-object tests cover representation changes, partial overlap, disconnects, compressed transforms, unsatisfiable ranges, and actual bandwidth and tail-latency effects? See [[indexes/gaps]].


## 2026-10-27: Retries require transient-fault classification and a single coordinated attempt budget

### Typed entities

concept: transient fault; concept: idempotency; concept: retry amplification; concept: uncertain outcome; concept: circuit breaker.

### Claims and evidence

- Microsoft recommends cancelling non-transient failures and choosing bounded immediate or delayed retries for appropriate transient failures. Aggressive repeated attempts can worsen overload; interactive and batch workloads need different latency budgets and persistent faults may require a circuit breaker. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-retry-pattern.md)
- A successful remote operation with a lost response can be executed twice by a retry. Policies therefore need operation-specific idempotency and transaction reasoning. Nested retry layers compound attempts and delay; retry logic belongs where enough context exists to coordinate those layers. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-retry-pattern.md)
- The pattern recommends testing failure conditions, load and race behavior, and logging recoverable attempts without making every recovered event a terminal error. Retry is not a substitute for fixing permanent business failures or inadequate capacity. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-retry-pattern.md)

### Explicit relationships

Safe retry depends-on transient classification, bounded timing, idempotency, and context. Recovery also uses compensation when appropriate; see [[azure-service-bus-and-functions-messaging]].

### Decision and quality notes

Official design guidance with unknown publication date. No universal retry count, backoff, or exactly-once outcome is inferred. Apply local cancellation, cost, and authority rules before adopting a retry policy. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which caller/dependency tests prove one end-to-end retry budget, cancellation, backoff, uncertain-outcome reconciliation, idempotency, and bounded load under sustained failure? See [[indexes/gaps]].


## 2026-10-28: Version migrations need explicit contracts and retirement handling

### Typed entities

project: n8n; concept: API version; concept: cache key; concept: deprecation; concept: workflow migration.

### Claims and evidence

- The n8n guide distinguishes path, header, date-based, and query-parameter versioning. A date identifies a contract version but does not describe its breaking changes; header or query versions require caches to distinguish the selected version. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-api-versioning-strategies-for-stable-workflow-integrations.md)
- The guide proposes explicit version configuration, retirement-signal monitoring, separate handling for a retired endpoint, and replay of failed execution data during migration testing. A provider's documented deprecation and sunset behavior must be checked rather than assumed from the generic examples. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-api-versioning-strategies-for-stable-workflow-integrations.md)

### Explicit relationships

Versioned integrations depend-on provider contracts; cache correctness depends-on version-aware keys; migration uses response validation and failure routing. See [[api-testing-and-verification]].

### Decision and quality notes

Vendor educational guidance, not a tested integration or universal HTTP-header contract. Version pinning cannot extend provider support indefinitely. Omit captured execution data and credential examples from reusable notes. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which integration inventory records pinned versions, retirement dates, cache variation, response-contract tests, and a safe failure path before provider migration? See [[indexes/gaps]].


## 2026-11-01: Local-first separates responsiveness, offline operation, and ownership

### Typed entities

project: Hologram; concept: local-first; concept: offline write; concept: CRDT; concept: server authority; concept: sync reconciliation. file: raw/2026-10-31-rss-local-first-means-three-different-things.md.

### Claims and evidence

- The Hologram author distinguishes local responsiveness, offline capability, and data ownership as different meanings of local-first. A server-authoritative sync design can provide local reads/writes while retaining server validation; it does not provide server independence by definition. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-local-first-means-three-different-things.md)
- The account distinguishes durable catch-up/merge from transient broadcasts and explains that convergent replicas alone do not enforce global uniqueness, capacity, or authorization invariants. Client data scope, permission changes, old-schema writes, storage eviction, and operations needing server confirmation remain design work. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-local-first-means-three-different-things.md)

### Explicit relationships

Offline synchronization depends-on conflict and authorization semantics; convergence does not supersede business invariants; financial/irreversible actions may depend-on server confirmation.

### Decision and quality notes

Practitioner definition and product direction, not a universal taxonomy or current comparative tool matrix. CRDT convergence does not by itself make invariant preservation impossible; coordination, escrow, or redesigned operations require separate evidence. No HoneyDrunk data authority changes. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which offline operations have explicit conflict, revocation, schema-upgrade, data-loss, and invariant-preserving reconciliation behavior, and which require online confirmation? See [[indexes/gaps]].


## 2026-11-01: Backoff complements proactive pacing and operation-specific retry safety

### Typed entities

project: n8n; concept: rate limit; concept: queue shaping; concept: Retry-After; concept: jitter; concept: retry budget. file: raw/2026-10-31-rss-throttling-vs-rate-limiting-backoff-strategies-for-workflows.md.

### Claims and evidence

- The n8n guide distinguishes rejecting excess requests from delaying/queueing them, and recommends understanding fixed/sliding windows and token/leaky-bucket policies before setting batches or concurrency. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-throttling-vs-rate-limiting-backoff-strategies-for-workflows.md)
- It recommends honoring Retry-After, capped attempts/delays with jitter, and checking idempotency before repeating side effects. Batch/wait controls pace calls; Retry On Fail has configured waits, while increasing delays can require custom workflow logic and exhausted retries need an error route. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-throttling-vs-rate-limiting-backoff-strategies-for-workflows.md)

### Explicit relationships

Overload recovery uses pacing and bounded backoff; repeatability depends-on operation semantics and coordinated concurrency. See [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

Vendor educational framing; providers use throttling terminology differently. Built-in Retry On Fail is not evidence of automatic exponential backoff or a globally shared quota. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which workflow tests honor provider delays, cap total attempts/time across workers, avoid duplicate effects, and route exhausted or permanent failures visibly? See [[indexes/gaps]].

## 2026-11-11: Durable recovery reinforces separate external-effect reconciliation

### Typed entities

concept: durable replay; concept: uncertain side effect; concept: idempotent receiver; decision: reconcile authoritative outcomes.

### Claims and evidence

- Microsoft Durable Task guidance, Vercel durable-harness design and the Thoughtworks long-horizon example all separate replayed history from uncertain external effects. Together they strengthen the qualitative design principle that durable coordination still needs application idempotency, external receipts and current authorization. confidence: 3 sources, last-confirmed 2026-11-11; stronger conceptual support, not three independent implementation tests. [source 1](../raw/2026-10-13-rss-durable-task-in-the-real-world-what-problems-does-it-actually-solve.md) [source 2](../raw/2026-10-21-rss-making-every-harness-durable.md) [source 3](../raw/2026-11-11-rss-long-horizon-agents-and-durable-execution.md)

### Explicit relationships

Durable replay depends-on recorded history; safe side effects depend-on authoritative reconciliation and operation identity. See [[ai-agent-harnesses]].

### Decision and quality notes

Retain vendor-specific replay differences and the distinction between unknown and failed. The new example's deterministic policy checks, versioned rules and domain compensation reinforce this existing canonical concept; they do not establish global exactly-once effects or authorize a new workflow runtime. Open question: Which worker-crash, late-event and version-migration fixtures prove reconciliation for the selected HoneyDrunk workflow? See [[indexes/gaps]].


## 2026-11-12: Rollback safety includes cache and dependency behavior

### Typed entities

project: Wix; concept: incident learning; concept: cache-key migration; concept: rollback; decision: staged exposure. file: raw/2026-11-12-rss-7-production-habits-we-learned-at-wix-the-hard-way.md.

### Claims and evidence

- The Wix production account describes incremental completed on-call improvements, repeated causal questions, blameless incident reviews and shared handovers as ways to retain operational learning. It recommends encoding reviewed lessons for coding assistants, without delegating incident authority to them. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-7-production-habits-we-learned-at-wix-the-hard-way.md)
- In the author's cache-key incident, immediate rollback removed gradual cache warming and increased downstream pressure. The proposed lesson is to design reversible exposure and feature controls before rollout; reverting a binary does not automatically restore the previous effective state. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-7-production-habits-we-learned-at-wix-the-hard-way.md)

### Explicit relationships

Rollback uses change-specific recovery knowledge and depends-on cache, data and downstream compatibility. Incident learning uses reviewed follow-through. See [[ai-assisted-software-practice]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

First-person production experience, without a controlled reliability comparison. A feature toggle is not sufficient evidence of safe rollback; test the actual key transition, cold-cache load and dependency behavior. No incident or production configuration was changed. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which rollout rehearsal verifies old/new cache-key compatibility, cold-cache load, feature-toggle reversal and downstream recovery before relying on rollback? See [[indexes/gaps]].


## 2026-11-14: Trigger-based database migration requires cutover and recovery evidence

### Typed entities

project: Heroku Migrator; project: PlanetScale Postgres; library: Bucardo; concept: trigger-based replication; concept: DDL freeze; concept: cutover backlog; decision: migration verification.
file: raw/2026-11-14-rss-how-we-migrate-tbs-from-heroku-without-logical-replication.md.

### Claims and evidence

- PlanetScale describes Bucardo triggers recording changes before an initial COPY, then applying deltas to catch up. It distinguishes standard Heroku tiers without logical replication from Advanced support announced in October. Replicated tables require a primary key or unique index, and schema changes including scheduled partition maintenance must pause. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-how-we-migrate-tbs-from-heroku-without-logical-replication.md)
- The v2 approach saves and removes target secondary/unique index definitions, preserves primary keys, then pauses replication to rebuild indexes and validate affected foreign keys before catch-up. This moves index failures into a retriable rebuild phase; it does not establish that the initial single-transaction COPY itself is resumable. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-how-we-migrate-tbs-from-heroku-without-logical-replication.md)
- Reported fixes include disabling the migration connection transaction timeout, tuning TCP keepalives for silent drops, and adding a txntime index for delta-check anti-joins. The cited copy-throughput and total-time improvements are case-specific; the provided keepalive settings do not establish an exact one-minute failure deadline. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-how-we-migrate-tbs-from-heroku-without-logical-replication.md)
- The described switch blocks source writes, verifies schema/constraints/sequences and pending deltas, then repoints the application. Revert Switch makes the source writable; the account does not demonstrate synchronization of writes made at the new target back to the source. Sampled row counts and zero backlog are separate from full data equivalence. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-how-we-migrate-tbs-from-heroku-without-logical-replication.md)

### Explicit relationships

Migration depends-on stable schema, identifiable rows and converged change capture; target-index rebuild fixes one restart path. Safe rollback depends-on post-cutover write reconciliation. See [[cloud-data-platforms-and-analytics]].

### Decision and quality notes

Vendor migration retrospective, not tested tool behavior or an instruction to operate databases. Discovery metadata and cloud inventory may still be sensitive even when row values are excluded. Index/constraint recovery, trigger overhead, long-copy failures and target-write rollback require a rehearsal; no database or schema was changed. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which migration rehearsal proves source-only unique-key support, COPY failure recovery, index/FK rebuild, backlog convergence, full data checks and lossless rollback after writes reach the new target? See [[indexes/gaps]].


## 2026-11-19: An AI feature needs an exercised useful fallback

### Typed entities

project: incident.io; project: Skyscanner; concept: graceful degradation; concept: quality regression; decision: define a deterministic feature floor; file: raw/2026-11-16-rss-degrade-gracefully-designing-ai-features-that-keep-working-when-the-mo.md.

### Claims and evidence

- The practitioner account distinguishes availability from quality: successful responses can degrade after provider failover. Traces, judge scores and user feedback provide different signals; judges can miss new failure modes. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-degrade-gracefully-designing-ai-features-that-keep-working-when-the-mo.md)
- Provider substitution depends on prompt behavior, latency, cost, sensitivity and customer subprocessor constraints. A deterministic or manual feature floor preserves a useful outcome; partial failure and regularly exercised fallbacks matter. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-degrade-gracefully-designing-ai-features-that-keep-working-when-the-mo.md)

### Explicit relationships

Graceful degradation depends-on acceptable outcomes and permitted routing; availability does not supersede quality evidence. See [[agent-evaluation-and-benchmarks]] and [[ai-agent-harnesses]].

### Decision and quality notes

Single interview-based practitioner source, not controlled failover results. Invisible failover and visibly slower manual recovery are alternative examples. No provider policy changed. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which outage and low-quality-response drill measures user recovery, permitted provider routes, fallback freshness and the minimum useful deterministic outcome? See [[indexes/gaps]].


## 2026-11-19: Lazy routing reduces state while adding cold-contact failure modes

### Typed entities

project: Fly.io 6PN; project: Corrosion; project: VXLAN; project: WireGuard; project: udp-xdp; project: s6pnforwarderd; concept: lazy lookup; file: raw/2026-11-17-rss-throwing-out-the-phonebook.md.

### Claims and evidence

- Fly.io replaces fleet-wide migration maps with demand-loaded routes using VXLAN miss events, local Corrosion lookup and periodic/per-row refresh. The account reports roughly 100-200 routes on most hosts versus hundreds of thousands of old map entries. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-throwing-out-the-phonebook.md)
- Stateless same-network validation precedes a routing mark; absent validation means no mark and fails closed. Existing routes survive control-daemon failure; new destinations and recent migrations can fail. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-throwing-out-the-phonebook.md)
- The retrospective acknowledges about one-second cold TCP contact due to first-packet loss/retransmission and a temporary regional rollout problem. Buffering first packets is planned; dual-path coexistence enabled staged migration. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-throwing-out-the-phonebook.md)

### Explicit relationships

Lazy routing depends-on observable misses and refresh; isolation depends-on validation before admission. See [[kubernetes-platform-governance-and-cicd]].

### Decision and quality notes

Primary retrospective without replication. Route counts are per host, not a fleet-wide total. TCP retries do not prove UDP delivery or zero outage. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which routing replay measures cold TCP/UDP delivery, daemon loss, moved destinations, stale forwarding and fail-closed admission during mixed-version rollout? See [[indexes/gaps]].


## 2026-11-19: Seed replay requires controlling execution as well as fault randomness

### Typed entities

person: Unmesh Joshi; project: Tickloom; project: Jepsen; concept: deterministic simulation; concept: tick loop; concept: durable write; concept: architectural seam; file: raw/2026-11-19-rss-deterministic-simulation-testing.md.

### Claims and evidence

- The Tickloom teaching implementation models clock, scheduling, messages and storage progress through an explicit single-threaded tick loop. A fault seed alone cannot reproduce real OS/network/disk interleavings. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-deterministic-simulation-testing.md)
- The proposed seam permits production adapters to use threads and real I/O while returning completions only on the core thread. Simulated visible writes and synced durable bytes are separate; client histories and bounded post-heal progress test safety and liveness separately. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-deterministic-simulation-testing.md)
- Static rules and runtime thread-confinement checks complement seed/fault logs. Application-level simulation covers only its modeled boundary; it does not validate every serialization, OS, hardware or production-adapter behavior. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-deterministic-simulation-testing.md)

### Explicit relationships

Replayability depends-on controlled nondeterminism, ordering and pinned artifacts; correctness uses client-visible history. See [[agent-evaluation-and-benchmarks]] and [[formal-methods-and-agent-verification]].

### Decision and quality notes

Primary teaching-library article, not a universal distributed-system architecture or executed correctness result. Snippets reference multiple commits and show unordered maps before later insertion-order rules; pin a coherent implementation before relying on replay. No simulator installed. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which pinned simulator/core/adapter suite proves seed replay, thread confinement, crash durability, client-history safety and post-heal liveness, alongside real-adapter tests? See [[indexes/gaps]].

## 2026-11-20: Workload skew changes lock contention and cache locality in opposite ways

### Typed entities

person: Marc Brooker; concept: traffic mix; concept: Zipf distribution; concept: lock contention; concept: LRU cache; concept: concurrency limit; file: raw/2026-11-20-rss-traffic-mix-matters.md.

### Claims and evidence

- Brooker uses two illustrative 16-worker models: hot-key skew increases per-key lock waiting and depresses throughput, whereas a cache/storage model can improve throughput as skew raises cache locality. Matching request volume alone therefore does not establish a representative load test. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-traffic-mix-matters.md)
- The examples hold model-specific worker and service-time assumptions while varying key distribution. A referenced preliminary M365 incident report motivates the discussion but is not reproduced or independently investigated in the capture. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-traffic-mix-matters.md)

### Explicit relationships

Load-test validity depends-on workload mix, skew and resource behavior; contention and caching use different service paths. See [[api-testing-and-verification]] and [[edge-ai-and-ai-infrastructure-2026]].

### Decision and quality notes

Primary explanatory simulation essay, no production benchmark rerun. Interactive graph controls are text-captured without numeric curves; no quantitative scaling law or database procurement preference is promoted. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which production-derived workload replay preserves key skew, read/write mix, SKU/cache size and concurrency while measuring contention, hit rate, tail latency and saturation? See [[indexes/gaps]].


## 2026-11-23: Blobasaur trades strict durability for bounded blob-store throughput

### Typed entities

project: Zerodha; project: Blobasaur; library: SQLite; concept: per-shard writer; concept: pending tombstone; concept: relaxed durability; file: raw/2026-11-22-rss-distributed-high-performance-blob-storage-on-sqlite.md.

### Claims and evidence

- Zerodha describes Rust Blobasaur using Redis-compatible CRUD, compressed blobs and multiple SQLite WAL files. Each shard has a bounded writer queue and group commits with concurrent read connections. Expiry cleanup shares that writer in bounded batches; optional asynchronous acknowledgement needs a pending map with tombstones consulted by every read/existence/TTL path. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-distributed-high-performance-blob-storage-on-sqlite.md)
- Production uses synchronous=NORMAL for noncritical UI preferences, allowing loss of recent commits after OS/power failure; optional async_write acknowledges even before the database commit. Cluster slots are statically assigned, live rebalancing and automatic failover are absent, and local resharding is offline. Redis protocol compatibility is not full Redis capability parity. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-distributed-high-performance-blob-storage-on-sqlite.md)
- The 1-versus-16-shard experiment used compressed 64-KiB JSON, 64 connections, equal cache/read resources and tmpfs on one laptop; reported write scaling does not establish disk durability or general database superiority. The author reports AGPLv3 licensing and a separate three-node production deployment. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-distributed-high-performance-blob-storage-on-sqlite.md)

### Explicit relationships

Blobasaur uses SQLite and compression; read-your-writes depends-on pending-state coverage; cleanup serialization fixed writer contention. See [[edge-ai-and-ai-infrastructure-2026]].

### Decision and quality notes

Primary operational account; no storage system installed or benchmark reproduced. Alternative-store comparisons and latency are workload-specific author reports. Strictly durable financial records are outside the stated use case. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which pinned disk-backed workload and failure rehearsal verifies acknowledgement durability, pending deletes/TTL, bounded cleanup, offline resharding, static-slot recovery and license suitability? See [[indexes/gaps]].


## 2026-11-23: AI dependency health includes response quality and generated downstream state

### Typed entities

project: incident.io; project: Skyscanner; concept: quality SLO; concept: deterministic fallback; concept: generated context; file: raw/2026-11-22-rss-is-ai-just-another-third-party-dependency-yes-right-up-until-it-isn-t.md.

### Claims and evidence

- The practitioner interview applies ordinary dependency ownership, latency/error monitoring, gateways and failover to model APIs while distinguishing response quality from HTTP availability. Judges, user feedback and evaluations provide additional signals, with their own calibration needs. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-is-ai-just-another-third-party-dependency-yes-right-up-until-it-isn-t.md)
- Model/provider changes can affect artifacts and context consumed later by other agents, extending incident review beyond the immediate request. The article proposes deterministic code/fallbacks for portions that require repeatable outcomes; it does not establish that every AI feature can fail over safely. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-is-ai-just-another-third-party-dependency-yes-right-up-until-it-isn-t.md)

### Explicit relationships

AI reliability depends-on API availability and task quality; recovery uses bounded deterministic paths where suitable. See [[opentelemetry-genai-observability-and-ecosystem]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Interview-based operational guidance rather than a controlled availability study. The product-of-availabilities example needs series-dependency and independence assumptions; no universal reliability ceiling is promoted. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which quality-aware incident drill detects a healthy-HTTP degraded model, identifies generated artifacts needing review and verifies a useful authorized deterministic fallback? See [[indexes/gaps]].


## 2026-11-25: App Service geo-redundancy previews hosting failover without data replication

### Typed entities

project: Azure App Service; project: Azure Traffic Manager; concept: regional replica; concept: DNS failover; concept: last-known-good revision. file: raw/2026-11-24-rss-introducing-geo-redundancy-in-azure-app-service-simplify-multi-region-.md.

### Claims and evidence

- Microsoft's November 17 public-preview announcement describes managed regional web-app/plan replicas, supported content/config synchronization and revision inspection. Active routing uses weights; passive routing uses priorities. Traffic Manager selects healthy endpoints through DNS, so cache and client behavior affect failover timing. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-introducing-geo-redundancy-in-azure-app-service-simplify-multi-region-.md)
- Initial eligibility is Windows apps on Premium v3/v4 in supported multitenant regions. Databases, Storage, Key Vault, runtime state and external dependencies are not automatically replicated. Regional dependency validation and recovery tests remain necessary; an extra enabled-app charge and regional compute costs are described. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-introducing-geo-redundancy-in-azure-app-service-simplify-multi-region-.md)

### Explicit relationships

Hosting failover uses DNS health routing; application recovery depends-on independently resilient data and dependencies. See [[azure-agent-automation-and-identity]].

### Decision and quality notes

Preview hosting announcement, no measured recovery objective or supported-region/price refresh. Do not infer full application resilience, instant connection migration or data consistency from replica health. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which eligible App Service rehearsal verifies synchronized revisions, DNS/client failover delay, dependency/data recovery, regional configuration and last-known-good rollback? See [[indexes/gaps]].


## 2026-11-25: Disk fault simulation distinguishes process death from power-loss durability

### Typed entities

project: Antithesis; project: LazyFS; project: Amnesia; project: bbolt; concept: fsync failure; concept: torn write; concept: correlated fault. file: raw/2026-11-25-rss-nightmare-mode-simulating-disk-failures.md.

### Claims and evidence

- Antithesis explains that killing a process leaves kernel cache/writeback alive, so it does not reproduce loss of unsynced writes. Its FUSE-based Amnesia models volatile and durable state, discards volatile writes with process termination, and injects torn writes, errors and delayed/interleaved operations at meaningful syscall boundaries. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-nightmare-mode-simulating-disk-failures.md)
- The article's EIO/fsync example shows why a successful retry need not restore previously failed dirty pages. Its bbolt/etcd example needs an I/O failure followed by cache/power-loss effects to expose corruption that a simple restart misses. Exact filesystem and application semantics matter; the account supplies no local affected-version conclusion. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-nightmare-mode-simulating-disk-failures.md)

### Explicit relationships

Durability testing depends-on modeled cache, fsync and failure ordering; recovery evidence uses final persisted state. See [[api-testing-and-verification]].

### Decision and quality notes

Primary fault-injection engineering account, not a local database finding. No fault injected, service interrupted or vulnerable version inferred. Power-loss equivalence is within the described storage model, not a claim to cover all hardware/filesystem failures. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which disposable storage fixture verifies persisted-state invariants under EIO, torn writes, delayed I/O and power-loss sequences rather than relying on SIGKILL-only recovery? See [[indexes/gaps]].


## 2026-11-27: Azure hardware prediction complements application recovery

### Typed entities

project: Azure AFPD; project: Project Flash; project: SAP; concept: live migration; concept: Scheduled Events; file: raw/2026-11-26-rss-predicting-and-detecting-failures-how-azure-strengthens-reliability-fo.md.

### Claims and evidence

- Microsoft describes AFPD as fleet telemetry and prediction followed by allocation exclusion, eligible live migration or redeployment notification, and hardware repair. SAP illustrates the use case but is not the exclusive workload scope. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-predicting-and-detecting-failures-how-azure-strengthens-reliability-fo.md)
- The source reports improved hardware interruption prevention and repair throughput from fleet results. Live migration has VM-size restrictions and a pause; these are not an application availability guarantee or a replacement for redundancy, backups and failover. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-predicting-and-detecting-failures-how-azure-strengthens-reliability-fo.md)
- Resource Health, Resource Graph and Event Grid expose health information at different operational scales; Scheduled Events supports guest-side advance handling. Customer automation must handle long NotBefore horizons and workload-specific HA behavior rather than assuming every flagged VM migrates automatically. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-predicting-and-detecting-failures-how-azure-strengthens-reliability-fo.md)

### Explicit relationships

Infrastructure mitigation uses prediction and repair; workload resilience depends-on supported VM capabilities and tested recovery. See [[azure-agent-automation-and-identity]].

### Decision and quality notes

Vendor operational description; fleet percentages are not independent per-application evidence. No VM, subscription or HA configuration was queried or changed. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which actual VM-size and guest-HA rehearsal verifies health-event delivery, long scheduling horizons, migration eligibility, redeploy deadlines and application recovery? See [[indexes/gaps]].


## 2026-11-27: Single-writer balances require explicit spool acknowledgment semantics

### Typed entities

project: Autumn; project: Kafka; project: SQS; project: PostgreSQL; project: Redis; concept: partition fencing; concept: durable acceptance; file: raw/2026-11-27-rss-we-got-rid-of-redis-and-made-our-api-4x-faster.md.

### Claims and evidence

- Autumn describes replacing mutable Redis balance state plus delayed database flushes with customer-partitioned single-writer workers, durable mutation logging and batched PostgreSQL projection. Worker takeover replays from the database position and fences the previous owner; per-customer bursts queue behind one writer. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-we-got-rid-of-redis-and-made-our-api-4x-faster.md)
- The early Kafka-only acknowledgment description is qualified later by a stalled-append path that durably spools commands to SQS and acknowledges them. Acceptance therefore means Kafka or spool possession in the reported design; acknowledgment alone does not prove the mutation is already committed to Kafka or visible in PostgreSQL. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-we-got-rid-of-redis-and-made-our-api-4x-faster.md)
- The before/after weeks have different traffic volumes and report different speedups by operation and percentile. The four-times headline is not a universal Redis/Kafka comparison; partition ownership, ambiguous appends, spool replay, deduplication and projection recovery add operational obligations not demonstrated by latency figures. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-we-got-rid-of-redis-and-made-our-api-4x-faster.md)

### Resolved source interpretation

Preserved source framing (paraphrased): API acknowledgments wait for Kafka commit, making Kafka the sole durable acceptance path. [source](../raw/2026-11-27-rss-we-got-rid-of-redis-and-made-our-api-4x-faster.md)

superseded-by: [qualified interpretation](#resolution-2026-11-27-26); timestamp: 2026-11-27T09:11:57-05:00; reason: the later explicit spool exception and closing Kafka-or-SQS description qualify the earlier universal claim.

<a id="resolution-2026-11-27-26"></a>

Selected interpretation: normal acceptance uses Kafka, while the stated stall path accepts after durable SQS spooling; ordering and duplicate reconciliation need separate evidence. This is bounded static/source review, not executed runtime verification.

### Explicit relationships

Ordered balances use single-writer ownership and fencing; durable acceptance depends-on log/spool reconciliation and duplicate-safe replay. See [[cloud-data-platforms-and-analytics]].

### Decision and quality notes

First-party production account, no load-test reproduction or failure traces. Preserve the spool exception to the simplified source-of-truth wording; no product migration or billing correctness assurance inferred. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which failure suite verifies Kafka ambiguous appends, SQS fallback/replay ordering, duplicate suppression, fencing during handoff and balance/projection recovery after acknowledged requests? See [[indexes/gaps]].


## 2026-11-30: Frequent planned failover exercises only part of recovery

### Typed entities

person: Benjamin Cane; concept: warm standby; concept: active-active capacity; concept: planned failover; concept: failure detection; file: raw/2026-11-30-rss-if-you-want-failover-to-work-well-use-it-often.md.

### Claims and evidence

- The practitioner essay explains that idle standby can hide stale connections, expired credentials and changed network paths, while active-active still requires enough remaining capacity after a region is lost. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-if-you-want-failover-to-work-well-use-it-often.md)
- It proposes planned traffic shifts during supported release operations to exercise routing, replication consistency and in-flight requests. It explicitly distinguishes these rehearsals from testing unexpected failure detection and automated recovery. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-if-you-want-failover-to-work-well-use-it-often.md)

### Explicit relationships

Reliable recovery depends-on exercised traffic shifts, dependency health, survivor capacity and separately tested detection. See [[azure-agent-automation-and-identity]].

### Decision and quality notes

Qualitative operational guidance with no measured recovery objective. A planned release rehearsal is not evidence that emergency detection, failback or data recovery succeeds. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which controlled recovery rehearsal measures stale-standby dependencies, survivor capacity, in-flight retries, replication loss, failback and unplanned failure detection separately? See [[indexes/gaps]].


## 2026-12-02: Immutable schema snapshots move parsing off the request path

### Typed entities

project: GraphQL Hive Console; library: Redis; concept: binary snapshot; concept: struct-of-arrays; concept: single-flight build; file: raw/2026-12-01-rss-how-we-made-the-hive-console-schema-explorer-200x-faster-with-binary-g.md.

### Claims and evidence

- Hive Console replaces repeated immutable-schema parsing with versioned binary snapshots: typed-array columns, interned strings/owner sets, indexed relationships and lazily decoded descriptions. Redis stores compressed buffers and API instances keep memory-bounded opened snapshots; schema SDL remains the authoritative rebuild source. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-how-we-made-the-hive-console-schema-explorer-200x-faster-with-binary-g.md)
- Builds run in a background workflows service and deduplicate across instances. Waiting requests subscribe before scheduling, recheck storage, poll as a fallback to lossy pub/sub and stop waiting after 15 seconds while builds can continue. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-how-we-made-the-hive-console-schema-explorer-200x-faster-with-binary-g.md)
- The headline speedup measures the schema response component with an already warm in-memory snapshot. Cold fetch/build and ClickHouse analytics are separate costs; throughput, full page latency and off-heap memory are not eliminated. Cache diagnostics distinguish first-seen misses from eviction-driven misses. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-how-we-made-the-hive-console-schema-explorer-200x-faster-with-binary-g.md)

### Explicit relationships

Read performance uses immutable version keys and access-oriented representation; reliable completion depends-on stored state rather than notification alone. See [[cloud-data-platforms-and-analytics]].

### Decision and quality notes

First-party benchmark and implementation report; binary-reader maintenance and validation costs remain. No generic 200x application improvement inferred. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which differential/corruption/load suite verifies schema round trips, Unicode, format versions, bounded buffers, lost notifications, build failures and cold/warm end-to-end cost? See [[indexes/gaps]].

## Cosmos DB outbox delivery boundaries

The Microsoft example uses a transactional batch to commit business state and its event in the same logical partition. A change-feed worker publishes to Service Bus with a stable event ID. A replay after the broker’s deduplication window can deliver a duplicate. Recovery depends on idempotent consumers and an event TTL that covers the outage plus backlog drain time. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-web-implement-the-transactional-outbox-pattern-by-using-azure-cosmos-db.md)

Entities: Azure Cosmos DB and Azure Service Bus (projects), outbox and idempotent consumer (concepts).

Evidence limit: Microsoft documents at-least-once relay, ordering within a logical partition and possible loss if an unpublished event expires. The sample also identifies multithreading limitations.

Earlier framing in this capture: “guaranteed delivery of events.” superseded-by: [[distributed-systems-patterns#Cosmos DB outbox delivery boundaries]] · 2026-12-04T15:44:35-05:00 · The same guide documents loss on TTL expiry and duplicates after the broker window. The atomic guarantee applies to the database write. Relay and consumer guarantees depend on retention and replay handling.

## Where a streaming connector keeps its recovery position

Zalando’s operator reconciles stream declarations while connector pods handle events. Recovery uses the source’s checkpoint and retained log. A publish followed by a failed cursor commit can replay a batch. An outage longer than DynamoDB Streams retention can lose intermediate mutations even if a table scan restores current state. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-declarative-event-streaming-on-kubernetes-at-a-billion-events-a-day.md)

Entities: Fabric Event Stream and Kubernetes (projects), source checkpoint (concept).

Evidence limit: One operator’s production account. Its billion-events-per-day figure describes its fleet and workload.

## Worker concurrency during dependency failures

InfoQ describes Canva’s worker-local controller. It uses processing outcomes to reduce polling concurrency as processing failures rise and increase it as failures recede. During one reported overload, Canva recorded roughly 1.8 million failed attempts and 22 dead-lettered messages. Attempts, completed messages and dead letters measure different events. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-infoq-canva-worker-backpressure.md)

Entities: Canva queue workers (project), backpressure (concept).

This is a follow-up to the [same Canva account](../raw/2026-09-24-rss-queue-worker-local-backpressure-tradeoffs.md). It adds no independent replication. Reducing new work differs from delaying individual retries.

## Identity after gateway TLS termination

Microsoft’s gateway example uses separate TLS connections on each side of the proxy. It calls for backend certificate validation, separate gateway authentication and an explicit choice of caller or workload authorization. Unverified forwarded headers cannot establish identity. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-web-azure-gateway-offloading.md)

Entities: Azure Application Gateway (project), delegated identity and TLS (concepts).

Restrict backend access to the intended path. Keep routing that depends on business state in the service and measure the added hop at peak load.

## When a queue passes overload downstream

Microsoft’s queue pattern buffers bursts but warns that scaling consumers solely on backlog can exhaust a downstream resource. Load leveling depends on bounding total consumer throughput. Sustained arrivals above safe processing capacity increase queue depth and delay. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-web-azure-queue-based-load-leveling.md)

Entities: Azure Service Bus and Azure Functions (projects), load leveling (concept).

Monitor backlog age alongside dependency errors. Budget retries, handle duplicates idempotently and isolate poison messages. A synchronous caller may need a different design. See [[distributed-systems-patterns#Worker concurrency during dependency failures]] for an example of adaptive concurrency.

## Replaying coalesced DNS changes safely

InfoQ reports that Cloudflare uses changed fields to plan a smaller DNS build, then rereads current state before execution. The scheduler combines work by zone but tracks completion by Kafka partition. A later completion cannot advance the committed offset past a gap. Restart may repeat completed work.

Entities: Cloudflare Zone Builder (project), Kafka (project), contiguous offset (concept).

Check targeted output against a full build on identical input, then replay around a missing offset. Compare all affected keys, including shared metadata. The reported drop in the largest p99 delay spike from 14.6 to 1.21 minutes ends at the Quicksilver write. Global propagation lies outside that measurement.

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-infoq-cloudflare-targeted-dns-builds.md)

## Draining database pins before cutover

InfoQ reports that LinkedIn routes each entity to its pinned database ahead of the migration flag. A write refreshes the pin. After expiry the flag wins. Read-after-write consistency depends on visible pins and replication catching up before expiry. Strict mode rejects a write if the pin cannot persist. The reported fail-open fallback can expose stale reads during a store outage.

Entities: LinkedIn Business Platform (project), Database Pin (concept), write admission (decision).

Hold a recent write on the old database while advancing the flag. Check reads during lag and during a pin-store outage. At 100% rollout, count remaining old-database pins before declaring cutover. The secondary report gives no safe lifetime for another workload.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-infoq-linkedin-database-pin-migrations.md)

## Handling a conflict after message redelivery

Azure’s example uses the order ID as both Cosmos DB document ID and partition key for order creation. A conflicting create calls for comparing immutable fields or a request hash. A match permits acknowledgment. Different content under the same key goes to dead-letter handling with an alert.

Entities: Azure Service Bus (project), Cosmos DB (project), transactional inbox (concept).

Scope a shared inbox key to the consumer and logical operation. Commit the unique marker with the local write before acknowledging. For an external call left in progress, reconcile the outcome before retrying. Size retention for operator replays as well as broker retries. See [[azure-service-bus-and-functions-messaging]].

confidence: 1 source, last-confirmed 2026-12-20 (archived capture). [Source](../raw/2026-12-20-web-azure-idempotent-message-consumers.md)

### When a replay can repeat a write

Three Microsoft guides agree that consumers must tolerate repeated delivery. When duplicate detection is enabled, Service Bus filters repeated sends for a limited time. A worker can still commit and lose its acknowledgment. Replay that failure and check the resulting business state, even when broker filtering is enabled.

confidence: 3 sources, last-confirmed 2026-12-20 (shared guidance from one publisher). [Queue buffering](../raw/2026-12-15-web-azure-queue-based-load-leveling.md), [outbox replay](../raw/2026-12-03-web-implement-the-transactional-outbox-pattern-by-using-azure-cosmos-db.md) and [consumer recovery](../raw/2026-12-20-web-azure-idempotent-message-consumers.md).

## Recovering an expired step without repeating its effect

The scheduler records progress, a deadline and a total retry budget. The agent uses a stable operation ID across attempts. The supervisor requests recovery by conditionally claiming the expired attempt. In the Azure example, the attempt ID changes on retry and guards state updates. An expired worker can still finish an external write.

Entities: Scheduler Agent Supervisor (concept), Durable Functions (project), recovery ownership (decision).

Test a late response and two supervisors racing for the same step. Make the destination deduplicate the operation or reject stale attempts. Record partial and failed compensation separately so an operator can find unfinished work. The example specifies handling below and above the retry threshold but omits equality.

confidence: 1 source, last-confirmed 2026-12-23 (Microsoft architecture pattern). [Source](../raw/2026-12-23-web-azure-scheduler-agent-supervisor.md)

Earlier claim · The example attributes deduplication of orchestration events to duplicate detection on requests.

> superseded-by: [Detailed evidence](../raw/2026-12-23-web-azure-scheduler-agent-supervisor.md) · 2026-12-23T09:05:05-05:00 · The [consumer guide](../raw/2026-12-20-web-azure-idempotent-message-consumers.md) specifies the narrower guarantee. Service Bus filters repeated sends with the same message ID within a time window. That does not establish that a response handler delivers an event only once. Check event identity and business state on replay.

### When a worker outlives its lease

The [consumer and outbox evidence](#when-a-replay-can-repeat-a-write) also applies when a slow worker overlaps its replacement. Reproduce that ordering and inspect the destination for a second effect even if only one attempt can update the workflow record.

confidence: 4 sources, last-confirmed 2026-12-23 (three Microsoft guides and one practitioner example). [Outbox](../raw/2026-12-03-web-implement-the-transactional-outbox-pattern-by-using-azure-cosmos-db.md), [consumer](../raw/2026-12-20-web-azure-idempotent-message-consumers.md), [supervisor](../raw/2026-12-23-web-azure-scheduler-agent-supervisor.md) and [queue model](../raw/2026-12-23-web-addy-osmani-testing-coding-agents.md).

## Recovering a lost acceptance response

Microsoft’s polling pattern validates a submission before returning 202 with `Location` and `Retry-After`. A pending poll returns 200 with state. Completion can use 303 to direct a GET to the result. For a repeated submission with the same key and request, return the existing operation and skip the second enqueue.

Entities: Azure Functions (project), status resource (concept), idempotency key (concept).

Relationship: Retry handling depends-on a stable idempotency key.

The sample generates a fresh ID per POST and checks for a result blob. It shows neither key reuse nor a durable distinction between an unknown ID and unfinished work. Test a dropped 202, an unknown ID and an expired result. For cancellation, wait for worker acknowledgement and check any effects already committed.

confidence: 1 source, last-confirmed 2026-12-24 (Microsoft design guidance, incomplete example). [Source](../raw/2026-12-24-web-azure-asynchronous-request-reply.md)

Earlier claim · The sample describes its long poll as timing out after about a minute.

> superseded-by: [Detailed evidence](../raw/2026-12-24-web-azure-asynchronous-request-reply.md) · 2026-12-24T09:05:05-05:00 · The example doubles the delay before each wait. With the blob continuously absent, the waits run from 500 through 64,000 ms and total 127,500 ms before storage latency. Use an elapsed deadline when the actual budget is one minute.

### Checking retries at two boundaries

The HTTP key associates a repeated request with its original operation. The worker still needs to recognize an effect that succeeded just before a crash. Drop the acceptance response and separately interrupt the worker after its write. Inspect both the number of jobs and the number of business effects. See [[distributed-systems-patterns#Recovering an expired step without repeating its effect]].

confidence: 3 sources, last-confirmed 2026-12-24 (reinforced design guidance from two publishers). [HTTP pattern](../raw/2026-12-24-web-azure-asynchronous-request-reply.md), [message consumers](../raw/2026-12-20-web-azure-idempotent-message-consumers.md) and [durable execution](../raw/2026-12-24-rss-infoq-architecture-trends-2026.md).

## Keeping a claim check valid through redelivery

For oversized or sensitive messages, Microsoft suggests storing the payload first and publishing an identifier after the write succeeds. Authorize the reader separately. A reference can arrive twice or outlive the object. Conversely, a failed publish can leave an object with no message.

Entities: Claim Check (concept), Azure Blob Storage (project), payload retention (decision).

Relationship: Payload retrieval depends-on independent storage authorization.

Assign cleanup ownership, test the latest permitted retry and reconcile abandoned writes. Check that duplicate delivery produces one effect. Prefer inline delivery when size and sensitivity permit it and the extra storage round trip would breach the latency budget. See [[distributed-systems-patterns#Checking retries at two boundaries]].

confidence: 1 source, last-confirmed 2026-12-25 (Microsoft architecture guidance). [Source](../raw/2026-12-25-web-azure-claim-check.md)

## Tracing a webhook through a retained stream

The n8n example validates a webhook and writes it to Kafka before acknowledging receipt. Independent consumer groups can resume from saved positions. Ordering applies within a partition. A low lag reading cannot establish that an external action succeeded. Execution history cannot reveal an event that never arrived.

Entities: n8n (project), Apache Kafka (project), consumer offset (concept).

Relationship: Recovery after receipt depends-on durable storage and the retention window.

Test three failures separately. Reconcile a missing delivery against sender records, replay a lost acknowledgment with the same event ID and check that an older alert cannot undo a later recovery. Choose a retained stream when readers need independent replay.

confidence: 1 source, last-confirmed 2026-12-26 (n8n architecture example, sender retry policy varies). [Source](../raw/2026-12-26-rss-n8n-event-streaming-webhooks.md)

### Checking the effect after replay

Four documents support testing duplicate delivery at the destination. Interrupt processing after the write and before acknowledgment, then redeliver. Check the final business record and the number of external effects. Broker deduplication may expire before recovery.

confidence: 4 sources, last-confirmed 2026-12-26 (reinforced practice across two publishers, transport guarantees vary). [Webhook example](../raw/2026-12-26-rss-n8n-event-streaming-webhooks.md), [queue buffering](../raw/2026-12-15-web-azure-queue-based-load-leveling.md), [outbox](../raw/2026-12-03-web-implement-the-transactional-outbox-pattern-by-using-azure-cosmos-db.md) and [consumer recovery](../raw/2026-12-20-web-azure-idempotent-message-consumers.md).

## Sharing outbound capacity across workers

Microsoft’s batch example buffers work durably and grants each processor temporary shares of downstream throughput. As leases expire, the processor reduces both dequeue and send rates. The quota may count bytes or request units, so equal batch sizes can consume unequal capacity.

Entities: Azure Blob Storage (project), capacity lease (concept), retry budget (concept).

Relationship: Each worker’s permitted rate depends-on the capacity shares it currently holds.

Count retries and interactive traffic against the same total or allocate bounded shares. Honor Retry-After and spread releases across the interval. Test lease loss during a backlog. Measure in-flight concurrency separately when long calls saturate the worker.

confidence: 1 source, last-confirmed 2026-12-26 (Azure design guidance, sample lease sizes are illustrative). [Source](../raw/2026-12-26-web-azure-rate-limiting-pattern.md)

## Recovering an event after duplicate history expires

n8n’s Remove Duplicates node retains limited history. An error workflow can receive execution details without preserving the original event needed for replay. The guide distinguishes repeated delivery of one event from late delivery of a different, older update.

Entities: n8n (project), event version (concept), dead-letter queue (concept).

Relationship: Replay depends-on retaining the original event safely. Ordering uses a version or sequence check alongside the event ID.

Reprocess an order update after the duplicate history expires, then deliver it after cancellation. Check for both a repeated external action and a reversal of the cancellation.

confidence: 1 source, last-confirmed 2026-12-28 (n8n workflow example, retention settings unverified). [Source](../raw/2026-12-28-rss-n8n-event-driven-workflow-automation.md)

### Testing the destination after a worker fails

The [earlier replay check](#checking-the-effect-after-replay) gains support from two more documents. A queue can assign a message to one worker and still deliver it again after a failure. Record the final state and count external writes after retry, including when the first worker finished its write but lost the acknowledgment.

confidence: 6 sources, last-confirmed 2026-12-28 (reinforced across two publishers, delivery settings vary). [Event workflow](../raw/2026-12-28-rss-n8n-event-driven-workflow-automation.md), [competing workers](../raw/2026-12-28-web-azure-competing-consumers.md), [webhooks](../raw/2026-12-26-rss-n8n-event-streaming-webhooks.md), [load leveling](../raw/2026-12-15-web-azure-queue-based-load-leveling.md), [outbox](../raw/2026-12-03-web-implement-the-transactional-outbox-pattern-by-using-azure-cosmos-db.md) and [idempotent consumers](../raw/2026-12-20-web-azure-idempotent-message-consumers.md).

## Reserving capacity for unaffected callers

Microsoft describes two places to isolate capacity. On the client, separate connection pools keep a stalled dependency from occupying every connection. On the service, separate worker pools can reserve capacity for critical callers. Finer partitions can leave capacity idle.

Entities: Azure (project), bulkhead (concept), connection pool (concept).

Relationship: Fault containment depends-on partitioning the resource that actually runs out.

Stall one dependency while sending normal traffic to another. Compare latency and saturation per pool. Check for shared limits further downstream before paying for more partitions.

confidence: 1 source, last-confirmed 2026-12-28 (Azure design guidance, local bottleneck unknown). [Source](../raw/2026-12-28-web-azure-bulkhead-isolation.md)

## Checking DNS replication and resolver routing separately

GitHub reports that Excelsior answers internal queries from local PowerDNS state. Lightning Stream merges snapshots through Azure Blob Storage. A separate updater polls the authoritative zone list and reloads the recursor’s forwarding rules. A storage outage can leave an old zone answerable while a new change has yet to arrive.

Entities: Excelsior (project), PowerDNS (project), Lightning Stream (project), zone forwarding (concept).

Relationship: Record convergence uses shared snapshots. Reachability of a new local zone also depends-on the recursor update.

For a test zone, time the authoritative change and the first correct recursive answer separately. GitHub used dnstap to compare shadow answers, latency and resource use while the old resolver still served clients. Check stale answers as well as outright failures.

confidence: 1 source, last-confirmed 2026-12-29 (GitHub engineering account of its internal system, no local failover data). [Source](../raw/2026-12-29-rss-github-dns-rearchitecture.md)

## Limiting a direct upload to one destination

In Azure’s example an API authorizes the caller, chooses a blob name and uses its managed identity to issue a short-lived, create-only user delegation SAS over HTTPS. Storage receives the bytes directly. A create grant can prevent overwrite while still leaving the size of the first upload uncontrolled.

Entities: Azure Blob Storage (project), Valet Key (concept), create-only grant (decision).

Relationship: Direct transfer uses a scoped grant. Enforcing a limit before storage depends-on a component that can inspect or constrain the transfer.

Keep signed URLs out of logs. Correlate issuance with storage events, check denied overwrites and validate content before use. If a hard byte limit must apply before storage, verify enforcement there or retain an intermediary that enforces it.

confidence: 1 source, last-confirmed 2026-12-29 (Azure pattern example, quotas and revocation depend on the store and grant). [Source](../raw/2026-12-29-web-azure-valet-key.md)

## Routing a tenant after moving its data

Azure’s deployment stamp groups application resources and data for a subset of tenants. In the example, a traveler connects to a nearby gateway that forwards the request to the stamp holding that tenant’s data. Multiple stamps can isolate failures while leaving a tenant without service during a regional outage.

Entities: Azure API Management and Azure Cosmos DB (projects), deployment stamp (concept).

Relationship: The gateway uses a replicated tenant map. Recovery depends-on access to the tenant’s data and a valid route to it.

Rehearse a move between two stamps. Check reads and writes through each gateway while mappings converge. Verify rollback and retained data before retiring the old stamp. Budget for duplicated resources and shared routing dependencies.

confidence: 1 source, last-confirmed 2026-12-30 (Azure design example, no recovery measurement). [Source](../raw/2026-12-30-web-azure-deployment-stamps.md)

## Limiting the resource a tenant can exhaust

Azure recommends measuring which resource saturates first. A request rate cap can leave a fan-out service short of concurrent connections. Local counters can undercount a tenant spread across replicas, while shared counters add latency. The guide uses 429 for caller limits and 503 for temporary service overload.

Entities: tenant quota, concurrent requests and backpressure (concepts).

Relationship: The limiter uses tenant counters and saturation signals. Its scope depends-on the resource being protected. See [[distributed-systems-patterns#Reserving capacity for unaffected callers]].

Spread one tenant’s burst across replicas and stall a dependency. Measure rejection cost, unaffected tenants’ p99 latency and recovery. Return retry timing and check that upstream callers slow down when dependencies signal overload.

confidence: 1 source, last-confirmed 2026-12-30 (Azure design guidance, workload thresholds unknown). [Source](../raw/2026-12-30-web-azure-tenant-throttling.md)

The [Azure retry pattern](../raw/2026-10-26-web-retry-pattern.md), [n8n workflow guide](../raw/2026-10-31-rss-throttling-vs-rate-limiting-backoff-strategies-for-workflows.md) and [Azure throttling guide](../raw/2026-12-30-web-azure-tenant-throttling.md) reinforce the same design check. Bound retries so a busy dependency gets time to recover. Count downstream attempts per original request during an overload test.

confidence: 3 sources, last-confirmed 2026-12-30 (reinforced guidance from two publishers, no tested local limit).

## Limiting recovery probes to the failing dependency

A closed breaker uses recent failures to decide when to open and reject calls. After a delay, the half-open state admits limited probes. A failed probe reopens the breaker. In Azure’s example, consecutive successes restore normal traffic.

Isolation depends on grouping failures by the resource that can recover independently. A shared counter can block healthy shards or mask one failing shard. The Cosmos DB example opens on the first HTTP 429 response. Other workloads may need a different threshold.

Stall one shard, trace calls through each state and measure healthy traffic. Check retry behavior during rejection and the total probe rate across replicas. See [[distributed-systems-patterns#Reserving capacity for unaffected callers]].

Entities: circuit breaker, failure window and half-open probe (concepts), breaker scope (decision).

confidence: 1 source, last-confirmed 2027-01-02 (Azure design guidance, local thresholds unknown). [Source](../raw/2027-01-02-web-azure-circuit-breaker.md)

## Deciding when a gateway can return partial data

One order-summary request can trigger calls for the order, shipment and customer profile. The gateway uses the combined results to save client round trips. It also becomes a shared failure point. Azure recommends moving complex business logic or long-running orchestration to a separate service behind it.

Decide which missing data invalidates the whole result. Distinguish unavailable fields from genuine empty values and label cached data. Trace each downstream call under the same request and test a stalled dependency under load.

See [[distributed-systems-patterns#Limiting recovery probes to the failing dependency]].

Entities: Azure API Management (project), gateway aggregation (concept), partial response (decision).

confidence: 1 source, last-confirmed 2027-01-02 (Azure architecture example, latency gains unmeasured). [Source](../raw/2027-01-02-web-azure-gateway-aggregation.md)

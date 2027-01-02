# Azure Service Bus and Azure Functions Messaging

## Decision-useful summary
Azure Functions batch processing for Azure Service Bus now has a clearer production pattern: use batch cardinality for throughput, disable automatic completion, settle each message independently, and combine application-level exponential backoff with a dependency-level circuit breaker when downstream services degrade. For HoneyDrunk queue workers, this is a strong candidate pattern when throughput matters, messages have mixed failure modes, and serverless scale could amplify retry storms. [sources: raw/2026-05-10-rss-azure-blog-the-problem-all-or-nothing-batch-processing-in-azure-servic.md; raw/2026-05-16-rss-azure-blog-exponential-backoff-and-circuit-breaker-for-service-bus-tri.md]

## Claims
- Azure Functions Service Bus triggers in batch mode can suffer an all-or-nothing failure mode where one failed message causes the entire batch to be retried, duplicating successful work and increasing cost/idempotency burden. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-rss-azure-blog-the-problem-all-or-nothing-batch-processing-in-azure-servic.md]
- Per-message settlement lets a single function invocation complete successful messages, abandon transient failures, dead-letter poison messages, or defer messages requiring later retrieval by sequence number. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-rss-azure-blog-the-problem-all-or-nothing-batch-processing-in-azure-servic.md]
- In Node.js/TypeScript, the source says manual settlement requires Service Bus SDK bindings, `autoCompleteMessages: false`, `cardinality: 'many'`, and settlement actions such as `complete`, `abandon`, `deadletter`, and `defer`. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-rss-azure-blog-the-problem-all-or-nothing-batch-processing-in-azure-servic.md]
- Python V2 functions and .NET isolated worker functions also expose batch messages plus message-action APIs for per-message completion/dead-letter/abandon behavior. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-rss-azure-blog-the-problem-all-or-nothing-batch-processing-in-azure-servic.md]
- Exponential backoff answers when to retry a failed message, while a circuit breaker answers whether the function should call an unhealthy downstream dependency at all. Used together, they reduce retry storms, downstream overload, and queue churn. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-azure-blog-exponential-backoff-and-circuit-breaker-for-service-bus-tri.md]
- Azure Functions Service Bus retry scheduling can copy message metadata, increment retry count in application properties, schedule a future message, complete the current message, and dead-letter/quarantine after a maximum retry budget. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-azure-blog-exponential-backoff-and-circuit-breaker-for-service-bus-tri.md]
- Production circuit breaker state for Azure Functions should live in shared state such as Azure Managed Redis or Cosmos DB rather than per-process memory, because Functions can scale out across instances. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-azure-blog-exponential-backoff-and-circuit-breaker-for-service-bus-tri.md]

## Typed entities
- service: Azure Service Bus
- platform: Azure Functions
- feature: Service Bus trigger batch mode
- feature: per-message settlement
- pattern: exponential backoff
- pattern: circuit breaker
- concept: dead-letter queue
- concept: quarantine queue
- service: Azure Managed Redis
- service: Cosmos DB
- action: complete
- action: abandon
- action: dead-letter
- action: defer
- library: `@azure/functions-extensions-servicebus`
- library/API: `ServiceBusMessageActions`
- file: raw/2026-05-10-rss-azure-blog-the-problem-all-or-nothing-batch-processing-in-azure-servic.md
- file: raw/2026-05-16-rss-azure-blog-exponential-backoff-and-circuit-breaker-for-service-bus-tri.md

## Explicit relationships
- Azure Functions uses Service Bus triggers to process Azure Service Bus messages.
- Service Bus batch mode depends-on idempotent consumers when automatic all-or-nothing retry behavior is used.
- Per-message settlement supersedes all-or-nothing batch retry for mixed-success batches when manual settlement is enabled.
- `abandon` can be used with application properties to implement retry/backoff metadata without separate infrastructure.
- Exponential backoff uses Service Bus scheduled messages to delay retries and reduce synchronized dependency pressure.
- Circuit breaker state depends-on shared storage for scale-out Functions apps.
- DLQ and quarantine queues are alternative failed-message paths; DLQ fits broker-owned failure handling, while quarantine fits application-owned inspection/replay workflows.
- [[Microsoft .NET AI Stack]] may use Azure Functions hosting for durable workflows; queue-triggered work should apply the same failure-isolation discipline when backed by Service Bus.

## HoneyDrunk implications
- For queue workers that process independent items, prefer batch + per-message settlement over single-message invocations or whole-batch failure semantics.
- Do not relax idempotency entirely: settlement reduces duplicate redelivery for completed messages, but crashes, lock loss, and downstream retries still require safe handlers.
- Dead-letter malformed messages quickly; reserve abandon/retry for transient failures with explicit retry metadata.
- Add jitter and max retry budgets before using Functions scale-out against weak downstream dependencies.
- If a breaker is needed, design shared state and operator dashboards at the same time as retry code; in-memory state is not enough beyond demos.

## Confidence and quality notes
- Quality posture: decision-usable for Azure Functions/Service Bus implementation scouting; verify package/API names against current docs before coding.
- Weak spots: source is vendor-authored and example-heavy.
- Privacy filter: no credentials or private payload examples copied.


## 2026-11-27: Trigger count does not determine code reuse or runtime isolation

### Typed entities

project: Azure Functions; project: AWS Lambda; concept: Function App; concept: event source mapping; decision: separate entry-point contracts; file: raw/2026-11-27-rss-azure-functions-and-aws-lambda-one-trigger-vs-multiple-triggers-what-c.md.

### Claims and evidence

- The Microsoft-hosted comparison distinguishes one trigger per Azure function from a Function App containing many functions. Lambda can accept independent invocations from several configured sources; those are not combined into a single event or a synchronized join. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-azure-functions-and-aws-lambda-one-trigger-vs-multiple-triggers-what-c.md)
- Both arrangements can reuse one application service. HTTP, queue batches and scheduled events still require their own payload, response, retry and settlement handling; Lambda SQS integration uses a polling event source mapping rather than a generic push trigger. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-azure-functions-and-aws-lambda-one-trigger-vs-multiple-triggers-what-c.md)
- Functions deployed in one app share app-level settings and resources; multiple sources targeting one Lambda share its configuration/concurrency constraints. Separate source-facing methods alone do not prove independent scaling or fault isolation. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-azure-functions-and-aws-lambda-one-trigger-vs-multiple-triggers-what-c.md)

### Explicit relationships

Code reuse uses a shared service; execution behavior depends-on source contracts and hosting boundaries. See [[azure-agent-automation-and-identity]].

### Decision and quality notes

Vendor-hosted design comparison, no AWS primary-document refresh or provider execution. Publication metadata and rendered date differ by a day; retained as capture provenance rather than a release claim. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which mixed-source fixture verifies payload normalization, partial-batch failure, idempotency, source-specific responses and app/function concurrency isolation? See [[indexes/gaps]].


## 2026-11-28: Managed connectors distinguish delivery mode from action SDK coverage

### Typed entities

project: Azure Functions; project: Azure Connector Namespace; library: Connector SDK; concept: polling trigger; concept: webhook trigger; concept: batch scaling; file: raw/2026-11-28-rss-managed-connectors-in-azure-functions-are-now-generally-available.md.

### Claims and evidence

- Microsoft's November 17 announcement states managed connectors for Functions are GA, with Connector Namespace owning connections/authentication and Functions owning event-driven execution. It describes C#, Python and TypeScript paths; generic trigger coverage across the catalog does not imply every connector has a typed action SDK. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-managed-connectors-in-azure-functions-are-now-generally-available.md)
- The GA account adds polling delivery, pending-event-driven scaling and batching alongside webhook push. Batch size, pending-event threshold and polling interval govern the tradeoff. Its VS Code/Core Tools minimum versions are dated setup prerequisites, not verified installed tools. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-managed-connectors-in-azure-functions-are-now-generally-available.md)
- The announcement distinguishes no extra integration fee from paid Functions hosting and connector-call usage. Provisioning required namespace/connection/trigger resources remains part of local testing; no resource setup or guaranteed delivery semantics follow from the example. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-managed-connectors-in-azure-functions-are-now-generally-available.md)

### Explicit relationships

Connector triggers depend-on configured namespace connections and delivery mode; action support depends-on connector/operation SDK coverage. See [[azure-agent-automation-and-identity]].

### Decision and quality notes

Vendor GA announcement, no provider call or deployment. Do not transfer Service Bus settlement guarantees to managed connectors without their own contract. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which supported connector fixture verifies polling/webhook delivery, duplicate events, batch partial failure, connection expiry, scale behavior, SDK action coverage and usage cost? See [[indexes/gaps]].


## 2026-11-30: Functions Ignite features have separate execution and validation limits

### Typed entities

project: Azure Functions; project: Durable Task Scheduler; project: Microsoft Agent Framework; concept: worker-only container; concept: audit validation; concept: durable task queue; file: raw/2026-11-30-rss-what-s-new-in-azure-functions-and-durable-task-scheduler-at-microsoft-.md.

### Claims and evidence

- Microsoft’s November 17 roundup reports managed connectors and the Agent Framework durable extension as GA, but Flex worker-only containers, DTS disaster recovery/task queues and several agent/language tools as previews. The container image owns worker/code/OS dependencies while Azure patches host/listeners/scaler. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-what-s-new-in-azure-functions-and-durable-task-scheduler-at-microsoft-.md)
- Flex deployment validation runs an isolated worker and logs startup/trigger findings in audit mode; failed initialization does not block deployment. Network Troubleshooter on Flex performs static control-plane checks rather than the live connectivity checks described for other plans. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-what-s-new-in-azure-functions-and-durable-task-scheduler-at-microsoft-.md)
- DTS private endpoints are described for Consumption and Dedicated while customer-managed keys require Dedicated. Queue dispatch rate control, durable state and idle approval waits do not themselves ensure idempotent external actions or semantic correctness. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-what-s-new-in-azure-functions-and-durable-task-scheduler-at-microsoft-.md)

### Explicit relationships

Durable execution depends-on persisted task-hub state and replay-safe application work; release safety depends-on explicit gates beyond audit-only diagnostics. See [[microsoft-dotnet-ai-stack]] and [[distributed-systems-patterns]].

### Decision and quality notes

Dated first-party umbrella announcement; individual capability statuses, runtimes, SKUs and connector operations must be checked separately before implementation. No deployment, provider call or disaster-recovery rehearsal performed. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which pinned Functions/DTS fixture verifies replay-safe side effects, queue dispatch limits, SKU/private networking, container startup failure and explicit release blocking beyond audit-mode warnings? See [[indexes/gaps]].


## 2026-12-02: Private container delivery requires distinct build, registry and runtime paths

### Typed entities

project: Azure Functions; project: Azure DevOps; project: Azure Container Registry; concept: private DNS; concept: VNet image pull; file: raw/2026-12-01-web-no-public-doors-shipping-containerized-azure-functions-through-a-fully.md.

### Claims and evidence

- The pattern places self-hosted builders in a private network, pushes to private Premium ACR and runs a private Linux Function App. Inbound private endpoints, outbound VNet integration, private DNS/data endpoints and explicit vnetImagePullEnabled are separate requirements. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-web-no-public-doors-shipping-containerized-azure-functions-through-a-fully.md)
- Pipeline push/deploy privileges are separated from runtime pull/data roles, using Entra and managed identity rather than registry admin credentials. Its Running status check is only a startup signal; the hardening table still calls for health checks, correctly configured approvals and narrower roles. Required external feed/control-plane egress remains explicit despite the fully-private headline. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-web-no-public-doors-shipping-containerized-azure-functions-through-a-fully.md)

### Explicit relationships

Private image delivery depends-on routing, DNS and separate authorized identities; release acceptance depends-on functional health. See [[container-supply-chain-and-compliance]].

### Decision and quality notes

Vendor-hosted pattern, not SKU/network verification for this account. No resources provisioned or access changed. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which scoped deployment rehearsal verifies private registry/data DNS, image pulls, runtime health, least privilege, approval identity and immutable rollback artifacts? See [[indexes/gaps]].

## Separating queue ownership from completion

Competing workers share a queue. PeekLock temporarily hides a message from other workers, but abandonment can expose it again. Parallel workers can finish out of order. Microsoft describes sessions for ordered groups and dead-lettering for repeated failures.

Entities: Azure Service Bus (project), Azure Functions (project), PeekLock (concept), message session (concept).

Relationship: A delivery attempt uses one worker. A reliable result depends-on correlating completion with the request and handling redelivery safely.

Stop a worker after the destination write and before settlement. Check the result when another worker retries. Test ordered sessions separately from duplicate handling. See [[distributed-systems-patterns#Checking the effect after replay]].

confidence: 1 source, last-confirmed 2026-12-28 (Azure pattern, automatic settlement example only). [Source](../raw/2026-12-28-web-azure-competing-consumers.md)

## Checking business order inside a message session

Azure’s convoy example assigns each order its own Service Bus `SessionId`. One consumer locks a session and handles messages serially while other orders progress in parallel. The broker preserves enqueue order. Network delays can already have reversed two producer operations before enqueue.

Entities: Azure Service Bus (project), Sequential Convoy (concept), order key (decision).

Relationship: Business order depends-on correct keys and producer sequence checks. A stalled session limits throughput for its own key.

Send the second operation first and inject a poison message on the same order. Check for a detected gap, continued progress on another order and an explicit recovery decision before dependent changes resume. Test duplicate effects separately as in [[azure-service-bus-and-functions-messaging#Separating queue ownership from completion]].

confidence: 1 source, last-confirmed 2026-12-29 (Azure design example, session settings and recovery untested). [Source](../raw/2026-12-29-web-azure-sequential-convoy.md)

## Finding a failed message before replay

Inspect the queue or individual topic subscription for a processing failure. For a failed send via another entity, inspect the forwarding source’s transfer dead-letter queue. The .NET receiver uses `SubQueue.DeadLetter` and `SubQueue.TransferDeadLetter` respectively. Ordinary dead letters have no automatic expiry or cleanup.

Diagnosis depends on the reason and settlement history. Repeatedly closing a receiver before settling a locked message can eventually exhaust the delivery count. Check that path before classifying a payload as malformed.

Record a sanitized reason, correct the cause and verify the destination effect before clearing the retained message. Check [[azure-service-bus-and-functions-messaging#Distinguishing a repeated send from a new retry]] before resubmission.

Entities: Azure Service Bus (project), Azure.Messaging.ServiceBus (library), transfer dead-letter queue (concept).

confidence: 1 source, last-confirmed 2027-01-02 (Microsoft Service Bus guide, recovery untested). [Source](../raw/2027-01-02-web-azure-service-bus-dead-letter-queues.md)

## Distinguishing a repeated send from a new retry

With duplicate detection enabled, a repeated send inside the history window can succeed while the broker drops the copy. Scheduled and immediate messages share this check. The guide gives a ten-minute default and describes the throughput cost of keeping a longer history.

The overview initially describes uniqueness by `MessageId` alone.

> superseded-by: [Partition rules](../raw/2027-01-02-web-azure-service-bus-duplicate-detection.md#how-it-works) · 2027-01-02T09:08:38-05:00 · The same guide explicitly limits that rule to unpartitioned entities. With partitioning the broker uses `MessageId` and `PartitionKey` together. A session’s partition key must match its session ID.

After a lost acknowledgment, reconstruct the same send identity. For a deliberate new attempt, check that the broker can distinguish it while the consumer still recognizes the original operation. Track the business effect across deliveries.

Relationship: A scheduled retry uses a send identity. Safe replay depends-on consumer idempotency.

Entities: Azure Service Bus (project), duplicate detection window (concept), retry identity (decision).

confidence: 1 source, last-confirmed 2027-01-02 (Microsoft Service Bus reference, partition-specific rule controls). [Source](../raw/2027-01-02-web-azure-service-bus-duplicate-detection.md)

The [May retry example](../raw/2026-05-16-rss-azure-blog-exponential-backoff-and-circuit-breaker-for-service-bus-tri.md) uses a different message ID for the scheduled retry and stores the previous ID in application metadata. Read it alongside [broker filtering](../raw/2027-01-02-web-azure-service-bus-duplicate-detection.md) and [consumer idempotency](../raw/2026-12-20-web-azure-idempotent-message-consumers.md). Count accepted sends, deliveries and committed effects separately. A successful send alone cannot prove that the intended work ran once.

confidence: 3 sources, last-confirmed 2027-01-02 (reinforced recovery check from one publisher).

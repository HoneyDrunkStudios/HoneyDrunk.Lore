# Enterprise Agent Business Semantics

## Decision-useful summary
Enterprise agents that answer business questions need a governed meaning layer, not just data access. The Databricks/Thoughtworks source is useful because it makes "semantic context" concrete: metric definitions, owners, trusted systems of record, relationship status, citations, versioned approved definitions, and tests over golden business questions. For HoneyDrunk, this is the same reliability problem as Lore: source access is necessary, but decision-useful answers require cited, versioned, owner-approved truth. [source: raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md]

## Source-backed claims
- Thoughtworks argues that Databricks Unity Catalog and governance layers can solve access while leaving agents unable to reliably understand business terms such as revenue, churn, customer, account, product, or the trusted source for a metric. confidence: 1 Thoughtworks practice source, last-confirmed 2026-08-22. [source: raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md]
- The source says Genie Ontology, OntoBricks, and Ontos address different meaning-layer needs: discovered query-time context, formal ontologies/reasoning, and curated ownership/data contracts. confidence: 1 source, last-confirmed 2026-08-22. [source: raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md]
- The source recommends keeping discovered meaning and approved meaning in separate lanes so model suggestions can start as candidates without quietly becoming business truth. confidence: 1 source, last-confirmed 2026-08-22. [source: raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md]
- The source recommends a "meaning regression suite" of golden business questions that assert on approved metrics, approved relationships, citations, and ambiguity handling rather than prose style. confidence: 1 source, last-confirmed 2026-08-22. [source: raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md; page: [[agent-evaluation-and-benchmarks]]]

## Typed entities
- platform: Databricks
- catalog/governance layer: Unity Catalog
- feature: Genie Ontology
- project: OntoBricks
- project: Ontos
- concept: meaning layer
- concept: approved definition
- concept: discovered meaning
- artifact/control: meaning regression suite
- artifact/control: golden question-answer pair
- standard/domain ontology examples: FIBO, FHIR, CDISC

## Explicit relationships
- Business agents depend-on approved metric definitions, source-of-record ownership, explicit relationships, citations, and versioned meaning.
- Genie Ontology complements OntoBricks and Ontos because discovered context, formal semantics, and curated data contracts address different failure modes.
- Discovered meaning contradicts approved business truth when a model suggestion is used without owner verification.
- Meaning regression suites complement truth contracts by testing semantic correctness at the business-definition layer.

## HoneyDrunk implications
- Treat Lore's confidence notes, source citations, and indexes as a lightweight meaning layer; any future business agent needs the same discipline before answering operational questions.
- For HoneyDrunk analytics or customer/process agents, version approved definitions and test them with golden questions before exposing decision automation.
- Keep inferred relationships explicitly marked until a domain owner verifies them.

## Confidence and quality notes
- Quality posture: decision-useful practice guidance from one Thoughtworks source. It should shape architecture and eval design, not vendor selection.
- Privacy filter: no proprietary data, customer records, credentials, or private business definitions copied.

## 2026-09-11 legacy modernization as context recovery

### Source-backed claims
- Thoughtworks' AWS Transform/AI-works source says the durable enterprise asset for AI-ready modernization is business intent encoded in legacy systems, not just code or data. confidence: 1 Thoughtworks practice/vendor-partner source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-thoughtworks-insights-how-thoughtworks-combines-ai-works-with-aws-tran.md]
- The source frames modernized architectures as easier for AI agents to reason over when business context becomes reusable, governed, and continuously regenerated rather than left as one-time migration documentation. confidence: 1 source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-thoughtworks-insights-how-thoughtworks-combines-ai-works-with-aws-tran.md]

### Typed entities
- `concept`: context recovery
- `artifact`: governed specification
- `artifact`: enterprise context library
- `platform`: AWS Transform
- `platform`: AI/works

### Explicit relationships
- Enterprise-agent reliability depends-on business context recovery and governed specifications.
- Modernization outputs complement semantic layers only when they remain versioned, reusable, and validated as systems evolve.

### HoneyDrunk implications
- For any future business agent, treat legacy workflow/rule extraction as semantic infrastructure that needs citations, owners, and regression tests.

### Quality notes
- Vendor/practice guidance; use for architecture posture, not tool procurement without local validation.

## 2026-09-12 data readiness for agentic AI

### Sources
- [Martin Fowler: Making your data ready for agentic AI](../raw/2026-09-12-rss-martin-fowler-making-your-data-ready-for-agentic-ai.md)
- [Thoughtworks: From specification to production - building enterprise platforms with agentic AI](../raw/2026-09-12-rss-thoughtworks-insights-from-specification-to-production-building-enterp.md)

### Typed entities
- `concept`: data contract
- `standard`: Open Data Contract Standard
- `architecture`: medallion architecture
- `tier`: Bronze
- `tier`: Silver
- `tier`: Gold
- `tier`: Adaptive Gold
- `concept`: context layer
- `concept`: capability model
- `pattern`: confidence-threshold routing
- `pattern`: delegated access / just-in-time credentials
- `practice`: specification-to-production platform generation

### Claims
- Fowler/Thoughtworks argues that agent-ready data must be trusted, contextual, traceable, governed, and operational, with data contracts, freshness SLAs, quarantine paths, lineage, auditability, and clear ownership before agents act on it. confidence: 1 Fowler/Thoughtworks practice source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-martin-fowler-making-your-data-ready-for-agentic-ai.md]
- The source recommends agents consume governed Gold-or-better data in a medallion model, with unstructured sources held to similar metadata, freshness, quality, and confidence-routing expectations. confidence: 1 source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-martin-fowler-making-your-data-ready-for-agentic-ai.md]
- Thoughtworks' specification-to-production case study claims agentic AI generated a cloud-native enterprise platform from natural-language specifications with generated backend services, frontend, infrastructure, tests, and security; treat this as practitioner case evidence, not a universal benchmark. confidence: 1 Thoughtworks practitioner case source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-thoughtworks-insights-from-specification-to-production-building-enterp.md]

### Explicit relationships
- Enterprise-agent reliability depends-on data contracts, semantic context, lineage, access controls, and capability declarations before model reasoning begins.
- Retrieved text informs agent decisions but should not supersede governed capability preconditions, permissions, reversibility, and owner-defined constraints.
- Specification quality can become the bottleneck when agentic implementation capacity increases.

### HoneyDrunk implications
- Treat Lore's citations/confidence notes as a lightweight version of the governed context layer Fowler describes; agent access to business data should require owners, contracts, freshness, lineage, and regression questions.
- For enterprise-agent prototypes, define what the agent may read, what it may mutate, which data tier is authoritative, and who can approve a capability.

### Quality notes
- Fowler/Thoughtworks practice guidance is high-signal architecture evidence but still needs local data-contract inventory before becoming policy. The platform-generation case is vendor/practitioner evidence and should be validated through local scope and quality review.

## 2026-09-15: Data normalization and governed meaning

### Typed entities

concept: data normalization; concept: sensitivity classification; concept: lineage; concept: semantic business layer.

### Claims and evidence

- Thoughtworks argues that moving data to a cloud platform does not resolve ambiguous meaning, quality, or governance. Its foundations include deterministic normalization, sensitivity classification, least privilege, freshness, lineage, metadata catalogs, and shared business definitions. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-thoughtworks-insights-ai-ready-data-the-anthology-part-1.md)

### Explicit relationships

Reliable retrieval depends-on normalized inputs and governed meaning; ingestion uses metadata and lineage to retain provenance. This extends the existing agent-ready data contract discussion.

### Decision and quality notes

Practitioner architectural guidance, with no controlled AI-quality benchmark. Keep funding and ownership of data maintenance explicit; local inventory remains unresolved. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which Lore or business-data fields need deterministic normalization, sensitivity labels, freshness checks, and an owner-approved definition before retrieval? See [[indexes/gaps]].


## 2026-09-15: Semantic guidance paired with constraint checks

### Typed entities

concept: semantic guide; concept: constraint sensor; concept: provisional relationship; concept: semantic regression.

### Claims and evidence

- Thoughtworks describes valid rules applied in the wrong business context, using a latency target that ignores downstream costs as an example. Its proposed guide stores expert-approved concepts and relationships while keeping suggestions provisional until review. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-thoughtworks-insights-harnessing-the-agent-semantic-reliability-at-sca.md)
- Its sensor checks constraints where the risk originates, classifies failures, and re-evaluates after changes. Feedback updates context and regression checks; traces of accessed material alone do not prove semantic correctness. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-thoughtworks-insights-harnessing-the-agent-semantic-reliability-at-sca.md)

### Explicit relationships

Semantic reliability depends-on approved relationships and constraint checks. Failure feedback uses observed mistakes to update retrieval context and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Proposed practice pattern, not proof that an ontology or model upgrade guarantees correct decisions. Approval of business meaning is distinct from source ingestion. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which cross-domain constraints need approved relationship records and regression cases, and what changes should trigger their re-evaluation? See [[indexes/gaps]].


## 2026-09-15: Consolidation of governed business meaning

The recurring practice claim is that enterprise-agent reliability depends-on governed business definitions and explicit relationships beyond data access alone. confidence: 3 sources, last-confirmed 2026-09-15 (archived captures and existing cited synthesis; no live refresh). Support: [Databricks meaning layer](../raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md), [AI-ready data](../raw/2026-09-14-rss-thoughtworks-insights-ai-ready-data-the-anthology-part-1.md), and [semantic guidance and sensors](../raw/2026-09-14-rss-thoughtworks-insights-harnessing-the-agent-semantic-reliability-at-sca.md).

This strengthens the claim from a one-article suggestion to repeated practitioner guidance, with moderate confidence for architectural consideration. All three are Thoughtworks publications, so supporting count is not independent-publisher corroboration or empirical proof of improved outcomes. Product-specific and sensor-specific claims retain their individual support counts. Existing claims and dates are preserved; no supersession is warranted. Local acceptance still depends-on owner-approved definitions and regression evidence.


## 2026-10-12: Business context needs accountable ownership throughout its lifecycle

### Typed entities

project: Thoughtworks; concept: context lifecycle; concept: semantic layer; concept: definition owner; concept: decision lineage.

### Claims and evidence

- Thoughtworks recommends starting with one decision outcome, identifying its technical, policy and business context, assigning domain owners, and tracing decisions to source definitions. It proposes ongoing curation within daily workflows and reusable semantic interfaces. A semantic layer can distribute definitions consistently but cannot establish which competing definition is correct without accountable human verification. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-why-context-is-the-real-bottleneck-for-ai-agents.md)

### Explicit relationships

Reliable business decisions depend-on verified meaning and ownership; context lifecycle management uses lineage and continuous curation. See [[llm-wiki-and-knowledge-formats]].

### Decision and quality notes

Practitioner strategy guidance. Its secondary incident narrative and executive survey are not independent evidence of a technical mechanism or measured benefit. Capturing context must preserve confidentiality boundaries; source ingestion does not approve a business rule. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk decision has named context owners, approved versioned definitions, confidentiality boundaries, and regression evidence that would reveal semantic drift? See [[indexes/gaps]].


## 2026-10-12: Governed-meaning guidance reinforced across four captures

The recommendation that business agents need verified definitions, relationships, and accountable context ownership beyond data access is reinforced by a fourth Thoughtworks article. confidence: 4 sources, last-confirmed 2026-10-12 (archived sources reviewed, including two attributed-summary captures; no live refresh). [Databricks meaning layer](../raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md); [AI-ready data](../raw/2026-09-14-rss-thoughtworks-insights-ai-ready-data-the-anthology-part-1.md); [semantic guidance and sensors](../raw/2026-09-14-rss-thoughtworks-insights-harnessing-the-agent-semantic-reliability-at-sca.md); [context lifecycle](../raw/2026-10-12-rss-why-context-is-the-real-bottleneck-for-ai-agents.md).

This strengthens repeated practitioner guidance at moderate confidence, while all four documents remain publisher-correlated and do not establish measured HoneyDrunk outcomes. The earlier three-source assessment remains a dated historical record. Specific product features, survey figures, and incident narratives do not inherit this support count. Acceptance depends-on approved definitions and local semantic regression evidence; no contradictory claim is replaced.

## 2026-11-09: Transaction sequences and relationship graphs provide different fraud context

### Typed entities

project: Thoughtworks; concept: transaction foundation model; concept: graph neural network; concept: semantic data layer; concept: decision audit; file: raw/2026-11-08-rss-why-a-language-model-misses-fraud-in-your-transaction-data.md.

### Source-backed claims

- Thoughtworks distinguishes temporal/behavioral transaction models from GNNs connecting customers, cards, devices and merchants. One models an entity's sequence; the other can expose coordinated patterns across entities. The proposed combination depends on shared field definitions and governed access. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-why-a-language-model-misses-fraud-in-your-transaction-data.md)
- A demonstration uses the same Claude model with/without transaction context and reports a more structured risk breakdown after grounding. It supports a context-quality hypothesis, not a proof that LLMs cannot interpret transactions or that specialized training is always necessary. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-why-a-language-model-misses-fraud-in-your-transaction-data.md)
- Recall/recommendation gains and reduced manual-rule counts come from separate external examples. A participant's twenty-five-month history suggestion is a starting heuristic rather than a universal sample-size or retention requirement. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-why-a-language-model-misses-fraud-in-your-transaction-data.md)

### Explicit relationships

Fraud decision quality depends-on temporal/relational context, semantics, labels and auditability; sequence models and GNNs complement each other. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Industry/practitioner commentary with secondary proof points and no controlled fraud benchmark. No causal performance, production readiness or legal-retention claim is promoted. No transactions, customer identifiers or private financial data were copied. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which consented labeled transaction benchmark compares semantic grounding, sequence models and GNNs at fixed false-positive cost, with leakage controls, drift evaluation and reconstructable decisions? See [[indexes/gaps]].


## 2026-11-19: Generated glossaries preserve bounded-context differences

### Typed entities

person: Martin Fowler; concept: generated glossary; concept: bounded context; concept: deprecated term; decision: expert-reviewed vocabulary; file: raw/2026-11-16-rss-generated-glossary.md.

### Claims and evidence

- Fowler proposes extracting unfamiliar terms and familiar terms used unusually, followed by domain-expert correction of concise definitions. Conflicting contextual meanings should remain explicit rather than forcing one enterprise definition. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-generated-glossary.md)
- Versioned refresh, term-to-definition indexes and contextual deprecated-term guidance make glossaries retrievable. Customer vocabulary can differ from internal code/operations names. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-generated-glossary.md)

### Explicit relationships

Domain language depends-on context and expert review; generated terminology uses source evidence. See [[llm-wiki-and-knowledge-formats]] and [[ai-assisted-software-practice]].

### Decision and quality notes

Practitioner technique without measured accuracy/productivity gains. Suggested email/chat inputs are not permission to ingest private material; no internal correspondence copied. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which source-attributed glossary review preserves bounded-context meanings, expert corrections, deprecated periods and appropriate customer-facing vocabulary? See [[indexes/gaps]].


## 2026-11-19: Data ownership requires measurable product responsibilities

### Typed entities

project: Thoughtworks; concept: domain data ownership; concept: data product; concept: federated computational governance; concept: quality SLO; file: raw/2026-11-17-rss-ai-readiness-starts-with-data-ownership.md.

### Claims and evidence

- Thoughtworks proposes domain accountability for quality, context and availability with a central self-service platform supplying reusable infrastructure. Product blueprints include interfaces, metadata, policies and operating responsibilities. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-ai-readiness-starts-with-data-ownership.md)
- Discoverability, quality/SLO attainment, reuse, onboarding time and handoffs are proposed readiness measures. Publishing trusted products in hours is an intended experience, not a measured client result. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-ai-readiness-starts-with-data-ownership.md)

### Explicit relationships

Trustworthy answers depend-on owned semantics and quality; platform policy uses classification and access controls. See [[cloud-data-platforms-and-analytics]] and [[llm-wiki-and-knowledge-formats]].

### Decision and quality notes

Consultancy proposal without reported before/after results. Neither central BI unsuitability nor AI readiness follows universally from this example. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which owner-approved definitions and measured discoverability, freshness, SLOs, reuse and onboarding times establish agent readiness beyond platform migration? See [[indexes/gaps]].


## 2026-11-19: Data contracts describe promises while access agreements grant permission

### Typed entities

person: Simon Harrer; person: Arif Wider; project: ODCS; project: ODPS; concept: data contract; concept: access agreement; concept: semantic definition; file: raw/2026-11-19-rss-data-contracts.md.

### Claims and evidence

- The authors describe versioned machine-readable provider contracts containing schema, semantics, quality rules, ownership, use terms and service levels. ODCS describes interfaces; ODPS links data-product ports to contracts and ontology references connect meanings across datasets. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-data-contracts.md)
- A published contract is distinct from an approved consumer/purpose/time access agreement. Documentation and AI context do not enforce authorization; platform controls grant access, and observed tests establish whether promises hold. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-data-contracts.md)
- The proposed lifecycle keeps contracts beside pipeline code, tests compatibility in CI and data quality over time, and offers breaking major versions in parallel. Start at painful shared boundaries rather than every dataset; generated metadata is only a draft until reviewed. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-data-contracts.md)

### Explicit relationships

Trusted data depends-on owned contracts and runtime quality evidence; access depends-on separately approved agreements. See [[cloud-data-platforms-and-analytics]] and [[llm-wiki-and-knowledge-formats]].

### Decision and quality notes

Practitioner/standard-participant article, not an adopted HoneyDrunk standard. Adoption forecasts and broad statements about how all agents behave are not established facts. SQL/YAML examples are not tested recipes; synthetic contacts and infrastructure identifiers omitted. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which owner-reviewed contract and independent runtime tests verify semantics, compatibility, freshness and purpose/time-bound access without treating AI guidance as enforcement? See [[indexes/gaps]].

## Learning from queries that needed a retry

GitHub’s Qubot uses a nightly library of successful human queries. It groups equivalent shapes, caps contributions by user and schema, and caches descriptions by engine, fingerprint, prompt version and model. A weekly review looks for recurring retries, checks the current repository and proposes a focused correction. This exposed a stale table path even though users eventually got answers.

Entities: Qubot (project), query fingerprint (concept), catalog correction (decision).

Treat a popular join as a candidate for review. GitHub reports an accuracy gain of about 20 percentage points on hard questions with the library enabled in its offline comparison. That result does not measure the weekly corrections. Evaluate them separately on held-out questions and first-attempt failures.

confidence: 1 source, last-confirmed 2026-12-23 (GitHub internal experiment). [Source](../raw/2026-12-23-rss-github-qubot-learning-loops.md)

### When a frequent query becomes a reference

Qubot ranks examples by reuse. Thoughtworks separates discovered terms from approved definitions. The [[agent-evaluation-and-benchmarks#Grading an analytics answer that returned rows|incident.io evaluation]] shows why a query can execute successfully and answer a different question. Before promoting a query to a reference example, check its metric definition and compare its results with a reviewed answer.

confidence: 3 sources, last-confirmed 2026-12-23 (practice synthesis). [GitHub](../raw/2026-12-23-rss-github-qubot-learning-loops.md), [Thoughtworks](../raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md) and [incident.io](../raw/2026-12-23-web-incident-io-agent-evaluation-verdicts.md).

## Reconciling deliveries against a pinned snapshot

Google reports that a planning sync omitted direct shipments, leaving delivered units in the available buffer. Its supply chain assistant reconciled receipts and orders for human review. A versioned business concept specifies which tables take precedence, mandatory filters and the snapshot to use. In the delivery example, SQL combines four channels and counts distinct sites.

Entities: Google ADK (library), Remote MCP (concept), semantic contract (concept), snapshot selection (decision).

Relationship: Chat and IDE tools use the same catalog. SQL validation uses the access tier set at sign-in and checks the parsed query before execution.

Give both clients a fixture with one site in two channels and a delivered item still marked available. Compare totals, source rows and snapshot dates under each tier. Treat the prompt’s requested call order as an instruction. Verify enforcement at the tool boundary.

confidence: 1 source, last-confirmed 2026-12-29 (first-party case study, speed claims lack a comparative trial). [Source](../raw/2026-12-29-rss-google-adk-mcp-semantic-routing.md)

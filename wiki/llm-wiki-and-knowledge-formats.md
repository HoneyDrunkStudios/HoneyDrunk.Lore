# LLM Wiki and Knowledge Formats

## Purpose

This page tracks durable patterns for agent-readable, human-readable knowledge stores such as Lore, LLM wikis, and portable markdown knowledge bundles.

## 2026-06-16 compile additions: Open Knowledge Format

### Source-backed claims
- Google Cloud introduced Open Knowledge Format (OKF) v0.1 as an open specification that formalizes the LLM-wiki pattern into a portable directory of markdown files with YAML frontmatter and normal markdown cross-links. Source: `raw/2026-06-16-web-google-introducing-the-open-knowledge-format.md`. confidence: 1 official Google Cloud source, last-confirmed 2026-06-16.
- OKF is designed as a format rather than a platform: bundles are just files, markdown, and small structured frontmatter fields so humans, search tools, git repos, and agents can consume the same artifact without a proprietary SDK. Source: `raw/2026-06-16-web-google-introducing-the-open-knowledge-format.md`. confidence: 1 official Google Cloud source, last-confirmed 2026-06-16.
- OKF v0.1 requires each concept document to include a `type` field and defines optional structured fields such as `title`, `description`, `resource`, `tags`, and `timestamp`; the detailed content model remains producer-defined. Source: `raw/2026-06-16-web-google-introducing-the-open-knowledge-format.md`. confidence: 1 official Google Cloud source, last-confirmed 2026-06-16.
- OKF bundles can include hierarchy `index.md` files and chronological `log.md` files, and relationships are represented through markdown links that turn the bundle into a graph of concepts. Source: `raw/2026-06-16-web-google-introducing-the-open-knowledge-format.md`. confidence: 1 official Google Cloud source, last-confirmed 2026-06-16.

### Typed entities
- specification: Open Knowledge Format / OKF v0.1
- pattern: LLM wiki
- artifact: markdown concept document
- metadata: YAML frontmatter
- field: `type`
- field: `title`
- field: `description`
- field: `resource`
- field: `tags`
- field: `timestamp`
- reserved file: `index.md`
- reserved file: `log.md`
- organization: Google Cloud
- concept: producer/consumer independence
- concept: format-not-platform

### Explicit relationships
- OKF formalizes LLM-wiki conventions for portability across agents, catalogs, repositories, and viewers.
- Markdown bodies complement YAML frontmatter by keeping knowledge readable while preserving queryable metadata.
- Producer/consumer independence depends-on a stable file-format contract rather than a shared runtime service.
- OKF complements HoneyDrunk.Lore because Lore is already a flat-file, markdown-first wiki with indexes, graph-ready links, and agent compile rules.

### HoneyDrunk implications
- Compare Lore's current schema with OKF v0.1 before adding heavier graph/vector infrastructure; frontmatter fields may be a low-cost compatibility step.
- Preserve Lore's source citations and confidence notes even if an OKF export is added, because OKF defines interoperability fields rather than HoneyDrunk's decision-support quality bar.
- If HoneyDrunk exports Lore for external tools, consider an OKF-compatible bundle or adapter rather than making tools parse Lore-specific indexes directly.

### Quality notes
- Official Google Cloud/spec announcement. Use as compatibility scouting evidence until the OKF repository/spec is reviewed directly and stability is proven.

## 2026-06-21 compile additions: agent memory as wiki-adjacent retrieval

### Source-backed claims
- Elastic's agent-memory source describes a persistent memory layer with hybrid retrieval, reranking, supersession, decay, and document-level security. Although it is not a markdown wiki format, it reinforces Lore's need to preserve source provenance, supersession, and access boundaries if retrieval infrastructure is added later. Source: `raw/2026-06-21-web-elastic-agent-memory-on-elasticsearch-hybrid-retrieval-and-dls-elastic.md`. confidence: 1 vendor engineering source, last-confirmed 2026-06-21.
- Thoughtworks' organizational-memory source argues that useful agent memory must encode the organization's implicit patterns, decisions, and context rather than only retrieve documents. Source: `raw/2026-06-21-web-thoughtworks-the-agent-unconscious-embedding-organizational-memory-in-.md`. confidence: 1 practice source, last-confirmed 2026-06-21.

### Typed entities
- product: Elasticsearch
- concept: agent memory
- concept: hybrid retrieval
- concept: document-level security
- concept: supersession
- concept: retention decay
- concept: organizational memory

### Explicit relationships
- Agent memory systems complement LLM wikis when they preserve provenance, security trimming, supersession, and stale-claim decay.
- Organizational memory depends-on explicit capture of decisions and conventions; raw embeddings alone do not make knowledge decision-usable.

### HoneyDrunk implications
- If Lore adds BM25/vector/graph retrieval, keep markdown pages as the semantic source of truth and treat indexes as derived infrastructure.
- Preserve confidence, last-confirmed dates, supersession, and privacy filtering in any future machine-readable export or memory index.

### Quality notes
- Elastic is vendor-authored and Thoughtworks is practice guidance. Use them to shape future Lore retrieval experiments, not as a mandate to adopt Elasticsearch.

## 2026-06-22 compile additions: self-improving agent memory

### Source-backed claims
- Perplexity Brain describes a self-improving memory system for agents that stores work history, corrections, sources, and user feedback, links memories back to sources, builds a context graph, and performs periodic review. Source: `raw/2026-06-22-rss-perplexity-ai-self-improving-memory-for-agents.md`. confidence: 1 vendor product source, last-confirmed 2026-06-22.
- The source says Brain uses a sandboxed LLM wiki-style store and incremental updates from sessions, connectors, source documents, and corrections; this reinforces Lore's crystallization model where episodic outputs can become durable semantic pages when cited and decision-useful. Source: `raw/2026-06-22-rss-perplexity-ai-self-improving-memory-for-agents.md`. confidence: 1 vendor product source, last-confirmed 2026-06-22.
- Perplexity reports improved correctness, recall, and cost on historical-context tasks, but these are vendor preview metrics and should be reproduced on Lore/OpenClaw tasks before architecture changes. Source: `raw/2026-06-22-rss-perplexity-ai-self-improving-memory-for-agents.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 vendor product source, last-confirmed 2026-06-22.

### Typed entities
- product: Perplexity Brain
- concept: self-improving memory
- concept: context graph
- concept: source-linked memory
- pattern: LLM wiki
- concept: correction-derived memory

### Explicit relationships
- Self-improving memory complements LLM wikis when entries retain source links, correction provenance, and review cadence.
- Corrections can strengthen or supersede prior memory only when the supporting source and date are preserved.
- Vendor memory metrics do not supersede local memory evals on Lore/OpenClaw tasks.

### HoneyDrunk implications
- Lore should keep citations, confidence, supersession, and run summaries as first-class memory fields before adding vector/graph retrieval.
- A local memory spike should test whether corrections and previous decisions are retrieved accurately without polluting unrelated tasks.

### Quality notes
- Vendor product source. Useful as a pattern signal, not proof that Perplexity's reported metrics transfer to HoneyDrunk.

## 2026-06-23 compile additions: knowledge-agent structure and codebase graphs

### Source-backed claims
- Wang's "Knowledge Agents" source describes a source -> concept -> thesis -> primer structure where raw markdown, image/chart descriptions, concept pages, thesis files, and `PRIMER.md` help retrieval agents inject specialized knowledge into smaller or cheaper models. Source: `raw/2026-06-23-rss-tldr-ai-knowledge-agents-beat-frontier-models-with-better-structure-18.md`. confidence: 1 practitioner source, last-confirmed 2026-06-23.
- The same source reports a multi-pass retrieval pattern that often uses literal search plus embeddings, with local BGE-M3 or OpenAI `text-embedding-3-small`, and may short-circuit easy questions before spending more retrieval/model effort. Source: `raw/2026-06-23-rss-tldr-ai-knowledge-agents-beat-frontier-models-with-better-structure-18.md`; page: [[ai-agent-harnesses]]. confidence: 1 source, last-confirmed 2026-06-23.
- The codebase-memory-mcp repository turns source code into a persistent local graph of symbols, call chains, routes, services, ADRs, and cross-service relationships exposed through MCP tools. Source: `raw/2026-06-23-rss-tldr-devops-codebase-memory-mcp-github-repo.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 project README source, last-confirmed 2026-06-23.

### Typed entities
- pattern: source extraction
- artifact: concept page
- artifact: thesis file
- file: `PRIMER.md`
- model/tool: BGE-M3
- model/tool: `text-embedding-3-small`
- tool/server: codebase-memory-mcp
- concept: code knowledge graph
- concept: hybrid retrieval
- protocol: MCP

### Explicit relationships
- Knowledge-agent retrieval depends-on curated source extraction and concept/thesis organization, not only embedding search.
- Multi-pass retrieval complements flat indexes when easy questions can be answered cheaply and hard questions need broader context.
- Code graphs complement LLM wiki pages by representing functions, classes, calls, routes, and architectural relationships as traversable structure.

### HoneyDrunk implications
- Lore's flat-file raw/output/wiki/index tiers already map to the source/concept/thesis/primer idea; a future retrieval spike should preserve citations and confidence notes rather than replacing them with opaque embeddings.
- If codebase graphs are adopted, keep generated graph artifacts separate from authoritative source and document freshness, provenance, and tool version.

### Quality notes
- Knowledge Agents is practitioner/self-reported. codebase-memory-mcp is project README evidence. Both are useful design signals but require local evaluation before infrastructure changes.

## 2026-06-28 compile additions: AI knowledge fabric

### Source-backed claims
- Thoughtworks describes an AI knowledge fabric as a curated, dynamically updated, agent-optimized semantic layer that supplies organizational context, engineering standards, domain boundaries, and integration knowledge to AI agents. Source: `raw/2026-06-28-rss-thoughtworks-insights-build-an-ai-knowledge-fabric-for-your-organizati.md`. confidence: 1 practice source, last-confirmed 2026-06-28.
- The source proposes three knowledge-fabric layers: engineering knowledge for stack defaults and technical guardrails, industry knowledge for bounded vertical context, and institutional knowledge for product specs, ownership, APIs, access levels, and internal integration patterns. Source: `raw/2026-06-28-rss-thoughtworks-insights-build-an-ai-knowledge-fabric-for-your-organizati.md`. confidence: 1 source, last-confirmed 2026-06-28.
- Thoughtworks recommends agent-friendly formats such as Markdown, JSON, YAML, schemas, consistent semantic chunks, incremental context unveiling, continuous event-driven updates, ownership/review, and explicit "do not do" guardrails. Source: `raw/2026-06-28-rss-thoughtworks-insights-build-an-ai-knowledge-fabric-for-your-organizati.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The source cites Open Knowledge Format and LLM-wiki-style approaches as compatible patterns for agent-readable organizational knowledge. Source: `raw/2026-06-28-rss-thoughtworks-insights-build-an-ai-knowledge-fabric-for-your-organizati.md`. confidence: 1 source, last-confirmed 2026-06-28.

### Typed entities
- concept: AI knowledge fabric
- layer: engineering knowledge
- layer: industry knowledge
- layer: institutional knowledge
- format: Markdown
- format: JSON
- format: YAML
- specification: Open Knowledge Format / OKF
- pattern: LLM wiki
- control: ownership and review process
- control: explicit anti-pattern guardrails

### Explicit relationships
- Knowledge fabric complements Lore by turning raw documents and tribal knowledge into curated, cited, agent-consumable context.
- Engineering defaults and "don'ts" reduce agent freedom where standards matter more than generic model creativity.
- Event-driven updates complement scheduled compile because stale institutional knowledge can mislead agents faster than public research pages.
- Ownership and review are required because agent knowledge is operational configuration, not passive documentation.

### HoneyDrunk implications
- Lore's raw/output/wiki/index tiers already implement much of the knowledge-fabric shape; the next improvement should be ownership, frontmatter compatibility, and freshness signals before heavier infrastructure.
- Keep HoneyDrunk-specific architecture rules, repo ownership, API contracts, and "do not use legacy path" constraints short, cited, and easy for agents to retrieve.
- Use the knowledge-fabric framing to distinguish public research pages from institutional operating rules; they should have different confidence and access controls.

### Quality notes
- Thoughtworks is practice guidance, not a measured HoneyDrunk implementation. Use it to refine Lore schema and update cadence, not as proof that a specific platform is required.

## 2026-07-07 compile additions: graph-shaped shared agent memory

### Source-backed claims
- System Design Newsletter's Omnigraph article argues that shared folders store text without typed relationships, while vector databases retrieve similar chunks without durable relationships or write coordination. Source: `raw/2026-07-07-web-how-to-use-ai-agents-better-than-99-of-people.md`; page: [[ai-agent-harnesses]]. confidence: 1 sponsored/practitioner newsletter source, last-confirmed 2026-07-07.
- The source frames shared agent memory as needing three functions: read connected context, write persistent knowledge, and coordinate concurrent agent updates without overwriting work or making unreviewed mistakes globally visible. Source: `raw/2026-07-07-web-how-to-use-ai-agents-better-than-99-of-people.md`. confidence: 1 source, last-confirmed 2026-07-07.
- Omnigraph is described as a typed graph memory system with object-storage state, branch/commit/merge semantics, policy checks, actor identity, BM25, vector k-NN, graph traversal, and reciprocal-rank fusion for retrieval. Source: `raw/2026-07-07-web-how-to-use-ai-agents-better-than-99-of-people.md`. confidence: 1 source, last-confirmed 2026-07-07.

### Typed entities
- product/project: Omnigraph
- concept: shared agent memory
- concept: typed graph
- concept: branch/commit/merge memory workflow
- search method: BM25
- search method: vector k-NN
- search method: graph traversal
- rank fusion: reciprocal rank fusion / RRF
- storage: Amazon S3 / object storage

### Explicit relationships
- Typed graph memory complements flat-file LLM wikis when agents need relationship traversal and write coordination.
- Branch/commit/merge workflows prevent one agent's proposed memory from immediately becoming shared truth.
- Hybrid retrieval depends-on keyword, semantic, and graph results being fused with provenance and policy checks.
- Lore's raw/output/wiki/index tiers can supply semantic pages that a future graph layer indexes rather than replacing markdown authority.

### HoneyDrunk implications
- Keep Lore pages typed and relationship-rich so they can be migrated to BM25/vector/graph retrieval without rewriting content.
- Before adding shared-write memory infrastructure, define the merge policy: who can promote proposed facts, how conflicts are resolved, and how sources remain attached.
- Treat graph memory systems as operational databases when agents can write to them; they need auth, policy, rollback, review, and stale-claim handling.

### Quality notes
- The article is a sponsored/practitioner newsletter and should be validated against the Omnigraph repository and docs. Its architecture framing is useful because it matches Lore's existing graph-ready direction.

## 2026-07-08 compile additions: verification reports as crystallizable evidence

### Source-backed claims
- The Thinkroom verification-loop source says a dogfood matrix/report should be written to disk as soon as scenarios are generated and updated after every scenario and fix, making the report a checkpoint for later agents or teammates. Source: `raw/2026-07-08-rss-tldr-ai-closing-the-verification-loop-14-minute-read.md`; capture caveat: source is clipped after the fix-loop section. confidence: 1 partially captured practitioner source, last-confirmed 2026-07-08.
- The same source treats scenario reports as more than QA notes: they preserve the changed ref, scoped flows, persona assumptions, browser evidence, failures, fixes, and re-verification state. Source: `raw/2026-07-08-rss-tldr-ai-closing-the-verification-loop-14-minute-read.md`. confidence: 1 partially captured practitioner source, last-confirmed 2026-07-08.

### Typed entities
- artifact: dogfood report
- artifact: scenario matrix
- artifact: browser evidence
- concept: crystallizable verification evidence
- workflow: `ce-dogfood`

### Explicit relationships
- Dogfood reports complement LLM wiki outputs by turning episodic branch verification into durable, resumable evidence.
- Crystallization should only promote verification findings when the report is cited, scoped, and decision-useful rather than a transient checklist.
- Persona assumptions depend-on source docs such as `STRATEGY.md`, `VISION.md`, or explicitly labeled inference.

### HoneyDrunk implications
- Lore can ingest durable verification reports when they reveal reusable workflow facts, recurring product risks, or long-lived decision evidence.
- Keep run reports structured enough to support future retrieval: ref, base, flows, scenarios, persona assumptions, evidence links, fixes, unresolved gaps, and final readiness.

### Quality notes
- Source is incomplete but the captured report/checkpoint pattern is consistent with Lore's output-to-wiki crystallization contract.

## 2026-08-20 compile additions: ai-memory as hook-driven LLM wiki

### Source-backed claims
- The `ai-memory` README describes a shared persistent wiki for coding agents compiled from sanitized lifecycle observations, with session-end summaries, handoffs, supersession chains, git-versioned markdown, source-linked pages, and no mandatory vector database. Source: `raw/2026-08-20-rss-tldr-devops-ai-memory-github-repo.md`; page: [[ai-agent-harnesses]]. confidence: 1 project README source, last-confirmed 2026-08-20.
- The project supports per-project isolation, optional per-operator memory slots, entity-assisted recall, authority-aware retrieval, and a read-only web/API surface for browsing project memory. Source: `raw/2026-08-20-rss-tldr-devops-ai-memory-github-repo.md`. confidence: 1 README source, last-confirmed 2026-08-20.
- The README distinguishes historical memory from live code intelligence: memory should preserve prior decisions, rationale, procedures, failures, and handoffs, while current checkout/build/tests/runtime behavior remain operational truth. Source: `raw/2026-08-20-rss-tldr-devops-ai-memory-github-repo.md`; page: [[ai-assisted-software-practice]]. confidence: 1 README source, last-confirmed 2026-08-20.

### Typed entities
- project/tool: `ai-memory`
- pattern: hook-driven LLM wiki
- artifact: session handoff
- feature: supersession chain
- feature: entity-assisted recall
- feature: authority-aware retrieval
- feature: per-project isolation
- client/runtime: Codex
- client/runtime: Claude Code
- client/runtime: OpenClaw

### Explicit relationships
- Hook-driven memory complements Lore-style wiki compilation by turning runtime observations into sanitized, cited, resumable context.
- Entity and authority signals complement keyword retrieval but do not turn historical evidence into current source truth.
- Memory systems depend-on capture exclusions, privacy controls, auth, and explicit scope boundaries when multiple projects or users share a server.

### HoneyDrunk implications
- Lore already uses raw/output/wiki/index tiers; `ai-memory` is useful as a comparison point for session capture, handoff acceptance, entity indexing, and authority ranking.
- If trialed, keep `ai-memory` separate from Lore authority until contamination, privacy, retention, and project-scope behavior are verified.

### Quality notes
- README evidence. No captured prompts, bearer tokens, project memories, or install secrets were promoted.

## 2026-08-22 compile additions: OpenViking context database

### Source-backed claims
- OpenViking represents agent context as a `viking://` virtual filesystem containing resources, memories, skills, and peers so agents can browse context with file-like commands instead of relying only on opaque vector search. Source: `raw/2026-08-22-rss-tldr-devops-openviking-github-repo.md`; page: [[ai-agent-harnesses]]. confidence: 1 project README source, last-confirmed 2026-08-22.
- The project writes L0 abstracts, L1 overviews, and L2 details for entries and directories, allowing agents to load summaries first and full detail only when needed. Source: `raw/2026-08-22-rss-tldr-devops-openviking-github-repo.md`. confidence: 1 README source, last-confirmed 2026-08-22.
- OpenViking preserves retrieval trajectories and can commit session-derived preferences or agent experience into long-term memory after a session, making recall behavior inspectable rather than a black-box search result. Source: `raw/2026-08-22-rss-tldr-devops-openviking-github-repo.md`. confidence: 1 README source, last-confirmed 2026-08-22.
- The README reports benchmark improvements on LoCoMo and tau2-bench with reduced tokens/latency, but those are project-reported results tied to its integrations, models, and benchmark setup. Source: `raw/2026-08-22-rss-tldr-devops-openviking-github-repo.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 README source, last-confirmed 2026-08-22.

### Typed entities
- project/tool: OpenViking
- protocol: `viking://`
- artifact: L0 abstract
- artifact: L1 overview
- artifact: L2 details
- feature: observable retrieval trajectory
- feature: session memory commit
- integration: Codex
- integration: Claude Code
- integration: OpenClaw
- benchmark: LoCoMo
- benchmark: tau2-bench

### Explicit relationships
- OpenViking complements flat-file LLM wikis by adding a service/API layer, deterministic URI structure, tiered context loading, and retrieval trace inspection.
- Tiered context loading depends-on write-time summarization quality; weak abstracts or overviews can hide relevant detail from agents.
- Session-derived memory depends-on privacy filters, scope boundaries, source links, and review/merge policy before it becomes shared truth.

### HoneyDrunk implications
- Lore should preserve its markdown authority and citations even if OpenViking or a similar context database is trialed as an index/service layer.
- If OpenViking is evaluated, test Windows setup, AGPL/commercial licensing fit, server authentication, provider keys, memory contamination, OpenClaw/Codex integration behavior, and whether retrieval trajectories improve auditability.

### Quality notes
- README evidence only. No configuration secrets, API keys, or memory contents were promoted.

## 2026-08-23 compile additions: navigable retrieval for cited knowledge work

### Source-backed claims
- Mistral Agentic Search reinforces that knowledge systems need source-location-aware retrieval when facts live inside long documents, tables, footnotes, clauses, or multiple related files; search/open/navigate/read/grep loops can produce more inspectable evidence than a fixed top-k chunk set. Source: `raw/2026-08-23-rss-tldr-ai-mistral-replaces-one-shot-document-retrieval-with-a-navigable-.md`; page: [[agentic-retrieval-and-search]]. confidence: 1 vendor/product source, last-confirmed 2026-08-23.

### Typed entities
- concept: navigable retrieval
- concept: source-location-aware retrieval
- product/tooling: Mistral Agentic Search
- tool: grep
- artifact type: long document
- artifact type: table-heavy PDF

### Explicit relationships
- Navigable retrieval complements LLM wiki pages because raw sources remain the authority when a claim needs page, table, clause, or cross-document verification.
- One-shot chunk retrieval can contradict decision-useful citation when the system cannot reopen and inspect the source location.

### HoneyDrunk implications
- Keep Lore raw paths and page-level citations stable so future search/read/grep tooling can verify claims against source files instead of trusting wiki prose alone.
- If Lore adds a retrieval layer, require it to expose retrieval trajectories and source locations for hard questions, not only ranked snippets.

### Quality notes
- Mistral is vendor evidence for the retrieval product and benchmark deltas. The durable Lore lesson is the evidence-trail requirement, which should be validated on HoneyDrunk corpora.
## 2026-09-08 compile additions: decision history over output galleries

### Source-backed claims
- Fowler's September 8 fragments quote and endorse the idea to build a history of decisions rather than a gallery of outputs, arguing that AI-made artifacts are less valuable than the judgment and reasoning trail behind them. Source: `raw/2026-09-08-rss-martin-fowler-fragments-september-8.md`; page: [[ai-assisted-software-practice]]. confidence: 1 commentary source, last-confirmed 2026-09-08.
- Diagram Design's README describes a diagram skill that separates semantic system patterns from visual layout, emits fidelity ledgers for draw.io/Mermaid imports, and uses self-contained HTML/SVG outputs with accessibility and static-first constraints. Source: `raw/2026-09-08-rss-tldr-devops-diagram-design-github-repo.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 project README source, last-confirmed 2026-09-08.

### Typed entities
- concept: decision history
- concept: output gallery
- project/skill: Diagram Design
- artifact: fidelity ledger
- format: self-contained HTML/SVG
- concept: semantic system pattern

### Explicit relationships
- Decision histories complement wiki pages by preserving why a claim or architecture choice exists, not only the final artifact.
- Semantic diagram patterns complement graph-ready wiki content by separating behavior/relationships from rendering.
- Fidelity ledgers complement source crystallization by recording what was collapsed, dropped, or preserved during transformation.

### HoneyDrunk implications
- Continue treating Lore as decision-support evidence, including reasoning, source quality, gaps, and supersession, not just polished summaries.
- If HoneyDrunk adopts diagram tooling, prefer tools that retain source/transform receipts and accessibility checks.

### Quality notes
- Fowler is commentary; Diagram Design is README evidence. Both are useful for process design but require local workflow validation.

## 2026-09-11 context storage and retrieval discipline

### Source-backed claims
- Context Mode's README records a context-management pattern where raw tool output is kept out of the model window, indexed into a local knowledge base, and retrieved with BM25/reciprocal-rank-fusion search when needed. confidence: 1 README source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md]
- The same source says compaction/resume recovery should preserve session facts such as touched files, git operations, tasks, errors, and user decisions rather than relying on the remaining chat transcript. confidence: 1 README source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md]

### Typed entities
- `project`: Context Mode
- `database`: SQLite
- `index`: FTS5
- `ranking`: BM25
- `ranking`: reciprocal rank fusion
- `artifact`: session resume snapshot

### Explicit relationships
- LLM wiki retrieval complements session continuity when durable facts and in-flight task state are stored separately but remain searchable.
- Raw output indexing depends-on privacy, TTL, and purge controls before it can be shared across sessions or teams.

### HoneyDrunk implications
- Lore should keep raw source paths and wiki citations stable even if future context tooling adds indexed retrieval or compaction-aware session state.

### Quality notes
- README evidence only; use as a design scout for context tooling rather than a confirmed HoneyDrunk standard.


## 2026-10-04: Repo-owned docs can publish through conventions

### Typed entities

person: Jag Reehal; project: Astro Starlight; project: GitHub; concept: documentation ownership.

### Claims and evidence

Reehal describes a fixed Markdown path and GitHub topic as a cross-repo discovery contract. A central build compares docs tree hashes, copies content, validates front matter, and publishes a shared site while ownership stays with source repos. The account lacks onboarding/search outcome measurements and identifies delayed build failures, cross-repo backlinks, and limited agent visibility as gaps. Markdown twins, llms.txt, and MCP search provide incremental discovery options. confidence: 1 source, last-confirmed 2026-10-04 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-04-rss-one-folder-one-topic-convention-based-design-for-docs.md)

### Explicit relationships

Central discovery uses repository topics and paths; trustworthy publication depends-on source ownership and schema/backlink checks.

### Decision and quality notes

Single authored source; source-specific claims remain provisional. Related reports and derived queries add no independent confirmation. No HoneyDrunk integration or independently reproduced outcome is established. Open question: Which repo-owned conventions and per-repo link checks improve HoneyDrunk discovery while keeping code docs beside code? See [[indexes/gaps]].


## 2026-11-19: LLMON instruction and data bindings remain learned behavior

### Typed entities

project: IBM Granite 4.1 LLMON preview; project: Mellea; library: LLMON converters; concept: reserved delimiter; concept: instruction/data separation; file: raw/2026-11-16-rss-llmon-an-llm-native-markup-language-now-in-granite-4-1-3b-and-8b.md.

### Claims and evidence

- IBM presents experimental 3B/8B previews trained from Granite base checkpoints with reserved structural tokens, addressable components and execution blocks binding instructions, inputs and requirements. LLMON enriches chat templates; converters can preserve structured JSON. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-llmon-an-llm-native-markup-language-now-in-granite-4-1-3b-and-8b.md)
- Reported injection results cover static indirect attacks on selected benchmarks. IBM calls instruction/data privilege a learned behavior rather than an enforced guarantee and marks the previews unsuitable for production; general-capability parity is vendor evaluation. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-llmon-an-llm-native-markup-language-now-in-granite-4-1-3b-and-8b.md)

### Explicit relationships

Structured bindings use model training; authorization depends-on external execution controls. See [[ai-coding-agent-security]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Primary research-team blog without independent replication. Adaptive multi-turn attacks remain open. No model downloaded or format adopted; benchmark improvements do not prove security. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which pinned tokenizer/converter/model evaluation tests JSON round trips, unbound decoys, adaptive multi-turn injection and external authorization? See [[indexes/gaps]].

## When a compiled wiki helps source search

On 25 Stainless questions, Anthropic reports 53% of graded criteria met with search alone, 48% at best with the wiki alone and 61% with both after 128 build sessions. A separate legal task dominated by single-document lookups showed no clear gain. Each answer can meet some of the grading criteria and miss others.

Entities: Claude Managed Agents (project), Stainless (project), retrieval evaluation (concept).

Relationship: Concurrent editing caused lost contract facts.

In a contract exercise, concurrent edits to a shared table lost facts. Assigning one writer per contract and preserving exact terms together raised coverage from 41/57 to 57/57. The experiment changed both variables. Compare single-document lookups with questions that span sources and include the cost of maintaining the wiki. See [[agent-context-management-and-session-continuity#Checking a remembered rule before reuse]].

confidence: 1 source, last-confirmed 2026-12-24 (vendor experiments on selected corpora, no local replication). [Source](../raw/2026-12-24-web-anthropic-components-agent-memory.md)

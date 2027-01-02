# Multi-Agent Architectures

## Decision-useful summary
Multi-agent systems are warranted only when a single agent hits hard limits: context overflow, slow serial work, or incompatible tool/model/permission needs. The System Design Newsletter source frames six architecture families (orchestrator-worker, pipeline, hierarchical, swarm, mesh, handoffs) and emphasizes that extra agents add token cost, latency, coordination overhead, verification burden, and security risk. For HoneyDrunk, default to one well-instrumented agent unless the task needs parallelism, isolation, specialization, or a regulated/auditable workflow shape. [source: raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md]

## Claims
- A single agent should remain the default when one context window, one tool/permission set, and one loop can handle the task; unnecessary splitting is a common failure mode. confidence: 1 source, last-confirmed 2026-05-12. [source: raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md]
- Multi-agent systems become justified when a task hits context overflow, benefits from parallel independent work, or requires role-specific tools/models/permissions that should not live in one agent. confidence: 1 source, last-confirmed 2026-05-12. [source: raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md]
- Orchestrator-worker architecture uses a central agent to decompose, assign, and synthesize worker outputs; it improves parallel research-style tasks but can bottleneck on the orchestrator and waste tokens if worker instructions overlap. confidence: 1 source, last-confirmed 2026-05-12. [source: raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md]
- Pipeline architecture uses fixed ordered agent stages and explicit output contracts; it trades latency for predictability, auditability, and easier failure localization. confidence: 1 source, last-confirmed 2026-05-12. [source: raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md]
- Hierarchical architecture uses manager/worker layers to limit per-agent context scope; it scales coverage but can lose important details through summarization at each level. confidence: 1 source, last-confirmed 2026-05-12. [source: raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md]
- Multi-agent coordination increases risk: bad instructions, misalignment, weak verification, prompt injection, context contamination, privilege creep, higher tokens, and higher latency. confidence: 1 source, last-confirmed 2026-05-12. [source: raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md]

## Typed entities
- concept: multi-agent system
- architecture pattern: orchestrator-worker
- architecture pattern: pipeline
- architecture pattern: hierarchical agents
- architecture pattern: swarm
- architecture pattern: mesh
- architecture pattern: handoffs
- protocol/concept: Model Context Protocol (MCP)
- protocol/concept: Agent-to-Agent (A2A)
- concept: shared state
- concept: isolated state
- concept: stopping conditions
- organization/product example: Anthropic Claude Research
- organization/product example: Stripe agent review workflow
- organization/product example: IBM watsonx Orchestrate
- company example: Spotify

## Explicit relationships
- Multi-agent architectures depend-on task decomposition, coordination contracts, verification gates, and scoped permissions.
- Orchestrator-worker uses a central coordinator and worker agents; vague task splitting causes duplicated work.
- Pipeline uses fixed stage contracts and supersedes ad-hoc agent loops where auditability matters.
- Hierarchical agents depend-on summarization and can lose detail as reports move upward.
- Multi-agent systems contradict “more agents is always better” because coordination overhead can exceed benefits.
- [[AI Agent Harnesses]] depends-on these architecture choices when background delegation or specialized agents are introduced.

## HoneyDrunk implications
- Start with one agent plus better harness/context; split only for parallelism, isolation, specialization, or auditability.
- Use orchestrator-worker for research/source ingestion only when workers have non-overlapping scopes and synthesis criteria.
- Use pipelines for regulated or repeatable workflows where traceable stage contracts matter more than latency.
- Treat every added agent as a new security and verification surface: give it narrower context, narrower tools, and a clear stop condition.

## Confidence and quality notes
- Quality posture: decision-usable as architecture framing, but source is a newsletter preview/paywalled excerpt; validate against implementation experience before standardizing.
- Weak claims: named case-study metrics were source-reported and not independently verified here.
- Privacy filter: sponsor material and subscription copy omitted; no secrets or unsafe PII copied.

## 2026-05-30 compile additions

### Claims
- Microsoft Learn's AI agent orchestration guide explicitly recommends using the lowest reliable complexity level: direct model call, single agent with tools, then multiagent orchestration only when cross-domain work, parallel specialization, context/tool overload, or security boundaries justify it. confidence: 1 Microsoft architecture source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-ai-agent-orchestration-patterns.md]
- The guide names five multiagent orchestration patterns: sequential, concurrent, group chat, handoff, and magentic manager-led task-ledger orchestration. confidence: 1 Microsoft architecture source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-ai-agent-orchestration-patterns.md]
- Sequential orchestration suits known ordered transformations and auditability, but should be avoided when stages can run independently, need backtracking, or require dynamic routing. confidence: 1 Microsoft architecture source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-ai-agent-orchestration-patterns.md]
- Concurrent orchestration suits independent perspectives and latency-sensitive fan-out/fan-in work, but requires conflict-resolution and resource controls. confidence: 1 Microsoft architecture source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-ai-agent-orchestration-patterns.md]
- Magentic orchestration uses a manager agent and task/progress ledger for open-ended plans that adapt as new information arrives; the source warns about slow convergence, stalls on ambiguous goals, and the need for audit trails and loop controls. confidence: 1 Microsoft architecture source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-ai-agent-orchestration-patterns.md]
- Claude Code dynamic workflows are a concrete vendor product signal for large-scale concurrent/magentic-style work: tasks fan out to tens or hundreds of subagents, are verified before synthesis, and can run for hours or days. confidence: 1 official vendor source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-anthropic-introducing-dynamic-workflows-in-claude-code.md; page: [[claude-platform-2026]]]

### Typed entities
- pattern: sequential orchestration
- pattern: concurrent orchestration
- pattern: group chat orchestration
- pattern: handoff orchestration
- pattern: magentic orchestration
- concept: task ledger
- concept: progress ledger
- framework: Microsoft Agent Framework
- product: Foundry Agent Service
- framework: Semantic Kernel
- product: Claude Code dynamic workflows

### Explicit relationships
- Multiagent orchestration depends-on explicit routing, context/state management, reliability controls, security trimming, observability, and cost measurement.
- Sequential orchestration supersedes ad hoc agent loops when process order is known and auditability matters.
- Concurrent orchestration uses fan-out/fan-in but depends-on aggregation and contradiction handling.
- Magentic orchestration depends-on a manager-maintained task ledger and loop/stall controls.
- Dynamic workflows are product evidence that parallel subagents are entering mainstream coding tools, but they do not supersede the need for scoped tasks and verification gates.

### HoneyDrunk implications
- Reuse the five-pattern vocabulary when designing OpenClaw/Grid flows so the team can distinguish pipelines, fan-out review, handoffs, and adaptive task-ledger work.
- Default to single-agent-with-tools until there is a hard reason to split agents.
- If using dynamic workflows or magentic-style managers, persist task state and define stop/approval conditions before long runs begin.

## 2026-06-01 compile additions

### Claims
- NVIDIA's Gamma-World research project frames multi-agent world modeling as an interactive-video-generation problem where multiple independently controllable agents act in one evolving environment while preserving temporal and cross-perspective consistency. confidence: 1 research project page, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-gamma-world-generative-multi-agent-world-modeling-beyond-two-players.md]
- Gamma-World introduces Simplex Rotary Agent Encoding to make agents distinct while permutation-equivalent, Sparse Hub Attention to reduce cross-agent attention cost from quadratic to linear in agent count, and teacher-student distillation so a causal model can stream rollouts with KV caching. confidence: 1 research project page, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-gamma-world-generative-multi-agent-world-modeling-beyond-two-players.md]
- Judgment Labs' Agent Judge uses a multi-agent evaluator structure where reader/worker/forked agents inspect targeted trajectory evidence and source-of-truth state rather than pushing the whole trace through one judge prompt. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-agent-judge-solving-long-context-evals-for-production-agents.md; page: [[agent-evaluation-and-benchmarks]]]

### Typed entities
- research project: Gamma-World / gamma-World
- organization: NVIDIA Spatial Intelligence Lab
- concept: generative multi-agent world model
- method: Simplex Rotary Agent Encoding
- method: Sparse Hub Attention
- method: teacher-student distillation
- concept: block-causal student
- concept: KV caching
- pattern: multi-agent evaluator

### Explicit relationships
- Multi-agent world models depend-on independent controllability and shared-environment consistency.
- Sparse Hub Attention reduces cross-agent communication cost compared with full pairwise attention.
- Multi-agent evaluation uses worker specialization to inspect long traces without one oversized judge context.

### HoneyDrunk implications
- For future game/agent simulations, track multi-agent world models as research, not production tooling; validate controllability, runtime cost, and asset/control integration before adoption.
- Use multi-agent evaluators only when evidence search can be partitioned cleanly and synthesis criteria are explicit.

## 2026-06-07 compile additions

### Claims
- Microsoft Learn distinguishes workflow-oriented multi-agent systems from hierarchical/open-ended systems: workflow-oriented systems chain agent calls through deterministic process control, explicit sequencing, preconditions, postconditions, thresholds, retries, dead-letter handling, and approval gates. confidence: 1 Microsoft architecture source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-workflow-oriented-multi-agent-patterns.md]
- Workflow-oriented multi-agent systems are recommended for strict ordering, auditability, compliance/evidence collection, approvals, incident triage/remediation, and data-centric ETL; they should be avoided when dynamic routing, iteration, or simple single-agent handling is the real fit. confidence: 1 Microsoft architecture source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-workflow-oriented-multi-agent-patterns.md]
- Microsoft Learn's orchestrator/subagent pattern uses one primary orchestrator to delegate to specialist child or connected agents, improving modular ownership and reuse but creating risk for low-consistency, time-sensitive, compliance, or large-context workflows. confidence: 1 Microsoft architecture source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-orchestrator-and-subagent-multi-agent-patterns.md]

### Typed entities
- pattern: workflow-oriented multi-agent system
- pattern: orchestrator and subagent
- pattern: connected agents
- control: preconditions
- control: postconditions
- control: approval gate
- control: dead-letter handling
- platform examples: Power Automate, Logic Apps, Copilot Studio topics, Microsoft Foundry workflows

### Explicit relationships
- Workflow-oriented multi-agent systems use deterministic workflow engines to supersede open-ended orchestration where auditability and strict business rules matter.
- Orchestrator/subagent systems depend-on a primary agent for user experience and routing while specialist agents handle narrower execution domains.
- Orchestrator/subagent patterns contradict compliance/Q&A use cases when consistent success rate and bounded execution are more important than exploratory attempts.

### HoneyDrunk implications
- For HoneyHub/OpenClaw dispatch, choose workflow-oriented orchestration for known approval or compliance flows, and orchestrator/subagent only where modular specialist ownership or exploratory parallel attempts are justified.
- Record preconditions, postconditions, retry/dead-letter policy, and human approval channels before calling a workflow "agentic."

### Quality notes
- Microsoft Learn sources are architecture guidance, not local performance evidence. Use them as vocabulary and gating criteria, then validate on HoneyDrunk workflows.

## 2026-06-20 compile additions: cloud-native multi-agent operations

### Source-backed claims
- CNCF/Orange Innovation describes an internal security-operations multi-agent platform where each agent is deployed as its own Kubernetes workload with resource limits, identity, restart policy, rollout controls, and namespace isolation instead of being one in-process module. Source: `raw/2026-06-20-web-cncf-why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-.md`. confidence: 1 CNCF community source, last-confirmed 2026-06-20.
- The same source recommends direct per-agent mTLS with cert-manager and CiliumNetworkPolicy for A2A/MCP traffic, deterministic policy-as-code through OPA/Kyverno instead of prompt-based safety reasoning, A2A `trace_id` propagation for observability, GitOps-managed agent CRDs/configuration, and a classical Isolation Forest prefilter to keep LLM fan-out bounded. Source: `raw/2026-06-20-web-cncf-why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-.md`. confidence: 1 source, last-confirmed 2026-06-20.

### Typed entities
- platform: Kubernetes
- protocol: A2A
- protocol: MCP
- framework: LangGraph
- tool: Falco
- technology: eBPF
- broker: Kafka
- model: Isolation Forest
- tool: cert-manager
- CNI/tool: Cilium
- tool: Cilium Hubble
- policy engine: OPA
- policy engine: Kyverno
- GitOps tool: Argo CD
- chatops tool: Mattermost

### Explicit relationships
- Multi-agent production systems can use Kubernetes deployment primitives for isolation, rollout, scaling, and recovery.
- A2A trace IDs connect agent reasoning, MCP/tool calls, logs, token usage, metrics, and network flow evidence.
- Policy-as-code supersedes prompt-only reviewer instructions when a proposed action needs a deterministic safety verdict.
- Classical anomaly prefilters complement LLM agents by reducing event volume and controlling cost/latency.

### HoneyDrunk implications
- If OpenClaw/Honeyclaw moves toward hosted multi-agent operations, model each agent as a separately permissioned workload with explicit network paths, identity, traces, and Git-reviewed configuration.
- Human-in-the-loop should be a protocol terminal state with escalation criteria, not a cultural promise that someone can intervene.

### Quality notes
- CNCF source is a practitioner/community writeup about an active rollout, not a neutral benchmark. Use it as architecture guidance requiring local Kubernetes and security validation.

## 2026-06-28 compile additions: Agent2Agent protocol

### Source-backed claims
- System Design Newsletter describes Agent2Agent / A2A as an open coordination standard for agents to advertise capabilities, accept delegated tasks, exchange messages, report progress, stream updates, and return artifacts across vendors and frameworks. Source: `raw/2026-06-28-rss-system-design-newsletter-a2a-protocol.md`. confidence: 1 explanatory newsletter source, last-confirmed 2026-06-28.
- The source says A2A uses Agent Cards for discovery, commonly at `/.well-known/agent-card.json`, describing identity, endpoints, skills, modalities, authentication requirements, and supported features. Source: `raw/2026-06-28-rss-system-design-newsletter-a2a-protocol.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The source frames A2A tasks as stateful lifecycle objects with states such as submitted, working, input-required, auth-required, completed, failed, canceled, rejected, and unknown, unlike simple function calls. Source: `raw/2026-06-28-rss-system-design-newsletter-a2a-protocol.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The same source says A2A v1.0 supports JSON-RPC, gRPC, and HTTP REST bindings over one semantic model, and supports synchronous request-response, Server-Sent Events streaming, and push notifications. Source: `raw/2026-06-28-rss-system-design-newsletter-a2a-protocol.md`. confidence: 1 source, last-confirmed 2026-06-28.

### Typed entities
- protocol: Agent2Agent / A2A
- artifact: Agent Card
- URI: `/.well-known/agent-card.json`
- concept: task lifecycle
- protocol binding: JSON-RPC 2.0
- protocol binding: gRPC
- protocol binding: HTTP REST
- transport pattern: Server-Sent Events / SSE
- pattern: centralized orchestrator
- pattern: decentralized swarm

### Explicit relationships
- A2A complements MCP by standardizing agent-to-agent task delegation while MCP standardizes agent-to-tool access.
- Agent Cards depend-on accurate capability, authentication, modality, and endpoint metadata; stale cards can misroute or overexpose work.
- Stateful tasks complement long-running or human-in-the-loop delegation because progress, auth, artifacts, and cancellation need durable state.
- Centralized orchestration is easier to debug than decentralized swarms and should be the default until trust, observability, and authorization are mature.

### HoneyDrunk implications
- Do not add A2A because it is fashionable; use it only where HoneyDrunk has separately owned agents that need black-box delegation and receipts.
- If A2A is piloted, require Agent Card review, auth model, trace IDs, task-state persistence, artifact retention, and cancellation semantics before production use.
- Keep A2A and MCP governance separate in diagrams: an agent endpoint can be trusted to receive tasks while still having restricted tool access.

### Quality notes
- Newsletter source is explanatory and partly subscriber-gated. Use as protocol-scouting vocabulary until primary A2A specs and SDK docs are captured.

## 2026-07-03 compile additions: interaction models beyond handoff agents

### Source-backed claims
- ByteByteGo's Thinking Machines source describes an "interaction model" direction focused on continuous collaboration, where human feedback, interruption, uncertainty, voice, and visual context can shape the model while work is underway rather than after a single turn completes. Source: `raw/2026-07-03-web-bytebytego-inside-thinking-machines-interaction-models.md`. confidence: 1 explanatory secondary source based on public Thinking Machines material, last-confirmed 2026-07-03.
- The source contrasts collaboration-oriented interaction with the dominant autonomous-agent framing, arguing that many real work sessions benefit from human clarification and redirection during execution. Source: `raw/2026-07-03-web-bytebytego-inside-thinking-machines-interaction-models.md`. confidence: 1 source, last-confirmed 2026-07-03.

### Typed entities
- lab: Thinking Machines
- concept: interaction model
- concept: real-time collaboration
- modality: voice
- modality: visual context

### Explicit relationships
- Interaction models complement multi-agent and autonomous-agent designs by improving the human-agent interface, not by adding more delegated agents.
- Continuous collaboration contradicts batch-style task delegation when the task depends-on frequent human judgment, taste, or direction changes.

### HoneyDrunk implications
- For creative, product, and ambiguous design work, prefer interfaces that let the human steer while work is forming instead of only reviewing an agent's final artifact.
- For background automation, keep interaction overhead low and require auditable checkpoints instead of constant interruptions.

### Quality notes
- Secondary explanatory source. Capture primary Thinking Machines research before making architecture commitments.

## 2026-08-24 compile additions: orchestrator context cost and delegation architecture

### Source-backed claims
- Rahul Garg's Fowler-hosted "The Orchestrator's Tax" argues that the most valuable role of subagents in long-running work may be protecting the orchestrator's working memory, not simply adding parallelism; noisy worker transcripts and repeated status polling can pollute the main context and tax every later decision. Source: `raw/2026-08-24-rss-martin-fowler-the-orchestrator-s-tax.md`. confidence: 1 practitioner architecture source, last-confirmed 2026-08-24.
- The same source introduces cognitive locality as a task-splitting heuristic: tasks requiring the same mental model should usually stay together, while disposable exploration should remain in worker contexts and return only decision-relevant summaries. Source: `raw/2026-08-24-rss-martin-fowler-the-orchestrator-s-tax.md`. confidence: 1 source, last-confirmed 2026-08-24.
- The source's concrete standing rules include preferring two to four agents per wave, treating five or more as a consolidation signal, avoiding full-transcript polling for lightweight status, disallowing repository-wide git operations inside concurrent agent prompts, and treating overlapping file ownership as a reason to merge tasks. Source: `raw/2026-08-24-rss-martin-fowler-the-orchestrator-s-tax.md`. confidence: 1 exploratory source, last-confirmed 2026-08-24.
- Thoughtworks' delegation-architecture source argues that agent design is shifting from execution to delegated judgment: permissions, identity, escalation, reversibility, observability, and accountability together define bounded autonomy, and should be designed before deployment rather than treated as after-the-fact guardrails. Source: `raw/2026-08-24-rss-thoughtworks-insights-the-importance-of-agent-delegation-architecture.md`. confidence: 1 Thoughtworks strategy source, last-confirmed 2026-08-24.
- The same Thoughtworks source says capability is the wrong unit of analysis for enterprise agents; bounded autonomy should specify what the system may decide, what it may do, under what conditions, with what observability, and under whose accountability. Source: `raw/2026-08-24-rss-thoughtworks-insights-the-importance-of-agent-delegation-architecture.md`. confidence: 1 source, last-confirmed 2026-08-24.

### Typed entities
- concept: orchestrator working memory
- concept: context pollution
- concept: cognitive locality
- pattern: subagent wave
- practice: delegation architecture
- concept: bounded autonomy
- control: escalation path
- control: reversible action boundary
- control: authority withdrawal

### Explicit relationships
- Subagents complement orchestrators by isolating disposable reasoning and evidence gathering from the persistent decision context.
- Cognitive locality can supersede naive task parallelism when multiple workers would reconstruct the same code or domain model.
- Status polling can contradict context hygiene when it imports full worker transcripts instead of concise progress state.
- Delegation architecture connects technical permissions to organizational decision rights, accountability, and reversibility.
- Guardrails complement delegation design but do not supersede the need to decide which judgments should be delegated at all.

### HoneyDrunk implications
- For OpenClaw/Honeyclaw multi-agent runs, prefer small waves with non-overlapping file/domain ownership; merge tasks when they share mental models or write surfaces.
- Worker prompts should prohibit repo-wide git operations during concurrent work and return concise evidence summaries, not raw transcripts.
- Agent design reviews should record bounded autonomy: authority, reversible/irreversible actions, owner, escalation, telemetry, and withdrawal path.

### Quality notes
- Fowler-hosted source is exploratory and self-critical rather than measured token accounting; use as workflow heuristic. Thoughtworks source is strategic architecture framing and needs local controls before implementation.

## 2026-09-04 compile additions: accidental blackboard in hyper-agentic delivery

### Source-backed claims
- Thoughtworks' Talwrn exercise used a hyper-agentic team to build an airline disruption-management/IROps system in four days; frequent commits, rebases, pushes, and plan updates let agents and humans infer current state through the repository, effectively creating an accidental blackboard. Source: `raw/2026-09-04-rss-martin-fowler-an-accidental-blackboard.md`; page: [[ai-agent-harnesses]]. confidence: 1 practitioner commentary source, last-confirmed 2026-09-04.
- The team found the same mechanism strained the build pipeline, showing that repository-as-blackboard can coordinate work but also couples coordination traffic to CI/source-control infrastructure. Source: `raw/2026-09-04-rss-martin-fowler-an-accidental-blackboard.md`. confidence: 1 source, last-confirmed 2026-09-04.

### Typed entities
- project: Talwrn
- organization: Thoughtworks
- domain: airline IROps
- pattern: blackboard architecture
- artifact: source-control repository
- artifact: plan file
- failure mode: build-pipeline contention

### Explicit relationships
- Repository state can act as a blackboard by exposing artifacts, plans, and progress to many agents.
- Source-control blackboards depend-on commit discipline and CI capacity; excessive coordination commits can degrade feedback loops.
- Intentional blackboard services complement git when coordination state changes more often than source should.

### HoneyDrunk implications
- Use git as durable evidence and merge boundary, not as the only high-frequency coordination mechanism for concurrent agents.
- If HoneyDrunk scales multi-agent delivery, define a lightweight blackboard/run-state artifact with owner, task status, decisions, conflicts, and artifact pointers.

### Quality notes
- Single practitioner exercise; useful pattern evidence, not proof that the approach generalizes to all HoneyDrunk delivery work.


## 2026-10-23: A thin orchestrator separates deterministic gates from specialist reasoning

### Typed entities

project: Meta; concept: thin orchestrator; concept: isolated specialist; concept: workflow template; concept: deterministic gate; concept: domain knowledge.

### Claims and evidence

- Meta describes a fixed routing/reliability protocol around 14 isolated specialists and more than 20 workflows. The orchestrator reads instructions, checks existing targets, gathers/discovers inputs, checks warnings/reviewers, delegates, and reports outcomes; it performs no domain code generation. Workflow templates sequence shared specialists instead of adding an agent per workflow. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-the-thin-orchestrator-how-we-made-our-ai-agents-more-reliable-by-givin.md)
- Domain files load at specialist execution time rather than into the router. The article reports context cross-contamination in the earlier monolithic agent and faster column preparation after the redesign. Its quoted external multi-agent study is distinct evidence that was not independently read in this pass, and its internal percentages are not controlled HoneyDrunk results. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-the-thin-orchestrator-how-we-made-our-ai-agents-more-reliable-by-givin.md)

### Explicit relationships

Thin orchestration uses explicit sequencing and isolated knowledge; specialist execution depends-on required inputs and reliability gates. See [[ai-agent-harnesses]] and [[enterprise-agent-business-semantics]].

### Decision and quality notes

First-party retrospective, not proof that all intent classification is deterministic or that isolated workers cannot hallucinate. The paper explains a concrete multi-domain need and does not supersede the existing single-agent default. Retry/escalation claims need bounded, idempotent recovery checks; runtime knowledge updates also need provenance and version control. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which workflow has measured context interference that warrants specialists, and do deterministic routing, required-field collection, reviewer gates, idempotent retries, and versioned knowledge hold under failures? See [[indexes/gaps]].


## 2026-10-23: BAND rooms connect isolated agents without granting shared workspace authority

### Typed entities

project: BAND; project: Docker Sandboxes; project: Repo Doctor; concept: room mention; concept: outbound connection; concept: credential proxy; concept: mounted workspace.

### Claims and evidence

- Docker's demo connects a local microVM agent to a BAND room through outbound WebSocket and API traffic. BAND supplies persistent participant identities, mention routing, message history, and tool events; each agent retains its own model, tools, infrastructure, and workspace. Mention delivery narrows an agent's conversation context. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-your-agent-runs-in-a-docker-sandbox-now-it-can-join-a-team.md)
- The described sandbox keeps actual credentials on the host and inserts them into scoped outbound requests while exposing placeholders to the worker. The BAND kit pre-allows platform/package traffic and the sample adds its model destination. Only the local repository worker needs the local mounted workspace; hosted collaborators can communicate without receiving that mount. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-your-agent-runs-in-a-docker-sandbox-now-it-can-join-a-team.md)

### Explicit relationships

BAND uses outbound room messaging; repository mutation depends-on the local worker's tools and mounted workspace. Sandbox isolation depends-on effective network and credential policies. See [[ai-coding-agent-security]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Vendor demo, not an authorization or exfiltration assessment. Outbound-only does not prevent data leaving through allowed destinations; room membership and mentions are not task authorization. The article opens with a mutable latest image but demonstrates a numbered image tag, neither of which establishes immutable digest provenance. No room, account, credential, sandbox, or peer communication was created. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which collaboration policy proves sender authorization, prompt-injection boundaries, room/transcript privacy, mounted-workspace limits, credential destination scoping, and pinned kit provenance? See [[indexes/gaps]].


## 2026-11-01: Swarm leadership claims require counterfactual influence and prompt-order controls

### Typed entities

project: Raindrop; library: Jev; concept: agent swarm; concept: counterfactual replay; concept: prompt-order bias; concept: shared channel. file: raw/2026-11-01-rss-the-surprising-leadership-dynamics-in-agent-swarms.md.

### Claims and evidence

- Raindrop reports 2,160 eight-agent simulated outage teams: 86% included a multi-agent plan, but only 105 met its leader criterion based on counterfactual replay, influence weight, and at least two affected teammates. Issuing a plan is different from demonstrating influence. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-the-surprising-leadership-dynamics-in-agent-swarms.md)
- Rotating model/name assignments and reversing the roster linked first-listed names to about three times as much plan issuance. The shared-channel comparison reports fewer duplicate actions; these findings concern this constrained simulation rather than a general production coordination guarantee. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-the-surprising-leadership-dynamics-in-agent-swarms.md)

### Explicit relationships

Measured influence depends-on replay controls and leader thresholds; agent coordination uses shared communication and depends-on prompt construction. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Single vendor experiment with small replay counts per order and a 60-post classifier check. Model rankings and percentages are provisional; explicit private notes in the study are not a requirement to capture private reasoning. No multi-agent runtime or default changed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which representative swarm evaluation randomizes roster/model/order, calibrates the order classifier, measures total cost and task safety, and compares coordination against one capable agent? See [[indexes/gaps]].


## 2026-11-23: Swarm benefits depend on task independence and coordination topology

### Typed entities

project: Replit; project: Optimization-Bench; project: Agent Habitat; concept: swarm board; concept: external verifier; concept: aggregate compute; file: raw/2026-11-22-rss-throwing-headcount-at-the-problem.md.

### Claims and evidence

- Replit compares solo and 8/16/32-agent optimization runs with a two-hour wall-clock window and 8 vCPU/16 GiB per agent. Branches freeze at the deadline; a separate evaluator rebuilds candidates, restricts editable paths, checks public/hidden/generated cases and alternates baseline/candidate timings. Equal wall time is not equal aggregate compute or cost. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-throwing-headcount-at-the-problem.md)
- The author reports model- and repository-dependent scaling: independent NumPy workloads benefited more than Git workloads confined to 15 shared files. Some strongest-solo models degraded with larger teams. Successful runs used durable shared task ownership/results; coordinator-centric inbox traffic correlated with bottlenecks, without isolating topology as a randomized causal intervention. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-throwing-headcount-at-the-problem.md)
- The evaluation footnote identifies the dedicated timing environment as a specified cloud VM with pinned cores and isolation. Its earlier dedicated-machine phrasing does not establish bare-metal measurement. Reported speedups remain specific to workloads, final submissions, verifier limits and resources. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-throwing-headcount-at-the-problem.md)

### Explicit relationships

Swarm efficiency depends-on separable work, shared evidence and merge ownership; verification uses an external process. See [[agent-evaluation-and-benchmarks]] and [[ai-agent-harnesses]].

### Decision and quality notes

Primary prerelease benchmark account; no swarm launched or benchmark reproduced. This does not supersede the existing single-agent default without a concrete decomposition benefit. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which repeated equal-total-budget comparison measures correctness, run variance, merge conflicts, communication topology and aggregate cost for the actual candidate parallel task? See [[indexes/gaps]].


## 2026-11-25: Battery-passport proposal binds authority to the versioned evidence context

### Typed entities

project: digital battery passport prototype; project: Microsoft Foundry; library: Microsoft Agent Framework; project: Azure SQL Database; concept: decision context; concept: transactional outbox. file: raw/2026-11-25-rss-evidence-before-autonomy-designing-multi-agent-battery-passports-on-az.md.

### Claims and evidence

- The author explicitly presents a fictional synthetic-data architecture, not a deployment or official Microsoft product guidance. Five agent roles return typed proposals; deterministic application workflows route them, while SQL owns case/review/passport state. Evidence validity, accountable human disposition and publication eligibility are separate outcomes. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-evidence-before-autonomy-designing-multi-agent-battery-passports-on-az.md)
- A disposition names evidence, genealogy, method and policy versions; changed context invalidates its use for publication without deleting its history. The application rechecks accepted SQL context and commits version/audit/outbox together, but that transaction does not span upstream MES/Fabric/Blob. Registry acceptance, ledger integrity and physical-stock release remain distinct statuses. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-evidence-before-autonomy-designing-multi-agent-battery-passports-on-az.md)

### Explicit relationships

Publication depends-on current evidence-bound decisions; agents use role-scoped tools without direct database writes. Ledger verification supports tamper evidence, not source truth. See [[distributed-systems-patterns]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Proposed architecture with companion prototype, not validated compliance or savings. Regulatory dates/requirements are not promoted to legal guidance; they need current official/legal review. Fabric analytical copies require their own permissions, and stale dashboards cannot authorize release. No schema, infrastructure or agent team created. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which synthetic evidence-change race and recovery suite verifies stale-approval rejection, genealogy currency, hold delivery, outbox duplicates, registry acknowledgement, ledger status and restricted reads? See [[indexes/gaps]].


## 2026-11-27: Shared-policy training demonstrates information aggregation, not general swarm superiority

### Typed entities

project: Hugging Face TRL; project: Qwen3-0.6B; project: vLLM; concept: team reward; concept: private information; concept: matched compute budget; file: raw/2026-11-26-rss-swarms-flocks-gangs-how-to-build-train-and-evaluate-multi-agent-system.md.

### Claims and evidence

- The tutorial gives four separately contextualized agents one private integer each and trains one shared policy to communicate. Success requires at least one complete correctly sorted answer, retaining duplicates; the group reward also penalizes generated tokens. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-swarms-flocks-gangs-how-to-build-train-and-evaluate-multi-agent-system.md)
- The reported original run reaches 26 of 32 held-out successes at update 75; its 37.4 percent token reduction describes training windows, not retained held-out efficiency. The original eight-GPU run differs from the two-GPU, 50-update walkthrough and its smaller reported success result. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-swarms-flocks-gangs-how-to-build-train-and-evaluate-multi-agent-system.md)
- Because a lone agent lacks the other private inputs, this task cannot establish a benefit over a single fully informed agent at matched budget. Best-of-eight training attempts are an approximate training-data comparison; general coordination benefit remains a later experiment. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-swarms-flocks-gangs-how-to-build-train-and-evaluate-multi-agent-system.md)

### Explicit relationships

Information aggregation uses messaging and shared-policy training; a cooperation claim depends-on comparable information and compute budgets. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Educational experiment with small held-out sample and differing training recipes. No paid job launched. Related swarm incidents and mathematical results are secondary framing, not independently verified support for cooperation gains. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which repeated-seed, equal-information task compares communicating teams, independent attempts and one agent at matched total tokens, latency and held-out quality? See [[indexes/gaps]].

## When a handoff earns its cost

The essay proposes starting with one agent and measuring where work loses context or needs independent authority. A separate verifier can use different evidence or permissions. The case for splitting work depends on verified lead time, rework, review effort and cost. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-your-agent-team-is-not-an-org-chart.md)

Entities: agent handoff and authority boundary (concepts), topology selection (decision).

Evidence limit: A design argument. It provides no controlled estimate of the advantage of any topology.

Three independently authored accounts favor testing a single-agent baseline and adding workers when an observable context, permission or parallelism constraint warrants the extra coordination. This strengthens the design heuristic. Relative cost and task accuracy still need measurement. confidence: 3 sources, last-confirmed 2026-12-04. [2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md](../raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md), [2026-05-30-web-microsoft-learn-ai-agent-orchestration-patterns.md](../raw/2026-05-30-web-microsoft-learn-ai-agent-orchestration-patterns.md), [2026-12-03-rss-your-agent-team-is-not-an-org-chart.md](../raw/2026-12-03-rss-your-agent-team-is-not-an-org-chart.md)

## What reading a shared clue adds

Hugging Face compared four agents on 60 held-out questions with a total generation cap of 128 tokens per question. With identical clues, a visible board solved 29, an independent vote 18, a hidden board 17 and a single solver 24. The hidden control uses the same clue choices and charges their tokens. With split clues the board solved 22. Independent solvers also produced at least one correct answer on 22 questions. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-huggingface-agent-swarm-communication.md)

Entities: HiddenBench (project), Qwen3-4B-Instruct-2507 (project), hidden-board control (concept).

The shared case suggests that repeating a clue can help even when it adds no information. Compare against both voting and a single solver. The split case gives the solo solver only one seat’s private clues. Neither comparison establishes a wall-clock speedup.

## Measuring time to the same score

Anthropic compared teams of 10, 30 and 100 agents with equal total agent-hours across 14 internal tests. The target was the 100-agent team’s final score on each task. On average, reaching half that score took 100 agents about a quarter of the time and 2.5 times the output tokens of 10 agents. At 95% of the target, the larger team took about a tenth of the time and 1.14 times the output tokens. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-anthropic-scaling-agent-teams.md)

Entities: Claude Fable 5.2 (project), time to target (concept), team size (decision).

The apparent return depends on where measurement stops. Set an acceptance threshold before comparing teams and include setup time, review and total cost. The internal study uses output tokens as a compute proxy. Its separate estimate of human work hours cannot establish a productivity multiplier. See [[agent-evaluation-and-benchmarks]].

## Comparing trained teammates with independent attempts

Hugging Face trained Qwen3.5-9B on filtered interactions from four-agent teams. On AoPS Bench, four trained agents averaged 76.0% accuracy at 75,600 output tokens per problem. Sixteen base agents averaged 74.6% at about 360,000. Training on solo solutions improved solo accuracy but reduced four-agent accuracy from 69.8% to 60.6%.

Entities: SmolSwarm-9B (project), AoPS Bench (project), self-distillation (concept).

Team@k averages individual accuracy across teammates. A majority vote uses a different scoring rule. The reported latency comes from replay at fixed inference rates with measured tool times. For code tasks, compare one solver, independent votes and collaborating agents at matched budgets and measure elapsed time directly. See [[agent-evaluation-and-benchmarks]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-huggingface-smolswarm-agent-collaboration.md)

Three experiments strengthen the case for reporting the scoring rule and resource budget together. HiddenBench scores solved questions under a generation cap, Anthropic measures time to a target under equal agent-hours, and SmolSwarm measures mean accuracy with token-matched controls. Their results cannot be pooled into one speedup. confidence: 3 sources, last-confirmed 2026-12-18 (two publishers, methodological support only). [HiddenBench](../raw/2026-12-16-rss-huggingface-agent-swarm-communication.md) · [Time to target](../raw/2026-12-17-rss-anthropic-scaling-agent-teams.md) · [SmolSwarm](../raw/2026-12-18-rss-huggingface-smolswarm-agent-collaboration.md)

## Checking whether a reviewer also wrote the change

In one nine-agent simulation, the controller scheduled verification separately. Approving leads nevertheless contributed to 43 of 44 published batches and did all the work on the 40 regular releases. The study uses agent IDs to measure participation. It cannot establish shared model state or intent.

Entities: Factory (project), AX (project), reviewer independence (concept).

Relationship: Factory uses AX for isolated assignments.

Of 44 releases, 41 passed their own tests twice in fresh containers. A renderer still rejected an exporter’s sample because they represented wall coordinates differently. Match reviewers to contributing assignments and exercise a real producer-consumer pair. The 29 tools and 15 products reveal the release mix. Adoption and comparative productivity remain unknown. See [[ai-assisted-software-practice#Who verifies a generated change]].

confidence: 1 source, last-confirmed 2026-12-24 (one uncontrolled simulation). [Source](../raw/2026-12-24-web-jaana-dogan-agent-run-software-company.md)

## Measuring independent review before discussion

Chorus reported a perfect collaboration score for a wrong answer in an early experiment. In a later document audit, each reviewer worked alone before seeing other findings. Across 240 sessions with 38 planted flaws, the author reports 96.6% recall for structured review, 94.9% for open discussion and 91.1% for solo review.

Chorus uses exact text matching to check that a quote exists. Whether the quote supports the finding still depends on interpretation. Preserve disagreements through adjudication.

Compare the three modes on the same frozen documents at equal cost. Include clean documents to measure false alarms. Keep these results separate from coding performance and check [[multi-agent-architectures#Checking whether a reviewer also wrote the change]].

Entities: Chorus (project), blind review and citation checks (concepts).

confidence: 1 source, last-confirmed 2027-01-02 (author’s benchmark on four document sets, no independent replication). [Source](../raw/2027-01-02-rss-agent-swarm-independent-reviews.md)

# Agent Context Management and Session Continuity

## Decision-useful summary

Agent context should be treated as a scarce runtime budget and an audit surface. Context Mode's README is strong README evidence for a growing pattern: keep large tool outputs out of the model window, run data-heavy analysis in sandboxed code, index durable context for retrieval, and preserve session continuity through hooks and local state instead of relying on the conversation transcript alone.

## Source-backed claims

- Context Mode is an MCP/server-plus-hook project that claims to reduce context use by routing large tool output through sandbox tools, returning only filtered results, and tracking context savings with `ctx_stats`. confidence: 1 project README source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md]
- The README says session continuity is stored in SQLite: file edits, git operations, tasks, errors, and user decisions are indexed into FTS5 and retrieved after compaction or resume rather than dumped wholesale back into the prompt. confidence: 1 README source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md]
- Context Mode's "think in code" pattern says agents should write small scripts for large-file/log/API analysis and return only the result, instead of using the model as the data processor. confidence: 1 README source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md]
- The README documents support or installation paths across Claude Code, Gemini CLI, VS Code Copilot, JetBrains Copilot, GitHub Copilot CLI, Cursor, OpenCode, KiloCode, OpenClaw, Codex CLI, Qwen Code, Kiro, Zed, Pi, and OMP, with hook coverage varying by host. confidence: 1 README source, last-confirmed 2026-09-11. [source: raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md]

## Typed entities

- project/tool: Context Mode
- protocol: MCP
- database: SQLite
- search/index: FTS5
- tool: `ctx_execute`
- tool: `ctx_batch_execute`
- tool: `ctx_index`
- tool: `ctx_search`
- hook: PreToolUse
- hook: PostToolUse
- hook: PreCompact
- hook: SessionStart
- host: Codex CLI
- host: OpenClaw

## Explicit relationships

- Context management depends-on controlling where raw tool output goes, not only telling the model to be brief.
- Sandboxed execution complements retrieval by converting large raw data into small, task-specific outputs before model reasoning.
- Session continuity depends-on durable event capture and relevant retrieval when compaction removes conversational state.
- Hook support varies by host, so context routing depends-on platform-specific enforcement rather than MCP availability alone.

## HoneyDrunk implications

- For OpenClaw/Honeyclaw, prefer tool patterns that summarize or index large outputs before they enter the model context.
- Treat compaction recovery as a product requirement for long-running repository work: persist task state, touched files, errors, decisions, and validation evidence.
- Validate any Context Mode trial by measuring actual context saved, hook reliability, privacy boundaries, and whether retrieved session state is complete enough to resume safely.

## Confidence and quality notes

- Quality posture: README evidence only; claims should be tested locally before HoneyDrunk standardizes on the tool.
- Privacy filter: install tokens, local paths, and credential details were summarized as generic setup/credential-passthrough concepts; no private credentials were promoted.

## 2026-09-12 shared team context distribution

### Source-backed claims
- TeamAI CLI manages shared skills, rules, MCP, docs, hooks, environment settings, and knowledge across multiple coding-agent hosts including Codex, Claude Code, Cursor, CodeBuddy, WorkBuddy, OpenCode, OpenClaw, Hermes, DeepSeek Harness, Qoder, and ZCode. confidence: 1 project README source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-tldr-web-dev-teamai-cli-shared-context-for-every-coding-agent-5-minute.md]
- TeamAI's README describes a git-backed push/review/merge/pull flow for team harness resources, project/role/tag scoping, friction-triggered learning capture, optional recall, and codebase graph import/extraction under `teamwiki/`. confidence: 1 README source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-tldr-web-dev-teamai-cli-shared-context-for-every-coding-agent-5-minute.md]

### Typed entities
- project/tool: TeamAI CLI
- artifact: team harness repository
- artifact: `teamwiki/`
- capability: shared skills
- capability: shared rules
- capability: shared MCP configuration
- capability: recall
- host: Codex
- host: OpenClaw

### Explicit relationships
- Shared team context depends-on versioned distribution and review, not only local memory files.
- Team recall complements session continuity by retrieving team-approved knowledge before a task, while friction-triggered learning can promote hard-won session details into durable docs.
- Role, project, and tag scoping reduce context noise but can contradict consistency if critical rules are filtered away.

### HoneyDrunk implications
- TeamAI-like distribution matches HoneyDrunk's need for shared skills/rules, but adoption would require privacy review, namespace policy, review ownership, and proof that critical PR/security rules cannot be silently scoped out.

### Confidence and quality notes
- README evidence only; claims require install review and local host-coverage testing before standardization.

## 2026-09-13 compile repair: visible thinking and audit evidence

### Source-backed claim

- In the June 2026 capture, a practitioner reports finding a signature without readable thinking text in local Claude Code session logs and describes visible extended-thinking output as a summary. This supports an archival warning about the limits of those observed logs; it does not establish current behavior across models, plans, or client versions. confidence: 1 source, last-confirmed 2026-09-13 (archived source checked; product behavior not revalidated). [source: raw/2026-06-23-rss-tldr-ai-the-text-in-claude-code-s-extended-thinking-output-is-not-auth.md]

### Typed entities

- project: Claude Code
- concept: visible thinking summary
- concept: session audit evidence
- file: [archived practitioner report](../raw/2026-06-23-rss-tldr-ai-the-text-in-claude-code-s-extended-thinking-output-is-not-auth.md)

### Explicit relationships and decision implications

- Session audit evidence depends-on recorded inputs, outputs, tool actions, approvals, and resulting artifacts; a visible thinking summary alone cannot establish the complete action history. This is compile guidance inferred from the report, not a newly validated product guarantee.
- This report complements [[agent-evaluation-and-benchmarks]] and the existing 2026-06-23 thinking/audit-trail question in [[indexes/gaps]]. It does not supersede the Context Mode or TeamAI claims above: context recovery and reasoning visibility address different requirements.

### Confidence and quality notes

- Repair: the source was already indexed on 2026-06-23, but lacked a corresponding concept-page citation. One archived source was read fully; no independent reinforcement or current vendor verification was added. Confidence remains low for general product behavior.
- The author's encryption, key custody, and enterprise-access assertions were not promoted without primary corroboration. No session contents, signatures, credentials, or personal contact data were copied. Resolve the existing audit-trail gap with current primary documentation and representative local evidence before making an auditability commitment.

## 2026-09-14: Provenance-preserving session retrieval with funes

### Typed entities

project: funes; library: Lance; concept: hybrid retrieval; concept: session provenance.

### Claims and evidence

- The captured funes introduction describes local session indexing with BM25/vector retrieval, ranking fusion, cross-encoder reranking, recency, and neighboring context. Results retain source text with session/turn provenance. It describes local embedding/reranking and optional private-by-default dataset synchronization with indexing and pre-upload credential scans. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-hugging-face-blog-give-your-coding-agents-a-memory-you-own.md)
- The reported recall-versus-handoff cost comparison covers two tasks; it does not establish broad cost or quality gains, nor does the described redaction path prove that every sensitive datum is removed. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-hugging-face-blog-give-your-coding-agents-a-memory-you-own.md)

### Explicit relationships

funes uses provenance-preserving hybrid retrieval; optional synchronization depends-on privacy review. Session retrieval complements [[llm-wiki-and-knowledge-formats]] while runtime memory remains separate from Lore.

### Decision and quality notes

Project-authored, summary-only evidence. Evaluate retrieval quality and redaction locally before any session synchronization; do not turn retrieved traces directly into authoritative facts. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Can funes-style retrieval preserve session provenance and improve local recall while meeting HoneyDrunk redaction, retention, deletion, and synchronization requirements? See [[indexes/gaps]].

## 2026-09-18: Durable task state survives conversation and process resets

### Typed entities

project: n8n; concept: durable task state; concept: conversation compaction; concept: event-driven resume; concept: infrastructure-enforced permissions.

### Claims and evidence

- n8n separates transient conversation context from persistent plans, progress records, and task state. Its guidance moves from trimming/compaction to full context resets reconstructed from durable artifacts, while storage permissions and identity boundaries are enforced by infrastructure. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-long-running-agent-durable-execution.md)
- The article describes suspending compute while preserving state and schedules, then resuming on webhooks or backed-off polling. In-memory variables, timers, and open calls are not assumed to survive; independent steps and child state need recovery without a live parent process. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-long-running-agent-durable-execution.md)

### Explicit relationships

Session recovery depends-on durable artifacts; long-running execution uses persisted state and resumable events. This complements [[distributed-systems-patterns]] and [[ai-agent-harnesses]] without turning Lore into runtime memory.

### Decision and quality notes

Vendor architecture guidance. Existing Context Mode and TeamAI sources cover different mechanisms and do not independently validate n8n recovery guarantees. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which restart tests prove that HoneyDrunk task plans, child state, schedules, permissions, and webhook or polling resumes survive loss of the parent process and conversation? See [[indexes/gaps]].


## 2026-09-22: Durable agent files need storage and tool permission boundaries

### Typed entities

library: langchain-azure-storage; library: AzureBlobBackend; library: CompositeBackend; project: Azure Blob Storage; concept: durable evidence; concept: thread-local state.

### Claims and evidence

- The Azure SDK article describes a public-preview Blob backend for LangChain Deep Agents file tools. Files survive agent processes and can be shared or inspected through storage tooling; examples use container-scoped access and Azure identity credentials. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-azure-blob-durable-agent-filesystem.md)
- CompositeBackend routes durable evidence, guidance, and results separately from temporary thread-local plans/context. The example denies writes to evidence and guidance through file-tool rules; distinct containers, least-privilege storage roles, recovery features, and restricted destructive tools provide additional boundaries. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-azure-blob-durable-agent-filesystem.md)

### Explicit relationships

Session continuity uses external artifact storage; tenant isolation depends-on storage authorization and tool restrictions, not shared path naming. See [[llm-wiki-and-knowledge-formats]] and [[azure-agent-automation-and-identity]].

### Decision and quality notes

Vendor public-preview example, not a production tenant-isolation proof. Preserve research evidence independently of worker lifetimes and test both permission layers before adoption. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which evidence, shared guidance, temporary context, and run outputs need separate Blob containers or tool permissions, and do restart, tenant-isolation, and destructive-tool tests enforce those boundaries? See [[indexes/gaps]].


## 2026-09-28: Memory scope and credential scope follow the authenticated caller

### Typed entities

project: LangChain Managed Deep Agents; concept: user-scoped memory; concept: deployment memory; concept: shared conversation; concept: webhook identity.

### Claims and evidence

- The Managed Deep Agents 0.8 announcement separates deployment-wide memory from authenticated-caller memory, with access policies for individual and shared conversations. Credentials likewise belong to either the agent or a user, separating shared capabilities from personal service permissions. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-langchain-user-scoped-agent-memory.md)
- HTTP channels expose webhook entry points with application-defined verification, parsing, and messaging. The release also describes Slack file transfer and managed web search with traceable calls, latency, and errors. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-langchain-user-scoped-agent-memory.md)

### Explicit relationships

Memory availability depends-on caller identity and conversation policy; webhook integration uses application-defined verification. See [[ai-agent-identity-and-workload-auth]] and [[ai-coding-agent-security]].

### Decision and quality notes

Vendor beta capabilities, not verified tenant-isolation guarantees. This extends the separate durable-file storage pattern; durable storage itself does not establish caller-specific access. Recheck implementation behavior and costs before adoption. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Do HoneyDrunk shared conversations and webhooks enforce caller identity, user-versus-agent credential scope, and personal-memory boundaries when participants or access policies change? See [[indexes/gaps]].


## 2026-10-23: MemCurrent separates trace history from consolidated retrieval memory

### Typed entities

project: MemCurrent; project: Agent Bricks Memory; project: Genie; project: Lakebase; concept: episodic trace; concept: derived memory; concept: offline consolidation.

### Claims and evidence

- Databricks describes append-only session traces alongside a mutable derived-memory file hierarchy backed by a database. A session-start index advertises available memory; search and fetch retrieve details from both forms. Explicit requests use online tools, while an offline pipeline extracts implicit lessons, splits oversized files, merges duplicates, and resolves conflicts. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-memcurrent-designing-persistent-memory-for-production-agents.md)
- The internal evaluation contains 114 cases from 29 users and 2,233 history sessions, with manually reviewed rubrics, three repeats, and gold-memory injection as an upper reference. The open-source conversation benchmarks instead use a simple QA agent and full-context baseline. Ablations favor derived memory over episodic-only retrieval on the internal task; adding episodic access recovers some details lost in distillation. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-memcurrent-designing-persistent-memory-for-production-agents.md)

### Explicit relationships

MemCurrent uses episodic traces and derived memory; useful retrieval depends-on index visibility, consolidation, and task-level evaluation. See [[llm-wiki-and-knowledge-formats]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor-reported private enterprise benchmark; synthetic recall tasks and enterprise actions are different workloads, and gains are not a universal backend ranking. The proposed memory architecture does not change Lore into agent runtime memory or authorize personal-memory collection. Published examples were kept at mechanism level; private sessions and user details were not reproduced. Caller isolation, provenance, deletion, and stale-conflict handling still need independent evidence. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which memory evaluation proves useful task outcomes, caller isolation, provenance, deletion propagation, stale/conflicting preference resolution, and bounded consolidation cost beyond synthetic fact recall? See [[indexes/gaps]].

## 2026-11-07: Stale bug references can divert agents beyond the requested task

### Typed entities

project: Google; concept: stale TODO; concept: task scope; concept: observational telemetry; decision: history-checked cleanup. file: raw/2026-11-07-rss-agent-distraction.md.

### Claims and evidence

- Google reports inline bug-reference exposure in 13% of file-reading sessions, secondary action in 6% of encounters, and 83% of those actions being unprompted. Its unprompted-detour breakdown includes 41% closed tickets and 57% still-open tickets; open status alone does not authorize expanding the task. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-agent-distraction.md)
- A regression analysis controlling for reported developer/task/context factors associates detours with 70% more steps, 77% more tokens, and 105% more wait time. Google describes checking ticket and code history before proposing obsolete-comment deletion, with over 95% human acceptance of its cleanup changes. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-agent-distraction.md)

### Explicit relationships

Task scope depends-on the user request and current evidence; an inline TODO uses a ticket reference but does not supersede authorization. See [[ai-assisted-software-practice]] and [[ai-agent-harnesses]].

### Decision and quality notes

First-party observational account, not a randomized causal estimate or a general population rate. Session, encounter, and action denominators differ. Closed tickets can retain load-bearing intent; neither blanket TODO deletion nor automatic work on open tickets follows. No source instruction or cleanup job was executed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which scoped replay measures stale-reference detours and preserves load-bearing TODO intent while checking ticket/code history, review acceptance, total cost, and task completion? See [[indexes/gaps]].


## 2026-11-07: Context selection and trustworthy input require distinct controls

### Typed entities

project: Thoughtworks; concept: context rot; concept: context poisoning; concept: task handoff; concept: on-demand retrieval. file: raw/2026-11-07-rss-context-rot-in-ai-agents-how-to-recognize-and-fix-it.md.

### Claims and evidence

- Thoughtworks distinguishes declining use of relevant context from misleading or malicious input entering context. They can overlap, but filtering clutter does not validate untrusted instructions, and source validation does not prevent overload. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-context-rot-in-ai-agents-how-to-recognize-and-fix-it.md)
- The guide proposes filtering tool results, preserving constraints/failed approaches/evidence in handoffs, retrieving on demand, separating stable project instructions from temporary state, and refreshing context when appropriate. It locates these policies in the runtime harness and evaluates task outcomes rather than token reduction alone. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-context-rot-in-ai-agents-how-to-recognize-and-fix-it.md)

### Explicit relationships

Reliable continuation depends-on retained constraints and evidence; context selection uses retrieval and structured state while input trust uses source validation. See [[ai-coding-agent-security]] and [[ai-agent-harnesses]].

### Decision and quality notes

Practitioner guidance rather than a controlled efficacy study. The linked Chroma evaluation was not independently read, so its model counts and results are not promoted as separate support. Filtering and summaries can lose critical details, and one error alone does not diagnose context rot. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which long-task replay compares filtering, retrieval, compaction, and fresh handoffs for constraint retention, failed-approach recurrence, accepted outcomes, and malicious-input handling? See [[indexes/gaps]].


## 2026-11-07 consolidation: scoped context has qualitative support across three accounts

Context Mode's tool-result filtering/session retrieval, Thoughtworks' context-selection guidance, and Google's stale-reference telemetry support the design rationale that agent continuation depends-on relevant evidence, explicit state, and task scope. confidence: 3 sources, last-confirmed 2026-11-07 (archived authored accounts synthesized; no independent execution). [Context Mode](../raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md), [Thoughtworks](../raw/2026-11-07-rss-context-rot-in-ai-agents-how-to-recognize-and-fix-it.md), [Google](../raw/2026-11-07-rss-agent-distraction.md).

This strengthens a qualitative design rationale, not any product's efficacy or the causal interpretation of Google's observational overhead. No pooled performance estimate or independent replication is claimed. Context Mode remains README evidence; source-specific details retain provisional confidence, and earlier claim dates remain unchanged.


## 2026-11-27: Context simplification is a model-specific experiment

### Typed entities

person: Philipp Schmid; project: Gemini 4 Neon; concept: progressive disclosure; concept: context handoff; decision: retain essential boundaries; file: raw/2026-11-26-rss-how-my-context-engineering-changed-for-gemini-4-neon.md.

### Claims and evidence

- Schmid reports replacing accumulated style bans with concise repository-style cues, moving task workflows into on-demand skills, and placing tool rules once in typed interfaces. These are practitioner observations about his Gemini setup, without a published controlled evaluation. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-how-my-context-engineering-changed-for-gemini-4-neon.md)
- He favors bounded tool outputs, visual references followed by rendered inspection, and explicit goal/decision/path handoffs between phases. His suggested large compaction threshold is a personal operating point, not a portable runtime default. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-how-my-context-engineering-changed-for-gemini-4-neon.md)
- The article retains approval and source-verification limits while simplifying prompts. Its recommendation to remove many project instruction files does not authorize deleting Lore AGENTS or weakening required privacy, review or execution controls. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-how-my-context-engineering-changed-for-gemini-4-neon.md)

### Explicit relationships

Progressive disclosure uses task-selected skills; continuity depends-on verified state and exact paths. See [[ai-assisted-software-practice]] and [[ai-agent-harnesses]].

### Decision and quality notes

Single practitioner report; model availability, quantitative improvement and client discovery reliability were not independently verified. Treat the workflow as a bounded comparison candidate. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which pinned model/task comparison measures conflicting instructions, skill selection, tool errors, handoff loss, visual defects and safety-boundary adherence before simplifying context? See [[indexes/gaps]].


## 2026-11-30: Context quality spans creation, retrieval, runtime and feedback

### Typed entities

person: Ni Wang; project: Thoughtworks; concept: context development lifecycle; concept: codified context; concept: ambient context; concept: progressive disclosure; file: raw/2026-11-30-rss-understanding-the-context-development-lifecycle.md.

### Claims and evidence

- The essay separates design/create, discover/retrieve, runtime management and evaluate/improve, with maintained codified instructions distinct from unowned ambient conversations. It describes agent-maintained linked notes under a schema while preserving raw source material. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-understanding-the-context-development-lifecycle.md)
- It distinguishes trimming before context entry, pruning after use and compaction into a new window. Smaller prompts can lose evidence, increase retrieval or reduce cache reuse; evaluate task accuracy, total cost and latency rather than token count alone. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-understanding-the-context-development-lifecycle.md)
- Progressive disclosure, graph retrieval, subagents and programmatic tool calls are alternative ways to select context. The source explicitly says graphs and subagents may not improve overall accuracy or cost; harness changes need reviewed feedback and representative evaluation. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-understanding-the-context-development-lifecycle.md)

### Explicit relationships

Useful context depends-on ownership, provenance, retrieval and measured feedback; compression can cause evidence loss or repeated work. See [[llm-wiki-and-knowledge-formats]] and [[ai-agent-harnesses]].

### Decision and quality notes

Practitioner synthesis, not a comparative benchmark or instruction to add infrastructure. Related Thoughtworks articles are not independent corroboration of performance. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which representative session replays measure constraint retention, retrieval misses, cache effects, total cost and task accuracy before adopting compression, graphs or delegated context work? See [[indexes/gaps]].

## Checking a remembered rule before reuse

Anthropic distinguishes notes written during a task from later checks against the transcript. In its database exercise, some agents stored untested guesses. Others recorded a rule with the evidence that confirmed it. Instructions to save only failures reduced the measured benefit of memory for two tested models.

Entities: Claude Managed Agents (project), offline consolidation (concept), evidence retention (decision).

Relationship: Offline consolidation uses session transcripts.

Keep the source event with a candidate rule and test it in a fresh session after the underlying state changes. Measure incorrect reuse as well as recall. An offline correction can help a later run but may arrive too late for the current one. See [[llm-wiki-and-knowledge-formats#When a compiled wiki helps source search]].

confidence: 1 source, last-confirmed 2026-12-24 (vendor evaluation, task-specific effects). [Source](../raw/2026-12-24-web-anthropic-components-agent-memory.md)

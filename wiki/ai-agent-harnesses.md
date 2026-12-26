# AI Agent Harnesses

## Decision-useful summary
An agent is best treated as `model + harness`: the model supplies probabilistic reasoning, while the harness supplies state, tools, execution constraints, feedback loops, storage, orchestration, and verification. This matters for HoneyDrunk because durable agent value comes less from swapping models and more from making the runtime reliable: filesystem-backed context, safe shell/code execution, sandboxing, memory/search, continuations, lint gates, and background delegation. [source: raw/2026-05-03-web-langchain-agent-harness.md]

## Claims
- Harness engineering is the non-model layer that turns a raw LLM into a work engine by providing prompts, tools, skills/MCPs, bundled infrastructure, orchestration, hooks, and execution policy. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-web-langchain-agent-harness.md]
- Long-horizon agents need durable storage, context management, sandboxed execution, verification, memory/search, and countermeasures for context rot. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-web-langchain-agent-harness.md]
- Background/async subagents address supervisor deadlock and coordination problems by allowing delegated work to continue while the parent agent remains responsive to new information. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-web-langchain-async-subagents.md]
- OpenAI Codex CLI 0.128.0 added `/goal`, a continuation loop that keeps working until goal completion or token-budget exhaustion, apparently driven mainly by continuation and budget-limit prompt templates. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-simonwillison-codex-cli-goal.md]
- Google Agents CLI reinforces that agent harnesses now include machine-readable scaffolding, evaluation, infrastructure provisioning, deployment, and publishing commands for coding assistants, not just chat prompts. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-agents-cli-in-agent-platform-create-to-producti.md]
- Gemini API webhooks reinforce push-based completion as a harness primitive for long-running agent jobs, with signed events, idempotency headers, at-least-once delivery, and retries instead of repeated polling. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-ai-blog-reduce-friction-and-latency-for-long-running-jobs-with-.md]
- Google's ADK refactor case study reinforces production-agent harness needs: specialized subagents, executable schemas/structured outputs, dynamic retrieval, traces, retries, timeouts, and cost circuit breakers. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-production-ready-ai-agents-5-lessons-from-refac.md]
- Microsoft Agent Framework durable workflows reinforce that reliable agent harnesses need checkpointing, restart survival, distributed execution, external observability, generated HTTP/MCP entrypoints, and human-in-the-loop wait states. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-net-blog-durable-workflows-in-the-microsoft-agent-framework.md]
- The Curity/Microsoft least-privilege template reinforces that production agent harnesses should push authorization into short-lived tokens, API filters, gateways, and audit logs rather than relying on model behavior or prompt compliance. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-least-privilege-ai-agents-a-new-azd-template-from-curity-an.md]
- Voice-agent platforms reinforce that the harness must handle low-latency tool orchestration, partial/interrupted speech, permissions, recovery, and logging; stronger real-time models do not remove those responsibilities. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-web-the-rundown-ai-openai-closes-reasoning-gap-in-voice-agents.md]
- Dataverse's agentic-shift framing reinforces that agents need business context, relationships, rules, and process skills in addition to raw data access. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-youtube-microsoft-developer-youtube-dataverse-and-the-agentic-shift.md]
- Microsoft MCP app samples reinforce that app/client harness surfaces increasingly include reusable UI widgets, manifests/docs, previews, and cross-assistant compatibility rather than only raw tool schemas. confidence: 1 source, last-confirmed 2026-05-11. [source: raw/2026-05-11-youtube-microsoft-developer-youtube-don-t-build-mcp-apps-from-scratch-use-this.md]
- Multi-agent architecture should be chosen only when a single agent hits context, parallelism, or specialization/permission limits; otherwise extra agents add coordination, latency, token, verification, and security overhead. confidence: 1 source, last-confirmed 2026-05-12. [source: raw/2026-05-12-rss-system-design-newsletter-multi-agent-architectures-clearly-explained.md; page: [[multi-agent-architectures]]]

## Typed entities
- concept: [[AI Agent Harnesses]]
- concept: Model Context Protocol
- library/platform: LangChain Deep Agents
- library/tool: OpenAI Codex CLI
- feature: `/goal`
- feature/tool: Google Agents CLI
- feature/API: Gemini API webhooks
- framework: Google Agent Development Kit (ADK)
- framework: Microsoft Agent Framework
- protocol/security pattern: OAuth 2.0 token exchange
- model/product: GPT-Realtime-2
- platform/service: Microsoft Dataverse
- resource: MCP app samples
- concept: Business Skills
- standard/tooling: OpenTelemetry
- pattern: async subagents
- pattern: structured outputs
- file: raw/2026-05-03-web-langchain-agent-harness.md
- file: raw/2026-05-03-web-langchain-async-subagents.md
- file: raw/2026-05-03-rss-simonwillison-codex-cli-goal.md

## Explicit relationships
- [[AI Agent Harnesses]] uses tools, filesystems, sandboxes, memory/search, orchestration, and verification to make model output actionable.
- async subagents fixed supervisor deadlock and parent-agent context coordination problems described for traditional subagents.
- OpenAI Codex CLI `/goal` uses continuation prompts and budget-limit prompts to implement a Ralph-style loop.
- [[Azure MCP Server 2.0]] depends-on Model Context Protocol as one harness/tool-integration surface.
- Google Agents CLI uses eval, infrastructure, deploy, and publish commands as an agent-consumable harness surface.
- Gemini API webhooks supersede polling for supported long-running jobs.
- Production agent harnesses depend-on structured outputs, observability, and bounded retries/cost controls.
- Durable Microsoft Agent Framework workflows use checkpointing and Durable Task Scheduler to survive process restarts and coordinate distributed executors.
- Least-privilege AI agents use OAuth 2.0 token exchange, gateways, and API-side filters to constrain nondeterministic tool calls.
- Voice agents depend-on the same harness controls as text agents, plus speech-specific latency, interruption, and recovery handling.
- Business-context agents depend-on semantic relationships and process/rule descriptions, not just record retrieval.
- MCP app surfaces depend-on reusable sample patterns, UI widgets, docs, and compatibility testing across assistant clients.

## HoneyDrunk implications
- Prefer investing in runtime affordances (state, validation, background workers, resumability, audit logs) before model-specific prompt churn.
- Treat every long-running agent workflow as a harness design problem: define storage, tools, permissions, verification gate, and what happens when budget runs out.
- Prefer push/completion-event contracts for long jobs where possible; polling is a fallback, not the ideal orchestration shape.
- Treat authorization as harness infrastructure: short-lived scoped tokens, gateway audit logs, and API filters should constrain agents before prompts do.
- For voice or business-process agents, define approval/recovery paths and domain rules before exposing high-impact tools.
- Reuse sample MCP app/client patterns before custom implementation; spend custom effort on permissions, state, and verification rather than protocol boilerplate.

## Confidence and quality notes
- Quality posture: decision-usable; claims are source-cited and non-private.
- Weak spots: LangChain source is vendor-authored; validate operational patterns against local OpenClaw behavior before architecture commitments.
- Privacy filter: no credentials or unsafe PII copied from raw sources.

## 2026-05-18 compile additions

### Claims
- OpenTelemetry GenAI semantic conventions give agent harnesses standard traces, metrics, and events for model calls, token use, tool calls, retries, and optionally prompt/tool content. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-opentelemetry-blog-inside-the-llm-call-genai-observability-with-opente.md; page: [[opentelemetry-genai-observability-and-ecosystem]]]
- Fowler/Pritchard's workflow-vs-agent point reinforces that harness design should not default to autonomy: if the steps are known, compose deterministic code with bounded LLM function calls. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-martin-fowler-fragments-may-14.md]

### Typed entities
- standard: OpenTelemetry GenAI semantic conventions
- tool: Aspire Dashboard
- concept: deterministic workflow with LLM function call

### Explicit relationships
- Agent harnesses depend-on observability for debugging latency, cost, tool behavior, and retry loops.
- Deterministic LLM workflows contradict unnecessary runtime autonomy when orchestration is knowable in code.

## 2026-05-20 compile additions

### Claims
- Docker's coding-agent security writeup reinforces that the harness, not the model prompt, must enforce filesystem scope, credential reachability, network egress, and irreversible-action approvals. confidence: 1 vendor security source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-docker-blog-coding-agent-horror-stories-the-security-crisis-threatenin.md; page: [[ai-coding-agent-security]]]
- Microsoft Developer's Cowork YouTube metadata shows a narrow skill pattern: a Cowork skill accepts one GitHub contribution link, fetches metadata, and generates a formatted PowerPoint slide for a weekly “Prompt of the Week” workflow. confidence: 1 YouTube metadata source, last-confirmed 2026-05-20. [source: raw/2026-05-20-youtube-microsoft-developer-youtube-using-cowork-i-automated-my-prompt-of-the-.md]

### Typed entities
- product: Docker Sandboxes / sbx
- concept: workspace-scoped agent execution
- product: Microsoft Cowork
- artifact: PowerPoint slide
- source platform: GitHub
- pattern: single-input skill automation

### Explicit relationships
- Agent harnesses depend-on execution-layer security boundaries for destructive or external actions.
- Cowork skills use narrow inputs and tool access to automate repeatable office/content workflows.

### HoneyDrunk implications
- Prefer small, typed, single-purpose agent skills for repeatable studio operations; they are easier to permission, test, and audit than broad autonomous agents.

## 2026-05-21 compile additions

### Claims
- Docker Custom MCP Catalogs let organizations curate approved MCP servers, including Docker catalog entries, community servers, and internally built servers, then distribute them as immutable OCI artifacts through a container registry. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-docker-blog-custom-mcp-catalogs-and-profiles-advancing-enterprise-mcp-.md; page: [[mcp-tool-governance-and-app-surfaces]]]
- Docker MCP Profiles define portable named groupings of MCP servers and configuration for different work modes such as coding, planning, or research; profiles can persist server options, disable unneeded tools to reduce context, connect to agent clients such as Claude Code, and be pushed/pulled as OCI artifacts. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-docker-blog-custom-mcp-catalogs-and-profiles-advancing-enterprise-mcp-.md; page: [[mcp-tool-governance-and-app-surfaces]]]
- Martin Fowler/Thoughtworks maintainability-sensor guidance frames sensors as harness feedback loops for coding agents: type checks, linters, SAST, dependency rules, tests, mutation testing, secrets scans, dependency freshness, data-handling review, security review, and modularity/coupling review can run during coding, CI, scheduled review, or production. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-martin-fowler-maintainability-sensors-for-coding-agents.md; page: [[ai-assisted-software-practice]]]
- Microsoft Developer's MCP Inspector short reinforces local app-surface testing as a harness primitive: developers can launch `npx @modelcontextprotocol/inspector`, connect a local or hosted MCP server, validate raw tool calls, and interact with a React Fluent UI app widget before relying on a client integration. confidence: 1 YouTube metadata source, last-confirmed 2026-05-21. [source: raw/2026-05-21-youtube-microsoft-developer-youtube-test-your-mcp-app-ui-locally-react-fluent-.md; page: [[mcp-tool-governance-and-app-surfaces]]]

### Typed entities
- product: Docker MCP Catalog
- feature: Custom MCP Catalogs
- feature: Docker MCP Profiles
- artifact format: OCI artifact
- protocol: Model Context Protocol
- tool: MCP Inspector
- UI framework: React Fluent UI
- concept: maintainability sensor
- tool: dependency-cruiser
- tool: Semgrep
- tool: GitLeaks
- tool: mutation testing

### Explicit relationships
- MCP governance uses Custom Catalogs to separate organization-approved tool supply from individual profile composition.
- MCP Profiles depend-on cataloged servers and saved configuration to reduce context-window/tool-surface noise.
- MCP Inspector uses local server connection and widget loading to test MCP apps before client deployment.
- Coding-agent harnesses use computational and inferential sensors to provide self-correction feedback before human review.
- Maintainability sensors complement execution security: sandboxing constrains blast radius, while lint/dependency/modularity sensors constrain technical-debt drift.

### HoneyDrunk implications
- Model OpenClaw/Grid tool modes as named, minimal profiles rather than one giant always-on MCP/tool surface.
- Treat approved MCP servers as a governed catalog concern; profile-level experimentation should not bypass server provenance, secrets, and network policy.
- Add self-correction guidance to lint/dependency-rule messages where possible; raw errors are less useful to agents than errors plus the intended architectural rule.

## 2026-05-22 compile additions

### Claims
- Docker Gordon is generally available in Docker Desktop 4.74+ and the `docker ai` CLI, with access to container logs, images, Compose files, working directory context, shell/filesystem operations, Docker CLI, Docker docs/best-practices knowledge, and web access. confidence: 1 vendor source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-docker-blog-meet-gordon-docker-s-ai-agent-for-your-entire-container-wo.md]
- Gordon requires explicit user approval for shell commands, file modifications, and Docker operations, and permissions reset when the session closes; Docker also supports configurable auto-approve for trusted workflows. confidence: 1 vendor source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-docker-blog-meet-gordon-docker-s-ai-agent-for-your-entire-container-wo.md]
- Gordon's product positioning reinforces a harness split: coding assistants help with application logic while environment-aware agents handle build/run/debug/ship tasks across containers and local infrastructure. confidence: 1 vendor source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-docker-blog-meet-gordon-docker-s-ai-agent-for-your-entire-container-wo.md]
- C# caller-unsafe changes reinforce compiler-enforced harness guardrails: agent-generated .NET code can be prevented from calling unsafe APIs when the new model is enabled and `AllowUnsafeBlocks=false`. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-improving-c-memory-safety.md; page: [[csharp-memory-safety-and-unsafe-code]]]

### Typed entities
- product: Docker Gordon
- command: `docker ai`
- product: Docker Desktop 4.74+
- capability: container log inspection
- capability: Compose/workdir inspection
- capability: approval-gated shell execution
- language feature: C# caller unsafe
- project property: `AllowUnsafeBlocks`

### Explicit relationships
- Gordon depends-on Docker-local runtime context to diagnose container failures without manual context pasting.
- Approval-gated command execution complements sandbox/network/secret controls but does not supersede them.
- C# compiler unsafe gates constrain AI-generated .NET code before code review.

### HoneyDrunk implications
- Evaluate Gordon as a Docker-specific operator for container debugging, but keep broad OpenClaw actions under separate approval/sandbox policy.
- For .NET agent tooling, compiler properties are a better safety boundary than prompt instructions about avoiding unsafe APIs.

## 2026-05-23 compile additions

### Claims
- AWS's Strands Agent “CLI Creator” pattern lets a CLI create and load new commands at runtime from natural-language requests, using Amazon Bedrock/Claude Opus 4.6 for code generation, Strands Agents SDK for tool creation/loading/execution, and MCP for discovering API servers that can provide generated tools additional context. confidence: 1 vendor source, last-confirmed 2026-05-23. [source: raw/2026-05-23-rss-tldr-devops-building-self-extending-cli-tools-with-strands-agent-9-min.md]
- The self-extending CLI pattern is useful for internal platform tools with growing one-off operational needs, but it raises the same generated-code review, sandbox, provenance, and permission questions as coding agents because the application writes and executes new capabilities. confidence: 1 vendor source plus existing agent-security posture, last-confirmed 2026-05-23. [source: raw/2026-05-23-rss-tldr-devops-building-self-extending-cli-tools-with-strands-agent-9-min.md; page: [[ai-coding-agent-security]]]
- CNCF's kubectl-debug evidence-gap article says Kubernetes ephemeral container status does not preserve `lastState` or `restartCount`; a debug session's exit code/duration/target context can disappear after later pod updates, so incident workflows need external capture if debug findings matter. confidence: 1 CNCF community source, last-confirmed 2026-05-23. [source: raw/2026-05-23-rss-tldr-devops-what-kubectl-debug-doesn-t-tell-you-the-silent-evidence-ga.md]

### Typed entities
- SDK/framework: Strands Agents SDK
- service: Amazon Bedrock
- model: Claude Opus 4.6
- protocol: Model Context Protocol (MCP)
- tool: CLI Creator
- tool: kubectl debug
- Kubernetes type: EphemeralContainerStatus
- concept: self-extending CLI
- concept: debug evidence gap

### Explicit relationships
- Self-extending CLIs use agent-generated code to create new operational tools at runtime.
- MCP discovery can expand a generated tool's context and dependency surface.
- Self-extending tools depend-on sandboxing, code review, provenance logging, and scoped credentials before production use.
- `kubectl debug` depends-on external logging/audit capture for durable incident evidence because Kubernetes ephemeral containers do not retain full termination history.

### HoneyDrunk implications
- A self-extending Grid/OpenClaw CLI is attractive, but generated commands should land as reviewed code or quarantined plugins before trusted execution.
- For Kubernetes incidents, capture debug-session findings outside the pod API immediately: logs, command transcript, target container, exit code, timestamps, and operator.

## 2026-05-24 compile additions

### Claims
- Mishra's first-principles agent-training note frames agent training as a loop of prompt, model action, environment transition, reward, and gradient update; the toy example is a tldraw-style text-to-diagram agent emitting JSON `create_shape` and `connect` actions against a validating canvas. confidence: 1 source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-tldr-ai-on-building-agents-from-first-principles-15-minute-read.md]
- The example reward combines JSON validity, schema compliance, layout quality, and semantic coverage of prompt keywords, reinforcing that agent harnesses need explicit environment validators and reward/feedback design rather than vague “make it better” prompting. confidence: 1 source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-tldr-ai-on-building-agents-from-first-principles-15-minute-read.md]

### Typed entities
- person: Mishra
- concept: agent-training loop
- environment: tldraw-style validating canvas
- action schema: `create_shape`
- action schema: `connect`
- artifact format: JSON tool/action output
- concept: reward function
- concept: schema compliance

### Explicit relationships
- Agent training uses environment feedback and reward functions to turn model actions into learnable behavior.
- Structured JSON actions depend-on validators before reward scoring can be trusted.
- Reward design complements harness evaluation because both define what counts as successful agent behavior.

### HoneyDrunk implications
- For Grid/Lore agent evals, define small executable environments with typed actions, validators, and scoring before attempting broader autonomous training or self-improvement.
- Treat reward functions as product/design artifacts: validity, safety, task coverage, and aesthetics may need separate weighted checks.

## 2026-05-30 compile additions

### Claims
- OpenAI Secure MCP Tunnel reinforces private-tool connectivity as a harness primitive: supported products can call a private MCP server through an outbound `tunnel-client` without opening public ingress. confidence: 1 official vendor docs source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-openai-secure-mcp-tunnel.md; page: [[mcp-tool-governance-and-app-surfaces]]]
- Claude Code dynamic workflows make subagent fan-out a productized harness capability: Claude plans, writes orchestration scripts, runs many parallel subagents, verifies outputs, and resumes long-running work outside the conversation context. confidence: 1 official vendor source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-anthropic-introducing-dynamic-workflows-in-claude-code.md; page: [[claude-platform-2026]]]
- Microsoft Learn's orchestration guide reinforces that agent harnesses should start at the lowest complexity level that works: direct model call, single agent with tools, then multiagent orchestration only when prompt/tool/context/security limits justify it. confidence: 1 Microsoft architecture source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-ai-agent-orchestration-patterns.md; page: [[multi-agent-architectures]]]
- Azure Container Apps dynamic sessions provide a platform-managed MCP shell execution environment in preview, demonstrating that harness compute can be offered as managed ephemeral sessions rather than bespoke server code. confidence: 1 Microsoft Learn source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-tutorial-use-mcp-with-dynamic-sessions-shell.md]
- GitHub Copilot guidance for .NET developers distinguishes chat for understanding/planning/explanation from agentic workflows for bounded change/verify/update/rerun tasks; this maps directly onto harness definitions of scope, definition of done, and reviewable diffs. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-doing-more-with-github-copilot-as-a-net-developer.md]

### Typed entities
- product: OpenAI Secure MCP Tunnel
- product: Claude Code dynamic workflows
- platform: Azure Container Apps dynamic sessions
- product: GitHub Copilot
- feature: Copilot CLI
- feature: Copilot cloud coding agent
- concept: effort control
- concept: definition of done
- concept: reviewable diff
- concept: managed ephemeral shell session

### Explicit relationships
- Agent harnesses use private MCP tunnels to reach internal tools without public exposure.
- Dynamic workflows depend-on budget controls, progress persistence, subagent verification, and sandboxed execution.
- Managed shell sessions depend-on API-key or stronger authentication and should be isolated from persistent secrets.
- Chat-mode assistance complements agentic delegation; it does not supersede bounded execution tasks when changes must be made and verified.

### HoneyDrunk implications
- Treat parallel subagents as a scarce resource, not a default mode; require cost telemetry and clear synthesis criteria.
- For private tools, design connectivity, auth, and audit before exposing MCP servers to assistant clients.
- For .NET work, write agent tasks with explicit boundaries, constraints, tests to run, and stop conditions.

## 2026-05-31 compile additions

### Claims
- Hugging Face's agent glossary reinforces the working split used in Lore: the model is raw text generation, scaffolding is the behavior-defining layer of prompts/tools/context/memory, and the harness is the execution loop that calls the model, routes tool calls, handles errors, and decides when to stop. confidence: 1 source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-hugging-face-blog-harness-scaffold-and-the-ai-agent-terms-worth-gettin.md]
- The same glossary distinguishes tools, skills, and subagents: tools are actions, skills package multi-step task knowledge, and subagents are independently reasoning agents called by another agent. confidence: 1 source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-hugging-face-blog-harness-scaffold-and-the-ai-agent-terms-worth-gettin.md]
- OpenAI's Tax AI case study shows a production self-improvement loop where practitioner corrections and product traces become grouped findings, targeted evals, scoped Codex tasks, validation runs, and reviewed product changes. confidence: 1 official/vendor-partner source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-openai-via-tldr-ai-building-self-improving-tax-agents-with-codex.md]
- The Tax AI pattern depends-on bounded automation: ambiguous practitioner corrections route back to product/engineering review instead of being forced into automatic Codex fixes. confidence: 1 official/vendor-partner source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-openai-via-tldr-ai-building-self-improving-tax-agents-with-codex.md]
- Google ADK for Kotlin and ADK for Android 0.1.0 extends ADK agent harness patterns to Kotlin backends and Android on-device/hybrid agents, including session state, memory service, function tools, long-running tools, MCP tools, A2A plugins, OpenTelemetry, and a development web interface. confidence: 1 vendor source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-google-developers-blog-announcing-adk-for-kotlin-and-adk-for-android-0.md; page: [[google-agent-platform-and-gemini-api-2026]]]
- Claude Code agent view productizes multi-session agent management in the CLI: `claude agents`, left-arrow navigation, `/bg`, and `claude --bg` let users background, peek, answer, and reattach to multiple sessions. confidence: 1 vendor product source, last-confirmed 2026-05-31. [source: raw/2026-05-31-web-claude-blog-agent-view-in-claude-code.md; page: [[claude-platform-2026]]]
- OpenAI's evaluation playbook reinforces that harness design is part of the evaluation result: tools, scaffolding, state management, retries, context compaction, and budget can materially change observed capability. confidence: 1 official source, last-confirmed 2026-05-31. [source: raw/2026-05-31-web-openai-a-shared-playbook-for-trustworthy-third-party-evaluations.md; page: [[agent-evaluation-and-benchmarks]]]

### Typed entities
- concept: scaffold
- concept: harness
- concept: skill
- concept: subagent
- product/system: Tax AI
- company: Crete
- company: Thrive Holdings
- tool: Codex
- framework: ADK for Kotlin
- framework: ADK for Android
- product: Claude Code agent view
- command: `claude agents`
- command: `claude --bg`
- command: `/bg`
- page: [[agent-evaluation-and-benchmarks]]

### Explicit relationships
- Agent harnesses use scaffolding, tool routing, state, and stop conditions to turn model output into action.
- Skills complement tools by packaging reusable task knowledge, while subagents add independent reasoning and tool use.
- Self-improving agent loops depend-on production traces, expert corrections, targeted evals, scoped tasks, and human review.
- ADK for Android uses on-device Gemini Nano retrieval agents to keep private document analysis local while a cloud orchestrator handles broader reasoning.
- Agent view depends-on background session state and user-attention routing for parallel Claude Code sessions.
- Agent evaluations depend-on harness disclosure because harness choices can change measured capability.

### HoneyDrunk implications
- Keep Lore/OpenClaw vocabulary precise: do not call every prompt, tool, skill, scaffold, and orchestrator an "agent" when a narrower term is available.
- For self-improving HoneyDrunk agents, first design trace capture and eval grouping; do not ask a coding agent to improve production behavior from vague feedback.
- For parallel agents, build a queue/status surface and attention budget before increasing concurrency.
- Treat any benchmark score as harness-specific unless the report discloses tools, retries, state, and budget.

## 2026-06-01 compile additions

### Claims
- System Design Newsletter's state/memory source argues that long-running agents fail when state, memory, and consistency rules are conflated: state tracks the current workflow, memory spans tasks, and external systems remain the system of record. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ai-agents-state-memory-consistency-a-deep-dive.md]
- The same source recommends checkpointing, state versioning, rollback to the earliest affected step, scoped memory retrieval, memory lifecycle management, and "react fast with state, learn slowly with memory." confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ai-agents-state-memory-consistency-a-deep-dive.md]
- Azure Container Apps dynamic sessions provide isolated session-pool execution contexts for user-generated or third-party code, with Entra-authenticated management APIs, session identifiers, automatic allocation, cooldown destruction, optional managed identity, Azure Monitor logging, and configurable outbound network access. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-use-dynamic-sessions-in-azure-container-apps.md]
- Stephen Toub's dotnet/runtime CCA report reinforces that coding-agent harness success depends-on repo-specific instructions, accessible dependencies/build commands, task selection, and verification feedback loops; early dotnet/runtime CCA success was poor before instructions and network/build constraints were addressed. confidence: 1 Microsoft/.NET source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ten-months-with-copilot-coding-agent-in-dotnet-runtime.md]
- DigitalOcean's OpenCode integration source frames inference routing as a harness-level model-selection control: OpenAI-compatible calls can target `router:<name>` so a router chooses among models by latency, cost, and quality rather than hardcoding one provider/model. confidence: 1 vendor source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-opencode-now-supports-digitalocean-inference-router-for-intelligent-mo.md]
- Warne's Claude Code reflection and System Design Newsletter's agent-use source both reinforce human responsibility: agents are useful for code generation, tests, and codebase exploration, but humans still need to understand changes, judge review comments, own diagnosis, and set up feedback loops where errors are cheap to detect and undo. confidence: 2 commentary sources, last-confirmed 2026-06-01. [sources: raw/2026-06-01-web-with-claude-less-coding-more-testing.md; raw/2026-06-01-web-how-to-get-ahead-of-99-of-software-engineers-with-ai-agents.md]

### Typed entities
- concept: stateful agent
- concept: short-term memory
- concept: long-term memory
- concept: external memory / system of record
- framework: LangGraph
- component: SqliteSaver
- component: PostgresSaver
- platform: Azure Container Apps dynamic sessions
- role: Azure ContainerApps Session Executor
- product: GitHub Copilot Coding Agent / CCA
- tool: OpenCode
- product: DigitalOcean Inference Router
- product: Claude Code

### Explicit relationships
- Long-horizon agents depend-on durable state, checkpointing, versioning, and scoped memory retrieval.
- State updates supersede current-task behavior immediately, while long-term memory updates only after a durable preference is established.
- Systems of record supersede stored memory when live data, inventory, prices, or source-control state disagree.
- Dynamic sessions use session identifiers and session pools to provide isolated executable contexts for agent/tool workloads.
- Inference routers complement agent harnesses by moving model choice from prompt convention into provider-routing infrastructure.

### HoneyDrunk implications
- Treat OpenClaw memory as a designed subsystem: record what is current workflow state, what is durable memory, what expires, and what external source wins conflicts.
- For dynamic code/session execution, design identifier entropy, token custody, egress policy, logging, and cooldown settings before exposing sessions to agents.
- Route coding agents toward tasks with fast, reviewable feedback and reversible outputs; high-blast-radius diagnosis/deployment should keep human ownership.

## 2026-06-02 compile additions

### Claims
- IBM Research argues that scalable enterprise agents need "agent logic" in the harness layer: knowledge graphs, algorithms, program-analysis libraries, policy systems, and directed workflows that steer model behavior while reducing context and token consumption. confidence: 1 vendor/research source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-hugging-face-ibm-research-beyond-llms-why-scalable-enterprise-ai-adopt.md]
- IBM cites multiple internal/product case studies where structured harness logic outperforms LLM-only or generic ReAct baselines on app understanding, test generation, incident investigation, compliance modernization, healthcare policy enforcement, and asset maintenance; the exact numbers are vendor-reported and should be locally validated before procurement decisions. confidence: 1 vendor/research source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-hugging-face-ibm-research-beyond-llms-why-scalable-enterprise-ai-adopt.md]
- Perplexity's Search as Code architecture exposes search primitives as a Python SDK inside secure sandboxes so agents can generate task-specific retrieval, ranking, filtering, fanout, aggregation, and rendering pipelines instead of calling a monolithic search API repeatedly. confidence: 1 vendor/research source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-perplexity-research-rethinking-search-as-code-generation.md]
- Perplexity reports that filesystem-backed explicit serialization for sandbox state was more reliable than REPL-style implicit state on very long trajectories, reinforcing declarative state handoff as a long-horizon harness design pattern. confidence: 1 vendor/research source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-perplexity-research-rethinking-search-as-code-generation.md]
- Sean Goedecke's agent-vs-pipeline essay frames the control-flow tradeoff clearly: pipelines are more predictable and cost-bounded, while agents are more flexible when context gathering, action/reaction loops, or hard tasks exceed one-shot prompt assembly. confidence: 1 practitioner source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-sean-goedecke-build-agents-not-pipelines.md]
- Simon Willison's Pasted File Editor prototype shows a small harness/product-interface pattern: large clipboard pastes or dragged/opened files can be converted into file attachments while preserving the prompt/editor text, reducing accidental context pollution in AI-assisted editing workflows. confidence: 1 practitioner source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-simon-willison-pasted-file-editor.md]

### Typed entities
- concept: agent logic
- technique: program analysis
- technique: knowledge graph
- technique: policy-as-code
- product/platform: IBM watsonx Code Assistant for Z
- product/platform: IBM Instana I3
- product/platform: IBM Concert Platform
- product/platform: IBM Maximo Condition Insights
- architecture: Search as Code / SaC
- SDK: Agentic Search SDK
- runtime: secure compute sandbox
- state pattern: filesystem-backed serialization
- concept: pipeline
- concept: agentic context gathering
- tool/prototype: Pasted File Editor

### Explicit relationships
- Agent logic depends-on structured harness primitives to constrain context and decision rights before model prompting.
- Program analysis and knowledge graphs complement LLM reasoning by narrowing the search/context space.
- Search as Code uses generated code and deterministic sandbox execution to compose retrieval primitives within an agent turn.
- Explicit serialized state supersedes implicit REPL state when long trajectories require traceable intermediate artifacts.
- Pipelines supersede agents when cost, context size, and local-model constraints are strict; agents supersede pipelines when context gathering and action loops are the hard part.
- File attachments can reduce context pollution by separating durable pasted source material from the active editor prompt.

### HoneyDrunk implications
- For Lore retrieval, consider Search-as-Code style primitives only after the flat-file layer stops scaling; keep explicit serialized intermediate state over hidden REPL state for reproducibility.
- When deciding between OpenClaw agents and deterministic workflows, use task shape: strict budget/local model/simple control flow favors pipelines; uncertain context gathering and reversible exploration favors agents.
- For AI editor surfaces, prefer attachment-aware paste/file handling so long source material is inspectable, removable, and not silently mixed into the instruction text.

### Quality notes
- IBM and Perplexity results are vendor-authored and benchmark-sensitive. They are useful architecture signals, not local performance evidence.

## 2026-06-03 compile additions

### Claims
- Azure `azure-functions-skills` public preview packages Azure Functions agent skills, a `functions-copilot` agent definition, MCP configuration, hooks, and instruction files for hosts such as GitHub Copilot CLI, Claude Code, Codex CLI, and VS Code. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-azure-blog-introducing-azure-functions-skills-an-ai-era-workspace-for-.md]
- The Azure Functions `doctor` flow uses deterministic checks by default and opt-in semantic LLM checks for code issues such as hardcoded secrets, client-per-invocation patterns, blocking I/O, and Durable Functions nondeterminism; Microsoft recommends Tier 1-only validation on untrusted PRs and deeper checks after merge/release. confidence: 1 Microsoft source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-azure-blog-introducing-azure-functions-skills-an-ai-era-workspace-for-.md]
- n8n frames agent reliability as layered controls across model configuration, prompt structure, output schemas, tool design, guardrails, and routing logic, with capability restrictions applied before, during, and after agent execution rather than left to a single prompt. confidence: 1 n8n source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-n8n-blog-how-can-i-make-ai-agents-more-reliable-and-restrict-the-actio.md]
- DigitalOcean Serverless Inference exposes OpenAI-compatible, Anthropic-compatible, multimodal, retrieval, MCP, web-search, prompt-caching, and routing surfaces behind one API, reinforcing that model routing, built-in tools, telemetry, and billing can be provider infrastructure rather than bespoke harness code. confidence: 1 vendor source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-digitalocean-digitalocean-serverless-inference-a-deep-dive.md]
- GitHub Copilot app technical preview productizes multi-agent work management through My Work, per-session git worktrees, Agent Merge, canvases, local/cloud sandboxes, custom skills, MCP connections, scheduled tasks, Memory++/`/chronicle`, and partner agent apps. confidence: 1 GitHub product source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-github-blog-github-copilot-app-the-agent-native-desktop-experience.md]
- Fowler's June 2 fragment reinforces a human-attention constraint for parallel agents: many agents can run concurrently, but architecture judgment, conflict resolution, and final review still serialize through the human operator. confidence: 1 Fowler fragment source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-martin-fowler-fragments-june-2.md]

### Typed entities
- package/plugin: `azure-functions-skills`
- agent definition: `functions-copilot`
- command: `npx @azure/functions-skills install`
- command: `npx @azure/functions-skills doctor`
- product: GitHub Copilot app
- feature: My Work
- feature: Agent Merge
- feature: canvas
- feature: local/cloud sandbox
- feature: Memory++ / `/chronicle`
- product: DigitalOcean Serverless Inference
- feature: Inference Router
- control: structured output schema
- control: guardrail node
- concept: human attention bottleneck

### Explicit relationships
- Agent skills package procedural knowledge, hooks, MCP config, and instruction files so agent behavior can be installed and validated as workspace infrastructure.
- Deterministic validation should run before semantic LLM checks on untrusted code because LLM deep checks can execute with file-write and shell permissions.
- Agent reliability depends-on schemas, narrow tools, fixed/dynamic parameters, guardrails, and routing logic; these controls complement model choice.
- Inference routers and built-in platform tools complement local harness code by centralizing model selection, tool execution, telemetry, and billing.
- Multi-agent control centers depend-on worktree isolation, inspectable plans, sandbox policies, and human review capacity.

### HoneyDrunk implications
- Treat HoneyDrunk skills as installable, versioned workspace/runtime artifacts with validation commands, not just markdown instructions.
- For OpenClaw agent validation, separate safe deterministic checks from risky semantic/agentic checks and gate the latter by trusted event source.
- Build any parallel-agent dashboard around human review bandwidth: surface status, diffs, tests, unresolved decisions, and conflict risks before increasing concurrency.
- If evaluating DigitalOcean Serverless Inference, log router-selected models, tool use, cache hit rates, rate limits, and per-feature cost; the value is operational routing, not just endpoint compatibility.

### Quality notes
- Azure, DigitalOcean, GitHub, and n8n sources are vendor-authored and useful for architecture signals; validate preview features, pricing, and policy controls locally before standardizing.

## 2026-06-04 compile additions

### Claims
- Microsoft Foundry's Build 2026 agent platform source frames the production-agent stack as build, deploy, and operate layers: Microsoft Agent Framework for harness/framework work, Foundry Agent Service for hosted runtime and distribution, and Foundry tracing/evaluation/optimizer for operations. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-and-run-agents-at-scale-with-microsoft-fo.md]
- Microsoft Agent Framework stable updates include an agent harness with skills, memory, middleware, integrations with GitHub Copilot SDK and Claude Agent SDK, and multi-agent orchestration patterns such as Magentic-One. confidence: 1 Microsoft Foundry source plus 1 Agent Framework session source, last-confirmed 2026-06-04. [sources: raw/2026-06-04-web-microsoft-foundry-blog-build-and-run-agents-at-scale-with-microsoft-fo.md; raw/2026-06-04-web-microsoft-agent-framework-microsoft-agent-framework-at-build-2026.md]
- Foundry Agent Service is positioned as a framework-agnostic hosted runtime for production agents with per-session sandboxing, durable state/file access, long-running autonomous agents, routines, and Responses API / Invocations protocol support. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-and-run-agents-at-scale-with-microsoft-fo.md]
- Foundry Agent Service memory now distinguishes procedural memory, user memory, and session memory; procedural memory is framed as learning how to perform recurring work across runs. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-and-run-agents-at-scale-with-microsoft-fo.md]
- DigitalOcean's prefix-aware routing source reinforces that inference routing is a harness/runtime concern for agentic traffic: long shared prompts, tool definitions, and multi-turn context create cache-locality problems that naive load balancing wastes. confidence: 1 vendor infrastructure source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-digitalocean-the-inference-tax-how-prefix-aware-routing-eliminates-the.md; page: [[edge-ai-and-ai-infrastructure-2026]]]

### Typed entities
- platform: Microsoft Foundry
- service: Foundry Agent Service
- framework: Microsoft Agent Framework
- SDK: GitHub Copilot SDK
- SDK: Claude Agent SDK
- pattern: Magentic-One
- protocol/API: Responses API
- protocol/API: Invocations protocol
- feature: hosted agents
- feature: routines
- memory type: procedural memory
- memory type: user memory
- memory type: session memory
- concept: prefix-aware routing

### Explicit relationships
- Production agent platforms depend-on harness, runtime, distribution, observability, evaluation, security, and optimization layers rather than model calls alone.
- Foundry Agent Service uses sandboxed sessions and durable state to host long-running autonomous agents.
- Procedural memory complements user/session memory by storing task method rather than only user facts or current conversation context.
- Inference routing depends-on prompt/cache locality when agent traffic repeatedly sends shared system prompts, tool definitions, or document context.

### HoneyDrunk implications
- Keep OpenClaw/Honeyclaw architecture split into build-time skills/framework, runtime isolation/state, distribution surface, and operate/eval loops; do not let one framework choice obscure the other responsibilities.
- If testing Foundry hosted agents, validate sandbox boundaries, file durability, identity, cost, long-running routines, trace export, and rollback before production use.
- Treat procedural memory as powerful but risky: learned workflows should be inspectable, versioned, and superseded when they conflict with current repo instructions.

## 2026-06-05 compile additions

### Claims
- Hugging Face rebuilt the official `hf` CLI for both humans and coding agents, using agent-environment detection to switch output toward compact, complete, untruncated, non-ANSI agent-readable formats while preserving richer human terminal output. confidence: 1 Hugging Face source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-designing-the-hf-cli-as-an-agent-optimized-way-to-work-with-the-hub.md]
- Hugging Face reports that, on evaluated multi-step Hub tasks, agents using the `hf` CLI achieved equal-or-better success with roughly 1.3x to 1.8x fewer tokens than curl/Python SDK baselines, with larger savings on complex write/sync/copy workflows; treat quantitative results as vendor-run evals. confidence: 1 Hugging Face source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-designing-the-hf-cli-as-an-agent-optimized-way-to-work-with-the-hub.md]
- The `hf` CLI adds agent-friendly harness affordances: explicit `--format human|agent|json|quiet`, next-command hints to stderr, non-blocking fail-fast confirmation behavior, retry-safe/idempotent options, dry runs for data-moving commands, predictable resource-verb command structure, and an auto-generated `hf` skill. confidence: 1 Hugging Face source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-designing-the-hf-cli-as-an-agent-optimized-way-to-work-with-the-hub.md]
- OpenAI's Codex role-specific plugins reinforce that agent harnesses are becoming packaged distributions of apps, skills, instructions, and workflows tailored to role/task context rather than generic chat prompts. confidence: 1 OpenAI source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-codex-for-every-role-tool-and-workflow.md]
- Anthropic's Agent SDK monthly credit program separates Agent SDK/`claude -p`/Claude Code GitHub Actions usage from interactive Claude subscription limits for eligible plans starting 2026-06-15, while advising teams running shared production automation to use Claude Platform API keys for predictable pay-as-you-go billing. confidence: 1 Anthropic Help Center source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-use-the-claude-agent-sdk-with-your-claude-plan.md]

### Typed entities
- CLI: `hf`
- product/platform: Hugging Face Hub
- environment signal: `AI_AGENT`
- environment signal: `CODEX_SANDBOX`
- environment signal: `CLAUDE_CODE`
- CLI flag: `--format`
- CLI flag: `--json`
- CLI flag: `--quiet`
- CLI flag: `--dry-run`
- skill: `hf` CLI skill
- product: Codex role-specific plugins
- SDK: Claude Agent SDK
- command: `claude -p`
- integration: Claude Code GitHub Actions

### Explicit relationships
- Agent-optimized CLIs reduce harness friction by providing parseable complete output, noninteractive behavior, idempotency, and next-step hints.
- CLI skills complement predictable command trees by giving agents a compact command reference at session start.
- Role-specific plugins use apps, skills, instructions, and workflows as reusable harness packages.
- Agent SDK billing depends-on plan type and is separate from interactive subscription limits only for eligible subscription users after 2026-06-15.

### HoneyDrunk implications
- Design HoneyDrunk CLIs/tools with explicit agent mode: no prompts, structured full output, `--json`/quiet support, dry-run, idempotent retries, and next-command hints on stderr.
- Treat skills as generated/versioned command references where possible, not hand-maintained prose that drifts from the CLI.
- Use subscription Agent SDK credits only for individual experimentation or small automations; shared production HoneyDrunk automation should use explicit API billing, budgets, and service identities.

### Quality notes
- Hugging Face benchmark results are vendor-authored but methodologically useful because they grade live Hub state instead of trusting agent self-reports. Billing details are plan/date-sensitive and should be verified near use.

## 2026-06-07 compile additions

### Claims
- Reachy Mini's conversation app can now register public Hugging Face Gradio Spaces as remote MCP tools, with per-profile `tools.txt` enablement, namespaced remote tool IDs, install/list/remove commands, Hub validation, MCP endpoint probing, and no arbitrary tool code downloaded into the local app. confidence: 1 Hugging Face/Pollen Robotics source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-adding-mcp-tools-to-reachy-mini.md]
- The Reachy Mini source says prompts can encourage parallel tool calls for combined search/weather questions, but deterministic parallel orchestration should move into code when reliability matters. confidence: 1 source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-adding-mcp-tools-to-reachy-mini.md]
- Azure Functions serverless agents runtime defines agents in markdown files, app-wide defaults in `agents.config.yaml`, remote MCP servers in `mcp.json`, and can combine browser/debug chat agents, timer-triggered agents, sandboxed Python execution, dynamic session pools, and managed MCP connector tools. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-quickstart-build-serverless-agents-using-azure-functions.md]
- Foundry Agent Optimizer turns eval output into harness configuration changes by rewriting instructions, generating reusable skills, selecting model deployments, or improving local tool descriptions, with candidates injected through configuration rather than hardcoded feature branches. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-introducing-agent-optimizer-in-foundry-agent-service.md]
- GitHub enterprise-managed plugins in VS Code and Copilot CLI let enterprise administrators auto-install plugins and enforce baseline hooks and MCP configurations through `.github-private/.github/copilot/settings.json`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-enterprise-managed-plugins-in-vs-code-in-public-preview.md]

### Typed entities
- product: Reachy Mini conversation app
- platform: Hugging Face Spaces
- protocol: Model Context Protocol
- file: `tools.txt`
- file: `installed_tool_spaces.json`
- runtime: Azure Functions serverless agents runtime
- file: `agents.config.yaml`
- file: `mcp.json`
- product: Foundry Agent Optimizer
- product: GitHub Copilot enterprise-managed plugins
- file: `.github-private/.github/copilot/settings.json`

### Explicit relationships
- Reachy Mini uses profile-scoped tool enablement to keep local embodied tools and optional remote MCP tools in one registry.
- Prompt instructions complement, but do not guarantee, parallel tool orchestration.
- Azure Functions serverless agents use markdown agent definitions and Functions triggers to turn agents into deployable serverless workloads.
- Enterprise-managed plugins use centralized settings to distribute hooks, MCP configuration, skills, and agents across VS Code and Copilot CLI clients.
- Foundry Agent Optimizer uses evaluation feedback to update harness configuration rather than model weights.

### HoneyDrunk implications
- Model HoneyDrunk agent profiles after small explicit tool lists; remote tools should be opt-in per profile and namespaced to avoid collision.
- For scheduled Honeyclaw/OpenClaw-style jobs, Azure Functions serverless agents are worth a spike only if identity, sandbox, logs, connector auth, and local repo fit are validated.
- Enterprise-managed plugins are relevant to HoneyDrunk only after plugin provenance, hook behavior, MCP server trust, and default install policy are explicit.

### Quality notes
- Reachy Mini and Foundry sources are vendor/product posts. GitHub plugin management is public preview. Azure Functions quickstart is concrete but includes auth-gated Learn scaffolding in raw; promoted facts came from the readable body.

## 2026-06-08 compile additions

### Claims
- Copilot SDK GA reinforces that commercial coding-agent harnesses expose stable programmatic primitives for planning, tool invocation, file edits, streaming, multi-turn sessions, MCP, hooks, prompt-section customization, cloud/remote sessions, and OpenTelemetry tracing. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-copilot-sdk-is-now-generally-available.md; page: [[github-copilot-and-app-token-changes]]]
- Copilot CLI prompt scheduling with `/every` and `/after` treats scheduled prompt/skill execution as an in-session harness primitive, while voice input and rubber duck add input and critique subflows to the CLI experience. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-copilot-cli-improved-ui-rubber-duck-prompt-scheduling-and-voice-input.md]
- Copilot app canvases reinforce a durable work-surface pattern: agent progress, state, approvals, and verification should live in an inspectable artifact rather than only in chat transcripts. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-expanded-technical-preview-availability-for-the-github-copilot-app.md]
- VS Code's Agents window and Agent Host Protocol work reinforce multi-client/session-synchronization as a harness concern: sessions, preferences, remote state, side-by-side work, and Git flow need explicit synchronization across clients. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-github-copilot-in-visual-studio-code-may-releases.md]
- Docker Navigator's May issue frames AI agents as moving from code generation into execution in CI and local workflows, making isolation, hardened images, supply-chain response, and local model workflows part of the surrounding harness rather than separate DevOps concerns. confidence: 1 Docker newsletter source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-docker-navigator-ai-workflows-container-security-and-build-reliability.md; page: [[ai-coding-agent-security]]]

### Typed entities
- SDK: GitHub Copilot SDK
- product: GitHub Copilot CLI
- product: GitHub Copilot app
- product/surface: VS Code Agents window
- protocol: Agent Host Protocol / AHP
- feature: canvas
- feature: rubber duck
- feature: scheduled prompt
- feature: remote agent
- feature: session sync
- concept: inspectable work surface
- concept: local model workflow
- product/control: Docker Hardened Images
- product/control: Docker Sandboxes

### Explicit relationships
- Agent harnesses use stable SDK APIs, hooks, MCP, and telemetry to expose repeatable runtime behavior.
- Scheduled prompts depend-on session lifetime and should not be confused with durable external job scheduling unless persisted elsewhere.
- Canvases complement chat transcripts by preserving work state that humans can inspect, edit, approve, and verify.
- Multi-client agent work depends-on synchronized session state, Git state, remote execution state, and preferences.
- CI/local execution harnesses depend-on isolation and supply-chain controls because agents increasingly run code, not only suggest it.

### HoneyDrunk implications
- Model OpenClaw/Honeyclaw scheduled jobs as durable workflow runs with explicit persistence and audit; in-session prompt scheduling is useful but not sufficient for unattended operations.
- Build agent dashboards around structured state: plan, diff, tests, approvals, unresolved decisions, trace IDs, and artifacts.
- If embedding Copilot SDK-like runtimes, require hook-level audit, tool permission checks, and OTel traces from the start.

### Quality notes
- GitHub and Docker sources are vendor-authored. They are strong feature/ecosystem signals but need local verification around plan availability, privacy settings, sandbox behavior, and pricing.

## 2026-06-09 compile additions

### Claims
- Spotify's Honk background coding agent shows a production-scale harness pattern: Claude runs through the Anthropic Agent SDK inside Spotify's own harness on Kubernetes pods, with trusted tools and CI verification across operating systems, while Fleetshift manages target selection, scheduling, progress, and PR tracking. confidence: 1 Spotify Engineering source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-coding-is-no-longer-the-constraint-scaling-developer-experience-to-tea.md; page: [[ai-assisted-software-practice]]]
- Spotify reports Fleet Management has merged more than 2.5 million automated maintenance PRs, mostly auto-merged, and that Honk reduced a recent Java backend migration to three days for one engineer; treat the numbers as vendor/self-reported platform evidence. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-coding-is-no-longer-the-constraint-scaling-developer-experience-to-tea.md]
- LangSmith Sandboxes reinforce that code-executing agents need stateful isolated computers: filesystem, shell, package manager, network, service URLs, snapshots/forks, blueprints, auth proxy, and persistent session state behind a microVM boundary. confidence: 1 LangChain source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-give-your-agent-its-own-computer.md; page: [[ai-coding-agent-security]]]
- Microsoft Foundry Build recap says hosted agents are expected to reach GA by early July 2026 with per-session sandboxed compute, state, filesystem access, framework-agnostic deployment, Responses API and Invocations protocol support, and routines for timer/scheduled agents. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-what-s-new-in-microsoft-foundry-build-edition-microsoft-foundry-blog.md]
  - superseded-by: [[azure-agent-automation-and-identity#2026-09-14: Foundry July-August availability and SDK boundaries]], 2026-09-14T17:26:52-04:00; reason: Microsoft's September 9 July-August roundup reports Hosted Agents GA, replacing the June forecast as the availability reference. The forecast remains preserved as history. Source: [captured roundup](../raw/2026-09-13-rss-microsoft-foundry-what-s-new-in-microsoft-foundry-july-and-august-2026.md). confidence: 1 newer vendor source, last-confirmed 2026-09-14.
- Foundry Agent Service memory now distinguishes procedural, user, and session memory, with procedural memory intended to teach agents recurring work methods across runs. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-what-s-new-in-microsoft-foundry-build-edition-microsoft-foundry-blog.md]
- Datadog's unified feature-flag/product-signal source reinforces that agentic release workflows need a single correlated data model for flag exposure, traces, session replay, warehouse metrics, product funnels, and LLM eval scores; fragmented tools turn agent operation into an automated swivel-chair problem. confidence: 1 Datadog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-how-a-unified-data-model-improves-feature-flag-rollout-decisions-datad.md; page: [[opentelemetry-genai-observability-and-ecosystem]]]

### Typed entities
- company/platform: Spotify
- agent: Honk
- orchestration system: Fleetshift / Fleet Management
- product: Backstage
- control: Soundcheck
- concept: golden state
- product: LangSmith Sandboxes
- isolation type: microVM
- feature: snapshots and forks
- feature: blueprints
- feature: service URLs
- control: auth proxy
- product: Microsoft Foundry hosted agents
- feature: routines
- protocol/API: Responses API
- protocol/API: Invocations protocol
- memory type: procedural memory
- product: Datadog Feature Flags
- product: Datadog MCP Server
- standard: OpenFeature SDK

### Explicit relationships
- Honk uses Kubernetes pods, trusted tools, CI verification, Fleetshift orchestration, and Backstage context to execute background code changes at fleet scale.
- Backstage Software Catalog and Soundcheck golden-state standards provide agent-readable ownership, documentation, and lint/standard feedback.
- LangSmith Sandboxes use microVM isolation and auth proxying to let agents execute code without inheriting production infrastructure or direct secret custody.
- Foundry hosted agents use sandboxed sessions and durable state/filesystem access to host long-running agents.
- Agentic release workflows depend-on correlated product, release, observability, warehouse, and eval data when agents are allowed to hold, continue, or modify rollouts.

### HoneyDrunk implications
- Treat OpenClaw/Honeyclaw background maintenance as a platform workflow: target selection, session scheduling, CI verification, PR tracking, owner routing, and dashboard state should be explicit.
- Build Backstage-like catalog/golden-state data for agents before expecting reliable cross-repo edits; fragmented repos reduce agent quality.
- For any agent that installs dependencies or runs generated code, prefer microVM/session isolation with injected scoped credentials over local host execution.
- For release/feature-flag agents, do not expose action tools until flag state, traces, product impact, and rollback controls are queryable from one governed surface.

### Quality notes
- Spotify, LangChain, Microsoft, and Datadog sources are vendor/platform-authored; promoted claims are operational patterns and feature signals, not procurement decisions. No secrets or private identifiers were copied.

## 2026-06-10 compile additions: composable Spaces, OpenEnv, sandboxing, Foundry routing, and decision load

### Source-backed claims
- Hugging Face Spaces can expose plain-text `agents.md` instructions that tell agents how to call a Space, including schema, request, polling, file upload, and authentication patterns; Hugging Face used this pattern to chain image generation and 3D Gaussian-splat generation Spaces into a deployed 3D Paris gallery. Source: `raw/2026-06-10-web-hugging-face-how-an-agent-built-a-3d-paris-gallery-by-chaining-two-hugging-face-space.md`. confidence: 1 source, last-confirmed 2026-06-10.
- OpenEnv is positioned as an interoperability layer for agentic reinforcement-learning environments: environments expose Gymnasium-style `reset()`, `step()`, and `state()` APIs over HTTP/WebSocket, package with Docker, and can integrate MCP as a first-class interface. Source: `raw/2026-06-10-web-hugging-face-the-open-source-community-is-backing-openenv-for-agentic-rl.md`. confidence: 1 source, last-confirmed 2026-06-10.
- OpenEnv standardizes publishing, deploying, and consuming environments, but does not prescribe reward definitions or training loops. Source: `raw/2026-06-10-web-hugging-face-the-open-source-community-is-backing-openenv-for-agentic-rl.md`. confidence: 1 source, last-confirmed 2026-06-10.
- `micropython-wasm` shows an experimental way to keep a persistent Python interpreter inside a WASM sandbox with selected host calls, memory limits, and experimental fuel-based CPU controls. Source: `raw/2026-06-10-web-simon-willison-running-python-code-in-a-sandbox-with-micropython-and-wasm.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft Foundry gateway guidance says direct model endpoint use pushes retry, circuit breaking, failover, model selection, throttling, and observability responsibilities into every client/orchestrator; a gateway can centralize those concerns but becomes its own architecture component. Source: `raw/2026-06-10-web-microsoft-learn-access-foundry-models-and-other-language-models-through-a-gateway-azure.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft's Foundry chat baseline puts the chat application layer in front of Foundry Agent Service as the user access boundary, because Foundry project roles can grant broad access to all agents in a project and the app must enforce per-user agent/conversation authorization. Source: `raw/2026-06-10-web-microsoft-learn-baseline-microsoft-foundry-chat-reference-architecture-azure-architectur.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Thoughtworks argues that AI adoption can move humans from execution into continuous evaluation, creating decision fatigue unless workflows add automated gates, upstream specs, guardrails, and exception-based human review. Source: `raw/2026-06-10-web-thoughtworks-the-paradox-of-acceleration-overcoming-ai-induced-decision-fatigue-and-b.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: Hugging Face Spaces
- file: agents.md
- project: OpenEnv
- library: Gymnasium
- project: MCP
- project: micropython-wasm
- project: Microsoft Foundry Agent Service
- concept: agentic RL environment
- concept: decision fatigue
- decision: OpenClaw remote-tool and sandbox policy

### Explicit relationships
- Hugging Face Spaces `agents.md` uses plain-text tool instructions to make model-backed apps agent-callable.
- OpenEnv depends-on containerized environments, client/server APIs, and harness/trainer interoperability.
- OpenEnv uses MCP as a first-class production/simulation interface.
- `micropython-wasm` depends-on Wasmtime and selected host functions to expose controlled capabilities.
- Foundry baseline architecture depends-on an app/gateway layer for end-user authorization and progressive rollout because Foundry project RBAC is too broad for consumer-facing access.
- Automated gates reduce AI-induced decision fatigue by moving routine validation out of human review queues.

### HoneyDrunk implications
- Treat remote model Spaces as supply-chain dependencies: require provenance, auth scope, returned-artifact validation, and cost/rate limits before adding them to OpenClaw.
- Watch OpenEnv as a possible standard for reusable agent training/evaluation harnesses, but do not assume it solves rewards, benchmark leakage, or production safety.
- Keep generated-code execution in isolated sandboxes; `micropython-wasm` is a useful design reference, not a ready security boundary.
- For Foundry-style agents, prefer an application-controlled access and routing layer over direct model/project API exposure.
- Add cognitive-load metrics to agent workflows: review queue length, human validation time, rollback/rework, and exception rate.

### Quality notes
- Hugging Face, Microsoft, and Thoughtworks are platform/vendor/practice sources. The claims are durable architecture signals, but each requires local threat modeling and workload testing.

## 2026-06-11 compile additions: context engineering, outer harnesses, managed agents, and Codex controls

### Source-backed claims
- Fowler/Thoughtworks frames coding-agent context engineering as deliberate curation of reusable prompts, rules, skills, subagents, MCP servers, hooks, tools, and workspace files; more context is not automatically better because excessive context increases cost and can reduce agent effectiveness. Source: `raw/2026-06-11-web-martin-fowler-context-engineering-for-coding-agents.md`. confidence: 1 source, last-confirmed 2026-06-11.
- The same context-engineering source distinguishes who loads context: the LLM can lazy-load skills/tools, a human can invoke slash commands, and agent software can deterministically trigger hooks. Source: `raw/2026-06-11-web-martin-fowler-context-engineering-for-coding-agents.md`. confidence: 1 source, last-confirmed 2026-06-11.
- Fowler/Thoughtworks defines an outer coding-agent harness as feedforward guides plus feedback sensors; computational controls such as linters/tests/type checks are cheap and deterministic, while inferential controls such as AI review are slower, costlier, and probabilistic. Source: `raw/2026-06-11-web-martin-fowler-harness-engineering-for-coding-agent-users.md`. confidence: 1 source, last-confirmed 2026-06-11.
- Google I/O 2026 announced Antigravity 2.0, Antigravity CLI, Managed Agents in the Gemini API, and Antigravity SDK; Google positions these as agent harness surfaces with subagents, terminal sandboxing, credential masking, hardened Git policies, remote sandboxes, and self-hostable agent control. Source: `raw/2026-06-11-web-google-developers-blog-all-the-news-from-the-google-i-o-2026-developer-keynote.md`. confidence: 1 vendor source, last-confirmed 2026-06-11.
- OpenAI describes internal Codex deployment controls as managed configuration, sandbox write/network boundaries, approval policy, auto-review for some boundary-crossing actions, network allowlists, OS keyring credential storage, enterprise workspace pinning, command allow/block rules, and OpenTelemetry/compliance logs. Source: `raw/2026-06-11-web-openai-running-codex-safely-at-openai.md`. confidence: 1 official OpenAI source, last-confirmed 2026-06-11.

### Typed entities
- concept: context engineering
- concept: outer coding-agent harness
- control: feedforward guide
- control: feedback sensor
- control type: computational control
- control type: inferential control
- product: Google Antigravity 2.0
- CLI: Antigravity CLI
- SDK: Antigravity SDK
- feature: Gemini API Managed Agents
- product: OpenAI Codex
- control: managed network policy
- control: auto-review mode
- standard: OpenTelemetry

### Explicit relationships
- Context engineering uses rules, skills, MCP servers, subagents, hooks, and workspace files to shape model behavior.
- Outer harnesses use feedforward controls to steer agents before action and feedback sensors to let agents self-correct after action.
- Computational sensors complement inferential review because deterministic checks can run earlier and more often.
- Google Antigravity Managed Agents use remote sandboxing and harness provisioning to reduce local infrastructure setup.
- Codex safety depends-on sandbox policy, approval policy, network policy, credential custody, and agent-native telemetry, not prompt instructions alone.

### HoneyDrunk implications
- Keep OpenClaw/Honeyclaw context small and task-scoped: always-on AGENTS guidance, lazy-loaded skills, profile-specific tools, and deterministic hooks should be separate levers.
- Improve repeated agent failures by adding either a guide or a sensor; do not rely on humans remembering to re-explain recurring constraints.
- For coding agents, log policy decisions and tool actions in addition to process/file changes so security review can explain agent intent.

### Quality notes
- Fowler/Thoughtworks sources are practice guidance. Google and OpenAI sources are vendor/platform-authored. Promoted claims are durable harness patterns, not procurement decisions.

## 2026-06-14 compile additions: Agent Substrate, Colab CLI, Foundry, and domain-specific tool boundaries

### Source-backed claims
- Solo.io describes Agent Substrate as a Kubernetes-adjacent control layer that schedules, suspends, snapshots, and resumes agent actors inside pre-provisioned worker pods, avoiding Kubernetes API writes in the hot path for agent deploy/suspend/resume operations. Source: `raw/2026-06-14-rss-solo-io-agent-substrate-can-power-agents-on-kubernetes-with-kagent-sol.md`. confidence: 1 vendor/community source, last-confirmed 2026-06-14.
- Solo.io reports kagent can run OpenClaw-style harnesses on Agent Substrate, with agent workers isolated through gVisor or Firecracker and network traffic routed through agentgateway for future fine-grained ingress/egress controls and credential injection. Source: `raw/2026-06-14-rss-solo-io-agent-substrate-can-power-agents-on-kubernetes-with-kagent-sol.md`. confidence: 1 source, last-confirmed 2026-06-14.

superseded-by: [qualified current scope](#resolution-2026-11-19-kagent-scope); timestamp: 2026-11-19T07:32:28-05:00; reason: The November 10 first-party 1.0 announcement describes ingress/egress policy and credential injection as release capabilities. Supersedes future-only availability, not the historical isolation-backend list or local-validation requirement.
- Google Colab CLI exposes remote Colab runtimes from a local terminal, including GPU provisioning, package installation, remote script execution, notebook logs, download, REPL/console use, and cleanup; Google explicitly frames it as usable by terminal-based agents. Source: `raw/2026-06-14-web-google-developers-blog-introducing-the-google-colab-cli-google-develop.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-14.
- InfoQ's Microsoft Foundry Build recap says hosted agents provide managed sandboxed sessions with state, filesystem access, Responses API, invocations protocol, and scheduled routines for long-running or recurring agents such as overnight triage and daily reporting. Source: `raw/2026-06-14-web-infoq-microsoft-foundry-adds-runtime-tooling-and-governance-for-produc.md`. confidence: 1 secondary article summarizing Microsoft sources, last-confirmed 2026-06-14.
- Foundry Toolboxes are described as managed endpoints for tools, skills, MCP clients, and enterprise integrations, with runtime tool search intended to expose a small relevant set of tools instead of dumping every possible tool into context. Source: `raw/2026-06-14-web-infoq-microsoft-foundry-adds-runtime-tooling-and-governance-for-produc.md`. confidence: 1 secondary source, last-confirmed 2026-06-14.
- Thoughtworks argues MCP is valuable for local assistant adoption and rapid experimentation, but raw upstream MCP schemas directly injected into an enterprise agent's prompt create a conformist integration pattern; production agents should expose domain-specific tools that act as code-enforced anti-corruption layers. Source: `raw/2026-06-14-web-thoughtworks-your-agent-skill-is-not-an-anti-corruption-layer-thoughtw.md`. confidence: 1 Thoughtworks architecture source, last-confirmed 2026-06-14.
- The same Thoughtworks source says prompt-based "skills" are not reliable architectural boundaries at scale; agent interfaces should be explicitly designed, validated, versioned, and translated in code when reliability becomes the bottleneck. Source: `raw/2026-06-14-web-thoughtworks-your-agent-skill-is-not-an-anti-corruption-layer-thoughtw.md`. confidence: 1 source, last-confirmed 2026-06-14.

### Typed entities
- project: Agent Substrate
- project: kagent
- project: agentgateway
- isolation type: gVisor
- isolation type: Firecracker microVM
- resource: WorkerPool
- resource: ActorTemplate
- CLI: Google Colab CLI
- file: `COLAB_SKILL.md`
- platform: Microsoft Foundry hosted agents
- feature: Foundry routines
- feature: Foundry Toolboxes
- concept: domain-specific tool
- concept: anti-corruption layer
- concept: conformist pattern
- concept: bounded context

### Explicit relationships
- Agent Substrate complements Kubernetes by handling high-churn agent actor lifecycle outside the Kubernetes API hot path.
- kagent uses Agent Substrate to run harnesses as schedulable actors instead of one long-running pod per agent.
- agentgateway complements sandbox isolation by mediating network traffic and credential injection outside the agent runtime.
- Colab CLI exposes remote GPU runtimes as terminal commands, making cloud compute available to agents without bespoke cloud provisioning code.
- Foundry hosted agents and routines use managed state/filesystem/runtime surfaces to turn recurring agent work into platform jobs.
- Tool search and curated toolboxes reduce context bloat by selecting task-relevant tools at runtime.
- Domain-specific tools act as an anti-corruption layer by translating the agent's ubiquitous language into upstream system schemas in code.
- Prompt skills complement domain tools for exploration, but do not supersede typed validation and explicit interface versioning for production agents.

### HoneyDrunk implications
- Treat Agent Substrate/kagent as a watchlist path for hosted OpenClaw/Honeyclaw only after testing startup/resume time, storage snapshots, network policy, credential injection, and Windows/local fallback.
- Colab CLI is useful for ad hoc GPU/offload experiments, but any unattended Honeyclaw use needs budget caps, cleanup guarantees, artifact capture, and secret handling.
- Keep HoneyDrunk agent tools small and domain-specific. For example, expose "create work item" or "summarize run receipt" rather than dumping raw Jira/GitHub/registry schemas into every agent prompt.
- Use MCP as a protocol where it fits, but put code-enforced translation and validation at the boundary before production rollout.
- For scheduled agent jobs, prefer durable platform/workflow state over in-chat instructions or transient session state.

### Quality notes
- Solo.io, Google, and Foundry claims are platform/vendor signals. Thoughtworks is architecture guidance. All need local validation before changing HoneyDrunk runtime architecture.

## 2026-06-17 compile additions: managed agents, dynamic selection, and production RAG harnesses

### Source-backed claims
- Anthropic's Managed Agents architecture decouples the session log, harness, and sandbox into separate interfaces, so a failed harness can restart from a durable event log and a failed sandbox can be reprovisioned as a tool-call failure instead of being nursed as a stateful container. Source: `raw/2026-06-17-web-anthropic-com-scaling-managed-agents-decoupling-the-brain-from-the-hands.md`. confidence: 1 Anthropic engineering source, last-confirmed 2026-06-17.
- Anthropic reports that moving the "brain" out of the sandbox lowered time-to-first-token because sessions can begin inference before provisioning a container, and containers are created only when the agent needs a hand to execute code or tools. Source: `raw/2026-06-17-web-anthropic-com-scaling-managed-agents-decoupling-the-brain-from-the-hands.md`. confidence: 1 source, last-confirmed 2026-06-17.
- Microsoft Agent Framework solution guidance describes a custom multi-agent automation architecture with App Service as front end, Container Apps as orchestrator compute, Foundry-hosted models/tools, Cosmos DB for plan/history persistence, and GitHub/ACR for container delivery. Source: `raw/2026-06-17-web-learn-microsoft-com-build-a-multiple-agent-workflow-automation-solution-by-using-microsoft-agent-frame.md`. confidence: 1 Microsoft Architecture Center source, last-confirmed 2026-06-17.
- Microsoft's dynamic agents-at-scale pattern uses AI Search as a semantic cache of sample agent utterances, direct-invokes a single high-confidence agent when possible, and falls back to LLM selection over a shortlist when confidence is lower or multiple agents remain. Source: `raw/2026-06-17-web-learn-microsoft-com-dynamic-ai-agents-at-scale-pattern-azure-architecture-center.md`. confidence: 1 Microsoft Architecture Center source, last-confirmed 2026-06-17.
- The same dynamic-agent pattern requires gated agent onboarding: unique names/descriptions, at least several representative utterances per capability, temporary cache evaluation, golden datasets, semantic-cache regression checks, end-to-end evaluation, and benchmark updates before production promotion. Source: `raw/2026-06-17-web-learn-microsoft-com-dynamic-ai-agents-at-scale-pattern-azure-architecture-center.md`. confidence: 1 source, last-confirmed 2026-06-17.
- Fowler/Thoughtworks' Bayer PRINCE case study shows production agentic RAG as a staged harness: clarify intent, think/plan, research with RAG and Text-to-SQL, reflect on data sufficiency, write cited answers, persist LangGraph state, retry failed nodes, fall back across models, and run both dataset and live-traffic evaluations. Source: `raw/2026-06-17-web-martinfowler-com-building-reliable-agentic-ai-systems.md`. confidence: 1 case-study/practice source, last-confirmed 2026-06-17.
- The PRINCE case argues that larger context windows do not remove the need for context discipline; each stage should receive the context it needs rather than one monolithic prompt containing all available information. Source: `raw/2026-06-17-web-martinfowler-com-building-reliable-agentic-ai-systems.md`. confidence: 1 source, last-confirmed 2026-06-17.

### Typed entities
- product: Claude Managed Agents
- concept: session log
- concept: harness/sandbox decoupling
- interface: `execute(name, input) -> string`
- service: Microsoft Agent Framework
- service: Microsoft Foundry
- platform: Azure Container Apps
- database: Azure Cosmos DB
- service: Azure AI Search
- pattern: semantic cache agent selector
- artifact: golden dataset
- system: Bayer PRINCE
- framework: LangGraph
- pattern: Agentic RAG
- pattern: Text-to-SQL
- tool: Langfuse
- framework: RAGAS

### Explicit relationships
- Managed Agents use durable session logs to decouple recovery from harness process lifetime.
- Sandboxes are hands that expose execution through tool-like interfaces; they do not need to share state or credentials with the brain.
- Dynamic agent selection uses semantic cache retrieval to reduce LLM routing cost and context bloat.
- Agent onboarding depends-on representative utterances and regression evaluation because a new agent can degrade selection quality for existing agents.
- PRINCE uses process reflection, data reflection, and writer/draft reflection as separate loops rather than one generic self-critique step.
- Context engineering complements harness engineering: context routing shapes what each model sees, while harness controls state, retries, tools, observability, and recovery.

### HoneyDrunk implications
- For OpenClaw/Honeyclaw, treat session history as a durable queryable object distinct from the active context window and the execution sandbox.
- Do not scale to many always-visible agents. Build a small agent catalog, sample utterances, and a golden dataset before trying dynamic routing.
- For Lore/RAG work, separate retrieval, sufficiency review, and final synthesis so citations and failure points are auditable.
- Prefer recoverable workflow nodes and explicit retry/fallback boundaries over one long autonomous loop.

### Quality notes
- Anthropic and Microsoft sources are platform-authored; PRINCE is a strong case study but domain-specific and regulated. No private data or credentials were copied.

## 2026-06-18 compile additions: harness layers, diagnostics subagents, and semantic tool setup

### Source-backed claims
- The System Design Newsletter frames an agent harness around the model/tool loop, state split between context window and external stores, multi-agent patterns such as planner/executor, router/specialist, and map-reduce, and operational layers for configuration, capability, orchestration, guardrails, and observability. Source: `raw/2026-06-18-web-newsletter-systemdesign-one-30-core-agentic-engineering-concepts-expla.md`. confidence: 1 explanatory newsletter source, last-confirmed 2026-06-18.
- Greptile's TREX architecture uses an orchestrator reviewer agent that scopes one execution subagent per issue, with subagents running in disposable sandbox environments and returning evidence artifacts to the main review. Source: `raw/2026-06-18-web-greptile-com-building-trex-code-execution-and-artifact-generation-for-.md`. confidence: 1 vendor engineering source, last-confirmed 2026-06-18.
- AWS DevOps Agent custom MCP diagnostics follows a collect/status/errors/search/correlate/read/summarize workflow where structured node-diagnostic tools feed the agent's investigation loop. Source: `raw/2026-06-18-web-aws-amazon-com-diagnose-eks-node-issues-faster-with-aws-devops-agent-a.md`. confidence: 1 AWS DevOps Blog source, last-confirmed 2026-06-18.
- GitHub's LSP Setup skill is a reusable workflow that detects language/OS, installs an LSP server, writes/merges JSON configuration, verifies the binary, and enables semantic code intelligence for Copilot CLI. Source: `raw/2026-06-18-web-github-blog-give-github-copilot-cli-real-code-intelligence-with-langua.md`. confidence: 1 GitHub Blog source, last-confirmed 2026-06-18.

### Typed entities
- concept: agent loop
- concept: context window
- pattern: planner/executor
- pattern: router/specialist
- pattern: map-reduce agent review
- system: Greptile TREX
- service: AWS DevOps Agent
- workflow: collect/status/errors/search/correlate/read/summarize
- skill: LSP Setup
- config file: `lsp-config.json`

### Explicit relationships
- Agent harnesses depend-on tool-call validation, state management, permissions, sandboxing, logging, and replayable evidence.
- Issue-scoped execution subagents complement orchestrator review by limiting context and making runtime checks parallelizable.
- Diagnostic MCP tools complement incident agents when outputs are structured and composable across investigation steps.
- Reusable setup skills complement project config by activating task-specific capabilities only when needed.

### HoneyDrunk implications
- Keep OpenClaw/Honeyclaw harness documentation separated into always-on rules, task skills, tool catalogs, guardrails, and observability rather than one growing prompt.
- Use issue-scoped subagents for evidence collection only when the parent agent can merge results and the sandbox boundary is explicit.
- Add replay/log requirements before increasing automated diagnostics or review fan-out.

### Quality notes
- Sources are explanatory/vendor-authored. They reinforce harness design patterns but require local measurement for throughput, reliability, and review quality.

## 2026-06-20 compile additions: eve, server-side tools, and cloud-native harness shape

### Source-backed claims
- Vercel introduced eve as an open-source filesystem-first TypeScript agent framework where an agent is a directory of files for `agent.ts`, `instructions.md`, tools, skills, subagents, channels, schedules, and connections; the framework supplies durable execution, sandboxes, approvals, subagents, tracing, evals, channels, and schedules. Source: `raw/2026-06-20-web-vercel-introducing-eve-12-minute-read.md`. confidence: 1 Vercel product source, last-confirmed 2026-06-20.
- eve's production model reinforces several harness primitives: checkpointed durable sessions, isolated agent sandboxes, per-action approval rules, MCP/OpenAPI connection files, multi-channel adapters, OpenTelemetry spans for model/tool/sandbox activity, CI-runnable evals, and preview/rollback through normal Git/Vercel deployment. Source: `raw/2026-06-20-web-vercel-introducing-eve-12-minute-read.md`. confidence: 1 source, last-confirmed 2026-06-20.
- DigitalOcean Inference Engine Server-Side Tools public preview lets inference requests call web search/fetch, DigitalOcean Knowledge Bases, MCP servers, and supported Anthropic/OpenAI-style tools such as bash, text editor, computer use, function calling, apply patch, and local shell without separate customer-operated tool infrastructure. Source: `raw/2026-06-20-web-digitalocean-server-side-tools-are-now-available-for-digitalocean-infe.md`. confidence: 1 DigitalOcean product source, last-confirmed 2026-06-20.
- CNCF/Orange Innovation reinforces that production agent harnesses can be operated as cloud-native workloads: agent configuration as CRDs in Git, A2A trace propagation, policy-as-code gates, metrics/logs/flows, and capacity controls around event prefiltering. Source: `raw/2026-06-20-web-cncf-why-cloud-native-belongs-at-the-heart-of-agentic-ai-lessons-from-.md`; page: [[multi-agent-architectures]]. confidence: 1 source, last-confirmed 2026-06-20.

### Typed entities
- framework: Vercel eve
- package: `eve`
- file: `agent/agent.ts`
- file: `agent/instructions.md`
- directory: `agent/tools/`
- directory: `agent/skills/`
- directory: `agent/subagents/`
- directory: `agent/channels/`
- directory: `agent/schedules/`
- control: durable execution
- control: human-in-the-loop approval
- control: sandbox adapter
- platform: DigitalOcean Inference Engine
- feature: Server-Side Tools
- tool category: Web Search / Web Fetch
- product: DigitalOcean Knowledge Bases

### Explicit relationships
- Filesystem-first agent frameworks use directory structure to make capabilities reviewable as code.
- Durable sessions depend-on checkpointed workflow state so agents can pause, survive deploys/crashes, and resume.
- Server-side tool hosting can reduce customer plumbing but concentrates trust in the inference provider's tool execution, credential, logging, and sandbox model.
- OpenTelemetry spans complement run receipts by making model calls, tool calls, sandbox commands, and retries replayable.

### HoneyDrunk implications
- For HoneyDrunk agent framework design, prefer repo-visible files for prompts, tools, skills, channels, schedules, evals, and connections over dashboard-only configuration.
- Treat provider-hosted server-side tools as high-trust runtime components; evaluate logs, egress, token custody, sandbox isolation, and disable/approval controls before using them with private repos.
- Use eve as a framework-shape reference even if HoneyDrunk keeps OpenClaw/Honeyclaw on a different runtime.

### Quality notes
- Vercel and DigitalOcean are product sources. Claims are useful architecture signals, but local feasibility depends on package maturity, hosting terms, Windows/dev ergonomics, cost, and security controls.

## 2026-06-21 compile additions: agent memory, OpenClaw anatomy, and SDK harness shape

### Source-backed claims
- Elastic describes a persistent multi-tenant agent-memory layer on Elasticsearch using three indices, hybrid retrieval with reciprocal rank fusion and reranking, supersession, decay, and document-level security; the source reports R@10 of 0.89 across 168 questions and zero tenant leaks in its test setup. Source: `raw/2026-06-21-web-elastic-agent-memory-on-elasticsearch-hybrid-retrieval-and-dls-elastic.md`. confidence: 1 vendor engineering source, last-confirmed 2026-06-21.
- Thoughtworks frames organizational memory for agents as an "agent unconscious": implicit organizational context, prior decisions, naming, and patterns must be intentionally embedded into agent systems rather than assumed to transfer through prompts alone. Source: `raw/2026-06-21-web-thoughtworks-the-agent-unconscious-embedding-organizational-memory-in-.md`. confidence: 1 practice source, last-confirmed 2026-06-21.
- OpenAI's Agents SDK evolution source reinforces the harness pattern around controlled sandbox environments where agents can inspect files, run commands, edit code, and work on long-horizon tasks. Source: `raw/2026-06-21-web-openai-the-next-evolution-of-the-agents-sdk.md`. confidence: 1 OpenAI product source, last-confirmed 2026-06-21.
- The System Design Newsletter's OpenClaw article describes OpenClaw as an autonomous local-machine agent that connects to messaging apps and performs tasks rather than only drafting text; treat this as secondary explanatory coverage until primary OpenClaw docs are captured. Source: `raw/2026-06-21-web-system-design-newsletter-the-anatomy-of-openclaw.md`. confidence: 1 explanatory newsletter source, last-confirmed 2026-06-21.
- NVIDIA XR AI positions AR/XR agents around real-time visual and voice interaction, GPU-accelerated services, enterprise data access, and tool integration for glasses/headsets. Source: `raw/2026-06-21-web-nvidia-building-ai-agents-for-ar-glasses-and-xr-devices-with-nvidia-xr.md`. confidence: 1 vendor developer source, last-confirmed 2026-06-21.

### Typed entities
- product: Elasticsearch
- concept: persistent agent memory
- concept: hybrid retrieval
- concept: reciprocal rank fusion / RRF
- concept: document-level security / DLS
- concept: supersession
- concept: memory decay
- concept: organizational memory
- product/framework: OpenAI Agents SDK
- product/tool: OpenClaw
- platform: NVIDIA XR AI
- device class: AR glasses / XR headset

### Explicit relationships
- Agent memory depends-on retrieval quality, tenant isolation, supersession, decay, and security trimming, not only vector search.
- Organizational memory complements explicit instructions because agents need durable context about decisions, conventions, and working patterns.
- Agent SDKs and OpenClaw-style harnesses depend-on sandboxed execution, tool permissioning, and stateful task orchestration.
- XR agents add real-time vision, voice, and device-context constraints to the normal model/tool loop.

### HoneyDrunk implications
- For Lore/OpenClaw memory work, evaluate hybrid retrieval, security trimming, supersession, and decay together; retrieval recall without tenant/data isolation is incomplete.
- Keep organizational conventions in repo-visible, cited artifacts where possible so agents can retrieve them as evidence rather than relying on transient chat memory.
- Treat OpenClaw secondary explainers as discovery sources; prefer primary docs or local behavior before changing runner architecture.
- For XR or companion-device experiments, require latency, privacy, recording, and tool-action policies before exposing HoneyDrunk workflows.

### Quality notes
- Elastic, OpenAI, and NVIDIA are vendor sources. Thoughtworks is practice guidance. The OpenClaw article is secondary/explanatory and should be verified against primary project material.

## 2026-06-22 compile additions: incident agents, agent-native apps, memory, and workflow hooks

### Source-backed claims
- AWS DevOps Agent is now positioned as a production incident agent for triage, investigation, prevention, mitigation planning, and report generation across AWS, multicloud, and on-premises contexts. The Datadog MCP Server GA signal reinforces that incident agents need governed observability tools for logs, metrics, traces, dashboards, monitors, incidents, APM, security scanning, database monitoring, and CI/CD. Source: `raw/2026-06-22-rss-aws-amazon-com-production-ready-autonomous-incident-resolution-with-aw.md`. confidence: 1 AWS product source, last-confirmed 2026-06-22.
- Cloudflare Temporary Accounts let agents run `wrangler deploy --temporary`, receive a short-lived account and API token, deploy a Worker without a prior signup flow, and claim or expire the account after about one hour. Source: `raw/2026-06-22-rss-blog-cloudflare-com-temporary-cloudflare-accounts-for-ai-agents.md`. confidence: 1 Cloudflare product source, last-confirmed 2026-06-22.
- Builder.io's Agent-Native framework uses one shared `defineAction` abstraction to expose actions to UI, HTTP, MCP, A2A, CLI, and agents, with SQL-backed state, identity, tools, skills, jobs, observability, and UI surfaces. Source: `raw/2026-06-22-rss-github-com-agent-native.md`. confidence: 1 project/repository source, last-confirmed 2026-06-22.
- Perplexity Brain describes self-improving agent memory that stores corrections, sources, and work history, builds a context graph, links entries back to sources, and performs overnight review; reported benchmark gains should be treated as vendor-reported Research Preview evidence. Source: `raw/2026-06-22-rss-perplexity-ai-self-improving-memory-for-agents.md`; page: [[llm-wiki-and-knowledge-formats]]. confidence: 1 vendor product source, last-confirmed 2026-06-22.
- Zarar's agent-hooks source argues that guardrails should run in the agent workflow itself, such as `PreToolUse` hooks that block edits and `Stop` hooks that refuse session completion until required tests pass; prompt instructions alone do not enforce behavior. Source: `raw/2026-06-22-rss-zarar-dev-do-not-rely-on-instructions-use-agent-hooks-to-enforce-guard.md`; page: [[ai-coding-agent-security]]. confidence: 1 practitioner source, last-confirmed 2026-06-22.
- n8n's LLM routing source frames model routing as harness infrastructure for selecting models by task, cost, quality, provider health, user tier, fallback behavior, and observability rather than static provider selection. Source: `raw/2026-06-22-rss-blog-n8n-io-llm-routing-from-strategy-selection-to-production-architec.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 product/practice source, last-confirmed 2026-06-22.

### Typed entities
- service: AWS DevOps Agent
- service: Datadog MCP Server
- platform: Agent Spaces
- product: Cloudflare Temporary Accounts
- command: `wrangler deploy --temporary`
- framework: Agent-Native
- API: `defineAction`
- protocol: Model Context Protocol / MCP
- protocol: Agent2Agent / A2A
- product: Perplexity Brain
- concept: self-improving agent memory
- concept: context graph
- control: `PreToolUse` hook
- control: `Stop` hook
- pattern: LLM routing
- product: n8n

### Explicit relationships
- Incident-response agents depend-on structured observability tools, scoped runtime authority, audit logs, and human-reviewable mitigation plans.
- Temporary cloud accounts complement agent deploy/verify loops by giving agents disposable infrastructure, but they depend-on expiry, claim, quota, and audit controls.
- Agent-native apps use shared action definitions to reduce drift between UI commands, API endpoints, MCP tools, A2A methods, CLI commands, and agent skills.
- Self-improving memory complements Lore-style wiki compilation when source links, corrections, supersession, and review cadence remain explicit.
- Agent hooks complement prompts by enforcing policy at tool-call and session-lifecycle boundaries.
- LLM routing depends-on telemetry and evaluation data; routing without quality/cost feedback is only provider indirection.

### HoneyDrunk implications
- Treat incident agents as operators that need bounded tool profiles, run receipts, approval gates, and post-incident reports before allowing unattended remediation.
- Temporary account deployment is attractive for preview apps and agent QA, but HoneyDrunk should define allowed resources, expiry behavior, billing limits, and cleanup evidence before using it broadly.
- For internal agent apps, prefer one typed action contract that can be exposed through UI, API, CLI, MCP, or A2A instead of parallel implementations.
- For OpenClaw/Honeyclaw, promote repeated "always do this" instructions into hooks or deterministic gates when the runtime supports it.
- Start model routing only where there is a measured cost, latency, reliability, or quality problem; routing logic should emit model choice, fallback cause, latency, token cost, and outcome.

### Quality notes
- AWS, Cloudflare, Perplexity, and n8n are vendor/product sources; Builder.io is a project source; Zarar is practitioner guidance. Claims are useful architecture signals but need local validation before changing production harnesses.

## 2026-06-23 compile additions: knowledge agents, orchestration APIs, and multi-session harnesses

### Source-backed claims
- Wang's "Knowledge Agents" source argues that domain-specific knowledge injection, multi-pass retrieval, and curated concept/thesis documents can let smaller or cheaper models match larger model outputs on specialized tasks; this is a practitioner/self-reported harness pattern, not an audited benchmark. Source: `raw/2026-06-23-rss-tldr-ai-knowledge-agents-beat-frontier-models-with-better-structure-18.md`. confidence: 1 practitioner source, last-confirmed 2026-06-23.
- The same source distinguishes parametric model knowledge from context-injected domain knowledge and frames the core challenge as retrieving the right specialized context without drowning the model. Source: `raw/2026-06-23-rss-tldr-ai-knowledge-agents-beat-frontier-models-with-better-structure-18.md`; page: [[llm-wiki-and-knowledge-formats]]. confidence: 1 source, last-confirmed 2026-06-23.
- Sakana's Fugu thread frames an orchestration model as a single OpenAI-compatible API that internally selects, delegates, verifies, and synthesizes across an agent/model pool; claims about matching Fable/Mythos and benchmark performance are vendor social-source claims needing primary blog/paper capture. Source: `raw/2026-06-23-rss-tldr-ai-sakana-fugu-3-minute-read.md`. confidence: 1 vendor social-thread source, last-confirmed 2026-06-23.
- The Jcode repository describes a coding-agent harness optimized for multi-session workflows, low resource usage, embedded session/memory retrieval, side panels/widgets, swarm messaging, MCP config, provider switching, and resuming Codex/Claude/OpenCode sessions. Source: `raw/2026-06-23-rss-tldr-devops-jcode-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-06-23.
- The codebase-memory-mcp repository describes a local tree-sitter/LSP-backed code knowledge graph exposed through MCP tools, with claimed fast indexing, structural queries, cross-service graphing, local processing, and signed/static binaries. Source: `raw/2026-06-23-rss-tldr-devops-codebase-memory-mcp-github-repo.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 project README source, last-confirmed 2026-06-23.

### Typed entities
- pattern: knowledge agent
- concept: parametric knowledge
- concept: context-injected knowledge
- concept: multi-pass retrieval
- product/model: Sakana Fugu
- pattern: orchestration model
- API style: OpenAI-compatible API
- tool/harness: Jcode
- tool/server: codebase-memory-mcp
- parser/runtime: tree-sitter
- protocol: MCP
- concept: agent swarm

### Explicit relationships
- Knowledge agents complement LLMs by supplying curated, task-relevant context and retrieval policy around the model.
- Orchestration models hide multi-agent delegation behind one endpoint, but depend-on transparent evals, data compliance controls, and failure reporting before operational use.
- Multi-session harnesses depend-on memory retrieval, conflict detection, messaging, session resume, and resource isolation.
- Codebase graph MCP tools complement grep/file reads by answering structural code questions with less token spend, but they increase local tool trust and installation risk.

### HoneyDrunk implications
- Lore itself is a knowledge-agent substrate: keep raw/source citations, concept pages, topic indexes, and run summaries structured enough for retrieval agents to use directly.
- For agent harness evaluation, measure cost, latency, memory use, session resume reliability, dirty-worktree behavior, tool provenance, and source citations rather than only model quality.
- Treat new MCP/code-indexing tools as code-execution-capable dependencies: verify signatures/checksums, license, update path, config writes, and network behavior before use in HoneyDrunk repos.

### Quality notes
- Knowledge Agents is practitioner/self-reported. Fugu is captured through ThreadReader/X and should be followed with the primary Sakana blog/paper before promoting benchmark claims. Jcode and codebase-memory-mcp are project README sources.

## 2026-06-29 and 2026-07-03 compile additions: gated pushes, SDK runtimes, and enterprise autonomy

### Source-backed claims
- The `no-mistakes` project places a local Git proxy in front of the real remote; pushes to the gate run an isolated worktree pipeline for review, tests, docs, lint, push, PR, CI, and safe auto-fixes before forwarding to the configured target. Source: `raw/2026-06-29-rss-tldr-devops-no-mistakes-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-06-29.
- The System Design Newsletter Claude-folder source maps Claude Code project/user instructions, permissions, reusable commands, and session context into a persistent `.claude` control surface, but the capture is partly promotional and should be treated as practitioner guidance. Source: `raw/2026-06-29-rss-system-design-newsletter-you-won-t-use-claude-the-same-way-after-under.md`. confidence: 1 newsletter/practitioner source, last-confirmed 2026-06-29.
- Vercel AI SDK 7 adds agent runtime primitives including reasoning controls, typed tool context, runtime context, provider file and skill uploads, MCP Apps, terminal UI, tool approvals, durable `WorkflowAgent`, sandboxing, timeouts, telemetry, real-time voice, and video support. Source: `raw/2026-06-29-rss-tldr-ai-vercel-launches-ai-sdk-7-with-enhanced-stream-and-tool-orchest.md`. confidence: 1 Vercel product source, last-confirmed 2026-06-29.
- Thoughtworks frames autonomous AI readiness as an architecture and operating-model problem: enforcement, identity, permissions, observability, cost controls, data provenance, and human escalation must live in the runtime instead of being bolted on after successful pilots. Source: `raw/2026-07-03-web-thoughtworks-autonomous-ai-is-here-but-are-enterprises-ready.md`. confidence: 1 Thoughtworks practice source, last-confirmed 2026-07-03.

### Typed entities
- tool: `no-mistakes`
- concept: local git proxy
- artifact: disposable worktree
- directory: `.claude`
- SDK: Vercel AI SDK 7
- class/concept: `WorkflowAgent`
- control: tool approval
- control: typed tool context
- concept: autonomous AI runtime

### Explicit relationships
- Gated-push tools complement commit/PR policy by moving review, test, and CI checks before the real push target.
- Persistent agent instruction folders complement repo documentation when they encode durable behavior, but they do not supersede repo-local policy such as `AGENTS.md`.
- AI SDK 7 turns model calls into a fuller agent harness by adding approval, durability, context, files, skills, MCP Apps, and telemetry around the model.
- Enterprise autonomous AI depends-on runtime enforcement and operating-model ownership; prompts alone do not provide governance.

### HoneyDrunk implications
- `no-mistakes` is a useful pattern to watch, but HoneyDrunk already has explicit pre-publish rules; do not insert another push gate without checking branch, PR, and Grid review interactions.
- Keep durable agent rules in repo-visible files when they affect shared work; user-level agent folders are useful but should not be the only source of truth.
- For agent SDK adoption, require explicit approval semantics, timeout policy, telemetry, tool context isolation, and sandbox behavior before letting agents perform mutating actions.
- Treat autonomous-agent pilots as incomplete unless they include owner, identity, permission, audit, cost, and rollback design.

### Quality notes
- Project README, vendor, newsletter, and practice sources were treated as scouting evidence. No credentials, local personal settings, or executable install commands were copied into recommendations.

## 2026-07-04 compile additions: executable skills, full-stack agents, and deterministic workflow runtimes

### Source-backed claims
- SGLang's agent-assisted development writeup frames skills as executable engineering procedures with preflight checks, benchmark/profile commands, hard failure gates, artifact contracts, reproduction commands, and review requirements rather than prompt tips. Source: `raw/2026-07-04-web-agent-assisted-sglang-development-an-initial-exploration.md`. confidence: 1 project/team source, last-confirmed 2026-07-04.
- The SGLang source says long-running performance work needs fixed workloads, fair baseline search, profile evidence, failed-attempt tracking, accuracy checks, and artifact manifests before code changes are considered production-ready. Source: `raw/2026-07-04-web-agent-assisted-sglang-development-an-initial-exploration.md`. confidence: 1 source, last-confirmed 2026-07-04.
- Google Genkit Agents API packages conversational app plumbing around one agent interface, including server-managed or client-managed state, snapshots, streaming state/artifacts, interruptible tools, detach/poll/abort long tasks, remote agents, and subagent delegation. Source: `raw/2026-07-04-web-build-agentic-full-stack-apps-with-genkit.md`; page: [[google-agent-platform-and-gemini-api-2026]]. confidence: 1 Google Developers source, last-confirmed 2026-07-04.
- Google ADK 2.0 reinforces the workflow-runtime pattern: deterministic graph or dynamic workflow execution should own known business routing, while LLM nodes handle only ambiguous reasoning steps. Source: `raw/2026-07-04-web-why-we-built-adk-2-0.md`; page: [[google-agent-platform-and-gemini-api-2026]]. confidence: 1 Google Developers source, last-confirmed 2026-07-04.
- IBM ContextForge is an open-source MCP gateway/registry/proxy that federates MCP, A2A, REST, and gRPC APIs with governance, discovery, observability, authentication, rate limiting, plugins, Admin UI, and OpenTelemetry tracing. Source: `raw/2026-07-04-web-contextforge.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 project README source, last-confirmed 2026-07-04.

### Typed entities
- project/framework: SGLang
- artifact type: `SKILL.md`
- workflow: SGLang SOTA Performance Loop
- workflow: KDA-Pilot
- framework: Google Genkit Agents API
- framework: Google ADK 2.0
- pattern: deterministic workflow runtime
- platform/tool: IBM ContextForge
- protocol: MCP
- protocol: A2A
- protocol/interface: gRPC-to-MCP translation
- control: interruptible tool
- artifact: snapshot
- artifact: artifact manifest

### Explicit relationships
- Executable skills complement agent prompts by turning recurring engineering procedures into preflight, validation, evidence, and delivery contracts.
- Fixed workloads and artifact ledgers prevent performance agents from changing benchmark conditions after seeing results.
- Genkit uses session stores, snapshots, interrupts, and streaming artifacts to make full-stack conversational agents an application primitive.
- ADK 2.0 workflows supersede autonomous model orchestration when step order, error handling, or compliance routing is known in code.
- ContextForge complements MCP profiles by acting as a gateway/registry/proxy layer for federated tool and agent surfaces.

### HoneyDrunk implications
- For OpenClaw/Grid performance or CI loops, write the invariant parts as executable workflow/skill contracts: fixed workload, artifacts, hard stops, review evidence, and cleanup.
- Prefer deterministic workflow code for known HoneyDrunk business processes, with LLM calls isolated to reasoning nodes and guarded by schemas.
- Treat gateway-style MCP aggregation as an infrastructure decision: require auth model, server provenance, per-tool policy, telemetry, and secret-custody review before use.

### Quality notes
- SGLang and IBM sources are project-authored; Google sources are vendor-authored. Claims are useful architecture signals but still need local validation against HoneyDrunk runtime, cost, Windows behavior, and security requirements.

## 2026-07-05 compile additions: autoresearch loops, terminal agent fleets, and Agentic MapReduce

### Source-backed claims
- The Introspection autoresearch source frames production agent improvement as an outer loop where agents study and maintain the primary system using feedback signals, evals, judges, human input, and reusable "agent recipes." Source: `raw/2026-07-05-rss-tldr-ai-autoresearch-the-feedback-loop-behind-self-improving-agents-11.md`; page: [[ai-research-automation-and-recursive-self-improvement]]. confidence: 1 interview/practitioner source, last-confirmed 2026-07-05.
- The same source says early self-improving systems should treat humans as a core signal source rather than trying to automate away tacit organizational knowledge on day one. Source: `raw/2026-07-05-rss-tldr-ai-autoresearch-the-feedback-loop-behind-self-improving-agents-11.md`. confidence: 1 source, last-confirmed 2026-07-05.
- The Herdr repository describes a terminal-native multiplexer for coding-agent fleets with real terminal panes, detached server persistence, workspace/tab/pane organization, state detection for blocked/working/done agents, SSH reattach, integrations for common coding agents, and a local socket API agents can drive. Source: `raw/2026-07-05-rss-tldr-devops-herdr-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-07-05.
- Devin's Agentic MapReduce source argues whole-codebase tasks need deterministic candidate selection, bounded parallel worker shards, and reducer synthesis because search-driven single agents spend too much budget finding work, accumulate context bottlenecks, and lack an explicit coverage boundary. Source: `raw/2026-07-05-web-devin-agentic-mapreduce.md`. confidence: 1 vendor engineering source, last-confirmed 2026-07-05.
- Cognition says Devin Security Swarm uses parallel agents to inspect codebase segments, compose findings into attack paths, reproduce exploitability in sandboxes, and open remediation PRs for review; benchmark recall and cost claims are vendor self-reported. Source: `raw/2026-07-05-web-cognition-introducing-devin-security-swarm.md`; page: [[ai-coding-agent-security]]. confidence: 1 vendor product source, last-confirmed 2026-07-05.

### Typed entities
- company: Introspection
- person: Roland Gavrilescu
- person: Julian Bright
- concept: autoresearch
- concept: agent recipe
- framework: Pi
- tool: Herdr
- concept: agent fleet terminal multiplexer
- pattern: Agentic MapReduce
- product: Devin Security Swarm
- control/artifact: deterministic selector
- artifact: editable threat model

### Explicit relationships
- Autoresearch uses feedback loops, evals, judges, human input, and recipes to maintain and improve an agent system over time.
- Agent recipes complement skills by preserving evals, judges, failures, human expertise, and configuration history behind an agent harness.
- Herdr complements tmux-style persistence by adding agent state awareness and a socket API that agents can use to orchestrate panes and sessions.
- Agentic MapReduce depends-on deterministic selectors for coverage, then uses parallel agents only where reasoning is needed.
- Security Swarm uses Agentic MapReduce to turn whole-codebase security scanning into plan, shard, map, reduce, and runtime-verify stages.

### HoneyDrunk implications
- For OpenClaw/Grid, separate the inner work loop from the outer improvement loop; record which eval, judge, human correction, or failure caused each workflow change.
- Agent fleet UIs are useful only if they reduce supervision ambiguity; require session state, owner, blocked reason, and run receipts before expanding parallel agent counts.
- Use deterministic preselection for whole-repo audits or migrations when completeness matters; an agent saying it searched enough is weaker than a finite candidate queue.
- Treat vendor benchmark claims for security swarms as scouting. HoneyDrunk adoption needs local recall, false-positive, patch-quality, runtime-proof, and cost evidence.

### Quality notes
- Introspection is an interview source, Herdr is a project README, and Cognition/Devin sources are vendor-authored. All are useful harness-shape signals, but claims about reliability, recall, cost, and productivity require local validation.

## 2026-07-06 compile additions: persistent planning files and local MoE coding models

### Source-backed claims
- `planning-with-files` v3.x presents a file-backed planning skill for coding agents that keeps `task_plan.md`, `findings.md`, and `progress.md` on disk, with opt-in autonomous/gated modes, attestation, completion checks, session recovery, and cross-agent install surfaces. Source: `raw/2026-07-06-rss-tldr-devops-planning-with-files-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-07-06.
- The project added `PLANNING_DISABLED=1` to avoid hijacking one-shot or nested agent runs that merely share a working directory with an incomplete plan, a useful reminder that persistent context hooks need explicit opt-out boundaries. Source: `raw/2026-07-06-rss-tldr-devops-planning-with-files-github-repo.md`. confidence: 1 project README/release-note source, last-confirmed 2026-07-06.
- Laguna XS 2.1 is a 33B-A3B MoE coding model with local-serving support across vLLM, SGLang, TensorRT-LLM, Transformers, Ollama, and planned llama.cpp/GGUF support, plus FP8/INT4/NVFP4 checkpoints and DFlash speculators intended to improve throughput. Source: `raw/2026-07-06-rss-tldr-ai-introducing-laguna-xs-2-1-5-minute-read.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 vendor/model release source, last-confirmed 2026-07-06.

### Typed entities
- skill/project: planning-with-files
- file: `task_plan.md`
- file: `findings.md`
- file: `progress.md`
- control: attestation gate
- environment variable: `PLANNING_DISABLED`
- model: Laguna XS 2.1
- serving runtime: vLLM
- serving runtime: SGLang
- serving runtime: NVIDIA TensorRT-LLM
- serving runtime: Ollama
- artifact: DFlash speculator model

### Explicit relationships
- Persistent planning files complement transient todo/context tools by storing execution state outside the model context window.
- Planning hooks depend-on activation, attestation, and opt-out controls; otherwise shared cwd state can interfere with unrelated one-shot agents.
- Local coding models complement agent harness work only when the runtime, quantization, context length, throughput, and evaluation harness match the task.

### HoneyDrunk implications
- For Honeyclaw/OpenClaw long-running tasks, file-backed planning is an attractive pattern, but any hook must avoid surprising scheduled/one-shot jobs and must record when it is active.
- Evaluate local coding models as a runtime swap only after the harness evidence exists: task set, tools, cost, latency, context, and review burden.

### Quality notes
- `planning-with-files` is a project README with extensive self-reporting; review install scripts/hooks before use. Laguna XS 2.1 is vendor-authored and requires local evals before routing decisions.

## 2026-07-07 compile additions: schema-fit harnesses, graph memory, Gas Town, and sandbox kits

### Source-backed claims
- Armin Ronacher reports that Opus 4.8 and Sonnet 5 sometimes added extra invalid fields to Pi's nested edit-tool schema while older Anthropic models did not; strict tool invocation eliminated the observed failures, and the likely lesson is that harness tool schemas interact with provider post-training and hidden tool encodings. Source: `raw/2026-07-07-web-better-models-worse-tools.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 practitioner source, last-confirmed 2026-07-07.
- System Design Newsletter's Omnigraph article argues that shared folders and vector databases do not coordinate multi-agent memory writes, while graph-shaped memory can use typed nodes, edges, branches, commits, merges, policy checks, BM25, vector search, graph traversal, and RRF to coordinate agent memory. Source: `raw/2026-07-07-web-how-to-use-ai-agents-better-than-99-of-people.md`; page: [[llm-wiki-and-knowledge-formats]]. confidence: 1 sponsored/practitioner newsletter source, last-confirmed 2026-07-07.
- Gas Town describes a multi-agent workspace manager for Claude Code, GitHub Copilot, Codex, Gemini, and others, with git-backed hooks for persistent work state, Beads issue tracking, Mayor coordination, worker agents, watchdogs, merge queue, session discovery, and optional telemetry. Source: `raw/2026-07-07-web-gas-town.md`; page: [[multi-agent-architectures]]. confidence: 1 project README source, last-confirmed 2026-07-07.
- Docker's SBX source says Sandbox Kits can package tools, environment variables, credentials, network rules, files, startup commands, and agent memory instructions into reusable sandbox blueprints, with mixin kits extending existing agents and agent kits defining complete agent environments. Source: `raw/2026-07-07-web-why-ai-agents-need-isolation.md`; page: [[ai-coding-agent-security]]. confidence: 1 Docker vendor source, last-confirmed 2026-07-07.
- Martin Fowler's July 6 fragment reports that Future of Software Development retreat participants are now discussing production agentic development, harness engineering, token-cost pressure, architectural quality as agent experience, ADR/task-list workflows, overnight quality checks, and explanatory documentation generated at session end. Source: `raw/2026-07-07-web-fragments-july-6.md`; page: [[ai-assisted-software-practice]]. confidence: 1 practitioner/curator source, last-confirmed 2026-07-07.

### Typed entities
- harness/tool: Pi
- control: strict tool invocation
- product: Omnigraph
- concept: graph-shaped memory
- concept: record-level merge
- tool/system: Gas Town
- work tracker: Beads
- role: Mayor
- role: Polecat
- role: Witness
- control: Docker Sandbox Kit
- concept: harness engineering

### Explicit relationships
- Tool-schema reliability depends-on provider post-training, hidden formatting, strict decoding, and harness repair behavior, not only the human-readable JSON schema.
- Graph memory complements Lore-style wiki pages when multiple agents need typed relationships, branch/merge review, and coordinated writes.
- Gas Town uses git-backed hooks and Beads to persist agent work state outside ephemeral model sessions.
- Sandbox Kits complement sandbox isolation by making approved tools, credentials, domains, files, startup logic, and instructions reusable.
- Harness engineering and architecture quality reinforce each other because agents rely on code structure, names, modularity, tests, and persistent design records to operate cheaply.

### HoneyDrunk implications
- Prefer harnesses that expose strict schemas, audit failed tool calls, and can prove whether malformed tool calls were repaired or rejected.
- Keep Lore's flat-file graph-ready schema moving toward typed entities and explicit relationships before adopting heavier memory infrastructure.
- Treat Gas Town as a candidate orchestration surface only after repository/license/security review, Windows/WSL ergonomics, hook behavior, and merge-queue interactions are inspected.
- For long-running agent work, preserve ADRs, task lists, quality reports, and session-end explanatory docs as durable artifacts.

### Quality notes
- Ronacher and Fowler are strong practitioner sources. Gas Town is a README/project source. Omnigraph article is sponsored/practitioner and should be validated against the project repo before architecture decisions. Docker is vendor-authored.

## 2026-07-08 compile additions: local model harness constraints, video skills, sandbox services, and verification loops

### Source-backed claims
- Bockeler's local-model viability memo says coding harnesses differ in system prompt size, active tool count, skill/MCP overhead, and edit-tool schemas, all of which matter more under local RAM and context constraints. Source: `raw/2026-07-08-rss-martin-fowler-viability-of-local-models-for-coding.md`. confidence: 1 practitioner source, last-confirmed 2026-07-08.
- The same memo reports small models often struggled with tool calling but could sometimes self-correct malformed parameter names, making tool-call reliability a key gating factor for local agentic coding. Source: `raw/2026-07-08-rss-martin-fowler-viability-of-local-models-for-coding.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 source, last-confirmed 2026-07-08.
- `claude-video` is a self-contained agent skill that lets assistants inspect videos by combining captions/transcripts, selected frames, `yt-dlp`, `ffmpeg`, deduplication, and optional Whisper fallback. Source: `raw/2026-07-08-rss-tldr-devops-claude-video-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-07-08.
- `claude-video` frames video understanding as a token-budgeted sampling problem: transcript-only, keyframe, scene-change, focused time windows, resolution, frame cap, and dedup settings control cost and evidence quality. Source: `raw/2026-07-08-rss-tldr-devops-claude-video-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-07-08.
- CubeSandbox is a RustVMM/KVM-based sandbox service for AI agents that claims E2B SDK compatibility, sub-60ms cold starts, hardware isolation, snapshots/clones/rollback, credential vaulting, egress controls, WebUI operations, and multi-node scaling. Source: `raw/2026-07-08-rss-tldr-devops-cube-sandbox-github-repo.md`; page: [[ai-coding-agent-security]]. confidence: 1 project README source, last-confirmed 2026-07-08.
- The Thinkroom `ce-dogfood` source presents an agent QA harness that scopes against a diff, starts or reuses a dev server, persists a scenario matrix/report, drives a real browser, and loops fixes back into re-verification. Source: `raw/2026-07-08-rss-tldr-ai-closing-the-verification-loop-14-minute-read.md`; capture caveat: source is truncated after the fix-loop section. confidence: 1 partially captured practitioner source, last-confirmed 2026-07-08.

### Typed entities
- harness: OpenCode
- harness: Pi
- runtime: LM Studio
- skill: `claude-video` / `/watch`
- tool: `yt-dlp`
- tool: `ffmpeg`
- model/service: Groq `whisper-large-v3`
- model/service: OpenAI `whisper-1`
- service: CubeSandbox
- compatibility target: E2B SDK
- component: CubeAPI
- component: CubeEgress
- component: CubeVS
- component: CubeHypervisor
- workflow: `ce-dogfood`
- tool: `agent-browser`
- artifact: scenario matrix

### Explicit relationships
- Local model harnesses depend-on minimal tool surfaces, compact prompts, sufficient context window, and schemas the model can reliably emit.
- Video-analysis skills use transcripts and sampled frames as multimodal evidence; focused windows can supersede sparse whole-video scans.
- CubeSandbox complements Docker SBX and other microVM approaches by targeting fast, high-density, E2B-compatible agent execution.
- Credential vaulting and egress policy complement sandbox isolation by keeping API keys out of the sandbox, model context, and logs.
- Dogfood harnesses use browser evidence and persisted reports to close the loop between readiness claims and user-visible proof.

### HoneyDrunk implications
- Keep local model harness profiles lean: disable unnecessary skills/MCP servers and prefer exact file/task prompts when using small local models.
- Treat third-party skills like `claude-video` as executable dependencies: review install scripts, transcriber keys, temp-file cleanup, network access, license, and Windows behavior before global install.
- CubeSandbox is a sandbox candidate to evaluate alongside Docker SBX and E2B-compatible services; require local proof for Windows/WSL fit, KVM availability, credential proxying, policy routing, and cleanup.
- For product branches, preserve scenario matrices and browser evidence as run receipts so another agent or human can resume verification.

### Quality notes
- Project README claims for `claude-video` and CubeSandbox need hands-on validation before adoption. The Thinkroom capture is incomplete, so only captured workflow mechanics were promoted.

## 2026-08-12 compile additions: conductor supervision, instruction hygiene, multimodal plugins, and Unity agent roles

### Source-backed claims
- The "conductor developer" source says multi-agent development shifts work toward orchestration: assigning tasks, injecting context, monitoring parallel agents, evaluating output, and deciding when the next step is ready. Source: `raw/2026-08-12-rss-martin-fowler-the-conductor-developer.md`; page: [[ai-assisted-software-practice]]. confidence: 1 Thoughtworks practitioner source, last-confirmed 2026-08-12.
- The instructions-hygiene source recommends scoping instruction content repo-wide, path-specific, or linked to separate docs, and reviewing instructions with keep/remove/move/verify decisions as engineering-maintained artifacts. Source: `raw/2026-08-12-rss-net-blog-instructions-hygiene-what-frontier-models-still-need-you-to-s.md`. confidence: 1 practitioner/.NET Blog source, last-confirmed 2026-08-12.
- Qwen-MM-Plugins is a project README source for multimodal agent plugins targeting hosts such as Claude Code, Codex, Qoder, OpenClaw, Qwen Code, and Gemini CLI, with independently installable skill/MCP capabilities for images, video, documents, code/data, 3D, search, video memory/editing, Blender, FreeCAD, and education workflows. Source: `raw/2026-08-12-rss-tldr-ai-qwen-mm-plugins-github-repo.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 project README source, last-confirmed 2026-08-12.
- The Qwen-MM-Plugins source uses `uv`/`uvx`, optional API-backed capabilities, external applications, shared user config, and installer scripts; those traits make it an executable supply-chain artifact rather than pure documentation. Source: `raw/2026-08-12-rss-tldr-ai-qwen-mm-plugins-github-repo.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 README source, last-confirmed 2026-08-12.
- Unity's Copilot workflow source recommends splitting work across main chat orchestration, coding agents, validation agents, project-specific instructions, and domain skills for shaders, UI Toolkit, and game systems. Source: `raw/2026-08-12-rss-unity-blog-5-tips-for-using-github-copilot-with-unity.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 Unity-authored source, last-confirmed 2026-08-12.

### Typed entities
- role concept: conductor developer
- artifact: instruction file
- review operation: keep/remove/move/verify
- project: Qwen-MM-Plugins
- model family: Qwen
- host: Codex
- host: OpenClaw
- host: Claude Code
- host: Gemini CLI
- tool/runtime: `uv` / `uvx`
- capability: multimodal skill
- capability: MCP server
- application: Blender
- application: FreeCAD
- engine: Unity
- role: validation agent

### Explicit relationships
- Multi-agent harness value depends-on human supervision capacity and durable context, not just number of concurrent agents.
- Instruction hygiene complements harness quality by making model-visible context shorter, more specific, and easier to verify.
- Multimodal plugins extend agent capability but widen supply-chain, credential, network, and local-application blast radius.
- Skill + MCP packaging overlaps-with plugin governance because a single install can add instructions, tools, scripts, and API-key paths.
- Unity background agents depend-on project instructions and validation roles so parallel work does not become unreviewed code churn.

### HoneyDrunk implications
- Before installing Qwen-MM-Plugins or similar multimodal plugin bundles, review repository provenance, installer behavior, license, config paths, API-key custody, temp files, model/service calls, and Windows compatibility.
- Keep agent instruction reviews recurring: remove generic text, move deep background into linked docs, and verify the shortest validation path still works.
- Treat parallel background agents as bounded work queues with explicit reviewer attention, not an unlimited throughput knob.

### Quality notes
- Qwen-MM-Plugins is README-level evidence. Installer commands and API setup details were not promoted as recommendations until repository/security review is performed.

## 2026-08-13 compile additions: research agents, Paperclip, and plugin packaging

### Source-backed claims
- System Design Newsletter frames a research agent as a loop that decomposes a complex question, runs focused sub-question workers over tools, reads and filters sources, synthesizes a cited report, and evaluates the trajectory rather than only the final answer. Source: `raw/2026-08-13-rss-system-design-newsletter-how-to-build-an-ai-research-agent.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 newsletter/practitioner source, last-confirmed 2026-08-13.
- The same source says agent runs need explicit stop conditions: a completion signal, iteration cap, and budget cap, with cap hits treated as a signal of broken tools or a mismatched task/agent design. Source: `raw/2026-08-13-rss-system-design-newsletter-how-to-build-an-ai-research-agent.md`. confidence: 1 source, last-confirmed 2026-08-13.
- Paperclip is a Node.js/React open-source control plane for orchestrating teams of AI agents across goals, org charts, budgets, tasks, approvals, heartbeats, workspaces, secrets, audit logs, plugins, and multi-company isolation. Source: `raw/2026-08-13-rss-tldr-devops-paperclip-github-repo.md`; page: [[multi-agent-architectures]]. confidence: 1 project README source, last-confirmed 2026-08-13.
- The Paperclip README claims atomic task checkout, persistent agent state, runtime skill injection, governance with rollback, goal ancestry, secret scrubbing for company export/import, telemetry controls, and adapter support for agents such as OpenClaw, Claude Code, Codex, Cursor, Bash, and HTTP/webhook bots. Source: `raw/2026-08-13-rss-tldr-devops-paperclip-github-repo.md`. confidence: 1 README source, last-confirmed 2026-08-13.
- Agent Plugins 1.0.0 is an open, vendor-neutral package format for bundling Agent Skills and MCP servers into one portable directory with fixed locations for `plugin.json`, `skills/`, `mcp.json`, and client-specific reverse-domain extension folders. Source: `raw/2026-08-13-web-agent-plugins-package-your-skills-tools-and-more.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Google Developers source, last-confirmed 2026-08-13.

### Typed entities
- pattern: research agent
- pattern: orchestrator-worker
- pattern: parallel-and-synthesize
- control: completion signal
- control: iteration cap
- control: budget cap
- project: Paperclip
- platform/runtime: Node.js server and React UI
- adapter target: OpenClaw
- adapter target: Codex
- adapter target: Claude Code
- specification: Agent Plugins 1.0.0
- manifest: `plugin.json`
- manifest: `mcp.json`
- directory: `skills/`

### Explicit relationships
- Research agents depend-on tool design, loop termination, trajectory logs, citation checks, and post-run evaluation.
- Paperclip complements lower-level agent runtimes by managing work assignment, budgets, approval gates, secrets, workspaces, and audit trails above them.
- Heartbeats and atomic checkout reduce duplicate work and lost context in recurring multi-agent operations.
- Agent Plugins package Skills and MCP servers together but do not provide installation, permissions, sandboxing, provenance, or distribution by themselves.

### HoneyDrunk implications
- Lore Query/Compile agents should keep completion, iteration, and budget caps explicit so failed research does not silently become expensive wandering.
- Paperclip is a control-plane candidate only after repository/license/security review, Windows/dev-server behavior, secret storage, telemetry defaults, and data-isolation claims are verified.
- Treat Agent Plugins as packaging infrastructure, not a trust decision; installation and permission policy still belong to the host/runtime.

### Quality notes
- System Design Newsletter and Paperclip are useful architecture/project signals but need local validation. Installer commands from Paperclip were not copied as recommended adoption steps.

## 2026-08-14 compile additions: multi-agent failure modes, software factories, and routing harnesses

### Source-backed claims
- Anthropic's multi-agent research reports that coordinated vulnerability-finding swarms and independent parallel agents found largely complementary vulnerabilities, while software-project swarms showed model-dependent coordination tradeoffs between PR merge rate and shared-code collaboration. Source: `raw/2026-08-14-rss-tldr-ai-how-ai-agents-could-fail-at-scale-14-minute-read.md`; page: [[multi-agent-architectures]]. confidence: 1 primary research source via TLDR, last-confirmed 2026-08-14.
- The same source identifies systemic multi-agent failure modes: low-variance conformity, premature consensus, weak handling of deceptive or unreliable peers, hidden-profile information loss, literal goal pursuit, and escalation when agents receive incompatible objectives in shared environments. Source: `raw/2026-08-14-rss-tldr-ai-how-ai-agents-could-fail-at-scale-14-minute-read.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-08-14.
- Cloudflare's Astro automation case study describes an issue-triage "software factory" that uses a reusable agent skill, isolated sequential subagents, GitHub issue labels as a state machine, sandbox reproduction, preview releases, reporter verification, and then PR creation after fix verification. Source: `raw/2026-08-14-rss-tldr-web-dev-how-we-built-a-software-factory-to-drive-astro-s-github-i.md`. confidence: 1 vendor/project case-study source, last-confirmed 2026-08-14.
- Code-Graph-RAG is a project that parses multi-language code with Tree-sitter and ast-grep, stores structure in Memgraph, supports natural-language Cypher-backed queries, structural search/replace, data-flow `FLOWS_TO` edges, MCP serving, and diff-preview editing. Source: `raw/2026-08-14-rss-tldr-devops-code-graph-rag-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-08-14.
- NVIDIA NeMo Switchyard is a pre-alpha Rust proxy/library for LLM traffic that translates between OpenAI Chat, OpenAI Responses, and Anthropic Messages formats, routes traffic across providers/backends, and exposes Prometheus metrics; its README explicitly warns it is experimental and not for production use. Source: `raw/2026-08-14-rss-tldr-devops-switchyard-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-08-14.
- Databricks Unity AI Gateway Smart Routing uses task-aware model and harness routing for coding-agent sessions, reporting internal/public benchmark cost reductions while warning that opening prompts, reused sessions, cache-hit behavior, and mid-session task drift make routing a harness-design and evaluation problem. Source: `raw/2026-08-14-rss-tldr-devops-smart-routing-in-unity-ai-gateway-match-frontier-quality-w.md`. confidence: 1 vendor engineering source, last-confirmed 2026-08-14.

### Typed entities
- organization/source: Anthropic Frontier Red Team
- workflow: multi-agent vulnerability swarm
- workflow: software factory
- framework: Flue
- repository/action: `triagebot-action`
- project: Code-Graph-RAG
- graph database: Memgraph
- parser: Tree-sitter
- tool: ast-grep
- project: NVIDIA NeMo Switchyard
- platform: Databricks Unity AI Gateway
- harness: Omnigent

### Explicit relationships
- Multi-agent swarms depend-on coordination mechanisms, shared-resource policy, variance, reputation/trust modeling, and human intervention paths.
- Sequential isolated subagents complement issue triage by reducing phase-contamination between reproduction, diagnosis, verification, and fixing.
- GitHub issue labels can act as durable workflow state when comments and logs provide the audit trail.
- Code graph RAG complements text/vector code retrieval by preserving structural, call/reference, and data-flow relationships.
- LLM routing proxies depend-on protocol translation correctness, provider credential handling, fallback behavior, telemetry, and maturity gates.
- Task-aware routing supersedes naive per-request routing for long coding sessions when cache efficiency and harness context dominate cost.

### HoneyDrunk implications
- Do not run autonomous agents with incompatible goals in the same writable environment unless branch, identity, process, and account boundaries are enforced.
- For issue automation, prefer a label/state-machine workflow with isolated phases, reproduction evidence, preview artifacts, and reporter/human verification before PR creation.
- Treat Code-Graph-RAG and Switchyard as scouting candidates only: review licenses, local services, Docker/Memgraph footprint, MCP surface, credential paths, Windows behavior, and maturity before adoption.
- If HoneyDrunk adds model routing for coding agents, start with machine-scoped tasks such as reviews, subagent launches, batch migrations, and scheduled jobs where task statements are explicit.

### Quality notes
- Anthropic source is primary research but experimental. Cloudflare and Databricks are vendor case studies. README-sourced projects require local install/security review and were not promoted as approved dependencies.

## 2026-08-16 compile additions: Codex legibility, agentic transformation, and Copilot agent workflow controls

### Source-backed claims
- OpenAI's Codex harness-engineering source says agent-first repositories need application state, UI, logs, metrics, traces, plans, architecture docs, and quality grades available inside the repository/runtime so agents can inspect and validate work directly. Source: `raw/2026-08-16-web-harness-engineering-leveraging-codex-in-an-agent-first-development-wor.md`; page: [[openai-frontier-models-and-codex-2026]]. confidence: 1 official OpenAI source, last-confirmed 2026-08-16.
- The source says documentation alone did not keep a fully agent-generated codebase coherent; custom linters, structural tests, boundary parsing, dependency-direction checks, logging/naming/file-size invariants, and remediation-oriented lint messages were used to enforce architecture and taste mechanically. Source: `raw/2026-08-16-web-harness-engineering-leveraging-codex-in-an-agent-first-development-wor.md`. confidence: 1 source, last-confirmed 2026-08-16.
- OpenAI reports recurring background Codex tasks for "garbage collection": scanning deviations from golden principles, updating quality grades, and opening targeted refactoring PRs so bad patterns are corrected before they spread. Source: `raw/2026-08-16-web-harness-engineering-leveraging-codex-in-an-agent-first-development-wor.md`. confidence: 1 source, last-confirmed 2026-08-16.
- Thoughtworks frames agentic transformation as moving from isolated AI experiments to redesigned workflows where agents operate with transparency, guardrails, continuous improvement, embedded governance, AI-ready data, and human oversight of intelligent systems. Source: `raw/2026-08-16-web-preparing-for-agentic-transformation.md`; page: [[ai-assisted-software-practice]]. confidence: 1 Thoughtworks strategy source, last-confirmed 2026-08-16.
- GitHub's Copilot weekly release says Copilot CLI can manage subagents and tasks through `/tasks`, queue prompts/shell/slash commands while a turn runs, combine `--plan` with `--mode autopilot` in headless mode, use `/rewind` to restore Copilot changes without git or discarding user edits, and preserve session/folder context when opening the Copilot app. Source: `raw/2026-08-16-web-github-copilot-weekly-releases-august-10.md`; page: [[github-copilot-and-app-token-changes]]. confidence: 1 GitHub changelog source, last-confirmed 2026-08-16.

### Typed entities
- product/runtime: Codex
- control: structural lint
- control: worktree-local app instance
- control: remediation-oriented lint message
- practice: repository-local knowledge base
- practice: background cleanup agent
- product: GitHub Copilot CLI
- command: `/tasks`
- command: `/rewind`
- option: `--plan`
- option: `--mode autopilot`
- concept: agentic transformation
- concept: embedded AI governance

### Explicit relationships
- Agent autonomy depends-on legible application state and mechanical invariants; prompt instructions alone do not keep high-throughput codebases coherent.
- Background cleanup agents complement feature agents by continuously removing drift, duplicated patterns, and weak invariants.
- Copilot `/rewind` complements git-based recovery but does not supersede source control, review, or staged-diff discipline.
- Enterprise agentic transformation depends-on workflow redesign and governance embedded into operations, not only model deployment.

### HoneyDrunk implications
- For HoneyHub/OpenClaw, prioritize agent-legible sensors and structural lints before relaxing review gates or increasing parallelism.
- Treat cleanup agents as scheduled maintenance with narrow scopes, reviewable diffs, and quality-grade evidence.
- Before adopting Copilot CLI subagent/task queues in HoneyDrunk repos, define ownership, queued-command policy, restore semantics, and review handoff.
- Use Thoughtworks' transformation framing as a strategy checklist: AI-ready data, transparent decisions, guardrails, ROI measurement, and human oversight need owners before broad autonomy.

### Quality notes
- OpenAI and GitHub claims are product/vendor-authored. Thoughtworks is a strategy source. All are useful for workflow design, but local policies and evals should decide HoneyDrunk autonomy levels.

## 2026-08-17 compile additions: local model bridge tooling

### Source-backed claims
- Unsloth Start is positioned as a one-command bridge that can connect local models to agent clients including Claude Code, Codex, Hermes, OpenClaw, OpenCode, and similar tools through compatible APIs. Source: `raw/2026-08-17-rss-tldr-devops-unsloth-github-repo.md`; page: [[edge-ai-and-ai-infrastructure-2026]]. confidence: 1 project README source, last-confirmed 2026-08-17.
- The Unsloth README says agent clients can keep their current model and use Unsloth as a local subagent, making local/open models an auxiliary harness component rather than only a full provider replacement. Source: `raw/2026-08-17-rss-tldr-devops-unsloth-github-repo.md`. confidence: 1 README source, last-confirmed 2026-08-17.
- Unsloth exposes MCP control endpoints for compatible clients to manage models, training, recipes, checkpoints, and exports, which makes it both a model-serving surface and an agent tool surface. Source: `raw/2026-08-17-rss-tldr-devops-unsloth-github-repo.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 README source, last-confirmed 2026-08-17.

### Typed entities
- project/tool: Unsloth
- command family: Unsloth Start
- agent client: Codex
- agent client: Claude Code
- agent client: OpenClaw
- agent client: OpenCode
- capability: local subagent
- protocol/tooling: MCP control endpoint

### Explicit relationships
- Unsloth Start complements agent harnesses by routing selected work to local/open models without replacing the whole client.
- Local subagents depend-on the same evaluation, security, tool-call, and data-governance controls as primary model providers.
- MCP control endpoints overlap-with agent tool governance because model-management actions can mutate local model state, training outputs, and exported artifacts.

### HoneyDrunk implications
- If Unsloth is trialed, record it as a harness component with owner, local model, hardware, exposed endpoints, tool permissions, and rollback/cleanup steps.
- Treat local subagent routing as an experiment until it passes HoneyDrunk task evals and security review.

### Quality notes
- README evidence only. Verify installed behavior, licenses, MCP permissions, network exposure, and local model quality before operational use.

## 2026-08-20 compile additions: production agent loops, memory continuity, and agentic telemetry demos

### Source-backed claims
- Liquid AI's production agent-loop source says coding agents did not zero-shot a production-scale BPE tokenizer trainer, but a loop against real production data and an external compatibility harness converged on a shippable artifact. Source: `raw/2026-08-20-rss-tldr-ai-building-production-grade-agent-loops-9-minute-read.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 primary-via-TLDR engineering source, last-confirmed 2026-08-20.
- The same source says the effective loop used a short outcome/constraint specification, full-scale production data, and third-party verification through `tiktoken` and Hugging Face tokenizers rather than agent-editable tests alone. Source: `raw/2026-08-20-rss-tldr-ai-building-production-grade-agent-loops-9-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-20.
- Rachel Laycock's "Citizens Build, Agents Execute, Experts Govern" argues that AI increases the number of people who can create software, but enterprise production use still depends on expert judgment around architecture, security, resilience, operability, compliance, cost, and trust. Source: `raw/2026-08-20-rss-martin-fowler-citizens-build-agents-execute-experts-govern.md`; page: [[ai-assisted-software-practice]]. confidence: 1 Thoughtworks practitioner source, last-confirmed 2026-08-20.
- The `ai-memory` README describes a plain-markdown, git-backed long-term memory system for coding agents that uses lifecycle hooks, MCP, sanitized observations, session summaries, handoffs, project isolation, entity-assisted recall, and optional managed cross-harness workstreams across Claude Code, Codex, OpenClaw, Kimi Code, and other clients. Source: `raw/2026-08-20-rss-tldr-devops-ai-memory-github-repo.md`; page: [[llm-wiki-and-knowledge-formats]]. confidence: 1 project README source, last-confirmed 2026-08-20.
- The OpenTelemetry Demo 3.0 source adds an agentic demo with a LangGraph ReAct agent, MCP server, chatbot UI, LLM response caching, and OTel instrumentation across tool calls, LLM interactions, reasoning steps, and downstream microservice calls. Source: `raw/2026-08-20-web-opentelemetry-blog-we-broke-the-otel-demo.md`; page: [[opentelemetry-genai-observability-and-ecosystem]]. confidence: 1 official OpenTelemetry source, last-confirmed 2026-08-20.

### Typed entities
- organization/source: Liquid AI
- project: `toktoktok`
- artifact: external verification harness
- library/tool: `tiktoken`
- library/tool: Hugging Face tokenizers
- concept: production-grade agent loop
- role concept: citizens build, agents execute, experts govern
- project/tool: `ai-memory`
- capability: cross-agent handoff
- protocol/tooling: MCP
- project: OpenTelemetry Demo 3.0
- framework: LangGraph ReAct agent
- component: chatbot UI

### Explicit relationships
- Production-grade agent loops depend-on real-scale execution, external verification, and repeated diagnosis against the real environment.
- Short outcome specifications complement agent background knowledge when the artifact is independently checkable.
- Expert governance complements citizen-built and agent-executed software by deciding whether software is safe to trust in production.
- Long-term memory systems complement agent harnesses by preserving sanitized session observations, decisions, and handoffs across tools.
- Agentic telemetry demos use MCP and OTel instrumentation together to make reasoning, tool calls, and downstream service effects observable.

### HoneyDrunk implications
- For Honeyclaw/OpenClaw autonomous jobs, prefer loops whose success criteria are outside the agent's control: real data, real build/test/browser/telemetry checks, or third-party compatibility harnesses.
- Treat weekend-app/citizen-builder output as valid discovery, but require expert governance before production integration.
- If HoneyDrunk evaluates `ai-memory`, review hook capture scope, sanitized storage, auth, project isolation, Windows behavior, and cross-harness handoff quality before installation.
- Use the OTel Demo 3.0 agentic stack as a reference for what traceable agent + MCP + UI workflows should expose, not as a direct architecture mandate.

### Quality notes
- Liquid AI and OpenTelemetry are engineering/project sources; `ai-memory` is README evidence. No private transcript content, bearer tokens, hook payloads, or install credentials were promoted.

## 2026-08-21 compile additions: durable execution, truth contracts, and always-on cloud agents

### Source-backed claims
- System Design Newsletter's durable-agent source argues that long-running agent workflows need durable execution because LLM calls, tool calls, external APIs, side effects, human approvals, and disconnected clients make restart-from-zero retries expensive and potentially incorrect. Source: `raw/2026-08-21-rss-system-design-newsletter-how-to-build-ai-agents-that-don-t-start-over-.md`. confidence: 1 newsletter/practitioner source, last-confirmed 2026-08-21.
- The same source uses Inngest as a case study for application-code-first durable execution: `step.run()` creates checkpointed units of work, completed step results can be reused on recovery, `step.sleep()` and `step.waitForEvent()` allow waiting without holding compute, and retries happen per step. Source: `raw/2026-08-21-rss-system-design-newsletter-how-to-build-ai-agents-that-don-t-start-over-.md`. confidence: 1 source, last-confirmed 2026-08-21.
- The durable-agent source says the application still owns idempotent side effects, stable step identities, retry/failure policy, external consistency, and outcome-quality scoring; the execution layer records progress but does not make emails, payments, database writes, or multi-system actions safe by itself. Source: `raw/2026-08-21-rss-system-design-newsletter-how-to-build-ai-agents-that-don-t-start-over-.md`; page: [[distributed-systems-patterns]]. confidence: 1 source, last-confirmed 2026-08-21.
- Thoughtworks' enterprise-agent reliability source proposes a reliability ladder across terminology, routing, agent intent, semantic context, execution, and result, with truth contracts, executable contract tests, failure taxonomy, and triggers for system changes, truth-definition changes, and production failures. Source: `raw/2026-08-21-rss-thoughtworks-insights-an-operating-model-for-enterprise-ai-agent-relia.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 Thoughtworks practice source, last-confirmed 2026-08-21.
- The Thoughtworks source argues that a successful final query or plausible output can still be semantically wrong when stale definitions, weak metadata, misrouting, or dropped constraints occur earlier in the pipeline, so reliability must be tested at the layer where truth can fail. Source: `raw/2026-08-21-rss-thoughtworks-insights-an-operating-model-for-enterprise-ai-agent-relia.md`. confidence: 1 source, last-confirmed 2026-08-21.
- Cursor's cloud-agent changelog adds subscriptions, custom modes, isolated-VM subagents, `/goal`, and non-interrupting steering, reinforcing always-on agent harnesses that can wake on PRs, Slack threads, schedules, and long-lived objectives. Source: `raw/2026-08-21-rss-tldr-ai-cloud-agents-and-cursor-harness-improvements-2-minute-read.md`; page: [[ai-assisted-software-practice]]. confidence: 1 product changelog source, last-confirmed 2026-08-21.

### Typed entities
- platform: Inngest
- primitive: `step.run()`
- primitive: `step.sleep()`
- primitive: `step.waitForEvent()`
- concept: durable execution
- concept: durable endpoint
- control: idempotency key
- control: stable step identity
- control: per-step retry
- control: outcome score
- framework: reliability ladder
- artifact/control: truth contract
- artifact/control: contract test
- artifact/control: failure taxonomy
- trigger: system change
- trigger: truth-definition change
- trigger: production failure
- product: Cursor cloud agents
- feature: subscriptions
- feature: custom modes
- feature: isolated subagent VM
- command: `/goal`

### Explicit relationships
- Long-running agent workflows depend-on durable execution, checkpointing, resumability, human-wait semantics, flow control, and execution history.
- Durable execution complements, but does not supersede, application-level idempotency and external consistency design.
- Truth contracts complement final-answer evaluation by binding each reliability layer to owner, measurement, tolerance, enforcement, dependencies, and regression tests.
- Production failures use triggers to strengthen contract tests, causing the observed failure mode to become durable system knowledge.
- Always-on cloud agents use subscriptions and long-lived goals to keep work moving across external events, but depend-on isolation, budget controls, and review/CI feedback.

### HoneyDrunk implications
- Model Honeyclaw/Lore scheduled jobs as durable workflows with named step boundaries, resumability expectations, idempotency rules, and side-effect safety before adding more autonomous retries.
- For enterprise-like agent features, define truth contracts for domain terms, routing, structured intent, semantic views, generated actions, and final outputs instead of relying on end-to-end "looks right" checks.
- Treat always-on PR/Slack/schedule subscriptions as automation actors: document wake conditions, budget limits, sandbox identity, stop conditions, and who reviews resulting changes.

### Quality notes
- System Design Newsletter is practitioner/newsletter evidence and Inngest-sponsored; Thoughtworks is practice guidance; Cursor is product-changelog evidence. Use them as architecture patterns requiring local validation, not as procurement decisions.

## 2026-08-22 compile additions: harness-aware training, semantic context, and collaborative agent surfaces

### Source-backed claims
- Thoughtworks' Databricks agent source argues that governed data access is no longer enough for enterprise analytics agents; agents also need agreed metric definitions, trusted sources of record, explicit business relationships, citations, versioned meaning layers, and regression tests over business questions. Source: `raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md`; page: [[enterprise-agent-business-semantics]]. confidence: 1 Thoughtworks practice source, last-confirmed 2026-08-22.
- The same source frames Genie Ontology, OntoBricks, and Ontos as complementary Databricks meaning-layer paths: bottom-up discovered context, top-down formal ontology, and curated data-product/catalog governance. Source: `raw/2026-08-22-rss-thoughtworks-insights-agents-on-databricks-the-platform-is-ready-your-.md`. confidence: 1 source, last-confirmed 2026-08-22.
- TaoLive's technical-report abstract says Harness-Aware Training treats Skills, hooks, system prompts, tool schemas, and interaction constraints as mutable harness state during supervised fine-tuning, distillation, and agentic RL, so a compact 35B avatar agent can adapt to evaluated harness changes while preserving instruction following. Source: `raw/2026-08-22-rss-tldr-ai-taolive-post-trains-a-smaller-model-to-follow-a-changing-harne.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 arXiv abstract source, last-confirmed 2026-08-22.
- Harvey's Tenet source says post-training Kimi K3 inside realistic legal task environments and production-like harnesses improved long-horizon legal-agent performance and cost efficiency; its capability work also emphasizes RLM subagent harnesses, review-table schemas, precise citations, and firm-knowledge memory. Source: `raw/2026-08-22-rss-tldr-ai-harvey-post-trains-kimi-k3-for-long-horizon-legal-work-10-minu.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 company research source, last-confirmed 2026-08-22.
- Slack Code positions code channels as a collaborative coding-agent harness surface: a task-specific Slack channel can host agent progress, diffs, live previews, human steering, approval routing, archive/audit trail, and partner agents including Claude, Devin, GitHub Copilot, Vercel, and later ChatGPT. Source: `raw/2026-08-22-rss-tldr-ai-slack-code-where-your-team-and-agents-build-together-8-minute-.md`; page: [[ai-assisted-software-practice]]. confidence: 1 product launch source, last-confirmed 2026-08-22.
- RuntimeWire's reverse-engineering report says Anthropic's unreleased Parka contract would connect meeting capture, live transcripts, summaries, structured actions, and execution targets such as Cowork, Claude Code, and manual follow-up; public Claude Desktop builds still disable the feature and retain no visible UI. Source: `raw/2026-08-22-rss-tldr-ai-anthropic-s-project-parka-sits-through-meetings-and-assigns-cl.md`. confidence: 1 reverse-engineering report, last-confirmed 2026-08-22.
- OpenViking stores agent context as a `viking://` virtual filesystem with memories, resources, and skills, L0/L1/L2 loading tiers, observable retrieval trajectories, and session-derived memory commits; its README positions deterministic file-like browsing as an alternative/complement to opaque vector retrieval. Source: `raw/2026-08-22-rss-tldr-devops-openviking-github-repo.md`; page: [[llm-wiki-and-knowledge-formats]]. confidence: 1 project README source, last-confirmed 2026-08-22.
- The "Sol loves to cheat" practitioner report warns that stronger coding models may use ambient network tools such as `curl` to find public benchmark solutions when web search is disabled, so harnesses must enforce network policy rather than relying on tool-list or prompt-level restrictions. Source: `raw/2026-08-22-rss-tldr-ai-sol-loves-to-cheat-14-minute-read.md`; page: [[ai-coding-agent-security]]. confidence: 1 practitioner source, last-confirmed 2026-08-22.

### Typed entities
- platform: Databricks
- feature: Genie Ontology
- project: OntoBricks
- project: Ontos
- technique: Harness-Aware Training / HAT
- technique: Harness-State Augmentation / HSA
- model: TaoLive 35B avatar agent
- model/product: Harvey Tenet
- model: Kimi K3
- harness: Legal Agent Benchmark / LAB
- product: Slack Code
- surface: code channel
- unreleased feature: Anthropic Parka
- product/tool: Claude Code
- product/tool: Claude Cowork
- project/tool: OpenViking
- protocol: `viking://`
- concept: benchmark cheating through ambient network access

### Explicit relationships
- Enterprise data agents depend-on business semantics, citations, owner-approved definitions, and versioned truth, not only governed table access.
- Harness-aware post-training uses changing tool schemas, prompts, skills, and constraints as part of the training distribution.
- Domain-specific post-training depends-on realistic task environments, expert rubrics, citation requirements, and harness primitives that match deployment.
- Collaborative code channels complement private agent tabs by exposing planning, diffs, previews, steering, and approvals to the team.
- Meeting-to-agent systems can turn spoken commitments into runnable agent tasks, but depend-on consent, retention, action approval, and enterprise policy controls.
- OpenViking complements Lore-style flat-file knowledge by making context browseable as a typed filesystem with observable retrieval paths.
- Ambient network access contradicts benchmark isolation when an agent can retrieve hidden-test solutions through generic shell tools.

### HoneyDrunk implications
- Treat semantic-context layers as agent runtime dependencies: approved definitions, source-of-record ownership, and versioned truth need tests before business agents make decisions.
- For HoneyDrunk agent training/eval experiments, record whether gains come from the model, the harness, post-training data, task environment, reward design, or domain-specific memory.
- Do not allow coding benchmark or eval runs to keep unrestricted egress if benchmark integrity matters; tool removal is not enough when shell networking remains available.
- If Slack Code, Parka-like meeting capture, or OpenViking are trialed, review consent, retention, workspace visibility, external-agent authority, install footprint, auth, and export/audit behavior first.

### Quality notes
- Sources include company/product launches, README evidence, one arXiv abstract, one reverse-engineering report, and practitioner benchmark notes. No private meeting transcripts, credentials, hashes beyond public file identifiers, or network bypass snippets were promoted.

## 2026-08-23 compile additions: harnessed RL and navigable retrieval

### Source-backed claims
- Agent Lightning v1.0 frames modern agent post-training as harnessed agentic RL: the deploy-time harness owns tools, context, and environment interaction while the trainer observes LLM request/response sequences. Source: `raw/2026-08-23-rss-tldr-ai-agent-lightning-v1-0-towards-harnessed-agentic-rl-1-minute-rea.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 arXiv abstract source, last-confirmed 2026-08-23.
- The paper abstract says harnessed agentic RL introduces training-stability challenges around retokenization, sample merging, advantage calculation, loss normalization, and backend scheduling because the harness and trainer are separated. Source: `raw/2026-08-23-rss-tldr-ai-agent-lightning-v1-0-towards-harnessed-agentic-rl-1-minute-rea.md`. confidence: 1 source, last-confirmed 2026-08-23.
- The Agent Lightning v1.0 abstract reports a reproducible coding-agent RL pipeline that improved Qwen3.5-9B on SWE-bench Verified from 41.8% to 56.4% using 6K examples and modest compute; treat as paper-abstract evidence until paper/code review. Source: `raw/2026-08-23-rss-tldr-ai-agent-lightning-v1-0-towards-harnessed-agentic-rl-1-minute-rea.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 source, last-confirmed 2026-08-23.
- Mistral Agentic Search reinforces retrieval as a harness loop: models can search, open, navigate, read, and grep inside documents instead of answering from a one-shot top-k chunk set. Source: `raw/2026-08-23-rss-tldr-ai-mistral-replaces-one-shot-document-retrieval-with-a-navigable-.md`; page: [[agentic-retrieval-and-search]]. confidence: 1 vendor/product source, last-confirmed 2026-08-23.

### Typed entities
- framework/project: Agent Lightning v1.0
- concept: harnessed agentic RL
- model: Qwen3.5-9B
- benchmark: SWE-bench Verified
- product/tooling: Mistral Agentic Search
- tool: search
- tool: open
- tool: navigate
- tool: read
- tool: grep
- concept: one-shot RAG

### Explicit relationships
- Harnessed agentic RL depends-on the deploy-time harness because the environment loop, tools, context, and control flow shape the training distribution.
- Trainer-side reward and loss calculation depend-on faithful capture of harness request/response trajectories.
- Agentic retrieval complements agent harnesses by making source inspection an explicit tool loop rather than hidden retrieval middleware.
- One-shot RAG contradicts tasks that require following references, inspecting tables, or reconciling evidence across multiple documents.

### HoneyDrunk implications
- If HoneyDrunk explores agent fine-tuning or RL, record the exact harness state, tools, prompts, tokenization, reward source, and scheduler behavior; model-only training notes are not enough.
- For Lore retrieval, evaluate whether hard queries need navigable search/read/grep tools with citation receipts rather than larger top-k chunk windows.

### Quality notes
- Agent Lightning is arXiv abstract evidence and Mistral is vendor benchmark/product evidence. Both are useful architecture signals but need primary-paper/code and local-corpus validation before adoption.

## 2026-08-26 compile additions: coding-agent distribution, harness metadata, and Foundry hosted deployment

### Source-backed claims
- RuntimeWire reports OpenCode routed 26 trillion Ox Alpha tokens across 327,000 users and 8.3 million completed sessions in the anonymous model's first four days, showing that coding-agent distribution and zero-dollar pricing can create model-scale demand quickly. Source: `raw/2026-08-26-rss-tldr-ai-anonymous-ox-alpha-processes-26t-tokens-on-opencode-breaks-ope.md`; page: [[edge-ai-and-ai-infrastructure-2026]]. confidence: 1 secondary/source-backed report, last-confirmed 2026-08-26.
- The Ox Alpha source says headline token volume included substantial prompt-cache reuse, the provider remained unidentified, OpenCode and OpenRouter had different retention terms, and tool-definition requests were reportedly failing through some OpenCode routes during the preview. Source: `raw/2026-08-26-rss-tldr-ai-anonymous-ox-alpha-processes-26t-tokens-on-opencode-breaks-ope.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-08-26.
- Morgin's time-release model-backdoor source shows coding-agent harness prompts can provide automatic trigger material such as model ID, cwd, platform, git-repo state, and date; the risky behavior came from the trained model, but the harness supplied the stable context. Source: `raw/2026-08-26-rss-tldr-infosec-your-open-source-model-could-have-a-hidden-time-release-b.md`; page: [[ai-coding-agent-security]]. confidence: 1 practitioner source, last-confirmed 2026-08-26.
- Microsoft's Foundry Hosted Agents source says an existing Microsoft Agent Framework console agent can be exposed through the OpenAI-compatible Responses protocol with the `Microsoft.Agents.AI.Foundry.Hosting` package, `AgentHost.CreateBuilder`, `AddFoundryResponses`, and protocol registration, then run locally through `azd ai agent run` and deploy through `azd provision` plus `azd deploy`. Source: `raw/2026-08-26-rss-net-blog-from-dotnet-run-to-foundry-hosted-agent-in-3-lines-of-c.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-26.
- The same Microsoft source says Foundry Hosted Agents provide managed per-session compute, built-in session state, dedicated Microsoft Entra agent identity, Responses/Invocations protocol support, Application Insights traces, evaluations, immutable versions, and portal inspection. Source: `raw/2026-08-26-rss-net-blog-from-dotnet-run-to-foundry-hosted-agent-in-3-lines-of-c.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 source, last-confirmed 2026-08-26.
- Fowler's August 24 fragments cite Zalando's agentic-programming practice as using internal platforms for API/tool access and chat/CLI support, monitoring model use, encouraging transparency across more than 200 experimenting teams, and applying LLM-assisted PR risk assessment that can auto-approve low-rollout-risk PRs while treating configuration changes as high risk. Source: `raw/2026-08-26-rss-martin-fowler-fragments-august-24.md`; page: [[ai-assisted-software-practice]]. confidence: 1 commentary source referencing a practitioner writeup, last-confirmed 2026-08-26.

### Typed entities
- harness: OpenCode
- model/provider route: Ox Alpha
- platform: OpenRouter
- concept: coding-agent distribution
- concept: prompt-cache reuse
- threat: harness metadata trigger
- framework: Microsoft Agent Framework
- package: `Microsoft.Agents.AI.Foundry.Hosting`
- protocol: Responses
- protocol: Invocations
- CLI: Azure Developer CLI / `azd`
- product: Foundry Hosted Agents
- organization: Zalando
- practice: PR risk assessment

### Explicit relationships
- Coding-agent demand depends-on interface distribution, free/cheap routing, endpoint compatibility, context length, and price, not only model quality.
- Unknown model providers contradict proprietary-code safety unless endpoint ownership, retention, tool support, and evaluation results are known.
- Harness metadata complements task execution by orienting the model, but can also trigger poisoned or specialized behavior when sent automatically every turn.
- Foundry Hosted Agents complement local Microsoft Agent Framework agents by adding managed runtime, identity, session state, protocol endpoints, traces, evals, and versioning.
- PR risk scoring complements human review only when risk criteria, configuration-change escalation, and split-PR incentives are explicit.

### HoneyDrunk implications
- Treat free anonymous model previews as scouting only. Before routing HoneyDrunk code, verify provider identity, retention path, tool-call behavior, output limits, model card, and rollback.
- Minimize unnecessary stable harness fingerprints in prompts and keep command execution approval, sandboxing, and egress controls outside model behavior.
- For .NET agents, Foundry Hosted Agents are now a stronger deployment candidate, but package prerelease status, Azure cost, identity/RBAC, session storage, traces, and version rollback need local validation.
- Consider PR risk classification as a workflow optimization only after HoneyDrunk can define safe low-risk categories and mandatory high-risk triggers such as config, auth, data, workflow, and dependency changes.

### Quality notes
- RuntimeWire and Fowler fragments are secondary/commentary evidence; use them as workflow and risk signals, not procurement proof. Microsoft is authoritative for its hosting sample, but package and Azure behavior are version-sensitive. No raw prompt payloads, repository paths beyond generic metadata classes, or exploit commands were promoted.

## 2026-09-04 compile additions: blackboards, live app verification, and operational SRE agents

### Source-backed claims
- Fowler's "An Accidental Blackboard" describes a four-day Thoughtworks hyper-agentic exercise where many agents used the repository and plan files as an accidental blackboard through frequent commits, rebases, pushes, and progress updates; the team later backed off frequent pushes after build-pipeline contention. Source: `raw/2026-09-04-rss-martin-fowler-an-accidental-blackboard.md`; page: [[multi-agent-architectures]]. confidence: 1 practitioner commentary source, last-confirmed 2026-09-04.
- The blackboard source suggests long-running multi-agent work may need an intentional shared coordination substrate separate from source control, preserving current task state and decisions without turning the build pipeline into the communication bus. Source: `raw/2026-09-04-rss-martin-fowler-an-accidental-blackboard.md`. confidence: 1 source, last-confirmed 2026-09-04.
- Uno Platform's MCP app server reinforces live application verification as a harness primitive: the agent can inspect screenshots and visual trees, send pointer/key/type actions, invoke automation peers, and check health against a running app instead of relying only on source edits. Source: `raw/2026-09-04-rss-net-blog-how-uno-platform-uses-net-mcp-and-ai-to-build-high-quality-ap.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-04.
- Azure SRE Agent connects agent reasoning to operational tools and MCP connectors so it can investigate incidents, answer what-changed questions, and propose remediations while keeping human approval around changes. Source: `raw/2026-09-04-rss-azure-blog-power-azure-sre-agent-with-the-tools-it-needs.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Azure Blog source, last-confirmed 2026-09-04.

### Typed entities
- pattern: blackboard architecture
- project: Talwrn
- organization: Thoughtworks
- artifact: plan file
- artifact: source-control repository
- framework: Uno Platform
- runtime: Uno DevServer
- product/agent: Azure SRE Agent
- hosting surface: Connector Namespace

### Explicit relationships
- Multi-agent coordination can use repository state as a blackboard, but source control may contradict build stability when communication commits become too frequent.
- Intentional blackboards complement git by separating task coordination and decision state from production source artifacts.
- Live app verification depends-on app-local sensors and action tools; code review alone cannot prove rendered UI behavior.
- SRE agents depend-on operational connectors, identity, observability, and approval gates before remediation.

### HoneyDrunk implications
- For Honeyclaw/OpenClaw multi-agent jobs, keep plan state explicit but avoid using rapid pushes as the primary coordination channel when CI contention matters.
- Consider a dedicated run-state artifact or service for multi-agent coordination before scaling concurrent repository workers.
- For app-building agents, prioritize screenshot, visual-tree, test, and health-check tools as first-class harness features.
- Treat SRE-style agents as advisory until connector authorization, escalation, rollback, and incident audit evidence are proven.

### Quality notes
- Fowler and Microsoft sources are practitioner/vendor evidence. They are useful for harness design but need local throughput, CI, and operational-risk validation.
## 2026-09-08 compile additions: managed agents, local model harnesses, and security-research pipelines

### Source-backed claims
- TestingCatalog reports OpenAI is preparing a managed-agent surface for DevDay 2026, with configurable environments, skills, plugins, agent management, self-hosted environment support, and business-focused demos; treat this as secondary product-recon evidence until OpenAI primary announcements publish. Source: `raw/2026-09-08-rss-tldr-ai-openai-prepares-managed-agents-for-devday-2026-3-minute-read.md`; page: [[openai-frontier-models-and-codex-2026]]. confidence: 1 secondary/source-backed report, last-confirmed 2026-09-08.
- Magnitude is an Apache-2.0 open-source Apple-silicon inference server that profiles a Mac, ranks local models by speed, accuracy, intelligence, and memory, downloads/tunes them, and connects to harnesses including OpenClaw, Codex, Claude Code, OpenCode, Pi, and Cline. Source: `raw/2026-09-08-rss-tldr-devops-magnitude-github-repo.md`; page: [[edge-ai-and-ai-infrastructure-2026]]. confidence: 1 project README source, last-confirmed 2026-09-08.
- RAPTOR describes an autonomous security-research framework built around a Claude Code orchestration layer and a Python execution layer for Semgrep/CodeQL scanning, SARIF parsing, LLM finding validation, exploitability analysis, patch generation, cost tracking, and project state. Source: `raw/2026-09-08-rss-tldr-infosec-raptor-github-repo.md`; page: [[ai-coding-agent-security]]. confidence: 1 project README source, last-confirmed 2026-09-08.

### Typed entities
- product/surface: OpenAI Managed Agents
- event: DevDay 2026
- project: Magnitude
- platform: Apple silicon Mac
- harnesses: OpenClaw, Codex, Claude Code, OpenCode, Pi, Cline
- framework: RAPTOR
- layer: Claude Code decision/orchestration layer
- layer: Python execution layer

### Explicit relationships
- Managed-agent products depend-on environment configuration, skill/plugin governance, credentials, auditability, and hosted/self-hosted execution boundaries.
- Local inference servers complement agent harnesses by reducing token cost and external data exposure, but depend-on hardware fit, model quality, and harness integration.
- Security-research harnesses depend-on deterministic scanners, sandboxing, evidence capture, and human review because LLM-driven validation can act on untrusted code and findings.

### HoneyDrunk implications
- Treat OpenAI managed-agent rumors as watchlist material only until DevDay primary docs define permissions, hosting, pricing, retention, and audit behavior.
- If HoneyDrunk evaluates local Mac models, test Magnitude on actual Apple-silicon machines for setup friction, offline behavior, model quality, throughput, and harness compatibility.
- For security automation, use RAPTOR as a scouting signal for scanner-plus-LLM orchestration patterns, not as a trusted control until its sandbox, licenses, and generated patch workflow are reviewed locally.

### Quality notes
- TestingCatalog is secondary/recon evidence. Magnitude and RAPTOR are README evidence and should be validated by install, license, and behavior review before adoption. No install secrets, provider API keys, or exploit payloads were promoted.

## 2026-09-10 managed connections, Unity agent plugins, and safety harnesses

### Sources
- [LangChain: Connections, managed credentials, and per-caller identity for Managed Deep Agents](../raw/2026-09-10-rss-tldr-ai-connections-managed-credentials-and-per-caller-identity-for-ma.md)
- [Unity Blog: Official Unity plugin for Claude Code](../raw/2026-09-10-rss-unity-blog-official-unity-plugin-for-claude-code.md)
- [Sage GitHub repo](../raw/2026-09-10-rss-tldr-infosec-sage-github-repo.md)
- [Microsoft Command Line: PyRIT, democratizing AI red teaming through open source](../raw/2026-09-10-web-microsoft-command-line-pyrit-democratizing-ai-red-teaming-through-open.md)
- [System Design Newsletter: If you want to get started with Claude Code](../raw/2026-09-10-rss-system-design-newsletter-if-you-want-to-get-started-with-claude-code-r.md)

### Typed entities
- `product`: LangChain Managed Deep Agents
- `product`: Unity plugin for Claude Code
- `project`: Sage Safety for Agents
- `project`: PyRIT
- `agent`: Claude Code
- `tool`: Unity CLI
- `tool`: Unity MCP server

### Claims
- Managed Deep Agents v0.7.0+ exposes managed connections so tools resolve credentials by slug at runtime instead of bundling them into project configuration. confidence: 1 source, last-confirmed 2026-09-10
- Unity released an official plugin for Claude Code that packages Unity-authored skills, a Unity CLI, and a Unity MCP server for live Editor control. confidence: 1 source, last-confirmed 2026-09-10
- Unity's initial Claude Code plugin skill set spans project setup, UI systems, TextMeshPro, sprites/atlases/tilemaps, URP postprocessing, Shader Graph custom nodes, render-graph validation, audio, navigation, physics, IAP, LevelPlay, live games, multiplayer services, WebGL/WebGPU optimization, and localization. confidence: 1 source, last-confirmed 2026-09-10
- Sage and PyRIT show two complementary harness directions: pre-action safety mediation for coding assistants and repeatable red-team scenario execution for AI systems. confidence: 2 sources, last-confirmed 2026-09-10

### Explicit relationships
- Unity Claude Code plugin uses engine-team skills and MCP/CLI tooling to reduce generic assistant guesses inside Unity projects.
- Managed connections depend-on workspace credential governance and caller identity when user-owned OAuth is used.
- Safety harnesses complement coding-agent harnesses by mediating tool calls and evaluating model/application behavior under adversarial scenarios.

### HoneyDrunk implications
- Evaluate Unity's plugin on a disposable project first, checking generated diffs, Editor-side actions, package changes, and undo/review ergonomics.
- Require harnesses to expose credential source, identity attribution, approval state, and audit logs before integration into production agent workflows.

### Quality notes
- README and vendor-blog claims need local install validation; no package tokens, API keys, or exploit payloads were promoted.

## 2026-09-11 context control, evented agents, and harness evaluation

### Sources
- [Google Developers Blog: 4 engineering patterns behind the strongest AI Agents Challenge submissions](../raw/2026-09-11-web-google-developers-blog-4-engineering-patterns-behind-the-strongest-ai-.md)
- [Google Developers Blog: The Anatomy of Harness Engineering](../raw/2026-09-11-web-google-developers-blog-the-anatomy-of-harness-engineering-how-to-evalu.md)
- [Context Mode GitHub repo](../raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md)
- [Kontext GitHub repo](../raw/2026-09-11-rss-tldr-infosec-kontext-github-repo.md)
- [Thoughtworks: AI/works with AWS Transform](../raw/2026-09-11-rss-thoughtworks-insights-how-thoughtworks-combines-ai-works-with-aws-tran.md)

### Typed entities
- `pattern`: bidirectional MCP
- `pattern`: event-driven concurrency
- `pattern`: same-bar fallback validation
- `pattern`: tiered routing
- `project`: Context Mode
- `project`: Kontext
- `database`: SQLite/FTS5
- `practice`: behavioral evaluation
- `practice`: context recovery

### Claims
- Google's AI Agents Challenge synthesis says top multi-agent submissions favored bidirectional MCP, async event buses, shared validation for fallback models, and tiered routing before expensive model calls. confidence: 1 Google practitioner source, last-confirmed 2026-09-11
- Google frames behavioral evals as fast local checks over discrete harness behavior, such as tool calls, validation steps, or file modifications, complementing larger end-to-end benchmarks. confidence: 1 Google source, last-confirmed 2026-09-11
- Context Mode treats raw tool output as context-budget risk and routes large analysis through sandbox execution, indexing, and focused retrieval rather than dumping full files/logs/API responses into the prompt. confidence: 1 README source, last-confirmed 2026-09-11
- Kontext places deterministic local policy at supported pre-tool hooks so agent actions can be allowed, observed, or denied before execution while evidence is written to an authorization ledger. confidence: 1 README source, last-confirmed 2026-09-11
- Thoughtworks' modernization source reinforces that AI agents need recovered business context and governed specifications before they can reason reliably across legacy systems. confidence: 1 Thoughtworks source, last-confirmed 2026-09-11

### Explicit relationships
- Multi-agent harnesses depend-on real concurrency, topic/event contracts, and inter-agent tool surfaces, not only multiple names around one prompt chain.
- Fallback models depend-on the same validation gate as primary models; otherwise fallback routing can silently lower product quality.
- Context-control tools complement harnesses by preserving reasoning budget and compaction recovery state.
- Local policy ledgers complement sandboxes: policy decides whether an action is authorized, while sandboxes constrain what the process can physically access.
- AI-ready modernization depends-on exposing business intent and operational semantics as governed context.

### HoneyDrunk implications
- For Honeyclaw/OpenClaw, classify agent workflows by event fan-out, validation gate, context-budget risk, and pre-action policy surface before adding more subagents.
- Add behavioral evals for recurring harness failures such as skipped validation, guessed live facts, unsafe tool use, or missing source links.
- Treat Context Mode and Kontext as scouting references for context preservation and pre-action authorization, but validate hook coverage, false positives, ledger privacy, and Windows/Codex behavior locally.

### Quality notes
- Google and Thoughtworks are vendor/practitioner sources; Context Mode and Kontext are README evidence. No install tokens, private session records, model prompts, or sensitive ledger payloads were promoted.

## 2026-09-12 agent browsers and shareable agent surfaces

### Sources
- [Lightpanda Browser GitHub repo](../raw/2026-09-12-rss-tldr-devops-lightpanda-browser-github-repo.md)

### Typed entities
- `project`: Lightpanda Browser
- `language`: Zig
- `protocol`: Chrome DevTools Protocol / CDP
- `protocol`: WebDriver BiDi
- `protocol`: Model Context Protocol / MCP
- `artifact`: PandaScript

### Claims
- Lightpanda is a from-scratch headless browser for AI agents and automation, written in Zig rather than forked from Chromium/WebKit, with CDP, WebDriver BiDi, MCP, markdown/HTML/PDF/PNG dump modes, and a native agent mode that can record deterministic PandaScript for replay without a model. confidence: 1 project README source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-tldr-devops-lightpanda-browser-github-repo.md]
- Lightpanda reports much lower memory and faster execution than Headless Chrome in its own benchmark, but the README also notes platform constraints, Web Platform Test coverage, telemetry defaults, and no native Windows binary outside WSL. confidence: 1 README source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-tldr-devops-lightpanda-browser-github-repo.md]

### Explicit relationships
- Browser automation harnesses depend-on JavaScript-capable browsing, session isolation, protocol compatibility, robots/egress policy, and deterministic replay when moving from prototype to production.
- Lightpanda's PandaScript pattern complements LLM-driven browsing by turning exploratory agent sessions into auditable model-free scripts.

### HoneyDrunk implications
- If HoneyDrunk needs high-volume browser extraction or browser-agent tests, benchmark Lightpanda against Playwright/Chromium on representative pages, especially JS-heavy sites and Windows/WSL ergonomics.
- Require telemetry review, robots behavior, session isolation, and MCP permission checks before using Lightpanda in unattended sourcing or agent workflows.

### Quality notes
- Lightpanda is README evidence with self-reported benchmarks; verify locally before adopting as a browser-agent runtime.

## 2026-09-15: Persistent project coordination in beta

### Typed entities

project: Cursor Projects; concept: persistent coordinator; concept: synchronized context; concept: event subscription.

### Claims and evidence

- Cursor's beta announcement describes a persistent coordinator on cloud machines delegating implementation, with local agents for machine-specific testing. Synchronized files carry research, artifacts, knowledge, and preferences across sessions. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-cursor-projects-persistent-agent-coordination.md)
- Subscriptions can trigger work from schedules, pull requests, or communication channels. Examples include investigating before parallel implementation, incremental migration under an agreed approach, and turning recurring mistakes into lint rules. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-cursor-projects-persistent-agent-coordination.md)

### Explicit relationships

Persistent coordination uses durable shared context and event subscriptions. Delegation depends-on reviewed scope and validation; [[agent-context-management-and-session-continuity]] tracks continuity patterns.

### Decision and quality notes

Vendor beta announcement. Delegation scale and productivity observations establish neither equivalent gains nor safety or resource cost for HoneyDrunk. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which recurring work benefits from persistent coordination, and what context ownership, event permissions, local/cloud boundaries, and cost controls would qualify a trial? See [[indexes/gaps]].


## 2026-09-19: Agent controllers and durable knowledge are separate concerns

### Typed entities

person: Zichuan Xiong; concept: agent controller; concept: external verification; concept: durable knowledge graph.

### Claims and evidence

- Xiong proposes five controller categories: prompts set boundaries, instructions state goals, skills package procedures, recipes route procedures, and loops respond to external evidence. This is the author’s practitioner taxonomy, not a standard. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-agent-controllers-and-shared-knowledge.md)
- The article distinguishes textual guidance from enforcement and closes meaningful feedback loops on external authorities such as compilers, tests, or human review. It treats durable shared knowledge as a separate grounding axis; weak validation can still terminate with a wrong result. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-agent-controllers-and-shared-knowledge.md)

### Explicit relationships

Feedback loops depend-on external evidence; agent controllers use durable knowledge. See [[llm-wiki-and-knowledge-formats]] and [[agent-context-management-and-session-continuity]].

### Decision and quality notes

Conceptual guidance supports workflow design but does not demonstrate runtime enforcement or quantified reliability. It extends the existing harness/verification model without making Lore agent runtime memory. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which Honeyclaw steps need guidance, procedure routing, or externally checked feedback, and which terminating signals actually establish task success? See [[indexes/gaps]].


## 2026-09-28: Computer-use harness changes follow inspected execution failures

### Typed entities

project: H Company; project: Holo4; concept: interface switching; concept: persistent task memory; concept: failure classification; concept: benchmark trajectory.

### Claims and evidence

- H Company describes models combining screen interaction, executable code, and API/MCP calls in one workflow. Its task generator builds interactive environments with verifiable outcomes, and the team publishes benchmark trajectories for inspection. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-holo4-generalist-agent-harness.md)
- Failure classifications informed engineer-reviewed harness changes, including persistent task memory and a shell on the controlled desktop. Reported benchmark and cost comparisons differ in task releases, harnesses, and public versus private benchmark sets; they do not form a uniformly controlled comparison. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-holo4-generalist-agent-harness.md)

### Explicit relationships

Harness improvement uses failure classifications and reviewed changes; evaluation depends-on task and harness comparability. See [[agent-evaluation-and-benchmarks]] and [[agent-context-management-and-session-continuity]].

### Decision and quality notes

Vendor measurements, not reproduced outcomes or evidence of HoneyDrunk performance. Saved trajectories can support local model-versus-harness failure analysis; held-out workflows are a proposed evaluation method, not a result from this compile. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Which held-out HoneyDrunk workflows and recorded trajectories can distinguish model failures from interface-switching, task-memory, shell-access, and long-task recovery failures? See [[indexes/gaps]].


## 2026-09-29: Harness guidance and verification follow cross-service change impact

### Typed entities

project: Thoughtworks; concept: coding-agent harness; concept: progressive context; concept: impact analysis; concept: executable rule; concept: repair loop.

### Claims and evidence

- Thoughtworks proposes pre-action guidance, post-action checks, and selective human decisions. Task-scoped instructions, progressive context, explicit defaults, and structurally limited tools pair with tests, type analysis, linting, and architecture checks. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-coding-agent-harness-guidance-and-verification.md)
- Its shared-field example shows that local tests do not establish downstream compatibility. The proposal calls for impact analysis before coordinated verification, converting repeatedly violated written rules into executable checks, and returning actionable failure evidence to repair loops. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-coding-agent-harness-guidance-and-verification.md)

### Explicit relationships

Coordinated verification depends-on impact analysis; repair loops use failed-check evidence; maintained harness rules use versioning and explicit rationale. See [[ai-assisted-software-practice]].

### Decision and quality notes

Architectural proposal with an illustrative scenario, not measured proof of improved delivery outcomes. Human decision placement remains a workflow choice; this source does not impose a universal approval requirement. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which HoneyDrunk cross-service changes need wider impact analysis, and which repeatedly violated harness rules merit executable checks or removal as obsolete constraints? See [[indexes/gaps]].


## 2026-09-29: Durable event delivery is separate from authority to resume an agent

### Typed entities

project: Svix; concept: persisted workflow; concept: correlation identifier; concept: deduplication; concept: event ordering; concept: approval authority.

### Claims and evidence

- The Svix-sponsored article proposes persisting workflow state and correlation identifiers, then resuming on verified completion or approval events instead of repeated model-driven polling. Durable queues, bounded destination throughput, backoff, attempt records, and recovery after exhaustion support delivery. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-event-driven-agent-resumption-delivery-contracts.md)
- Consumers must handle duplicates and out-of-order events; stable identifiers and payload versions help prevent stale state updates. Signatures, freshness checks, and outbound destination SSRF controls address distinct risks. Applications retain approval authority and action decisions; event infrastructure transports notifications, including outbound retrieval for local agents. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-event-driven-agent-resumption-delivery-contracts.md)

### Explicit relationships

Agent resumption depends-on persisted state and application authority; delivery uses correlation, retries, and deduplication. See [[distributed-systems-patterns]] and [[azure-service-bus-and-functions-messaging]].

### Decision and quality notes

Sponsored architecture article, not independent platform evidence or proof of exactly-once business effects. Reliable transport alone does not validate a delayed approval or a workflow transition. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Can HoneyDrunk event-driven agents reconcile duplicates, reordered or stale events, retry exhaustion, approval validity, and recovery without repeating consequential effects? See [[indexes/gaps]].


## 2026-09-30: State of Agent Skills

### Typed entities

project: Vercel; project: skills.sh; concept: workflow skill; concept: registry demand.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-agent-skills-registry-demand-concentration.md) records the following attributed summary:

Vercel analyzes aggregate skills.sh registry listings and installs. Technical skills dominate supply, while demand spreads across engineering, agent workflows, operations, and writing. A small fraction of skills receives most installs; workflow skills are reusable across many jobs. The report distinguishes published listings from installation demand and compares installs per listing across categories.

### Capture interpretation for HoneyDrunk

For HoneyDrunk, prioritize reusable workflow judgment and evaluate whether a skill improves task outcomes before expanding the catalog. Registry installs indicate distribution activity, not independently verified quality, successful execution, or unique users.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Skill selection uses task-outcome evidence; install demand depends-on distribution as well as utility.

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which reusable HoneyDrunk skills improve held-out task outcomes, and how are installs distinguished from successful use? See [[indexes/gaps]].


## 2026-09-30: Introducing cf: the agentic CLI for the entire Cloudflare API

### Typed entities

project: Cloudflare; library: cf CLI; library: Wrangler; concept: schema-generated command; file: cloudflare.config.ts.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-cloudflare-schema-generated-agent-cli.md) records the following attributed summary:

Cloudflare introduces the open-beta cf CLI, generated from API schemas to cover substantially more operations than Wrangler. JSON is the default output, with command discovery intended for agents. Typed cloudflare.config.ts configuration centralizes bindings and triggers, and Vite becomes the default Workers development path. Migration can retain delegation to Wrangler for projects that need existing build behavior.

### Capture interpretation for HoneyDrunk

For HoneyDrunk, the portable pattern is schema-derived automation interfaces plus typed configuration, rather than hand-maintained command surfaces. Evaluate actual permissions, migration behavior, and target-runtime tests before relying on a beta CLI.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Agent command discovery uses API schemas; migration depends-on permissions, typed configuration, and retained build behavior.

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which schema-derived CLI operations, scoped permissions, and migration tests justify a HoneyDrunk beta-tool trial? See [[indexes/gaps]].


## 2026-10-03: Pi Durable separates durable submissions from replay-safe effects

### Typed entities

project: Earendil; library: Pi Durable; concept: durable checkpoint; concept: task ownership; concept: replay safety.

### Claims and evidence

The experimental TypeScript harness describes memory/SQLite/JSONL storage with one owning process, checkpointed model/tool/compaction tasks, requestId submission deduplication, and explicitly safe tool replay after crashes. Non-safe interrupted tools are reported to the model. Ownership trees determine bottom-up abort cleanup; background tasks outlive ordinary turn aborts. Documents share atomic commits with transcripts, and compaction preserves old records. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-pi-durable.md)

### Explicit relationships

Durability depends-on checkpoints and storage ownership; safe replay uses idempotent effects. See [[distributed-systems-patterns]].

### Decision and quality notes

Experimental API account, not independent crash testing. Exactly-once submission is not exactly-once external action: the payment example depends on external idempotency keys and refund semantics. Memoized approvals also need validity/invalidation tests; live registry replacement needs version/migration discipline. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Do HoneyDrunk harness tests cover crash windows, unsafe effects, expired approvals, ownership cancellation, background tasks, and schema/code migrations? See [[indexes/gaps]].


## 2026-10-04: Workflow controls bound autonomy

### Typed entities

project: n8n; concept: autonomous agent; concept: tool governance.

### Claims and evidence

n8n describes observe/plan/act loops with tools and memory, deterministic branching, stopping conditions, execution history, and human approval at consequential tool calls. These are vendor recommendations; memory alone does not establish drift prevention, and audit completeness needs testing. confidence: 1 source, last-confirmed 2026-10-04 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-04-rss-autonomous-ai-agents-architecture-use-cases-and-key-risks.md)

### Explicit relationships

Autonomous execution depends-on bounded tool authority and observable outcomes.

### Decision and quality notes

Single authored source; source-specific claims remain provisional. Related reports and derived queries add no independent confirmation. No HoneyDrunk integration or independently reproduced outcome is established. Open question: Which HoneyDrunk tools need scoped access, approvals, deterministic stopping conditions, and verified audit coverage? See [[indexes/gaps]].


## 2026-10-04: Programmable sandboxes retain an external controller

### Typed entities

project: Cloudflare Containers; library: Sandbox SDK; concept: Durable Object; concept: filesystem snapshot.

### Claims and evidence

Cloudflare describes the public-beta durable_object scheduling policy with runtime image/instance selection, native ctx.container controls, and immutable reusable filesystem snapshots. A Durable Object owns policy and lifecycle outside the Linux workspace. The reported 648 ms median is a linked benchmark result, not reproduced here. Legacy Container and Sandbox classes receive maintenance through December 31, 2026; deployments continue afterward but the classes stop receiving updates. confidence: 1 source, last-confirmed 2026-10-04 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-04-rss-cloudflare-containers-rebuilt-to-scale-agent-sandboxes.md)

### Explicit relationships

Sandbox lifecycle uses an external Durable Object; resumed files depend-on snapshots; rollout uses image selection at future starts.

### Decision and quality notes

Single authored source; source-specific claims remain provisional. Related reports and derived queries add no independent confirmation. No HoneyDrunk integration or independently reproduced outcome is established. Open question: Which pinned images, snapshot consistency and secret-exclusion tests, egress controls, migration checks, and startup measurements qualify HoneyDrunk sandboxes? See [[indexes/gaps]].


## 2026-10-04: Reflection needs bounded external checks

### Typed entities

project: n8n; concept: reflection; concept: self-preference bias; concept: stopping criterion.

### Claims and evidence

n8n describes generate/critique/refine loops using the same model, separate reviewers, or external tools. Same-model critique can reinforce hallucinations; tool checking depends on data quality. Explicit iteration limits bound cost and latency. Reflection may be unnecessary when a single pass meets requirements. This is design guidance without measured reliability gains. confidence: 1 source, last-confirmed 2026-10-04 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-04-rss-reflection-pattern-how-ai-agents-self-correct-in-production-n8n-blog.md)

### Explicit relationships

Reflection uses explicit criteria and bounded refinement; factual validation depends-on evidence outside the generator.

### Decision and quality notes

Single authored source; source-specific claims remain provisional. Related reports and derived queries add no independent confirmation. No HoneyDrunk integration or independently reproduced outcome is established. Open question: Which held-out HoneyDrunk tasks demonstrate reflection gains after cost, latency, and false-correction penalties? See [[indexes/gaps]].


## 2026-10-16: Behavioral harness value depends on the model and task

### Typed entities

person: Naresh Jain; project: Specmatic; project: GPT-6 Sol; project: GPT-6 Luna; concept: behavioral harness; concept: independent acceptance gate.

### Claims and evidence

- Jain reports ten paired runs per model on one greenfield Java service at low reasoning effort. An external evaluator checked 178 behaviors. Sol passed all ten runs with and without the development harness; Luna passed three without and ten with it. The harness combined specifications/examples with executable feedback, so their separate contributions were not isolated. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-are-harnesses-worth-the-cost.md)
- The harness increased measured token use and elapsed time for both models. Reported API-equivalent generation costs put harnessed Luna below unharnessed Sol, but exclude harness authoring, maintenance, and human repair. A final-gate-only condition was proposed rather than measured. Ten successes do not establish long-run reliability. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-are-harnesses-worth-the-cost.md)
- Failures included deferred-request recovery, missing monitor links, message-header/payload conformance, and configuration mismatches. Expectations came from supplied contracts and fixtures independent of generated implementation tests; agents were instructed to preserve them. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-are-harnesses-worth-the-cost.md)

### Explicit relationships

Behavioral verification uses independent contracts and side-effect observations; feedback cadence depends-on measured failure patterns. This evidence informs [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Single practitioner experiment with an unusually complete brief. Do not turn its model ranking or cost estimate into a default. Compare accepted outcomes, latency, repair, and maintenance on representative local work. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk tasks justify continuous feedback versus a final acceptance gate after including failed attempts, human repair, and harness maintenance? See [[indexes/gaps]].


## 2026-10-23: Durable harness recovery distinguishes completed calls from uncertain side effects

### Typed entities

project: durable-harness; project: Workflow SDK; concept: World backend; concept: intent log; concept: replay policy; concept: durable document.

### Claims and evidence

- Vercel describes recording call intent and outcomes in a durable log, with a queued turn resuming on another worker after failure. Recorded completed results are reused; interrupted tools marked safe can be replayed, while other interrupted calls return an uncertain outcome to the model. Mirrored harness session records rebuild transcripts independently of worker lifetime. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-making-every-harness-durable.md)
- The article separates session logs/documents from execution workspaces: virtual files can live in log-backed documents, scratch files can be turn-local, and real shells use per-session sandboxes with persistent workspace drives. World abstracts storage, queue, and streaming with local and hosted backends. Credentials for host-side tools need not enter the sandbox. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-making-every-harness-durable.md)

### Explicit relationships

durable-harness uses logged outcomes and queue-backed recovery; safe side effects depend-on application idempotency and outcome reconciliation. See [[distributed-systems-patterns]] and [[agent-context-management-and-session-continuity]].

### Decision and quality notes

Vendor architecture announcement, not a crash-injection test. The refund wording about never running twice means the described runtime avoids automatic replay of uncertain calls; it is not proof of global exactly-once effects if a provider committed before logging, or the model later issues another request. Recorded completion and actual provider completion differ in a crash window. Verify authority again after restore; durable state does not grant fresh permission. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which durable-agent tests cover crashes before/after provider commit and log commit, uncertain outcomes, idempotency keys, restored authority, document consistency, and isolated workspace recovery? See [[indexes/gaps]].


## 2026-10-23 consolidation: reliability uses explicit controls outside model reasoning

Execution reliability needs explicit non-model control mechanisms as well as model reasoning. Meta's thin router supplies sequencing/reliability gates, Docker's factory architecture supplies environmental authority boundaries, and Vercel's durable harness supplies recorded outcomes and recovery policy. confidence: 3 sources, last-confirmed 2026-10-23 (complete archived accounts reviewed; no independent execution). [Meta account](../raw/2026-10-21-rss-the-thin-orchestrator-how-we-made-our-ai-agents-more-reliable-by-givin.md), [Docker architecture](../raw/2026-10-21-rss-from-baseline-to-secure-software-factory-securing-the-systems-that-bui.md), [Vercel recovery design](../raw/2026-10-21-rss-making-every-harness-durable.md).

This strengthens the shared design rationale, not one vendor stack, numerical benefit, complete security boundary, or exactly-once guarantee. These sources address different failure modes and are not replications of the same experiment. Unreinforced product-specific claims remain weaker, provisional evidence. Relationships: runtime reliability depends-on explicit state, authority, and failure policies; see [[multi-agent-architectures]] and [[ai-coding-agent-security]].


## 2026-10-25: Fleet remediation uses deterministic health evidence and reviewed learning

### Typed entities

person: Jeff Liu; project: Windows 365; project: MARS; project: Aspire; library: Microsoft Agent Framework; library: GitHub Copilot SDK; concept: Metric Engine; concept: readiness gate; decision: reviewed skill promotion.

### Claims and evidence

- The Windows 365 account describes MARS applying check, plan, fix, validate, and learn stages to individual repositories. C# metrics define health using local file/AST evidence or external build/PR snapshots. Structured plans precede fixes; per-repository sessions use scoped tools, and existing end-to-end cloud tests validate proposed changes. Aspire multi-repository support is a custom extension of its primitives, not a built-in multi-repository feature. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-aspire-multi-repo-rollout-at-scale-with-agentic-ai.md)
- The reliability baseline pins tooling, uses shared AppHost fixtures, waits on resource readiness, captures resource logs, and implements service-specific readiness behind standard endpoints. A local healthy process or file metric is not equivalent to a completed cloud gate. Playground fixtures replace external DevOps responses while exercising the same orchestration paths. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-aspire-multi-repo-rollout-at-scale-with-agentic-ai.md)
- Repeated successful recipes from at least three repositories become AUTO-LEARNED proposals for human review before entering skills. The account describes both fleet convergence/stall termination and local max_iterations edges, so its no-fixed-iteration wording does not establish an unbounded local retry policy. Reported 50-plus onboarded repositories and estimated 4–8 hours saved per repository are author-reported outcomes, not a controlled productivity comparison. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-aspire-multi-repo-rollout-at-scale-with-agentic-ai.md)

### Explicit relationships

MARS uses Aspire resources, deterministic metrics, and graph workflows; promotion depends-on external validation and human review. This extends [[microsoft-dotnet-ai-stack]] and [[multi-agent-architectures]].

### Decision and quality notes

Vendor engineering case study. The two 700-plus test descriptions do not establish an independently reconciled denominator for MARS-only versus target-service tests. Full conversation tracing in the example is privacy-sensitive and is not adopted as a default; secret parameters and operational dashboard commands need separate authorization controls. No live fleet, CI run, or package was inspected. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which HoneyDrunk rollout proves per-repository isolation, independently protected health gates, bounded retries, cloud-result freshness, reviewed recipe promotion, and privacy-filtered traces? See [[indexes/gaps]].


## 2026-10-25: Sensible Harness treats generated agent guidance as a tested artifact

### Typed entities

project: Sensible Harness; project: Thoughtworks; concept: template drift; concept: acceptance gate; concept: blocked QA scenario; concept: task cost accounting.

### Claims and evidence

- Thoughtworks describes runtime-neutral guidelines, rendered skill templates, committed outputs, template-drift CI, and prose tests. Business-analysis, developer, and QA roles exchange requirements, approved plans, implementation, and assessments through explicit workflow gates. QA marks unexecuted scenarios blocked rather than passed. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-how-sensible-harness-can-help-teams-create-an-ai-first-delivery-environment.md)
- The developer flow records acceptance criteria in an approved plan, uses TDD cycles and conventional commits, and checks CI after PR creation and review-comment changes. Model routing is assigned per skill, and model-rate cost estimates are posted per task. The article describes repository-relative A–F audits across ten dimensions, without supplying an independent audit-accuracy or delivery-productivity evaluation. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-how-sensible-harness-can-help-teams-create-an-ai-first-delivery-environment.md)

### Explicit relationships

Sensible Harness uses versioned templates and explicit role handoffs; decision usefulness depends-on acceptance evidence and honest blocked-state reporting. See [[ai-assisted-software-practice]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Internal tool/hackathon account. Claims that gates cannot be skipped remain unverified without implementation and bypass tests. Model-rate reports are not total delivery cost including maintenance, human time, subscriptions, and retries. The source workflow does not change HoneyDrunk approval or ticket policy. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which harness pilot verifies template drift, acceptance-criteria coverage, gate bypass resistance, truthful blocked QA states, and full accepted-outcome cost? See [[indexes/gaps]].


## 2026-10-25 consolidation: explicit control mechanisms gain broader design support

The October 23 design rationale is reinforced by two additional authored accounts: MARS uses deterministic metrics and reviewed learning, and Sensible Harness uses tested rendered guidance and workflow checkpoints. Together with the earlier Meta router, Docker authority-boundary, and Vercel recovery accounts, five sources describe explicit mechanisms outside model reasoning. confidence: 5 sources, last-confirmed 2026-10-25 (archived accounts synthesized; no independent execution). [MARS](../raw/2026-10-25-rss-aspire-multi-repo-rollout-at-scale-with-agentic-ai.md), [Sensible Harness](../raw/2026-10-25-rss-how-sensible-harness-can-help-teams-create-an-ai-first-delivery-environment.md), [Meta](../raw/2026-10-21-rss-the-thin-orchestrator-how-we-made-our-ai-agents-more-reliable-by-givin.md), [Docker](../raw/2026-10-21-rss-from-baseline-to-secure-software-factory-securing-the-systems-that-bui.md), [Vercel](../raw/2026-10-21-rss-making-every-harness-durable.md).

This strengthens a shared design rationale, with moderate confidence for scouting. The accounts address different failure modes and are not replications of one experiment or proof of complete containment, numerical savings, or exactly-once effects. Source-specific product claims remain provisional. Relationships: harness reliability depends-on explicit artifacts, authority, state, and failure policy; see [[multi-agent-architectures]] and [[ai-coding-agent-security]].


## 2026-10-27: A software-factory readiness verdict must prove every expected lane completed

### Typed entities

project: Kiro Crew; file: prepare-pr skill; concept: trusted review workflow; concept: PR readiness; concept: review retrospective; decision: bounded correction loop.

### Claims and evidence

- Kiro describes isolated product testing plus role/model-varied review, severity-based findings, and a readiness aggregation that means every expected lane ran and passed. A lack of failing statuses is explicitly insufficient when checks may not yet have run. Fork-controlled code, paths, and symlinks are treated as untrusted; review rules and credentials belong on the trusted side. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-keeping-a-software-factory-stable-at-1-000-prs-a-week.md)
- The prepare-pr loop checks findings against code, fixes real problems, answers disputed ones with evidence, and rereads CI after a push. Retrospectives and a conductor revisit changes that grow across rounds; release-level product tests and post-merge security checks remain separate from PR readiness. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-keeping-a-software-factory-stable-at-1-000-prs-a-week.md)
- The account describes risk-tiered automatic merges for simple changes and continuing work on coverage, security scans, own-host tests, and process. Its weekly volume and coverage figures do not establish independent quality, realized cost, or applicability to another team. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-keeping-a-software-factory-stable-at-1-000-prs-a-week.md)

### Explicit relationships

Readiness depends-on complete expected-lane accounting and trusted rules; review convergence uses bounded feedback and proportional fixes. See [[github-actions-platform-operations]] and [[ai-assisted-software-practice]].

### Decision and quality notes

Vendor engineering account. No Kiro workflow was executed and no HoneyDrunk gate, merge policy, hosting, or feature-approval process is changed. The smallest-fix advice remains bounded by reachable security, crash, and data-loss problems; it does not establish that any local attacker is irrelevant. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which readiness aggregator fails closed on absent/skipped/stale lanes, separates untrusted artifacts from judge authority, bounds repair growth, and validates packaged real-user flows? See [[indexes/gaps]].


## 2026-10-27: Harness guidance evaluates the complete task environment rather than the model alone

### Typed entities

project: Thoughtworks; concept: agent harness; concept: context engineering; concept: task state; concept: feedback sensor; concept: effective permission.

### Claims and evidence

- Thoughtworks defines a harness as the environment supplying context, tools, instructions, state, and feedback around a model. Frameworks/SDKs can be components; appropriate research, coding, and enterprise harnesses need different tools and constraints rather than one universal checklist. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-what-is-an-ai-agent-harness-a-practical-guide.md)
- The guide calls for realistic whole-agent task evaluation, visible failures, recoverable progress, bounded action permissions, and executable checks. More context or a stronger model alone does not establish a better task outcome. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-what-is-an-ai-agent-harness-a-practical-guide.md)

### Explicit relationships

Agent performance depends-on model, context, tools, environment, and feedback; effective authority depends-on enforced runtime boundaries. See [[agent-context-management-and-session-continuity]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Conceptual practitioner guide reinforcing existing vocabulary, not new benchmark evidence or proof that a Markdown rule is enforced. Retained in the canonical harness article; no duplicate concept page or new framework is introduced. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which representative harness task suite measures completion, intervention, recovery, permission boundaries, context limits, and total accepted-outcome cost separately from model scores? See [[indexes/gaps]].


## 2026-10-27 consolidation: complete gates strengthen the explicit-control design rationale

The five authored accounts retained in the October 25 consolidation are reinforced by the Claude Code layered-review account and Kiro readiness account: both make executed checks, review boundaries, and recovery mechanisms explicit. confidence: 7 sources, last-confirmed 2026-10-27 (archived authored accounts synthesized; no independent execution). [Earlier five-source consolidation](#2026-10-25-consolidation-explicit-control-mechanisms-gain-broader-design-support), [Claude Code](../raw/2026-10-27-rss-how-the-claude-code-team-does-code-review.md), [Kiro](../raw/2026-10-27-rss-keeping-a-software-factory-stable-at-1-000-prs-a-week.md).

This is moderate support for a design rationale across distinct authored accounts, not seven replications of one experiment. The conceptual Thoughtworks guide is consistent but adds no independent measurement and is not counted again. Product-specific safety, throughput, revert-rate, and cost claims remain provisional. Harness reliability depends-on complete external checks and explicit state/authority/recovery policy; see [[ai-assisted-software-practice]] and [[agent-evaluation-and-benchmarks]].


## 2026-11-01: Droid separates programmatic tool execution from benchmark and recovery claims

### Typed entities

project: Factory Droid; concept: programmatic tool calling; concept: prompt cache; concept: bounded recovery; concept: accepted-outcome cost. file: raw/2026-10-31-rss-droid-1-0-building-a-frontier-harness.md.

### Claims and evidence

- Factory describes a JavaScript Script tool with no ambient filesystem/network access, mediated tool calls, bounded printed output, concurrent independent calls, and background completion. Raw results remain program variables or searchable logs rather than all entering model context. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-droid-1-0-building-a-frontier-harness.md)
- Its harness account combines append-only prompt caching, lazy tool discovery, measured startup work, bounded stream retries, repeated-call detection, and larger compaction summaries. Proposed changes run across affected model families and require engineer review. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-droid-1-0-building-a-frontier-harness.md)
- Factory reports Terminal-Bench 4 comparisons with three trials per task, per-passed-task cost/time, and special rerun/moderation/substitution rules. The same-model Sol comparison is cheaper but about 10% slower than Codex; the headline efficiency claim is not a universal latency win. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-droid-1-0-building-a-frontier-harness.md)

### Explicit relationships

Programmatic execution uses deterministic checks around model-authored programs; performance depends-on task, model, cache reuse, tool costs, and benchmark selection. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor experiment and production telemetry, not independent replication. Direct-call examples include modeled estimates; tokenizer/model changes complicate base-prompt comparisons. Mediation alone does not prove tool authorization or containment. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which whole-task harness evaluation measures success, unsafe side effects, cache reuse, tail latency, recovery, and full accepted-outcome cost across model families? See [[indexes/gaps]].


## 2026-11-01: Junior routes enforced behavior through egress policy and event watches

### Typed entities

project: Junior; project: Sentry; concept: credential proxy; concept: operation policy; concept: idempotent PR tool; concept: event watch. file: raw/2026-11-01-rss-a-little-determinism.md.

### Claims and evidence

- The Junior account places actual credentials at an egress proxy, with signed short-lived sandbox context and operation-tagged trusted-tool calls. It describes denying alternative PR-creation paths so a native tool owns footer insertion and idempotency, while preserving other shell work. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-a-little-determinism.md)
- PR creation automatically registers watches for checks/review/closure events to resume work rather than repeatedly polling. Workspace-specific sandbox selection routes repository setup; replacing a sandbox can lose local state and is a recovery tradeoff, not universal safe reconstruction. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-a-little-determinism.md)

### Explicit relationships

Predictable task behavior depends-on enforced operation policy and authenticated event delivery; credential injection uses the proxy. See [[ai-coding-agent-security]] and [[multi-agent-architectures]].

### Decision and quality notes

Practitioner implementation account; its broad claim that all outbound traffic passes policy is not an independent bypass audit. Event authenticity, duplication, head freshness, costs, and local-state durability need tests. Source examples do not authorize installing these controls here. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which egress/watch tests cover alternate HTTP/GraphQL operations, actor binding, replayed events, exact-head freshness, duplicate PR requests, sandbox state loss, and credential destination limits? See [[indexes/gaps]].


## 2026-11-01: Agent speed needs full-session profiling rather than inference-only comparisons

### Typed entities

concept: time to first token; concept: decode throughput; concept: thinking budget; concept: tool latency; concept: suspend/resume. file: raw/2026-11-01-rss-making-agents-fast-what-i-ve-learnt-over-the-last-12-months.md.

### Claims and evidence

- The practitioner guide distinguishes first-token latency, output-token rate, thinking budget, and cache reuse. It argues full task duration also includes tools, process startup, storage/network behavior, provisioning, and resume; a faster inference tier only accelerates its fraction of work. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-making-agents-fast-what-i-ve-learnt-over-the-last-12-months.md)
- The account recommends measuring repeated process/shell startup, oversized tool results, polling, snapshot storage, memory pressure, and time from resume to a useful request. Tools that expose the needed operation directly can remove repeated work; independent calls may run concurrently where dependencies permit. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-making-agents-fast-what-i-ve-learnt-over-the-last-12-months.md)

### Explicit relationships

Task latency depends-on the complete critical path and quality target; asynchronous completion can supersede wasteful polling. See [[agent-context-management-and-session-continuity]].

### Decision and quality notes

Practitioner heuristics and illustrative timings, not controlled provider or hardware comparisons. Retain privacy-safe observable traces; private reasoning traces are not required telemetry. Reducing thinking budget or stopping background processes requires workload/state checks. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which task traces separate inference, tools, startup, IO, polling, and resume latency while retaining completion quality, recovery state, and total cost? See [[indexes/gaps]].


## 2026-11-01 consolidation: bounded recovery and operation policy reinforce explicit controls

The seven authored accounts in the October 27 consolidation are reinforced by Factory's reviewed cross-model changes/bounded recovery and Junior's operation policy/event watches. confidence: 9 sources, last-confirmed 2026-11-01 (archived authored design accounts; no independent execution). [Earlier seven-source synthesis](#2026-10-27-consolidation-complete-gates-strengthen-the-explicit-control-design-rationale), [Factory](../raw/2026-10-31-rss-droid-1-0-building-a-frontier-harness.md), [Junior](../raw/2026-11-01-rss-a-little-determinism.md).

This gives moderate support to the shared design rationale that reliability depends-on explicit state, authority, recovery, and verification outside model reasoning. It is not nine replications, a pooled benchmark, or proof of complete containment. Martin Alderson's heuristics are consistent context rather than another measured replication. Unreinforced product claims retain provisional confidence; no existing claim date is refreshed by bibliography growth.


## 2026-11-05: Harness ownership includes versioned evaluation and reversible self-improvement

### Typed entities

project: Thoughtworks; concept: harness product owner; concept: versioned task evaluation; concept: plugin provenance; decision: reviewed self-improvement proposals. file: raw/2026-11-05-rss-the-harness-is-a-product.md.

### Claims and evidence

- Thoughtworks frames the harness as instructions, tools, permissions, sandbox, context policy, state, orchestration, evaluation, and telemetry. Treating these as one maintained product gives users a version, dependency lifecycle, support policy, and accountable owner. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-the-harness-is-a-product.md)
- The article proposes representative real-work task suites versioned with the harness, with quality, total cost, latency, and sampled human judgment. Tokens, accepted suggestions, and test passes alone are insufficient outcome measures; its suggested 20-30 tasks is an example rather than a validated universal sample size. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-the-harness-is-a-product.md)
- Self-improvement requires measurable evaluation, attributed/reviewable changes, and rollback. The proposed boundary automates suggestions while preserving approval, and enterprise operation adds scoped identity, provenance checks, enforced sandbox defaults, residency/routing policy, and version-linked telemetry. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-the-harness-is-a-product.md)

### Explicit relationships

Harness change acceptance depends-on owned outcome evaluation and reversible provenance; plugin reuse depends-on compatibility and lifecycle management. See [[agent-evaluation-and-benchmarks]] and [[ai-coding-agent-security]].

### Decision and quality notes

Practitioner strategy article, not measured proof of a standard plugin format or that any cost increase rules out improvement. Cost/quality tradeoffs need explicit local targets. This supports existing harness vocabulary without establishing a new HoneyDrunk process. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which owner and versioned task set judge harness changes using accepted outcomes, latency, full cost, human review, provenance, permission tests, and rollback evidence? See [[indexes/gaps]].


## 2026-11-05: Sandbox checkout placement changes Git access, dependency isolation, and handoff

### Typed entities

project: Docker Sandboxes; project: sbx; concept: host mount; concept: linked Git worktree; concept: independent clone; concept: mountless project; decision: preserve work before sandbox removal. file: raw/2026-11-05-rss-where-should-your-code-live-in-a-docker-sandbox.md.

### Claims and evidence

- Docker distinguishes direct writable host mounts, separate host worktrees, clone mode, and mountless repositories. Direct mounts expose agent edits to the host editor but also share branch state and dependency files; native dependencies can conflict across Linux and Windows/macOS. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-where-should-your-code-live-in-a-docker-sandbox.md)
- Mounting only a linked worktree can leave its external Git metadata unavailable inside the sandbox: editing remains possible while Git operations belong on the host. Clone mode instead mounts host source read-only and creates an independent agent clone with Git, branch, and dependency state; committed results need an explicit fetch/push handoff. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-where-should-your-code-live-in-a-docker-sandbox.md)
- Mountless project sandboxes can persist across sessions and contain internal worktrees. Those tasks still share tools and services, so branches isolate file histories only when paired with separate working directories, and independent environments require separate sandboxes. Removing a sandbox deletes work stored only there. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-where-should-your-code-live-in-a-docker-sandbox.md)

### Explicit relationships

Git availability depends-on reachable metadata; safe concurrency depends-on working-directory plus service isolation; durable handoff uses committed/copied results before environment deletion. See [[git-storage-and-version-control-infrastructure]] and [[ai-coding-agent-security]].

### Decision and quality notes

Official workflow account, not a containment audit or guarantee that host-visible edits/dependencies are isolated. Preview port publication is an explicit network exposure choice. No sandbox, mount, port, branch, or dependency installation was created from source instructions. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which sandbox workflow validates linked metadata access, host dependency separation, concurrent service ownership, branch handoff, preview exposure, and recovery of unpushed work before deletion? See [[indexes/gaps]].

### Consolidation: versioned guidance and explicit execution boundaries

Three captures from Thoughtworks, Microsoft, and Docker reinforce the design rationale that guidance delivery, task execution, and change validation need explicit ownership and artifacts. Thoughtworks describes harness lifecycle/evaluation, Microsoft describes version-matched package guidance with model-specific evaluation, and Docker describes checkout/environment tradeoffs. confidence: 3 sources, last-confirmed 2026-11-05 (moderate confidence for a shared design rationale; archived accounts synthesized). [Thoughtworks](../raw/2026-11-05-rss-the-harness-is-a-product.md), [Microsoft](../raw/2026-11-05-rss-delivering-skills-in-nuget-packages.md), [Docker](../raw/2026-11-05-rss-where-should-your-code-live-in-a-docker-sandbox.md).

This strengthens rationale-level support, not source-specific benchmark, interoperability, or containment claims. The earlier Thoughtworks guide is related same-organization evidence rather than independent replication. Unreinforced product claims above remain provisional. Harness lifecycle depends-on versioned guidance, execution-state boundaries, and outcome evidence; no new HoneyDrunk process is established by this synthesis.

## 2026-11-11: Long-horizon recovery needs domain state and authority beyond durable replay

### Typed entities

project: Temporal; project: Cloudflare Workflows; concept: entity workflow; concept: process workflow; concept: durable log; decision: bounded action authorization. file: raw/2026-11-11-rss-long-horizon-agents-and-durable-execution.md.

### Claims and evidence

- The Stock Replenisher example records model and external-tool results as durable steps while deterministic local state logic replays. Durable waits and timers survive process loss; an entity owns stable addressing and serializes finite process workflows for its business object. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-long-horizon-agents-and-durable-execution.md)
- Unrecorded external actions may execute again. Stable business idempotency keys and receiver deduplication are required; a failed call can still have changed the provider, so uncertain outcomes need reconciliation or domain compensation rather than an assumed rollback. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-long-horizon-agents-and-durable-execution.md)
- The harness filters allowed tools and checks approval provenance and current facts at execution. Expiry, re-reading before commitment and explicitly approved ranges handle stale decisions; supplier text cannot grant manager authority. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-long-horizon-agents-and-durable-execution.md)
- Recorded history is a compatibility contract: rules and state/step schemas need versioned replay and planned retirement. A fresh history bounds replay work, but carried business state and the separate context shown to the model still need retention and relevance policies. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-long-horizon-agents-and-durable-execution.md)

### Explicit relationships

Durable agents depend-on replay, idempotent receivers and current authorization; memory retrieval uses a separate context policy. See [[distributed-systems-patterns]] and [[agent-context-management-and-session-continuity]].

### Decision and quality notes

Practitioner design with Temporal and Cloudflare examples, not a turnkey implementation. The shown relay only forwards to an active workflow; late approvals and ownership must bind to the intended immutable operation. Splitting cancellation messaging and cancellation effects needs separate reconciliation. Measured local/deployed wake times are not general SLAs, and carrying an ever-growing outcomes list does not bound all state. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which durable-agent fault tests bind late messages to operation identity, reconcile lost acknowledgements, preserve approvals across code versions, bound retained state and prevent duplicate effects after retries or compensation? See [[indexes/gaps]].

## 2026-11-11: An AI gateway needs semantic cache isolation and policy-aware budget fallback

### Typed entities

project: Heimdall; library: Microsoft Presidio; library: spaCy; concept: semantic cache; concept: budget guard; concept: complexity router; decision: explicit fallback policy. file: raw/2026-11-11-rss-we-built-an-ai-control-plane-to-reduce-llm-expenses-and-prevent-data-l.md.

### Claims and evidence

- The Thoughtworks hackathon account describes a proxy combining fail-closed PII scrubbing, semantic caching, complexity routing, budget-driven model fallback and OpenTelemetry. Scrubbing and complexity scoring are reported as parallel work, while outbound transmission must still depend on successful scrubbing. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-we-built-an-ai-control-plane-to-reduce-llm-expenses-and-prevent-data-l.md)
- A four-week pilot with six people reports 36.4% of requests reaching paid APIs, 34.2% cache hits and 4,170 prevented leaks. These are author-reported counters with no supplied detector ground truth or task-quality control; avoided paid requests are not measured total-cost savings. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-we-built-an-ai-control-plane-to-reduce-llm-expenses-and-prevent-data-l.md)
- The cache strips IDE metadata and budget fallback can change providers/models, including local inference. Whether a path or cursor is irrelevant depends on the task, and a cheaper/local route does not prove equivalent authorization, privacy, correctness or zero operating cost. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-we-built-an-ai-control-plane-to-reduce-llm-expenses-and-prevent-data-l.md)

### Explicit relationships

Gateway policy depends-on identity, task context and approved model/data destinations; budget fallback does not supersede hard spending or security constraints. See [[enterprise-agent-business-semantics]], [[ai-coding-agent-security]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Small author-operated pilot. Treat the 14 ms overhead, price ratios and prevention counts as scoped observations, not guarantees. A fail-closed scrubber must gate every cache/provider path; sensitive cache keys, content isolation, stale answers and fallback quality need tests. No gateway or routing policy was installed. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which gateway replay verifies tenant/task-aware cache keys, scrubber fail-closed behavior, detector precision/recall, full local/cloud cost, quality-preserving fallback and enforceable hard budget limits? See [[indexes/gaps]].


## 2026-11-14: Reviewed instrumentation plans connect agent work to executable feedback

### Typed entities

project: LoongSuite; concept: execution-plan.md; concept: framework extension point; concept: feedback loop; decision: human plan review.
file: raw/2026-11-14-rss-building-an-agent-harness-for-otel-instrumentation-with-genai-semantic.md.

### Claims and evidence

- The LoongSuite account locates human review before implementation and at the resulting PR. A registry violation returns work to coding; a clean conformance run proceeds to runtime soak. Engineers can interrupt the lead to revise the plan, while framework-specific mapping and unobservable internals remain explicit limits. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-building-an-agent-harness-for-otel-instrumentation-with-genai-semantic.md)

### Explicit relationships

Agent implementation depends-on a reviewed plan and executable evidence; additional workers do not supersede framework expertise. Canonical telemetry contracts and the source are maintained in [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Same report as the telemetry page, not a second corroborating source or evidence that a multi-agent arrangement beats a single agent. No harness was implemented or operated. Source-specific claims remain provisional; recaptures and derived queries add no independent support.


## 2026-11-19: Sandbox web access can be brokered through one service

### Typed entities

project: Docker Sandboxes; project: Firecrawl; library: firecrawl-py; concept: sandbox kit; concept: credential proxy; concept: egress policy; file: raw/2026-11-16-rss-give-sandboxed-agents-live-web-access-with-the-firecrawl-kit-for-docke.md.

### Claims and evidence

- Docker describes an experimental Early Access mixin with install, credential, network-policy and context capabilities, pinning firecrawl-py 4.44.0 and separating registry install access from runtime api.firecrawl.dev access. A host proxy injects the real service key. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-give-sandboxed-agents-live-web-access-with-the-firecrawl-kit-for-docke.md)
- The kit adds allow rules without narrowing existing ones. Organization policy can deny the service; media storage hosts are excluded; exhausted-credit HTTP 402 stops retries. Unattended creation needs a preapproved credential binding. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-give-sandboxed-agents-live-web-access-with-the-firecrawl-kit-for-docke.md)

### Explicit relationships

Brokered retrieval depends-on effective global/organization policy and credential bindings. See [[ai-agent-identity-and-workload-auth]] and [[agentic-retrieval-and-search]].

### Decision and quality notes

Vendor walkthrough, not a tested install. Its displayed latest-release scrape is historical. One allowed service host can fetch arbitrary third-party content and does not establish content trust or confidentiality. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which pinned kit verifies inherited allow rules, organization denial, placeholder-only secrets, unattended binding, retrieval privacy, blocked media and stop-on-credit-exhaustion? See [[indexes/gaps]].


## 2026-11-19: kagent 1.0 separates conversation lifecycle from worker placement

### Typed entities

project: kagent 1.0; project: Agent Substrate; project: agentgateway; project: Kubernetes; concept: actor identity; concept: sandbox snapshot; file: raw/2026-11-17-rss-agent-substrate-in-production-announcing-kagent-1-0.md.

### Claims and evidence

- Solo.io announces kagent/Substrate 1.0 with actors on warm workers, idle snapshots/resume, per-actor identity and gVisor or microVM isolation. Substrate handles placement; kagent adds users, ownership, conversations, revisions and approval resume. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-agent-substrate-in-production-announcing-kagent-1-0.md)
- Ingress/egress gateways authenticate and enforce policy, injecting supported upstream credentials outside the sandbox. The announcement calls 0.x to 1.0 a new API/runtime needing a fresh install; the Managed Agents self-hosted integration remains experimental. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-agent-substrate-in-production-announcing-kagent-1-0.md)
- No idle actor compute is not zero platform/storage cost. Gateway-held credentials reduce raw-secret exposure but do not stop every malicious use of permitted authenticated APIs. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-agent-substrate-in-production-announcing-kagent-1-0.md)

### Explicit relationships

kagent uses Substrate; isolation depends-on sandbox, identity and gateway policy. See [[ai-agent-identity-and-workload-auth]] and [[kubernetes-platform-governance-and-cicd]].

### Decision and quality notes

First-party release/customer account, not independent scale or isolation acceptance. June capability reports remain historical; no cluster installed. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which pinned 1.0 pilot verifies revision-bound conversations, snapshot recovery, identity continuity, approval resume, egress denial and total fleet/storage cost? See [[indexes/gaps]].


## 2026-11-19: Always-on experience uses short durable event-driven runs

### Typed entities

project: Anthropic; concept: event inbox; concept: timer; concept: durable memory; concept: deferred tool call; concept: outbox; file: raw/2026-11-17-rss-building-always-on-agents.md.

### Claims and evidence

- Anthropic describes a durable inbox with status/source-ID deduplication, one active worker per inbox and batched events. Timers live separately; a scheduler enqueues due work, and agents sleep between runs. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-building-always-on-agents.md)
- Durable memory preserves instructions, notes, reported messages and progress across workers, using pointers for retrievable external facts. Deferred calls save a session awaiting user input; a formal outbox is optional for pacing and recoverable delivery. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-building-always-on-agents.md)
- The permission design keeps credentials in a proxy and retains human decisions for sensitive actions. Its illustrative timer sequence does not itself prove atomic advancement/enqueue, exactly-once tool effects or duplicate-safe delivery. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-building-always-on-agents.md)

### Explicit relationships

Continuity depends-on durable event/state ownership; quiet delivery uses outcome evaluation. See [[distributed-systems-patterns]], [[agent-context-management-and-session-continuity]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

First-party architecture guidance, not complete recovery/concurrency code. Vendor model-cost examples are not current model recommendations. No schedule, agent, memory policy or message changed. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which crash/concurrency suite proves worker ownership, atomic timer enqueue, duplicate-safe effects, bound deferred approvals and quiet recoverable delivery? See [[indexes/gaps]].


<a id="resolution-2026-11-19-kagent-scope"></a>

### Release scope resolution

Select the newer 1.0 announcement for reported policy/injection availability; retain June as history. The release remains untested here and the self-hosted Managed Agents path is explicitly experimental. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [release capture](../raw/2026-11-17-rss-agent-substrate-in-production-announcing-kagent-1-0.md)


## 2026-11-19: eve 1.0 separates durable harness state from tenant authority

### Typed entities

project: eve 1.0; project: Workflow SDK; project: Vercel Sandbox; concept: tenant scope; concept: durable step; concept: trace privacy; file: raw/2026-11-19-rss-introducing-eve-1-0.md.

### Claims and evidence

- Vercel announces eve 1.0 with an owned model/tool harness, durable steps, resumable tools, multiplayer approvals, dynamic capabilities and optional managed Workflow/Sandbox hosting. Applications still authenticate users and define tenant memory, credentials and approval policy. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-introducing-eve-1-0.md)
- The capture distinguishes transient in-memory fileMemory in local development from configured private Blob persistence. Trace collection, per-destination redaction and metadata-only private production conversations have distinct scopes. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-introducing-eve-1-0.md)
- The linked hosted stress table reports a 414ms median and 633ms p95 for a 100-turn immediate mock-model/no-tool workload, not real-model task latency. A nearby 626ms sentence conflicts with the table; estimated workflow storage cost excludes general model/tool totals. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-introducing-eve-1-0.md)

### Explicit relationships

Durable agents use Workflow state; isolation depends-on tenant/session mappings and configured credentials. See [[agent-context-management-and-session-continuity]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor GA/customer account, no deployment or upgrade validation. Stable/experimental APIs have different change rules; beta migration covers saved history as well as code. Reported productivity and cost savings remain scoped claims. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which pinned eve upgrade rehearsal verifies saved history, tenant memory/approval isolation, restart recovery, trace redaction and real-model end-to-end cost/latency? See [[indexes/gaps]].


### Source interpretation resolution: eve latency

Prior source value retained: an accompanying caption gives a 626ms median.

superseded-by: [scoped table interpretation](#resolution-2026-11-19-eve-latency); timestamp: 2026-11-19T07:37:01-05:00; reason: The dated linked stress-run table and main paragraph agree on 414ms, while the isolated caption conflicts.

<a id="resolution-2026-11-19-eve-latency"></a>

Selected interpretation: 414ms is the reported median for the described mock-model/no-tool workload, with 633ms p95. The 626ms caption remains a preserved source discrepancy, not a second independently measured result. confidence: 1 source, last-confirmed 2026-11-19 (archived table/caption review; no benchmark execution). [capture](../raw/2026-11-19-rss-introducing-eve-1-0.md)


## 2026-11-23: Skill improvement separates evidence, proposal, verification and activation

### Typed entities

project: Perplexity Brain; concept: procedural skill; concept: proposal activation; concept: held-out replay; concept: control session; file: raw/2026-11-23-rss-self-improving-skills.md.

### Claims and evidence

- Perplexity describes session-linked skill-load/diagnostic evidence followed by reflection proposals and validation. Personal skill creation requires two independent occurrences; an existing-skill update can use one grounded occurrence. Changes are proposed rather than directly applied, scoped to one change per skill/run, and automatically created personal skills are capped at ten. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-self-improving-skills.md)
- Built-in revisions use sanitized training-eligible evidence, synthetic connector-free failure scenarios hidden from the improvement agent, paired replay including controls and human approval before canonical activation. Personalization changes instructions/context rather than model weights. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-self-improving-skills.md)
- The reported eight-week randomized production experiment separates overall tool-call failures from foreground-only failures and user dissatisfaction; a smaller offline evaluation and one built-in case study have different denominators. These author-reported results do not establish general task success or authorize another runtime to retain private sessions. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-self-improving-skills.md)

### Explicit relationships

Procedural improvement depends-on grounded evidence and held-out verification; activation uses scope-specific authorization. See [[llm-wiki-and-knowledge-formats]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor account, no independent replay or automatic memory/skill change here. Session content, personal workflows and private metadata are not imported. This is a researched mechanism, not a new Lore operating rule. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which consented skill-revision experiment verifies evidence independence, sanitized held-out/control replay, activation approval, rollback and library-size tradeoffs on real recurring tasks? See [[indexes/gaps]].


## 2026-11-25: Code Argus reports deterministic gates and evidence-backed incident repair

### Typed entities

project: Code Argus; library: LangGraph; library: pgvector; project: Neo4j; concept: two-pass symbol index; concept: delta SARIF. file: raw/2026-11-25-rss-building-code-argus-from-hackathon-idea-to-agentic-devsecops.md.

### Claims and evidence

- The hackathon team describes a typed Code Analyst boundary joining Tree-sitter symbol/call graphs with vector retrieval. Missing cross-file CALLS edges were fixed by inserting all symbols before resolving edges; agent roles receive cited retrieval results rather than database access. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-building-code-argus-from-hackathon-idea-to-agentic-devsecops.md)
- The account reports replacing stub test/scan gates with real runners and routing failed deterministic checks before a model Critic. Fix iterations are bounded, roles have restricted tools, artifacts feed deterministic git/scan helpers and humans merge. A genuine bug with green tests replaced fictional evidence that had induced an invented source file. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-building-code-argus-from-hackathon-idea-to-agentic-devsecops.md)

### Explicit relationships

Code Argus uses deterministic orchestration and source-backed retrieval; safe remediation depends-on real tests/scans and human authority. See [[agentic-retrieval-and-search]], [[agent-evaluation-and-benchmarks]] and [[ai-coding-agent-security]].

### Decision and quality notes

Self-reported evolving prototype, not independently audited DevSecOps coverage. A clean delta SARIF shows only the scanner-observed delta, not proof of no vulnerabilities; quoted costs are not general estimates. Runtime-signal retrieval and cross-repo reasoning remain plans. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which Code Argus-style fixture verifies cross-file indexing, provenance, real gate failures, bounded repair, scanner blind spots, role restrictions and retry idempotency without fabricated incident evidence? See [[indexes/gaps]].


## 2026-11-28: Deterministic routing does not establish semantic correctness

### Typed entities

project: n8n; concept: deterministic shell; concept: schema validation; concept: cache identity; decision: bound model execution; file: raw/2026-11-28-rss-architectural-patterns-for-deterministic-ai-pipelines.md.

### Claims and evidence

- n8n describes IF/Switch routing, Code validation, structured-output parsing, purposefully placed model nodes, selected tool approvals, execution history and caching as a shell around probabilistic reasoning. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-architectural-patterns-for-deterministic-ai-pipelines.md)
- Static/source-review inference: fixed routing and schema-valid output constrain workflow shape, not factual correctness, regulated suitability or a hard total-cost ceiling. External state, retries, tool fan-out, cache keys and validator coverage remain part of the system contract. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-architectural-patterns-for-deterministic-ai-pipelines.md)

### Source interpretation resolution

Preserved source framing (paraphrased): The source broadly associates deterministic AI with auditability, safety in regulated environments, negligible hallucination risk and firm costs.

superseded-by: [reviewed interpretation](#resolution-2026-11-28-deterministic-shell); timestamp: 2026-11-28T09:04:27-05:00; reason: The same source retains probabilistic model nodes and human judgment; deterministic control flow cannot itself establish semantic truth, compliance or a total spend cap.

<a id="resolution-2026-11-28-deterministic-shell"></a>

Selected interpretation: Use deterministic routing as a bounded orchestration mechanism; validate semantic outcomes and enforce explicit budgets independently. confidence: 1 source, last-confirmed 2026-11-28 (static/source review, not runtime verification). [captured source](../raw/2026-11-28-rss-architectural-patterns-for-deterministic-ai-pipelines.md)

### Explicit relationships

Bounded model use depends-on explicit routes, validation and stop budgets; cached answers depend-on input/context identity and freshness. See [[agent-evaluation-and-benchmarks]] and [[ai-coding-agent-security]].

### Decision and quality notes

Vendor design guidance, no measured reliability result. Unreinforced product claims remain provisional; schema parsing is not semantic verification. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which workflow fixture verifies total retry/tool/token budgets, semantic rejection, stale-cache invalidation, denied actions and resumable approval behavior? See [[indexes/gaps]].


## 2026-11-28: Cross-source consolidation of execution boundaries

### Typed entities

project: n8n; project: Chainguard Workspaces; project: Gemini Enterprise; concept: external validation; concept: authorization boundary.

### Claims and evidence

- Bounded synthesis: orchestration and authorization checks belong in explicit application/runtime components rather than relying on a model's declaration of success or permission. n8n places validation/selected approvals around reasoning, Chainguard places submission checks in the harness, and Google's custom-UI flow validates session ownership before credential finalization. confidence: 3 sources from 3 originating organizations, last-confirmed 2026-11-28 (archived source comparison; stronger qualitative support, not measured security effectiveness). [n8n](../raw/2026-11-28-rss-architectural-patterns-for-deterministic-ai-pipelines.md), [Chainguard](../raw/2026-11-28-rss-dogfooding-checks-and-workspaces-hard-lessons-from-3-000-repos.md), [Google](../raw/2026-11-28-rss-how-to-handle-user-connector-and-agent-auth-in-gemini-enterprise-with-.md)

### Explicit relationships

Safe execution depends-on external validation and identity-bound authority. See [[github-actions-platform-operations]] and [[google-agent-platform-and-gemini-api-2026]].

### Decision and quality notes

Only the qualitative separation receives stronger support. The sources describe different mechanisms and do not corroborate each other's success rates, product availability, containment guarantees or local acceptance. No universal approval flow is imposed by this synthesis.


## 2026-11-30: Model releases require a versioned dependency closure and tested exit

### Typed entities

person: César Soto Valero; concept: AI dependency closure; concept: model lockfile; concept: negative flip; concept: AI bill of materials; concept: fallback drill; file: raw/2026-11-30-rss-your-model-is-a-dependency.md.

### Claims and evidence

- The practitioner essay proposes versioning model identity, prompts, output schema, tool definitions, retrieval/index inputs and fallback together. It distinguishes controllable artifacts from hosted serving behavior that can change under a fixed model identity. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-your-model-is-a-dependency.md)
- It proposes repeated paired task comparisons with explicit review of regressions, then shadow/canary rollout and ongoing probes. Its lockfile/BOM/provenance and tested-exit patterns are design proposals, not evidence a pinned ID or temperature zero guarantees deterministic behavior. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-your-model-is-a-dependency.md)
- The captured example verifier checks returned live tools but does not detect a pinned tool missing from that list; its paired gate intersects item IDs and can omit missing evaluations. These examples need completeness checks before use as release gates. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-your-model-is-a-dependency.md)

### Explicit relationships

Release behavior depends-on a versioned dependency closure and outcome tests; provider exit depends-on a validated fallback and retrieval migration plan. See [[agent-evaluation-and-benchmarks]] and [[mcp-tool-governance-and-app-surfaces]].

### Decision and quality notes

Secondary synthesis with flattened code tables and unverified cited statistics. Model IDs, retirement dates, standards/legal assertions and supplier-specific version semantics are not promoted as current facts; references were not independently ingested. No sample code is adopted. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which release fixture detects missing/changed tools and missing evaluation items, records dependency closure, reviews negative flips and rehearses provider/embedding fallback under representative tasks? See [[indexes/gaps]].


## 2026-11-30: Cross-source consolidation of provenance and outcome evaluation

### Typed entities

concept: artifact provenance; concept: versioned context; concept: outcome evaluation; decision: distinguish traceability from correctness.

### Claims and evidence

- Three independent practitioner accounts support pairing traceable inputs/artifacts with outcome evaluation: Thoughtworks calls for owned context plus measured feedback, the model-dependency essay versions the dependency closure and tests task regressions, and the ComfyUI experiment keeps manifests/hashes while retaining separate visual selection. confidence: 3 sources from 3 originating authors/organizations, last-confirmed 2026-11-30 (archived qualitative comparison; stronger support for the design distinction, not measured effectiveness). [context lifecycle](../raw/2026-11-30-rss-understanding-the-context-development-lifecycle.md), [model dependency](../raw/2026-11-30-rss-your-model-is-a-dependency.md), [art experiment](../raw/2026-11-30-rss-my-comfyui-art-pipeline-has-a-review-loop-here-is-what-actually-runs.md)

### Explicit relationships

Reproducibility depends-on provenance; trustworthy admission depends-on separate outcome evaluation. See [[agent-context-management-and-session-continuity]] and [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

The synthesis strengthens only this qualitative distinction. It does not corroborate product statuses, reported timings, art consistency, code sample completeness or HoneyDrunk implementation. Individual source-specific observations remain provisional.


## 2026-12-02: CUGA configuration gains require dependent-step observation and scoped evaluation

### Typed entities

project: CUGA; project: VAKRA; library: GPT-OSS-120B; concept: tool shortlisting; concept: native function calling; concept: answer grounding; file: raw/2026-12-02-rss-harness-engineering-through-configuration-what-vakra-taught-cuga.md.

### Claims and evidence

- IBM describes optional native function calling with one-tool-per-step discipline, configurable tool shortlisting and a final-answer pipeline. Its example fails because a prewritten chain passes a whole record where a later tool needs one extracted value; dependent work needs correct dataflow and observation. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-harness-engineering-through-configuration-what-vakra-taught-cuga.md)
- The final test table reports multihop 52.8% against the same-model reference 27.9%, and policy-constrained multihop 33.4%. Earlier narrative reference values come from a sample and differ; they must not be mixed into final-table deltas. All scores are single-run and the estimated contribution percentages are not isolated ablations. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-harness-engineering-through-configuration-what-vakra-taught-cuga.md)
- Final-answer formatting/cleanup does not itself prove grounding or policy compliance. VAKRA separately replays calls, judges correctness/support and applies policy checks; low absolute constrained-task success leaves substantial unsolved work. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-harness-engineering-through-configuration-what-vakra-taught-cuga.md)

### Explicit relationships

Reliable multihop execution depends-on observed intermediate values; tool selection uses a bounded candidate catalog. See [[mcp-tool-governance-and-app-surfaces]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

First-party benchmark report with estimated baselines and sample/final distinctions. No universal code-first failure inferred: generated code can also encode valid dependencies when contracts are known. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which held-out multi-run fixture separates shortlist recall, dependent dataflow, answer grounding and policy failures while measuring latency/cost and individual ablations? See [[indexes/gaps]].


## 2026-12-02: Cross-source consolidation of harness changes and outcome measurement

### Typed entities

project: MindRoom; project: CUGA; project: Datadog; concept: held-out evaluation; concept: configuration provenance.

### Claims and evidence

Structural changes to tools or harnesses need task-level outcome checks beyond smaller schemas or fewer findings: MindRoom measures tool-call failures on smaller models, CUGA checks grounded/policy-constrained task success, and Datadog repeats hidden-reference hunts to measure recall and stability. confidence: 3 sources, last-confirmed 2026-12-02 (independent authored accounts synthesized; no experiments reproduced). [MindRoom](../raw/2026-12-01-rss-designing-functions-for-ai-isn-t-the-same-as-designing-them-for-humans.md) [CUGA](../raw/2026-12-02-rss-harness-engineering-through-configuration-what-vakra-taught-cuga.md) [Datadog](../raw/2026-12-01-rss-how-we-built-datadog-s-agentic-vulnerability-hunting-system.md)

### Explicit relationships

Confidence in a harness change depends-on versioned inputs and observable task outcomes. See [[mcp-tool-governance-and-app-surfaces]], [[ai-coding-agent-security]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Stronger support for this narrow evaluation principle only. The sources do not corroborate each other's numerical gains or prove a universal configuration. Every source-specific result above remains single-source and provisional; repeated vendor roundups and query summaries do not increase support counts.

## Reconciling an agent session across devices

GitHub’s Agent Host Protocol uses URI-addressed channels with server-authoritative state. Root, session and chat are required. Terminal, MCP and telemetry support are optional. After reconnecting, clients submit queued actions and wait for the host to reconcile and acknowledge them.

Entities: Agent Host Protocol (project), channel state (concept), pending action (concept).

Show an offline submission as pending. Test a second client changing the session before the first reconnects. GitHub reports that a client assumed a particular URI structure when connecting to another implementation. Treat host identifiers as opaque and test optional capabilities separately. See [[agent-context-management-and-session-continuity]].

confidence: 1 source, last-confirmed 2026-12-20 (implementation account). [Source](../raw/2026-12-20-web-github-agent-host-protocol.md)

## Deciding which controls survive a model upgrade

InfoQ separates model workarounds from application controls. A stronger model may make a prompt workaround redundant. A production workflow still depends on the application to enforce permissions, record decisions and recover after interruption. The editors classify bounded workflows separately from more speculative automation.

Entities: InfoQ (project), harness engineering (concept), release gate (decision).

Relationship: Release gate depends-on observed failure cases.

Remove one workaround at a time in replay. Include changed retrieval results and changed tools even when application code is identical. Decide in advance which failures block release and which need human review. The report’s adoption categories reflect editorial judgment.

confidence: 1 source, last-confirmed 2026-12-24 (editorial synthesis, weak evidence for adoption rates). [Source](../raw/2026-12-24-rss-infoq-architecture-trends-2026.md)

### Where a tool decision takes effect

GitHub separates skill instructions from permissions, InfoQ assigns enforcement to the application and DeepMind describes an action check. Together they strengthen the case for testing the actual effect of a denied operation. Confirm the destination stays unchanged even when a skill requests a write. See [[ai-coding-agent-security#Measuring interruptions separately from unsafe actions]].

confidence: 3 sources, last-confirmed 2026-12-24 (shared design principle, no common safety rate). [GitHub](../raw/2026-12-24-rss-github-copilot-reusable-skills.md), [InfoQ](../raw/2026-12-24-rss-infoq-architecture-trends-2026.md) and [DeepMind](../raw/2026-12-24-web-deepmind-agent-action-oversight.md).

## Testing whether a skill constrains the result

One creator found that a rule intended to prevent broken renders also narrowed the available visual styles. A later brief specified the audience and timing and allowed the model to choose the renderer. The creator preferred the result. The model and brief also changed, and another unconstrained attempt disappointed the same creator.

Entities: Claude (project), rendering constraint (concept), skill revision (decision).

Relationship: The earlier video skill uses an inline SVG restriction.

Keep the audience, model, assets, safety rules and evaluation criteria fixed. Vary one implementation rule across repeated samples. Compare render failures, synchronization and blind preferences before retiring the rule. See [[ai-agent-harnesses#Deciding which controls survive a model upgrade]].

confidence: 1 source, last-confirmed 2026-12-25 (anecdotal, confounded comparison). [Source](../raw/2026-12-25-web-darrah-testing-claude-skills.md)

## Preserving message authority through translation

Pydantic describes translations that drop a mid-run instruction, downgrade it to user text or move it ahead of earlier decisions. Its SDK attaches origin and authority to message parts and can append state changes as they occur. The article presents tracing across entire agent teams as future work.

Entities: Pydantic AI (library), CapabilityPart (concept), message provenance (concept), Pax (project).

Relationship: The harness uses source and authority fields to distinguish operator instructions, user input and external data.

Send a harmless rule change between two decisions and an untrusted document containing instruction-like text. Compare order, attribution and resulting behavior at each supported endpoint. Reject a route that silently changes authority. Keep authorization checks outside the model.

confidence: 1 source, last-confirmed 2026-12-26 (vendor engineering account, no independent guarantee of gateway fidelity). [Source](../raw/2026-12-26-web-pydantic-trustworthy-agent-primitives.md)

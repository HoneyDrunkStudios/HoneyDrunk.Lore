# Google Agent Platform and Gemini API 2026

## Decision-useful summary
Google's 2026 agent developer surface is converging on production plumbing: Agents CLI gives coding assistants a machine-readable path from scaffold to eval to deploy; Gemini API webhooks reduce polling for long-running jobs; Gemini Embedding 2 provides unified multimodal retrieval; ADK production lessons emphasize subagents, structured outputs, dynamic RAG, observability, and circuit breakers. [sources: raw/2026-05-08-rss-google-developers-blog-agents-cli-in-agent-platform-create-to-producti.md; raw/2026-05-08-rss-google-ai-blog-reduce-friction-and-latency-for-long-running-jobs-with-.md; raw/2026-05-08-rss-google-developers-blog-building-with-gemini-embedding-2-agentic-multim.md; raw/2026-05-08-rss-google-developers-blog-production-ready-ai-agents-5-lessons-from-refac.md]

## Claims
- Google Agents CLI is positioned as a programmatic backbone for the Agent Development Lifecycle on Google Cloud, giving AI coding assistants machine-readable access to Agent Platform, Cloud Run, A2A Integration, evaluation, infrastructure, deployment, and publishing workflows. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-agents-cli-in-agent-platform-create-to-producti.md]
- Agents CLI supports both agent-mode consumption by coding assistants and human-mode deterministic terminal/script use; example commands include `uvx google-agents-cli setup`, `agents-cli create`, `agents-cli eval run`, `agents-cli infra single-project`, `agents-cli deploy`, and `agents-cli publish gemini-enterprise`. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-agents-cli-in-agent-platform-create-to-producti.md]
- Gemini API webhooks add event-driven completion callbacks for long-running jobs such as Deep Research, long video generation, and Batch API processing, replacing repeated GET polling with signed HTTP POST notifications. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-ai-blog-reduce-friction-and-latency-for-long-running-jobs-with-.md]
- Gemini API webhooks follow the Standard Webhooks specification, include `webhook-signature`, `webhook-id`, and `webhook-timestamp` headers, provide at-least-once delivery, and retry for up to 24 hours. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-ai-blog-reduce-friction-and-latency-for-long-running-jobs-with-.md]
- Gemini Embedding 2 is generally available via Gemini API and Gemini Enterprise Agent Platform; it maps text, images, video, audio, and documents into one semantic space, supports 100+ languages, and accepts up to 8,192 text tokens, 6 images, 120 seconds video, 180 seconds audio, and 6 PDF pages in one call. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-building-with-gemini-embedding-2-agentic-multim.md]
- Gemini Embedding 2 supports task-specific prefixes for retrieval/search/fact-checking/code retrieval/classification/clustering and Matryoshka dimensionality reduction from 3072 dimensions to smaller vectors such as 1536 or 768 for storage efficiency. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-building-with-gemini-embedding-2-agentic-multim.md]
- Google's Agent Clinic refactor lesson says production agents should replace monolithic prompt/scripts with orchestrated subagents, structured Pydantic outputs, dynamic RAG pipelines, OpenTelemetry tracing, and framework-level retries/timeouts/circuit breakers. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-production-ready-ai-agents-5-lessons-from-refac.md]
- Google's free Kaggle AI Agents Intensive course returns June 15-19, 2026 with updated content, speakers, natural-language/vibe-coding workflows, tool/API integration, and a capstone project. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-ai-blog-join-the-new-ai-agents-vibe-coding-course-from-google-a.md]

## Typed entities
- company: Google
- product: Google Agent Platform
- tool: Agents CLI
- product/API: Gemini API
- feature: Gemini API webhooks
- model: Gemini Embedding 2
- framework: Agent Development Kit (ADK)
- protocol/spec: Standard Webhooks
- protocol: A2A Integration
- concept: Agent Development Lifecycle (ADLC)
- concept: multimodal RAG
- concept: dynamic RAG pipeline
- library: Pydantic
- standard/tooling: OpenTelemetry
- training program: Google/Kaggle AI Agents Intensive Course

## Explicit relationships
- Agents CLI uses Google Cloud Agent Platform, Cloud Run, A2A Integration, eval, IaC, deploy, and publish commands to move agents from local creation to production.
- Gemini API webhooks supersede polling for supported long-running jobs by pushing signed completion events.
- Gemini Embedding 2 enables multimodal RAG by mapping text, image, video, audio, and documents into a shared embedding space.
- Production AI agents depend-on structured outputs, specialized subagents, retrieval, observability, and bounded retry/cost controls.
- ADK uses OpenTelemetry to make agent execution traces inspectable.

## HoneyDrunk implications
- HoneyDrunk's Grid/Lore long-running jobs should prefer push/event completion over polling when the platform supports it; Gemini's webhook design is a reference pattern.
- For multimodal Lore or asset retrieval, Gemini Embedding 2 is worth evaluating because it handles mixed images/audio/video/docs in a single semantic space.
- The Agent Clinic lessons match local code-generation hygiene: break agents into narrow roles, make schemas executable, trace tool calls, and turn repeated failures into gates.
- Agents CLI is useful if HoneyDrunk deploys production agents on Google Cloud; otherwise treat it as a design reference for agent-consumable deployment tooling.

## Confidence and quality notes
- Quality posture: decision-usable for platform scouting; vendor-authored benchmarks and claims should be validated before procurement.
- Weak claims: course value and customer metric improvements are directional, not independently audited.
- Privacy filter: no credentials or personal private data copied.

## 2026-05-23 compile additions

### Claims
- Google announced Gemini 3.5 Flash as the first Gemini 3.5 model, positioning it for complex agentic workflows, coding, multimodal understanding, and broad availability through Gemini app/Search AI Mode, Google Antigravity, Gemini API/AI Studio/Android Studio, Gemini Enterprise Agent Platform, and Gemini Enterprise. confidence: 1 vendor source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-tldr-ai-gemini-3-5-flash-5-minute-read.md]
- Google says Gemini 3.5 Flash outperforms Gemini 3.1 Pro on named coding/agentic benchmarks and is four times faster by output tokens/sec than the prior Pro comparison; treat benchmark claims as vendor-authored until independently validated. confidence: 1 vendor source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-tldr-ai-gemini-3-5-flash-5-minute-read.md]
- Sundar Pichai's I/O 2026 remarks frame Google's AI strategy as a full-stack “agentic Gemini era” across custom silicon, models, products, and platforms, with emphasis on product value rather than raw demos. confidence: 1 vendor keynote transcript, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-tldr-ai-google-detailed-the-shift-toward-agentic-gemini-products-19-mi.md]
- The Qwen3.7 raw capture contained only page scaffolding/title-level metadata and no decision-grade article body facts; no Qwen3.7 capability claims were promoted. confidence: 1 low-yield capture, last-confirmed 2026-05-23. [source: raw/2026-05-23-rss-tldr-ai-qwen3-7-the-agent-frontier-15-minute-read.md]

### Typed entities
- model: Gemini 3.5 Flash
- model: Gemini 3.5 Pro
- model: Gemini 3.1 Pro
- product/platform: Google Antigravity
- product/platform: Gemini Enterprise Agent Platform
- person: Sundar Pichai
- model family: Qwen3.7
- concept: agentic Gemini era

### Explicit relationships
- Gemini 3.5 Flash supersedes Gemini 3.1 Pro in Google's stated agent/coding positioning, pending local validation.
- Google Antigravity and Gemini API use Gemini 3.5 Flash as a developer-facing agent runtime surface.
- Low-yield Qwen3.7 capture depends-on improved extraction before Lore can compare Qwen3.7 against Gemini/Claude/OpenAI models.

### HoneyDrunk implications
- Put Gemini 3.5 Flash on the benchmark shortlist for cheap/fast coding-agent and multimodal-routing tasks, but do not trust vendor benchmark deltas without representative HoneyDrunk runs.

## 2026-05-31 compile additions

### Claims
- Google released ADK for Kotlin and ADK for Android 0.1.0, after ADK for Java and Go 1.0.0 and ADK for Python 2.0 beta, positioning Kotlin for backend agent workflows and Android for on-device/hybrid mobile agents. confidence: 1 vendor source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-google-developers-blog-announcing-adk-for-kotlin-and-adk-for-android-0.md]
- ADK for Android is designed for hybrid orchestration: a cloud model can act as main orchestrator while on-device subagents use Gemini Nano through Android/AICore paths to retrieve and parse local documents without sending private data off-device. confidence: 1 vendor source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-google-developers-blog-announcing-adk-for-kotlin-and-adk-for-android-0.md]
- The ADK for Kotlin/Android 0.1.0 feature set includes LLM/workflow/custom agents, multi-agent systems, function tools, long-running tools, MCP tools, A2A plugins, session state, memory service, OpenTelemetry telemetry, and a web interface for development/experimentation. confidence: 1 vendor source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-google-developers-blog-announcing-adk-for-kotlin-and-adk-for-android-0.md]
- Google reports Gemini Nano availability on more than 140 million Android devices as the edge-AI motivation for ADK for Android; treat this as platform-reach signal, not a guarantee of capability parity across devices. confidence: 1 vendor source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-google-developers-blog-announcing-adk-for-kotlin-and-adk-for-android-0.md]

### Typed entities
- framework: ADK for Kotlin
- framework: ADK for Android
- model: Gemini Nano
- Android service/surface: AICore
- API/library: ML Kit GenAI
- product: Firebase AI Logic
- protocol: Model Context Protocol
- protocol: A2A
- concept: hybrid cloud/on-device orchestration
- concept: local document retrieval

### Explicit relationships
- ADK for Android uses on-device models to keep sensitive retrieval/parsing local while cloud models can orchestrate broader reasoning.
- Kotlin ADK depends-on Gradle/KSP tooling for typed function tools.
- ADK uses OpenTelemetry to make mobile/backend agent traces inspectable.
- Edge-agent privacy depends-on device capability, model availability, and clear delegation boundaries between cloud and local agents.

### HoneyDrunk implications
- For Android apps with private local documents or user state, evaluate hybrid ADK only after testing device coverage, latency, offline behavior, and what leaves the device.
- Treat ADK for Kotlin/Android 0.1.0 as experimental; useful for prototypes and architecture scouting, not a stable production dependency without version pinning and migration budget.

## 2026-06-03 compile additions

### Claims
- Google AI Edge Gallery added experimental MCP support over Streamable HTTP in the Android app, letting an on-device Gemma 4 model import tool/resource schemas into the prompt, choose tools locally, and call a configured MCP server on a home computer or secure cloud endpoint. confidence: 1 Google Developers source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-google-developers-blog-a-smarter-google-ai-edge-gallery-mcp-integratio.md]
- The same release adds a Schedule Notification skill, persistent chat history, fast prefill via LiteRT-LM, and custom system prompt editing, making AI Edge Gallery a mobile/on-device agent experimentation surface rather than only a one-shot model demo. confidence: 1 Google Developers source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-google-developers-blog-a-smarter-google-ai-edge-gallery-mcp-integratio.md]

### Typed entities
- app: Google AI Edge Gallery
- model: Gemma 4
- protocol: Model Context Protocol
- transport: Streamable HTTP
- skill: Schedule Notification
- feature: persistent chat history
- runtime/backend: LiteRT-LM
- concept: custom system prompt

### Explicit relationships
- Google AI Edge Gallery uses MCP to connect local mobile reasoning to external tools.
- LiteRT-LM fast prefill enables persistent session restoration on device.
- Local notification skills turn reactive chat sessions into scheduled mobile routines.

### HoneyDrunk implications
- For Android/on-device agent prototypes, Google AI Edge Gallery is now a useful scouting app for MCP, local reminders, and session continuity.
- Treat mobile MCP as a privacy boundary exercise: local reasoning does not guarantee local data handling if the MCP server retrieves or sends external data.

## 2026-06-11 compile additions: I/O 2026 Antigravity, Android agents, and WebMCP

### Source-backed claims
- Google I/O 2026 Developer keynote announced Gemini 3.5 series models, Antigravity 2.0, Antigravity CLI, and Antigravity SDK as Google's agent-first development platform surfaces. Source: `raw/2026-06-11-web-google-developers-blog-all-the-news-from-the-google-i-o-2026-developer-keynote.md`. confidence: 1 Google source, last-confirmed 2026-06-11.
- Antigravity 2.0/CLI can spin up specialized subagents and includes built-in cross-platform terminal sandboxing, credential masking, and hardened Git policies. Source: `raw/2026-06-11-web-google-developers-blog-all-the-news-from-the-google-i-o-2026-developer-keynote.md`. confidence: 1 Google source, last-confirmed 2026-06-11.
- Managed Agents in the Gemini API provide a fully provisioned agent with a remote sandbox through a single API call, while Antigravity SDK gives programmatic control for self-hosting the harness. Source: `raw/2026-06-11-web-google-developers-blog-all-the-news-from-the-google-i-o-2026-developer-keynote.md`. confidence: 1 Google source, last-confirmed 2026-06-11.
- Google announced Android CLI, open-source Android skills, Android Bench, and a preview Android Studio migration agent that can migrate React Native, web-framework, or iOS app code toward native Kotlin Android. Source: `raw/2026-06-11-web-google-developers-blog-all-the-news-from-the-google-i-o-2026-developer-keynote.md`. confidence: 1 Google source, last-confirmed 2026-06-11.
- Google announced WebMCP, Modern Web Guidance, Chrome DevTools for agents, and HTML-in-Canvas as web-development surfaces for browser-based agents and accessible high-performance WebGL/WebGPU experiences. Source: `raw/2026-06-11-web-google-developers-blog-all-the-news-from-the-google-i-o-2026-developer-keynote.md`. confidence: 1 Google source, last-confirmed 2026-06-11.

### Typed entities
- model family: Gemini 3.5
- product: Google Antigravity 2.0
- CLI: Antigravity CLI
- SDK: Antigravity SDK
- feature/API: Gemini API Managed Agents
- tool: Android CLI
- benchmark: Android Bench
- proposed standard: WebMCP
- guidance package: Modern Web Guidance
- tool: Chrome DevTools for agents
- API: HTML-in-Canvas

### Explicit relationships
- Antigravity uses subagents, sandboxing, credential masking, and Git policy as harness controls.
- Managed Agents depend-on Google-provisioned remote sandboxes; Antigravity SDK enables self-hosted harness control.
- Android CLI and Android skills expose Android Studio heavy-lifting to arbitrary agents.
- WebMCP exposes web functions/forms as structured browser-agent tools.
- HTML-in-Canvas uses DOM integration inside canvas/WebGL/WebGPU experiences to preserve accessibility and interactivity.

### HoneyDrunk implications
- Watch Antigravity Managed Agents as a sandboxed managed-agent reference, but compare against OpenClaw's local repo access, audit, and provider-independence needs.
- For Android app work, benchmark Android CLI/skills and Android Bench before trusting migration-agent claims.
- Treat WebMCP and Chrome DevTools for agents as browser QA/prototyping signals that will need strict session, auth, and action consent controls.

### Quality notes
- This is a Google keynote recap. Feature availability, origin-trial behavior, and pricing should be verified before adoption.

## 2026-06-12 compile additions: DiffusionGemma

### Source-backed claims
- DiffusionGemma is an experimental Gemma 4-based text-generation architecture that uses diffusion-style parallel denoising over a 256-token canvas instead of pure left-to-right autoregressive generation. Source: `raw/2026-06-12-web-google-developers-blog-diffusiongemma-the-developer-guide-google-developers-bl.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-12.
- Google positions DiffusionGemma as a 26B Mixture of Experts model with 3.8B active parameters during inference, designed for quantized deployment within roughly 18 GB VRAM limits. Source: `raw/2026-06-12-web-google-developers-blog-diffusiongemma-the-developer-guide-google-developers-bl.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-12.
- DiffusionGemma combines block-autoregressive prefill/commit behavior with bidirectional denoising inside each 256-token block, enabling self-correction and better handling of constrained non-sequential problems in the cited Sudoku example. Source: `raw/2026-06-12-web-google-developers-blog-diffusiongemma-the-developer-guide-google-developers-bl.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-12.
- Google reports a Sudoku SFT recipe using Hackable Diffusion that raises the source's Sudoku task correctness from approximately 0% for the base model to 80% while reducing inference steps; this is a task-specific demo, not a general reasoning benchmark. Source: `raw/2026-06-12-web-google-developers-blog-diffusiongemma-the-developer-guide-google-developers-bl.md`. confidence: 1 vendor demo source, last-confirmed 2026-06-12.
- DiffusionGemma can be served through vLLM's OpenAI-compatible local server and has weights on Hugging Face under Apache 2.0, with support paths also named for Transformers, SGLang, MLX, Model Garden, and NVIDIA NIM. Source: `raw/2026-06-12-web-google-developers-blog-diffusiongemma-the-developer-guide-google-developers-bl.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-12.

### Typed entities
- model: DiffusionGemma
- model family: Gemma 4
- architecture: diffusion language model
- architecture: sparse Mixture of Experts
- inference engine: vLLM
- framework: Hugging Face Transformers
- framework: SGLang
- framework: MLX
- platform: Google Cloud Model Garden
- platform: NVIDIA NIM
- library/toolkit: Hackable Diffusion
- task: Sudoku solving

### Explicit relationships
- DiffusionGemma contradicts the assumption that developer text-generation models are necessarily token-by-token autoregressive systems.
- Block-autoregressive diffusion uses causal prefill for committed history and bidirectional denoising for the current canvas.
- vLLM integration makes DiffusionGemma usable through OpenAI-compatible serving surfaces despite the nonstandard generation loop.

### HoneyDrunk implications
- Add diffusion language models to the model-eval watchlist for constrained planning, puzzle-like validation, and local GPU inference experiments.
- Do not treat Sudoku gains as general coding-agent quality evidence; benchmark against HoneyDrunk tasks before routing any work to DiffusionGemma.
- If tested locally, capture VRAM, step count, latency, output quality, serving compatibility, and how tool-call/chat formatting behaves through vLLM.

### Quality notes
- Source is vendor-authored developer guidance. Architecture claims are useful; performance and task claims require reproduction.

## 2026-06-17 compile additions: Antigravity CLI transition and older Gemini API baseline

### Source-backed claims
- Google announced that Antigravity CLI is available as the successor terminal experience to Gemini CLI for many consumer/developer workflows, sharing the Antigravity 2.0 server-side harness and retaining critical Gemini CLI concepts such as Agent Skills, Hooks, Subagents, and Extensions as Antigravity plugins. Source: `raw/2026-06-17-web-developers-googleblog-com-an-important-update-transitioning-gemini-cli-to-antigravity-cli-google-developers.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-17.
- Google states that on 2026-06-18 Gemini CLI and Gemini Code Assist IDE extensions stop serving requests for Google AI Pro/Ultra users and free individual Gemini Code Assist users; Gemini Code Assist for GitHub will also stop accepting new GitHub organization installations on that date and requests will stop in following weeks. Source: `raw/2026-06-17-web-developers-googleblog-com-an-important-update-transitioning-gemini-cli-to-antigravity-cli-google-developers.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-17.
- Enterprise customers using Gemini CLI or IDE extensions through Gemini Code Assist Standard/Enterprise or Gemini Code Assist for GitHub through Google Cloud remain supported, and Gemini CLI remains accessible through paid Gemini and Gemini Enterprise Agent Platform API keys. Source: `raw/2026-06-17-web-developers-googleblog-com-an-important-update-transitioning-gemini-cli-to-antigravity-cli-google-developers.md`. confidence: 1 source, last-confirmed 2026-06-17.
- The 2025 Gemini API I/O update is now historical baseline rather than latest model guidance: it introduced 2.5-era thought summaries, thinking budgets, URL Context, browser computer-use tooling, broader JSON Schema support, async Live API function calling, and Batch API plans. Source: `raw/2026-06-17-web-developers-googleblog-com-gemini-api-i-o-updates-google-developers-blog.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-17.
- Later 2026 Lore evidence supersedes the 2025 source for model-routing decisions because the wiki already has newer Gemini 3.5, Antigravity, Gemma 4, and DiffusionGemma sources. Superseded-by: 2026-06-17 - newer Google platform/model pages are more authoritative for current model selection; retain the 2025 source only for API primitive history. Source: `raw/2026-06-17-web-developers-googleblog-com-gemini-api-i-o-updates-google-developers-blog.md`; pages: [[google-agent-platform-and-gemini-api-2026]], [[edge-ai-and-ai-infrastructure-2026]]. confidence: 1 source plus compile reconciliation, last-confirmed 2026-06-17.

### Typed entities
- product: Google Antigravity 2.0
- CLI: Antigravity CLI
- CLI: Gemini CLI
- product: Gemini Code Assist
- feature: Agent Skills
- feature: Hooks
- feature: Subagents
- feature: Antigravity plugins
- API feature: Gemini thought summaries
- API feature: thinking budgets
- tool: URL Context
- tool: computer use
- API: Gemini Live API
- API: Batch API

### Explicit relationships
- Antigravity CLI supersedes Gemini CLI for affected consumer/free/Pro/Ultra workflows after 2026-06-18.
- Antigravity CLI shares a harness with Antigravity 2.0, reducing split-brain behavior across desktop and terminal agent surfaces.
- Gemini CLI enterprise access depends-on paid licenses or Gemini Enterprise Agent Platform API keys.
- Gemini 2.5-era model claims are superseded for routing decisions by later Gemini 3.5/Gemma/DiffusionGemma sources in Lore.
- URL Context and computer-use tools complement agent research/browser workflows but require untrusted-content and action-consent controls.

### HoneyDrunk implications
- Inventory any Gemini CLI, Gemini Code Assist individual, or Gemini Code Assist for GitHub usage immediately because the consumer cutoff is 2026-06-18.
- If Antigravity CLI is tested, evaluate background/asynchronous workflows, plugin provenance, credential masking, sandboxing, and whether logs/artifacts are inspectable.
- Keep older Gemini 2.5 claims out of current model-routing decisions unless revalidated; use them only as API-surface history.

### Quality notes
- Google sources are authoritative for Google product transition dates and feature positioning. Model/API availability remains time-sensitive and should be checked before implementation.

## 2026-06-19 compile additions: A2A and Agentic Resource Discovery

### Source-backed claims
- Google describes Agent-to-Agent / A2A as a protocol for secure black-box handoff between specialized agents, preserving proprietary data and implementation details inside the receiving agent while returning task outputs to the requester. Source: `raw/2026-06-19-web-developers-googleblog-com-how-a2a-is-building-a-world-of-collaborative-agents-google-d.md`. confidence: 1 Google Developers source, last-confirmed 2026-06-19.
- Google says official A2A SDKs have Python and Go at 1.0 GA, Java in beta, .NET in preview, and JavaScript/TypeScript on a stable v0.3 line while tracking the 1.0 spec. Source: `raw/2026-06-19-web-developers-googleblog-com-how-a2a-is-building-a-world-of-collaborative-agents-google-d.md`. confidence: 1 source, last-confirmed 2026-06-19.
- Agentic Resource Discovery / ARD is an open Apache 2.0 specification for publishing, discovering, and verifying AI capabilities through domain-hosted catalogs and federated registries, independent of underlying protocol or provider. Source: `raw/2026-06-19-web-developers-googleblog-com-announcing-the-agentic-resource-discovery-specification-goog.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Google Developers source, last-confirmed 2026-06-19.
- Google positions Agent Registry in Gemini Enterprise Agent Platform as an enterprise ARD implementation with globally unique namespaced URNs, egress policy enforcement, tool/spec pinning, and Agent Identity trust-manifest verification. Source: `raw/2026-06-19-web-developers-googleblog-com-announcing-the-agentic-resource-discovery-specification-goog.md`. confidence: 1 source, last-confirmed 2026-06-19.

### Typed entities
- protocol: Agent-to-Agent / A2A
- specification: Agentic Resource Discovery / ARD
- artifact: `ai-catalog.json`
- resource type: ARD catalog
- resource type: ARD registry
- product: Gemini Enterprise Agent Platform Agent Registry
- concept: Agent Identity trust manifest

### Explicit relationships
- A2A complements MCP and OpenAPI by modeling peer-agent collaboration rather than only deterministic tool calls.
- A2A black-box handoff depends-on the receiving agent preserving its own secure environment and internal state.
- ARD uses domain-hosted catalogs and registries to discover MCP servers, A2A agents, OpenAPI tools, and nested catalogs.
- Agent Registry uses ARD metadata, Agent Identity, egress policy, and spec/tool pinning to govern runtime resource discovery.

### HoneyDrunk implications
- Treat A2A as a watchlist protocol for specialized internal agents only after run receipts, handoff audit logs, and data-sharing boundaries are explicit.
- If HoneyDrunk publishes agent resources, prefer a domain-owned catalog with provenance, auth, and version metadata rather than ad hoc prompt instructions or private notes.
- Do not let dynamic discovery bypass OpenClaw/Honeyclaw tool-profile governance; discovered capabilities still need allowlists, trust verification, and egress policy.

### Quality notes
- Google sources are platform/spec announcements. Use as interoperability scouting evidence until ARD/A2A specs and SDK maturity are validated locally.

## 2026-07-04 compile additions: Genkit full-stack agents and ADK 2.0 workflows

### Source-backed claims
- Genkit Agents API is a preview TypeScript/Go interface for defining server-side agents that can run locally or behind HTTP endpoints through the same `chat()` client model. Source: `raw/2026-07-04-web-build-agentic-full-stack-apps-with-genkit.md`. confidence: 1 Google Developers source, last-confirmed 2026-07-04.
- Genkit agents support server-managed state through session stores, client-managed state for stateless deployments, snapshots, branching from a snapshot, custom state, artifacts, streamed state/artifact chunks, interruptible tools, detached long-running turns, polling, abort, and subagent delegation middleware. Source: `raw/2026-07-04-web-build-agentic-full-stack-apps-with-genkit.md`. confidence: 1 source, last-confirmed 2026-07-04.
- ADK 2.0 adds workflow runtime capabilities that separate deterministic execution routing from language-model reasoning, allowing graph or dynamic workflow steps to call tools, agents, and human-in-the-loop controls. Source: `raw/2026-07-04-web-why-we-built-adk-2-0.md`. confidence: 1 Google Developers source, last-confirmed 2026-07-04.
- Google positions ADK 2.0 workflows as a cost, latency, reliability, and security improvement when business process order is known, because model-driven routing can skip steps, accumulate context bloat, or follow prompt injection paths. Source: `raw/2026-07-04-web-why-we-built-adk-2-0.md`. confidence: 1 source, last-confirmed 2026-07-04.

### Typed entities
- framework: Genkit Agents API
- API: `remoteAgent()`
- concept: server-managed session store
- concept: client-managed agent state
- artifact: snapshot
- control: interruptible tool
- framework: ADK 2.0
- runtime: Workflow
- concept: dynamic workflow
- control: human-in-the-loop

### Explicit relationships
- Genkit complements ADK by targeting full-stack app agents with frontend/client protocols, session stores, streaming, artifacts, and interrupts.
- ADK 2.0 workflows supersede prompt-only step ordering when a process has known route, compliance, or error-handling requirements.
- Deterministic workflow edges constrain prompt-injection blast radius by making unauthorized tool paths unavailable in the graph.

### HoneyDrunk implications
- For HoneyDrunk user-facing agent apps, Genkit is a reference shape for session state, artifacts, interrupts, and frontend transport even if the implementation remains elsewhere.
- For operational workflows such as refunds, deployments, moderation, or scheduled reports, prefer ADK-style deterministic routing with narrow LLM nodes over a single autonomous prompt loop.

### Quality notes
- Google product sources. Genkit Agents API is preview/beta in the capture, and ADK 2.0 availability/language support should be checked before implementation.


## 2026-09-22: Session anomaly review needs an explicit enforcement connection

### Typed entities

project: Gemini Enterprise Agent Platform; library: ADK; project: Security Command Center; concept: session anomaly; concept: enforcement callback.

### Claims and evidence

- Google describes a private-preview service for ADK 1.2 or later that screens existing logs and OpenTelemetry traces for outliers, then uses reasoning to examine selected sessions. Findings include explanation, severity, and probability; a successful-looking task result can coexist with suspicious aggregate tool behavior. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-agent-anomaly-detection-layered-session-review.md)
- The described API lets callbacks or plugins inspect findings and stop subsequent tools or turns at configured thresholds. Detection is therefore distinct from enforcement, and the article does not demonstrate blocking every harmful action before execution. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-agent-anomaly-detection-layered-session-review.md)

### Explicit relationships

Behavioral review uses session evidence; prevention depends-on timely detection and an enforcement hook. See [[ai-coding-agent-security]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Vendor private preview. Measure false positives, delay, and enforcement coverage; collect only authorized, minimized, sanitized evidence rather than enabling indiscriminate tool-argument logging. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which sanitized session evidence, detection-delay budget, thresholds, and enforcement callbacks would make anomaly review useful without treating a finding as proof of pre-execution prevention? See [[indexes/gaps]].


## 2026-09-27: Local inference and hybrid agents have different data boundaries

### Typed entities

library: Antigravity SDK; library: LiteRT; project: Gemma 4 26B A4B; concept: local inference; concept: hybrid agent execution.

### Claims and evidence

- Google describes local Antigravity SDK execution initially optimized for Gemma 4 26B A4B and LiteRT, with a recommendation of more than 24 GB of VRAM or unified memory. A separate configuration connects OpenAI-compatible local servers such as Ollama, LM Studio, and vLLM. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-antigravity-local-model-agent-execution.md)
- The walkthrough keeps a common orchestration surface across backends and demonstrates cloud planning with local implementation. That hybrid example still sends work to a cloud model; local inference alone does not establish the privacy boundary of the complete agent. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-antigravity-local-model-agent-execution.md)

### Explicit relationships

Antigravity SDK uses local model backends; hybrid execution depends-on both local and cloud data flows. See [[edge-ai-and-ai-infrastructure-2026]] and [[ai-agent-harnesses]].

### Decision and quality notes

Official walkthrough, with no independent hardware or privacy measurements. The permissive sample tool policy is demonstration configuration. Local support extends earlier self-hosting coverage without superseding hosted execution. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which matched acceptance cases, memory and latency budgets, tool policies, and recorded data flows would qualify local versus hybrid Antigravity execution for HoneyDrunk repository tasks? See [[indexes/gaps]].


## 2026-10-17: ADK recipe packaging separates patterns, setup skills, and service examples

### Typed entities

project: google/adk-recipes; project: Horizon; library: ADK; concept: recipe manifest; concept: setup skill; concept: deployment example.

### Claims and evidence

- Google describes core/ reference patterns, plugins/ installable vertical skills, and contrib/ deployable examples with manifests and agent-facing documentation. Horizon illustrates cross-session memory, sandboxing, and behavioral rubrics; retail setup provisions retrieval data while its contrib counterpart hosts the service. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-three-layers-one-repo-a-tour-of-google-adk-recipes.md)
- The article says Agent Garden promotion is a separate editorial decision from repository inclusion. Its retail retrieval example returns unrelated catalog items alongside the requested headphones, so a successful setup transcript alone does not demonstrate relevance or complete retrieval acceptance. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-three-layers-one-repo-a-tour-of-google-adk-recipes.md)

### Explicit relationships

Service examples depend-on setup artifacts; discoverability uses manifests; adoption depends-on independent quality, permission, and deployment review. See [[ai-agent-harnesses]] and [[agentic-retrieval-and-search]].

### Decision and quality notes

The capture contains production-oriented promotional wording but an explicit final disclaimer that recipes are unofficial demonstrations and starting points, not for production use. Preserve that support boundary; no skill was installed or infrastructure deployed. Local in-memory sessions also do not prove durable cross-session acceptance. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which pinned ADK recipe passes dependency/permission review, durable-state recovery, relevant retrieval cases, and deployment validation beyond its demo rubric? See [[indexes/gaps]].

### Source contradiction resolution

The capture calls the scaffold a "production template" and promotes production deployment, but its final support disclaimer says the recipes are demonstrations and not for production use. The production-readiness interpretation is retained here as rejected source framing. superseded-by: [the scoped recipe assessment](#2026-10-17-adk-recipe-packaging-separates-patterns-setup-skills-and-service-examples), 2026-10-17T10:08:57-04:00. Reason: the same publisher's explicit support disclaimer is more specific than its promotional description; runnable examples do not establish supported production readiness. This resolves support posture, not the usability of individual components. [source](../raw/2026-10-17-rss-three-layers-one-repo-a-tour-of-google-adk-recipes.md)


## 2026-10-18: ADK optimization evidence separates accepted changes from synthetic gains

### Typed entities

project: google/adk-python; project: Gemini 4 Argon; concept: lazy import; concept: session-copy isolation; concept: held-out benchmark.

### Claims and evidence

- Google reports two shipped optimizations from six proposals: filter session events before copying, using a cycle-safe copier preserving shared references and mocks, and defer heavy imports while preserving patchable module attributes. All open-source unit tests passed for an earlier lazy-import candidate that still failed 25 internal test targets. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-optimizing-a-200-000-line-python-codebase-overnight-with-gemini-4-argo.md)
- Maintainers rejected caches with stale-identity risk, private telemetry implementation access, and changes without useful held-out gains. Reported long-session preparation savings apply to InMemorySessionService; external stores do not share that copy path. Faster package import did not improve new-process time to first model request because loading moved to the first turn. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-optimizing-a-200-000-line-python-codebase-overnight-with-gemini-4-argo.md)

### Explicit relationships

Performance acceptance depends-on independent workload measurements and downstream compatibility; maintainers supersede unsafe proposals with narrower changes. See [[ai-assisted-software-practice]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor case study with an independent-from-agent benchmark, not independently reproduced by Lore. An 11-hour run is not a general autonomous-success rate. End-to-end tests here isolate framework overhead using instant models/tools; do not promote the preparation percentage as whole-agent speedup. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk performance change preserves aliasing, mock/public contracts, and cold first-request behavior on held-out real workloads beyond passing the local suite? See [[indexes/gaps]].


## 2026-10-23: Governed self-evolution remains a simulated policy-constrained proposal

### Typed entities

project: Project Chrysalis; project: Google ADK; project: Cloud KMS; library: Open Policy Agent; concept: counterfactual replay; concept: signed patch; concept: human-approved topology.

### Claims and evidence

- Google describes a simulated cache-stampede walkthrough that synthesizes an in-memory limiter, checks syntax/policy/provenance, records lessons, and gates specialist-graph changes on human approval. The architecture combines temporary mitigation, derived operational memory, and in-memory topology updates at different timescales. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-architecting-governed-self-evolving-ai-agents-on-google-cloud.md)
- The demonstration removes server errors partly by shedding most requests with HTTP 429. An offline vectorized replay searches candidate token-bucket policies; its sub-millisecond sweep time is not established as end-to-end BigQuery service latency or live incident recovery time. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-architecting-governed-self-evolving-ai-agents-on-google-cloud.md)
- Source conflict retained: the policy gate requires a replenishment rate of at least 10 requests/second, while the later reported replay optimum is 5 requests/second. Treat the lower rate as an offline candidate outside that stated feasible policy, not evidence that it can pass the same production gate unchanged. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-architecting-governed-self-evolving-ai-agents-on-google-cloud.md)

### Explicit relationships

Self-evolution depends-on external policy and human authority; signed artifacts use provenance checks, not proof of semantic safety. See [[ai-coding-agent-security]] and [[multi-agent-architectures]].

### Decision and quality notes

First-party research/demo architecture, not production acceptance or a causal-safety proof. superseded-by: [policy-qualified demo assessment](#2026-10-23-governed-self-evolution-remains-a-simulated-policy-constrained-proposal), 2026-10-23T18:55:13-04:00; the interpretation that the reported optimum satisfies every stated gate is superseded by the explicit incompatible rates. Preserve both values above. The source calls the architecture production-grade, but its reported outcomes are simulated and do not establish that readiness. Signatures and AST filtering do not prove behavior, authorization completeness, or immutable-memory correctness; short telemetry deltas alone do not establish causal credit. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which self-evolving-agent simulation separates admissible policy search from unconstrained optima, 429 shedding from fulfilled demand, signed provenance from behavior, and approved topology from worker authority? See [[indexes/gaps]].


## 2026-10-25: Agents CLI extensions pin command replacements but permit native bypass

### Typed entities

project: Agents CLI; project: LangChain; project: LangGraph; project: Cloud Run; file: agents-cli-extension.yaml; file: agents-cli-extensions.yaml; concept: command override; concept: extension trust; concept: native bypass.

### Claims and evidence

- Google describes an extension system introduced in Agents CLI 1.5.0 and marked experimental in 1.8.0. Git-distributed manifests replace specific commands or add new ones; project scope wins over user scope, active command sources are inspectable, and a lockfile records exact SHAs. Install restores a pin while extension update advances it and renews third-party trust prompts. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-powering-the-agent-development-lifecycle-with-any-framework-from-adk-to-langchain-and-beyond.md)
- The 1.8.0 LangChain template replaces run/playground/eval generation and handles publishing by target while retaining shared deployment and grading paths. eval.dataset and eval.optimize explicitly refuse unsupported ADK-dependent operations; publishing also refuses the Agent Runtime target. Its weather tool is simulated, so successful sample output is not a live weather or general framework-equivalence test. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-powering-the-agent-development-lifecycle-with-any-framework-from-adk-to-langchain-and-beyond.md)
- The SBOM deployment wrapper shows a critical-vulnerability scan before delegating to native deploy. The loader sets AGENTS_CLI_DISABLE_OVERRIDES to prevent recursive wrapping, and help explicitly documents using that variable to bypass overrides. The worked verification swaps real scans for echo statements; it does not demonstrate enforced production vulnerability blocking. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-powering-the-agent-development-lifecycle-with-any-framework-from-adk-to-langchain-and-beyond.md)

### Explicit relationships

Agents CLI uses pinned extension code and command vectors; mandatory deployment policy depends-on independently protected execution/CI authority. LangChain lifecycle support depends-on supported command and deployment target. See [[ai-agent-harnesses]] and [[container-supply-chain-and-compliance]].

### Decision and quality notes

Official tutorial for an experimental system, not an installed or tested integration. superseded-by: [bypass-aware policy interpretation](#2026-10-25-agents-cli-extensions-pin-command-replacements-but-permit-native-bypass), 2026-10-25T10:07:03-04:00; the source’s broad enterprise-enforcement framing is superseded as an unavoidable security guarantee by its explicit native-bypass mechanism and demo-only scan verification, both preserved above. Pin CLI and extension versions; local code, project precedence, mutable dependencies, and shared temporary output paths need separate review. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which extension pilot verifies pinned restoration, project/user precedence, unsupported-command refusals, target compatibility, real scanner failure, and policy enforcement outside the documented native bypass? See [[indexes/gaps]].

## 2026-11-09: Routing economics depend on thinking effort and cache locality

### Typed entities

project: Gemini; project: Jev; concept: atomic classifier; concept: cost per successful task; concept: model-specific context cache; file: raw/2026-11-08-rss-cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-an.md.

### Source-backed claims

- Google's single-run 50-question study uses an atomic multi-step predicate after a broad simple/complex choice failed. It reports 48/50 classifier agreement and 34/34 held-out agreement, while a frozen keyword/length heuristic fell to 70.6% on the held-out questions. Hand-label agreement is separate from verified task success. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-an.md)
- Lowering maxOutputTokens alone reportedly did not lower easy-task thinking cost and truncated or degraded hard answers. Flash low thinking solved all 50; Flash-Lite/low-thinking escalation also solved all 50 and reportedly reduced cost/latency. These are sample-specific results rather than production routing guarantees. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-an.md)
- Model-specific prefix caches can erase routing savings for repeated long contexts. Complete task cost, retries, thinking tokens, refusals and latency matter; short standalone tasks and context-heavy turns need different baselines. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-an.md)

### Explicit relationships

Routing depends-on calibrated predicates, workload labels, model effort and cache locality; task verification uses final answers rather than classifier confidence alone. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Primary vendor experiment, explicitly not a TypeSafe partnership/endorsement. The capture alternates between 27 SIMPLE tasks and 25 hard tasks in a 50-question suite; these strata cannot be reconciled from supplied text. Subgroup comparisons are flagged pending unpublished benchmark code. Cost tables are absent, timing spans two rounds and self-hosted economics differ. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Can a reproducible routing evaluation reconcile the 50-task strata and compare low-thinking, classifier escalation, retry/refusal rates and model-specific cache costs on representative workloads? See [[indexes/gaps]].


## 2026-11-14: Closed-set Gemini decisions require workload-specific calibration

### Typed entities

project: Gemini Decision 1; project: Decisions API; concept: closed-set decision; concept: calibrated confidence; concept: routing fallback; decision: classification evaluation.
file: raw/2026-11-14-rss-gemini-decisions-api-fast-calibrated-multimodal-decisions.md.

### Claims and evidence

- Google announces gemini-decision-1 for shared multimodal input up to 256K tokens and up to 1,000 independent questions. Types include noul yes/no, choice with 2-255 options, and an ordered score rubric. Candidate probabilities are a bounded-choice output, not proof that the candidate set includes a correct action. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-gemini-decisions-api-fast-calibrated-multimodal-decisions.md)
- The vendor reports 150-250 ms end-to-end latency with nearly flat behavior for 1-100 questions and contexts up to 16K tokens. That measured scope is narrower than the maximum 256K/1,000-question request envelope. Pricing is announced as $0.10 per million input tokens with no output charge; shared input is billed once while question instructions/criteria add input tokens. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-gemini-decisions-api-fast-calibrated-multimodal-decisions.md)
- The announcement positions confidence for fallback/human routing and lists rolling ecosystem integrations, with Google Cloud support coming later. Benchmark calibration and claimed savings are vendor-reported; SDK/package compatibility, tail latency and accuracy for a particular routing or safety decision remain unmeasured. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-gemini-decisions-api-fast-calibrated-multimodal-decisions.md)

### Source interpretation resolution

Prior framing retained: The opening 150-250 ms language appears alongside support for 256K tokens and 1,000 questions.

superseded-by: [qualified interpretation](#resolution-2026-11-14-google-agent-platform-and-gemini-api-2026); timestamp: 2026-11-14T09:06:22-05:00; reason: The detailed performance paragraph supplies narrower limits than the opening feature envelope.

<a id="resolution-2026-11-14-google-agent-platform-and-gemini-api-2026"></a>

Selected interpretation: The reported low-latency measurements cover up to 16K context and 1-100 questions; maximum request support is separate.

### Explicit relationships

Closed-set routing uses candidate definitions and confidence thresholds; adoption depends-on held-out calibration, abstention and current integration availability. See [[agent-evaluation-and-benchmarks]] and [[mcp-tool-governance-and-app-surfaces]].

### Decision and quality notes

Official archived announcement, no live pricing, SDK or endpoint verification. The broad opening performance wording is narrowed by the detailed measurement envelope. Do not elevate model confidence into authorization or treat a multiple-choice router as a free-form task-success benchmark. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which held-out multimodal decision suite measures class coverage, calibration drift, abstention, false approvals, total billed input and p95 latency across the actual context/question envelope? See [[indexes/gaps]].


## 2026-11-19: Anomaly detection needs active content telemetry and is separate from enforcement

### Typed entities

project: Gemini Enterprise Agent Platform; concept: Agent Anomaly Detection; concept: private preview; concept: content telemetry; concept: monitoring coverage; file: raw/2026-11-17-rss-securing-your-agents-a-hands-on-guide-to-agent-anomaly-detection.md.

### Claims and evidence

- Google describes private-preview ADK-based detection using logging and observability data in matching supported US/EU multi-regions. Discovery needs emitted telemetry and a served request; only sessions starting after Active monitoring are analyzed. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-securing-your-agents-a-hands-on-guide-to-agent-anomaly-detection.md)
- The in-memory demo deliberately grants excessive tool access and compares benign/out-of-scope sessions with later findings. Setup/detection delays, severity and probabilities are illustrative and model-dependent; detection does not prevent the first unauthorized read. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-securing-your-agents-a-hands-on-guide-to-agent-anomaly-detection.md)
- Detected-events/monitored-agent metrics support alerts; Security Command Center can receive AGENT_SESSION_ANOMALY findings. Exporting prompts, responses and tool data requires its own access/retention/privacy decision. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-securing-your-agents-a-hands-on-guide-to-agent-anomaly-detection.md)

### Explicit relationships

Detection depends-on active coverage and content telemetry; enforcement depends-on tool authorization. See [[ai-coding-agent-security]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

First-party synthetic demo, not measured accuracy, prevention or local acceptance. Omitted the internal-only console URL/project metadata and synthetic person/customer details from wiki content. No IAM or logging enabled. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which approved synthetic evaluation measures coverage loss, post-activation scope, false positives/negatives and alert delay while enforcing content-retention/access limits? See [[indexes/gaps]].

## 2026-11-20: Tool Retrieval defers schemas while preserving execution authority

### Typed entities

project: Gemini API; project: Interactions API; concept: Tool Retrieval; concept: deferred schema; concept: client registry; file: raw/2026-11-20-rss-introducing-tool-retrieval-in-the-gemini-api.md.

### Claims and evidence

- Google announces preview Tool Retrieval in the Interactions API for Gemini 3.6 and later. With tool_search and defer_loading, tool names/descriptions remain visible while parameter schemas load when selected; retrieval and function-call steps are inspectable within an interaction. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-introducing-tool-retrieval-in-the-gemini-api.md)
- Server-side retrieval also supports deferred MCP-server tools. Client-side search can use a private registry or permission filter and introduces an application round trip; the application still executes the selected function and supplies its result. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-introducing-tool-retrieval-in-the-gemini-api.md)
- The source describes ordinary input/output token billing, a small fixed search overhead and continued billing for loaded schemas in later context. Savings depend on unused schemas outweighing loaded context; deferred schemas also aim to preserve a stable cached prefix. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-introducing-tool-retrieval-in-the-gemini-api.md)

### Explicit relationships

Tool selection uses deferred schemas; execution depends-on application authorization and validation. See [[mcp-tool-governance-and-app-surfaces]] and [[agent-context-management-and-session-continuity]].

### Decision and quality notes

First-party preview announcement; no current model/SDK availability or cost verified. Keeping a schema out of context is not permission revocation, and returning a permitted tool does not authorize every argument. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which pinned Interactions SDK/model replay verifies deferred-schema selection, per-user authorization, revoked integrations, cache behavior and total billed latency/tokens against an eager-tool baseline? See [[indexes/gaps]].


## 2026-11-23: Cross-cloud anomaly detection exports content and remains asynchronous

### Typed entities

project: Agent Anomaly Detection; library: ADK Python; concept: Telemetry API; concept: Workload Identity Federation; concept: content log event; file: raw/2026-11-23-rss-agent-anomaly-detection-safeguarding-agents-across-other-clouds.md.

### Claims and evidence

- Google describes private-preview monitoring for agents outside Google Cloud using Telemetry API traces/logs, agent resource identity and prompts/responses as OpenTelemetry log events. The documented path uses ADK Python 2.12.0+ exporters and keyless Workload Identity Federation; discovery and enabling monitoring are separate steps. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-agent-anomaly-detection-safeguarding-agents-across-other-clouds.md)
- The synthetic AWS and Foundry demonstrations detect catalog scraping/resource exhaustion and unsafe refunds after sessions run. Analysis is out of band and does not prevent the first action. Outside-Google findings appear only in the detection console, qualifying earlier generic Security Command Center integration notes for this scope. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-agent-anomaly-detection-safeguarding-agents-across-other-clouds.md)

### Explicit relationships

Cross-cloud detection depends-on content telemetry and enabled enrollment; action prevention depends-on inline authorization. See [[mcp-tool-governance-and-app-surfaces]] and [[ai-coding-agent-security]].

### Decision and quality notes

First-party synthetic examples with intentionally permissive agents, not sensitivity/precision estimates or a runtime-independent compatibility guarantee. No content capture/export enabled; synthetic order/customer details omitted. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which consented cross-cloud ADK pilot verifies federation scope, content redaction/retention, discovery-versus-enable behavior, detection delay and console-only finding delivery? See [[indexes/gaps]].


## 2026-11-28: Custom Gemini UI separates user, connector and tool identities

### Typed entities

project: Gemini Enterprise; project: StreamAssist; library: ADK; library: GcpAuthProvider; concept: workforce identity; concept: workload identity; concept: Keystore; concept: Token Vault; file: raw/2026-11-28-rss-how-to-handle-user-connector-and-agent-auth-in-gemini-enterprise-with-.md.

### Claims and evidence

- The Google guide distinguishes Google user login and Workforce Identity Federation for employee-scoped requests from Workload Identity Federation for shared machine requests. A keyless workload token does not by itself carry each employee's document ACLs, chat identity or connector consent. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-how-to-handle-user-connector-and-agent-auth-in-gemini-enterprise-with-.md)
- A custom frontend/backend must implement connector discovery, authorization status, consent relay and final exchange against the managed Keystore, then include authorized connector data stores in queries. The managed redirect page needs a custom-origin handoff configuration for the described popup flow. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-how-to-handle-user-connector-and-agent-auth-in-gemini-enterprise-with-.md)
- For custom ADK agents, the guide uses tool-level AuthenticatedFunctionTool/GcpAuthProvider with Agent Identity and Auth Manager Token Vault. Pending authorization must be validated for the signed-in session before finalization and retry; root-level OAuth instead gates the entire agent. Managed connector Keystore and custom-tool Token Vault are distinct flows. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-how-to-handle-user-connector-and-agent-auth-in-gemini-enterprise-with-.md)

### Explicit relationships

Per-user retrieval depends-on user identity; federated connectors use Keystore; protected ADK tools use Token Vault and Agent Identity. See [[ai-agent-identity-and-workload-auth]] and [[ai-coding-agent-security]].

### Decision and quality notes

First-party architecture guide; linked runnable repository not inspected or executed. No tokens, authorization codes, callback states or user identifiers copied. Retry side effects, browser origin checks and tenant isolation require tests. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which two-user/two-tenant fixture verifies ACL separation, popup origin/state validation, pending-credential ownership, token revocation, denied consent and duplicate-safe same-session retry? See [[indexes/gaps]].

## Recognizing a paused Gemini Enterprise handoff

Google’s example returns HTTP 200 from v1 `streamAssist` while a custom agent still awaits handoff confirmation. Its managed A2A 0.3.0 HTTP+JSON endpoint can invoke that agent directly. A later pause for input or authorization can still return a task when asynchronous handling is enabled.

Entities: Gemini Enterprise (project), ADK (library), Agent2Agent (concept), per-agent sharing (concept).

Relationship: Restricted invocation depends-on caller permissions and agent sharing. Reading the custom agent card uses broader privileges than sending a message.

With an ordinary caller, verify a shared agent responds and an unshared restricted agent returns HTTP 403. Handle a task separately from a final message. Avoid granting management rights just to fetch the card, since they bypass sharing checks.

confidence: 1 source, last-confirmed 2026-12-28 (Google guide for registered custom agents, built-in agents vary). [Source](../raw/2026-12-28-rss-google-gemini-enterprise-a2a.md)

## Restricting a machine caller to one agent

Google describes a project-level Discovery Engine User grant for API access and an Agent User grant on the chosen restricted agent. An attached service account or a directly federated workload can be the caller. With impersonation the service account receives the agent grant. The preview policy write replaces the whole policy, so preserve its version, etag and existing bindings.

Entities: Gemini Enterprise (project), Workload Identity Federation (concept), agent sharing (concept).

Relationship: The effective agent grant depends-on the identity presented after federation or impersonation.

Use the same ordinary caller for two restricted agents. Expect success on the shared agent and HTTP 403 on the other. Avoid management grants that bypass sharing. After the policy write, verify the previous owner still has access. See [[google-agent-platform-and-gemini-api-2026#Recognizing a paused Gemini Enterprise handoff]].

confidence: 1 source, last-confirmed 2026-12-29 (Google machine identity guide, policy editing described as preview). [Source](../raw/2026-12-29-rss-google-gemini-agent-machine-identities.md)

The two Google guides agree that an ordinary caller should be denied access to an unshared restricted agent. Direct A2A removes the initial handoff prompt. An agent can still pause later for input or consent.

confidence: 2 sources, last-confirmed 2026-12-29 (same publisher for access checks, mid-turn behavior detailed in the second guide). [Machine identities](../raw/2026-12-29-rss-google-gemini-agent-machine-identities.md) and [managed A2A](../raw/2026-12-28-rss-google-gemini-enterprise-a2a.md).

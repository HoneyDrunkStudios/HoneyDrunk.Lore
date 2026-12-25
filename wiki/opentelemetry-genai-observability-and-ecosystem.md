# OpenTelemetry GenAI Observability and Ecosystem Mapping

## Decision-useful summary
OpenTelemetry is becoming the practical neutral observability layer for LLM/agent systems. The GenAI semantic conventions standardize traces, metrics, events, token usage, model names, tool calls, and optionally prompt/response/tool content; the Ecosystem Explorer maps what instrumentation emits before teams deploy it. For HoneyDrunk, this supports local agent debugging and cost/latency analysis, but content capture must remain opt-in and privacy-filtered. [sources: raw/2026-05-18-rss-opentelemetry-blog-inside-the-llm-call-genai-observability-with-opente.md; raw/2026-05-18-rss-opentelemetry-blog-introducing-the-ecosystem-explorer-project.md]

## Claims
- OpenTelemetry GenAI semantic conventions record LLM operations with attributes such as model name, input/output token counts, finish reasons, and when explicitly opted in, full prompts, completions, tool calls, tool schemas, arguments, and tool results. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-opentelemetry-blog-inside-the-llm-call-genai-observability-with-opente.md]
- VS Code Copilot, OpenAI Codex, and Claude Code are described as emitting OpenTelemetry-compatible GenAI telemetry surfaces: Copilot emits traces/metrics/events, Codex exports structured log events and OTel metrics, and Claude Code exports metrics/log events with trace support in beta. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-opentelemetry-blog-inside-the-llm-call-genai-observability-with-opente.md]
- GenAI content capture is disabled by default in the Copilot example because prompts, tool arguments, and tool results can contain sensitive data; enabling it improves debugging but increases privacy and storage risk. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-opentelemetry-blog-inside-the-llm-call-genai-observability-with-opente.md]
- Aspire Dashboard can receive local OTLP telemetry and visualize traces, metrics, and structured logs for GenAI workloads without requiring a cloud telemetry account. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-opentelemetry-blog-inside-the-llm-call-genai-observability-with-opente.md]
- OpenTelemetry's Ecosystem Explorer is live as a work-in-progress site; it maps Java agent instrumentation first, indexing 240+ Java auto-instrumentations with spans, metrics, attributes, configuration options, and version-change data. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-opentelemetry-blog-introducing-the-ecosystem-explorer-project.md]
- Ecosystem Explorer expansion priorities include Collector components, Java extensions/native instrumentation, Python and JavaScript instrumentation packages, and GenAI/LLM framework telemetry from frameworks such as LangChain, LlamaIndex, OpenAI clients, and Anthropic clients. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-opentelemetry-blog-introducing-the-ecosystem-explorer-project.md]

## Typed entities
- standard: OpenTelemetry Semantic Conventions for Generative AI
- project: OpenTelemetry Ecosystem Explorer
- site: explorer.opentelemetry.io
- tool: VS Code Copilot
- tool: OpenAI Codex
- tool: Claude Code
- tool: Aspire Dashboard
- protocol: OTLP
- signal: trace
- signal: metric
- signal: structured log event
- attribute: gen_ai.request.model
- attribute: gen_ai.usage.input_tokens
- attribute: gen_ai.usage.output_tokens
- attribute: gen_ai.response.finish_reasons
- library/framework: LangChain
- library/framework: LlamaIndex
- client/library: OpenAI client
- client/library: Anthropic client
- concept: GenAI observability
- concept: content capture privacy risk

## Explicit relationships
- GenAI observability uses OpenTelemetry semantic conventions to make model calls, token usage, tool calls, and retries inspectable.
- Agent harnesses depend-on telemetry to debug latency, cost, retry loops, and tool behavior.
- Full prompt/tool content capture contradicts privacy-by-default operation unless explicitly enabled for safe local debugging.
- Aspire Dashboard uses OTLP to receive local telemetry and visualize traces/metrics/logs.
- Ecosystem Explorer complements the OpenTelemetry Registry by mapping emitted telemetry and version changes, not only component discovery.
- GenAI framework instrumentation depends-on semantic convention adoption and ecosystem mapping before teams can compare emitted signals reliably.

## HoneyDrunk implications
- Add OTel/GenAI telemetry as a first-class harness concern for OpenClaw/Grid agents: trace model calls, tool calls, retries, token cost, and long waits.
- Keep prompt/tool-result content capture off by default; enable only in local/private debugging sessions with redaction and retention limits.
- Use Aspire Dashboard or equivalent local OTLP tooling for agent debugging before sending sensitive telemetry to cloud observability backends.
- Track Ecosystem Explorer maturity for .NET, Collector, JavaScript, Python, and GenAI instrumentation when choosing observability libraries.

## Confidence and quality notes
- Quality posture: decision-usable for observability architecture. Sources are official OpenTelemetry blog posts; still validate exact tool flags and schema versions against current docs before implementation.
- Privacy filter: raw command examples retained only as public local-dev guidance; no prompts, tokens, DSNs, or private telemetry copied.

## 2026-05-19 compile additions

### Claims
- OpenTelemetry Blueprints and Reference Implementations are an End User SIG + Developer Experience SIG initiative to provide prescriptive, opinionated adoption guidance without replacing component-level docs. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-opentelemetry-blog-introducing-otel-blueprints-and-reference-implement.md]
- The OTel blueprint structure is intended to include Summary, Common Challenges, General Guidelines, and Implementation sections, scoping only the observability problems in scope and pointing to existing docs for component-level steps. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-opentelemetry-blog-introducing-otel-blueprints-and-reference-implement.md]
- Initial blueprint focus areas include non-Kubernetes infrastructure/process instrumentation, Kubernetes observability, and centralized telemetry platforms; blueprints can relate, overlap, or extend each other. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-opentelemetry-blog-introducing-otel-blueprints-and-reference-implement.md]
- Reference implementations are snapshots of real-world OpenTelemetry adoption that implement one or more blueprints; Adobe, Mastodon, and Skyscanner are cited as already-published examples. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-opentelemetry-blog-introducing-otel-blueprints-and-reference-implement.md]
- The source explicitly warns that AI-assisted development can increase accidental OTel complexity by adding duplicated or inconsistent configuration/deployment patterns unless teams share a strategy. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-opentelemetry-blog-introducing-otel-blueprints-and-reference-implement.md]

### Typed entities
- project: OpenTelemetry Blueprints
- project: OpenTelemetry Reference Implementations
- SIG: OpenTelemetry End User SIG
- SIG: OpenTelemetry Developer Experience SIG
- organization/reference implementer: Adobe
- organization/reference implementer: Mastodon
- organization/reference implementer: Skyscanner
- concept: essential complexity
- concept: accidental complexity
- pattern: centralized telemetry platform
- pattern: Kubernetes observability
- pattern: non-Kubernetes infrastructure instrumentation

### Explicit relationships
- OTel Blueprints complement, not supersede, existing OpenTelemetry component documentation.
- Reference Implementations implement one or more Blueprints and ground prescriptive guidance in real deployments.
- AI-assisted configuration can cause accidental OTel complexity unless observability strategy is shared and enforced.

### HoneyDrunk implications
- For OpenClaw/Grid observability, write an internal “HoneyDrunk OTel blueprint” before allowing agents to add telemetry config piecemeal.
- Prefer one shared collector/exporter/context-propagation pattern per environment; duplicated agent-added variants should be linted out.

## 2026-05-20 compile additions

### Claims
- In legacy/industrial environments, OpenTelemetry security controls often shift from source instrumentation to Collector/intermediary placement because source systems may not support modern agents, TLS/auth, or regular patching. confidence: 1 official OTel blog source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-opentelemetry-blog-applying-opentelemetry-security-practices-in-legacy.md]
- The OTel legacy-environment guidance prefers running the Collector as an external bridge where possible, so the telemetry boundary can be patched independently of long-lived or change-restricted systems. confidence: 1 official OTel blog source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-opentelemetry-blog-applying-opentelemetry-security-practices-in-legacy.md]
- Sensitive operational telemetry in manufacturing/legacy environments can include production processes, machine configuration, asset identifiers, operational states, and plant-level performance data; it is not limited to typical PII. confidence: 1 official OTel blog source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-opentelemetry-blog-applying-opentelemetry-security-practices-in-legacy.md]

### Typed entities
- component: OpenTelemetry Collector
- pattern: external Collector bridge
- environment type: legacy industrial system
- concept: telemetry pipeline as control boundary
- control: bind Collector endpoints narrowly
- control: data minimization
- control: redaction/filter/transform processors
- concept: sensitive operational data

### Explicit relationships
- OpenTelemetry Collector placement depends-on legacy system modifiability, network segmentation, and patching constraints.
- External Collector bridge supersedes embedded Collector deployment as the preferred pattern when legacy systems cannot be patched quickly.
- Sensitive operational data contradicts a PII-only privacy model for telemetry.

### HoneyDrunk implications
- For any agent/device/industrial-adjacent telemetry, classify operational sensitivity explicitly before exporting traces/logs.
- Treat Collector placement and endpoint binding as architecture decisions, not default config; weak segmentation makes Collector exposure more important.

## 2026-05-22 compile additions

### Claims
- OpenTelemetry graduated from CNCF incubation to a CNCF Graduated Project on 2026-05-21. confidence: 1 official source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-opentelemetry-blog-opentelemetry-is-a-cncf-graduated-project.md]
- The graduation announcement frames OpenTelemetry as an open, vendor-neutral observability framework created from OpenTracing/OpenCensus and supported by thousands of contributors, maintainers, end users, and organizations. confidence: 1 official source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-opentelemetry-blog-opentelemetry-is-a-cncf-graduated-project.md]
- Graduation is a governance/ecosystem maturity signal, not a claim that GenAI semantic conventions or every instrumentation package are final/stable. confidence: 1 official source plus compile judgment, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-opentelemetry-blog-opentelemetry-is-a-cncf-graduated-project.md]

### Typed entities
- project: OpenTelemetry
- foundation: CNCF
- lifecycle state: CNCF Graduated Project
- predecessor project: OpenTracing
- predecessor project: OpenCensus

### Explicit relationships
- OpenTelemetry graduation reinforces vendor-neutral observability as a strategic dependency for agent/runtime telemetry.
- CNCF graduation strengthens ecosystem-confidence posture but does not supersede schema/version validation for specific GenAI instrumentation.

### HoneyDrunk implications
- Treat OTel as the default neutral observability vocabulary for OpenClaw/Grid agents unless a concrete constraint says otherwise.
- Continue pinning semantic-convention and SDK versions; project graduation is not a license for unversioned telemetry assumptions.

## 2026-05-26 compile additions

### Claims
- CNCF TAG guidance frames ingress request tracing for multi-tenant SaaS as a product/platform capability built around generate-or-preserve Trace IDs, per-service Span IDs, parent-child span relationships, and W3C Trace Context propagation. confidence: 1 CNCF source, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-tldr-devops-designing-end-to-end-ingress-request-tracing-for-multi-ten.md]
- The framework explicitly excludes request payloads, credentials, secrets, tokens, and PII from trace metadata; it recommends operational metadata only: trace/span/parent IDs, service and operation names, timestamps, duration, status, and HTTP code. confidence: 1 CNCF source, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-tldr-devops-designing-end-to-end-ingress-request-tracing-for-multi-ten.md]
- Trace export should be configuration-only through Kubernetes/operator workflows, and telemetry backend failures must not block customer requests; partial/dropped traces are acceptable while failed requests are not. confidence: 1 CNCF source, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-tldr-devops-designing-end-to-end-ingress-request-tracing-for-multi-ten.md]
- The hardest part of distributed tracing adoption is complete coverage: if some services fail to propagate context, traces become operationally unreliable; the source recommends CI/CD checks, service onboarding checklists, and adoption tracking. confidence: 1 CNCF source, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-tldr-devops-designing-end-to-end-ingress-request-tracing-for-multi-ten.md]

### Typed entities
- standard: W3C Trace Context
- header: `traceparent`
- header: `tracestate`
- identifier: Trace ID
- identifier: Span ID
- identifier: Parent Span ID
- platform: Kubernetes
- concept: multi-tenant SaaS ingress tracing
- control: configuration-only telemetry export
- control: non-disruptive tracing failure mode
- control: tracing adoption CI/CD checks

### Explicit relationships
- OpenTelemetry uses W3C Trace Context to propagate trace/span relationships across service boundaries.
- SaaS incident response depends-on trace continuity across ingress, auth, orchestration, data, and downstream services.
- Trace metadata privacy depends-on excluding payloads, credentials, tokens, secrets, and PII by design.
- Complete distributed tracing depends-on organizational enforcement, not only instrumentation libraries.

### HoneyDrunk implications
- For Grid/OpenClaw services, standardize trace headers and response-header lookup keys early; debugging multi-agent requests without stable trace IDs will not scale.
- Add "telemetry must not break requests" and "no payload/secrets in traces by default" as acceptance criteria for any HoneyDrunk tracing rollout.

## 2026-05-31 compile additions

### Claims
- Skyscanner runs over 1,000 microservices across 24 production Kubernetes clusters and manages most OpenTelemetry Collector work with a six-person platform/Hubble team, demonstrating that centralized collector ownership can scale when service teams get strong defaults. confidence: 1 official OpenTelemetry case-study source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-opentelemetry-blog-how-skyscanner-scales-opentelemetry-managing-collec.md]
- Skyscanner uses a central telemetry DNS endpoint with Istio routing to the nearest gateway collector, plus two collector patterns: gateway collectors for bulk OTLP traces/metrics and daemonset agent collectors for Prometheus scraping of platform services. confidence: 1 official OpenTelemetry case-study source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-opentelemetry-blog-how-skyscanner-scales-opentelemetry-managing-collec.md]
- Skyscanner generates platform HTTP/gRPC metrics from Istio service-mesh spans through the span metrics connector, avoiding higher-cardinality native Istio metrics and providing metrics for services without code instrumentation. confidence: 1 official OpenTelemetry case-study source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-opentelemetry-blog-how-skyscanner-scales-opentelemetry-managing-collec.md]
- Skyscanner disables most OpenTelemetry Java auto-instrumentations by default in a shared Java base image, then enables a curated set and allows service teams to opt into more; this provides consistency without forcing every service owner to understand all OTel internals. confidence: 1 official OpenTelemetry case-study source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-opentelemetry-blog-how-skyscanner-scales-opentelemetry-managing-collec.md]
- Skyscanner uses SDK views to drop HTTP/RPC metrics while preserving spans when service-mesh metrics already cover the platform view; individual services can selectively keep/rename app-specific metrics to avoid duplicate counting. confidence: 1 official OpenTelemetry case-study source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-opentelemetry-blog-how-skyscanner-scales-opentelemetry-managing-collec.md]
- The Skyscanner case study recommends starting collectors simply with memory limiter, batch processor, and exporter; adding filter processors early for high-volume false-positive errors; and progressively promoting collector changes across cluster tiers. confidence: 1 official OpenTelemetry case-study source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-opentelemetry-blog-how-skyscanner-scales-opentelemetry-managing-collec.md]

### Typed entities
- organization: Skyscanner
- team: Hubble platform team
- component: OpenTelemetry Collector
- deployment pattern: gateway collector ReplicaSet
- deployment pattern: agent collector DaemonSet
- service mesh: Istio
- connector: span metrics connector
- instrumentation: OpenTelemetry Java agent
- control: SDK view file
- control: filter processor
- deployment tool: Argo CD

### Explicit relationships
- Platform-managed base images and wrapper libraries make OpenTelemetry adoption easier for service teams.
- Istio spans can be transformed into lower-cardinality platform metrics when direct SDK metrics would duplicate or overload telemetry.
- SDK metric views complement tracing by dropping selected metric aggregations without disabling span instrumentation.
- Collector configuration quality depends-on progressive rollout because central collector mistakes affect many services.

### HoneyDrunk implications
- For Grid/OpenClaw, define one shared OTel base/wrapper pattern before service-by-service agent-added instrumentation spreads.
  - superseded-by: [[opentelemetry-genai-observability-and-ecosystem#2026-09-27: Share SDK configuration without assuming a measurement wrapper]]; 2026-09-27T10:05:54-04:00. Reason: the June 24 API-specific guidance narrows the May compile's unqualified recommendation. The April Skyscanner case study describes environment/resource setup wrappers, not evidence that a replacement measurement API should be the default. Preserve configuration reuse; require explicit behavior and overhead justification for measurement wrappers. This corrects a Lore inference, not a contradiction between the two underlying reports.
- Avoid duplicate HTTP/RPC metrics if a gateway/service-mesh layer already provides platform latency metrics; preserve traces for debugging.
- Add filter processors for expected non-error statuses early to avoid noisy sampling/cost surprises.

## 2026-06-04 compile additions

### Claims
- Microsoft Foundry extends tracing and evaluations to agents built on LangChain, LangGraph, OpenAI SDK, Microsoft Agent Framework, or custom frameworks through OpenTelemetry, so tool calls, LLM invocations, and handoffs can land in one trace view. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-2026-from-observability-to-roi-for-ai-age.md]
- Foundry's Azure Developer CLI observability experience brings tracing, logging, and evaluation insights into `azd`, terminal, and VS Code workflows for hosted agents. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-2026-from-observability-to-roi-for-ai-age.md]
- Intelligent trace sampling runs evaluations against a curated sample of live production traces instead of every trace, balancing continuous quality monitoring against evaluation cost. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-2026-from-observability-to-roi-for-ai-age.md]

### Typed entities
- framework: LangGraph
- SDK: OpenAI SDK
- framework: Microsoft Agent Framework
- product: Microsoft Foundry observability
- tool: Azure Developer CLI / `azd`
- control: intelligent trace sampling
- feature: trace replay
- feature: traces to dataset

### Explicit relationships
- Foundry observability uses OpenTelemetry as the common trace language across agent frameworks.
- Evaluation sampling depends-on trace filtering so production quality checks do not require evaluating every request.
- Trace replay complements ordinary logs by showing prompt, decision, tool call, and model output sequence.

### HoneyDrunk implications
- Keep OpenClaw traces framework-neutral where possible; emit OTel spans for model calls, tool calls, handoffs, retries, and long waits.
- Add sampling rules before high-volume agent deployment; "evaluate everything" will become a cost and privacy problem.
- Use traces-to-dataset only after redaction rules are in place, because production traces may contain private prompt/tool content.

## 2026-06-08 compile additions

### Claims
- GitHub Copilot SDK GA includes OpenTelemetry tracing with W3C trace-context propagation across CLI startup, JSON-RPC calls, session operations, and tool execution. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-copilot-sdk-is-now-generally-available.md]
- The OWASP Agent Observability Standard MCP extension proposes inspecting MCP requests and responses through guardian-agent decisions before continuing tool/model flow, which is adjacent to observability because the security decision point sees the same tool-call sequence that traces should record. confidence: 1 OWASP AOS source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-instrument-mcp-agent-observability-standard.md]
- VS Code Copilot May updates include richer agent terminal/run UX and session sync/history, reinforcing that agent observability includes local IDE/client state as well as backend traces. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-github-copilot-in-visual-studio-code-may-releases.md]

### Typed entities
- SDK: GitHub Copilot SDK
- standard: W3C Trace Context
- protocol/API: JSON-RPC
- standard: OWASP Agent Observability Standard / AOS
- protocol: Model Context Protocol
- concept: guardian-agent decision
- surface: VS Code Agents window
- feature: session sync

### Explicit relationships
- Copilot SDK uses W3C trace context to connect CLI/session/tool execution spans.
- Guardian-agent mediation complements OTel tracing by adding policy decisions to the tool-call control path.
- Agent observability depends-on client/session state as well as model/tool spans when agents run across IDE, CLI, cloud, and desktop-app surfaces.

### HoneyDrunk implications
- For OpenClaw/Grid, capture both execution telemetry and policy decisions: tool requested, policy result, modified arguments if safe to log, execution result, and verification outcome.
- Keep prompt/tool content redaction aligned with policy logs; a denied exfiltration-like call can still leak data if logged verbatim.

### Quality notes
- GitHub is authoritative for SDK capability. AOS is an OWASP standard source but should be evaluated for implementation maturity and compatibility with existing OTel pipelines.

## 2026-06-09 compile additions

### Claims
- Datadog argues feature-flag rollout decisions need a unified data model that correlates flag state, error rates, traces, session replay, funnel/product data, warehouse metrics, data-quality signals, and LLM evaluation scores without exports or tab switching. confidence: 1 Datadog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-how-a-unified-data-model-improves-feature-flag-rollout-decisions-datad.md]
- The same source frames fragmented integrations as particularly risky for agentic release workflows because agents lack human judgment for navigating disconnected tabs, ownership, and implicit context. confidence: 1 Datadog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-how-a-unified-data-model-improves-feature-flag-rollout-decisions-datad.md]
- Datadog's agentic release example uses MCP to let an agent correlate a treatment-group error spike with flag exposure data, traces, Android version, warehouse segment size, and Slack reporting before holding part of a rollout. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-how-a-unified-data-model-improves-feature-flag-rollout-decisions-datad.md; page: [[mcp-tool-governance-and-app-surfaces]]]

### Typed entities
- product: Datadog Feature Flags
- product: Datadog Experiments
- product: Datadog Product Analytics
- product: Datadog Session Replay
- product: Datadog MCP Server
- standard: OpenFeature SDK
- concept: warehouse-native experimentation
- metric/context: flag exposure data
- metric/context: LLM evaluation score

### Explicit relationships
- Feature-flag observability depends-on release state, product signals, infrastructure traces, and business metrics sharing identifiers/data model.
- Agentic rollout decisions depend-on complete correlated context because missing telemetry or disconnected ownership can cause unsafe automated action.
- OpenFeature and warehouse-native experimentation complement platform observability by preserving code/data portability.

### HoneyDrunk implications
- Do not allow unattended release/rollout agents until traces, feature exposure, user segment impact, rollback, and notification paths are available as governed tool calls.
- Keep product analytics and LLM eval metrics linkable to trace IDs or release/flag IDs where possible; otherwise agent decisions will be hard to audit.

### Quality notes
- Datadog source is vendor-authored and product-positioned, but the unified-data-model requirement is decision-useful for any agentic release workflow.

## 2026-06-11 compile additions: App Service agent views and Codex telemetry

### Source-backed claims
- Azure App Service's AI preview Agents tab reads Application Insights telemetry from apps that emit OpenTelemetry GenAI semantic conventions, grouping on `gen_ai.agent.name`, `gen_ai.agent.id`, and `gen_ai.usage.*`. Source: `raw/2026-06-11-web-microsoft-learn-build-agentic-web-applications-in-azure-app-service-azure-app-service.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-11.
- Microsoft's .NET multi-agent monitoring tutorial shows Microsoft Agent Framework agents wrapped with `UseOpenTelemetry`, Azure Monitor OpenTelemetry distro export, and Application Insights drilldowns for agent runs, tool calls, token consumption, and GenAI errors. Source: `raw/2026-06-11-web-microsoft-learn-monitor-a-multi-agent-app-with-opentelemetry-and-application-insights-ne.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-11.
- The tutorial explicitly warns that `EnableSensitiveData = true` includes message content in spans, is off by default, and should be disabled or controlled through `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` in production. Source: `raw/2026-06-11-web-microsoft-learn-monitor-a-multi-agent-app-with-opentelemetry-and-application-insights-ne.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-11.
- OpenAI says Codex supports OpenTelemetry log export for events such as user prompts, tool approval decisions, tool execution results, MCP server usage, and network proxy allow/deny events; Codex activity logs also flow through OpenAI's Compliance Platform for Enterprise/Edu customers. Source: `raw/2026-06-11-web-openai-running-codex-safely-at-openai.md`. confidence: 1 official OpenAI source, last-confirmed 2026-06-11.

### Typed entities
- product: Azure App Service AI Agents tab
- product: Application Insights Agents preview
- package: Azure Monitor OpenTelemetry distro
- method: `UseOpenTelemetry`
- environment variable: `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`
- product: OpenAI Codex
- product: OpenAI Compliance Platform
- signal: tool approval decision log
- signal: network proxy allow/deny event

### Explicit relationships
- Application Insights agent views depend-on OpenTelemetry GenAI semantic attributes emitted by application code.
- Message-content capture improves debugging but contradicts privacy-by-default operation unless explicitly approved and redacted.
- Codex telemetry complements endpoint/process logs by exposing user/agent intent, approvals, MCP usage, and network policy decisions.

### HoneyDrunk implications
- For OpenClaw/Grid telemetry, capture both execution spans and policy decisions: tool requested, approval result, network allow/deny, and verification outcome.
- Keep prompt/message/tool-result content capture off by default; allow only local or explicitly approved debugging with retention limits.
- Use GenAI attributes consistently so local dashboards and cloud views can group by agent, model, tool, token usage, and errors.

### Quality notes
- Microsoft and OpenAI sources are authoritative for their own products. Exact attribute names and SDK hooks should still be pinned to package versions before implementation.

## 2026-06-17 compile additions: agentic system observability at scale

### Source-backed claims
- Microsoft's dynamic agents-at-scale pattern uses OpenTelemetry instrumentation, an OpenTelemetry Collector, Application Insights, Azure Monitor, and Log Analytics to correlate orchestrator, agent, model, semantic-cache, and external-call behavior across one conversation trace. Source: `raw/2026-06-17-web-learn-microsoft-com-dynamic-ai-agents-at-scale-pattern-azure-architecture-center.md`. confidence: 1 Microsoft Architecture Center source, last-confirmed 2026-06-17.
- The same source distinguishes ordinary system observability from agentic application observability: teams need to know which agent responded slowly, what sequence of calls led to poor output, which model parameters/prompts were active, and where coordination failed. Source: `raw/2026-06-17-web-learn-microsoft-com-dynamic-ai-agents-at-scale-pattern-azure-architecture-center.md`. confidence: 1 source, last-confirmed 2026-06-17.
- Microsoft recommends tracking system performance, LLM inference performance, usage/engagement, and quality/model-accuracy metrics, including latency, throughput, TTFT, token usage, content-safety triggers, active conversations, intent selection accuracy, instruction adherence, groundedness, and bias. Source: `raw/2026-06-17-web-learn-microsoft-com-dynamic-ai-agents-at-scale-pattern-azure-architecture-center.md`. confidence: 1 source, last-confirmed 2026-06-17.
- The dynamic agents-at-scale source says observability can include system prompts, model parameters, user inputs, conversation history, and outputs for reproducibility, but also lists secure data handling and masking/omission of sensitive information as a best practice. Source: `raw/2026-06-17-web-learn-microsoft-com-dynamic-ai-agents-at-scale-pattern-azure-architecture-center.md`. confidence: 1 source, last-confirmed 2026-06-17.

### Typed entities
- service: Application Insights
- service: Azure Monitor
- service: Log Analytics
- component: OpenTelemetry Collector
- protocol: OTLP
- metric: time to first token / TTFT
- metric: intent selection accuracy
- concept: semantic observability
- concept: behavioral observability
- control: telemetry sampling
- control: sensitive-data masking

### Explicit relationships
- Agentic observability extends logs, metrics, and traces with semantic/behavioral signals about prompts, tools, agent selection, and collaboration.
- Trace IDs and span IDs connect orchestrators, agents, caches, models, and external tools into one conversation path.
- Reproducibility depends-on capturing enough prompt/model/context metadata, while privacy depends-on masking, omission, sampling, and retention controls.
- Agent selector evaluation complements observability because production traces alone do not prove that the right agent should have been selected.

### HoneyDrunk implications
- For OpenClaw/Honeyclaw, log enough structure to reconstruct agent routing, tool calls, model IDs, token usage, approval outcomes, and verification results.
- Keep prompt/user-input/output capture behind explicit debug or evaluation modes with retention limits; default telemetry should favor metadata over raw sensitive content.
- Add agent-selection metrics if HoneyDrunk adopts dynamic routing: invoke accuracy, selector precision/recall, and "direct invoke vs orchestrator path" counts.

### Quality notes
- Microsoft source is architecture guidance and Azure-centered. The telemetry categories are broadly useful; product-specific dashboards should not drive HoneyDrunk architecture unless local needs justify Azure Monitor/Application Insights.

## 2026-06-22 compile additions: OTAP/Arrow dataflow for high-volume telemetry

### Source-backed claims
- OpenTelemetry Arrow Phase 2 positions OTAP/Arrow as more than a wire transport: Arrow becomes an in-pipeline columnar representation inside a Rust Dataflow Engine with batched telemetry, bounded channels, backpressure, shared-nothing thread-per-core execution, and live reconfiguration. Source: `raw/2026-06-22-rss-opentelemetry-io-otel-arrow-phase-2-from-efficient-transport-to-effici.md`. confidence: 1 official OpenTelemetry source, last-confirmed 2026-06-22.
- The source reports benchmark examples where rule-processing CPU stayed near flat under high log volume compared with a much higher Collector OTLP path, and it reports 10-20x throughput gains for OTAP over OTLP in the same runtime; treat those as source benchmark snapshots, not HoneyDrunk capacity evidence. Source: `raw/2026-06-22-rss-opentelemetry-io-otel-arrow-phase-2-from-efficient-transport-to-effici.md`. confidence: 1 official source, last-confirmed 2026-06-22.
- The Dataflow Engine is described as incubation-stage, so the strategic signal is future high-volume telemetry architecture rather than an immediate production default. Source: `raw/2026-06-22-rss-opentelemetry-io-otel-arrow-phase-2-from-efficient-transport-to-effici.md`. confidence: 1 official source, last-confirmed 2026-06-22.

### Typed entities
- protocol/project: OpenTelemetry Arrow / OTAP
- data format: Apache Arrow
- component: Rust Dataflow Engine
- concept: columnar telemetry
- control: bounded channel
- control: backpressure
- execution model: thread-per-core shared-nothing
- protocol: OTLP

### Explicit relationships
- OTAP/Arrow complements OTLP by optimizing high-volume telemetry transport and in-pipeline processing.
- Columnar batched telemetry can reduce repeated parsing/allocation work compared with row-oriented processing.
- Backpressure and bounded channels complement telemetry reliability by making overload behavior explicit.
- Incubation status means OTAP/Arrow does not supersede stable Collector pipelines yet.

### HoneyDrunk implications
- Keep OTAP/Arrow on the watchlist for high-volume agent traces, logs, and event streams, especially if OpenClaw/Grid telemetry volume outgrows simple Collector pipelines.
- Do not adopt incubation telemetry infrastructure without local load tests, fallback path, operational ownership, and privacy/redaction parity.

### Quality notes
- Official OpenTelemetry source. Benchmark numbers are useful directional evidence but require local reproduction on HoneyDrunk trace/log shapes.

## 2026-08-20 compile additions: OpenTelemetry Demo 3.0 agentic stack

### Source-backed claims
- OpenTelemetry Demo 3.0 intentionally renamed custom telemetry attributes from `app.*` to `demo.*`, breaking existing dashboards but resolving namespace conflict with OpenTelemetry semantic conventions. Source: `raw/2026-08-20-web-opentelemetry-blog-we-broke-the-otel-demo.md`. confidence: 1 official OpenTelemetry source, last-confirmed 2026-08-20.
- Demo 3.0 adds an agentic AI stack with a LangGraph ReAct agent, MCP server, chatbot UI, multi-turn requests, LLM response caching, and traces covering chatbot-to-agent-to-MCP-to-microservice flow. Source: `raw/2026-08-20-web-opentelemetry-blog-we-broke-the-otel-demo.md`; page: [[ai-agent-harnesses]]. confidence: 1 source, last-confirmed 2026-08-20.
- The demo adds a GenAI normalizer processor to convert Traceloop/OpenLLMetry telemetry into official `gen_ai.*` semantic conventions. Source: `raw/2026-08-20-web-opentelemetry-blog-we-broke-the-otel-demo.md`. confidence: 1 source, last-confirmed 2026-08-20.
- Demo 3.0 also adds continuous profiling, OpAMP server visibility for Collector state/config/health, mixed instrumentation examples, SQLCommenter support, a k6-based load generator with OTLP metrics, telemetry sanity tests, and a major vulnerability-backlog cleanup. Source: `raw/2026-08-20-web-opentelemetry-blog-we-broke-the-otel-demo.md`. confidence: 1 source, last-confirmed 2026-08-20.

### Typed entities
- project: OpenTelemetry Demo 3.0
- attribute namespace: `demo.*`
- deprecated namespace: `app.*`
- semantic convention: `gen_ai.*`
- processor: GenAI normalizer processor
- framework: LangGraph
- protocol/tooling: MCP
- protocol: OpAMP
- tool: k6
- extension: `xk6-otel`
- feature: continuous profiling
- feature: SQLCommenter

### Explicit relationships
- Semantic-convention alignment can supersede backward-compatible dashboards when a reference demo needs long-term correctness.
- Agentic observability depends-on tracing UI, agent reasoning/tool selection, MCP calls, model latency/cache behavior, and downstream service effects together.
- Telemetry sanity tests complement dependency cleanup by making broad upgrades reviewable.
- OpAMP complements Collector observability by exposing active Collector state, version, configuration, and health.

### HoneyDrunk implications
- Use the Demo 3.0 changes as a reminder to namespace HoneyDrunk custom telemetry carefully before dashboards become expensive to migrate.
- For agent products, instrument the full user request path across UI, planner/agent, MCP/tools, model calls, cache, and downstream services.
- Add telemetry sanity tests before large dependency or collector-pipeline migrations; otherwise observability changes can quietly break dashboards.

### Quality notes
- Official OpenTelemetry source. It is reference-demo evidence; validate exact Collector processors, semconv names, and compatibility against local package versions.

## 2026-09-14: Environment-carrier release candidate

### Typed entities

project: OpenTelemetry; concept: environment carrier; concept: trace context; concept: baggage.

### Claims and evidence

- The September 11 OpenTelemetry post describes an environment-carrier release candidate: startup extraction, then injection into a separate copied environment for each child. Name normalization uppercases ASCII and replaces unsupported characters; configured propagators parse and validate values. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-opentelemetry-blog-help-us-stabilize-environment-variable-context-prop.md)
- The carrier transports context only: it does not create spans, configure an SDK, or automatically bridge Pods. Receivers must treat fields as untrusted and review baggage across trust boundaries; propagation variables must not carry secrets. The post sets a feedback floor of November 2, 2026 plus at least 14 days without new related issues before stabilization, with the interval restarting after substantive updates. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-opentelemetry-blog-help-us-stabilize-environment-variable-context-prop.md)

### Explicit relationships

Child-process tracing uses environment carriers; concurrent child isolation depends-on separate environment copies. Cross-Pod tracing depends-on explicit injection into each target.

### Decision and quality notes

Primary full-text evidence, attributed to Robert Pająk (Splunk), CC BY 4.0; this section paraphrases the captured post. Release-candidate guidance is not a Stable specification or proof of SDK support. Test Windows normalization, sibling isolation, and receiving propagators. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which HoneyDrunk CI or batch process chains should test environment-carrier propagation, including Windows normalization, sibling isolation, baggage filtering, and language SDK support? See [[indexes/gaps]].

## 2026-09-14: Metric overflow changes breakdown reliability

### Typed entities

project: OpenTelemetry; concept: metric cardinality; concept: overflow aggregation; concept: delta temporality.

### Claims and evidence

- The captured OpenTelemetry guide describes a default 2,000-combination SDK limit per metric stream. Overflow folds values into an otel.metric.overflow=true point while discarding the entire measurement-attribute set. Counter totals remain represented, but attribute-filtered or grouped results can undercount, including filters on a low-cardinality boolean. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-opentelemetry-blog-metric-cardinality-limits-in-opentelemetry-a-practi.md)
- Resource and instrumentation-scope attributes are distinct from the discarded measurement attributes. An SDK cap does not bound fleet/backend cardinality over time. Delta sizing considers active combinations per collection cycle; cumulative sizing considers combinations retained across process lifetime. An empty overflow query does not prove safety when SDK support or exporter labels differ. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-opentelemetry-blog-metric-cardinality-limits-in-opentelemetry-a-practi.md)

### Explicit relationships

Metric breakdown reliability depends-on overflow visibility; intentional high cardinality depends-on temporality, bounded active dimensions, and memory budgets.

### Decision and quality notes

Primary full-text evidence, attributed to Cijo Thomas (Microsoft), CC BY 4.0; this section paraphrases the captured guide. Audit actual SDK behavior and labels before using an alert. Prefer removing accidental dimensions before increasing caps. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which SLO, paging, or autoscaling metrics lose filtered coverage on overflow, and do deployed SDKs/exporters expose the overflow marker with tested temporality and limits? See [[indexes/gaps]].

## 2026-09-18: Processor stability includes emitted metadata contracts

### Typed entities

project: OpenTelemetry Collector; project: Kubernetes attributes processor; concept: semantic conventions; concept: telemetry compatibility.

### Claims and evidence

- OpenTelemetry announces Kubernetes attributes processor v1.0.0 for contrib, Kubernetes, and custom Collector builds. The summary says Kubernetes semantic conventions reached stability in 1.42.0 before processor promotion, which also required testing, benchmarks, documentation, and telemetry stability. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-opentelemetry-kubernetes-attributes-v1.md)
- The announcement warns that promotion includes attribute-name and other migration changes that can break existing consumers. This processor milestone does not imply equal stability for all Collector components or distributions. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-opentelemetry-kubernetes-attributes-v1.md)

### Explicit relationships

Processor graduation depends-on stable semantic conventions and telemetry contracts; collector upgrades depend-on compatible downstream queries and configuration. See [[kubernetes-platform-governance-and-cicd]].

### Decision and quality notes

Official announcement summary; the migration guide itself is not captured here, so do not invent exact renamed attributes or upgrade instructions. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which Kubernetes attributes processor migration changes affect HoneyDrunk Collector configuration, emitted metadata, dashboards, and queries, and what fixtures verify compatibility? See [[indexes/gaps]].


## 2026-09-19: Parallel metric export needs instrumentation and semantic checks

### Typed entities

person: Martin Costello; library: OpenTelemetry.Exporter.OpenTelemetryProtocol; library: OpenTelemetry.Exporter.Prometheus.AspNetCore; concept: .NET Meter; project: Prometheus.

### Claims and evidence

- Costello describes migrating prometheus-net instrumentation to .NET Meter instruments and exporting the same measurements through OTLP and an application Prometheus scrape endpoint. Registering the meter and both exporters enables comparison; exporter replacement alone does not migrate the instrumentation. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-dotnet-dual-otlp-prometheus-metrics.md)
- The captured example uses a beta Prometheus exporter and identifies summaries, native histograms, and experimental OpenMetrics 2.0 as unsupported in that path. It separately describes HTTP/protobuf OTLP to an enabled Prometheus OTLP receiver, which avoids the scrape exporter. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-dotnet-dual-otlp-prometheus-metrics.md)

### Explicit relationships

Metric migration uses parallel exports; cutover depends-on compatible metric and alert semantics. See [[kubernetes-platform-governance-and-cicd]] for a distinct native-histogram production path.

### Decision and quality notes

Official-project practitioner article. Export-path limitations do not contradict Kubernetes native-histogram support: producer, exporter, and receiver are different compatibility boundaries. No local package or backend compatibility was tested. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which HoneyDrunk instruments, histogram types, names, labels, queries, and alerts remain equivalent across OTLP and Prometheus, and which pinned exporter/receiver versions support them? See [[indexes/gaps]].


## 2026-09-19: Temporal entity graphs preserve observations and identity

### Typed entities

person: Matthieu Noirbusson; project: OpenTelemetry; concept: entity observation; concept: producer event time; concept: consumer recording time; concept: temporal projection.

### Claims and evidence

- Noirbusson describes an append-only entity-observation log projected into a replayable graph, separating producer event time from consumer recording time for historical-state and audit queries. Stable exact identity, lifetime discriminators for recycled identifiers, and descriptive placement of changing addresses prevent misleading joins. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-otel-temporal-entity-event-graphs.md)
- The design reconciles outgoing relationships from entity-state observations and exposes GraphQL/MCP access. Shared entity identity connects inventory to metrics, logs, and traces. Clock skew, repeated unchanged observations, and identity collisions remain operational concerns. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-otel-temporal-entity-event-graphs.md)

### Explicit relationships

Temporal graphs use immutable observations and replayable projections; useful cross-signal joins depend-on shared stable identity. See [[llm-wiki-and-knowledge-formats]] for Lore’s separate graph-readiness contract.

### Decision and quality notes

Project-hosted practitioner design. Entity models and illustrated attribute conventions are evolving, not frozen standards. It offers a design reference without requiring graph infrastructure for this flat-file wiki. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which stable entity identifiers, lifetime boundaries, event/recorded timestamps, duplicate observations, and clock-skew rules would make Lore/Grid graph projections replayable and auditable? See [[indexes/gaps]].


## 2026-09-22: Linux instrumentation packaging has publication-era production limits

### Typed entities

project: OpenTelemetry; project: OpenTelemetry Injector; concept: Linux host packaging; concept: process restart; concept: package signing; concept: Collector deployment.

### Claims and evidence

- The July 23 project article describes a metapackage installing the Injector and Java, .NET, Node.js, and Python auto-instrumentation. Configuration selects export destinations, and target processes must restart. A local Collector remains a separate installation in this capture. confidence: 1 source, last-confirmed 2026-09-22 (archived licensed full text reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-opentelemetry-linux-host-packaging.md)
- The article explicitly says its GitHub Pages repository is not intended for production and packages are not yet signed. Collector integration, more languages, and eBPF coverage are future work in that publication; the installation snippets disable repository signature checks. confidence: 1 source, last-confirmed 2026-09-22 (archived licensed full text reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-opentelemetry-linux-host-packaging.md)
  - superseded-by: [[opentelemetry-genai-observability-and-ecosystem#Signed Linux repositories and injector activation]] · 2026-12-15T09:16:30-05:00 · The December 8 project notice retires the old repositories and documents signed replacements. The metapackage still omits the Collector.

### Explicit relationships

Host instrumentation uses Injector activation at process startup; production adoption depends-on trusted package distribution and explicit export/Collector configuration.

### Decision and quality notes

Licensed full project text checked. Preserve July caveats; do not promote signature-bypass snippets into production instructions. The current signing/hosting state was not refreshed. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Does the target OpenTelemetry host package distribution now provide signed packages, suitable hosting, and required Collector/language coverage, and what restart/export tests qualify deployment? See [[indexes/gaps]].


## 2026-09-22: OTTL lambda transforms remain versioned experimental contracts

### Typed entities

project: OpenTelemetry Collector Contrib; concept: OTTL lambda; concept: collection transform; concept: feature gate; concept: telemetry sanitization.

### Claims and evidence

- The July 22 article introduces Filter, MapEach, MapKeys, Any, All, Find, Reduce, and When in Collector Contrib v0.157.0 behind ottl.functions.enableLambda. All eight functions are explicitly experimental at publication. confidence: 1 source, last-confirmed 2026-09-22 (archived licensed full text reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-opentelemetry-ottl-lambda-transformations.md)
- The examples compose collection filtering, key/value mapping, predicates, selection, aggregation, and inline conditionals. A sanitization example hashes matching values and merges them back; the article does not establish complete privacy protection for a production telemetry schema. confidence: 1 source, last-confirmed 2026-09-22 (archived licensed full text reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-opentelemetry-ottl-lambda-transformations.md)

### Explicit relationships

Collection transforms use inline lambdas; configuration depends-on Collector version and feature gate. Privacy filtering depends-on the actual fields and output semantics.

### Decision and quality notes

Licensed full project text checked. Do not infer stability from availability or adopt the SHA1 example as a complete anonymization policy. Test the selected transform contract and inspect emitted telemetry. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which pinned Collector builds support the required OTTL lambda functions, and what schema, missing-field, error-path, and privacy-output tests are needed before enabling them? See [[indexes/gaps]].


## 2026-09-22: Interop survey results describe a screened population and remaining friction

### Typed entities

project: OpenTelemetry; project: Prometheus; concept: screened survey population; concept: resource metadata; concept: metric naming; concept: sampling limitation.

### Claims and evidence

- The survey analyzes 81 of 186 respondents after screening for active OTel metrics use on Prometheus-adjacent backends and excluding observability-vendor employees. It reports infrastructure exporters at 72%, OTel receivers at 57%, and application OTel SDK use at 65%; these are sample figures, not general market shares. confidence: 1 source, last-confirmed 2026-09-22 (archived licensed full text reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-opentelemetry-prometheus-interoperability-survey.md)
- Reported ease of use rises from 3.1 in 2024 to 3.6 in 2026, with a population-matching caveat. Nineteen open responses identify data-model, resource-metadata, and naming friction; maintainer proposals and pending specifications are not equivalent to completed defaults. confidence: 1 source, last-confirmed 2026-09-22 (archived licensed full text reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-opentelemetry-prometheus-interoperability-survey.md)

### Explicit relationships

Survey interpretation depends-on respondent selection and comparison population. Operational interop depends-on attribute/label mapping, resource metadata, names, and actual producer/receiver versions.

### Decision and quality notes

Licensed full text reviewed. Quality flag: the capture warns of eBPF table/prose ambiguity. The table gives 3% for the largest band versus 17-20% in smaller bands; prose says the largest band stands apart without stating direction. Do not infer greater large-organization adoption or a population trend; small bands and underlying data need verification. Uncontested aggregate findings above remain usable with sampling limits. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which local metric naming, resource-metadata, and translation mismatches remain, and can the survey authors clarify the flagged organization-size eBPF interpretation before it informs any decision? See [[indexes/gaps]].


## 2026-09-27: Share SDK configuration without assuming a measurement wrapper

### Typed entities

person: Cijo Thomas; project: OpenTelemetry; project: Weaver; concept: instrumentation API; concept: shared SDK configuration; concept: measurement overhead.

### Claims and evidence

- Thomas argues that collection-only measurement signatures can force allocations and that instrument-name lookup on every measurement can add hashing or locking. Retained instrument references and efficient tag representations avoid those particular wrapper costs. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-otel-instrumentation-abstraction-costs.md)
- The article separates exporter/resource/sampling configuration reuse from replacing the instrumentation API. Deliberate legacy dual-write abstractions can be justified; generated typed calls can enforce conventions without a general runtime wrapper, with Weaver cited as related work. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-otel-instrumentation-abstraction-costs.md)

### Explicit relationships

Shared SDK configuration uses common defaults; measurement performance depends-on preserved API behavior and measured overhead. This scoped advice supersedes the older unqualified base/wrapper recommendation in the May 31 section.

### Decision and quality notes

June 24, 2026 architectural backfill, not a measured HoneyDrunk regression. The OpenTelemetry page identifies a Medium original; they count as one authored source. Benchmark the intended hot paths before choosing an abstraction. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which HoneyDrunk telemetry facades only configure the SDK, which replace per-measurement APIs, and what allocation, contention, tag-fidelity, and migration requirements justify each wrapper? See [[indexes/gaps]].

### Supersession evidence and decision

The preserved May recommendation is broader than its [April Skyscanner source](../raw/2026-05-31-rss-opentelemetry-blog-how-skyscanner-scales-opentelemetry-managing-collec.md), whose Python/Node wrappers establish environment and resource defaults. The [June instrumentation article](../raw/2026-09-27-rss-otel-instrumentation-abstraction-costs.md) directly addresses per-measurement abstractions. Prefer the more specific, newer guidance: standardize configuration and evaluate measurement wrappers separately. confidence: 2 sources, last-confirmed 2026-09-27 (archived evidence; reasoned scope reconciliation, not a comparative benchmark). The earlier relationship about easier platform adoption remains valid in that configuration scope.


## 2026-09-29: OpenCensus compatibility deprecation separates policy removal from artifact lifetime

### Typed entities

project: OpenTelemetry; project: OpenCensus; concept: compatibility shim; concept: SDK stability; concept: dependency migration; concept: OTLP.

### Claims and evidence

- OpenTelemetry deprecates the specification requirement to implement OpenCensus compatibility: new SDKs need not add it, and new instrumentation should use native OpenTelemetry APIs, SDKs, and OTLP. Existing compatibility artifacts are not required to disappear immediately. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-opencensus-compatibility-deprecation-migration.md)
- The article dates deprecation to June 2026 and specification removal to no earlier than June 2027, with existing shims retaining a maintenance period under SDK stability guarantees. Migration timing depends on the actual language SDK and bridge package. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-opencensus-compatibility-deprecation-migration.md)

### Explicit relationships

Telemetry migration depends-on SDK and shim lifecycle; new instrumentation uses native OpenTelemetry. Deprecation does not establish immediate removal.

### Decision and quality notes

Project policy announcement published June 23 and modified September 28; September discovery does not make it a newly effective policy. No exact shim-removal date is inferred. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which HoneyDrunk language SDKs or bridge packages still depend on OpenCensus compatibility, and what package-specific maintenance guarantees define their migration deadlines? See [[indexes/gaps]].


## 2026-09-30: Exploring the OpenTelemetry Instrumentation Ecosystem

### Typed entities

project: OpenTelemetry Ecosystem Explorer; project: Weaver; concept: instrumentation conformance; concept: pinned version.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-otel-versioned-instrumentation-conformance.md) records the following attributed summary:

OpenTelemetry’s Ecosystem Explorer catalogs component metadata and version-specific instrumentation expectations. The conformance project exercises scenarios and checks emitted telemetry against semantic conventions with Weaver. Stable conventions do not automatically update instrumentation libraries, and an attribute missing from one run does not prove it can never be emitted. The Explorer currently covers Java agent and Collector information; connecting conformance measurements to its release views remains future work.

### Capture interpretation for HoneyDrunk

For HoneyDrunk, validate emitted spans, attributes, and metrics for pinned dependency versions instead of assuming that a stable specification guarantees implementation coverage.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Instrumentation conformance uses emitted telemetry; coverage depends-on pinned versions and exercised scenarios.

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which pinned HoneyDrunk instrumentation versions and scenarios satisfy required spans, attributes, and metric conventions? See [[indexes/gaps]].


## 2026-10-05: Cloudflare tracing exposes supported request operations in open beta

### Typed entities

project: Cloudflare Traces; concept: W3C trace context; concept: OTLP export; concept: head sampling; concept: Trace Rules.

### Claims and evidence

- Cloudflare announces open-beta domain tracing for supported security, transform, routing, cache, Worker, and origin operations with baseline sampling and per-rule overrides. Incoming trace context acceptance is policy-controlled; forwarding context and exporting platform/application spans to a shared OTLP backend can connect the request path. confidence: 1 source, last-confirmed 2026-10-05 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-05-rss-introducing-cloudflare-traces-follow-requests-through-our-entire-platf.md)
- The roadmap separately lists broader instrumentation, authenticated context propagation, ad hoc tracing, and longer retention. The article schedules unified observability pricing changes for December 1, 2026; its table does not make every future feature currently available. confidence: 1 source, last-confirmed 2026-10-05 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-05-rss-introducing-cloudflare-traces-follow-requests-through-our-entire-platf.md)

### Explicit relationships

End-to-end tracing depends-on propagation policy and downstream instrumentation; incident visibility depends-on sampling and supported spans.

### Decision and quality notes

Official archived beta report with malformed extracted links; roadmap and current capabilities remain separate. The paid ingestion period is unspecified in the captured pricing table, so no monthly cost estimate is derived. Production telemetry access through MCP requires scoped permissions and privacy review. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk trace paths pass context-trust, sampling, span-coverage, OTLP export, access, retention, and verified pricing checks? See [[indexes/gaps]].


## 2026-10-10: OTLP export design distinguishes customer software from platform routing

### Typed entities

project: OpenTelemetry; library: OTLP; project: Collector; concept: telemetry destination; concept: tenant routing; concept: semantic conventions.

### Claims and evidence

The OTel article distinguishes SDK instrumentation and customer endpoint configuration for self-hosted software from operator-managed destinations for hosted platforms. It recommends documented OTLP transports, signal toggles, consistent metadata, and optional per-signal endpoints. Dedicated tenant Collectors trade resource cost for isolation; shared pipelines require routing and operational control. Its examples have uneven signal support and preview features, so an OTLP label alone does not establish all-signal interoperability. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-otel-native-by-design-building-products-that-export-to-any-observabili.md)

### Explicit relationships

Telemetry export uses OTLP and semantic conventions; tenant delivery depends-on authenticated routing and destination controls.

### Decision and quality notes

Ecosystem design guidance written by observability vendors, not a tenant-isolation certification. HTTP base endpoint path construction differs from per-signal/gRPC endpoint handling. Credentials, sample headers, and redacted polling code are not copied. Validate exporter failures, privacy and cross-tenant isolation locally. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which signal/transport, trusted tenant routing, endpoint validation, secret storage, backpressure, and cross-tenant delivery tests qualify HoneyDrunk telemetry export? See [[indexes/gaps]].


## 2026-10-10: OBI trace-log enrichment has write-path and context limits

### Typed entities

project: OpenTelemetry eBPF Instrumentation; library: OBI; concept: trace-log correlation; concept: synchronous write; concept: placeholder filtering.

### Claims and evidence

The OBI post describes opt-in stdout/stderr annotation during active request context; file/network appenders and background/startup logs are outside that coverage. It requires CAP_SYS_ADMIN and a kernel without lockdown; common write-path support needs Linux 6.0+, while older kernels cover writev only. Async/buffered logging may lose or misattribute context, and Java virtual threads are not yet enriched. For SDK-instrumented traces, OBI adds trace ID only to avoid incompatible span links. The shipper must drop all-NUL placeholders, and writes above 8 KiB can split. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-zero-code-trace-log-correlation-with-obi.md)

### Explicit relationships

OBI correlation depends-on kernel privileges, synchronous writes, and active context; log delivery uses placeholder filtering.

### Decision and quality notes

Official feature explanation, not validated attribution under HoneyDrunk backpressure. .NET needs a synchronous console writer per this source. Test duplicate/split/misattributed records on one low-risk service before rollout; no app redeploy does not mean no pipeline change. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which kernel/privilege, .NET writer, concurrent-request/backpressure, SDK-span, all-NUL filtering, and large-record tests qualify OBI correlation for HoneyDrunk? See [[indexes/gaps]].


## 2026-10-16: Production profiles sample a specific live execution window

### Typed entities

project: Cloudflare Workers; project: Durable Objects; library: V8; concept: CPU profile; concept: allocation profile; concept: source map.

### Claims and evidence

- Cloudflare describes on-demand CPU and memory profiles for an active selected Worker version, with flamegraph inspection and downloadable artifacts. Ordinary Workers sample a running isolate; named Durable Objects route to their live primary actor. Low traffic can prevent capture because the service does not start a new isolate solely to profile it. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-introducing-on-demand-cpu-and-memory-profiling-with-flamegraphs-for-wo.md)
- Memory profiles contain allocations during the chosen window, so earlier startup allocations are absent. Continuous profiling is described as future work. The internal examples found duplicate serialization work and instrumentation that still allocated despite being considered disabled; these are workload-specific observations. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-introducing-on-demand-cpu-and-memory-profiling-with-flamegraphs-for-wo.md)

### Explicit relationships

Profiling depends-on live execution, selected version, and sampling window; readable stacks use source maps. Profiles complement traces and aggregate telemetry.

### Decision and quality notes

Official product and internal case-study evidence. Do not generalize reported speedups or confuse sampled allocations with complete retained-heap evidence. Access, retention, source-map exposure, and capture overhead require local review. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk profiling cases need startup or rare-event coverage, and what version selection, sampling, overhead, artifact access, and retention controls qualify capture? See [[indexes/gaps]].


## 2026-10-16: Versioned process metrics preserve configuration shape, not query semantics

### Typed entities

project: OpenTelemetry Collector Contrib 0.160.0; library: mdatagen; file: metadata.yaml; concept: semantic convention; concept: migration feature gate.

### Claims and evidence

- OpenTelemetry describes release-candidate process metrics in hostmetrics using version-suffixed metadata keys whose suffixes are removed at emission. Separate enable-new and disable-old gates control migration; the capture says both gates default off in 0.160.0. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-versioned-metrics-shipping-the-first-release-candidate-metrics-in-host.md)
- When old/new definitions share an emitted name, dual publication resolves conflicts rather than emitting incompatible duplicate metrics: attribute changes combine old/new attributes, and type changes favor the new type, with warnings. Renamed metrics and changed semantics can still require dashboard/query changes despite an unchanged configuration block. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-versioned-metrics-shipping-the-first-release-candidate-metrics-in-host.md)
- The process scraper is the first adopter; broader system metrics stabilization is future work. The proposed six-month RC window is followed by stability-criteria review, not an unconditional stable release date. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-versioned-metrics-shipping-the-first-release-candidate-metrics-in-host.md)

### Explicit relationships

Metric migration uses versioned metadata and feature gates; observability continuity depends-on backend, query, alert, and semantic validation.

### Decision and quality notes

Primary implementation explanation, not local Collector acceptance. RC metrics are represented as beta in metadata because mdatagen lacks an RC stability label. Configuration compatibility does not imply stable values, types, cardinality, or dashboard output. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk Collector migration proves gate combinations, emitted names/types/attributes, CPU semantics, alert queries, cardinality, and rollback behavior? See [[indexes/gaps]].


## 2026-10-17: Telemetry export transformations fail closed at the delivery boundary

### Typed entities

project: Cloudflare Logpush; project: Bufstream; library: Apache DataFusion; library: Apache Arrow; concept: fail-closed export; concept: FFI buffer ownership.

### Claims and evidence

- Cloudflare describes per-dataset SQL Transformers filtering and projecting batches before NDJSON export. Its Go delivery service invokes Rust DataFusion in process using typed Arrow IPC batches and dataset-generated schemas; plans are reused within a job time slice. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-filter-reshape-and-redact-logs-before-export-with-transformers.md)
- On transform failure the described service neither advances the delivery offset nor exports the original batch. It retries with increasing delays, reports errors, and eventually disables persistently failing jobs. Go input buffers are borrowed only during the call; Rust output is copied into Go memory and explicitly released. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-filter-reshape-and-redact-logs-before-export-with-transformers.md)

### Explicit relationships

Redacted export depends-on fail-closed transformation; safe cross-runtime execution depends-on explicit buffer ownership. See [[cloud-data-platforms-and-analytics]].

### Decision and quality notes

Vendor engineering account, not proof that a particular SQL redaction policy covers all sensitive data. The example IP mask is not general IPv6/PII coverage. Synthetic batch throughput is not end-to-end capacity; retry/disable behavior also requires alerting and recovery validation. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which HoneyDrunk export policy tests cover schema drift, IPv6 and nested sensitive fields, failed transforms, disabled-job recovery, and retained delivery offsets? See [[indexes/gaps]].


## 2026-10-23: Security behavior changes can ship within stable OpenTelemetry API versions

### Typed entities

project: OpenTelemetry; concept: SDK versioning; concept: Contrib component; concept: security exception; concept: source/binary compatibility; concept: telemetry loss.

### Claims and evidence

- The October 22 OpenTelemetry policy account allows narrowly necessary security changes to stable SDK/Contrib behavior, defaults, and supported values in minor or patch releases while retaining source/binary and plugin-interface compatibility. Stable API compatibility and semantic-convention/deprecation rules remain separate boundaries. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-strengthening-opentelemetry-security-while-preserving-api-stability.md)
- The exception cannot rename/remove public APIs or configuration parameters or carry unrelated incompatibilities. Release notes must explain security benefit, before/after behavior, newly rejected input, lost/truncated telemetry, migration actions, and override risks. A compiling upgrade can still alter startup, resource limits, exports, dashboards, or alerts. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-strengthening-opentelemetry-security-while-preserving-api-stability.md)

### Explicit relationships

Safe telemetry upgrades depend-on documented behavior changes and representative validation; API stability does not supersede operational checks. See [[dotnet-dependency-security-and-nuget]] and [[api-testing-and-verification]].

### Decision and quality notes

Primary policy announcement, not a particular SDK patch or a measured local regression. The memory-limit example is hypothetical and is not recorded as an implemented default. No telemetry setting, exception, override, or dependency version was changed. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which SDK/Contrib patch review verifies release-note security changes, configuration acceptance, telemetry truncation/drop behavior, dashboards, alerts, and removal of any temporary unsafe override? See [[indexes/gaps]].


## 2026-10-25: Grafana announcement separates GA telemetry features from previews

### Typed entities

project: Grafana Cloud; project: Adaptive Telemetry; project: Knowledge Graph; concept: dropped-trace recovery window; concept: managed sandbox; concept: session replay; decision: preview evaluation.

### Claims and evidence

- Grafana’s October 20 roundup labels Watchers, log full-text search, volumetric/diversity trace sampling, custom graph entities/relationships, and graph runtime context as generally available. Managed Sandboxes, Pages, Workflows, Session Replay, and agent graph coverage are public previews; Mobile Observability, SQL Server discovery, service ownership, and past-incident context are private previews in this snapshot. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-observabilitycon-2026-a-guide-to-all-the-announcements-from-grafana-labs.md)
- Adaptive Logs Archive is a public preview routing selected logs to customer-owned object storage; replay is a separate private preview. Dropped-trace lookup is described as by trace ID within the last 24 hours. Diversity sampling retains unique attribute combinations every fifteen minutes. These bounded mechanisms do not establish arbitrary historical reconstruction or zero loss. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-observabilitycon-2026-a-guide-to-all-the-announcements-from-grafana-labs.md)
- The roundup connects frontend, service, infrastructure, and custom operational context through its Knowledge Graph, and describes reviewed code-change proposals from Managed Sandboxes. Cost reductions, information-density improvements, and customer query timings are vendor/customer reports without HoneyDrunk workload validation. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-observabilitycon-2026-a-guide-to-all-the-announcements-from-grafana-labs.md)

### Explicit relationships

Agent investigation uses correlated telemetry and graph context; adoption depends-on feature maturity, recovery windows, ownership, privacy, and scoped sandbox authority. See [[cloud-data-platforms-and-analytics]] and [[ai-coding-agent-security]].

### Decision and quality notes

Vendor product roundup, not a current support matrix or operational acceptance. Native OpenTelemetry SDK reuse does not establish React Native/Flutter target compatibility. Validate consent/redaction for session replay, prompt content, and mobile traces; cost-first active-series safeguards do not guarantee total bill ceilings. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which telemetry pilot verifies preview eligibility, graph correctness, trace/archive recovery windows, rare-event fidelity, consent/redaction, mobile target support, and actual total cost? See [[indexes/gaps]].


## 2026-10-27: Agent behavior SLOs require trustworthy evaluator coverage and explicit response policy

### Typed entities

project: Grafana Agent Observability; concept: behavior SLI; concept: error budget; concept: groundedness; concept: fulfillment; concept: evaluator calibration.

### Claims and evidence

- Grafana proposes separate evaluation-backed measures for groundedness, fulfillment, toxicity, latency, and cost rather than one blended quality score. Deterministic checks and model judges can produce pass rates that feed time-window SLOs and budget-burn signals. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-what-if-your-agent-s-hallucinations-had-a-budget-how-to-start-using-sl.md)
- The illustrated fulfillment target is 95% over 30 days, chosen from observed evaluation scores and adjusted by operators. Replay before prompt/model changes and cumulative budget tracking are proposed controls; the example target is not a universal acceptable failure rate. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-what-if-your-agent-s-hallucinations-had-a-budget-how-to-start-using-sl.md)

### Explicit relationships

Behavior budgets depend-on evaluator validity, denominator coverage, and operator action. Fast or error-free inference does not establish task quality. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor product/design article, not a measured reliability trial. Inference for HoneyDrunk: explicitly account for sampled, missing, failed, and version-changed evaluations so the budget cannot improve by dropping difficult cases. Regex is incomplete secret detection, and an error budget is not permission for credential leaks or prohibited actions. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which behavior SLOs have calibrated judges, privacy-safe traces, explicit denominators and missing-evaluation handling, rare-failure checks, and tested budget-burn response policies? See [[indexes/gaps]].


## 2026-10-28: OTTL v1 stabilizes a bounded language surface

### Typed entities

project: OpenTelemetry Collector Contrib; library: OTTL; library: xottl; library: xprofile; concept: compatibility guarantee; concept: feature gate.

### Claims and evidence

- The project announces OTTL stability for traces, metrics, and logs starting with Collector Contrib v0.164.0. The 1.x promise covers documented grammar, standard-function compatibility, and the stable Go API; additive syntax remains possible. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-opentelemetry-transformation-language-reaches-v1.md)
- New experimental functions live in the separately versioned xottl surface. Lambda functions still require their own feature gate, profiles remain in xprofile at 0.x, and transform-processor stabilization is described as future work. OTTL v1 therefore does not graduate every consuming component or experimental feature. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-opentelemetry-transformation-language-reaches-v1.md)
  - superseded-by: [[opentelemetry-genai-observability-and-ecosystem#When a telemetry transformation fails]] · 2026-12-16T09:05:43-05:00. The December 15 project announcement supersedes the forecast for traces, metrics and logs only. Experimental function gates remain separate.
- Upgrade guidance requires reviewing intervening changelogs and removing obsolete functions or feature gates, including ottl.set.allowNil at v0.164.0. Backward compatibility within 1.x does not erase migration work from older 0.x configurations. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-opentelemetry-transformation-language-reaches-v1.md)

### Explicit relationships

OTTL consumers depend-on versioned syntax and function sets; experimental lambdas use separate gates; telemetry sanitization depends-on actual emitted-output tests.

### Decision and quality notes

Official release announcement. The September lambda page remains compatible with this newer evidence and is not superseded. Product stability does not establish correct redaction or privacy-safe telemetry for a local schema. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which pinned Collector configuration uses only guaranteed OTTL surfaces, removes retired gates, and passes transform error-path, missing-field, and privacy-output tests? See [[indexes/gaps]].


## 2026-11-01: OBI 1.0 stability has configuration and telemetry scope boundaries

### Typed entities

project: OpenTelemetry eBPF Instrumentation; library: OBI; concept: Config v2; concept: telemetry schema; concept: experimental runtime metrics. file: raw/2026-10-31-rss-opentelemetry-ebpf-instrumentation-reaches-v1-0-0.md.

### Claims and evidence

- OpenTelemetry announces OBI 1.0 with documented configuration/deployment compatibility, a generated Config v2 schema, migration/validation commands, and versioned telemetry definitions. Config v1 remains compatible but frozen without fixes or new features. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-opentelemetry-ebpf-instrumentation-reaches-v1-0-0.md)
- Stable and developing semantic conventions coexist; telemetry corrections and evolving conventions can still change output. Runtime metrics remain experimental, detailed AI extraction requires explicit feature/payload settings, and the Collector receiver retains a separate v0 release line. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-opentelemetry-ebpf-instrumentation-reaches-v1-0-0.md)

### Explicit relationships

OBI configuration compatibility depends-on documented interfaces; dashboards depend-on emitted telemetry and migration guidance; payload capture uses an explicit privacy decision.

### Decision and quality notes

Official release announcement whose supporting links still target rc.2 documents. Do not infer universal protocol coverage or remove earlier trace-log kernel/write-path caveats. Canary actual output and keep sensitive content capture disabled unless selected and validated. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned OBI/receiver and kernel configuration passes Config v2 validation, telemetry-schema migration, correlation, payload-redaction, and dashboard canary checks? See [[indexes/gaps]].


## 2026-11-01: Collector dependency reduction requires compile-time detector selection

### Typed entities

project: OpenTelemetry Collector; library: ocb; library: otelconf; concept: resource detector; concept: build tag; concept: dependency inventory. file: raw/2026-11-01-rss-only-include-resource-detectors-you-need-by-building-your-own-collecto.md.

### Claims and evidence

- OpenTelemetry explains that runtime detector configuration alone may still compile dependencies for unused environments, including internal-telemetry otelconf dependencies even when the resource-detection processor is absent. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-only-include-resource-detectors-you-need-by-building-your-own-collecto.md)
- The account describes compile-time omit_detector build tags and ocb resource detection selection, with support attributed to v0.163.1. Its example Kubernetes binary shrinks from 182 MB to 147 MB and removes thirteen modules; these are build-specific measurements. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-only-include-resource-detectors-you-need-by-building-your-own-collecto.md)

### Explicit relationships

Collector distribution uses compile-time detector selection to bound size and dependency inventory; runtime processor configuration and symbol stripping do not remove imported code.

### Decision and quality notes

Official implementation article flagged for mixed example versions: dist version 0.199.0 alongside v0.163.x component references. Pin compatible builder/components and inspect the actual binary and telemetry; fewer dependencies alone is not a security proof. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned ocb manifest proves required internal/application resource attributes, compatible module versions, actual dependency removal, startup, and telemetry behavior? See [[indexes/gaps]].


## 2026-11-02: Filelog protobuf checkpoints improve serialization with migration limits

### Typed entities

project: OpenTelemetry Collector Contrib; library: File Log receiver; library: protobuf; concept: checkpoint migration; concept: restart offset. file: raw/2026-11-02-rss-faster-smaller-checkpoints-the-file-log-receiver-now-uses-protobuf.md.

### Claims and evidence

- The OpenTelemetry account says Contrib v0.164.0 always writes filelog checkpoints as protobuf when storage is configured, while reading existing JSON checkpoints and rewriting them on the next save. polls_to_archive shares the encoding. Forward migration preserves recorded offsets according to the source; old-binary rollback compatibility is not established. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-faster-smaller-checkpoints-the-file-log-receiver-now-uses-protobuf.md)
- Interleaved same-binary microbenchmarks used in-memory storage, 1 to 1,000 files, 1,000-byte fingerprints, five attributes, and ten runs per encoding. For 1,000 files, encode time was 15.38 ms versus 3.21 ms, decode 28.18 ms versus 5.01 ms, and stored size 1.740 MiB versus 1.139 MiB. These isolate checkpoint serialization, not total Collector throughput or real disk latency. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-faster-smaller-checkpoints-the-file-log-receiver-now-uses-protobuf.md)
- Allocated bytes per save fell roughly by half while allocation count rose about 10–13%. The default 200 ms poll interval repeats writes five times per second, making save cost more relevant than the once-at-start load cost. A checkpoint alone does not prove end-to-end exactly-once log delivery. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-faster-smaller-checkpoints-the-file-log-receiver-now-uses-protobuf.md)

### Explicit relationships

Filelog uses persistent checkpoints for restart position; protobuf supersedes JSON as the documented writer format in v0.164.0. Safe rollout depends-on storage, crash/restart, rotation, archive, and downgrade tests. See [[distributed-systems-patterns]].

### Decision and quality notes

First-party engineering benchmark with explicit fixtures and shared-VM context. No general fivefold pipeline speedup is inferred, and no old wiki claim required supersession. JSON read support is not bidirectional migration evidence. Collector binaries and live storage were not changed. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which pinned filelog upgrade/downgrade tests preserve offsets across JSON/protobuf migration, rotation, truncation, archives, storage failure, and crashes while measuring real disk CPU and duplicate/loss behavior? See [[indexes/gaps]].


## 2026-11-05: Native identity telemetry trades instrumentation cost against signal and trust design

### Typed entities

project: Keycloak; library: Quarkus; library: OpenTelemetry Java agent; project: Prometheus; concept: exemplar; concept: telemetry origin; concept: semantic convention. file: raw/2026-11-05-rss-keycloak-s-observability-journey-a-guide-for-project-maintainers.md.

### Claims and evidence

- The maintainer interview reports that Java-agent instrumentation added startup time and that native Quarkus integration preserved the desired startup behavior. This is a Keycloak deployment account, not a universal claim that native instrumentation is faster for every JVM workload. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-keycloak-s-observability-journey-a-guide-for-project-maintainers.md)
- Metrics began the integration; traces added database/LDAP diagnosis, and exemplars connect aggregate spikes to individual traces. OpenTelemetry support being present by default does not activate export: at least a component such as tracing must be enabled. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-keycloak-s-observability-journey-a-guide-for-project-maintainers.md)
- Maintainers raise origin-verification and overload concerns for push telemetry and identify missing identity-provider conventions as a source of custom prefixes. Pull from a known endpoint also requires authenticated, protected transport; neither transport direction proves truthful data or automatic backpressure. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-keycloak-s-observability-journey-a-guide-for-project-maintainers.md)

### Explicit relationships

Useful identity observability depends-on explicit signal activation, correlation, origin controls, and bounded export; schema evolution uses deliberate names and validation. See [[ai-agent-identity-and-workload-auth]] and [[azure-agent-automation-and-identity]].

### Decision and quality notes

OpenTelemetry-hosted maintainer interview without an independent startup benchmark. Retain the concerns as design questions rather than absolute push/pull guarantees. No tracing was enabled or telemetry exported. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned identity-service measurements validate native versus agent startup, enabled signals, exemplar correlation, origin authentication, overload behavior, and semantic-convention migration? See [[indexes/gaps]].

## 2026-11-07: JavaScript SDK 3 migration spans package families and signal-specific attributes

### Typed entities

project: OpenTelemetry JavaScript; library: @opentelemetry/api; library: @opentelemetry/sdk-trace; concept: dual ESM/CommonJS exports; concept: complex attributes. file: raw/2026-11-07-rss-announcing-the-opentelemetry-javascript-sdk-3-0.md.

### Claims and evidence

- The November 5 announcement reports stable SDK 3.0.0, experimental 0.300.0, and API 1.10.0, with contrib packages upgraded and minimum Node.js 22.15.0. API and semantic-convention versions are outside the SDK major-version family; the API is described as nonbreaking and stable SDK 2.x support as one year from the 3.0 release. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-announcing-the-opentelemetry-javascript-sdk-3-0.md)
- The release adds dual ESM/CommonJS exports, stabilizes Logs with api-logs folded into api, consolidates tracing SDKs into sdk-trace, and removes deprecated packages. Complex values are supported for some span/log attributes while resource and metric attributes remain simple. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-announcing-the-opentelemetry-javascript-sdk-3-0.md)

### Explicit relationships

SDK migration depends-on Node runtime, package compatibility, module loading, and per-signal attribute semantics. Logs stability does not supersede the separate GenAI semantic-convention version or privacy policy.

### Decision and quality notes

Official release snapshot; no package was installed or app migrated. Its zero-code no-change statement is not proof that an older Node runtime remains supported. Pin and read the linked migration guide before implementation; removed APIs and exporter compatibility still need tests. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned Node/SDK/API/contrib/exporter matrix verifies ESM and CommonJS loading, Logs migration, tracing changes, complex-value rejection, and zero-code startup? See [[indexes/gaps]].

## 2026-11-09: Alloy OTel engine reaches public preview with experimental bridges

### Typed entities

project: Grafana Alloy; library: OpenTelemetry Collector; concept: OpAMP supervisor; concept: alloyengine extension; file: raw/2026-11-08-rss-bridging-alloy-and-opentelemetry-the-otel-engine-is-now-in-public-prev.md.

### Source-backed claims

- Grafana dates the native OTel engine public preview to Alloy 1.21.0. It consumes standard Collector YAML through alloy otel; the default engine retains Alloy syntax and Prometheus/Loki ecosystem integration. Service installation and Collector deployment integrations are separate compatibility surfaces. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-bridging-alloy-and-opentelemetry-the-otel-engine-is-now-in-public-prev.md)
- The embedded OpAMP supervisor is experimental even though Fleet Management integration dates to 1.19.0. The alloyengine extension is also experimental; engines share a process but exchange telemetry over the network rather than directly passing pipeline data. Database/Cloud Provider Observability examples are explicitly unsupported production experiments. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-bridging-alloy-and-opentelemetry-the-otel-engine-is-now-in-public-prev.md)
- The OTel engine lacks the default engine's support-bundle equivalent in this snapshot. Native component extraction, default-engine remote-write improvements and delivery-aware Loki pipelines/WAL GA are future work rather than completed OTel-preview guarantees. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-bridging-alloy-and-opentelemetry-the-otel-engine-is-now-in-public-prev.md)

### Explicit relationships

Engine migration depends-on component/stability parity, diagnostics and deployment integration. The extension uses network transfer rather than a direct in-process data bridge.

### Decision and quality notes

Vendor release account. The incomplete exporter example is not runnable configuration. Support bundles can contain configuration/logs/profiles and need inspection before sharing. No credentials, endpoints or bundle contents were copied. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned Alloy/Collector/Operator deployment verifies component parity, experimental bridge transport, shutdown delivery, remote configuration and diagnostics before OTel-engine migration? See [[indexes/gaps]].

## 2026-11-11: Collector batching migration changes queue capacity and acknowledgement boundaries

### Typed entities

project: OpenTelemetry Collector; concept: exporter-level batching; concept: queue admission; concept: backpressure; library: queue_batch processor. file: raw/2026-11-11-rss-deprecating-the-collector-batch-processor.md.

### Claims and evidence

- The November 11 announcement deprecates the batch processor, plans default exporter batching for v0.171.0 in February 2027 and removal for v0.177.0 in May 2027. These are announced plans; availability depends on the exporter adopting sending_queue behavior. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-deprecating-the-collector-batch-processor.md)
- Exporter-level batching happens after queue admission. Keeping the same request-count capacity after removing the old processor can hold much less telemetry because the queue now contains unbatched requests. Item/byte sizing reduces that ambiguity but adds sizing CPU cost. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-deprecating-the-collector-batch-processor.md)
- Queue admission success is distinct from downstream delivery: block_on_overflow, wait_for_result, consumer concurrency and optional persistent storage control different behaviors. Export timeout/retry handling follows queue/batch processing. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-deprecating-the-collector-batch-processor.md)
- The replacement queue_batch processor supports cases such as batching before aggregation or sharing work across exporters. Metadata partitioning and its capacity limits need explicit checks; running both old and exporter batching can produce a diagnostic warning. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-deprecating-the-collector-batch-processor.md)

### Explicit relationships

Exporter batching supersedes the old processor for supported pipelines; queue durability depends-on storage and acknowledgement semantics. See [[distributed-systems-patterns]] and [[cloud-security-monitoring-and-siem]].

### Decision and quality notes

Official migration guidance, no Collector deployment tested. The bytes example sets queue sizer but omits batch sizer despite numeric byte comments; do not assume queue sizing sets batch units. Pin exporter/version behavior and explicitly verify both units, backend limits, crash loss and overload behavior before migration. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which pinned Collector/exporter replay verifies queue and batch units, capacity, metadata partitions, overload/backpressure, persistent recovery and delivery acknowledgement before removing batch? See [[indexes/gaps]].

## 2026-11-11: Telemetry completeness needs expected activity and independent path checks

### Typed entities

concept: telemetry completeness; concept: cross-stage reconciliation; concept: synthetic event; project: OpenTelemetry Collector; decision: distinguish quiet from blind. file: raw/2026-11-11-rss-when-missing-telemetry-is-the-signal.md.

### Claims and evidence

- The guidance starts from explicit expected activity windows, allowing scheduled quiet periods. Accepted work should reconcile with completed, rejected and still-processing work after accounting for filtering, retries, deduplication and batching. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-when-missing-telemetry-is-the-signal.md)
- Low-cardinality boundary counters detect missing flow; sampled traces and correlated logs help locate gaps but missing sampled traces alone do not prove loss. Asynchronous relationships may use span links rather than forcing a synchronous trace tree. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-when-missing-telemetry-is-the-signal.md)
- Safe synthetic events through the real path and Collector receiver/exporter/queue telemetry provide different failure signals. Observe that health path independently where practical, because a Collector process can be alive while delivery is broken. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-when-missing-telemetry-is-the-signal.md)

### Explicit relationships

Completeness assessment depends-on expected activity, reconciled counts and independent probes; sampled traces do not supersede accounting. See [[cloud-security-monitoring-and-siem]] and [[api-testing-and-verification]].

### Decision and quality notes

Official educational guidance, not evidence that current HoneyDrunk telemetry is complete. Define count boundaries, time windows and permitted drops before alerting. Avoid event/user IDs as metric labels and avoid sensitive synthetic payloads; missing signals alone are not an incident verdict. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which critical workflow has delay-aware count reconciliation, safe end-to-end synthetic events and independently visible Collector flow health that distinguishes quiet traffic from observation failure? See [[indexes/gaps]].


## 2026-11-14: Instrumentation agents need registry checks and reviewed lifecycle mappings

### Typed entities

project: LoongSuite; project: OpenTelemetry Weaver; library: opentelemetry-util-genai; concept: semantic registry pin; concept: live-check; decision: instrumentation conformance.
file: raw/2026-11-14-rss-building-an-agent-harness-for-otel-instrumentation-with-genai-semantic.md.

### Claims and evidence

- The OTel-hosted contributor report describes research, reviewed planning, coding, unit review, Kubernetes integration and soak loops. Research prefers public hooks; method wrapping is a version-specific fallback when hooks cannot observe the required lifecycle. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-building-an-agent-harness-for-otel-instrumentation-with-genai-semantic.md)
- The illustrated upstream invoke_local_agent context manager starts and ends an internal span, propagates exceptions and guards instruction-content capture with should_capture_content. It is an adaptation, not the original generated LoongSuite plugin; migrating fork-specific APIs upstream remains work in progress. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-building-an-agent-harness-for-otel-instrumentation-with-genai-semantic.md)
- The conformance wrapper pins registry/advice inputs and fails live-check violations; report-only downgrades semantic findings but still fails crashed or empty scenarios. Coverage matrices measure emitted registry-defined attributes and are not equivalent to conformance gates. Expected violations require IDs/reasons and fail when stale. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-building-an-agent-harness-for-otel-instrumentation-with-genai-semantic.md)
- The report identifies instrumentation-set OK status and custom gen_ai.crewai.* names as problems. Registry validation cannot decide whether framework objects semantically represent agent invocations, and closed CLI internals remain outside the plugin's observable boundary. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-building-an-agent-harness-for-otel-instrumentation-with-genai-semantic.md)

### Explicit relationships

Instrumentation uses a pinned registry and framework lifecycle; conformance depends-on emitted OTLP and executable policies. Semantic mapping depends-on human review. See [[ai-agent-harnesses]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Primary contributor implementation account, with a public OpenInference runner example separate from the LoongSuite measurements and matrix. The original judging-model-only check reportedly accepted violations. No conformance scenario, Kubernetes deployment or upstream package was exercised; retain content minimization and explicit version compatibility. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which pinned framework/plugin/registry replay verifies hooks, span lifecycle, exception propagation, content opt-in, violation exits, empty/crashed scenarios and stale expected violations before instrumentation admission? See [[indexes/gaps]].


## 2026-11-15: JavaScript SDK 3 recapture retains package and signal boundaries

### Typed entities

project: OpenTelemetry JavaScript; library: @opentelemetry/api; library: @opentelemetry/sdk-trace; concept: complex attributes. file: raw/2026-11-15-rss-announcing-the-opentelemetry-javascript-sdk-3-0.md.

### Claims and evidence

- The November 5 article again reports SDK 3.0.0, experimental 0.300.0, API 1.10.0 and minimum Node.js 22.15.0. It describes dual ESM/CommonJS exports, Logs stabilization, tracing-package consolidation and removal of deprecated packages. Complex span/log values do not imply complex resource/metric attributes; API and semantic conventions have separate version families. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-announcing-the-opentelemetry-javascript-sdk-3-0.md)

### Explicit relationships

This capture uses the same article as the November 7 section and adds no independent support. SDK migration depends-on package-family and runtime compatibility.

### Decision and quality notes

Recapture only; no migration or current package inspection. The article also asserts Node 20 end-of-life in April 2026; that lifecycle assertion is not adopted here without an authoritative lifecycle check. Existing migration gap remains.


## 2026-11-19: Collector efficiency must preserve useful evidence under backpressure

### Typed entities

project: OpenTelemetry Collector; project: Telemetrygen; concept: exporter batching; concept: tail sampling; concept: memory limiter; file: raw/2026-11-19-rss-is-your-opentelemetry-pipeline-becoming-a-performance-bottleneck.md.

### Claims and evidence

- The CNCF-hosted practitioner demo isolates Collector load with synthetic Telemetrygen and examines batching, attributes, polling, sampling and memory-limiter placement. It describes exporter sending-queue batching as the newer path and warns that example sizes/intervals are not universal tuning defaults. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-is-your-opentelemetry-pipeline-becoming-a-performance-bottleneck.md)
- Head sampling reduces work early; tail sampling needs buffering and trace-affine routing. Early memory limiting, bounded/persistent queues and retries protect different failure modes and can still reject or lose telemetry. Real application instrumentation cost needs separate measurement. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-is-your-opentelemetry-pipeline-becoming-a-performance-bottleneck.md)

### Explicit relationships

Observability quality depends-on resource budgets and retained diagnostic evidence; stateful sampling depends-on affinity. See [[distributed-systems-patterns]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Practitioner experiment, not reproduced benchmark or exhaustive migration guide. Screenshot pipeline and newer batching prose differ; verify pinned Collector components/configuration before migrating. No telemetry changed. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which pinned Collector and real-application replay measures CPU, memory, latency, completeness/loss, queue recovery and trace affinity under backend failure? See [[indexes/gaps]].


## 2026-11-25: n8n separates retained execution evidence from traces and human audit events

### Typed entities

project: n8n; concept: execution record; concept: traceparent; concept: resumed trace link; concept: authenticated approver. file: raw/2026-11-24-rss-production-ai-playbook-audit-trace-for-ai-agents.md.

### Claims and evidence

- The n8n tutorial distinguishes saved node inputs/outputs from OpenTelemetry timing/status relationships and from audit events about human changes. An empty lookup can produce a successful span and unsupported model reply; required-field checks must route incomplete evidence to review rather than treating HTTP 200 as semantic success. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-production-ai-playbook-audit-trace-for-ai-agents.md)
- Tracing can join incoming trace context and propagate outbound context; resumed waits may create another trace linked to the earlier span and found by execution ID. The source labels tracing and workflow reviews preview, with retention/access depending on plan. Workflow reviews do not cover settings, credentials, variables, data tables or sub-workflows. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-production-ai-playbook-audit-trace-for-ai-agents.md)

### Explicit relationships

Audit reconstruction depends-on retained inputs, workflow versions and external configuration; tracing uses context propagation. See [[agent-evaluation-and-benchmarks]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

First-party walkthrough of workflow AI Agent nodes, not blanket documentation for the separate n8n Agents product. Signed resume URLs are bearer capabilities; submitted approver text is not authenticated identity. No live endpoints, trace IDs or payment fixtures copied and no collector deployed. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which n8n rehearsal verifies saved-payload retention, cross-service and resumed traces, external-config/version evidence, authenticated approval and review exclusions without leaking prompts or resume capabilities? See [[indexes/gaps]].


## 2026-11-27: Grafana secondary content indexing targets sparse log lookups

### Typed entities

project: Grafana Cloud Logs; project: Loki; project: Logline; concept: secondary index; concept: high-cardinality labels; file: raw/2026-11-26-rss-find-the-log-line-that-matters-faster-with-full-text-search-in-grafana.md.

### Claims and evidence

- Grafana announces generally available full-text search for its managed Cloud Logs using Logline secondary indexing to skip chunks unlikely to contain requested literals. Existing ingestion clients and LogQL remain; this is not evidence that every self-hosted Loki deployment has the feature. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-find-the-log-line-that-matters-faster-with-full-text-search-in-grafana.md)
- The stated fast paths include exact line filters, supported literal regular expressions, structured metadata equality and post-parser literal filters. Advanced regex support is limited, so equivalent-looking queries require their own checks. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-find-the-log-line-that-matters-faster-with-full-text-search-in-grafana.md)
- The vendor reports roughly ten percent compute and storage overhead at its scale, offset in part by reduced scans, and a customer example with sharply reduced bytes/time for newly submitted logs. Those observations do not establish universal speedup, historical backfill behavior or local total cost. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-find-the-log-line-that-matters-faster-with-full-text-search-in-grafana.md)

### Explicit relationships

Sparse log lookup uses secondary content indexing; efficient labels depend-on controlled cardinality. See [[agentic-retrieval-and-search]].

### Decision and quality notes

Vendor announcement and customer quotation, not an independent benchmark. Availability and commercial wording are dated to the capture; no account or ingestion setting changed. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which managed-log fixture checks index coverage by ingestion date, supported versus fallback query shapes, exact result equivalence and total scan/index cost? See [[indexes/gaps]].


## 2026-11-27: DNS freshness probes expose healthy-but-stale services

### Typed entities

project: Cloudflare Flamingo; library: Rust; concept: DNS propagation; concept: synthetic probe; concept: error budget; file: raw/2026-11-26-rss-probing-dns-at-cloudflare.md.

### Claims and evidence

- Cloudflare recounts a release that left DNS record updates unpublished despite service health checks passing. Its Flamingo framework extends a setup/action/assertion DSL through typed protocol modules while reusing scheduling, resource management and reporting. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-probing-dns-at-cloudflare.md)
- The described DNS test continuously changes a timestamped TXT record and queries three authoritative addresses and the public resolver from each data center. Its freshness assertions are 90 seconds for authoritative servers and 600 seconds for the resolver; those are this probe design, not universal DNS propagation guarantees. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-probing-dns-at-cloudflare.md)
- End-to-end freshness SLIs feed error-budget and burn-rate decisions to promote or halt/roll back releases. Runtime health and unit tests alone do not show that customer-visible record publication is current. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-probing-dns-at-cloudflare.md)

### Explicit relationships

Release decisions use customer-visible freshness; DNS behavior depends-on publication and resolver caches. See [[distributed-systems-patterns]] and [[api-testing-and-verification]].

### Decision and quality notes

First-party production account without an independently run probe. Example IPs and hostnames omitted; no production DNS record was changed. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which owned synthetic record and canary test verifies authoritative versus resolver freshness, TTL effects, regional blind spots and rollout halt/rollback behavior? See [[indexes/gaps]].


## 2026-11-30: Transaction-level telemetry enables bounded incident triage

### Typed entities

project: Domino’s; project: New Relic; project: Copilot; concept: key transaction; concept: AI runbook; file: raw/2026-11-30-rss-automating-the-2am-triage-how-domino-s-upleveled-its-ai-for-incident-r.md.

### Claims and evidence

- The joint case study says aggregate service health hid a market-specific ordering failure; key transaction entities and journey flows exposed failures at individual steps. It reports analysing 81 services to tune alert thresholds. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-automating-the-2am-triage-how-domino-s-upleveled-its-ai-for-incident-r.md)
- The authors report reducing root-cause identification from 30–45 minutes to 10 with MCP-assisted queries and structured runbooks. They explicitly say SRE agents are being tested and Autopilot is under evaluation, so the account does not establish fully deployed autonomous incident remediation. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-automating-the-2am-triage-how-domino-s-upleveled-its-ai-for-incident-r.md)

### Explicit relationships

Useful triage depends-on transaction-specific signals and bounded runbooks; instruction files guide queries but do not enforce runtime permissions. See [[ai-agent-harnesses]] and [[ai-coding-agent-security]].

### Decision and quality notes

Vendor/customer self-report without a controlled comparison. Guardrail screenshots are not available as executable policies in this capture, and outcome figures do not prove HoneyDrunk acceptance. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which synthetic incident replay verifies market/transaction alert coverage, query permissions, runbook exit conditions and responder-reviewed triage quality without autonomous remediation? See [[indexes/gaps]].


## 2026-12-02: HttpClient count metrics become pull-sampled observables in .NET 11

### Typed entities

project: .NET 11; library: HttpClient; library: MeterListener; library: ObservableUpDownCounter; concept: metric cardinality; file: raw/2026-12-01-web-httpclient-high-cardinality-metrics-use-observable-counters.md.

### Claims and evidence

- The compatibility guide moves http.client.open_connections and http.client.active_requests from additive UpDownCounter instruments to ObservableUpDownCounter. Direct MeterListener consumers must call RecordObservableInstruments periodically; they cannot infer all start/stop transitions from pushed measurements. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-web-httpclient-high-cardinality-metrics-use-observable-counters.md)
- The source says HttpClient retains active address/tag counts and drops zero-count entries, reducing retention pressure. Existing pull collectors are described as unaffected, but this does not bound arbitrary downstream series retention or certify every exporter configuration. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-web-httpclient-high-cardinality-metrics-use-observable-counters.md)

### Explicit relationships

Current count observation depends-on collection cadence; storage cost depends-on both source cardinality and backend retention. See [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

Official archived guide; no exporter, dashboard or runtime configuration changed. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which runtime/collector fixture verifies observable callbacks, zero-count removal, missed short-lived activity and backend series retention? See [[indexes/gaps]].

## Collector refusals can be invisible in export metrics

In New Relic’s gateway experiment, memory pressure caused the receiver to refuse incoming spans while export failures and queue drops stayed at zero. Refused spans can back up at senders and be lost if retry buffers fill. Diagnosing loss depends on correlating receiver refusals with limiter activity and sender outcomes. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-find-and-fix-hidden-data-loss-in-your-opentelemetry-collector.md)

Entities: OpenTelemetry Collector (project), memory limiter and receiver refusals (concepts).

Evidence limit: A vendor lab demonstrates a failure mode. A refusal count alone cannot establish how many spans senders ultimately discarded.

## Attributing traces and Kubernetes events to workloads

OpenChoreo uses pod metadata to associate application spans with a project, component and environment. Kubernetes events refer to several kinds of objects, so its event pipeline uses a separate collector and enrichment processor before persisting them. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-opentelemetry-powered-distributed-tracing-and-kubernetes-events-in-ope.md)

Entities: OpenChoreo and OpenTelemetry Collector (projects), workload attribution (concept).

Evidence limit: The packaged module initially prints enriched events to a debug exporter. Historical lookup depends on configuring a durable backend, attribution metadata and collector uptime.

## Signed Linux repositories and injector activation

OpenTelemetry’s December 8 notice reports that Open Build Service builds and signs the project’s Linux packages and that packages.opentelemetry.io supersedes the retired GitHub Pages repositories. APT and DNF verify signatures. Individual language packages only suggest the injector, and the metapackage omits the Collector. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-opentelemetry-signed-linux-packages.md)

Entities: OpenTelemetry and Open Build Service (projects), package verification (concept).

Check repository trust, process activation after restart and delivery to the intended receiver separately. A signed package alone cannot attest to an exported trace.

## When a telemetry transformation fails

OpenTelemetry reports stable Transform Processor support for traces, metrics and logs starting in Collector Contrib v1.6.0. The 1.x guarantee covers existing configuration and the stable Go API. Profiles, alpha log flattening and experimental functions retain separate limits. The processor now uses `error_mode: ignore` by default and warns on failed statements. Explicit `propagate` can drop the entire payload. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-opentelemetry-transform-processor-v1.md)

Entities: OpenTelemetry Collector Contrib (project), Transform Processor (library), OTTL (library), error handling (concept).

A successful export count cannot prove a privacy transformation ran. Replay synthetic sensitive fields through a failing statement and inspect the exported payload and warnings. Debug logging can record the data before and after transformation.

## Investigating a growing queue without assuming intent

OpenTelemetry’s guide counts accepted and completed jobs once per logical job, tracks queue age and records authorization outcomes at the deciding service. A worker trace can continue the request or use a span link. Sampling can skew apparent failure rates. A trace ID supports correlation and carries no proof of identity.

Entities: OpenTelemetry (project), span link (concept), authorization outcome (concept).

Reconcile queued, running, canceled and failed jobs before inferring loss. Check delivery, compare operations over the same window and connect retained traces to policy decisions. Keep labels bounded and sensitive identifiers out of metrics. Use protected audit evidence to investigate intent. See [[cloud-security-monitoring-and-siem]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-opentelemetry-security-and-reliability.md)

## Checking HTTP telemetry after an ASP.NET Core 11 upgrade

Microsoft documents built-in HTTP span tags in ASP.NET Core 11. Conventional routing uses resolved controller and action names while leaving an optional ID as a placeholder. The duration metric gains an `error.type` dimension on 5xx responses. Exception events can still carry messages and stack traces.

Entities: ASP.NET Core (project), OpenTelemetry.Instrumentation.AspNetCore (library), route cardinality (concept).

Relationship: Conventional routing uses resolved action names.

Compare two actions under one template and trigger a synthetic unhandled error. Inspect duplicate tags, series counts and exported event fields. Check instrumentation compatibility before changing enrichers. Suppressing the built-in tags cannot independently restore the old route or status description.

confidence: 1 source, last-confirmed 2026-12-24 (Microsoft compatibility notice). [Source](../raw/2026-12-24-web-aspnet-core-11-otel-http-tags.md)

Earlier claim · Pre-11 hosting defaults suppressed the semantic tags, kept the conventional template and copied an unhandled exception message to `Activity.StatusDescription`.

> superseded-by: [Detailed evidence](../raw/2026-12-24-web-aspnet-core-11-otel-http-tags.md) · 2026-12-24T09:05:05-05:00 · The versioned notice changes the suppression default to false in 11. Error status remains, but hosting leaves the description unset. Inspect the event separately before concluding that exception content is absent.

## Checking the first outbound call after a broker

In Signadot’s December 14 relay run with .NET auto-instrumentation 1.20.0, Confluent.Kafka 2.16.0 consumption produced a new trace and lost baggage. RabbitMQ.Client 7.3.0 preserved trace identity and lost baggage. Both producers passed. A span link can express causality without making the producer context current.

Entities: OpenTelemetry (project), Confluent.Kafka (library), RabbitMQ.Client (library), baggage (concept).

Relationship: Downstream propagation depends-on context active inside the handler.

Send known synthetic headers from an uninstrumented driver. At a neutral sink compare the trace ID, trace state and permitted baggage separately. Repeat after a background handoff and check the next unrelated message for leakage. Keep links for batches with multiple parents.

confidence: 1 source, last-confirmed 2026-12-25 (versioned practitioner test, direct handler calls only). [Source](../raw/2026-12-25-web-cncf-opentelemetry-message-brokers.md)

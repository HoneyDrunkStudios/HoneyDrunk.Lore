# Microsoft .NET AI Stack

## Decision-useful summary
Microsoft's .NET AI story is converging around composable abstractions: `Microsoft.Extensions.AI` for provider-agnostic chat/model access, `Microsoft.Extensions.DataIngestion` and `Microsoft.Extensions.VectorData` for knowledge/RAG layers, MCP for external context/tool exposure, and Microsoft Agent Framework / Foundry agent tooling for agent orchestration. The May 2026 additions make the stack more production-shaped: Microsoft Agent Framework 1.0 supports sessions, tools, context providers, graph workflows, human approvals, and durable execution through Durable Task/Azure Functions hosting. Copilot Studio's .NET 10 WebAssembly migration adds a second signal: .NET is also viable as a browser-side agent/runtime substrate when deployment packaging and AOT/JIT tradeoffs are explicit. Microsoft is also steering developers toward ready-to-run MCP/OpenAI app samples with UI widgets/live previews rather than hand-rolling every MCP app from scratch. .NET 11 Preview 4 adds an MCP Server template directly in the SDK and continues AI-adjacent runtime/platform improvements, while the May 2026 servicing train fixes four CVEs across supported .NET/.NET Framework versions. The pattern is attractive for HoneyDrunk .NET services because it reduces direct provider lock-in and makes app-level AI features feel like normal dependency-injected infrastructure. [sources: raw/2026-05-03-rss-dotnet-ai-conference-app-composable-stack.md; raw/2026-05-07-youtube-microsoft-developer-youtube-foundry-toolkit-series-3-building-an-agent.md; raw/2026-05-09-rss-net-blog-microsoft-agent-framework-building-blocks-for-ai-part-3.md; raw/2026-05-09-rss-net-blog-durable-workflows-in-the-microsoft-agent-framework.md; raw/2026-05-10-rss-net-blog-copilot-studio-gets-faster-with-net-10-on-webassembly.md; raw/2026-05-10-youtube-microsoft-developer-youtube-dataverse-and-the-agentic-shift.md; raw/2026-05-11-youtube-microsoft-developer-youtube-don-t-build-mcp-apps-from-scratch-use-this.md; raw/2026-05-13-rss-net-blog-net-11-preview-4-is-now-available.md; raw/2026-05-13-rss-net-blog-net-and-net-framework-may-2026-servicing-releases-updates.md]

## Claims
- ConferencePulse, a Blazor Server conference assistant, used `Microsoft.Extensions.AI`, `Microsoft.Extensions.DataIngestion`, `Microsoft.Extensions.VectorData`, MCP, and Microsoft Agent Framework together for polls, Q&A, insights, and summaries. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-dotnet-ai-conference-app-composable-stack.md]
- `Microsoft.Extensions.AI` presents a stable `IChatClient` abstraction across model providers, allowing application code to avoid binding directly to one provider client. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-dotnet-ai-conference-app-composable-stack.md]
- The .NET AI conference-app pattern uses ingestion plus vector storage as the knowledge layer for RAG across multiple sources. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-dotnet-ai-conference-app-composable-stack.md]
- Azure MCP Server 2.0 exposes Azure resources as MCP tools; it reports 276 tools across 57 Azure services and adds self-hosted remote MCP server support. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-azure-blog-announcing-azure-mcp-server-2-0-stable-release-for-self-hos.md]
- A Microsoft Developer YouTube short says Foundry Toolkit Agent Builder can create an agent by naming it, choosing a model, writing a system prompt, optionally connecting an MCP server, testing with a real question, and exporting to code by SDK/language. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-youtube-microsoft-developer-youtube-foundry-toolkit-series-3-building-an-agent.md]
- Daily Discord announcement captures for Aspire, Microsoft Community, Microsoft Foundry, and .NET/C# were ingested but contained mostly browser/UI scaffolding rather than decision-grade announcement content. confidence: 12 sources, last-confirmed 2026-05-07. [sources: raw/2026-05-04..2026-05-07 clipper Discord Aspire/Microsoft/.NET snapshots]
- Microsoft Agent Framework 1.0 builds on `IChatClient` and can wrap Azure OpenAI, OpenAI, GitHub Models, Microsoft Foundry, Foundry Local, or Ollama clients as `AIAgent` instances with tools, sessions, streaming, and context providers. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-net-blog-microsoft-agent-framework-building-blocks-for-ai-part-3.md]
- Microsoft Agent Framework workflows use typed executors and `WorkflowBuilder` graphs for sequential chains, fan-out/fan-in, conditional routing, feedback loops, sub-workflows, and human-in-the-loop approvals. confidence: 2 sources, last-confirmed 2026-05-09. [sources: raw/2026-05-09-rss-net-blog-microsoft-agent-framework-building-blocks-for-ai-part-3.md; raw/2026-05-09-rss-net-blog-durable-workflows-in-the-microsoft-agent-framework.md]
- `Microsoft.Agents.AI.DurableTask` can run the same Microsoft Agent Framework workflow definition durably with checkpointing, restart survival, distributed execution, and Durable Task Scheduler dashboard observability. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-net-blog-durable-workflows-in-the-microsoft-agent-framework.md]
- `Microsoft.Agents.AI.Hosting.AzureFunctions` can expose registered workflows as generated HTTP triggers and optionally as MCP tools at the Functions MCP webhook endpoint. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-net-blog-durable-workflows-in-the-microsoft-agent-framework.md]
- Copilot Studio migrated a production .NET WebAssembly engine from .NET 8 to .NET 10 mainly by retargeting and dependency compatibility work; .NET 10 automatic WASM asset fingerprinting let the team remove custom SHA256 renaming/integrity loader plumbing. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-rss-net-blog-copilot-studio-gets-faster-with-net-10-on-webassembly.md]
- .NET 10 enables `WasmStripILAfterAOT` by default for AOT builds; Copilot Studio saw fewer deduplicated files between JIT and AOT packages, about a 15% package-size increase, but reported ~20% faster first-call execution and ~5% faster warm execution for large agent workloads. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-rss-net-blog-copilot-studio-gets-faster-with-net-10-on-webassembly.md]
- Microsoft Developer YouTube describes Dataverse's agentic shift as business-context grounding: Microsoft 365 Copilot access to Dataverse business data, Business Skills that encode processes/rules, Dataverse MCP server discovery, and an open-source Dataverse plugin for coding agents such as Claude Code and GitHub Copilot. confidence: 1 source, last-confirmed 2026-05-10. [source: raw/2026-05-10-youtube-microsoft-developer-youtube-dataverse-and-the-agentic-shift.md]
- A Microsoft Developer YouTube short points developers to open-source MCP app samples with interactive UI widgets, live previews, README docs, and OpenAI SDK-based app samples intended to work across Claude, ChatGPT, and Microsoft 365 Copilot surfaces. confidence: 1 source, last-confirmed 2026-05-11. [source: raw/2026-05-11-youtube-microsoft-developer-youtube-don-t-build-mcp-apps-from-scratch-use-this.md]

- .NET 11 Preview 4 includes an MCP Server template in the .NET SDK, plus runtime/library/SDK/ASP.NET Core/MAUI/C#/EF Core improvements including process API expansion, span-based compression APIs, runtime-async-compiled runtime libraries, `dotnet watch` device selection for MAUI/mobile, OpenTelemetry CLI telemetry, HTTP QUERY in OpenAPI output, Blazor circuit pause, SQL Server 2025 approximate vector search, and deeper EF Core JSON mapping. confidence: 1 source, last-confirmed 2026-05-16. [source: raw/2026-05-13-rss-net-blog-net-11-preview-4-is-now-available.md]
- The May 2026 .NET servicing updates ship .NET 10.0.8, .NET 9.0.16, and .NET 8.0.27 plus .NET Framework updates, fixing CVE-2026-32177, CVE-2026-35433, CVE-2026-32175, and CVE-2026-42899 across the affected supported versions. confidence: 1 source, last-confirmed 2026-05-16. [source: raw/2026-05-13-rss-net-blog-net-and-net-framework-may-2026-servicing-releases-updates.md]
- A Microsoft Developer YouTube short demonstrates a consumer prompt pattern for turning face/beauty inputs into a structured salon-style visual counseling sheet; useful only as weak prompt/UI-brief evidence, not as .NET or agent-platform evidence. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-17-youtube-microsoft-developer-youtube-fun-with-ai-make-your-chat-into-a-professi.md]

## Typed entities
- project/library: Microsoft.Extensions.AI
- project/library: Microsoft.Extensions.DataIngestion
- project/library: Microsoft.Extensions.VectorData
- project/library: Microsoft Agent Framework
- project/library: Microsoft.Agents.AI.DurableTask
- project/library: Microsoft.Agents.AI.Hosting.AzureFunctions
- project/service: Durable Task Scheduler
- project/service: Azure MCP Server 2.0
- product/tool: Microsoft Foundry Toolkit Agent Builder
- product/platform: Microsoft Copilot Studio
- platform/runtime: .NET 10 WebAssembly
- platform/service: Microsoft Dataverse
- feature/tool: Dataverse MCP server
- feature/tool: Dataverse plugin for coding agents
- resource: MCP app samples
- SDK/template: .NET 11 MCP Server template
- runtime/platform: .NET 11 Preview 4
- release: .NET 10.0.8
- release: .NET 9.0.16
- release: .NET 8.0.27
- vulnerability: CVE-2026-32177
- vulnerability: CVE-2026-35433
- vulnerability: CVE-2026-32175
- vulnerability: CVE-2026-42899
- SDK: OpenAI SDK
- concept: Business Skills
- concept: structured prompt-to-infographic brief
- protocol: Model Context Protocol
- project/framework: Blazor Server
- concept: RAG
- file: raw/2026-05-03-rss-dotnet-ai-conference-app-composable-stack.md
- file: raw/2026-05-03-rss-azure-blog-announcing-azure-mcp-server-2-0-stable-release-for-self-hos.md

## Explicit relationships
- Microsoft.Extensions.AI abstracts model providers through `IChatClient`.
- Microsoft.Extensions.DataIngestion and Microsoft.Extensions.VectorData provide the knowledge layer that supports RAG.
- Azure MCP Server 2.0 uses Model Context Protocol to expose Azure service operations to agents.
- Azure MCP Server 2.0 depends-on Azure service APIs and self-hosted remote deployment surfaces.
- Foundry Toolkit Agent Builder uses optional MCP servers as tool/context connectors and can export agents to code.
- Microsoft Agent Framework uses `IChatClient` as its provider abstraction and `AIFunctionFactory`/descriptions as its tool binding mechanism.
- Microsoft Agent Framework workflows depend-on typed executor contracts and graph edges for orchestration.
- Microsoft.Agents.AI.DurableTask uses Durable Task Scheduler to persist workflow checkpoints and coordinate distributed execution.
- Microsoft.Agents.AI.Hosting.AzureFunctions exposes Microsoft Agent Framework workflows as HTTP triggers and optionally MCP tools.
- .NET 10 WebAssembly uses automatic asset fingerprinting to simplify browser deployment integrity/cache-busting.
- Copilot Studio uses JIT plus AOT WebAssembly packaging to trade initial interactivity against steady-state execution speed.
- Dataverse MCP server and Business Skills use business data, relationships, and process rules to ground agents in organizational context.
- Dataverse plugin uses natural-language coding agents to build and manage Dataverse solutions.
- Microsoft MCP app samples package ready-to-run MCP/OpenAI app patterns for cross-assistant surfaces.
- .NET 11 SDK uses an MCP Server template to make MCP server creation a first-class ASP.NET/.NET developer workflow.
- May 2026 .NET servicing releases supersede earlier supported patch levels for .NET 10, 9, and 8 when security posture matters.
- [[dotnet-runtime-and-mobile-2026]] supersedes this page for detailed .NET 11 MAUI/CoreCLR and Process API tracking.
- [[AI Agent Harnesses]] uses MCP servers as a tool/context integration layer.
- [[Azure Agent Automation and Identity]] uses Microsoft Foundry, MCP, and Azure infrastructure as deployment context for C# agents.

## HoneyDrunk implications
- For .NET services, start with `IChatClient` and ingestion/vector abstractions if provider portability matters.
- For multi-step agents that must survive restarts or human waits, prefer Microsoft Agent Framework durable workflows over ad-hoc background loops.
- Azure Functions hosting is promising when a workflow should be callable by HTTP or MCP without hand-written controller/orchestrator glue.
- Azure MCP Server is a candidate for controlled cloud-automation agents, but it should be permission-scoped and audited before production use.
- Foundry Toolkit may be useful for prototype-to-code agent scaffolding if generated code can be inspected and brought under normal HoneyDrunk gates.
- For browser-resident .NET/agent experiences, benchmark .NET 10 WASM package-size tradeoffs against actual startup/interactivity needs before enabling heavy AOT strategies.
- Treat Dataverse as a useful reference architecture for business-context grounding even if HoneyDrunk does not adopt Dataverse directly: agents need data semantics, process skills, and rules, not just table access.
- Before building a custom MCP app surface, inspect Microsoft/open-source samples for UI widgets, app manifests, auth/hosting conventions, and cross-client behavior; sample reuse is cheaper than inventing protocol glue.
- If HoneyDrunk adopts .NET 11 previews, isolate experiments from production services; use the MCP Server template as scouting evidence, not a production version commitment.
- Patch supported .NET services promptly for the May 2026 CVEs; this source is strong enough for update urgency but not for exploitability assessment.

## Confidence and quality notes
- Quality posture: decision-usable for directional stack choices and servicing urgency; implementation details should be verified against package docs/release notes before coding.
- Weak spots: Microsoft/Azure blog and YouTube sources are vendor-authored and optimistic.
- Privacy filter: Discord captures were summarized only at high level; no private chat/user details were copied.

## 2026-05-21 compile additions

### Claims
- Microsoft Developer's MCP Inspector short says MCP app developers can locally test React Fluent UI app widgets by launching `npx @modelcontextprotocol/inspector`, connecting a local or hosted MCP server, validating raw tool calls in the Tools tab, and interacting with the widget in the Apps tab. confidence: 1 YouTube metadata source, last-confirmed 2026-05-21. [source: raw/2026-05-21-youtube-microsoft-developer-youtube-test-your-mcp-app-ui-locally-react-fluent-.md; page: [[mcp-tool-governance-and-app-surfaces]]]

### Typed entities
- tool: MCP Inspector
- UI framework: React Fluent UI
- concept: MCP app widget
- command: `npx @modelcontextprotocol/inspector`

### Explicit relationships
- MCP Inspector uses local or hosted MCP server connections to test tool calls and app widgets before client integration.
- MCP app samples and MCP Inspector together reduce the need to hand-roll untested MCP app/client protocol glue.

### HoneyDrunk implications
- For any HoneyDrunk MCP app UI, require local Inspector validation of tool round trips and widget behavior before wiring into Copilot/Claude/ChatGPT-style clients.
## 2026-05-22 compile additions

### Claims
- Microsoft.AgentGovernance.Extensions.ModelContextProtocol is a Public Preview companion package for official MCP C# SDK servers that adds `WithGovernance(...)` to apply policy enforcement, startup tool scanning, runtime governance, response sanitization, audit, and metrics. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-announcing-agent-governance-toolkit-mcp-extensions-for-net.md; page: [[mcp-tool-governance-and-app-surfaces]]]
- The package wraps the final MCP `ToolCollection` and is intended to govern tools registered before or after the extension is added, avoiding a forked SDK/proxy architecture. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-announcing-agent-governance-toolkit-mcp-extensions-for-net.md]
- The C# caller-unsafe redesign is relevant to .NET AI/tool servers because compiler-enforced unsafe boundaries can prevent agent-generated .NET code from calling unsafe APIs when the new safety model is enabled and `AllowUnsafeBlocks=false`. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-improving-c-memory-safety.md; page: [[csharp-memory-safety-and-unsafe-code]]]

### Typed entities
- package: `Microsoft.AgentGovernance.Extensions.ModelContextProtocol`
- API: `IMcpServerBuilder.WithGovernance(...)`
- collection: `ToolCollection`
- policy: Agent Governance Toolkit policy YAML
- language feature: C# caller unsafe
- page: [[csharp-memory-safety-and-unsafe-code]]

### Explicit relationships
- .NET MCP servers use Agent Governance Toolkit extensions to apply policy and sanitization at the builder/tool-collection layer.
- MCP governance complements Microsoft Agent Framework and .NET MCP Server templates by hardening the exposed tool surface.
- C# memory-safety compiler gates complement .NET AI server governance by constraining unsafe code paths at build time.

### HoneyDrunk implications
- Use the .NET MCP governance package as the default starting point for any internal C# MCP server rather than hand-written filters.
- Keep .NET AI/MCP repositories on safe-code defaults; require explicit review for any `AllowUnsafeBlocks=true` exception.

## 2026-05-30 compile additions

### Claims
- Microsoft/.NET Blog guidance says .NET developers should choose Copilot surfaces by task: Visual Studio for solution-local understanding/refactors/tests, VS Code when changes cross code/config/docs, Copilot CLI for terminal build/test loops, and the cloud coding agent for bounded multi-file tasks that can return a reviewable draft. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-doing-more-with-github-copilot-as-a-net-developer.md]
- The same source frames useful .NET Copilot prompts around goal, code/command output, constraints, and expected answer shape; agentic tasks should have bounded scope, constraints, a clear definition of done, and verification such as rerunning relevant tests. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-doing-more-with-github-copilot-as-a-net-developer.md]
- .NET MAUI 10 can opt Android apps into Material 3 styling with `<UseMaterial3>true</UseMaterial3>` when targeting `net10.0-android`; Microsoft recommends Microsoft.Maui.Controls 10.0.60+ for the broadest current control coverage. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-give-your-net-maui-android-apps-a-material-3-makeover.md; page: [[dotnet-runtime-and-mobile-2026]]]
- Azure Container Apps dynamic shell sessions can be exposed as a platform-managed MCP server and connected to GitHub Copilot in VS Code through `.vscode/mcp.json`; the API key must be treated as a secret and should not be committed. confidence: 1 Microsoft Learn source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-tutorial-use-mcp-with-dynamic-sessions-shell.md]

### Typed entities
- product: GitHub Copilot
- IDE: Visual Studio
- IDE/editor: Visual Studio Code
- tool: Copilot CLI
- product: Copilot cloud coding agent
- framework: .NET MAUI 10
- property: `<UseMaterial3>`
- package: `Microsoft.Maui.Controls` 10.0.60+
- platform: Azure Container Apps dynamic sessions
- file: `.vscode/mcp.json`

### Explicit relationships
- Copilot chat supports understanding, planning, explanation, and targeted generation; Copilot agentic workflows use bounded tasks to change, verify, update, rerun, and produce reviewable diffs.
- .NET MAUI Material 3 belongs under runtime/mobile tracking, but it also affects .NET developer platform adoption.
- Azure dynamic-session MCP can connect cloud shell execution to Copilot, but depends-on secret-safe configuration and preview API behavior.

### HoneyDrunk implications
- For .NET repos, standardize agent task wording around scope, constraints, no-change boundaries, tests to run, and expected summary.
- Do not store MCP session-pool API keys in committed VS Code MCP config; use environment indirection or local ignored files.
- If HoneyDrunk has MAUI Android prototypes, treat Material 3 as a branch-level UI validation task rather than a blind default switch until control gaps are checked.

## 2026-06-01 compile additions

### Claims
- The dotnet/runtime Copilot Coding Agent report is a large-scale .NET ecosystem case study: 878 CCA PRs in dotnet/runtime over ten months, 535 merged, 67.9% success excluding open PRs, and 3 detected reverts among merged CCA PRs. confidence: 1 Microsoft/.NET source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ten-months-with-copilot-coding-agent-in-dotnet-runtime.md]
- The report says dotnet/runtime's early CCA failures were caused partly by missing `.github/copilot-instructions.md` guidance and default sandbox/firewall rules blocking package feeds needed for builds; repo-specific build/test instructions were a major improvement lever. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ten-months-with-copilot-coding-agent-in-dotnet-runtime.md]
- In dotnet/runtime, CCA was strongest for bounded managed-code tasks such as removal/cleanup, tests, refactoring, and clear bug fixes, while native C++ and cross-platform runtime work remained harder because the agent could not verify all target OS/architecture/toolchain combinations. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ten-months-with-copilot-coding-agent-in-dotnet-runtime.md]

### Typed entities
- repository: dotnet/runtime
- product: Copilot Coding Agent / CCA
- file: `.github/copilot-instructions.md`
- language/runtime: C#
- language/runtime: C++
- component: CoreCLR
- concept: cross-platform verification

### Explicit relationships
- .NET coding-agent workflows depend-on repo-specific build instructions and dependency/network access.
- CCA complements .NET maintainers for bounded, reviewable work but does not supersede maintainer ownership.
- Cross-platform .NET runtime work depends-on target-specific verification that a Linux-only agent environment may not provide.

### HoneyDrunk implications
- For HoneyDrunk .NET repos, keep copilot/agent instructions specific about build subsets, test commands, package feeds, and no-change boundaries.
- Do not route platform-specific runtime/native work to unattended agents unless target verification is available in CI or a local harness.

## 2026-06-03 compile additions

### Claims
- `azure-functions-skills` makes Azure Functions agent scaffolding a .NET/Microsoft-stack concern as well as an Azure tooling concern: it installs skills, MCP config, hooks, `AGENTS.md`/`CLAUDE.md`/Copilot instructions, and a `doctor` validator for secure-by-default Functions workspaces. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-azure-blog-introducing-azure-functions-skills-an-ai-era-workspace-for-.md]
- The preview skill catalog includes setup, create, deploy, diagnostics, best-practices, health-status, inventory, doctor, feedback, and agents skills; the agents skill targets the Azure Functions serverless agents runtime. confidence: 1 Microsoft source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-azure-blog-introducing-azure-functions-skills-an-ai-era-workspace-for-.md]
- The `doctor` validator checks Azure Functions project shape, runtime pinning, trigger configuration, extension bundles, deprecated settings, lockfiles, tracked `.env` files, supply-chain risks, and optional semantic code issues through an agent. confidence: 1 Microsoft source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-azure-blog-introducing-azure-functions-skills-an-ai-era-workspace-for-.md]
- Azure Cosmos DB MCP Toolkit v1.1.2 GA uses .NET-hosted MCP server patterns to expose Cosmos DB discovery, text search, vector search, schema inference, and document lookup to agents with enterprise Azure identity controls. confidence: 1 Microsoft Azure Cosmos DB Blog source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-azure-cosmos-db-blog-azure-cosmos-db-mcp-toolkit-is-now-generally-avai.md]

### Typed entities
- package/plugin: `@azure/functions-skills`
- skill: `azure-functions-doctor`
- skill: `azure-functions-create`
- skill: `azure-functions-deploy`
- skill: `azure-functions-agents`
- runtime: Azure Functions serverless agents runtime
- product: Azure Cosmos DB MCP Toolkit
- API/abstraction: `IEmbeddingClient`
- provider: Azure AI Services
- provider: Azure AI Foundry
- provider: OpenAI native API

### Explicit relationships
- Azure Functions skills complement Microsoft Agent Framework by packaging current Functions-specific scaffold/deploy/validation guidance for coding agents.
- `doctor` uses deterministic checks before optional semantic agent checks, making validation part of the .NET/Azure agent workspace rather than a separate review convention.
- Cosmos DB MCP Toolkit depends-on embedding-provider abstraction for vector search portability.
- .NET MCP server patterns increasingly combine data-plane tools with Azure identity and Foundry catalog integration.

### HoneyDrunk implications
- For .NET/Azure repositories, treat generated agent instruction files and MCP configs as source-controlled infrastructure requiring review.
- Add Functions `doctor` or equivalent deterministic checks before relying on agent-generated Functions deployments.
- If HoneyDrunk builds RAG over Cosmos DB, evaluate the MCP Toolkit separately from the database itself: tool granularity, auth behavior, schema sampling, vector-search quality, and error handling all affect agent safety.

### Quality notes
- Microsoft sources are implementation-specific but vendor-authored. Preview skill behavior can change; pin versions when testing.

## 2026-06-07 compile additions

### Claims
- Microsoft.Extensions.AI tool calling describes available .NET methods, external APIs, MCP servers, or other executable operations to a model; the model returns structured tool-call requests and the application invokes them, with `FunctionInvokingChatClient` handling the invocation loop automatically. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-ai-tool-calling-net.md]
- MEAI tool calling uses provider-agnostic `AIFunction`, `AIFunctionFactory`, and `FunctionInvokingChatClient` abstractions over any `IChatClient`, including Azure OpenAI, OpenAI, Ollama, and other providers that implement the interface. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-ai-tool-calling-net.md]
- Function-calling support includes automatic parallel function calling where the model/provider supports it, while tool descriptions count against token limits and should be scoped to the conversation. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-ai-tool-calling-net.md]
- Microsoft Agent Framework evaluation in .NET builds on `Microsoft.Extensions.AI.Evaluation`, with `IAgentEvaluator`, `EvalItem`, `EvalResults`, local evaluators, custom function evaluators, Foundry evaluators, expected outputs/tool calls, repetitions, and conversation splitters. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-evaluation.md]
- Azure Functions serverless agents runtime uses markdown agent definitions, `agents.config.yaml`, and `mcp.json` to deploy serverless agents through standard Azure Functions infrastructure. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-quickstart-build-serverless-agents-using-azure-functions.md]

### Typed entities
- project/library: Microsoft.Extensions.AI
- type: `AIFunction`
- type: `AIFunctionFactory`
- type: `FunctionInvokingChatClient`
- interface: `IChatClient`
- package/namespace: `Microsoft.Extensions.AI.Evaluation`
- interface: `IAgentEvaluator`
- type: `EvalItem`
- type: `EvalResults`
- runtime: Azure Functions serverless agents runtime

### Explicit relationships
- MEAI tool calling uses `IChatClient` and function abstractions to separate provider choice from tool invocation logic.
- FunctionInvokingChatClient supersedes hand-written tool-call loops for common .NET chat clients, while provider/model capability still determines actual function-call behavior.
- Token budgets depend-on registered tool definitions, so broad always-on tool lists contradict efficient .NET agent calls.
- Agent Framework evaluation uses MEAI evaluation primitives to connect .NET agent workflows to local and Foundry scoring.
- Azure Functions serverless agents complement Microsoft Agent Framework hosting by making trigger-based agents deployable as Functions workloads.

### HoneyDrunk implications
- For .NET agents, start with narrow `AIFunction` sets per workflow and avoid registering every possible tool by default.
- Add local `LocalEvaluator`/function checks for expected tool calls before relying on Foundry LLM-as-judge evaluation.
- Treat serverless agent markdown/config files as source-controlled runtime configuration that needs review like code.

### Quality notes
- Microsoft Learn pages are implementation guidance but may change with package versions. Verify API names and package versions before coding.

## 2026-06-09 compile additions

### Claims
- Microsoft Build 2026 .NET sessions position .NET 11 around AI-era runtime, library, SDK, diagnostics, performance, and developer-productivity improvements. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-net-at-microsoft-build-2026-must-watch-sessions-net-blog.md]
- C# union types are presented as a coming language feature for modeling closed sets of data shapes, especially useful for wire protocols and domain modeling. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-net-at-microsoft-build-2026-must-watch-sessions-net-blog.md]
- ASP.NET Core and Blazor in .NET 11 are framed as faster, more secure, Aspire-integrated, and gaining agentic web building blocks such as agents, tools, skills, and components. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-net-at-microsoft-build-2026-must-watch-sessions-net-blog.md]
- .NET MAUI sessions emphasize local/on-device AI across mobile and desktop, with privacy, performance, UX, and AI-assisted app-development workflow implications. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-net-at-microsoft-build-2026-must-watch-sessions-net-blog.md; page: [[dotnet-runtime-and-mobile-2026]]]
- Build 2026 related sessions tie .NET to Foundry Agent Service, Microsoft Agent Framework, Foundry multi-agent/Claw patterns, GitHub Copilot SDK multi-client agents, Aspire for agents, and modernization agents for legacy .NET apps. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-net-at-microsoft-build-2026-must-watch-sessions-net-blog.md]

### Typed entities
- platform/runtime: .NET 11
- language feature: C# union types
- framework: ASP.NET Core
- framework: Blazor
- framework: Aspire
- framework: .NET MAUI
- tool: dotnetup
- product: GitHub Copilot SDK
- platform: Microsoft Foundry Agent Service
- framework: Microsoft Agent Framework

### Explicit relationships
- .NET 11 uses runtime/library/SDK improvements to support cloud-connected and agent-driven apps.
- Union types complement protocol/domain modeling by representing closed data-shape sets.
- ASP.NET Core/Blazor agentic web features depend-on Aspire and agent/tool/skill/component building blocks.
- .NET MAUI edge AI depends-on local models and device capability rather than cloud-only inference.
- Foundry and Copilot SDK sessions connect .NET app development to hosted agents and multi-device agent surfaces.

### HoneyDrunk implications
- Track C# union types for HoneyDrunk protocol and domain-model code once available; do not prematurely simulate with awkward abstractions unless needed.
- For .NET web apps, evaluate agent/tool/skill patterns alongside ordinary ASP.NET/Blazor security and performance work.
- Treat .NET MAUI edge AI as a privacy/performance spike requiring target-device testing, not a default mobile architecture.

### Quality notes
- Source is a Microsoft session roundup, so it is roadmap/session signal rather than detailed API documentation. Verify APIs and preview status before implementation.

## 2026-06-10 compile additions: .NET 11 Preview 5 and Foundry agent architecture

### Source-backed claims
- .NET 11 Preview 5 includes updates across runtime, SDK, libraries, ASP.NET Core, MAUI, C#, and EF Core; Microsoft recommends Visual Studio 2026 Insiders for Windows preview work. Source: `raw/2026-06-10-web-dotnet-net-11-preview-5-is-now-available-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Preview 5 library and SDK highlights include System.Text.Json JSON Lines support, LINQ full outer joins, X25519 key agreement, generic numeric `Random` APIs, file-based apps referencing other C# files, build-time SDK vulnerability/EOL checks, and a `dotnet new` MCP Server template. Source: `raw/2026-06-10-web-dotnet-net-11-preview-5-is-now-available-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Preview 5 ASP.NET Core highlights include Blazor SSR client-side validation, QuickGrid without interactivity, Blazor WebAssembly Gateway, and `SupplyParameterFromSession`. Source: `raw/2026-06-10-web-dotnet-net-11-preview-5-is-now-available-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft Foundry gateway guidance and the Foundry chat baseline both reinforce that AI app architecture needs an app/gateway layer for auth, routing, rollout, observability, throttling, and failback rather than direct client access to broad project/model credentials. Sources: `raw/2026-06-10-web-microsoft-learn-access-foundry-models-and-other-language-models-through-a-gateway-azure.md`, `raw/2026-06-10-web-microsoft-learn-baseline-microsoft-foundry-chat-reference-architecture-azure-architectur.md`. confidence: 2 sources, last-confirmed 2026-06-10.

### Typed entities
- project: .NET 11 Preview 5
- library: System.Text.Json
- project: ASP.NET Core
- project: Blazor
- project: .NET MAUI
- project: Microsoft Foundry Agent Service
- concept: MCP Server template
- decision: .NET AI app gateway pattern

### Explicit relationships
- .NET 11 Preview 5 adds MCP server scaffolding to `dotnet new`.
- Blazor and ASP.NET Core preview features support more server-rendered and gateway-style app surfaces.
- Foundry Agent Service depends-on application-layer authorization for per-user access control in chat apps.
- Foundry progressive rollout depends-on routing outside the managed agent service.

### HoneyDrunk implications
- Track the .NET MCP Server template as a possible starting point for internal tool servers, but avoid preview dependency in production.
- For .NET AI apps, design authorization/routing around the app boundary first; do not expose Foundry project credentials directly to clients.
- Use build-time vulnerability/EOL checks as an additional CI signal once .NET 11 tooling stabilizes.

### Quality notes
- .NET 11 is preview. Foundry architecture guidance is Microsoft-authored and should be validated against current Azure region, quota, and identity behavior.

## 2026-06-11 compile additions: App Service agents, OpenTelemetry, modernization, and RT.Assistant

### Source-backed claims
- Azure App Service guidance positions agentic web apps as ordinary App Service applications that add conversational planning/tool usage through frameworks such as Semantic Kernel, LangGraph, or Foundry Agent Service. Source: `raw/2026-06-11-web-microsoft-learn-build-agentic-web-applications-in-azure-app-service-azure-app-service.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-11.
- App Service's AI preview Agents tab uses connected Application Insights plus application-emitted OpenTelemetry GenAI semantic conventions, grouping on `gen_ai.agent.name`, `gen_ai.agent.id`, and `gen_ai.usage.*`. Source: `raw/2026-06-11-web-microsoft-learn-build-agentic-web-applications-in-azure-app-service-azure-app-service.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-11.
- Microsoft's multi-agent .NET monitoring tutorial deploys a Microsoft Agent Framework travel-planner app to App Service, wraps agents with `UseOpenTelemetry`, uses Azure Monitor OpenTelemetry distro, and visualizes tool calls, token usage, agent runs, and errors in Application Insights. Source: `raw/2026-06-11-web-microsoft-learn-monitor-a-multi-agent-app-with-opentelemetry-and-application-insights-ne.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-11.
- The `modernize-dotnet` Copilot custom agent follows an assess-plan-execute workflow and emits assessment, upgrade plan, and upgrade task artifacts directly into the repository for review. Source: `raw/2026-06-11-web-net-blog-modernize-net-anywhere-with-github-copilot-net-blog.md`. confidence: 1 Microsoft/.NET source, last-confirmed 2026-06-11.
- RT.Assistant combines .NET, F#, OpenAI Realtime API over WebRTC, Microsoft.Extensions.AI, .NET MAUI/Fabulous, typed async buses, deterministic state machines, and Prolog-backed query execution for a multi-agent voice app. Source: `raw/2026-06-11-web-net-blog-rt-assistant-a-multi-agent-voice-bot-using-net-and-openai-net-blog.md`. confidence: 1 Microsoft/.NET guest post, last-confirmed 2026-06-11.

### Typed entities
- platform: Azure App Service
- framework: Semantic Kernel
- framework: LangGraph
- framework: Microsoft Agent Framework
- product: Application Insights Agents preview
- method: `UseOpenTelemetry`
- package: Azure Monitor OpenTelemetry distro
- agent: `modernize-dotnet`
- project: RT.Assistant
- library: RTOpenAI
- framework: RTFlow
- language: F#
- engine: Tau Prolog

### Explicit relationships
- App Service agent monitoring depends-on Application Insights and OpenTelemetry GenAI semantic attributes emitted by the app.
- Microsoft Agent Framework agents use `UseOpenTelemetry` to emit per-agent spans and usage metrics.
- `modernize-dotnet` uses Copilot agent surfaces to convert upgrade work into reviewable repo artifacts.
- RT.Assistant uses a deterministic Flow state machine to constrain nondeterministic multi-agent voice behavior.
- Prolog query execution complements LLM query translation by making final plan-selection answers checkable against structured facts.

### HoneyDrunk implications
- For .NET agent apps, add OTel GenAI attributes during first implementation rather than retrofitting observability after deployment.
- Disable or avoid sensitive message-content capture in production unless a redaction and retention policy exists.
- Treat `modernize-dotnet` as a branch-based migration assistant; generated assessments/plans/tasks should be reviewed like architecture artifacts.
- RT.Assistant is a strong design reference for voice apps that need typed orchestration and symbolic/logic-backed answers instead of direct LLM responses.

### Quality notes
- Microsoft Learn pages are concrete implementation guidance but preview UI/API behavior can change. RT.Assistant is a guest/sample post and should be treated as architecture inspiration, not product support guarantee.

## 2026-06-12 compile additions: .NET agentic modernization event

### Source-backed claims
- Microsoft scheduled .NET Day on Agentic Modernization for 2026-06-16, focused on modernizing legacy .NET apps with GitHub Copilot-assisted workflows, Aspire, Microsoft Agent Framework, Microsoft Foundry, and GitHub Copilot for Azure / Azure MCP. Source: `raw/2026-06-12-web-dotnet-blog-join-us-for-net-day-on-agentic-modernization-livestream-net-blog.md`. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-06-12.
- The event agenda emphasizes migration of real-world WinForms and data-heavy line-of-business apps, cloud migration, and adding agentic/AI-powered functionality after modernization rather than rewriting everything from scratch. Source: `raw/2026-06-12-web-dotnet-blog-join-us-for-net-day-on-agentic-modernization-livestream-net-blog.md`. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-06-12.

### Typed entities
- event: .NET Day on Agentic Modernization
- framework: Aspire
- framework: Microsoft Agent Framework
- platform: Microsoft Foundry
- product: GitHub Copilot for Azure
- server/tool: Azure MCP
- app type: WinForms line-of-business app
- concept: agentic modernization

### Explicit relationships
- Agentic modernization uses Copilot, Aspire, Agent Framework, Foundry, and Azure MCP as migration/augmentation tools for existing .NET apps.
- Modernization workflows complement lift-and-shift migration by adding cloud and AI capabilities after mechanical upgrade work.

### HoneyDrunk implications
- If HoneyDrunk touches legacy .NET apps, treat Microsoft’s agentic modernization materials as a scouting source for migration workflows, not a production recipe until session artifacts are reviewed.
- Prefer assess-plan-execute artifacts for modernization agents so architecture choices remain reviewable.

### Quality notes
- This is an event announcement, so it is weak as implementation evidence. It strengthens Microsoft platform direction only.

## 2026-06-15 compile additions: GenAIOps extension over MLOps

### Source-backed claims
- Microsoft Learn frames GenAIOps/LLMOps as an extension of existing MLOps investments rather than a replacement, with fine-tuning reusing many traditional MLOps patterns while prompting and RAG add new workload responsibilities. Source: `raw/2026-06-15-web-microsoft-learn-generative-ai-operations-for-organizations-with-mlops-.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-15.
- For RAG and prompt-engineering workloads, Microsoft says the governed system includes the orchestrator, prompts, grounding data stores, indexes, data pipelines, and evaluation process, not only the deployed model. Source: `raw/2026-06-15-web-microsoft-learn-generative-ai-operations-for-organizations-with-mlops-.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-15.
- Microsoft identifies GenAIOps extensions around chunking/embedding pipelines, search-index freshness, prompt/RAG experimentation, use-case-specific evaluation metrics, orchestrator/data-store deployment, gateways, rollout strategies, operational monitoring, production learning, content safety, quotas, and token usage. Source: `raw/2026-06-15-web-microsoft-learn-generative-ai-operations-for-organizations-with-mlops-.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-15.
- Microsoft cautions that software engineers can manage orchestration and metrics setup, but data scientists and subject matter experts should review evaluations because prompting/RAG evaluation still needs scientific and domain judgment. Source: `raw/2026-06-15-web-microsoft-learn-generative-ai-operations-for-organizations-with-mlops-.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-15.

### Typed entities
- concept: GenAIOps / LLMOps
- concept: MLOps
- pattern: prompt engineering
- pattern: retrieval-augmented generation / RAG
- component: orchestrator
- component: vector store
- component: search index maintenance
- product: Azure AI Search
- product: Microsoft Foundry Evaluation SDK
- platform/tool: MLflow

### Explicit relationships
- GenAIOps extends MLOps by adding prompt, orchestrator, grounding-data, index, gateway, and model-service operations.
- RAG reproducibility depends-on versioned documents, chunks, embeddings, indexes, prompts, retrieval configuration, and evaluation data.
- Search-index maintenance complements DataOps because freshness, right-to-be-forgotten, and rollback needs apply to grounding data.
- Gateway deployment complements model deployment by centralizing auth, routing, failover, monitoring, and rollout controls.

### HoneyDrunk implications
- Treat Lore/OpenClaw RAG or retrieval work as deployable software: version source data, chunking, embeddings, index config, prompts, eval sets, and orchestration code.
- Do not score RAG quality only with final-answer vibes. Track groundedness, relevance, completeness, usefulness feedback, and domain review.
- Add quota/token/429 monitoring and content-safety decisions to any production GenAI app plan.

### Quality notes
- Microsoft Learn is strong architecture guidance but Azure-centered. Translate patterns to HoneyDrunk's flat-file and local-runner context before adopting managed services.

## 2026-06-17 compile additions: .NET versioned OpenAPI and Azure agent architecture

### Source-backed claims
- The .NET Blog recommends `Asp.Versioning` v10 for .NET 10 APIs that need official integration with `Microsoft.AspNetCore.OpenApi`, with separate packages for controllers and Minimal APIs and `Asp.Versioning.OpenApi` for versioned OpenAPI documents. Source: `raw/2026-06-17-web-devblogs-microsoft-com-combining-api-versioning-with-openapi-in-net-10-applications-net-blog.md`. confidence: 1 .NET Blog community/MVP source, last-confirmed 2026-06-17.
- In `Asp.Versioning` v10, `AddApiVersioning().AddApiExplorer(...).AddOpenApi()` plus `app.MapOpenApi().WithDocumentPerVersion()` can generate one OpenAPI document per API version without duplicating `AddOpenApi()` calls for every version. Source: `raw/2026-06-17-web-devblogs-microsoft-com-combining-api-versioning-with-openapi-in-net-10-applications-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-17.
- The same .NET source recommends OpenAPI linting and diffing with tools such as Spectral and oasdiff/openapi-diff to catch unversioned endpoints or unintended breaking changes during PR review. Source: `raw/2026-06-17-web-devblogs-microsoft-com-combining-api-versioning-with-openapi-in-net-10-applications-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-17.
- Microsoft Architecture Center says multitenant AI/ML systems should choose explicitly among tenant-specific models, shared models, and tuned shared base models, with tenant data/model isolation and tenant consent as first-class requirements. Source: `raw/2026-06-17-web-learn-microsoft-com-architectural-approaches-for-ai-and-machine-learning-in-multitenant-solutions-azur.md`. confidence: 1 Microsoft Architecture Center source, last-confirmed 2026-06-17.
- The same multitenant guidance distinguishes Foundry/prebuilt AI services from custom Azure Machine Learning architectures: managed platforms reduce setup and operational burden, while custom ML gives more control over training, inference, lineage, and drift management at higher implementation complexity. Source: `raw/2026-06-17-web-learn-microsoft-com-architectural-approaches-for-ai-and-machine-learning-in-multitenant-solutions-azur.md`. confidence: 1 source, last-confirmed 2026-06-17.
- Microsoft's multiple-agent workflow architecture uses Microsoft Agent Framework custom code in Container Apps for deterministic orchestration control, while Foundry Agent Service is the lower-code alternative when prompt-defined behavior, HTTPS-reachable tools, and managed compute are sufficient. Source: `raw/2026-06-17-web-learn-microsoft-com-build-a-multiple-agent-workflow-automation-solution-by-using-microsoft-agent-frame.md`. confidence: 1 Microsoft Architecture Center source, last-confirmed 2026-06-17.

### Typed entities
- package: `Asp.Versioning` v10
- package: `Asp.Versioning.OpenApi`
- package: `Microsoft.AspNetCore.OpenApi`
- API: `WithDocumentPerVersion()`
- tool: SwaggerUI
- tool: Scalar
- tool: Spectral
- tool: oasdiff
- concept: tenant-specific model
- concept: shared model
- concept: tuned shared model
- service: Microsoft Foundry
- service: Azure Machine Learning
- framework: Microsoft Agent Framework
- platform: Azure Container Apps

### Explicit relationships
- Versioned OpenAPI depends-on the API explorer grouping and document-per-version generation matching the API versioning strategy.
- OpenAPI diffing complements API versioning by detecting accidental breaking changes before release.
- Tenant-specific models supersede shared-model reuse when tenant data sensitivity, contractual rules, or cross-tenant transfer risk dominate.
- Shared and tuned shared models depend-on tenant consent and data minimization when tenant data contributes to training or adaptation.
- Custom Agent Framework orchestration complements Foundry Agent Service when the workload needs deterministic control over compute, state, and workflow transitions.

### HoneyDrunk implications
- For .NET APIs that publish OpenAPI, make versioning and OpenAPI generation one contract; add schema diff checks before client-facing changes.
- For HoneyDrunk.Payments/NovOutbox-style APIs, prefer explicit versioning over silent default-version behavior when external consumers depend on contracts.
- If HoneyDrunk builds tenant-aware AI features, decide early whether data/model isolation is tenant-specific, shared, or tuned-shared; document data-use consent and opt-out behavior.
- Use managed Foundry-style agents only when prompt-defined behavior is enough; keep custom code orchestration for workflows that need deterministic boundaries and reviewable state.

### Quality notes
- The API-versioning source is a .NET Blog guest post with concrete code and comments; verify package versions at implementation time. Microsoft Architecture Center sources are useful Azure-centered patterns, not a mandate to adopt Azure control planes.

## 2026-06-18 compile additions: MSBuild MCP diagnostics, MCP C# SDK updates, and Azure AI technology selection

### Source-backed claims
- Microsoft Binlog MCP Server gives AI assistants direct MCP access to MSBuild binary logs through tools for overview, errors, warnings, search, projects, properties, items, imports, property explanation, embedded file reading/search, performance hot spots, and two-build comparison. Source: `raw/2026-06-18-web-devblogs-microsoft-com-ai-powered-msbuild-investigation-with-the-micro.md`. confidence: 1 official .NET Blog source, last-confirmed 2026-06-18.
- The Binlog MCP Server is distributed through the `dotnet-msbuild` plugin in the .NET Agent Skills repository and can also be wired directly as a stdio MCP server with `dotnet tool run Microsoft.AITools.BinlogMcp`. Source: `raw/2026-06-18-web-devblogs-microsoft-com-ai-powered-msbuild-investigation-with-the-micro.md`. confidence: 1 source, last-confirmed 2026-06-18.
- The MCP C# SDK update adds support for MCP protocol version 2025-06-18, including elicitation, structured tool output, resource links, metadata improvements, and tool titles. Source: `raw/2026-06-18-web-devblogs-microsoft-com-mcp-c-sdk-gets-major-update-support-for-protoco.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 official .NET Blog source, last-confirmed 2026-06-18.
- Microsoft Architecture Center's AI services selection page groups Foundry Agent Service, Foundry Models, observability, RAG components, targeted language processing, speech, image/video processing, content safety, custom Azure Machine Learning models, and Foundry Local/on-device inference as distinct technology choices. Source: `raw/2026-06-18-web-learn-microsoft-com-choose-an-azure-ai-technology-azure-architecture-c.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-18.

### Typed entities
- tool/server: Microsoft Binlog MCP Server
- plugin: `dotnet-msbuild`
- tool: `Microsoft.AITools.BinlogMcp`
- file type: `.binlog`
- library: MCP C# SDK
- service: Foundry Agent Service
- service: Foundry Models
- service: Azure AI Search
- service: Azure Document Intelligence
- service: Azure Content Understanding
- service: Foundry Local
- platform: Azure Machine Learning

### Explicit relationships
- Binlog MCP diagnostics complement .NET build troubleshooting by exposing structured MSBuild state to coding agents.
- Structured MCP output in the C# SDK complements .NET agent tools by reducing free-text parsing and clarifying result contracts.
- Foundry prebuilt services complement custom Azure Machine Learning when workloads need low-setup intelligent functions; custom ML supersedes prebuilt services when exclusive data, custom model types, lineage, or training control dominate.
- Foundry Local complements cloud Foundry services when privacy, latency, offline behavior, or cost makes on-device inference preferable.

### HoneyDrunk implications
- For .NET build failures, consider capturing `.binlog` files and using structured analysis before asking agents to infer MSBuild behavior from console output alone.
- Any HoneyDrunk MCP server written in C# should target structured outputs and explicit auth/resource boundaries where the current SDK supports them.
- Use Azure AI service-selection guidance as a decision checklist, not a default architecture: prebuilt service, custom ML, RAG, local inference, and content-safety needs should be chosen per workload.

### Quality notes
- Microsoft Learn and .NET Blog are authoritative for Microsoft tooling direction but time-sensitive for package versions and preview status.

## 2026-06-19 compile additions: AGT MCP governance and Copilot modernization assessment

### Source-backed claims
- The .NET Agent Governance Toolkit examples show MCP governance as a pipeline around tool definitions, tool-call decisions, response sanitization, YAML policy, audit events, and OpenTelemetry metrics. Source: `raw/2026-06-19-web-devblogs-microsoft-com-governing-mcp-tool-calls-in-net-with-the-agent-governance-toolk.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 .NET Blog source, last-confirmed 2026-06-19.
- The captured AGT .NET source says the package targets .NET 8.0+, is MIT-licensed, has a direct `YamlDotNet` dependency in the examples, and requires no external services for local examples. Source: `raw/2026-06-19-web-devblogs-microsoft-com-governing-mcp-tool-calls-in-net-with-the-agent-governance-toolk.md`. confidence: 1 source, last-confirmed 2026-06-19.
- GitHub Copilot modernization for .NET and Java follows an Assess -> Plan -> Execute workflow where assessment documents drive later infrastructure planning, IaC, containerization, and deployment decisions. Source: `raw/2026-06-19-web-devblogs-microsoft-com-your-migration-s-source-of-truth-the-modernization-assessment.md`. confidence: 1 .NET Blog source, last-confirmed 2026-06-19.
- Modernization assessment reports are stored under `.github/modernize/assessment/`, each run creates an independent report, and reports can be exported, imported, compared, and used as the bridge into plan files and task lists under `.github/modernize/{plan-name}/`. Source: `raw/2026-06-19-web-devblogs-microsoft-com-your-migration-s-source-of-truth-the-modernization-assessment.md`. confidence: 1 source, last-confirmed 2026-06-19.

### Typed entities
- framework: Microsoft Agent Governance Toolkit / AGT
- component: `GovernanceKernel`
- package dependency: `YamlDotNet`
- product: GitHub Copilot modernization
- artifact directory: `.github/modernize/assessment/`
- artifact directory: `.github/modernize/{plan-name}/`
- artifact: `plan.md`
- artifact: `tasks.json`
- migration phase: Assess -> Plan -> Execute

### Explicit relationships
- AGT MCP governance complements the MCP C# SDK by adding policy, audit, and sanitizer layers around tool use.
- YAML policy files allow governance decisions to change without scattering security rules through application code.
- Copilot modernization assessment documents feed downstream IaC, containerization, and deployment planning.
- Independent assessment reports create migration history and enable side-by-side target-compute comparison.

### HoneyDrunk implications
- For .NET agent apps, keep governance policy, scanner thresholds, and audit sinks as first-class code review artifacts.
- Treat modernization-agent outputs as generated proposals: require review of assessment findings before allowing plan execution or IaC/container changes.
- If HoneyDrunk migrates legacy .NET apps, preserve assessment reports in-repo only after checking for secrets, internal topology, and customer data.

### Quality notes
- Microsoft sources are implementation/product guidance. Validate package names, licensing, extension behavior, and generated artifact schemas before adopting in active repos.

## 2026-06-23 compile additions: Azure SDK May 2026 agentic retrieval and Rust GA

### Source-backed claims
- The Azure SDK May 2026 release reports general availability for Azure SDK for Rust 1.0.0 crates covering Core, Identity, Key Vault Secrets/Keys/Certificates, and Storage Blobs/Queues. Source: `raw/2026-06-23-rss-azure-blog-azure-sdk-release-may-2026.md`. confidence: 1 Microsoft Azure SDK source, last-confirmed 2026-06-23.
- The same release says Azure AI Search .NET 12.0.0 and Python `azure-search-documents` 12.0.0 add knowledge bases and a `KnowledgeBaseRetrievalClient` for agentic retrieval over sources such as Blob storage, search indexes, OneLake, and the web on service version 2026-04-01. Source: `raw/2026-06-23-rss-azure-blog-azure-sdk-release-may-2026.md`. confidence: 1 source, last-confirmed 2026-06-23.
- The release also announces preview Azure AI Agent Server libraries, including .NET `Azure.AI.AgentServer.Core` and Python `azure-ai-agentserver-core`, with an `AgentServerHost` hosting model, health probes, graceful shutdown, request-ID middleware, and centralized platform headers. Source: `raw/2026-06-23-rss-azure-blog-azure-sdk-release-may-2026.md`. confidence: 1 source, last-confirmed 2026-06-23.

### Typed entities
- SDK: Azure SDK for Rust
- crate/package: Azure Core
- crate/package: Azure Identity
- service: Azure Key Vault
- service: Azure Storage Blobs/Queues
- library: Azure AI Search .NET
- library: `azure-search-documents`
- API/client: `KnowledgeBaseRetrievalClient`
- library: `Azure.AI.AgentServer.Core`
- concept: agentic retrieval
- concept: `AgentServerHost`

### Explicit relationships
- Azure AI Search knowledge bases complement Lore-style retrieval by turning multiple source backends into a managed agentic retrieval surface.
- Agent Server preview libraries complement custom .NET agent hosts when health, shutdown, request correlation, and platform headers need first-class hosting hooks.
- Rust GA SDK support broadens Azure automation/runtime language choices, but does not supersede .NET for HoneyDrunk service implementation by itself.

### HoneyDrunk implications
- For future Azure-backed Lore/Knowledge work, evaluate AI Search knowledge bases as a managed retrieval option against flat-file/BM25/vector/graph needs.
- If HoneyDrunk builds .NET hosted agents, track Agent Server preview maturity but do not adopt without package/API stability checks.
- For Rust workers or tooling, Azure SDK Rust is now worth a spike where Key Vault or Storage access previously required custom REST or non-Rust wrappers.

### Quality notes
- Microsoft release notes are authoritative for release direction but time-sensitive. Verify package versions and preview status before implementation.

## 2026-07-03 compile additions: Azure Functions MCP and CI binlog agents

### Source-backed claims
- Azure Functions MCP Apps with TypeScript use a tool/resource split: server functions expose tool logic such as `getWeather`, while resources return interactive HTML/JavaScript widgets rendered by MCP-compatible clients. Source: `raw/2026-07-03-web-azure-sdk-mcp-apps-on-azure-functions-quickstart-with-typescript.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Azure SDK Blog source, last-confirmed 2026-07-03.
- Azure Functions-hosted MCP servers can connect to Foundry Agents using key-based auth, Microsoft Entra identity, OAuth passthrough, or unauthenticated development access; production guidance favors identity-aware approaches over shared keys where user context matters. Source: `raw/2026-07-03-web-azure-sdk-give-your-foundry-agent-custom-tools-with-mcp-servers-on-azure-funct.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Azure SDK Blog source, last-confirmed 2026-07-03.
- The .NET Blog CI binlog source describes `microsoft/testfx` using GitHub Agentic Workflows and a containerized Binlog MCP Server to analyze failed PR builds and post a plain-language root cause back to the PR. Source: `raw/2026-07-03-web-dotnet-mcp-beyond-the-chat-window-build-diagnostics-in-ci-net-blog.md`. confidence: 1 .NET Blog source, last-confirmed 2026-07-03.
- The same source says the Binlog MCP Server surface has expanded beyond the original 15 tools and is distributed through the `dotnet-msbuild` plugin and containerized server patterns for CI. Source: `raw/2026-07-03-web-dotnet-mcp-beyond-the-chat-window-build-diagnostics-in-ci-net-blog.md`. confidence: 1 source, last-confirmed 2026-07-03.

### Typed entities
- platform: Azure Functions
- product: Microsoft Foundry Agent
- tool/server: Microsoft Binlog MCP Server
- repository: `microsoft/testfx`
- workflow type: GitHub Agentic Workflow
- plugin: `dotnet-msbuild`
- artifact: MSBuild binary log / `.binlog`

### Explicit relationships
- Azure Functions MCP resources complement tools by shipping app UI alongside callable server logic.
- Foundry Agent custom tools depend-on MCP endpoint auth and downstream API authorization.
- CI binlog agents complement build logs by querying structured MSBuild state instead of inferring from text output.
- Advisory CI agents should post evidence and root cause without mutating code unless a separate approval path exists.

### HoneyDrunk implications
- For .NET repos, consider emitting binlogs on failing CI paths so agent diagnostics have structured evidence.
- Treat public GitHub Agentic Workflow examples as reference patterns, not turnkey HoneyDrunk workflow policy.
- Remote MCP hosting on Azure should include auth mode, OBO scope, tool/resource list, schema, telemetry, and owner metadata.

### Quality notes
- Microsoft sources are authoritative for examples and package direction, but GitHub Agentic Workflows and MCP hosting behavior should be verified in the active environment.

## 2026-07-07 compile additions: .NET tool calling and NuGet MCP server template

### Source-backed claims
- Microsoft.Extensions.AI models tool calling through provider-agnostic `AIFunction`, `AIFunctionFactory`, `IChatClient`, `ChatOptions`, and `FunctionInvokingChatClient` abstractions; tools may wrap .NET methods, external APIs, data stores, or MCP servers. Source: `raw/2026-07-07-web-ai-tool-calling-net.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Microsoft Learn source, last-confirmed 2026-07-07.
- `FunctionInvokingChatClient` can run the function-invocation loop and supports parallel function calling when the selected model/provider supports it, reducing manual loop code but still depending on provider/model behavior. Source: `raw/2026-07-07-web-ai-tool-calling-net.md`. confidence: 1 source, last-confirmed 2026-07-07.
- Microsoft's .NET MCP quickstart uses the preview `Microsoft.McpServer.ProjectTemplates` package, requires .NET 10 or later for the template and `dnx`, supports stdio and HTTP transports, and can publish stdio MCP servers to NuGet with MCP metadata in `.mcp/server.json`. Source: `raw/2026-07-07-web-quickstart-create-a-minimal-mcp-server-and-publish-to-nuget-net.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Microsoft Learn source, last-confirmed 2026-07-07.

### Typed entities
- library: Microsoft.Extensions.AI / MEAI
- type: `AIFunction`
- type: `AIFunctionFactory`
- type: `FunctionInvokingChatClient`
- package/template: `Microsoft.McpServer.ProjectTemplates`
- command/runtime: `dnx`
- file: `.mcp/server.json`
- registry/package host: NuGet.org

### Explicit relationships
- MEAI tool calling complements MCP by letting .NET applications expose local methods and MCP-backed operations through one chat-client abstraction.
- `FunctionInvokingChatClient` supersedes hand-written function-call loops for straightforward cases, but it does not supersede schema validation, authorization, or provider support checks.
- NuGet package distribution can make .NET MCP servers discoverable by clients, but depends-on package identity, environment-variable declarations, transport choice, and versioned server metadata.

### HoneyDrunk implications
- For HoneyDrunk .NET agents, keep tool definitions small and task-scoped because tool descriptions consume context and cost.
- Treat model-generated function arguments as untrusted: the Microsoft source explicitly warns that models may hallucinate arguments not described in definitions.
- Before publishing a HoneyDrunk MCP server to NuGet, verify .NET 10 availability, `dnx` behavior, package IDs, generated `.mcp/server.json`, environment-variable secrecy, and stdio-vs-HTTP trust boundaries.

### Quality notes
- Microsoft Learn is authoritative for .NET direction, but package template preview status, .NET 10 SDK behavior, and MCP Registry schema details are time-sensitive.

## 2026-08-13 compile additions: Foundry Local live speech-to-text

### Source-backed claims
- The .NET Blog Foundry Local sample uses `Microsoft.AI.Foundry.Local.WinML`, `NAudio`, and the `nemotron-speech-streaming-en-0.6b` catalog model to transcribe microphone audio locally from a C# console app, emitting interim and final transcription results. Source: `raw/2026-08-13-web-beyond-chat-live-speech-to-text-with-foundry-local-and-c-net-blog.md`. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-13.
- The sample uses Foundry Local to resolve, download, cache, load, and unload the model and execution providers, rather than manually downloading model files or requiring an API key. Source: `raw/2026-08-13-web-beyond-chat-live-speech-to-text-with-foundry-local-and-c-net-blog.md`. confidence: 1 source, last-confirmed 2026-08-13.
- The source distinguishes `Microsoft.Extensions.AI` abstractions such as `IChatClient` from provider-specific SDKs: live transcription uses Foundry Local's native `AudioClient` because raw PCM streaming and interim results are provider capabilities. Source: `raw/2026-08-13-web-beyond-chat-live-speech-to-text-with-foundry-local-and-c-net-blog.md`. confidence: 1 source, last-confirmed 2026-08-13.

### Typed entities
- service/runtime: Foundry Local
- SDK/package: `Microsoft.AI.Foundry.Local.WinML`
- library: `NAudio`
- model: `nemotron-speech-streaming-en-0.6b`
- API/client: `AudioClient`
- abstraction: `Microsoft.Extensions.AI` / `IChatClient`
- audio format: 16-kHz 16-bit mono PCM

### Explicit relationships
- Foundry Local complements cloud speech services when privacy, offline behavior, latency, or API-key avoidance matters.
- Provider-native SDK capabilities supersede provider-agnostic chat abstractions when the workload needs live audio streaming.
- Local speech transcription depends-on platform audio APIs, model-cache management, backpressure handling, and cleanup paths.

### HoneyDrunk implications
- If HoneyDrunk builds local voice tooling, evaluate Foundry Local for privacy-sensitive prototypes, but validate Windows-only assumptions, model size, CPU/GPU behavior, microphone permissions, and graceful shutdown.
- Keep `Microsoft.Extensions.AI` for chat-style scenarios and use provider SDKs only where the specialized capability is worth the tighter coupling.

### Quality notes
- Microsoft source is implementation guidance for a sample. Validate SDK version, hardware support, model availability, and platform coverage before adoption.

## 2026-08-14 compile additions: Microsoft.Extensions.AI routing, failover, and test reporting

### Source-backed claims
- `Microsoft.Extensions.AI` 10.9.0 ships experimental routing and failover chat-client types: `RoutingChatClient`, `SemanticRoutingChatClient`, `FailoverChatClient`, and `OrderedFailoverChatClient`, all marked with diagnostic ID `MEAI001`. Source: `raw/2026-08-14-rss-net-blog-routing-and-failover-for-microsoft-extensions-ai.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 .NET Blog source, last-confirmed 2026-08-14.
- The routing source distinguishes request-level option shaping from route-level options and warns that switching providers mid-conversation can strand provider-specific reasoning artifacts or lose prompt-cache benefits; sticky route selection should use an application-owned session ID, not a provider conversation ID. Source: `raw/2026-08-14-rss-net-blog-routing-and-failover-for-microsoft-extensions-ai.md`. confidence: 1 source, last-confirmed 2026-08-14.
- `FailoverChatClient` retries only before output is committed to the caller; after streaming output starts, failure is terminal for that response. `OnRoutingUpdateAsync` exposes attempt metrics such as duration, time to first update, exception, completion, and output-committed state. Source: `raw/2026-08-14-rss-net-blog-routing-and-failover-for-microsoft-extensions-ai.md`. confidence: 1 source, last-confirmed 2026-08-14.
- Microsoft.Testing.Platform reporting now provides CI annotations and summaries for GitHub Actions and Azure DevOps, crash-resilient TRX reporting, multiple report formats, schema-versioned JSON test discovery, and agent-friendly console output; Azure DevOps-only history features can label flaky-vs-regression failures when token access is provided. Source: `raw/2026-08-14-rss-net-blog-test-reporting-in-microsoft-testing-platform-from-red-build-t.md`; page: [[dotnet-runtime-and-mobile-2026]]. confidence: 1 .NET Blog source, last-confirmed 2026-08-14.

### Typed entities
- package: `Microsoft.Extensions.AI`
- version: 10.9.0
- type: `RoutingChatClient`
- type: `SemanticRoutingChatClient`
- type: `FailoverChatClient`
- type: `OrderedFailoverChatClient`
- diagnostic: `MEAI001`
- platform: Microsoft.Testing.Platform / MTP
- option: `--report-gh`
- option: `--report-azdo`
- option: `--report-trx`
- format: CTRF

### Explicit relationships
- MEAI routing complements AI gateways by making routing and failover composable through `IChatClient`.
- Sticky routing depends-on application session state because provider conversation IDs and cache artifacts are not portable across clients.
- Failover cannot recover a partially streamed response because output has already been committed to the caller.
- MTP reporting complements agent-assisted CI triage by producing structured reports, source-linked annotations, and JSON discovery instead of log scraping.

### HoneyDrunk implications
- Treat MEAI routing APIs as experimental until version and diagnostics policy are acceptable for production code.
- For multi-provider chat in .NET, make route stickiness, cache cost, stream-commit behavior, and per-attempt observability explicit in the design.
- For .NET CI, evaluate `--report-gh` first where GitHub Actions annotations can shorten failure triage; use Azure DevOps history features only where pipeline tokens and policy are already controlled.

### Quality notes
- Microsoft sources are authoritative for release direction. APIs are experimental and CI reporter packages include preview components, so package versions and provider support need live validation.

## 2026-08-16 compile additions: .NET AI building blocks, agent evaluators, and MCP SDK milestones

### Source-backed claims
- Microsoft frames the current .NET AI stack around four building blocks: `Microsoft.Extensions.AI` for unified LLM access, `Microsoft.Extensions.VectorData` for semantic search and persisted embeddings, Microsoft Agent Framework for agentic workflows, and MCP for interoperability. Source: `raw/2026-08-16-web-net-ai-essentials-the-core-building-blocks-explained.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-16.
- `Microsoft.Extensions.AI` provides `IChatClient` abstractions over providers such as OpenAI, Azure OpenAI, and OllamaSharp, standardizes chat options and usage details, supports typed structured outputs, and can add logging/OpenTelemetry middleware through builder patterns. Source: `raw/2026-08-16-web-net-ai-essentials-the-core-building-blocks-explained.md`. confidence: 1 source, last-confirmed 2026-08-16.
- The .NET AI Essentials source says MEAI content abstractions include text, error, user-input requests, function calls, hosted files, URI content, and `DataContent` for multimodal byte payloads such as images. Source: `raw/2026-08-16-web-net-ai-essentials-the-core-building-blocks-explained.md`. confidence: 1 source, last-confirmed 2026-08-16.
- `Microsoft.Extensions.AI.Evaluation.Quality` now includes `IntentResolutionEvaluator`, `TaskAdherenceEvaluator`, and `ToolCallAccuracyEvaluator` for conversational tool-use agent quality, while `Microsoft.Extensions.AI.Evaluation.NLP` adds BLEU, GLEU, and F1 evaluators that do not require an LLM. Source: `raw/2026-08-16-web-exploring-new-agent-quality-and-nlp-evaluators-for-net-ai-applications.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-16.
- The evaluator source says agent-quality evaluator prompts were tuned and tested against OpenAI model families such as GPT-4o and GPT-4.1, and that smaller/local models may perform poorly as evaluator models. Source: `raw/2026-08-16-web-exploring-new-agent-quality-and-nlp-evaluators-for-net-ai-applications.md`. confidence: 1 source, last-confirmed 2026-08-16.
- The MCP C# SDK v1.0 and v2.0 sources show the SDK tracking protocol revisions: v1.0 covered the 2025-11-25 spec with OAuth/elicitation/sampling/task improvements, while v2.0 implements the 2026-07-28 stateless/MRTR revision while keeping stable v1 APIs compiling except for experimental Tasks migration. Sources: `raw/2026-08-16-web-release-v1-0-of-the-official-mcp-c-sdk.md`; `raw/2026-08-16-web-announcing-v2-0-of-the-official-mcp-c-sdk.md`. confidence: 2 Microsoft .NET Blog sources, last-confirmed 2026-08-16.
- Microsoft says .NET 10 MCP templates and NuGet.org MCP Server package type support creating, packaging, discovering, and installing .NET MCP servers through template projects, `.mcp/server.json`, package metadata, and generated MCP client configuration. Source: `raw/2026-08-16-web-building-your-first-mcp-server-with-net-and-publishing-to-nuget.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 source, last-confirmed 2026-08-16.

### Typed entities
- library: `Microsoft.Extensions.AI`
- library: `Microsoft.Extensions.VectorData`
- framework: Microsoft Agent Framework
- protocol: MCP
- interface: `IChatClient`
- content type: `DataContent`
- evaluator: `IntentResolutionEvaluator`
- evaluator: `TaskAdherenceEvaluator`
- evaluator: `ToolCallAccuracyEvaluator`
- evaluator: `BLEUEvaluator`
- evaluator: `GLEUEvaluator`
- evaluator: `F1Evaluator`
- SDK/package: ModelContextProtocol C# SDK
- template: `dotnet new mcpserver`
- registry: NuGet.org MCP Server package type

### Explicit relationships
- MEAI abstracts provider chat access but does not supersede provider-native SDKs when specialized capabilities such as live audio streaming are required.
- Tool-use evaluation depends-on tool definitions, conversation history, evaluator-model quality, persisted reports, and cache settings.
- Deterministic NLP evaluators complement LLM-as-judge evaluators for similarity and retrieval checks where reference text exists.
- MCP C# SDK version choice depends-on target protocol revision, stateful/stateless transport needs, task compatibility, and client support.
- NuGet distribution complements MCP server reuse but introduces supply-chain and secret-declaration review obligations.

### HoneyDrunk implications
- For HoneyDrunk .NET agents, use MEAI for provider portability only after recording provider-specific gaps such as reasoning state, multimodal support, streaming, and tool-call behavior.
- Add .NET agent-quality evaluators to the eval toolbox for tool-use conversations, but calibrate them against HoneyDrunk human labels before treating scores as release gates.
- Use BLEU/GLEU/F1 only for tasks with stable reference outputs; they are weak for open-ended synthesis or code-review quality.
- Before upgrading MCP C# SDK users to v2, inventory experimental Tasks usage, stateful-only callbacks, roots/sampling/logging reliance, and client compatibility.

### Quality notes
- Microsoft sources are authoritative for their stack, but several APIs and package/template behaviors are preview or version-sensitive. Validate package versions, diagnostics, model support, and NuGet publishing posture before implementation.

## 2026-08-24 compile additions: binlog Copilot tools and unit-test agent workflow

### Source-backed claims
- Microsoft's MSBuild Binlog Analyzer for VS Code is in Preview and pairs a VS Code extension with the `Microsoft.AITools.BinlogMcp` global-tool MCP server so Copilot can answer build-failure, performance, incremental-build, and before/after comparison questions from `.binlog` evidence. Source: `raw/2026-08-24-rss-net-blog-analyze-msbuild-binary-logs-with-copilot-in-vs-code-net-blog.md`. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-24.
- The Binlog Analyzer supports explorer views, Problems panel diagnostics, slash commands such as `/errors`, `/perf`, `/timeline`, `/compare`, `/summary`, `/incremental`, and `/buildcheck`, baseline regression comparison, CI binlog download, and one-click Copilot fix/rebuild/compare loops. Source: `raw/2026-08-24-rss-net-blog-analyze-msbuild-binary-logs-with-copilot-in-vs-code-net-blog.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 source, last-confirmed 2026-08-24.
- Microsoft's `code-testing-generator` is an open-source polyglot unit-test generation agent in the `dotnet-test` plugin for `dotnet/skills`; it researches repository conventions, detects frameworks and test commands, writes isolated unit tests, validates that normal repo test discovery sees them, and checks scenarios/assertions before finishing. Source: `raw/2026-08-24-rss-net-blog-from-generated-code-to-trusted-code-with-a-unit-test-agent-ne.md`. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-24.
- Microsoft reports its specialized unit-test agent completed 140 of 152 internal benchmark tasks versus 120 for stock Copilot with the same model, with the largest gains on vague prompts and diff-targeted prompts; these are vendor benchmark results and need local replication before adoption decisions. Source: `raw/2026-08-24-rss-net-blog-from-generated-code-to-trusted-code-with-a-unit-test-agent-ne.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 vendor benchmark source, last-confirmed 2026-08-24.

### Typed entities
- product/tool: MSBuild Binlog Analyzer for VS Code
- MCP server/tool: `Microsoft.AITools.BinlogMcp`
- artifact: MSBuild binary log / `.binlog`
- plugin: `dotnet-test`
- agent: `code-testing-generator`
- benchmark: internal unit-testing benchmark
- benchmark: SWE Atlas unit-test tasks
- clients: GitHub Copilot CLI, VS Code, VS Code Insiders

### Explicit relationships
- Binlog MCP tools complement Copilot by grounding build diagnosis in structured MSBuild evidence rather than text-log inference.
- Baseline binlog comparison complements performance regression review by connecting target/task timing, diagnostics, properties, and package-version differences.
- Unit-test generation depends-on repository discovery, local conventions, test-command discovery, full-suite validation, and assertion quality checks.
- Specialized testing agents supersede one-line "generate unit tests" prompts when the prompt omits framework, placement, scenarios, or validation commands.

### HoneyDrunk implications
- For .NET repos, emit and retain `.binlog` artifacts on failing or slow CI paths so agents can diagnose from structured evidence.
- Trial binlog-assisted Copilot only with read-only diagnostic paths first; auto-fix loops should remain normal PR/code-review work.
- For test-generation automation, require the agent to prove the normal repo test command discovers the new tests and include assertion-quality review before merge.

### Quality notes
- Microsoft sources are authoritative for their tools but Preview/vendor-benchmark evidence is not enough for HoneyDrunk-wide adoption. Validate package versions, plugin install behavior, generated-test quality, and CI artifact handling locally.

## 2026-08-26 compile additions: C# 15 preview and Foundry Hosted Agents GA path

### Source-backed claims
- Microsoft says C# 15 will ship with .NET 11 in November 2026 and is available in .NET 11 Preview 7, adding union types, closed hierarchies, updated memory-safety rules preview, collection expression arguments, extension indexers, and labeled break/continue. Sources: `raw/2026-08-26-rss-net-blog-explore-new-features-available-in-c-15-preview.md`; `raw/2026-08-26-rss-net-blog-net-conf-2026.md`; page: [[dotnet-runtime-and-mobile-2026]]. confidence: 2 Microsoft .NET Blog sources, last-confirmed 2026-08-26.
- Microsoft says union types and closed hierarchies make allowed type shapes explicit in the type system, supporting exhaustive switch handling over known alternatives and assembly-bounded derived types. Source: `raw/2026-08-26-rss-net-blog-explore-new-features-available-in-c-15-preview.md`. confidence: 1 source, last-confirmed 2026-08-26.
- The C# 15 source says the updated unsafe model is opt-in through preview language features in .NET 11, allows pointer types in safe contexts, keeps pointer dereference and function-pointer invocation unsafe, and makes unsafe member signatures caller-facing obligations. Source: `raw/2026-08-26-rss-net-blog-explore-new-features-available-in-c-15-preview.md`; page: [[csharp-memory-safety-and-unsafe-code]]. confidence: 1 source, last-confirmed 2026-08-26.
- Microsoft says Foundry Hosted Agents is generally available and can host an existing Microsoft Agent Framework C# agent behind OpenAI-compatible Responses endpoints with managed compute, scaling, session state, dedicated Microsoft Entra identity, traces, evals, immutable versions, and Foundry portal inspection. Source: `raw/2026-08-26-rss-net-blog-from-dotnet-run-to-foundry-hosted-agent-in-3-lines-of-c.md`; page: [[ai-agent-harnesses]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-26.
- The .NET Conf 2026 source schedules the free online event for 2026-11-10 through 2026-11-12, aligned with the .NET 11 launch, and names C# 15 union types, MAUI CoreCLR, ASP.NET Core/Blazor updates, Minimal API union type support, OpenAPI 3.2 defaults, and MCP C# SDK v2 as highlighted themes. Source: `raw/2026-08-26-rss-net-blog-net-conf-2026.md`. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-26.

### Typed entities
- language version: C# 15
- runtime: .NET 11
- event: .NET Conf 2026
- date: 2026-11-10 through 2026-11-12
- feature: union types
- feature: closed hierarchies
- feature: updated memory-safety rules
- feature: collection expression arguments
- feature: extension indexers
- feature: labeled break/continue
- product: Foundry Hosted Agents
- package: `Microsoft.Agents.AI.Foundry.Hosting`
- type/API: `AgentHost`
- method/API: `AddFoundryResponses`
- protocol: Responses
- protocol: Invocations
- identity: Microsoft Entra agent identity

### Explicit relationships
- C# 15 features complement .NET 11 platform adoption but do not supersede production language defaults until SDK and toolchain support are stable.
- Union types and closed hierarchies supersede ad hoc marker interfaces or broad base classes when a domain has a closed set of alternatives.
- Updated unsafe rules complement compiler-enforced review by making caller obligations explicit.
- Foundry Hosted Agents complements Microsoft Agent Framework by turning local C# agents into managed Responses endpoints with platform state, identity, traces, evals, and versioning.
- .NET Conf 2026 depends-on .NET 11 launch timing and should be treated as schedule signal until sessions publish.

### HoneyDrunk implications
- For .NET 11 preview spikes, test C# 15 union types against API shape, serialization, OpenAPI generation, Minimal APIs, and pattern-matching ergonomics before using them in shared contracts.
- Keep updated memory-safety rules opt-in and isolated until final syntax, analyzer behavior, and unsafe-library migration are clear.
- For hosted .NET agents, validate Azure cost, RBAC, model deployment naming, package prerelease status, local `azd ai agent` behavior, session persistence, trace export, and rollback before production use.

### Quality notes
- Microsoft .NET Blog sources are authoritative for captured release direction. C# 15 and .NET 11 details are preview/time-sensitive; verify installed SDK behavior before implementation.

## 2026-09-04 compile additions: Uno Platform MCP/app generation and MSTest Native AOT

### Source-backed claims
- Microsoft says Uno Platform uses MCP C# SDK servers as app-development tools: a hosted stateless docs server exposes current Uno documentation and prompts such as `/new` and `/init`, while a local stateful app server connects to Uno DevServer for screenshots, visual-tree XML, input actions, automation-peer actions, and health checks. Source: `raw/2026-09-04-rss-net-blog-how-uno-platform-uses-net-mcp-and-ai-to-build-high-quality-ap.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-04.
- Uno Platform Studio 3.0 is described as a browser-based app-generation surface that uses a specialized agent built on Microsoft Agent Framework, a Roslyn workspace, NuGet resolution, compiled/generated assemblies, and hot reload to generate full cross-platform .NET apps. Source: `raw/2026-09-04-rss-net-blog-how-uno-platform-uses-net-mcp-and-ai-to-build-high-quality-ap.md`. confidence: 1 source, last-confirmed 2026-09-04.
- MSTest 4.4 supports publishing and running test projects as Native AOT executables through source generation, letting teams test Native AOT and trimming behavior that a managed test run can miss. Source: `raw/2026-09-04-rss-net-blog-test-what-you-ship-mstest-and-native-aot.md`; page: [[dotnet-runtime-and-mobile-2026]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-04.
- The MSTest source recommends running a normal managed lane and a representative native lane, checking test-count parity, and prioritizing serialization, DI, configuration, reflection, plugin loading, and dependency scenarios where Native AOT/trimming failures are likely. Source: `raw/2026-09-04-rss-net-blog-test-what-you-ship-mstest-and-native-aot.md`. confidence: 1 source, last-confirmed 2026-09-04.

### Typed entities
- framework: Uno Platform
- server: Uno docs MCP server
- server: Uno app MCP server
- framework: Microsoft Agent Framework
- compiler API: Roslyn workspace
- testing framework: MSTest 4.4
- runtime mode: Native AOT
- build property: `PublishAot`
- SDK package: `MSTest.Sdk/4.4.0`
- platform: Microsoft.Testing.Platform

### Explicit relationships
- Uno Platform depends-on MCP servers to make documentation and live app state available to coding agents.
- Browser-based .NET app generation depends-on compilation, package resolution, and hot reload feedback rather than text-only scaffold generation.
- Native AOT test publishing complements managed test lanes by exposing trimming, reflection, serialization, and runtime-shape failures.
- Test-count parity depends-on framework/source-generation limits because not every MSTest pattern is AOT-compatible.

### HoneyDrunk implications
- For .NET UI agents, copy Uno's split between stateless docs context and local app-state verification rather than asking a model to infer UI state from code alone.
- Before adopting generated .NET app surfaces, require compile/load evidence, dependency provenance, hot-reload behavior, and generated-code review.
- For Native AOT candidates, add a release or scheduled native test lane by RID after managed tests are stable, then compare discovery counts and representative runtime scenarios.

### Quality notes
- Microsoft .NET Blog sources are authoritative for the captured features. Uno Studio product claims and MSTest Native AOT limits still need local SDK/package verification.
## 2026-09-08 compile additions: September servicing, .NET Conf community days, and Azure SDK AI Discovery

### Source-backed claims
- Microsoft released September 8, 2026 servicing updates for .NET 10.0.12, .NET 9.0.20, and .NET 8.0.31, with security and non-security fixes including eight listed .NET CVEs and a .NET Framework update that includes CVE-2026-69522 coverage. Source: `raw/2026-09-08-rss-net-blog-net-and-net-framework-september-2026-servicing-releases-updat.md`; page: [[dotnet-runtime-and-mobile-2026]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-08.
- Microsoft opened .NET Conf 2026 Community Days CFP from 2026-09-08 through 2026-10-06; Community Days run remotely on 2026-11-12 and 2026-11-13, are community-selected/hosted, and prefer practical .NET 11 sessions while accepting broader .NET topics. Source: `raw/2026-09-08-rss-net-blog-net-conf-2026-community-days-call-for-presenters-is-open.md`; page: [[dotnet-runtime-and-mobile-2026]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-08.
- The Azure SDK August 2026 release reports Azure AI Discovery 1.0.0 for Python and JavaScript, exposing Workspace conversations, investigations, tasks, tools, Bookshelf knowledge-base lifecycle, indexing, and citation-aware search operations. Source: `raw/2026-09-08-rss-azure-blog-azure-sdk-release-august-2026.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-09-08.

### Typed entities
- runtime: .NET 10.0.12
- runtime: .NET 9.0.20
- runtime: .NET 8.0.31
- event: .NET Conf 2026 Community Days
- date: 2026-09-08 through 2026-10-06 CFP
- date: 2026-11-12 through 2026-11-13 Community Days
- library/service: Azure AI Discovery 1.0.0
- feature: citation-aware search

### Explicit relationships
- .NET servicing updates supersede earlier patch baselines for supported .NET 8/9/10 applications where the listed CVEs apply.
- .NET Conf Community Days complements .NET 11 launch timing by turning release themes into community implementation sessions.
- Azure AI Discovery complements agent workspaces by tying tasks, tools, investigations, and knowledge-base search into a client-library surface.

### HoneyDrunk implications
- Inventory HoneyDrunk .NET 8/9/10 and .NET Framework workloads for September 2026 servicing applicability before the next release cycle.
- Track .NET Conf Community Days sessions for practical .NET 11, AI, MCP, containers, game development, and DevOps examples after the CFP closes.
- Treat Azure AI Discovery as a candidate research signal for citation-aware knowledge workflows, but validate SDK maturity, pricing, tenant boundaries, and data retention before use.

### Quality notes
- Microsoft sources are authoritative for their own release surfaces. Servicing and SDK details are version-sensitive; verify installed package/runtime versions before implementation.

## 2026-09-10 .NET 11 AI-adjacent release surface

### Sources
- [.NET Blog: Announcing .NET 11 Release Candidate 1](../raw/2026-09-10-rss-net-blog-announcing-net-11-release-candidate-1.md)
- [.NET Blog: Use C# unions and closed hierarchies in ASP.NET Core](../raw/2026-09-10-rss-net-blog-use-c-unions-and-closed-hierarchies-in-asp-net-core.md)

### Typed entities
- `platform`: .NET 11
- `framework`: ASP.NET Core
- `serialization`: System.Text.Json
- `feature`: experimental Blazor AI components
- `feature`: OpenAPI polymorphic schema generation

### Claims
- .NET 11 RC1 includes experimental Blazor AI components alongside broader ASP.NET Core, OpenAPI, JSON, runtime, and SDK updates. confidence: 1 source, last-confirmed 2026-09-10
- ASP.NET Core's union and closed-hierarchy support can improve machine-readable API contracts by generating OpenAPI `anyOf` schemas for JSON model variants. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- Blazor AI components depend-on .NET 11 preview feature stability and should be isolated from hard production dependencies.
- OpenAPI polymorphism complements agent/tool contracts by making accepted response and request variants explicit.

### HoneyDrunk implications
- If agent-facing .NET APIs adopt unions, test generated clients and schema validators before making the contract public.
- Keep Blazor AI component experiments behind prototype boundaries until Microsoft documents support posture and migration expectations.

### Quality notes
- This is a release-candidate snapshot; local SDK, Visual Studio, and client generator behavior may supersede early claims.


## 2026-09-19: Harness approval and memory require explicit outcomes

### Typed entities

project: MafClaw; library: IChatClient; concept: AsHarnessAgent; concept: approval timeout; concept: confirmed durable write; concept: rooted file store.

### Claims and evidence

- Microsoft’s written walkthrough uses IChatClient, AsHarnessAgent, and configurable providers for tools, rooted files, approvals, planning, and memory. Its example automatically approves read-only file operations while consequential tools require a decision; bounded unanswered retries end in denial that remains effective for the current prompt. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-dotnet-harness-approvals-memory.md)
- Durable memory needs a confirmed storage operation, suitable scope, and visible failures. The article separates skills, shell execution, controlled code execution, and background work, and describes telemetry, governance, evaluations, and hosted deployment. File restrictions and approvals do not replace execution isolation. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-dotnet-harness-approvals-memory.md)

### Explicit relationships

Harness execution uses application-owned tools and authorization; durable memory depends-on confirmed scoped writes. Hosted reuse depends-on reevaluating local capabilities. See [[ai-agent-harnesses]].

### Decision and quality notes

Written Microsoft sample only; accompanying streams were not sourced. No installed API/version compatibility or runtime containment was tested. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which target harness version, denied/timed-out tool paths, confirmed memory writes, and hosted filesystem/shell boundaries must be tested before reusing a .NET agent definition? See [[indexes/gaps]].


## 2026-09-27: AG-UI packages separate event streaming from rendering

### Typed entities

library: AG-UI .NET SDK; library: Microsoft Agent Framework; library: IChatClient; concept: typed event stream; concept: Server-Sent Events.

### Claims and evidence

- Microsoft describes separate client, server, protocol, formatting, and optional protobuf packages. An IChatClient backend emits lifecycle, message, state, and tool events while the frontend owns rendering. Server-Sent Events is the default transport; protobuf supports only a subset of events. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-dotnet-agui-streaming-protocol-sdk.md)
- The announcement says Microsoft Agent Framework now consumes these packages instead of its own protocol implementation. Migration renames `AddAGUI`/`MapAGUI` to `AddAGUIServer`/`MapAGUIServer`, moves namespaces, and changes client construction to options; the article reports wire compatibility with existing frontends. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-dotnet-agui-streaming-protocol-sdk.md)

### Explicit relationships

Microsoft Agent Framework uses AG-UI packages; frontend behavior depends-on supported event and transport semantics. See [[generative-ui-and-a2ui]].

### Decision and quality notes

Official implementation announcement with no local integration test. Wire compatibility does not imply unchanged .NET source APIs or complete protobuf event coverage. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which pinned AG-UI packages and frontend combinations pass HoneyDrunk interruption, parallel-tool, state-update, cancellation, transport-coverage, and renamed-API migration tests? See [[indexes/gaps]].


## 2026-09-29: Blazor agent UI keeps proposed state separate from committed state

### Typed entities

library: Blazor AI components; library: UIAgent; library: IChatClient; library: AGUIChatClient; concept: proposed state; concept: approval boundary.

### Claims and evidence

- Microsoft introduces experimental components that render streamed responses as observable UI blocks. UIAgent wraps IChatClient, typed variants expose application state, and AGUIChatClient connects remote agents without coupling rendering directly to AG-UI. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-blazor-agent-ui-state-and-approval-boundaries.md)
- The sample separates server tools, application-local tools, and user-input pauses. Approval blocks gate consequential server calls; snapshots and patches represent shared state while document proposals remain uncommitted until accepted. Unresolved proposals are rejected after failure, cancellation, or completion without a decision. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-blazor-agent-ui-state-and-approval-boundaries.md)

### Explicit relationships

UIAgent uses IChatClient; committed document state depends-on accepted proposals; remote integration uses AGUIChatClient. See [[generative-ui-and-a2ui]].

### Decision and quality notes

Experimental integration sample requiring .NET 11 RC1 and a prerelease package, not a production stability guarantee. This extends the earlier Blazor preview entry without superseding its experimental status. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which failed-stream, cancellation, undecided-proposal, approval, and snapshot/patch reconciliation tests qualify a HoneyDrunk Blazor agent UI? See [[indexes/gaps]].


## 2026-10-05: Aspire 13.6 persists telemetry while preview features require separate qualification

### Typed entities

project: Aspire; library: Aspire.Hosting.Java; library: Aspire.Hosting.Rust; library: Aspire.Hosting.Azure.Sandboxes; concept: dashboard persistence.

### Claims and evidence

- Microsoft reports SQLite-backed resource and telemetry runs retained after AppHost shutdown, read-only historical browsing, up to ten runs per application with pinning, and default limits of 100,000 entries each for console logs, structured logs, and traces. Standalone Resume persistence requires opting in and a stable application name. confidence: 1 source, last-confirmed 2026-10-05 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-05-rss-aspire-13-6-your-dashboard-gets-memory.md)
- The announcement identifies Java/Rust hosting packages, Azure Container Apps Sandboxes, and database REPL integration as preview, terminal dock APIs as experimental, and AddDotnetProject as prerelease. REPLs opt in, run only in run mode, and use real resource credentials with full write access. Volume mounts can supply a common environment-variable path locally and after deployment. confidence: 1 source, last-confirmed 2026-10-05 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-05-rss-aspire-13-6-your-dashboard-gets-memory.md)

### Explicit relationships

Historical dashboard investigation uses persisted telemetry; REPL access depends-on explicit opt-in and actual database authority. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official archived release report, no installed-version or migration test. Telemetry persistence needs retention and access review; it is not a secure archival guarantee. Preview sandboxes default to denied egress and authenticated external endpoints according to this capture; those defaults require local verification. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which pinned Aspire features, persisted-telemetry access/retention controls, REPL permissions, and migration tests qualify HoneyDrunk upgrades? See [[indexes/gaps]].


## 2026-10-05: Aspire terminal automation waits for observable state

### Typed entities

project: Aspire; library: TerminalService; library: Charmbracelet VHS; concept: pseudo-terminal; concept: terminal automation.

### Claims and evidence

- Microsoft describes WithTerminal support introduced in 13.5 for projects, executables, and containers; multiple interactive views share the same PTY and resizing. Aspire 13.6 adds docked terminals and database REPL commands, plus richer escape-sequence and graphics support. confidence: 1 source, last-confirmed 2026-10-05 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-05-rss-bringing-rich-terminal-experiences-to-aspire.md)
- The experimental terminal APIs expose text/key input and waiting for visible text with timeouts and cancellation. The experimental tape playback command drives an already running resource terminal using VHS-style scripts and prints the final screen; it does not render a video or create recording files. confidence: 1 source, last-confirmed 2026-10-05 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-05-rss-bringing-rich-terminal-experiences-to-aspire.md)

### Explicit relationships

Terminal automation uses observable screen conditions; reliable replay depends-on resource identity, timeout, and cancellation. See [[ai-agent-harnesses]].

### Decision and quality notes

Official feature explanation and illustrative code; videos and implementations were not separately inspected. Shared terminal views share authority rather than isolate sessions. Experimental APIs may change. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk terminal scenarios pass output-wait, timeout, cancellation, shared-view, and pinned-CLI replay tests? See [[indexes/gaps]].


## 2026-10-10: C# Dev Kit pre-release changes project loading and build costs

### Typed entities

library: C# Dev Kit; library: Native AOT; project: VS Code; concept: project cache.

### Claims and evidence

Microsoft describes C# Dev Kit 11.0 as a pre-release replacing the 3.3 architecture with cached project loading, active-file priority, and a consolidated Native AOT server. It adds incremental build acceleration, MSBuild editing support, and C# Doctor environmental checks. The reported memory reductions measure Dev Kit server processes, excluding Roslyn and VS Code; first-load cache creation differs from later cached loads. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-a-faster-lighter-c-dev-kit.md)

### Explicit relationships

C# Dev Kit uses project caches and Native AOT; perceived responsiveness depends-on cache state and solution structure.

### Decision and quality notes

Official pre-release announcement and vendor measurements; no HoneyDrunk timings reproduced. Committing caches is an author suggestion requiring artifact/privacy review, not a Lore policy. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned Dev Kit version, cold/warm worktree loads, total-process memory measurements, and cache artifact review qualify a HoneyDrunk tooling pilot? See [[indexes/gaps]].


## 2026-10-17: Dashboard persistence moves debugging evidence onto disk

### Typed entities

project: Aspire; library: SQLite; library: Dapper; library: Dapper.AOT; concept: telemetry run; concept: persisted-data protection.

### Claims and evidence

- Microsoft describes Aspire 13.6 storing each AppHost-launched run in a separate SQLite database. AppHost selects Run mode; standalone defaults to None with a temporary database, while Resume reopens the same application database without a run selector. Container retention additionally needs storage outside the disposable container. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-adding-persistence-to-the-aspire-dashboard.md)
- The implementation filters, counts, sorts, and pages telemetry in SQL before materialization, using Dapper and generated Dapper.AOT mappings. Default storage is under the user profile's .aspire/dashboard directory, with configurable alternatives; persisted configuration and telemetry can contain secrets. The reported 76% private-memory reduction is a particular vendor benchmark with one run per version. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-adding-persistence-to-the-aspire-dashboard.md)

### Explicit relationships

Dashboard history uses SQLite; safe retention depends-on disk access and data-location controls. See [[opentelemetry-genai-observability-and-ecosystem]] and [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

Extends the October 5 release record with implementation detail. These Microsoft accounts are correlated, not independent reproductions. A user-profile location reduces accidental source commits but does not establish encryption, appropriate retention, or authorized sharing. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which HoneyDrunk Aspire run/resume tests verify restart behavior, disk permissions, sensitive-data retention, and mounted storage without committing telemetry? See [[indexes/gaps]].


## 2026-10-18: Aspire models the dependencies of a distributed agent application

### Typed entities

project: AlpineAI; project: Aspire; project: Microsoft Foundry; library: Microsoft Agent Framework; concept: A2A specialist tool; concept: hosted agent.

### Claims and evidence

- The June 9 AlpineAI demo models .NET/Python specialist agents, a Go telemetry generator, model deployments, conversation storage, and frontend dependencies in one Aspire AppHost. MAF wraps A2A specialists and a Foundry prompt agent as advisor tools. The chat advisor uses a hosted Responses endpoint; the voice advisor is a separate WebSocket service sharing the specialist network. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-distributed-multi-agent-systems-with-aspire-and-microsoft-agent-framew.md)
- The sample separates configured Foundry prompt agents from custom-code hosted agents, and makes sensitive OpenTelemetry content opt-in. Service references, readiness, placement, and traces are represented alongside model dependencies. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-distributed-multi-agent-systems-with-aspire-and-microsoft-agent-framew.md)

### Explicit relationships

AlpineAI uses Aspire and Microsoft Agent Framework; chat and voice depend-on shared specialists. See [[multi-agent-architectures]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

A June demo captured in October is not a new October release or production acceptance. Synthetic resort telemetry does not validate safety advice. C# and TypeScript snippets are illustrative and not compiled here; service discovery does not establish authentication, delegation limits, or retry safety. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned HoneyDrunk agent graph proves specialist authorization, bounded delegation, partial-failure handling, conversation recovery, and privacy-safe trace correlation? See [[indexes/gaps]].


## 2026-10-23: Copilot SDK provider routing retains a separate agent runtime

### Typed entities

project: GitHub Copilot SDK; project: Microsoft Foundry; library: Azure.Identity; concept: provider routing; concept: inference authentication; concept: capability restriction.

### Claims and evidence

- Microsoft's October 19 C# sample separates the local Copilot CLI runtime from the inference provider. ProviderConfig routes a .NET 10 session to a Foundry-compatible Responses endpoint; runtime model identity and provider wire-model name are separate settings. Bringing a provider does not remove the local orchestration runtime. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-bring-your-own-model-to-the-github-copilot-sdk-with-c.md)
- The sample disables tools, skills, configuration discovery, and host Git operations to isolate one model request. Its default inference authentication uses an Azure CLI credential callback; an explicitly configured API key selects a different path. The callback is marked experimental, and the small output limit also covers reasoning tokens, so an empty answer can result from budget exhaustion. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-bring-your-own-model-to-the-github-copilot-sdk-with-c.md)

### Explicit relationships

Copilot SDK uses a local runtime and a separately configured model provider; capability growth depends-on explicit tool and authentication policy. See [[github-copilot-and-app-token-changes]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Vendor learning sample, not a verified production integration or a HoneyDrunk credential policy. User Secrets and Azure CLI login describe this sample only. No SDK was installed and no endpoint was contacted. Pin SDK/CLI compatibility and verify auth refresh, cancellation, provider protocol, and least privilege before adoption. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which pinned Copilot SDK and CLI combination proves provider compatibility, token refresh, cancellation, reasoning-budget behavior, and capability restrictions under HoneyDrunk credential policy? See [[indexes/gaps]].


## 2026-11-05: NuGet can distribute version-matched skills with package binaries

### Typed entities

project: NuGet; project: dotnet-inspect; project: dotnet-package-skills; library: Markout; concept: package-resident skill; decision: evaluate skill quality and cost. file: raw/2026-11-05-rss-delivering-skills-in-nuget-packages.md.

### Claims and evidence

- The .NET team describes placing ordinary SKILL.md documents inside NuGet packages so restore co-delivers guidance and binaries. The assets file/cache exposes these files; dotnet-inspect discovers and prints them, while dotnet-package-skills copies discovered skills into a repository with a manifest. Its shown install scans direct packages. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-delivering-skills-in-nuget-packages.md)
- Copied repository skills need updates when package references change. The capture says NuGet MCP has not yet added skill support; that is a dated tool limitation and planned work, not a claim that package delivery is unavailable. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-delivering-skills-in-nuget-packages.md)
- The authors evaluate efficacy and efficiency separately and report that poorly tuned skills can increase frontier-model costs. Their observations do not establish a universal skill benefit or that a cheap-model improvement transfers to other models. Package text becoming agent instructions introduces a supply-chain trust boundary. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-delivering-skills-in-nuget-packages.md)

### Explicit relationships

Package guidance uses versioned distribution; copied skill freshness depends-on package-reference synchronization and review. See [[ai-agent-harnesses]] and [[dotnet-dependency-security-and-nuget]] and [[ai-coding-agent-security]].

### Decision and quality notes

Official exploratory delivery account, not a standardized NuGet auto-loading contract or an independent skill benchmark. Package provenance does not make embedded instructions authoritative. No package or skill was installed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned package/skill workflow verifies direct versus transitive discovery, copied-skill freshness, provenance, instruction trust, and task quality/cost across the actual models? See [[indexes/gaps]].

## 2026-11-11: .NET 11 ships the MCP template while AI integration packages retain separate maturity

### Typed entities

project: .NET 11 SDK; library: MCP C# SDK; library: Microsoft.Extensions.AI; library: Microsoft Agent Framework; concept: AG-UI. file: raw/2026-11-11-rss-announcing-net-11.md.

### Claims and evidence

- The .NET 11 release announcement includes the MCP server template, while MEAI abstractions remain independently distributed NuGet packages. MAF agent/workflow composition does not require treating every AI integration as part of the stable runtime. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-announcing-net-11.md)
- Blazor AI components remain experimental/prerelease throughout .NET 11 and AG-UI hosting is prerelease. Runtime release status does not establish stable UI/tool-approval protocol behavior. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-announcing-net-11.md)

### Explicit relationships

The SDK uses the MCP C# SDK; agent applications use MEAI and MAF. See [[generative-ui-and-a2ui]] and [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

One release summary, no sample compiled or integration exercised. Prior Preview 4 template history remains; the latest release-stage assessment is in the runtime page. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which pinned .NET AI package set verifies MCP tools, MEAI composition and prerelease AG-UI approval/state flows independently of the released SDK? See [[indexes/gaps]].


## 2026-11-12: Blazor AI content blocks have independently experimental UI contracts

### Typed entities

library: Microsoft.AspNetCore.Components.AI; library: Microsoft.Extensions.AI; concept: UIAgent; concept: content block; concept: FunctionApprovalBlock; concept: UI action. file: raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md.

### Claims and evidence

- The ASP.NET Core 11 notes describe UIAgent mapping streamed IChatClient content to mutable UI-facing blocks. RichContentBlock and FunctionApprovalBlock receive default rendering; other/custom block types use registered renderers, with the latest matching registration taking precedence. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)
- The package's components cover chat, tool/result display, approval and shared/predictive state, while remaining experimental. Rendering an approval block is UI state; it does not establish server-side permission, durable approval identity or exactly-once execution. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)

### Explicit relationships

Blazor agent UI uses MEAI content and renderer registration; action safety depends-on an authorized backend contract. See [[generative-ui-and-a2ui]] and [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

Official release-note detail, correlated with the already compiled release announcement. No package, renderer, UI or tool approval flow was executed. Runtime GA does not supersede the existing experimental package assessment. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which pinned Blazor AI component flow verifies streaming block updates, renderer precedence, approval identity binding, cancellation and rejection/replay behavior with the experimental backend packages? See [[indexes/gaps]].


## 2026-11-15: Durable Task extension GA distinguishes saved results from exactly-once external effects

### Typed entities

project: Microsoft Agent Framework; library: Microsoft.Agents.AI.DurableTask; library: agent-framework-durabletask; project: Durable Task Scheduler; concept: durable session reference; concept: replay. file: raw/2026-11-15-web-durable-task-extension-for-microsoft-agent-framework-is-now-generally-.md.

### Claims and evidence

- The November 9 announcement marks the Durable Task extension generally available for .NET/Python in Azure Functions or self-hosted apps. Durable agents restore session state from a backend; applications must separately persist the lightweight session reference. Graph registration creates supporting orchestration/executor activities. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-web-durable-task-extension-for-microsoft-agent-framework-is-now-generally-.md)
- Orchestration replay reuses completed agent/activity results already recorded in history. External-event waits release the worker; the dashboard exposes session/workflow history with the Scheduler backend. Examples require configured task hub, endpoint, authentication and compatible workers; C# shows an approval timeout while the Python snippet does not. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-web-durable-task-extension-for-microsoft-agent-framework-is-now-generally-.md)

### Explicit relationships

Durable agents depend-on persisted session references and backend state; recovery uses recorded results. See [[ai-agent-harnesses]] and [[distributed-systems-patterns]].

### Decision and quality notes

Official GA announcement, distinct from earlier capability reports and from experimental adjacent packages. Saved results do not establish exactly-once external publication after lost acknowledgements. Approval endpoints still need authorization, operation binding, expiration and replay protection; snippets are not a complete production recipe. Open question: Which pinned .NET/Python fault suite verifies session-reference storage, restart/replay, graph upgrades, late or duplicate approvals, lost acknowledgements and idempotent external effects? See [[indexes/gaps]].


## 2026-11-19: Pydantic durability records completed activities without exactly-once effects

### Typed entities

project: Azure Durable Task Scheduler; library: pydantic-ai-harness; library: AzureDurableTaskDurability; concept: checkpointed activity; concept: idempotent effect; file: raw/2026-11-17-web-introducing-azure-durable-task-for-pydantic-ai-agents.md.

### Claims and evidence

- Microsoft describes a Pydantic AI Capability checkpointing model, function-tool and MCP calls as Durable Task activities using a standalone Python SDK orchestrator without requiring Functions. Worker registration/hosting are separate from the scheduler. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-introducing-azure-durable-task-for-pydantic-ai-agents.md)
- Recorded responses/results are reused; work interrupted before recording can run again. External writes still need idempotency. Approval waits hold no activity open but do not eliminate hosting costs; the synthetic screenshot run demonstrates normal completion, not retries/crash recovery. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-introducing-azure-durable-task-for-pydantic-ai-agents.md)

### Explicit relationships

Recovery depends-on recorded results and durable orchestration; external correctness depends-on idempotent tools. See [[ai-agent-harnesses]] and [[distributed-systems-patterns]].

### Decision and quality notes

First-party guide, not reproduced failure recovery. Minimum package/Python versions and mutable latest emulator images are not a tested production matrix. MAF is a different integration rather than independent verification of this Capability. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which pinned Capability/worker/emulator fault suite verifies recorded versus unrecorded calls, authorized delayed approvals, restart and duplicate-safe effects? See [[indexes/gaps]].


## 2026-11-23: LangGraph durability separates saved execution from external effects

### Typed entities

project: Azure Durable Task Scheduler; library: langchain-azure-compute; project: LangGraph; concept: durable call id; concept: graph checkpointer; file: raw/2026-11-22-rss-introducing-azure-durable-task-for-langgraph-agents.md.

### Claims and evidence

- Microsoft describes public-preview langchain-azure-compute[durabletask] 0.2.0+ attaching durability to compiled graphs, create_agent and Deep Agents. Recorded steps/results survive restart; unrecorded interrupted work can rerun. Activities are at least once, with durable_call_id offered as an external deduplication key. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-introducing-azure-durable-task-for-langgraph-agents.md)
- The graph checkpointer and scheduler have different responsibilities. Without an explicit checkpointer, the adapter supplies InMemorySaver and carries checkpoint bundles in scheduler payloads; persistent checkpoint storage must be shared by workers. Activity inputs/outputs still pass through scheduler history. Approval events release waiting threads but require authorized resume and do not remove infrastructure costs. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-introducing-azure-durable-task-for-langgraph-agents.md)
- The screenshot example uses a deterministic model and completes normally. Its activity timeline demonstrates execution/inspection, not crash recovery; production hosting, credentials, retention and real-model behavior need separate tests. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-introducing-azure-durable-task-for-langgraph-agents.md)

### Explicit relationships

Durable execution depends-on recorded results and registered workers; external effects depend-on idempotency. See [[azure-agent-automation-and-identity]] and [[ai-agent-harnesses]].

### Decision and quality notes

First-party preview guide, correlated with the scheduler roundup below. No package installed, real model invoked or approval resumed. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which pinned LangGraph/worker/checkpointer fault suite proves unrecorded-call recovery, duplicate-safe writes, shared checkpoint access, authorized approval resume and scheduler-history retention? See [[indexes/gaps]].


## 2026-11-23: Scheduler release stages vary by capability and SKU

### Typed entities

project: Azure Durable Task Scheduler; project: Microsoft Agent Framework; project: Pydantic AI; library: Durable Task Go SDK; concept: disaster recovery; concept: dispatch-rate queue; file: raw/2026-11-23-rss-what-s-new-in-azure-functions-durable-task-scheduler-durable-agents-di.md.

### Claims and evidence

- The roundup distinguishes MAF Durable Extension GA, LangGraph public preview and Pydantic AI durability support. Native cross-region disaster recovery and named task queues are public previews; private endpoints are GA on Consumption and Dedicated, while customer-managed keys are GA only on Dedicated. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-what-s-new-in-azure-functions-durable-task-scheduler-durable-agents-di.md)
- Task queues pace work-item delivery within a task hub, not all downstream calls or total spend. Disaster recovery resumes replicated state after secondary promotion; the capture gives no measured RPO/RTO or exactly-once external-effect guarantee. The Go SDK is preview, needs Go 1.25+ and currently supports only DTS as runtime. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-what-s-new-in-azure-functions-durable-task-scheduler-durable-agents-di.md)

### Explicit relationships

Scheduler security features depend-on SKU and network/key configuration; recovery depends-on replicated state and application idempotency. See [[azure-agent-automation-and-identity]] and [[distributed-systems-patterns]].

### Decision and quality notes

Correlated first-party roundup, not independent confirmation of the framework-specific guides. Earlier MAF GA and Pydantic histories remain accurate; no broad all-capabilities-GA promotion. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which SKU/region/package rehearsal verifies private-only access, key rotation, queue-rate limits, replication lag and safe secondary promotion with duplicate effects controlled? See [[indexes/gaps]].


## 2026-11-25: DocumentExtractionClient previews a common structured extraction boundary

### Typed entities

library: Microsoft.Extensions.DocumentExtraction; library: DocumentExtractionClient; library: Microsoft.Extensions.DataIngestion; concept: source region; concept: nested document tree. file: raw/2026-11-24-rss-introducing-documentextractionclient-preview-extract-documents-in-net.md.

### Claims and evidence

- Microsoft introduces preview DocumentExtractionClient with ExtractAsync returning an ExtractionDocument tree of sections, text, tables, images and source locations. Starter providers include in-process PdfPig, vision through IChatClient, Azure Content Understanding, Document Intelligence and Mistral OCR; capabilities and document egress differ by provider. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-introducing-documentextractionclient-preview-extract-documents-in-net.md)
- Nested content needs EnumerateContent rather than a shallow two-level loop. The sample preserves table cell spans and provenance, adds logging/fallback middleware, and maps extraction into DataIngestion through a sample reader; built-in seamless composition is future work. Scanned-PDF fallback buffers and rewinds input before OCR. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-introducing-documentextractionclient-preview-extract-documents-in-net.md)

### Explicit relationships

Extraction uses provider-specific parsers behind a shared client; RAG quality depends-on preserved hierarchy, tables and source coordinates. See [[agentic-retrieval-and-search]] and [[llm-wiki-and-knowledge-formats]].

### Decision and quality notes

Preview SDK/tutorial; provider timings are author-machine observations, not comparative guarantees. Capture contains an existing redaction marker in a code argument, so the pasted sample is not treated as runnable code. No package or ingestion runtime changed. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which pinned extraction providers correctly handle nested sections, merged tables, scans, source regions, bounded buffering and permitted document egress on representative private-safe fixtures? See [[indexes/gaps]].


## 2026-11-25: Llama on Windows exposes local models through an OpenAI-compatible client boundary

### Typed entities

project: Llama on Windows; library: llama.cpp; library: Microsoft.Extensions.AI; library: IChatClient; concept: local inference. file: raw/2026-11-24-rss-run-local-models-in-your-net-apps-with-llama-on-windows.md.

### Claims and evidence

- The .NET tutorial describes a Windows 11 tray application built on .NET 10/WinUI 3 and llama.cpp, with models in the Hugging Face cache and hardware/context fit indicators. It manages model loading and idle unloading; the sample calls its localhost OpenAI-compatible model/chat endpoints through IChatClient. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-run-local-models-in-your-net-apps-with-llama-on-windows.md)
- The .NET 11 file-based sample combines streaming and function invocation; tool support depends on the chosen model. An OpenAI-format client does not imply requests go to OpenAI when explicitly pointed at the local endpoint, and an SDK placeholder credential is not provider authentication. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-run-local-models-in-your-net-apps-with-llama-on-windows.md)

### Explicit relationships

Llama uses llama.cpp for local inference; tool execution depends-on model support and application authorization. See [[edge-ai-and-ai-infrastructure-2026]] and [[ai-coding-agent-security]].

### Decision and quality notes

First-party tutorial with machine-specific examples; no installation, download, local endpoint exposure or model execution. Local prompts do not establish whole-application privacy for arbitrary tools, telemetry or future provider routing. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which Windows/model fixture verifies memory/context fit, endpoint binding, offline behavior, streaming, idle unload and restricted tool calls without exposing machine metadata? See [[indexes/gaps]].


## 2026-12-02: A bounded decision agent preserves provider evidence without invented rationale

### Typed entities

project: Microsoft-Decision-1.1; library: Microsoft Agent Framework; library: ElBruno.AI.Decisions.Foundry; concept: native decision endpoint; concept: typed routing result; file: raw/2026-12-02-rss-build-a-net-decision-agent-with-microsoft-agent-framework-and-foundry.md.

### Claims and evidence

- The sample wraps one choice decision in AIAgent and returns typed JSON through the Responses protocol. The native model endpoint uses the resource root, separately from the hosting project endpoint. Confidence, option probabilities, nullable usage and deterministic explanatory text remain distinct; structured output does not guarantee correct routing. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-build-a-net-decision-agent-with-microsoft-agent-framework-and-foundry.md)
- The agent accepts one non-empty user text ticket up to 64 KiB and rejects history or other content. The article identifies its decision client as a community package, MEAI support as proposals, and the pinned hosting package as preview. Local testing uses Decision-1.1, while hosted screenshots show the older Decision-1 prototype. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-build-a-net-decision-agent-with-microsoft-agent-framework-and-foundry.md)
  - superseded-by: [[microsoft-dotnet-ai-stack#Handling partial answers in IDecisionClient]] · 2026-12-16T09:05:43-05:00. The December 15 package announcement supersedes the proposal status recorded on November 18. The earlier sample still uses the community client and its own ChooseAsync method.
- Caller invocation rights and runtime downstream inference rights are separate. A local unauthenticated host needs confinement; completed application JSON matters beyond HTTP 200, and disabling message telemetry alone does not prove no storage. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-build-a-net-decision-agent-with-microsoft-agent-framework-and-foundry.md)

### Explicit relationships

Decision hosting uses Responses while inference uses a native decision contract; safe action depends-on application validation and human confirmation. See [[azure-agent-automation-and-identity]].

### Decision and quality notes

First-party tutorial using community/preview components. No packages installed, model invoked or hosted deployment accepted. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which pinned synthetic routing fixture verifies input rejection, calibration/abstention, null-versus-zero usage, downstream authorization and completed hosted Decision-1.1 results? See [[indexes/gaps]].


## 2026-12-02: Durable agent completion evidence is separate from evictable conversation history

### Typed entities

project: Microsoft Agent Framework Durable Extension; project: Durable Task Scheduler; concept: completion receipt; concept: terminal result; concept: history owner; concept: two-phase upgrade; file: raw/2026-12-02-web-engineering-durable-ai-agents-for-production-design-decisions-behind-t.md.

### Claims and evidence

- The GA architecture account separates Schema 2.0.0 completionReceipts, short-lived terminalResults, sealed historyBinding and serialized session continuation from conversationHistory. A retained receipt prevents completed correlation IDs from rerunning after transcript/result pruning; a tool effect before durable completion still requires its own idempotency/reconciliation. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-web-engineering-durable-ai-agents-for-production-design-decisions-behind-t.md)
- One sealed history owner avoids duplicate transcripts and fails closed if ownership/provider continuation changes. Context compaction, entity-storage retention and idle entity TTL are different controls. Auto retention measures escaped UTF-8 state size with default 85%/70% watermarks and protects complete tool exchange groups plus control state; protected state can still exhaust the budget. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-web-engineering-durable-ai-agents-for-production-design-decisions-behind-t.md)
- Two-phase DTS migration routes versioned entity names through work-item filters while old workers drain, then explicitly enables legacy processing. A session ID for an external on-disk runtime does not by itself move that backing state to another host; migration, authorization and shared storage remain deployment concerns. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-web-engineering-durable-ai-agents-for-production-design-decisions-behind-t.md)

### Source interpretation resolution

Preserved source framing (paraphrased): The architecture account calls completion receipts permanent and says a completed correlation ID can never execute again.

superseded-by: [qualified interpretation](#resolution-2026-12-02-durable-receipt-lifetime); timestamp: 2026-12-02T09:06:26-05:00; reason: The more specific constraints in the same source narrow the broader wording.

<a id="resolution-2026-12-02-durable-receipt-lifetime"></a>

Selected interpretation: The same account explicitly says idle TTL deletes the entire entity. Select the guarantee scoped to retained entity/control state and transcript/result pruning; it does not prove deduplication after entity deletion/recreation or exactly-once external effects. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-web-engineering-durable-ai-agents-for-production-design-decisions-behind-t.md)

### Explicit relationships

Duplicate suppression depends-on retained completion evidence; context eviction uses a separate retention policy; rolling upgrades depend-on versioned routing. See [[distributed-systems-patterns]] and [[agent-context-management-and-session-continuity]].

### Decision and quality notes

First-party design description consistent with earlier GA roundups, not independent verification. No package/runtime or task hub changed; sample approval text is not proof of authenticated approval events. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which fault/upgrade suite verifies lost acknowledgements, result expiry, entity deletion, protected-state exhaustion, external-session storage and v1/v2 queue isolation? See [[indexes/gaps]].

## Who can see a semantic search hit

The Jellyfin sample uses one query vector to search item metadata and page chunks. It keeps the strongest hit per item. The service can return a page and snippet without knowing the caller. The plugin asks Jellyfin to resolve each ID as the current user before showing it, and the Jellyfin result opens the book at item level. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-rss-add-semantic-search-to-jellyfin-with-the-net-ai-stack.md)

Entities: Jellyfin 12 (project), Qdrant (project), page provenance (concept).

Keep the service behind a trusted boundary. A page reference helps trace a hit but confers no access rights.

## When a model scales down before becoming ready

Microsoft’s sample uses separate vLLM servers for chat and vision on a GPU and embeddings on a CPU. In Azure Container Apps, a five-minute idle cooldown expired during model startup. The cooldown runs from the last request, so a longer startup probe alone could not keep the replica alive. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-dotnet-vllm-aspire.md)

Entities: vLLM and Aspire (projects), Microsoft.Extensions.AI (library), startup probe (concept).

Compare cold-start duration with cooldown and client retry budgets before choosing a minimum replica count. The sample’s 15-minute setting can still expire during a slow download.

The preview API and two samples use DocumentExtractionClient to separate PDF reading from downstream ingestion. Jellyfin routes sparse pages to vision, while the vLLM sample renders each page. The shared abstraction permits both strategies. It supplies no common accuracy or latency guarantee. confidence: 3 sources, last-confirmed 2026-12-15 (Microsoft publications, related examples). [Preview](../raw/2026-11-24-rss-introducing-documentextractionclient-preview-extract-documents-in-net.md) · [Jellyfin](../raw/2026-12-07-rss-add-semantic-search-to-jellyfin-with-the-net-ai-stack.md) · [vLLM](../raw/2026-12-15-rss-dotnet-vllm-aspire.md)

## Handling partial answers in IDecisionClient

Microsoft’s December 15 announcement introduces the experimental `IDecisionClient` in the 11.1.0 package family. `GetDecisionAsync` uses predefined binary, choice or ordered questions. A typed call throws `DecisionUnansweredException` when a required answer is missing. The untyped response can retain other answers alongside `UnansweredDecisionAnswer` entries. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-dotnet-idecisionclient.md)

Entities: Microsoft.Extensions.AI.Abstractions (library), IDecisionClient (concept), escalation policy (decision).

Route missing decisions explicitly. Never let a refusal become a zero score. Keep original input available to the classifier because a chat tool can paraphrase it. Account for the selector call separately when measuring routing cost.

Three accounts describe the same pattern for closed choices. Supply the allowed labels up front and retain their probabilities so the application can decide when to escalate. Validate thresholds on labeled cases before automating a decision. The shared pattern gives no assurance of comparable calibration across models. confidence: 3 sources, last-confirmed 2026-12-16 (two Microsoft examples and a Thoughtworks experiment). [Document classification](../raw/2026-10-26-rss-evaluating-decision-models-for-document-categorization.md) · [Foundry agent](../raw/2026-12-02-rss-build-a-net-decision-agent-with-microsoft-agent-framework-and-foundry.md) · [Decision client](../raw/2026-12-16-rss-dotnet-idecisionclient.md)

See [[agent-evaluation-and-benchmarks#2026-10-23: Decision-model thresholds and probability calibration require separate validation|threshold testing]].

## Reviewing an Aspire configuration source

Aspire 17 uses a Git-hosted configuration file to offer templates, integration feeds and agent skills during project setup. After acceptance, the app saves feed and skill settings locally. Built-in feeds remain enabled by default. The selected agent fetches skills through its own plugin system. Declining records an app-specific choice.

Entities: Aspire 17 (project), aspire.config.json (file), source acceptance (decision).

Review the repositories, package feeds and plugins behind the file. Try acceptance, refusal and refresh in disposable apps. Isolate the refresh diff because `aspire update --use-config-source` also performs ordinary project updates. See [[ai-coding-agent-security]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-aspire-configuration-sources.md)

## Migrating copied Aspire skills

Aspire 17 registers `aspire@aspire-skills` for Claude Code and GitHub Copilot. OpenCode uses a catalog URL. Each agent fetches updates independently of the CLI. Project scope is the default. A disabled plugin or a conflicting marketplace can prevent registration.

Entities: Aspire CLI (project), aspire.config.json (file), plugin source (decision).

Compare local edits with the upstream skills before accepting cleanup. Confirm that each selected agent can load its skills at the chosen scope. Review the repository and revision of each custom source in `skillSources` because a plugin can execute code. See [[microsoft-dotnet-ai-stack#Reviewing an Aspire configuration source]].

confidence: 1 source, last-confirmed 2026-12-20 (archived capture). [Source](../raw/2026-12-20-rss-aspire-agent-skills-plugin.md)

Earlier claim · Before 17, `aspire agent init` copied bundled skills into the repository. The [December 18 summary](#reviewing-an-aspire-configuration-source) describes skill delivery through a plugin system in 17.

> superseded-by: [Detailed evidence](../raw/2026-12-20-rss-aspire-agent-skills-plugin.md) · 2026-12-20T09:05:30-05:00 · Microsoft’s detailed 17.0 announcement supersedes the copy workflow and narrows the [general description](../raw/2026-12-18-rss-aspire-configuration-sources.md) for OpenCode, which uses a catalog.

## Checking approval before a tool runs in .NET 11

Microsoft describes stable approval support in .NET 11. A wrapped function uses `ApprovalRequiredAIFunction` to return a `ToolApprovalRequestContent` before execution. The caller responds through `CreateResponse`. The application configures `ApprovalMode` separately on `HostedMcpServerTool`. An approval request can indicate whether human confirmation is required. The release moves Semantic Kernel vector connectors to `CommunityToolkit.VectorData.*` and removes experimental tool reduction. Check the replacement package and namespace for each provider.

Entities: Microsoft.Extensions.AI (library), hosted MCP (concept), tool authorization (decision).

Test a denial on each path and observe the downstream effect. Keep server authorization independent of UI confirmation. The release also marks routing and failover as experimental. Ordered failover stops once output starts, and an invalid evaluation score fails the metric. Check those failure cases separately.

confidence: 1 source, last-confirmed 2026-12-23 (Microsoft release overview). [Source](../raw/2026-12-23-rss-dotnet-11-ai-tool-approvals.md)

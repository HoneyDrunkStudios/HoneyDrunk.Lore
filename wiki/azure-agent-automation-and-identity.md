# Azure Agent Automation and Identity

## Decision-useful summary
Azure's May 2026 agent/developer tooling signal is that agent automation is moving into `azd` and Azure templates, but production use hinges on non-interactive reliability, preflight checks, layered infrastructure, and explicit token-based authorization. For HoneyDrunk, `azd` is useful as an agent-operable deployment surface only when prompts are eliminated, environment scope is explicit, and agent/API access is mediated by short-lived, least-privilege credentials. [sources: raw/2026-05-09-rss-azure-blog-azure-developer-cli-azd-april-2026.md; raw/2026-05-09-rss-azure-blog-least-privilege-ai-agents-a-new-azd-template-from-curity-an.md]

## Claims
- Azure Developer CLI April 2026 releases added multi-language hooks for Python, JavaScript, TypeScript, and .NET, with automatic dependency/runtime handling and executor-specific hook configuration in `azure.yaml`. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-azure-developer-cli-azd-april-2026.md]
- `azd provision` added AI model quota preflight checks that inspect Bicep snapshots for Azure Cognitive Services model deployments and warn before provisioning when quota or model-name problems are detected. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-azure-developer-cli-azd-april-2026.md]
- `azd` standardized `--no-prompt` behavior, added a global `--non-interactive` alias plus `AZD_NON_INTERACTIVE`, and now returns structured failures when required inputs cannot be resolved automatically, which is important for CI/CD and AI-agent operation. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-azure-developer-cli-azd-april-2026.md]
- `azd update` graduated to public preview and now verifies Windows MSI code signing against the expected publisher, closing a tampered/substituted MSI update path. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-azure-developer-cli-azd-april-2026.md]
- The April 2026 `azd` security fixes included an environment-selection leak fix for extension subprocesses where extension commands could receive secrets/configuration from the wrong `azd` environment. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-azure-developer-cli-azd-april-2026.md]
- The Curity/Microsoft `azd` AI agent template deploys a C# Microsoft Foundry backend agent, MCP portfolio API server, Curity Identity Server, Entra ID authentication, internal/external gateways, audit logging, and Azure infrastructure through Bicep. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-least-privilege-ai-agents-a-new-azd-template-from-curity-an.md]
- The Curity/Microsoft pattern uses token exchange to give agents short-lived OAuth 2.0 access tokens with narrow scope, user attributes such as `customer_id`/`region`, `client_type=ai-agent`, `agent_id`, and an MCP-server audience so APIs can filter data independently of model behavior. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-least-privilege-ai-agents-a-new-azd-template-from-curity-an.md]
- The Curity/Microsoft template separates authentication from authorization: Entra ID handles user sign-in/identity storage, while Curity issues short-lived internal JWTs designed for API authorization and agent delegation. confidence: 1 source, last-confirmed 2026-05-09. [source: raw/2026-05-09-rss-azure-blog-least-privilege-ai-agents-a-new-azd-template-from-curity-an.md]

## Typed entities
- project/tool: Azure Developer CLI (`azd`)
- feature: multi-language `azd` hooks
- feature: `azd` AI model quota preflight
- feature: `AZD_NON_INTERACTIVE`
- feature: `azd` extension framework custom provisioning providers
- project/template: `curityio/azd-ai-autonomous-agent`
- product/service: Curity Identity Server
- product/service: Microsoft Entra ID
- product/service: Microsoft Foundry
- protocol: OAuth 2.0 token exchange
- protocol/tooling: Model Context Protocol
- concept: least-privilege AI agents
- concept: short-lived delegated access tokens
- file: raw/2026-05-09-rss-azure-blog-azure-developer-cli-azd-april-2026.md
- file: raw/2026-05-09-rss-azure-blog-least-privilege-ai-agents-a-new-azd-template-from-curity-an.md

## Explicit relationships
- Azure Developer CLI uses `azure.yaml` hooks to execute deployment lifecycle automation.
- Azure Developer CLI uses Bicep snapshots to preflight AI model quota before provisioning.
- Azure Developer CLI `--non-interactive` supersedes ad-hoc prompt handling for CI/CD and AI-agent runs.
- `azd` extension subprocesses depend-on correct `-e/--environment` propagation to avoid cross-environment secret/config leakage.
- Curity Identity Server works alongside Microsoft Entra ID rather than replacing it.
- The Curity/Microsoft template uses token exchange to narrow user credentials into short-lived agent/API tokens.
- Internal and external API gateways enforce token exchange, audit logging, and coarse rules between users, agents, and MCP servers.
- Least-privilege AI agents depend-on API-side authorization rules that do not trust the model to behave perfectly.
- [[AI Agent Harnesses]] depends-on non-interactive, auditable deployment/runtime surfaces such as `azd` when agents operate infrastructure.
- [[Microsoft .NET AI Stack]] uses Microsoft Foundry, MCP, and Microsoft Agent Framework as composable agent infrastructure.

## HoneyDrunk implications
- Treat `azd` as a viable agent-facing deployment primitive only after every path runs with `--non-interactive`/`AZD_NON_INTERACTIVE` and structured failure handling.
- For any Grid/Lore agent that touches customer or private data, design authorization in tokens/API filters, not prompts.
- Prefer layered infrastructure templates where external surfaces are minimized and internal gateways produce audit logs.
- If using `azd auth token`, remember the default raw-token output is sensitive; do not capture it into logs or wiki content.

## Confidence and quality notes
- Quality posture: decision-usable for Azure agent deployment and authorization architecture scouting.
- Weak spots: both sources are vendor-authored; validate template maturity, cost, and region/model availability locally before adoption.
- Privacy filter: example token values from the public blog were summarized by field names and purpose only; no reusable token or private user data was copied.

## 2026-05-30 compile additions

### Claims
- Azure Container Apps dynamic sessions can create a shell session pool with a platform-managed MCP server enabled through `Microsoft.App/sessionPools` preview API settings, avoiding custom MCP server deployment for basic remote shell tools. confidence: 1 Microsoft Learn source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-tutorial-use-mcp-with-dynamic-sessions-shell.md]
- The dynamic-session MCP shell tutorial exposes `launchShell` and `runShellCommandInRemoteEnvironment`, with sessions destroyed after a configurable inactivity cooldown in the sample ARM template. confidence: 1 Microsoft Learn source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-tutorial-use-mcp-with-dynamic-sessions-shell.md]
- The platform-managed MCP server uses API-key authentication through the `x-ms-apikey` header rather than standard bearer-token session-pool management APIs; Microsoft warns not to commit this key. confidence: 1 Microsoft Learn source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-tutorial-use-mcp-with-dynamic-sessions-shell.md]
- The tutorial's API version and `mcpServerSettings` properties are preview and subject to change, so production architecture should not depend on stable behavior yet. confidence: 1 Microsoft Learn source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-tutorial-use-mcp-with-dynamic-sessions-shell.md]

### Typed entities
- Azure resource type: `Microsoft.App/sessionPools`
- API version: `2025-02-02-preview`
- property: `mcpServerSettings.isMCPServerEnabled`
- property: `containerType: Shell`
- tool: `launchShell`
- tool: `runShellCommandInRemoteEnvironment`
- auth header: `x-ms-apikey`
- client: GitHub Copilot Chat in VS Code

### Explicit relationships
- Azure dynamic sessions use platform-managed MCP to connect agent clients to ephemeral shell environments.
- Session-pool API keys depend-on secret storage and should not be committed to project MCP config.
- Preview dynamic-session MCP complements, but does not supersede, least-privilege identity patterns for production cloud automation.

### HoneyDrunk implications
- Dynamic shell sessions are a useful candidate for disposable agent compute, but HoneyDrunk must validate egress policy, secrets handling, audit logs, costs, region support, and preview churn.
- Treat remote shell MCP tools as high-risk even when ephemeral; require scoped environments and explicit operator intent.

## 2026-05-31 compile additions

### Claims
- Azure Developer CLI hooks now support Python, JavaScript, TypeScript, and .NET in addition to Bash and PowerShell; `azd` infers hook language from file extension or an explicit `kind` field in `azure.yaml`. confidence: 1 Microsoft Azure blog source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-azure-blog-write-azd-hooks-in-python-javascript-typescript-or-net.md]
- Python hooks use nearby `requirements.txt` or `pyproject.toml` files, with `azd` creating a virtual environment and installing dependencies before running the script. confidence: 1 Microsoft Azure blog source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-azure-blog-write-azd-hooks-in-python-javascript-typescript-or-net.md]
- JavaScript/TypeScript hooks use nearby `package.json`; TypeScript runs through `npx tsx` without a compile step, and hook config can select package managers such as npm, pnpm, or yarn. confidence: 1 Microsoft Azure blog source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-azure-blog-write-azd-hooks-in-python-javascript-typescript-or-net.md]
- .NET hooks support project mode with restore/build when a project file exists, and single-file `.cs` execution through .NET 10+ script support; hook config can set build configuration and target framework. confidence: 1 Microsoft Azure blog source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-azure-blog-write-azd-hooks-in-python-javascript-typescript-or-net.md]

### Typed entities
- file: `azure.yaml`
- hook language: Python
- hook language: JavaScript
- hook language: TypeScript
- hook language: .NET / C# / F# / VB.NET
- config field: `kind`
- config field: `dir`
- config field: `packageManager`
- config field: `virtualEnvName`
- config field: `framework`
- dependency file: `requirements.txt`
- dependency file: `pyproject.toml`
- dependency file: `package.json`
- runtime tool: `tsx`

### Explicit relationships
- `azd` hooks use language inference and executor-specific config to make deployment lifecycle automation project-language-native.
- Multi-language hooks supersede shell-only hook assumptions for teams whose deployment logic already lives in Python, TypeScript, or .NET.
- Hook dependency installation depends-on nearby project files and can change deploy reproducibility if versions are not pinned.

### HoneyDrunk implications
- For agent-run Azure deployments, prefer hook languages already used by the repo, but pin dependencies and make hooks deterministic under `AZD_NON_INTERACTIVE`.
- Audit hooks as executable deployment code: they can seed data, migrate schemas, create resources, and leak secrets if logging is careless.

## 2026-06-01 compile additions

### Claims
- Azure Container Apps dynamic sessions expose isolated session contexts through a session-pool management endpoint; callers pass a required `identifier` query parameter and Azure allocates a new session automatically when that identifier does not yet exist. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-use-dynamic-sessions-in-azure-container-apps.md]
- Session-pool management API calls require Microsoft Entra authentication and the `Azure ContainerApps Session Executor` role; Microsoft warns that end users should not receive the tokens used to create and access sessions. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-use-dynamic-sessions-in-azure-container-apps.md]
- Dynamic sessions are intended for untrusted code/app isolation, but anything inside one session, including files and environment variables, is accessible to users of that session; secure, unpredictable identifiers and tenant/user access checks are required. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-use-dynamic-sessions-in-azure-container-apps.md]
- The Secure MCP on Container Apps source clarifies that dynamic-session MCP uses API-key auth at the session-pool level, while standalone Container Apps MCP servers should use Microsoft Entra bearer-token auth and app-owned authorization. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-secure-mcp-servers-on-azure-container-apps.md]

### Typed entities
- Azure feature: Container Apps dynamic sessions
- Azure resource: session pool
- role: Azure ContainerApps Session Executor
- query parameter: `identifier`
- auth mechanism: Microsoft Entra token
- auth mechanism: dynamic-session MCP API key
- control: `sessionNetworkConfiguration.status`
- control: `coolDownPeriodInSeconds`
- service: Azure Monitor / Log Analytics

### Explicit relationships
- Dynamic sessions use session identifiers to route requests to isolated execution contexts.
- Session identifiers depend-on entropy and tenant authorization because predictable identifiers can cross user/session boundaries.
- Managed identity can give sessions access to Entra-protected resources, so identity scope must match the session's blast radius.
- Platform-managed MCP auth does not supersede Entra-based management API auth; they are separate surfaces.

### HoneyDrunk implications
- Before using Azure dynamic sessions for agent compute, define token custody, session ID generation, per-user authorization, egress posture, log retention, cooldown, and managed-identity scope.
- Use dynamic sessions as disposable execution contexts, not as a place to hold durable secrets or cross-tenant state.

## 2026-06-02 compile additions

### Claims
- Microsoft Tech Community's OpenClaw-on-AKS guide recommends a dedicated AKS node pool with `--workload-runtime KataMshvVmIsolation`, `runtimeClassName: kata-vm-isolation`, nested-virtualization-capable VM sizes, Azure Files NFS persistent storage, and Application Gateway for Containers for ingress. confidence: 1 Microsoft community source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-microsoft-tech-community-hardening-openclaw-on-aks-mitigating-containe.md]
- The same guide frames Kata microVM isolation as defense-in-depth for OpenClaw-style agent workloads: containers still look like OCI/Kubernetes workloads, but each pod sandbox gets a VM boundary that reduces shared-kernel escape blast radius. confidence: 1 Microsoft community source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-microsoft-tech-community-hardening-openclaw-on-aks-mitigating-containe.md]
- ACR Artifact Cache is a pull-through proxy, not a redirect: clients pull from downstream ACR, ACR streams from upstream when uncached, and an asynchronous background job stores artifacts locally for later cache hits. confidence: 1 Microsoft Tech Community source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-microsoft-tech-community-how-acr-artifact-cache-handles-multi-arch-ima.md]
- For a multi-architecture image, ACR Artifact Cache copies the manifest list and only the platform-specific manifest that was pulled; other platform manifests are not copied until someone pulls that platform. confidence: 1 Microsoft Tech Community source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-microsoft-tech-community-how-acr-artifact-cache-handles-multi-arch-ima.md]
- ACR push webhooks fire when artifact-cache asynchronous copy completes; a single-platform pull of a multi-arch image can produce three push events: tagged manifest list, untagged manifest list, and the platform manifest. Layer/blob copies do not produce push webhooks. confidence: 1 Microsoft Tech Community source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-microsoft-tech-community-how-acr-artifact-cache-handles-multi-arch-ima.md]

### Typed entities
- platform: Azure Kubernetes Service / AKS
- runtime: KataMshvVmIsolation
- runtime class: `kata-vm-isolation`
- ingress: Application Gateway for Containers
- storage: Azure Files NFS
- service: Azure Container Registry / ACR
- feature: ACR Artifact Cache
- artifact: manifest list / OCI image index
- artifact: platform manifest
- event: ACR push webhook

### Explicit relationships
- OpenClaw on AKS uses Kata node pools to isolate agent pods behind a microVM boundary.
- Kata runtime selection depends-on AKS node-pool runtime and compatible VM sizes.
- ACR Artifact Cache uses asynchronous local copy after proxying the first pull.
- Multi-arch cache completeness depends-on which platforms have actually been pulled.
- ACR webhooks can signal artifact-cache materialization for manifests but not layer/blob copying.

### HoneyDrunk implications
- If using AKS for OpenClaw, validate Kata support, node SKU availability, persistent workspace behavior, ingress auth, and per-pod egress before trusting the design.
- Do not assume one amd64 cache warm-up populates arm64 images; warm each required platform explicitly.
- Use ACR push webhooks as cache-readiness evidence carefully: count manifest-list/platform events and avoid treating blob/layer absence as a failed cache.

### Quality notes
- Microsoft Tech Community posts are useful implementation references but may include duplicated page scaffolding in raw; promoted facts came from article body/key-takeaway sections only.

## 2026-06-03 compile additions

### Claims
- `azure-functions-skills` public preview installs Azure Functions-focused skills, `functions-copilot` agent definition, MCP configuration, hooks, and repo instruction files, splitting user-scope plugin install from workspace-scoped artifacts by default. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-azure-blog-introducing-azure-functions-skills-an-ai-era-workspace-for-.md]
- The Azure Functions skills steer agents toward managed identity, Key Vault references, Flex Consumption, current binding/concurrency patterns, Azure MCP template service scaffolding, and deployment validation rather than hardcoded keys or stale programming models. confidence: 1 Microsoft source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-azure-blog-introducing-azure-functions-skills-an-ai-era-workspace-for-.md]
- The `azure-functions-agents` skill targets the Azure Functions serverless agents runtime, Microsoft Foundry, Connector Namespaces, remote MCP servers, and Azure Container Apps dynamic sessions for code execution or web browsing. confidence: 1 Microsoft source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-azure-blog-introducing-azure-functions-skills-an-ai-era-workspace-for-.md]
- Azure Cosmos DB MCP Toolkit v1.1.2 GA adds Foundry integration, Entra/RBAC/managed-identity posture, multi-provider embeddings, startup validation, and structured role-denied responses for agent/database access. confidence: 1 Microsoft Azure Cosmos DB Blog source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-azure-cosmos-db-blog-azure-cosmos-db-mcp-toolkit-is-now-generally-avai.md]

### Typed entities
- package/plugin: `@azure/functions-skills`
- plugin: `azure-functions-skills`
- agent definition: `functions-copilot`
- skill: `azure-functions-agents`
- service/runtime: Azure Functions serverless agents runtime
- service: Azure MCP template service
- service: Azure Cosmos DB MCP Toolkit
- version: Azure Cosmos DB MCP Toolkit v1.1.2
- platform: Microsoft Foundry
- control: managed identity
- control: Key Vault references
- plan: Flex Consumption

### Explicit relationships
- Azure Functions skills use workspace-scoped artifacts to make agent behavior repository-specific while keeping reusable skills discoverable at user scope.
- Managed identity and Key Vault references supersede hardcoded connection strings for agent-generated Azure Functions code.
- Azure Functions agent workflows can depend-on Foundry, Connector Namespaces, remote MCP servers, and dynamic sessions; each adds a separate auth/audit boundary.
- Cosmos DB MCP Toolkit uses Azure identity/RBAC to expose database tools to agents through MCP.

### HoneyDrunk implications
- If HoneyDrunk builds Azure Functions with agents, install skills into a test repo first and inspect generated MCP/hook/instruction artifacts before committing them as standard.
- Treat Azure Functions `doctor` as a pre-deploy gate candidate, but keep `--deep` semantic checks away from untrusted PRs.
- Do not expose Cosmos DB MCP tools to agents without scoped managed identities, read/write tool separation, and audit logs; database tool convenience increases data-exposure blast radius.

### Quality notes
- Azure Functions skills are public preview; Cosmos DB MCP Toolkit is GA. Validate current package behavior, generated files, and role assignments locally before production use.

## 2026-06-04 compile additions

### Claims
- Microsoft Foundry Build 2026 positions hosted agents as a managed runtime for framework-agnostic production agents, including session sandboxing, durable state/file access, long-running agents, routines, and deployment into Microsoft Teams / Microsoft 365 Copilot. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-and-run-agents-at-scale-with-microsoft-fo.md]
- Foundry autopilot agents are described as independently acting agents with Entra Agent ID, email address, Microsoft Teams presence, org-chart placement, attribution, auditability, and governance through Agent 365. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-and-run-agents-at-scale-with-microsoft-fo.md]
- Azure Cosmos DB's 2026 Build release makes several agent/data capabilities GA or preview: MCP Toolkit GA, Agent Kit GA, Agent Memory Toolkit public preview, Semantic Reranking public preview, Linux Emulator GA, GSIs GA, Per-Partition Automatic Failover GA, Distributed Transactions preview, and Azure Backup preview. confidence: 1 Microsoft Azure Cosmos DB source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-azure-cosmos-db-blog-announced-at-ms-build-2026-azure-cosmos-db-mcp-to.md]
  - superseded-by: [[cloud-data-platforms-and-analytics#Separating retrieval scores from semantic ranking]] · 2026-12-26T09:04:38-05:00 · The November 17 release announcement supersedes the June preview designation for semantic reranking alone. The other Build statuses remain dated history. confidence: 1 source, last-confirmed 2026-12-26. [November announcement](../raw/2026-12-26-rss-cosmos-db-reranking-bm25-scores.md)
- Per-Partition Automatic Failover lets Cosmos DB fail over only affected partitions during regional disruption, while unaffected partitions continue operating; this strengthens Cosmos DB as agent memory/retrieval infrastructure for mission-critical workloads. confidence: 1 Microsoft Azure Cosmos DB source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-azure-cosmos-db-blog-announced-at-ms-build-2026-azure-cosmos-db-mcp-to.md]

### Typed entities
- service: Foundry Agent Service
- product: Microsoft Teams
- product: Microsoft 365 Copilot
- identity: Entra Agent ID
- product/control plane: Agent 365
- service: Azure Cosmos DB
- feature: Agent Memory Toolkit
- feature: Per-Partition Automatic Failover
- feature: Distributed Transactions
- feature: Azure Backup for Azure Cosmos DB
- feature: Azure Cosmos DB Linux Emulator

### Explicit relationships
- Hosted agents depend-on identity, sandboxing, durable state, audit, and distribution policy when they leave local development.
- Autopilot agents use Entra Agent ID and Microsoft 365 presence as accountable enterprise actors.
- Cosmos DB agent memory depends-on database resilience, backup, partition strategy, and retrieval relevance, not only vector search.
- Per-Partition Automatic Failover complements multi-region agent applications by reducing blast radius during regional disruption.

### HoneyDrunk implications
- If HoneyDrunk exposes agents in Teams/M365, treat agent identity as an audited enterprise principal with separate permissions from the human operator.
- For Cosmos-backed agent memory, define partition keys, GSI strategy, backup/restore posture, and failover requirements before storing durable agent state.
- Validate Build 2026 preview features locally before depending on them for production agent memory or data planes.

## 2026-06-05 compile additions

### Claims
- Foundry IQ knowledge bases are generally available as a production knowledge layer with stable APIs, SLA coverage, compliance certifications, output/activity logs, minimal retrieval reasoning effort, and a Foundry IQ MCP server for MCP-compatible hosts. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-foundry-iq-build-smarter-agents-faster-with-unified-knowledge-and-server.md]
- Foundry IQ Serverless Developer tier is in public preview with scale-to-zero pricing, Compute Unit metering, and preview limits such as 1 GB indexed storage per index and 30 indexes per service. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-foundry-iq-build-smarter-agents-faster-with-unified-knowledge-and-server.md]
- Foundry IQ preview sources can unify Work IQ, Fabric IQ, File Search, Azure SQL, and MCP sources into multi-source knowledge bases while respecting permission models; Web IQ adds external web/news/image/video/shopping grounding with zero data retention claims. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-foundry-iq-build-smarter-agents-faster-with-unified-knowledge-and-server.md]
- Microsoft Fabric Build 2026 announced Rayfin, an open-source SDK/CLI that lets developers and coding agents define data models, backend logic, and access policies in code and deploy an enterprise-grade application backend to Microsoft Fabric. confidence: 1 Microsoft Fabric source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-mic.md]
- Azure HorizonDB is in public preview as a managed PostgreSQL-compatible database for AI applications, with claimed zone resilience, 128 TB elastic storage, scale-out compute up to 3,072 vCores, vector search, AI model management, and direct Foundry/Fabric connectivity. confidence: 1 Microsoft source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-mic.md]
- Fabric IQ is generally available as a shared business-context layer, with graph in Fabric generally available and planning in Fabric expected later in June 2026; Ontologies are previewed in Foundry and Agent 365 as knowledge/tool surfaces. confidence: 1 Microsoft Fabric source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-mic.md]

### Typed entities
- product: Foundry IQ
- feature: Foundry IQ Serverless
- product: Work IQ
- product: Fabric IQ
- product: Web IQ
- product: Rayfin
- database: Azure HorizonDB
- service: Microsoft Fabric
- service: OneLake
- feature: Fabric graph
- feature: planning in Fabric
- concept: ontology
- product/control plane: Agent 365

### Explicit relationships
- Foundry IQ uses MCP to expose governed knowledge bases to non-Microsoft agent hosts.
- Foundry IQ Serverless uses scale-to-zero retrieval infrastructure for bursty agent workloads.
- Work IQ, Fabric IQ, File Search, Azure SQL, MCP, and Web IQ act as knowledge sources behind Foundry IQ retrieval.
- Rayfin uses code-defined backend/data/access policy to move agent-created applications from prototype to Fabric-hosted production backends.
- Fabric IQ ontologies and graph features give agents relationship-aware business context rather than raw table/document access alone.
- HorizonDB complements Cosmos DB and Fabric as an AI-application data plane option for PostgreSQL-compatible workloads.

### HoneyDrunk implications
- Treat Foundry IQ as a candidate managed retrieval/MCP layer only after validating tenant permissions, source indexing quality, trace/log export, cost, and local connector fit.
- If HoneyDrunk prototypes agent-created internal apps, Rayfin is a watchlist item for Fabric-backed apps, but lock-in and preview maturity need evaluation.
- Do not put durable agent memory or business context into Microsoft data planes until partitioning, backup, redaction, identity, and retrieval-eval policies are explicit.

### Quality notes
- Microsoft Build claims mix GA and preview features. The exact maturity, pricing, region availability, and admin controls should be verified before architectural commitment.

## 2026-06-07 compile additions

### Claims
- Azure Functions serverless agents quickstart deploys a Flex Consumption function app with Foundry resources, model deployment, storage, monitoring, Azure Container Apps dynamic session pool, and optional Connector Namespace / Microsoft 365 Outlook managed MCP server for email delivery. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-quickstart-build-serverless-agents-using-azure-functions.md]
- The serverless agents sample separates a chat/debug agent from a timer-triggered digest agent; email delivery requires a Microsoft 365 connector authorization, while the debug chat agent uses a function key and can use sandboxed Python and web browsing. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-quickstart-build-serverless-agents-using-azure-functions.md]
- Foundry Managed Compute is a preview model-hosting deployment type for open-source and custom models on dedicated GPU capacity, using Foundry model catalog entries, deployment templates, accelerator-family quota, private networking, Entra/RBAC, Azure Monitor metrics, and one Foundry endpoint/SDK surface. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-announcing-foundry-managed-compute-run-open-models-in-microsoft-foundr.md]
- Foundry Managed Compute routing includes concurrency-aware load balancing, prompt-prefix affinity for KV-cache reuse, and multi-turn session affinity with load bounds. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-announcing-foundry-managed-compute-run-open-models-in-microsoft-foundr.md]

### Typed entities
- service/runtime: Azure Functions serverless agents runtime
- plan: Flex Consumption
- service: Microsoft Foundry
- resource: Azure Container Apps dynamic session pool
- resource: Connector Namespace
- connector: Microsoft 365 Outlook
- service: Foundry Managed Compute
- accelerator families: A100, H100, MI300X
- control: prompt-prefix affinity
- control: multi-turn session affinity

### Explicit relationships
- Azure Functions serverless agents use managed identities and connector authorization to bind Functions-hosted agents to Foundry, dynamic sessions, and managed MCP connectors.
- Connector Namespace authorization complements function-app managed identity; both must be configured before email-capable agent tools work.
- Foundry Managed Compute complements pay-per-token and provisioned throughput by hosting open/custom models under the same Foundry governance surface.
- Prompt-prefix affinity depends-on repeated shared prompts, tool definitions, or RAG context to improve cache locality.

### HoneyDrunk implications
- If HoneyDrunk tests serverless agents, evaluate connector consent, function-key/debug exposure, dynamic-session egress/logging, and managed identity scope before any shared automation.
- Treat Foundry Managed Compute as an open-model hosting candidate only after comparing it with direct Azure VMs, DigitalOcean, local hosting, and existing provider APIs on cost, latency, auth, and rollback.

### Quality notes
- Both Microsoft sources are preview/product documentation. Verify region, quota, pricing, auth behavior, and current deployment-template availability before design commitments.

## 2026-06-10 compile additions: Foundry gateway and baseline chat architecture

### Source-backed claims
- Microsoft Foundry model endpoints are commonly consumed through HTTP APIs by clients or orchestrators such as Agent Framework, Semantic Kernel, LangChain, and Foundry Agent Service; direct access pushes retry, circuit breaking, failover, model selection, throttling, and telemetry into every client. Source: `raw/2026-06-10-web-microsoft-learn-access-foundry-models-and-other-language-models-through-a-gateway-azure.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft guidance presents a gateway/reverse-proxy layer as a way to centralize model-level authorization, API-key hiding, routing, failover, rate limits, logging, and policy. Source: `raw/2026-06-10-web-microsoft-learn-access-foundry-models-and-other-language-models-through-a-gateway-azure.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft's baseline Foundry chat architecture places the chat application in front of Foundry Agent Service as the access boundary, authenticates users with Microsoft Entra ID, and enforces per-user conversation and agent authorization in the application layer. Source: `raw/2026-06-10-web-microsoft-learn-baseline-microsoft-foundry-chat-reference-architecture-azure-architectur.md`. confidence: 1 source, last-confirmed 2026-06-10.
- The baseline notes that any principal with the Foundry User role on a project can interact with all agents in that project, so project RBAC alone is not sufficient for consumer-facing per-agent authorization. Source: `raw/2026-06-10-web-microsoft-learn-baseline-microsoft-foundry-chat-reference-architecture-azure-architectur.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Foundry Agent Service lacks built-in blue-green or canary agent deployment, so progressive rollout and failback require routing/API-gateway/application logic outside the managed service. Source: `raw/2026-06-10-web-microsoft-learn-baseline-microsoft-foundry-chat-reference-architecture-azure-architectur.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: Microsoft Foundry
- project: Foundry Agent Service
- project: Microsoft Entra ID
- project: Azure API Management
- concept: reverse proxy
- concept: project-level RBAC
- decision: Foundry app access-boundary pattern

### Explicit relationships
- Foundry direct model access depends-on every client implementing resilience and policy.
- Gateway access centralizes auth, routing, failover, telemetry, and throttling.
- Foundry project RBAC contradicts fine-grained per-agent consumer authorization requirements.
- Progressive agent rollout depends-on application or gateway routing outside Foundry Agent Service.

### HoneyDrunk implications
- If HoneyDrunk adopts Foundry agents, put user authorization, conversation scoping, rollout, and fallback in HoneyDrunk-owned app/gateway code.
- Avoid broad project credentials in clients or low-trust tools.
- Compare Foundry baseline complexity against lighter self-hosted agent patterns before committing.

### Quality notes
- Microsoft Learn is authoritative for Microsoft architectural guidance, but current service limits, role behavior, and region support must be checked before implementation.

## 2026-06-18 compile additions: Azure service-selection checklist and AWS MCP diagnostics pattern

### Source-backed claims
- Microsoft Architecture Center recommends prebuilt AI services and Foundry Tools/Models for many intelligent workload features, while Azure Machine Learning is the custom-model path when existing services cannot support the required function or exclusive data/model control. Source: `raw/2026-06-18-web-learn-microsoft-com-choose-an-azure-ai-technology-azure-architecture-c.md`. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-18.
- The same source identifies Foundry Local as an on-device inference option for performance, privacy, customization, and cost cases. Source: `raw/2026-06-18-web-learn-microsoft-com-choose-an-azure-ai-technology-azure-architecture-c.md`. confidence: 1 source, last-confirmed 2026-06-18.
- AWS DevOps Agent can be extended through custom MCP servers for diagnostic data outside native integrations; the EKS node diagnostics pattern uses SSM Automation to collect node logs, stores/extracts them through S3, pre-indexes findings, and exposes structured tools through AgentCore Gateway. Source: `raw/2026-06-18-web-aws-amazon-com-diagnose-eks-node-issues-faster-with-aws-devops-agent-a.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 AWS DevOps Blog source, last-confirmed 2026-06-18.

### Typed entities
- service: Foundry Tools
- service: Foundry Models
- service: Foundry Local
- service: Azure Machine Learning
- service: AWS DevOps Agent
- service: Amazon EKS
- service: AWS Systems Manager Automation / SSM Automation
- service: Amazon Bedrock AgentCore Gateway
- concept: diagnostic MCP bridge
- control: non-interactive audited execution

### Explicit relationships
- Azure prebuilt services complement custom ML by reducing setup for common capabilities; custom ML supersedes them when capability or data-control requirements exceed prebuilt offerings.
- On-device inference complements cloud AI services when privacy, latency, offline behavior, customization, or recurring cost dominate.
- AWS diagnostic MCP bridges agent visibility gaps while SSM Automation mediates the host boundary.

### HoneyDrunk implications
- For AI service choices, write the workload need first: agent, RAG, targeted language, speech, image/video, content safety, custom model, or local inference.
- If HoneyDrunk builds operations agents, copy the pattern of structured diagnostic tools plus auditable host mediation rather than broad shell access.

### Quality notes
- Microsoft and AWS sources are platform-authored architecture/product guidance. Validate current service availability, pricing, auth, and operational constraints before adopting.

## 2026-06-19 compile additions: Azure SRE Agent networking and code interpreter sessions

### Source-backed claims
- Azure SRE Agent supports egress modes including Unrestricted, Limited, and Azure VNet; selecting Azure VNet routes agent traffic through a delegated subnet and disables the other mode cards until the VNet is disconnected. Source: `raw/2026-06-19-web-learn-microsoft-com-configure-network-controls-for-azure-sre-agent.md`. confidence: 1 Microsoft Learn source with access warning in capture, last-confirmed 2026-06-19.
- Azure SRE Agent VNet integration requires a `/28` or larger subnet delegated to `Microsoft.App/environments`, Network Contributor-equivalent subnet join permission, and SRE Agent Administrator permission on the agent resource. Source: `raw/2026-06-19-web-learn-microsoft-com-configure-network-controls-for-azure-sre-agent.md`. confidence: 1 source, last-confirmed 2026-06-19.
  - superseded-by: [GA network requirements](#2026-09-19-sre-agent-ga-network-scope-and-subnet-requirements); timestamp: 2026-09-19T12:29:11-04:00; reason: the August 25 official GA announcement requires an empty dedicated /27-or-larger subnet in the agent region. It is newer than the June Learn capture with an access warning and unknown publication date; prefer /27 for planning and verify the target deployment. The older /28 claim remains as history; unrelated permission prerequisites are not withdrawn. confidence: 1 source, last-confirmed 2026-09-19 (archived capture reviewed). [captured source](../raw/2026-09-19-rss-azure-sre-agent-vnet-boundaries.md)
- Azure Container Apps code interpreter sessions provide Hyper-V-isolated Python execution sessions for LLM-generated or user-submitted code, with session pools controlling maximum concurrency and idle stop behavior. Source: `raw/2026-06-19-web-learn-microsoft-com-serverless-code-interpreter-sessions-in-azure-container-apps.md`. confidence: 1 Microsoft Learn source with access warning in capture, last-confirmed 2026-06-19.
- Code interpreter session access uses Microsoft Entra tokens for identities with Azure ContainerApps Session Executor and Contributor roles on the session pool, and direct API calls require an audience claim of `https://dynamicsessions.io`. Source: `raw/2026-06-19-web-learn-microsoft-com-serverless-code-interpreter-sessions-in-azure-container-apps.md`. confidence: 1 source, last-confirmed 2026-06-19.
- Code interpreter sessions expose file upload/download/list metadata endpoints and execution endpoints; file uploads are stored under `/mnt/data`, individual executions are capped at 220 seconds, and service metrics are returned in response headers rather than Log Analytics. Source: `raw/2026-06-19-web-learn-microsoft-com-serverless-code-interpreter-sessions-in-azure-container-apps.md`. confidence: 1 source, last-confirmed 2026-06-19.

### Typed entities
- service: Azure SRE Agent
- egress mode: Azure VNet
- subnet delegation: `Microsoft.App/environments`
- service: Azure Container Apps code interpreter sessions
- resource: session pool
- role: Azure ContainerApps Session Executor
- role: Contributor
- endpoint: `dynamicsessions.io`
- directory: `/mnt/data`

### Explicit relationships
- Azure SRE Agent private endpoint access depends-on VNet integration and private DNS zone linking.
- Managed-path toggles complement VNet egress by allowing specific public service categories such as package registries or code repositories.
- Code interpreter sessions depend-on session identifiers for reuse; session identifiers must be scoped to user, tenant, or conversation boundaries.
- ACA session-pool APIs use Entra authorization and role assignments rather than raw shared API keys in the captured code-interpreter path.

### HoneyDrunk implications
- If Azure SRE Agent is tested, document whether remote MCP, package registry, and code repository traffic use VNet egress or managed paths.
- If ACA code interpreter sessions are evaluated for OpenClaw/Honeyclaw, define session-id derivation, tenant isolation, file retention, cleanup calls, response-header metric capture, and app-side request/response logging first.
- Do not assume Log Analytics has full execution traces for code interpreter sessions; collect request IDs, inputs, outputs, and metrics at the calling application boundary where policy permits.

### Quality notes
- The captures include Microsoft Learn authorization warnings and may reflect preview/protected documentation. Verify current public docs, API versions, pricing, and telemetry before implementation.

## 2026-06-23 compile additions: Azure AI Search knowledge bases and Agent Server preview

### Source-backed claims
- Azure SDK May 2026 says Azure AI Search .NET 12.0.0 and Python `azure-search-documents` 12.0.0 add knowledge bases and `KnowledgeBaseRetrievalClient` support for agentic retrieval over Blob storage, search indexes, OneLake, and web sources on service version 2026-04-01. Source: `raw/2026-06-23-rss-azure-blog-azure-sdk-release-may-2026.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft Azure SDK release source, last-confirmed 2026-06-23.
- The same release announces preview Azure AI Agent Server libraries with `AgentServerHost`, health probes, graceful shutdown, request-ID middleware, centralized platform headers, and consolidated .NET hosting extension methods. Source: `raw/2026-06-23-rss-azure-blog-azure-sdk-release-may-2026.md`. confidence: 1 Microsoft Azure SDK release source, last-confirmed 2026-06-23.

### Typed entities
- service: Azure AI Search
- concept: knowledge base
- API/client: `KnowledgeBaseRetrievalClient`
- source backend: Azure Blob Storage
- source backend: OneLake
- library: `Azure.AI.AgentServer.Core`
- library: `azure-ai-agentserver-core`
- host abstraction: `AgentServerHost`
- middleware: request ID middleware

### Explicit relationships
- Azure AI Search knowledge bases complement agent automation by packaging retrieval sources behind a managed client.
- Agent Server preview packages complement custom agent hosts with health, shutdown, correlation, and platform-header plumbing.
- Managed retrieval and hosted-agent packages depend-on identity, network, logging, and preview-stability review before production use.

### HoneyDrunk implications
- Track Azure AI Search knowledge bases as a possible managed retrieval backend for Lore/Knowledge, but preserve raw/wiki citations as authority.
- Do not adopt Agent Server preview libraries in production until package stability, auth model, logging, cost, and operational hooks are verified.

### Quality notes
- Microsoft release notes are authoritative for release direction but time-sensitive. Recheck package/API status before a spike.

## 2026-06-28 compile additions: azd execution, tool management, and Functions MCP

### Source-backed claims
- Azure Developer CLI releases 1.24.3 through 1.26.0 added an `azd tool` command group for discovering, installing, checking, and upgrading development tools such as language SDKs, Bicep, Docker, GitHub CLI, VS Code extensions, and supported agentic CLI host skills. Source: `raw/2026-06-28-rss-azure-sdk-blog-azure-developer-cli-azd.md`. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-06-28.
- The same source introduces `azd exec`, a cross-platform command/script runner that inherits the full `azd` environment, including environment variables and Key Vault secret resolution. Source: `raw/2026-06-28-rss-azure-sdk-blog-azure-developer-cli-azd.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The `azd` source says parallel `azd up` work required fixes for concurrent map writes, ACR remote-build image contamination, per-request correlation IDs, parallel `.NET` publish races, and service-detail progress rendering. Source: `raw/2026-06-28-rss-azure-sdk-blog-azure-developer-cli-azd.md`. confidence: 1 source, last-confirmed 2026-06-28.
- `azd pipeline config` now accounts for customized GitHub OIDC subject formats when creating federated credentials, reducing AADSTS700213 mismatch failures for organizations with custom claims. Source: `raw/2026-06-28-rss-azure-sdk-blog-azure-developer-cli-azd.md`. confidence: 1 source, last-confirmed 2026-06-28.
- Azure Functions MCP Extension adds tool/resource/prompt triggers, MCP Apps, built-in MCP auth, OBO examples, structured content, rich content, and output schemas for Azure-hosted MCP servers. Source: `raw/2026-06-28-rss-azure-sdk-blog-azure-functions-mcp-extension-what-s-new-at-build-2026.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Microsoft source, last-confirmed 2026-06-28.

### Typed entities
- CLI: Azure Developer CLI / `azd`
- command group: `azd tool`
- command: `azd exec`
- secret store: Azure Key Vault
- config field: `dependsOn` in `azure.yaml`
- service: Azure Container Registry / ACR
- auth mechanism: GitHub OIDC federated credential
- error: AADSTS700213
- product: Azure Functions MCP Extension
- page: [[mcp-tool-governance-and-app-surfaces]]

### Explicit relationships
- `azd tool` complements template onboarding by turning prerequisite discovery into a first-class command.
- `azd exec` depends-on `azd` environment and Key Vault resolution, so scripts run through it inherit a stronger secret boundary than ordinary shell scripts.
- Parallel deploy speed depends-on per-service artifact isolation, unique upload blobs, thread-safe environment access, and per-request correlation IDs.
- GitHub OIDC federated credential creation depends-on organization-specific subject claims when defaults are customized.
- Functions-hosted MCP depends-on Entra/OBO and tool schemas to move from demo server to governed remote tool surface.

### HoneyDrunk implications
- For HoneyDrunk `azd` workflows, prefer `azd exec` only when the inherited environment and secret resolution are intentional and logged.
- If using parallel `azd up`, audit services for shared build output paths, shared ACR upload names, and ambiguous progress/log correlation.
- For GitHub-to-Azure federation, record the exact OIDC subject format rather than assuming GitHub defaults.
- Functions MCP is a viable Azure-hosted tool surface candidate, but HoneyDrunk should require auth, schema, observability, and per-tool capability review before exposing it to agents.

### Quality notes
- Microsoft source is authoritative for release notes. Validate installed `azd` version and preview status before relying on a feature in CI.

## 2026-07-06 compile additions: Azure SDK June 2026

### Source-backed claims
- Azure SDK June 2026 release notes announce Python `azure-ai-transcription` 1.0.0 GA as the first stable client library for Azure AI Transcription. Source: `raw/2026-07-06-rss-azure-blog-azure-sdk-release-june-2026.md`. confidence: 1 Microsoft Azure SDK release source, last-confirmed 2026-07-06.
- The same release announces Python `azure-planetarycomputer` 1.0.0 GA with richer response models and a breaking rename from `StacOperations.list_collections` to `StacOperations.get_collections`. Source: `raw/2026-07-06-rss-azure-blog-azure-sdk-release-june-2026.md`. confidence: 1 Microsoft source, last-confirmed 2026-07-06.
- June 2026 initial beta packages include Agent Server - Optimization and AI Discovery for Python plus Discovery and File Shares management libraries, reinforcing that Azure agent/data-plane SDKs are still adding preview surfaces around optimization and discovery. Source: `raw/2026-07-06-rss-azure-blog-azure-sdk-release-june-2026.md`. confidence: 1 release-note source, last-confirmed 2026-07-06.

### Typed entities
- package: `azure-ai-transcription` 1.0.0
- package: `azure-planetarycomputer` 1.0.0
- operation: `StacOperations.get_collections`
- preview package: Agent Server - Optimization 1.0.0b1
- preview package: AI Discovery 1.0.0b1
- management package: Resource Management - Discovery 1.0.0b1
- management package: Resource Management - File Shares 1.0.0b1

### Explicit relationships
- Stable Azure SDK clients supersede preview client assumptions for transcription and Planetary Computer integrations.
- Agent Server optimization and AI Discovery beta packages complement earlier Agent Server preview notes but do not supersede the need for preview-stability review.

### HoneyDrunk implications
- If HoneyDrunk needs speech transcription or geospatial/planetary data workflows, use the GA Python clients as the baseline and check breaking API names before upgrading.
- Keep Agent Server optimization and AI Discovery on the watchlist, but do not promote preview SDKs into production agent infrastructure without auth, logging, and package-stability review.

### Quality notes
- Microsoft release notes are authoritative for package release posture as of 2026-07-06. Recheck package docs before implementation because SDK releases are monthly and preview packages can churn.

## 2026-08-12 compile additions: azd extension framework GA and July SDK management releases

### Source-backed claims
- Azure Developer CLI extension framework is GA as of the captured Azure Blog source, with stabilized extension interfaces, lifecycle/provider integration points, project-level extension requirements, and authoring/publishing support through `azd x developer`. Source: `raw/2026-08-12-rss-azure-blog-azure-developer-cli-extension-framework-is-ga-build-dev-wor.md`. confidence: 1 Microsoft Azure Blog source, last-confirmed 2026-08-12.
- The GA framework lets extensions add command namespaces, lifecycle handlers, custom service targets, language/framework support, provisioning providers, validation providers, and MCP tools; the GA posture applies to the extension framework rather than automatically production-hardening every extension built on it. Source: `raw/2026-08-12-rss-azure-blog-azure-developer-cli-extension-framework-is-ga-build-dev-wor.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 source, last-confirmed 2026-08-12.
- Azure SDK July 2026 release notes announced GA Python management packages for App Service Domain Registration, App Service Certificate Registration, Resource Health, and Data Boundaries, including tenant-level data boundary management for EU Data Boundary compliance workflows. Source: `raw/2026-08-12-rss-azure-blog-azure-sdk-release-july-2026.md`. confidence: 1 Microsoft Azure SDK release source, last-confirmed 2026-08-12.

### Typed entities
- CLI: Azure Developer CLI / `azd`
- framework: Azure Developer CLI extension framework
- command group: `azd x developer`
- concept: project-level extension requirement
- integration point: lifecycle handler
- integration point: provisioning provider
- integration point: validation provider
- tool surface: MCP tool
- package family: Python App Service Domain Registration
- package family: Python App Service Certificate Registration
- package family: Python Resource Health
- package family: Python Data Boundaries
- compliance concept: EU Data Boundary

### Explicit relationships
- `azd` extensions depend-on project-level requirements and version constraints when a template needs a repeatable toolchain.
- Extension lifecycle and provider hooks complement `azd exec` and `azd tool` by moving custom workflow behavior into a governed CLI extension surface.
- Data Boundaries management complements Azure governance by making tenant-level data-boundary configuration programmable.
- MCP-capable `azd` extensions overlap-with [[mcp-tool-governance-and-app-surfaces]] and should inherit the same provenance, auth, logging, and approval controls as other agent tools.

### HoneyDrunk implications
- Treat `azd` extension authoring as a viable packaging path for HoneyDrunk Azure workflows, but require owner, version, source, and capability review before project templates depend on an extension.
- If EU Data Boundary concerns appear in HoneyDrunk Azure tenants, prefer the GA management package as a governance automation candidate after a tenant-scope permissions review.
- Keep private/dev/nightly extension sources out of unattended CI unless their source registry, signature or checksum posture, and rollback path are explicit.

### Quality notes
- Microsoft sources are authoritative for release posture. Validate installed `azd` and SDK package versions before using these features in production automation.

## 2026-08-13 compile additions: azd July 2026 releases

### Source-backed claims
- Azure Developer CLI July 2026 shipped releases 1.27.0 through 1.29.0, adding `azd tool uninstall`, direct extension install from registry locations with `-s/--source`, `--no-dependencies`, Azure AI Foundry modeling in `azure.yaml`, container deployment for Azure App Service, provider-agnostic provision validation, and automatic non-interactive mode in CI/CD or AI-agent environments. Source: `raw/2026-08-13-rss-azure-blog-azure-developer-cli-azd-july-2026.md`. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-08-13.
- The same release renamed the `azd tool` `--host` flag to `--agent`, changed JSON output shape for installed skills, and fixed several extension/tool behaviors including functional host probing, uninstall handling, Windows extension replacement file locks, serialized `azure.yaml` writes, and project extension requirement resolution. Source: `raw/2026-08-13-rss-azure-blog-azure-developer-cli-azd-july-2026.md`. confidence: 1 source, last-confirmed 2026-08-13.
- July 2026 `azd` templates include Azure Functions Timer and Durable Functions fan-out/fan-in quickstarts across several languages, remote MCP Functions samples with Entra auth and Durable Functions long-running MCP tools, and secure-by-default managed identity/VNet patterns. Source: `raw/2026-08-13-rss-azure-blog-azure-developer-cli-azd-july-2026.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 source, last-confirmed 2026-08-13.

### Typed entities
- CLI: Azure Developer CLI / `azd`
- version range: `azd` 1.27.0-1.29.0
- command: `azd tool uninstall`
- flag: `--agent`
- former flag: `--host`
- flag: `--no-dependencies`
- option: `-s` / `--source`
- config file: `azure.yaml`
- service host: Azure App Service containers
- host/resource: Azure AI Foundry project and agent
- environment: CI/CD or AI-agent environment
- sample: Remote MCP Functions
- auth mechanism: Microsoft Entra
- workflow: Durable Functions long-running MCP tool

### Explicit relationships
- `azd tool uninstall` completes the install/upgrade/uninstall lifecycle introduced by earlier `azd tool` releases.
- Direct extension-source installation depends-on provenance review because URL/local-path sources become persisted extension sources.
- Automatic non-interactive mode complements scheduled and AI-agent automation by failing fast instead of waiting on prompts.
- The `--agent` rename supersedes `--host` for `azd tool` scripts and JSON consumers.
- Remote MCP Functions samples connect Azure Functions, Entra auth, Durable Functions, and `azd` deployment into an MCP hosting path.

### HoneyDrunk implications
- Audit any HoneyDrunk scripts that call `azd tool --host` or parse `azd tool list --output json` before upgrading to these releases.
- For unattended `azd` runs, rely on non-interactive failure behavior but keep explicit validation and rollback around destructive operations such as `azd down`.
- Do not allow arbitrary extension `--source` URLs/paths in CI without owner, checksum/signature, channel, and dependency policy.
- Remote MCP Functions templates are worth a scoped spike only when Entra auth, long-running task polling, observability, and cost controls are part of the acceptance criteria.

### Quality notes
- Microsoft release notes are authoritative for feature existence. Validate installed `azd` version, runner environment detection, and breaking-output changes before migration.

## 2026-08-24 compile additions: MCP-capable azd extensions and ACA status-source caveat

### Source-backed claims
- Microsoft Learn says an `azd` extension can declare the `mcp-server` capability in `extension.yaml`, optionally configure MCP startup args/env, and expose tools to agents by adding an MCP server command such as `mcp start` that serves over stdio. Source: `raw/2026-08-24-web-microsoft-learn-add-an-mcp-server-to-an-extension.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Microsoft Learn source, last-confirmed 2026-08-24.
- The `azd` extension example uses a Go MCP server library to register a `suggest_tags` tool for standardized Azure resource tags; this is a pattern for extension-owned tools rather than proof that all extension commands are safe for agent use. Source: `raw/2026-08-24-web-microsoft-learn-add-an-mcp-server-to-an-extension.md`. confidence: 1 source, last-confirmed 2026-08-24.
- The Azure Container Apps "what's new" source captured on 2026-08-24 lists dynamic sessions as May 2024 public preview and points newer updates to GitHub, so current ACA feature status should be verified from targeted docs or release notes rather than this stale index. Source: `raw/2026-08-24-web-microsoft-learn-what-s-new-in-azure-container-apps-azure-container-app.md`. confidence: 1 stale Microsoft Learn index source, last-confirmed 2026-08-24.

### Typed entities
- CLI: Azure Developer CLI / `azd`
- manifest: `extension.yaml`
- capability: `mcp-server`
- command: `mcp start`
- tool example: `suggest_tags`
- platform: Azure Container Apps dynamic sessions

### Explicit relationships
- MCP-capable `azd` extensions combine deployment lifecycle extension risk with agent tool-surface risk.
- Extension-owned MCP tools depend-on extension provenance, command authorization, input validation, and audit logging.
- Stale product-index pages should not supersede targeted current documentation for preview/GA status.

### HoneyDrunk implications
- If HoneyDrunk builds Azure workflow extensions, decide separately which commands become MCP tools; do not expose whole extension command surfaces by default.
- Add source/version/owner/capability metadata for any `azd` extension that a repo requires or an agent can invoke.
- Recheck ACA dynamic-session current status before any production session-pool design.

### Quality notes
- Microsoft Learn source is authoritative for the extension authoring pattern. ACA status source is useful as a pointer, not as current product status evidence.

## 2026-09-04 compile additions: azd August 2026 releases and Azure SRE Agent connectors

### Source-backed claims
- Azure Developer CLI August 2026 covered releases 1.30.0 through 1.32.0, including the GA `azd` extension framework, Azure Functions container deploy from Dockerfiles, prebuilt images, or ACR remote builds, layered provisioning dependency inference, HTTPS extension bundles with checksum handling, and improved exact-version install behavior. Source: `raw/2026-09-04-rss-azure-blog-azure-developer-cli-azd-august-2026.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Microsoft Azure Blog source, last-confirmed 2026-09-04.
- The same `azd` source says automation behavior improved for AI-agent environments by recognizing Codex and Cursor, fixing unsupported non-C# Aspire AppHost handling, improving GitHub immutable OIDC subject claims, supporting Azure DevOps federated auth, and avoiding indefinite Aspire hangs. Source: `raw/2026-09-04-rss-azure-blog-azure-developer-cli-azd-august-2026.md`. confidence: 1 source, last-confirmed 2026-09-04.
- Microsoft describes Azure SRE Agent as an operational agent that can investigate incidents, perform health checks, answer what-changed questions, check compliance, and propose remediations with human approval using native integrations such as GitHub, Datadog, New Relic, and Splunk plus MCP connectors hosted through Connector Namespace. Source: `raw/2026-09-04-rss-azure-blog-power-azure-sre-agent-with-the-tools-it-needs.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 Microsoft Azure Blog source, last-confirmed 2026-09-04.
- Connector Namespace is in preview as a managed MCP hosting surface, with GA estimated by Microsoft for the end of 2026, and supports catalog connectors such as Azure SQL, Cosmos DB, GitLab, Jira, and PagerDuty while bring-your-own MCP server images remain in development. Source: `raw/2026-09-04-rss-azure-blog-power-azure-sre-agent-with-the-tools-it-needs.md`. confidence: 1 source, last-confirmed 2026-09-04.

### Typed entities
- CLI: Azure Developer CLI / `azd`
- version range: `azd` 1.30.0-1.32.0
- product/agent: Azure SRE Agent
- hosting surface: Connector Namespace
- connector: Azure SQL MCP
- connector: Cosmos DB MCP
- connector: GitLab MCP
- connector: Jira MCP
- connector: PagerDuty MCP
- auth mechanism: managed identity
- token scope: `https://apihub.azure.com/.default`
- identity provider: Microsoft Entra

### Explicit relationships
- `azd` extension GA supersedes preview-only extension-framework assumptions, but individual extensions still depend-on source, version, owner, and checksum review.
- AI-agent environment detection complements non-interactive automation by reducing prompt hangs in Codex/Cursor-driven runs.
- Azure SRE Agent depends-on connector identity, access policies, managed identity, and human approval before operational remediation.
- Connector Namespace complements custom MCP hosting by moving connector deployment, identity, and endpoint management into Azure infrastructure.

### HoneyDrunk implications
- For Azure automation templates, update the `azd` watchlist to include Functions container deploy, exact-version install, federated auth, and AI-agent non-interactive behavior.
- If HoneyDrunk evaluates Azure SRE Agent, start with read-only incident investigation and require connector access-policy review, trace capture, approval gates, and rollback notes before any remediation action.
- Treat Connector Namespace as promising but preview: verify region, connector catalog, BYO support, network path, billing, and GA status before production dependency.

### Quality notes
- Microsoft sources are authoritative for product direction. `azd` and Connector Namespace behavior is time-sensitive and needs live version/region verification before implementation.
## 2026-09-08 compile additions: Azure AI Discovery SDK surface

### Source-backed claims
- Azure SDK's August 2026 release says Azure AI Discovery reached 1.0.0 for Python and JavaScript, exposing Workspace conversations, investigations, tasks, tools, Bookshelf knowledge-base lifecycle, indexing, and citation-aware search operations. Source: `raw/2026-09-08-rss-azure-blog-azure-sdk-release-august-2026.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-09-08.
- The same release says Document Translation 2.0.0 added support for the 2026-03-01 service API, including translating text embedded in images for batch and single-document requests, custom translation model deployments, and expanded image scan reporting. Source: `raw/2026-09-08-rss-azure-blog-azure-sdk-release-august-2026.md`. confidence: 1 source, last-confirmed 2026-09-08.

### Typed entities
- library/service: Azure AI Discovery
- feature: Workspace conversations
- feature: investigations
- feature: tasks
- feature: tools
- feature: Bookshelf knowledge base
- service: Document Translation
- API version: 2026-03-01

### Explicit relationships
- Azure AI Discovery uses SDK surfaces to connect agent-like workspaces, tools, tasks, and citation-aware knowledge search.
- Document Translation image-text support complements document ingestion workflows where text appears inside images.

### HoneyDrunk implications
- Evaluate Azure AI Discovery only after confirming tenant availability, data retention, pricing, and whether Bookshelf/citation search overlaps with Lore needs.
- If multilingual image/document ingestion becomes important, test Document Translation 2.0.0 against representative PDFs/screenshots before designing a pipeline around it.

### Quality notes
- Microsoft release roundup is authoritative for package availability but not a substitute for service documentation, quotas, or local SDK testing.

## 2026-09-10 Azure SRE Agent sandbox and approval model

### Sources
- [Microsoft Command Line: Stop restricting the agent, start restricting its world](../raw/2026-09-10-web-microsoft-command-line-stop-restricting-the-agent-start-restricting-it.md)
- [Microsoft Command Line: Your agent's guardrails have a bypass](../raw/2026-09-10-web-microsoft-command-line-your-agent-s-guardrails-have-a-bypass.md)

### Typed entities
- `product`: Azure SRE Agent
- `runtime`: Azure Container Apps Sandbox
- `control`: default-deny egress
- `control`: approval classification
- `standard`: AGENT-HOOKS-0.1
- `framework`: Microsoft Agent Framework

### Claims
- Microsoft describes Azure SRE Agent as splitting trusted orchestration from model-authored tools/code that run inside per-agent Azure Container Apps Sandbox microVMs with default-deny egress and a narrow API. confidence: 1 source, last-confirmed 2026-09-10
- The Azure SRE Agent pattern classifies approval by operation, target, and evidence, with caller role and identity shaping available tools, MCP servers, memory, credentials, and approvals. confidence: 1 source, last-confirmed 2026-09-10
- AGENT-HOOKS-0.1 defines a cooperative lifecycle contract across startup, input, model calls, tool calls, output, and shutdown, returning allow/deny/transform verdicts with fail-closed host obligations. confidence: 1 source, last-confirmed 2026-09-10
- The Microsoft source explicitly frames Agent Hooks as governance and observability rather than a complete sandbox, security boundary, or hostile-host mediation layer. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- Azure SRE Agent uses sandboxed execution and credential handles to reduce prompt-level safety dependence.
- Agent Hooks complement Azure SRE Agent-style policy by placing checks before and after model and tool activity.
- Hook approvals depend-on `context_identity` hashing to bind approval to exact content and reduce replay risk.
- Cooperative hooks do not supersede sandboxing, identity controls, or server-side authorization.

### HoneyDrunk implications
- Any HoneyDrunk remediation agent should prove sandbox egress controls, credential-handle behavior, approval evidence, and rollback paths before receiving production authority.
- Hook-style governance is useful for audit and consistency, but must be paired with runtime isolation and destination-side authorization.

### Quality notes
- Microsoft architecture sources are useful for control design but should be treated as vendor guidance until tested against concrete Azure tenant policy and incident-runbook workflows.

## 2026-09-14: Foundry July-August availability and SDK boundaries

### Typed entities

project: Microsoft Foundry; project: Foundry Hosted Agents; concept: Toolboxes; library: Foundry SDK.

### Claims and evidence

- Microsoft's September 9 roundup, as captured, reports general availability of Hosted Agents, Voice Live integration, and Toolboxes. Toolboxes place authentication and credentials behind an MCP-compatible endpoint; tool search and agent skills remain preview in this account. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-microsoft-foundry-what-s-new-in-microsoft-foundry-july-and-august-2026.md)
- At the roundup's August baseline, Python and JavaScript/TypeScript SDKs are stable at 2.5.0 and Java at 2.4.0, while .NET 3.0.0 remains preview. Runtime and management coverage differ by language; platform GA does not establish .NET SDK GA. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-microsoft-foundry-what-s-new-in-microsoft-foundry-july-and-august-2026.md)

### Explicit relationships

Foundry Hosted Agents uses managed hosting; Toolboxes uses external credential handling. This release account supersedes the earlier Hosted Agents GA forecast in [[ai-agent-harnesses]].

### Decision and quality notes

Vendor summary supports availability at its stated baseline. Verify current SDK, networking, cost, and runtime coverage before migration; no local deployment or current-version verification occurred. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which Foundry hosting, management, private-network, and Toolbox capabilities are available through the exact .NET SDK version HoneyDrunk would deploy? See [[indexes/gaps]].

## 2026-09-15: Extraction confidence calibration

### Typed entities

project: Azure Content Understanding; concept: field confidence; concept: grounding; concept: model deployment mapping.

### Claims and evidence

- Microsoft's August 12 guide compares models by workload and describes changes to grounding and confidence scoring. Vendor dataset, schema, and file-length choices constrain the reported quality and token-use improvements; field confidence distributions need separate calibration. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-microsoft-foundry-azure-content-understanding-gpt-5-series-guide-model.md)
- Its comparison procedure holds analyzer, schema, inputs, and labels fixed while varying modelDeployments, then inspects quality, latency, tokens, and failures. supportedModels, region, throughput, and capacity constrain the experiment. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-microsoft-foundry-azure-content-understanding-gpt-5-series-guide-model.md)

### Explicit relationships

Extraction acceptance depends-on per-field calibration and retained grounding. Model comparisons use controlled inputs; [[agent-evaluation-and-benchmarks]] covers behavioral evaluation.

### Decision and quality notes

Vendor summary with no independent reproduction. Confidence scores support review routing only after calibration; ingestion does not select a model or confirm live availability. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which labeled extraction fields and failure costs should set review thresholds, and how will grounding and confidence calibration be rechecked after deployment changes? See [[indexes/gaps]].


## 2026-09-15: Claude tools and Azure hosting qualifications

### Typed entities

project: Microsoft Foundry; project: Claude; concept: schema-constrained output; concept: MCP connector; concept: tool search.

### Claims and evidence

- Microsoft's August 17 account lists schema-constrained outputs, web search, web fetch, an MCP connector, and tool search for Azure-hosted Claude deployments. It distinguishes response schemas from tool-argument validation and describes domain restrictions and bounded tool use. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-microsoft-foundry-from-single-call-to-agents-five-new-claude-capabilit.md)
- The account says Azure-hosted prompts and completions remain within Azure while usage metadata and safety-flagged content can go to Anthropic. The stated exception prevents interpreting the hosting claim as an unconditional data-residency guarantee. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-microsoft-foundry-from-single-call-to-agents-five-new-claude-capabilit.md)

### Explicit relationships

Managed research uses search, fetch, and tool selection; deployment fit depends-on supported model/tool combinations and qualified data flows. See [[claude-platform-2026]] and [[mcp-tool-governance-and-app-surfaces]].

### Decision and quality notes

Vendor release snapshot, not a current service or residency certification. Schema validity does not establish business correctness. Verify exact deployment and data-flow terms before implementation. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which Foundry Claude model/tool combinations and outbound metadata or safety-content flows are acceptable for the intended HoneyDrunk workload? See [[indexes/gaps]].

## 2026-09-15: Foundry development environment packaging

### Typed entities

project: Foundry Dev Pack; project: Azure CLI; project: Azure Developer CLI; concept: conditional editor integration.

### Claims and evidence

- Microsoft describes Dev Pack as bundling Azure CLI, azd, the Foundry azd extension, and agent guidance. VS Code toolkit installation is conditional on VS Code; hosted-agent editor integration depends on GitHub Copilot App being present. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-foundry-dev-pack.md)
- The source identifies Microsoft.FoundryDevPack as the Windows winget package and azd ai agent init as a template entry point. Toolchain installation does not complete application Azure configuration or establish production readiness. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-foundry-dev-pack.md)

### Explicit relationships

Foundry setup uses a bundled toolchain; optional integrations depend-on installed editor surfaces. Reproducibility depends-on the selected components and resulting versions.

### Decision and quality notes

Vendor onboarding announcement. Commands are recorded as source facts only; no installation was run. Current package and component behavior needs environment validation. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which Dev Pack components, installed versions, conditional editor integrations, and Azure configuration steps belong in a reproducible HoneyDrunk development setup? See [[indexes/gaps]].


## 2026-09-15: Versioned toolboxes and caller identity

### Typed entities

project: Microsoft Foundry Toolboxes; concept: OAuth2 user delegation; concept: versioned tool access; project: Work IQ; concept: managed identity.

### Claims and evidence

- Microsoft's example defines authentication in connections, combines tools in a versioned toolbox, and exposes it through an MCP endpoint. It describes per-user token isolation, refresh, and consent for OAuth2 delegation to private MCP services and Work IQ. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-foundry-toolboxes-user-delegation.md)
- End-user OAuth, agent identity, project managed identity, stored keys, and anonymous access serve different needs. The example includes boundary screening and optional API Management controls; Work IQ is a preview example and screening is not proof of injection immunity. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-foundry-toolboxes-user-delegation.md)

### Explicit relationships

Toolboxes use centralized authentication configuration and versioned tool surfaces. Correct delegation depends-on explicit caller identity and consent; see [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Vendor implementation guidance, consistent with earlier Toolbox coverage. Verify actual scopes, isolation, refresh behavior, and APIs before implementation. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which tool requires end-user, agent, or project identity, and how will Foundry toolbox consent, refresh, caller isolation, and version compatibility be verified? See [[indexes/gaps]].

## 2026-09-18: Content Understanding GA and preview contracts

### Typed entities

project: Azure Content Understanding; concept: CU 1.0; concept: CU 2.0 preview; concept: semantic document chunking; concept: review routing.

### Claims and evidence

- Microsoft distinguishes refreshed CU 1.0 GA API 2025-11-01 from CU 2.0 public preview API 2026-06-01-preview. The GA changes expand model choices and revise grounding/confidence; reported accuracy and token savings are internal evaluation results. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-azure-content-understanding-ga-preview.md)
- The August announcement places synchronous Read/Layout, contextualization from labeled examples, semantic chunking, finer classification, and agentic document reasoning in the preview. It says contextualization training inputs remain in customer-controlled Azure Storage. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-azure-content-understanding-ga-preview.md)

### Explicit relationships

Extraction design depends-on the selected API contract; uncertain classification uses confidence as an input to further checks. This extends the field-confidence calibration section without treating preview features as GA.

superseded-by: [field confidence versus classification review](#2026-10-17-extraction-confidence-prioritizes-review-within-a-calibrated-scope), 2026-10-17T10:08:57-04:00. Reason: the newer detailed customer account explicitly states that CU v1 has no classification confidence. Replace the broad classification-confidence implication with field-level calibration and classification review for v1; no conclusion about other API versions is inferred. The prior wording is preserved above.

### Decision and quality notes

Vendor announcement snapshot. Evaluate quality and review thresholds on representative documents; storage placement alone is not a complete data-flow or privacy guarantee. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which required Lore extraction features belong to CU GA versus preview, and what versioned corpus tests establish chunk quality, provenance, storage flows, cost, and review thresholds? See [[indexes/gaps]].


## 2026-09-19: Validated plans and durable workflow execution

### Typed entities

project: Azure Functions hosted skills; project: Durable Functions; concept: structured plan; concept: durable timer; concept: idempotent handler.

### Claims and evidence

- Microsoft’s article describes hosted skills, formerly Serverless Agents, producing structured plans from explicitly allowed tools and subagents. Runtime validation precedes Durable Functions orchestration; dependency scheduling, persisted intermediate outputs, and durable timers support execution across request completion and worker restarts. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-web-azure-functions-dynamic-workflows.md)
- The captured handler contract requires synchronous functions with one dictionary argument, JSON-serializable results, and idempotency because execution can repeat after failures. Queue-triggered work must explicitly deliver results, and management tools cover start, status, list, cancel, and terminate. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-web-azure-functions-dynamic-workflows.md)
  - superseded-by: [[azure-agent-automation-and-identity#2026-10-10: Dynamic Workflows permit async tools while retaining durable execution limits]]; timestamp: 2026-10-10; reason: the newer October 8 official description explicitly permits both def and async def. The September snapshot remains historical; only its synchronous-only constraint is superseded. [newer source](../raw/2026-10-08-rss-dynamic-workflows-in-azure-functions-hosted-skills-durable-ai-led-work.md)

### Explicit relationships

Agent planning uses allowed workflow tools; reliable side effects depend-on idempotent handlers and durable execution. See [[distributed-systems-patterns]] and [[agent-context-management-and-session-continuity]].

### Decision and quality notes

Vendor implementation snapshot. The reported 56%/93% sample token reductions are not promoted as HoneyDrunk savings; workload and planning overhead matter. Durability does not imply exactly-once external side effects or automatic result delivery. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which hosted-skill version and restart, repeated-handler, cancellation, tool-allowlist, storage, and queue-result tests would qualify dynamic workflows for a Lore job? See [[indexes/gaps]].


## 2026-09-19: Flex certificates protect distinct transport and identity boundaries

### Typed entities

project: Azure Functions Flex Consumption; project: Azure Key Vault; concept: site-scoped certificate; concept: internal-hop TLS; concept: mTLS authorization.

### Claims and evidence

- Microsoft announces site-scoped certificates and end-to-end TLS for Flex Consumption, separating custom-domain HTTPS, front-end-to-worker encryption, outbound certificates, and inbound client authentication. The captured limits are three private and three public certificates per app, with Key Vault/managed-identity imports and renewed-version synchronization within 24 hours. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-web-azure-functions-flex-certificates-tls.md)
- Code access is granted per certificate rather than through WEBSITE_LOAD_CERTIFICATES; Linux files and thumbprint rotation need explicit handling. For inbound mTLS, X-ARR-ClientCert conveys the certificate but application code still validates trust, validity, usage, revocation policy, and authorization. Header presence alone is insufficient. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-web-azure-functions-flex-certificates-tls.md)

### Explicit relationships

Certificate lifecycle uses scoped access and rotation; mTLS authorization depends-on application validation. Transport encryption and caller permission protect different boundaries.

### Decision and quality notes

Vendor September announcement, not a live configuration audit. The source also flags renegotiation constraints with TLS 1.3, HTTP/2, and large requests, and absence of dedicated Azure CLI certificate commands at publication. Verify deployment-specific behavior before implementation. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which Flex TLS boundaries, certificate access/rotation paths, forwarded-certificate trust checks, and protocol/request-size cases need tests before migrating a HoneyDrunk API? See [[indexes/gaps]].


## 2026-09-19: Connector triggers require receiving-app authentication

### Typed entities

project: Azure Managed Connectors; project: Azure App Service; project: Microsoft Entra; concept: authenticated callback; concept: Connector Namespace identity.

### Claims and evidence

- Microsoft adds App Service as a first-class trigger destination within Managed Connectors public preview. The captured configuration supplies a receiving route, Connector Namespace managed identity, and expected Entra audience; new triggers default to POST /api/webhook. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-azure-app-service-connector-triggers.md)
- The wizard configures the connector side, while receiving-app authentication is separate. The sample configures the Entra application, audience, federated credential, allowed managed-identity principal, and required App Service authentication before event handling; configuration can affect the whole app. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-azure-app-service-connector-triggers.md)

### Explicit relationships

Connector callbacks depend-on receiving-app identity validation and route configuration; connector setup alone does not establish endpoint authentication.

### Decision and quality notes

Vendor preview example using one email-triage push workflow. It does not establish support for every connector/operation. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which connector operations support HoneyDrunk callbacks, and do route, audience, principal, token-rejection, and whole-app authentication tests protect the receiving application? See [[indexes/gaps]].


## 2026-09-19: Guided deployment separates planning and execution checkpoints

### Typed entities

project: GitHub Copilot; project: VS Code; project: Azure Developer CLI; concept: architecture approval; concept: deployment cost estimate.

### Claims and evidence

- Microsoft’s preview separates requirements and architecture planning, local development, and Azure deployment. It collects missing inputs, requests plan approval before scaffolding, checks local tools, configures debugging, and presents intended resources, deployment tooling, and estimated cost. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-azure-guided-copilot-checkpoints.md)
- The article describes retained architecture context and infrastructure files for repeatable environments. Initial JavaScript/TypeScript support includes Functions, Container Apps, and Static Web Apps; .NET and Python remain roadmap items in this capture. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-azure-guided-copilot-checkpoints.md)

### Explicit relationships

Guided deployment uses explicit planning and deployment checkpoints; reproducible environments depend-on infrastructure artifacts and prerequisites.

### Decision and quality notes

Vendor preview goals are not independent proof of deterministic output or first-attempt deployment success. This adds a workflow pattern without asserting .NET availability. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which requirement, architecture, prerequisite, infrastructure, and cost checkpoints should a HoneyDrunk deployment agent expose, and does the selected preview support the project language? See [[indexes/gaps]].


## 2026-09-19: SRE Agent GA network scope and subnet requirements

### Typed entities

project: Azure SRE Agent; project: Azure VNet; concept: dedicated delegated subnet; concept: outbound routing; concept: egress-policy audit.

### Claims and evidence

- Microsoft’s August 25 GA announcement distinguishes destination routing, resource identity/permissions, and tool policy/approvals. Integration covers selected outbound traffic only; not every agent flow traverses the VNet. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-azure-sre-agent-vnet-boundaries.md)
- The announcement requires an empty dedicated subnet of /27 or larger, in the agent’s region and delegated to Microsoft.App/environments. It calls for repository-connectivity and private-path tests. The workspace egress-policy audit is not a complete network record and requires infrastructure-log supplementation. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-azure-sre-agent-vnet-boundaries.md)

### Explicit relationships

Private connectivity depends-on routing, DNS, and subnet setup; authorized operations depend-on identity and tool policy. The newer GA requirements supersede the older subnet-size claim below its historical entry.

### Decision and quality notes

Official GA announcement is newer than the June Learn capture, which had an access warning and unknown publication date. Prefer the newer /27 requirement for research planning, with live deployment validation still required. Existing managed-path exceptions remain relevant; VNet integration does not establish total traffic containment. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which SRE Agent traffic uses private versus managed paths, and do the target deployment’s subnet sizing, DNS, repository connectivity, identity controls, and infrastructure logs establish the intended boundary? See [[indexes/gaps]].


## 2026-09-22: Browser credential isolation depends on the complete secret path

### Typed entities

project: Azure Key Vault; project: Browser Automation Tool; project: Foundry Hosted Agents; project: Playwright Workspaces; concept: secret serialization; concept: browser session disposal.

### Claims and evidence

- Microsoft describes narrowly scoped secret retrieval immediately before browser authentication, keeping credentials in application/tool code and returning operation results to the model. The session is isolated and disposed after the authorized task. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-azure-browser-agent-secret-flow.md)
- The article explicitly makes model exposure implementation-dependent: Key Vault alone does not prevent prompt, log, or tool-trace leakage. Identity-based access is preferred where supported; MFA, conditional access, and SSO still require identity design. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-azure-browser-agent-secret-flow.md)

### Explicit relationships

Browser authentication uses a controlled credential path; model isolation depends-on tool result serialization, logs, target restrictions, and session cleanup. See [[ai-coding-agent-security]].

### Decision and quality notes

Vendor implementation guidance, not a demonstrated guarantee for HoneyDrunk. Inspect end-to-end data flow, narrow permissions, rotation, auditing, and sensitive-action approvals. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Can browser-agent credentials reach prompts, tool results, traces, logs, or retained sessions, and which target restrictions and cleanup tests demonstrate the intended isolation? See [[indexes/gaps]].


## 2026-09-22: Dashboard context guides telemetry-backed diagnosis

### Typed entities

project: Azure SRE Agent; project: Azure Managed Grafana; concept: dashboard context; concept: telemetry units; concept: time filtering.

### Claims and evidence

- The Microsoft worked example uses Grafana MCP dashboard queries, scope, variables, descriptions, and known telemetry pitfalls to guide SRE Agent investigation. Aggregated tool activity and arguments distinguish an active session from a repeated sleep/retry loop that looks similar in duration charts. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-azure-grafana-dashboard-agent-context.md)
- The example still requires explicit time filters and replacement of Grafana macros; descriptions address time-unit differences, timeout success signals, and parent-span double-counting. The native connector uses managed identity. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-azure-grafana-dashboard-agent-context.md)

### Explicit relationships

Agent investigation uses dashboard context; diagnosis depends-on actual scoped telemetry and interpretation rules. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

A vendor worked example, not general diagnosis accuracy. Preserve units, scope, freshness, and known pitfalls with queries; confirm proposed explanations against telemetry. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which agent-readable dashboards document time units, macros, scope, freshness, timeout semantics, and span aggregation well enough to support reproducible investigations? See [[indexes/gaps]].


## 2026-09-26: Container Apps Express trades configuration breadth for simpler deployment

### Typed entities

project: Azure Container Apps Express; project: Azure Container Apps Sandboxes; concept: scale-to-zero; decision: workload feature selection.

### Claims and evidence

- Microsoft's September 23 announcement describes Container Apps Express as generally available: deployment starts with an image, region, and application configuration without a separately configured environment. The service runs on Container Apps Sandboxes and the announcement describes scale-to-zero and startup optimized for sub-second performance. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-azure-container-apps-express-ga-boundaries.md)
- Express offers a focused feature subset; Microsoft directs workloads requiring greater networking control, GPU compute, advanced configuration, or Dapr toward standard Container Apps environments. The captured region count and startup descriptions are publication-time vendor statements, not local measurements or a current region inventory. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-azure-container-apps-express-ga-boundaries.md)

### Explicit relationships

Express uses Container Apps Sandboxes; deployment selection depends-on required network, compute, and runtime features. See [[edge-ai-and-ai-infrastructure-2026]] for the sandbox lifecycle boundary.

### Decision and quality notes

Official announcement summary. Evaluate a simple API only after checking required features and regional support; no guaranteed latency or full Container Apps feature parity is inferred. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which simple HoneyDrunk APIs fit Express networking, compute, runtime, and regional limits, and what measured startup and scaling behavior qualifies deployment? See [[indexes/gaps]].


## 2026-09-27: Authorization and postconditions belong in trusted execution services

### Typed entities

project: Azure; concept: operation authorization; concept: delayed approval; concept: downstream idempotency; concept: observable postcondition.

### Claims and evidence

- The Azure design guide puts identity, tenant scope, retrieval permissions, argument validation, and exact-operation authorization in trusted services. Delayed approval binds requester, target, parameters, and expiry, while execution rechecks current permissions and state. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-azure-agent-service-authorization-verification.md)
- The guide distinguishes single-use approvals from downstream idempotency, and a pre-update read from an atomic conditional write. A verified management property does not prove network containment. Results retain submitted, pending, failed, and unknown states when completion is not established. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-azure-agent-service-authorization-verification.md)

### Explicit relationships

Agent execution depends-on service-enforced authorization; retry safety depends-on downstream idempotency or reconciliation. See [[ai-agent-identity-and-workload-auth]] and [[distributed-systems-patterns]].

### Decision and quality notes

Illustrative design guidance, not locally executed or independently demonstrated security guarantees. September 15 is the captured publication date; later discovery does not make it a new release. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Do HoneyDrunk tool services bind approvals to exact operations, recheck current authority, reconcile uncertain effects, and verify postconditions without treating a pre-read as atomic enforcement? See [[indexes/gaps]].


## 2026-09-27: Capacity retries preserve campaign state and distinguish failure classes

### Typed entities

project: Azure Managed Redis; library: PowerShell; concept: bounded retry campaign; concept: persistent attempt budget; concept: capacity acquisition.

### Claims and evidence

- The author's poller rotates actual creation attempts through approved region/SKU combinations. The capture says validation does not establish capacity and reports no capacity-reporting API; success creates a billable resource rather than reserving capacity. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-azure-redis-bounded-capacity-retries.md)
- Persistent state records the candidate before creation and retains rate limits and lifetime attempt count across restarts. Capacity refusals permit controlled continuation; quota, configuration, permission, attempt-limit, and unknown failures stop. Pending creation is not blindly repeated, and exit codes separate success, deferral, exhaustion, and errors. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-azure-redis-bounded-capacity-retries.md)

### Explicit relationships

Capacity acquisition uses real resource creation; bounded retries depend-on durable campaign state and failure classification. See [[distributed-systems-patterns]].

### Decision and quality notes

Unsupported sample tooling; it can delete a failed resource with the configured name. Dedicated naming and code review are prerequisites to any trial. Publication metadata says September 15 while RSS says September 17; neither proves current API availability. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which approved region/SKU set, dedicated names, lifetime attempt and cost limits, restart recovery, pending-state reconciliation, and stop conditions would qualify a HoneyDrunk capacity-acquisition campaign? See [[indexes/gaps]].


## 2026-09-27: SRE Agent evaluation must include routing and final delivery

### Typed entities

project: Azure SRE Agent; concept: incident routing; concept: skill applicability; concept: default tool access; concept: approval backlog.

### Claims and evidence

- Microsoft recommends response-plan filters, applicable skills, accessible telemetry, and custom agents for recurring problem classes. An empty custom-agent tool list means default access, not zero access; identity permissions remain the outer boundary. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-azure-sre-agent-routing-and-completion.md)
- The guide separates routine investigation from consequential changes and recommends exercising a scenario through final delivery before attaching a live queue. Routing, evidence access, permissions, and approval backlog can explain incomplete work without establishing a model failure. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-azure-sre-agent-routing-and-completion.md)

### Explicit relationships

Incident completion depends-on routing, evidence access, identity permissions, and approval handling. SRE Agent uses skills to describe applicability and decision steps. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor guidance with observational comparisons across different agents and evaluation rules, not controlled evidence of performance gains. This does not authorize removing approval gates. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Can a representative HoneyDrunk incident reach final delivery with intended routing, telemetry, effective default tools, identity permissions, and consequential-action approvals before a live queue is connected? See [[indexes/gaps]].


## 2026-09-28: Recall approvals bind authority to a specific mutation

### Typed entities

person: Lee Stott; project: Microsoft Foundry; concept: approval binding; concept: idempotent replay; concept: optimistic concurrency.

### Claims and evidence

- Stott's synthetic recall sample gives specialists narrow read tools while deterministic application code controls approvals and inventory changes. Tool annotations describe behavior but do not enforce authorization. Approvals bind an authenticated actor, resource, operation, session generation, and validity period; domain logic makes replay idempotent. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-agent-approval-and-mutation-boundaries.md)
- Actor-specific Blob state uses ETags to reject conflicting writes. The hosted path rejects partial or failed responses, distinguishes local fallback from cloud execution, and acknowledges unavailable workflow traces; historical evaluations still need rerunning against the deployed version. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-agent-approval-and-mutation-boundaries.md)

### Explicit relationships

Inventory mutation depends-on application authorization; state persistence uses ETag conflict checks. See [[ai-coding-agent-security]] and [[distributed-systems-patterns]].

### Decision and quality notes

Developer demonstration with fictional data, not production control evidence. The local audit is not tamper-evident; deployment, load, recovery, and audit integrity require separate validation. This extends the existing service-side authorization section without establishing end-to-end atomicity. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Which approval expiry, session-change, replay, conflicting-write, failed-response, and recovery cases establish the boundaries of a HoneyDrunk consequential-action service? See [[indexes/gaps]].


## 2026-09-28: Functions connector workflows separate connection management from domain logic

### Typed entities

project: Azure Functions; project: Azure Managed Connectors; project: Content Understanding; concept: Connector Namespace; concept: deterministic routing.

### Claims and evidence

- Microsoft demonstrates a document workflow in which a SharePoint event supplies file properties, a typed client fetches content, Content Understanding extracts text and layout, deterministic C# rules route the result, and Teams receives an Adaptive Card. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-azure-functions-managed-connector-pattern.md)
- Connector Namespace manages connections and tokens while application code owns processing and errors. The captured announcement calls the Functions integration public preview and recommends considering Logic Apps when connector orchestration dominates custom code. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-azure-functions-managed-connector-pattern.md)

### Explicit relationships

The document workflow uses managed connections and deterministic routing; deployment depends-on supported language, hosting, and region combinations. See [[azure-service-bus-and-functions-messaging]].

### Decision and quality notes

Vendor preview sample, not a deployment guarantee. Article publication is September 22 while RSS says September 24. This extends the earlier App Service trigger example; it does not remove receiving-endpoint authentication requirements. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Which supported connector operations, Functions hosting and language combinations, callback authentication, error paths, and domain logic justify Functions versus Logic Apps for a HoneyDrunk integration? See [[indexes/gaps]].


## 2026-09-29: Recovery objectives depend on changing application dependencies

### Typed entities

project: Azure Infrastructure Resiliency Manager; concept: recovery objective; concept: dependency drift; concept: model fallback; concept: failover validation.

### Claims and evidence

- Microsoft illustrates why zone distribution and replication can still fail when health checks or encryption keys depend on the affected zone or region. It adds throttling, model withdrawal, and unacceptable AI operating cost to the failure cases that architecture review should consider. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-azure-resilience-drift-and-recovery-dependencies.md)
- The article connects application health, explicit recovery objectives, dependency analysis, staged rollout, exercised failover, and deterministic verification around agent behavior. It describes Infrastructure Resiliency Manager as a public preview with workload-dependent, incomplete assessment coverage. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-azure-resilience-drift-and-recovery-dependencies.md)

### Explicit relationships

Application recovery depends-on health, key access, and model dependencies; resilience verification uses exercised failover paths. See [[distributed-systems-patterns]].

### Decision and quality notes

Vendor architecture guidance and preview description. An assessment or generated remediation does not establish that a local recovery objective has been met. No HoneyDrunk recovery capability is inferred. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which health, encryption-key, model, cost, and regional dependencies must HoneyDrunk recovery exercises validate as deployments change? See [[indexes/gaps]].


## 2026-09-29: VM lifecycle stages separate continued operation from replacement capacity

### Typed entities

project: Azure Virtual Machines; project: Azure Advisor; project: Azure Service Health; concept: VM lifecycle; concept: capacity planning; concept: retirement.

### Claims and evidence

- Microsoft describes Current, Extended, End-of-life, and Retirement stages for general-purpose, memory-, compute-, and storage-optimized VM families. Current is recommended for new deployments; Extended and End-of-life retain support while migration planning, quotas, deployment capacity, reservations, or pricing options can change. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-azure-vm-lifecycle-capacity-and-retirement.md)
- At Retirement, provisioning ends, existing instances are deallocated, and support and SLA coverage cease. The policy allows product, region, and operational exceptions; Advisor and Service Health help identify affected resources and transitions. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-azure-vm-lifecycle-capacity-and-retirement.md)

### Explicit relationships

Capacity planning depends-on VM family, region, and lifecycle stage; migration tracking uses Advisor and Service Health. See [[edge-ai-and-ai-infrastructure-2026]].

### Decision and quality notes

General vendor policy, not a retirement notice for every series or proof that a running VM can be replaced. Apply family- and region-specific evidence before choosing a migration date. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which HoneyDrunk VM families and regions have lifecycle transitions that affect replacement capacity, quota, purchasing options, or recovery plans? See [[indexes/gaps]].


## 2026-09-30: Designing agent-first platforms: What changes when agents do the work

### Typed entities

project: Microsoft Foundry; project: Azure Container Apps Sandboxes; concept: agent identity; concept: execution isolation.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-azure-agent-governance-execution-separation.md) records the following attributed summary:

Microsoft describes separating agent governance in Foundry from code execution in Azure Container Apps Sandboxes. Agent identity, scoped permissions, traces, and evaluation remain governance responsibilities, while each execution receives an isolated microVM environment with controlled access and pause/resume support. Customer examples illustrate per-engagement and per-user workspaces.

### Capture interpretation for HoneyDrunk

For HoneyDrunk, model agent identity and task execution as separate layers, with explicit policy and trace continuity across the boundary. Isolation, startup performance, scale, and credential handling are vendor-described capabilities; verify them against the selected service configuration and workload.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Agent execution uses isolated environments; governance depends-on identity, scoped policy, and trace continuity. See [[ai-coding-agent-security]].

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which identity, credential, trace, pause/resume, and isolation tests qualify the selected HoneyDrunk sandbox configuration? See [[indexes/gaps]].


## 2026-09-30: Azure SDK Release (September 2026)

### Typed entities

library: Azure AI Search SDK; library: Npgsql; project: Entra ID; concept: preview API compatibility.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-azure-sdk-september-preview-and-auth-upgrades.md) records the following attributed summary:

Microsoft’s September SDK roundup highlights Azure AI Search previews targeting the 2026-08-01-preview service API, including knowledge-source and retrieval changes. Earlier preview consumers need to review changed listing parameters; the post distinguishes these changes from stable Python APIs. The .NET Entra ID authentication extension for Npgsql reaches its first stable release. The parallel JavaScript authentication library requires Node.js 22. The Rust Storage SAS release normalizes signed paths containing backslashes and changes a preview import.

### Capture interpretation for HoneyDrunk

For HoneyDrunk, evaluate PostgreSQL identity integration and test preview API compatibility separately from stable package upgrades.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

SDK upgrades depend-on service API and runtime compatibility; PostgreSQL authentication uses Entra ID integration. See [[azure-sdk-for-rust]].

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which pinned Search previews, Npgsql identity packages, Node runtimes, and SAS path tests qualify HoneyDrunk upgrades? See [[indexes/gaps]].


## 2026-10-03: September azd releases expose dependency and deployment controls

### Typed entities

project: Azure Developer CLI; library: azd 1.33.0 through 1.34.2; file: azure.yaml; concept: extension contract.

### Claims and evidence

The September release roundup reports dependency-aware extension uninstall, stable/preview versioned gRPC contracts, top-level infrastructure/service layers, per-phase concurrency limits, and external authentication via Unix sockets or Windows named pipes. Fixes address compatible extension selection, concurrent startup, ACR build/log failures, disabled-service conditions, invalid YAML, and concurrent .NET publish artifacts. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-everything-released-in-september-2026-for-azure-developer-cli.md)

### Explicit relationships

azd deployment depends-on version-compatible extensions and phase limits; authentication uses external hosts. See [[pipeline-template-contracts]].

### Decision and quality notes

Official release roundup; preview principal APIs are separate from stable contracts. Linked templates and PRs were not independently ingested or exercised. Redirect warnings and archived-template warnings are controls, not a complete supply-chain guarantee. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which pinned azd versions, disabled-service cases, authentication hosts, and concurrent publish tests qualify HoneyDrunk deployment upgrades? See [[indexes/gaps]].


## 2026-10-03: Foundry model selection measures successful-task cost and serving constraints

### Typed entities

project: Microsoft Foundry; library: GPT-6 Astra; library: GPT-6 Sol; library: GPT-6 Luna; concept: task cost.

### Claims and evidence

Microsoft's September 22 announcement positions Astra for demanding reasoning/action, Sol for general production workflows, and Luna for high-volume extraction, summarization, and routing, while recommending workload evaluations and cost per task. It describes Standard serving for all three, Provisioned Throughput for Astra/Sol, and Priority Processing for Sol with deployment/location-specific availability. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-gpt-6-astra-sol-and-luna-for-production-agents-in-microsoft-foundry.md)

### Explicit relationships

Model routing depends-on workload evaluation and serving constraints. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Archived vendor positioning and availability claims, not a current tenant entitlement or HoneyDrunk benchmark. Pricing tables and misdirected model links are not promoted as current rates/specs. Capability, locality, throughput, and total task cost must be verified separately. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk tasks and deployment locations qualify Astra/Sol/Luna routing using success rate, latency, and cost including failed attempts? See [[indexes/gaps]].


## 2026-10-03: Foundry capability stages stay distinct in continuous agent optimization

### Typed entities

project: Microsoft Foundry; library: Microsoft Agent Framework; concept: voice agent; concept: long-running resilience; concept: tool discovery.

### Claims and evidence

The September 24 roundup describes voice agents, hosted long-running resilience, and Insights as public previews; hosted Toolboxes, tool search, A2A, and Routines are described as GA, with prompt-agent Toolboxes in preview. Rubric evaluator, trace/synthetic dataset generation, and Agent optimizer GA are announced for later that month; Foundry Toolkit voice support and October AI Gateway integration remain forthcoming in the capture. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-ship-agents-faster-with-expanded-model-choice-voice-agents-and-continu.md)

superseded-by: [hosted resilience GA announcement](#2026-11-07-foundry-managed-harness-preview-and-hosted-recovery-have-different-contracts), 2026-11-07T09:06:49-05:00; only the hosted long-running resilience preview status is superseded by the more recent October 28 first-party announcement. The September claim remains above as history; voice/Insights and other capabilities retain their separately evidenced status.

### Explicit relationships

Optimization uses production traces and held-out evaluation; long-running work depends-on checkpoint recovery and runtime controls. See [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

Official roundup with prospective milestones: elapsed dates do not prove shipment. Reported token savings are internal tool-search evaluations; model availability, egress policy, identity lifecycle enforcement, and runtime recovery need tenant/version tests. Customer outcomes are not generalized. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which Foundry preview/GA milestones, recovery gates, tool-discovery permission tests, and held-out optimization regressions are verified for HoneyDrunk? See [[indexes/gaps]].


## 2026-10-04: Infrastructure decisions stay inside deterministic constraints

### Typed entities

project: Pulumi GeoDeploy; project: Jev; library: Pulumi Automation API; concept: closed-set decision.

### Claims and evidence

Pulumi describes GeoDeploy separating deterministic TypeScript pricing/bin-packing, Jev selections from priced candidates, and curated Pulumi provisioning. Code checks confidence gates and candidate membership, audits decisions, and falls back deterministically on AI-path errors. CPU-based monitor mode is a demonstrator; the article calls for additional production signals. Model confidence does not independently establish residency, capacity, authorization, or safe provisioning. confidence: 1 source, last-confirmed 2026-10-04 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-04-rss-self-driving-infrastructure-with-pulumi-and-jev.md)

### Explicit relationships

Provisioning depends-on deterministic constraints and curated modules; AI selection uses closed candidate sets and audited fallback.

### Decision and quality notes

Single authored source; source-specific claims remain provisional. Related reports and derived queries add no independent confirmation. No HoneyDrunk integration or independently reproduced outcome is established. Open question: Which independently enforced residency, budgets, approvals, capacity, rollback, and workload signals qualify a HoneyDrunk infrastructure decision prototype? See [[indexes/gaps]].


## 2026-10-10: Managed connectors extend code-first Functions in public preview

### Typed entities

project: Azure Functions; project: Azure Connector Namespace; library: Connector SDK; concept: managed connection.

### Claims and evidence

Microsoft reports public-preview Functions integration with Connector Namespace for .NET isolated, Python, and Node.js, exposing connector triggers and typed action clients. Its RFP example retrieves SharePoint content, uses Content Understanding, applies deterministic routing, and posts a Teams card. The namespace manages service connections; application code still owns processing and error handling. Hosting-plan and regional support require the versioned availability documentation. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-connect-azure-functions-to-more-services-with-managed-connectors.md)

### Explicit relationships

Azure Functions uses Connector Namespace for managed connections; document routing uses deterministic application rules. See [[azure-service-bus-and-functions-messaging]].

### Decision and quality notes

Preview sample, not deployed integration evidence. One code fragment has an existing redaction marker; no repaired code is inferred. Logic Apps remains the source-suggested option for predominantly visual connector orchestration. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which connector languages, plans, regions, identity grants, event delivery guarantees, and connection-failure tests qualify HoneyDrunk code-first integration? See [[indexes/gaps]].


## 2026-10-10: Dynamic Workflows permit async tools while retaining durable execution limits

### Typed entities

project: Azure Functions Hosted Skills; project: Durable Functions; project: Durable Task Scheduler; library: azurefunctions-agents-runtime; concept: workflow DAG; concept: idempotency key.

### Claims and evidence

Microsoft describes a public-preview runtime in which an LLM submits a typed DAG and Durable Functions executes it outside the planning loop. Workflow tools accept one dictionary argument, return JSON-serializable values, and may be synchronous or asynchronous. Activities execute at least once; a stable per-task idempotency key supports downstream deduplication. Only WorkflowRetryableError is retried for workflow tools, and decorator retry/timeout policy takes precedence over generated policy. Stateless tools must not depend on turn-local memory or files. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-dynamic-workflows-in-azure-functions-hosted-skills-durable-ai-led-work.md)

The source describes pre-start DAG validation and activity-time authorization against deployed policy, session-scoped workflow access, and persisted execution policy for replay. Preview limits include 50 nodes, 10 parallel tasks, 10 active workflows per session, and waits up to 24 hours. Direct workflow tools are Python decorators; MCP/shell operations require wrappers or permitted leaf subagents. Plans cannot be rewritten in flight and have no built-in human question/answer suspension. start_workflow returns an ID; result retrieval or explicit delivery is separate. Subagent/tool LLM calls and durable storage remain chargeable. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-dynamic-workflows-in-azure-functions-hosted-skills-durable-ai-led-work.md)

### Explicit relationships

Dynamic Workflows uses Durable Functions and allowlisted tools; repeated side effects depend-on receiving-end idempotency. This newer handler contract supersedes the earlier synchronous-only claim. See [[distributed-systems-patterns]].

### Decision and quality notes

Official preview specification, not crash/security tests. Its structured synthetic benchmark reports identical outputs and median results from three paired runs per size; token/latency savings do not generalize to exploratory work. The onboarding example mentions waiting for approval, but the explicit limitation says there is no human-in-the-loop; a timer alone is not an approval protocol. The concluding expression-language sentence is ambiguous; use the explicit strict equals/not_equals contract instead. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned Hosted Skills version and async/retry/idempotency, policy-revocation, session-isolation, result-delivery, and external-approval tests qualify a Lore workflow? See [[indexes/gaps]].


## 2026-10-12: Python Agent bindings keep invocation and durable replay under application control

### Typed entities

project: Azure Functions; project: Durable Functions; library: Microsoft Agent Framework; concept: bounded reasoning; file: .agent.md instruction file.

### Claims and evidence

- Microsoft describes preview Python Agent bindings requiring Python 3.13 or later and Microsoft Agent Framework as the only supported provider in this capture. A handler receives an Agent built from raw Markdown instructions and an invocation-owned client factory, then explicitly invokes it. Instruction files do not parse model configuration or YAML front matter; deterministic application code retains input, authorization, and output responsibilities. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-bring-agentic-reasoning-to-python-function-apps-with-azure-functions-a.md)
- The Durable integration schedules an extension-managed activity through context.call_agent(), records its result in orchestration history, and reuses that result on orchestrator replay. Live clients and credentials are scoped to an invocation and closed on success, failure, or cancellation; cached definitions are separate from live resources. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-bring-agentic-reasoning-to-python-function-apps-with-azure-functions-a.md)

### Explicit relationships

Agent bindings use Microsoft Agent Framework; durable replay depends-on recorded activity results. Application policy uses deterministic validation around bounded model calls. See [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

Official preview walkthrough, not local failure or security testing. Replay reuse is not an exactly-once guarantee for external side effects. The sample field-selection helper is not complete schema validation or authorization. This binding API is distinct from Hosted Skills Dynamic Workflows and does not supersede that API contract. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned Agent binding version, schema/auth checks, resource cleanup, cancellation, replay, and repeated-side-effect tests qualify a HoneyDrunk Python workflow? See [[indexes/gaps]].


## 2026-10-12: Captured azd Copilot setup separates interactive approval from automatic repair

### Typed entities

project: Azure Developer CLI; project: GitHub Copilot; library: GitHub CLI; file: azure.yaml; concept: automatic retry.

### Claims and evidence

- Microsoft's April 21 article describes azd 1.23.11-or-later prerequisites, Copilot access and GitHub CLI, with preview project setup that checks a clean worktree, obtains MCP tool consent, and offers configuration/infrastructure changes for approval. Error handling offers explanations, guidance, or repair; separate configuration can enable automatic fixes and retry. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-github-copilot-meets-azure-developer-cli-ai-assisted-project-setup-and.md)

### Explicit relationships

azd scaffolding uses Copilot and MCP tools; repair authority depends-on error-handling configuration and cloud identity. See [[ai-coding-agent-security]].

### Decision and quality notes

Older vendor article captured in October, not a new October feature or current CLI verification. Interactive consent and configurable automatic repair describe different modes, not a contradiction. Approval in the default flow does not establish unattended safety or authorize infrastructure changes. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which azd version, environment scope, effective repair settings, no-prompt behavior, and deployment retry tests preserve HoneyDrunk approval boundaries? See [[indexes/gaps]].


## 2026-10-16: Container Apps guidance makes reliability and cost workload-specific

### Typed entities

project: Azure Container Apps; concept: availability zone; concept: readiness probe; concept: revision rollout; concept: private ingress; concept: egress policy.

### Claims and evidence

- The captured Microsoft architecture guide connects replica/zone choices, health probes, autoscaling, resource limits, and load/failure testing to workload reliability targets. It describes revision-based canary or blue-green rollout and repeatable infrastructure configuration as operational practices. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-web-architecture-best-practices-for-azure-container-apps.md)
- Its security guidance combines managed identity, Key Vault, private connectivity, outbound controls, and scrubbed telemetry. Additional ingress, isolation, and compute options are tradeoffs to validate against workload needs rather than a blanket configuration. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-web-architecture-best-practices-for-azure-container-apps.md)

### Explicit relationships

Container Apps reliability depends-on capacity, health checks, and tested recovery; private ingress complements separately enforced egress policy. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official architecture snapshot modified September 23, not evidence of HoneyDrunk configuration or acceptance. Broad claims about zero idle cost, automatic isolation, or instrumentation-free telemetry are not promoted as guarantees; storage support, session lifecycle, and signal coverage require feature-specific verification. No resource creation is authorized by this research. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk SLO, load/failover, revision rollback, network, telemetry, and measured-cost tests justify selected Container Apps settings? See [[indexes/gaps]].


## 2026-10-16: Container Apps permission review includes secret-use authority

### Typed entities

project: Azure Container Apps; project: Azure Key Vault; concept: managed identity; concept: job start permission; concept: secret-use authority.

### Claims and evidence

- The captured Microsoft security overview distinguishes system-assigned identity lifecycle from independently managed user-assigned identities and recommends Key Vault-backed secrets and least privilege. App secrets are scoped at application level, separate from individual revisions. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-web-security-overview-for-azure-container-apps.md)
- It warns that wildcard role actions can include listSecrets, returning plaintext values. For jobs, start permission can permit use of known job secrets and identities available to containers even when a custom role omits listSecrets. Removing direct secret-read permission therefore does not establish absence of secret-use authority. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-web-security-overview-for-azure-container-apps.md)

### Explicit relationships

Effective job authority depends-on executable workloads, available identities, and secret references; least privilege uses the full permission surface. See [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Official security snapshot modified September 11. This and the architecture guide share a publisher and are not independent verification. No effective-role audit, credential access, or rotation was performed; confidential-compute and token-store descriptions do not prove a deployed privacy boundary. Source-specific claims remain provisional; derived queries add no independent support. Open question: Do HoneyDrunk Container Apps role tests cover wildcard secret reads, job-start secret use, managed-identity scope, and revision-independent secret exposure? See [[indexes/gaps]].


## 2026-10-16: Container Apps scaling needs a viable wake-up path and validated configuration

### Typed entities

project: Azure Container Apps; library: KEDA; concept: revision; concept: event scaling; concept: managed identity; concept: replica target.

### Claims and evidence

- The captured Microsoft guide says scaling-rule edits create revisions, multiple rules can trigger scale-out, and event-driven app rules differ from jobs. Apps without ingress need a custom wake-up rule or a positive minimum replica count; otherwise scaling to zero leaves no restart trigger. CPU/memory and event policies require workload-specific review. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-web-set-scaling-rules-in-azure-container-apps.md)
- The guide documents custom-scaler defaults of 30-second polling and 300-second cooldown, with polling not applying to HTTP/TCP and a specific note limiting cooldown to the final replica-to-zero transition. Scale-down stabilization is a separate mechanism. Replica counts are targets, and maintenance may temporarily add replicas. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-web-set-scaling-rules-in-azure-container-apps.md)
- For supported Azure scaler resources, managed identity avoids storing connection secrets. The capture notes multiple-revision behavior, recommends single mode for non-HTTP event rules, and distinguishes Container Apps app rules from job execution triggers. It does not prove that scale-to-zero eliminates all environment/storage costs. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-web-set-scaling-rules-in-azure-container-apps.md)
- Source contradiction: several Bicep examples reverse the intended limits to maxReplicas 0 / minReplicas 5, and the TCP Bicep example incorrectly places the connection setting under http. The same capture's prose, ARM examples, and CLI examples instead use min 0 / max 5 and a TCP rule. The consistent examples are the more-likely intent; malformed Bicep is not a deployable reference. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-web-set-scaling-rules-in-azure-container-apps.md)

### Explicit relationships

Autoscaling depends-on reachable triggers, supported identity, and tested capacity; immutable revisions preserve prior rule configurations. See [[distributed-systems-patterns]].

### Decision and quality notes

Official captured page modified May 20, with internally inconsistent snippets. superseded-by: [consistent scaling interpretation](#2026-10-16-container-apps-scaling-needs-a-viable-wake-up-path-and-validated-configuration), 2026-10-16T17:04:49-04:00; malformed Bicep interpretation is superseded by mutually consistent prose/ARM/CLI evidence within this source, preserving the rejected example above. This is a documented inference, not executed Bicep validation. Ambiguous HTTP concurrency wording and version-sensitive limits require primary refresh before implementation. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned Container Apps/KEDA tests verify wake-up from zero, bounds/schema, HTTP metric semantics, identity, cooldown versus stabilization, and measured full cost? See [[indexes/gaps]].


## 2026-10-17: Extraction confidence prioritizes review within a calibrated scope

### Typed entities

project: Azure Content Understanding; concept: grounding; concept: field calibration; concept: held-out document; concept: blank-value policy; decision: review routing.

### Claims and evidence

- Microsoft describes grounding extracted fields in source evidence and using a separate shared confidence model as a risk-ranking signal. Workflow owners calibrate thresholds by document family/version/source and field against human-checked examples; they do not retrain that service model. Empty results need a separate policy, and fields without useful error separation stay in review. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-web-from-extraction-to-action-using-grounding-and-confidence-to-build-reli.md)
- The customer evaluation used over 22,000 fields from over 1,000 documents and a held-out set. Its targeted selection covered over 80% of known errors with 41% fewer selected field values, but every field and classification still received human review. The source says Content Understanding v1 supplies no classification confidence; neither the 41% figure nor the opening broader marketing claim establishes staff-time savings or straight-through processing. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-web-from-extraction-to-action-using-grounding-and-confidence-to-build-reli.md)

### Explicit relationships

Review routing depends-on field-specific calibration and grounding; continuing validity depends-on held-out checks and drift monitoring. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Vendor customer account. Public receipt-lab calibration results are distinct from held-out customer outcomes. Sample unflagged results as well as flagged ones; revalidate on document, schema, analyzer, or model changes. The three related Microsoft captures reinforce calibration guidance but are not independent validation. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which HoneyDrunk document policy has field/type-specific held-out calibration, explicit blank handling, review of unflagged samples, and revalidation after service/model changes? See [[indexes/gaps]].


## 2026-10-17: Container Apps diagnosis starts with revision and replica evidence

### Typed entities

project: Azure Container Apps; project: Azure Monitor; concept: revision health; concept: replica logs; concept: secret refresh; concept: managed-identity lifecycle.

### Claims and evidence

- The Microsoft guide branches diagnosis by failure stage: image/template failures before revision creation, crash/probe/init failures in an existing revision, then configuration/identity and ingress/traffic problems. System, console, and HTTP logs expose different evidence and replica fields; HTTP logs require environment diagnostic settings. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-web-troubleshoot-common-deployment-failures-in-azure-container-apps.md)
- The guide distinguishes application-scoped secrets from revision-scoped environment references: ordinary app-secret updates do not create a revision and need restart/new revision to take effect. Unversioned Key Vault references have a separate retrieval/active-revision restart mechanism. Init identity access depends on environment type and identitySettings; role propagation and managed-identity authorization caching are different delays. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-web-troubleshoot-common-deployment-failures-in-azure-container-apps.md)

### Explicit relationships

Deployment diagnosis uses revision and replica evidence; secret availability depends-on reference, identity, network, and lifecycle configuration. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official captured troubleshooting guide, no live Azure inspection. Treat remediation commands as context-dependent proposals, not authorization to expose ingress, enable registry admin, shift all traffic, increase resources, or print secrets. Exact default-probe values and CLI/schema compatibility were not independently checked and are not promoted as deployment defaults. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which HoneyDrunk Container Apps runbook verifies revision/replica log fields, effective probes, identity lifecycle, secret refresh, and reversible traffic recovery on its pinned configuration? See [[indexes/gaps]].


## 2026-10-23: Container Apps identity lifecycle controls token availability separately from role grants

### Typed entities

project: Azure Container Apps; project: Microsoft Entra ID; concept: system-assigned identity; concept: user-assigned identity; concept: identity lifecycle; concept: target authorization.

### Claims and evidence

- The captured Microsoft guide distinguishes system-assigned identity lifetime from independent user-assigned identities. Assigning an identity does not itself grant target-resource permissions; application tokens represent the workload rather than an end user. Ordinary identity edits do not automatically restart an app or create a revision, with a documented exception for apps deployed before April 11, 2022. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-web-managed-identities-in-azure-container-apps.md)
- Init-container access depends on environment type: the capture allows it for consumption workload profiles, but excludes consumption-only and dedicated workload-profile environments. identitySettings can restrict availability to Init, Main, All, or None; None still permits platform uses such as registry pull, scaling, and Key Vault references without exposing tokens to application code. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-web-managed-identities-in-azure-container-apps.md)
- The guide notes resource-URI authorization caching around 24 hours with no supported forced refresh, distinct from role-assignment propagation. User-assigned credentials require explicit client selection. Supported scale rules select identity instead of secret-based auth; exact schema/API compatibility remains a deployment-specific check. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-web-managed-identities-in-azure-container-apps.md)

### Explicit relationships

Container Apps identity access depends-on environment type and lifecycle settings; resource access depends-on target grants and workload identity. See [[ai-agent-identity-and-workload-auth]] and [[cloud-data-platforms-and-analytics]].

### Decision and quality notes

Official documentation capture with unknown publication date; October 21 is the clipping date only. Corroborates the October 17 troubleshooting guide, but the shared publisher is not independent validation. Lifecycle None does not revoke resource grants or prove immediate revocation of already issued tokens. The illustrative template contains placeholders and a trailing comma and is not copied as deployable JSON. No Azure resource or role was inspected or modified. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which Container Apps environment and pinned API tests prove init/main token availability, explicit user-assigned selection, platform-only identity use, target least privilege, and acceptable revocation/cache delay? See [[indexes/gaps]].


## 2026-10-23: Blue-green traffic rollback does not restore shared application state

### Typed entities

project: Azure Container Apps; concept: active revision; concept: revision label; concept: traffic weight; concept: blue-green deployment; concept: rollback.

### Claims and evidence

- The captured guide combines multiple active revisions, deterministic revision suffixes, labels, and explicit traffic weights. A candidate with zero weighted app traffic remains reachable through its label-specific hostname for tests; zero weight is not an access-control boundary. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-web-blue-green-deployment-in-azure-container-apps.md)
- Source inconsistency retained: the rollback CLI comment says send traffic to green, but its actual weights are blue=100/green=0 and the surrounding prose/ARM example describe restoring blue. Those mutually consistent instructions establish the intended rollback direction. Reassigning traffic does not undo database, secret, queue, or other external-state mutations. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-web-blue-green-deployment-in-azure-container-apps.md)

### Explicit relationships

Blue-green routing uses revision labels and weights; rollback safety depends-on compatible shared state and target-revision health. See [[distributed-systems-patterns]] and [[api-testing-and-verification]].

### Decision and quality notes

Official snapshot with unknown original publication date, illustrative old/preview API versions, and no deployment validation. superseded-by: [blue rollback interpretation](#2026-10-23-blue-green-traffic-rollback-does-not-restore-shared-application-state), 2026-10-23T18:55:13-04:00; the incorrect green comment is superseded by actual weights and consistent prose/ARM evidence, with the rejected comment preserved above. Test labels, secrets, schema compatibility, background workers, and in-flight work before a traffic change. No external ingress, resource, revision, or traffic was changed. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which blue-green release verifies label access controls, candidate health, shared schema/secret compatibility, background processing, in-flight requests, and rollback beyond restoring traffic weights? See [[indexes/gaps]].


## 2026-10-23: Secret lifecycle and execution permission extend beyond direct secret reads

### Typed entities

project: Azure Container Apps; project: Azure Key Vault; concept: listSecrets permission; concept: job execution template; concept: secret reference; concept: rotation; concept: revision lifecycle.

### Claims and evidence

- The guide defines app-scoped secrets outside revisions: ordinary value edits do not create revisions or automatically refresh running instances. Versionless Key Vault references have a separate documented retrieval/restart mechanism; secret-reference wiring is distinct from the source value and selected identity. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-web-manage-secrets-in-azure-container-apps.md)
- Wildcard operational roles can include plaintext listSecrets access. Job start permission can also enable a caller-controlled execution template to use known job secrets and available managed identities even without listSecrets. Effective resource scope and usable execution authority must therefore be reviewed alongside direct read permissions. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-web-manage-secrets-in-azure-container-apps.md)
- Secrets can feed environment variables, scale rules, or selected/all mounted secret files. The guide recommends removing references and deactivating referencing revisions before deletion. Key Vault resolution depends on managed identity, target grants, enabled source values, and network reachability. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-web-manage-secrets-in-azure-container-apps.md)

### Explicit relationships

Secret exposure depends-on effective role and execution authority; safe rotation depends-on reference type, identity, refresh, and revision behavior. See [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Official snapshot with unknown publication date; corroborates earlier Microsoft security/troubleshooting captures without independent replication. Example ARM fragments contain missing expression brackets/annotations and are not deployable templates; versioned URLs in docs are not HoneyDrunk policy to pin secret versions. Exact refresh interval and tool support need current target checks. No secret was listed/read, permission granted, or resource changed; example values and identity IDs were not copied. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which secret-rotation and job-authority checks prove least-privilege effective permissions, revision refresh, selected volume exposure, safe removal, network failure behavior, and controlled execution-template overrides? See [[indexes/gaps]].


## 2026-10-25: Finite Container Apps jobs require explicit execution authority and queue semantics

### Typed entities

project: Azure Container Apps jobs; project: KEDA; project: Azure Storage Queue; project: Azure Container Registry; concept: execution template; concept: job replica; concept: at-least-once processing; decision: job start authority.

### Claims and evidence

- The jobs guide distinguishes continuously running apps from finite executions triggered manually, by UTC five-field cron, or by event-scale polling. Parallelism is replicas per execution; completion count is successful replicas required. Replica timeout can expire before retry attempts finish, and long-running replicas may be interrupted by platform maintenance, requiring retry-safe at-least-once work. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-jobs-in-azure-container-apps.md)
- Jobs Operator and Contributor wildcard action grants include plaintext listSecrets access. Even a custom role omitting listSecrets but allowing start can submit an overriding execution template that uses known job secrets and available managed identities. A supplied template replaces the whole template for that execution, not selected fields, and does not rewrite the default job configuration. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-jobs-in-azure-container-apps.md)
- The event-driven tutorial polls queue length every sixty seconds with a maximum ten executions per interval and one-message target. It instructs workers not to delete messages until processing finishes. Queue-depth scaling starts workers but is not an exactly-once per-message delivery guarantee; visibility expiry, worker failure, and duplicate effects still require workload handling. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-tutorial-deploy-an-event-driven-job-by-using-azure-container-apps.md)
- The tutorial uses user-assigned managed identity for private image pull but a connection-string job secret for the queue/scaler. Registry identity therefore does not eliminate queue credential exposure or job-start authority. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-tutorial-deploy-an-event-driven-job-by-using-azure-container-apps.md)
- The jobs reference limits scheduled/event execution history to the most recent hundred results and directs full history to the configured log provider; Dapr and ingress are unsupported. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-jobs-in-azure-container-apps.md)

### Explicit relationships

Job scaling uses event-source volume; safe effects depend-on idempotent processing and message lifecycle. Effective authority depends-on start templates, secrets, and identity availability. See [[distributed-systems-patterns]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Two related official captures with unknown publication dates; they are one publisher, not independent validation. Existing secret-management evidence is corroborated. The jobs guide’s sample advanced ARM fragment has a missing comma and legacy-looking fields, and its scheduled ARM paragraph is mislabeled manual; neither example is adopted as deployable code. Sidecar readiness at startup does not prove downstream service availability or remove general transient-error handling. No Azure resources, permissions, secrets, or executions were accessed. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which finite-worker tests verify template/start authority, identity and queue grants, visibility/duplicate handling, interruption recovery, polling/concurrency limits, complete logs, and target API compatibility? See [[indexes/gaps]].


## 2026-10-27: Container Apps probes measure distinct startup, liveness, and readiness conditions

### Typed entities

project: Azure Container Apps; concept: startup probe; concept: liveness probe; concept: readiness probe; concept: TCP reachability.

### Claims and evidence

- Microsoft distinguishes startup success, ongoing liveness, and readiness to accept requests. HTTP probe success is a status from 200 through 399; TCP success is connection establishment. The capture allows one probe of each type per container and excludes exec, named ports, and gRPC probes. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-health-probes-in-azure-container-apps.md)
- The portal adds default ingress-target TCP probes to the main container when each type is absent, excluding GPU profiles; sidecars receive no automatic defaults. Multiple-revision rollouts should wait for readiness before traffic movement, while single-revision mode shifts automatically once ready. Slow startups need deliberately tuned thresholds. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-health-probes-in-azure-container-apps.md)

### Explicit relationships

Traffic readiness depends-on probe meaning and timing. TCP reachability does not prove dependency or business health. See [[distributed-systems-patterns]].

### Decision and quality notes

Official documentation snapshot with unknown publication date. Its illustrative JavaScript liveness handler sets status without completing the response; do not copy it as executable reference. Dependency-heavy liveness needs separate restart-amplification review. No Azure endpoint was exercised. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned deployment verifies complete probe responses, dependency failure, slow startup, sidecars/GPU exceptions, and readiness-gated traffic without restart amplification? See [[indexes/gaps]].


## 2026-10-27: Revision rollback preserves templates while shared application configuration remains mutable

### Typed entities

project: Azure Container Apps; concept: revision template; concept: application-scope configuration; concept: label routing; concept: readiness gate.

### Claims and evidence

- Microsoft describes immutable revision templates for container images/configuration and scaling changes, while application-scope settings apply across revisions without creating one. Secrets, ingress/traffic/labels, registry credentials, and Dapr settings are application-scoped; changed secret values require restart for a container to see them. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-update-and-deploy-changes-in-azure-container-apps.md)
- Single-revision mode keeps old traffic until provisioning, replica scaling within the new limits, and startup/readiness checks succeed. Multiple-revision mode gives manual activation and traffic control. Labels route directly to one revision independently of weighted application-URL traffic, so zero weight alone does not make a candidate inaccessible. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-update-and-deploy-changes-in-azure-container-apps.md)
- The capture describes a default retained history of 100 inactive revisions and a preview control for that limit. Its introduction says two revision modes while its table includes deployment labels in preview; retain Single and Multiple as the established modes and record label-preview behavior separately until the target API is verified. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-update-and-deploy-changes-in-azure-container-apps.md)

### Explicit relationships

Revision rollback depends-on shared-configuration and data compatibility as well as template history. Label access uses its own route. See [[distributed-systems-patterns]].

### Decision and quality notes

Official snapshot; no deployment, traffic shift, or API migration occurred. Zero-downtime language is a readiness-gated platform behavior, not proof of application correctness, data rollback, or uninterrupted background work. Existing blue-green limits remain in force. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which revision tests verify shared secret/config compatibility, label access, replica readiness, weighted traffic, background work, retained rollback artifacts, and the pinned preview API? See [[indexes/gaps]].


## 2026-10-27: Container Apps HTTP logs add routing evidence with sensitive fields and correlation limits

### Typed entities

project: Azure Container Apps; project: Log Analytics; concept: console log; concept: system log; concept: HTTP log; concept: request correlation; concept: PII.

### Claims and evidence

- Microsoft distinguishes application stdout/stderr and sidecar console logs, platform system logs, and opt-in HTTP ingress logs through environment diagnostic settings. The capture names ContainerAppConsoleLogs_CL, ContainerAppSystemLogs_CL, and ContainerAppHTTPLogs; the HTTP table may appear only after several minutes. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-monitor-logs-in-azure-container-apps-with-log-analytics.md)
- HTTP diagnostics include revision/replica, response details/flags, duration in milliseconds, and upstream attempt count. Status zero means a client disconnect before response start. RequestId can come from the client and is not guaranteed to be a UUID; replica/time-window correlation alone does not prove that every nearby console line belongs to the same request. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-monitor-logs-in-azure-container-apps-with-log-analytics.md)
- Path includes query strings that can contain credentials, and XForwardedFor contains end-user IPs. Captured triage queries are investigation examples; zero observed rows or a coarse error-rate change alone does not establish a routing fault or completed diagnosis. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-monitor-logs-in-azure-container-apps-with-log-analytics.md)

### Explicit relationships

Deployment diagnosis uses revision-specific ingress and application evidence; safe telemetry depends-on redaction, access control, retention, and validated correlation. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official reference; no Azure query, log export, or diagnostic setting was run. The example aggregate count of forwarded chains is not a verified distinct-person count. Raw request IDs, IPs, queries, and customer log content are omitted. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which logging tests verify table delivery, units, revision/replica joins, untrusted request IDs, disconnects/retries, query-string redaction, IP retention, and missing-data alerts? See [[indexes/gaps]].


## 2026-10-27: Container Apps profile selection separates replica elasticity from reserved-node capacity

### Typed entities

project: Azure Container Apps; concept: Consumption profile; concept: Dedicated profile; concept: Flexible preview; concept: reserved runtime capacity; concept: GPU quota.

### Claims and evidence

- Microsoft distinguishes usage-billed Consumption replicas with optional scale-to-zero, per-instance Dedicated reserved pools, and Flexible preview with consumption-style usage plus management fee, single-tenant compute, and no scale-to-zero. The capture requires at least a /25 subnet for Flexible. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-workload-profiles-in-azure-container-apps.md)
- Multiple apps can share profile capacity and runtime reserves reduce allocatable resources below nominal node size. App replica limits and profile-instance scaling therefore need joint capacity planning. Dedicated GPU profiles require environment-creation configuration and capacity requests; region and size availability are specific to the captured snapshot. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-workload-profiles-in-azure-container-apps.md)

### Explicit relationships

Capacity and cost depend-on profile type, placement, replicas, instance limits, runtime reserve, network, and quota. See [[edge-ai-and-ai-infrastructure-2026]].

### Decision and quality notes

Official preview/availability snapshot, not a price quote or live region/quota check. Do not read the final per-instance billing paragraph as overriding Consumption/Flexible per-replica distinctions. No subnet, profile, quota request, or cloud resource was created. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which measured workload verifies cold-start tolerance, profile/replica capacity, runtime headroom, shared-app contention, quota/region support, subnet requirements, and total cost before profile selection? See [[indexes/gaps]].


## 2026-10-28: Dapr component identity and secret-store access are separate boundaries

### Typed entities

project: Azure Container Apps; project: Dapr; project: Azure Key Vault; concept: managed identity; concept: component scope; concept: secret-store reference.

### Claims and evidence

- Microsoft recommends managed identity for Azure Dapr components that support it, with azureClientId required for user-assigned identities. Components without that support can reference a Dapr secret store; the Key Vault store can itself authenticate with managed identity. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-connect-to-other-azure-or-partner-services-by-using-dapr-components.md)
- The Container Apps schema separately defines component scopes, secret-store references, and sensitive metadata references. The reference warns that some built-in roles can list component secret values. A secretRef or scoped manifest does not by itself prove least-privilege backend or management-plane authorization. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-connect-to-other-azure-or-partner-services-by-using-dapr-components.md)

### Explicit relationships

Dapr components depend-on scoped app identity and backend permissions; unsupported authentication uses a secret-store reference; secret management depends-on role permissions.

### Decision and quality notes

Official configuration reference, not a deployed connection test. Inline secret examples and sample identities are omitted. Managed identity removes particular stored credential paths, not every application or administration risk. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which app identities and component scopes have only required backend and Key Vault permissions, and do negative access, role-based secret listing, rotation, and failure tests pass? See [[indexes/gaps]].


## 2026-11-01: October SDK identity fixes have package-specific migration boundaries

### Typed entities

library: Azure.Core; library: azure-identity; concept: managed identity; concept: credential chain; concept: account-scoped cache. file: raw/2026-10-31-rss-azure-sdk-release-october-2026.md.

### Claims and evidence

- Microsoft reports Azure.Core 1.63.0 adds certificate mTLS proof-of-possession and managed-identity federation support, fixes unavailable IMDS/identity-source handling in DefaultAzureCredential, and renames the experimental bearer-forcing option to EnableMtlsProofOfPossession=false. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-azure-sdk-release-october-2026.md)
- The release reports Python Identity 1.26.0 adds Azure Arc user-assigned identity selection with identity-response checks and fixes shared-cache cross-account returns in the named credential paths. Java Identity 1.18.7 adds Arc identity support and timeout/native-image fixes. These are different language/package contracts. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-azure-sdk-release-october-2026.md)

### Explicit relationships

Credential-chain behavior depends-on exact SDK and host identity support; account isolation uses cache and returned-identity checks. See [[azure-sdk-for-rust]].

### Decision and quality notes

Official release roundup; listed beta packages remain beta. No credential, host, or account was inspected. Package notices establish captured release scope, not a HoneyDrunk upgrade result. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned SDK and host tests verify IMDS fallback, requested-identity matching, cross-account cache isolation, and the renamed proof-of-possession option? See [[indexes/gaps]].


## 2026-11-01: azd previews deployment while extension and Express limits remain explicit

### Typed entities

project: Azure Developer CLI; project: Container Apps Express; concept: deployment preview; concept: environment state; concept: extension API. file: raw/2026-10-31-rss-everything-released-in-october-2026-for-azure-developer-cli.md.

### Claims and evidence

- The October azd 1.35-1.37.2 roundup describes deploy --preview as inspection without deployment and stable v1 extension preview, usage, and principal contracts. Other service-save, completion-guidance, and deployment-message APIs retain preview/beta status. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-everything-released-in-october-2026-for-azure-developer-cli.md)
- For Express, host: containerapp uses image deployment without custom revision suffixes or traffic weights; Express does not support multiple revisions or traffic splitting. env unset removes exact case-sensitive stored keys, protects the environment name, and requires force for noninteractive removal. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-everything-released-in-october-2026-for-azure-developer-cli.md)
- Exported Go environment/state path APIs now return errors; integrations must propagate those errors and construct the state context from the project directory. The release also describes extension-upgrade rollback, cancellation propagation, output separation, and preservation of unrelated configuration. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-everything-released-in-october-2026-for-azure-developer-cli.md)

### Explicit relationships

Deployment preview uses resolved targets; Express deployment depends-on its narrower revision model; extension integration depends-on versioned API and explicit error handling.

### Decision and quality notes

Official release roundup, not an executed deployment or complete stable graduation of every API. No environment value was removed and no extension installed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned azd integration checks preview non-mutation, Express image/revision limits, path errors, cancelled extension upgrades, and preservation of unrelated YAML and environments? See [[indexes/gaps]].


## 2026-11-01: Container Apps ingress visibility is relative to the environment boundary

### Typed entities

project: Azure Container Apps; concept: environment accessibility; concept: app ingress; concept: HTTP route; concept: forwarded header; concept: TCP port. file: raw/2026-11-01-web-ingress-in-azure-container-apps.md.

### Claims and evidence

- The Microsoft reference separates environment accessibility from app ingress visibility. External app ingress in an internal environment publishes at its internal load balancer rather than the public internet; internal app ingress normally restricts the app FQDN to the same environment, including hiding it from the wider VNet. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-ingress-in-azure-container-apps.md)
- An internal app can still be targeted by an environment-level HTTP route, so its ingress flag alone does not establish isolation. The reference also warns that only the rightmost forwarded-for address is provided by Container Apps; earlier values require validation. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-ingress-in-azure-container-apps.md)
- Additional TCP ports require distinct environment-wide external ports and appropriate VNet/external configuration; main-port HTTP features such as CORS and affinity do not extend to HTTP carried over extra TCP ports. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-ingress-in-azure-container-apps.md)

### Explicit relationships

Reachability depends-on environment boundary, app ingress, and HTTP routes; trusted client-IP interpretation depends-on validated proxy chains.

### Decision and quality notes

Official snapshot, not a tested private network. Avoid interpreting external as necessarily internet-facing or internal as an absolute route deny. No network, app, DNS, or port configuration changed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which reachability tests cover public/internal environments, app visibility, environment HTTP routes, wider-VNet clients, spoofed forwarded headers, and extra-port protocol limits? See [[indexes/gaps]].


## 2026-11-01: Container Apps zone recovery is separate from data durability and regional failover

### Typed entities

project: Azure Container Apps; concept: zone redundancy; concept: readiness; concept: ephemeral state; concept: regional failover; concept: job idempotency. file: raw/2026-11-01-web-reliability-in-azure-container-apps.md.

### Claims and evidence

- The reliability reference enables zone redundancy at environment creation and recommends at least two minimum replicas for multi-zone distribution plus sufficient surviving capacity. Lost replicas need detection, startup, and healthy readiness before serving; failover timing is configuration-dependent. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-reliability-in-azure-container-apps.md)
- The service is stateless: local replica data can be lost, failed-zone jobs are aborted/failed, and safe retries require idempotency or resumable progress. Zone redundancy does not supply application backups or cross-region data replication. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-reliability-in-azure-container-apps.md)
- Regional recovery requires separately deployed environments, routing/failover, available images, and replicated external state. Broad revision rollout guidance must also respect the Express single-revision limitation in the azd capture. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-reliability-in-azure-container-apps.md)

### Explicit relationships

Application availability depends-on capacity, health checks, dependencies, and client recovery; durable state depends-on external storage; regional recovery uses a separately designed topology.

### Decision and quality notes

Official reference last updated August 11, not fresher merely because clipped today. Scaling down is not proof of selecting a specific failed zone, and the approximate reroute time is not an SLA. No failover, deployment, paid capacity, or backup was created. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which failure tests establish surviving-zone capacity, readiness/retry timing, job replay safety, external-state recovery, and regional RTO/RPO with pinned routing and images? See [[indexes/gaps]].


## 2026-11-02: Custom container sessions have pool-specific lifecycle and observability

### Typed entities

project: Azure Container Apps; project: custom container session pool; concept: Hyper-V sandbox; concept: ready-session capacity; concept: session expiration. file: raw/2026-11-02-web-azure-container-apps-custom-container-sessions.md.

### Claims and evidence

- The Microsoft snapshot scopes these features to custom container pools, not built-in code interpreter pools unless explicitly stated. Images run in Hyper-V sandboxes with optional network isolation. Startup and liveness probes require API 2025-02-02-preview or later; unhealthy sessions are removed and healthy readySessionInstances replenished. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-azure-container-apps-custom-container-sessions.md)
- Management APIs stop allocated sessions, retrieve identifiers/expiration/ETags, and list sessions with skip-based pagination of up to 300 by default. A returned nextLink is pagination metadata, not an authorization grant or safe destination for blindly forwarding a bearer token. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-azure-container-apps-custom-container-sessions.md)
- Application logs require stdout/stderr output and the configured Monitor/Log Analytics route. Session console, lifecycle, and pool-event tables differ from ordinary app logs; direct Log Analytics table names add _CL. Executing, creating, and ready counts are separate pool metrics, not proof of session-level authorization or successful work. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-azure-container-apps-custom-container-sessions.md)

### Explicit relationships

Custom session pools use Hyper-V and depend-on lifecycle/probe configuration, explicit network policy, authorized session routing, and capacity observability. See [[ai-coding-agent-security]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official documentation updated May 10, captured November 2; capture date is not feature-release date. This extends rather than replaces earlier code-interpreter and shell-pool guidance. The pagination sample has minimal error/token-destination handling and an example nextLink without api-version; validate the actual contract. No pool, image, logging destination, or Azure resource was created. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which custom-pool API tests verify tenant-bound session access, stop/expiry races, healthy ready-capacity recovery, authorized pagination links, network policy, console-log redaction, and pool metric semantics? See [[indexes/gaps]].


## 2026-11-02: Container start diagnosis separates launch failure from routing and readiness

### Typed entities

project: Azure Container Apps; concept: revision state; concept: image pull identity; concept: startup probe; concept: ingress scope; concept: scaler connectivity. file: raw/2026-11-02-web-troubleshoot-start-failures-in-azure-container-apps.md.

### Claims and evidence

- Microsoft recommends starting with revision running state and separate platform/system versus application stdout/stderr logs. Image-pull, volume, entrypoint/process crash, startup/probe timeout, scaler, network, and resource symptoms have different owners; an HTTP 403 or missing ingress route does not by itself prove the application process failed to launch. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-troubleshoot-start-failures-in-azure-container-apps.md)
- Reproducing the same image/configuration locally helps isolate application errors, but registry access by the actual app identity, environment DNS/egress, secret references, target listener ports, and scale-signal reachability require environment-specific evidence. A successful workstation pull is not proof that the Container Apps identity can pull. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-troubleshoot-start-failures-in-azure-container-apps.md)
- Probe settings should reflect real startup and health behavior, and non-HTTP workers need appropriate ingress/probe choices. Internal app ingress remains relative to environment visibility as clarified in the newer ingress capture; changing public visibility alone is not evidence that HTTP probes disappear or restart causes are fixed. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-troubleshoot-start-failures-in-azure-container-apps.md)

### Explicit relationships

Revision readiness depends-on launch, configuration, health, and routing evidence; app reachability depends-on app plus environment ingress scope. See [[container-supply-chain-and-compliance]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official guide updated September 14. Resolve its oversimplified internal-ingress/probe advice in favor of the newer specific ingress documentation already compiled on November 1; existing canonical claims need no supersession. CPU throttling is distinct from demonstrated OOM termination. Do not weaken exposure or health checks from generic suggestions. No deployment, configuration dump, or infrastructure mutation occurred. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which revision diagnosis captures correlate image digest and app identity, system/app logs, exit/OOM state, configuration presence without values, startup/readiness probes, environment-relative ingress, DNS, and scaler reachability? See [[indexes/gaps]].


## 2026-11-05: Specialized Azure plugins separate operational knowledge and task authority

### Typed entities

project: Azure Skills; project: AKS Skills; project: Azure Cost; project: Azure Advisor; project: Azure Kusto Graph Skills; project: Azure Local Skills; project: Foundry IQ Skills; concept: plugin discovery. file: raw/2026-11-05-rss-go-beyond-the-basics-explore-specialized-azure-plugins-for-your-ai-age.md.

### Claims and evidence

- Microsoft describes six specialized plugins alongside core azure: AKS operations, cost, Advisor, Kusto graph, Azure Local, and Foundry IQ. Cost analysis moved from core to Azure Cost; discovery and selective installation aim to avoid loading unrelated context. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-go-beyond-the-basics-explore-specialized-azure-plugins-for-your-ai-age.md)
- The documented AKS flow starts with evidence and requires approval for resource changes or packet captures. Azure Local distinguishes standard from non-interchangeable multi-rack preview procedures; Foundry IQ uses Azure AI Search and requests approval before provisioning or connecting knowledge bases. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-go-beyond-the-basics-explore-specialized-azure-plugins-for-your-ai-age.md)
- Advisor remediation can fall back from Advisor-provided instructions to cited public documentation. Individual plugin READMEs govern clients, tools, credentials, and permissions; marketplace presence alone does not prove compatibility or enforced authorization. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-go-beyond-the-basics-explore-specialized-azure-plugins-for-your-ai-age.md)

### Explicit relationships

Task retrieval uses specialized plugins; safe operation depends-on supported clients, scoped identity, and runtime authorization. Foundry IQ depends-on Azure AI Search. See [[mcp-tool-governance-and-app-surfaces]] and [[kubernetes-platform-governance-and-cicd]].

### Decision and quality notes

Official catalog snapshot. Described approval flows are product guidance, not a verified local enforcement test. No plugin installation, infrastructure change, capture, or knowledge-base connection occurred. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned Azure plugin/client matrix verifies discovery after the cost split, scoped credentials, read-only diagnostics, approval enforcement, and standard versus multi-rack routing? See [[indexes/gaps]].


## 2026-11-05: Managed Container Apps telemetry routes instrumented signals with bounded resilience

### Typed entities

project: Azure Container Apps; project: Application Insights; project: Datadog; library: OpenTelemetry SDK; concept: environment-level signal routing; concept: bounded memory queue; concept: deployment-time secret resolution. file: raw/2026-11-05-web-collect-and-read-opentelemetry-data-in-azure-container-apps.md.

### Claims and evidence

- The managed agent routes telemetry produced by instrumented applications; enabling it does not create application signals. The reference allows environment-level per-signal routing to one Application Insights destination, one Datadog destination, and distinctly named OTLP endpoints. Application Insights does not accept metrics through this route, and routing cannot split by app. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-collect-and-read-opentelemetry-data-in-azure-container-apps.md)
- The agent supports gRPC and injects standard endpoint/protocol/resource variables plus signal-specific Container Apps endpoints. Explicit app settings override injected standard values; resource-attribute use can require SDK environment detection. Configured Dapr traces and KEDA metrics are specific system-component exceptions, not general system-log or standard-platform-metric export. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-collect-and-read-opentelemetry-data-in-azure-container-apps.md)
- The snapshot describes fixed 0.5 vCPU/1.5 GB allocation, one non-scalable replica, no exposed agent health metrics, and in-memory retry/backoff for up to five minutes with oldest-batch drops on queue pressure or exhausted retries. No agent compute surcharge does not remove destination ingestion charges or establish high availability. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-collect-and-read-opentelemetry-data-in-azure-container-apps.md)
- The guide illustrates Key Vault parameter resolution during template deployment while saying agent configuration has no native Key Vault integration. Resolve this as deployment-time secure value delivery versus runtime agent secret references; it does not establish automatic runtime rotation or secret-free deployed configuration. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-collect-and-read-opentelemetry-data-in-azure-container-apps.md)

### Explicit relationships

Signal delivery depends-on instrumentation, environment routing, compatible gRPC exporters, destination reachability, and bounded queues; deployment-time secret resolution uses ARM/Bicep. See [[opentelemetry-genai-observability-and-ecosystem]] and [[cloud-security-monitoring-and-siem]].

### Decision and quality notes

Official snapshot last modified June 4; clipping today does not refresh behavior. Flag malformed/truncated template examples, mixed preview API versions, insecure export examples/defaults, and the subtle deployment/runtime Key Vault distinction. Use the specific Dapr/KEDA opt-ins over a broad reading that all system signals are available or unavailable. No template is copied as deployable code; secret values and unnecessary identifiers are omitted. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned Container Apps telemetry tests verify per-signal routing, SDK overrides, Dapr/KEDA scope, authenticated transport, outage/drop behavior, destination cost, and deployment-time versus runtime secret rotation? See [[indexes/gaps]].

## 2026-11-07: Foundry azd bundle GA separates local execution from Azure resource lifecycle

### Typed entities

project: Microsoft Foundry; project: Azure Developer CLI; library: microsoft.foundry 1.0; library: azure.ai.evaluations; file: azure.yaml; concept: code deployment. file: raw/2026-11-07-rss-microsoft-foundry-extension-for-azure-developer-cli-is-generally-avail.md.

### Claims and evidence

- Microsoft announces the microsoft.foundry bundle 1.0 as GA with azd 1.37.0 or later. Its sample requires current uv and Python 3.13+, Azure permissions, regional model quota, and paid resources. Source-controlled azure.yaml keeps agent/runtime/compute and resource dependencies together; local Agent Inspector execution still calls the Azure model deployment. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-microsoft-foundry-extension-for-azure-developer-cli-is-generally-avail.md)
- Code deployment uploads source for a remote build without requiring a local image build. Generated evaluation data/rubrics and optimizer candidates need review; the evaluation extension is installed separately. Deployment preview, doctor, and log streaming cover distinct checks rather than a single acceptance gate. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-microsoft-foundry-extension-for-azure-developer-cli-is-generally-avail.md)
- Provisioning can create missing deployments even within a reused project. The source distinguishes deleting a demo resource group from cleanup of a reused project that azd down leaves in place; its pipeline excerpt omits required sign-in and environment setup by design. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-microsoft-foundry-extension-for-azure-developer-cli-is-generally-avail.md)

### Explicit relationships

Hosted-agent deployment depends-on explicit subscription/region/identity/quota and reviewed configuration; local testing uses remote inference. Bundle GA does not supersede individual feature preview limits. See [[microsoft-dotnet-ai-stack]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Official announcement with malformed continued-shell formatting already noted in the raw capture. No snippets are promoted as turnkey deployment scripts, and a generated judge dataset is not a held-out quality guarantee. No Azure resources, authentication, skill install, evaluation, or cleanup command was run. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned azd/bundle workflow verifies identity and region, local model charges, remote-build inputs, authenticated CI, reviewed eval thresholds, preview limits, and cleanup behavior for new versus reused projects? See [[indexes/gaps]].


## 2026-11-07: Foundry managed harness preview and hosted recovery have different contracts

### Typed entities

project: Microsoft Copilot harness; project: Foundry Agent Service; concept: prompt agent; concept: hosted agent; concept: checkpoint; concept: idempotent side effect. file: raw/2026-11-07-web-introducing-the-microsoft-copilot-harness-in-foundry-agent-service.md.

### Claims and evidence

- The October 28 announcement makes the Copilot harness for declarative prompt agents a public preview with managed context, sandbox/code/file execution, reusable skills, connected tools, and bounded built-in subagents. Model/tool/region support is constrained; harness choice occurs at creation and cannot yet be switched, while CPU/memory/idle settings are service-managed. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-web-introducing-the-microsoft-copilot-harness-in-foundry-agent-service.md)
- The same announcement identifies hosted-agent long-running resilience as GA. Foundry detects interruptions and restarts original input; application code must save progress, resume safely, and prevent duplicate external actions. Conversation history alone is insufficient recovery state. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-web-introducing-the-microsoft-copilot-harness-in-foundry-agent-service.md)
- The capture distinguishes plain prompt agents, managed-harness prompt agents, and hosted agents owning their framework/loop. Its announced December 1 harness-runtime billing excludes model inference and separately billed tools/services from the earlier free-runtime period; region/agreement and current terms require refresh before budgeting. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-web-introducing-the-microsoft-copilot-harness-in-foundry-agent-service.md)

### Explicit relationships

Hosted recovery depends-on durable checkpoints and idempotent actions; managed prompt execution uses a distinct preview contract. See [[ai-agent-harnesses]], [[agent-context-management-and-session-continuity]], and [[distributed-systems-patterns]].

### Decision and quality notes

Official October announcement captured November 7. GA hosted resilience supersedes only its older preview label, not every Foundry preview. Example YAML is an authoring illustration, not validated provisioning/authentication. No prices are adopted as current quotes, no agent or subagent was launched, and no service was deployed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned Foundry tests verify preview limits, tool approvals, creation-time harness choice, checkpoint replay, atomic duplicate-action prevention, original-input restart, and complete runtime/model/tool cost? See [[indexes/gaps]].

## 2026-11-09: Container Apps provisioning capacity is distinct from quota and runtime failures

### Typed entities

project: Azure Container Apps; concept: regional capacity; concept: quota; concept: zone redundancy; concept: bounded retry; file: raw/2026-11-08-web-troubleshoot-environment-capacity-errors-in-azure-container-apps.md.

### Source-backed claims

- The guide addresses creation of the managed environment, not image-pull/app-start failures. Regional capacity differs from subscription quota; increasing quota does not resolve regional allocation shortages. Confirm deployment errors before choosing a response. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-troubleshoot-environment-capacity-errors-in-azure-container-apps.md)
- A validated alternate region or bounded delayed retries after the current attempt finishes may help. Off-hours windows and support escalation do not guarantee capacity; early provisioning does not reserve future scale, and listing regions does not implement failover. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-troubleshoot-environment-capacity-errors-in-azure-container-apps.md)
- Zone redundancy is a creation-time choice requiring a new environment to change. Regional redundancy protects against different failures and cannot automatically replace required zone protection. Dependencies, residency, availability, quota and cost constrain regional alternatives. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-troubleshoot-environment-capacity-errors-in-azure-container-apps.md)

### Explicit relationships

Recovery depends-on error classification and actual regional availability; redundancy uses explicit traffic failover/data replication. See [[distributed-systems-patterns]].

### Decision and quality notes

Official captured guidance without original publication date or live subscription verification. Operational identifiers belong in private support records; none were copied. No resource, quota, redundancy setting or deployment was changed. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which environment-provisioning drill verifies capacity-versus-quota classification, bounded retries, approved alternate regions and preserved zone/data-residency requirements? See [[indexes/gaps]].


## 2026-11-09: Foundry roundup distinguishes tool GA, typed routing, and SDK compatibility

### Typed entities

project: Microsoft Foundry; project: Browser Automation; project: Decisions API; project: Foundry Local; library: Agent Server Core; library: Responses adapter; file: raw/2026-11-08-web-what-s-new-in-microsoft-foundry-october-2026.md.

### Source-backed claims

- The November 5 roundup dates Browser Automation GA to October 19 through a separately provisioned Playwright Workspace and Toolbox remote MCP endpoint. It supports prompt/hosted agents; sensitive-content trace protection remains preview. Copilot harness preview and hosted-resilience GA retain the prior canonical distinction. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-microsoft-foundry-october-2026.md)
- Decisions API GA is dated October 22 for GPT-6 Luna: predicate probabilities, fixed choices and rubric scores. Its resource-level model endpoint differs from project endpoints. The small refund demo supports routing, not calibrated authorization or proof of injection immunity. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-microsoft-foundry-october-2026.md)
- Foundry Local SDK/runtime 2.2.1 and separate CLI preview 0.12.1 have different maturity; GPU dependencies are separately installed. Python Core 2.3.0 needs Responses 2.4.0 or later, and task-runtime activation is protocol-scoped. Stable Projects package numbers can still expose preview/breaking APIs. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-microsoft-foundry-october-2026.md)
- Agents extension beta.22 changes toolbox to a toolboxes list and relocates evaluation commands; beta.23 adds harness selection. Model-pool/image/audio/regional updates are dated catalog leads rather than fresh access/pricing confirmation. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-microsoft-foundry-october-2026.md)

### Explicit relationships

Browser workflows depend-on workspace identity, approvals and private traces; recovery depends-on checkpoints plus idempotent side effects. Upgrade safety depends-on language/protocol-specific compatible sets. Typed routing uses application policy; see [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

Official roundup restates some compiled announcements and adds no independent support for them. Its Decisions code contains an existing redaction marker that breaks the snippet; do not copy as runnable code. Service, client and deployment maturity stay separate. No current price, quota, event schedule or availability recommendation is made. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned Foundry matrix verifies Browser Automation trace privacy, Decisions calibration/refusal handling, Core/Responses compatibility and protocol-scoped recovery before deployment? See [[indexes/gaps]].

## 2026-11-11: Dapr component resiliency has directional policies and ambiguous breaker prose

### Typed entities

project: Azure Container Apps; library: Dapr; concept: outbound component operation; concept: inbound delivery; concept: resiliency policy; decision: verify effective configuration. file: raw/2026-11-11-web-dapr-component-resiliency-preview.md.

### Claims and evidence

- The preview document separates outbound sidecar-to-component calls from inbound sidecar-to-application deliveries. It describes timeouts, HTTP retries and circuit breakers for these component paths; this is not the same policy surface as service discovery. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-dapr-component-resiliency-preview.md)
- The capture says partial CLI create/update settings can receive recommended defaults, the portal currently exposes only timeout/retry configuration, and Dapr applications need restart after policy application. Loaded configuration can be inspected in daprd console logs. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-dapr-component-resiliency-preview.md)
- The breaker property table describes timeoutInSeconds as an open-state period and intervalInSeconds as a counter-reset interval, but the process prose describes half-open waiting and unconditional closing. This capture does not establish a coherent exact state machine. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-dapr-component-resiliency-preview.md)

### Explicit relationships

Dapr component resilience depends-on operation direction, effective defaults and restarted sidecars. It complements, rather than supersedes, service-discovery policies. See [[distributed-systems-patterns]].

### Decision and quality notes

Official preview snapshot with unknown publication date. Table/prose conflicts, outbound versus outboundPolicy example shapes and parent placeholders make the examples unsuitable as validated templates. Prefer the narrow field descriptions for conceptual modeling, with exact breaker transitions explicitly unresolved until pinned runtime/API tests; no guessed state machine or Azure change was made. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which pinned Dapr/Container Apps tests verify effective defaulting, restart/load evidence, policy schema, inbound/outbound retries and exact breaker open/half-open/reset behavior under faults? See [[indexes/gaps]].

## 2026-11-11: Service discovery policies attach to the destination and exclude Dapr invocation

### Typed entities

project: Azure Container Apps; concept: destination policy; concept: replica ejection; concept: connection pool; concept: retry match; decision: bound retry amplification. file: raw/2026-11-11-web-service-discovery-resiliency-preview.md.

### Claims and evidence

- The preview documentation permits one service-discovery resiliency policy per destination container app. It applies to requests to that app, not automatically to requests from it, and explicitly excludes Dapr Service Invocation API requests. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-service-discovery-resiliency-preview.md)
- The surface includes connection/response timeouts, HTTP match-based retries, TCP connection attempts, replica-ejection breakers and connection-pool limits. Partial CLI settings may acquire recommended defaults, so a narrow-looking update can change more behavior than its explicit flag. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-service-discovery-resiliency-preview.md)
- The captured ejection rule removes at least one host regardless of maxEjectionPercent; a small percentage is not a no-ejection guarantee for a small pool. The document states a default TCP maxConnections of 10,240 when omitted. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-service-discovery-resiliency-preview.md)
- Resiliency system logs and metrics can show retries and failures. The examples contain create/update mismatches, non-ASCII flag dashes and inconsistent field descriptions; they require schema and runtime verification before execution. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-service-discovery-resiliency-preview.md)

### Explicit relationships

Service discovery uses destination policy; safe retrying depends-on idempotency and a total attempt budget across layers. See [[distributed-systems-patterns]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official preview capture, not verified production behavior. Do not equate pending HTTP/1 request limits with open connections or assume every 4xx is retryable from the table wording. Keep Dapr component policies separate and test low-replica ejection, overlapping retries and client deadlines before adoption. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which destination-policy tests verify Dapr exclusion, effective defaults, HTTP/TCP matching, pool-limit semantics, small-pool ejection and bounded total retries with the actual Container Apps API and CLI? See [[indexes/gaps]].


## 2026-11-12: Hosted Skills recapture retains preview and external-approval limits

### Typed entities

project: Azure Functions Hosted Skills; project: Durable Functions; library: azurefunctions-agents-runtime; concept: typed DAG; concept: at-least-once activity; concept: session policy. file: raw/2026-11-12-rss-dynamic-workflows-in-azure-functions-hosted-skills-durable-ai-led-work.md.

### Claims and evidence

- The October 8 article recaptured November 12 still describes public-preview Dynamic Workflows with one fixed validated DAG, runtime task authorization, Python synchronous/asynchronous workflow tools, leaf subagents, explicit result retrieval/delivery and at-least-once effects. Decorator retry/timeout policy overrides generated policy and stable per-task keys require receiver-side deduplication. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-dynamic-workflows-in-azure-functions-hosted-skills-durable-ai-led-work.md)
- Its deterministic synthetic benchmark compares median results from three paired runs at each of four sizes, excludes host startup and reports 24 matching outputs. Its separate eight-output judge result has a different denominator; this is bounded structured-work evidence, not a general cost or quality guarantee. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-dynamic-workflows-in-azure-functions-hosted-skills-durable-ai-led-work.md)

### Explicit relationships

DAG execution uses Durable Functions; reliable external effects depend-on idempotent receivers and current authorization. Timer waits do not implement an approval protocol. See [[distributed-systems-patterns]].

### Decision and quality notes

Same October article as the prior capture; no independent support added. The prior synchronous-only supersession and no-human-in-the-loop resolution remain in force. Preserve Python-only direct tasks, fixed plan/limits and chargeable subagent/inference/storage boundaries. The onboarding approval example cannot override the explicit lack of interactive suspension. Source-specific claims remain provisional; recaptures and derived queries add no independent support.


## 2026-11-12: Foundry azd recapture adds coverage without independent confirmation

### Typed entities

project: Microsoft Foundry; project: Azure Developer CLI; library: microsoft.foundry; file: azure.yaml; concept: remote build; concept: environment cleanup. file: raw/2026-11-12-rss-microsoft-foundry-extension-for-azure-developer-cli-is-generally-avail.md.

### Claims and evidence

- The November 12 recapture of the November 5 GA announcement retains bundle 1.0, azd 1.37.0+, paid Azure inference during local Agent Inspector runs, source upload for remote build and environment-specific deployment configuration. It also retains distinct cleanup behavior for new versus reused projects. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-microsoft-foundry-extension-for-azure-developer-cli-is-generally-avail.md)

### Explicit relationships

Local execution uses an Azure model deployment; deployment and cleanup depend-on target identity, subscription and project ownership. See [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

Same article already compiled November 7; formatting differences do not add independent support or graduate individual preview features. Blank lines inside continued-shell examples remain unsuitable for verbatim reuse. Existing identity, evaluation, cost and cleanup gaps remain. No Azure command was executed. Source-specific claims remain provisional; recaptures and derived queries add no independent support.


## 2026-11-14: Connector recapture preserves preview boundaries and source redactions

### Typed entities

project: Azure Functions; project: Azure Connector Namespace; library: Connector SDK; concept: connector trigger; decision: code-first integration.
file: raw/2026-11-14-rss-connect-azure-functions-to-more-services-with-managed-connectors.md.

### Claims and evidence

- The November 14 capture repeats the October 5 article already compiled on October 10: preview support for .NET isolated, Python and Node.js; triggers supply file properties, typed clients retrieve content, and deterministic application rules route results to Teams. Connection management belongs to Connector Namespace; processing and failure handling remain application responsibilities. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-connect-azure-functions-to-more-services-with-managed-connectors.md)

### Explicit relationships

Functions uses managed connectors; implementation depends-on supported language, region, plan and connection consent. See [[azure-service-bus-and-functions-messaging]].

### Decision and quality notes

Same article and publisher as the October 8 capture: independent support remains one. The cancellation-argument example retains a pre-existing secret-like redaction marker and is not buildable guidance. No attempt was made to reconstruct it. Existing connector availability/delivery/failure questions remain open; no duplicate gap added. Source-specific claims remain provisional; recaptures and derived queries add no independent support.


## 2026-11-14: ACA application rollout separates app capacity from model capacity

### Typed entities

project: Azure Container Apps; project: Azure Container Registry; project: Azure OpenAI; concept: deployment handoff; concept: revision; concept: durable session state; decision: rollout verification.
file: raw/2026-11-14-web-deploying-an-ai-application-on-azure-container-apps.md.

### Claims and evidence

- The infrastructure guide separates a deployment-ready app handoff from hosting operations: image, listening port, dependencies, configuration, health checks and resource/auth requirements must be explicit. Registry pull, Key Vault access and model invocation each need the relevant identity, network path and scoped permissions. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-deploying-an-ai-application-on-azure-container-apps.md)
- ACA replicas and model deployment quota/token throughput are separate capacity layers. Scaling the app cannot by itself fix Azure OpenAI throttling. Interactive sessions and WebSockets need multi-replica validation, and restart-surviving state must not rely only on container memory/storage. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-deploying-an-ai-application-on-azure-container-apps.md)
- The guide describes traceable image versions, controlled revision traffic, rollback planning and monitoring of replicas, ingress, resource use and downstream failures. The capture has missing diagram content and flattened CLI continuation syntax; it does not supply a fully executable production deployment. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-deploying-an-ai-application-on-azure-container-apps.md)

### Explicit relationships

Rollout depends-on image, identity, ingress and state validation; throughput depends-on both app and model capacity. Revisions use versioned artifacts and operational evidence. See [[distributed-systems-patterns]] and [[edge-ai-and-ai-infrastructure-2026]].

### Decision and quality notes

Microsoft-hosted educational account, no deployment or load test performed. Named roles remain service/operation-specific, and version tags alone do not prove immutable image identity. Do not infer a complete production security baseline, session durability or safe database rollback from revision support. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which ACA rollout rehearsal verifies image identity, scoped model/vault/registry access, ingress and WebSocket sessions, durable state, model throttling and traffic reversal under representative load? See [[indexes/gaps]].


## 2026-11-15: Container Apps sandbox editor controls describe lifecycle operations, not acceptance

### Typed entities

project: Azure Container Apps Sandboxes; project: Visual Studio Code; concept: sandbox group; concept: named snapshot. file: raw/2026-11-15-web-introducing-azure-container-apps-sandboxes-in-visual-studio-code.md.

### Claims and evidence

- The November 13 announcement adds sandbox groups and instances to the Container Apps VS Code extension resource tree, with create, execute, named snapshot, stop/resume/delete and status/output visibility. The article asks users to select an extension release containing support but supplies no exact version or security/retention contract. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-web-introducing-azure-container-apps-sandboxes-in-visual-studio-code.md)

### Explicit relationships

Editor sandbox management uses Azure lifecycle APIs; production selection depends-on explicit identity, region, isolation and snapshot semantics. See [[edge-ai-and-ai-infrastructure-2026]].

### Decision and quality notes

Editor UX announcement only. Do not infer crash recovery, snapshot-consistent application state, egress denial or cost ceilings from the menu operations. No Azure resource was created or changed. Open question: Which pinned extension and sandbox configuration verify RBAC, snapshot consistency/retention, stop-versus-billing behavior, resume recovery and complete cleanup? See [[indexes/gaps]].


## 2026-11-15: Global Grafana MCP uses delegated user access rather than an instance data-source identity

### Typed entities

project: Azure Monitor dashboards with Grafana MCP; project: Azure Managed Grafana; project: Microsoft Entra ID; concept: delegated telemetry access; concept: optimistic concurrency. file: raw/2026-11-15-web-introducing-azure-monitor-dashboards-with-grafana-mcp-telemetry-for-ai.md.

### Claims and evidence

- The November 10 announcement describes the global mcp.dashboard.azure.com endpoint with 21 tools: 20 readers and one saved-dashboard updater. Calls use the signed-in Entra user and existing resource permissions, with no Grafana resource/data-source provisioning. The update tool can validate without saving and reject stale-version writes when the read version is supplied. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-web-introducing-azure-monitor-dashboards-with-grafana-mcp-telemetry-for-ai.md)
- The global endpoint accepts user sign-in only, cannot create dashboards or modify built-in ones, and has no Grafana alerting/Loki/SQL/ClickHouse tools. The per-instance Managed Grafana endpoint has different identity/data-source and dashboard capabilities and remains the article’s service-agent option. The demonstration profiles schemas, joins and truncation metadata, but its population table lacks a year for the historical storm comparison. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-web-introducing-azure-monitor-dashboards-with-grafana-mcp-telemetry-for-ai.md)

### Explicit relationships

Delegated telemetry uses user RBAC; result interpretation depends-on explicit resource/time scope and data quality. Global MCP and per-instance MCP have different authority boundaries. See [[mcp-tool-governance-and-app-surfaces]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Vendor demonstration, not verified tenant availability or unattended identity support. Dashboard-write permission remains sensitive despite predominantly read-only tools. Do not copy sample subscription/cluster identifiers or access tokens; query outputs and tool traces may contain operational data. Open question: Which delegated-user MCP pilot verifies tenant/RBAC denial, resource/time scope, result truncation, query-data privacy and validation-only/stale-version dashboard updates? See [[indexes/gaps]].


## 2026-11-19: Enhanced feature flags separate management permissions in preview

### Typed entities

project: Azure App Configuration; concept: enhanced feature flag; concept: resource schema; concept: least privilege; file: raw/2026-11-16-rss-enhanced-feature-flags-a-new-foundation-for-feature-management-in-azur.md.

### Claims and evidence

- Microsoft announces Enhanced Feature Flags in public preview as dedicated resources with separate access control, CRUD APIs and server-side schema validation, separating management from configuration key-values. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-enhanced-feature-flags-a-new-foundation-for-feature-management-in-azur.md)
- Existing key-value flags remain supported and evaluation can continue with supported provider-library versions. This preview neither requires migration nor proves compatibility with every installed SDK. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-enhanced-feature-flags-a-new-foundation-for-feature-management-in-azur.md)

### Explicit relationships

Feature rollout uses evaluation; management separation depends-on resource RBAC and supported libraries. See [[mcp-tool-governance-and-app-surfaces]].

### Decision and quality notes

First-party preview announcement. No tenant, RBAC or rollout changes; management separation does not prove business-rule correctness. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which provider versions and roles verify enhanced-flag schema rejection, least privilege, legacy coexistence and reversible rollout? See [[indexes/gaps]].


## 2026-11-19: Migration assessment and accepted waves precede deployment

### Typed entities

project: Azure Migrate; project: Azure Container Apps; concept: readiness assessment; concept: migration wave; concept: hosting estimate; file: raw/2026-11-16-rss-introducing-azure-container-apps-as-a-target-workload-in-azure-migrate.md.

### Claims and evidence

- Microsoft adds Container Apps as an assessment target for discovered web apps, reporting readiness issues, sizing and estimated cost under selected settings. Discovery inventory alone does not establish readiness. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-introducing-azure-container-apps-as-a-target-workload-in-azure-migrate.md)
- Committing a migration wave accepts a plan. Preparation, containerization, validation and deployment occur later through language-specific modernization workflows; assessment does not execute them. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-introducing-azure-container-apps-as-a-target-workload-in-azure-migrate.md)

### Explicit relationships

Migration planning uses discovered dependencies; deployment depends-on approved scope and validation. See [[legacy-modernization-and-ai-ready-systems]] and [[distributed-systems-patterns]].

### Decision and quality notes

First-party workflow announcement, not application readiness or invoice acceptance. No assessment, modernization command or resource mutation executed. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which app inventory and rehearsal reconcile ACA compatibility, dependencies, actual hosting cost and rollback independently of wave-plan acceptance? See [[indexes/gaps]].


## 2026-11-19: Conversations, sandbox sessions and graph checkpoints persist different state

### Typed entities

project: Microsoft Foundry Hosted Agents; library: langchain-azure-ai; project: LangGraph; concept: Responses protocol; concept: user delegation; concept: graph checkpoint; file: raw/2026-11-17-web-hosting-your-langgraph-application-on-microsoft-foundry-agents.md.

### Claims and evidence

- Microsoft shows preview ResponsesHostServer or InvocationsHostServer around an existing graph. Responses conversation IDs preserve chat history; session IDs identify sandbox/filesystem state. Invocations needs application history, and restartable graph state requires separate durable checkpoints. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-hosting-your-langgraph-application-on-microsoft-foundry-agents.md)
- Shared-backend applications require end-user delegation and separate customer mappings; downstream tools must authorize business data/actions. OBO consent, networking, egress and moderation require explicit compatible configuration. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-hosting-your-langgraph-application-on-microsoft-foundry-agents.md)
- Trace Replay inspects a capture without executing tools again. Tracing, sensitive-content capture, preview metrics and evaluations are separate controls. Idle session scaling does not remove model/tool/other-service charges. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-hosting-your-langgraph-application-on-microsoft-foundry-agents.md)

### Explicit relationships

Hosted graphs use managed execution; safe continuity depends-on separate history, environment, checkpoint and identity mappings. See [[microsoft-dotnet-ai-stack]], [[ai-agent-harnesses]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Primary explanatory workflow, not a deployed tenant. No runtime, guardrail or OBO policy tested; partial-preview status and trace access remain material. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which shared-backend rehearsal proves customer isolation, checkpoint recovery, delegated-tool denial, explicit moderation and replay without repeating effects? See [[indexes/gaps]].


## 2026-11-19: Functions Canvas preview separates read-only scans from fixes

### Typed entities

project: Azure Functions Canvas; project: GitHub Copilot; project: Azure Developer CLI; concept: deterministic task; concept: trigger test; concept: modernization scan; file: raw/2026-11-19-web-azure-functions-canvas-preview-build-run-and-modernize-function-apps-w.md.

### Claims and evidence

- Microsoft describes preview canvases applying templates into local worktrees, supporting trigger tests and local/deploy workflows. Deterministic canvas tasks share visible state with the agent; generated code remains an ordinary project. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-web-azure-functions-canvas-preview-build-run-and-modernize-function-apps-w.md)
- Modernization scans are read-only and fixes require approval. Opening the canvas, template/deployment prerequisites and local Core Tools execution are separate steps; the captured VS Code preview has version/harness/setting constraints. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-web-azure-functions-canvas-preview-build-run-and-modernize-function-apps-w.md)

### Explicit relationships

Canvas generation uses templates; runtime evidence depends-on actual trigger/host tests. See [[ai-agent-harnesses]] and [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

Vendor preview announcement. Template counts and internal incident percentages are not independent quality evidence. No plugin installed, app scanned or deployment performed. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which pinned Canvas/harness/SDK setup verifies read-only scans, approval-gated fixes, generated diffs and actual trigger execution without unrequested deployment? See [[indexes/gaps]].


## 2026-11-19: On-demand ACA SRE sessions differ from deployed automation

### Typed entities

project: Azure Container Apps; project: Azure SRE Agent; concept: on-demand session; concept: delegated identity; concept: read-only diagnosis; file: raw/2026-11-19-web-azure-sre-agent-brings-on-demand-ai-powered-operations-to-your-aca-wor.md.

### Claims and evidence

- Microsoft describes a preview portal SRE session that requests approval before reading app configuration, revisions, metrics and logs under the caller identity. It is read-only and proposes fixes; the sandbox is described as deleted when the session ends. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-web-azure-sre-agent-brings-on-demand-ai-powered-operations-to-your-aca-wor.md)
- Deploying a persistent SRE Agent for lasting context/longer automation is a separate step. No-setup interactive diagnosis does not imply persistent automation is configured or that approved telemetry contains no sensitive data. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-web-azure-sre-agent-brings-on-demand-ai-powered-operations-to-your-aca-wor.md)

### Explicit relationships

Diagnosis uses approved caller-scoped evidence; persistent operations depend-on a separate deployment/authority decision. See [[ai-agent-identity-and-workload-auth]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

First-party preview claim, no tenant/session isolation, deletion or data-retention verification. No Azure login, resource read or fix executed. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which least-privilege preview session verifies pre-read consent, resource scope, read-only effects, sandbox deletion and independent telemetry retention? See [[indexes/gaps]].

## 2026-11-20: Webapp target assessments retain Windows-specific migration boundaries

### Typed entities

project: Azure Catalyst; project: Azure Container Apps; project: Managed Instance on Azure App Service; concept: migration assessment; concept: Windows dependency; file: raw/2026-11-20-web-azure-catalyst-expands-webapp-target-coverage.md.

### Claims and evidence

- Microsoft describes expanded webapp assessment targets including ACA and Managed Instance on App Service alongside code/container App Service and AKS, with target-specific readiness, remediation, sizing and estimated monthly cost. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-azure-catalyst-expands-webapp-target-coverage.md)
- Managed Instance is positioned for Windows .NET Framework apps needing COM, registry, GAC, services or mapped drives. That target claim does not imply ordinary ACA containers support those dependencies unchanged. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-azure-catalyst-expands-webapp-target-coverage.md)
- The workflow separates dependency discovery, code insights, target design, owner-reviewed migration waves, code/build changes and deployment validation. Assessment readiness and an estimated SKU/cost do not establish a completed or behavior-preserving migration. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-azure-catalyst-expands-webapp-target-coverage.md)

### Explicit relationships

Target selection depends-on discovered OS/application dependencies and owner-approved sequencing; code modernization uses separate build and deployment evidence. See [[legacy-modernization-and-ai-ready-systems]] and [[windows-component-registration-and-service-boundaries]].

### Decision and quality notes

First-party overview with no assessed estate or deployed workload. No extrapolation to universal legacy compatibility, actual costs or account availability. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which owner-reviewed estate assessment and rehearsal verify Windows/COM/service dependencies, target-specific limitations, actual operating cost, behavior preservation and rollback? See [[indexes/gaps]].

## 2026-11-20: ACA GA infrastructure retains separate preview and feature-parity limits

### Typed entities

project: Azure Container Apps Sandboxes; project: Azure Container Apps Express; project: Azure SRE Agent; concept: microVM; concept: named snapshot; concept: migration wave; file: raw/2026-11-20-web-what-s-new-in-azure-container-apps-at-ignite-26.md.

### Claims and evidence

- The Ignite roundup reiterates Sandboxes and Express GA, with lifecycle/snapshots, egress proxy, VNet, volumes and telemetry described for Sandboxes. Terraform provider support is still preview; cached-image startup claims do not promise cold-image or whole-agent latency. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-what-s-new-in-azure-container-apps-at-ignite-26.md)
- Express runs on Sandboxes with automatic scaling and no separately provisioned environment, but the article says Consumption feature parity is still incomplete. Automatic migration applies only to eligible existing apps; stopped sandboxes avoid compute charges, not necessarily storage or other service costs. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-what-s-new-in-azure-container-apps-at-ignite-26.md)
- The integrated portal SRE experience remains preview and requests consent before caller-identity read-only diagnosis. Persistent SRE deployment is separate. Azure Migrate assessments/wave plans hand off code/containerization/deployment to Copilot modernization rather than proving migration success. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-what-s-new-in-azure-container-apps-at-ignite-26.md)
- The roundup links VS Code sandbox tooling and thirteen community-maintained orchestrator-to-ACA-Jobs templates. Keeping an external control plane does not transfer workflow durability, retry or duplicate-effect guarantees to ACA Jobs automatically. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-what-s-new-in-azure-container-apps-at-ignite-26.md)

### Explicit relationships

Express uses Sandboxes; governance depends-on scoped identity, egress and lifecycle controls. GA infrastructure does not supersede per-feature preview or compatibility constraints. See [[edge-ai-and-ai-infrastructure-2026]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Vendor roundup repeats earlier Microsoft announcements: GA, SRE and migration recaps are correlated evidence, not new independent confirmations. Existing Express GA history remains valid; no forced supersession is needed. No Azure resources created or migrated. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which pinned ACA workload/lifecycle rehearsal verifies actual Express feature eligibility, sandbox egress/identity, snapshot retention and noncompute costs while qualifying preview tooling separately? See [[indexes/gaps]].


## 2026-11-23: Functions compute separation makes readiness and retirement explicit

### Typed entities

project: Azure Functions; concept: WorkerProxy; concept: compute separation; concept: dispatch readiness; concept: response drain; file: raw/2026-11-22-rss-separating-compute-in-azure-functions-building-for-scale-efficiency-an.md.

### Claims and evidence

- Microsoft describes a platform-owned WorkerProxy bridging a runtime-initiated authenticated TLS stream to a worker-local connection, preserving worker connection behavior while keeping customer code separate from the Functions host. Configuration, metadata and extension delivery still require compatible contracts; the first preview excludes Durable Functions and Service Bus extensions. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-separating-compute-in-azure-functions-building-for-scale-efficiency-an.md)
- Assignment, accepted link, initialized application and dispatch readiness are separate checkpoints. Planned retirement closes admission and drains buffered work plus HTTP response forwarding; a successful invocation response alone can precede completion of the response body. Unexpected runtime loss requests removal and rejects new work rather than transparently replaying invocations. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-separating-compute-in-azure-functions-building-for-scale-efficiency-an.md)
- Independent scaling and smaller images are architectural opportunities, not measured startup gains or final billing rules. The article explicitly leaves certificate identity, shared-key authority and replay-protection limitations for qualification; host code changes do not prove end-to-end platform readiness. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-separating-compute-in-azure-functions-building-for-scale-efficiency-an.md)

### Explicit relationships

Compute separation uses explicit lifecycle contracts; safe retirement depends-on full response completion. See [[distributed-systems-patterns]].

### Decision and quality notes

First-party architecture/prototype account. No preview rollout, security audit or performance result reproduced. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which supported Functions preview rehearsal verifies admission/config consistency, early identity access, full-stream drain, runtime loss, cross-app isolation and full activation-tail latency? See [[indexes/gaps]].


## 2026-11-23: Connector events retain at-least-once delivery and separate consent

### Typed entities

project: Azure Connectors; project: API Hub; project: Azure Functions; concept: Connector Namespace; concept: connection access policy; concept: Poll lease; file: raw/2026-11-23-rss-inside-the-architecture-how-connectors-work-with-azure-functions.md.

### Claims and evidence

- Microsoft describes Connector Namespace resources mapping application-facing connections to API Hub connections holding account OAuth consent. Entra access policies authorize caller identities separately from the consented account. Generated .NET/Python/Node SDKs use a shared runtime proxy; the described internals are not published in a public repository. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-inside-the-architecture-how-connectors-work-with-azure-functions.md)
- Managed trigger workflows deliver by webhook or a per-trigger Poll queue. Poll receive leases messages; acknowledgement deletes only with matching valid message/lock identity after successful invocation. Expired leases redeliver; approximate depth excludes leased messages. Large payloads can be references to workflow output, with a documented listener download cap. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-inside-the-architecture-how-connectors-work-with-azure-functions.md)
- SDK retries normally cover safe methods, but the handler must deduplicate external writes when whole events redeliver. Batch size/concurrency and target-based scaling have different semantics; type generation from connector metadata does not authorize a business action or guarantee exactly-once posts. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-inside-the-architecture-how-connectors-work-with-azure-functions.md)

### Explicit relationships

Connectors use API Hub and managed trigger workflows; safe external effects depend-on invocation-level idempotency and scoped consent. See [[azure-service-bus-and-functions-messaging]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

First-party architecture account with an ARM preview setup path; no namespace, OAuth consent, identity role or message created. Callback key details and operational examples omitted. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which connector contract suite verifies caller-versus-consented-account scope, lease expiry/redelivery, lost acknowledgements, large-payload bounds and duplicate-safe downstream writes? See [[indexes/gaps]].


## 2026-11-23: Grafana SRE investigation and action use different identities

### Typed entities

project: Azure Managed Grafana; project: Azure SRE Agent; concept: dashboard context; concept: managed identity; concept: recovery verification; file: raw/2026-11-23-rss-introducing-azure-sre-agent-in-azure-managed-grafana-the-dashboard-as.md.

### Claims and evidence

- The preview integration supplies dashboard URL/time/variables to an embedded SRE Agent and uses Grafana MCP inspection/query tools. Reads use configured data-source identities; Azure actions use the agent managed identity and separately configured tool permissions. Standard-tier Grafana, a connector and user roles are setup prerequisites, not automatically granted by enabling the pane. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-introducing-azure-sre-agent-in-azure-managed-grafana-the-dashboard-as.md)
- The planted-cache-leak demonstration approval-gates a restart and then rechecks telemetry. Initial command success precedes actual recovery; later uptime/cache/latency/error observations support temporary mitigation. Restart does not fix the unbounded cache and recurrence remains expected. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-introducing-azure-sre-agent-in-azure-managed-grafana-the-dashboard-as.md)

### Explicit relationships

Investigation uses dashboard semantics and telemetry; action authority depends-on agent identity and approvals; recovery depends-on observed service outcomes. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Synthetic first-party demo, not a production incident or local diagnosis. No connector/role/action configured; resource names, contact and exact incident timestamps omitted. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which least-privilege Grafana/SRE rehearsal verifies data-source identity limits, action approval/denial and delayed recovery checks without confusing restart success with a permanent fix? See [[indexes/gaps]].


## 2026-11-23: Flex worker containers exclude host ownership and several preview bindings

### Typed entities

project: Azure Functions Flex Consumption; concept: worker-only container; concept: Registry deployment; concept: immutable image digest; file: raw/2026-11-23-rss-public-preview-os-level-dependency-support-via-containers-for-azure-fu.md.

### Claims and evidence

- The public-preview model packages customer code, one supported language worker and OS dependencies in a Linux amd64 image while Azure operates the host/routing/scaling. Registry deployment uses functionAppConfig deployment storage type Registry with image/authentication details and omits the runtime field; unrelated scale/concurrency settings must be preserved. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-public-preview-os-level-dependency-support-via-containers-for-azure-fu.md)
- The capture excludes Durable Functions, Service Bus trigger/output extensions and availability zones, and provides no supported local Flex worker-container execution experience. Local source testing and complete deployed-image verification are separate. Customers patch/rebuild base OS, runtime, worker and dependencies; immutable image digests support release rollback. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-public-preview-os-level-dependency-support-via-containers-for-azure-fu.md)

### Explicit relationships

Worker containers use compute separation; compatibility depends-on supported image/worker/extension contracts. See [[container-supply-chain-and-compliance]] and [[distributed-systems-patterns]].

### Decision and quality notes

First-party preview announcement with rolling regional availability; no registry, image, resource or deployment changed. Arbitrary container hosting and production readiness are not inferred. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which supported-region worker-image rehearsal verifies native dependencies, registry identity, extension exclusions, full image startup, preserved app settings and digest-based rollback? See [[indexes/gaps]].


## 2026-11-25: Foundry improvement keeps candidate optimization separate from production adoption

### Typed entities

project: Microsoft Foundry; concept: golden evaluation dataset; concept: trace annotation; concept: agent optimizer; decision: controlled adoption. file: raw/2026-11-24-rss-continuous-improvement-comes-to-microsoft-foundry.md.

### Claims and evidence

- Microsoft describes an establish-identify-optimize-validate loop: experts annotate traces, evaluations define quality, insights group recurring failures, and agent optimizer tests candidate instruction, skill or model changes. Production changes require the team's adoption decision; versioned skills support reuse and rollback. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-continuous-improvement-comes-to-microsoft-foundry.md)
- The announcement distinguishes GA insights and external-framework visibility from preview rubric/annotation/dataset, skill/cost-optimization and Programmed Training additions. Hosted-agent concurrency improvements are GA while faster startup and the managed Copilot harness are preview; the full bundle is not uniformly GA. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-continuous-improvement-comes-to-microsoft-foundry.md)

### Explicit relationships

Improvement uses observed traces and versioned evaluations; activation depends-on accepted evidence and team authority. See [[agent-evaluation-and-benchmarks]] and [[ai-agent-harnesses]].

### Decision and quality notes

Vendor announcement dated November 17; cost savings, model comparisons and customer outcomes are not independent validation and are not adopted as local results. Related Microsoft announcements do not add independent support. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which versioned Foundry task corpus verifies annotation privacy, held-out evaluation, optimizer regressions, statistical uncertainty, adoption approval and rollback across the selected GA/preview features? See [[indexes/gaps]].


## 2026-11-27: SRE collaboration preserves separate identity and action boundaries

### Typed entities

project: Azure SRE Agent; project: Microsoft Teams; project: Slack; project: A2A; project: Microsoft Entra Agent ID; project: Microsoft Agent 365; file: raw/2026-11-27-rss-beyond-the-pilot-scaling-azure-sre-agent-across-your-enterprise.md.

### Claims and evidence

- The announcement separates public-preview Teams, A2A and Entra Agent ID integration from private-preview Slack integration. Its timed cross-team incident is an explanatory scenario, not a measured customer MTTR result. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-beyond-the-pilot-scaling-azure-sre-agent-across-your-enterprise.md)
- Chat access is granted per conversation and permitted participant; Azure resource access remains governed by each agent managed identity and RBAC. Entra Agent ID adds sponsorship and governance alongside that managed identity rather than replacing its Azure permissions. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-beyond-the-pilot-scaling-azure-sre-agent-across-your-enterprise.md)
- A2A collaboration requires configured connections and approved Entra-identified callers. Discovering a fix through another agent does not transfer resource permission or production approval rights; action policy can allow, require approval or block the operation. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-beyond-the-pilot-scaling-azure-sre-agent-across-your-enterprise.md)

### Explicit relationships

Cross-team collaboration uses approved A2A connections; remediation depends-on the owning identity and authorized approval. See [[ai-agent-identity-and-workload-auth]] and [[multi-agent-architectures]].

### Decision and quality notes

Vendor preview announcement and fictional incident. No chat sent, agent created, connection configured or rollback executed; governance integration is not tenant acceptance evidence. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which preview-eligible rehearsal verifies chat membership changes, A2A caller denial, separate managed/agent identities, owner-scoped approval, audit and recovery after a denied action? See [[indexes/gaps]].


## 2026-12-02: November azd releases separate stable extension contracts from preview hosts

### Typed entities

project: Azure Developer CLI; library: microsoft.foundry; library: azure.logicappsstandard; file: azure.yaml; concept: subprocess cancellation; file: raw/2026-12-01-rss-everything-released-in-november-2026-for-azure-developer-cli.md.

### Claims and evidence

- The roundup covers azd 1.37.3 through 1.40.0, reiterating Foundry bundle 1.0 GA with azd 1.37.0+ while Logic Apps Standard packaging remains preview. Extension-provided infrastructure layers and stable v1 deployment-message APIs have separate status from preview service capabilities. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-everything-released-in-november-2026-for-azure-developer-cli.md)
- Reported fixes preserve explicit workflow working directories, separate JSON errors on stderr from results on stdout, and terminate subprocesses on cancellation. Machine-wide Windows x64 MSI updates require elevation and stable installed/target versions; channel changes still use the installer. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-everything-released-in-november-2026-for-azure-developer-cli.md)

### Explicit relationships

Repeatable agent deployment depends-on scoped configuration, structured errors and child-process lifetime. See [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

Dated first-party roundup; the earlier Foundry GA account is the same vendor lineage, not independent reinforcement. No CLI or environment updated. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which pinned azd fixture verifies explicit working directories, stdout/stderr contracts, cancellation cleanup and preview extension behavior without provisioning shared resources? See [[indexes/gaps]].


## 2026-12-02: Azure SDK identity binding requires an explicit credential path

### Typed entities

project: Azure SDK; library: WorkloadIdentityCredential; library: AI Projects; concept: AKS identity binding; concept: release status; file: raw/2026-12-02-rss-azure-sdk-release-november-2026.md.

### Claims and evidence

- The November roundup describes opt-in AKS identity binding via direct WorkloadIdentityCredential construction across .NET, Python and Java. It explicitly excludes DefaultAzureCredential for this mode and describes proxy certificate/reload fixes; a default credential chain is not equivalent. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-azure-sdk-release-november-2026.md)
- AI Projects Python 2.10.0 adds voice-related options and hosted initialization snapshots; streaming transcription requires an explicit language and excludes realtime speech-to-speech. The larger package list separates stable management/provisioning releases from beta Agent Server and other previews; no uniform Azure-wide GA status follows. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-azure-sdk-release-november-2026.md)

### Explicit relationships

Identity binding depends-on the explicit credential/proxy path; voice protocol selection depends-on the model conversation mode. See [[ai-agent-identity-and-workload-auth]] and [[voice-agent-platforms-2026]].

### Decision and quality notes

First-party roundup labels the .NET identity paragraph under Azure Core 1.64.0 despite discussing Azure.Identity APIs. Exact owning package/version must be checked before implementation; do not infer it from that heading. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which pinned SDK/AKS fixture verifies proxy identity scope, certificate rotation, excluded default chains and voice protocol constraints without sensitive transcripts? See [[indexes/gaps]].

## Which App Service setting changes interrupt a Linux deployment

Microsoft reports that Kudu can defer a recycle for up to 40 minutes when a setting unrelated to a build changes during deployment. Build-critical settings still trigger an immediate recycle. A build that uses custom settings depends on identifying those settings as critical. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-deploy-faster-fix-faster-six-months-of-developer-experience-wins-on-az.md)

Entities: Azure App Service and Kudu (projects), deferred recycle (concept).

Evidence limit: Provider guidance for App Service on Linux. The same roundup labels the startup-log CLI commands as preview and limits initial FastAPI autodetection to Python 3.14 and later.

## Container Apps affinity during replica loss

Azure Container Apps uses an HTTP cookie for sticky routing. Affinity depends on HTTP ingress and single-revision mode. If the selected replica disappears, subsequent requests can reach another replica. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-web-session-affinity-in-azure-container-apps.md)

Entities: Azure Container Apps (project), session affinity (concept).

Evidence limit: Routing affinity provides no persistence guarantee for replica-local session state.

## Choosing the scope of Container Apps diagnostics

Microsoft’s diagnostics guide uses app-level detectors for one failing revision, including image pulls, exits and health probes. Shared failures across apps point to environment health, scaler, secret or mount detectors. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-web-diagnose-and-solve-problems-in-azure-container-apps.md)

Entities: Azure Container Apps (project), revision comparison (concept).

Compare working and failing revisions against application and system logs before treating a detector suggestion as the cause.

## Recovery after a Container Apps zone failure

Microsoft describes rerouting to healthy replicas after zone loss. In-flight requests may fail, affected jobs abort and replica-local state disappears even with affinity. A returning zone receives replicas through normal scaling and replacement. Healthy replicas need not move immediately. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-web-reliability-in-azure-container-apps.md)

Entities: Azure Container Apps (project), zone redundancy and session affinity (concepts).

This revisits the [November reliability guidance](../raw/2026-11-01-web-reliability-in-azure-container-apps.md) from the same publisher. Recovery depends on surviving capacity, resumable work and external state. Region loss requires a separate recovery plan.

## Verifying the Windows App Service patch

Microsoft’s December 14 update reports that the managed Windows rollout for CVE-2026-142748 finished. The notice concerns ASP.NET runtime compilation, including use through third-party components. It excludes .NET Core, .NET 5+ and App Service on Linux. Verification uses the `System.Web.dll` file version for the app’s bitness, with 4.8.9366.0 as the stated minimum. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-azure-app-service-dotnet-framework-security-updates.md)

Entities: Azure App Service (project), .NET Framework (library), `System.Web.dll` (file).

Record the runtime and hosting model first. For custom Windows containers, check the deployed image and its rebuild history separately. The platform rollout alone cannot establish its patch state.

## Checking both TLS connections on App Service

The December 2 notice extends worker TLS eligibility to Basic and new Standard deployments alongside existing Standard, Premium and Isolated plans. Client HTTPS ends at the front end. With end-to-end encryption enabled, the front end uses a separate TLS connection to the worker. The announced inbound hybrid post-quantum exchange stops at the front end. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-azure-app-service-end-to-end-tls.md)

Entities: Azure App Service (project), transport encryption (concept), plan selection (decision).

Check both connections independently. Measure worker CPU and response time under realistic connection reuse before paying for a larger plan. See [[distributed-systems-patterns#Identity after gateway TLS termination]].

## What a Linux App Service rollback restores

Microsoft’s Linux preview keeps the two preceding code deployments in app storage. Kudu restores the selected code, restarts the app and records a new history entry. App settings and connection strings retain their current values. Another deployment displaces the oldest copy. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-azure-app-service-linux-rollback.md)

Entities: Azure App Service and Kudu (projects), code rollback (concept).

Recovery depends on the older package working with the surviving configuration. Tag known-good packages and rehearse a setting change alongside a code change in staging. Data recovery still needs a separate backup plan.

## Replacing global Azure DevOps PATs

Microsoft schedules retirement of global personal access tokens in Azure DevOps Services for January 27, 2027. Its organization allowlist can block creation and regeneration while existing tokens continue until expiry or retirement. The restriction defaults to off. Microsoft recommends federated service connections for cross-organization pipelines, managed identities or service principals for services, and OAuth for interactive Git. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-azure-devops-pat-migration.md)

Entities: Azure DevOps Services and Microsoft Entra ID (projects), PAT allowlist (concept).

Migration depends on the workload. Inventory global tokens separately from organization-scoped exceptions and record an owner and replacement date for each exception. The guidance distinguishes on-premises Azure DevOps Server, where it recommends Windows authentication when available.

The January 2025 guidance described the organization restriction as a preview. superseded-by: [[azure-agent-automation-and-identity#Replacing global Azure DevOps PATs]] · 2026-12-17T09:05:16-05:00 · Microsoft’s December refresh says the policy has shipped. Enabling it remains an administrative choice. [Publisher history](../raw/2026-12-17-rss-azure-devops-pat-migration.md)

## When a Cosmos DB write is final

The Cosmos DB for NoSQL preview uses two-phase commit across partitions, containers or databases within one account and write region. The .NET example uses a stale ETag to trigger a 412 and abort all transaction writes. The preview requires enrollment and provisioned throughput with one write region. It limits each transaction to 100 operations and 2 MB and carries no SLA. Standard mode reports the final outcome. FastResponse can return while work continues, and secondary regions may temporarily show different versions across partitions. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-cosmosdb-dotnet-distributed-transactions.md)

Entities: Azure Cosmos DB (project), Microsoft.Azure.Cosmos (library), snapshot read (concept).

Keep transactional batch for one key in one container. When a receipt depends on a final outcome, use Standard mode and read the participating items in one snapshot. Recompute a rejected proposal from fresh state. See [[distributed-systems-patterns]].

Both the Build announcement and the follow-up describe cross-partition transactions as a preview. Only the follow-up documents the response modes above. confidence: 2 sources, last-confirmed 2026-12-17 (same publisher). [Build](../raw/2026-06-04-web-azure-cosmos-db-blog-announced-at-ms-build-2026-azure-cosmos-db-mcp-to.md) · [Transaction example](../raw/2026-12-17-rss-cosmosdb-dotnet-distributed-transactions.md)

## Pinning the Foundry version under test

Microsoft’s prompt agent example uses GitHub Actions and the preview Azure Developer CLI integration to deploy an immutable definition. The endpoint follows the newest version by default. The sample discards the reply and records no candidate version. Another deployer can change which version an unpinned evaluation reaches. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-foundry-prompt-agent-cicd.md)

Entities: Foundry Agent Service and GitHub Actions (projects), azure.yaml (file), version pinning (concept).

Pin production before deployment and confirm it stays pinned. Record the candidate ID, target it explicitly in regression tests and promote that same ID only after checking replies and tool calls. Retain the former ID for rollback. A successful sample run establishes deployment and invocation only. See [[agent-evaluation-and-benchmarks]].

## Keeping Aspire development credentials out of production

Microsoft’s preview lets AppHost manage an Entra registration. The local run can replace its certificate credentials, while Azure publication can establish trust in a user-assigned managed identity. Two runs using the same directory-wide name can overwrite each other’s callbacks and credentials even in separate resource groups. Noninteractive deployments default to no suffix.

Entities: Aspire 17 (project), Aspire.Hosting.Azure.EntraId (library), Entra app registration (concept).

Use separate registrations and set the tenant suffix explicitly in automation. For an externally managed registration, configure trust and redirects with its owner. Test route authorization and consent separately. Declaring permissions grants no consent. Removing an admin consent call may leave a grant behind. Deleting the resource group leaves the registration. See [[microsoft-dotnet-ai-stack]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-aspire-entra-id-managed-identity.md)

## Diagnosing Cosmos DB bucket throttling

Microsoft announced general availability for up to five throughput buckets on a container with dedicated provisioned throughput. Requests assigned to a bucket share its percentage ceiling across clients. Idle capacity stays shared. Unassigned traffic takes the container default if active. Serverless and shared database throughput are excluded.

Entities: Azure Cosmos DB for NoSQL (project), throughput bucket (concept), workload cap (decision).

Check the substatus before responding to HTTP 429. A workload hitting its cap gets `3212`. Changing configuration more than once in ten minutes gets `3213`. Compare foreground latency after retries with bulk progress, and check callers before deleting a bucket because its former valid ID can fall back to overall capacity. See [[distributed-systems-patterns]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-cosmosdb-throughput-buckets.md)

## Choosing a clean Cosmos DB recovery point

Replication carries destructive writes to other regions. Regional failover therefore leaves the damage in place. Microsoft recommends preserving evidence and available backups while reconstructing the earliest plausible compromise. The first visible deletion can come later. A point-in-time restore to a new account leaves out firewall rules, private endpoints and data-plane role assignments.

Entities: Azure Cosmos DB (project), recovery cutoff (decision), change feed (concept).

Contain compromised access before recovery. In isolation, rebuild those controls from a trusted baseline and check expiry settings, change feed consumers and downstream state before reconnecting. Time the drill through reconciliation. A successful restore command only measures part of the outage.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-azure-cosmosdb-ransomware-recovery.md)

## Tracing a Foundry agent list timeout

In Microsoft’s customer-managed network example, the project proxy uses the delegated agent subnet to sign in and read the Cosmos DB index. A successful deployment can still time out when listing agents. Peering supplies a route, but a private DNS zone linked only to the hub can leave the spoke without the right answer.

Entities: Foundry Agent Service and Microsoft Entra ID (projects), private DNS (concept).

Check that the account resolves to the approved endpoint address from the agent network. Then check platform sign-in separately. In the author’s test, registering the firewall CA for tool traffic did not cover managed identity. A targeted TLS inspection exception for identity traffic fixed the timeout. Confirm the failing path before changing firewall policy.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-azure-foundry-hosted-agent-network-checks.md)

## Sizing Foundry sessions on a connected AKS cluster

Foundry’s December preview keeps deployment orchestration and authenticated routing with Microsoft. Each session uses a pod in a lightweight VM on a dedicated pool. The operator owns cluster upgrades, networking, identities, images and capacity. The preview takes container images and lacks memory snapshots.

Entities: Foundry Agent Service (project), Azure Kubernetes Service (project), hosting choice (decision).

Estimate concurrency from available pool capacity and measure cold starts. Check the installation identity separately from the agent identity. Some installation paths require cluster administration. Confirm subscription eligibility and both billing components before budgeting. See [[kubernetes-platform-governance-and-cicd]].

confidence: 1 source, last-confirmed 2026-12-20 (public preview). [Source](../raw/2026-12-20-rss-azure-foundry-hosted-agents-on-aks.md)

Earlier claim · The [September roundup](../raw/2026-09-13-rss-microsoft-foundry-what-s-new-in-microsoft-foundry-july-and-august-2026.md) described managed hosting for Foundry Hosted Agents.

> superseded-by: [Detailed evidence](../raw/2026-12-20-rss-azure-foundry-hosted-agents-on-aks.md) · 2026-12-20T09:05:30-05:00 · The December announcement expands the hosting options to include connected AKS in preview. The earlier general availability statement still applies to managed hosting.

## Blocking preview requests at the Foundry project endpoint

The project gateway uses `DISABLE_PREVIEW_FEATURES=true` set directly on the parent AIServices account. Inherited and project tags do not enable enforcement. The older `AZML_DISABLE_PREVIEW_FEATURE` hides portal controls only. With enforcement on, an `api-version` containing `preview` or a `Foundry-Features` assignment with a value ending in `Preview` triggers HTTP 403 with `PreviewFeaturesDisabled`, even for a generally available operation.

Entities: Microsoft Foundry (project), preview enforcement (decision), request classification (concept).

On a test resource compare the actual SDK headers for a blocked call with a normal request to the same operation. Check management APIs, Azure OpenAI, Speech, Language and external search endpoints separately. The project gateway does not cover them.

confidence: 1 source, last-confirmed 2026-12-23 (Microsoft scope and rollout guidance). [Source](../raw/2026-12-23-rss-azure-foundry-block-preview-api-calls.md)

## Separating registry push and pull permissions

Microsoft’s workflow uses the deployment login to push a build to Azure Container Registry. Starting a revision depends on the app’s own pull access. The guide configures the app’s managed identity for the registry and assigns `AcrPull`. A successful push alone leaves the runtime path untested.

Entities: Azure Container Apps (project), GitHub Actions (project), managed identity (concept).

Relationship: Registry pull uses managed identity.

For a separate build, record the artifact digest, requested image and running revision. Verify a fresh pull with the app identity before moving traffic. Recheck action versions and authentication choices before adapting this May 2025 example. See [[github-actions-platform-operations]].

confidence: 1 source, last-confirmed 2026-12-24 (dated Microsoft walkthrough). [Source](../raw/2026-12-24-web-azure-container-apps-github-actions.md)

Earlier claim · The public registry example deploys a mutable `latest` tag.

> superseded-by: [Detailed evidence](../raw/2026-12-24-web-azure-container-apps-github-actions.md) · 2026-12-24T09:05:05-05:00 · For a separately built image, the guide’s explicit cache and revision guidance supersedes the illustrative tag. Use a unique build tag and verify the resolved digest. A tag alone does not establish immutable content.

## Matching GitHub subjects to Azure federation

GitHub describes ID-bearing default subjects for repositories created, renamed or transferred after July 15, 2026. Older unchanged repositories retain the prior format unless opted in. The guide excludes Enterprise Server from this change. The permission `id-token: write` allows requesting an identity token. Azure separately controls resource access.

Entities: GitHub Actions (project), Microsoft Entra ID (project), federated subject (concept).

Relationship: Azure token exchange depends-on the job’s actual subject and audience matching the configured trust.

Test the intended deployment and a disallowed branch against the environment rules and federation conditions. Inspect only the necessary claim fields. Include customized subjects and check the audience before broadening permissions.

confidence: 1 source, last-confirmed 2026-12-26 (GitHub guide, no live tenant validation). [Source](../raw/2026-12-26-web-github-actions-azure-oidc.md)

### Rechecking trust after a repository change

GitHub’s guidance and two Azure Developer CLI release accounts support checking the actual subject after a rename, transfer or template change. A successful setup command alone cannot establish that Azure will accept the job.

confidence: 3 sources, last-confirmed 2026-12-26 (reinforced configuration check, only GitHub specifies the cutoff). [GitHub](../raw/2026-12-26-web-github-actions-azure-oidc.md), [custom subjects](../raw/2026-06-28-rss-azure-sdk-blog-azure-developer-cli-azd.md) and [immutable subjects](../raw/2026-09-04-rss-azure-blog-azure-developer-cli-azd-august-2026.md).

## Refreshing cached credentials during rotation

Microsoft recommends caching Key Vault secrets in memory to reduce requests and refreshing the cache on rotation. A resource with two credentials can keep one valid while clients switch. The suggested 60–90 days is an example. The rotation interval follows policy and sensitivity.

Entities: Azure Key Vault and Event Grid (projects), credential rotation (concept).

Relationship: Rotation monitoring uses lifecycle events and access logs. Retiring the old credential safely depends-on verifying consumer refresh.

With synthetic credentials, delay an event for one worker and throttle its refresh. Verify recovery with backoff and check that every worker uses the new version before retiring the old one. Record version identifiers only. Keep ordinary feature settings outside the secret store.

confidence: 1 source, last-confirmed 2026-12-30 (Microsoft guidance, no consumer or delivery guarantees verified). [Source](../raw/2026-12-30-web-azure-key-vault-secret-rotation.md)

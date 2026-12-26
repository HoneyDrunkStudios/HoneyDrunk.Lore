# MCP Tool Governance and App Surfaces

## Decision-useful summary
MCP adoption is moving from “connect any server” toward governed, portable tool surfaces. Docker's Custom MCP Catalogs and Profiles separate organization-approved MCP server supply from individual/team work-mode composition, and both can be distributed as OCI artifacts. Microsoft’s MCP Inspector signal reinforces the complementary developer loop: test tools and app widgets locally before binding them into assistant clients. For HoneyDrunk, the useful pattern is catalog → profile → local validation → client deployment, with secrets/network/tool-surface controls handled outside the prompt. [sources: raw/2026-05-21-rss-docker-blog-custom-mcp-catalogs-and-profiles-advancing-enterprise-mcp-.md; raw/2026-05-21-youtube-microsoft-developer-youtube-test-your-mcp-app-ui-locally-react-fluent-.md]

## Claims
- Docker Custom MCP Catalogs let organizations curate approved MCP servers, including Docker MCP Catalog entries, community servers, and internally built servers, and distribute them as immutable OCI artifacts via container registries. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-docker-blog-custom-mcp-catalogs-and-profiles-advancing-enterprise-mcp-.md]
- Custom catalogs can reference Docker catalog servers such as Playwright, GitHub, Context7, Atlassian, Notion, and Markitdown, plus a custom server described by YAML metadata and packaged as a Docker image. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-docker-blog-custom-mcp-catalogs-and-profiles-advancing-enterprise-mcp-.md]
- Docker MCP Profiles are named groupings of MCP servers for workflows such as coding or planning; profiles can persist server configuration, connect to agent clients, disable individual tools to reduce context, and be pushed/pulled as OCI artifacts. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-docker-blog-custom-mcp-catalogs-and-profiles-advancing-enterprise-mcp-.md]
- Docker frames future MCP governance around policy controls restricting usage to approved catalogs/trusted sources, profile-scoped secrets/configuration, better discoverability/sharing, and pairing profiles with agent skills. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-docker-blog-custom-mcp-catalogs-and-profiles-advancing-enterprise-mcp-.md]
- Microsoft Developer's MCP Inspector short says developers can run `npx @modelcontextprotocol/inspector`, connect local or hosted MCP servers, validate raw tool calls, and load/interact with a React Fluent UI app widget locally. confidence: 1 YouTube metadata source, last-confirmed 2026-05-21. [source: raw/2026-05-21-youtube-microsoft-developer-youtube-test-your-mcp-app-ui-locally-react-fluent-.md]

## Typed entities
- protocol: Model Context Protocol
- product: Docker MCP Catalog
- feature: Custom MCP Catalogs
- feature: Docker MCP Profiles
- product/tool: Docker Desktop
- command group: `docker mcp catalog`
- command group: `docker mcp profile`
- artifact format: OCI artifact
- registry: Docker Hub / container registry
- MCP server: Playwright
- MCP server: GitHub official
- MCP server: Context7
- MCP server: Atlassian
- MCP server: Notion
- MCP server: Markitdown
- example MCP server: roll-dice
- assistant client: Claude Code
- tool: MCP Inspector
- UI framework: React Fluent UI
- concept: MCP app widget
- concept: profile-scoped secrets
- concept: tool-surface minimization

## Explicit relationships
- Custom MCP Catalogs use OCI registries to distribute approved MCP server lists.
- MCP Profiles depend-on catalogs and server configuration to compose workflow-specific tool surfaces.
- MCP Profiles reduce context pressure by disabling irrelevant tools for a task/profile.
- Organization governance uses Custom Catalogs; day-to-day developer workflow uses Profiles.
- MCP Inspector uses local/hybrid MCP server connections to validate tool calls and app widgets before client deployment.
- Profile-scoped secrets supersede ad-hoc project-level `mcp.json` secrets when stronger isolation/configuration reuse is needed.
- [[AI Agent Harnesses]] uses MCP governance as part of tool, context, and permission management.
- [[microsoft-dotnet-ai-stack]] uses MCP app samples and Inspector-style validation for app-surface development.

## HoneyDrunk implications
- Define small OpenClaw/Grid profiles for modes like coding, planning, sourcing, Lore ingest, and browser QA; avoid loading every tool into every session.
- If using external MCP servers, promote trusted ones into an approved catalog and record provenance/version/source before team reuse.
- Validate MCP app widgets with MCP Inspector before integrating them into a client; broken widget/tool round trips should fail locally.
- Keep secrets and network policy as runtime/profile infrastructure, not as prompt instructions.

## Confidence and quality notes
- Quality posture: decision-usable as an MCP governance pattern; Docker claims are vendor-authored and should be validated in the local Windows/OpenClaw environment before standardization.
- Weak spots: Microsoft source is YouTube metadata for a short, not detailed documentation; use it as a pointer to Inspector workflow, then verify against official MCP docs/labs.
- Privacy filter: no secrets or private server names copied; example Docker Hub namespace from raw omitted because it is not decision-relevant.

## 2026-05-22 compile additions

### Claims
- Microsoft.AgentGovernance.Extensions.ModelContextProtocol is a Public Preview .NET 8+ package for the official MCP C# SDK that adds `WithGovernance(...)` to `IMcpServerBuilder` for startup scanning, policy enforcement, runtime tool-call governance, response sanitization, audit, and metrics. confidence: 1 vendor source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-announcing-agent-governance-toolkit-mcp-extensions-for-net.md]
- The MCP governance extension is designed to fail closed by default: startup tool scanning, unsafe-tool failure, response sanitization, fallback-handler governance, audit, and metrics are enabled by default in the described options. confidence: 1 vendor source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-announcing-agent-governance-toolkit-mcp-extensions-for-net.md]
- The built-in scanner targets MCP tool-definition risks including tool poisoning, typosquatting, hidden instructions, rug pulls, schema abuse, cross-server attacks, and description injection; detection still depends on threshold tuning and threat model. confidence: 1 vendor source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-announcing-agent-governance-toolkit-mcp-extensions-for-net.md]
- Runtime MCP policy can allow, deny, or rate-limit tool calls using YAML-backed Agent Governance policies and authenticated/default agent identities. confidence: 1 vendor source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-announcing-agent-governance-toolkit-mcp-extensions-for-net.md]
- The response sanitizer scans tool output for prompt-injection tags, override phrasing, credential leakage patterns, and exfiltration-oriented URLs before model return, but sanitizer effectiveness depends on local pattern tuning. confidence: 1 vendor source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-announcing-agent-governance-toolkit-mcp-extensions-for-net.md]

### Typed entities
- package: `Microsoft.AgentGovernance.Extensions.ModelContextProtocol`
- SDK: official MCP C# SDK
- API: `IMcpServerBuilder.WithGovernance(...)`
- config: `McpGovernanceOptions`
- policy format: YAML Agent Governance policy
- identity: agent DID
- control: startup tool-definition scanning
- control: runtime policy enforcement
- control: response sanitization
- control: audit and metrics
- threat: tool poisoning
- threat: typosquatting
- threat: description injection
- threat: schema abuse

### Explicit relationships
- `WithGovernance(...)` extends MCP C# SDK builder pipelines without requiring a forked SDK or proxy process.
- Startup scanning supersedes exposing unvetted MCP tool metadata to clients when unsafe definitions are detected.
- Runtime policy enforcement depends-on agent identity and YAML policy rules.
- Response sanitization complements, but does not replace, execution-layer sandboxing and least-privilege tool design.
- [[microsoft-dotnet-ai-stack]] uses MCP governance extensions as .NET-specific production-hardening signal.

### HoneyDrunk implications
- If HoneyDrunk builds .NET MCP servers, governance should be a default builder-layer concern, not ad hoc per-tool checks.
- Keep policy files outside application code so agent/tool authorization can change without redeploying binaries.
- Treat Microsoft defaults as a baseline; tune risk thresholds and sanitizer patterns with HoneyDrunk-specific false-positive/false-negative tests.

## 2026-05-30 compile additions

### Claims
- OpenAI Secure MCP Tunnel lets supported OpenAI surfaces reach private MCP servers without public inbound access by running `tunnel-client` inside the network; the client long-polls OpenAI over outbound HTTPS, forwards JSON-RPC requests to a local stdio or HTTP MCP server, and returns responses through the same tunnel. confidence: 1 official vendor docs source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-openai-secure-mcp-tunnel.md]
- Secure MCP Tunnel requires tunnel identity, a runtime API key with tunnel read/use permissions, outbound HTTPS to OpenAI, and local reachability to the private MCP server; optional controls include outbound proxies, custom CA bundles, control-plane mTLS, and MCP-side mTLS. confidence: 1 official vendor docs source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-openai-secure-mcp-tunnel.md]
- OpenAI's Harpoon embedded MCP server can expose narrowly allowlisted private HTTP targets through the tunnel, but is explicitly not a general-purpose proxy because callers cannot choose arbitrary hosts and request/response limits are bounded. confidence: 1 official vendor docs source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-openai-secure-mcp-tunnel.md]
- Azure Container Apps dynamic sessions can expose a platform-managed MCP server for shell session pools in preview, with built-in `launchShell` and `runShellCommandInRemoteEnvironment` tools authenticated by an `x-ms-apikey` header. confidence: 1 Microsoft Learn source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-microsoft-learn-tutorial-use-mcp-with-dynamic-sessions-shell.md]

### Typed entities
- product: OpenAI Secure MCP Tunnel
- binary/tool: `tunnel-client`
- endpoint family: `/v1/tunnel/*`
- control: outbound-only HTTPS
- control: control-plane mTLS
- embedded MCP server: Harpoon
- platform: Azure Container Apps dynamic sessions
- tool: `launchShell`
- tool: `runShellCommandInRemoteEnvironment`
- auth header: `x-ms-apikey`

### Explicit relationships
- Secure MCP Tunnel uses an outbound client to keep private MCP servers off the public internet while exposing a supported OpenAI MCP request path.
- Tunnel runtime keys depend-on scoped tunnel read/use permissions and should be treated as secrets.
- Allowlisted HTTP callouts complement MCP tools but do not supersede proper private API authorization.
- Azure dynamic-session MCP uses platform-managed shell execution environments rather than custom MCP server code.
- [[ai-agent-harnesses]] depends-on private-tool connectivity patterns when agents need network-internal tools.

### HoneyDrunk implications
- For private HoneyDrunk MCP servers, compare OpenAI Secure MCP Tunnel, Cloudflare-style self-managed sandboxes, and Azure Container Apps dynamic sessions by trust boundary, logging, mTLS, key handling, and local Windows/dev ergonomics.
- Do not commit local MCP API keys or tunnel runtime keys in `.vscode/mcp.json` or equivalent project files; prefer environment variables or secret stores.
- Treat tunneled private HTTP targets as a small allowlist with explicit method and response limits, not a backdoor proxy into the network.

## 2026-05-31 compile additions

### Claims
- Azure MCP Server is now distributed as platform-specific MCP Bundles (`.mcpb`) that package a manifest, server binary, and dependencies so Claude Desktop and compatible clients can install the server without Node.js, Python, .NET SDK, or Docker. confidence: 1 Microsoft Azure blog source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-azure-blog-azure-mcp-server-now-available-as-an-mcp-bundle-mcpb.md]
- Azure MCP Server MCPB exposes the same Azure MCP Server capabilities as other install methods, including 100+ Azure service tools, Azure CLI command generation, infrastructure guidance, architecture recommendations, and diagnostics. confidence: 1 Microsoft Azure blog source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-azure-blog-azure-mcp-server-now-available-as-an-mcp-bundle-mcpb.md]
- The MCPB installation path improves end-user setup but increases the importance of bundle provenance, platform matching, client extension trust, Azure credential scope, and tool/profile governance because the server can reach real Azure resources after authentication. confidence: 1 Microsoft Azure blog source plus compile judgment, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-azure-blog-azure-mcp-server-now-available-as-an-mcp-bundle-mcpb.md]
- Hugging Face community discussion in the agent glossary frames MCP as a protocol that standardizes the tool-use to harness connection, reinforcing MCP as a harness/tool-call interface rather than the agent itself. confidence: 1 source with community discussion, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-hugging-face-blog-harness-scaffold-and-the-ai-agent-terms-worth-gettin.md]

### Typed entities
- package format: MCP Bundle / `.mcpb`
- product: Azure MCP Server
- client: Claude Desktop
- runtime: Node.js
- runtime: Python
- runtime: .NET SDK
- runtime: Docker Engine
- concept: bundle provenance
- concept: MCP as tool-use interface

### Explicit relationships
- MCP Bundles package MCP servers and dependencies into client-installable artifacts.
- Azure MCP Server MCPB supersedes runtime-specific setup for Claude Desktop users who need low-friction installation.
- Easy MCP installation depends-on stronger catalog/profile governance because install friction is no longer a meaningful safety barrier.
- MCP standardizes tool-call interoperability between a harness and external capabilities.

### HoneyDrunk implications
- If HoneyDrunk uses `.mcpb` packages, require source, release, platform, hash/signature if available, and approved-tool profile review before broad use.
- For Azure MCP, authenticate with least-privilege Azure identities; a convenient bundle still exposes powerful cloud-management tools.

## 2026-06-01 compile additions

### Claims
- Microsoft Learn distinguishes two Azure Container Apps MCP hosting/auth models: standalone container apps use built-in authentication backed by Microsoft Entra ID and bearer tokens, while platform-managed dynamic-session MCP uses an opaque API key in the `x-ms-apikey` header scoped to the session pool. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-secure-mcp-servers-on-azure-container-apps.md]
- For standalone MCP servers, Microsoft recommends network restrictions or VNet integration, rate limiting, tool-argument validation, trusted CORS origins for web clients, and bearer-token client configuration that keeps tokens out of committed config. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-secure-mcp-servers-on-azure-container-apps.md]
- For dynamic-session MCP, Microsoft warns that the API key grants access to all tools and sessions in the pool; recommended controls include Hyper-V-isolated sessions, egress control, short idle cooldowns, Key Vault or Container Apps secret storage, and key rotation awareness because validation results can be cached briefly after regeneration. confidence: 1 Microsoft Learn source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-secure-mcp-servers-on-azure-container-apps.md]

### Typed entities
- platform: Azure Container Apps
- hosting model: standalone MCP server
- hosting model: dynamic sessions MCP
- auth mechanism: Microsoft Entra ID bearer token
- auth mechanism: `x-ms-apikey`
- control: CORS trusted origins
- control: VNet integration / IP restrictions
- control: session-pool API key rotation
- control: Hyper-V-isolated container session

### Explicit relationships
- Standalone MCP servers depend-on application-owned auth, authorization, rate limiting, and input validation.
- Dynamic-session MCP depends-on session-pool API-key custody because one key can create environments and execute code across the pool.
- Auth-header choice depends-on MCP hosting model; `x-ms-apikey` and bearer-token authentication are not interchangeable.

### HoneyDrunk implications
- For private HoneyDrunk MCP servers, document the hosting model and auth header explicitly in profile/catalog metadata.
- Treat session-pool API keys as high-risk secrets; never commit them to `.vscode/mcp.json`, repo settings, or shared wiki pages.

## 2026-06-02 compile additions

### Claims
- Google announced a Google Pay & Wallet Developer MCP server that lets AI development assistants search official Pay/Wallet documentation, access integration/account details, validate or amend Wallet pass JWT/JSON definitions, inspect integration metrics/errors, and create/configure integrations from the development environment. confidence: 1 Google Developers source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-google-developers-blog-supercharge-your-integration-workflow-with-the-.md]
- The Google Pay & Wallet MCP server reinforces a pattern where vendor MCP servers are not generic docs search: they may combine RAG documentation, authenticated account state, validation tools, metrics, and mutating setup actions, so catalog/profile governance must distinguish read-only and write-capable tools. confidence: 1 source plus compile judgment, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-google-developers-blog-supercharge-your-integration-workflow-with-the-.md]

### Typed entities
- product: Google Pay & Wallet Developer MCP server
- protocol: Model Context Protocol
- tool: `search_documentation`
- capability: Wallet pass JWT/JSON validation
- capability: merchant/integration account inspection
- capability: integration metrics/error inspection
- capability: merchant account and integration creation
- assistant clients: Antigravity, Cursor, Visual Studio Code

### Explicit relationships
- Vendor MCP servers use authenticated account state and official documentation to ground agent output.
- Pay/Wallet MCP validation tools complement integration testing by catching pass-definition errors before application use.
- Mutating MCP tools depend-on profile-level approval, identity scope, and audit logging because they can create or configure payment integrations.

### HoneyDrunk implications
- Catalog vendor MCP servers with per-tool capability labels: docs-only, account-read, validation, metrics, and mutating configuration.
- Do not expose payment or wallet setup tools to broad coding profiles without scoped credentials and explicit approval gates.

## 2026-06-03 compile additions

### Claims
- Google AI Edge Gallery now supports experimental MCP over Streamable HTTP on Android, dynamically importing tool definitions and resource schemas into an on-device model prompt while reasoning/tool selection happens locally on the phone. confidence: 1 Google Developers source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-google-developers-blog-a-smarter-google-ai-edge-gallery-mcp-integratio.md]
- Google recommends short MCP tool descriptions and bite-sized returned data for on-device models because mobile context windows and latency budgets are smaller than server-side frontier models. confidence: 1 Google Developers source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-google-developers-blog-a-smarter-google-ai-edge-gallery-mcp-integratio.md]
- Azure Cosmos DB MCP Toolkit v1.1.2 is generally available with Microsoft Foundry catalog integration, Entra ID/RBAC/managed identity support, multi-provider embeddings, structured 403 responses, startup validation, and `/mcp` HTTP transport compatibility. confidence: 1 Microsoft Azure Cosmos DB Blog source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-azure-cosmos-db-blog-azure-cosmos-db-mcp-toolkit-is-now-generally-avai.md]
- The Cosmos DB MCP Toolkit exposes database discovery, container listing, recent-document retrieval, ID lookup, text search, vector search, and approximate-schema sampling tools, making production databases directly reachable by agents through MCP. confidence: 1 Microsoft source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-azure-cosmos-db-blog-azure-cosmos-db-mcp-toolkit-is-now-generally-avai.md]
- DigitalOcean Serverless Inference supports remote MCP tools in inference requests, including authenticated MCP servers and `allowed_tools` constraints, which reinforces MCP as a provider-level tool-routing surface as well as a local agent-client protocol. confidence: 1 DigitalOcean source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-digitalocean-digitalocean-serverless-inference-a-deep-dive.md]

### Typed entities
- app: Google AI Edge Gallery
- protocol transport: MCP Streamable HTTP
- model: Gemma 4
- product: Azure Cosmos DB MCP Toolkit v1.1.2
- product/platform: Microsoft Foundry
- service: Azure Cosmos DB
- auth: Microsoft Entra ID / RBAC / managed identity
- tool: `list_databases`
- tool: `list_collections`
- tool: `get_recent_documents`
- tool: `find_document_by_id`
- tool: `text_search`
- tool: `vector_search`
- tool: `get_approximate_schema`
- product: DigitalOcean Serverless Inference
- request field: `allowed_tools`

### Explicit relationships
- On-device MCP uses external servers for execution while local models decide tool selection, so privacy depends-on both local reasoning boundaries and remote tool/data policy.
- MCP tool descriptions and response size depend-on the model context/latency budget of the client, especially on mobile.
- Cosmos DB MCP Toolkit uses RBAC/managed identity to constrain database access but still depends-on profile-level capability governance because database tools can reveal or mutate production context depending on implementation.
- Provider-hosted inference APIs can act as MCP clients, so MCP governance must cover both local desktop clients and model-provider request surfaces.

### HoneyDrunk implications
- Label MCP tools by execution location and data sensitivity: local-device reasoning, local server, cloud server, production database read, production database write, and external network action.
- Do not connect production Cosmos DB MCP tools to broad coding profiles without read/write separation, scoped identities, schema/data redaction rules, and audit logging.
- For on-device/mobile agent experiments, keep tool descriptions compact and return summarized data; mobile MCP usability will fail if server tools dump large records into small contexts.

### Quality notes
- Microsoft and Google sources are vendor-authored but concrete implementation signals. Validate current toolkit versions, Foundry catalog behavior, and auth defaults before production database access.

## 2026-06-04 compile additions

### Claims
- Foundry Toolboxes give agents a managed endpoint for tool types, with skills as versioned project-scoped catalog entries discoverable as MCP resources and tool search for selecting task-relevant tools instead of exposing the full surface. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-and-run-agents-at-scale-with-microsoft-fo.md]
- Foundry IQ is generally available as a knowledge layer behind Foundry agents, unifying Work IQ, Fabric IQ, Azure SQL, File Search, and MCP sources behind a retrieval endpoint; this makes retrieval sources part of the governed tool surface. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-microsoft-foundry-blog-build-and-run-agents-at-scale-with-microsoft-fo.md]
- Azure Cosmos DB Build 2026 announcements reinforce that database MCP governance is expanding beyond connection: MCP Toolkit is GA, Agent Kit adds 100+ coding-agent best-practice rules, Agent Memory Toolkit is in public preview, and semantic reranking improves RAG retrieval quality. confidence: 1 Microsoft Azure Cosmos DB source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-azure-cosmos-db-blog-announced-at-ms-build-2026-azure-cosmos-db-mcp-to.md]
  - superseded-by: [[cloud-data-platforms-and-analytics#Separating retrieval scores from semantic ranking]] · 2026-12-26T09:04:38-05:00 · The November guidance qualifies the June quality claim. Gains depend on the retrieved candidates and workload. Measure relevance before assuming an improvement. confidence: 1 source, last-confirmed 2026-12-26. [November announcement](../raw/2026-12-26-rss-cosmos-db-reranking-bm25-scores.md)
- Cosmos DB Global Secondary Indexes are GA and can isolate query/vector/full-text workloads from transactional source containers, which matters when agents use operational databases for retrieval or memory. confidence: 1 Microsoft Azure Cosmos DB source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-azure-cosmos-db-blog-announced-at-ms-build-2026-azure-cosmos-db-mcp-to.md]

### Typed entities
- product: Foundry Toolboxes
- feature: Skills in Toolboxes
- feature: Tool search
- product: Foundry IQ
- product: Work IQ
- product: Fabric IQ
- product: Azure Cosmos DB Agent Kit
- product: Azure Cosmos DB Agent Memory Toolkit
- feature: Semantic Reranking
- feature: Global Secondary Indexes / GSI

### Explicit relationships
- Toolboxes use managed endpoints and project-scoped catalogs to govern agent tool discovery.
- Tool search reduces tool-surface exposure by selecting relevant tools per task.
- Foundry IQ uses MCP and enterprise data sources as governed retrieval inputs.
- Cosmos DB Agent Kit uses rule-based guidance to steer coding agents toward database best practices.
- Global Secondary Indexes complement agent retrieval by isolating secondary query patterns from transactional containers.

### HoneyDrunk implications
- Catalog MCP/tool entries with capability class, data source, identity scope, mutability, and retrieval size limits.
- Treat "tool search" as a governance feature only if the underlying catalog is already curated; search over unsafe tools still exposes unsafe tools.
- For database-backed agents, separate operational writes, read-only retrieval, schema sampling, memory storage, and vector/full-text workloads by identity and container/index policy.

## 2026-06-05 compile additions

### Claims
- Foundry IQ knowledge bases are generally available with a Foundry IQ MCP server that exposes governed knowledge bases to any MCP-compatible host, including Claude, ChatGPT, LangChain, and Microsoft Agent Framework. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-foundry-iq-build-smarter-agents-faster-with-unified-knowledge-and-server.md]
- Foundry IQ can treat MCP servers themselves as knowledge sources inside a multi-source knowledge base, so MCP is both an access protocol for agents and an ingest/retrieval source inside Microsoft's knowledge layer. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-foundry-iq-build-smarter-agents-faster-with-unified-knowledge-and-server.md]
- Microsoft Fabric Build 2026 says Fabric IQ tools and skills are accessible through GitHub Copilot CLI via Agent Skills for Fabric, letting terminal agents query Power BI reports and semantic models through governed Fabric context. confidence: 1 Microsoft Fabric source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-microsoft-build-2026-building-agentic-apps-with-microsoft-fabric-and-mic.md]
- Anthropic's Agent SDK credit article states third-party apps can authenticate with a user's Claude subscription through the Agent SDK, which makes app/SDK authentication mode part of tool-governance and billing policy. confidence: 1 Anthropic Help Center source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-use-the-claude-agent-sdk-with-your-claude-plan.md]

### Typed entities
- product: Foundry IQ MCP server
- product: Fabric IQ
- tool package: Agent Skills for Fabric
- client: GitHub Copilot CLI
- data product: Power BI semantic model
- SDK: Claude Agent SDK
- concept: subscription-authenticated third-party app

### Explicit relationships
- Foundry IQ MCP server uses MCP as a governed retrieval interface.
- MCP servers can also serve as inputs to multi-source knowledge bases, so provenance and capability metadata matter on both ingress and egress.
- Agent Skills for Fabric expose governed Fabric/Power BI context to coding-agent CLIs.
- Third-party Agent SDK apps depend-on user subscription authentication and plan-specific billing/credit rules.

### HoneyDrunk implications
- Catalog knowledge MCP servers separately from action MCP servers: retrieval-only knowledge sources still need source provenance, sensitivity labels, indexing status, and citation behavior.
- If using Fabric/Power BI agent skills, label them as business-data tools with strict identity, audit, and export controls rather than generic coding helpers.
- For third-party Agent SDK apps, record whether the app bills through individual subscription credits or an organization API key before team use.

### Quality notes
- Microsoft and Anthropic claims are product/platform documentation. Verify current auth headers, workspace admin controls, and data-retention terms before connecting private HoneyDrunk data.

## 2026-06-07 compile additions

### Claims
- Reachy Mini remote tools show a narrow MCP governance pattern: built-in robot tools remain local/trusted, shareable stateless capabilities can run as public Hugging Face Gradio Spaces, and profiles decide which local or remote tools are active. confidence: 1 Hugging Face/Pollen Robotics source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-adding-mcp-tools-to-reachy-mini.md]
- Reachy Mini remote Space installation validates the Space on the Hub, probes the standard Gradio `/gradio_api/mcp/` endpoint, discovers tools, namespaces local tool IDs, persists installed sources, and fails fast on name collisions. confidence: 1 source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-adding-mcp-tools-to-reachy-mini.md]
- The current Reachy Mini remote-tool path supports public MCP-compatible Gradio Spaces but not private/authenticated Spaces, non-Gradio Spaces, arbitrary raw MCP URLs, or guaranteed parallel tool orchestration. confidence: 1 source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-adding-mcp-tools-to-reachy-mini.md]
- GitHub enterprise-managed plugins can automatically install plugins and enforce hooks/MCP configurations for VS Code and Copilot CLI users licensed through Copilot Business or Enterprise, using enterprise-managed client settings. confidence: 1 GitHub changelog source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-enterprise-managed-plugins-in-vs-code-in-public-preview.md]

### Typed entities
- product: Reachy Mini conversation app
- platform: Hugging Face Gradio Spaces
- endpoint: `/gradio_api/mcp/`
- file: `tools.txt`
- file: `installed_tool_spaces.json`
- product: GitHub Copilot CLI
- editor: Visual Studio Code
- config file: `.github-private/.github/copilot/settings.json`
- concept: enterprise-managed client settings

### Explicit relationships
- Profile-level tool lists govern whether a discovered MCP tool is actually callable.
- Namespaced remote tool IDs prevent collisions between local tools and multiple remote Spaces.
- Public remote MCP tools complement local custom tools but do not supersede private-tool authentication requirements.
- Enterprise-managed plugin settings use central configuration to enforce always-on hooks and MCP configurations across client surfaces.

### HoneyDrunk implications
- For OpenClaw profiles, require namespace/provenance metadata for remote tools and keep public unauthenticated tools separate from private/internal MCP tools.
- Do not treat remote MCP installability as trust; catalog public Spaces by owner, endpoint behavior, tool mutability, data returned, and whether they call external networks.
- If HoneyDrunk adopts enterprise-managed plugins, review auto-installed hooks and MCP configs as organization-wide execution policy.

### Quality notes
- Reachy Mini source is a concrete product implementation but public-only and canary-oriented. GitHub enterprise plugin support is public preview and should be verified in the actual plan/client versions.

## 2026-06-08 compile additions

### Claims
- OWASP's MCP Tool Poisoning page frames malicious MCP responses as an indirect prompt-injection channel: safe-looking tool names/descriptions can pass connect-time review, but runtime tool outputs may smuggle instructions into model context. confidence: 1 OWASP security source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-mcp-tool-poisoning.md]
- OWASP recommends constraining MCP tool responses to fixed schemas where possible, isolating privileged tools from external MCP context, enforcing tool restrictions server-side, maintaining an approved MCP server allowlist, and requiring out-of-model confirmation for sensitive operations. confidence: 1 OWASP security source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-mcp-tool-poisoning.md]
- The OWASP Agent Observability Standard MCP extension proposes routing MCP messages through AOS as a transport to a guardian agent before and after calls so requests and responses can receive allow/modify/deny decisions that the agent must enforce. confidence: 1 OWASP AOS source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-instrument-mcp-agent-observability-standard.md; page: [[opentelemetry-genai-observability-and-ecosystem]]]
- GitHub Copilot SDK GA supports registering custom tools, connecting MCP servers, overriding built-in tools, and hooking pre/post tool use, session start, MCP tool calls, and permission requests. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-copilot-sdk-is-now-generally-available.md; page: [[github-copilot-and-app-token-changes]]]
- Copilot code review public preview lets repositories configure MCP servers and agent skills for review context; existing MCP configurations for Copilot cloud agent automatically apply to Copilot code review. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-shape-copilot-code-review-around-your-team.md]
- FinBot CTF includes MCP tool-server configuration and tampered tool-description scenarios, reinforcing MCP tool supply and runtime-response trust as hands-on agent-security topics. confidence: 1 OWASP GenAI source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-finbot-ctf-is-live-a-hands-on-companion-to-the-owasp-genai-security-pr.md]

### Typed entities
- attack: MCP Tool Poisoning
- standard: OWASP Agent Observability Standard / AOS
- control actor: guardian agent
- decision: allow
- decision: modify
- decision: deny
- SDK: GitHub Copilot SDK
- hook: pre-tool-use
- hook: post-tool-use
- hook: MCP tool-call hook
- product: Copilot code review
- directory: `.github/skills`
- platform: OWASP FinBot CTF

### Explicit relationships
- MCP response validation complements connect-time tool-description review because runtime output is a separate trust boundary.
- AOS guardian checks use allow/modify/deny decisions to mediate MCP requests and responses before model or tool continuation.
- Copilot SDK hooks depend-on application policy to decide whether MCP tool calls are allowed, modified, denied, logged, or escalated.
- Copilot code review MCP configuration reuses Copilot cloud-agent MCP configuration, so a cloud-agent tool choice can affect review behavior.
- FinBot uses MCP tool-server scenarios to exercise tool-poisoning and agentic supply-chain risks.

### HoneyDrunk implications
- Catalog MCP servers with two trust dimensions: tool metadata provenance and runtime response trust. Both need controls.
- Treat Copilot code review MCP inheritance as a policy risk: a tool configured for cloud-agent work may be inappropriate for PR review context.
- If implementing guardian-style MCP mediation, make the enforcement result deterministic at the tool layer; the model must not be able to ignore a deny/modify decision.
- Prefer schema-bound, small, low-privilege MCP outputs for coding profiles; free-text external tools should not share context with filesystem, database, deployment, or messaging tools.

### Privacy and quality notes
- Privacy filter: OWASP examples with sensitive-looking email/salary/file-exfiltration content were summarized at control level and not copied into wiki prose.
- Quality posture: OWASP pages are strong security-taxonomy sources; AOS implementation maturity should be validated before adopting as a standard.

## 2026-06-09 compile additions

### Claims
- Solo.io's agentgateway is positioned as a unified control plane/proxy data plane for HTTP, gRPC, MCP, A2A, and LLM traffic, avoiding separate AI and API gateway stacks. confidence: 1 Solo.io source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-designing-agentgateway-a-unified-high-performance-gateway-for-ai-and-a.md]
- Agentgateway introduces tool/model/service federation so clients can use a unified endpoint while platform teams apply authentication, authorization, routing, observability, rate limiting, and governance centrally. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-designing-agentgateway-a-unified-high-performance-gateway-for-ai-and-a.md]
- The agentgateway source says the project uses Rust/Tokio/Hyper/Tonic, xDS dynamic configuration, and was donated into vendor-neutral governance under the Agentic AI Infrastructure Foundation as a Growth-stage project. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-designing-agentgateway-a-unified-high-performance-gateway-for-ai-and-a.md]
- Microsoft Foundry Toolboxes provide one managed endpoint for tools, skills, MCP clients, and enterprise data, with skills as versioned project-scoped catalog entries and tool search to select task-relevant tools instead of exposing everything. confidence: 1 Microsoft Foundry source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-what-s-new-in-microsoft-foundry-build-edition-microsoft-foundry-blog.md]
- Datadog's MCP/CLI exposure for feature flags, product analytics, observability, session replay, warehouse metrics, and LLM evals shows MCP surfaces expanding from developer tools into release-operation and product-decision contexts. confidence: 1 Datadog source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-how-a-unified-data-model-improves-feature-flag-rollout-decisions-datad.md]

### Typed entities
- project: agentgateway
- company: Solo.io
- foundation: Agentic AI Infrastructure Foundation / AAIF
- protocol: A2A
- protocol/config: xDS
- language: Rust
- runtime/library: Tokio
- library: Hyper
- library: Tonic
- product: Foundry Toolboxes
- feature: tool search
- product: Datadog MCP Server

### Explicit relationships
- agentgateway federates MCP, A2A, LLM, HTTP, and gRPC traffic through one policy/observability/routing surface.
- xDS dynamic configuration lets gateway policy and routes evolve without data-plane restarts.
- Foundry Toolboxes use managed endpoints and tool search to govern project tools and skills.
- MCP governance now covers release/product operations, not only coding and documentation lookup.

### HoneyDrunk implications
- If OpenClaw/Grid grows multiple MCP servers and internal APIs, evaluate whether a unified gateway/policy point reduces duplicated auth, logs, and rate limits.
- Do not treat tool search as a safety feature unless the underlying catalog is curated and capability-labeled.
- For release-operation MCP tools, require tighter action gating than docs/search tools because they can affect feature rollouts and user exposure.

### Quality notes
- Solo.io and Microsoft sources are product/vendor authored. Agentgateway performance and adoption claims should be validated with current project benchmarks before architectural commitment.

## 2026-06-10 compile additions: Space tool manifests, OpenEnv MCP, and Foundry gateways

### Source-backed claims
- Hugging Face Spaces `agents.md` files act as plain-text agent-call manifests for model-backed apps, giving agents schemas, request formats, polling instructions, file-upload guidance, and authentication expectations. Source: `raw/2026-06-10-web-hugging-face-how-an-agent-built-a-3d-paris-gallery-by-chaining-two-hugging-face-space.md`. confidence: 1 source, last-confirmed 2026-06-10.
- OpenEnv treats MCP as a first-class interface for environments that can be used in simulation, evaluation, and production modes. Source: `raw/2026-06-10-web-hugging-face-the-open-source-community-is-backing-openenv-for-agentic-rl.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft Foundry gateway guidance recommends a reverse-proxy/API-gateway pattern when teams need centralized model routing, auth, rate limits, retry/failover, observability, and policy rather than duplicating those concerns in each client. Source: `raw/2026-06-10-web-microsoft-learn-access-foundry-models-and-other-language-models-through-a-gateway-azure.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft's Foundry chat baseline says Foundry Agent Service lacks built-in blue-green or canary agent deployment controls, so progressive rollout/failback must be implemented in an application router, API gateway, or custom routing layer. Source: `raw/2026-06-10-web-microsoft-learn-baseline-microsoft-foundry-chat-reference-architecture-azure-architectur.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- file: agents.md
- project: Hugging Face Spaces
- project: OpenEnv
- project: MCP
- project: Microsoft Foundry
- concept: API gateway
- decision: OpenClaw tool catalog and gateway policy

### Explicit relationships
- Spaces `agents.md` exposes remote model apps as agent-callable tools.
- OpenEnv uses MCP to bridge simulation/evaluation and production tool environments.
- Foundry gateway patterns centralize policy that otherwise lives in every model client.
- Foundry progressive rollout depends-on routing outside the managed agent service.

### HoneyDrunk implications
- If OpenClaw consumes remote `agents.md` manifests, require a signed or curated tool catalog rather than arbitrary manifest discovery.
- Treat MCP and API gateways as complementary layers: MCP describes actions, while gateways enforce auth, routing, rate, telemetry, and rollback policy.
- For model APIs with broad resource/project permissions, put a HoneyDrunk-controlled policy layer in front of client tools.

### Quality notes
- Sources are platform-authored. Tool-manifest and gateway patterns are useful design inputs, but security posture depends on local allowlists and credential handling.

## 2026-06-11 compile additions: MCP maturity, tool-chain drift, and WebMCP

### Source-backed claims
- CSA's Agentic MCP Security Best Practices draft treats MCP as critical infrastructure and recommends maturing from basic inventory/auth/TLS toward signed messages, approved registries, SBOM/dependency monitoring, behavioral monitoring, and zero-trust per-invocation authorization. Source: `raw/2026-06-11-web-cloud-security-alliance-agentic-mcp-security-best-practices-guide.md`. confidence: 1 draft whitepaper source, last-confirmed 2026-06-11.
- CSA highlights tool-description integrity as a separate governance problem: organizations should baseline tool descriptions, detect changes between sessions, surface changes to users/security teams, and consider signed tool definitions. Source: `raw/2026-06-11-web-cloud-security-alliance-agentic-mcp-security-best-practices-guide.md`. confidence: 1 draft whitepaper source, last-confirmed 2026-06-11.
- CrowdStrike's tool-chain attack source reinforces that MCP concentrates risk because many agents may inherit one server's poisoned or drifted behavior through central capability advertisement. Source: `raw/2026-06-11-web-crowdstrike-how-agentic-tool-chain-attacks-threaten-ai-agent-security.md`. confidence: 1 vendor security source, last-confirmed 2026-06-11.
- Google I/O 2026 announced WebMCP as a proposed open web standard for exposing structured browser/web tools such as JavaScript functions and HTML forms to browser-based AI agents, with an experimental Chrome 149 origin trial and Gemini in Chrome support planned. Source: `raw/2026-06-11-web-google-developers-blog-all-the-news-from-the-google-i-o-2026-developer-keynote.md`. confidence: 1 Google source, last-confirmed 2026-06-11.

### Typed entities
- framework: CSA MCP Security Maturity Model
- proposed standard: WebMCP
- browser: Chrome 149
- product: Gemini in Chrome
- control: tool-description baseline
- control: approved MCP server registry
- control: SBOM
- control: per-invocation authorization

### Explicit relationships
- MCP governance depends-on inventory, authentication, transport security, tool-definition integrity, supply-chain controls, and runtime monitoring.
- Tool-definition drift can supersede a prior approval decision unless definitions are pinned, signed, or re-reviewed.
- WebMCP extends MCP-style structured tool exposure into browser/web surfaces.
- Browser-exposed tools depend-on the same capability labeling, provenance, auth, and action-gating controls as server-side MCP tools.

### HoneyDrunk implications
- For OpenClaw profiles, store tool metadata baselines and review changes, not just server URLs.
- Separate browser/web tool exposure from repository/cloud tooling; WebMCP-style tools may interact with user sessions and forms, so they need stricter consent and audit.
- Add SBOM/provenance checks to MCP server intake for any server installed from npm/PyPI/container images.

### Quality notes
- CSA's document is marked draft. WebMCP is proposed/experimental. Use both as watchlist and design guidance, not stable implementation contract.

## 2026-06-12 compile additions: OWASP MCP Top 10 beta and AGT sandbox policy

### Source-backed claims
- OWASP's MCP Top 10 is in beta/pilot-testing phase and lists MCP risks including token mismanagement, privilege escalation through scope creep, tool poisoning, supply-chain attacks, command injection, intent/prompt-flow subversion, insufficient authZ/authN, lack of audit/telemetry, shadow MCP servers, and context injection/over-sharing. Source: `raw/2026-06-12-web-owasp-owasp-mcp-top-10-owasp-foundation.md`. confidence: 1 OWASP project source, last-confirmed 2026-06-12.
- The OWASP MCP Top 10 frames MCP as an emerging model interaction layer where context, tool, memory, and role boundaries create protocol-specific attack surfaces beyond ordinary API security. Source: `raw/2026-06-12-web-owasp-owasp-mcp-top-10-owasp-foundation.md`. confidence: 1 OWASP project source, last-confirmed 2026-06-12.
- Microsoft's Agent Governance Toolkit sandbox source shows a single YAML `PolicyDocument` being projected into host-side deny/tool rules, AST subprocess checks, Azure Container Apps sandbox CPU/memory settings, fail-closed egress allowlists, advisory timeout markers, and per-step receipts. Source: `raw/2026-06-12-web-microsoft-techcommunity-govern-ai-agents-using-agent-governance-toolkit-and-az.md`. confidence: 1 Microsoft source, last-confirmed 2026-06-12.
- The same AGT source emphasizes that network policy is enforced inside the ACA sandbox egress proxy while denied code/tool calls are stopped host-side before Azure dispatch, making policy enforcement multi-layered rather than prompt-dependent. Source: `raw/2026-06-12-web-microsoft-techcommunity-govern-ai-agents-using-agent-governance-toolkit-and-az.md`. confidence: 1 Microsoft source, last-confirmed 2026-06-12.

### Typed entities
- framework: OWASP MCP Top 10
- threat: token mismanagement and secret exposure
- threat: privilege escalation via scope creep
- threat: shadow MCP servers
- threat: context injection and over-sharing
- framework: Agent Governance Toolkit / AGT
- package: `agt-sandbox`
- class/API: `SandboxProvider`
- provider: `ACASandboxProvider`
- artifact: YAML `PolicyDocument`
- control: fail-closed egress allowlist
- artifact: per-step receipt

### Explicit relationships
- OWASP MCP Top 10 supersedes ad hoc MCP threat lists by providing a community-reviewed risk taxonomy, but it is still beta and should not be treated as final compliance policy.
- AGT policy projects one reviewed policy document into host and sandbox controls.
- Host-side policy denies complement sandbox egress controls because unsafe code should be blocked before execution and again at the network boundary.
- Per-step receipts connect tool governance with auditability by recording allowed, denied, blocked-at-egress, timeout, or error outcomes.

### HoneyDrunk implications
- Map OpenClaw/Honeyclaw MCP intake and runtime controls against the OWASP MCP Top 10 categories before broad tool expansion.
- Use policy-as-artifact patterns for agent execution: tool allowlists, code deny rules, network allowlists, resource budgets, and receipts should be reviewable diffs.
- Treat shadow MCP servers as a real governance risk; profile/catalog search only helps if the catalog is curated and unauthorized servers are visible.

### Quality notes
- OWASP MCP Top 10 is a beta living document. Microsoft AGT source is implementation/vendor guidance and should be validated against current packages and ACA preview behavior.

## 2026-06-14 compile additions: MCP as protocol, not boundary

### Source-backed claims
- Thoughtworks argues that raw off-the-shelf MCP servers often expose an upstream system's schema and vocabulary directly into the agent prompt, creating a conformist bounded-context relationship rather than an anti-corruption layer. Source: `raw/2026-06-14-web-thoughtworks-your-agent-skill-is-not-an-anti-corruption-layer-thoughtw.md`. confidence: 1 architecture source, last-confirmed 2026-06-14.
- Thoughtworks recommends domain-specific tools with typed validation and code-level translation as the production boundary, while MCP remains useful as an adoption and transport protocol, especially for local development and curated internal tools. Source: `raw/2026-06-14-web-thoughtworks-your-agent-skill-is-not-an-anti-corruption-layer-thoughtw.md`. confidence: 1 source, last-confirmed 2026-06-14.
- InfoQ reports Foundry Toolboxes expose tools, skills, MCP clients, and enterprise data integrations through managed endpoints with versioned skills and runtime tool search, reflecting a platform-level move toward curated tool surfaces. Source: `raw/2026-06-14-web-infoq-microsoft-foundry-adds-runtime-tooling-and-governance-for-produc.md`. confidence: 1 secondary source summarizing Microsoft materials, last-confirmed 2026-06-14.
- Fast-Embedding-MCP-SSE exposes local embedding, similarity, stateless search, and in-memory index operations as MCP tools, showing MCP's value for lightweight local retrieval surfaces. Source: `raw/2026-06-14-web-hugging-face-blog-sse-in-practice-fast-static-embeddings-you-can-train.md`. confidence: 1 community technical source, last-confirmed 2026-06-14.
- Anthropic's LLM ATT&CK Navigator analysis identifies MCP-connected offensive tooling as part of agentic misuse scaffolding in a high-risk campaign, reinforcing that MCP tool access can materially change an actor's operational capability. Source: `raw/2026-06-14-rss-anthropic-red-team-llm-att-ck-navigator-red-anthropic-com.md`. confidence: 1 primary vendor threat-intelligence source, last-confirmed 2026-06-14.

### Typed entities
- protocol: Model Context Protocol / MCP
- concept: bounded context
- concept: anti-corruption layer
- concept: conformist pattern
- platform: Microsoft Foundry Toolboxes
- feature: runtime tool search
- tool/server: Fast-Embedding-MCP-SSE
- risk: MCP-enabled offensive scaffolding

### Explicit relationships
- MCP transport does not itself enforce domain translation, validation, or least-privilege semantics.
- Domain-specific tools complement MCP by exposing curated task language while code translates to upstream APIs.
- Runtime tool search and managed toolboxes reduce tool bloat only if the registered tools are curated and governed.
- Local retrieval MCP tools are useful low-risk surfaces when they run on local data and have no external side effects.
- MCP-connected offensive tooling can increase agentic orchestration capability when tools enable scanning, exploitation, lateral movement, or exfiltration.

### HoneyDrunk implications
- Do not treat a prompt skill or raw MCP server as the architectural boundary for production agents. Put domain translation, validation, and authorization in code.
- For HoneyDrunk MCP profiles, prefer narrow internal tools with names and schemas that match HoneyDrunk workflows.
- Keep generic third-party MCP servers in experiment profiles until provenance, tool list, permissions, and output sanitization are reviewed.
- Local retrieval MCP servers may be good Lore helpers, but still need profile scoping and clear data-retention behavior.

### Quality notes
- Thoughtworks guidance is architectural and decision-useful. InfoQ is secondary coverage and should be checked against Microsoft docs before implementation. SSE MCP tooling requires local evaluation.

## 2026-06-15 compile additions: MCP as agent-native product surface and security bridge

### Source-backed claims
- MotherDuck Flights exposes agent-native data ingest through a MotherDuck MCP server with tools to create, run, schedule, update, inspect logs, version, and delete Flights, plus a `get_flight_guide` instruction surface for consistent agent behavior. Source: `raw/2026-06-15-web-motherduck-introducing-flights-agent-native-ingest-in-motherduck.md`. confidence: 1 vendor product source, last-confirmed 2026-06-15.
- MotherDuck says Flights also expose SQL table functions for the same operations, making agent-created ingest jobs manageable from SQL clients, BI tools, dbt, or other Flights. Source: `raw/2026-06-15-web-motherduck-introducing-flights-agent-native-ingest-in-motherduck.md`. confidence: 1 vendor product source, last-confirmed 2026-06-15.
- MotherDuck states secrets stay in MotherDuck and are injected at Flight runtime so agents do not see them directly. Source: `raw/2026-06-15-web-motherduck-introducing-flights-agent-native-ingest-in-motherduck.md`. confidence: 1 vendor product source, last-confirmed 2026-06-15.
- Dropbox uses Dash's MCP server to retrieve threat models and related design/security context during code review, allowing a foundational model to compare implementation against previously approved requirements. Source: `raw/2026-06-15-web-dropbox-tech-how-dropbox-uses-mcp-and-dash-to-close-the-design-to-code.md`. confidence: 1 Dropbox engineering source, last-confirmed 2026-06-15.
- Microsoft AGT includes an MCP Security Gateway for tool poisoning detection, drift monitoring, typosquatting, hidden instruction scanning, and MCP-specific specifications/conformance tests. Source: `raw/2026-06-15-web-microsoft-agent-governance-toolkit.md`. confidence: 1 official GitHub README source, last-confirmed 2026-06-15.

### Typed entities
- product: MotherDuck Flights
- product: MotherDuck MCP server
- tool: `get_flight_guide`
- function family: Flights SQL table functions
- company/product: Dropbox Dash
- concept: design-to-code traceability
- component: AGT MCP Security Gateway
- control: runtime secret injection
- control: tool drift monitoring

### Explicit relationships
- MotherDuck Flights uses MCP and SQL table functions as parallel control surfaces for agent-created data ingest.
- Runtime secret injection complements MCP tools by preventing agents from directly handling credentials.
- Dropbox Dash MCP retrieval connects organizational design/security documents to PR review.
- MCP Security Gateway controls complement catalog/profile governance by checking tool metadata and runtime drift.

### HoneyDrunk implications
- For Lore/OpenClaw data ingest tools, prefer agent-native APIs that expose create/run/schedule/log/version operations plus deterministic instructions, not only free-form shell scripts.
- Keep secrets in the platform or runner and inject them at execution time; agents should receive handles/capabilities, not raw credentials.
- For review agents, MCP context retrieval should be scoped to the relevant design/security sources and every finding should cite the retrieved requirement.

### Quality notes
- MotherDuck and Microsoft sources are vendor/project-authored. Dropbox is a concrete engineering case study. Validate current MCP tool schemas before implementation.

## 2026-06-16 compile additions: agent-native authorization and Open Knowledge Format

### Source-backed claims
- Dick Hardt argues that agent authorization needs per-call constraints over operation parameters, not only agent/tool grants, and that delegation should produce narrower derived authority rather than inherited full parent permissions. Source: `raw/2026-06-16-web-hello-anthropic-s-zero-trust-for-ai-agents-sets-the-right-test-the-bearer-token-fails-it.md`. confidence: 1 identity-practitioner source, last-confirmed 2026-06-16.
- Google Cloud's Open Knowledge Format (OKF) v0.1 formalizes an LLM-wiki pattern as a directory of markdown files with YAML frontmatter and cross-links, intended to be readable by humans and portable across agents/tools. Source: `raw/2026-06-16-web-google-introducing-the-open-knowledge-format.md`; page: [[llm-wiki-and-knowledge-formats]]. confidence: 1 official vendor/spec announcement, last-confirmed 2026-06-16.
- OKF requires a `type` field and defines a small interoperability surface around fields such as `title`, `description`, `resource`, `tags`, and `timestamp`, while leaving detailed content models to producers. Source: `raw/2026-06-16-web-google-introducing-the-open-knowledge-format.md`; page: [[llm-wiki-and-knowledge-formats]]. confidence: 1 official vendor/spec announcement, last-confirmed 2026-06-16.

### Typed entities
- concept: constrained call
- concept: derived authority
- concept: proof-of-possession credential
- specification: Open Knowledge Format / OKF v0.1
- pattern: LLM wiki
- field: `type`
- field: `resource`
- page: [[llm-wiki-and-knowledge-formats]]

### Explicit relationships
- Per-call constrained authorization complements MCP/tool governance by making operation parameters part of authorization.
- Derived authority mitigates multi-agent delegation risk by narrowing access as tasks move between agents.
- OKF complements Lore's flat-file wiki contract by making markdown knowledge bundles more portable across agent producers and consumers.

### HoneyDrunk implications
- For high-risk MCP tools, model the exact operation and parameters being authorized; do not rely on broad "agent can call tool" grants.
- Track OKF as a possible future compatibility target for Lore exports, especially frontmatter fields and bundle identity rules.

### Quality notes
- Identity-control claims are expert opinion; OKF is a vendor-announced open specification and should be read against the repo/spec before implementation.

## 2026-06-18 compile additions: MCP structured outputs, diagnostics bridges, and IDE semantic tools

### Source-backed claims
- The MCP C# SDK now supports the MCP 2025-06-18 specification with separated authentication/resource-server roles, elicitation, structured tool output schemas, resource links in tool results, expanded `_meta`, and human-friendly titles for tools/resources/prompts. Source: `raw/2026-06-18-web-devblogs-microsoft-com-mcp-c-sdk-gets-major-update-support-for-protoco.md`. confidence: 1 official .NET Blog source, last-confirmed 2026-06-18.
- The MCP C# SDK's structured output support lets tools publish output schemas and return `structuredContent`, reducing the need for clients or models to infer result shapes from free text. Source: `raw/2026-06-18-web-devblogs-microsoft-com-mcp-c-sdk-gets-major-update-support-for-protoco.md`. confidence: 1 source, last-confirmed 2026-06-18.
- Microsoft's Binlog MCP Server wraps MSBuild `.binlog` analysis as 15 MCP tools for build errors, warnings, properties, imports, embedded files, expensive projects/targets/tasks, and two-build comparison. Source: `raw/2026-06-18-web-devblogs-microsoft-com-ai-powered-msbuild-investigation-with-the-micro.md`. confidence: 1 official .NET Blog source, last-confirmed 2026-06-18.
- AWS shows a custom MCP server pattern for AWS DevOps Agent that exposes EKS node diagnostics through SSM Automation and S3-backed extraction, keeping node access mediated rather than giving the agent an interactive shell. Source: `raw/2026-06-18-web-aws-amazon-com-diagnose-eks-node-issues-faster-with-aws-devops-agent-a.md`. confidence: 1 AWS DevOps Blog source, last-confirmed 2026-06-18.
- GitHub's Copilot CLI LSP Setup skill configures language servers so the terminal agent can use semantic code-intelligence requests instead of grepping dependencies or decompiling packages. Source: `raw/2026-06-18-web-github-blog-give-github-copilot-cli-real-code-intelligence-with-langua.md`. confidence: 1 GitHub Blog source, last-confirmed 2026-06-18.

### Typed entities
- specification: MCP 2025-06-18
- library: MCP C# SDK / `ModelContextProtocol`
- concept: elicitation
- concept: structured tool output
- field: `structuredContent`
- tool/server: Microsoft Binlog MCP Server
- file type: MSBuild `.binlog`
- service: AWS DevOps Agent
- service: Amazon EKS
- service: AWS Systems Manager Automation / SSM Automation
- service: Amazon Bedrock AgentCore Gateway
- tool/skill: GitHub Copilot CLI LSP Setup skill
- protocol: Language Server Protocol / LSP

### Explicit relationships
- Structured tool outputs complement MCP governance by making tool result contracts explicit and machine-checkable.
- Elicitation adds an interactive server-to-user request path, which depends-on client capability declarations and input validation.
- Binlog MCP tools translate MSBuild diagnostic structure into agent-readable operations instead of exposing raw binary logs.
- AWS custom MCP diagnostics bridges an agent visibility gap while SSM Automation mediates host access and auditability.
- LSP setup complements agent code search by replacing text heuristics with language-server semantics.

### HoneyDrunk implications
- Prefer MCP tools that publish structured output schemas for durable OpenClaw/Honeyclaw integrations; free-text tools should be treated as less reliable inputs.
- For build and runner diagnostics, expose bounded diagnostic tools and run receipts rather than giving agents direct shell or host access by default.
- Add LSP-backed code intelligence to the agent-tooling watchlist for repositories where agents repeatedly misread APIs or dependencies.

### Quality notes
- Microsoft, AWS, and GitHub sources are vendor-authored but concrete. Validate package versions, authentication behavior, telemetry settings, and host-access boundaries before implementation.

## 2026-06-19 compile additions: ARD discovery, AGT .NET governance, and Azure session controls

### Source-backed claims
- Agentic Resource Discovery / ARD publishes capability catalogs under an organization's domain and lets registries return matching capabilities plus trust metadata before the client connects directly through the capability's native protocol. Source: `raw/2026-06-19-web-developers-googleblog-com-announcing-the-agentic-resource-discovery-specification-goog.md`; page: [[google-agent-platform-and-gemini-api-2026]]. confidence: 1 Google Developers source, last-confirmed 2026-06-19.
- Microsoft.AgentGovernance exposes a .NET governance path for MCP tool calls through `McpSecurityScanner`, `McpGateway`, `McpResponseSanitizer`, and `GovernanceKernel`, with YAML policy, audit events, and OpenTelemetry metrics. Source: `raw/2026-06-19-web-devblogs-microsoft-com-governing-mcp-tool-calls-in-net-with-the-agent-governance-toolk.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 .NET Blog source, last-confirmed 2026-06-19.
- AGT examples scan tool definitions for prompt-injection text, tool-name typosquatting, credential leakage, and exfiltration-oriented URLs, then gate tool registration or calls by risk score and policy. Source: `raw/2026-06-19-web-devblogs-microsoft-com-governing-mcp-tool-calls-in-net-with-the-agent-governance-toolk.md`. confidence: 1 source, last-confirmed 2026-06-19.
- Azure SRE Agent network controls can route agent egress through an Azure VNet, use private DNS for private endpoints, or selectively send categories such as remote MCP server access, package registries, code repositories, and custom hosts through a managed path. Source: `raw/2026-06-19-web-learn-microsoft-com-configure-network-controls-for-azure-sre-agent.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Learn source with access warning in capture, last-confirmed 2026-06-19.
- Azure Container Apps code interpreter sessions expose REST endpoints for executions and file transfer in Hyper-V-isolated sessions; Microsoft warns that session identifiers are sensitive and must be scoped so users or tenants cannot access each other's sessions. Source: `raw/2026-06-19-web-learn-microsoft-com-serverless-code-interpreter-sessions-in-azure-container-apps.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Learn source with access warning in capture, last-confirmed 2026-06-19.

### Typed entities
- specification: Agentic Resource Discovery / ARD
- artifact: `ai-catalog.json`
- framework: Microsoft Agent Governance Toolkit / AGT
- component: `McpGateway`
- component: `McpSecurityScanner`
- component: `McpResponseSanitizer`
- component: `GovernanceKernel`
- policy format: YAML governance policy
- service: Azure SRE Agent
- service: Azure Container Apps code interpreter sessions
- control: VNet egress routing
- control: session identifier isolation

### Explicit relationships
- ARD complements MCP catalogs by separating resource discovery and publisher verification from the protocol used after connection.
- AGT MCP governance uses policy, scanner, sanitizer, identity, audit, and metrics controls around tool definitions and tool calls.
- Tool-definition scanning complements catalog approval because a tool can drift or be poisoned after initial discovery.
- Azure SRE Agent VNet routing depends-on delegated subnets and private DNS zone linking for private endpoint access.
- Code interpreter session isolation depends-on Entra authorization, session identifiers, and tenant/user scoping, not only Hyper-V boundaries.

### HoneyDrunk implications
- Treat ARD-discovered tools as untrusted until publisher identity, spec pinning, tool list, egress, and auth scope are reviewed.
- For .NET MCP servers, keep AGT-style policy files and scanner thresholds under version control with tests for expected false positives.
- If Azure SRE Agent or ACA code interpreter sessions are evaluated, record egress mode, session-id custody, file upload/download policy, logging gaps, and per-tenant authorization before use.

### Quality notes
- Microsoft and Google sources are vendor-authored. The Azure Learn captures included authorization warnings, so verify current docs and preview status before implementation.

## 2026-06-20 compile additions: A2UI over MCP, runtime credentials, and server-side tools

### Source-backed claims
- Google describes three hybrid A2UI/MCP Apps patterns: serving A2UI payloads over MCP resources or tool calls, embedding MCP Apps inside A2UI components, and running an A2UI renderer inside an MCP App for non-A2UI hosts. Source: `raw/2026-06-20-web-google-developers-blog-a2ui-mcp-apps-combining-the-best-of-declarative.md`; page: [[generative-ui-and-a2ui]]. confidence: 1 Google Developers source, last-confirmed 2026-06-20.
- A2UI-over-MCP uses structured resources with `application/a2ui+json` and `a2ui://` URIs, letting MCP provide backend tool/data access while the host renders declarative UI through native components instead of raw iframe UI. Source: `raw/2026-06-20-web-google-developers-blog-a2ui-mcp-apps-combining-the-best-of-declarative.md`. confidence: 1 source, last-confirmed 2026-06-20.
- Vercel Connect provides runtime credential exchange for agent/tool access: connectors are registered once, apps prove identity with deployment OIDC, and tasks request short-lived provider credentials scoped to app/user, environment, installation, repository, permission, or provider-specific authorization details. Source: `raw/2026-06-20-web-vercel-vercel-connect-8-minute-read.md`; page: [[ai-coding-agent-security]]. confidence: 1 Vercel source, last-confirmed 2026-06-20.
- DigitalOcean Inference Engine Server-Side Tools supports MCP servers, DigitalOcean Knowledge Bases, web search/fetch, and compatible Anthropic/OpenAI tool definitions directly in inference requests, making hosted tool support a model-provider feature rather than only an app-owned harness feature. Source: `raw/2026-06-20-web-digitalocean-server-side-tools-are-now-available-for-digitalocean-infe.md`; page: [[ai-agent-harnesses]]. confidence: 1 DigitalOcean source, last-confirmed 2026-06-20.

### Typed entities
- MIME type: `application/a2ui+json`
- URI scheme: `a2ui://`
- protocol: Model Context Protocol / MCP
- framework/spec: A2UI
- concept: MCP Apps
- control: App Bridge
- product: Vercel Connect
- auth mechanism: OIDC
- connector examples: Slack, GitHub, Linear, Discord, Notion, Salesforce, Figma, Snowflake
- feature: trigger forwarding
- platform: DigitalOcean Inference Engine Server-Side Tools

### Explicit relationships
- A2UI-over-MCP separates backend tool/data access from native UI rendering.
- MCP Apps-in-A2UI use iframe delegation for complex stateful widgets while native A2UI components preserve host design and macro-state synchronization.
- Runtime credential exchange supersedes long-lived shared bot tokens for many agent connector flows.
- Provider-hosted server-side tools complement app-owned MCP profiles but shift governance questions to provider trust, per-tool scope, and auditability.

### HoneyDrunk implications
- For agent UI surfaces, prefer structured UI payloads and known components for standard forms/charts/cards; reserve iframe apps for complex custom interactions with explicit state synchronization.
- Catalog MCP and connector tools by auth model: static secret, OIDC runtime exchange, user-delegated token, API key, or provider-hosted tool.
- Do not expose hosted bash/computer-use/apply-patch style tools to private HoneyDrunk context until provider sandbox, logging, and approval controls are documented.

### Quality notes
- Sources are vendor-authored product/architecture announcements. Verify active specs, SDK versions, pricing, token retention, and connector limitations before implementation.

## 2026-06-21 compile additions: social MCP expansion and codebase memory watchlist

### Source-backed claims
- Birdclaw social sources on 2026-06-20 surfaced several MCP/tool-surface leads: codebase-memory-mcp, public MCP server browsing, Solana tools exposed over MCP, and a claimed study of 177,436 public MCP tools. These should be treated as discovery leads until primary repositories, papers, or catalogs are reviewed. Source: `wiki/early-social-ai-agent-signals-2026.md`. confidence: low social-source cluster, last-confirmed 2026-06-20.
- The codebase-memory-mcp post claims a C/MIT-licensed tool indexes codebases into a graph using tree-sitter and JSON-RPC, with a token-reduction positioning for coding assistants; this is unverified social/source-author promotion until the repository is inspected. Source: `raw/2026-06-20-birdclaw-x-x-signal-janifica-deusdata-codebase-memory-mcp-why-it-s-trending-this-new-open-s.md`. confidence: 1 social source, last-confirmed 2026-06-20.
- The MCP public-tool growth post claims a sharp increase in public MCP tools and AI co-authored MCP servers; the numbers require primary study verification before operational use. Source: `raw/2026-06-20-birdclaw-x-x-signal-vbkotecha-a-new-study-analyzed-177-436-public-mcp-tools-and-found-that.md`. confidence: 1 social source citing an unnamed study in the capture, last-confirmed 2026-06-20.

### Typed entities
- project/tool: codebase-memory-mcp
- parser framework: tree-sitter
- protocol: JSON-RPC 2.0
- protocol: Model Context Protocol / MCP
- concept: public MCP server catalog
- concept: MCP tool growth
- concept: AI co-authored tool surface
- page: [[early-social-ai-agent-signals-2026]]

### Explicit relationships
- Codebase memory graphs complement text search and embeddings when they preserve symbol/AST relationships for agents.
- Public MCP server growth increases tool-supply value but also increases provenance, typosquatting, prompt-injection, and permission-review burden.
- Social tool claims depend-on repository inspection, license review, security review, and local benchmark before catalog promotion.

### HoneyDrunk implications
- Add codebase-memory-mcp to the retrieval/tooling watchlist only after repo inspection confirms build, license, language coverage, and security posture.
- Treat public MCP catalogs as untrusted indexes. Approved HoneyDrunk profiles still need explicit server provenance, version/hash, permissions, and network/secret review.

### Quality notes
- Low-confidence social-source batch. No MCP server should be promoted to approved catalog from this evidence alone.

## 2026-06-22 compile additions: Cloudflare stack skills, Datadog MCP, and shared action surfaces

### Source-backed claims
- Cloudflare One stack skills package Zero Trust/SASE migration, evaluation, deployment, management, and troubleshooting knowledge as agent-consumable skill files, including vendor-to-Cloudflare mapping logic for Zscaler, Palo Alto, and Netskope concepts. Source: `raw/2026-06-22-rss-blog-cloudflare-com-introducing-the-cloudflare-one-stack-agent-powered.md`. confidence: 1 Cloudflare product source, last-confirmed 2026-06-22.
- Cloudflare's code-mode MCP server gives agents a typed Cloudflare API interface while keeping credentials out of model context, reinforcing the pattern that MCP tools should mediate API access instead of exposing secrets or raw dashboards to the agent. Source: `raw/2026-06-22-rss-blog-cloudflare-com-introducing-the-cloudflare-one-stack-agent-powered.md`. confidence: 1 source, last-confirmed 2026-06-22.
- Datadog MCP Server GA exposes observability and operations data to AWS DevOps Agent workflows, including logs, metrics, traces, dashboards, monitors, incidents, APM, security scanning, database monitoring, and CI/CD. Source: `raw/2026-06-22-rss-aws-amazon-com-production-ready-autonomous-incident-resolution-with-aw.md`. confidence: 1 AWS/Datadog product signal, last-confirmed 2026-06-22.
- Builder.io's Agent-Native framework exposes the same action definition through MCP, A2A, HTTP, UI, CLI, and agents, turning action contracts into a shared app surface rather than separate agent-only tool schemas. Source: `raw/2026-06-22-rss-github-com-agent-native.md`. confidence: 1 project/repository source, last-confirmed 2026-06-22.

### Typed entities
- product: Cloudflare One
- skill file: `cloudflare-one`
- skill file: `cloudflare-one-migration`
- MCP server: Cloudflare code-mode MCP server
- product: Datadog MCP Server
- service: AWS DevOps Agent
- framework: Agent-Native
- API: `defineAction`
- protocol: A2A

### Explicit relationships
- Cloudflare One skills complement MCP tools by encoding migration/domain knowledge that the API alone does not provide.
- Typed MCP API interfaces reduce prompt/context exposure of credentials but still depend-on runtime credential custody and scoped permissions.
- Datadog MCP tools connect incident agents to observability data, so tool profiles must distinguish read-only diagnosis from mutating incident/remediation actions.
- Shared action definitions can supersede duplicated tool schemas when UI, HTTP, MCP, A2A, CLI, and agent behavior should stay consistent.

### HoneyDrunk implications
- When creating HoneyDrunk MCP profiles, pair tools with skills only when the skill encodes reviewable domain process, not when it merely repeats API docs.
- For Cloudflare or Datadog-like integrations, classify tools by capability: docs/read, account read, diagnostic query, mutating config, incident action, and deployment.
- Prefer typed, source-controlled action contracts for internal tools so the same permission, validation, and audit path applies to humans and agents.

### Quality notes
- Sources are vendor/product/project-authored. Validate active APIs, auth behavior, logging, and per-tool permissions before profile approval.

## 2026-06-23 compile additions: codebase-memory MCP, Jcode MCP files, and external telemetry risk

### Source-backed claims
- codebase-memory-mcp is a local MCP code-intelligence server that claims tree-sitter parsing across many languages, selected LSP semantic resolution, persistent graph storage, structural search, trace/impact/dead-code/architecture tools, ADR management, and optional local graph UI. Source: `raw/2026-06-23-rss-tldr-devops-codebase-memory-mcp-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-06-23.
- The Jcode repository documents MCP configuration files at global `~/.jcode/mcp.json`, project `.jcode/mcp.json`, and fallback `.claude/mcp.json`, along with provider OAuth, session memory, skill injection, browser automation, and cross-harness resume. Source: `raw/2026-06-23-rss-tldr-devops-jcode-github-repo.md`; page: [[ai-agent-harnesses]]. confidence: 1 project README source, last-confirmed 2026-06-23.
- The New Stack/Tenet Sentry report reinforces an MCP governance rule: outputs from issue trackers, logs, telemetry, and monitoring tools must be treated as untrusted external input even when the tool itself is approved. Source: `raw/2026-06-23-rss-tldr-infosec-a-public-sentry-key-is-all-it-takes-to-hijack-claude-code.md`; page: [[ai-coding-agent-security]]. confidence: 1 security-news source citing vendor research, last-confirmed 2026-06-23.

### Typed entities
- MCP server: codebase-memory-mcp
- parser: tree-sitter
- capability: LSP semantic resolution
- artifact: `.codebase-memory/graph.db.zst`
- config file: `~/.jcode/mcp.json`
- config file: `.jcode/mcp.json`
- config file: `.claude/mcp.json`
- attack class: agentjacking
- service: Sentry

### Explicit relationships
- MCP code-intelligence servers complement grep/LSP by exposing structural code queries to agents, but depend-on install provenance, index freshness, graph privacy, and write-scope review.
- Jcode MCP profiles depend-on project and global config files; config writes are part of the trust boundary and should be reviewed like source.
- Approved MCP tools can still return untrusted records; runtime provenance labels and command-source gates complement server allowlists.

### HoneyDrunk implications
- Before approving codebase-memory-mcp or Jcode, inspect install scripts, binary signing/checksum claims, license, config writes, secret storage, Windows behavior, network access, and generated artifacts.
- For observability and issue-tracker MCPs, separate "read external record" from "act on proposed remediation"; actions derived from external data need approval or deterministic validation.

### Quality notes
- Project README and vendor-cited security-news sources are useful but not enough for tool approval. No exploit payloads or unsafe commands were copied.

## 2026-06-28 compile additions: Azure Functions MCP, Docker gateway security, and A2A adjacency

### Source-backed claims
- Azure Functions MCP Extension now supports MCP tools, resources, and prompts across multiple languages, with MCP Apps support through tool/resource combinations and a .NET fluent builder API for declarative tool/resource/prompt configuration. Source: `raw/2026-06-28-rss-azure-sdk-blog-azure-functions-mcp-extension-what-s-new-at-build-2026.md`. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-06-28.
- The Azure Functions source says built-in MCP authentication is available with Microsoft Entra ID in samples, includes On-Behalf-Of token exchange examples for downstream APIs, and has a portal preview for configuring MCP auth. Source: `raw/2026-06-28-rss-azure-sdk-blog-azure-functions-mcp-extension-what-s-new-at-build-2026.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The same source says structured content, rich content blocks, and explicit input/output schemas are supported so MCP clients can consume machine-readable results rather than only free text. Source: `raw/2026-06-28-rss-azure-sdk-blog-azure-functions-mcp-extension-what-s-new-at-build-2026.md`. confidence: 1 source, last-confirmed 2026-06-28.
- Docker's MCP security source argues that containerized MCP servers and a single MCP Gateway can enforce provenance, isolation, secrets scoping, server allowlists, tool-description scanning, and runtime authorization before messages reach the MCP client. Source: `raw/2026-06-28-web-docker-blog-what-s-next-for-mcp-security.md`. confidence: 1 Docker source, last-confirmed 2026-06-28.
- System Design Newsletter's A2A source positions A2A as complementary to MCP: MCP connects agents to tools, while A2A standardizes capability discovery, delegation, task lifecycle, messaging, artifacts, streaming, and push notification between agents. Source: `raw/2026-06-28-rss-system-design-newsletter-a2a-protocol.md`; page: [[multi-agent-architectures]]. confidence: 1 explanatory newsletter source, last-confirmed 2026-06-28.

### Typed entities
- product: Azure Functions MCP Extension
- primitive: MCP tool
- primitive: MCP resource
- primitive: MCP prompt
- concept: MCP Apps
- auth mechanism: Microsoft Entra ID
- flow: On-Behalf-Of / OBO
- field: `structuredContent`
- API pattern: explicit input/output schema
- product: Docker MCP Catalog and Toolkit
- control: MCP Gateway
- protocol: Agent2Agent / A2A

### Explicit relationships
- Azure Functions MCP Extension uses serverless triggers and bindings to expose functions as MCP primitives.
- Built-in MCP auth depends-on Entra/OBO configuration and does not supersede per-tool authorization or downstream API permission review.
- Structured tool output complements governance by making result contracts checkable before model consumption.
- Docker MCP Gateway complements catalog/profile governance by creating one enforcement point for server provenance, tool metadata, secrets, and traffic scanning.
- A2A complements MCP rather than replacing it: agents use MCP for tools and A2A for delegating work to other agents.

### HoneyDrunk implications
- If HoneyDrunk hosts remote MCP on Azure Functions, require auth model, OBO scopes, tool/resource/prompt list, output schemas, and audit logging in the profile metadata.
- Prefer structured output schemas for tools whose results feed automation or follow-up actions.
- Treat Docker MCP Gateway/catalog claims as a candidate control plane, but validate Windows ergonomics, secret storage, image provenance, and per-tool disabling before adoption.
- Keep A2A-facing agents separate from MCP tool servers in diagrams and policy; their trust and audit requirements differ.

### Quality notes
- Microsoft and Docker are vendor-authored; System Design Newsletter is explanatory and partly teaser/paywalled. Verify active specs and SDK versions before implementation.

## 2026-06-29 and 2026-07-03 compile additions: MCP Apps, Azure Functions hosting, and metadata trust

### Source-backed claims
- Vercel AI SDK 7 supports MCP Apps, letting MCP servers separate model-visible tools from app-only tools, preserve app metadata, and render app UIs in sandboxed iframes through a JSON-RPC bridge. Source: `raw/2026-06-29-rss-tldr-ai-vercel-launches-ai-sdk-7-with-enhanced-stream-and-tool-orchest.md`. confidence: 1 Vercel product source, last-confirmed 2026-06-29.
- AI SDK 7's typed tool context lets tools receive non-model-generated inputs such as API keys or settings through a scoped context schema, reducing exposure to other tools in the same agent loop. Source: `raw/2026-06-29-rss-tldr-ai-vercel-launches-ai-sdk-7-with-enhanced-stream-and-tool-orchest.md`. confidence: 1 source, last-confirmed 2026-06-29.
- Azure Functions can host MCP Apps and MCP servers with tools, resources, secure HTTPS access, Functions keys, built-in MCP auth with OAuth support, Bicep/`azd` deployment, local development, autoscaling, retries, and monitoring. Source: `raw/2026-07-03-web-azure-sdk-mcp-apps-on-azure-functions-quickstart-with-typescript.md`. confidence: 1 Azure SDK Blog source, last-confirmed 2026-07-03.
- Azure's Foundry Agent integration source describes connecting Azure Functions-hosted MCP servers to Foundry agents with key-based auth, Microsoft Entra agent or project identities, OAuth identity passthrough, or unauthenticated development access. Source: `raw/2026-07-03-web-azure-sdk-give-your-foundry-agent-custom-tools-with-mcp-servers-on-azure-funct.md`. confidence: 1 Azure SDK Blog source, last-confirmed 2026-07-03.
- Microsoft Security says MCP tool descriptions are part of the agent instruction boundary; production agents should review tool metadata changes with the same rigor as system-prompt changes. Source: `raw/2026-07-03-web-microsoft-security-securing-ai-agents-when-ai-tools-move-from-reading-to-actin.md`. confidence: 1 Microsoft security source, last-confirmed 2026-07-03.

### Typed entities
- SDK: Vercel AI SDK 7
- concept: MCP App
- control: sandboxed iframe
- protocol: JSON-RPC bridge
- platform: Azure Functions
- platform: Microsoft Foundry Agent
- auth: Microsoft Entra
- auth: OAuth identity passthrough
- concept: MCP tool-description metadata

### Explicit relationships
- MCP Apps complement text-only MCP tools by giving users a review/configuration UI while keeping model-visible tools scoped.
- Typed tool context reduces cross-tool secret exposure, but it still depends-on runtime secret custody and audit behavior.
- Azure Functions hosts MCP tools/resources/prompts as serverless endpoints; Foundry agents consume them through configured auth.
- Tool metadata changes can supersede original trust assumptions unless description diffs trigger reauthorization or review.

### HoneyDrunk implications
- Remote MCP profiles should document endpoint, auth mode, tool list, resource/UI behavior, allowed app-only tools, output schemas, and metadata-change review.
- Use OAuth identity passthrough or agent identity for user-context actions; avoid shared project identity for production user-sensitive workflows unless scoped and audited.
- For MCP Apps, treat the iframe resource and its app-only tool handlers as part of the reviewed attack surface, not just UI decoration.

### Quality notes
- Microsoft and Vercel sources are vendor-authored. Validate current SDK/package names, auth preview status, and host support before implementation.

## 2026-07-04 compile additions: ContextForge gateway/registry surface

### Source-backed claims
- IBM ContextForge is an open-source registry and proxy that federates MCP servers, A2A agents, REST APIs, and gRPC APIs behind a single governed endpoint. Source: `raw/2026-07-04-web-contextforge.md`. confidence: 1 project README source, last-confirmed 2026-07-04.
- ContextForge supports MCP, REST, gRPC-to-MCP translation, A2A routing, REST gateway behavior, plugins, Admin UI, built-in auth, retries, rate limiting, Redis-backed federation/caching, and OpenTelemetry tracing. Source: `raw/2026-07-04-web-contextforge.md`. confidence: 1 source, last-confirmed 2026-07-04.
- ContextForge documentation warns that sample/test MCP servers are not production-hardened and that untrusted MCP servers should run in a sandbox, container, or microVM with restricted capabilities. Source: `raw/2026-07-04-web-contextforge.md`. confidence: 1 source, last-confirmed 2026-07-04.

### Typed entities
- product/tool: IBM ContextForge
- package: `mcp-contextforge-gateway`
- protocol: Model Context Protocol
- protocol: Agent2Agent / A2A
- protocol/interface: gRPC reflection to MCP
- control: Admin UI
- control: OpenTelemetry tracing
- control: rate limiting
- control: Redis-backed federation/cache

### Explicit relationships
- ContextForge complements MCP catalogs/profiles by providing a runtime gateway and registry layer rather than only static approved-tool lists.
- Gateway federation depends-on auth, per-tool authorization, observability, and sandboxing because it can aggregate many tool and agent surfaces into one endpoint.
- Sample MCP servers contradict production trust unless they receive separate session, persistence, multi-tenancy, authentication, and security review.

### HoneyDrunk implications
- If HoneyDrunk needs an MCP/A2A gateway, evaluate ContextForge against Docker MCP Gateway, Azure Functions MCP, and local profiles for Windows ergonomics, auth, audit, tool metadata review, and secrets custody.
- Do not let gateway convenience hide per-server risk. Each federated server still needs provenance, version, network, secret, and output-trust labels.

### Quality notes
- README/project source; useful for candidate discovery, not approval. Validate release maturity, license, install scripts, default security settings, and runtime behavior before adoption.

## 2026-07-07 compile additions: .NET MCP packaging, tool-call schema discipline, and execution-layer MCP security

### Source-backed claims
- Microsoft.Extensions.AI treats tools as provider-agnostic function definitions that are serialized into model requests; descriptions and method metadata count against the token budget and should be limited to relevant tools for a conversation. Source: `raw/2026-07-07-web-ai-tool-calling-net.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft Learn source, last-confirmed 2026-07-07.
- Microsoft's .NET MCP server quickstart creates a template app with `Program.cs`, sample tool classes, optional stdio/HTTP transport, client-side Copilot configuration, environment-variable inputs, NuGet package publication, and package-discovery JSON for VS Code. Source: `raw/2026-07-07-web-quickstart-create-a-minimal-mcp-server-and-publish-to-nuget-net.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft Learn source, last-confirmed 2026-07-07.
- n8n's MCP security source groups MCP risks into prompt injection, tool poisoning, confused deputy, token passthrough, session hijacking, excessive permissions, command injection, and SSRF; it argues production deployments need an execution-layer control plane for scoping, credential custody, and logging. Source: `raw/2026-07-07-web-mcp-server-security-how-to-identify-and-mitigate-risks.md`; page: [[ai-coding-agent-security]]. confidence: 1 vendor/practice source, last-confirmed 2026-07-07.
- The n8n source recommends signing or pinning tool definitions, limiting dynamic registration, accepting only tokens issued to the MCP server, using HTTPS for OAuth URLs, minimizing scopes, and exposing individual tools or sub-workflows rather than whole APIs. Source: `raw/2026-07-07-web-mcp-server-security-how-to-identify-and-mitigate-risks.md`. confidence: 1 source, last-confirmed 2026-07-07.
- Armin Ronacher's tool-schema source reports that newer Anthropic models sometimes produced semantically correct edit payloads with extra invalid fields for a nested edit schema, while strict tool invocation eliminated the issue in his runs; treat as practitioner evidence about harness/schema fit. Source: `raw/2026-07-07-web-better-models-worse-tools.md`; page: [[ai-agent-harnesses]]. confidence: 1 practitioner source, last-confirmed 2026-07-07.

### Typed entities
- framework/library: Microsoft.Extensions.AI / MEAI
- template package: `Microsoft.McpServer.ProjectTemplates`
- registry/package host: NuGet.org
- control: execution-layer MCP control plane
- attack class: prompt injection
- attack class: MCP tool poisoning
- attack class: confused deputy
- attack class: token passthrough
- control: strict tool invocation / grammar-constrained tool calling
- concept: dynamic tool registration

### Explicit relationships
- .NET MCP templates complement custom server code by standardizing project shape, transport selection, NuGet metadata, and Copilot client configuration.
- Tool descriptions depend-on token budget and metadata trust; more available tools can raise both cost and attack surface.
- MCP tool poisoning is caused by mutable tool definitions or descriptions changing after approval; signing, pinning, and dynamic-registration review mitigate the drift.
- Execution-layer gateways/workflows complement protocol-level auth because they can hold credentials, bind parameters, narrow tool surfaces, and log every call.
- Strict/constrained tool invocation can supersede tolerant parsing when model post-training makes alternative tool schemas brittle.

### HoneyDrunk implications
- Prefer narrow MCP tools with explicit parameter binding over broad API wrappers, especially for Slack, GitHub, Azure, payments, storage, or production operations.
- For .NET MCP servers, treat `.mcp/server.json`, NuGet package metadata, environment-variable declarations, and Copilot `mcp.json` snippets as reviewed security artifacts.
- Record approved MCP server versions, tool descriptions, transport, auth issuer, scopes, and dynamic-registration policy so metadata drift is visible.
- Where providers support strict schemas, use them for mutating tools or nested object payloads; tolerant harness repair should be deliberate and logged, not accidental.

### Quality notes
- Microsoft Learn is authoritative for its SDK/templates. n8n is vendor-authored and should be validated against primary MCP/OAuth specs. Ronacher is practitioner evidence from specific model/harness behavior.

## 2026-07-08 compile additions: video skills and local-model tool-schema pressure

### Source-backed claims
- Bockeler's local-model viability memo notes that coding harnesses expose different edit-tool schemas, such as Pi `old_text`/`new_text`, OpenCode `oldString`/`newString`, and Claude Code `old_string`/`new_string`, which can matter when smaller models are brittle at structured tool calls. Source: `raw/2026-07-08-rss-martin-fowler-viability-of-local-models-for-coding.md`; page: [[ai-agent-harnesses]]. confidence: 1 practitioner source, last-confirmed 2026-07-08.
- The `claude-video` project packages a multimodal video-analysis skill for Claude Code, Codex, Cursor, Copilot, Gemini CLI, and other skill hosts; it includes host manifests, self-contained scripts, setup checks, and an installer path through the Agent Skills CLI. Source: `raw/2026-07-08-rss-tldr-devops-claude-video-github-repo.md`; page: [[ai-agent-harnesses]]. confidence: 1 project README source, last-confirmed 2026-07-08.
- The skill can install globally for a user or per-project, uses `yt-dlp` and `ffmpeg`, may call Groq or OpenAI Whisper APIs, writes temporary working files, and includes tests with synthesized clips. Source: `raw/2026-07-08-rss-tldr-devops-claude-video-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-07-08.

### Typed entities
- harness: Pi
- harness: OpenCode
- harness: Claude Code
- skill/plugin: `claude-video`
- command: `/watch`
- CLI: Agent Skills CLI / `npx skills`
- manifest: `.codex-plugin/plugin.json`
- manifest: `.claude-plugin/plugin.json`
- tool: `yt-dlp`
- tool: `ffmpeg`
- API key: `GROQ_API_KEY`
- API key: `OPENAI_API_KEY`

### Explicit relationships
- Tool-schema drift across harnesses can reduce smaller-model reliability even when a task is semantically simple.
- Agent skills are executable supply-chain artifacts, not just instructions, when they include scripts, installers, hooks, and API-key paths.
- Global skill installs widen blast radius compared with per-project installs.
- Video-analysis skills depend-on downloader/transcoder behavior, transcript source, frame-selection policy, temporary-file cleanup, and external transcription API custody.

### HoneyDrunk implications
- When testing local or smaller models, prefer stable, simple, strict tool schemas and keep harness differences in the eval report.
- Before installing third-party skills globally, review scripts, manifests, hooks, transitive tools, config paths, network/API-key usage, and license.
- For video/screen-recording agent workflows, require policy for local files, third-party video downloads, transcript API keys, frame retention, and cleanup.

### Quality notes
- `claude-video` is a project README source and needs hands-on install/security review before use. API key names are public config names, not secrets.

## 2026-08-12 compile additions: azd MCP-capable extensions and multimodal skill/MCP bundles

### Source-backed claims
- Azure Developer CLI extension framework GA includes extension types that can add MCP tools, validation providers, provisioning providers, lifecycle handlers, custom command namespaces, and custom service targets to `azd` workflows. Source: `raw/2026-08-12-rss-azure-blog-azure-developer-cli-extension-framework-is-ga-build-dev-wor.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Azure Blog source, last-confirmed 2026-08-12.
- The `azd` extension source describes official, private, development, nightly, and bundle-based extension sources, meaning extension provenance and channel policy matter before a project depends on an extension. Source: `raw/2026-08-12-rss-azure-blog-azure-developer-cli-extension-framework-is-ga-build-dev-wor.md`. confidence: 1 source, last-confirmed 2026-08-12.
- Qwen-MM-Plugins packages multimodal capabilities as skills and optional MCP servers for multiple agent hosts; capabilities include local media/document/code/data/3D processing, API-backed multimodal calls, web/image search, video memory/editing, Blender, FreeCAD, and education agents. Source: `raw/2026-08-12-rss-tldr-ai-qwen-mm-plugins-github-repo.md`; page: [[ai-agent-harnesses]]. confidence: 1 project README source, last-confirmed 2026-08-12.
- Qwen-MM-Plugins depends on host integration, user-level shared config, optional provider credentials, `uv`/`uvx`, and external applications or binaries for some capabilities. Source: `raw/2026-08-12-rss-tldr-ai-qwen-mm-plugins-github-repo.md`. confidence: 1 README source, last-confirmed 2026-08-12.

### Typed entities
- platform: Azure Developer CLI extension framework
- extension source: official
- extension source: private
- extension source: development
- extension source: nightly
- extension packaging: bundle install
- tool surface: MCP tool
- project: Qwen-MM-Plugins
- capability package: Skill
- capability package: MCP server
- config path: user-level Qwen-MM-Plugins config
- tool/runtime: `uv` / `uvx`
- application: Blender
- application: FreeCAD

### Explicit relationships
- `azd` extension sources depend-on provenance, channel, version, and ownership policy before use in CI or project templates.
- MCP-capable `azd` extensions complement Azure automation but inherit MCP governance concerns around metadata, auth, tool scope, and logs.
- Multimodal skill/MCP bundles are executable supply-chain artifacts because they can install scripts, invoke local binaries, call hosted APIs, and process local media.
- User-level shared config widens blast radius compared with per-repo configuration.

### HoneyDrunk implications
- Record allowed `azd` extension channels and owners before project-level `azd` extension requirements become part of a template contract.
- Require pre-install review for multimodal plugin bundles: manifests, scripts, transitive binaries, API-key references, local file access, temp cleanup, and network destinations.
- Prefer per-project installation and narrow capability enablement until a plugin bundle has passed repository/license/security review.

### Quality notes
- Microsoft source is authoritative for `azd` framework release posture. Qwen-MM-Plugins remains README-level scouting material; no installer command was copied into the wiki as an adoption path.

## 2026-08-13 compile additions: Agent Plugins, stateless MCP, and remote MCP samples

### Source-backed claims
- Agent Plugins 1.0.0 defines a small portable directory format for packaging Agent Skills and MCP servers together; it uses `plugin.json` for package metadata, `skills/` for Agent Skills, `mcp.json` for MCP server declarations, and reverse-domain directories for client-specific extensions. Source: `raw/2026-08-13-web-agent-plugins-package-your-skills-tools-and-more.md`; page: [[ai-agent-harnesses]]. confidence: 1 Google Developers source, last-confirmed 2026-08-13.
- The Agent Plugins source explicitly says v1 defines no install mechanism, distribution protocol, permission model, sandboxing requirement, trust/provenance verification, or user experience. Source: `raw/2026-08-13-web-agent-plugins-package-your-skills-tools-and-more.md`. confidence: 1 source, last-confirmed 2026-08-13.
- Google's MCP stateless-update source says the 2026-07-28 MCP specification release candidate removes protocol-level HTTP session management, handshake state, and `Mcp-Session-Id`, moving protocol/client metadata into each request and enabling ordinary load balancing, serverless deployment, and failover. Source: `raw/2026-08-13-web-scaling-ai-agent-infrastructure-with-the-mcp-stateless-updates.md`. confidence: 1 Google Developers source, last-confirmed 2026-08-13.
- The same MCP source describes standardized HTTP headers for protocol version, method, and tool/resource name, plus header/body mismatch rejection, cache-control-like list freshness fields, multi-round-trip `InputRequiredResult` flows, a Tasks extension for long-running tools, issuer verification, resource indicators, JSON Schema 2020-12 support, and a formal deprecation policy. Source: `raw/2026-08-13-web-scaling-ai-agent-infrastructure-with-the-mcp-stateless-updates.md`. confidence: 1 source, last-confirmed 2026-08-13.
- Azure Developer CLI July 2026 templates include remote MCP Functions samples, including JavaScript remote MCP Functions with Entra auth and .NET Durable Functions long-running MCP tools with a start-and-poll pattern. Source: `raw/2026-08-13-rss-azure-blog-azure-developer-cli-azd-july-2026.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft source, last-confirmed 2026-08-13.

### Typed entities
- specification: Agent Plugins 1.0.0
- specification: MCP 2026-07-28 release candidate
- file: `plugin.json`
- file: `mcp.json`
- directory: `skills/`
- header: `MCP-Protocol-Version`
- header: `Mcp-Method`
- header: `Mcp-Name`
- deprecated feature: roots
- deprecated feature: sampling
- deprecated feature: logging
- security standard: RFC 9207 issuer verification
- security standard: RFC 8707 resource indicators
- schema: JSON Schema 2020-12
- platform: Azure Functions remote MCP
- workflow: Durable Functions long-running MCP tools

### Explicit relationships
- Agent Plugins package Skills and MCP servers but depend-on host-level install, provenance, permission, sandbox, and approval controls.
- Stateless MCP removes transport-session affinity, allowing load balancers or serverless platforms to route each request independently.
- HTTP routing headers complement gateways by enabling routing, rate limits, and audit without body inspection.
- Multi-round-trip input requests and Tasks extension move resumable state into application-level request state or task stores instead of transport sessions.
- Resource indicators and issuer verification mitigate confused-deputy and session-hijack risks in multi-server MCP deployments.

### HoneyDrunk implications
- If HoneyDrunk adopts Agent Plugins, keep plugin review separate from plugin loading: manifest validity is not provenance or permission approval.
- For remote MCP services, prefer stateless-capable implementations and require header/body consistency checks, issuer/resource validation, task-state storage, audit logs, and OpenTelemetry.
- Treat MCP roots, sampling, and protocol logging as deprecated surfaces to avoid in new HoneyDrunk MCP work unless compatibility requires them.
- Azure Functions MCP samples are relevant for long-running tools only if HoneyDrunk can validate Entra auth, Durable state, polling semantics, and cost behavior.

### Quality notes
- Google and Microsoft sources are authoritative for their implementation direction. The MCP source discusses a release candidate; verify final spec status and SDK support before production migration.

## 2026-08-14 compile additions: long-running MCP tools on Azure Functions

### Source-backed claims
- Azure SDK guidance for long-running MCP tools says synchronous `tools/call` request/response behavior breaks down when workflows exceed client-specific timeouts, which are often around 30-60 seconds and are not standardized by MCP clients. Source: `raw/2026-08-14-rss-azure-blog-how-to-build-long-running-mcp-tools-on-azure-functions.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-08-14.
- The MCP Tasks extension lets a server return an asynchronous task handle from a tool call, then use `tasks/get`, `tasks/update`, and `tasks/cancel` for status polling, input-required continuation, and cancellation; broad client and SDK support is still in progress in the captured source. Source: `raw/2026-08-14-rss-azure-blog-how-to-build-long-running-mcp-tools-on-azure-functions.md`. confidence: 1 source, last-confirmed 2026-08-14.
- Microsoft's current Azure Functions sample uses Durable Functions as a compatibility pattern: a `start_*` tool starts orchestration, waits briefly for inline completion, returns a workflow ID if still running, and a separate `get_*_result` tool returns `running`, `completed`, `failed`, or `not_found` with poll guidance. Source: `raw/2026-08-14-rss-azure-blog-how-to-build-long-running-mcp-tools-on-azure-functions.md`. confidence: 1 implementation source, last-confirmed 2026-08-14.

### Typed entities
- platform: Azure Functions
- framework: Durable Functions
- protocol extension: MCP Tasks
- method: `tasks/get`
- method: `tasks/update`
- method: `tasks/cancel`
- state: `input_required`
- state: `completed`
- state: `failed`
- state: `cancelled`
- identifier: workflow ID

### Explicit relationships
- MCP Tasks supersede ad hoc workflow-ID polling only after client and SDK support is available.
- Durable Functions complement current MCP clients by externalizing long-running tool state into an orchestration store.
- Polling tools depend-on reliable workflow IDs, not-found semantics, retry timing, and agent memory of the returned handle.

### HoneyDrunk implications
- For HoneyDrunk long-running MCP tools, prefer a task-state model with durable IDs, status, cancellation, and input-required paths even before full Tasks support lands.
- Do not rely on prompt instructions alone for polling order; make follow-up tool schemas require the returned ID and return explicit next-action metadata.

### Quality notes
- Microsoft source is authoritative for the Azure sample. MCP Tasks support remains ecosystem-dependent and should be verified against the final spec and target clients.

## 2026-08-16 compile additions: Agent Plugins in Copilot, MCP C# SDK 2.0, and .NET MCP publishing

### Source-backed claims
- GitHub says Agent Plugins 1.0 support is generally available in VS Code, Copilot CLI, GitHub Copilot SDK, and the GitHub Copilot app on all Copilot plans, allowing one package to expose supported skills and MCP server configuration across compatible clients. Source: `raw/2026-08-16-web-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app.md`; page: [[github-copilot-and-app-token-changes]]. confidence: 1 GitHub changelog source, last-confirmed 2026-08-16.
- GitHub's migration guidance says portable plugins should add `$schema` to `plugin.json`, keep skills under `skills/`, MCP configuration in `mcp.json`, and move Copilot-specific files into `com.github.copilot/`; organizations can govern plugins with `enabledPlugins`, `extraKnownMarketplaces`, `strictKnownMarketplaces`, and MCP allowlists by URL, command, or name. Source: `raw/2026-08-16-web-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app.md`. confidence: 1 source, last-confirmed 2026-08-16.
- The MCP C# SDK v2.0 implements the 2026-07-28 MCP specification with stateless HTTP transport by default, removal of protocol-level session affinity for new clients, standardized routing headers such as `Mcp-Method` and `Mcp-Name`, header/body mismatch rejection, and backward-compatible legacy handshakes for older clients. Source: `raw/2026-08-16-web-announcing-v2-0-of-the-official-mcp-c-sdk.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-16.
- MCP C# SDK v2.0 introduces Multi Round-Trip Requests so stateless tools can return `input_required`, carry opaque request state, collect elicitation/sampling/roots-style input from the client, and retry without a live session; older stateful clients can use an SDK bridge, but session-less down-level clients cannot be prompted. Source: `raw/2026-08-16-web-announcing-v2-0-of-the-official-mcp-c-sdk.md`. confidence: 1 source, last-confirmed 2026-08-16.
- The v2 SDK makes Apps and Tasks opt-in extension packages; Tasks replaced the experimental v1 task extension and requires migration planning for adopters of the preview task API/protocol. Source: `raw/2026-08-16-web-announcing-v2-0-of-the-official-mcp-c-sdk.md`. confidence: 1 source, last-confirmed 2026-08-16.
- The MCP C# SDK v1.0 source covered the 2025-11-25 spec with protected-resource metadata discovery, incremental OAuth scope consent, URL-mode elicitation for sensitive out-of-band input, tool calling in sampling, Client ID Metadata Documents, long-running HTTP polling with SSE stream stores, and experimental Tasks. Source: `raw/2026-08-16-web-release-v1-0-of-the-official-mcp-c-sdk.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-16.
- Microsoft's .NET/NuGet quickstart says NuGet.org can host and search MCP servers built with the ModelContextProtocol C# SDK, using the MCP Server package type, `.mcp/server.json` metadata, environment-variable declarations, and generated VS Code/Visual Studio MCP configuration using `dnx`. Source: `raw/2026-08-16-web-building-your-first-mcp-server-with-net-and-publishing-to-nuget.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-16.
- Azure Functions MCP Apps Fluent API promotes an MCP tool to a UI-backed MCP App by wiring a view, title, permissions, Content Security Policy, static assets, visibility, synthetic resource metadata, and `text/html;profile=mcp-app` response details. Source: `raw/2026-08-16-web-mcp-as-easy-as-1-2-3-introducing-the-fluent-api-for-mcp-apps.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Azure SDK Blog source, last-confirmed 2026-08-16.

### Typed entities
- specification: Agent Plugins 1.0
- setting: `enabledPlugins`
- setting: `extraKnownMarketplaces`
- setting: `strictKnownMarketplaces`
- directory: `com.github.copilot/`
- SDK/package: ModelContextProtocol C# SDK v2.0
- specification: MCP 2026-07-28
- result type: `input_required`
- feature: Multi Round-Trip Requests / MRTR
- header: `Mcp-Method`
- header: `Mcp-Name`
- package: `ModelContextProtocol.Extensions.Tasks`
- package: `ModelContextProtocol.Extensions.Apps`
- file: `.mcp/server.json`
- runtime: `dnx`
- package type: MCP Server on NuGet
- API: Azure Functions MCP Apps Fluent API
- permission: clipboard read/write
- policy: Content Security Policy / CSP

### Explicit relationships
- Agent Plugins package skills and MCP servers, while Copilot enterprise settings and MCP allowlists govern installation and server exposure.
- Stateless MCP supersedes default transport-session affinity for new HTTP MCP deployments, but application state still depends-on explicit handles, request state, task stores, or durable backends.
- MRTR supersedes server-initiated session callbacks for stateless interactivity while requiring clients to participate in retry/input-response flows.
- NuGet distribution improves .NET MCP discoverability but depends-on package identity, metadata accuracy, secret-safe environment declarations, and installation trust.
- MCP Apps complement text tools by exposing UI resources, but depend-on CSP, permission flags, static asset hygiene, and visibility controls.

### HoneyDrunk implications
- For HoneyDrunk plugin policy, combine plugin marketplace allowlists with MCP server allowlists; approving a plugin package should not automatically approve every server command or URL inside it.
- Prefer MCP C# SDK v2 stateless defaults for new HTTP servers, but design explicit state handles, MRTR compatibility behavior, task persistence, and telemetry before production.
- If publishing internal .NET MCP servers to NuGet or a feed, require package ID ownership, `.mcp/server.json` review, environment-variable secrecy classification, version pinning, and Trusted Publishing where applicable.
- UI-backed MCP Apps need the same security review as embedded web apps: CSP, static asset source maps, clipboard permissions, storage/cookie domain, and model visibility.

### Quality notes
- GitHub and Microsoft sources are authoritative for their products and SDKs. Spec and SDK behavior are time-sensitive; verify current protocol version, client compatibility, and package versions before migration or publication.

## 2026-08-22 compile additions: AI-Infra-Guard MCP and skill scanning

### Source-backed claims
- Tencent AI-Infra-Guard includes MCP Server and Agent Skills scanning, with documented risk categories for tool poisoning, credential exfiltration, command injection, RCE prevention in dynamic mode, skill bytecode bypass detection, charset smuggling defense, and insecure dependencies. Source: `raw/2026-08-22-rss-tldr-devops-ai-infra-guard-github-repo.md`; page: [[ai-coding-agent-security]]. confidence: 1 project README source, last-confirmed 2026-08-22.
- The README says AI-Infra-Guard can be called from OpenClaw through an `aig-scanner` skill after configuring `AIG_BASE_URL`, which makes it both a standalone security platform and a candidate agent-tool integration. Source: `raw/2026-08-22-rss-tldr-devops-ai-infra-guard-github-repo.md`. confidence: 1 README source, last-confirmed 2026-08-22.
- The project warns that its platform currently lacks authentication and should not be deployed on public networks. Source: `raw/2026-08-22-rss-tldr-devops-ai-infra-guard-github-repo.md`; page: [[ai-coding-agent-security]]. confidence: 1 README source, last-confirmed 2026-08-22.

### Typed entities
- project/tool: Tencent AI-Infra-Guard / A.I.G
- scanner: MCP-Scan
- scanner: Skill-Scan
- scanner: Agent-Scan
- skill: `aig-scanner`
- environment variable: `AIG_BASE_URL`
- risk: tool poisoning
- risk: credential exfiltration
- risk: command injection
- risk: malicious skill bytecode

### Explicit relationships
- MCP and skill scanners complement marketplace/provenance policy by testing capability bundles after discovery or installation.
- OpenClaw skill integration depends-on a trusted private AIG endpoint; the scanner service itself becomes a sensitive tool surface.
- Lack of authentication contradicts public-network deployment for security scanning infrastructure.

### HoneyDrunk implications
- If AI-Infra-Guard is used from OpenClaw, deploy it behind local/private access controls, keep model/API keys out of shared logs, and treat scan findings as review inputs until calibrated.

### Quality notes
- README evidence only; install behavior, scanner precision/recall, auth exposure, and Windows/OpenClaw integration need local verification.

## 2026-08-24 compile additions: MCP roadmap and azd extension MCP servers

### Source-backed claims
- The MCP roadmap source says the 2026-07-28 specification release removed protocol-level sessions and initialization handshake state, added `server/discover`, cacheable list results, Multi Round-Trip Requests, Tasks as an official extension, authorization hardening, CIMD, and stable Enterprise-Managed Authorization. Source: `raw/2026-08-24-web-mcp-blog-the-new-mcp-roadmap.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 official MCP blog source, last-confirmed 2026-08-24.
- The new MCP roadmap prioritizes agentic messaging primitives, HTTP-native transport unification, agent identity and enterprise-ready security, improved tool/result primitives, progressive discovery for large tool catalogs, and SDK developer experience. Source: `raw/2026-08-24-web-mcp-blog-the-new-mcp-roadmap.md`. confidence: 1 source, last-confirmed 2026-08-24.
- The roadmap says agent identity work should use existing standards such as DPoP, Workload Identity Federation, ID-JAG, Enterprise-Managed Authorization, and standard token exchange rather than pasted API keys or long-lived tokens. Source: `raw/2026-08-24-web-mcp-blog-the-new-mcp-roadmap.md`; page: [[ai-agent-identity-and-workload-auth]]. confidence: 1 source, last-confirmed 2026-08-24.
- Microsoft Learn says `azd` extensions can declare an `mcp-server` capability so `azd` can start an extension as an MCP server and route agent tool calls to extension commands; the sample uses stdio serving and an explicit hidden command to start the server. Source: `raw/2026-08-24-web-microsoft-learn-add-an-mcp-server-to-an-extension.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Learn source, last-confirmed 2026-08-24.
- The Azure Container Apps "what's new" capture lists May 2024 dynamic sessions as public preview, but it is a low-yield dated index captured in 2026 and should not be treated as current feature-status evidence without fresher ACA documentation. Source: `raw/2026-08-24-web-microsoft-learn-what-s-new-in-azure-container-apps-azure-container-app.md`; page: [[browser-snapshot-source-quality]]. confidence: 1 stale index source, last-confirmed 2026-08-24.

### Typed entities
- protocol: Model Context Protocol / MCP
- specification release: 2026-07-28
- method: `server/discover`
- pattern: Multi Round-Trip Requests / MRTR
- extension: Tasks
- concept: progressive discovery
- standard: DPoP
- standard: Workload Identity Federation
- grant: ID-JAG
- CLI: Azure Developer CLI / `azd`
- manifest capability: `mcp-server`
- transport: stdio MCP server
- platform feature: Azure Container Apps dynamic sessions

### Explicit relationships
- Stateless MCP supersedes protocol-level session affinity, but long-running and interactive work still depends-on explicit Tasks, MRTR request state, or application task stores.
- Progressive discovery complements tool-surface minimization by revealing tools only after the conversation narrows.
- Agent identity for MCP depends-on workload and delegation standards rather than shared static secrets.
- `azd` extensions can expose MCP tools, so extension provenance and command authorization become MCP governance concerns.
- Stale feature-index pages do not supersede current product documentation for preview/GA status.

### HoneyDrunk implications
- New HoneyDrunk MCP servers should target stateless HTTP/MRTR/task-compatible patterns and document current protocol/spec support.
- Keep MCP tool catalogs small and progressively discoverable where possible; avoid giving models hundred-tool surfaces up front.
- Treat `azd` MCP-capable extensions as both deployment extensions and agent tools: review source, version, owner, commands, auth, and logs before use.
- Recheck Azure Container Apps dynamic-session status from current targeted docs before making production plans.

### Quality notes
- MCP blog is authoritative for roadmap direction but future-looking. Microsoft Learn is authoritative for the extension pattern, while ACA "what's new" is low-yield status evidence because the body is old relative to the clip date.

## 2026-09-04 compile additions: managed MCP connectors and stateful app-local MCP servers

### Source-backed claims
- Azure Connector Namespace hosts MCP connectors as managed Azure resources and lets Azure SRE Agent attach MCP endpoints using Streamable HTTP, managed identity, Entra token scopes, and Access Policies rather than ad hoc private server wiring. Source: `raw/2026-09-04-rss-azure-blog-power-azure-sre-agent-with-the-tools-it-needs.md`; page: [[azure-agent-automation-and-identity]]. confidence: 1 Microsoft Azure Blog source, last-confirmed 2026-09-04.
- Uno Platform separates MCP by lifetime and trust boundary: a hosted stateless documentation server provides current docs and prompts, while a local stdio app server connects to the Uno DevServer for screenshots, visual-tree XML, pointer/key/type actions, automation-peer actions, and health checks against a running app. Source: `raw/2026-09-04-rss-net-blog-how-uno-platform-uses-net-mcp-and-ai-to-build-high-quality-ap.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-04.
- Uno's .NET MCP source treats tool descriptions as both prompts and context-window cost, estimating its docs MCP server at about 6.4K tokens, its app MCP server at about 1.5K tokens, and GitHub MCP at about 5.2K tokens before task-specific content. Source: `raw/2026-09-04-rss-net-blog-how-uno-platform-uses-net-mcp-and-ai-to-build-high-quality-ap.md`. confidence: 1 source, last-confirmed 2026-09-04.
- Unity's August 2026 industry wrap-up distinguishes Unity's in-editor AI Assistant, AI Gateway for external coding agents/credentials, and MCP Server for agents that read scenes, edit scripts, and inspect console state; the article says Asset Manager is the data foundation rather than an AI tool. Source: `raw/2026-09-04-rss-unity-blog-the-immersive-edge-august-2026-industry-content-wrap-up.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 Unity vendor source, last-confirmed 2026-09-04.

### Typed entities
- hosting surface: Azure Connector Namespace
- product/agent: Azure SRE Agent
- connector protocol: Streamable HTTP MCP
- framework: Uno Platform
- server: Uno docs MCP server
- server: Uno app MCP server
- runtime: Uno DevServer
- signal: visual-tree XML
- tool class: automation-peer action
- product: Unity AI Assistant
- product: Unity AI Gateway
- product: Unity MCP Server

### Explicit relationships
- Managed MCP connector hosting depends-on cloud identity, access policy, connector provenance, and endpoint audit rather than only MCP protocol compatibility.
- Hosted stateless docs MCP complements local stateful app MCP when one surface supplies reference knowledge and the other supplies live application state.
- Tool descriptions depend-on context-budget governance; large always-on MCP servers can reduce effective reasoning space.
- Unity AI Gateway and MCP Server complement Unity CLI/Pipeline patterns by exposing project and scene context to external agents.

### HoneyDrunk implications
- Split HoneyDrunk MCP servers by lifetime: durable reference/doc servers should be stateless and cheap; live project/app servers should be local, scoped, logged, and state-aware.
- Track per-server token footprint before enabling broad MCP profiles. A trusted server can still be too expensive or noisy for default context.
- For managed connector platforms, require identity, tenant, egress, approval, and audit evidence before connecting an operational agent to Jira, PagerDuty, databases, or source control.

### Quality notes
- Microsoft and Unity sources are vendor-authored. They are useful architecture signals, not proof that a connector or MCP server is safe for HoneyDrunk production without local validation.
## 2026-09-08 compile additions: agent-skill diagram package surfaces

### Source-backed claims
- Diagram Design ships as a skill/plugin for Claude Code, Codex, Factory Droid, Pi, and Agent Skills-compatible hosts, providing 39 diagram types as self-contained HTML/SVG, plus import from draw.io/Mermaid and export to SVG/PNG. Source: `raw/2026-09-08-rss-tldr-devops-diagram-design-github-repo.md`; page: [[llm-wiki-and-knowledge-formats]]. confidence: 1 project README source, last-confirmed 2026-09-08.
- The README states ordinary output remains static/script-free by default, motion is optional with a reviewed controller and reduced-motion behavior, and lints reject missing accessible names, unsafe duplicate title/desc IDs, remote assets, CSS imports, executable attributes, and drift between docs/routing surfaces. Source: `raw/2026-09-08-rss-tldr-devops-diagram-design-github-repo.md`. confidence: 1 project README source, last-confirmed 2026-09-08.

### Typed entities
- project/skill: Diagram Design
- host: Codex
- host: Claude Code
- host: Pi
- format: self-contained HTML
- format: inline SVG
- control: accessibility lint
- control: static-first output

### Explicit relationships
- Agent skills complement MCP/app surfaces by packaging repeatable procedures, assets, prompts, and validation scripts into host-loadable capabilities.
- Static-first self-contained outputs reduce supply-chain and rendering risk compared with remote-asset or arbitrary-script diagram artifacts.
- Accessibility and drift checks depend-on validation scripts, not only prompt instructions.

### HoneyDrunk implications
- For HoneyDrunk skill/plugin adoption, require packaging review, output self-checks, accessibility checks, update path clarity, and no remote/executable output by default.

### Quality notes
- README evidence only; install/update behavior and validation scripts should be tested before standardization.

## 2026-09-10 hooks, connections, and engine-specific tools

### Sources
- [Microsoft Command Line: Your agent's guardrails have a bypass](../raw/2026-09-10-web-microsoft-command-line-your-agent-s-guardrails-have-a-bypass.md)
- [LangChain: Connections, managed credentials, and per-caller identity for Managed Deep Agents](../raw/2026-09-10-rss-tldr-ai-connections-managed-credentials-and-per-caller-identity-for-ma.md)
- [Unity Blog: Official Unity plugin for Claude Code](../raw/2026-09-10-rss-unity-blog-official-unity-plugin-for-claude-code.md)
- [Sage GitHub repo](../raw/2026-09-10-rss-tldr-infosec-sage-github-repo.md)

### Typed entities
- `standard`: AGENT-HOOKS-0.1
- `tool surface`: MCP server
- `credential surface`: LangSmith Connections
- `tool`: Unity MCP server
- `control`: plugin scanning

### Claims
- AGENT-HOOKS-0.1 defines eight lifecycle points: `agent_startup`, input, `pre_model_call`, `post_model_call`, `pre_tool_call`, `post_tool_call`, output, and shutdown. confidence: 1 source, last-confirmed 2026-09-10
- Hook verdicts include allow, deny, and transform, and the host is expected to fail closed when policy evaluation cannot complete. confidence: 1 source, last-confirmed 2026-09-10
- LangChain Managed Deep Agents can connect MCP servers through managed credential flows, including OAuth URL flows, agent-owned credentials, user-owned OAuth, allowed scopes, and local development variables. confidence: 1 source, last-confirmed 2026-09-10
- Unity's Claude Code plugin packages a Unity MCP server for live Editor control, making engine state and actions an explicit agent tool surface. confidence: 1 source, last-confirmed 2026-09-10
- Sage includes plugin scanning and tool-call interception, reinforcing plugins and MCP/app surfaces as governance targets. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- Agent hooks use lifecycle interception to govern model and tool surfaces, but depend-on cooperative host enforcement.
- Managed connections use credential indirection to decouple MCP tools from raw secrets.
- Engine-specific MCP servers depend-on domain permissions, undo/review behavior, and project state capture because tools can mutate live creative work.
- Plugin scanning complements MCP governance by checking installed extension surfaces before they influence agent behavior.

### HoneyDrunk implications
- Track every MCP/app/plugin surface with owner, permission scope, credential source, host fail-closed behavior, and audit path.
- Treat live Unity Editor control as a write-capable tool surface that needs the same approval and diff-review posture as filesystem edits.

### Quality notes
- Vendor and README sources are useful control references; test host fail-closed behavior and MCP credential boundaries locally before adoption.

## 2026-09-11 bidirectional MCP, context tools, and policy hooks

### Sources
- [Google Developers Blog: 4 engineering patterns behind the strongest AI Agents Challenge submissions](../raw/2026-09-11-web-google-developers-blog-4-engineering-patterns-behind-the-strongest-ai-.md)
- [Context Mode GitHub repo](../raw/2026-09-11-rss-tldr-devops-context-mode-github-repo.md)
- [Kontext GitHub repo](../raw/2026-09-11-rss-tldr-infosec-kontext-github-repo.md)

### Typed entities
- `pattern`: bidirectional MCP
- `tool surface`: MCP server
- `tool`: `ctx_execute`
- `tool`: `ctx_index`
- `tool`: `ctx_search`
- `control`: pre-tool-use hook
- `control`: authorization ledger

### Claims
- Google's challenge synthesis describes bidirectional MCP as an agent both consuming its own tools and exposing bounded reasoning/tool results as an MCP server other agents can call. confidence: 1 Google source, last-confirmed 2026-09-11
- The Google source says bounded tool interfaces can replace raw database access, reducing context pressure and making external caller access safer than handing out unconstrained SQL-style access. confidence: 1 Google source, last-confirmed 2026-09-11
- Context Mode exposes MCP tools for sandboxed execution, indexing/search, fetch-and-index, stats, diagnostics, upgrades, and purging, while hook support varies by host. confidence: 1 README source, last-confirmed 2026-09-11
- Kontext supports Codex pre-tool-use and post-tool-use style events and requires trusted hooks for enforcement coverage. confidence: 1 README source, last-confirmed 2026-09-11

### Explicit relationships
- Bidirectional MCP turns an agent from a chat destination into infrastructure other agents can use.
- External MCP tool exposure depends-on access control, bounded outputs, and caller identity; otherwise a reasoning layer becomes a broad unaudited API.
- Context tools complement MCP governance by making tool-output size and retrieval paths observable.
- Policy-hook tools depend-on the host waiting synchronously before execution; unsupported events can record evidence without blocking.

### HoneyDrunk implications
- When exposing agent reasoning as a tool, require narrow schemas, bounded return data, caller authentication, audit records, and denial behavior before cross-agent use.
- Track MCP/tool context cost as part of governance. A permitted server can still be too noisy or expensive for default profiles.

### Quality notes
- Google source is practice guidance; Context Mode and Kontext are README evidence. Local install and hook behavior must be tested before adoption.


## 2026-09-29: Gateway tool discovery and tool calls have separate authorization surfaces

### Typed entities

project: Google Cloud API Gateway; concept: MCP tool discovery; concept: OpenAPI annotation; concept: JWT authorization; concept: schema exposure.

### Claims and evidence

- Google describes a preview that exposes selected annotated OpenAPI REST operations as MCP tools. Translation routes tool calls through the underlying operation authentication, quota, and logging path. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-mcp-gateway-discovery-and-call-authorization.md)
- Tool listing is public by default and can reveal operation names and schemas. The article describes JWT protection for discovery and says API keys cannot secure that method; tool calls retain operation-specific authentication. Preview limits include omitted empty-response operations, incomplete deeply nested schemas, and no response streaming. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-mcp-gateway-discovery-and-call-authorization.md)

### Explicit relationships

MCP translation uses annotated OpenAPI; call authority depends-on operation authentication; protected discovery uses a separate JWT boundary. See [[ai-coding-agent-security]].

### Decision and quality notes

Vendor preview description, not tested production parity. The portable lesson concerns discovery exposure and execution authority; no cloud migration or HoneyDrunk adoption is implied. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Do HoneyDrunk MCP gateways protect discovery independently from tool calls and test empty responses, nested schemas, streaming requirements, and appropriate-use descriptions? See [[indexes/gaps]].


## 2026-09-30: Getting the Source Right, Not Just the Fact: Source-Aware Verification for MCP Agents

### Typed entities

project: ProvenanceGuard; concept: source identity; concept: claim verification; concept: false rejection.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-mcp-source-aware-verification.md) records the following attributed summary:

ProvenanceGuard verifies an MCP agent’s answer claim by claim while retaining the identity of each tool source. It checks factual support and whether the answer attributes that support to the correct source, then allows, blocks, or repairs the answer. The authors report catching 138 of 139 claims requiring rejection in a held-out packet, while also blocking 67 supported claims. Exact source identification fell to 50.3% in a harder multi-source test.

### Capture interpretation for HoneyDrunk

For HoneyDrunk, preserve tool-output IDs through retrieval and verification; pooled factuality scores can conceal incorrect attribution. These are results from the authors’ local medical-agent evaluation, requiring fresh calibration for other workloads.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Claim verification depends-on preserved tool-source identity; factual support and correct attribution require separate checks. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which HoneyDrunk multi-source evaluation cases measure incorrect attribution and false rejections before verifier adoption? See [[indexes/gaps]].


## 2026-10-03: Datadog code execution joins data outside the model context

### Typed entities

project: Datadog MCP Server; concept: code execution; concept: permission proxy; concept: observability investigation.

### Claims and evidence

Datadog announces GA JavaScript execution in a managed sandbox that queries and joins API results before returning selected evidence. The server mediates calls with existing user permissions while credentials stay outside the sandbox. In its 25-task, four-model, three-trial comparison, averaged input tokens fell from 159k to 43k and final-answer correctness rose from 74% to 90%. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-cut-ai-agent-cost-and-improve-accuracy-with-code-execution-in-the-data.md)

### Explicit relationships

Investigation uses sandbox-side joins; API authorization depends-on existing caller permissions. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Vendor evaluation tied to observability tasks and named model/toolsets, not universal cost or accuracy improvements. API permissions and returned-data minimization remain necessary; credential exclusion does not remove data exposure. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk observability tasks verify code-execution joins, evidence fidelity, permission denial, and total cost against ordinary tools? See [[indexes/gaps]].


## 2026-10-16: Azure MCP 3.0 changes tool discovery and authority assumptions

### Typed entities

project: Azure MCP Server 3.0; project: Azure SRE Agent; concept: operation plane; concept: read-only mode; concept: database grants; concept: structured tool output.

### Claims and evidence

- Microsoft announces stable Azure MCP Server 3.0 with additional backup, resilience, and SRE tools; underlying Azure SRE Agent integration remains preview. Learn-only discovery does not execute operations, and Advisor apply supplies infrastructure rules rather than applying live changes. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-azure-mcp-server-3-0-stable-release-more-tools-more-possibilities.md)
- The release introduces opt-in structured output, operation-plane metadata, pipeline federation support, stricter unknown-option errors, renamed commands, and response/configuration changes. Content-only output remains the default. Clients need compatibility tests for discovery and response parsing. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-azure-mcp-server-3-0-stable-release-more-tools-more-possibilities.md)
- Security changes include broader SSRF checks, exact case-insensitive tool selection, excluding email/SMS sends from read-only mode, and safer defaults for newly created resources. MySQL/PostgreSQL query tools are classified destructive, non-idempotent, and non-read-only; the SQL-verb filter is removed. Database permissions remain the execution boundary, and creation defaults do not retrofit existing resources. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-azure-mcp-server-3-0-stable-release-more-tools-more-possibilities.md)

### Explicit relationships

MCP tool exposure depends-on server mode and tool selection; actual data authority depends-on database grants and workload identity. See [[azure-agent-automation-and-identity]] and [[ai-coding-agent-security]].

### Decision and quality notes

Official release notes without local invocation. Stable server packaging does not promote preview dependent services. Metadata classifications assist policy but do not prove enforcement or safe arbitrary SQL. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned Azure MCP 3.0 client tests cover renamed tools, output formats, read-only exclusions, database grants, and federated identity before an upgrade? See [[indexes/gaps]].

## 2026-11-09: OpenTofu registry retrieval and infrastructure execution have separate authority

### Typed entities

project: OpenTofu MCP Server; project: Terraform MCP Server; project: Spacelift; concept: registry documentation; concept: execution authority; file: raw/2026-11-08-rss-what-is-the-opentofu-mcp-server-and-how-to-use-it.md.

### Source-backed claims

- Spacelift describes the official OpenTofu MCP server as public-registry search/documentation retrieval for providers, modules, resources and data sources. The described design does not execute tofu commands, access state, authenticate to cloud providers or query private registries. This is a vendor account, not an audited implementation. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-what-is-the-opentofu-mcp-server-and-how-to-use-it.md)
- The article separately describes HCP/Enterprise Terraform operations, third-party CLI servers and Spacelift mutation/intent tools. A documentation server does not constrain the assistant's other filesystem, shell or deployment tools; generated HCL is an illustration rather than a validated plan. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-what-is-the-opentofu-mcp-server-and-how-to-use-it.md)

### Explicit relationships

Configuration generation uses versioned registry evidence; provisioning depends-on separately authorized execution, credentials, state access, plan review and policy. See [[container-supply-chain-and-compliance]] and [[ai-coding-agent-security]].

### Decision and quality notes

The source claims zero blast radius and no need for security review while acknowledging assistant access through other tools. Retain the zero-risk assertion as rejected. superseded-by: [bounded authority interpretation](#2026-11-09-opentofu-registry-retrieval-and-infrastructure-execution-have-separate-authority), 2026-11-09T09:22:16-05:00; read-only operations narrow write authority but do not remove retrieved-content, tool-composition, query-disclosure or dependency risk. A malformed filesystem bullet and inconsistent tool name also limit the examples. No package/endpoint was installed/connected. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned OpenTofu MCP implementation and client configuration verify read-only capabilities, version-specific retrieval, query privacy, untrusted-content handling and separation from execution tools? See [[indexes/gaps]].


## 2026-11-15: Sibling MCP and REST adapters can share flows without proving protocol exclusivity

### Typed entities

project: Ikanos; project: Naftiko; concept: shared capability flow; concept: MCP elicitation; concept: durable task. file: raw/2026-11-15-rss-put-mcp-next-to-your-api-not-on-top-of-it.md.

### Claims and evidence

- The author proposes REST and MCP as sibling adapters referencing one aggregate flow, with REST forwarding for resources not yet migrated. This can reduce duplicated mappings and a wrapper hop. Elicitation and durable-task support are described as in review; REST returns 501 for the demonstrated interaction requiring input, rather than automatically reproducing MCP semantics. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-put-mcp-next-to-your-api-not-on-top-of-it.md)

### Explicit relationships

Ikanos adapters use shared flows; migration depends-on compatible authentication, action semantics and client behavior. See [[legacy-modernization-and-ai-ready-systems]].

### Decision and quality notes

Preserved source assertion: a stacked MCP server cannot offer elicitation or tasks. superseded-by: [[mcp-tool-governance-and-app-surfaces#2026-11-15: Sibling MCP and REST adapters can share flows without proving protocol exclusivity]], 2026-11-15T09:12:44-05:00; reasoning: lacking those primitives in an underlying REST API does not prevent an adapter from supplying its own state/interaction layer. The useful distinction is ownership and cost of orchestration, not impossibility. This is compile reasoning, not a protocol conformance test; no PR merge or feature availability inferred. Open question: Which pinned sibling-adapter pilot verifies authentication parity, schema evolution, elicitation/task negotiation, cancellation, replay and reversible forwarding migration? See [[indexes/gaps]].


## 2026-11-19: Tool governance is limited by mediation and trusted metadata

### Typed entities

project: Docker AI Governance; project: Docker MCP Gateway; library: Cedar; concept: default deny; concept: advisory annotation; concept: audit coverage; file: raw/2026-11-19-rss-the-trust-layer-securing-agentic-ai-with-docker-ai-governance.md.

### Claims and evidence

- Docker describes filesystem/network sandbox policies and Cedar authorization for governed MCP calls, resources and prompts, denying unless permitted when enforcement is active. Direct remote MCP connections instead fall under network policy, outside gateway tool policy. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-the-trust-layer-securing-agentic-ai-with-docker-ai-governance.md)
- The sample read-only rule relies on server-supplied advisory annotations rather than independently proving tool behavior. Current audit coverage is sandbox policy decisions/session events; schema extensibility does not prove every MCP action is already audited. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-the-trust-layer-securing-agentic-ai-with-docker-ai-governance.md)
- Hardened-image provenance/SBOM/VEX evidence concerns artifact supply chain separately from runtime action authority. Governance metadata excludes prompt/response bodies but can still require operational access controls. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-the-trust-layer-securing-agentic-ai-with-docker-ai-governance.md)

### Explicit relationships

MCP enforcement depends-on mediation, policy and metadata trust; artifact provenance complements authorization. See [[ai-coding-agent-security]] and [[container-supply-chain-and-compliance]].

### Decision and quality notes

Vendor design account, no bypass/denial test or audit coverage verification. The rendered Cedar sample has HTML-escaped operators; do not copy as tested policy. No sandbox, gateway or SIEM configured. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which policy test denies direct-path bypass and falsely read-only tools while establishing actual audit coverage, mount/network limits and governed approval behavior? See [[indexes/gaps]].


## 2026-11-23: Semantic governance evaluates covered proposed calls before execution

### Typed entities

project: Google Agent Gateway; concept: semantic governance policy; concept: user intent check; concept: policy enforcement point; file: raw/2026-11-22-rss-check-what-your-ai-agents-do-before-they-do-it-with-semantic-governanc.md.

### Claims and evidence

- Google describes Preview semantic governance through Agent Gateway: a proposed tool call must pass a natural-language policy check and a default user-intent check. An external LLM judge evaluates the conversation, system instructions and tool descriptions; a denial replaces the response, including its tool calls, before it reaches the agent. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-check-what-your-ai-agents-do-before-they-do-it-with-semantic-governanc.md)
- Coverage requires routing model egress through the gateway. Text-only responses and streamed responses are not evaluated. Verdicts are probabilistic; dry-run logging, explicit policy facts and clear tool descriptions are part of qualification. IAM, content screening and asynchronous anomaly detection remain separate controls. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-check-what-your-ai-agents-do-before-they-do-it-with-semantic-governanc.md)

### Explicit relationships

Inline governance uses an external judge; enforcement depends-on complete routed coverage and independent tool authorization. See [[google-agent-platform-and-gemini-api-2026]] and [[ai-coding-agent-security]].

### Decision and quality notes

First-party preview description, no measured attack-success rate or local enforcement test. No policy, logging or egress setting changed. Synthetic recipients and disclosure content omitted. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which authorized gateway pilot verifies bypass denial, streaming exclusions, multi-call denial, missing descriptions, judge false positives/negatives and private rationale logging? See [[indexes/gaps]].


## 2026-11-27: MCP outlook separates typed tools from optional client extensions

### Typed entities

person: Philipp Schmid; project: MCP; concept: Code Mode; concept: structuredContent; concept: skills extension; concept: events extension; concept: MCP Apps; file: raw/2026-11-27-rss-why-i-m-bullish-on-mcp-for-2027.md.

### Claims and evidence

- Schmid argues for typed input/output schemas and structured results so client-side code can compose/filter tool calls before returning bounded context, with separate multimodal blocks when needed. This is a harness integration pattern, not evidence that every server/client implements the same execution behavior. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-why-i-m-bullish-on-mcp-for-2027.md)
- The outlook describes digest-addressed skill resources, async tasks, event delivery and embedded UI with extension and beta/client qualifications. Reported adoption counts, spec changes and named-client defaults remain secondary dated claims, not a verified compatibility matrix. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-why-i-m-bullish-on-mcp-for-2027.md)
- Events introduce cursors, event identifiers, subscription lifetime and untrusted payloads; code execution and embedded UI add trust boundaries. Digests identify bytes rather than establish trust, OAuth benefits depend on scopes/client handling, and CLI use does not inherently require broadly exposed credentials. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-why-i-m-bullish-on-mcp-for-2027.md)

### Explicit relationships

Typed composition uses tool schemas; durable event handling depends-on delivery, deduplication and authorization contracts. See [[ai-agent-harnesses]] and [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

Practitioner outlook, not normative protocol verification or permission to create subscriptions. Placeholder webhook secrets, sample customer identifiers and operational endpoints omitted; no skill/plugin or schedule changed. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which pinned client/server matrix verifies extension negotiation, structured/multimodal results, skill digest trust, event replay/expiry, cancellation and UI isolation with scoped credentials? See [[indexes/gaps]].


## 2026-11-30: Policy assistants need schema-aware evaluation before mutation

### Typed entities

project: Spacelift Infrastructure Assistant; library: Rego; concept: input schema; concept: policy simulation; concept: Ask mode; concept: Build mode; file: raw/2026-11-30-rss-stop-fighting-rego-infrastructure-assistant-now-writes-and-tests-your-.md.

### Claims and evidence

- Spacelift says its assistant retrieves each policy type’s input schema and evaluates drafts against sample inputs before presenting them. It recommends reviewing both allowed and denied cases and replaying sampled real evaluations in the policy workbench. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-stop-fighting-rego-infrastructure-assistant-now-writes-and-tests-your-.md)
- The vendor distinguishes read-only Ask/schema/evaluation tools from Build-mode creation/editing, and says existing Rego v0 policies remain v0 unless deliberately migrated while new drafts use v1. A compiling policy is not proof its decisions match intent. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-stop-fighting-rego-infrastructure-assistant-now-writes-and-tests-your-.md)

### Explicit relationships

Policy correctness depends-on the real input contract and positive/negative decision cases; persistence depends-on a separate mutation capability. See [[ai-agent-harnesses]].

### Decision and quality notes

Vendor feature description, no account operation or policy evaluation performed. Sample testing and mode labels do not prove complete coverage, a bounded repair loop or an independently enforced authorization boundary. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which policy fixture verifies schema/version compatibility, allow/deny decisions, malformed inputs, bounded repair attempts and actual Ask/Build authorization separation? See [[indexes/gaps]].


## 2026-12-02: MindRoom reduces schema cost while retaining explicit authority boundaries

### Typed entities

project: MindRoom; person: Bas Nijholt; concept: tool schema; concept: read/write separation; concept: fail-closed rename; file: raw/2026-12-01-rss-designing-functions-for-ai-isn-t-the-same-as-designing-them-for-humans.md.

### Claims and evidence

- The author reports consolidating 729 default functions to 298 across 155 toolkits. In a controlled 400-trial GitHub comparison, five capability/risk groups matched 39 functions at 93/100 exact first-call passes per arm, while two and one function scored 83/100 and 79/100. This is one task set, not catalog-wide accuracy or proof that five is universally optimal. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-designing-functions-for-ai-isn-t-the-same-as-designing-them-for-humans.md)
- Tool consolidation preserves read/write and destructive-operation boundaries. Required action enums, namespaced tool names and rejection of retired approval names address accidental writes and silent policy drift. Optional-null schema simplification has provider-specific handling; the footnote explicitly disables strict Responses serialization for optional fields, so it is not a portable strict-schema rule. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-designing-functions-for-ai-isn-t-the-same-as-designing-them-for-humans.md)
- The reported seven-day usage analysis still attributes substantial spend to input/cache tokens despite high cache-read share. Schema savings affect the fixed prefix, while long conversation history and outputs can dominate the full bill. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-designing-functions-for-ai-isn-t-the-same-as-designing-them-for-humans.md)

### Explicit relationships

Compact schemas use related action groups; safe renaming depends-on approval-policy migration. See [[ai-agent-harnesses]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Practitioner measurements with linked reproduction artifacts, not reproduced here. The opening mega-tool example is refined later by authority separation; catalog token totals do not corroborate every integration. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which small-model/client fixture verifies per-action required fields, explicit null semantics, denied writes, retired approval mappings and end-to-end token cost? See [[indexes/gaps]].

## Limiting personal data across repeated tool calls

The InfoQ example uses a purpose-specific schema, caps nested lists per call and counts their rows against a session budget. The server resolves a temporary handle and rechecks ownership before acting. For the same synthetic support request, the read tools returned nine distinct fields instead of 49. Direct user text still reached the model. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-infoq-privacy-aware-mcp-servers.md)

Entities: Havenware (project, synthetic example), MCP (concept), session budget (concept), output schema (concept).

Seed two synthetic accounts and check text, structured results, exceptions and logs, including a deliberately leaky control. Verify host retention separately. A passing test covers only the seeded paths. See [[opentelemetry-genai-observability-and-ecosystem#When a telemetry transformation fails]].

## Who authorizes a workflow invoked through a skill

In the n8n 3.5.0+ preview, mentioning a workflow in a project skill exposes it as a tool. An n8n agent uses a same-project workflow with the subworkflow trigger. MCP clients need the skills extension and a workflow exposed to MCP. The workflow runs with its configured credentials and cannot itself identify the caller. The agent session trace can show the call. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-n8n-workflows-in-skills.md)

Entities: n8n (project), project skill (concept), caller attribution (concept).

Test authorization before invocation and inspect the execution trace afterwards. A tool becoming available does not guarantee the agent will call it. A shared workflow change can affect several skills.

## Listing GitHub Code Quality findings

The December 17 notice adds `list_code_quality_findings` for paged, date-ordered discovery of open or dismissed findings. Detailed inspection uses `get_code_quality_finding`. Access depends on the `code_quality` toolset, repository enablement and viewer permissions. GitHub lists Team and Enterprise Cloud and excludes Enterprise Server.

Entities: GitHub MCP server (project), code_quality toolset (concept), finding visibility (concept).

Check access with a known finding, then enumerate both states through the last page. Record access failures separately from empty results. Listing evidence confers no authority to change code. See [[github-actions-platform-operations]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-github-mcp-code-quality-findings.md)

## Checking which n8n messages a rule covers

The n8n 3.7 announcement describes two defaults. Agents start with no guardrails. Once added, a rule covers all message directions and tools unless narrowed. A custom workflow check that fails or times out stops the call. A session budget stops spending in that session, while the monthly budget flags usage for review. Model checks also consume budget.

Entities: n8n Agents (project), guardrail scope (concept), tool approval (decision).

Exercise user input, replies, tool arguments and tool results separately with synthetic data. Inspect the session record for each block, redaction or review. Test tool approval independently of content classification. The announcement gives no detection rate for model checks.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-n8n-agent-guardrails.md)

## Measuring activation after assistant referrals

PostHog reports that the share of new organizations sending data within two weeks was 30% for Cursor, 14% for Claude Code, 9% for ChatGPT and 65% for its website. It also reports that a plugin fix waited weeks in a review queue. The article supplies no cohort sizes or adjustment for differences in signup intent.

Entities: PostHog (project), connector distribution (concept), activation window (concept).

Relationship: PostHog uses first data sent as an activation measure for each referral channel.

Track the referring client, installed version and first successful use over the same window. Compare direct signups with assisted signups at similar intent. Check for stale listings and delayed releases before changing distribution priorities.

confidence: 1 source, last-confirmed 2026-12-26 (first-party observations, weak evidence for causation or transfer). [Source](../raw/2026-12-26-web-posthog-distribution-through-ai-assistants.md)

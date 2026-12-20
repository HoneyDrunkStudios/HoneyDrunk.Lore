# AI Agent Identity and Workload Auth

## Decision-useful summary
Agent identity is now a first-order security design choice. An agent can act as the user, act through a service account/API token, or act as its own workload identity. The first is easiest and fits local interactive work, the second is common but creates non-human identity sprawl, and the third gives better attribution and runtime proof but requires stronger identity infrastructure. Brokered short-lived tokens and governance control planes can improve any of the three, but they do not erase the underlying model. [source: raw/2026-07-08-rss-tldr-infosec-three-ways-to-give-an-ai-agent-an-identity-17-minute-read.md]

## Source-backed claims
- Acting as the user is useful for short, interactive, local-dev-style tasks because there is little to provision, but it fails for long-running work, team ownership, and detection because downstream logs often cannot distinguish the human from the agent. confidence: 1 source, last-confirmed 2026-07-08. [source: raw/2026-07-08-rss-tldr-infosec-three-ways-to-give-an-ai-agent-an-identity-17-minute-read.md]
- Giving an agent its own service account or API token supports production and team workflows, but the source argues it is often risky because static API keys are long-lived, hard to inventory, over-privileged, and commonly shared through environment variables or password vaults. confidence: 1 source, last-confirmed 2026-07-08. [source: raw/2026-07-08-rss-tldr-infosec-three-ways-to-give-an-ai-agent-an-identity-17-minute-read.md]
- Giving the agent its own workload identity through SPIFFE/SPIRE-style attestation can provide unique agent identity, short-lived credentials, and better multiplayer/lifecycle ownership, but it has high setup cost and still depends on downstream SaaS authorization granularity. confidence: 1 source, last-confirmed 2026-07-08. [source: raw/2026-07-08-rss-tldr-infosec-three-ways-to-give-an-ai-agent-an-identity-17-minute-read.md]
- Identity brokers such as Okta Cross App Access/ID-JAG can sit above user or service-account models to issue short-lived, scoped tokens for each interaction with central visibility. confidence: 1 source, last-confirmed 2026-07-08. [source: raw/2026-07-08-rss-tldr-infosec-three-ways-to-give-an-ai-agent-an-identity-17-minute-read.md]
- Uber's described SPIFFE-based pattern adds a token service that carries actor-chain provenance across agent hops, because workload identity alone identifies what workload is acting but not always which user or upstream actor caused the action. confidence: 1 source, last-confirmed 2026-07-08. [source: raw/2026-07-08-rss-tldr-infosec-three-ways-to-give-an-ai-agent-an-identity-17-minute-read.md]
- Governance products such as Entra Agent ID and Okta for AI Agents are control planes around existing identities: they discover agents, assign ownership, vault/rotate credentials, enforce policy, provide kill switches, and preserve audit trails. confidence: 1 source, last-confirmed 2026-07-08. [source: raw/2026-07-08-rss-tldr-infosec-three-ways-to-give-an-ai-agent-an-identity-17-minute-read.md]
- AWS Bedrock AgentCore Identity and Google Agent Identity are described as cloud-provider moves toward managed workload identity for agents, bundling identity, brokering, registry/gateway, and governance closer to the infrastructure where agents run. confidence: 1 practitioner source, last-confirmed 2026-07-08. [source: raw/2026-07-08-rss-tldr-infosec-three-ways-to-give-an-ai-agent-an-identity-17-minute-read.md]

## Typed entities
- concept: agent identity
- identity model: acting as user
- identity model: service account / API token
- identity model: workload identity
- identity standard: SPIFFE
- implementation: SPIRE
- artifact: SVID
- protocol/extension: ID-JAG / Identity Assertion Authorization Grant
- product/control: Okta Cross App Access
- product/control: Entra Agent ID
- product/control: Okta for AI Agents
- product/control: AWS Bedrock AgentCore Identity
- product/control: Google Agent Identity
- pattern: actor chain
- pattern: credential broker
- organization: Uber
- organization: Canva

## Explicit relationships
- Acting-as-user depends-on the user's session, permissions, and lifecycle; it is fragile for unattended or team-owned automation.
- Service-account identity complements production automation but can cause non-human identity sprawl when ownership, expiry, rotation, and least privilege are weak.
- Workload identity uses attestation and short-lived credentials to supersede static API tokens where infrastructure support exists.
- Token brokers complement identity models by issuing scoped credentials at request time.
- Actor-chain provenance complements workload identity because it links an agent action back to the originating human or upstream agent.
- Governance control planes complement identity brokering by managing lifecycle, ownership, discovery, policy, kill switches, and audit evidence.

## HoneyDrunk implications
- For each HoneyDrunk agent workflow, record the identity model before implementation: user-delegated, service-account, or workload identity.
- Default local interactive assistants to acting-as-user with tight approval and audit, but do not let those sessions become team-owned scheduled automations.
- Treat static API keys and shared service-account passwords as temporary exceptions that need owner, scope, expiry, rotation, and storage review.
- Prefer WIF/OBO/brokered short-lived credentials for shared automation and cloud-facing tools.
- If multi-agent or long-running production workflows grow, evaluate whether existing Entra/Okta/cloud-provider controls can provide governance before building SPIFFE/SPIRE from scratch.

## Confidence and quality notes
- Quality posture: decision-usable for identity-model vocabulary and tradeoffs. This is practitioner analysis, not a primary standard. Verify current vendor feature names, API behavior, pricing, and availability before implementation.
- Privacy filter: public product names and architecture patterns retained; no private credentials, customer identities, or implementation secrets copied.

## 2026-08-22 compile additions: Agent Access Model

### Source-backed claims
- Cloudflare's Agent Access Model treats a task-scoped agent run as the authorization unit and says credentials should expire with the task, be sender-constrained, and retain attribution to the initiating principal and current actor. Source: `raw/2026-08-22-rss-tldr-infosec-the-agent-access-model-26-minute-read.md`; page: [[ai-coding-agent-security]]. confidence: 1 Cloudflare security architecture source, last-confirmed 2026-08-22.
- The model expects an Agent Identity Broker to issue a verifiable task credential and a Task-Scoped Access Engine to decide each request against the task grant, resource, operation, and accumulated state. Source: `raw/2026-08-22-rss-tldr-infosec-the-agent-access-model-26-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-22.
- Cloudflare maps existing standards to part of the design: OAuth 2.0 Token Exchange can narrow delegated credentials and preserve actor chains, while DPoP can bind a token to a harness-held proof key; neither standard alone defines the task template, Trust Ratchet, or cross-layer enforcement. Source: `raw/2026-08-22-rss-tldr-infosec-the-agent-access-model-26-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-22.

### Typed entities
- model/control: Agent Access Model / AAM
- component: Agent Identity Broker
- component: Task-Scoped Access Engine
- control: sender-constrained token
- claim: actor chain
- standard: OAuth 2.0 Token Exchange / RFC 8693
- standard: DPoP / RFC 9449
- draft: AAuth

### Explicit relationships
- Task-scoped credentials supersede standing service-account credentials for short-lived agent work where infrastructure can issue them.
- Sender-constrained credentials depend-on the harness holding proof material outside model context.
- Actor-chain attribution complements workload identity by preserving who initiated or delegated the work.

### HoneyDrunk implications
- For any HoneyDrunk agent that can reach production data, define the task template, initiating principal, credential lifetime, allowed resources, and actor-chain logging before enabling unattended execution.

### Quality notes
- Cloudflare is a vendor/security-architecture source. Use as design vocabulary and verify standards support against actual identity providers before implementation.

## 2026-08-24 compile additions: signed agent actions and MCP identity direction

### Source-backed claims
- Google's zero-trust ADK source says every state-changing agent write should be signed by the specific agent making the request and verified before commit, so database rows carry immutable evidence tying the payload to the agent identity. Source: `raw/2026-08-24-rss-google-developers-blog-build-zero-trust-ai-agents-with-google-s-agent-.md`; page: [[ai-coding-agent-security]]. confidence: 1 Google Developers source, last-confirmed 2026-08-24.
- The MCP roadmap prioritizes standardized agent identity and delegation using DPoP, Workload Identity Federation, ID-JAG, Enterprise-Managed Authorization, token exchange, and OAuth standards engagement for agents acting as cloud workloads or delegated subagents. Source: `raw/2026-08-24-web-mcp-blog-the-new-mcp-roadmap.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 official MCP blog source, last-confirmed 2026-08-24.

### Typed entities
- control: signed state-changing write
- service: Cloud KMS / HSM-backed signing
- control: database ingress guard
- protocol/control: DPoP
- protocol/control: Workload Identity Federation
- grant: ID-JAG
- control: Enterprise-Managed Authorization

### Explicit relationships
- Signed state-changing writes complement workload identity by making persisted state independently auditable after the agent action.
- MCP agent identity work depends-on existing identity standards and token exchange rather than static API keys.

### HoneyDrunk implications
- For HoneyDrunk agents that mutate ledgers, orders, account records, or other systems of record, design write signatures and verification before relying on audit logs alone.
- Track MCP agent identity support as a prerequisite for production remote MCP services that need unattended or subagent access.

### Quality notes
- Google source includes demo patterns and cloud-specific implementation details; validate against HoneyDrunk identity providers and data stores before adoption.

## 2026-09-10 managed connections and secretless handles

### Sources
- [LangChain: Connections, managed credentials, and per-caller identity for Managed Deep Agents](../raw/2026-09-10-rss-tldr-ai-connections-managed-credentials-and-per-caller-identity-for-ma.md)
- [Microsoft Command Line: Stop restricting the agent, start restricting its world](../raw/2026-09-10-web-microsoft-command-line-stop-restricting-the-agent-start-restricting-it.md)

### Typed entities
- `product`: LangChain Managed Deep Agents
- `feature`: LangSmith Connections
- `identity pattern`: agent-owned credential
- `identity pattern`: user-owned OAuth grant
- `control`: opaque credential handle
- `runtime boundary`: Azure Container Apps Sandbox microVM

### Claims
- Managed Deep Agents v0.7.0+ can use LangSmith Connections so credentials live in the workspace credential store rather than in project `.env` files or deployment images. confidence: 1 source, last-confirmed 2026-09-10
- LangChain separates credential owner from credential type: connections can be agent-owned or user-owned, and can use static secrets or OAuth grants. confidence: 1 source, last-confirmed 2026-09-10
- User-owned OAuth can resolve per caller and pause a run before the first model turn when a required grant is missing. confidence: 1 source, last-confirmed 2026-09-10
- Microsoft's Azure SRE Agent pattern keeps model-authored code inside per-agent sandbox microVMs and exposes secrets through call-bound, destination-locked, scope-limited, single-use handles exchanged by a proxy outside the VM. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- LangSmith Connections uses workspace-managed credentials to reduce credential sprawl in project files and images.
- User-owned OAuth depends-on caller identity and consent, while agent-owned credentials depend-on shared service authority and tighter audit controls.
- Opaque credential handles complement sandboxing by keeping raw secrets outside the model-authored execution environment.
- Role and caller identity shape tool, MCP, memory, credential, and approval boundaries in production agent systems.

### HoneyDrunk implications
- For hosted agents, require a credential inventory that names owner, credential type, target service, scopes, approval path, and audit attribution.
- Prefer secretless handles and proxy-mediated exchanges for remediation agents instead of handing raw secrets into the sandbox or model context.
- Validate connection grants before the first model turn so missing auth does not turn into partial, ambiguous tool behavior.

### Quality notes
- Vendor sources describe product and architecture patterns; implementation must be verified against HoneyDrunk identity providers, audit retention, and least-privilege policy.

## 2026-09-15: Contextual authorization beyond static roles

### Typed entities

project: n8n; concept: contextual authorization; concept: agent identity; concept: retrieval permission context.

### Claims and evidence

- n8n proposes supplementing broad static roles with identity, declared purpose, explicit tool/data scope, and policy checks outside the model at access boundaries. Retrieved material retains its source permission context in this proposal. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-n8n-blog-rbac-for-ai-agents-why-static-roles-fail-in-agentic-systems.md)
- The article recommends versioned and tested policies, separately scoped child workflows, and audit feedback. Its criticism of static roles is vendor guidance, not proof that every RBAC deployment fails. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-n8n-blog-rbac-for-ai-agents-why-static-roles-fail-in-agentic-systems.md)

### Explicit relationships

Agent authorization depends-on independently enforced policy; scoped child workflows use distinct permissions. Contextual checks extend RBAC rather than establishing a replacement requirement.

### Decision and quality notes

Architecture guidance only. No legal-compliance assertions or incident anecdotes promoted. This is consistent with existing delegated-identity and secretless-handle patterns. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Where should tool/data gateways enforce purpose and source permissions, and which policy tests cover child workflows and injected attempts to widen access? See [[indexes/gaps]].


## 2026-09-19: Worker-scoped deployment authority

### Typed entities

project: Cloudflare Workers; project: Durable Objects; concept: resource-scoped token; concept: Editor role; concept: zone permission.

### Claims and evidence

- Cloudflare’s announcement describes four Worker-level roles for users and API tokens, separating operational metadata, read-only content, content/settings changes, and full administration. Editor can deploy but cannot create or delete resources; Admin includes destructive and access-management operations. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-cloudflare-worker-scoped-agent-permissions.md)
- A token can be scoped to one Worker. Route or custom-domain changes additionally need the zone’s Workers Routes permission; unchanged connections can continue deploying without it. Durable Objects inherit their implementing Worker’s permissions, and Data Studio requires Editor because it can write data. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-cloudflare-worker-scoped-agent-permissions.md)

### Explicit relationships

Agent deployment uses resource-scoped permissions; routing changes depend-on zone authority. Durable Object authorization depends-on its implementing Worker.

### Decision and quality notes

Vendor announcement captured September 18. Legacy assignments remain valid according to the source; granular authorization for other products is future work. This does not supersede the need for contextual checks discussed above. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which Worker, route, Durable Object, and Data Studio operations does each HoneyDrunk agent need, and do negative permission tests prevent unrelated deployments or deletion? See [[indexes/gaps]].


## 2026-10-03: Uber carries attested human and agent provenance across each hop

### Typed entities

project: Uber; project: SPIRE; concept: Agent Registry; concept: Security Token Service; concept: actor chain.

### Claims and evidence

Uber describes binding each agent to an authorized workload in a registry, authenticating workloads with SPIRE SVIDs, and having STS mint short-lived audience-specific JWTs for each hop. A standardized client propagates the attested actor chain; the MCP Gateway verifies tokens and enforces tool policy. The account uses customized OAuth token-exchange concepts and SDK/application context rather than relying solely on an external proxy. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-solving-the-identity-crisis-for-ai-agents.md)

### Explicit relationships

Agent identity depends-on workload attestation and registry binding; tool authorization uses actor-chain provenance. See [[mcp-tool-governance-and-app-surfaces]].

### Decision and quality notes

Internal architecture case study with 2025 implementation and 2026 roadmap. Registry authorization, signature/audience checks, and actual tool policy are required; agent-provided metadata alone is not attestation. Dynamic/unified policy direction is future vision, not a universal deployed standard. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Do HoneyDrunk delegated calls reject agent impersonation, wrong audiences, stale tokens, and lost originating-user context at every hop? See [[indexes/gaps]].


## 2026-10-16: Identity linking requires proof beyond a matching email

### Typed entities

project: WorkOS; library: Better Auth; library: AshAuthentication; project: Pingvin Share X; concept: issuer-subject identity; concept: account linking; concept: MFA.

### Claims and evidence

- WorkOS groups three reported account-linking failures: accepting unverified provider email, ignoring an unverified local account, and failing to compare the provider email with the matched local account. The common issue is an ownership decision made from incomplete identity evidence. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-three-oauth-account-takeovers-one-bug-auto-linking-by-email.md)
- The article recommends lookup by issuer and subject, treating email matches as hints, validating provider authority and ownership on both sides, preserving existing MFA, and failing callback checks closed. Linking should not overwrite stored email, roles, or recovery settings; uncertain ownership requires proof through the existing account. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-three-oauth-account-takeovers-one-bug-auto-linking-by-email.md)

### Explicit relationships

Account linking depends-on verified ownership and trusted issuer semantics; an email match does not establish identity. See [[ai-coding-agent-security]] for execution trust boundaries.

### Decision and quality notes

Vendor-authored synthesis of external advisories, not independent verification of CVEs, fixed versions, or HoneyDrunk exposure. Retain the durable trust-boundary lesson; primary advisories and target implementation need review before patch guidance. No exploit payloads or personal addresses copied. Source-specific claims remain provisional; derived queries add no independent support. Open question: Do HoneyDrunk identity-link tests reject unverified local/provider identities, non-authoritative issuers, mismatched emails, MFA bypass, and callback validation failure? See [[indexes/gaps]].


## 2026-10-16: Google OAuth DPoP announcement binds refresh tokens

### Typed entities

project: Google OAuth; concept: DPoP; concept: proof key; concept: refresh token; concept: bearer access token.

### Claims and evidence

- Google announces DPoP support for OAuth refresh tokens: a client-held private key signs proofs associated with the bound token. The capture explicitly says access tokens remain standard bearer tokens, so refresh-token binding does not remove access-token theft risk. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-announcing-dpop-support-for-google-oauth-securing-refresh-tokens.md)
- Proof construction includes request method, target URI, issuance time, unique identifier, and nonce handling. The client must protect its private key. The article distinguishes OAuth binding from browser-session protection and says core consumer OAuth does not provide RFC 8693 token exchange. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-announcing-dpop-support-for-google-oauth-securing-refresh-tokens.md)

### Explicit relationships

Refresh-token replay resistance depends-on proof-key custody and valid proofs; bearer access tokens retain separate exposure. DPoP complements the earlier delegation standards discussion.

### Decision and quality notes

First-party announcement, not a tested identity integration. Broader multi-hop/STS delegation suggestions need service-specific verification; no blanket Google token-exchange or sender-binding guarantee is inferred. No key material or credential examples are copied. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk clients support Google refresh-token DPoP, protected key lifecycle, nonce/clock recovery, and separate bearer-access-token controls? See [[indexes/gaps]].


## 2026-10-17: OIDC federation pins environment identity and refresh semantics

### Typed entities

project: Pulumi ESC; project: Anthropic; concept: OIDC audience; concept: immutable subject; concept: identity-token exchange; concept: refresh lifecycle.

### Claims and evidence

- Pulumi describes fn::open::oidc minting v2 tokens for a chosen audience on environment open, with one-minute to one-hour duration and a one-hour default. The shared v2 issuer requires a trust policy matching the environment's immutable organization/environment-ID subject as well as issuer and audience. Imports retain the declaring environment's subject and require its open permission. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-pulumi-esc-now-issues-oidc-tokens-for-any-service.md)
- The Anthropic example treats each identity token as single-use for exchange; a long-running process needs a newly minted identity token before refreshing the resulting access credential. Existing cloud-login providers retain a different issuer. Token issuance is recorded in the organization audit log. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-pulumi-esc-now-issues-oidc-tokens-for-any-service.md)

### Explicit relationships

Federation depends-on signature, issuer, audience, and subject validation; long-running access depends-on fresh exchange inputs and downstream credential lifetime. See [[azure-agent-automation-and-identity]].

### Decision and quality notes

Vendor integration description, not a tested federation setup. Short expiry reduces exposure duration but does not enforce least privilege by itself, prevent exfiltration, or define the exchanged credential's permissions. No live tokens or example identity values are copied. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which HoneyDrunk federation tests reject wrong subjects/audiences, enforce imported-environment permissions, and refresh long-running jobs without reusing identity tokens? See [[indexes/gaps]].


## 2026-10-23: OAuth consent and token theft require flow-specific authorization controls

### Typed entities

project: OAuth; project: Unit 42; concept: consent phishing; concept: device authorization; concept: callback binding; concept: refresh-token revocation; concept: connector isolation.

### Claims and evidence

- Unit 42 distinguishes token/account hijacking, malicious scoped consent, and abusive OAuth redirection. Legitimate sign-in and MFA do not by themselves prove the user authorized the intended client, connector, session, or downstream scope. Device and code flows have different binding and social-engineering risks. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-the-current-landscape-of-oauth-attacks.md)
- The analysis recommends inventorying verified client/callback identities, limiting scopes, reviewing third-party consent, checking initiating-session/user and tenant/connector bindings, and auditing grants/revocation. Long-lived refresh access can outlast password changes in some deployments; actual expiry, sender binding, conditional access, and provider revocation behavior remain flow/configuration-specific. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-the-current-landscape-of-oauth-attacks.md)

### Explicit relationships

OAuth authority depends-on validated flow/session/tenant binding and granted scope; containment depends-on token lifetime, sender constraints, and revocation. See [[ai-coding-agent-security]] and [[mcp-tool-governance-and-app-surfaces]].

### Decision and quality notes

Threat-research synthesis, not an OAuth specification or proof that every token defeats MFA, password reset, conditional access, or network restrictions. Its universal wording is narrowed to the described bearer-token and consent scenarios; the earlier Google refresh-token DPoP record remains distinct. Exploit URLs, victim examples, campaign identifiers, and personal data were omitted. No consent policy or registered application was changed. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which OAuth integrations prove initiating-user/session binding, exact callbacks, client/tenant/connector isolation, narrow grants, sender-constrained token behavior, and provider-specific revocation after compromise? See [[indexes/gaps]].


## 2026-10-25: Approved credential autofill and authenticated session authority are distinct

### Typed entities

person: John Torrey; project: 1Password for Agents; concept: credential autofill; concept: sign-in approval; concept: integration availability; concept: authenticated session.

### Claims and evidence

- The October 22 announcement describes agents requesting a selected vault login and the user approving destination-site autofill, keeping passwords and one-time codes outside the model’s credential-handling path. It says safeguards differ by integration; this is the vendor’s design claim, not independently verified browser isolation. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-introducing-1password-for-agents.md)
- Availability is explicitly staged: some partner integrations are rolling out while others, including the named OpenAI and Anthropic integrations, are coming soon. The capture states Individual/Family accounts on the .com service are supported at no additional cost, with .eu and .ca unsupported at that time. These are dated announcement terms, not live availability or pricing advice. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-introducing-1password-for-agents.md)

### Explicit relationships

1Password autofill uses selected-login approval; post-login action authority depends-on the authenticated session and destination permissions. Secret invisibility does not supersede task scope, consent, or audit requirements. See [[ai-coding-agent-security]].

### Decision and quality notes

Vendor announcement with partner-specific rollout statements. Verify destination binding, model-visible DOM/screenshots, OTP handling, disconnect behavior, and already-created sessions before reliance. Disconnecting a vault integration is not proof that destination sessions or downstream grants are revoked. No vault, login, integration, or account setting was accessed. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which supported credential integration verifies destination binding, model-visible data, OTP isolation, task-scoped session actions, and disconnect versus destination-session revocation? See [[indexes/gaps]].

## 2026-11-09: Trusted Agent Delegation separates operator identity from user accountability

### Typed entities

project: Cloudflare; project: Trusted Agent Delegation; concept: Web Bot Auth; concept: MOLE; concept: graduated identity disclosure; file: raw/2026-11-08-rss-agents-aren-t-humans-but-they-kinda-are.md.

### Source-backed claims

- Cloudflare's November 5 paper announces the Trusted Agent Delegation coalition for remotely hosted agents. It distinguishes operator/agent, represented user and destination site; its initial focus excludes local/on-device agents. Web Bot Auth signs agent requests but does not alone prove user delegation or resolve chains of intermediaries. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-agents-aren-t-humans-but-they-kinda-are.md)
- The paper proposes context-dependent disclosure from anonymous access through session, account and unique identity, alongside claims and machine-readable action policies. Privacy-preserving reputation and account attribution are distinct mechanisms. These are standards/design directions rather than one completed interoperable delegation protocol. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-agents-aren-t-humans-but-they-kinda-are.md)
- The capture reports a Personal Assistants traffic category and per-agent access policies; Account Abuse Protection user attribution is early access. Its login/signup hashed-user controls address shared-agent abuse at account level, not every subsequent action or legal responsibility. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-agents-aren-t-humans-but-they-kinda-are.md)

### Explicit relationships

Agent access depends-on task authority, operator identity, necessary user attribution and destination policy; WBA uses request signatures, while OAuth/MOLE address other trust functions. See [[ai-coding-agent-security]].

### Decision and quality notes

First-party policy/product snapshot. Verify actual protocol chains, eligibility, revocation and destination enforcement before adoption. Preserve data minimization; no new identity collection is authorized. Contact/dashboard details and unnecessary identities are omitted. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which hosted-agent flow proves operator identity, scoped user delegation, multi-hop attribution, revocation and privacy-preserving abuse controls without assuming a WBA signature proves user authorization? See [[indexes/gaps]].


## 2026-11-14: Mailbox containment must distinguish clients, protocols and token lifetime

### Typed entities

project: Microsoft Entra; project: Exchange Online; library: Microsoft Graph; concept: session revocation; concept: critical-event evaluation; decision: incident containment verification.
file: raw/2026-11-14-rss-how-attackers-keep-reading-mail-after-m365-session-revocation.md.

### Claims and evidence

- Eye Security reports that tested Outlook clients and IMAP lose mail access promptly after revocation/reset, while existing Graph, EWS and ActiveSync access tokens can retain mailbox access until expiry. The account reports prompt mailbox denial while an account is disabled and renewed acceptance of an unexpired token if re-enabled. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-how-attackers-keep-reading-mail-after-m365-session-revocation.md)
- The same account says some non-mail Graph endpoints can still respond while the account is disabled. Its proposed 90-minute disabling interval is tied to its reported access-token window, not a universal maximum or a guarantee of blocking every resource/protocol. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-how-attackers-keep-reading-mail-after-m365-session-revocation.md)

### Source interpretation resolution

Prior framing retained: Disabling the account is the only full block of all access.

superseded-by: [qualified interpretation](#resolution-2026-11-14-ai-agent-identity-and-workload-auth); timestamp: 2026-11-14T09:06:22-05:00; reason: The article's explicit Graph endpoint caveat contradicts the universal wording.

<a id="resolution-2026-11-14-ai-agent-identity-and-workload-auth"></a>

Selected interpretation: The reported immediate block concerns tested mailbox access; the source itself reports remaining non-mail Graph access.

### Explicit relationships

Containment depends-on resource/protocol enforcement and token lifetime; refresh-token revocation does not itself prove every access token is rejected. See [[cloud-security-monitoring-and-siem]] and [[ai-coding-agent-security]].

### Decision and quality notes

Single security-research account without reproduced token/client/tenant configuration or timestamps. Its broad CAE prevalence and universal lifetime claims are not adopted. Determine actual resource, token and policy behavior from authoritative documentation and authorized tests before using it as an incident runbook. No account was disabled, token tested or mail accessed. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which authorized client/protocol/resource matrix verifies post-revocation and post-reset access, disabled-account behavior, re-enable timing and actual token expiry under the tenant's CAE policies? See [[indexes/gaps]].


## 2026-11-19: Approved autofill separates credential delivery from later actions

### Typed entities

project: 1Password for Agents; concept: integration key; concept: sign-in approval; concept: destination matching; concept: authenticated session; file: raw/2026-11-16-rss-how-1password-for-agents-preserves-security-and-privacy.md.

### Claims and evidence

- 1Password describes encrypted connection keys, an integration key held by the agent developer and user-approved delivery of a selected login to its browser extension. Matching-page fill/submit, clearing failed fills and disconnect revocation are vendor-stated controls. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-how-1password-for-agents-preserves-security-and-privacy.md)
- Its guarantees cover credential storage, approval, delivery and fill. The agent developer holds connection authorization material and controls the receiving environment; subsequent actions depend on integration safeguards and destination-session permissions. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-how-1password-for-agents-preserves-security-and-privacy.md)

### Explicit relationships

Approved sign-in uses matched autofill; later authority depends-on session permissions. See [[ai-coding-agent-security]] and [[mcp-tool-governance-and-app-surfaces]].

### Decision and quality notes

First-party security-model description, not verified browser isolation. The earlier October availability snapshot remains dated; this security article does not refresh all region/plan/integration availability. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which integration-specific test verifies matching-page fill, failed-submit clearing, approval scope, disconnect revocation and post-login action boundaries? See [[indexes/gaps]].


## 2026-11-19: Consolidation of externally brokered credentials

### Typed entities and relationships

project: Docker Sandboxes; project: Agent Substrate; project: Anthropic; concept: credential proxy; decision: separate raw secrets from permitted actions. Brokered execution uses an external credential holder and depends-on destination/action policy.

### Reinforced claim

Docker, Solo.io and Anthropic independently describe a proxy/gateway holding supported upstream credentials outside the agent environment and adding them to outgoing calls. Together they strengthen this architectural pattern, while browser autofill and Shopify's readable test-shop credentials have different boundaries. Secret separation does not prove that every permitted authenticated action is safe. confidence: 3 sources, last-confirmed 2026-11-19 (archived design descriptions reviewed; no live validation). [source](../raw/2026-11-16-rss-give-sandboxed-agents-live-web-access-with-the-firecrawl-kit-for-docke.md) [source](../raw/2026-11-17-rss-agent-substrate-in-production-announcing-kagent-1-0.md) [source](../raw/2026-11-17-rss-building-always-on-agents.md)

### Quality notes

Three originating organizations, not three independent implementation audits. Strengthened qualitative design support only; no common protocol, measured containment or HoneyDrunk deployment is established. See [[ai-agent-harnesses]] and [[ai-coding-agent-security]].


## 2026-11-25: Object authorization needs action, tenant and authoritative relationships

### Typed entities

project: Microsoft Entra ID; concept: object-level authorization; concept: policy enforcement point; concept: relationship service; concept: workload grant. file: raw/2026-11-24-rss-who-can-see-this-record-designing-reusable-access-control-lists-for-az.md.

### Claims and evidence

- The Azure-oriented design separates gateway token validation from service-side authorization of each object/action. A small enforcement library obtains subject and tenant from validated server identity, bulk-checks every requested resource with all-of semantics and fails closed on missing context or evaluator failure. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-who-can-see-this-record-designing-reusable-access-control-lists-for-az.md)
- Delegated OBO tokens and app-only workload identities are distinct modes. Narrow owned service grants are evaluated decisions, not header-based skips; explicit justified endpoint exemptions and NotApplied telemetry expose missing checks. A denial and evaluator error both stop access but have different operational meanings. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-who-can-see-this-record-designing-reusable-access-control-lists-for-az.md)

### Explicit relationships

Object access depends-on authoritative relationships and trusted subject/tenant/action context; coverage uses endpoint inventory and decision telemetry. See [[azure-agent-automation-and-identity]] and [[api-testing-and-verification]].

### Decision and quality notes

Reference design rather than audited implementation. No shared authorization library or schema created. Batch bounds, revocation/caching and time-of-check races still require an implementation-specific contract; example identities/resources omitted. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which object-authorization contract suite covers cross-tenant IDs, mixed batches, token substitution, workload/OBO separation, evaluator outage, cache revocation and missing endpoint decisions? See [[indexes/gaps]].


## 2026-11-25: OAuth operational lessons treat rotating refresh tokens as durable state

### Typed entities

project: Nango; concept: refresh-token rotation; concept: per-connection lock; concept: provider expiry policy; concept: semantic auth error. file: raw/2026-11-25-rss-what-we-learned-operating-auth-for-1-000-apis.md.

### Claims and evidence

- Nango recounts losing newly rotated tokens when a persistence bug discarded refresh responses, making some connections irrecoverable without user consent. It now prioritizes token persistence, serializes per-connection refreshes and uses provider-specific expiration buffers; duplicate or stale refreshes can have irreversible effects depending on the provider. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-what-we-learned-operating-auth-for-1-000-apis.md)
- The account describes optional/missing expiry fields, separate introspection, changing revocation policies and HTTP-200 responses containing errors or empty unauthorized data. Provider adapters and credential-health tests need semantic checks rather than assuming interchangeable OAuth behavior or success from status alone. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-what-we-learned-operating-auth-for-1-000-apis.md)

### Explicit relationships

OAuth continuity depends-on durable rotated-token writes, serialized refresh and provider-specific policy; error detection uses semantic response validation. See [[distributed-systems-patterns]] and [[api-testing-and-verification]].

### Decision and quality notes

Provider-operator retrospective dated August 6, newly captured November 25; not a current provider matrix. Registry/API counts use differing snapshots and are not pooled. No credentials or operational connection identities copied, requested or tested. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which synthetic rotating-token adapter tests verify atomic persistence, refresh locking, lost-response recovery, provider expiry buffers and HTTP-200 error/empty-data handling? See [[indexes/gaps]].

## Checking a delegated read after cancellation

In InfoQ’s keynote account, each service authorizes its own worker for a named investigation. A child grant can narrow access. Checking a still-valid signature alone can allow a read after the requester cancels the investigation. A worker that checks the parent grant can reject it immediately. The rollout check starts from the service inventory so inaccessible services stay visible as unknowns. A separate release check compares commit IDs, since counts can match even when revisions differ.

Entities: delegated grant and service inventory (concepts), release approval (decision).

Trace one read back to its request, cancel the parent and retry before the child expires. For an action tied to a revision, change the revision and verify that the old authorization fails. These are proposed checks from a talk, with no measured revocation delay.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-infoq-agent-identity-authorization.md)

### What to verify before a tool acts

Three sources reinforce a review question. Which component can stop the next action if the request falls outside its scope? The keynote places that decision with the service, GitHub checks the workflow before issuing an installation token, and n8n can stop a tool call when a check fails. Test each boundary separately. Only the keynote example addresses cancellation of an existing parent grant.

confidence: 3 sources, last-confirmed 2026-12-19 (shared design principle). [Service grants](../raw/2026-12-19-rss-infoq-agent-identity-authorization.md), [workflow federation](../raw/2026-12-19-rss-github-apps-actions-workload-federation.md) and [tool checks](../raw/2026-12-19-rss-n8n-agent-guardrails.md). See [[github-copilot-and-app-token-changes#When an Actions workflow can use App federation]] and [[mcp-tool-governance-and-app-surfaces#Checking which n8n messages a rule covers]].

## Reconstructing an approval after a denial

The CNCF demonstration uses SPIRE to attest the agent workload. A policy service records an over-limit refusal. A later approval has its own trace, joined by a span link and claim identifier. The demo authenticates the reviewer application while the person’s name comes from a form.

Entities: SPIRE (project), OpenTelemetry (project), reviewer attribution (concept).

Record the verified approver and policy version at decision time. Reconcile denials, approvals and completed transactions after simulated export loss. The demo omitted record-level authorization and Kubernetes audit policy. Its default network plugin silently dropped denied egress. Even recording every trace cannot prevent export loss. See [[opentelemetry-genai-observability-and-ecosystem]].

confidence: 1 source, last-confirmed 2026-12-20 (demonstration). [Source](../raw/2026-12-20-web-cncf-agent-authorization-evidence.md)

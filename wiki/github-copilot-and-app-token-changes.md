# GitHub Copilot and App Token Changes

## Decision-useful summary
Two GitHub platform changes affect automation cost and compatibility: GitHub App installation tokens are moving to a longer `ghs_APPID_JWT` format, and Copilot code review starts consuming GitHub Actions minutes on June 1, 2026 in addition to AI Credits. Copilot cloud agent startup also improved through Actions custom images. [sources: raw/2026-05-03-rss-github-app-installation-token-format.md; raw/2026-05-03-rss-github-copilot-code-review-actions-minutes.md; raw/2026-05-03-rss-github-copilot-cloud-agent-custom-images.md]

## Claims
- Starting April 27, 2026, GitHub began staged rollout of a new stateless GitHub App installation-token format; new `ghs_` tokens become `ghs_APPID_JWT`, grow to roughly 520 characters, and vary in length. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-github-app-installation-token-format.md]
  - superseded-by: [[github-copilot-and-app-token-changes#2026-10-03: Stateless installation tokens are fully rolled out; override header expires]], 2026-10-03T10:12:52-04:00. Reason: October 2 official completion notice supersedes staged-rollout operational posture; historical start date, variable length, and opacity remain valid. [completion notice](../raw/2026-10-03-rss-stateless-github-app-installation-tokens-rolled-out.md).
- GitHub warns that apps relying on installation tokens being exactly 40 characters long may break under the new format. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-github-app-installation-token-format.md]
- Starting June 1, 2026, GitHub Copilot code review will be billed as AI Credits and will also consume GitHub Actions minutes from the user's existing plan. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-github-copilot-code-review-actions-minutes.md]
- Copilot code review uses an agentic tool-calling architecture that runs on GitHub Actions runners, including GitHub-hosted, self-hosted, and larger runners. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-github-copilot-code-review-actions-minutes.md]
- Copilot cloud agent startup became over 20% faster by using optimized runner environments built with GitHub Actions custom images; this builds on a prior reported 50% startup improvement in March 2026. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-github-copilot-cloud-agent-custom-images.md]

## Typed entities
- platform: GitHub
- product: GitHub Copilot code review
- product: Copilot cloud agent
- token type: GitHub App installation token
- token prefix: `ghs_`
- billing unit: GitHub Actions minutes
- billing unit: AI Credits
- date/decision: 2026-06-01 Copilot code review Actions-minute billing begins
- file: raw/2026-05-03-rss-github-app-installation-token-format.md
- file: raw/2026-05-03-rss-github-copilot-code-review-actions-minutes.md
- file: raw/2026-05-03-rss-github-copilot-cloud-agent-custom-images.md

## Explicit relationships
- GitHub App installation-token format supersedes prior fixed-length-token assumptions.
- GitHub Copilot code review depends-on GitHub Actions runners for agentic repository-context work.
- Copilot code review uses AI Credits and GitHub Actions minutes for billing after 2026-06-01.
- Copilot cloud agent uses GitHub Actions custom images to reduce startup latency.

## HoneyDrunk implications
- Audit any token validators, DB column sizes, regexes, log redactors, or secret scanners that assume `ghs_` tokens are 40 characters.
- Treat Copilot code review as a CI cost center after 2026-06-01; cap usage or route reviews onto appropriate runners if cost matters.

## Confidence and quality notes
- Quality posture: decision-usable; all operational dates are cited.
- Supersession: older fixed-length `ghs_` token assumptions are superseded by the 2026 format rollout.
- Privacy filter: no real tokens or secrets copied.

## 2026-05-30 compile additions

### Claims
- Microsoft/.NET Blog guidance frames GitHub Copilot for .NET as a set of surfaces with different fit: inline completions for repetitive C# work, chat for reasoning/planning/explanation, Visual Studio Test Agent for solution-local testing, Copilot CLI for terminal build/test loops, and cloud coding agent for bounded background changes. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-doing-more-with-github-copilot-as-a-net-developer.md]
- The source says agentic Copilot tasks should be multi-step, bounded, reviewable, and paired with constraints such as preserving public APIs, following existing test style, limiting scope, and rerunning relevant tests. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-doing-more-with-github-copilot-as-a-net-developer.md]

### Typed entities
- product: GitHub Copilot
- feature: inline completions
- feature: Copilot Chat
- feature: Visual Studio Test Agent
- feature: Copilot CLI
- feature: cloud coding agent
- language/runtime: .NET / C#

### Explicit relationships
- Copilot cloud coding agent depends-on GitHub Actions runner capacity and cost, as tracked in this page's billing claims.
- Agentic Copilot use complements, not replaces, PR-style diff review and test verification.

### HoneyDrunk implications
- Treat Copilot agent tasks as CI-costing work units after 2026-06-01 when code review Actions-minute billing begins; scope and verify them like other runner-consuming automation.

## 2026-06-01 compile additions

### Claims
- dotnet/runtime's CCA experience reinforces that Copilot cloud coding agent PRs are human-initiated and should be treated as reviewed drafts, not autonomous commits: every CCA PR in the report was explicitly requested by a maintainer. confidence: 1 Microsoft/.NET source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ten-months-with-copilot-coding-agent-in-dotnet-runtime.md]
- The report notes CCA PRs may overproduce tests and require review pruning, especially when "comprehensive" is underspecified or when tests could encode existing incorrect behavior. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ten-months-with-copilot-coding-agent-in-dotnet-runtime.md]

### Typed entities
- product: GitHub Copilot Coding Agent
- repository: dotnet/runtime
- concept: human-requested PR
- concept: AI-generated test review

### Explicit relationships
- Copilot cloud agent output depends-on human PR review before merge.
- Test-generation assistance complements coverage work but does not supersede human judgment about behavior under test.

### HoneyDrunk implications
- Keep Copilot agent usage under PR-review discipline, especially after code review and agent runs consume Actions minutes.
- Prompt generated-test tasks with expected behavior and bug hypotheses, not only "add comprehensive tests."

## 2026-06-02 compile additions

### Claims
- GitHub Copilot usage metrics API now assigns engaged users to AI adoption phases over a rolling 28-day window using a new user-level `ai_adoption_phase` field and enterprise/organization `totals_by_ai_adoption_phase` grouping. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-copilot-usage-metrics-api-adds-cohorts-for-ai-adoptio.md]
- GitHub's v1 adoption phases are Phase 0 no cohort, Phase 1 code first, Phase 2 agent first, and Phase 3 multi-agent; phase assignment requires use of matching Copilot surfaces on at least two days in the last 28 days. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-copilot-usage-metrics-api-adds-cohorts-for-ai-adoptio.md]
- As of 2026-06-01, usage-based billing is active for all Copilot plans, Copilot code review consumes GitHub Actions minutes in addition to AI Credits, organization admins can configure a default runner for Copilot code review, and user-level budgets are generally available for organizations and enterprises. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-updates-to-github-copilot-billing-and-plans.md]
- Copilot Max is available as an upgrade for existing Student, Pro, and Pro+ subscribers, while new user sign-ups for Student, Pro, Pro+, and Max remained paused at publication time. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-updates-to-github-copilot-billing-and-plans.md]

### Typed entities
- API field: `ai_adoption_phase`
- API field: `totals_by_ai_adoption_phase`
- cohort: Phase 0 no cohort
- cohort: Phase 1 code first
- cohort: Phase 2 agent first
- cohort: Phase 3 multi-agent
- billing unit: GitHub AI Credits
- billing unit: GitHub Actions minutes
- control: default Actions runner for Copilot code review
- control: user-level budget
- plan: Copilot Max

### Explicit relationships
- Copilot usage metrics use adoption cohorts to relate product-surface usage to AI rollout maturity.
- User-level budgets constrain Copilot AI Credit consumption at the organization/enterprise level.
- Default Copilot code-review runners route code-review work onto an organization-chosen Actions runner instead of requiring per-repository configuration.
- Copilot code review now depends-on both AI Credit and Actions-minute governance.

### HoneyDrunk implications
- If HoneyDrunk uses GitHub Copilot broadly, report adoption by cohort rather than active-user count alone; multi-agent use should trigger stronger cost and review policy.
- Configure a default runner and user budgets before turning on Copilot code review widely, because billing is active as of 2026-06-01.

## 2026-06-03 compile additions

### Claims
- GitHub Copilot app is in technical preview for Copilot Pro, Pro+, Business, and Enterprise users as an agent-native desktop control center with a My Work view spanning active sessions, issues, pull requests, and automations. confidence: 1 GitHub product source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-github-blog-github-copilot-app-the-agent-native-desktop-experience.md]
- GitHub says each Copilot app session runs in its own git worktree, helping parallel agent sessions isolate branches and changes without manual worktree setup/cleanup. confidence: 1 GitHub product source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-github-blog-github-copilot-app-the-agent-native-desktop-experience.md]
- GitHub Agent Merge can monitor CI, required reviewers, failing checks, review feedback, and merge conditions while the user decides how much automation is enabled and what ships. confidence: 1 GitHub product source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-github-blog-github-copilot-app-the-agent-native-desktop-experience.md]
- GitHub announced local and cloud sandboxes for Copilot: local sandboxes run isolated on the developer machine with centrally configurable filesystem/network/system restrictions, while cloud sandboxes are ephemeral isolated Linux environments with organization policy. confidence: 1 GitHub product source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-github-blog-github-copilot-app-the-agent-native-desktop-experience.md]
- Microsoft announced MAI-Code-1-Flash, a Microsoft-built coding model rolling out to GitHub Copilot individual users in VS Code's model picker and auto picker; Microsoft claims it was trained for Copilot production harnesses and can solve some tasks with fewer solution tokens than Claude Haiku 4.5 in their benchmark setup. confidence: 1 Microsoft AI product source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-microsoft-ai-introducing-mai-code-1-flash.md]

### Typed entities
- product: GitHub Copilot app
- feature: My Work
- feature: Agent Merge
- feature: canvas
- feature: local sandbox
- feature: cloud sandbox
- feature: Copilot SDK
- feature: Copilot CLI `/every`
- feature: Memory++ / `/chronicle`
- model: MAI-Code-1-Flash
- comparison model: Claude Haiku 4.5
- benchmark: SWE-Bench Verified
- benchmark: SWE-Bench Pro
- benchmark: Terminal Bench 2

### Explicit relationships
- Copilot app uses git worktrees to isolate parallel agent sessions.
- Agent Merge depends-on CI/reviewer/branch-policy state and should remain subordinate to explicit human shipping policy.
- Local/cloud sandboxes complement Copilot code review and agent sessions by reducing direct host or production exposure.
- MAI-Code-1-Flash depends-on Copilot harness training/evaluation; benchmark results are harness-specific and do not supersede HoneyDrunk task evals.

### HoneyDrunk implications
- If adopting Copilot app, set policy for local/cloud sandbox defaults, allowed repositories, network access, merge automation, and when Agent Merge may act versus only report.
- Treat MAI-Code-1-Flash as a candidate for lower-cost routine Copilot tasks, but run HoneyDrunk-specific comparisons before changing model-routing defaults.
- Worktree-based session isolation is useful but not sufficient: still review generated workflows, hooks, package scripts, and CI changes before host or production execution.

### Quality notes
- GitHub and Microsoft claims are product-launch claims. Features are preview/rollout-dependent and should be verified in the actual HoneyDrunk Copilot plan before workflow changes.

## 2026-06-05 compile additions

### Claims
- GitHub Copilot cloud agent tasks can now be started and tracked through the Agent tasks REST API for Copilot Pro, Pro+, and Max users in public preview, with authentication by classic/fine-grained personal access tokens or OAuth tokens. confidence: 1 GitHub changelog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-agent-tasks-rest-api-now-available-for-copilot-pro-pro-and-max.md]
- The Agent tasks REST API is positioned for custom automation such as repository-wide migrations, internal developer-portal repository setup, and recurring release preparation. confidence: 1 GitHub changelog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-agent-tasks-rest-api-now-available-for-copilot-pro-pro-and-max.md]
- Copilot cloud agent automations can run on schedules or repository events and can triage issues, attempt nightly failing-test fixes, or prepare weekly release-note pull requests without manual launch. confidence: 1 GitHub changelog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-schedule-and-automate-tasks-with-copilot-cloud-agent.md]
- Copilot automations are scoped to a single repository and can be configured with a prompt, trigger, tool allowlist, model, and billing attribution to the creating user at standard usage-based rates. confidence: 1 GitHub changelog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-schedule-and-automate-tasks-with-copilot-cloud-agent.md]
- GitHub's separate sandbox changelog says Copilot can run shell command execution inside local sandboxes with filesystem/network/system restrictions and ephemeral cloud Linux sandboxes that inherit organization Copilot cloud-agent policy. confidence: 1 GitHub changelog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-cloud-and-local-sandboxes-for-github-copilot-now-in-public-preview.md]

### Typed entities
- API: GitHub Agent tasks REST API
- product: Copilot cloud agent
- feature: Copilot automations
- feature: local sandbox
- feature: cloud sandbox
- control: tool allowlist
- auth: personal access token
- auth: OAuth token
- billing: usage-based Copilot token usage
- technology: Microsoft MXC

### Explicit relationships
- Agent tasks REST API uses Copilot cloud agent as an automation target for background repository work.
- Copilot automations depend-on repository-scoped prompts, triggers, tools, and model selection.
- Copilot automations use usage-based billing attributed to the automation creator.
- Local sandboxes constrain Copilot-initiated shell execution; cloud sandboxes isolate Copilot sessions in GitHub-hosted ephemeral Linux environments.

### HoneyDrunk implications
- Treat Copilot cloud-agent automations as CI-adjacent scheduled actors: define repository scope, tool allowlist, spend owner, branch/PR behavior, and review requirements before enabling.
- Do not fan out agent tasks across many repositories without budget limits, progress tracking, and a rollback plan.
- Prefer sandboxed Copilot execution where available, but keep host-executed artifacts, workflow changes, package scripts, and generated tests under normal PR review.

### Quality notes
- GitHub features are public preview/rollout-dependent. Verify availability, pricing, token scopes, and org policy controls in the actual HoneyDrunk GitHub plan before operational use.

## 2026-06-07 compile additions

### Claims
- GitHub's "Fix with Copilot" button on failing Actions workflow run logs is now available to Copilot Pro, Pro+, and Max subscribers; it starts a Copilot cloud-agent session that investigates the failure, pushes a fix to the branch, and tags the user for review. confidence: 1 GitHub changelog source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-fix-with-copilot-for-failing-actions-now-in-pro-pro-and-max.md]
- Enterprise-managed plugins in VS Code public preview extend prior Copilot CLI enterprise plugin management, allowing enterprise administrators to configure and distribute plugins, hooks, MCP configurations, and auto-installed plugins across VS Code and Copilot CLI clients. confidence: 1 GitHub changelog source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-enterprise-managed-plugins-in-vs-code-in-public-preview.md]

### Typed entities
- feature: Fix with Copilot
- product: Copilot cloud agent
- surface: GitHub Actions workflow run logs
- product: enterprise-managed plugins
- editor: Visual Studio Code
- product: Copilot CLI
- config file: `.github-private/.github/copilot/settings.json`

### Explicit relationships
- Fix with Copilot uses Copilot cloud agent to turn failing CI logs into a branch update for human review.
- Enterprise-managed plugins use centralized Copilot client settings to standardize plugin/hook/MCP configuration across developer clients.
- Fix with Copilot complements, but does not supersede, branch protection, PR review, and test verification.

### HoneyDrunk implications
- Allow Fix with Copilot only for bounded CI failures where branch push behavior, billing owner, review requirement, and allowed tools are understood.
- Treat enterprise-managed plugins as org-level execution policy; auto-installing a plugin should require provenance and hook/MCP review.

### Quality notes
- Both GitHub features are plan/preview dependent. Verify availability, billing, branch permissions, and enterprise policy controls before enabling in HoneyDrunk repos.

## 2026-08-16 compile additions: Agent Plugins GA and Copilot weekly workflow updates

### Source-backed claims
- GitHub says Agent Plugins 1.0 support is generally available in VS Code, Copilot CLI, the GitHub Copilot SDK, and the GitHub Copilot app on all Copilot plans. Source: `raw/2026-08-16-web-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 GitHub changelog source, last-confirmed 2026-08-16.
- GitHub says Copilot Business and Enterprise customers can govern plugins across supported clients with managed settings, including `enabledPlugins`, `extraKnownMarketplaces`, `strictKnownMarketplaces`, team overrides, and MCP allowlists by URL, command, or name. Source: `raw/2026-08-16-web-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app.md`. confidence: 1 source, last-confirmed 2026-08-16.
- GitHub's August 10 weekly release says Kimi K3 is rolling out to Copilot plans and MAI-Code-1.1-Flash is rolling out with native image understanding and improvements in coding quality, instruction following, tool use, and performance. Source: `raw/2026-08-16-web-github-copilot-weekly-releases-august-10.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-08-16.
- The same weekly release adds Copilot app plugin version/update management and side chats for agent questions; Copilot CLI adds `/tasks`, command/prompt queueing during active turns, headless `--plan` plus `--mode autopilot`, `/rewind`, and context-preserving `/app`; JetBrains adds Copilot memory and Ollama BYOK support. Source: `raw/2026-08-16-web-github-copilot-weekly-releases-august-10.md`; page: [[ai-agent-harnesses]]. confidence: 1 source, last-confirmed 2026-08-16.

### Typed entities
- specification: Agent Plugins 1.0
- product: GitHub Copilot SDK
- product: GitHub Copilot app
- product: Copilot CLI
- model: Kimi K3
- model: MAI-Code-1.1-Flash
- command: `/tasks`
- command: `/rewind`
- command: `/app`
- feature: Copilot memory for JetBrains
- provider: Ollama BYOK

### Explicit relationships
- Agent Plugins portability depends-on host-side managed settings and MCP allowlists for enterprise governance.
- Copilot CLI task queues and autopilot mode increase agent throughput but depend-on review, command policy, and rollback semantics.
- BYOK/local-model support complements Copilot model choice but does not supersede task-specific evals or data policy checks.

### HoneyDrunk implications
- If HoneyDrunk uses Copilot plugins, manage plugin and MCP allowlists together so a package install does not silently expand tool execution.
- Treat new Copilot models as routing candidates only after HoneyDrunk task evals, especially for image-understanding or local-Ollama workflows.
- Define when `/rewind` is acceptable versus git-based rollback, and preserve reviewable diff state for any queued/autopilot work.

### Quality notes
- GitHub changelog sources are authoritative for rollout intent but plan/tenant availability can vary. Verify features in the actual HoneyDrunk Copilot environment before policy changes.

## 2026-06-08 compile additions

### Claims
- GitHub Copilot CLI now has generally available rubber duck and voice-input features, while prompt scheduling with `/every` and `/after` and a redesigned terminal interface are available through `/experimental`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-copilot-cli-improved-ui-rubber-duck-prompt-scheduling-and-voice-input.md]
- Copilot CLI voice input runs local speech-to-text so recorded audio stays on the user's machine; the CLI downloads a runtime/model on first enablement. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-copilot-cli-improved-ui-rubber-duck-prompt-scheduling-and-voice-input.md]
- GitHub Copilot SDK is generally available with stable APIs across Node.js/TypeScript, Python, Go, .NET, Rust, and Java, exposing planning, tool invocation, file edits, streaming, multi-turn sessions, custom tools, MCP, hooks, cloud/remote sessions, and OpenTelemetry tracing. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-copilot-sdk-is-now-generally-available.md]
- The Copilot app technical preview is now available to existing Copilot Pro, Pro+, Business, and Enterprise customers; the release adds canvases, cloud sessions, cloud automations, CLI session visibility in My Work, agentic browsing, voice conversations, rubber duck, and `/chronicle` session querying. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-expanded-technical-preview-availability-for-the-github-copilot-app.md]
- GitHub positions canvases as shared structured work surfaces where users inspect/edit/approve state, agents read and update that state, and the app enforces allowed actions against the underlying artifact or runtime. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-expanded-technical-preview-availability-for-the-github-copilot-app.md]
- VS Code's May 2026 Copilot releases brought the Agents window to Stable preview, added remote agents over SSH or Dev Tunnels, continued Agent Host Protocol work, synced chat sessions to GitHub account history, expanded BYOK to air-gapped environments, and added token/effort/utility-model controls. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-github-copilot-in-visual-studio-code-may-releases.md]
- VS Code terminal-agent updates include expanded terminal output compression, experimental command risk assessments, keeping sensitive prompts in the terminal instead of model context, clearer background-command UX, and the `VSCODE_AGENT` environment variable for agent-aware CLIs. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-github-copilot-in-visual-studio-code-may-releases.md]
- Copilot code review public previews add repository skills/MCP support and a Medium analysis tier that uses a higher-reasoning model for complex/security-sensitive/cross-service pull requests at higher AI Credit cost. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-shape-copilot-code-review-around-your-team.md]

### Typed entities
- product: GitHub Copilot CLI
- feature: rubber duck
- feature: voice input
- feature: `/every`
- feature: `/after`
- feature: experimental terminal interface
- SDK: GitHub Copilot SDK
- language/runtime: Node.js / TypeScript
- language/runtime: Python
- language/runtime: Go
- language/runtime: .NET
- language/runtime: Rust
- language/runtime: Java
- product: GitHub Copilot app
- feature: canvas
- feature: cloud automation
- feature: agentic browsing
- command: `/chronicle`
- product: VS Code Agents window
- protocol: Agent Host Protocol / AHP
- feature: air-gapped BYOK
- environment variable: `VSCODE_AGENT`
- feature: Copilot code review Medium tier
- directory: `.github/skills`
- file: `SKILL.md`

### Explicit relationships
- Copilot CLI scheduling uses `/every` and `/after` to run prompts or skills inside the current session.
- Copilot SDK uses MCP, hooks, custom tools, cloud sessions, and OpenTelemetry to expose Copilot's agent runtime to external applications.
- Copilot app canvases complement chat by making agent state inspectable and editable as a structured artifact.
- VS Code remote agents depend-on SSH or Dev Tunnels so sessions can continue when the client disconnects.
- Sensitive terminal prompts contradict model-context ingestion and should stay in terminal-controlled input paths.
- Copilot code review uses repository skills and MCP servers to bring organization context into review.
- Copilot code review Medium tier depends-on higher AI Credit spend and should be routed to repositories where deeper analysis is worth the cost.

### HoneyDrunk implications
- Treat Copilot surfaces as one ecosystem, not isolated tools: CLI, SDK, app, VS Code Agents window, code review, skills, MCP, cloud sessions, and automations now share configuration and session concepts.
- If HoneyDrunk uses Copilot SDK, define SDK app identities, hook behavior, MCP allowlists, OTel redaction, and BYOK policy before production embedding.
- Keep voice input local-only as a privacy requirement for agent prompts; verify this behavior before using it near sensitive unreleased work.
- For Copilot code review, create repository-specific `code-review` skills only after deciding which standards belong in prompts versus deterministic checks.

### Quality notes
- GitHub sources are authoritative for feature existence, but many capabilities are preview, plan-dependent, or enabled through experimental mode. Verify current plan, billing, and client versions before workflow changes.

## 2026-06-10 compile additions: Fable 5 and third-party agent validation

### Source-backed claims
- Claude Fable 5 is generally available in GitHub Copilot for Copilot Pro+, Max, Business, and Enterprise users across VS Code, Visual Studio, JetBrains, Xcode, Copilot CLI, cloud agent, Copilot app, github.com, and GitHub Mobile. Source: `raw/2026-06-10-web-github-changelog-claude-fable-5-is-generally-available-for-github-copilot-github-changelo.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Copilot Business and Enterprise administrators must opt in to Claude Fable 5 by enabling a policy that acknowledges Anthropic's up-to-30-day retention for this model. Source: `raw/2026-06-10-web-github-changelog-claude-fable-5-is-generally-available-for-github-copilot-github-changelo.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Other Claude models in Copilot, including Opus 4.8, Sonnet 4.5, and Haiku 4.5, continue under Zero Data Retention according to GitHub's changelog, so Fable 5 is an exception rather than a general Copilot-Claude policy change. Source: `raw/2026-06-10-web-github-changelog-claude-fable-5-is-generally-available-for-github-copilot-github-changelo.md`. confidence: 1 source, last-confirmed 2026-06-10.
- GitHub security validation for third-party coding agents is generally available; when supported agents such as Claude or OpenAI Codex create code, GitHub can automatically run CodeQL, dependency checks against the GitHub Advisory Database, and secret scanning, then ask the agent to attempt fixes before finalizing a pull request. Source: `raw/2026-06-10-web-github-changelog-security-validation-for-third-party-coding-agents-github-changelog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Third-party agent validation is on by default and follows the repository's existing Copilot validation-tool settings; GitHub says it does not require a GitHub Advanced Security license. Source: `raw/2026-06-10-web-github-changelog-security-validation-for-third-party-coding-agents-github-changelog.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: GitHub Copilot
- project: Claude Fable 5
- project: OpenAI Codex
- concept: Zero Data Retention
- concept: third-party coding-agent security validation
- library/tool: CodeQL
- project: GitHub Advisory Database
- decision: whether to enable Fable 5 in Copilot Business or Enterprise

### Explicit relationships
- Claude Fable 5 in Copilot depends-on admin policy enablement for Business and Enterprise tenants.
- Claude Fable 5 contradicts the default expectation that Anthropic Copilot traffic is ZDR.
- Third-party coding-agent validation uses CodeQL, dependency advisory checks, and secret scanning as merge-readiness gates.
- Third-party coding-agent validation extends Copilot cloud-agent validation patterns to non-Copilot coding agents.

### HoneyDrunk implications
- Keep Fable 5 disabled for sensitive repos unless the retention exception is explicitly accepted.
- Do not treat GitHub's automatic validation as a replacement for repo CI; treat it as an additional agent PR guardrail.
- If Codex or Claude agents open PRs directly, confirm each repository's Copilot validation settings and required checks before relying on automatic remediation.

### Quality notes
- GitHub is the primary source for feature behavior. Retention and validation behavior are date-sensitive tenant-policy facts and should be rechecked before rollout.

## 2026-06-11 compile additions: CLI security review, CodeQL incremental analysis, and .NET modernization agents

### Source-backed claims
- Copilot CLI `/security-review` is an experimental public-preview command that runs on local code changes and returns severity/confidence-scored security findings with actionable suggestions inside the terminal. Source: `raw/2026-06-11-web-github-changelog-dedicated-security-review-command-now-available-in-copilot-cli-github-c.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-11.
- GitHub states `/security-review` is tuned for common high-impact vulnerability classes and complements, rather than replaces, code scanning, Dependabot, and secret scanning. Source: `raw/2026-06-11-web-github-changelog-dedicated-security-review-command-now-available-in-copilot-cli-github-c.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-11.
- CodeQL pull-request scans for C/C++ and Go now use improved incremental analysis; CodeQL CLI supports incremental analysis from version 2.25.5 for third-party CI. Source: `raw/2026-06-11-web-github-changelog-incremental-analysis-for-go-c-c-and-codeql-cli-github-changelog.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-11.
- Incremental CodeQL analysis is enabled by default for projects using `build mode none` extraction in default and advanced setup on github.com. Source: `raw/2026-06-11-web-github-changelog-incremental-analysis-for-go-c-c-and-codeql-cli-github-changelog.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-11.
- Microsoft's `modernize-dotnet` custom Copilot agent can run across Visual Studio, VS Code, GitHub Copilot CLI, and GitHub, producing repository-local assessment, upgrade plan, and upgrade task artifacts for review before execution. Source: `raw/2026-06-11-web-net-blog-modernize-net-anywhere-with-github-copilot-net-blog.md`. confidence: 1 Microsoft/.NET source, last-confirmed 2026-06-11.

### Typed entities
- command: `/security-review`
- tool: CodeQL CLI 2.25.5
- language: C/C++
- language: Go
- extraction mode: `build mode none`
- agent: `modernize-dotnet`
- artifact: modernization assessment
- artifact: upgrade plan
- artifact: upgrade tasks

### Explicit relationships
- Copilot CLI security review complements deterministic GitHub security scanners but does not supersede them.
- Incremental CodeQL analysis reduces PR security-scan latency for supported languages and extraction modes.
- `modernize-dotnet` uses Copilot custom-agent surfaces to make modernization plans reviewable repository artifacts before execution.

### HoneyDrunk implications
- Add `/security-review` to the candidate pre-commit/manual review loop for suspicious local changes, but keep CI scanners mandatory.
- If HoneyDrunk has C/C++ or Go repos under CodeQL, verify extraction mode and CodeQL CLI version so incremental analysis benefits actually apply.
- For .NET upgrades, prefer modernization runs that leave assessment/plan/task artifacts in the repo for review rather than one-shot transformations.

### Quality notes
- GitHub features are public-preview or setup-dependent. Microsoft modernization agent claims are vendor-authored; run on a branch and review generated artifacts before execution.

## 2026-07-04 compile additions: browser tools GA and Actions-token Copilot CLI

### Source-backed claims
- Browser tools for GitHub Copilot in VS Code are generally available and on by default, allowing agents to open/navigate pages, click, type, hover, drag, handle dialogs, read page content, capture console errors, take screenshots, and run scripted browser flows. Source: `raw/2026-07-04-web-browser-tools-for-github-copilot-in-vs-code-are-generally-available-github-cha.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-07-04.
- GitHub says user-opened tabs are private until shared with the agent, agent-opened tabs use fresh isolated sessions, parallel agents keep browser tabs private from one another, and sensitive permissions such as camera, microphone, location, notifications, and clipboard reads require explicit approval. Source: `raw/2026-07-04-web-browser-tools-for-github-copilot-in-vs-code-are-generally-available-github-cha.md`. confidence: 1 source, last-confirmed 2026-07-04.
- Copilot CLI can now run in GitHub Actions using the built-in `GITHUB_TOKEN` with `copilot-requests: write`, eliminating the need for a personal access token for this workflow path. Source: `raw/2026-07-04-web-copilot-cli-no-longer-needs-a-personal-access-token-in-github-actions-github-c.md`; page: [[github-actions-platform-operations]]. confidence: 1 GitHub changelog source, last-confirmed 2026-07-04.
- Organization-billed Copilot CLI in Actions requires the org Copilot policy allowing Copilot CLI billed to the organization; user-level budgets are not considered for this billing mode, so cost centers, org dashboards, and session limits become the relevant controls. Source: `raw/2026-07-04-web-copilot-cli-no-longer-needs-a-personal-access-token-in-github-actions-github-c.md`. confidence: 1 source, last-confirmed 2026-07-04.

### Typed entities
- product: GitHub Copilot in VS Code
- feature: browser tools for agents
- setting: `workbench.browser.enableChatTools`
- setting: `chat.agent.allowedNetworkDomains`
- setting: `chat.agent.deniedNetworkDomains`
- setting: `chat.agent.networkFilter`
- product: GitHub Copilot CLI
- token: `GITHUB_TOKEN`
- workflow permission: `copilot-requests: write`
- control: Copilot CLI session limit

### Explicit relationships
- Browser tools complement coding agents by allowing real web-app inspection and interaction inside VS Code.
- Browser-agent permissions depend-on tab sharing, isolated sessions, sensitive-permission prompts, workspace trust, and network-domain policy.
- `GITHUB_TOKEN` supersedes long-lived PATs for supported Copilot CLI-in-Actions workflows.
- Organization-billed CLI use depends-on org policy and cost governance rather than per-user budgets.

### HoneyDrunk implications
- Treat browser tools as a QA/runtime action surface: define allowed domains and sensitive-permission policy before using them on private dashboards or production systems.
- Prefer `GITHUB_TOKEN` over PATs for Copilot CLI Actions jobs, but review the new `copilot-requests: write` permission, billing owner, and session limits before enabling.

### Quality notes
- GitHub changelog sources are authoritative for feature posture as captured. Verify current VS Code/GitHub plan settings and policy names before rollout.

## 2026-07-06 compile additions: Copilot vision, open-weight model picker, and usage-record streaming

### Source-backed claims
- GitHub Copilot vision is generally available and supports attaching images and PDFs to chat prompts across VS Code, github.com Copilot Chat, and Copilot CLI. Source: `raw/2026-07-06-web-github-changelog-copilot-vision-is-generally-available.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-07-06.
- Copilot vision is available on Free, Pro, Pro+, Business, and Enterprise plans by default; Business and Enterprise image/PDF attachments are retained for approximately 24 hours to provide the service. Source: `raw/2026-07-06-web-github-changelog-copilot-vision-is-generally-available.md`. confidence: 1 source, last-confirmed 2026-07-06.
- Kimi K2.7 Code is generally available in GitHub Copilot as the first open-weight model offered in the Copilot model picker, with initial rollout to individual paid plans and later expansion planned for Business, Enterprise, and more surfaces; Business/Enterprise admins must enable the Kimi policy. Source: `raw/2026-07-06-web-github-changelog-kimi-k2-7-code-is-generally-available-in-github-copil.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-07-06.
- Copilot agent session streaming/API is in public preview for GitHub Enterprise Cloud customers with enterprise managed users, exposing prompts, responses, and tool-call data across Copilot clients through audit-log streaming or a REST endpoint for the last 48 hours. Source: `raw/2026-07-06-web-github-changelog-copilot-agent-session-streaming-is-now-in-public-prev.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-07-06.

### Typed entities
- feature: GitHub Copilot vision
- file type: JPEG / PNG / GIF / WebP / PDF
- model: Kimi K2.7 Code
- control: Kimi K2.7 Code policy
- feature: Copilot Usage Records Streaming
- feature/API: Copilot Usage Records API
- endpoint: `GET /enterprises/{enterprise}/copilot/usage-records`
- destination: Microsoft Purview
- plan: GitHub Enterprise Cloud with enterprise managed users

### Explicit relationships
- Copilot vision complements browser and coding-agent surfaces by letting Copilot reason over visual artifacts and PDFs, but attachment retention creates a data-governance consideration.
- Kimi K2.7 Code adds open-weight model choice inside Copilot, but Business/Enterprise use depends-on admin policy and data-governance review.
- Copilot usage-record streaming/API complements agent governance by making prompts, responses, and tool calls available for enterprise audit pipelines.

### HoneyDrunk implications
- Treat images and PDFs passed to Copilot as retained service inputs for at least the captured policy window; avoid unreleased/private visuals unless the retention posture is accepted.
- Before enabling Kimi K2.7 Code in any HoneyDrunk organization, review open-weight model policy, billing, available surfaces, and expected quality for code review tasks.
- If HoneyDrunk uses Enterprise Managed Users, Copilot usage-record streaming is a candidate audit layer for agent sessions, subject to redaction, SIEM storage, and access policy.

### Quality notes
- GitHub changelog sources are authoritative snapshots for feature availability and policy as of 2026-07-06. Verify tenant plan, rollout state, retention wording, and billing before operational changes.

## 2026-08-17 compile additions: Kimi K3 availability in Copilot

### Source-backed claims
- GitHub says Kimi K3 is generally available in GitHub Copilot, hosted by GitHub on Fireworks AI, billed at provider list pricing under usage-based billing, and rolling out across Copilot Pro, Pro+, Max, Business, and Enterprise surfaces. Source: `raw/2026-08-17-web-kimi-k3-is-now-available-in-github-copilot.md`; page: [[edge-ai-and-ai-infrastructure-2026]]. confidence: 1 GitHub changelog source, last-confirmed 2026-08-17.
- GitHub says Kimi K3 can be selected in VS Code, Visual Studio, Copilot CLI, Copilot cloud agent, Copilot app, github.com, GitHub Mobile, JetBrains, Xcode, and Eclipse as rollout reaches users. Source: `raw/2026-08-17-web-kimi-k3-is-now-available-in-github-copilot.md`. confidence: 1 source, last-confirmed 2026-08-17.
- Kimi K3 is off by default for Copilot Business and Enterprise; administrators must enable the Kimi K3 policy before organization users can select it. Source: `raw/2026-08-17-web-kimi-k3-is-now-available-in-github-copilot.md`. confidence: 1 source, last-confirmed 2026-08-17.
- The GitHub source notes an August 6, 2026 rollout pause tied to a GitHub Actions incident and later resumption, so Kimi K3 availability should be treated as rollout- and incident-sensitive. Source: `raw/2026-08-17-web-kimi-k3-is-now-available-in-github-copilot.md`. confidence: 1 source, last-confirmed 2026-08-17.

### Typed entities
- model: Kimi K3
- host/provider: Fireworks AI
- product: GitHub Copilot
- control: Kimi K3 policy
- billing: provider list pricing
- surface: Copilot cloud agent
- surface: Copilot CLI
- incident context: GitHub Actions rollout pause

### Explicit relationships
- Kimi K3 in Copilot depends-on plan rollout, administrator policy, and usage-based billing.
- Copilot open-weight model enablement depends-on security, compliance, and data-governance review before Business or Enterprise use.
- The Kimi K3 rollout pause/resumption reinforces that model availability can depend-on adjacent platform incidents, not only model quality.

### HoneyDrunk implications
- Keep Kimi K3 disabled in any Business/Enterprise tenant until data-governance, cost, allowed surfaces, model quality, and incident posture are reviewed.
- If enabled, compare Kimi K3 against existing Copilot models on HoneyDrunk PR review, coding-agent, and documentation tasks with the same prompts and review rubric.

### Quality notes
- GitHub is authoritative for Copilot rollout posture as captured. Live tenant availability, pricing, and policy wording should be verified before enabling the model.


## 2026-09-26: App signing-key revocation is separate from token expiration

### Typed entities

project: GitHub Apps; project: GitGuardian; concept: private signing key; concept: installation scope; concept: credential owner.

### Claims and evidence

- GitGuardian reports that 474 of 4,802 tested exposed keys authenticated as 440 GitHub Apps. The sample was selected from GitHub-related contexts with nearby App identifiers, not a random sample of all Apps; permissions and installations determined possible impact. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-github-app-key-lifecycle-and-blast-radius.md)
- The research distinguishes a long-lived App private key from the short-lived tokens it can mint. Removing an exposed file or waiting for a token to expire does not revoke signing authority; unused integrations can retain permissions after their original purpose ends. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-github-app-key-lifecycle-and-blast-radius.md)

### Explicit relationships

App token issuance depends-on signing authority; containment depends-on key revocation and installation scope. Ownership inventory supports rotation and retirement. See [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

First-party security research with sampling limits, not evidence of HoneyDrunk compromise or population-wide prevalence. Record owners and scopes without copying key material or exposed identifiers. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Does each HoneyDrunk GitHub App have an active owner, bounded installation scope, reviewed key rotation and revocation, and a retirement path for unused integrations? See [[indexes/gaps]].


## 2026-10-03: Stateless installation tokens are fully rolled out; override header expires

### Typed entities

project: GitHub; concept: stateless installation token; concept: opaque credential; concept: header deprecation.

### Claims and evidence

The October 2 notice says the staged rollout is complete and newly minted installation tokens default to ghs_APPID_JWT, roughly 520 characters. Permissions, repository scoping, one-hour expiry, and the REST endpoint remain unchanged; existing tokens work until expiry. The temporary X-GitHub-Stateless-S2S-Token header is deprecated November 30, 2026. Integrations must avoid fixed-length validation/storage, header truncation, and legacy-only redaction. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-stateless-github-app-installation-tokens-rolled-out.md)

### Explicit relationships

Token compatibility depends-on opaque variable-length handling; completed rollout supersedes the staged migration posture.

### Decision and quality notes

Official rollout snapshot supersedes pending rollout posture. The April notice also says lengths vary and clients must not validate or depend on JWT contents; retain opaque handling rather than replacing 40-character validation with exactly 520. No real credential values copied. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Do HoneyDrunk token stores, proxies, validators, redactors, and override-header removal pass variable-length installation-token tests? See [[indexes/gaps]].


## 2026-11-15: Installation-token rollout recapture retains opaque handling and the header deadline

### Typed entities

project: GitHub Apps; concept: opaque installation token; concept: override-header retirement. file: raw/2026-11-15-rss-stateless-github-app-installation-tokens-rolled-out.md.

### Claims and evidence

- The October 2 notice repeats the completed stateless rollout, roughly 520-character ghs_APPID_JWT tokens, unchanged permissions/scopes/one-hour expiry and November 30 override-header retirement. Token stores, proxies and redactors must support variable length rather than enforce either 40 or exactly 520 characters. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-stateless-github-app-installation-tokens-rolled-out.md)

### Explicit relationships

This recaptures the article in the October 3 section; token compatibility depends-on opaque handling. It adds no independent support.

### Decision and quality notes

URL fragment/capture variation does not create a new source authority. Existing rollout supersession stands; no token values, live integration tests or current remediation completion are recorded.

## 2026-11-20: On-demand secret scanning has separate opt-in and history scope

### Typed entities

project: GitHub Copilot; project: Copilot SDK; concept: secret scanning; concept: opt-in detection; concept: change-only review; concept: SDK authentication; file: raw/2026-11-20-web-secret-scanning-on-demand-for-developers-and-agents.md.

### Claims and evidence

- GitHub announces public-preview secret-scanning detectors alongside the existing LLM security specialist in Copilot CLI/app, SDK integrations and code review. The added detectors are off until explicitly enabled; the review covers changes rather than repository history. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-secret-scanning-on-demand-for-developers-and-agents.md)
- The November 18 clarification requires GitHub authentication for SDK scans; a model-provider key alone and tokens from an integration's own OAuth app are not supported. VS Code is excluded from this announced release, and scans consume Secret Protection AI credits. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-secret-scanning-on-demand-for-developers-and-agents.md)
  - superseded-by: [[github-copilot-and-app-token-changes#Secret scanning in VS Code Chat]] · 2026-12-16T09:05:43-05:00. The December 15 GitHub notice supersedes the November exclusion for VS Code Chat harness sessions. The SDK authentication condition still applies.
- Provider-pattern and contextual-model detection add coverage, not a guarantee of no secrets. This change-review path is distinct from the separately scoped workflow-log scanning preview in the Actions page. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-secret-scanning-on-demand-for-developers-and-agents.md)

### Explicit relationships

Secret detection depends-on explicit enablement, supported client and authentication; a clean change scan does not supersede history/log review. See [[ai-coding-agent-security]] and [[github-actions-platform-operations]].

### Decision and quality notes

First-party preview announcement and dated authentication correction, no feature enabled or paid scan requested. Existing author review still applies; no claim of provider scanner acceptance for this Lore commit. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which consented client/SDK authentication matrix and synthetic seeded corpus verify opt-in state, added-line scope, false negatives, unsupported OAuth denial and actual scan billing? See [[indexes/gaps]].


## 2026-12-02: Copilot review ensembles trade coverage against aggregation cost and recall

### Typed entities

project: GitHub Copilot code review; project: ReviewBench; concept: reviewer ensemble; concept: voting; concept: agentic aggregation; file: raw/2026-12-01-rss-more-agents-fewer-blind-spots-inside-github-copilot-code-review.md.

### Claims and evidence

- GitHub describes multiple reviewers whose findings are deduplicated and filtered through voting or an agentic aggregator. The probability formula assumes independent detections; real shared blind spots limit that premise, and stronger voting thresholds can suppress genuine single-reviewer findings. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-more-agents-fewer-blind-spots-inside-github-copilot-code-review.md)
- The dated Lite/Balanced/Max configurations vary reviewer mix, aggregation, reported latency and cost targets. Vendor online recall is estimated against issues found by other humans/agents, not a complete inventory of all latent bugs. Tier names, model rosters and offline benchmark gains do not establish this repository has active review coverage. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-more-agents-fewer-blind-spots-inside-github-copilot-code-review.md)

### Explicit relationships

Review quality depends-on complementary detectors and evidence-based aggregation; voting uses agreement rather than correctness proof. See [[ai-assisted-software-practice]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

First-party system account with missing chart values, no review enabled or requested. This is descriptive research and does not change Studio reviewer policy. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which representative immutable PR set measures true/false findings, suppressed singleton bugs, residual misses, exact-head coverage and total cost/latency? See [[indexes/gaps]].


## 2026-12-02: GitHub announces rejection of fragment-bearing OAuth redirects

### Typed entities

project: GitHub Apps; project: GitHub OAuth Apps; concept: redirect URI fragment; concept: callback validation; file: raw/2026-12-02-rss-deprecating-redirect-uri-fragments-for-oauth-and-github-apps.md.

### Claims and evidence

- The November 30 changelog schedules rejection of redirect URIs containing URL fragments from February 1, 2027. It describes settings/sign-in warnings before enforcement and disallows registering or using these callbacks afterward. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-deprecating-redirect-uri-fragments-for-oauth-and-github-apps.md)
- The stated scope is github.com Free, Team and Enterprise Cloud, excluding GitHub Enterprise Server. This is a captured future enforcement date, not proof of current validation behavior or an inventory of HoneyDrunk callbacks. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-deprecating-redirect-uri-fragments-for-oauth-and-github-apps.md)

### Explicit relationships

OAuth redirect handling depends-on allowed registered callback URIs. See [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

First-party dated announcement; no OAuth registration or application setting changed. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which owned application inventory and synthetic OAuth flow verify fragment-free registered/request callbacks and intended post-login client navigation? See [[indexes/gaps]].

## Interpreting historical zeros in GitHub AI usage

GitHub reports that enterprise, organization and user usage items expose model-level input, output, image and cache counts under existing access permissions. These are raw units before prices or discounts. Interpreting zero depends on the capture window, generally beginning December 1, 2026, with partial earlier data for some early-access accounts. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-per-model-token-breakdown-in-the-ai-usage-rest-api.md)

Entities: GitHub AI usage REST API (project), raw token counts (concept).

Evidence limit: Provider field definitions. A pre-capture zero cannot establish zero usage. GitHub directs readers to the downloadable usage report for earlier detail.

## What preview dependency reviews cover

GitHub’s opt-in preview checks added or updated dependencies against reviewed advisories and a built-in license list. It omits low-severity advisories and packages lacking license metadata. Repository settings override the organization default. Enforcing a custom license policy depends on a separate control. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-copilot-code-review-dependency-vulnerability-and-license-compliance-sc.md)

Entities: GitHub Copilot code review (project), license policy (concept).

Evidence limit: The built-in list cannot attest to enterprise policy compliance. The preview uses additional AI credits.

## Organization identity for Copilot SDK services

GitHub announced GA for service-to-service Copilot SDK requests that use short-lived GitHub App installation tokens. Usage is attributed to the installation organization and follows its model policies, budgets and spending controls. Owners can identify app usage in CSV reports and suspend or uninstall the app. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-github-copilot-server-to-server-authentication-is-now-generally-availa.md)

Entities: GitHub Copilot SDK and GitHub Apps (projects), installation identity (concept).

Evidence limit: The earlier public preview is identified in the GA notice. The notice reports that existing preview setups require no change.

October status: public preview. superseded-by: [[github-copilot-and-app-token-changes#Organization identity for Copilot SDK services]] · 2026-12-04T15:47:09-05:00 · The December 3 provider notice announces general availability for this SDK authentication flow.

## How to interpret per-user pull request counts

The one-day and 28-day user reports include only Copilot-active days. Attribution for a cloud-agent PR uses the initiating user. A PR reviewed by two people counts for each reviewer. The count of reviews a user performed excludes their own PRs, while the Copilot review field concerns reviews of that user’s PRs. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-rss-copilot-usage-metrics-api-adds-user-pull-request-activity.md)

Entities: GitHub Copilot (project), activity attribution (concept).

Use aggregate reports for median merge time. Summing individual rows can miss inactive days and count the same PR for several reviewers.

## User token expiry for new app registrations

GitHub announced that registrations on GitHub.com and GHE.com starting January 5, 2027 will lose the opt-out for user token expiry. The announced eight-hour user access token uses a refresh flow. Previously issued tokens are unaffected. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-rss-new-github-apps-and-oauth-apps-require-expiring-user-tokens.md)

Entities: GitHub Apps and OAuth apps (projects), token renewal (concept).

Treat this as a scheduled registration change. Installation tokens used for service identity have a different lifecycle. See [[github-copilot-and-app-token-changes#Organization identity for Copilot SDK services]].

## Permissions during programmatic tool calls

In GitHub’s opt-in preview, Copilot uses `run_program` to chain tools and filter results in restricted local JavaScript. Direct filesystem, network and shell access are unavailable outside the tools. GitHub says permissions, hooks and sandbox settings still apply to the program and each nested call. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-github-copilot-programmatic-tool-calling.md)

Entities: GitHub Copilot (project), programmatic tool calling (concept).

Verify permission outcomes and audit visibility separately from any reduction in model round trips. See [[mcp-tool-governance-and-app-surfaces]].

## Secret scanning in VS Code Chat

GitHub’s December 15 notice includes Copilot harness sessions in VS Code 1.149 preview. On-demand scanning uses the secret detection setting and requires organization permission for previews. It covers changes under review and excludes repository history and unrelated chats. GitHub schedules default scanning for January 29, 2027 on requested reviews in supported clients, including eligible GitHub-authenticated SDK integrations. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-github-secret-scanning-vscode-chat.md)

Entities: GitHub Copilot (project), VS Code 1.149 (project), on-demand review (concept).

Check preview policy and opt-in state before interpreting a clean review. Keep history checks separate. The scheduled default remains a forecast, and the notice excludes Lite Copilot code reviews from secret scanning.

## Refreshing GitHub CLI credentials

GitHub CLI 2.108 requests expiring tokens by default for new browser device-flow OAuth sign-ins on GitHub.com, GHE.com and Enterprise Server 3.23 or later. Earlier servers fall back to non-expiring tokens. Existing credentials and user-supplied tokens stay unchanged. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-github-cli-expiring-oauth-tokens.md)

Entities: GitHub CLI (project), OAuth device flow and credential refresh (concepts).

HTTPS Git can use the CLI as its credential helper. A script that caches a copy loses automatic refresh and should request the managed value when needed. Keep this separate from [[github-copilot-and-app-token-changes#User token expiry for new app registrations]].

In October the CLI required an explicit opt-in for expiring OAuth tokens. superseded-by: [[github-copilot-and-app-token-changes#Refreshing GitHub CLI credentials]] · 2026-12-17T09:05:16-05:00 · GitHub’s December notice changes the default for eligible new sign-ins and deprecates the opt-in flag. [Publisher history](../raw/2026-12-17-rss-github-cli-expiring-oauth-tokens.md)

## Tracking a queued code scanning fix

GitHub’s REST API accepts up to 25 code scanning alerts from one repository per agentic autofix session. Assignment depends on repository write access, alert management permission and agentic autofix enabled for the repository. HTTP 202 confirms queueing. The notice covers eligible Code Security or Advanced Security customers on Enterprise Cloud, including data residency, and excludes Enterprise Server. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-github-code-scanning-autofix-api.md)

Entities: GitHub Code Security and Copilot (projects), agentic autofix (concept).

Track each alert through review and a fresh scan of the resulting revision. A queue receipt alone leaves remediation unverified. See [[github-actions-platform-operations]].

## Personal Copilot settings across cloud sessions

GitHub’s December 17 announcement says cloud sessions can use personal skills, agents and instructions from `.copilot` in a selected dotfiles repository once sync is enabled. It reports availability on GitHub.com and Enterprise Cloud and describes Enterprise Server 3.25 as planned.

Entities: GitHub Copilot (project), dotfiles repository (project), customization scope (concept).

Keep personal settings free of secrets. Reproduce a session with sync off and on before attributing a result to repository instructions. The notice does not specify precedence when names collide.

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-github-copilot-cloud-dotfiles.md)

Earlier scope · Personal files under the local home directory applied only on that machine. Cloud customizations came from each project repository.

> superseded-by: [December 17 dotfiles announcement](../raw/2026-12-18-rss-github-copilot-cloud-dotfiles.md) · 2026-12-18T09:04:02-05:00 · GitHub explicitly extends personal settings to opted-in cloud sessions. Cloud sessions only receive the personal settings pushed to the selected repository with sync enabled.

## When an Actions workflow can use App federation

GitHub’s December 18 preview lets an eligible workflow exchange its OIDC token for a short-lived installation token. It covers private Apps installable only on their owning organization and workflows in that organization. Each of up to ten policies per App names one repository, workflow file and branch, plus allowed events. The installation still limits repositories and permissions.

Entities: GitHub Apps and Actions (projects), workload federation (concept), credential migration (decision).

Inventory every key consumer first. The announced flow uses `actions/create-github-app-token` v3.5.0 or later with the client ID and `id-token: write`, omitting the private key. Verify the allowed run and a denied branch or event before retiring the shared secret. The preview leaves existing signing keys in force. See [[github-actions-platform-operations]].

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-github-apps-actions-workload-federation.md)

Earlier claim · Workflows accessing other repositories through a GitHub App had to store and rotate its private key.

> superseded-by: [Detailed evidence](../raw/2026-12-19-rss-github-apps-actions-workload-federation.md) · 2026-12-19T09:07:20-05:00 · GitHub adds an alternative for matching private App workflows. The notice leaves other issuers and cross-organization workflows outside the preview.

## Finding review pages beyond a changed snippet

GitHub’s teaching example uses paths to distinguish articles from shared snippets and defers unfamiliar paths to a reviewer. The employee’s fuller skill also finds pages that include a changed snippet. The path classifier alone cannot discover those pages.

Entities: GitHub Copilot (project), SKILL.md (file), manual review (decision).

Relationship: Copilot uses SKILL.md for review instructions.

Test with two known consumers and a file outside the convention. Verify the rendered pages and record inaccessible references separately. Access depends on tool permissions. A skill can prepare a review without authorizing a write. See [[ai-coding-agent-security]].

confidence: 1 source, last-confirmed 2026-12-24 (first-party workflow examples). [Source](../raw/2026-12-24-rss-github-copilot-reusable-skills.md)

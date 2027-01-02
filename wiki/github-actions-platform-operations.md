# GitHub Actions Platform Operations

## Decision-useful summary
GitHub Actions has two May 2026 operational changes that matter for CI/CD reliability: concurrency groups can now queue multiple pending runs instead of replacing the single pending run, and hosted runner images are entering migration windows for Arm64 maintenance ownership, Windows 2025/Visual Studio 2026, and `macos-latest` moving to macOS 26. For HoneyDrunk, the concurrency queue is useful for ordered deploys against shared environments, while the runner-image migrations should be pinned/tested before default labels move. [sources: raw/2026-05-16-rss-github-changelog-actions-github-actions-concurrency-groups-now-allow-l.md; raw/2026-05-16-rss-github-changelog-actions-github-actions-upcoming-image-migrations.md]

## Claims
- GitHub Actions concurrency groups can now allow multiple jobs or workflow runs to wait in the same concurrency group, with up to 100 queued jobs or workflow runs per group. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-github-changelog-actions-github-actions-concurrency-groups-now-allow-l.md]
- Larger concurrency queues are enabled with `queue: max` in the workflow `concurrency` block when `cancel-in-progress` is false or unset, making ordered deployment workflows easier to preserve. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-github-changelog-actions-github-actions-concurrency-groups-now-allow-l.md]
- GitHub now owns and maintains Arm64 hosted runner images; `windows-11-arm` has transitioned, and Ubuntu Arm64 images are migrating to GitHub internal pipelines with no expected compatibility/package change. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-github-changelog-actions-github-actions-upcoming-image-migrations.md]
- The `windows-latest` and `windows-2025` hosted-runner labels migrate to Visual Studio 2026 between 2026-06-08 and 2026-06-15; workflows that must stay on Visual Studio 2022 should pin `windows-2022`. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-github-changelog-actions-github-actions-upcoming-image-migrations.md]
- The `macos-latest` label begins a 30-day migration on 2026-06-15 from macOS 15 to macOS 26; workflows requiring macOS 15 should pin `macos-15`. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-github-changelog-actions-github-actions-upcoming-image-migrations.md]

## Typed entities
- platform: GitHub Actions
- feature: concurrency groups
- feature: concurrency `queue: max`
- runner label: `windows-latest`
- runner label: `windows-2025`
- runner label: `windows-2025-vs2026`
- runner label: `windows-2022`
- runner label: `macos-latest`
- runner label: `macos-15`
- runner image: `ubuntu-24.04-arm`
- runner image: `ubuntu-22.04-arm`
- runner image: `windows-11-arm`
- date/decision: 2026-06-08 Windows 2025 Visual Studio 2026 migration begins
- date/decision: 2026-06-15 macos-latest migration begins
- file: raw/2026-05-16-rss-github-changelog-actions-github-actions-concurrency-groups-now-allow-l.md
- file: raw/2026-05-16-rss-github-changelog-actions-github-actions-upcoming-image-migrations.md

## Explicit relationships
- GitHub Actions concurrency groups use `queue: max` to supersede the previous one-pending-run replacement behavior for ordered workflows.
- Ordered deployment workflows depend-on serialized access to shared resources/environments.
- `windows-latest` and `windows-2025` labels will point to Visual Studio 2026 after the migration, superseding implicit Visual Studio 2022 assumptions.
- `macos-latest` will point to macOS 26 after migration, superseding implicit macOS 15 assumptions.
- [[github-copilot-and-app-token-changes]] depends-on GitHub Actions runner capacity/cost for agentic Copilot code review workloads.

## HoneyDrunk implications
- Use `queue: max` for deploy pipelines where canceling pending runs is wrong and sequential delivery matters.
- Pin runner labels for production release workflows before June 2026 migrations; use default labels only after smoke tests pass on the new images.
- Add a CI audit for workflows that assume macOS 15, Visual Studio 2022, or specific Arm64 image package versions.

## Confidence and quality notes
- Quality posture: decision-usable for CI/CD scheduling and runner-image migration planning.
- Weak spots: vendor changelog source; verify exact YAML syntax against GitHub docs before bulk migration.
- Privacy filter: no private repository or runner details copied.

## 2026-05-24 compile additions

### Claims
- GitHub's Issues navigation modernization used a local-first architecture with IndexedDB caching, preheating, in-memory layers, and service workers to reduce perceived latency and make repeated issue views feel instant. confidence: 1 GitHub engineering source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-tldr-devops-from-latency-to-instant-modernizing-github-issues-navigati.md]
- The GitHub source reports many React navigation paths loading under 200 ms after the modernization, while remaining hard navigation bottlenecks are tied to JavaScript boot and server rendering. confidence: 1 GitHub engineering source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-tldr-devops-from-latency-to-instant-modernizing-github-issues-navigati.md]

### Typed entities
- product: GitHub Issues
- browser storage: IndexedDB
- browser feature: service worker
- architecture pattern: local-first navigation
- concept: preheating
- concept: perceived latency
- framework: React

### Explicit relationships
- Local-first navigation uses IndexedDB, memory caches, preheating, and service workers to reduce repeated-view latency.
- JavaScript boot and server rendering remain bottlenecks even after client-side cache layers improve navigation.

### HoneyDrunk implications
- For issue/task-heavy internal tools, cache issue/task shells and recently visited data locally before optimizing server endpoints.
- Measure perceived navigation latency separately from backend latency; users feel route transitions, boot cost, and hydration, not only API timings.

## 2026-05-30 compile additions

### Claims
- GitHub Code Quality Repository Enablement API is in public preview on github.com, adding `PATCH /repos/{owner}/{repo}/code-quality/setup` to enable/disable default setup, configure languages, and choose runner type, plus `GET /repos/{owner}/{repo}/code-quality/setup` to retrieve state, languages, runner type, and analysis schedule. confidence: 1 GitHub changelog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-github-changelog-github-code-quality-repository-enablement-api.md]
- The repository enablement API supports `csharp`, `go`, `java-kotlin`, `javascript-typescript`, `python`, and `ruby`, and is not available on GitHub Enterprise Server during this preview. confidence: 1 GitHub changelog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-github-changelog-github-code-quality-repository-enablement-api.md]
- GitHub code coverage metrics on pull requests are in public preview for GitHub Code Quality users on github.com; teams upload Cobertura reports from CI using `upload-code-coverage`, and GitHub Apps/Actions need the new fine-grained `code-quality:write` permission. confidence: 1 GitHub changelog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-github-changelog-code-coverage-on-pull-requests-is-now-in-public-previ.md]
- GitHub Code Quality is available for GitHub Enterprise Cloud and Team and free during preview, but not yet available on GitHub Enterprise Server. confidence: 1 GitHub changelog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-github-changelog-code-coverage-on-pull-requests-is-now-in-public-previ.md]

### Typed entities
- product: GitHub Code Quality
- API: `PATCH /repos/{owner}/{repo}/code-quality/setup`
- API: `GET /repos/{owner}/{repo}/code-quality/setup`
- feature: pull request code coverage
- report format: Cobertura
- action: `upload-code-coverage`
- permission: `code-quality:write`
- languages: C#, Go, Java/Kotlin, JavaScript/TypeScript, Python, Ruby

### Explicit relationships
- GitHub Code Quality Repository Enablement API uses repository-level configuration to automate static analysis rollout.
- Pull request coverage depends-on CI-generated Cobertura reports and `code-quality:write` upload permission.
- Code Quality preview features complement existing CI checks but do not supersede local test and coverage gates until preview behavior is validated.

### HoneyDrunk implications
- Audit which HoneyDrunk repos could enable Code Quality centrally, especially C# and TypeScript repos.
- If coverage is adopted, upload least-privilege Cobertura reports from existing CI and avoid broad permissions where `code-quality:write` is enough.

## 2026-06-01 compile additions

### Claims
- Datadog's CI/CD threat matrix treats pipeline resources, SCM settings, runners, caches, artifacts, secrets, branch protections, and deployment credentials as an attack surface that should be threat-modeled separately from application runtime security. confidence: 1 vendor security source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ci-cd-security-threat-modeling-using-a-mitre-style-threat-matrix.md]
- The example CI/CD attack path moves from public repo reconnaissance to PR-triggered CI execution, malicious pipeline configuration, credential access, exfiltration, and cryptomining impact. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ci-cd-security-threat-modeling-using-a-mitre-style-threat-matrix.md]
- AWS's OPA policy-as-code article shows preventive IaC checks running in CI/CD before deployment and retaining validation artifacts to support release decisions and audit review. confidence: 1 AWS security source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-governing-infrastructure-as-code-using-pattern-based-policy-as-code.md]

### Typed entities
- framework: CI/CD threat matrix
- concept: pipeline trust boundary
- control: OPA policy gate
- artifact: validation report
- threat: malicious pipeline configuration
- threat: credential exfiltration from CI

### Explicit relationships
- GitHub Actions security depends-on SCM, branch protection, runner, cache, artifact, secret, and cloud-permission configuration together.
- Policy-as-code gates complement GitHub Actions governance by blocking risky infrastructure changes before deployment.

### HoneyDrunk implications
- Extend GitHub Actions audits beyond YAML syntax: model who can change workflows, what credentials a run can reach, where caches/artifacts cross trust boundaries, and whether PRs can execute with write permissions.
- Save policy validation outputs as release evidence for infrastructure changes.

## 2026-06-02 compile additions

### Claims
- CodeQL 2.25.5 improves GitHub Actions query accuracy by extending `poisonable_steps` modeling to additional sinks, including scripts executed through Python modules and `go run` in directories. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-codeql-2-25-5-improves-query-accuracy-for-github-acti.md]
- CodeQL 2.25.5 updates `actions/unpinned-tag` so it analyzes composite action metadata files (`action.yml` and `action.yaml`) as well as workflow files. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-codeql-2-25-5-improves-query-accuracy-for-github-acti.md]
- CodeQL 2.25.5 reduces selected false positives in C/C++ cleartext-transmission and Java/Kotlin Zip Slip queries by improving sink modeling, including distinguishing read-only path sinks. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-codeql-2-25-5-improves-query-accuracy-for-github-acti.md]
- GitHub says CodeQL 2.25.5 is automatically deployed to github.com code scanning users and will be included in GHES 3.22; older GHES users can manually upgrade CodeQL. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-codeql-2-25-5-improves-query-accuracy-for-github-acti.md]
- GitHub's 2026-06-01 Copilot billing release lets organization admins configure a default Actions runner for Copilot code review across repositories, making Copilot review runner choice an org-level CI operations setting. confidence: 1 GitHub changelog source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-github-changelog-updates-to-github-copilot-billing-and-plans.md; page: [[github-copilot-and-app-token-changes]]]

### Typed entities
- tool: CodeQL 2.25.5
- query model: `poisonable_steps`
- query: `actions/unpinned-tag`
- file: `action.yml`
- file: `action.yaml`
- product: GitHub Enterprise Server 3.22
- control: default Actions runner for Copilot code review

### Explicit relationships
- Composite action metadata participates in unpinned-tag risk, not only workflow YAML.
- CodeQL query accuracy depends-on sink modeling; improved sinks reduce both missed GitHub Actions risks and irrelevant alerts.
- Copilot code review uses Actions runner infrastructure, so runner defaults belong in CI governance.

### HoneyDrunk implications
- Include composite actions in GitHub Actions pinning audits.
- If HoneyDrunk uses GHES before 3.22, verify CodeQL version manually before expecting these GitHub Actions detections.
- Choose Copilot code-review runners deliberately if review traffic grows; runner class affects cost, isolation, and throughput.

## 2026-06-04 compile additions

### Claims
- GitHub Actions now shows Agentic Workflow markdown configs directly in the Actions run summary for agentic workflows, reducing page switching and preserving the exact config used for the run. confidence: 1 GitHub changelog source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-github-changelog-actions-view-agentic-workflow-configs-in-the-actions-.md]
- The Red Hat/Miasma package compromise report reinforces that GitHub Actions workflow permissions, OIDC trusted publishing, and package release workflows form one supply-chain trust boundary. confidence: 1 security-news source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-bleepingcomputer-red-hat-npm-packages-compromised-to-steal-developer-c.md; page: [[ai-coding-agent-security]]]

### Typed entities
- feature: GitHub Agentic Workflow run-summary config view
- artifact: agentic workflow markdown config
- platform: GitHub Actions
- control: OIDC trusted publishing
- permission: `id-token: write`

### Explicit relationships
- Agentic workflow review depends-on seeing the exact markdown configuration used during a run.
- GitHub Actions OIDC trusted publishing depends-on strict workflow permissions and repository write controls.
- Run-summary visibility complements, but does not replace, CODEOWNERS/review on agentic workflow configs.

### HoneyDrunk implications
- Treat agentic workflow markdown as executable CI configuration: require code review, CODEOWNERS, and run-summary inspection for high-risk workflows.
- Include agentic workflow configs in CI/security audits alongside `.github/workflows`, composite actions, and publish scripts.

## 2026-06-07 compile additions

### Claims
- CodeQL 2.25.6 adds Swift 6.3.2 analysis support, completes C# 14 and .NET 10 extractor/runtime data-flow support, and adds source/sink models for Apache Avro and `scanf_s`-family functions. confidence: 1 GitHub changelog source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-codeql-2-25-6-adds-swift-6-3-2-support-and-improves-c-coverage.md]
- CodeQL 2.25.6 changes GitHub Actions queries: `actions/untrusted-checkout/critical` alerts now appear at checkout points and may reopen previously closed alerts; `actions/unpinned-tag` recognizes 64-character SHA-256 commit hashes as pinned references; Bash regex validation recognition improved for SHA-1/SHA-256 and alphanumeric checks. confidence: 1 GitHub changelog source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-codeql-2-25-6-adds-swift-6-3-2-support-and-improves-c-coverage.md]
- Fix with Copilot for failing Actions makes Copilot cloud-agent CI repair available from workflow logs for Pro, Pro+, and Max users, turning CI failure remediation into an agentic Actions-adjacent workflow. confidence: 1 GitHub changelog source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-fix-with-copilot-for-failing-actions-now-in-pro-pro-and-max.md]

### Typed entities
- tool: CodeQL 2.25.6
- language/runtime: Swift 6.3.2
- language/runtime: C# 14
- platform/runtime: .NET 10
- query: `actions/untrusted-checkout/critical`
- query: `actions/unpinned-tag`
- feature: Fix with Copilot
- product: Copilot cloud agent

### Explicit relationships
- CodeQL language coverage depends-on extractor support and generated runtime models.
- CodeQL query changes can reopen alerts when alert locations or pinning heuristics change.
- Fix with Copilot depends-on Actions logs and Copilot cloud-agent execution, so it belongs in CI operations governance.

### HoneyDrunk implications
- Expect possible CodeQL alert churn after 2.25.6, especially for untrusted checkout and sensitive-data logging queries.
- Include SHA-256-pinned actions in pinning policy and update any internal scanners that only recognize SHA-1 pins.
- Do not let one-click CI repair bypass normal branch protection or human review.

### Quality notes
- GitHub changelog source is authoritative for feature existence. Verify GHES/manual CodeQL upgrade timing if not on github.com code scanning.

## 2026-06-08 compile additions

### Claims
- Copilot code review now supports repository agent skills and MCP server connections in public preview, bringing issue tracking, documentation, service catalogs, incident tooling, and internal standards into review context when configured. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-shape-copilot-code-review-around-your-team.md; page: [[github-copilot-and-app-token-changes]]]
- Copilot code review adds a Medium analysis tier that admins can set per repository, trading higher AI Credit cost for deeper review of complex logic, security-sensitive code, and cross-service changes. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-shape-copilot-code-review-around-your-team.md]
- The same GitHub source says configurable Actions workflows control the compute and environment Copilot uses for review, and shared configuration applies across Copilot code review and Copilot cloud agent. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-shape-copilot-code-review-around-your-team.md]
- VS Code Copilot terminal changes include automatic retry of network-dependent sandbox commands with broader network permissions while keeping filesystem protections, which makes sandbox permission escalation visible as an agent workflow concern. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-github-copilot-in-visual-studio-code-may-releases.md]

### Typed entities
- product: Copilot code review
- feature: review effort level
- tier: Low
- tier: Medium
- directory: `.github/skills`
- file: `SKILL.md`
- protocol: Model Context Protocol
- control: configurable Actions workflow
- control: sandbox network-permission retry

### Explicit relationships
- Copilot code review depends-on Actions runner/workflow configuration when repository context and custom compute are used.
- Medium review tier supersedes Low only when review depth justifies higher AI Credit spend.
- Shared Copilot cloud-agent and code-review configuration means MCP/tool changes can affect both automation and PR review.
- Sandbox network escalation complements filesystem protection but should be auditable because broader network access can change exfiltration risk.

### HoneyDrunk implications
- Treat Copilot review skills/MCP config like CI configuration: CODEOWNERS, review, provenance, secrets handling, and rollback.
- Use Medium review only for repositories or PR classes where subtle bugs/security/cross-service reasoning justify cost; keep docs/simple repos on Low.
- Audit shared Copilot configuration before enabling code review so review agents do not inherit tools meant for separate cloud-agent tasks.

### Quality notes
- GitHub changelog source is authoritative for preview feature existence. Verify repository settings, billing impact, and runner behavior before rollout.

## 2026-06-10 compile additions: inactive scans, agent validation, and HF Jobs CI

### Source-backed claims
- GitHub code scanning can now keep scheduled scans running for repositories with no pushes or pull requests for six months or more, provided those repositories use code scanning default setup. When enabled at the organization level, inactive repositories are scanned every 30 days. Source: `raw/2026-06-10-web-github-changelog-periodic-code-scanning-of-inactive-repositories-github-changelog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- GitHub's generally available third-party coding-agent validation automatically analyzes agent-authored code with CodeQL, dependency advisory checks, and secret scanning when repository settings permit it. Source: `raw/2026-06-10-web-github-changelog-security-validation-for-third-party-coding-agents-github-changelog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Hugging Face published a GitHub Actions bridge that starts ephemeral Hugging Face Jobs self-hosted runners from signed GitHub `workflow_job.queued` webhooks, allowing workflows to use labels such as `hf-jobs-cpu-upgrade` or `hf-jobs-t4-small` while GitHub Actions remains the control plane. Source: `raw/2026-06-10-web-hugging-face-migrating-your-github-ci-to-hugging-face-jobs.md`. confidence: 1 source, last-confirmed 2026-06-10.
- The Hugging Face Jobs CI pattern relies on a dispatcher GitHub App, short-lived runner registration tokens, a Hugging Face token stored as a Space secret, and one-shot ephemeral runner Jobs that report status back to GitHub before exiting. Source: `raw/2026-06-10-web-hugging-face-migrating-your-github-ci-to-hugging-face-jobs.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Hugging Face reports Trackio CPU CI ran about 30% faster than GitHub-hosted runners and that a GPU `t4-small` suite ran for less than one cent in the cited example; these are project-specific vendor measurements. Source: `raw/2026-06-10-web-hugging-face-migrating-your-github-ci-to-hugging-face-jobs.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: GitHub code scanning
- project: GitHub Actions
- project: Hugging Face Jobs
- project: huggingface/jobs-actions
- project: Trackio
- concept: ephemeral self-hosted runner
- decision: whether HoneyDrunk should run GPU or faster CPU CI on Hugging Face Jobs

### Explicit relationships
- Periodic inactive-repository scanning depends-on code scanning default setup.
- Third-party coding-agent validation uses existing Copilot validation-tool settings.
- Hugging Face Jobs CI depends-on GitHub Actions webhooks, a dispatcher Space, short-lived runner tokens, and ephemeral Jobs.
- Hugging Face Jobs can replace GitHub-hosted runner execution while preserving GitHub Actions workflow orchestration.

### HoneyDrunk implications
- Enable periodic scans only after confirming repos use default setup and that scan cadence/noise is acceptable.
- Evaluate HF Jobs for GPU-heavy or slow CPU suites, but review token handling, dispatcher uptime, webhook verification, runner isolation, and cost limits first.
- Keep required GitHub branch checks authoritative even if agent validation or HF Jobs adds earlier feedback.

### Quality notes
- GitHub and Hugging Face are primary/vendor sources. HF Jobs performance numbers are not transferable without local CI measurements.

## 2026-06-12 compile additions: Agentic Workflows public preview and runner images

superseded-by: [agentic-workflows-graduate-with-separate-execution-and-model-budget-controls](#2026-11-01-agentic-workflows-graduate-with-separate-execution-and-model-budget-controls); timestamp: 2026-11-01T09:05:10-05:00; reason: October 28 first-party announcement graduates Agentic Workflows to GA; this supersedes only its preview status, not unrelated runner history. The earlier text is retained as dated history.


### Source-backed claims
- GitHub Agentic Workflows is in public preview and compiles natural-language Markdown automation definitions into standard GitHub Actions YAML, reusing existing runner groups and policy constraints. Source: `raw/2026-06-12-web-github-changelog-github-agentic-workflows-is-now-in-public-preview-github-chan.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-12.
- GitHub describes Agentic Workflows safeguards including read-only default permissions, integrity filter rules, sandboxed container execution behind the Agent Workflow Firewall, safe outputs validation, and a threat-detection job before proposed changes are applied. Source: `raw/2026-06-12-web-github-changelog-github-agentic-workflows-is-now-in-public-preview-github-chan.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-12.
- Agentic Workflows can now use the built-in `GITHUB_TOKEN` instead of a long-lived personal access token, with organization billing enabled through Copilot policy and `copilot-requests: write` workflow permissions. Source: `raw/2026-06-12-web-github-changelog-agentic-workflows-no-longer-need-a-personal-access-token-gith.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-12.
- Pull requests created by `github-actions[bot]` can run CI/CD workflows after approval by a user with write access, reducing the risk that bot-created changes merge without CI while still gating sensitive workflow execution. Source: `raw/2026-06-12-web-github-changelog-bot-created-pull-requests-can-run-workflows-if-approved-githu.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-12.
- GitHub-hosted runner images `ubuntu-26.04`, `ubuntu-26.04-arm`, and `windows-11-vs2026-arm` are available in public preview; the existing `windows-11-arm` label is planned to migrate to the VS 2026 image after the preview period in early September. Source: `raw/2026-06-12-web-github-changelog-new-runner-images-in-public-preview-github-changelog.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-12.

### Typed entities
- product: GitHub Agentic Workflows
- platform: GitHub Actions
- token: `GITHUB_TOKEN`
- permission: `copilot-requests: write`
- actor: `github-actions[bot]`
- runner image: `ubuntu-26.04`
- runner image: `ubuntu-26.04-arm`
- runner image: `windows-11-vs2026-arm`
- runner label: `windows-11-arm`
- control: Agent Workflow Firewall
- control: safe outputs validation

### Explicit relationships
- Agentic Workflows uses GitHub Actions as the execution/control plane for reasoning-based automations.
- `GITHUB_TOKEN` supersedes long-lived PATs for supported Agentic Workflows authentication.
- Bot-created PR CI execution depends-on explicit user approval to avoid automatic sensitive workflow execution.
- Preview runner images complement migration testing and should not silently supersede pinned production release images.

### HoneyDrunk implications
- Treat Agentic Workflow Markdown as executable CI configuration: require review, CODEOWNERS, permission review, lockfile review, and cost policy.
- Prefer `GITHUB_TOKEN` over PATs for GitHub-native automations where feature support is sufficient; long-lived PATs should become exceptions.
- Audit bot-created PR workflows so approval requirements do not leave generated PRs mergeable without required checks.
- Test `ubuntu-26.04` and `windows-11-vs2026-arm` in non-release workflows before any default-label migration affects production CI.

### Quality notes
- GitHub changelog sources are authoritative for preview feature existence. Public-preview behavior, pricing, and lockfile semantics need live verification before policy rollout.

## 2026-06-14 compile additions: CI trigger controls and self-hosted runner enforcement

### Source-backed claims
- CNCF's Cilium CI/CD hardening writeup describes an Ariane bot pattern where only verified organization members can trigger expensive or privileged workflows from PR comments, and the trigger-to-workflow mapping is hand-allowlisted. Source: `raw/2026-06-14-rss-cncf-securing-ci-cd-for-an-open-source-project-controlling-who-runs-wh.md`. confidence: 1 CNCF/project source, last-confirmed 2026-06-14.
- Cilium uses a two-phase checkout pattern for remaining `pull_request_target` workflows: trusted base-branch code loads workflow/composite-action logic first, then untrusted PR code is checked out only as build context, with no scripts or composite actions loaded from the untrusted checkout. Source: `raw/2026-06-14-rss-cncf-securing-ci-cd-for-an-open-source-project-controlling-who-runs-wh.md`. confidence: 1 source, last-confirmed 2026-06-14.
- Cilium protects CI configuration with CODEOWNERS so changes under `.github/`, workflow files, and CI automation config require review from security/CI-owner teams. Source: `raw/2026-06-14-rss-cncf-securing-ci-cd-for-an-open-source-project-controlling-who-runs-wh.md`. confidence: 1 source, last-confirmed 2026-06-14.
- GitHub Actions is resuming minimum-version enforcement for self-hosted runners on github.com and GitHub Enterprise Cloud with Data Residency: runners must be at least `2.329.0` to register with the new platform and must install each new runner release within 30 days to keep executing jobs. Source: `raw/2026-06-14-rss-github-changelog-actions-github-actions-minimum-version-enforcement-ti.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-14.
- GitHub says full enforcement begins on 2026-07-31 for GitHub Enterprise Cloud with Data Residency and on 2026-09-25 for GitHub Enterprise Cloud, with temporary brownouts before those dates. Source: `raw/2026-06-14-rss-github-changelog-actions-github-actions-minimum-version-enforcement-ti.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-14.
  - superseded-by: [September 29 enforcement update](#2026-09-29-runner-enforcement-moves-to-september-29-with-distinct-eligibility-checks); timestamp: 2026-09-29T10:06:54-04:00; reason: the September 28 GitHub announcement moves Enterprise Cloud full enforcement from September 25 to September 29. This supersedes only that date, not the Data Residency schedule or the registration threshold. [captured source](../raw/2026-09-29-rss-github-runner-registration-and-execution-minimums.md)
- GitHub added runner version data to REST/audit-log surfaces for runner inventory and upgrade planning, but audit-log registration events are not a complete inventory of all connected runners. Source: `raw/2026-06-14-rss-github-changelog-actions-github-actions-minimum-version-enforcement-ti.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-14.
- SafeDep's Miasma analysis reinforces that custom GitHub Actions, semver action tags, OIDC trusted publishing, deployment environments, and workflow permissions can be attacked as one supply-chain surface when credentials or repository write access are compromised. Source: `raw/2026-06-14-rss-safedep-inside-the-miasma-software-supply-chain-attack-toolkit-real-ti.md`. confidence: 1 security-research source, last-confirmed 2026-06-14.

### Typed entities
- project: Cilium
- bot: Ariane
- workflow trigger: PR comment `/test`
- pattern: two-phase checkout
- trigger: `pull_request_target`
- control: CODEOWNERS for `.github/`
- platform: GitHub Actions self-hosted runners
- runner version: `2.329.0`
- enforcement date: 2026-07-31 GitHub Enterprise Cloud with Data Residency
- enforcement date: 2026-09-25 GitHub Enterprise Cloud
  - superseded-by: [September 29 enforcement update](#2026-09-29-runner-enforcement-moves-to-september-29-with-distinct-eligibility-checks); timestamp: 2026-09-29T10:06:54-04:00; reason: the September 28 GitHub announcement moves Enterprise Cloud full enforcement from September 25 to September 29. This supersedes only that date, not the Data Residency schedule or the registration threshold. [captured source](../raw/2026-09-29-rss-github-runner-registration-and-execution-minimums.md)
- control: runner auto-update
- threat: semver action tag hijacking
- control: OIDC trusted publishing

### Explicit relationships
- Comment-triggered CI depends-on identity checks and a hand-curated workflow allowlist to avoid arbitrary external users triggering expensive or privileged jobs.
- `pull_request_target` workflows depend-on a strict boundary between trusted workflow logic and untrusted PR content.
- CODEOWNERS complements workflow review by ensuring CI/security owners see changes to automation code.
- Self-hosted runner reliability depends-on runner binary freshness, not just successful historical registration.
- Runner brownouts are an early warning mechanism before enforcement blocks registration or job execution.
- Action tag integrity, deployment environments, OIDC tokens, and workflow permissions form one CI supply-chain trust boundary.

### HoneyDrunk implications
- Audit HoneyDrunk comment-triggered workflows for trigger identity, allowed workflow set, dependency workflows, and cost/credential blast radius.
- Keep any `pull_request_target` workflow under a documented trusted/untrusted checkout boundary; scanners are noisy, so the workflow should explain why the pattern is safe if retained.
- Add or verify CODEOWNERS coverage for `.github/`, workflows, composite actions, reusable workflows, agentic workflow configs, and CI trigger bot config.
- Inventory self-hosted runners now and ensure auto-update or a manual upgrade cadence satisfies GitHub's 30-day runner update requirement before the 2026 enforcement windows.
- Treat action version tags as mutable supply-chain assets. Prefer SHA pinning or internal controlled action mirrors for high-impact workflows.

### Privacy and quality notes
- Privacy filter: SafeDep attack mechanics were reduced to CI control classes; no exploit strings or destructive instructions were copied.
- Quality posture: GitHub changelog is authoritative for enforcement timing. CNCF/Cilium is strong practice evidence but should be adapted to HoneyDrunk's smaller repo/fleet scale.

## 2026-06-16 compile additions: deterministic Terraform auto-apply

### Source-backed claims
- Ricard Bejarano argues that Terraform plan review can bottleneck at higher velocity, but AI review cannot fully replace deterministic production infrastructure review because it is nondeterministic, may violate audit requirements, and weakens accountability. Source: `raw/2026-06-16-web-bejarano-safe-terraform-auto-apply-with-conftest.md`. confidence: 1 practitioner source, last-confirmed 2026-06-16.
- The source describes exporting Terraform plans to JSON and using conftest/Open Policy Agent/Rego to deterministically allow or deny auto-apply based on explicit policy such as allowed actions, resource types, changed fields, blast-radius thresholds, and environment tags. Source: `raw/2026-06-16-web-bejarano-safe-terraform-auto-apply-with-conftest.md`. confidence: 1 practitioner source, last-confirmed 2026-06-16.
- The source frames deterministic policy-as-code gates as increasingly important when AI agents can propose or execute infrastructure changes, because an auditable policy boundary can preserve both velocity and confidence. Source: `raw/2026-06-16-web-bejarano-safe-terraform-auto-apply-with-conftest.md`. confidence: 1 practitioner source, last-confirmed 2026-06-16.

### Typed entities
- tool: Terraform
- tool: conftest
- engine: Open Policy Agent / OPA
- language: Rego
- artifact: Terraform plan JSON
- control: policy-as-code auto-apply gate
- concept: infrastructure blast radius

### Explicit relationships
- Terraform auto-apply safety depends-on explicit structured policy, not free-form review impressions.
- Conftest uses OPA/Rego to evaluate Terraform plan JSON before apply.
- AI infrastructure agents increase the value of deterministic plan gates because agent judgment does not satisfy reproducibility or accountability by itself.

### HoneyDrunk implications
- If HoneyDrunk adds Terraform automation, start with deny-by-default plan JSON policies and allow only low-blast-radius changes with versioned tests.
- Keep human approval for production updates/deletes, IAM/security changes, database/network changes, or large blast-radius plans until policy evidence justifies narrower automation.
- Include the policy result, plan summary, and responsible human/agent identity in run receipts.

### Quality notes
- Practitioner source with concrete pattern. Validate against HoneyDrunk providers and Terraform module conventions before enabling auto-apply.

## 2026-06-17 compile additions: Code Quality GA and Copilot metric coverage

### Source-backed claims
- GitHub Code Quality is scheduled to become generally available as a paid product on 2026-07-20, priced at $10 per active committer per month on enabled repositories plus usage-based billing for AI-powered capabilities such as Copilot code review, AI-assisted detection, and Copilot Autofix. Source: `raw/2026-06-17-web-github-blog-github-code-quality-generally-available-july-20-2026-github-changelog.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-17.
- Deterministic CodeQL maintainability and reliability scans for Code Quality consume GitHub Actions minutes rather than AI usage charges. Source: `raw/2026-06-17-web-github-blog-github-code-quality-generally-available-july-20-2026-github-changelog.md`. confidence: 1 source, last-confirmed 2026-06-17.
- Code Quality GA adds organization-wide deployment, organization-level dashboards, coverage enforcement through rulesets, quality scoring, and APIs for enablement and finding management; it is available for GitHub Enterprise Cloud and Team, not GitHub Enterprise Server. Source: `raw/2026-06-17-web-github-blog-github-code-quality-generally-available-july-20-2026-github-changelog.md`. confidence: 1 source, last-confirmed 2026-06-17.
- GitHub Copilot usage metrics now include server-side telemetry in addition to client-side IDE/client telemetry, increasing active-user and DAU coverage when client telemetry is missing. Source: `raw/2026-06-17-web-github-blog-copilot-usage-metrics-now-include-more-of-your-active-users-github-changelog.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-17.
- Server-side Copilot telemetry currently improves top-level active-user counts but does not yet provide the rich per-interaction breakdowns such as IDE, feature, model, and lines-of-code activity, so more usage can appear unattributed in dimensional reports. Source: `raw/2026-06-17-web-github-blog-copilot-usage-metrics-now-include-more-of-your-active-users-github-changelog.md`. confidence: 1 source, last-confirmed 2026-06-17.

### Typed entities
- product: GitHub Code Quality
- feature: Code Quality quality gates
- feature: Code Quality coverage rulesets
- feature: Code Quality APIs
- tool: CodeQL
- product: GitHub Copilot usage metrics API
- signal: server-side Copilot telemetry
- metric: daily active users / DAU

### Explicit relationships
- Code Quality billing depends-on enabled repositories and active committers, while AI-powered features add usage-based consumption.
- Deterministic CodeQL analysis complements AI-powered code-quality review by consuming Actions minutes rather than model usage.
- Copilot usage metrics now combine client and server telemetry, reducing missing-user gaps but increasing unattributed activity until richer server-side dimensions land.

### HoneyDrunk implications
- Before 2026-07-20, decide which HoneyDrunk repos should keep Code Quality enabled and what active-committer cost envelope is acceptable.
- Treat Copilot usage reports before and after this telemetry change as non-identical time series; DAU may rise because reporting improved, not because behavior changed.
- For code-quality gates, separate deterministic CodeQL/coverage rules from AI review spend so CI costs and model usage are budgeted independently.

### Quality notes
- GitHub changelog sources are authoritative for GitHub product timing and pricing as captured. Billing and availability can change; recheck before procurement or org-wide enablement.

## 2026-06-19 compile additions: trigger admission, Copilot review instructions, and unsafe checkout defaults

### Source-backed claims
- GitHub workflow execution protections are in public preview for enterprises, organizations, and repositories, using rulesets to allow or block workflow triggers by actor and event before a run starts. Source: `raw/2026-06-19-web-github-blog-control-who-and-what-triggers-github-actions-workflows.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-19.
  - superseded-by: [September GA evidence](github-actions-platform-operations.md#2026-09-19-workflow-execution-protections-reach-general-availability); timestamp: 2026-09-19T12:19:43-04:00; reason: the September 17 official announcement is newer than the June preview announcement. Prior preview wording is retained as historical evidence; the release-status claim is superseded. confidence: 1 source, last-confirmed 2026-09-19 (archived capture reviewed). [captured source](../raw/2026-09-18-rss-github-workflow-execution-protections-ga.md)
- Actor rules can distinguish users, repository roles, GitHub Apps, Copilot, and Dependabot; event rules can permit or block events such as `push`, `pull_request`, `pull_request_target`, and `workflow_dispatch`. Source: `raw/2026-06-19-web-github-blog-control-who-and-what-triggers-github-actions-workflows.md`. confidence: 1 source, last-confirmed 2026-06-19.
- `actions/checkout` v7 refuses fork pull request head or merge commits in `pull_request_target` and selected fork-PR `workflow_run` contexts by default, with an explicit `allow-unsafe-pr-checkout` opt-out for reviewed exceptions. Source: `raw/2026-06-19-web-github-blog-safer-pull-request-target-defaults-for-github-actions-checkout.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-19.
- GitHub says same-repository pull requests and ordinary `pull_request` event behavior are not changed by the `actions/checkout` v7 protection, and manual checkout of untrusted code with `git` or `gh` remains outside the protection. Source: `raw/2026-06-19-web-github-blog-safer-pull-request-target-defaults-for-github-actions-checkout.md`. confidence: 1 source, last-confirmed 2026-06-19.
- Copilot code review now reads root-level `AGENTS.md` files automatically and uses relevant instructions when generating review feedback; the change is generally available. Source: `raw/2026-06-19-web-github-blog-copilot-code-review-agents-md-support-and-ui-improvements.md`; page: [[github-copilot-and-app-token-changes]]. confidence: 1 GitHub changelog source, last-confirmed 2026-06-19.

### Typed entities
- feature: GitHub workflow execution protections
- framework: GitHub rulesets
- rule type: actor rule
- rule type: event rule
- event: `pull_request_target`
- event: `workflow_dispatch`
- action: `actions/checkout` v7
- input: `allow-unsafe-pr-checkout`
- file: `AGENTS.md`
- product: Copilot code review

### Explicit relationships
- Workflow execution protections use central rulesets to supersede per-workflow trigger trust for covered actor/event admission.
- `actions/checkout` v7 prevents one common pwn-request pattern but does not block all untrusted code execution inside privileged events.
- `allow-unsafe-pr-checkout` creates an explicit review marker for privileged fork-PR checkout exceptions.
- Copilot code review depends-on repository-level `AGENTS.md` context for convention-aware review feedback.

### HoneyDrunk implications
- Put workflow execution protections into evaluate mode for HoneyDrunk org/repo policies before enforcement so blocked runs are visible without breaking CI.
- Search for `pull_request_target`, `workflow_run`, `github.event.pull_request.head.sha`, `refs/pull/`, and `allow-unsafe-pr-checkout` before July 2026 backport behavior changes affect workflows.
- Treat `AGENTS.md` as review-runtime policy because GitHub Copilot now consumes it directly.

### Quality notes
- GitHub changelog sources are authoritative for feature existence. Public-preview controls and checkout backport behavior should be verified live before org-wide policy changes.

## 2026-06-21 compile additions: custom image layering

### Source-backed claims
- GitHub Actions custom images can now be built from other custom images, enabling layered runner-image workflows where teams maintain a shared base image and build team-specific images on top. Source: `raw/2026-06-21-web-github-changelog-actions-build-custom-images-from-custom-images-github.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-21.

### Typed entities
- platform: GitHub Actions
- feature: custom images from custom images
- concept: layered runner image
- concept: shared base image

### Explicit relationships
- Layered custom images complement runner standardization by separating shared tooling from team-specific dependencies.
- Custom runner images depend-on image-generation pipeline governance, provenance, patch cadence, and storage/cost controls.

### HoneyDrunk implications
- If HoneyDrunk adopts custom GitHub-hosted images, define base-image ownership, rebuild cadence, vulnerability scanning, and per-team layering rules before broad rollout.

### Quality notes
- GitHub changelog source is authoritative for feature existence; live availability, pricing, and enterprise plan constraints should be verified before implementation.

## 2026-06-28 compile additions: parallel steps and runner group controls

### Source-backed claims
- GitHub Actions now supports first-class parallel step execution through `background: true`, `wait`, `wait-all`, `cancel`, and `parallel`, preserving separate logs and execution instead of relying on shell backgrounding. Source: `raw/2026-06-28-rss-github-changelog-actions-actions-steps-can-now-be-run-in-parallel.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-28.
- GitHub describes parallel steps as useful for independent builds, background services that are stopped cleanly, and non-blocking work such as telemetry upload while packaging continues. Source: `raw/2026-06-28-rss-github-changelog-actions-actions-steps-can-now-be-run-in-parallel.md`. confidence: 1 source, last-confirmed 2026-06-28.
- GitHub-hosted runner controls now let organizations disable standard hosted-runner labels such as `ubuntu-latest` and add macOS runners to runner groups with group-level access and concurrency controls. Source: `raw/2026-06-28-rss-github-changelog-actions-more-control-over-your-github-hosted-runners.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-28.
- The hosted-runner control source says macOS runner groups can limit which organizations, repositories, or workflows use specific macOS runners, enforce concurrency limits, and route jobs through named groups; network configurations are not supported for macOS runners in the captured release. Source: `raw/2026-06-28-rss-github-changelog-actions-more-control-over-your-github-hosted-runners.md`. confidence: 1 source, last-confirmed 2026-06-28.

### Typed entities
- platform: GitHub Actions
- workflow keyword: `background`
- workflow keyword: `wait`
- workflow keyword: `wait-all`
- workflow keyword: `cancel`
- workflow keyword: `parallel`
- runner label: `ubuntu-latest`
- runner type: macOS GitHub-hosted runner
- control: runner group
- control: runner concurrency limit

### Explicit relationships
- Parallel steps complement job-level parallelism when independent work should share one job environment but maintain separate logs.
- Background service steps depend-on explicit `cancel` or wait behavior so long-running helpers do not leak across later workflow phases.
- Runner groups supersede ungoverned default-label use where cost, security, or capacity policy matters.
- Disabling standard hosted-runner labels depends-on workflows being updated to target approved runner groups.

### HoneyDrunk implications
- Use parallel steps only where artifacts, environment variables, caches, and working directories cannot race; backgrounding tests/builds without isolation can create nondeterministic CI failures.
- Consider runner groups for macOS or high-cost hosted runners so expense and access policy are explicit rather than inherited from default labels.
- Before disabling default hosted labels, audit all workflows and reusable workflows for direct `runs-on` assumptions.

### Quality notes
- GitHub changelog sources are authoritative for feature existence. Verify exact YAML behavior in a disposable workflow before broad migration.

## 2026-06-29 and 2026-07-03 compile additions: RHEL runners and read-only cache for untrusted triggers

### Source-backed claims
- GitHub-hosted larger runners now support Red Hat Enterprise Linux 9 and 10 images in public preview for Linux x64 partner images, intended as bases for custom images with required tools and dependencies. Source: `raw/2026-06-29-rss-github-changelog-actions-red-hat-enterprise-linux-runner-images-are-no.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-06-29.

superseded-by: [2026-11-23-rhel-larger-runner-images-move-from-preview-to-ga](#2026-11-23-rhel-larger-runner-images-move-from-preview-to-ga); timestamp: 2026-11-23T09:06:42-05:00; reason: The later first-party November 19 GA notice supersedes only this preview-stage assessment. The June preview claim and other cache claims are retained as history.

- GitHub now issues read-only Actions cache tokens to default-branch cache scopes for untrusted triggers that can be initiated without repository write permission, reducing cache-poisoning paths from `pull_request_target`, `issue_comment`, and fork-PR `workflow_run` cascades. Source: `raw/2026-07-03-web-github-changelog-read-only-actions-cache-for-untrusted-triggers-github-changel.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-07-03.
- The read-only cache change preserves restores but blocks saves for affected runs; workflows that need cache writes should use trusted events such as `push`, `schedule`, or `workflow_dispatch` to seed caches. Source: `raw/2026-07-03-web-github-changelog-read-only-actions-cache-for-untrusted-triggers-github-changel.md`. confidence: 1 source, last-confirmed 2026-07-03.

### Typed entities
- runner image: Red Hat Enterprise Linux 9
- runner image: Red Hat Enterprise Linux 10
- control: read-only Actions cache token
- event: `pull_request_target`
- event: `issue_comment`
- event: `workflow_run`
- action: `actions/cache`

### Explicit relationships
- RHEL hosted images complement custom runner-image strategy when enterprise Linux parity matters.
- Read-only cache tokens supersede prior broad cache write access for untrusted default-branch contexts.
- Trusted cache-seeding workflows complement untrusted read-only restore workflows when performance still matters.

### HoneyDrunk implications
- Do not rely on cache saves from untrusted default-branch contexts; seed caches from trusted workflows if cache performance is needed.
- Audit any workflow expecting `actions/cache` saves under `pull_request_target`, comment-triggered, or fork `workflow_run` paths.
- RHEL runners are scouting material unless HoneyDrunk needs Red Hat parity for build, support, or customer environment reasons.

### Quality notes
- GitHub changelog sources are authoritative for feature existence. Test affected workflow warnings before assuming cache behavior.

## 2026-07-04 compile additions: Copilot CLI with `GITHUB_TOKEN`

### Source-backed claims
- GitHub Copilot CLI can now authenticate inside GitHub Actions using the workflow `GITHUB_TOKEN` instead of a personal access token, provided the workflow grants `copilot-requests: write`. Source: `raw/2026-07-04-web-copilot-cli-no-longer-needs-a-personal-access-token-in-github-actions-github-c.md`; page: [[github-copilot-and-app-token-changes]]. confidence: 1 GitHub changelog source, last-confirmed 2026-07-04.
- In organization-owned repositories, Copilot CLI usage through this path is billed directly to the organization when the relevant Copilot policy is enabled; user-level budgets do not apply to organization-billed workflow sessions. Source: `raw/2026-07-04-web-copilot-cli-no-longer-needs-a-personal-access-token-in-github-actions-github-c.md`. confidence: 1 source, last-confirmed 2026-07-04.

### Typed entities
- product: GitHub Copilot CLI
- token: `GITHUB_TOKEN`
- permission: `copilot-requests: write`
- control: organization Copilot policy
- control: cost center
- control: session limit

### Explicit relationships
- Built-in workflow authentication supersedes PAT secret storage for Copilot CLI automation in supported Actions jobs.
- Copilot CLI Actions usage depends-on both workflow permissions and Copilot org billing policy.

### HoneyDrunk implications
- Remove PAT-based Copilot CLI Actions patterns where this supported `GITHUB_TOKEN` path works.
- Before adding Copilot CLI to scheduled or matrix workflows, set a session limit and record org/cost-center ownership.

### Quality notes
- GitHub source is authoritative for the changelog item. Verify CLI version, policy availability, and permission syntax in a disposable workflow before broad rollout.

## 2026-08-12 compile additions: held public workflow runs and same-repository action references

### Source-backed claims
- GitHub Actions now automatically holds certain potentially malicious workflow runs in public repositories on github.com before they start, requiring a write collaborator to review and approve through an authenticated web session. Source: `raw/2026-08-12-rss-github-changelog-actions-github-actions-holds-potentially-malicious-wo.md`; page: [[ai-coding-agent-security]]. confidence: 1 GitHub changelog source, last-confirmed 2026-08-12.
- The held-workflow control applies to public repositories on github.com and does not apply to GitHub Enterprise Server in the captured changelog. Source: `raw/2026-08-12-rss-github-changelog-actions-github-actions-holds-potentially-malicious-wo.md`. confidence: 1 source, last-confirmed 2026-08-12.
- GitHub Actions can reference same-repository actions and reusable workflows with `uses: $/...`; GitHub resolves the reference to the workflow's own repository at the exact commit being executed and does not require a checkout for resolution. Source: `raw/2026-08-12-rss-github-changelog-actions-reference-same-repository-actions-with-self-r.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-08-12.
- The `$` same-repository reference is available wherever workspace-relative `./` action syntax works, including workflow steps, composite action steps, nested composition, and reusable workflow calls, and requires Actions runner 2.336.0 or newer. Source: `raw/2026-08-12-rss-github-changelog-actions-reference-same-repository-actions-with-self-r.md`. confidence: 1 source, last-confirmed 2026-08-12.

### Typed entities
- platform: GitHub Actions
- control: held potentially malicious workflow run
- reviewer role: write collaborator
- repository class: public repository on github.com
- syntax: `uses: $/...`
- syntax: workspace-relative `./`
- runtime: Actions runner 2.336.0+
- artifact: reusable workflow
- artifact: composite action

### Explicit relationships
- Held workflow runs complement fork and untrusted-trigger controls by adding a pre-start review gate for suspicious public-repository executions.
- Same-repository `$` references supersede brittle checkout-relative patterns when a workflow wants the action/reusable workflow from its own exact commit.
- `$` references complement SHA-pinning policy because they avoid branch/tag drift while keeping internal composition readable.

### HoneyDrunk implications
- For public HoneyDrunk repos, document who reviews held workflow runs and what evidence is needed before approval.
- Consider `$` references for same-repo internal actions/reusable workflows after runner versions are confirmed; this may reduce self-reference drift in shared workflow composition.
- Do not assume the held-workflow control protects private repositories or GHES without direct product verification.

### Quality notes
- GitHub changelog sources are authoritative for feature existence. Validate behavior in representative workflows before sweeping YAML migrations.

## 2026-08-13 compile additions: CodeQL default setup configuration at scale

### Source-backed claims
- GitHub code scanning default setup can now merge a repository property named `github-codeql-config-file` with built-in defaults, allowing teams to add CodeQL queries, exclude paths, and set threat models without maintaining an Actions workflow in every repository. Source: `raw/2026-08-13-web-customize-code-scanning-default-setup-at-scale-github-changelog.md`; page: [[ai-coding-agent-security]]. confidence: 1 GitHub changelog source, last-confirmed 2026-08-13.
- Repository properties can provide organization-wide defaults and control whether repositories may override the config-file reference, including references to configuration files in another repository. Source: `raw/2026-08-13-web-customize-code-scanning-default-setup-at-scale-github-changelog.md`. confidence: 1 source, last-confirmed 2026-08-13.
- Private central configuration repositories can be made available to default setup through an organization `Git Source` private registry instead of a workflow-managed token. Source: `raw/2026-08-13-web-customize-code-scanning-default-setup-at-scale-github-changelog.md`. confidence: 1 source, last-confirmed 2026-08-13.

### Typed entities
- product: GitHub code scanning default setup
- tool: CodeQL
- repository property: `github-codeql-config-file`
- config: CodeQL configuration file
- control: organization repository properties
- access mechanism: `Git Source` private registry

### Explicit relationships
- `github-codeql-config-file` complements default setup by adding advanced configuration without per-repo workflow files.
- Organization repository properties supersede ad hoc per-repo CodeQL configuration where a central baseline is needed.
- Private CodeQL config access depends-on registry-style Git Source authorization rather than broad workflow token plumbing.

### HoneyDrunk implications
- If HoneyDrunk centralizes CodeQL policy, prefer a reviewed shared config repository and repository-property rollout over duplicated workflow YAML.
- Decide which repos may override central CodeQL config before enforcement; exceptions should carry owner and reason metadata.

### Quality notes
- GitHub changelog is authoritative for feature existence. Verify API/UI behavior and GHES timing before org-wide rollout.

## 2026-08-14 compile additions: MTP GitHub reporting

### Source-backed claims
- Microsoft.Testing.Platform's `--report-gh` can emit GitHub Actions annotations, log groups, and job summaries so failed tests surface on the workflow and PR without downloading artifacts. Source: `raw/2026-08-14-rss-net-blog-test-reporting-in-microsoft-testing-platform-from-red-build-t.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 .NET Blog source, last-confirmed 2026-08-14.

### Typed entities
- option: `--report-gh`
- platform: Microsoft.Testing.Platform
- provider: GitHub Actions
- artifact: workflow annotation
- artifact: job summary

### Explicit relationships
- GitHub-native test annotations complement artifact reports by moving failure evidence into reviewer-visible surfaces.
- MTP reporting complements agent-assisted CI triage by reducing log scraping and exposing structured failure context to reviewers.

### HoneyDrunk implications
- For .NET GitHub Actions CI, evaluate MTP `--report-gh` on one test project before repo-wide rollout so annotation noise and report usefulness are visible.

### Quality notes
- Microsoft source is authoritative for the MTP feature. Verify package compatibility in representative workflows.

## 2026-08-17 compile additions: Kubernetes microservice CI/CD controls

### Source-backed claims
- Microsoft Learn's AKS microservices CI/CD article recommends path-filtered validation builds, fuller PR builds with SAST and image scans, per-microservice release branches, versioned container images and Helm charts, explicit approvals, and independent release pipelines per service. Source: `raw/2026-08-17-web-microservices-ci-cd-pipeline-on-kubernetes-with-azure-devops-and-helm.md`; page: [[kubernetes-platform-governance-and-cicd]]. confidence: 1 Microsoft Learn architecture source, last-confirmed 2026-08-17.
- The same source says GitHub Actions is a viable alternative to Azure Pipelines for AKS CI/CD and specifically calls out OIDC authentication, environments/protection rules, container scanning actions, and deployment branches as relevant controls. Source: `raw/2026-08-17-web-microservices-ci-cd-pipeline-on-kubernetes-with-azure-devops-and-helm.md`. confidence: 1 source, last-confirmed 2026-08-17.

### Typed entities
- platform: GitHub Actions
- platform: Azure Pipelines
- service: Azure Kubernetes Service / AKS
- deployment package: Helm chart
- control: OIDC authentication
- control: GitHub environments
- control: deployment branches
- scanner: Trivy
- scanner/control: Microsoft Defender for DevOps

### Explicit relationships
- Per-service path filters and release branches complement monorepo CI by reducing unrelated build/deploy triggers.
- Full PR builds depend-on SAST, unit tests, container-image build, and image vulnerability scans before merge.
- GitHub Actions OIDC supersedes stored Azure secrets for AKS deployment workflows when configured correctly.
- GitHub environments and protection rules complement Kubernetes deployment approvals by binding reviewer gates to deployment targets.

### HoneyDrunk implications
- If HoneyDrunk uses GitHub Actions for AKS, prefer OIDC and environment protection rules over long-lived Azure deployment secrets.
- Keep release images and Helm charts versioned by immutable tags or digests; avoid `latest` in production deployment paths.

### Quality notes
- Microsoft Learn is architecture guidance. Validate exact workflow syntax, permission names, and GitHub plan support before migration.

## 2026-08-20 compile additions: CodeQL 2.26.3 and credential revocation

### Source-backed claims
- GitHub CodeQL 2.26.3 adds JavaScript/TypeScript/Vue source modeling, Sails Action2 input modeling, response threat-model promise tracking, Windows Registry C/C++ flow sources, and several GitHub Actions query accuracy improvements. Source: `raw/2026-08-20-web-github-changelog-codeql-2-26-3-improves-github-actions-queries-and-jav.md`; page: [[ai-coding-agent-security]]. confidence: 1 GitHub changelog source, last-confirmed 2026-08-20.
- The same CodeQL release recognizes untrusted data in `github.event.merge_group`, removes the `codeql.actions.security.SelfHostedQuery` module because runner labels cannot reliably distinguish self-hosted from managed runners, and improves cache-poisoning, output-clobbering, untrusted-checkout, envvar-injection, and schedule-trigger classification. Source: `raw/2026-08-20-web-github-changelog-codeql-2-26-3-improves-github-actions-queries-and-jav.md`. confidence: 1 source, last-confirmed 2026-08-20.
- GitHub credential revocation now supports token-type-specific SSO deauthorization and user-level credential revocation/deletion at enterprise and organization scope, with audit-log capture and affected-user email notifications. Source: `raw/2026-08-20-web-github-changelog-credential-revocation-and-deauthorization-by-token-ty.md`; page: [[ai-coding-agent-security]]. confidence: 1 GitHub changelog source, last-confirmed 2026-08-20.

### Typed entities
- tool/version: CodeQL 2.26.3
- event payload: `github.event.merge_group`
- removed module: `codeql.actions.security.SelfHostedQuery`
- query: `actions/output-clobbering/high`
- query: `actions/cache-poisoning/poisonable-step`
- query: `actions/untrusted-checkout/critical`
- query: `actions/envvar-injection/critical`
- control: token-type-specific deauthorization
- control: token-type-specific revocation
- credential type: PAT
- credential type: SSH key
- credential type: OAuth app token
- credential type: GitHub App user access token

### Explicit relationships
- CodeQL query accuracy depends-on GitHub's current trigger/cache semantics and cannot rely on runner-label heuristics for self-hosted-runner classification.
- Code scanning improvements complement Actions hardening by surfacing merge-queue, checkout, cache, and environment-variable risk more accurately.
- Token-type credential revocation complements incident response by reducing blast radius and preserving trusted credential types where appropriate.

### HoneyDrunk implications
- If HoneyDrunk maintains custom CodeQL Actions queries, check for `SelfHostedQuery` usage before upgrading query packs.
- Review merge-queue and Actions cache findings after CodeQL 2.26.3 lands; alert shape may change for existing workflows.
- Add token-type credential revocation to GitHub incident-response notes so responders can target PAT, SSH, OAuth, or GitHub App user access tokens.

### Quality notes
- GitHub changelog sources are authoritative for feature existence. Verify GHES availability and custom query compatibility before relying on these changes in enterprise-hosted environments.

## 2026-08-21 compile additions: Code Quality Actions path and Windows 11 arm64 VS2026 runners

### Source-backed claims
- GitHub Code Quality now has a dedicated GitHub Actions workflow path, `dynamic/github-code-quality/codeql`, and actor, `github-code-quality`, so run history and Actions usage reports can distinguish Code Quality runs from code scanning runs. Source: `raw/2026-08-21-rss-github-changelog-actions-separate-github-actions-path-for-github-code-.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-08-21.
- GitHub says Code Quality itself does not require repository reconfiguration, but scripts, dashboards, workflow filters, and usage or billing reports that assumed `dynamic/github-code-scanning/codeql` or `github-advanced-security` for Code Quality need updates. Source: `raw/2026-08-21-rss-github-changelog-actions-separate-github-actions-path-for-github-code-.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-08-21.
- GitHub's Windows 11 arm64 image with Visual Studio 2026 is generally available on standard and larger GitHub-hosted runners under `runs-on: windows-11-vs2026-arm`. Source: `raw/2026-08-21-rss-github-changelog-actions-windows-11-arm64-vs2026-image-generally-avail.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-08-21.
- GitHub will gradually move the existing `windows-11-arm` image to Visual Studio 2026 by default from 2026-09-21 through 2026-09-30, and warns that workflows depending on Visual Studio 2022 may break. Source: `raw/2026-08-21-rss-github-changelog-actions-windows-11-arm64-vs2026-image-generally-avail.md`. confidence: 1 source, last-confirmed 2026-08-21.

### Typed entities
- product: GitHub Code Quality
- platform: GitHub Actions
- workflow path: `dynamic/github-code-quality/codeql`
- prior workflow path: `dynamic/github-code-scanning/codeql`
- actor: `github-code-quality`
- prior actor: `github-advanced-security`
- runner label: `windows-11-vs2026-arm`
- runner label: `windows-11-arm`
- toolchain: Visual Studio 2026
- toolchain: Visual Studio 2022
- date/decision: 2026-09-21 Windows 11 arm64 VS2026 migration begins
- date/decision: 2026-09-30 Windows 11 arm64 VS2026 migration completes

### Explicit relationships
- Code Quality billing and usage reporting now depends-on the dedicated Code Quality Actions path and actor rather than the older code scanning path and Advanced Security actor.
- `windows-11-vs2026-arm` complements migration testing by letting teams opt into the Visual Studio 2026 arm64 image before `windows-11-arm` changes default behavior.
- The Visual Studio 2026 arm64 migration supersedes implicit Visual Studio 2022 assumptions on `windows-11-arm` after the rollout window.

### HoneyDrunk implications
- Update any GitHub usage dashboards or Actions-cost scripts that separate code scanning, Code Quality, and Copilot/code-review runner spend by path or actor.
- Audit workflows that target `windows-11-arm` or custom arm64 larger runners before 2026-09-21; pin or migrate intentionally if Visual Studio 2022 tooling is required.

### Quality notes
- GitHub changelog sources are authoritative for captured feature posture. Verify live plan support and hosted-runner image contents before sweeping workflow changes.

## 2026-08-23 compile additions: GitHub.com August 17 incident

### Source-backed claims
- GitHub's status post says GitHub.com experienced elevated errors and latency on 2026-08-17 from 13:28 to 21:15 UTC across Issues, Pull Requests, APIs, Actions, and Copilot, with peak web/API error rates around 20% and archive/raw-content download errors around 50%. Source: `raw/2026-08-23-rss-tldr-devops-github-com-incident-5-minute-read.md`; page: [[ai-coding-agent-security]]. confidence: 1 GitHub Status incident report, last-confirmed 2026-08-23.
- The incident affected SAML/OIDC authentication, SCIM, Team Sync, and Actions workflows in GHEC with Data Residency that depended on public workflow step definitions hosted on GitHub.com. Source: `raw/2026-08-23-rss-tldr-devops-github-com-incident-5-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-23.
- GitHub attributes the immediate failure to network saturation on Central US load balancers after an Istio sidecar pod reached concurrency limits and autoscaling policy failed to account for sidecar limits; cascading HAProxy flow exhaustion degraded gateway authentication. Source: `raw/2026-08-23-rss-tldr-devops-github-com-incident-5-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-23.
- A latent VS Code retry bug amplified Copilot Token Service traffic from a normal 7-9K RPS to 70-100K RPS, delaying full recovery until retry behavior was mitigated and traffic was ramped back gradually. Source: `raw/2026-08-23-rss-tldr-devops-github-com-incident-5-minute-read.md`; page: [[distributed-systems-patterns]]. confidence: 1 source, last-confirmed 2026-08-23.
- GitHub follow-up actions include correcting autoscaling policies for service-mesh sidecar capacity, auditing Istio request/concurrency/scaling limits, reviewing gateway/client retry limits and backoff, addressing VS Code retry amplification, and improving load-balancer capacity monitoring and regional failover safeguards. Source: `raw/2026-08-23-rss-tldr-devops-github-com-incident-5-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-23.

### Typed entities
- platform: GitHub.com
- service: GitHub Actions
- service: GitHub Copilot Token Service
- service: GitHub APIs
- identity surface: SAML/OIDC
- identity surface: SCIM
- identity surface: Team Sync
- product class: GHEC with Data Residency
- component: Istio sidecar
- component: HAProxy
- region: Central US
- region: Northern Virginia
- client: VS Code
- failure mode: retry storm

### Explicit relationships
- GitHub Actions reliability depends-on GitHub.com availability even for data-residency workflows when public workflow step definitions are fetched from GitHub.com.
- Service-mesh sidecar capacity can become the scaling bottleneck when autoscaling policy watches host service limits but not sidecar limits.
- Client retry behavior can cause incident amplification when failed token operations enter high-rate loops.
- Regional failover complements load-balancer capacity monitoring but depends-on retry shaping and gradual ramp-up during recovery.

### HoneyDrunk implications
- For HoneyDrunk CI/CD, cache or pin critical third-party actions where feasible and plan for GitHub.com raw/archive/API failures during incidents.
- Review retry/backoff behavior in agents, CLIs, and token clients; optimistic retries without jitter or budgets can turn partial degradation into a self-inflicted outage.
- Incident runbooks should distinguish GitHub API, raw content, Actions, identity, and Copilot-token failures because mitigations and fallbacks differ.

### Quality notes
- GitHub Status is authoritative for this incident report. No subscription contact details, phone-country lists, or status-page UI scaffolding were promoted.

## 2026-08-24 compile additions: Docker Sandboxes in GitHub Agentic Workflows

### Source-backed claims
- Docker says GitHub Agentic Workflows added Docker Sandboxes as a supported agent runtime in July 2026, allowing a Copilot agent to run inside a disposable microVM with its own filesystem, network stack, and private Docker daemon while the outer GitHub Actions runner keeps ordinary workflow permissions and secrets boundaries. Source: `raw/2026-08-24-rss-docker-blog-run-ai-agents-in-github-actions-with-docker-sandboxes-dock.md`; page: [[ai-coding-agent-security]]. confidence: 1 Docker vendor source, last-confirmed 2026-08-24.
- In Docker's sample, the agent used a sandbox runtime with constrained network allowlists and a separate safe-output job that could open a draft PR containing only files under `src/**`; workflow files, scripts, dependencies, docs, and generated files were outside the allowed patch surface. Source: `raw/2026-08-24-rss-docker-blog-run-ai-agents-in-github-actions-with-docker-sandboxes-dock.md`. confidence: 1 source, last-confirmed 2026-08-24.

### Typed entities
- workflow: GitHub Agentic Workflows / `gh-aw`
- runtime: Docker Sandboxes / `docker-sbx`
- isolation: microVM
- component: private Docker daemon
- control: safe-output job
- control: file allowlist

### Explicit relationships
- Agentic CI sandboxing complements, but does not replace, GitHub Actions permission scoping and safe-output file allowlists.
- Private Docker daemons inside microVMs reduce host Docker socket blast radius for Testcontainers-style integration tests.

### HoneyDrunk implications
- If HoneyDrunk experiments with agentic CI, require both runtime isolation and output constraints; root inside a sandbox should not become write access across the repo or organization.
- Adapt Docker's draft-PR sample carefully because HoneyDrunk's standing publishing rules default PRs to ready-for-review when Codex publishes PRs directly.

### Quality notes
- Docker source is a vendor demo. Validate `gh-aw`, sandbox auth, runner support, billing, PR mode, and file allowlists locally before adopting.

## 2026-09-04 compile additions: Actions retention, runner deprecation API, and reusable workflow context

### Source-backed claims
- GitHub says that starting 2026-10-01, checks, workflow runs, and statuses will be subject to each repository or organization GitHub Actions retention setting, with the public-repository maximum remaining 90 days; the change is not retroactive to runs before the effective date. Source: `raw/2026-09-04-rss-github-changelog-actions-actions-retention-will-cover-checks-workflow-.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-09-04.
  - superseded-by: [[github-actions-platform-operations#2026-10-03: Expanded Actions retention is active; deleted data is not restored]], 2026-10-03T10:12:52-04:00. Reason: the preserved August source defines non-retroactivity as inability to restore previously evicted data, not exemption for pre-effective-date runs; the October notice confirms active cleanup. The prior exemption is unsupported. [August source](../raw/2026-09-04-rss-github-changelog-actions-actions-retention-will-cover-checks-workflow-.md); [October source](../raw/2026-10-02-rss-actions-retention-now-covers-checks-runs-and-statuses.md).
- GitHub's early September 2026 Actions update adds a REST API endpoint, `GET /actions/runners/deprecations/{version}`, for repository, organization, and enterprise owners to retrieve runner deprecation dates for a specified runner version. Source: `raw/2026-09-04-rss-github-changelog-actions-github-actions-early-september-2026-updates.md`. confidence: 1 GitHub changelog source, last-confirmed 2026-09-04.
- The same update adds a `vulnerability-alerts` `GITHUB_TOKEN` permission with `read` or `none`, allowing workflows to access Dependabot alert data without broad repository permissions. Source: `raw/2026-09-04-rss-github-changelog-actions-github-actions-early-september-2026-updates.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-09-04.
- Reusable workflows now receive job context fields including `job.workflow_ref`, `job.workflow_sha`, `job.workflow_repository`, and `job.workflow_file_path`, improving provenance and policy logic for centrally managed workflows; the captured changelog says these fields are unavailable on GitHub Enterprise Server. Source: `raw/2026-09-04-rss-github-changelog-actions-github-actions-early-september-2026-updates.md`. confidence: 1 source, last-confirmed 2026-09-04.

### Typed entities
- platform: GitHub Actions
- policy: Actions retention setting
- date: 2026-10-01 Actions retention coverage change
- API endpoint: `GET /actions/runners/deprecations/{version}`
- token permission: `vulnerability-alerts`
- context field: `job.workflow_ref`
- context field: `job.workflow_sha`
- context field: `job.workflow_repository`
- context field: `job.workflow_file_path`
- product caveat: GitHub Enterprise Server

### Explicit relationships
- Workflow run, status, and check history now depends-on Actions retention rather than older longer-lived defaults after 2026-10-01.
- Runner lifecycle governance can depend-on the deprecation API instead of manually tracking support dates.
- Dependabot alert access can use scoped `vulnerability-alerts` token permission, reducing the need for broader repository read scopes.
- Reusable workflow policy depends-on workflow source provenance; `workflow_sha` and `workflow_repository` make that provenance machine-readable in jobs.

### HoneyDrunk implications
- Before 2026-10-01, decide whether any Actions/check/status history must be exported for compliance, incident analysis, agent evals, or release provenance beyond repository retention.
- Add runner deprecation API polling to CI platform health checks if HoneyDrunk operates self-hosted or pinned runner versions.
- Prefer `vulnerability-alerts: read` over broad token permissions for workflows that only need Dependabot alert metadata.
- For centrally managed reusable workflows, log `workflow_ref`, `workflow_sha`, and `workflow_repository` in run receipts where provenance matters.

### Quality notes
- GitHub changelog sources are authoritative for GitHub.com feature posture. Verify GHES parity, retention settings, and API scopes before enterprise rollout.
## 2026-09-08 compile additions: issue-triggered workflow injection

### Source-backed claims
- Wiz reports Snowflake's `snowflake-connector-net` repository briefly exposed Jira credentials through a GitHub Actions workflow that ran on `issues: opened` and interpolated an untrusted issue title directly into shell; the vulnerable workflow was live from 2026-06-18 until same-day remediation after Wiz disclosure on 2026-06-23. Source: `raw/2026-09-08-rss-tldr-infosec-wiz-red-agent-finds-its-way-into-snowflake-s-internal-jir.md`; page: [[ai-coding-agent-security]]. confidence: 1 security-research/vendor source, last-confirmed 2026-09-08.
- The source says a seemingly protective condition referenced `github.event.pull_request` on an `issues` event, where it was null, so the condition allowed all issue openers; GitHub Advanced Security scanned the workflow revision but did not flag the injection. Source: `raw/2026-09-08-rss-tldr-infosec-wiz-red-agent-finds-its-way-into-snowflake-s-internal-jir.md`. confidence: 1 source, last-confirmed 2026-09-08.

### Typed entities
- workflow trigger: `issues: opened`
- context field: `github.event.issue.title`
- context field: `github.event.pull_request`
- repository: `snowflakedb/snowflake-connector-net`
- credential class: Jira token
- control: safe env var plus structured argument parsing

### Explicit relationships
- Event-context fields depend-on the triggering event shape; checks written for PR payloads can fail open on issue payloads.
- Direct expression interpolation into shell contradicts safe handling of untrusted GitHub metadata.
- GitHub Advanced Security complements but does not replace custom workflow linting for shell injection and event-shape assumptions.

### HoneyDrunk implications
- Add workflow review/lint coverage for direct `${{ github.event.* }}` use inside `run:` blocks, especially on issue/comment/PR-target events.
- Treat credentials reachable from public-triggered workflows as high-risk even when a scanner passes.

### Privacy and quality notes
- Payloads, callback details, and credentials were summarized rather than copied. Wiz is incident research with responsible-disclosure framing.

## 2026-09-10 cache-access controls

### Sources
- [GitHub Changelog: Control GitHub Actions cache access with cache mode](../raw/2026-09-10-rss-github-changelog-actions-control-github-actions-cache-access-with-cach.md)

### Typed entities
- `platform`: GitHub Actions
- `feature`: cache-mode
- `control`: workflow/job cache access mode
- `risk`: low-trust event cache poisoning

### Claims
- GitHub Actions `cache-mode` is generally available on all GitHub plans and lets maintainers set cache access at workflow or job scope to `read`, `write`, `write-only`, or `none`. confidence: 1 source, last-confirmed 2026-09-10
- Low-trust events such as `pull_request_target` default to read-only cache access; explicit write/write-only overrides are possible but are called out as dangerous by GitHub. confidence: 1 source, last-confirmed 2026-09-10
- Job-level cache-mode settings supersede workflow-level settings, and reusable workflows cannot gain more cache access than the caller grants. confidence: 1 source, last-confirmed 2026-09-10

superseded-by: [explicit caller-limit qualification](#2026-10-27-cache-authority-follows-explicit-caller-limits-and-trigger-scope); timestamp: 2026-10-27T10:10:17-04:00; reason: The newer detailed official reference says only an explicit caller mode is a ceiling. Without one, a callee can request write despite a low-trust read default; preserve the earlier wording but narrow its unconditional reading, including the earlier caller-authority relationship statement.

### Explicit relationships
- `cache-mode` uses explicit permission values to reduce implicit cache write authority in GitHub Actions.
- Reusable workflows depend-on caller-granted cache authority and cannot escalate cache access beyond the caller.
- Low-trust pull-request events contradict the assumption that cache writes are safe by default.

### HoneyDrunk implications
- Set untrusted PR and issue/comment-triggered workflows to `read` or `none` cache access unless a reviewed build path needs write authority.
- Audit reusable workflow callers and callees together because the effective cache boundary is caller-constrained.

### Quality notes
- Official GitHub changelog evidence is authoritative for feature availability, but repository-level adoption still needs local workflow review.

## 2026-09-11 Xcode 27 macOS runner image update

Historical status and preview-specific advice retained below. superseded-by: [October GA status](#2026-10-17-xcode-27-runner-graduation-supersedes-the-preview-status), 2026-10-17T10:08:57-04:00. Reason: the newer official October 15 announcement explicitly graduates the same labels from preview to GA; arm64-only scope remains. Local build validation is still required.

### Sources
- [GitHub Changelog: Xcode 27 runner image now runs on macOS 27](../raw/2026-09-11-rss-github-changelog-actions-xcode-27-runner-image-now-runs-on-macos-27.md)

### Typed entities
- `platform`: GitHub Actions
- `runner image`: Xcode 27
- `runner OS`: macOS 27
- `label`: `xcode-27`
- `label`: `xcode-27-xlarge`
- `architecture`: arm64

### Claims
- GitHub's Xcode 27 hosted runner image now runs on macOS 27 in public preview; it previously ran on macOS 26. confidence: 1 GitHub changelog source, last-confirmed 2026-09-11
- Workflow targeting labels stay `xcode-27` and `xcode-27-xlarge`, and the image runs on arm64 macOS runners only. confidence: 1 GitHub changelog source, last-confirmed 2026-09-11

### Explicit relationships
- Apple build validation depends-on runner image OS version as well as Xcode version.
- Stable workflow labels can hide underlying image drift when the OS changes behind an existing label.

### HoneyDrunk implications
- If HoneyDrunk adds Apple/iOS/macOS build workflows, pin or smoke-test Xcode 27 runner behavior before relying on public-preview macOS 27 images.
- Record runner image and OS version in release receipts where Apple toolchain reproducibility matters.

### Quality notes
- GitHub changelog source is authoritative for GitHub-hosted runner posture. Public preview image behavior needs local build validation before production reliance.

## 2026-09-15: Test-selection freshness and listener state

### Typed entities

project: Anthropic; concept: test impact analysis; concept: result journal; concept: stateless listener; concept: ingestion lag.

### Claims and evidence

- Anthropic reports 25-fold CI job growth over six months overwhelming test-result ingestion. Stale selection history produced poor test choices, including repeated flaky-test selection; this was distinct from tests never running. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-anthropic-test-impact-analysis-scaling.md)
- Its redesign moves results to a journal in an external in-memory store, with stateless listeners appending and a separate consumer aggregating per-test history. The account recommends comparing input/output counts and monitoring lag, and reports increased operating cost. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-anthropic-test-impact-analysis-scaling.md)

### Explicit relationships

Test selection depends-on fresh result history. Stateless listeners use external state placement for horizontal scaling; [[distributed-systems-patterns]] covers coordination and recovery.

### Decision and quality notes

First-person infrastructure case. Organization-specific growth and sizing are not universal capacity requirements; freshness and recovery need local measurement. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Do HoneyDrunk test-selection pipelines measure result-ingestion completeness and lag, and where should journal and aggregation state live under load? See [[indexes/gaps]].


## 2026-09-19: Workflow execution protections reach general availability

### Typed entities

project: GitHub Actions; concept: workflow execution protection; concept: actor/event allowlist; concept: evaluate mode; concept: pull_request_target.

### Claims and evidence

- The September 17 GitHub announcement promotes workflow execution protections to general availability at enterprise, organization, and repository scopes. Actor/event allowlists run before execution; added controls target individual workflow files and provide policy insights and REST management. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-github-workflow-execution-protections-ga.md)
- Evaluate mode exposes would-be blocked runs before enforcement. The source announces a default pull_request_target restriction for public repositories without an applicable event policy, initially evaluated without blocking, with November 2, 2026 enforcement scheduled for affected repositories using the prior default policy. Private/internal repositories are excluded from this default. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-github-workflow-execution-protections-ga.md)
  - superseded-by: [[github-actions-platform-operations#2026-11-05: GitHub reschedules default public pull_request_target enforcement to December]]; timestamp: 2026-11-05T09:06:16-05:00; reason: the newer November 2 GitHub notice explicitly replaces the November 2 enforcement date with December 2 and gives revised brownout windows. Only the schedule is superseded; public/private and event-policy scope remains as recorded. [new source](../raw/2026-11-05-rss-pull-request-target-blocked-by-default-december-2.md)

### Explicit relationships

The September GA announcement supersedes June preview status. Workflow admission uses actor/event policies; safe rollout depends-on evaluate-mode evidence and reviewed workflow exceptions. See [[ai-coding-agent-security]].

### Decision and quality notes

Official changelog capture. November enforcement is an announced future schedule, not an observed rollout. This pass did not inspect HoneyDrunk organization policies or change any workflow configuration. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which public HoneyDrunk workflows use pull_request_target without an applicable event policy, and which evaluate-mode results justify retaining the default block or an explicit workflow exception before the announced November enforcement? See [[indexes/gaps]].

Historical schedule/action wording in this paragraph is superseded-by: [[github-actions-platform-operations#2026-11-05: GitHub reschedules default public pull_request_target enforcement to December]]; timestamp: 2026-11-05T09:06:16-05:00; reason: the November 2 official notice replaces that deadline. Use the current dated section for action timing.


## 2026-09-19: Ubuntu runner migrations need explicit image trials

### Typed entities

project: GitHub Actions; project: Ubuntu 26.04; concept: ubuntu-latest; concept: runner image inventory; concept: image migration.

### Claims and evidence

- GitHub’s September 17 announcement provides production Ubuntu 26.04 hosted-runner support on x64 and arm64 with explicit ubuntu-26.04 and ubuntu-26.04-arm labels. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-github-ubuntu-26-runner-migration.md)
- It schedules ubuntu-latest migration from 24.04 to 26.04 between October 19 and November 19, 2026. Package/tool changes can break jobs; the article proposes testing explicit new labels and temporarily pinning ubuntu-24.04 when more preparation is needed, using the image inventory to check installed software. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-github-ubuntu-26-runner-migration.md)

### Explicit relationships

Reliable runner migration depends-on explicit image tests and software inventory; separating image and application changes supports diagnosis and rollback.

### Decision and quality notes

Official announcement snapshot. Future dates are the captured schedule, not an observed migration or current inventory of installed tools. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which HoneyDrunk ubuntu-latest jobs pass representative .NET/container workloads on explicit Ubuntu 26.04 labels, and which require temporary 24.04 pins or tool-install changes? See [[indexes/gaps]].


## 2026-09-22: CI feedback and runner consumption need separate measurements

### Typed entities

project: Linear; concept: merge-gate critical path; concept: shard setup; concept: prepared image; concept: test isolation.

### Claims and evidence

- Linear reports improving both pull-request feedback and runner consumption by measuring them separately and reducing prerequisite work, checkout/history, repeated setup, and cache overhead. Rebuilding replaced cache restoration where measured faster. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-linear-ci-critical-path-and-setup-cost.md)
- Prepared images, scoped installation, and schema snapshots reduced per-shard work before more sharding became worthwhile. Small checks were grouped and large test files split; shared module state required explicit opt-in and teardown, with unsafe cases retaining isolation. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-linear-ci-critical-path-and-setup-cost.md)

### Explicit relationships

Fast feedback depends-on required-job dependencies and setup cost; runner consumption uses a separate aggregate measure. Shared test initialization depends-on safe state reset.

### Decision and quality notes

One TypeScript production case, not a forecast for HoneyDrunk .NET pipelines. Measure the critical path before buying concurrency and preserve test independence. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which required CI prerequisites, repeated setup, cache restores, and shard imbalances dominate feedback and runner cost, and which shared-state tests can safely opt into reuse? See [[indexes/gaps]].


## 2026-09-26: CI optimization needs runtime distributions and accountable quarantine

### Typed entities

person: Serhii Yakovenko; concept: merge train; concept: runtime variance; concept: flaky-test quarantine; concept: runner consumption.

### Claims and evidence

- Yakovenko reports a merge-train reduction from about an hour to twenty-two minutes in one organization. Infrastructure trials used ten sequential runs per configuration and considered variance alongside average duration; browser-dependent tests were separated from service tests to avoid unnecessary Chrome containers. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-ci-runtime-variance-and-flaky-test-cost.md)
- The account also batches telemetry queries, caches lint results, and skips selected documentation work. Repeated failures and LLM-assisted review identified possible flaky tests, but initial quarantine decisions included misclassifications. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-ci-runtime-variance-and-flaky-test-cost.md)

### Explicit relationships

CI optimization depends-on measured queue delay, runtime distribution, retries, and cost; test quarantine uses evidence and follow-up ownership. Related critical-path evidence appears in the September 22 Linear section.

### Decision and quality notes

One production account, not an expected HoneyDrunk saving. Change one major variable at a time and check excluded work and quarantined failures so faster CI does not conceal regressions. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which queue, duration-variance, retry, and runner-cost baselines distinguish a real HoneyDrunk CI gain, and who reviews false-positive quarantine and restores test coverage? See [[indexes/gaps]].


## 2026-09-26: JavaScript action runtime cutover is separate from application Node selection

### Typed entities

project: GitHub Actions; project: Node.js 24; concept: JavaScript action runtime; concept: self-hosted runner; file: action.yml.

### Claims and evidence

- GitHub's September 23 notice reports JavaScript actions using Node 24 and removal of the temporary Node 20 opt-out. Maintainers should publish compatible action runtime declarations and workflow owners should use compatible action versions. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-github-actions-node24-runtime-cutover.md)
- The captured notice excludes macOS 13.4 and earlier and ARM32 from the new action runtime and states service scope as github.com and GitHub with Data Residency. A Node version installed to build an application is a separate concern from the runtime executing JavaScript actions. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-github-actions-node24-runtime-cutover.md)

### Explicit relationships

Workflow execution depends-on action-version and runner-platform compatibility. Application builds use separately selected runtimes; changing the build Node version alone does not establish action compatibility.

### Decision and quality notes

Official cutover snapshot. Inventory local/custom actions and self-hosted platforms and exercise a representative workflow; do not generalize the announcement to unmentioned GitHub Enterprise Server versions. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which HoneyDrunk JavaScript actions, runtime declarations, and self-hosted platforms require Node 24 compatibility work, and do representative workflows pass independently of application Node selection? See [[indexes/gaps]].


## 2026-09-27: Filtered run counts and enumeration limits are separate contracts

### Typed entities

project: GitHub Actions; concept: filtered count; concept: pagination ceiling; concept: retrieval window; concept: run identifier reconciliation.

### Claims and evidence

- GitHub's September 25 notice says filtered workflow-run counts above 2,500 become lower-bound indicators in the API and UI. The change addresses expensive count queries that could time out and yield misleading partial counts. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-github-actions-query-count-pagination.md)
- The notice separately retains pagination up to 1,000 returned items. A large count does not prove one query can enumerate every matching run; narrower filters such as date ranges are recommended for larger histories. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-github-actions-query-count-pagination.md)

### Explicit relationships

Historical completeness depends-on bounded retrieval windows and run identifier reconciliation; count displays do not supersede enumeration limits.

### Decision and quality notes

Official behavior-change notice, not a live API integration test. The capture does not specify an exact lower-bound JSON representation; no field shape is invented. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Do HoneyDrunk Actions collectors handle lower-bound counts, split windows that exceed enumeration limits, deduplicate run identifiers, and detect incomplete histories before calculating activity metrics? See [[indexes/gaps]].


## 2026-09-28: Artifact visibility is separate from retention and historical provenance

### Typed entities

project: GitHub Actions; concept: artifact expiration; concept: REST inventory; concept: evidence retention.

### Claims and evidence

- GitHub's September 24 announcement says expired artifacts disappear from workflow summaries and named artifact listing/retrieval REST endpoints instead of remaining as entries with unavailable downloads. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-github-expired-artifact-visibility.md)
- The announcement says retention settings and storage billing do not change. Workflow logs remain a route for investigating artifacts produced by earlier runs; the capture does not promise indefinite log availability or artifact recovery. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-github-expired-artifact-visibility.md)

### Explicit relationships

Historical artifact reporting depends-on evidence captured before expiry and retained logs; current API visibility does not establish a complete production history. See [[container-supply-chain-and-compliance]].

### Decision and quality notes

Short official change announcement preserved as an attributed summary. This concerns artifacts, separately from the prior workflow-run query-count and enumeration limits. No existing local claim asserted permanent artifact listing, so no supersession is needed. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Which HoneyDrunk audit or release processes rely on artifact listings as history, and what provenance and log retention preserve required evidence after artifact expiry? See [[indexes/gaps]].


## 2026-09-29: Runner enforcement moves to September 29 with distinct eligibility checks

### Typed entities

project: GitHub Actions; project: GitHub Enterprise Cloud; concept: runner registration; concept: execution eligibility; concept: deprecation deadline.

### Claims and evidence

- GitHub moves full Enterprise Cloud minimum-runner-version enforcement to September 29, 2026. Versions below 2.329.0 cannot register or register again, while job execution requires a higher minimum not stated in the capture. An already registered runner can therefore lose execution eligibility. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-github-runner-registration-and-execution-minimums.md)
- The announcement points to the runner-version-deprecation REST API for registration and runtime deadlines. Enterprise Server is outside this change; Enterprise Cloud with Data Residency had already begun enforcement in July. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-github-runner-registration-and-execution-minimums.md)

### Explicit relationships

The September announcement supersedes the June Enterprise Cloud enforcement date; runner health depends-on registration and execution eligibility. Fleet alerts use the runner-version-deprecation API.

### Decision and quality notes

Official change notice preserved as an attributed summary. Flag: the exact execution minimum is absent and must not be inferred from 2.329.0. The date supersession above preserves the older account; the Data Residency schedule and registration threshold are not contradicted. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which HoneyDrunk hosting products and runner versions are affected, and what execution minimum and deadlines does the runner-version-deprecation API report for each deployed version? See [[indexes/gaps]].


## 2026-10-03: Expanded Actions retention is active; deleted data is not restored

### Typed entities

project: GitHub Actions; concept: retention policy; concept: historical evidence.

### Claims and evidence

The October 1 GitHub.com notice says checks, workflow runs, and statuses now follow the Actions retention setting alongside artifacts and logs, including checks/statuses produced by third-party apps. Organization and enterprise caps still apply; public repositories have a 90-day maximum. Changing retention does not restore removed data. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-actions-retention-now-covers-checks-runs-and-statuses.md)

### Explicit relationships

Evidence availability depends-on retention configuration; the active notice supersedes pending-rollout guidance. See [[github-copilot-and-app-token-changes]].

### Decision and quality notes

Official archived announcement. The older August notice also supports the correction below but is the same policy lineage, not an independent operational test. GHES parity and actual repository settings are not established. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which release, compliance, and agent-evaluation records must HoneyDrunk export before configured retention expires? See [[indexes/gaps]].

### Retention correction and confidence

The historical exemption above is demoted to unsupported interpretation. Both official captures define non-retroactivity as no restoration of deleted data; neither grants pre-October runs indefinite retention. confidence: 2 sources, last-confirmed 2026-10-03 (same policy lineage; archival review, not independent service testing). [August notice](../raw/2026-09-04-rss-github-changelog-actions-actions-retention-will-cover-checks-workflow-.md); [active notice](../raw/2026-10-02-rss-actions-retention-now-covers-checks-runs-and-statuses.md).


## 2026-10-03: ARC 0.15.0 moves aggregation to metrics and exposes controller limits

### Typed entities

project: GitHub Actions Runner Controller; library: ARC 0.15.0; concept: runner scale set; concept: reconciliation.

### Claims and evidence

GitHub reports in-place resource updates for patch upgrades, configurable shutdown grace, missing-scale-set reregistration, patch requests, metric-based runner status aggregation, listener QPS/burst settings, and global/per-controller reconcile concurrency. Successful runner-pod exit can skip the server removal check to accelerate cleanup. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-actions-runner-controller-release-0-15-0.md)

### Explicit relationships

Runner-fleet operation depends-on controller concurrency, API limits, shutdown, and metrics. See [[kubernetes-platform-governance-and-cicd]].

### Decision and quality notes

Short official announcement; no local fleet upgrade or scale benchmark. Consumers of status fields need to validate the new metrics contract. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Do HoneyDrunk runner dashboards and upgrade tests cover metric aggregation, shutdown, scale-set recovery, and Kubernetes API pressure? See [[indexes/gaps]].


## 2026-10-03: macOS 14 retirement has imminent scheduled brownouts

### Typed entities

project: GitHub Actions; concept: macOS 14 runner image; decision: runner migration.

### Claims and evidence

The October 1 notice schedules retirement of macos-14, macos-14-large, and macos-14-xlarge for November 2, 2026. Brownouts start October 5 at 14:00 UTC through October 6 at 00:00 UTC, followed by October 12, 16, 19, 23, 26, 29, and 30 with the same UTC window. Capacity may shrink before retirement. The notice suggests supported macOS arm64 labels. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-github-actions-macos-14-runner-image-retirement.md)

### Explicit relationships

CI continuity depends-on runner lifecycle; image migration uses architecture and toolchain validation.

### Decision and quality notes

Official schedule snapshot; exact current image/tool availability still needs verification before changing CI. Intel-to-arm64 build, dependency, and signing compatibility are separate acceptance checks. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk workflows still select macOS 14, and which arm64 dependency/signing tests must pass before the first brownout? See [[indexes/gaps]].


## 2026-10-16: Workflow lockfile preview pins an onboarded dependency graph

superseded-by: [workflow-lockfiles-reach-ga-without-making-locked-code-trustworthy](#2026-11-01-workflow-lockfiles-reach-ga-without-making-locked-code-trustworthy); timestamp: 2026-11-01T09:05:10-05:00; reason: October 28 first-party announcement graduates dependency lockfiles to GA on the stated cloud plans; dependency-review caveats remain. The earlier text is retained as dated history.


### Typed entities

project: GitHub Actions; project: Dependabot; file: .github/workflows/actions.lock; concept: transitive dependency pinning; concept: workflow onboarding.

### Claims and evidence

- GitHub announces public-preview workflow lockfiles generated through the gh actions-lock extension. The repository lockfile records exact commits for actions and reusable workflows, including transitive references, while workflow source may retain readable tags. Adoption is per workflow, and onboarded dependencies must be represented in the lockfile. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-github-actions-workflow-lockfiles-in-public-preview.md)
- The announcement describes an optional Require lockfile administration policy and Dependabot updates to matching locked entries. Locking fixes the selected dependency identity; it does not establish that the selected code is trustworthy. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-github-actions-workflow-lockfiles-in-public-preview.md)

### Explicit relationships

Workflow reproducibility uses reviewed exact dependency commits; supply-chain trust depends-on provenance and code review. See [[container-supply-chain-and-compliance]].

### Decision and quality notes

Official preview announcement, not verified availability across HoneyDrunk repositories or runner configurations. Do not confuse actions.lock with Agentic Workflow generated lock files. No workflow, policy, or dependency was changed by this ingest. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk pilot workflow proves transitive/reusable-workflow locking, missing-entry failure, Dependabot updates, and runner support before enforcing lockfiles? See [[indexes/gaps]].


## 2026-10-17: Xcode 27 runner graduation supersedes the preview status

### Typed entities

project: GitHub Actions; project: Xcode 27; project: macOS 27; concept: arm64 runner; concept: toolchain image.

### Claims and evidence

- GitHub's October 15 changelog announces GA for its macOS 27 / Xcode 27 hosted runner image. Labels remain xcode-27 and xcode-27-xlarge and the image is Apple Silicon arm64 only, not Intel. Each image targets one major Xcode version. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-xcode-27-runner-image-generally-available.md)

### Explicit relationships

The GA announcement supersedes the September preview status; workflow compatibility depends-on toolchain, OS, and architecture. See [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

Official release-status evidence, not an Apple build acceptance result. Existing labels do not freeze image contents, and GA does not establish HoneyDrunk signing, native dependency, or simulator compatibility. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which HoneyDrunk Apple workflow verifies arm64 dependencies, signing, simulator/device behavior, and recorded image versions on the GA Xcode 27 labels? See [[indexes/gaps]].


## 2026-10-27: Cache authority follows explicit caller limits and trigger scope

### Typed entities

project: GitHub Actions; library: actions/cache; concept: cache-mode; concept: reusable workflow; concept: cache poisoning; concept: merge-ref scope.

### Claims and evidence

- GitHub distinguishes immutable cache entries, exact key/version hits, prefix fallback, and branch/default-branch scope. A false cache-hit flag does not mean restoration failed: prefix fallback may have restored content. No restored cache proves trusted or complete dependencies. Base caches can be readable to fork pull requests, so credentials must not be cached. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-dependency-caching-reference.md)
- The reference says low-trust default-branch triggers default to read-only cache access, with explicit write overrides reintroducing poisoning risk. An explicit caller workflow/job cache-mode caps a reusable workflow; if the caller has no explicit mode, the callee can request write despite a low-trust read default. read and write-only are distinct capability sets, not a simple ordered ladder. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-dependency-caching-reference.md)
- Pull-request-created caches use the merge-ref scope and are not reusable by the base branch or sibling PRs. Skipped or read-only cache saves can leave a successful workflow; cache retention, configured storage limits, throughput limits, and billing budgets are separate operational concerns. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-dependency-caching-reference.md)

### Explicit relationships

Reusable workflow cache authority depends-on explicit caller limits, event scope, and downstream content trust. Restored files can become executable inputs. See [[ai-coding-agent-security]].

### Decision and quality notes

Official reference snapshot. No cache was read, created, deleted, or permission changed; no live billing/limit verification is claimed. Examples and older summaries do not supersede the explicit caller-default exception. Repository publication review must still check workflow code and trusted provenance. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which caller/callee workflows explicitly cap cache modes, exclude secrets, test merge-ref/fallback scope, and reject untrusted executable cache content without relying on successful save status? See [[indexes/gaps]].


## 2026-10-28: Ephemeral Windows runners retain a node-cache tradeoff

### Typed entities

project: GitHub Actions; project: AKS; project: Actions Runner Controller; concept: ephemeral runner; concept: image cache; concept: prebuilt toolchain.

### Claims and evidence

- Thoughtworks describes replacing shared Windows build VMs with ephemeral runner pods on AKS, using node-local image reuse and preinstalled tools. Its approximately 14 GB image reportedly took 5-10 minutes cold and 10-20 seconds cached; scaling nodes away can remove that cache advantage. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-the-14-gb-cold-start-problem-rebuilding-self-hosted-github-actions-run.md)
- The account reports pipeline time falling from about 40 minutes to 10-15 minutes and a lower monthly compute bill. Its 50-pod configuration is a ceiling, not sustained concurrency evidence. Scoped GitHub App authentication and Azure Workload Identity do not establish that every credential path is secretless. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-the-14-gb-cold-start-problem-rebuilding-self-hosted-github-actions-run.md)

### Explicit relationships

Ephemeral jobs use reusable worker-node images; warm-start latency depends-on node lifetime; prebuilt toolchains depend-on image maintenance. See [[kubernetes-platform-governance-and-cicd]].

### Decision and quality notes

Single implementation account with incomplete measurement/cost boundaries. Pod disposal and warm shared nodes are different isolation layers. Kubernetes adoption is not implied; include coordinator, observability, maintenance, and cold-start costs in any comparison. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which queue, execution, cold/warm image, isolation, concurrency, and total-cost measurements justify a runner design for the real workload, including scale-to-zero recovery? See [[indexes/gaps]].


## 2026-10-28: Reusable workflows pass authority and secrets at explicit boundaries

### Typed entities

project: GitHub Actions; concept: workflow_call; concept: environment secret; concept: cache-mode; concept: nested workflow; concept: matrix output.

### Claims and evidence

- The captured reference says reusable-workflow environment selection belongs to the called job, while the caller still passes the secret. An environment secret overrides a same-named repository or organization secret. A required declaration checks passing, not whether the eventual value is nonempty. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-reuse-workflows.md)
- Nested workflows must remain accessible and cannot elevate token permissions; secrets must be forwarded at every hop. Matrix outputs come from the last successful completion that sets a value, with the documented empty-string exception, rather than aggregating all matrix results. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-reuse-workflows.md)
- An explicit caller cache-mode caps the callee, while an omitted mode may allow a callee to request write despite a low-trust read default. Read and write-only are distinct capabilities. Local same-repository dollar-slash or dot-slash references without an @ref use the caller commit; the dollar-slash syntax is unavailable in GitHub Enterprise Server. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-reuse-workflows.md)

### Explicit relationships

Nested workflows depend-on caller access and per-hop secret forwarding; cache authority depends-on explicit caller limits; matrix outputs depend-on completion order.

### Decision and quality notes

Official reference corroborates the October 27 cache correction without adding an independent publisher. Validate nonempty required secrets without logging values. Sample inline output interpolation is not a safe pattern for untrusted values. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which caller/callee tests verify empty secrets, environment precedence, every forwarding hop, explicit cache caps, deterministic matrix aggregation, and target GitHub edition syntax? See [[indexes/gaps]].


## 2026-10-28: Workflow dependency locking complements isolation and secret controls

### Typed entities

project: GitHub Actions; concept: dependency lockfile; concept: script injection; concept: environment approval; concept: just-in-time runner; concept: OIDC trust.

### Claims and evidence

- GitHub's captured secure-use reference prefers workflow dependency lockfiles for exact transitive commits and source identity verification, with full-SHA pins as a fallback where lockfiles cannot be adopted. Dependency locking does not replace source review or prove locked code is benign. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-secure-use-reference.md)
- The reference separates least-privilege job tokens, environment-secret approval, transformed-value masking, and untrusted-input handling. Privileged workflow triggers, untrusted checkouts/artifacts, and shared runner resources remain separate paths to compromise. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-secure-use-reference.md)
- The JIT runner section specifies at most one job per registration but warns that reused hardware still needs a clean environment. Disposable runner registration does not prove host isolation. Short-lived OIDC credentials still depend on scoped trust and permissions. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-secure-use-reference.md)

### Explicit relationships

Workflow trust depends-on dependency identity and reviewed code; secret protection uses multiple controls; JIT registration depends-on clean host provisioning. See [[ai-coding-agent-security]].

### Decision and quality notes

Official reference with broad introductory language that must be read alongside its narrower JIT and secret-scope sections. No blanket impossibility-of-compromise claim is adopted. Lockfile and Dependabot support need actual target-version validation; no workflow settings changed. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which workflows prove transitive lock enforcement, safe handling of untrusted inputs/artifacts, environment-secret approval, scoped OIDC, and clean runner hosts under negative tests? See [[indexes/gaps]].


## 2026-11-01: Workflow lockfiles reach GA without making locked code trustworthy

### Typed entities

project: GitHub Actions; library: gh-actions-lock; file: .github/workflows/actions.lock; concept: transitive dependency; concept: Require lockfile policy. file: raw/2026-10-31-rss-github-actions-workflow-lockfiles-are-generally-available.md.

### Claims and evidence

- GitHub announces workflow dependency lockfile GA on Free, Team, Enterprise Cloud, and Enterprise Cloud with data residency. The CLI extension records exact commits while workflow source can keep readable tags or branches; onboarded workflows require their dependencies in the lockfile. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-github-actions-workflow-lockfiles-are-generally-available.md)
- The announcement includes per-workflow adoption, coordinated Dependabot lock updates, optional administrative enforcement, and read-only stale-lock verification. Dependency identity is fixed, but dependency safety still requires review. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-github-actions-workflow-lockfiles-are-generally-available.md)

### Explicit relationships

The October GA announcement supersedes the earlier lockfile preview status; reproducibility depends-on complete transitive resolution and reviewed updates.

### Decision and quality notes

Official dated availability evidence. Do not confuse actions.lock with Agentic Workflow generated YAML/lock artifacts. No repository policy was enabled. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pilot verifies GA eligibility, missing/transitive entries, stale-lock failure, Dependabot updates, and reviewed resolved commits before lockfile enforcement? See [[indexes/gaps]].


## 2026-11-01: Agentic Workflows graduate with separate execution and model-budget controls

### Typed entities

project: GitHub Agentic Workflows; project: GitHub Copilot; concept: safe outputs; concept: integrity filter; concept: model budget. file: raw/2026-10-31-rss-github-agentic-workflows-generally-available.md.

### Claims and evidence

- GitHub announces Agentic Workflows GA on github.com Free, Team, and Enterprise, compiling Markdown definitions into Actions YAML and retaining runner-group/policy controls. The default Copilot CLI engine requires a Copilot license. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-github-agentic-workflows-generally-available.md)
- The announcement describes read-only defaults, integrity filtering, sandbox/firewall execution, validated safe outputs, and threat detection before applying changes. GA additions include ARC/Docker-in-Docker, model routing, additional isolation options, and nonexperimental forecasting including threat-detection credits and monthly ranges. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-github-agentic-workflows-generally-available.md)

### Explicit relationships

GA supersedes the June preview status; agent execution depends-on Actions policy and distinct model/license budgets; proposed writes use safe-output validation. See [[ai-agent-harnesses]].

### Decision and quality notes

Official announcement; customer productivity testimony is not controlled HoneyDrunk evidence. Named safeguards do not establish complete containment or authorize enabling automation. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which agentic workflow pilot proves generated-config review, write authority, integrity filtering, runner isolation, threat-output handling, and total forecast-versus-actual spend? See [[indexes/gaps]].


## 2026-11-01: Multi-cloud runners change outbound-network assumptions without changing labels

### Typed entities

project: GitHub Actions; project: AWS; project: Azure; concept: hosted runner; concept: outbound allowlist; concept: Conditional Access. file: raw/2026-11-01-rss-github-actions-adds-multi-cloud-compute-to-improve-reliability.md.

### Claims and evidence

- GitHub announces broader compute scheduling for eligible standard and compatible larger 2/4-core Linux runners, including AWS alongside Azure. Windows, private-networked, and specialized configurations are excluded; Free/Pro/Team are automatic while Enterprise Cloud can opt in. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-github-actions-adds-multi-cloud-compute-to-improve-reliability.md)
- Labels and workflow syntax stay unchanged, but outbound IPs can expand. GitHub points to the actions array in its metadata endpoint; Azure-only IP rules or Entra Conditional Access assumptions can block network/authentication despite unchanged YAML. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-github-actions-adds-multi-cloud-compute-to-improve-reliability.md)

### Explicit relationships

Hosted-runner connectivity depends-on current published network ranges and organization policy; label identity does not determine cloud placement.

### Decision and quality notes

Official rolling-change announcement, not proof of a particular job cloud or guaranteed queue reduction. No allowlist or tenant policy was expanded; any adoption must retain the intended security boundary. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which hosted Linux jobs depend on Azure-only egress or Conditional Access, and what reviewed network policy proves connectivity without broadening access unintentionally? See [[indexes/gaps]].


## 2026-11-05: GitHub reschedules default public pull_request_target enforcement to December

### Typed entities

project: GitHub Actions; concept: Actions event policy; concept: evaluate mode; concept: brownout; decision: retain the default block or review a workflow exception. file: raw/2026-11-05-rss-pull-request-target-blocked-by-default-december-2.md.

### Claims and evidence

- The November 2 official notice reschedules default public-repository pull_request_target blocking from November 2 to December 2, 2026, unless an applicable Actions event policy allows it. Private/internal repositories and GitHub Enterprise Server are excluded; affected offerings are Free, Team, and Enterprise Cloud. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-pull-request-target-blocked-by-default-december-2.md)
  - superseded-by: [[github-actions-platform-operations#December enforcement notice for privileged PR workflows]] · 2026-12-04T15:44:35-05:00 · The scheduled date stands. GitHub’s December 2 notice updates the status from scheduled to enforcement beginning in affected public repositories.
- The notice schedules brownouts on November 9 and November 16, 16:00-18:00 UTC. Blocked attempts create failed annotated runs without executing workflows; outside these windows the rule returns to evaluate mode until permanent enforcement. These remain announced dates, not observed local policy behavior. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-pull-request-target-blocked-by-default-december-2.md)
- Insights exposes would-be blocked runs. A workflow-scoped allow policy can preserve selected triggers but does not make untrusted code safe: the base-context trigger can expose repository secrets. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-pull-request-target-blocked-by-default-december-2.md)

### Explicit relationships

The November notice supersedes the September enforcement date; workflow admission uses applicable event policy and safe execution depends-on the trusted/untrusted code boundary. See [[ai-coding-agent-security]].

### Decision and quality notes

Official archived announcement; higher authority and recency resolve the old schedule. The November 1 security account already cited December and is consistent, not independent rollout evidence. No organization policy or workflow changed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which public HoneyDrunk workflows would the evaluate-mode rule block, and which reviewed exceptions or migrations are justified before the November brownouts and announced December 2 enforcement? See [[indexes/gaps]].


## 2026-11-12: Actions workflow-log secret scanning is a limited opt-in preview

### Typed entities

project: GitHub Actions; project: GitHub Enterprise Cloud; project: GitHub Secret Protection; concept: workflow-log scanning; concept: secret alert retention. file: raw/2026-11-12-web-secret-scanning-detects-secrets-in-github-actions-workflow-logs.md.

### Claims and evidence

- The November 9 changelog describes public-preview provider-pattern scanning after workflow completion, enabled by an enterprise owner for licensed Enterprise Cloud repositories with secret scanning. It is disabled by default and includes GHE.com data-residency enterprises within that stated scope. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-secret-scanning-detects-secrets-in-github-actions-workflow-logs.md)
- Only runs completing after enablement are scanned; old logs are not backfilled. Generic/custom patterns, AI-detected values and already masked secrets are excluded. Alerts link to the workflow log, can outlive deleted logs and receive supported-type validity checks, but generate no notifications during this preview. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-secret-scanning-detects-secrets-in-github-actions-workflow-logs.md)

### Explicit relationships

Detection depends-on enterprise policy, license, repository scanning and supported patterns. Alert review uses the repository alert list; deleting logs does not supersede credential rotation. See [[ai-coding-agent-security]].

### Decision and quality notes

Official changelog snapshot, not proof of HoneyDrunk eligibility, enablement or coverage. A quiet inbox or zero alerts cannot establish absence of leaked secrets. No enterprise settings were changed and no captured credential was validated against a provider. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which licensed repositories are eligible for workflow-log scanning, and which synthetic post-enable runs verify supported patterns, exclusions, alert retention and explicit review without notifications? See [[indexes/gaps]].


## 2026-11-14: Ephemeral ACA runners retain bootstrap and workflow trust boundaries

### Typed entities

project: Azure Container Apps Jobs; project: KEDA; project: GitHub App; concept: bootstrap identity; concept: deployment identity; concept: private Key Vault; decision: runner admission.
file: raw/2026-11-14-web-building-secure-ephemeral-github-actions-runners-on-azure-container-ap.md.

### Claims and evidence

- The Microsoft-hosted field guide describes repository/label-matched KEDA event jobs registering one ephemeral runner per queued job. Its runtime UAMI retrieves GitHub App material from a private vault; a distinct federated deployment identity authorizes Azure workflow operations. Queue polling and runner registration are separate GitHub authentication consumers. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-building-secure-ephemeral-github-actions-runners-on-azure-container-ap.md)
- Runtime installation on an MCR base image reduces the custom-image lifecycle but adds download availability and cold-start costs. The guide calls for tested versions, checksum verification, bounded retries and retained phase logs; measured queue-to-ready stages determine whether to pre-bake an image. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-building-secure-ephemeral-github-actions-runners-on-azure-container-ap.md)
- The bootstrap is explicitly abbreviated, and manifest properties depend on the actual ACA API. Review inference from the depicted identity topology: removing a temporary PEM and shell variables does not prove workflow code cannot use the still-attached managed identity to retrieve the App key again. One-job ephemerality is a lifetime property, not a credential isolation boundary. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-building-secure-ephemeral-github-actions-runners-on-azure-container-ap.md)
- The sample binds deployment federation to a branch, with protected environments suggested for approvals. Contributor at resource-group scope is called a starting point rather than the least-privilege target. Matching labels, App permissions, private DNS/RBAC, Azure control/data-plane rights and post-job deregistration need separate verification. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-building-secure-ephemeral-github-actions-runners-on-azure-container-ap.md)

### Explicit relationships

Queue scale-up uses repository/label contracts; registration depends-on GitHub App credentials; deployment uses a separate OIDC principal. Safe workflow execution depends-on effective credential/network boundaries. See [[ai-coding-agent-security]] and [[azure-agent-automation-and-identity]].

### Decision and quality notes

Implementation guide, not complete tested deployment code. Do not run untrusted PR code with App-key retrieval rights; the root-runner override and inherited identity need explicit design review. The example uses mutable action tags and unimplemented bootstrap steps, so it is retained as research rather than a production recipe. No runner, App, secret, workflow or Azure resource was created. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which ACA runner pilot proves trusted-job admission, denial of workflow-time App-key retrieval, pinned bootstrap/action artifacts, matching scaler labels, bounded queue costs and complete runner/credential cleanup? See [[indexes/gaps]].


## 2026-11-19: Actions blob allowlists add inclusive host ranges

### Typed entities

project: GitHub Actions; project: GitHub Meta API; concept: blob storage endpoint; concept: network allowlist; file: raw/2026-11-17-rss-meta-api-endpoints-updated-for-actions-blob-storage.md.

### Claims and evidence

- GitHub adds productionresultssa30 through productionresultssa49 and productionresultssa100 through productionresultssa199 under blob.core.windows.net to the Actions endpoint set, inclusive, for job-log/summary access. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-meta-api-endpoints-updated-for-actions-blob-storage.md)
- An existing productionresultssa*.blob.core.windows.net rule covers the additions; individually listed hosts need review. The live Meta API, not this dated capture, is the current endpoint inventory. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-meta-api-endpoints-updated-for-actions-blob-storage.md)

### Explicit relationships

Log/summary delivery depends-on effective allowlists and endpoint discovery. See [[ai-coding-agent-security]].

### Decision and quality notes

Official October 22 change captured November 17. No firewall or runner/network test changed; this note does not authorize broader access. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which current Meta inventory and restricted-runner test verify log/summary access through the approved Actions blob-host allowlist? See [[indexes/gaps]].


## 2026-11-19: Provider recovery includes reconnect control and backlog drainage

### Typed entities

project: GitHub; project: GitHub Actions; concept: reconnect storm; concept: database routing; concept: regional recovery; concept: backlog; file: raw/2026-11-19-rss-github-availability-report-october-2026.md.

### Claims and evidence

- GitHub attributes October incidents to partial network failures, waiting-call accumulation, cache reconnect storms, overloaded event brokers, stale routing leaders and held database connections. Reported fixes include bounded reconnects/jitter, smaller batches, routing validation and safer maintenance. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-github-availability-report-october-2026.md)
- The report distinguishes hosted-runner assignment from self-hosted runners, feature recovery from audit/event backlog drainage and credential failures from model capability. Successful webhook delivery can coexist with missing delivery-history records. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-github-availability-report-october-2026.md)
- The capture has conflicting duration headings and body figures for several incidents, plus an overview of an October 29 regional event without a matching detailed section. Preserve these limits rather than computing a single downtime total. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-github-availability-report-october-2026.md)

### Explicit relationships

Recovery depends-on spare capacity, isolated dependencies and drained backlogs; platform status does not supersede artifact/check evidence. See [[distributed-systems-patterns]] and [[github-copilot-and-app-token-changes]].

### Decision and quality notes

First-party retrospective, not complete incident telemetry or current service status. Outcome counts are operator reports; duration discrepancies are unresolved source gaps. No status checks bypassed. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which authoritative incident timeline reconciles status-window versus customer-impact durations and verifies backlog, delivery-history and regional-recovery completeness? See [[indexes/gaps]].

## 2026-11-20: Flaky-test quarantine must preserve evidence and a recovery path

### Typed entities

project: Harness CI; project: Buildkite; project: Trunk; project: Datadog; concept: flaky-test detection; concept: muted test; concept: skipped test; concept: recovery ownership; file: raw/2026-11-20-rss-the-2026-flaky-test-tooling-landscape-what-independent-reviews-actuall.md.

### Claims and evidence

- Harness contrasts same-commit inconsistency, historical/statistical detection and proactive reruns. The vendor-authored comparison acknowledges that it has no equivalent-condition independent accuracy benchmark across all seven listed products; linked research is secondary evidence within this capture. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-the-2026-flaky-test-tooling-landscape-what-independent-reviews-actuall.md)
- The article distinguishes continued execution with nonblocking failures from skipping execution entirely. Continued observations can support recovery; skipped tests need a separate retest path. Rerun success alone does not establish repair or distinguish a real regression from environment-sensitive flakiness. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-the-2026-flaky-test-tooling-landscape-what-independent-reviews-actuall.md)
- Plain JUnit ingestion, selective test execution, native instrumentation and automated lifecycle policies are different integration contracts. Runner timeouts/OOM or script failures outside reported tests can remain invisible to an add-on test dashboard. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-the-2026-flaky-test-tooling-landscape-what-independent-reviews-actuall.md)

### Explicit relationships

Quarantine uses explicit execution/reporting semantics; reinstatement depends-on fresh evidence and ownership. See [[api-testing-and-verification]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Competitor comparison published by a participating vendor. Product tiers, automatic recovery claims and cited study percentages are not independently verified; no universal winner or new merge bypass is inferred. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which representative flaky/broken/environment-failure corpus verifies detection misses, preserved reporting, quarantine ownership, retest/reinstatement policy and total rerun cost under equal execution budgets? See [[indexes/gaps]].

## 2026-11-20: GitHub event streams wake agents without proving merge readiness

### Typed entities

project: GitHub CLI; concept: Event Streams; concept: subscription; concept: pull request head; concept: bounded wait; file: raw/2026-11-20-rss-wait-for-pull-request-events-with-github-cli.md.

### Claims and evidence

- GitHub announces preview gh event commands in CLI 2.105.0 with separately gated GitHub.com Event Streams preview access. event listen emits JSON, exits after one event by default and supports count, follow, timeout and output shaping. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-wait-for-pull-request-events-with-github-cli.md)
- The announcement lists review, PR state/head, conflict and completed-check-suite events plus subscription management. Receipt of a change is a wake-up signal; it is not a verdict that all current-head checks/reviews pass. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-wait-for-pull-request-events-with-github-cli.md)

### Explicit relationships

Agent waits use bounded event subscriptions; merge readiness depends-on freshly read immutable-head evidence. See [[ai-agent-harnesses]] and [[github-copilot-and-app-token-changes]].

### Decision and quality notes

First-party preview scope, no stream subscription or CLI upgrade performed. Reconnect, missed-event and permission behavior need validation; the announcement does not authorize merges. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which authorized preview client verifies timeout/cleanup, reconnect and missed-event recovery, head changes and exact-head readiness refresh before replacing polling? See [[indexes/gaps]].


## 2026-11-23: RHEL larger-runner images move from preview to GA

### Typed entities

project: GitHub Actions; concept: RHEL 9 image; concept: RHEL 10 image; decision: release-stage supersession; file: raw/2026-11-22-rss-red-hat-enterprise-linux-runner-images-now-generally-available.md.

### Claims and evidence

- The November 19 GitHub notice marks RHEL 9 and RHEL 10 Linux x64 larger-runner partner images generally available for Team and Enterprise Cloud plans. It says existing preview users need no migration action and supports using the images as custom-image foundations. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-red-hat-enterprise-linux-runner-images-now-generally-available.md)

### Explicit relationships

The GA notice supersedes the earlier RHEL preview-stage assessment above; runner selection depends-on plan eligibility and workload compatibility.

### Decision and quality notes

Primary dated changelog; no runner provisioned or billing/availability verified live. GA does not establish suitability or current account entitlement. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which eligible disposable RHEL runner validates required tools, deployment parity, image patching and actual cost before replacing an existing runner image? See [[indexes/gaps]].


## 2026-11-23: ARM32 hosted execution has a dated retirement notice

### Typed entities

project: GitHub Actions; concept: ARM32; concept: Node 24 action runtime; decision: runner migration; file: raw/2026-11-23-rss-actions-for-arm32-linux-windows-retirement.md.

### Claims and evidence

- The November 12 notice says hosted ARM32 job execution on Linux and Windows, including native AArch32 userspace execution on hosted runners, ends by December 8, 2026 following the Node 20 retirement and Node 24 ARM32 limitation. It does not state that every cross-compilation target or self-hosted topology is retired. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-rss-actions-for-arm32-linux-windows-retirement.md)

### Explicit relationships

Hosted execution support depends-on runner/action runtime architecture; application build targets remain a separate inventory question.

### Decision and quality notes

Brief first-party dated notice, not a complete migration recipe. No workflow or runner changed. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which workflow inventory distinguishes native hosted ARM32 execution from cross-compilation and verifies a supported replacement before December 8? See [[indexes/gaps]].


## 2026-11-25: GitHub Code Quality rejects non-Cobertura coverage uploads explicitly

### Typed entities

project: GitHub Code Quality; project: upload-code-coverage; concept: Cobertura XML; concept: coverage-report validity. file: raw/2026-11-25-rss-code-coverage-uploads-now-flag-invalid-report-formats.md.

### Claims and evidence

- GitHub's November 23 changelog says its Code Quality upload-code-coverage action now fails unsupported non-Cobertura input instead of appearing successful with no PR coverage. For valid Cobertura, minor structural issues are tolerated and unusable individual line records are skipped instead of rejecting the whole report. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-code-coverage-uploads-now-flag-invalid-report-formats.md)
- The feature requires Code Quality enabled and is described for Team/Enterprise Cloud, including data residency, not Enterprise Server. This behavior belongs to the named action and is not evidence about all third-party coverage uploaders. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-code-coverage-uploads-now-flag-invalid-report-formats.md)

### Explicit relationships

Coverage publication depends-on supported report format and enabled Code Quality; upload success complements verification of displayed coverage. See [[api-testing-and-verification]].

### Decision and quality notes

First-party changelog, no action invoked or workflow edited. Tolerating malformed individual lines can change usable coverage, so acceptance needs report and displayed-result checks. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which Code Quality workflow verifies rejection of non-Cobertura files, partial-line handling and expected PR coverage with the repository feature enabled? See [[indexes/gaps]].


## 2026-11-28: External checks require commit-bound evidence and separate publish authority

### Typed entities

project: Chainguard Checks; project: Chainguard Workspaces; concept: microVM; concept: submission validator; concept: digest comparison; concept: external attestation; file: raw/2026-11-28-rss-dogfooding-checks-and-workspaces-hard-lessons-from-3-000-repos.md.

### Claims and evidence

- Chainguard describes a submission tool that suspends an agent workspace while the harness runs validators, then resumes on failure. It reports operation over roughly 3,000 images and high fleet success; those percentages are vendor operational claims, not HoneyDrunk acceptance. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-dogfooding-checks-and-workspaces-hard-lessons-from-3-000-repos.md)
- The account separates reduced-credential test builds from a publish-credential rebuild without arbitrary test execution, comparing resulting digests before publishing. Its external-check trust argument binds commit SHA, environment and verdict; isolation requires observable logs without exposing guest credentials. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-dogfooding-checks-and-workspaces-hard-lessons-from-3-000-repos.md)
- Moving compute away from Actions still leaves source refs, webhooks and checks dependent on GitHub. The rollout used a percentage control and fallback; an end-of-October goal does not prove all Actions were disabled. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-dogfooding-checks-and-workspaces-hard-lessons-from-3-000-repos.md)

### Explicit relationships

Agent submission depends-on harness-run checks; release publication depends-on isolated authority and artifact identity; external merge evidence depends-on trusted commit/environment binding. See [[container-supply-chain-and-compliance]] and [[ai-coding-agent-security]].

### Decision and quality notes

First-party beta-product/operations account; no inspected attestation protocol or reproduced digest pipeline. Straight-to-main behavior is descriptive source material and changes no HoneyDrunk publishing rule. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which synthetic release fixture verifies SHA/environment/verdict binding, untrusted-test isolation, reproducible digests, rejected substitutions, fallback behavior and secret-safe diagnostics? See [[indexes/gaps]].


## 2026-11-28: CI failure banners require cause-level logs and actual resource evidence

### Typed entities

project: Harness CI; concept: exit status; concept: image architecture; concept: OOM; concept: timeout; concept: resource telemetry; file: raw/2026-11-28-rss-your-ci-pipeline-just-failed-with-system-failure-again-here-s-what-tha.md.

### Claims and evidence

- Harness demonstrates assertion, disk exhaustion and package-index DNS failures all returning exit status 1 in a synthetic five-stage lab. A wrong-architecture image failed before tests; parallel-group/run summaries exposed only part of the failures. Diagnosis requires individual step logs, not only the final banner. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-your-ci-pipeline-just-failed-with-system-failure-again-here-s-what-tha.md)
- The lab separates OOM termination from a proved memory limit, actual resource telemetry from a tier label, and initialization/stage duration from step timeout. Extending a timeout does not fix a nonexistent dependency. The author found unsupported memory/signal/duration claims in AI analysis and checked them against logs. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-your-ci-pipeline-just-failed-with-system-failure-again-here-s-what-tha.md)

### Explicit relationships

Root-cause diagnosis depends-on step logs and observed resources; AI explanations use evidence but do not supersede it. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Vendor-authored injected-failure lab, no Harness run. Hardware variation and memory estimates are scenario observations, not service-wide guarantees; no production incident inferred. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which CI fixture preserves all parallel failures, image architecture, disk/DNS causes, actual memory/termination evidence and stage-versus-step timing without adopting unsupported AI explanations? See [[indexes/gaps]].


## 2026-11-30: Unity nightly builds need reproducible inputs and artifact smoke checks

### Typed entities

project: Juego Studios (publisher); project: Unity; concept: Android nightly build; concept: artifact smoke test; file: raw/2026-11-30-rss-automating-nightly-unity-android-builds-for-a-team-in-india-an-eight-p.md.

### Claims and evidence

- The studio checklist proposes pinning the Editor and Android modules, building through a batch-mode script, keeping signing material in CI secrets, and identifying artifacts with a build number and commit. These are practitioner recommendations, not a measured build-service result. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-automating-nightly-unity-android-builds-for-a-team-in-india-an-eight-p.md)
- It recommends cache keys tied to Editor/package inputs and a launch-to-menu check on an emulator or target device after compilation. A cached import or successful build alone does not establish installability or runtime health. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-automating-nightly-unity-android-builds-for-a-team-in-india-an-eight-p.md)

### Explicit relationships

Reproducible builds depend-on pinned toolchains and explicit build settings; runtime acceptance depends-on testing the produced artifact. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Commercial studio checklist, no workflow or device run. Its APK/AAB wording does not make an app bundle directly installable; a bundle-aware install/package step must be specified separately. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which pinned Unity Android workflow verifies signing isolation, monotonic version codes, cache invalidation and launch-to-menu smoke tests on an installable artifact? See [[indexes/gaps]].


## 2026-12-02: GitHub account limits distinguish warning thresholds from blocked growth

### Typed entities

project: GitHub; concept: organization limit; concept: enterprise limit; concept: soft threshold; concept: hard threshold; file: raw/2026-12-02-rss-upcoming-github-platform-limits-protect-the-customer-experience.md.

### Claims and evidence

- The December 1 changelog schedules limits for January 5, 2027: organization users/teams 25K soft and 50K hard; enterprise organizations 500/1000 and enterprise users 50K/100K. Warnings and audit entries are separate from hard-limit actions that increase usage. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-upcoming-github-platform-limits-protect-the-customer-experience.md)
- Existing resources are not deleted at the hard threshold; customers already above limits may receive custom limits. The stated Cloud scope includes github.com and data-resident ghe.com and excludes Enterprise Server. This does not establish any HoneyDrunk organization is near a threshold. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-upcoming-github-platform-limits-protect-the-customer-experience.md)

### Explicit relationships

Account growth depends-on effective per-account limits; detection uses warnings and audit events. See [[github-copilot-and-app-token-changes]].

### Decision and quality notes

Dated future policy announcement, no account or member operation performed. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which owned-account inventory records effective custom limits and verifies warning/audit behavior before a migration or bulk onboarding? See [[indexes/gaps]].

## December enforcement notice for privileged PR workflows

GitHub’s December 2 notice says default blocking of `pull_request_target` begins that day in affected public repositories unless an applicable event policy allows it. The notice excludes private and internal repositories. Repository-specific confirmation depends on policy configuration and blocked-run evidence in Policy insights. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-pull-request-target-enforcement-begins-december-2.md)

Entities: GitHub Actions (project), event policy and Policy insights (concepts).

Evidence limit: The November schedule and December notice come from the same provider. The notice establishes the announced start, while enforcement in a particular repository needs its own evidence.

## What the GitHub coverage target measures

GitHub’s preview builds a default-branch line coverage view from uploaded Cobertura reports. It counts overlapping lines once across reports and refreshes history daily. The displayed target gives maintainers a reference point. Merge enforcement depends on a separate check. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-repository-code-coverage-view-is-now-in-public-preview.md)

Entities: GitHub Code Quality (project), line coverage (concept).

Evidence limit: The preview announcement covers Team and Enterprise Cloud, including data residency. Coverage measures execution of reported lines and says little about assertion quality.

## Direct npm publishing and the proposed expiry date

GitHub reports a February 28, 2027 target for expiring bypass-2FA granular tokens with direct publishing access. It describes trusted publishing for direct CI releases and a new bypass-2FA token for staged releases, where publication depends on maintainer approval with 2FA. Direct publishing with 2FA remains available. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-github-npm-bypass-2fa-publishing.md)

Entities: npm (project), trusted publishing and staged publishing (concepts).

The date is a target. Check the actual grant and release path before inferring a workflow will stop.

## Matching pull request evidence to a commit

GitHub’s December 15 public preview adds an opt-in Artifacts tab for Markdown and self-contained HTML reports. A report can link to the specific commit it describes. Publishing uses REST, the CLI extension or GitHub MCP Server 2.3.0 or later with the artifact feature enabled. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-github-pull-request-artifacts.md)

Entities: GitHub pull request artifacts (project), review provenance (concept).

A screenshot can outlive the change it illustrates. Require a report to identify the reviewed commit and compare it with the current head before relying on it. Keep required check results separate.

## Previewing repository protections with gh secure

GitHub describes an administrator workflow for public repositories. The `gh secure` extension previews settings with `--dry-run` and can configure branch protection, private vulnerability reporting, push protection with secret scanning, Dependabot alerts and updates, and CodeQL. It warns when legacy branch protection could overlap active rulesets.

Entities: gh secure (project), CodeQL (project), merge enforcement (decision).

Compare the preview with effective branch rules. Verify separately whether a finding blocks a merge and whether maintainers have published reporting instructions. The extension leaves `SECURITY.md` to the maintainer. This account covers public repositories.

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-github-gh-secure-repository-settings.md)

## Checking workflow state after an outage

GitHub reports that on November 9, a change in how the new region counted requests left its rate limits too low for the migration. Retries amplified the load. Moving traffic back restored service, but some runs still held their concurrency groups. On November 10 a background job overloaded repository servers and some events needed retriggering. On November 11 a Cosmos DB outage left partial runs pending. GitHub canceled them and changed failed starts to report failure.

Entities: GitHub Actions (project), Azure Cosmos DB (project), concurrency group (concept).

Reconcile expected triggers, actual runs, required checks and held groups before replaying work. On November 25 a provider setting disrupted Copilot suggestions across regions. In a separate incident, a write pause exhausted a proxy’s connection pool and queued requests saturated its CPU. Failover reset its connections. Test shared dependencies as well as regional capacity. See [[distributed-systems-patterns]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-github-november-availability-incidents.md)

GitHub gives two durations for each incident. All times below are UTC and both columns use minutes.

| November incident | Heading | Approximate impact |
| --- | ---: | ---: |
| 9, 18:12 · Regional rate limits | 47 | 52 |
| 10, 16:10 · Repeated background work | 105 | 180 |
| 11, 20:48 · Cosmos DB outage | 33 | 57 |
| 25, 00:08 · Copilot provider setting | 67 | 120 |
| 25, 15:55 · Database proxy overload | 57 | 53 |

> superseded-by: [Customer impact summaries](../raw/2026-12-18-rss-github-november-availability-incidents.md) · 2026-12-18T09:04:02-05:00 · For customer experience, the explicitly labeled impact estimates supersede the heading durations. Both come from the same report, which leaves the discrepancy unexplained. Neither series supports precise downtime calculations. confidence: 1 source, last-confirmed 2026-12-18 (scope judgment only).

## Distinguishing a completed SARIF upload from a successful analysis

GitHub.com’s public preview uses the `completed` action of `code_scanning_analysis` for both success and failure. A success supplies an API URL for the upload’s analyses. A failure supplies sanitized errors. Uploads from Actions also carry run details.

Entities: GitHub code scanning (project), SARIF (concept), completion webhook (concept).

Correlate the upload with its originating run when available. Check the processing outcome before retrieving alerts. A failure with no alerts leaves coverage unknown. Test a failed upload as well as a successful upload with zero findings.

confidence: 1 source, last-confirmed 2026-12-23 (GitHub changelog). [Source](../raw/2026-12-23-rss-github-sarif-completion-webhook.md)

## Restricting build traffic on shared hosts

Harness describes an external gateway that uses a trusted certificate authority to inspect HTTPS methods, hosts, paths and headers. Two buckets on one host can have different policies. The gateway excludes request bodies from inspection and reportedly denies traffic if policy evaluation is unavailable.

Entities: Harness CI (project), Traceable (project), certificate trust (concept).

Relationship: Harness CI uses Traceable for policy decisions.

Inventory destinations first. Compare permitted and denied paths using synthetic data and verify trust separately in the host, container and language runtime. Review logs and allowed uploads separately. This account describes Harness Cloud and supplies no evidence of equivalent behavior on GitHub runners.

confidence: 1 source, last-confirmed 2026-12-24 (vendor design account, enforcement unverified). [Source](../raw/2026-12-24-web-harness-ci-egress-controls.md)

## Verifying the effective CodeQL configuration

GitHub shows a repository-local query pack alongside a built-in suite. A project can keep the pack local. With a manual build, the article filters reported SARIF after analysis. That removes visible findings while leaving the analyzed input unchanged.

Entities: CodeQL (project), codeql-config.yml (file), QL pack (library), SARIF (concept).

Relationship: Advanced setup uses the configuration passed to the initialization step.

Inspect the effective suite and pack list, then compare unfiltered and published reports on a known fixture. Check the build includes generated code. For central defaults, see [[github-actions-platform-operations#2026-08-13 compile additions: CodeQL default setup configuration at scale]].

confidence: 1 source, last-confirmed 2026-12-26 (GitHub walkthrough with an incomplete first excerpt). [Source](../raw/2026-12-26-rss-github-custom-codeql-configuration.md)

Earlier claim · The first configuration excerpt is described as selecting both the extended suite and local queries.

> superseded-by: [Complete configuration under “Write a CodeQL query”](../raw/2026-12-26-rss-github-custom-codeql-configuration.md#write-a-codeql-query-and-upload-it-to-your-repository) · 2026-12-26T09:04:38-05:00 · The short excerpt contains only exclusions. The later example explicitly selects both under `queries`. Use that list to check intent.

## Verifying the artifact and the SBOM separately

GitHub’s binary example identifies a file by path. The image example supplies the fully qualified, untagged image name and a separate digest. An SBOM attestation adds the generated inventory path. The CLI requires an explicit predicate type when verifying that inventory.

Entities: GitHub Actions (project), actions/attest (library), artifact digest (concept), SBOM predicate (concept).

Relationship: Verification uses the expected repository and artifact identity. An SBOM check also depends-on selecting the intended predicate.

Verify the release candidate against its producing repository, then check the expected SPDX or CycloneDX statement. Include a mismatched artifact as a negative control. Review inventory completeness separately. See [[container-supply-chain-and-compliance]].

confidence: 1 source, last-confirmed 2026-12-28 (GitHub guide, repository eligibility and artifacts untested). [Source](../raw/2026-12-28-web-github-actions-build-attestations.md)

## Separating environment approvals from deployment records

With `deployment: false`, GitHub creates no deployment record. Wait timers and required reviews still apply, and the job can access environment secrets once the checks pass. A custom protection app needs a deployment object, so the incompatible job fails. Sharing an environment alone does not serialize jobs.

Entities: GitHub Actions (project), deployment object (concept), concurrency group (concept).

Relationship: Custom approval depends-on a deployment object. Serialization uses a concurrency group shared by every participating workflow.

Check every workflow targeting the same environment. Keep deployment records where protection apps need them and exercise overlapping releases before relying on serialization.

confidence: 1 source, last-confirmed 2026-12-28 (GitHub deployment guide, custom rules described as preview). [Source](../raw/2026-12-28-web-github-actions-deployment-controls.md)

### Pending releases in the same group

The deployment example replaces an older pending run with the newest one. The May changelog separately documents an opt-in queue of up to 100 pending runs with `queue: max` and cancellation of running work disabled or unset. The example omits that option, so both descriptions apply to different configurations.

confidence: 2 sources, last-confirmed 2026-12-28 (one GitHub example and one GitHub feature notice). [Deployment example](../raw/2026-12-28-web-github-actions-deployment-controls.md) and [queue option](../raw/2026-05-16-rss-github-changelog-actions-github-actions-concurrency-groups-now-allow-l.md).

## Identifying both workflows in a deployment grant

GitHub’s reusable workflow example describes the caller in ordinary claims such as `repository` and `ref`. The separate `job_workflow_ref` identifies the called workflow file and revision. For providers that accept only standard claims, the guide describes including the called reference in a customized subject.

Entities: GitHub Actions (project), OpenID Connect (concept), reusable workflow (file), deployment trust (decision).

Relationship: A grant restricted to both sides depends-on checking the caller and the called workflow reference under the provider’s supported claim rules.

Test an approved caller with the wrong reusable revision and an unapproved caller with the right revision. Require both to fail. Check the audience and actual subject format without retaining live tokens.

confidence: 1 source, last-confirmed 2026-12-29 (GitHub guide, provider-specific matching untested). [Source](../raw/2026-12-29-web-github-actions-reusable-workflows-oidc.md)

## Distinguishing pending replacement from cancellation

By default a new arrival replaces the pending run and leaves the active one running. `queue: max` allows up to 100 waiting entries and cancels overflow. Combining it with `cancel-in-progress: true` fails validation. FIFO follows when a run begins waiting for the group, so earlier dispatch alone cannot establish release order.

Entities: GitHub Actions (project), concurrency group (concept), queue policy (decision).

Relationship: Serialization uses a case-insensitive group within a repository. Stopping active work depends-on the cancellation setting.

Hold one run active and submit two more. Compare which run survives under each queue policy. Delay one job before it joins the group and record the wait order. Include the workflow name in the key only when different workflows should run independently.

confidence: 1 source, last-confirmed 2026-12-29 (GitHub concurrency reference for ordering, overflow and invalid combinations). [Source](../raw/2026-12-29-web-github-actions-workflow-concurrency.md)

> The concurrency examples say that sharing a group automatically cancels running work.
>
> superseded-by: [Explicit concurrency settings](../raw/2026-12-29-web-github-actions-workflow-concurrency.md#using-concurrency-in-different-scenarios) · 2026-12-29T09:04:25-05:00 · The cancellation example enables the flag. The option definitions and deployment example distinguish pending replacement from stopping the active run.

The default of one pending slot now has support from three GitHub documents. The changelog and concurrency guide also agree on the optional longer queue. See [[github-actions-platform-operations#Pending releases in the same group]].

confidence: 3 sources, last-confirmed 2026-12-29 (reinforced default behavior, one publisher). [Concurrency](../raw/2026-12-29-web-github-actions-workflow-concurrency.md), [deployment example](../raw/2026-12-28-web-github-actions-deployment-controls.md) and [queue announcement](../raw/2026-05-16-rss-github-changelog-actions-github-actions-concurrency-groups-now-allow-l.md).

## Checking where image attestations are enforced

GitHub’s Kubernetes guide requires registry-published provenance, the Sigstore Policy Controller, a trust root and an organization policy. Enforcement starts in namespaces opted in with `policy.sigstore.dev/include=true`. Installing the controller alone leaves the check inactive.

Entities: GitHub Actions and Sigstore Policy Controller (projects), ClusterImagePolicy (concept).

Relationship: Admission depends-on namespace selection and image matching. The build uses `push-to-registry` to publish the evidence. See [[github-actions-platform-operations#Verifying the artifact and the SBOM separately]].

In a disposable cluster, compare an approved image with an unsigned image and one from a different organization. Repeat in a control namespace and test exemption-only, overlapping and unmatched fully qualified names. Record admission decisions before relying on exceptions.

confidence: 1 source, last-confirmed 2026-12-30 (GitHub guide, ambiguous exemption example, no cluster verification). [Source](../raw/2026-12-30-web-github-actions-enforce-artifact-attestations.md)

The example promises admission for an exempt image outside the included organization. The same guide’s matching note says every admitted image must match the include list and that an overlap is rejected.

> superseded-by: [explicit matching conditions](../raw/2026-12-30-web-github-actions-enforce-artifact-attestations.md#matching-images) · 2026-12-30T14:44:50-05:00. For release decisions, treat the example’s promised exception as unproven. The specific rejection rules contradict it and give a conservative expectation for tests. Require a recorded admission result before depending on an exemption.

confidence: 1 source, last-confirmed 2026-12-30 (conflict within the guide, actual chart behavior unresolved).

## Restricting cloud access by workflow event

A job with `id-token: write` can request a GitHub identity token. The cloud provider uses its own trust conditions to decide whether to exchange it for temporary credentials. GitHub documents `dynamic` as the event name on tokens requested for Dependabot update jobs.

Access depends on which claims the provider can enforce. Restrict the repository and deployment context. Where event matching is supported, allow only intended events. Test an approved deployment and an unrelated update job, recording decisions without logging tokens. See [[azure-agent-automation-and-identity#Matching GitHub subjects to Azure federation]].

Entities: GitHub Actions and Dependabot (projects), OpenID Connect (concept), cloud trust conditions (decision).

confidence: 1 source, last-confirmed 2027-01-02 (GitHub configuration guidance, provider claim support varies). [Source](../raw/2027-01-02-web-github-actions-cloud-oidc.md)

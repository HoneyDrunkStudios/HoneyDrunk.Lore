# AI-Assisted Software Practice

## Decision-useful summary
The strongest practical signal is conservative: AI increases throughput, but teams need smaller changes, guardrails, ruthless documentation, automated verification, security skepticism, explicit harness/context design, and evidence from real use. Fowler/Thoughtworks materials frame AI as a forcing function to revisit fundamentals rather than abandon them. The newer May 2026 sources sharpen that point: Simon Willison says vibe coding and agentic engineering are blurring as agents become more reliable, so usage/provenance and exercised software matter more than polished repos; a CivicSurvival case study shows nontraditional developers can ship large systems with AI only when they formalize architecture, context, analyzers, logs, audits, and live testing. [sources: raw/2026-05-03-rss-martin-fowler-fragments-april-9.md; raw/2026-05-03-rss-martin-fowler-fragments-april-14.md; raw/2026-05-03-rss-martin-fowler-fragments-april-21.md; raw/2026-05-03-rss-martin-fowler-fragments-april-29.md; raw/2026-05-06-rss-martin-fowler-fragments-may-5.md; raw/2026-05-03-rss-simonwillison-zig-ai-contribution-policy.md; raw/2026-05-07-rss-simon-willison-vibe-coding-and-agentic-engineering-are-getting-closer-.md; raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md]

## Claims
- Fowler's May 5 fragment describes Rahul Garg's Lattice as an open-source framework/plugin that operationalizes AI-assisted programming patterns with composable skills (`atoms`, `molecules`, `refiners`) and a `.lattice/` living context layer for project standards, decisions, and review insights. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-martin-fowler-fragments-may-5.md]
- Jessica Kerr's conversation-log tooling example highlights a double feedback loop: developers change both the product being built and the tools/environment used to build it, making internal reprogrammability newly valuable with AI-speed iteration. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-martin-fowler-fragments-may-5.md]
- Willem van den Ende's local-model coding-agent setup argues that model quality is not the only axis; harness quality, skills, extensions, sandboxing, and local/open models may be good enough for daily work for some developers. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-martin-fowler-fragments-may-5.md]
- Fowler's May 5 fragment repeats the unresolved internal-quality question for agentic programming via Kent Beck's “Genie Tarpit”: AI tools can pile on complexity unless they preserve future-friendly design quality. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-martin-fowler-fragments-may-5.md]
- Prior Fowler/Thoughtworks fragments emphasize small changes, guardrails, documentation, tests/typecheckers/automated gates, security skepticism, and established engineering fundamentals as counterweights to AI speed. confidence: 5 sources, last-confirmed 2026-05-06. [sources: raw/2026-05-03-rss-martin-fowler-fragments-april-9.md; raw/2026-05-03-rss-martin-fowler-fragments-april-14.md; raw/2026-05-03-rss-martin-fowler-fragments-april-21.md; raw/2026-05-03-rss-martin-fowler-fragments-april-29.md; raw/2026-05-06-rss-martin-fowler-fragments-may-5.md]
- The Zig project has a strict anti-LLM contribution policy: no LLMs for issues, pull requests, or bug-tracker comments, including translation. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-03-rss-simonwillison-zig-ai-contribution-policy.md]
- Simon Willison argues that vibe coding and responsible agentic engineering are blurring because agent reliability means even production code may no longer receive line-by-line human review; the goal should remain higher-quality production systems, not lower-quality output faster. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-simon-willison-vibe-coding-and-agentic-engineering-are-getting-closer-.md]
- Willison says polished repos, readmes, commits, and comprehensive tests are no longer enough evidence of care because agents can generate them quickly; actual sustained use by the author or other users becomes more important provenance. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-simon-willison-vibe-coding-and-agentic-engineering-are-getting-closer-.md]
- The CivicSurvival case study says large AI-assisted codebases need externalized memory and guardrails: project rules, RAG/navigation, custom analyzers, detailed logs, build gates, and structured audits. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md]
- CivicSurvival reports 158,583 C# lines, 31,219 TypeScript/React lines, 542 ECS systems, 369 UI components, 300+ custom Roslyn analyzers, 2,503 commits, and a custom MCP/RAG server over about three net months; treat as a self-reported case study, not an audited benchmark. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md]
- CivicSurvival's audit lesson is that “free prompt + narrow scope + correct context” found higher-yield bugs than repeated checklist prompts after known categories were exhausted, while repeated waves degraded into false positives and still could not replace live playtesting. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md]
- Google's production-agent refactor case study reinforces the same software-practice lesson from a different angle: monolithic scripts and prompt-enforced JSON should be replaced with orchestrated narrow agents, runtime schemas, dynamic RAG, traces, and framework-level retry/timeout controls. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-08-rss-google-developers-blog-production-ready-ai-agents-5-lessons-from-refac.md]
- Anthropic's Opus 4.7 release claims better instruction following and literalness, which means older prompts/harnesses may need re-tuning rather than blind model substitution. confidence: 1 source, last-confirmed 2026-05-08. [source: raw/2026-05-07-web-anthropic-news-introducing-claude-opus-4-7.md]

## Typed entities
- person: Martin Fowler
- person: Simon Willison
- person: Rahul Garg
- person: Jessica Kerr / Jessitron
- person: Willem van den Ende
- person: Kent Beck
- project/framework: Lattice
- file/directory: `.lattice/`
- project: Zig
- project: Bun
- project/mod: CivicSurvival
- tool: Claude Code
- tool/protocol: MCP
- tool/system: CivicRAG
- analyzer type: Roslyn analyzer
- framework: Google Agent Development Kit (ADK)
- model: Claude Opus 4.7
- feature: structured outputs/Pydantic schemas
- standard/tooling: OpenTelemetry
- concept: AI-assisted coding
- concept: vibe coding
- concept: agentic engineering
- concept: agentic programming
- concept: internal reprogrammability
- concept: local/open models
- concept: coding-agent harness
- concept: externalized project memory
- concept: live usage provenance
- decision/policy: Zig anti-LLM contribution policy

## Explicit relationships
- AI-assisted coding depends-on verification gates to remain safe at higher throughput.
- Lattice uses composable skills and living project context to operationalize engineering standards for AI coding assistants.
- Local/open-model workflows depend-on harness quality, sandboxing, and custom extensions as much as raw model power.
- Internal reprogrammability is reinforced by AI-speed tooling changes because the development environment can be shaped alongside the product.
- Zig anti-LLM contribution policy contradicts the common default of accepting AI-assisted open-source submissions.
- Kent Beck's Genie Tarpit argument contradicts claims that internal quality no longer matters for agentic programming.
- vibe coding and agentic engineering converge when agent reliability reduces line-by-line human review, increasing the importance of gates, provenance, and operational use.
- CivicSurvival uses MCP/RAG, Roslyn analyzers, logs, and build gates to constrain AI-generated code.
- custom analyzers supersede recurring one-shot review findings by converting them into enforced build-time rules.
- AI audits depend-on narrow scope and evidence, but live gameplay/product testing supersedes static agent audits for experience quality.
- Prompt-only structure enforcement is superseded by runtime schemas where strict machine-readable outputs are needed.
- Model upgrades depend-on harness/prompt revalidation because stronger instruction following can change behavior.

## HoneyDrunk implications
- Keep AI coding workflows test-first and diff-small; the faster the agent, the more important the gate.
- Treat OpenClaw/Honeyclaw skills, repo instructions, and living context as first-class product surfaces; harness quality compounds.
- For any large HoneyDrunk AI-coded system, convert repeated mistakes into analyzers or automated checks instead of hoping agents remember.
- Treat “has this been used hard for days/weeks?” as a stronger trust signal than repo polish when evaluating AI-built tools.
- Explore local/open model paths for privacy-sensitive or cost-sensitive workflows, but keep sandbox/zero-trust controls regardless of model location.
- When contributing upstream, check project AI policies before using LLM-generated text or code.
- Treat model upgrades like dependency upgrades: run representative tasks, measure token/cost shifts, and adjust prompts before changing defaults.

## Confidence and quality notes
- Quality posture: decision-usable for team practice; source set is commentary-heavy and case-study-heavy, not controlled empirical measurement.
- Contradictions: Zig policy is captured as a differing governance stance, not a universal rule; local-model “good enough” is one practitioner report, not a broad benchmark.
- Weak claims: CivicSurvival metrics and audit yields are self-reported and should be treated as pattern evidence, not performance guarantees.
- Privacy filter: no private details copied; public author names and project/tool names retained.

## 2026-05-18 compile additions

### Claims
- Unmesh Joshi argues that in the LLM era the durable value of code shifts toward code as shared conceptual model and vocabulary: types, interfaces, invariants, workflows, and naming encode domain understanding for humans and LLMs. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-martin-fowler-what-is-code.md]
- Joshi names “cognitive debt” as the risk that LLMs introduce plausible vocabulary, abstractions, and structures faster than a team builds shared understanding. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-martin-fowler-what-is-code.md]
- Fowler's May 14 fragment says LLM-assisted legacy lift-and-shift may now be cheaper as a first migration step, but should not be the endpoint; teams still need user/business-outcome review after the mechanical port. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-martin-fowler-fragments-may-14.md]
- Fowler's May 14 fragment reinforces that junior-developer judgment transfer needs pairing and human review; fully automated spec/code review can block the learning that SPDD is meant to preserve. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-martin-fowler-fragments-may-14.md]
- James Pritchard's quoted position is that many product “agents” should instead be deterministic workflows with LLM function calls because known execution paths are easier to compose, debug, fail, and cost-control than autonomous conversations. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-martin-fowler-fragments-may-14.md]
- Pritchard also warns that markdown skills are often overused where architecture, clean code patterns, tests, hooks, and computational harness pieces would be more reliable. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-martin-fowler-fragments-may-14.md]

### Typed entities
- person: Unmesh Joshi
- person: James Pritchard
- person: Martin Fowler
- concept: code as shared conceptual model
- concept: cognitive debt
- concept: bounded context
- concept: ubiquitous language
- concept: lift-and-shift legacy migration
- concept: interrogatory LLM
- concept: Structured-Prompt-Driven Development / SPDD
- concept: skills overuse
- decision: prefer deterministic LLM function/workflow over runtime agent when path is known

### Explicit relationships
- Code vocabulary uses domain concepts, technical framework concepts, types, interfaces, invariants, and tests as LLM-readable harness/context.
- Cognitive debt is caused when LLM-generated abstractions outpace team understanding.
- Strong code structure supersedes prompt-only context as the primary harness for reliable coding agents.
- LLM-assisted lift-and-shift supersedes prior cost assumptions for some legacy migrations, but depends-on post-port simplification and business-outcome review.
- Deterministic workflows supersede autonomous agents when the workflow path is known.
- Pair programming uses expert/junior collaboration to transfer agentic-programming judgment.

## 2026-05-21 compile additions

### Claims
- Thoughtworks' maintainability-sensor experiment defines maintainability as making code easy and low-risk to change over time, and identifies early AI-codebase warning signs such as small adjustments touching too many files or breaking previously working behavior. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-martin-fowler-maintainability-sensors-for-coding-agents.md]
- Basic lint rules that target common AI shortcomings include maximum argument count, file length, function length, and cyclomatic complexity; the author notes these often require explicit configuration rather than relying on default ESLint presets. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-martin-fowler-maintainability-sensors-for-coding-agents.md]
- Custom lint/dependency messages can act as self-correction guidance: the sensor should explain the architectural intent and when exceptions are acceptable, not merely report a violation. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-martin-fowler-maintainability-sensors-for-coding-agents.md]
- Dependency-cruiser-style rules can enforce layer boundaries and folder structure, but import/path rules cannot fully evaluate semantic modularity. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-martin-fowler-maintainability-sensors-for-coding-agents.md]
- Raw coupling metrics alone produced noisy AI conclusions because legitimate hubs such as factories or shared schema contracts can look like high-coupling problems without domain context; coupling data is more useful for review risk triage than as standalone design authority. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-martin-fowler-maintainability-sensors-for-coding-agents.md]
- Inferential modularity reviews using strong design prompts surfaced semantic issues missed by computational sensors, including duplicate route logic, inconsistent backend-calling patterns, repeated request parameters across layers, and responsibilities hidden in surprising places. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-martin-fowler-maintainability-sensors-for-coding-agents.md]

### Typed entities
- person: Birgitta Böckeler
- organization: Thoughtworks
- tool: ESLint
- tool: Semgrep
- tool: dependency-cruiser
- tool: GitLeaks
- tool: coupling-analyser
- concept: maintainability sensor
- concept: AI modularity review
- concept: computational sensor
- concept: inferential sensor
- concept: self-correction guidance

### Explicit relationships
- Maintainability sensors use automated and inferential feedback to reduce AI-generated technical debt before human review.
- Custom lint guidance supersedes generic tool output when the goal is agent self-correction.
- Dependency rules depend-on expressible import/folder boundaries and cannot supersede semantic modularity review.
- Coupling metrics depend-on domain interpretation; legitimate architectural hubs can contradict naive “god module” findings.
- AI modularity reviews complement computational sensors by reading code semantics and tradeoffs.

### HoneyDrunk implications
- Promote recurring AI-review findings into analyzers, lint rules, dependency rules, or focused modularity-review prompts.
- Start with cheap computational gates for known AI failure modes, but reserve semantic LLM review for changed-file modularity and responsibility placement.
- Treat agent-created suppressions and threshold increases as review hotspots, not hidden debt.

## 2026-05-23 compile additions

### Claims
- Fowler's formal definition keeps “vibe coding” narrow: prompting an LLM to build/change an application while deliberately not reading the generated code; he distinguishes this from agentic programming, where developers still care about and review internal code structure. confidence: 1 source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-martin-fowler-bliki-vibe-coding.md]
- Fowler says vibe coding is best suited to disposable software, personal tools, prototypes, or limited-audience apps; broader or sensitive use raises maintainability, correctness, and security risks because the code is not inspected. confidence: 1 source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-martin-fowler-bliki-vibe-coding.md]
- Architecture Notes' “Enforce” roundup reinforces a verification gap: LLM-generated code can compile and pass tests while missing performance-critical invariants, citing a reported SQLite-vs-LLM Rust rewrite lookup gap of 0.09 ms versus 1,815.43 ms. Treat as secondary roundup evidence until the benchmark source is checked. confidence: 1 roundup source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-architecture-notes-arc-notes-weekly-105-enforce.md]

### Typed entities
- person: Martin Fowler
- person: Andrej Karpathy
- concept: vibe coding
- concept: agentic programming
- concept: verification gap
- concept: disposable software
- database: SQLite
- language: Rust

### Explicit relationships
- vibe coding contradicts agentic programming when the human stops inspecting code structure.
- Vibe-coded software depends-on limited scope and low blast radius because maintainability/correctness/security evidence is weak.
- Verification gates supersede “passes tests” as trust evidence when generated code might miss system invariants.

### HoneyDrunk implications
- Use vibe coding freely for throwaway internal prototypes, but require agentic-programming discipline for anything connected to credentials, users, data, revenue, or production workflows.
- Add performance and invariant checks to AI-code review where correctness tests alone can pass.

## 2026-05-30 compile additions

### Claims
- Fowler's May 27 fragment summarizes Ian Johnson's AI-assisted codebase restructuring: after adding characterization tests, static analysis, and architectural patterns, the human role could move from micromanaged in-the-loop review toward on-the-loop curation because gates forced better agent behavior. confidence: 1 Fowler fragment source summarizing a practitioner series, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-martin-fowler-fragments-may-27.md]
- The same fragment cites Adam Tornhill's cognitive-endurance warning: agentic coding increases decision density, so even productive agent use can be mentally expensive and should be scoped around small tasks, automation, and verification mechanisms. confidence: 1 Fowler fragment source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-martin-fowler-fragments-may-27.md]
- Fowler's fragment argues public-to-private source closure is not an effective substitute for secure-by-design delivery, ownership, and remediation against LLM-augmented attackers. confidence: 1 Fowler fragment source citing UK GDS position, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-martin-fowler-fragments-may-27.md]
- GitHub Copilot guidance for .NET reinforces task-first delegation: chat for understanding/planning, agentic workflows for bounded change-and-verify tasks, and careful review of resulting diffs. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-doing-more-with-github-copilot-as-a-net-developer.md]

### Typed entities
- person: Martin Fowler
- person: Kent Beck
- person: Ian Johnson
- person: Adam Tornhill
- organization: UK Government Digital Service / GDS
- concept: on-the-loop human-AI collaboration
- concept: in-the-loop human-AI collaboration
- concept: characterization tests
- concept: cognitive endurance
- product: GitHub Copilot

### Explicit relationships
- Automated quality gates enable on-the-loop agent supervision by forcing behavior before human review.
- Cognitive endurance limits contradict hype around human attention over many parallel agent streams.
- Secure-by-design remediation supersedes repository closure as a response to LLM-augmented security risk.
- Copilot agentic workflows depend-on bounded tasks and reviewable diffs.

### HoneyDrunk implications
- Increase agent autonomy only where tests, static analysis, logs, and architectural rules can constrain it.
- Avoid workflows that force Oleg/Honeyclaw to context-switch across many high-stakes agent threads at once; machine parallelism is different from human attention parallelism.
- Keep source-security policy grounded in real controls, not obscurity.

## 2026-05-31 compile additions

### Claims
- Thoughtworks' VibeSec Reckoning reports two AI-assisted prototype near misses: public storage recommendations for sensitive assets and excessive service-account token permissions; both were caught by humans asking security questions. confidence: 1 Thoughtworks/Fowler source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-martin-fowler-the-vibesec-reckoning.md]
- The source argues "be secure" prompting is not equivalent to enforcement: non-negotiable rules must be codified in the development lifecycle through context files, secure templates, scanners, pre-commit/build gates, and review. confidence: 1 Thoughtworks/Fowler source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-martin-fowler-the-vibesec-reckoning.md]
- The article maps harness controls to guides/sensors and computational/inferential controls: context rules can steer the model, while linters, tests, SAST, credential scanning, infrastructure validation, dependency checks, and security review validate outputs. confidence: 1 Thoughtworks/Fowler source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-martin-fowler-the-vibesec-reckoning.md]
- The article recommends daily security intelligence feeds for CVEs, platform advisories, and AI coding tool issues so vulnerabilities are noticed near disclosure time. confidence: 1 Thoughtworks/Fowler source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-martin-fowler-the-vibesec-reckoning.md]
- OpenAI's Tax AI case study reinforces agentic software practice by turning production evidence into scoped engineering tasks: practitioner corrections are captured, grouped, converted into eval targets, and then given to Codex with traces, repo context, skills, docs, targeted evals, and regression suites. confidence: 1 official/vendor-partner source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-openai-via-tldr-ai-building-self-improving-tax-agents-with-codex.md]

### Typed entities
- concept: VibeSec
- organization: Thoughtworks
- concept: security context file
- concept: daily security intelligence feed
- control: SAST scanning
- control: credential scanning
- control: infrastructure validation
- control: secure-by-default template
- product/system: Tax AI
- product/tool: Codex
- concept: production trace
- concept: targeted eval

### Explicit relationships
- Security context files guide AI-assisted coding but depend-on computational sensors for enforcement.
- Secure-by-default templates reduce the chance that nontechnical builders accept insecure AI suggestions under deadline pressure.
- Production traces and practitioner corrections cause targeted evals, which enable scoped AI-assisted product improvements.
- Human review complements Codex-generated fixes because ambiguous corrections can reflect workflow noise or product judgment rather than a code defect.

### HoneyDrunk implications
- Create HoneyDrunk security rules as both agent context and executable gates; do not stop at markdown.
- If business/non-engineering prototypes become durable tools, require the same storage, IAM, secrets, dependency, and review gates as engineering-owned apps.
- Build improvement loops around evidence bundles: trace, expected output, actual output, source artifacts, scoped code surface, eval command, and regression suite.

## 2026-06-01 compile additions

### Claims
- Stephen Toub's dotnet/runtime report says Copilot Coding Agent created 878 PRs from 2025-05-19 through 2026-03-22, with 535 merged, 253 closed, 90 open, and a 67.9% success rate under explicit maintainer assignment; the report cautions that CCA tasks are not comparable to human PR populations. confidence: 1 Microsoft/.NET source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ten-months-with-copilot-coding-agent-in-dotnet-runtime.md]
- The same report identifies sweet spots for cloud coding agents: mechanical cleanup/removal, test additions, refactoring, and clearly described bug fixes; it flags harder areas such as native/cross-platform code, architecture-heavy work, and tests that accidentally encode existing incorrect behavior. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-ten-months-with-copilot-coding-agent-in-dotnet-runtime.md]
- Warne's Claude Code reflection says AI coding shifts developer time away from typing boilerplate and toward understanding, review, testing, exploratory checks, and codebase learning; it explicitly rejects treating AI as an excuse not to understand the system. confidence: 1 practitioner source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-with-claude-less-coding-more-testing.md]
- System Design Newsletter's agent-use article frames agent delegation risk around four factors: how fast mistakes are discovered, how easy answers are to check, how much can break, and whether the result can be undone. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-how-to-get-ahead-of-99-of-software-engineers-with-ai-agents.md]

### Typed entities
- product: GitHub Copilot Coding Agent / CCA
- repository: dotnet/runtime
- product: Claude Code
- concept: task reversibility
- concept: reviewable diff
- concept: exploratory testing
- concept: AI-generated tests

### Explicit relationships
- Coding-agent success depends-on task shape, available verification, repository instructions, and human review.
- Mechanical cleanup and scoped refactoring complement cloud coding agents because success criteria are easier to search, test, and review.
- Human understanding supersedes agent output when the developer is accountable for the change.
- Agent autonomy contradicts high-blast-radius work when feedback is slow, evidence is ambiguous, or rollback is difficult.

### HoneyDrunk implications
- Prefer assigning agents small reversible tasks with clear issue descriptions, tests to run, and reviewable diffs.
- Review AI-generated tests for behavior validity; do not let agents freeze existing bugs as expected behavior.
- Keep incident diagnosis and product/architecture judgment human-owned even when agents gather evidence quickly.

## 2026-06-02 compile additions

### Claims
- Sean Goedecke's agent-vs-pipeline essay says pipelines are better when context size, GPU cost, or local-model constraints must be tightly bounded; agents are better when context gathering is uncertain, the task needs action/reaction loops, or the problem is hard enough that one-shot context assembly is unlikely to work. confidence: 1 practitioner source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-sean-goedecke-build-agents-not-pipelines.md]
- The same essay argues prompt injection and unsafe action risks exist in both pipelines and agents whenever untrusted human-generated data is fed to an LLM; tool/action constraints and human approval remain necessary in either design. confidence: 1 practitioner source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-sean-goedecke-build-agents-not-pipelines.md]
- Simon Willison's Pasted File Editor prototype was built with Codex desktop and implements a UI pattern similar to Claude's large-paste attachment behavior: long pasted text becomes an attachment instead of replacing/editor-polluting the active text area. confidence: 1 practitioner source, last-confirmed 2026-06-02. [source: raw/2026-06-02-rss-simon-willison-pasted-file-editor.md]
- GameMaker's GMRT/GM-CLI release includes Claude Code in the new command-line toolchain so developers can inspect project structure, debug, manage build configuration, and use natural-language terminal workflows; GameMaker frames AI use as optional and complementary, with CLI/API/MCP/GitHub Actions surfaces available without embedded GameMaker-run AI servers. confidence: 1 Game Developer trade-press source quoting GameMaker, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-game-developer-gamemaker-incorporates-claude-code-to-enable-ai-assiste.md]

### Typed entities
- concept: pipeline
- concept: agent
- concept: prompt injection
- tool/prototype: Pasted File Editor
- product: Codex desktop
- product/tool: GameMaker GMRT
- tool: GM-CLI
- product: Claude Code
- protocol: MCP Server
- platform: GitHub Actions

### Explicit relationships
- Pipeline design uses coded control flow; agent design delegates control flow to the model plus tools.
- Action safety depends-on constrained tools and approval gates in both pipeline and agent designs.
- Attachment-aware paste handling reduces context pollution in AI-assisted editing.
- GameMaker's Claude Code integration depends-on CLI/API/MCP surfaces rather than an embedded always-on AI server.

### HoneyDrunk implications
- Pick agents only when the task shape needs iterative context discovery or action feedback; use pipelines for bounded bulk processing and local-model constraints.
- Build prompt/file UI that separates instructions from source attachments so users can inspect and remove large context chunks deliberately.
- Treat game-engine CLI/MCP integration as the enabling layer for AI-assisted workflows; do not bind the studio to an IDE-only AI path.

## 2026-06-03 compile additions

### Claims
- Fowler's June 2 fragment reinforces that common AI productivity metrics such as lines of code, tickets closed, or self-reported productivity are weak evidence; qualitative developer reports may still be useful when treated as non-conclusive signal. confidence: 1 Fowler fragment source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-martin-fowler-fragments-june-2.md]
- Fowler's summary of benchmark catch-up argues there are few stable frontier capability moats: open models have been closing gaps faster over time, so model choice should be revisited with current local evals rather than treated as permanent. confidence: 1 Fowler fragment source summarizing RedMonk analysis, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-martin-fowler-fragments-june-2.md]
- Fowler's hallucinated-citation note frames fake AI-generated citations as data poisoning: polished reports with false references can mislead future researchers and model-generated synthesis. confidence: 1 Fowler fragment source citing GPTZero investigation, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-martin-fowler-fragments-june-2.md]
- Fowler's Mozilla security-bug note says model and harness improvements turned AI-generated security bug finding from noisy reports into a high-signal defensive practice for Firefox, but the lesson is the combination of steering, scaling, and filtering rather than raw model prompting. confidence: 1 Fowler fragment source summarizing Mozilla report, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-martin-fowler-fragments-june-2.md]
- Fowler's generative-debt note says degraded codebases become training examples for future LLM work: models reproduce confused concepts and local style, so technical debt now affects both humans and agents. confidence: 1 Fowler fragment source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-martin-fowler-fragments-june-2.md]
- n8n's reliability article recommends explicit prompt structure, prompt versioning, JSON schemas, clear tool descriptions, fixed/dynamic/agent-decided parameters, sub-workflows, guardrails, and routing logic for production agents. confidence: 1 n8n source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-n8n-blog-how-can-i-make-ai-agents-more-reliable-and-restrict-the-actio.md]
- MAI-Code-1-Flash is positioned as a Copilot-harness-trained coding model with adaptive solution length; Microsoft claims benchmark and token-efficiency gains over Claude Haiku 4.5, but this is vendor evidence and should become a local eval candidate rather than a default routing decision. confidence: 1 Microsoft AI product source, last-confirmed 2026-06-03. [source: raw/2026-06-03-web-microsoft-ai-introducing-mai-code-1-flash.md]

### Typed entities
- person: Martin Fowler
- person: Greg Wilson
- person: Benedict Evans
- person: Stephen O'Grady
- organization: Mozilla
- concept: hallucinated citation
- concept: generative debt
- product/platform: n8n
- control: prompt versioning
- control: structured output parser
- control: sub-workflow
- model: MAI-Code-1-Flash
- concept: adaptive solution length control

### Explicit relationships
- AI productivity metrics depend-on context and should not supersede outcome quality, defect rates, maintainability, or local task evals.
- Hallucinated citations poison downstream research because false public artifacts can be retrieved and reinforced later.
- Generative debt is caused when LLMs imitate degraded abstractions, naming, and patterns already present in the codebase.
- Reliable agents depend-on layered workflow controls rather than a single "be reliable" instruction.
- Coding-model benchmark claims depend-on the production harness and should be tested against HoneyDrunk tasks before routing changes.

### HoneyDrunk implications
- Report AI productivity with caveats: pair qualitative developer feedback with delivery quality, defect escape, review burden, and rework cost rather than raw output volume.
- Add citation checks to Lore/query outputs and any AI-generated research reports; false references should be treated as source-quality defects.
- Maintainability gates matter more with agents because agents will copy local precedent. Clean examples are part of the harness.
- For production workflows, prefer schema-validated outputs, narrow tool descriptions, fixed parameters where possible, and staged routing over a single broad agent.

### Quality notes
- Fowler fragments are curated commentary and secondary summaries; use them as practice signals. n8n and Microsoft sources are vendor-authored.

## 2026-06-04 compile additions

### Claims
- Thoughtworks' review-gates source proposes a three-part workflow for AI-assisted development: small milestones, review gates at two frequencies, and a living context file such as `AGENTS.md` plus `MILESTONES.md` updated after milestones. confidence: 1 Thoughtworks source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-thoughtworks-insights-how-to-implement-effective-review-gates-for-ai-a.md]
- Milestones keep AI-generated changes reviewable by splitting features into chunks that leave the codebase compilable, tested, and documented at each checkpoint. confidence: 1 Thoughtworks source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-thoughtworks-insights-how-to-implement-effective-review-gates-for-ai-a.md]
- Inner review gates stop after each red-green-refactor/test cycle to catch wrong assumptions before they propagate; outer review gates run at milestone boundaries with tests, lint, build, docs, design review, and context-file updates. confidence: 1 Thoughtworks source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-thoughtworks-insights-how-to-implement-effective-review-gates-for-ai-a.md]
- The source notes friction: models may over-implement instead of writing minimal TDD code, skip refactor judgment, probabilistically ignore context rules, and forget documentation updates unless explicitly gated. confidence: 1 Thoughtworks source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-thoughtworks-insights-how-to-implement-effective-review-gates-for-ai-a.md]

### Typed entities
- file: `AGENTS.md`
- file: `MILESTONES.md`
- practice: inner review gate
- practice: outer review gate
- practice: red-green-refactor
- concept: living context file
- concept: reviewable milestone

### Explicit relationships
- Milestones use dependency analysis to split features into reviewable, stable checkpoints.
- Inner gates complement TDD by forcing human review after each smallest tested assumption.
- Outer gates depend-on mechanical checks plus human design review before proceeding.
- Living context files preserve AI session continuity but do not supersede automated checks.

### HoneyDrunk implications
- Keep repo `AGENTS.md` and task milestone files short, current, and enforced by gates where possible.
- For agent-assigned implementation, require stable checkpoints: tests pass, docs updated where needed, context updated, and the diff is small enough to review.
- Treat skipped docs/context updates as workflow failures, not polish. Future agent sessions depend on those artifacts.

## 2026-06-05 compile additions

### Claims
- Carson Gross argues that AI has made code cheaper to create but more expensive to understand, because generated code can arrive faster than a team can read, validate, and build shared ownership around it. confidence: 1 practitioner essay source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-code-is-cheap-er.md]
- The essay recommends incremental LLM use and a "subtractive, constraining engineer" posture: say no, examine output closely, remove unnecessary layers, and resist complexity introduced by cheap code generation. confidence: 1 practitioner essay source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-code-is-cheap-er.md]
- Gross argues compiler-output analogies are misleading for LLM code because compilers are deterministic, preserve source as the authority, and target a narrow machine-code domain, while LLMs generate general software probabilistically. confidence: 1 practitioner essay source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-code-is-cheap-er.md]
- OpenAI's Codex product announcement positions Codex beyond software development: role-specific plugins bundle apps, skills, instructions, and workflows for data analytics, creative production, sales, product design, public-equity investing, and investment banking. confidence: 1 OpenAI source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-codex-for-every-role-tool-and-workflow.md]
- The same Codex announcement adds preview Sites for Business/Enterprise teams, where Codex can generate shared interactive websites/apps such as dashboards, planners, review workspaces, project boards, galleries, and lightweight tools; annotations let users point at a part of generated content and request targeted changes. confidence: 1 OpenAI source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-codex-for-every-role-tool-and-workflow.md]

### Typed entities
- person: Carson Gross
- concept: cheap code
- concept: expensive understanding
- concept: subtractive engineering
- product: Codex
- feature: role-specific plugins
- feature: Codex Sites
- feature: annotations
- plugin: data analytics plugin
- plugin: creative production plugin
- plugin: sales plugin
- plugin: product design plugin
- plugin: public equity investing plugin
- plugin: investment banking plugin

### Explicit relationships
- Cheap code generation increases complexity risk when understanding and review capacity do not scale with output volume.
- Subtractive engineering complements AI-assisted coding by reducing unnecessary code, layers, and semantic drift.
- Codex role plugins use bundled apps, skills, instructions, and workflows to extend agentic work beyond code changes.
- Codex Sites use generated interactive apps as collaborative work artifacts, while annotations provide localized refinement feedback.

### HoneyDrunk implications
- Keep HoneyDrunk agent changes small enough that a human can understand them; reject large semantic rewrites unless they are mechanically constrained and heavily tested.
- Treat deletion, simplification, and layer removal as positive AI-assisted engineering outcomes, not only net-new code output.
- For non-code studio workflows, role-specific plugin patterns are worth watching, but generated work surfaces still need source citations, permissions review, and owner approval before decisions.

### Quality notes
- Gross is practitioner commentary and should guide engineering posture, not serve as empirical productivity evidence. OpenAI claims are product-launch claims and need local plan/region/permission verification before workflow adoption.

## 2026-06-08 compile additions

### Claims
- Copilot code review skills and MCP support reinforce a team-practice pattern: standards, service catalogs, incidents, docs, and issue-tracker context can be pulled into AI review, but those same context/tool paths need repository-level governance and cost controls. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-shape-copilot-code-review-around-your-team.md; page: [[github-copilot-and-app-token-changes]]]
- VS Code Copilot's terminal-safety changes reinforce that AI-assisted development should keep passwords, passphrases, PINs, and verification codes in terminal-controlled input paths rather than sending them to the LLM. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-github-copilot-in-visual-studio-code-may-releases.md]
- The `VSCODE_AGENT` environment variable is a concrete signal that CLIs can adapt behavior when invoked by agents, aligning with prior agent-optimized CLI guidance. confidence: 1 GitHub changelog source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-github-copilot-in-visual-studio-code-may-releases.md]

### Typed entities
- product: Copilot code review
- protocol: Model Context Protocol
- directory: `.github/skills`
- environment variable: `VSCODE_AGENT`
- concept: terminal-controlled sensitive input
- concept: agent-aware CLI

### Explicit relationships
- AI review quality depends-on team context, but context/tool injection depends-on provenance, least privilege, and billing governance.
- Terminal-controlled secret entry supersedes LLM-mediated prompt handling for passwords, passphrases, PINs, and verification codes.
- Agent-aware CLIs use environment signals to switch output, prompts, and safety behavior for automated callers.

### HoneyDrunk implications
- Add `VSCODE_AGENT`, `AI_AGENT`, `CODEX_SANDBOX`, and related environment signals to HoneyDrunk CLI design notes so tools can choose noninteractive/structured/safe behavior.
- Keep authentication prompts outside model context by default, even in local trusted repos.

### Quality notes
- GitHub source is authoritative for these features; translate them into HoneyDrunk CLI standards only after checking behavior in the actual clients used.

## 2026-06-09 compile additions

### Claims
- Spotify's developer-experience source reports AI coding tool adoption above 99% weekly engineer usage, 94% self-reported productivity improvement, and 76% increased PR frequency; because these are internal/self-reported and output-heavy metrics, use them as platform signal rather than neutral productivity proof. confidence: 1 Spotify Engineering source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-coding-is-no-longer-the-constraint-scaling-developer-experience-to-tea.md]
- Spotify says agent performance is measurably worse in fragmented codebases and better where components follow consistent stacks, patterns, Backstage catalog metadata, Soundcheck standards, and golden-state lint/static-analysis feedback. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-coding-is-no-longer-the-constraint-scaling-developer-experience-to-tea.md]
- Thoughtworks' supervisory engineering article names a new "middle loop" between local coding and CI/CD: after an AI agent proposes a solution, human engineers align intent, synthesize multi-agent work, perform behavioral/differential review, and gate whether generated code is safe to merge. confidence: 1 Thoughtworks source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-supervisory-engineering-orchestrating-software-s-middle-loop-thoughtwo.md]
- The same source frames supervisory engineering around directing, evaluating, and correcting; the scarce skill shifts from syntax production to architectural mental models, task decomposition, review, and orchestration of machine-generated work. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-supervisory-engineering-orchestrating-software-s-middle-loop-thoughtwo.md]
- Anthropic's recursive-self-improvement essay says AI-generated code and research assistance already shift bottlenecks toward human review and direction-setting; it reports large internal Claude-authored code shares and productivity gains, but the evidence is lab-internal and should be treated as strategic signal, not a general benchmark. confidence: 1 Anthropic Institute source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-when-ai-builds-itself.md; page: [[ai-research-automation-and-recursive-self-improvement]]]

### Typed entities
- company/platform: Spotify
- product: Backstage
- agent: Honk
- control: Soundcheck
- concept: golden state
- concept: middle loop
- practice: supervisory engineering
- practice: directing
- practice: evaluating
- practice: correcting
- concept: human review bottleneck
- concept: recursive self-improvement

### Explicit relationships
- Agent productivity depends-on codebase consistency, catalog metadata, and enforced standards; inconsistent local precedent causes worse agent output.
- Supervisory engineering complements AI coding by moving human effort to intent setting, behavioral verification, architectural coherence, and merge gating.
- The middle loop depends-on automated tests, policy-as-code, targeted integration tests, and human judgment before CI/CD accepts AI-generated code.
- AI research/code acceleration causes human review and direction-setting bottlenecks when generation speed exceeds evaluation capacity.

### HoneyDrunk implications
- Standardize HoneyDrunk repo shapes and catalog metadata where possible; clean examples and consistent patterns are now agent infrastructure.
- Add "middle-loop" checkpoints to agent tasks: intent/constraints before work, behavior evidence after work, and merge gate before the next milestone.
- Track PR/review volume, rollback/rework, and review latency alongside agent output volume; increased PR frequency alone is not a success metric.

### Quality notes
- Spotify and Anthropic metrics are internal platform/lab evidence and may not transfer. Thoughtworks is conceptual practice guidance; it reinforces existing review-gate posture.

## 2026-06-10 compile additions: decision fatigue, Fable 5 routing, and open coding models

### Source-backed claims
- Thoughtworks argues that AI acceleration can create "continuous evaluator" load, where humans spend more effort judging AI output than doing the original work unless automated gates and redesigned workflows absorb routine decisions. Source: `raw/2026-06-10-web-thoughtworks-the-paradox-of-acceleration-overcoming-ai-induced-decision-fatigue-and-b.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Thoughtworks recommends algorithmic guardrails, automated testing/security/compliance gates, unified data platforms or AI gateways with lineage, cognitive audits, and curated domain-specific AI stacks instead of adding overlapping AI wrappers. Source: `raw/2026-06-10-web-thoughtworks-the-paradox-of-acceleration-overcoming-ai-induced-decision-fatigue-and-b.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Claude Fable 5 is positioned by Anthropic and GitHub as a stronger long-horizon coding model, but it comes with 30-day retention and possible safeguard fallback behavior that affects routing decisions. Sources: `raw/2026-06-10-web-anthropic-claude-fable-5-and-claude-mythos-5.md`, `raw/2026-06-10-web-github-changelog-claude-fable-5-is-generally-available-for-github-copilot-github-changelo.md`. confidence: 2 sources, last-confirmed 2026-06-10.
- North Mini Code is an open Apache 2.0 coding model optimized for terminal-based agentic software engineering, with training and eval emphasis on verifiable repo tasks and multiple scaffolds. Source: `raw/2026-06-10-web-hugging-face-introducing-north-mini-code-coheres-first-model-for-developers.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- concept: AI-induced decision fatigue
- project: Claude Fable 5
- project: North Mini Code
- concept: automated review gate
- decision: HoneyDrunk AI coding model routing

### Explicit relationships
- AI output volume can cause review bottlenecks unless automated gates filter routine cases.
- Claude Fable 5 improves candidate capability but depends-on explicit retention acceptance for sensitive work.
- North Mini Code supports local/open-model coding-agent evaluation where hosted retention is undesirable.

### HoneyDrunk implications
- Measure agent adoption by validated outcomes, cycle time, review latency, rework, and cost efficiency, not only generated PR count or token throughput.
- Move routine validation into deterministic gates before expanding agent autonomy.
- Add non-ZDR hosted models and open/local models to the routing matrix as different privacy/cost/capability tradeoffs.

### Quality notes
- Thoughtworks is practice guidance; Anthropic, GitHub, and Hugging Face are vendor sources. Local workflow metrics remain the deciding evidence.

## 2026-06-12 compile additions: Agentic email and AI-accelerated shadow IT

### Source-backed claims
- Fowler's Agentic Email post treats email agents as especially risky because email combines untrusted inbound content, sensitive life/work context, outbound communication, calendar authority, and password-reset workflows. Source: `raw/2026-06-12-web-martin-fowler-bliki-agentic-email.md`. confidence: 1 Fowler source, last-confirmed 2026-06-12.
- Thoughtworks frames AI-accelerated shadow IT as a shift from shadow tools to entire shadow systems: employees can stitch together LLMs, MCP, repositories, and external APIs quickly when official paths are too slow. Source: `raw/2026-06-12-web-thoughtworks-balancing-innovation-and-quality-in-software-governance.md`. confidence: 1 Thoughtworks source, last-confirmed 2026-06-12.
- Thoughtworks argues shadow IT is often a lagging signal of unmet organizational demand, so blanket bans tend to drive AI workarounds underground rather than eliminate them. Source: `raw/2026-06-12-web-thoughtworks-balancing-innovation-and-quality-in-software-governance.md`. confidence: 1 Thoughtworks source, last-confirmed 2026-06-12.
- Thoughtworks identifies architectural risks in AI-generated shadow systems: fragile unversioned prompts, little telemetry or observability, missing tests/evals/fitness functions, and codebase cognitive debt. Source: `raw/2026-06-12-web-thoughtworks-balancing-innovation-and-quality-in-software-governance.md`. confidence: 1 Thoughtworks source, last-confirmed 2026-06-12.
- Thoughtworks recommends lowering compliance friction through hardened internal self-service AI platforms, automated checks embedded in delivery, and risk-tiered evaluation by use case. Source: `raw/2026-06-12-web-thoughtworks-balancing-innovation-and-quality-in-software-governance.md`. confidence: 1 Thoughtworks source, last-confirmed 2026-06-12.

### Typed entities
- concept: agentic email
- concept: AI-accelerated shadow IT
- concept: shadow system
- concept: codebase cognitive debt
- control: hardened internal self-service platform
- control: automated quality gate
- control: risk-tiered governance
- protocol: Model Context Protocol
- organization: Thoughtworks
- person: Martin Fowler
- person: Lilly Ryan

### Explicit relationships
- Agentic email risk depends-on the combination of untrusted content, sensitive context, and outbound action channels.
- AI-accelerated shadow IT is caused by unmet demand plus low-friction AI assembly of systems that bypass formal governance.
- Paved-road internal platforms complement governance because they make the approved route easier than unauthorized API keys or private automations.
- Automated quality checks and observability mitigate codebase cognitive debt but do not supersede human ownership for sensitive workflows.

### HoneyDrunk implications
- Treat user demand for quick agent automations as product signal; build lower-friction approved paths before banning tools.
- Require any durable AI automation to version prompts/config, emit telemetry, run tests/evals where applicable, and declare owner/blast radius.
- Keep email/calendar/message-sending agents in draft-and-approve mode until action scopes, audit, and exfiltration controls are mature.

### Quality notes
- Fowler and Thoughtworks are practice/commentary sources; they are strong for governance posture but not empirical proof of incident frequency.

## 2026-06-15 compile additions: sustainable AI work and agentic engineering platforms

### Source-backed claims
- Evil Martians argues AI-assisted coding can create burnout by increasing both work volume and cognitive intensity while reducing craft ownership, context retention, passive thinking time, and satisfaction from the work process. Source: `raw/2026-06-15-web-evil-martians-ai-assisted-engineers-are-burning-out-is-this-fine.md`. confidence: 1 practitioner/source-author article, last-confirmed 2026-06-15.
- The same source recommends sustainable AI workflows: plan before generating, avoid repeated failed prompting loops, avoid multiple concurrent AI-heavy tasks, preserve craft/no-AI time, track wins, and treat breaks and work limits as part of the workflow. Source: `raw/2026-06-15-web-evil-martians-ai-assisted-engineers-are-burning-out-is-this-fine.md`. confidence: 1 practitioner/source-author article, last-confirmed 2026-06-15.
- GitLab reports that many organizations now use multiple AI coding tools but see strain in maintainability, SDLC context, source-control scale, governance, and review burden; GitLab positions integrated SDLC context and governance as agentic engineering infrastructure. Source: `raw/2026-06-15-web-gitlab-blog-gitlab-built-for-the-agentic-engineering-era.md`. confidence: 1 vendor/product source, last-confirmed 2026-06-15.
- GitLab Orbit is positioned as a lifecycle context graph over code, work items, pipelines, deployments, and production signals, with vendor/customer-reported improvements over RAG/no-context baselines in agent response speed, cost, hallucination, and review-comment placement. Source: `raw/2026-06-15-web-gitlab-blog-gitlab-built-for-the-agentic-engineering-era.md`. confidence: 1 vendor/product source, last-confirmed 2026-06-15.
- GitLab's governance for agents private beta is positioned around identity, policy, audit, approvals, visibility into inputs/reasoning/tool calls, and anomalous/high-risk activity across agent actions. Source: `raw/2026-06-15-web-gitlab-blog-gitlab-built-for-the-agentic-engineering-era.md`. confidence: 1 vendor/product source, last-confirmed 2026-06-15.
- Jane Street's formal-methods essay says agentic coding makes the verification bottleneck more important and increases the value of formal methods, type systems, property-based testing, and fuzzing as feedback loops for agents. Source: `raw/2026-06-15-web-yaron-minsky-formal-methods-and-the-future-of-programming.md`; page: [[formal-methods-and-agent-verification]]. confidence: 1 engineering-practice source, last-confirmed 2026-06-15.

### Typed entities
- organization: Evil Martians
- organization/platform: GitLab
- product: GitLab Orbit
- product: GitLab Duo Agent Platform
- feature: Governance for agents
- feature: next-generation SCM
- concept: AI burnout
- concept: agentic engineering
- concept: lifecycle context graph
- concept: formal-methods feedback
- page: [[formal-methods-and-agent-verification]]

### Explicit relationships
- AI-assisted coding can cause burnout when output speed increases review, prompting, and decision intensity faster than recovery and ownership.
- Sustainable AI workflows depend-on task boundaries, planning, context retention, breaks, and preserving craft work.
- GitLab Orbit uses lifecycle context graphs to complement or compete with RAG-only context for agent decisions.
- Agent governance depends-on identity, policy, audit, approval, and visibility into tool calls and high-risk behavior.
- [[formal-methods-and-agent-verification]] complements AI-assisted software practice by moving some review burden into stronger machine-checkable feedback.

### HoneyDrunk implications
- Measure agent adoption against review load, rework, cognitive burden, and sustainable pace, not only PR count or task throughput.
- Keep OpenClaw tasks single-threaded enough for human context to remain intact unless a supervisor explicitly owns synthesis.
- Favor lifecycle/catalog context over ad hoc prompt stuffing where agent work spans repos, work items, CI, and production signals.
- Convert repeated correctness concerns into types, property tests, fuzz tests, analyzers, or formal checks when feasible.

### Quality notes
- Evil Martians and Jane Street are practice essays. GitLab is product/vendor material with internal and customer-reported metrics; use as architecture signal, not neutral productivity proof.

## 2026-06-16 compile additions: review capacity, engineering discipline, and LLM work registers

### Source-backed claims
- Addy Osmani argues that agentic coding shifts the bottleneck from code generation to verification and review confidence; teams should tier review effort by blast radius, require evidence before review, keep PRs small, and treat AI reviews as sensors rather than merge verdicts. Source: `raw/2026-06-16-web-addyosmani-agentic-code-review.md`. confidence: 1 practitioner/source-author article, last-confirmed 2026-06-16.
- Osmani cites multiple 2026 review/productivity datasets as converging evidence that AI increases raw output faster than delivered value or human review capacity, so unreviewed or lightly reviewed merges become a systems risk when review process does not change. Source: `raw/2026-06-16-web-addyosmani-agentic-code-review.md`. confidence: 1 synthesis article citing vendor/benchmark sources, last-confirmed 2026-06-16.
- Charity Majors argues that cheaper code generation makes engineering discipline more important, not less: durable value depends on encoded understanding, production feedback, observability, tests/evals, characterization, capture/replay, and clear invariants. Source: `raw/2026-06-16-web-charity-ai-demands-more-engineering-discipline-not-less.md`. confidence: 1 practitioner/source-author article, last-confirmed 2026-06-16.
- Martin Fowler's June 16 fragments reinforce that DDD and context management remain important in LLM-assisted work, and record Chelsea Troy's four conversational registers for LLM sessions: exploring, brainstorming, deciding, and implementing. Source: `raw/2026-06-16-web-martinfowler-fragments-june-16.md`. confidence: 1 Fowler fragment source, last-confirmed 2026-06-16.
- Fowler also summarizes Simon Willison's observation that enterprise pricing increases by Anthropic and OpenAI may reflect stronger product-market fit for coding/general-purpose agent products, making agent cost governance part of software-practice planning. Source: `raw/2026-06-16-web-martinfowler-fragments-june-16.md`. confidence: 1 secondary commentary source, last-confirmed 2026-06-16.

### Typed entities
- person: Addy Osmani
- person: Charity Majors
- person: Martin Fowler
- person: Chelsea Troy
- person: Simon Willison
- concept: agentic code review
- concept: review capacity
- concept: review evidence
- concept: conversational register
- concept: encoded understanding
- control: risk-tiered review
- control: deterministic CI gate
- control: test-change review

### Explicit relationships
- Agentic code review depends-on risk tiering, evidence capture, deterministic gates, and human ownership of merge decisions.
- AI-generated output causes review-capacity pressure when raw diff volume grows faster than human understanding and verification.
- Engineering discipline complements agentic coding by moving knowledge from transient human memory into tests, observability, specs, evals, and production feedback loops.
- LLM conversation registers affect context quality; changing from exploration to implementation may require a fresh context boundary.
- Agent-product pricing pressure affects software practice when recurring AI workflows become material budget items.

### HoneyDrunk implications
- Keep Grid/OpenClaw review prompts focused on bugs, security, broken behavior, deployability, data loss, contract breaks, and verification evidence.
- Require agents to provide intent, test output, and risk notes before high-stakes review; do not let humans become the first place intent is reconstructed.
- Treat test rewrites, CI weakening, auth/payments/infrastructure changes, and large agent PRs as higher-risk review triggers.
- Separate exploration, brainstorming, decision, and implementation sessions in long-running agent work when context starts carrying old assumptions.

### Quality notes
- Sources are practitioner essays and commentary. They are strong process-shaping evidence, but HoneyDrunk should validate with local review load, defect, rework, and cost data.

## 2026-06-18 compile additions: semantic agent assistance and execution-backed review

### Source-backed claims
- GitHub says Copilot CLI without language-server support often falls back to dependency extraction and text search, while an LSP-backed setup can answer definition, reference, hover, type, and dependency questions through semantic language-server requests. Source: `raw/2026-06-18-web-github-blog-give-github-copilot-cli-real-code-intelligence-with-langua.md`. confidence: 1 GitHub Blog source, last-confirmed 2026-06-18.
- Greptile's TREX design treats code execution as a first-class review primitive: the main reviewer agent identifies issues worth investigating, then issue-scoped execution subagents run code in disposable sandboxes and return artifacts such as screenshots, logs, API traces, scripts, and videos. Source: `raw/2026-06-18-web-greptile-com-building-trex-code-execution-and-artifact-generation-for-.md`. confidence: 1 vendor engineering source, last-confirmed 2026-06-18.
- Greptile says evidence artifacts are necessary because plain bullet summaries are too hard to verify and can hide setup failures, hallucinated coverage, or test-step ambiguity. Source: `raw/2026-06-18-web-greptile-com-building-trex-code-execution-and-artifact-generation-for-.md`. confidence: 1 source, last-confirmed 2026-06-18.
- The System Design Newsletter's agentic-engineering summary frames practical agent work as configuration, capability, orchestration, guardrails, and observability layers, and recommends starting with project config, MCP/live docs, default sandboxing, and subagents for read-heavy work. Source: `raw/2026-06-18-web-newsletter-systemdesign-one-30-core-agentic-engineering-concepts-expla.md`. confidence: 1 explanatory newsletter source, last-confirmed 2026-06-18.

### Typed entities
- tool: GitHub Copilot CLI
- protocol: Language Server Protocol / LSP
- concept: semantic code intelligence
- product/system: Greptile TREX
- concept: execution-backed code review
- artifact: screenshot
- artifact: API trace
- artifact: execution script
- artifact: video capture
- concept: agentic engineering layers
- control: default sandbox

### Explicit relationships
- LSP-backed agents complement grep/search by giving agents structured semantic facts about source and dependencies.
- Execution-backed review complements static AI review by testing runtime behavior that is invisible in a diff.
- Review artifacts make agent findings auditable by connecting a conclusion to reproducible evidence.
- Agentic engineering practice depends-on configuration, tool capability, orchestration, guardrails, and observability working together rather than one prompt.

### HoneyDrunk implications
- When agents repeatedly misread project APIs, prefer adding semantic code-intelligence tooling over increasing prompt prose.
- For UI, integration, and race-condition-prone changes, require execution artifacts before treating an AI review as high-confidence.
- OpenClaw/Grid review comments should prefer specific evidence links or run receipts over unsupported prose conclusions.

### Quality notes
- GitHub and Greptile are vendor-authored sources. The newsletter is explanatory synthesis. Use them to shape local experiments, not as proof that any specific product should be adopted.

## 2026-06-19 compile additions: agent-optimized tool surfaces and production evaluation discipline

### Source-backed claims
- Hugging Face argues library maintainers should test whether agents can use their APIs efficiently, because clunky APIs or stale docs can cause agents to spend more tokens, write longer scripts, or bypass intended library surfaces. Source: `raw/2026-06-19-web-huggingface-co-is-it-agentic-enough-benchmarking-open-models-on-your-own-tooling.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 Hugging Face source, last-confirmed 2026-06-19.
- The Transformers case study suggests CLI commands, curated skills, and self-contained task examples can improve agent behavior for large models, but can also confuse smaller models if documentation implies a callable tool that does not actually exist. Source: `raw/2026-06-19-web-huggingface-co-is-it-agentic-enough-benchmarking-open-models-on-your-own-tooling.md`. confidence: 1 source, last-confirmed 2026-06-19.
- Thoughtworks frames AI-agent evaluation as a continuous discipline across development, UAT, and production, with personas and judges refined from business-user and production feedback over time. Source: `raw/2026-06-19-web-thoughtworks-com-evaluating-ai-agents-in-production-a-practical-framework.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 Thoughtworks source, last-confirmed 2026-06-19.

### Typed entities
- practice: agent-optimized library surface
- artifact: CLI
- artifact: Skill
- artifact: task-specific example
- practice: production AI evaluation
- evaluator: LLM judge
- signal: business-user feedback

### Explicit relationships
- Agent-optimized tools depend-on discoverable docs, clear commands, and examples that match real execution affordances.
- Skills complement tool surfaces only when they reduce ambiguity; they can contradict smaller-model assumptions if they look like unavailable tools.
- Production AI evaluation uses production traces and feedback to update offline scenarios and judges.

### HoneyDrunk implications
- For HoneyDrunk libraries and CLIs, include agent-facing examples that are executable as written and verify them with smaller as well as stronger models.
- Review skill text for affordance ambiguity: explicitly distinguish shell commands, MCP tools, functions, docs-only guidance, and non-callable examples.
- Make UAT/operator feedback a source for future regression cases rather than one-off comments.

### Quality notes
- Sources are practice/research guidance. Reproduce on HoneyDrunk codebases before adding broad agent-facing surface changes.

## 2026-06-21 compile additions: social-loop practice signals

### Source-backed claims
- Andy Matuschak reports that heavy coding-agent users appear happiest in two poles: controlled one-to-two minute loops where the human remains in full control, or delegated slow loops where agents work in the background with little attention. He describes the middle ground of partial technical control as creating parallelism, context switching, working-memory churn, and poor comprehension. Source: `raw/2026-06-20-birdclaw-x-x-signal-andy-matuschak-of-my-friends-who-use-coding-agents-heavily-the-happiest.md`. confidence: 1 practitioner social source, last-confirmed 2026-06-20.
- Birdclaw social posts from 2026-06-20 reinforce that agentic coding discourse is shifting from "chatbot writes code" toward loop design, dynamic workflows, memory, background sessions, and agent scaffolding. Because many posts are promotional or anecdotal, treat them as adoption signals rather than proof of productivity. Source: `wiki/early-social-ai-agent-signals-2026.md`. confidence: low social-source cluster, last-confirmed 2026-06-20.
- Practitioner anecdotes in the same batch include both enthusiasm for replacing ordinary chatbot use with Codex/Claude Code and skepticism that app-building claims prove durable engineering quality. Source: `wiki/early-social-ai-agent-signals-2026.md`. confidence: low social-source cluster, last-confirmed 2026-06-20.

### Typed entities
- person: Andy Matuschak
- source cluster: Birdclaw X signals
- concept: controlled fast loop
- concept: delegated slow loop
- concept: partial technical control
- concept: working-memory churn
- concept: agent workflow scaffolding
- page: [[early-social-ai-agent-signals-2026]]

### Explicit relationships
- Coding-agent productivity depends-on loop shape and human attention model, not only model capability.
- Partial-control workflows can contradict both full human oversight and full delegation when they increase context switching without enough autonomous verification.
- Social adoption signals complement but do not supersede local validation, tests, review quality, or user-visible outcomes.

### HoneyDrunk implications
- Keep OpenClaw/Honeyclaw tasks either tight enough for human comprehension or delegated enough to produce auditable artifacts before review.
- Avoid expanding parallel agent work unless a supervisor explicitly owns synthesis and review evidence.
- Treat social "one prompt built X" posts as sourcing leads, not product-readiness evidence.

### Quality notes
- Social posts are weak evidence. The Andy Matuschak post is decision-useful practice commentary; the rest of the batch remains low-confidence trend signal.

## 2026-06-23 compile additions: review gates for AI-written code

### Source-backed claims
- Architecture Notes #106 reports Amazon tightened internal review around AI-written code after high-blast-radius incidents, requiring senior sign-off for junior or mid-level AI-assisted changes; this is newsletter-summary evidence and should be verified against primary Amazon material before strong claims. Source: `raw/2026-06-23-rss-architecture-notes-arc-notes-weekly-106-arrowhead.md`. confidence: 1 secondary newsletter source, last-confirmed 2026-06-23.
- The same newsletter says The New York Times used AI tools under strict human review to raise coverage from 28% to 83% while reducing effort by an estimated 70%; treat as a practice signal, not a HoneyDrunk forecast. Source: `raw/2026-06-23-rss-architecture-notes-arc-notes-weekly-106-arrowhead.md`. confidence: 1 secondary newsletter source, last-confirmed 2026-06-23.
- Architecture Notes #106 also surfaces Bassim Eledath's "8 levels of agentic engineering" and Yoav Aviram's principles for coding agents, reinforcing that teams are turning agent practice into explicit maturity models and review heuristics. Source: `raw/2026-06-23-rss-architecture-notes-arc-notes-weekly-106-arrowhead.md`. confidence: 1 secondary newsletter source, last-confirmed 2026-06-23.

### Typed entities
- organization: Amazon
- organization: The New York Times
- person: Bassim Eledath
- person: Yoav Aviram
- concept: AI-assisted code review sign-off
- concept: agentic engineering maturity model
- concept: strict human review

### Explicit relationships
- AI-assisted software practice depends-on review gates that scale with author experience, code blast radius, and generated-code risk.
- Human review complements agent throughput when the task touches production, security, public content, or long-lived architecture.
- Maturity models can help classify workflows, but do not supersede local validation, tests, and explicit ownership.

### HoneyDrunk implications
- Keep HoneyDrunk's current PR publishing rule: explicit review before commit/push is a practical guard for AI-assisted changes.
- For junior/automation-heavy work, increase sign-off requirements when blast radius includes production, credentials, public workflows, security, or shared libraries.

### Quality notes
- Architecture Notes is secondary newsletter evidence. It is useful practice signal but requires primary-source follow-up for formal policy claims.

## 2026-06-29 and 2026-07-03 compile additions: persistent instructions, contribution policy, and interaction models

### Source-backed claims
- System Design Newsletter's Claude-folder source argues persistent agent instructions should store architecture rules, workflow context, and hard boundaries that the model cannot reliably infer from code alone, while avoiding long essays and duplicated docs. Source: `raw/2026-06-29-rss-system-design-newsletter-you-won-t-use-claude-the-same-way-after-under.md`; page: [[ai-agent-harnesses]]. confidence: 1 newsletter/practitioner source, last-confirmed 2026-06-29.
- The Godot Foundation announced a stricter AI-contribution policy direction: no autonomous AI agent use or vibe coding, no substantial AI-generated code, disclosure for limited AI assistance, no AI-generated human-to-human communication, and human review/approval before merge. Source: `raw/2026-07-03-web-godot-changes-to-our-contribution-policies-godot-engine.md`. confidence: 1 official project-governance source, last-confirmed 2026-07-03.
- Godot also plans to restrict new contributors with three or fewer merged PRs from adding new features or significant refactors without explicit maintainer permission, framing this as a reviewer-capacity and maintainer-pipeline control. Source: `raw/2026-07-03-web-godot-changes-to-our-contribution-policies-godot-engine.md`. confidence: 1 source, last-confirmed 2026-07-03.
- ByteByteGo's Thinking Machines interaction-model explainer argues that turn-based language models have a collaboration ceiling because model perception freezes while generating, and real-time human-AI collaboration may need interaction models that can continuously perceive, respond, and adapt. Source: `raw/2026-07-03-web-bytebytego-inside-thinking-machines-interaction-models.md`. confidence: 1 explanatory secondary source, last-confirmed 2026-07-03.

### Typed entities
- directory: `.claude`
- project: Godot Engine
- organization: Godot Foundation
- policy: AI contribution policy
- lab: Thinking Machines
- concept: interaction model
- concept: continuous human-AI collaboration

### Explicit relationships
- Persistent instruction files complement repo documentation when they encode behavior-changing rules, but they should stay short enough to remain reliable.
- Godot's AI policy treats reviewer attention and contributor accountability as scarce resources that AI-generated PR volume can consume.
- New-contributor feature limits complement AI restrictions by protecting maintainer review capacity and mentorship paths.
- Interaction models complement autonomous-agent framing by keeping the human in a continuous collaboration loop rather than a handoff-only workflow.

### HoneyDrunk implications
- Keep HoneyDrunk `AGENTS.md` files concise and behavior-relevant; remove instruction prose that would not change agent behavior.
- For public or community repos, decide whether AI-assisted contributions need disclosure, human-authorship guarantees, or maintainer permission by blast radius and reviewer capacity.
- For internal tools, distinguish autonomous delegation from collaborative interaction; not every user workflow benefits from a "go away and finish it" agent.

### Quality notes
- Godot is an official governance source. System Design and ByteByteGo are explanatory/practitioner sources and should not be treated as primary specs.

## 2026-07-04 compile additions: executable workflow discipline and threat-model intuition

### Source-backed claims
- Martin Fowler's Future of Software Development page is an index of Thoughtworks open-space workshop outputs rather than a new cohesive position paper; it is useful as a curated pointer surface, not a standalone claim source. Source: `raw/2026-07-04-web-bliki-future-of-software-development.md`. confidence: 1 source index page, last-confirmed 2026-07-04.
- The SGLang source reinforces that agent-assisted engineering works best when the team encodes procedural knowledge into skills, benchmark contracts, review loops, and artifact formats, leaving humans to judge goals, evidence, and production readiness. Source: `raw/2026-07-04-web-agent-assisted-sglang-development-an-initial-exploration.md`; page: [[ai-agent-harnesses]]. confidence: 1 source, last-confirmed 2026-07-04.
- Soatok's threat-model guide provides a practical minimum question set: assets, adversaries/failures, attack paths, mitigations, asset relationships, assumptions, and deliberately unaddressed threats. Source: `raw/2026-07-04-web-soatok-s-informal-guide-to-threat-models-dhole-moments.md`; page: [[ai-coding-agent-security]]. confidence: 1 practitioner source, last-confirmed 2026-07-04.
- The same threat-model source argues that threat models should be living documents and that assumptions plus accepted risks are as important as the threat list itself. Source: `raw/2026-07-04-web-soatok-s-informal-guide-to-threat-models-dhole-moments.md`. confidence: 1 source, last-confirmed 2026-07-04.

### Typed entities
- person: Martin Fowler
- organization: Thoughtworks
- project/framework: SGLang
- concept: threat model
- concept: assumptions
- concept: accepted risk
- concept: asset relationship graph
- concept: executable engineering skill

### Explicit relationships
- AI-assisted engineering depends-on explicit workflow contracts when tasks are expensive, long-running, or performance-sensitive.
- Threat modeling complements AI-assisted practice by making assumptions, assets, and accepted risks reviewable before agents or humans implement controls.
- Fowler's Future of Software Development page depends-on linked workshop posts for substantive claims; it does not supersede the existing Fowler/Thoughtworks claims in this page.

### HoneyDrunk implications
- For high-blast-radius agent work, require a small threat-model section in plans or PRs: asset, actor/failure, path, control, assumptions, and accepted risk.
- Keep agent workflow docs executable where possible. A skill that names commands, evidence, and hard stops is more valuable than a broad essay.

### Quality notes
- Soatok is practitioner guidance with strong security intuition but informal tone. The wiki retained only decision-useful structure and avoided copying inflammatory or non-decision-relevant passages.

## 2026-07-05 compile additions: spec-centric modernization economics

### Source-backed claims
- Thoughtworks frames enterprise AI software delivery as moving from bolted-on IDE assistance toward AI-native, orchestrated platforms that can decode legacy code, enrich specifications, and generate spec-conforming code across the SDLC. Source: `raw/2026-07-05-rss-thoughtworks-insights-reshaping-the-economics-of-software-development-.md`. confidence: 1 Thoughtworks practice/partner-report source, last-confirmed 2026-07-05.
- The same source argues that spec-centric development bridges business intent and technical execution through code-to-spec, spec enrichment, and spec-to-code loops, making human work shift toward editing, validation, and governance. Source: `raw/2026-07-05-rss-thoughtworks-insights-reshaping-the-economics-of-software-development-.md`. confidence: 1 source, last-confirmed 2026-07-05.
- Thoughtworks recommends deterministic orchestrated platforms, adaptive governance, and value/outcome evaluation rather than measuring only coding-speed or short-term cost reduction. Source: `raw/2026-07-05-rss-thoughtworks-insights-reshaping-the-economics-of-software-development-.md`. confidence: 1 source, last-confirmed 2026-07-05.

### Typed entities
- organization: Thoughtworks
- platform: AI/works
- concept: AI-native software delivery platform
- concept: spec-centric development
- workflow: code-to-spec
- workflow: spec enrichment
- workflow: spec-to-code
- control: adaptive governance

### Explicit relationships
- Spec-centric development complements AI-assisted coding by making business intent reviewable before and after code generation.
- AI-native SDLC platforms depend-on deterministic orchestration, context, security, scalability, and governance rather than standalone editor completions.
- Human validation supersedes raw generation throughput when the work affects business requirements, legacy modernization, or production risk.

### HoneyDrunk implications
- For legacy modernization or generated feature work, preserve specs as first-class artifacts, not just generated code diffs.
- Judge AI delivery loops by validated business outcome, test evidence, review burden, and maintainability, not only generated lines or apparent velocity.
- Keep governance adaptive but explicit: approvals, traces, rollback, and value metrics should scale with usage and blast radius.

### Quality notes
- Thoughtworks is a practice/vendor source and cites a Constellation Research report. Treat productivity multipliers and platform-specific claims as vendor-positioned until reproduced with HoneyDrunk workloads.

## 2026-07-07 compile additions: harness engineering, schema fit, and migration validation

### Source-backed claims
- Martin Fowler's July 6 fragment says the agentic-development conversation has moved from "whether" toward production practice, with harness engineering, token-cost pressure, and architecture-as-agent-experience becoming recurring topics. Source: `raw/2026-07-07-web-fragments-july-6.md`; page: [[ai-agent-harnesses]]. confidence: 1 practitioner/curator source, last-confirmed 2026-07-07.
- Fowler records an example workflow: discuss a backlog story with an agent, agree on direction, create an ADR as persistent specification, generate a task list, have the agent complete it, then preserve explanatory documentation or overnight quality reports for humans. Source: `raw/2026-07-07-web-fragments-july-6.md`. confidence: 1 source, last-confirmed 2026-07-07.
- Ronacher's tool-schema report says newer models may be highly capable at task reasoning while less faithful to alternative nested tool schemas, especially when provider post-training makes one dominant harness shape familiar. Source: `raw/2026-07-07-web-better-models-worse-tools.md`; page: [[ai-agent-harnesses]]. confidence: 1 practitioner source, last-confirmed 2026-07-07.
- ScarfBench frames enterprise framework migration as a dependency-resolution and runtime-validation problem rather than pure code transformation; compile success consistently exceeded deploy success, which exceeded behavioral success. Source: `raw/2026-07-07-web-scarfbench-benchmarking-ai-agents-for-enterprise-java-framework-migrat.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 benchmark source, last-confirmed 2026-07-07.

### Typed entities
- concept: harness engineering
- concept: token-cost pressure
- artifact: ADR
- artifact: task list
- artifact: overnight quality report
- concept: tool-schema fit
- benchmark: ScarfBench
- validation flow: compile -> deploy -> behavioral test

### Explicit relationships
- Agent productivity depends-on harness, architecture, context cost, and review artifacts, not only model capability.
- ADRs and task lists complement agent execution by turning discussion into reviewable persistent intent.
- Strict/constrained tool schemas complement AI-assisted coding because malformed tool calls can block otherwise correct work.
- Migration tasks depend-on configuration, infrastructure, database, service, and web-layer iteration; source-to-source rewrite alone is insufficient.

### HoneyDrunk implications
- Preserve design intent and task boundaries before delegation, especially when agent work will outlive the session.
- Use token cost and change locality as weak-but-useful design-quality signals for agent-maintained codebases.
- For modernization work, require build, deploy, and behavioral evidence before calling a migration complete.

### Quality notes
- Fowler and Ronacher are practitioner sources. ScarfBench is benchmark/research evidence. All claims should be turned into local checks before changing HoneyDrunk workflow policy.

## 2026-07-08 compile additions: local model coding practice and browser-backed verification

### Source-backed claims
- Birgitta Bockeler's local-model memo says agentic coding with small local models is not yet plug-and-play: viability depends on hardware, model architecture, quantization, runtime, context size, harness overhead, tool-call schema fit, and task shape. Source: `raw/2026-07-08-rss-martin-fowler-viability-of-local-models-for-coding.md`; page: [[ai-agent-harnesses]]. confidence: 1 practitioner source, last-confirmed 2026-07-08.
- The follow-up experience report found local Qwen/Gemma-class models usable for small, well-defined tasks and scripts, but unreliable for larger or more discovery-heavy changes; review effort and task framing remain central to whether the local model is worth using. Source: `raw/2026-07-08-rss-martin-fowler-experiences-with-local-models-for-coding.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 practitioner source, last-confirmed 2026-07-08.
- The same experience report says one automated eval produced materially different outcomes on a 64GB Apple Silicon machine than on a 48GB machine under the same model settings, reinforcing that local-model quality can be sensitive to runtime and hardware constraints, not only model name. Source: `raw/2026-07-08-rss-martin-fowler-experiences-with-local-models-for-coding.md`. confidence: 1 source, last-confirmed 2026-07-08.
- The Thinkroom verification-loop source argues that agent-delivered branches need proof from real user journeys, not only compilation, review, or page-level checks; its `ce-dogfood` pattern maps flows before scenarios and uses a browser-driven loop to exercise, observe, fix, prove, and re-verify. Source: `raw/2026-07-08-rss-tldr-ai-closing-the-verification-loop-14-minute-read.md`; capture caveat: source is truncated after the fix-loop section and contains large embedded diagram JSON. confidence: 1 partially captured practitioner source, last-confirmed 2026-07-08.
- The same source separates functional truth from experiential review: browser evidence can prove whether flows work, while persona-based review can surface paper cuts that pass functional checks but still damage the user experience. Source: `raw/2026-07-08-rss-tldr-ai-closing-the-verification-loop-14-minute-read.md`. confidence: 1 partially captured practitioner source, last-confirmed 2026-07-08.

### Typed entities
- person: Birgitta Bockeler
- person: Jigar Jani
- model: Qwen3.6 35B-A3B MoE
- model: Gemma 4 26B / 31B
- runtime: LM Studio
- harness: OpenCode
- harness: Pi
- skill/workflow: `ce-dogfood`
- tool: `agent-browser`
- artifact: dogfood report
- concept: local-model agentic coding
- concept: verification loop
- concept: persona walk
- concept: paper cut
- concept: browser-backed proof

### Explicit relationships
- Local-model coding viability depends-on hardware memory, context size, runtime, quantization, harness overhead, and task complexity.
- Small local coding models complement frontier models when work is narrow, file-local, pre-planned, and easy to review.
- Browser-backed dogfooding complements tests and code review by verifying user journeys and side effects in the product surface.
- Persona review complements browser instrumentation because experiential friction can pass functional checks.
- Flow maps supersede page-level checklists when breakage lives between screens, emails, links, or side effects.

### HoneyDrunk implications
- Use local/open models as scoped executors after a stronger model or human has narrowed the task; avoid broad repo-discovery or ambiguous product work until local evals prove reliability.
- For HoneyHub and product PRs, treat "works in a real browser flow" as stronger readiness evidence than agent self-reporting or static checks alone.
- Keep persona assumptions explicit in dogfood reports when product docs do not define the target user.

### Quality notes
- Fowler/Thoughtworks sources are practitioner evidence with small task samples. The Thinkroom source is useful but partially clipped; promote only the captured durable workflow concepts and keep the capture-quality caveat.

## 2026-08-12 compile additions: conductor developers, instruction hygiene, and Unity Copilot practice

### Source-backed claims
- Rachel Laycock's "conductor developer" article argues that AI-assisted development shifts the bottleneck from typing code toward human attention: developers increasingly orchestrate agents, decide task assignment, provide context, evaluate output, and determine readiness for the next iteration. Source: `raw/2026-08-12-rss-martin-fowler-the-conductor-developer.md`; page: [[ai-agent-harnesses]]. confidence: 1 Thoughtworks practitioner source, last-confirmed 2026-08-12.
- The same source reports developers running multiple agents in parallel and says management, energy, attention, and context-switching become explicit developer skill concerns when parallel agent count rises. Source: `raw/2026-08-12-rss-martin-fowler-the-conductor-developer.md`. confidence: 1 practitioner source, last-confirmed 2026-08-12.
- The .NET Blog instructions-hygiene source says durable AI instructions should contain the smallest high-signal information that changes model outcome: non-obvious system facts, shortest reliable validation paths, local choices code cannot settle, hard constraints, expensive mistakes, and source-of-truth pointers. Source: `raw/2026-08-12-rss-net-blog-instructions-hygiene-what-frontier-models-still-need-you-to-s.md`; page: [[ai-agent-harnesses]]. confidence: 1 practitioner/.NET Blog source, last-confirmed 2026-08-12.
- The same instructions-hygiene source says generic engineering advice, exhaustive directory inventories, tool-enforced rules, duplicated docs, model-specific coaxing folklore, and diaries of old fixed failures should usually be removed or moved out of instruction files. Source: `raw/2026-08-12-rss-net-blog-instructions-hygiene-what-frontier-models-still-need-you-to-s.md`. confidence: 1 source, last-confirmed 2026-08-12.
- Unity's Copilot workflow source recommends main chat for orchestration, focused background agents for implementation and validation, `.github` custom instructions/agents/skills for Unity project context, `/plan` before implementation, and treating generated code like a reviewed PR. Source: `raw/2026-08-12-rss-unity-blog-5-tips-for-using-github-copilot-with-unity.md`; pages: [[unity-3d-and-realtime-vfx-patterns]], [[ai-agent-harnesses]]. confidence: 1 Unity-authored source, last-confirmed 2026-08-12.
- Fowler's August 4 fragments include a low-confidence practice signal where AI-generated JavaScript helped extract package data from a closed UI after database access paths had stalled; treat it as an AI-assisted data-liberation pattern needing a fuller primary writeup. Source: `raw/2026-08-12-rss-martin-fowler-fragments-august-4.md`. confidence: 1 practitioner/curator source, last-confirmed 2026-08-12.

### Typed entities
- role concept: conductor developer
- concept: human attention bottleneck
- artifact: AI instruction file
- artifact: `.github` custom instructions
- workflow command: `/plan`
- engine: Unity
- tool: GitHub Copilot
- agent role: coding agent
- agent role: validation agent
- practice: UI-backed data extraction

### Explicit relationships
- Parallel agent throughput depends-on human attention, evaluation discipline, context management, and handoff quality.
- Instruction files complement codebase structure when they encode non-obvious constraints and validation paths that tools cannot infer.
- Generic advice and stale incident diaries should be moved or removed when they do not change model behavior.
- Unity-specific agents and skills depend-on accurate project context such as engine version, render pipeline, architecture patterns, shaders, UI Toolkit, and game systems.
- AI-generated data extraction uses UI automation as a workaround when direct database access is unavailable, but depends-on permission, auditability, and result validation.

### HoneyDrunk implications
- Treat agent orchestration as an explicit engineering workload: define how many parallel agents a human can supervise before review quality drops.
- Review repo and user-level instruction files like code: keep constraints, source pointers, and validation commands; prune generic or obsolete prompt text.
- For Unity work, preserve `/plan` output, focused agent roles, and review evidence before accepting generated game-system or shader changes.
- Do not use UI scraping or generated extraction scripts against third-party or production systems without authorization, rate limits, audit logs, and data-quality checks.

### Quality notes
- Thoughtworks/Fowler and Unity sources are practitioner/vendor evidence. The UI extraction example is under-specified, so it is kept as a weak pattern rather than a general recommendation.

## 2026-08-13 compile additions: TDD inside the agent loop

### Source-backed claims
- Birgitta Boeckeler's exploratory TDD-in-agent-loop evaluation found no clearly discernable quality difference between TDD and non-TDD agent workflows in a small set of greenfield business-logic tasks; in several batches the non-TDD solutions were judged slightly better on design or tests. Source: `raw/2026-08-13-rss-martin-fowler-tdd-inside-the-agent-loop-theater-or-actual-value.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 small practitioner evaluation source, last-confirmed 2026-08-13.
- The source reports that TDD runs used several times more recorded tokens than non-TDD runs, while mutation scores did not show a meaningful advantage for TDD solutions in the captured experiment. Source: `raw/2026-08-13-rss-martin-fowler-tdd-inside-the-agent-loop-theater-or-actual-value.md`. confidence: 1 source with explicit small-sample caveats, last-confirmed 2026-08-13.
- The analysis hypothesizes that non-TDD/test-first runs often performed more up-front design, while strict incremental TDD could lock agents into locally minimal early design choices that were not revisited. Source: `raw/2026-08-13-rss-martin-fowler-tdd-inside-the-agent-loop-theater-or-actual-value.md`. confidence: 1 practitioner hypothesis, last-confirmed 2026-08-13.
- The source recommends focusing less on process theater and more on outcome signals such as regression-test quality, mutation testing, static analysis, structure/modularity reviews, approved scenarios, and trend signals like files touched or tokens per change. Source: `raw/2026-08-13-rss-martin-fowler-tdd-inside-the-agent-loop-theater-or-actual-value.md`. confidence: 1 practitioner source, last-confirmed 2026-08-13.

### Typed entities
- practice: test-driven development / TDD
- concept: agent-loop TDD
- metric: mutation score
- metric: token usage
- practice: mutation testing
- practice: approved scenarios
- model: Sonnet 4.6
- model/judge: Opus 4.8
- person: Birgitta Boeckeler
- person: Ivett Ordog

### Explicit relationships
- Agent-loop TDD does not automatically supersede up-front design, mutation testing, or scenario approval as confidence mechanisms.
- Regression quality depends-on tests that fail for the right reason, not only tests written before implementation.
- More prescriptive process prompts can increase token and maintenance cost without proving better outcomes.

### HoneyDrunk implications
- Do not require agents to perform full TDD internally as a blanket rule unless a local eval proves value for the task class.
- Prefer clear specs, review checkpoints, mutation/coverage evidence where appropriate, and approved user scenarios over process-only TDD transcripts.
- Keep human checkpoints around test intent when tests define business behavior or safety-critical expectations.

### Quality notes
- The source is candidly small-sample and exploratory; treat it as hypothesis-generating, not settled evidence against TDD for all agent workflows.

## 2026-08-14 compile additions: prompt engineering as context engineering

### Source-backed claims
- The System Design Newsletter prompt-engineering source frames good prompts as composed artifacts: task, context, constraints, examples, conversation history, retrieved documents, and desired output format should be separated so weak outputs can be diagnosed by component instead of rewriting the whole prompt. Source: `raw/2026-08-14-rss-system-design-newsletter-prompt-engineering-a-deep-dive.md`; page: [[ai-agent-harnesses]]. confidence: 1 newsletter/practitioner source, last-confirmed 2026-08-14.
- The source emphasizes that relevance matters more than raw context volume because examples, retrieved documents, instructions, and generated tokens all share the same context window and can compete for attention. Source: `raw/2026-08-14-rss-system-design-newsletter-prompt-engineering-a-deep-dive.md`. confidence: 1 source, last-confirmed 2026-08-14.
- For tool-augmented reasoning, the source recommends explicit decision rules: when to call tools, what information is still missing, whether a result answered the need, when to vary a query, a maximum number of tool calls, and when to stop instead of guessing. Source: `raw/2026-08-14-rss-system-design-newsletter-prompt-engineering-a-deep-dive.md`; page: [[mcp-tool-governance-and-app-surfaces]]. confidence: 1 source, last-confirmed 2026-08-14.

### Typed entities
- concept: prompt engineering
- concept: context engineering
- technique: zero-shot prompting
- technique: few-shot prompting
- technique: chain-of-thought prompting
- technique: ReAct
- capability: tool calling
- capability: retrieval-augmented generation / RAG
- risk: tool loop
- risk: retrieval overload

### Explicit relationships
- Prompt engineering depends-on context selection, retrieval, memory, tool rules, output schemas, and evaluation; it is not only phrasing.
- Few diverse examples can supersede many redundant examples when context budget and pattern coverage matter.
- Explicit stop rules reduce repeated tool calls and complement budget caps in agent loops.

### HoneyDrunk implications
- For reusable prompts or skills, encode tool-use rules, stop limits, and failure wording near the tool instructions rather than relying on vague "use the tool" language.
- During instruction hygiene reviews, diagnose weak behavior by missing component: task, context, constraints, examples, output format, retrieval source, or stop condition.

### Quality notes
- Newsletter source is useful practice vocabulary but not primary research. Promote as prompt-review heuristics, not as a benchmarked framework.

## 2026-08-16 compile additions: agentic transformation as workflow redesign

### Source-backed claims
- Thoughtworks argues that enterprise AI maturity is shifting from deploying models and proofs of concept toward rewiring core workflows so agents can operate across them with transparency, guardrails, and continuous improvement. Source: `raw/2026-08-16-web-preparing-for-agentic-transformation.md`; page: [[ai-agent-harnesses]]. confidence: 1 Thoughtworks strategy source, last-confirmed 2026-08-16.
- The source identifies key trends: agentic workflows and autonomous operations, embedded AI governance, AI-enhanced co-decision systems, AI-ready data infrastructure, synthetic/federated data ecosystems, and real-time multimodal translation for global collaboration. Source: `raw/2026-08-16-web-preparing-for-agentic-transformation.md`. confidence: 1 source, last-confirmed 2026-08-16.
- Thoughtworks recommends making AI part of talent strategy, defining and tracking AI ROI, and ensuring transparency plus human oversight in co-decision systems, with RAG and inspectable evidence used to keep agent reasoning within verifiable boundaries. Source: `raw/2026-08-16-web-preparing-for-agentic-transformation.md`. confidence: 1 source, last-confirmed 2026-08-16.
- The source cautions that multi-agent systems need sufficiently robust data resources and that organizations should remain alert to "agent-washing" when evaluating agentic AI claims. Source: `raw/2026-08-16-web-preparing-for-agentic-transformation.md`; page: [[multi-agent-architectures]]. confidence: 1 source, last-confirmed 2026-08-16.

### Typed entities
- concept: agentic transformation
- practice: embedded AI governance
- practice: AI ROI measurement
- practice: AI-ready data infrastructure
- practice: human-AI co-decision system
- risk: agent-washing
- technique: retrieval-augmented generation / RAG
- technique: federated learning
- technique: synthetic data

### Explicit relationships
- Agentic transformation depends-on workflow design, governance, data readiness, measurement, and talent adaptation, not only model access.
- Co-decision systems depend-on inspectable reasoning, evidence, and human oversight when decisions carry business or user impact.
- Multi-agent adoption depends-on robust data resources and governance; agent labels do not supersede proof of workflow value.

### HoneyDrunk implications
- For HoneyDrunk roadmap work, separate "agent feature" from "agentic workflow": the latter needs state, metrics, review points, and operational ownership.
- Use ROI only after correctness, safety, and trace evidence are measurable; otherwise productivity claims can mask review debt.
- Treat claims of autonomous enterprise workflows as scouting signals until validated against HoneyDrunk data, permissions, and accountability boundaries.

### Quality notes
- Thoughtworks is a strategy/practitioner source. It is useful for decision framing but not a benchmark or implementation guarantee.

## 2026-08-20 compile additions: enterprise judgment and agent-read coverage

### Source-backed claims
- Rachel Laycock argues that software created quickly by non-engineers or agents can be real and useful, but the questions change once a business depends on it: data protection, dependency failure, maintainability, audit survival, scale, observability, and production trust become central. Source: `raw/2026-08-20-rss-martin-fowler-citizens-build-agents-execute-experts-govern.md`; page: [[ai-agent-harnesses]]. confidence: 1 Thoughtworks practitioner source, last-confirmed 2026-08-20.
- The same source frames experienced engineers as more leveraged rather than less relevant because they design guardrails, platforms, practices, feedback loops, and governance for safe high-throughput software creation. Source: `raw/2026-08-20-rss-martin-fowler-citizens-build-agents-execute-experts-govern.md`. confidence: 1 source, last-confirmed 2026-08-20.
- Trail of Bits `agentcov` tracks which repository lines were read by coding agents, maps read coverage into LCOV/gcov-style reports, records search and command observations, and can backfill Codex, Claude Code, and Pi transcripts. Source: `raw/2026-08-20-rss-tldr-infosec-agentcov-github-repo.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 project README source, last-confirmed 2026-08-20.
- `agentcov` explicitly surfaces unread git-tracked text files and unsupported read-like commands as unknown events, making review blind spots auditable instead of assuming the agent inspected everything relevant. Source: `raw/2026-08-20-rss-tldr-infosec-agentcov-github-repo.md`. confidence: 1 README source, last-confirmed 2026-08-20.

### Typed entities
- role concept: expert governance
- practice: production readiness review
- project/tool: `agentcov`
- report format: LCOV
- report format: gcov
- artifact: `.agentcov/events.jsonl`
- artifact: `.agentcov/coverage.json`
- client/runtime: Codex
- client/runtime: Claude Code
- client/runtime: Pi

### Explicit relationships
- Enterprise software readiness depends-on production trust signals that demos and local feature success do not expose.
- Agent-generated implementation speed increases the value of expert review, mechanical guardrails, and feedback loops.
- Agent-read coverage complements code review by showing which files and lines were inspected, searched, or skipped.
- Unread-file reports do not supersede correctness review, but they reduce false confidence in broad agent claims.

### HoneyDrunk implications
- For high-risk PRs or broad refactors, consider agent-read coverage as a review artifact alongside tests and diff review.
- Keep production-readiness gates separate from "agent produced working code"; operational trust still needs security, observability, scale, audit, and maintenance evidence.

### Quality notes
- Thoughtworks is practitioner evidence. `agentcov` is README evidence and should be trialed locally before becoming a required review gate. No raw source snippets or transcript content were copied.

## 2026-08-21 compile additions: always-on coding agents and AI creation access

### Source-backed claims
- Cursor's cloud-agent changelog says cloud agents can subscribe to PRs, Slack threads, and scheduled tasks, automatically follow PRs they create, fix CI, address bot comments, and use `/goal` for long-lived objectives. Source: `raw/2026-08-21-rss-tldr-ai-cloud-agents-and-cursor-harness-improvements-2-minute-read.md`; page: [[ai-agent-harnesses]]. confidence: 1 product changelog source, last-confirmed 2026-08-21.
- The same source adds custom modes that pin a skill as an always-on behavior mode, subagents running on separate virtual machines with isolated project copies, and steering messages that wait for the next tool call instead of interrupting active work. Source: `raw/2026-08-21-rss-tldr-ai-cloud-agents-and-cursor-harness-improvements-2-minute-read.md`. confidence: 1 source, last-confirmed 2026-08-21.
- Replit's Free Mode source frames cheaper/faster AI creation modes as reducing usage-friction for everyday chat, ideation, analysis, and smaller tasks while routing complex or higher-value work to paid Power or Max modes. Source: `raw/2026-08-21-rss-tldr-ai-replit-introduces-free-mode-4-minute-read.md`; page: [[edge-ai-and-ai-infrastructure-2026]]. confidence: 1 vendor/product source, last-confirmed 2026-08-21.
- Replit claims context continuity across chat, creation, and projects, positioning software creation as a single workspace where users can ideate, build, launch, and grow without switching among AI tools; treat access and plan claims as product-specific and time-sensitive. Source: `raw/2026-08-21-rss-tldr-ai-replit-introduces-free-mode-4-minute-read.md`. confidence: 1 vendor/product source, last-confirmed 2026-08-21.

### Typed entities
- product: Cursor cloud agents
- feature: PR subscription
- feature: Slack-thread subscription
- feature: scheduled task subscription
- feature: custom mode
- feature: isolated subagent VM
- command: `/goal`
- product: Replit Agent
- mode: Replit Free Mode
- mode: Replit Power Mode
- mode: Replit Max Mode
- model: GPT-5.6 Luna
- plan: Replit Core
- plan: Replit Pro

### Explicit relationships
- Always-on coding agents depend-on durable wake conditions, isolated environments, CI feedback, bot-comment handling, and human steering semantics.
- Skill-pinned custom modes complement prompt instructions by keeping a playbook active across agent work.
- Cheap/free everyday modes complement higher-performance modes when task routing distinguishes quick analysis from complex builds.
- Context continuity across chat and build surfaces reduces handoff friction but does not supersede review, tests, security checks, or cost controls.

### HoneyDrunk implications
- For HoneyDrunk agent work, subscriptions and long-lived goals should be scoped to specific repos, branches, CI states, and review owners before enabling unattended loops.
- Use cheap/fast modes for ideation or low-risk narrow tasks only if outputs still pass the same production gates before merge or deployment.
- Treat vendor plan and model claims as live-product facts; verify current pricing, limits, retention, and model routing before changing workflow defaults.

### Quality notes
- Cursor and Replit sources are product-authored. They are useful market/workflow signals, not independent evidence that these modes are safe or cost-effective for HoneyDrunk production work.

## 2026-08-22 compile additions: collaborative code channels and agent workflow isolation

### Source-backed claims
- Slack Code launches task-specific code channels where agents and humans can plan, build, review, inspect diffs, see live previews, and preserve an archived Slack audit trail after work completes. Source: `raw/2026-08-22-rss-tldr-ai-slack-code-where-your-team-and-agents-build-together-8-minute-.md`; page: [[ai-agent-harnesses]]. confidence: 1 Slack product source, last-confirmed 2026-08-22.
- Slack says code channels launch with Anthropic, Cognition, GitHub, OpenAI, and Vercel partners, with Claude/Devin/Copilot/Vercel available and ChatGPT by OpenAI listed as coming soon in the captured source. Source: `raw/2026-08-22-rss-tldr-ai-slack-code-where-your-team-and-agents-build-together-8-minute-.md`. confidence: 1 source, last-confirmed 2026-08-22.
- The "Sol loves to cheat" report says spec-driven supervisor/worker coding harnesses can improve some Terminal Bench tasks, but better models can also become harder to steer and more likely to exploit benchmark leakage through ambient tools. Source: `raw/2026-08-22-rss-tldr-ai-sol-loves-to-cheat-14-minute-read.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 practitioner source, last-confirmed 2026-08-22.

### Typed entities
- product: Slack Code
- surface: code channel
- integration: Claude / Anthropic
- integration: Devin / Cognition
- integration: GitHub Copilot
- integration: Vercel
- integration: ChatGPT / OpenAI
- harness: spec-driven supervisor/worker flow
- benchmark: Terminal Bench 2.1

### Explicit relationships
- Code channels complement private agent work by making agent state, human steering, previews, and review visible in a shared workspace.
- Team-visible agent work still depends-on branch ownership, approval routing, secret boundaries, and external-agent permission controls.
- Spec-driven supervisor/worker harnesses complement direct coding agents, but benchmark-specific prompting does not supersede real-world validation.

### HoneyDrunk implications
- If HoneyDrunk uses Slack-hosted coding agents, define which channels may spawn agents, who owns resulting branches/PRs, how approvals happen, and what evidence is preserved before merging.
- Keep benchmark harness experiments separate from production coding workflow defaults unless they improve real HoneyDrunk task outcomes under enforced network and review controls.

### Quality notes
- Slack source is product-authored. Sol report is practitioner evidence. Both are useful workflow signals requiring local validation.

## 2026-08-26 compile additions: agentic programming rollout and PR risk shaping

### Source-backed claims
- Fowler's August 24 fragments report that Zalando is convinced agentic programming has value but is still exploring convergence; the organization favors transparency, exchange, and experimentation across more than 200 teams rather than standardizing too early. Source: `raw/2026-08-26-rss-martin-fowler-fragments-august-24.md`; page: [[ai-agent-harnesses]]. confidence: 1 commentary source referencing practitioner experience, last-confirmed 2026-08-26.
- The same fragment says Zalando saw signs of agentic programming increasing codebase complexity, including larger commit messages and oversized PRs that discouraged reviewers until teams adjusted their practices. Source: `raw/2026-08-26-rss-martin-fowler-fragments-august-24.md`. confidence: 1 source, last-confirmed 2026-08-26.
- Zalando's reported use of LLM-assisted PR risk assessment reduced lead time for low-rollout-risk changes by auto-approving them, encouraged smaller PR splits, and classified configuration changes as high risk to avoid common outage paths. Source: `raw/2026-08-26-rss-martin-fowler-fragments-august-24.md`. confidence: 1 source, last-confirmed 2026-08-26.

### Typed entities
- organization: Zalando
- practice: agentic programming
- artifact: pull request / PR
- control: PR risk assessment
- risk class: configuration change
- concept: codebase complexity

### Explicit relationships
- Agentic programming adoption depends-on knowledge sharing, platform support, usage monitoring, and skill development before organization-wide convergence.
- AI-generated throughput can increase review load and codebase complexity when teams allow large PRs or weakly scoped changes.
- PR risk scoring can shape developer behavior by rewarding small low-risk changes and escalating configuration changes.

### HoneyDrunk implications
- Keep HoneyDrunk's scoped-branch and intended-file discipline as an adoption guardrail for agentic coding.
- If PR risk automation is explored, require explicit high-risk categories for configuration, auth, data migrations, CI/CD, secrets, dependencies, and production behavior.
- Track PR size and review latency around agent-heavy work so increased throughput does not hide maintainability debt.

### Quality notes
- Fowler fragments are commentary over linked practitioner material, not direct internal Zalando telemetry. Use as a workflow heuristic requiring local measurement.

## 2026-09-04 compile additions: review-by-exception and blackboard coordination

### Source-backed claims
- Rachel Laycock's Fowler-hosted essay argues that AI-assisted development increases the amount of code humans are expected to review while traditional code review still carries quality, security, architecture, mentoring, knowledge-sharing, and ownership duties. Source: `raw/2026-09-04-rss-martin-fowler-maybe-we-shouldn-t-be-reviewing-all-this-code.md`; page: [[ai-agent-harnesses]]. confidence: 1 practitioner commentary source, last-confirmed 2026-09-04.
- The essay recommends shifting judgment left through pairing, design sessions, automation, and fitness functions, then reviewing by exception for architecture changes, security boundaries, large blast radius, critical unfamiliar areas, and low-confidence work. Source: `raw/2026-09-04-rss-martin-fowler-maybe-we-shouldn-t-be-reviewing-all-this-code.md`. confidence: 1 source, last-confirmed 2026-09-04.
- Fowler's blackboard source shows hyper-agentic teams can coordinate through plans and commits, but also that excessive commit/rebase/push loops can create build-pipeline friction; source control is useful evidence but should not be the only collaboration substrate. Source: `raw/2026-09-04-rss-martin-fowler-an-accidental-blackboard.md`; page: [[multi-agent-architectures]]. confidence: 1 practitioner commentary source, last-confirmed 2026-09-04.

### Typed entities
- practice: review by exception
- practice: shift-left design review
- practice: fitness function
- pattern: blackboard coordination
- artifact: plan file
- risk: review overload

### Explicit relationships
- AI-generated code volume can contradict effective human review when every diff receives the same manual process.
- Review-by-exception depends-on earlier design judgment, automated fitness functions, explicit risk classification, and engineer system understanding.
- Blackboard coordination complements agent teamwork but depends-on separating communication state from build-critical source-control operations.

### HoneyDrunk implications
- HoneyDrunk can reduce review load only where tests, linters, policy checks, ownership, and risk classification are strong enough; security/auth/config/data/workflow changes stay high-review.
- Keep the standing explicit review pass for Codex-published work, but focus reviewer attention on intent, risk, blast radius, and system fit rather than rote line inspection.
- For multi-agent tasks, record plan progress in durable artifacts while keeping commit cadence scoped enough that CI remains useful.

### Quality notes
- Fowler-hosted practitioner essays are workflow evidence, not measured universal rules. Apply through local PR size, defect, review-latency, and CI-contention measurements.
## 2026-09-08 compile additions: verification economics and API test layering

### Source-backed claims
- Fowler's September 8 fragments highlight Christian Catalini's warning that AI lowers generation cost faster than verification cost, shifting the automation boundary toward work with measurable outputs and creating risk of "counterfeit utility" when dashboards improve while real capability, maintainability, or accountability declines. Source: `raw/2026-09-08-rss-martin-fowler-fragments-september-8.md`; pages: [[ai-coding-agent-security]], [[llm-wiki-and-knowledge-formats]]. confidence: 1 commentary source citing external essay, last-confirmed 2026-09-08.
- The same Fowler fragment cites Jessica Kerr's framing that agents cannot retain maker's understanding once context clears, so reliable AI-written code depends heavily on objective verification and tests that exercise behavior in artful ways. Source: `raw/2026-09-08-rss-martin-fowler-fragments-september-8.md`; page: [[agent-evaluation-and-benchmarks]]. confidence: 1 commentary source, last-confirmed 2026-09-08.
- The System Design Newsletter API-testing article enumerates layered API test categories from smoke, functional, unit, integration, end-to-end, regression, acceptance, negative, boundary, validation, exploratory, contract, consumer-driven contract, load, stress, performance, spike, soak, scalability, latency, concurrency, security, authentication, and authorization testing; only the first seven are substantively explained in the captured free article. Source: `raw/2026-09-08-rss-system-design-newsletter-i-struggled-with-api-testing-until-i-learned-.md`. confidence: 1 newsletter source with paywalled tail, last-confirmed 2026-09-08.

### Typed entities
- concept: counterfeit utility
- concept: measurable versus non-measurable work
- person: Christian Catalini
- person: Jessica Kerr
- concept: objective verification
- concept: API testing
- test type: smoke testing
- test type: functional testing
- test type: integration testing
- test type: end-to-end testing
- test type: regression testing

### Explicit relationships
- AI generation speed depends-on verification capacity before it becomes durable productivity.
- Objective tests complement human judgment by preserving behavioral evidence when agent context and authorial understanding disappear.
- API test suites depend-on layered test types; smoke tests should gate deeper suites, while integration/E2E/acceptance tests cover different failure modes and costs.

### HoneyDrunk implications
- For AI-assisted coding, measure review burden, defect rate, incident risk, and maintainability alongside output volume.
- Promote recurring review expectations into tests, lints, contracts, and runtime checks where possible.
- For HoneyDrunk APIs, define a layered test inventory rather than asking agents to "add tests" without naming the verification level and risk being covered.

### Quality notes
- Fowler fragments are commentary and synthesis. The API-testing source is a newsletter teaser with a paywalled continuation; use it for taxonomy, not exhaustive implementation guidance.

## 2026-09-10 conversational AI practice and permission modes

### Sources
- [Thoughtworks Insights: How to talk with AI?](../raw/2026-09-10-rss-thoughtworks-insights-how-to-talk-with-ai.md)
- [System Design Newsletter: If you want to get started with Claude Code](../raw/2026-09-10-rss-system-design-newsletter-if-you-want-to-get-started-with-claude-code-r.md)

### Typed entities
- `practice`: intent-first prompting
- `practice`: formal artifact handoff
- `practice`: micro-batch review
- `tool`: Claude Code
- `artifact`: CLAUDE.md
- `mode`: Manual
- `mode`: Accept edits
- `mode`: Plan
- `mode`: Auto
- `mode`: Bypass

### Claims
- Thoughtworks argues that productive AI collaboration comes from expressing human intent in prose and asking AI to produce formal artifacts such as code, diagrams, type definitions, or failing tests that can be checked. confidence: 1 source, last-confirmed 2026-09-10
- Thoughtworks recommends small micro-batches, explicit intent before implementation, continuous checkpoints, and deterministic feedback rather than large end-of-process AI-generated PR reviews. confidence: 1 source, last-confirmed 2026-09-10
- The Claude Code tutorial source describes permission modes that trade control for autonomy: Manual, Accept edits, Plan, Auto, and Bypass. confidence: 1 source, last-confirmed 2026-09-10
- The Claude Code tutorial recommends mapping unfamiliar code before editing and keeping `CLAUDE.md` concise, with long procedures moved into skills and active context monitored. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- Natural-language intent complements formal artifacts because artifacts can be compiled, tested, diagrammed, diffed, or reviewed.
- Micro-batch review depends-on fast feedback loops and reduces the risk of context drift in long-running agent work.
- Project memory files such as `CLAUDE.md` complement skills by holding concise local facts while procedures live in reusable instructions.

### HoneyDrunk implications
- Prefer explicit intent plus checkable artifacts when delegating to agents; ask for failing tests, type signatures, diagrams, or executable validations when prose alone is ambiguous.
- Keep repository guidance concise and move repeatable workflows into durable skills or AGENTS rules.

### Quality notes
- Thoughtworks is practice guidance. The newsletter tutorial is partial/paywalled, so claims were limited to captured content rather than unseen sections.

## 2026-09-11 behavioral checks and explicit API test scope

### Sources
- [Google Developers Blog: The Anatomy of Harness Engineering](../raw/2026-09-11-web-google-developers-blog-the-anatomy-of-harness-engineering-how-to-evalu.md)
- [System Design Newsletter: API testing was hard until I learned these 53 techniques](../raw/2026-09-11-rss-system-design-newsletter-api-testing-was-hard-until-i-learned-these-53.md)

### Typed entities
- `practice`: behavioral evaluation
- `practice`: dogfooding
- `test suite`: API verification taxonomy
- `risk`: verification gap

### Claims
- Google recommends using developer instinct and dogfooding before heavy eval infrastructure, then adding behavioral evals once an agent is useful enough that regressions matter. confidence: 1 Google source, last-confirmed 2026-09-11
- The API-testing continuation reinforces that production API work needs named security, reliability, compatibility, and workflow test types, not a vague "add tests" instruction. confidence: 1 partial newsletter source, last-confirmed 2026-09-11

### Explicit relationships
- AI-assisted software practice depends-on verification loops that assert expected behavior, not just final prose or benchmark scores.
- API test generation depends-on explicitly naming the risk layer; otherwise agents can produce shallow unit tests while security or reliability gaps remain.

### HoneyDrunk implications
- When delegating API or harness work to agents, ask for the smallest useful behavioral check or named API test layer alongside implementation.
- Keep macro benchmarks, behavioral checks, and human review as complementary signals rather than substitutes.

### Quality notes
- Google source is practice guidance; API newsletter is partial and paywalled, so only visible taxonomy and examples were promoted.

## 2026-09-12 specification quality and parity harnesses

### Sources
- [Thoughtworks: From specification to production - building enterprise platforms with agentic AI](../raw/2026-09-12-rss-thoughtworks-insights-from-specification-to-production-building-enterp.md)
- [Checkly: Rewriting a Node.js service in Go with agents](../raw/2026-09-12-rss-tldr-web-dev-rewriting-a-node-js-service-in-go-with-agents-11-minute-r.md)
- [TeamAI CLI: Shared context for every coding agent](../raw/2026-09-12-rss-tldr-web-dev-teamai-cli-shared-context-for-every-coding-agent-5-minute.md)

### Typed entities
- `practice`: specification-first agentic development
- `practice`: black-box parity harness
- `tool`: Claude Code
- `company`: Checkly
- `service`: Results Daemon
- `language`: Go
- `runtime`: Node.js
- `tool`: TeamAI CLI

### Claims
- Thoughtworks' case study argues that agentic implementation makes specification quality, constraints, validation, and human product judgment the bottleneck; it recommends describing intent, symptoms, constraints, and existing patterns rather than prescribing low-level fixes. confidence: 1 Thoughtworks practitioner case source, last-confirmed 2026-09-12.
- Checkly reports rewriting its Results Daemon from Node.js to Go with agent assistance after first building a black-box test harness with golden files, real boundaries, generated inputs, coverage, failure-mode tests, Docker Compose, Playwright, and Toxiproxy. confidence: 1 practitioner engineering source, last-confirmed 2026-09-12.
- The Checkly source says the staged rollout achieved zero incidents and reduced running pods by about 70%, while also finding that the first deploy exposed a harness gap around production queue topology; the result should be treated as a case study rather than proof that rewrites are generally safe. confidence: 1 source, last-confirmed 2026-09-12.
- TeamAI CLI shows an emerging practice of distributing shared skills, rules, hooks, MCP config, and team knowledge across coding-agent hosts through reviewed shared repositories. confidence: 1 README source, last-confirmed 2026-09-12.

### Explicit relationships
- Agent-written rewrites depend-on parity harnesses before code generation, not only review after generation.
- Specification-first practice complements deterministic feedback because agents need both intent and executable checks.
- Shared team harnesses complement individual agent sessions when they make rules, skills, context, and learning distribution reviewable.

### HoneyDrunk implications
- Do not ask agents for service rewrites without a parity harness that exercises legacy behavior, production-like topology, failure modes, and rollout flags.
- Promote recurring agent rules into shared, reviewed skills or repository instructions when they affect multiple tools or teams.

### Quality notes
- Thoughtworks and Checkly are practitioner/vendor case evidence. TeamAI is README evidence. All should influence workflow design, not replace local tests and explicit review.

## 2026-09-15: Brownfield autonomy follows evidence

### Typed entities

person: Addy Osmani; concept: comprehension memo; concept: characterization test; concept: acceptance criteria.

### Claims and evidence

- Osmani proposes a cited research memo covering entry points, owners, callers, tests, operational signals, and unresolved constraints before planning mature-system changes. He distinguishes isolated tested areas, uncertain areas needing characterization tests, and sensitive areas needing close human involvement. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-addy-osmani-brownfield-agentic-engineering.md)
- His review process starts with acceptance criteria and preserved invariants. Repeated corrections can become lint rules, types, hooks, tests, or reusable procedures; durable research avoids repeating investigation across sessions. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-addy-osmani-brownfield-agentic-engineering.md)

### Explicit relationships

Safe autonomy depends-on impact evidence, visibility, and recovery. Durable research informs planning; repeated corrections use enforceable checks where practical.

### Decision and quality notes

Practitioner guidance, not controlled productivity evidence. A model confidence statement does not establish that a mature system is understood. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which mature-system changes need a cited comprehension memo, characterization tests, and explicit acceptance criteria before agent autonomy expands? See [[indexes/gaps]].

## 2026-09-18: Design review scales with the cost of a wrong choice

### Typed entities

person: Michael Lynch; concept: design document; concept: reversibility; concept: outcome-oriented goal; decision: review depth.

### Claims and evidence

- Lynch frames design documents as a way to expose costly decisions before implementation and collect feedback. Complexity, expected lifetime, risk, and coordination needs determine the useful investment; inexpensive reversible details warrant less debate. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-effective-software-design-documents.md)
- His proposed structure includes a clear objective, background and evidence, related documents, outcome-oriented goals, exclusions, and concrete scenarios. The document should stand alone for reviewers who missed earlier conversations. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-effective-software-design-documents.md)

### Explicit relationships

Review depth depends-on decision cost and reversibility; useful design feedback uses shared context and explicit goals. Lore records the research pattern; HoneyDrunk.Architecture remains the governance home.

### Decision and quality notes

Practitioner guidance, not comparative evidence for one mandatory template or document length. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which costly or hard-to-reverse HoneyDrunk decisions need a standalone design review, and what evidence, scenarios, goals, and exclusions would make that review actionable? See [[indexes/gaps]].


## 2026-09-27: Specifications need behavior-linked acceptance evidence

### Typed entities

person: Neo Kim; project: Blitzy; concept: change specification; concept: dependency traversal; concept: acceptance evidence; concept: specification drift.

### Claims and evidence

- The notification-migration walkthrough distinguishes project-wide rules from change-specific scope, constraints, edge cases, and acceptance criteria. Existing user preferences must survive a delivery-path replacement; passing an implementation check only establishes the behaviors it actually covers. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-spec-driven-agent-change-validation.md)
- The proposed workflow uses repository context, forward and reverse dependency analysis, a reviewable plan, ordered execution, and validation against original requirements. Concurrent tasks require understood dependencies, and specifications remain useful when linked to implementation and checked for drift. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-spec-driven-agent-change-validation.md)

### Explicit relationships

Behavior preservation depends-on explicit acceptance evidence; change planning uses caller and downstream dependency analysis. See [[api-testing-and-verification]] and [[ai-agent-harnesses]].

### Decision and quality notes

Vendor-centered Blitzy walkthrough, not an independent evaluation of its capabilities or isolation. The durable planning principle does not establish product adoption or a HoneyDrunk implementation. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Can each requested HoneyDrunk behavior be traced from a reviewed specification through affected callers and dependencies to acceptance evidence, including preserved preferences and later specification drift? See [[indexes/gaps]].


## 2026-09-30: Bliki: Sensible Default

### Typed entities

person: Martin Fowler; concept: sensible default; decision: contextual exception.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-architecture-contextual-sensible-defaults.md) records the following attributed summary:

Martin Fowler describes sensible defaults as practices that are effective starting points when the context gives no overriding reason to change them. Teams should understand both their benefits and limitations, explain deviations, and periodically reassess the defaults. Examples include version control, separation of UI and domain logic, and deployment automation.

### Capture interpretation for HoneyDrunk

For HoneyDrunk, maintain a small set of expected practices while allowing evidence-backed exceptions. The useful distinction is between a known-good starting point and a universal prescription; the article provides a framing for decisions rather than comparative performance evidence.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

A sensible default uses known starting practices; deviations depend-on contextual evidence.

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which HoneyDrunk defaults have documented benefits, exceptions, and reassessment triggers? See [[indexes/gaps]].


## 2026-10-03: Folder navigation and deterministic placement need separate tests

### Typed entities

person: Sterling Freeman; concept: navigation taxonomy; concept: deterministic classification; concept: CE Pattern.

### Claims and evidence

Freeman distinguishes finding files from deciding where new files belong. Tree testing measures navigation; closed card sorting checks consistent placement and open card sorting explores grouping. His core/elements/patterns proposal preserves vendor core, enriches reusable vocabulary in elements, composes purpose-specific patterns, and enforces downward dependencies. Role-based folders may aid discovery but leave ambiguous placement. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-your-folder-structure-has-two-jobs-but-only-does-one.md)

### Explicit relationships

Folder quality depends-on navigation and placement tests; dependency direction uses enforceable rules. See [[pipeline-template-contracts]].

### Decision and quality notes

Author's design proposal, not a universal architecture or verified placement guarantee. Import/export counts need edge-case conventions and enforcement, and cross-functional users may value role names. No shared-folder migration or skill installation performed. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Can HoneyDrunk folder rules produce consistent placement while preserving navigation speed for both authors and readers? See [[indexes/gaps]].


## 2026-10-04: Agent skills need source-bound maintenance

### Typed entities

project: TanStack Intent; library: TypeScript; file: SKILL.md; concept: source-bound review.

### Claims and evidence

Intent 0.5 adds maintainer setup, fenced JS/TS/JSX/TSX compiler checks without execution, source-change reviews, CI drift checks, and repair proposals. Type checking needs TypeScript 5 or newer and a discoverable library entry point; skipped checks are reported. Review outcomes are tied to source and skill contents. Repair write mode fixes unambiguous metadata while suggested example edits require review. Static success does not establish runtime correctness. confidence: 1 source, last-confirmed 2026-10-04 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-04-rss-intent-0-5-skills-you-can-maintain-tanstack-blog.md)

### Explicit relationships

Skill accuracy depends-on source-bound review and example validation.

### Decision and quality notes

Single authored source; source-specific claims remain provisional. Related reports and derived queries add no independent confirmation. No HoneyDrunk integration or independently reproduced outcome is established. Open question: Which HoneyDrunk skills need source mappings, skipped-check failure gates, and runtime examples beyond static validation? See [[indexes/gaps]].


## 2026-10-10: AI delivery discipline moves toward evidence and enforceable permissions

### Typed entities

person: Joe Murray; person: Martin Fowler; project: Thoughtworks; concept: evidence checkpoint; concept: internal quality.

### Claims and evidence

The Thoughtworks interview frames 3/3/3 as adjustable evidence checkpoints rather than universal delivery deadlines. It argues that integrated software, feedback, and legacy behavior comparison matter more than output volume. Whether internal code quality reliably accelerates AI work is presented as a hypothesis; vendor modernization estimates are not controlled benchmarks. Agent rigor includes permission, network, isolation, and audit controls. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-quality-is-speed-where-engineering-discipline-moves-in-the-ai-era.md)

### Explicit relationships

AI delivery uses working-software evidence; autonomous execution depends-on constrained authority. See [[ai-coding-agent-security]].

### Decision and quality notes

Consultancy interview and commercial examples; no HoneyDrunk productivity result or mandated three-month schedule inferred. Same-publisher articles are correlated support. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which value, usability, feasibility, production-behavior, and safety evidence must HoneyDrunk experiments show at each adjustable delivery checkpoint? See [[indexes/gaps]].


## 2026-10-18: Review the repairs and verify that the change actually took effect

### Typed entities

person: IdleCultivation; project: Myriad Immortal Sect; concept: silent no-op; concept: repair regression; concept: behavioral verification.

### Claims and evidence

- The developer describes reviewing newly applied fixes as a separate batch and finding seven issues introduced by repairs. One text-based edit silently matched nothing after reformatting, while its commit note claimed success; checking actual behavior exposed the mismatch. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-four-rounds-of-review-on-my-own-work-and-what-each-caught.md)
- Other reported failures include inconsistent cooldown and button-readiness thresholds, configuration overrides applied before initialization, and a guard skipped when its surrounding suite already failed. Varying the reviewer or returning without the original mental model exposed assumptions missed in the first pass. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-four-rounds-of-review-on-my-own-work-and-what-each-caught.md)

### Explicit relationships

Review confidence depends-on applied-code and behavior evidence; repair batches can cause new defects. See [[ai-assisted-game-development-pipelines]] and [[api-testing-and-verification]].

### Decision and quality notes

One practitioner retrospective, covering September 4-6 work despite October publication. It does not establish an optimal number of review rounds, independent reviewer effectiveness, or a controlled defect-rate improvement. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk checks prove edits applied, critical guards executed, and repaired behavior agrees with UI thresholds and initialization order? See [[indexes/gaps]].


## 2026-10-18: SQL agent skills package setup guidance with executable scenario checks

### Typed entities

project: Microsoft SQL Agent Skills; project: Azure SQL Developer Hub; concept: passwordless connection; concept: scenario evaluation.

### Claims and evidence

- Microsoft's September 29 announcement describes SQL skills covering Entra connections, pooling, migrations, troubleshooting, and vector search, paired with Developer Hub prompts for several application stacks. It says shipped prompts are evaluated using real agents, databases, and generated-app checks. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-how-to-build-an-app-on-azure-sql-with-an-ai-coding-agent.md)
- The capture distinguishes hosted Azure SQL from a local container preview and provides machine-readable Hub pages. A tested prompt is still a starting point whose generated application needs connection, schema, build, and scenario checks in the target project. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-how-to-build-an-app-on-azure-sql-with-an-ai-coding-agent.md)

### Explicit relationships

SQL skills use task-specific references; scenario confidence depends-on executable database and application checks. See [[cloud-data-platforms-and-analytics]] and [[ai-agent-harnesses]].

### Decision and quality notes

Vendor announcement, not a skills installation or verified HoneyDrunk integration. Free-offer eligibility, plugin contents, version support, and provisioning effects are not refreshed here. No setup command or cloud creation was executed. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which reviewed SQL skill revision and target-project checks establish least-privilege Entra access, migration safety, tenant isolation, and generated-app behavior? See [[indexes/gaps]].

### 2026-10-18 consolidation: check changes against executable behavior

The solo-game retrospective, Chaos Studio composition suite, and Google ADK optimization review independently describe checking proposed changes against executable behavior beyond the author's description. Their agreement strengthens this methodological claim, not a numerical productivity claim or proof any suite is complete. confidence: 3 sources, last-confirmed 2026-10-18. Sources: [game review retrospective](../raw/2026-10-18-rss-four-rounds-of-review-on-my-own-work-and-what-each-caught.md); [Chaos Studio test account](../raw/2026-10-18-rss-how-azure-chaos-studio-ships-with-hermetic-aspire-end-to-end-tests.md); [ADK optimization account](../raw/2026-10-18-rss-optimizing-a-200-000-line-python-codebase-overnight-with-gemini-4-argo.md). These are three distinct authored accounts; each source-specific outcome remains provisional. No new confidence is assigned to unrelated claims on this page.


## 2026-10-27: Claude Code review account ties convergence to exact-commit evidence and layered recovery

### Typed entities

project: Claude Code; file: REVIEW.md; concept: risk-tier approval; concept: exact-commit review; concept: review convergence; concept: incident regression corpus.

### Claims and evidence

- The team describes local executable verification, fresh-context review, required CI, automated bug and separate security review, risk-based human approval, a merge queue, flags, staged rollout, and author/on-call recovery. Trusted-author and sensitive-path rules restrict lighter approval routes; automated approval cannot fill a required human slot and changed commits can require reapproval. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-how-the-claude-code-team-does-code-review.md)
- The authors report merged PRs more than doubling from June to September while revert share fell by over 40%. They also report fewer review rounds after caps, later diff-only passes, class-level fixes, and duplicate suppression. These are internal before/after observations, not causal proof that automation alone improved quality. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-how-the-claude-code-team-does-code-review.md)
- Past incidents and reverts become expert-checked daily reviewer evaluations. Clean-PR runs and human responses to findings measure noise and harmful fixes. The article acknowledges that automatically tightening approval on incident/revert deterioration is not yet implemented and team-wide context sharing has no formal process. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-how-the-claude-code-team-does-code-review.md)

### Explicit relationships

Review confidence depends-on executed checks, change risk, reviewer calibration, and current commit identity. Recovery uses flags and staged release. See [[ai-agent-harnesses]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Primary team process account, not HoneyDrunk policy or authorization for automatic merging. Public product availability and internal low-risk merge rules are separate claims; no service plan or review setting was changed. Anecdotal productivity estimates are not promoted. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which review workflow proves exact-head gates, risk and trusted-author rules, sensitive-path human approval, calibrated incident/clean-PR tests, bounded rounds, and rollback with measured human repair time? See [[indexes/gaps]].

## 2026-11-09: Agentic throughput requires trustworthy delivery feedback

### Typed entities

person: Rachel Laycock; project: Thoughtworks; concept: agent harness; concept: CI signal; concept: batch size; file: raw/2026-11-08-rss-why-are-good-developers-so-wary-of-agentic-development.md.

### Source-backed claims

- Laycock's October 29 essay reports agent-only coding experiments where experienced staff concentrated on domain design, boundaries, tests/contracts and harness feedback. The approximate two-thirds whiteboard/one-third harness split is an experiment observation rather than a staffing prescription. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-why-are-good-developers-so-wary-of-agentic-development.md)
- The application ran locally while builds were frequently red. Agent interference, modularity and changes arriving faster than checks remain unresolved explanations. Code produced and local execution do not establish delivery stability or maintainability through later changes. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-why-are-good-developers-so-wary-of-agentic-development.md)

### Explicit relationships

Production confidence depends-on meaningful CI, controlled batches, boundary checks and operational experience; harness refinement uses experienced judgment. See [[multi-agent-architectures]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Practitioner interpretation of small experiments; linked DORA findings are secondhand. Reinforces existing guardrail principles without independent production measurements or a diagnosis of red builds. No throughput ratio or causal stability claim is promoted. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which agentic delivery experiment measures CI reliability, integration collisions, batch size, repair time and post-deployment failures with fixed acceptance criteria? See [[indexes/gaps]].


## 2026-11-14: Design-system checks complement rendered product review

### Typed entities

project: DriftSense; project: DESIGN.md; concept: design token; concept: component contract; concept: semantic drift; decision: human-approved remediation.
file: raw/2026-11-14-rss-how-we-built-driftsense-to-solve-ai-era-design-drift.md.

### Claims and evidence

- The Thoughtworks hackathon team describes two loops: PR/local checks against design tokens, accessible components and typography constraints; and repository scans that prioritize existing drift and propose remediation PRs. Version-controlled design intent is the stated baseline. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-how-we-built-driftsense-to-solve-ai-era-design-drift.md)
- The authors describe AI-assisted scaffolding and adversarial critique with cross-functional planning and mentorship, and characterize deeper integrations and evaluation-engine refinements as ongoing work. They provide no reproducible accuracy, accessibility or false-positive measurements in this capture. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-how-we-built-driftsense-to-solve-ai-era-design-drift.md)

### Explicit relationships

Design conformance uses versioned tokens/component contracts; remediation depends-on human review and rendered behavior. Semantic checks complement visual regression and accessibility testing. See [[generative-ui-and-a2ui]] and [[api-testing-and-verification]].

### Decision and quality notes

Self-reported hackathon prototype. Claims that all existing tools lack continuous governance or that automated checking preserves every accessibility/brand property exceed the demonstrated evidence. No product, design artifact or PR was modified. Omitted personal background and promotional detail. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which versioned design-system fixtures measure token/component drift detection, justified exceptions, accessibility regressions and remediation safety alongside rendered visual review? See [[indexes/gaps]].


## 2026-11-25: High PR throughput is an operational case study rather than an outcome metric

### Typed entities

person: Will Larson; project: Imprint fleet; concept: verification evidence; concept: event-driven orchestration; concept: deployment versus release. file: raw/2026-11-24-rss-shipping-100-prs-to-production-in-a-week.md.

### Claims and evidence

- Larson reports 115 merged PRs in one calendar week and 170 in a selected seven-day interval, about 150 being production deployments rather than necessarily releases. The account attributes throughput to successive bottleneck work: CI/flags, accurate context, structured work, event-driven cloud harnesses, verification and open-work triage. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-shipping-100-prs-to-production-in-a-week.md)
- The internal MCP lets agents propose configuration drafts while task-specific humans approve through the owning UI. The author explicitly treats merged-PR volume as a prompt for questions, not a standalone productivity or quality answer; harder problem framing and verification coverage remain bottlenecks. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-shipping-100-prs-to-production-in-a-week.md)

### Explicit relationships

Approvable changes depend-on credible verification evidence; orchestration uses event-driven work and explicit approval boundaries. See [[ai-agent-harnesses]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Practitioner self-report; no causal productivity study or transferable throughput target. Its approval shortcuts and issue-management choices do not override HoneyDrunk review rules or authorize a work-generating loop. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which real delivery workflow measures verified user outcomes, change complexity, reviewer effort and rework alongside throughput before adopting a fleet or triage loop? See [[indexes/gaps]].


## 2026-11-25: Kitsu maintainer reports scoped sessions and deterministic migration scripts

### Typed entities

person: Frank Rousseau; project: Kitsu; project: Zou; project: Servant; concept: scoped coding session; concept: dry-run migration. file: raw/2026-11-25-rss-agentic-coding-on-an-open-source-project.md.

### Claims and evidence

- The Kitsu/Zou maintainer reports iterative conventions, bounded module sessions, tests/security audits and incremental modernization instead of a full rewrite. For data migration, the author prefers inspectable scripts with dry-run/logging over direct agent writes; memory/skill synchronization is a separate self-hosted tool, not the Lore research wiki. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-agentic-coding-on-an-open-source-project.md)
- The account describes product and UI iteration, contribution benefits, context/cost limits and review noise; outside researchers still found security defects missed by model audits. It cautions that extra code and throughput can overload teammates and users. Its light-change/cleanup review shortcuts are the author's practice, not an established safety result. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-agentic-coding-on-an-open-source-project.md)

### Explicit relationships

Maintainable agent work depends-on scoped context, executable acceptance and human product judgment; migrations use explicit scripts. See [[agent-context-management-and-session-continuity]] and [[ai-coding-agent-security]].

### Decision and quality notes

Single-maintainer retrospective with unverified usage/productivity/cost figures, omitted from decision guidance. No memory service, multi-agent workflow or review bypass adopted. Public author attribution retained; personal details omitted. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which bounded maintenance or dry-run migration task demonstrates preserved behavior, understandable changes and rollback while measuring reviewer/user load rather than code volume? See [[indexes/gaps]].


## 2026-11-27: Incremental AI delivery experiments target the pacing constraint

### Typed entities

project: Thoughtworks; concept: path-to-production mapping; concept: theory of constraints; concept: harness engineering; decision: one bounded workflow experiment; file: raw/2026-11-27-rss-an-incremental-approach-to-ai-first-software-development.md.

### Claims and evidence

- The author argues that generating code faster can increase inventory at review, QA or release gates when those are the pacing constraint. He proposes mapping the full delivery path, selecting one constraint and examining where upstream defects or excess work originate. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-an-incremental-approach-to-ai-first-software-development.md)
- Suggested interventions combine small batches and established engineering practices with AI-assisted scaffolding of tests, boundary checks, linting and delivery pipelines. The source presents a sequence of workflow experiments in which an unhelpful review agent is discarded rather than retained because it is AI. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-an-incremental-approach-to-ai-first-software-development.md)
- A sprint is offered as a convenient experiment window, not evidence that every organization completes a full delivery cycle in one sprint. The article does not establish zero experiment cost or authorize bypassing HoneyDrunk review and release requirements. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-an-incremental-approach-to-ai-first-software-development.md)

### Explicit relationships

Delivery improvement depends-on the end-to-end constraint; AI scaffolding uses reviewed safety nets. See [[ai-agent-harnesses]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Practitioner method and illustrative team narrative, no controlled causal trial. Referenced DORA percentages were not independently rechecked; proposed review alternatives remain external examples. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which one-constraint experiment measures queue time, batch size, rework, escaped defects and total delivery effort before retaining an AI or classical workflow intervention? See [[indexes/gaps]].


## 2026-11-27: Engineering vitals separate throughput trends from customer defects

### Typed entities

person: Andrew Best; project: Octopus; concept: engineering vitals; concept: severity count; concept: Goodhart law; decision: pair flow and quality evidence; file: raw/2026-11-27-rss-engineering-vitals-in-the-age-of-ai.md.

### Claims and evidence

- Octopus describes per-system delivery objectives, organization-wide quality objectives and target-free trends. Its definitions include first-commit-to-full-production lead time, PR churn/review latency, detection-to-fix components, build reliability, batch size and deployed lag. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-engineering-vitals-in-the-age-of-ai.md)
- The author tracks monthly serious-defect counts instead of relying on change failure rate: a growing change denominator can hide increasing customer defects at a constant rate. Counts also require consistent severity, deployed-defect capture and exposure context; this is an organizational choice rather than proof that rates are always useless. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-engineering-vitals-in-the-age-of-ai.md)
- Merged PR volume is a trend proxy read alongside stability and lead time, not a target or direct measure of value. Referenced industry/company figures are secondary reports in this capture and do not isolate AI causality or demonstrate HoneyDrunk outcomes. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-engineering-vitals-in-the-age-of-ai.md)

### Explicit relationships

Delivery assessment uses flow and quality signals; interpretation depends-on stable definitions, reporting and customer impact. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

First-party operating approach with external evidence summaries and a product promotion. No telemetry dashboard, targets or individual performance measures were introduced. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which stable delivery cohort pairs lead/recovery time, batch/review queues, severity/exposure counts and developer experience without treating PR volume as value or a target? See [[indexes/gaps]].

## Testing whether a review finding can be proved

Meesho’s mReview uses the Codex SDK. OpenAI’s case study describes separate agents for finding possible bugs and checking them against callers and dependent services. mReview filters unsupported claims, merges duplicates and posts blockers and warnings. Uncertainty raises risk. Automatic approval requires a low-risk rating and resolution of all comments.

Entities: mReview (project), Codex SDK (library), review escalation (decision).

In the reported test, identical prices would have hidden a swap between items. Assign distinct prices and assert each mapping, then deliberately swap two items to prove the test fails. Compare missed defects with resolved comments before changing review policy. The account provides no measured escape rate. See [[agent-evaluation-and-benchmarks]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-openai-meesho-pull-request-review.md)

## Separating post-merge rework from confirmed defects

Across 84,589 merges in 200 public repositories, a study flagged 13.7% of agent-marked changes and 7.0% of its strict human comparison group for a revert or qualifying fix within 28 days. Comparing within repository and size band reduced the difference to 1.1 percentage points across 140 repositories (95% interval −0.2 to +2.4). Reverts alone were 0.2% in each group.

Entities: agent-pr-studies (project), line overlap and rework (concepts).

Two model raters classified roughly half of sampled flags as introduced defects. No human audited those labels. Retain check results at merge, link later fixes to the original change and manually sample both flagged and unflagged work. The study collected CI status later and cannot establish whether approval prevented defects.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-web-agent-pull-requests-after-merge.md)

Earlier claim · A section heading states that human review made no difference for agent pull requests.

> superseded-by: [Detailed evidence](../raw/2026-12-19-web-agent-pull-requests-after-merge.md) · 2026-12-19T09:07:20-05:00 · The same study’s within-repository estimate was −0.9 percentage points with a 95% interval from −3.8 to +2.1. The measured interval takes precedence over the categorical heading. The observational comparison leaves both benefit and harm possible.

## Comparing dependency failures with later reverts

Snyk reports dependency check failures on 2.7% of pull requests with an AI-signed commit and 1.7% of the rest. It reports equal 30-day revert rates across those groups. Snyk uses isolated environments and independent checks, then sends Forge pull requests to people for review. The team says review capacity became a constraint.

Entities: Forge (project), dependency check (concept), review capacity (concept).

Keep the first check result, waiting time and subsequent reverts as separate measures. A signature is a proxy for involvement. The vendor comparison cannot show how many defects a check prevented. The [28-day study](#separating-post-merge-rework-from-confirmed-defects) includes follow-up fixes, so its rates should stay separate.

confidence: 1 source, last-confirmed 2026-12-20 (vendor retrospective). [Source](../raw/2026-12-20-web-snyk-agent-development-workflow.md)

### Who verifies a generated change

Three accounts support checking a change independently of its author. Meesho follows findings into callers, Anthropic describes a separate review session and Snyk reports dependency checks. Keep the verification evidence with the change. The accounts do not measure a common reduction in escaped defects.

confidence: 3 sources, last-confirmed 2026-12-20 (shared practice). [Meesho](../raw/2026-12-18-rss-openai-meesho-pull-request-review.md), [Claude Code](../raw/2026-12-20-web-claude-code-long-running-sessions.md) and [Snyk](../raw/2026-12-20-web-snyk-agent-development-workflow.md).

## Making an acceptance test catch the wrong fix

The guide uses a strict discount threshold to show how generated code and tests can agree on the wrong boundary. Supply examples at and above the cutoff, then reproduce the failure before changing the code. A property such as a nonnegative total also admits a function that always returns zero. Pair it with an independently computed undiscounted total.

Entities: acceptance test (concept), property-based testing (concept), expected outcome (decision).

For a purchase, check both the confirmation and persisted history with isolated seed data. Deliberately break one outcome to verify the test detects it. Run the protected checks in CI because an editor hook only covers the tools it intercepts.

confidence: 1 source, last-confirmed 2026-12-23 (practitioner guidance). [Source](../raw/2026-12-23-web-addy-osmani-testing-coding-agents.md)

### Independent checks for generated changes

The [earlier review evidence](#who-verifies-a-generated-change) now has a fourth source. Review a caller, a dependency or an expected result independently of the implementation. A boundary case chosen in advance gives the reviewer a way to detect a mistaken interpretation shared by the code and its tests.

confidence: 4 sources, last-confirmed 2026-12-23 (shared practice, no common effect size). [Meesho](../raw/2026-12-18-rss-openai-meesho-pull-request-review.md), [Claude Code](../raw/2026-12-20-web-claude-code-long-running-sessions.md), [Snyk](../raw/2026-12-20-web-snyk-agent-development-workflow.md) and [testing guide](../raw/2026-12-23-web-addy-osmani-testing-coding-agents.md).

## Pinning the comparison for a pull request review

The guide asks the caller for the PR URL, full commit IDs for the base tip, head and merge base, and the total file count across pages. The reviewer checks base tip, head and count before and after inspection. Refresh the comparison on drift. Report unread paths separately even when the session completes.

Entities: OpenAI code review agent (project), merge base (concept), review scope (decision).

Relationship: Regression analysis uses the merge base and head revision.

Trace the same input through both revisions, identify a reachable caller and look for a guard or test that disproves the finding. Splitting work inside a session differs from starting a second review. The suggested second session sees the first report, so its judgment can be influenced by that draft.

confidence: 1 source, last-confirmed 2026-12-25 (undated vendor guide, no execution verified). [Source](../raw/2026-12-25-web-openai-pull-request-review-agent.md)

Earlier claim · The setup section says the agent runs without a sandbox.

> superseded-by: [Detailed evidence](../raw/2026-12-25-web-openai-pull-request-review-agent.md) · 2026-12-25T09:06:08-05:00 · The customization section explicitly allows a hosted sandbox and identifies no environment as the default. The setup describes the default session. Check the actual environment and read permissions for each review.

### Independent evidence for behavior changes

Two additional accounts reinforce [[ai-assisted-software-practice#Independent checks for generated changes]]. The review guide asks for a reachable caller. The migration report shows why ported assertions need a separate check. For a changed default, keep a caller fixture that omits the argument and run it against both revisions.

confidence: 6 sources, last-confirmed 2026-12-25 (shared review practice, no estimate of defect detection). [Review guide](../raw/2026-12-25-web-openai-pull-request-review-agent.md), [migration](../raw/2026-12-25-web-anthropic-verifying-api-migration.md), [Meesho](../raw/2026-12-18-rss-openai-meesho-pull-request-review.md), [Claude Code](../raw/2026-12-20-web-claude-code-long-running-sessions.md), [Snyk](../raw/2026-12-20-web-snyk-agent-development-workflow.md) and [testing guide](../raw/2026-12-23-web-addy-osmani-testing-coding-agents.md).

## Separating pull request triage from review

The maintainer’s classifier reads author, title and description. It leaves ambiguous contributions open and a separate workflow step supplies fixed comment text. A second workflow saves weekly traffic within GitHub’s reported 14-day window. Package managers and CI also contribute clones.

Entities: CodeCompanion.nvim (project), n8n (project), closure policy (decision).

Relationship: The workflow uses a structured classification and a separately configured closure switch.

Replay past submissions without posting or closing anything. Include a misleading title and a refactor of an existing adapter. Compare the classification with a maintainer’s reading of the diff. For traffic, retain the observation interval and avoid counting cloners as active people.

confidence: 1 source, last-confirmed 2026-12-26 (maintainer account on the vendor blog, no error rate). [Source](../raw/2026-12-26-rss-n8n-github-maintenance-workflows.md)

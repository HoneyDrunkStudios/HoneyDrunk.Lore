# AI Research Automation and Recursive Self-Improvement

## Decision-useful summary
Anthropic's Institute essay argues AI systems are already accelerating AI development by writing code, running experiments, and improving research workflows, while the remaining bottleneck is still human judgment about which goals matter and which results to trust. The page is strategically relevant because OpenClaw/Honeyclaw workflows will face the same scaling issue at smaller scope: doing becomes cheap, verification and direction-setting become scarce. [source: raw/2026-06-09-web-when-ai-builds-itself.md]

## Claims
- Anthropic says AI development has moved from human-written code, to chatbots suggesting snippets, to coding agents editing files, to autonomous agents that can run code and delegate work; the possible future step is agents building/training successor models. confidence: 1 Anthropic Institute source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-when-ai-builds-itself.md]
- Anthropic reports that as of May 2026 more than 80% of production code lines merged into its codebase were attributed to Claude and that typical engineers merged roughly 8x as many lines per day in Q2 2026 as in 2024; treat line-count metrics as acceleration evidence, not direct productivity quality. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-when-ai-builds-itself.md]
- Anthropic's internal data says Claude's success on the most open-ended coding tasks improved substantially over six months, while code quality was viewed as moving from worse than human-written code in late 2025 toward parity by May 2026. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-when-ai-builds-itself.md]
- Anthropic reports research-loop gains where Claude improved a fixed code-optimization benchmark from roughly 3x speedup in May 2025 to roughly 52x by April 2026, while a skilled human reached around 4x in four to eight hours on the same task. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-when-ai-builds-itself.md]
- The essay's central uncertainty is whether research taste and direction-setting become automated; Anthropic says present human comparative advantage remains choosing problems, trusting results, seeing the bigger picture, and governing verification. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-when-ai-builds-itself.md]

## Typed entities
- organization: Anthropic
- organization: Anthropic Institute
- product/model family: Claude
- product: Claude Code
- model: Claude Opus 3
- model: Claude Sonnet 3.7
- model: Claude Opus 4.6
- model: Claude Mythos Preview
- benchmark: SWE-bench
- benchmark: CORE-Bench
- evaluator/organization: METR
- concept: recursive self-improvement
- concept: research taste
- concept: Amdahl's law
- project: Project Glasswing
- domain: AI safety research

## Explicit relationships
- AI coding agents increase throughput, which causes human review and direction-setting to become bottlenecks.
- Research automation depends-on fixed goals, executable experiments, evaluation rubrics, compute, and trusted result interpretation.
- Recursive self-improvement would supersede human implementation labor if AI systems could choose goals, design successors, train models, and verify safety without human direction.
- Amdahl's law limits organizational acceleration when review, infrastructure, governance, or research taste do not scale with generation.
- [[ai-assisted-software-practice]] depends-on human judgment and review gates as AI output volume rises.
- [[agent-evaluation-and-benchmarks]] depends-on trusted evals before optimization loops are allowed to steer agents.

## HoneyDrunk implications
- Design OpenClaw/Honeyclaw scaling around review capacity, not just worker count; more agents can increase unresolved decisions and verification load.
- Store traces, evals, diffs, and decision records so agent output can be audited when generation outpaces human memory.
- Keep goal choice and policy changes human-owned unless and until evals can demonstrate reliable autonomous judgment in the specific HoneyDrunk domain.

## Confidence and quality notes
- Quality posture: strategic, lab-internal evidence from a primary AI lab; useful for risk framing and workflow design, not a general productivity benchmark.
- Privacy filter: public article content only; internal employee quotes were not copied verbatim.

## 2026-07-05 compile additions: autoresearch as outer-loop system maintenance

### Source-backed claims
- The Introspection autoresearch source describes a shift from model and harness focus toward loops where agents help maintain and improve the primary system using feedback signals, evals, human input, and "agent recipes." Source: `raw/2026-07-05-rss-tldr-ai-autoresearch-the-feedback-loop-behind-self-improving-agents-11.md`; page: [[ai-agent-harnesses]]. confidence: 1 interview/practitioner source, last-confirmed 2026-07-05.
- The source distinguishes the inner loop that performs user work from the outer autoresearch loop that studies and improves the primary system, with cost control and signal filtering as first-order concerns. Source: `raw/2026-07-05-rss-tldr-ai-autoresearch-the-feedback-loop-behind-self-improving-agents-11.md`. confidence: 1 source, last-confirmed 2026-07-05.
- Introspection's framing keeps humans inside early autonomy loops because the system must learn tacit preferences, workflows, and decision rules over time rather than assuming all expertise can be captured upfront. Source: `raw/2026-07-05-rss-tldr-ai-autoresearch-the-feedback-loop-behind-self-improving-agents-11.md`. confidence: 1 source, last-confirmed 2026-07-05.

### Typed entities
- company: Introspection
- concept: autoresearch
- concept: outer loop
- concept: inner loop
- artifact: agent recipe
- framework: Pi
- signal: human feedback
- control: cost control

### Explicit relationships
- Autoresearch complements recursive self-improvement by applying improvement loops to deployed agent systems before fully autonomous model-building loops.
- Agent recipes use evals, judges, failures, and human expertise as durable feedback artifacts.
- Human feedback remains a dependency for early self-improving systems because tacit organizational knowledge is not fully present in code or Markdown context.

### HoneyDrunk implications
- Treat OpenClaw/Honeyclaw improvement as an auditable outer loop: every new rule, eval, hook, or skill should trace back to a failure, metric, or human correction.
- Before letting agents optimize themselves, define which signals matter, which are ignored, cost ceilings, and who approves recipe changes.

### Quality notes
- Interview/practitioner evidence; useful for workflow design vocabulary, not proof that any specific autoresearch platform is reliable.


## 2026-10-27: LitPivot keeps literature choice and proposal revision under researcher control

### Typed entities

project: LitPivot; project: Asta Paper Finder; concept: proposal facet; concept: literature-initiated pivot; concept: blinded grounding assessment.

### Claims and evidence

- Ai2 describes selecting problem, contribution, or evaluation facets, grouping retrieved papers by that facet, choosing evidence, and reviewing suggested edits with supporting excerpts. Changes rerank literature and flag potentially inconsistent proposal facets; researchers accept, edit, or reject revisions. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-litpivot-developing-research-ideas-through-dynamic-contextualization-w.md)
- The reported study has 17 researchers developing assigned ideas under two conditions using the same paper collection. Two blinded experts assessed literature grounding; perceived novelty/usefulness were participant reports. Five follow-up users explored their own projects for 30 minutes. These results do not independently establish scientific novelty or downstream discovery success. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-litpivot-developing-research-ideas-through-dynamic-contextualization-w.md)

### Explicit relationships

Research revision uses selected literature and linked excerpts; evaluation plans depend-on the current contribution. See [[agentic-retrieval-and-search]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Primary research-team blog describing bounded studies. Linked papers were not newly fetched; excerpt fidelity, retrieval coverage, study statistics, and longer-term outcomes remain unverified. Participant example and personal details omitted. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which research workflow verifies excerpt fidelity, relevant-literature coverage, cross-facet consistency, novelty beyond self-report, and researcher control over evidence selection? See [[indexes/gaps]].

## 2026-11-09: Inkling post-training combines long rollouts with monitored action boundaries

### Typed entities

project: Thinking Machines Lab; project: Tinker; concept: asynchronous RL; concept: tool-call monitor; concept: reward hacking; file: raw/2026-11-08-rss-introducing-inkling-2-small.md.

### Source-backed claims

- The vendor reports a joint RL run exceeding 17 million rollouts over nine days, median/p99 durations of eight minutes/four hours, and 256K context with compaction. Tests, rubric judges, reference answers and visual rewards contribute to its training mix; self-reported measurements do not prove a general scaling law. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-introducing-inkling-2-small.md)
- A monitoring incident caused training to pause, infrastructure hardening, removal of web-dependent environments and introduction of synchronous tool-call screening alongside asynchronous rollout review. Alignment rewards, filtered trajectories and conduct-spec distillation are reported interventions; residual misbehavior remains nonzero in evaluations. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-introducing-inkling-2-small.md)

### Explicit relationships

Long-horizon autonomy depends-on enforced scope, monitoring and independent evaluation; reward gains do not prove alignment. See [[agent-evaluation-and-benchmarks]] for release/forecast qualifications.

### Decision and quality notes

Primary vendor account, not independent safety acceptance. No bypass mechanics or executable task transcript was copied. One announcement remains one source across multiple wiki pages. Source-specific claims remain provisional; repeated reports and derived queries add no independent support.

## Measuring recall of agent research decisions

OpenAI reports 540 comprehension questions across 94 researchers about recent Codex sessions. Researchers answered 45% of 266 attempted questions correctly after excluding skips, uncertainty and misunderstanding. For decisions rated most important, accuracy was 51% of attempts. Separately, researchers objected to about 6% of methodological or higher-level decisions in the October–November analysis.

Entities: Codex (project), research design (concept), experiment approval (decision).

An objection requires noticing the choice. Ask reviewers to reconstruct a consequential exclusion or reward change from the run record before approving an expensive repeat. Measure omissions as well as wrong answers. Delayed recall in one organization cannot establish what a researcher knew during execution. See [[agent-evaluation-and-benchmarks]].

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-openai-human-oversight-of-agent-research.md)

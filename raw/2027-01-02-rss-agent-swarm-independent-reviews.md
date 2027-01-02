---
source: "https://blog.jyotiska.in/i-shut-down-my-agent-swarm-harness/"
title: "I built and shut down an agent swarm harness (and then pivoted)"
author: "jyo"
date_published: "2026-12-31"
date_clipped: "2027-01-02"
category: "AI / LLM Research & Tooling"
source_type: "rss"
additional_categories: ["Software Architecture"]
---

# I built and shut down an agent swarm harness (and then pivoted)

We have all written a system prompt that starts like this:

```
You are a senior software architect.
Here is your role, your scope, and your tools...
```

Giving a language model a clear role and tight boundaries works well in practice. This brings up an obvious next question. If one focused agent is useful, what happens when you put five of them in a session together? Make one a skeptical architect, another one a decisive product manager, one a meticulous backend engineer, one a fast frontend builder, and one a relentless QA tester. Then you point all five at a repository and let them ship software like a real team.

Earlier this year, after building [PokéAgents](https://blog.jyotiska.in/building-pokeagents-personality-driven-ai-agents-part-1/) and watching personality-driven agents [paint together on a shared canvas](https://blog.jyotiska.in/building-pokeagents-when-ai-agents-paint-together-part-2/), I could not let go of that question. Toy canvases were fun, but they are far off from real engineering use cases. Do distinct roles and personalities actually help a group of models solve hard problems better than one strong model working alone, or do they just generate fun transcripts to read?

In late October, I joined Batch 9 of the [Lossfunk Residency](https://www.jyotiska.in/lossfunk-residency) in Bangalore to test this hypothesis. Coming from a distributed systems background, I wanted to study LLM groups the way we study distributed nodes: with controlled budgets, repeatable trials, explicit commit rules, and clear fault models. I called the project **Chorus**.

Over six weeks at Lossfunk, Chorus grew into a full multi-agent coding and benchmark harness. Role-based teams built full-stack web apps, browser games, and technical RFCs. I gave them isolated git worktrees, local PR review pipelines, and Docker containers.

Then on December 10, I archived the entire coding swarm runtime, deleted nearly 10K lines of orchestration and container code, and pivoted to a completely different problem.

Here is a postmortem on what happened, and what I built instead.

## Starting with nanoville

My first goal at Lossfunk was to build an instrument where I could separate *how* a group agreed from *whether* they got the right answer.

Chorus v1 paired a shared markdown canvas with private per-agent journals. Alongside I built **Nanoville**, a 2D pixel-art scene where up to 50 personas walked around, posted to a public board, and edited an artifact together. Each persona had defined traits, strengths, blind spots, and a 16-frame sprite sheet driven by live backend state.

![nanoville-demo](https://bear-images.sfo2.cdn.digitaloceanspaces.com/jyotiska/nanoville-demo.webp)

Comparing private journals against the shared canvas surfaced an immediate pattern. Privately an agent would flag a flaw in an assumption. But publicly on the board, it would tone down that critique and align with whoever spoke first. Turns in v1 ran round-robin, tasks were open-ended, and nothing checked deterministically whether consensus improved accuracy.

In early November, I rebuilt the runtime into the Chorus v2 which is an independent agent harness.

- Independent concurrent workers: Every agent ran on a strict cycle budget (at most 8 model calls, 16 tool actions, 3 board posts, and 1 canvas edit).
- Fenced canvas edits: Edits went through an exclusive 30 second lock lease (two minute max hold) with atomic fencing numbers, rejecting stale writes cleanly at commit time.
- Bounded board posts: Messages were capped at 60 words so one verbose model could not flood everyone else's context window.
- Deterministic checkers plus a 20-point judge: Across five math and operations problems, plain Python verified the frozen JSON answer block, while a read-only LLM judge scored collaboration across five dimensions (0 to 4 points each, out of 20).

I ran into 2 problems in the first week itself. First, on clean math puzzles, mid-tier models were already near ceiling; DeepSeek solved our `production-mix` optimization task in a single turn. You cannot measure team uplift when one model already scores 100%. Second, our LLM judge kept giving high collaboration scores to runs where the group was polite, organized, and dead wrong.

To test swarms correctly, I needed harder multi-file repos with binary pass-or-fail ground truth.

## Pivoting into a software factory

Between mid-November and the first week of December, I built two coding runtimes inside Chorus.

The first was Flat Council (`council-v1`) for building repositories from a one-liner brief. Teams could ship zero-Docker deliverables (HTML, CSS, JS, and RFCs previewed in a sandboxed iframe) or full-stack web apps on a Vite, React 19, Express 5, and SQLite stack. Under Docker Compose, a separate controller unpacked committed Git blobs into an isolated container (`--network=none`, `--cap-drop=ALL`, `--read-only` plus `tmpfs`, 2 CPUs, 2 GB RAM) and ran headless Chromium checks.

Each agent worked in its own Git worktree (`agents/<agent-id>`) with an `ownershipLane` and personal `todos`. Teammates coordinated over `#general` and `#build`, woke idle peers with task handoffs, and shipped code via local pull requests (`git_commit` -> `pr_open` -> `pr_review` -> `pr_merge`) managed by `@merge-service`. No agent could go idle with dirty files, unmerged commits, open PRs, or unfinished todos.

The second runtime connected that team engine to DeepSWE v1.1: ten pinned repository tasks graded after freeze by `datacurve-pier` (`0.3.1`) inside offline Linux containers. No LLM judge touched the official score. Either the patch passed hidden tests (`1`) or failed (`0`), across seeded Solo-versus-Team repeat blocks.

![chorus-v2](https://bear-images.sfo2.cdn.digitaloceanspaces.com/jyotiska/chorus-v2-1.webp)

Whenever someone mentions that coding swarms only fail because the harness lacked proper guardrails, I sympathize because I spent a month building every guardrail I could think of. By December 9, the engine had reached `deepswe-v16`. Commit `ab38d60` alone added disjoint-section rebases on `SPEC.md`, a 12-call planning cap per worker with quorum advancement so one stalled planner could not freeze the team, mandatory peer `pr_review` before `pr_merge`, superseded-PR filtering, deadlock escape hatches, and deadline extensions for provider slot starvation.

*Phew!*

On good runs, watching five agents split up a browser game or a web app, review diffs, and merge a working build felt magical. Then you stop watching highlights and read the full SQLite ledger which are massive in itself to find out how the consensus/dissent happened among agents while building together.

## Three ways agent teams break in the wild

Across dozens of long-horizon repository sessions and benchmark runs, multi-agent coding teams kept breaking in three repeatable ways.

### 1. They drift (`2,379 calls and 0 commits`)

On long tasks, tiny ambiguities compound across handoffs. In one logged session, a team burned 2,379 model calls reading files, rewriting checklists, and posting status updates, finishing with zero merged commits on `main`. Every single turn looked productive in isolation. Together, the team drifted right past the goal.

### 2. They agree all the time (`judge: 20/20 and answer: wrong`)

When agents read each other's messages from turn one, the first confident voice anchors the room. Peers build on weak premises instead of pushing back. In our v2 logs, we recorded sessions where every agent converged smoothly, the collaboration judge awarded a perfect 20 out of 20, and the deterministic verifier marked the answer wrong. Consistent with Panickssery et al. ([arXiv:2404.13076](https://arxiv.org/abs/2404.13076)), LLM judges reward fluent consensus rather than catching shared blind spots.

### 3. They loop (`3,723 calls and still planning`)

Give five agents shared responsibility over mutable code and require clean merges before stopping, and coordination overhead explodes. One run hit 3,723 model calls without ever escaping its planning and reconciliation loop. Agent A changed an interface, breaking Agent B's open PR, spawning a review ping back to A and a fresh todo for C.

That same week, Kim et al. released *Scaling Agent Systems* ([arXiv:2512.08296](https://arxiv.org/abs/2512.08296)), showing empirically that multi-agent coordination turns net-negative on tasks with tight sequential coupling. Their paper matched my run database line for line.

## The distributed systems lesson behind the pivot

Early in December, I asked myself an uncomfortable question. Was I sticking with coding swarms because software repositories were the right fit for multi-agent deliberation, or because I was too attached to the outcome?

In distributed systems, you do not put five consensus nodes in front of a sequential state machine to make writes faster. Shared mutable writes demand locking and conflict resolution; every commit by Node A invalidates local state on Node B. Codebases are tightly coupled mutable state and changing one backend signature breaks three frontend callers and two test fixtures. One capable coding agent holding the diff in one context window and running `pytest` directly avoids nearly all of that thrashing.

But where *do* multiple independent nodes pay off? When independent reviews reduce correlated blind spots, when inputs are read-heavy and spread across files, and when evidence can be verified cheaply without mutating shared code.

Think about high-stakes paperwork:

- A five-document insurance claims policy where a deadlock hides between Section 4 of the main policy and Appendix B.
- A hospital bill and patient chart where a discharge allergy note contradicts a medication row in a billing CSV.
- A startup's investor data room where a deck claims $4.8M in committed ARR, while the ledger pads recurring revenue with short opt-out pilots and one peak month multiplied by twelve.
- A Phase III clinical trial packet or research paper where competing explanations must be tested against raw tables.

In social psychology and benchmarks like *HiddenBench* (Li et al., [arXiv:2505.11556](https://arxiv.org/abs/2505.11556)), these are hidden-profile tasks.

## What Chorus is now

By the end of first week of December and exactly 10 days before the demo day at Lossfunk, I archived the coding harness. Over the next two weeks, I deleted 10K lines of Docker controller, worktree, and single-process SQLite lock code, replacing them with code that powers a lock-free filesystem store, a Next.js deliberation studio, a standalone CLI, and an MCP server (`chorus mcp`).

![chorus v3](https://bear-images.sfo2.cdn.digitaloceanspaces.com/jyotiska/chorus-v3.webp)

Chorus v3 keeps the deliberation engine underneath and rebuilds it around four rules:

1. **Blind-first protocols over open chat:** Chorus runs four structured modes (Blind Audit, Red vs. Blue, Panel Critique, and Deep Investigation) alongside a matched Solo Baseline. During Stage 1 of a Blind Audit, every specialist reads alone with zero visibility into peers' findings. Visiblity begins only in Stage 2 for cross-examination. Parallel isolation stops first-speaker anchoring and preserves prompt-cache prefixes.
2. **No quote, no finding:** Chorus never uses an LLM judge to verify citations. Every `finding_create` call must quote the source verbatim, and plain Python checks the exact character, line, or page span against the Vault. Missing quotes fail immediately with `CITATION_QUOTE_NOT_FOUND`. Code checks that the words exist; peers check whether they were misread. On our five-document claims policy, Red Team caught a trap where one clause voided claims after 14 days while another forced a 15-day pathology wait, and Blue Team wrote a 1-click redline fix.
3. **Dissent Maps over forced consensus:** Single models smooth contradictions. Chorus records unresolved splits in a first-class Dissent Map. On the startup data room, after catching the padded ARR ledger, the bull and short-seller still disagreed on valuation; Chorus keeps both evidence-backed positions side by side so the user makes the call at the end.
4. **Local-first and air-gapped by design:** Vault files (`.pdf`, `.docx`, `.md`, `.txt`, `.csv`) are parsed locally with optional per-agent file scopes (`assignedSourceIds`). Turn on `air_gapped` mode and the engine blocks all outbound search or URL tools (`PRIVACY_POLICY_BLOCKED`), greying out cloud providers so sensitive medical or legal files never leave your machine.

## It is time to test

After watching v2 burn thousands of calls on loops, I refused to trust v3 without a controlled benchmark.

Before wrapping up at Lossfunk, I locked Chorus at `temperature = 0.2` in `air_gapped` mode and ran 240 sessions (30,293 metered API calls, zero context crashes) across four models, three arms (Solo, Open-Chat Council, and Chorus Blind Structured), and four document sets containing 38 planted flaws.

- Across all 240 sessions, Chorus's Blind Structured Council hit 96.6% recall, statistically beating Solo (91.1%, `+5.6pp`) and Open-Chat (94.9%, `+1.7pp`) while finishing 24% faster than Open-Chat (`261s` vs. `341s`).
- On complex multi-table audits (Investor Deal Room and Phase III Clinical Trial), uplift jumped to `+9.9pp` (94.6% vs. 84.7% Solo) at 35% faster wall-clock speed than Open-Chat.
- On that annualized Q4 spot-overage trick, a single model caught it 9 times out of 20 (45%). Chorus's blind council caught it 19 times out of 20 (95%).
- Architecture beat model price: a cheap Flash model in a Blind Council (`$0.072/run`, `97.3%` recall, `89.9%` precision) beat a flagship reasoning model running solo (`$0.078/run`, `96.7%` recall, `85.6%` precision) on recall, precision, and cost, while DeepSeek 4.1 Flash Structured caught 100% of flaws across 20 out of 20 runs at `$0.124/run`.

In a future post, I will unpack where single models already hit 99% (so you should *not* use a council), how blind sweeps stop groupthink, and which flaws models still miss.

If you have made it this far, you can inspect sample runs, test the live quote checker, or run Chorus yourself:

- Project website with an interactive demo: [chorusproject.in](https://chorusproject.in)
- Open-source repo (Studio, CLI, and `chorus mcp`): [github.com/jyotiska/chorus](https://github.com/jyotiska/chorus)

If you have war stories from multi-agent loops or document verification, come say hi on X at [@curiousalaska](https://x.com/curiousalaska).

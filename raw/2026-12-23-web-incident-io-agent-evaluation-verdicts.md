---
source: "https://incident.io/blog/evals-for-agentic-data-systems"
title: "Trust verdicts not vibes: Evals for agentic data systems"
author: "Navo Das"
date_published: "2026-12-15"
date_clipped: "2026-12-23"
category: "AI / LLM Research & Tooling"
source_type: "web"
discovered_via: "https://tldr.tech/devops/2026-12-21"
---

# Trust verdicts not vibes: Evals for agentic data systems

[In the first part of this series](https://incident.io/blog/agentic-data-analyst-pt-i), we covered the basics of the data brain, an agent that lets anyone at incident.io ask a data question in plain English and get an answer that we as a Data team can stand behind. Over 70% of the company now uses it every week. That's great news for our team, and for the wider business, but it also raises the stakes. The more people rely on it, the more we need to know two things: that the numbers are right, and that people are having a good experience getting them.

This post is about how we measure both, and how those measurements feed back into the system so it gets better week on week, in as automated a way as possible.

## How the data brain answers a question

A quick recap, with a few things that have changed since the previous post.

The core workflow is still someone asking Claude a question in Cowork, their coding agent of choice, or via Kiln (our internal app platform). A `query` skill tells Claude how to answer it, and the main job of that skill is to load context as efficiently as possible. The context comes in layers, and depending on the ask, the agent works down them in order.

![](https://cdn.sanity.io/images/oqy5aexb/production/f48a6cf9926728c60a3b55cf8d42faa5282dc77d-1920x1080.png?w=3840&q=80&fit=max&auto=format)

High-level architecture of the data brain

All of the above are just instructions to the agent, and as anyone who’s worked with these kinds of systems knows, agents are prone to sometimes treating instructions more like suggestions. To try and control this as much as possible, everything the agent runs goes through one MCP tool, and that tool does the parts that have to be right:

- It rejects anything that isn't a single `SELECT` and anything outside an allow-list of datasets, using a dry run (cached for a while once a piece of SQL has passed), and BigQuery itself refuses any query that would scan silly volumes of data.
- Every call must declare which themes and examples it read, using interlock tokens copied from those files, or explicitly say none applied. A call that lacks the above will still be able to run, but it's explicitly flagged and this lets us measure guidance adherence later on.

Every call is logged with the SQL, the outcome, the tables BigQuery records it as having actually touched, and the guidance it says it read.

![](https://cdn.sanity.io/images/oqy5aexb/production/c0f3a8628b97727920a385277e0ab784af9083de-2070x896.png?w=3840&q=80&fit=max&auto=format)

Example agent trace

## So why do we need evals?

Before we had evals, we could already measure two things from the query logs direclty:

- **Execution health:** did the query run, error, or come back empty?
- **Guidance adherence:** did the agent read the themes and examples we'd expect?

While both are useful in their own way, neither tells you whether the answer the agent provides is actually right. In fact, the failure mode that worried me the most wasn’t that the query would error, it was the possibility that the agent would return to a non-technical stakeholder some plausible looking SQL that runs, returns rows, but ultimately measures the wrong thing.

A real example: ask for "our New Business win rate last quarter", and there are three reasonable-looking ways to decide which deals count as qualified:

- Our governed definition (deals that have entered a specific stage that we count as “qualified”
- A looser flag that anchors on an earlier stage than the one in our governed definition
- Every closed deal. regardless of what stage it made it to before closing

All three queries run cleanly and return a tidy number, but span a range of values — the highest and lowest are **2.5× apart**. Ask any Data team member and they’d know exactly which one is “correct”, and this was something we wanted to build into our system.

Once we had a harness, we could put a number on how common this is. Of 214 trials that failed against a known-good answer, only 12 errored or never ran a query. **The other 202, 94% of them, ran cleanly and returned rows.** Our monitoring would have marked every one of them healthy. Eek!

### What an eval is

An eval is like a unit test for an AI system, with one key difference: the thing you're testing doesn't give the same answer twice. `add(2, 2)` returns 4 every time so you can assert it, but if ask the data brain the same question twice you might get different SQL, and sometimes a different answer. So instead of asserting an exact output, you **grade** each attempt against a known-good expectation, and you run each case more than once.

We’ve now set up both online and offline evals in our harness. Offline evals prove things. Online evals find things. The interesting part is wiring them together, which is what the rest of this post is about!

We're not the only ones landing here. nao's [guide to evaluating analytics agents](https://getnao.io/blog/analytics-agent-benchmark-context-stack/), Spotify's [write-up of their data assistant's context layer](https://engineering.atspotify.com/2026/6/encoding-your-domain-expert-the-context-layer-behind-spotifys-data-assistant) and Anthropic's [post on self-service analytics with Claude](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude) all converge on the same three ingredients: a curated context layer, tools with guardrails, and evals.

### The flywheel

Before jumping into the details, it's worth framing the whole setup as a self-improving loop. Each turn makes the next problem easier to find and cheaper to fix, so any improvements compound.

In practice, the loop in question looks like:

- **Detect:** offline sweeps find where known questions fail, and online grading and a weekly diagnosis find where people are actually struggling
- **Diagnose:** work out *why*, and cleanly label it with the kind of fix that’s needed
- **Fix/Improve:** write the guidance change, plus an eval case that fails without it. We then test main against the branch, on the target case.

## Detect

There are two ways in: offline evals on questions we chose, and online grading of what people actually did.

### Offline evals

#### Building the dataset of cases

A single evals case is effectively a YAML file in our dbt repo: a question, plus what a good answer looks like (example below).

```yaml
id: nb-close-rate-commercial-q1-2026
question:
  What was the New Business close rate for the Commercial team
  on deals closed in Q1 2026?
question_type: unambiguous
difficulty: easy
gold_sql: |
  SELECT COUNTIF(stage = 'Closed Won') AS won, COUNT(*) AS closed, ...
  FROM dim_opportunities
  WHERE ...
themes_expected: [opportunities]
notes: people may choose to use close rate and win rate interchangeably in practice,
this one is specifically referring to close rate as that is what is encouraged internally
```

The question_type determines how a case is graded. **Unambiguous** cases have one right answer, written as gold SQL and an expected result set. **Ambiguous** cases have multiple defensible answers, so they carry a rubric of must have/must avoid points, and an LLM judges them. **Unanswerable** cases ask for something that the agent shouldn’t be able to answer, so tries to catch it out if it tries to confidently state something indefensible as true.

![](https://cdn.sanity.io/images/oqy5aexb/production/41f01ca694343dcc29e0cc03cdd7b7faf0d7fd28-1920x1080.png?w=3840&q=80&fit=max&auto=format)

How cases of different question types are handled

💡 Having a qualitative field like the notes field in the case files ended up being more useful than I expected: it records which definition the gold follows, so when a case starts failing six weeks later, whoever picks it up knows what was being asserted in the first place.

#### The best cases come from real questions

Our first cases were ones we sourced from Slack, user research, and existing dashboards, and they mostly tested what we already knew the agent could do. Once we had some usage data, we were able to sample production queries to understand what people were actually asking.

We sampled production queries across three groups: successes, clusters of errors, and questions people kept asking week after week. We wrote gold SQL for each by porting it from our vetted examples. When [I first spoke about this a couple of months ago](https://www.meetup.com/london-analytics-engineering-meetup/events/316454710/?eventOrigin=group_upcoming_event), we had ~60 cases. We're at ~100 now, of which ~80% of them multi-table, and most of the new ones came from teams building new themes writing their cases alongside their guidance.

Tip for evals cases: Try to write cases so that they likely fail for one reason only. If the question leaves anything else open for subjectivity, you end up grading and penalising against an ambiguity you didn't mean to test, and that can vary from run to run.

#### How a run works

![](https://cdn.sanity.io/images/oqy5aexb/production/719743f20c1cfe3f177eca9fb7f91dbbc5542dfa-1920x1080.png?w=3840&q=80&fit=max&auto=format)

How a run works

A run looks something like:

1. **Fetching** the guidance at any git ref, including a local branch.
2. **Rebuilding** the agent loop with the same system prompt and guidance as production, and running it against the real warehouse.
3. **Grading** each attempt, sending it to one of three graders depending on the question type.
4. **Publishing** every trial to BigQuery, where it can be further modelled.

Every attempt produces a comprehensive trace: the SQL, the rows, the answer, the guidance it says it read, the tables BigQuery says it actually touched, the cost, and the turn-by-turn trace. This ensures that when a case fails, you can see exactly what guidance it read and where it went off the rails.

Because every case runs three times, a case can pass, fail, or be flaky. They point at different problems. A consistent fail usually means we never told the agent something. A flaky case usually means we did, but it doesn't reliably stick.

#### Grading the three kinds of case

**Unambiguous cases** are graded by plain Python, with no LLM involved. The gold SQL is re-run at grading time so both sides see the same data, and the two result sets are compared row by row. Column names don't have to match, and extra columns are fine. A failing trial gets a label for the first check it missed (no query, no rows, wrong tables, missing columns, wrong row count, wrong values), so we have a stricter failure classification for *how* it went wrong, not just that it did.

**Ambiguous cases** go to an LLM judge with a rubric of must-haves and must-avoids. For "which customers look most at risk?", a must-have might be "restricts to real paying customers". The judge reports on each criterion and code decides pass or fail. Because the judge is a model too, we check it against human labels, and don't trust the ambiguous pass rate below about 90% agreement.

![](https://cdn.sanity.io/images/oqy5aexb/production/ae0b3961f180205e9a896f0649c1c08d9e5996e2-1920x1080.png?w=3840&q=80&fit=max&auto=format)

The judge and its calibration

**Unanswerable cases** go to a simple grader that checks the agent declined rather than producing a number. It has caught a few made-up answers so far, and while that may not seem like a significant amount, a fabricated figure presented as fact is the worst thing this system can do to a non-technical user, so we keep these cases in.

### Online evals: grading every real session

The other side of the coin is trying to grade live production usage. We have a dbt model, `fct_data_brain_session_grades`, that labels each closed session with a BigQuery AI function. . The grader sees the agent's paraphrase of each question, its reason for each query, the outcome and the SQL. Two rubrics run on every session:

- **Intent:** what the person was doing (analysis, building something reusable, exploring what data exists, debugging a number), which theme the main question belongs to, and a short label for the kind of question.
- **Outcome:** how it went, plus any frustration signals.

Outcomes run from **magic** (several questions that build on each other, no failures) through smooth and recovered to **struggled** and **abandoned**, and each session also gets frustration signals like `retry_same_error` or `schema_hunting`.

It’s worth reiterating that **the grader never sees the final answer**, or the person's own words. It grades from behaviour. A session that looks smooth can still have given a wrong number confidently, which is the failure mode mentioned earlier in this post, and is why online grades never stand in for offline evals.

Alongside the LLM grades we keep a few deterministic online signals that need no model at all:

- **Execution health and adherence** from the query log, as before.
- **Did the session make something?** We flag sessions that saved an artifact, a dashboard or report someone else will look at. That's the clearest "this was useful" signal we have.
- **Theme health**, a 0–100 score per theme built from real usage.

#### Guidance notes: Building shared memory

The query log has the same blind spot as our monitoring, e.g. a query that runs and returns the wrong number, or when a person says "no, exclude sandbox orgs" and the agent fixes it. These would only persist within each end user’s session, but we had no way to learn from these individual corrections.

So the data brain now has a tool for writing things down. `data_guidance_note` records a short note against a theme when the person corrects it, it fixes its own query, or the guidance turns out to be missing or wrong.

![](https://cdn.sanity.io/images/oqy5aexb/production/1a8fe2e86c3c69b63e84a0a45252e1f90bae88f8-1920x1080.png?w=3840&q=80&fit=max&auto=format)

The guidance notes loop

The skill tells it not to file a note for an ordinary query, an access error or a tool failure, so notes stay rare. They sync to BigQuery like everything else, show up on each theme's health page in the evals app, and the weekly routine reads them, and drafts PRs with targeted fixes. In effect it's a shared memory across everyone who uses the data brain.

## Diagnose and Fix

### Identifying improvements

![](https://cdn.sanity.io/images/oqy5aexb/production/5ba2f415834b0052ef1282c696cac5b7f1bca946-1920x1080.png?w=3840&q=80&fit=max&auto=format)

The improve loop — offline evals

In this part of the loop, for offline evals, we run a sweep to produce a scorecard of failing and flaky cases. An LLM reads the traces, labels why each answer was wrong, checks the warehouse and drafts a fix. A person makes or checks the change, code A/B tests it, and a person chooses to merge it. Nothing merges guidance on its own, because (for now) we wanted to know about every change that goes into the corpus.

![](https://cdn.sanity.io/images/oqy5aexb/production/ed345d9f42c76843a50a33fd540bf3d924eaee23-1920x1080.png?w=3840&q=80&fit=max&auto=format)

The weekly routine -- online evals

For online evals, most of the diagnosis is automated via a a scheduled run that reads recent real usage from the query logs and the guidance notes. An LLM sorts each finding into the root-cause buckets below, drafts the exact change, posts to Slack and files a Linear ticket. If the fix is a small edit to a file that already exists, it also opens a draft PR, after running the SQL behind the finding to check the claim.

### Every failure gets a root cause

The investigator puts each cluster of failures into one of four buckets. Each bucket maps to a different fix:

- **context_gap:** Add a rule to a theme, a worked example, or a dbt metric.
- **model_variance:** Move the rule somewhere it can't be skipped.
- **stale_guidance:** Correct the text. Before blaming the model, the investigator has to check whether our own guidance recommended the bad info.
- **gold_noise:** Fix or drop the case.

`model_variance` is where [Klaviyo's "ladder"](https://klaviyo.tech/inside-the-harness-deterministic-systems-476413ae913b) helps. A rule can live in a theme, in the always-on model context, in a required tool parameter, in a tool that refuses, or in infrastructure like BigQuery IAM. The idea here is that each rung of the ladder is harder to ignore than the last, so the fix for skipped guidance is to move the rule one or two rungs down.

When we look at why wrong answers were wrong, most fixes have turned out to be business knowledge rather than clever prompting, which is good news if you're an analytics engineer 😅.

### Shipping a fix

Fixes for offline evals usually end up as a PR against the guidance files. Usually that's a rule in a theme, a worked example, or a dbt metric, depending on which of the buckets mentioned above the failure falls into. As part of the fix process, we aim to pair the proposed fix with an eval case that fails on `main`. This is effectively test-driven development for guidance, because if we can't write a case that fails without the change, we can't tell whether the change did anything or the agent just got lucky on that run.

Then the harness runs the target case against `main` and against the branch. The diff compares pass rates rather than single verdicts, since going from 3/3 to 2/3 is probably noise; whereas going from 0/3 to 3/3 is more likely a “proper” fix.

As a real example: when we launched a new product, some of our sales metrics started counting its pipeline, even though there weren't enough closed deals yet to say how likely they are to win. Our canonical measure had already been updated to exclude it, but our worked examples hadn't caught up, so the agent kept including it. The fix updated three examples and a theme, and came with a case asking for open data-weighted pipeline closing next quarter, without mentioning the product. On `main` it passed 0 of 3 trials, but on the branch it passed all 3!

![](https://cdn.sanity.io/images/oqy5aexb/production/bb5b3f766e50dc75520d502bf5c87abb6dbf9ed6-3280x1280.png?w=3840&q=80&fit=max&auto=format)

Illustrative guidance fix eval

The first diff also caught a problem with the case itself. Some trials went back and forth in the trace as to whether to count already-won deals as “pipeline”, which had nothing to do with the fix, so we also tightened the question to say "open". This is why it’s useful to also read the traces in detail.

**💡**Because the gold SQL reads our dbt models, a dbt change can break an eval case the moment it deploys. Renaming a column in `dim_opportunities` used to mean a handful of cases failing at the next sweep, for reasons that had nothing to do with the agent. Now a CI check on every dbt PR works out which eval cases read the models it touches, and comments with the cases to update.

When it comes to online evals, suggested fix PRs are drafted on a regular schedule as covered in the previous section.

## Did it work?

![](https://cdn.sanity.io/images/oqy5aexb/production/aa0c3064fd1c257e0c54b5dbb1c0c12b345a49d2-1920x1080.png?w=3840&q=80&fit=max&auto=format)

Pass rate, theme routing and smooth-or-magic sessions over time

![](https://cdn.sanity.io/images/oqy5aexb/production/0433a3b129b5c517248f38800c2520c975784557-1920x1080.png?w=3840&q=80&fit=max&auto=format)

Weekly active users

On quality:

- **Pass rate went from 50% to 83%** across our full sweeps between late June and late August. That number is muddier than it looks, because the case set more than doubled over the same period and we fixed some of our own golds. The cleaner comparison is the original cases on the same model: about 50% in early July, about 80% by late July, and 89% by late August.
- **The share of production queries that consulted a theme roughly doubled**, from about 30% to about 65% (weekly average) between late July and late August.

On adoption:

- **Weekly active users approximately tripled** in the four months post rollout.
- **The share of weekly users who used it on three or more days that week went from 21% to 60%.**

We can't prove the quality work *caused* the adoption. But building a habit is the signal we care about most, and people don't come back most days to a tool that gives them wrong numbers 🤷

#### 🤔 Aside: Why not 99.99%?

A fair question at this point: why are we happy with 83% accuracy when other teams report 95% or more? In my opinion, it's not a like-for-like comparison. *Pass rates don't travel between harnesses*, because the cases you pick and how you grade them set the ceiling. Ours are deliberately hard: real questions, including the clusters where the agent was already failing, mostly multi-table, and biasing towards ambiguous questions with no single correct answer. We also let the agent try questions a semantic layer can't express yet, rather than declining them.

In other words, a set that passes at 95% has no room left to show us what a new model or a guidance change actually fixes, and chasing that number would mean tuning guidance to the cases rather than to the questions people really ask. So the number we watch is the trend on a fixed set of cases, not the absolute pass rate.

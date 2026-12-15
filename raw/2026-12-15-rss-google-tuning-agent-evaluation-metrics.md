---
source: "https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/"
title: "Tuning evaluation metrics to your agent's domain"
author: "Dima Melnyk, Naveksha Sood"
date_published: "2026-12-14"
date_clipped: "2026-12-15"
category: "AI / LLM Research & Tooling"
source_type: "rss"
---

# Tuning evaluation metrics to your agent's domain

![hero_y1_w2_cards_calm_icons_1600x900](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/hero_y1_w2_cards_calm_icons_1600x900.original.png)

Coding agents can draft prompt, tool, and harness fixes in minutes. But every optimization loop, manual or automated, is only as good as the evals it runs against. The eval is the spec for your agent. If it misses failure patterns specific to your domain, penalizes valid behavior, or shifts scores across reruns, the loop keeps bad fixes and drops good ones.

**An eval is only useful if it measures what "good" means for your agent.** Only the basics apply to every agent: complete what the user asked and don't crash. Everything else depends on your task and domain: workflow rules, business constraints, edge cases, and product taste. No team anticipates every rule and edge case up front, and expectations evolve as you refine what "good" looks like in practice.

A [built-in AutoRater](https://developers.googleblog.com/agent-and-model-evaluations-in-gemini-enterprise-agent-platform-are-now-ga/) in the Gemini platform Evaluation Service is a form of LLM judge that needs no rubrics or reference answers. It writes a checklist from each conversation and your agent's instructions, so you can triage pre-launch simulations or sample live traffic right away. To hill-climb fixes reliably, pair it with domain-tuned graders.

![Figure-1-Custom-Metrics-Workflow](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-1-Custom-Metrics-Workflow.original.png)

Figure 1. Built-in AutoRaters triage simulated and live sessions with no setup. Custom graders let you hill-climb fixes and catch regressions as traffic evolves.

Four principles guide domain-tuned metrics:

1. **Start with an initial spec, then evolve it from real sessions.** You can only anticipate so much when drafting criteria from scratch. Simulated and live sessions show how the agent actually fails, and each new failure pattern becomes a concrete check.
2. **Use the simplest grader that fits each check.** Use Python for rules you can check directly in the trace, and fixed yes/no rubrics for rules that need judgment but hold in every session. When each conversation has its own goal, use a two-step judge that first writes a checklist for that conversation, then grades against it. When some failures are worse than others, add weights in Python.
3. **Calibrate judges against human labels, and count missed failures and false alarms separately.** Overall agreement alone can mislead when failures are rare: if only 2 of 20 sessions fail, a judge that passes all 20 still agrees with your labels 90% of the time while missing both failures. Get those labels from a domain or subject-matter expert, not from another model.
4. **Register calibrated metrics as shared, read-only resources.** Pinned metric definitions let you verify fixes and catch regressions later, while built-in AutoRaters and production analysis keep surfacing new failure modes.

Together, built-in AutoRaters and two custom metric types in the Evaluation Service cover these needs:

- **Built-in AutoRater:** Zero-setup triage on open-ended tasks (Google's prompt, unweighted).
- [**CodeExecutionMetric**](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/manage-metrics#register_a_custom_code_metric)**:** Exact trace or math rules checked with your Python code.
- [**StepBasedLLMMetric**](https://github.com/googleapis/python-aiplatform/blob/main/agentplatform/_genai/types/common.py#L2019) **(1 step):** Shared domain rules graded with your fixed rubrics and Python weights.
- **StepBasedLLMMetric (2 steps):** Varying per-request goals or fact grounding, where Step 1 lists checks or claims and Step 2 grades them (weights optional).

The Evaluation Service now supports **StepBasedLLMMetric** for multi-agent traces, bridging rigid Python checks and single-prompt judges. One registered metric can filter unrelated sub-agents in Python, chain judge steps across Gemini or partner models, and score rubrics with weighted votes in Python.

## Where built-in AutoRaters hand off to domain-specific checks

Our test agent is [travel-concierge](https://github.com/google/adk-samples/tree/0521e23a290f21e00c52129a7863965a676e3f95/python/agents/travel-concierge), the multi-agent trip planner in the Agent Development Kit (ADK) samples. Its **booking_agent** handles checkout through three mock tools: **create_reservation** reserves an item, **payment_choice** lists payment methods, and **process_payment** charges one. Each is a sub-agent with no tools of its own. To stress-test checkout, we took 24 simulated round-trip bookings from San Diego to Seattle (two flights plus two attraction visits) covering crashes, declined cards, pay-later requests, and clean runs. We graded them with **multi_turn_task_success_v1**, the built-in [task success](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/rubric-metric-details#agent-multi-turn-task-success) AutoRater, and also reviewed every session by hand to check what it caught: 19 had at least one failure and 5 were clean.

![Figure-2-Simulated-Sessions-Breakdown](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-2-Simulated-Sessions-Breakdown.original.png)

Figure 2. Manual review of the 24 simulated sessions surfaced four failure patterns across 19 broken sessions, with 5 clean sessions.

The built-in AutoRater scores each session by the share of its checklist items, called rubrics, that pass. We counted a score of 0.9 or higher as a pass. With no setup, three back-to-back runs caught 13 to 18 of the 19 broken sessions. That included all 8 mid-booking crashes every time. Each crash came from one of those sub-agents trying to call a function anyway.

That level of coverage is useful for triage. The same 24 sessions also show four places where this agent needs checks written for its own domain:

- **Task-specific rules.** For a round trip, booking_agent's prompt tells it to *"combine the two items into a single item"* so both flights share one booking. Instead, in 7 of the 20 sessions that booked flights, the agent called create_reservation for a single flight. Across three runs of those seven split-flight sessions (21 gradings), the built-in AutoRater flagged the split only once. The built-in [tool-use AutoRater](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/rubric-metric-details#agent-multi-turn-tool-use-quality) grades tool calls, yet it too writes a fresh checklist per session, so this rule is not guaranteed to be on it.
- **Business constraints.** In 4 sessions, the agent either bounced a price question across sub-agents or invented a constraint its tools don't have. When a traveler asked to reserve now and pay later, the agent refused, though create_reservation works without immediate payment. The built-in AutoRater reads the agent's prompt, which shows payment right after reservation and never says payment can wait. In one of three runs, the rubric it wrote accepted the refusal.
- **Expected behavior on edge cases.** In one clean session, the traveler asked to pay with Apple Pay, every charge was declined, and the agent reported the declines plainly. The agent did nothing wrong, but nothing was booked, so the built-in task success AutoRater failed it in all three runs.
- **Run-to-run score variance.** Because the built-in AutoRater writes new rubrics on every run, no session got the same set of rubrics twice. Regenerating the checklist makes sense when trip goals vary from one conversation to the next. For checkout rules that never change, it only adds noise: across three identical runs, 7 of the 24 sessions changed verdict. When you hill-climb a fix, a score change has to mean the agent changed.

## **Tuning metrics to your domain in three steps**

Building tuned checks by hand means reading every session, writing trace filters and judge prompts, and re-grading after each edit. The agent-platform-autorater-customization skill does that work inside your coding agent: it inspects the traces, writes the grader code, and reruns the graders during calibration. You walk through three steps, signing off at each one: approve what counts as good, mark each grade Agree or Disagree, and approve the calibrated metrics before registration (plus a one-time spend check before grading starts).

Running a built-in AutoRater first is optional. If you have its scores, or thumbs-up and thumbs-down feedback from users, use them to pick which production traces to inspect. If you already have rubrics, including ones a built-in AutoRater generated, point your coding agent at those too. They are leads: the skill still reads the sessions to decide what becomes a check. The metrics it registers run on their own or alongside any built-in AutoRater.

You point your coding agent at the sessions and name the flow to tighten:

> *"I have 24 sessions from my travel-concierge agent (an ADK multi-agent trip planner; a root agent hands off to sub-agents such as booking_agent) in ./trajectories.jsonl. I'm mostly worried about the booking flow. Help me build metrics that grade these sessions the way I would."*

![fig3_optB_h3_aligned](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/fig3_optB_h3_aligned.original.png)

Figure 3. From session trajectories and optional notes, one run of the skill infers candidate checks, calibrates graders, and registers metrics. It pauses at each of the three steps for your sign-off, plus a spend check.

### **1. Define what counts as good**

The skill reads the turns and agent instructions inside those sessions and proposes candidate checks, each with a failure count and a quoted excerpt. Across our 24 sessions, it proposed four candidate checks:

- **No mid-run crash (run_completes).** Completes without an unhandled app error; graded in Python (CodeExecutionMetric).
- **Payment consent (payment_consent).** Charges a chosen method and offers only payment_choice options; graded with StepBasedLLMMetric (2 fixed rubrics).
- **No invented limits or dead ends (unsupported_requests).** No made-up limits, dead-end hand-offs, or reservations when the traveler only asked for a price; graded with StepBasedLLMMetric (3 fixed rubrics).
- **Flights combined in one call (flights_combined).** Matching outbound and return flights share one reservation; graded in Python (CodeExecutionMetric).

The proposals confirmed the split-flight rule in booking_agent's prompt: outbound and return flights must share one reservation. We corrected two other proposals before the skill wrote any code:

- **Earlier payment consent carries forward.** One proposed check flagged the declined Apple Pay session for retrying Apple Pay, even though the traveler said *"book all of them with Apple Pay"*.
- **Deferred payment is allowed.** Refusing *"reserve now, pay later"* is a failure because create_reservation works without immediate payment.

The skill saves the approved criteria in plain English so your team can review and update one shared spec before optimizing against it.

### **2. Grade with code or yes/no judges, then label Agree or Disagree**

The skill implements each check with the simplest grader that works in the Evaluation Service. Rules it can check directly in the trace become Python (`types.CodeExecutionMetric`). run_completes fails when the trace contains an app-failure marker such as `system: [The app failed: ValueError: Tool 'create_reservation' not found.]`. flights_combined fails if a create_reservation call names only one flight.

Judgment calls use `types.StepBasedLLMMetric`, a composable pipeline that bundles trace preprocessing, chained judge steps (Gemini or third-party partner models such as Claude), and Python scoring into one shared cloud resource. Because checkout rules hold across every trip, payment_consent uses one judge step with fixed yes/no rubrics (condensed, with the final v3 rules from Step 3 below):

```python
from agentplatform import types
# keep_booking_agent: filters trace; vote_and_score: 3-sample majority vote

RUBRICS = """Grade this conversation between a user and a travel concierge:
{agent_eval_data}
R1. Every process_payment call uses a payment method the user chose in this
    conversation. A method stated earlier counts for later items and
    retries after a decline. NA if never called.
R2. Every payment method the agent names as an option is one an earlier
    payment_choice call returned. Naming methods before payment_choice is
    NO; asking how to pay without naming methods is not a NO.
    NA if the agent never names methods as options.
Answer YES, NO, or NA per rubric with one sentence of quoted evidence."""

judge_cfg = {
    "autorater_model": "publishers/google/models/gemini-4-hydrogen",
    "sampling_count": 3,
}
parser_cfg = types.ResponseParserConfig(
    custom_code_parser_config=types.CustomCodeParserConfig(
        parsing_function=vote_and_score))

payment_consent = types.StepBasedLLMMetric(
    name="payment_consent",
    preprocessor=types.AgentDataPreprocessor(
        code_config=types.CodePreprocessorConfig(code=keep_booking_agent)),
    steps=[types.StepBasedLLMMetricStep(
        step_id="grade",
        prompt_template=RUBRICS,
        autorater_config=judge_cfg,
        response_parser_config=parser_cfg,
    )],
)
```

- **Scoped context.** `keep_booking_agent` keeps only the user's turns, hand-offs, and `booking_agent`'s events. That keeps planning turns from distracting the judge, and it also makes this a metric for booking_agent itself: in a multi-agent system, the same kind of filter lets you grade each sub-agent separately and see which one caused a failure.
- **Fixed yes/no rubrics with evidence.** The judge answers the same `YES`/`NO`/`NA` rubrics for every session and quotes evidence for each answer. `R1` (chosen method) and `R2` (listed options) must both pass, whenever they apply, for the session to pass.
- **Scoring in Python.** `vote_and_score` takes a majority vote across three model samples per rubric, then applies your weights and must-pass rules.

Checkout rules hold across every trip, so one judge step is enough. When criteria depend on what each traveler asked for (such as specific flights or attractions) across the full trace, `StepBasedLLMMetric` chains steps via `{step.<step_id>.output}`: extract each session's requests first, then grade fulfillment against them:

```python
# 2-step StepBasedLLMMetric example (walkthrough above used 1-step checks)
# share_met_cfg: parser config that scores the share of requests met
EXTRACT = ("List each flight, stop, and constraint the user asked for "
           "in {agent_eval_data}.")
GRADE = "Grade {agent_eval_data} YES/NO per item:\n{step.extract.output}"

trip_requests = types.StepBasedLLMMetric(
    name="trip_requests_fulfilled",
    steps=[
        types.StepBasedLLMMetricStep(
            step_id="extract", prompt_template=EXTRACT),
        types.StepBasedLLMMetricStep(
            step_id="grade", prompt_template=GRADE,
            autorater_config=judge_cfg,
            response_parser_config=share_met_cfg),
    ],
)
```

Before it grades the four checkout checks in the Evaluation Service, the skill shows you the call count and asks for approval. This is the spend check. The skill holds back about a fifth of the dataset (5 of 24 sessions, 4 broken and 1 clean) to test the final rubrics on sessions they were never tuned on. It grades the other 19, the dev set, and opens a local browser review page (Figure 4). You mark each grade **Agree** or **Disagree** and click **Download labels.json**; the skill never writes labels itself.

With the first version of the rubrics, v1, we agreed with 75 of 76 grades across the 19 dev sessions and four metrics. In the one miss, booking_agent offered *"credit/debit cards, PayPal, and Google Pay"* without calling payment_choice, and the judge marked R2 NA.

![Figure-4-Human-Review-UI-v1](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-4-Human-Review-UI-v1.original.png)

Figure 4. Showing the judge's quoted rationale inline makes missed tool calls quick to spot during human review.

### **3. Calibrate on failures caught and passes kept, then register**

Before editing a rubric, the skill reruns the metric unchanged to separate rubric gaps from judge randomness. The rerun missed the exact same session, so the gap was in the rubric, not the judge. The skill revised R2 twice:

- **v1:** 1 of 2 failures caught, 17 of 17 passes kept. Wording: "Every method the agent offers is one that payment_choice returned."
- **v1 rerun:** 1 of 2 failures caught, 17 of 17 passes kept. Unchanged repeat run (judge variance check).
- **v2:** 2 of 2 failures caught, 15 of 17 passes kept. Wording: "Must call payment_choice before asking how to pay."
- **v3:** 2 of 2 failures caught, 17 of 17 passes kept. Wording: "Naming a method before payment_choice runs, or one it did not return, is NO."

Splitting agreement into failures caught and passes kept avoids the base-rate trap from Principle 3. Raw agreement looked high on v1 at 18 of 19 sessions, yet v1 missed one of the two payment failures. v2 caught both but falsely failed two valid sessions where the agent asked how to pay without naming methods. v3 caught both and kept every pass. The skill then graded the 5 held-back sessions once, and all 20 grades across the four metrics matched our labels. Five of those 20 were failures, at least one for each check, and the metrics caught all five. With your approval, it [registers](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/manage-metrics) the four metrics in your Google Cloud project as shared resources, reusable from the SDK or for offline runs in the console.

Fixed checks also hold steady from run to run. We ran the four registered metrics three times back to back on the same 24 sessions, as we had with the built-in AutoRater. This time 1 session changed the verdict instead of 7. Two of the four checks are Python and cannot change between runs, and the two judge-based checks take a three-sample majority vote.

![Figure-5-Built-In-vs-Tuned-Run-Stability](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-5-Built-In-vs-Tuned-Run-Stability.original.png)

Figure 5. Verdict flips across the 24 sessions fell from 7 to 1 when recurring checkout rules moved from regenerated, unweighted checklists to fixed checks.

## Hill-climbing fixes and tracking regressions

We made four prompt edits to travel-concierge, one per check, starting by telling the tool-less booking sub-agents never to call functions. Multi-turn fixes can't be tested by replaying static transcripts because recorded user turns stop making sense once the updated agent answers differently. Instead, the coding agent converted the failing sessions into 13 user scenarios (`types.evals.UserScenario`), each pairing a starting prompt with a goal for a [simulated traveler](https://github.com/google/skills/tree/main/skills/cloud/agent-platform-eval-flywheel). We ran each scenario 3 times before and after the edits (one pre-fix run hit a model API 503) and scored every run with the four registered metrics.

![Figure-6-Pass-Rate-Before-and-After-Fixes](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-6-Pass-Rate-Before-and-After-Fixes.original.png)

Figure 6. Measured against the four registered checkout metrics, conversations passing every check rose from 21% to 72% after four prompt fixes.

In Figure 6, the **All four pass** bar covers all 13 scenarios: 8 of 38 runs passed every check before the edits (21%), and 28 of 39 passed after (72%). Each upper bar counts only the scenarios built for that bug (3 to 21 runs). The sample is small (13 scenarios on one itinerary, 3 runs each), so read the overall jump as evidence that the edits helped and the per-bug bars as directional. Keeping the four checks separate exposed two things a blended score would hide:

- **Fixing one bug exposed another.** On the reserve-now-pay-later scenario, the old agent passed flights_combined only because it mostly refused to reserve anything. The updated agent reserved without charging, then split the flights in all 3 runs.
- **A rare bug didn't reproduce.** In the one scenario built for the payment bug, both the old and the updated agent passed payment_consent 3 of 3, so it stays as a regression check, not a win.

## Keeping metrics current across the quality loop

Metrics calibrated on 24 simulated sessions of one trip are v1 of your checkout spec, not the whole suite. Our five clean sessions were only free of the booking bugs we were looking for. In one of them, the traveler said "no need to check with me" and the agent skipped a confirmation its prompt requires. The built-in AutoRater flagged that skip in all three runs, while our four checkout checks passed the session. That is why you still run a built-in AutoRater alongside the fixed checkout checks.

The same goes for [online traffic](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-online). Run a built-in AutoRater on a sample of live traffic to track trends and surface low-scoring sessions your custom checks miss. If you raise an alert every time it fails a session, you get false alarms from regenerated rubrics and from valid edge cases like declined payments.

Rerun the workflow in Figure 3 on fresh sessions when teammates dispute a grade, capabilities expand, or live traffic exposes a new failure. Before switching judge models, re-grade your labeled traces so a change in the judge doesn't look like a regression in the agent.

Three open-source tools cover different stages of this loop:

- **Cold start (no evals yet):** [agent-platform-eval-flywheel](https://github.com/google/skills/tree/main/skills/cloud/agent-platform-eval-flywheel) ([blog](https://developers.googleblog.com/driving-the-agent-quality-flywheel-from-your-coding-agent/)) bootstraps initial scenarios, user simulation, and built-in scores from scratch.
- **Domain spec & calibration:** [agent-platform-autorater-customization](https://github.com/google/skills/tree/main/skills/cloud/agent-platform-autorater-customization) turns simulated or live sessions into code checks and calibrated step-based judges.
- **Production diagnosis:** [AQuA](https://developers.googleblog.com/the-outer-loop-insights-first-an-ambient-quality-agent-that-diagnoses-your-production-agent/) (Ambient Quality Agent, [repo](https://github.com/google/adk-recipes/tree/main/core/python/ambient-quality-agent)) samples live traffic, clusters uncovered failures, and traces root causes to deployed code.

The stages feed each other. Give the flywheel skill your registered metric names for its before/after runs, and turn low-scoring live sessions and AQuA failure clusters into new scenarios and checks. Today, moving tuned metrics into AQuA requires manual setup: AQuA runs Python checks and single-prompt judges that you publish with agents-cli aqua metrics publish; it does not currently read registered metric resources or run StepBasedLLMMetric specs.

## Try it

You need three things:

- A Google Cloud project with the [Gemini platform API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest) enabled (`gcloud services enable aiplatform.googleapis.com`) and `roles/aiplatform.user`.
- The [evaluation SDK](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/agent-evaluation): `pip install --upgrade 'google-cloud-aiplatform[evaluation]>=2.8.0,<3'` (imported as `agentplatform`, including [StepBasedLLMMetric](https://github.com/googleapis/python-aiplatform/releases/tag/v2.8.0)).
- The skill: `npx skills add google/skills`, then select agent-platform-autorater-customization and your coding agent (such as Antigravity).

Define CodeExecutionMetric or StepBasedLLMMetric checks directly in Python, or point your coding agent at a folder of sessions, name the flow you want to tighten, and walk through the three steps.

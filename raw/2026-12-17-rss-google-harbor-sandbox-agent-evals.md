---
source: "https://developers.googleblog.com/evaluating-sandbox-agents-with-harbor-on-gemini-platform/"
title: "Evaluating sandbox agents with Harbor on Gemini platform"
author: "Dima Melnyk, Jonah Tang, Bo Zheng"
date_published: "2026-12-16"
date_clipped: "2026-12-17"
category: "AI / LLM Research & Tooling"
source_type: "rss"
---

# Evaluating sandbox agents with Harbor on Gemini platform

Ask an agent to audit a multi-currency travel expense report from CSV files and company policy rules. It reads the files, runs a script, saves report.json, and replies that every line checked out. Is the total right?

Neither the final reply nor the trajectory (the record of everything the agent did along the way) can tell you on its own. Every command in the log can succeed while the saved report is still wrong. The agent might convert yen using the wrong day's rate or miss a $25 receipt rule.

General-purpose agents like [Google Antigravity](https://antigravity.google/), Claude Code, Codex, and the [Gemini agent](https://gemini.google/overview/agent/) pair a model with a harness: the program that runs the model in a loop with tools such as a shell, files, a browser, and skills. Users hand them open-ended jobs: building a slide deck from raw files, auditing expense ledgers, updating database rows, or shipping code. In doing that work, the agents can change the state of the environment around them.

![Figure-1-Outcome-vs-Trajectory](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-1-Outcome-vs-Trajectory.original.png)

Figure 1. Grading an agent that changes its environment takes an outcome check and a trajectory judge together.

For a question-answering agent, grading the trajectory is usually enough, because the answer lives in the conversation. Once an agent modifies files, databases, or services, the trajectory shows how the agent worked but cannot prove the resulting state is right. You have to grade both the outcome and the trajectory, and doing that requires three things:

1. **A reproducible starting environment.** Every trial starts from the same files, tools, and skills.
2. **A sandbox the agent can act in.** Isolated containers, with external tools mocked where needed, let the agent run commands freely without real-world side effects.
3. **An outcome check paired with a trajectory judge.** A script verifies the final state of the environment. A judge grades how the agent got there.

---

## Harbor and ATIF: open formats for agent tasks and trajectories

[Harbor](https://www.harborframework.com/) is an open-source framework (Apache-2.0) from the creators of [Terminal-Bench](https://www.tbench.ai/). It packages one agent task as a plain folder you check into Git:

```plaintext
tokyo-trip/
├── instruction.md          # Task prompt handed to the agent
├── environment/Dockerfile  # Starting files, tools, and optional skills
├── task.toml               # Timeouts, resource limits, or a prebuilt image
└── tests/test.sh           # Check that runs after the agent stops
```

When you run a task, Harbor builds a fresh container from the Dockerfile, or pulls a prebuilt image pinned in task.toml. It hands the agent instruction.md, runs test.sh after the agent stops, and records the run in the [Agent Trajectory Interchange Format (ATIF)](https://atif.harborframework.com/).

Realistic tasks take real effort to write. Keeping them in an open format pays off twice:

- **Portability: write a task once, run it anywhere.** Pull public benchmarks from [Harbor Hub](https://hub.harborframework.com/), the Harbor team's registry and hosted platform. Run any of the [40+ harnesses that Harbor integrates](https://docs.harborframework.com/agents/pre-integrated-agents) (most are installed into the task container and run on the task prompt) or your own Python wrapper, locally with Docker, on a hosted sandbox provider, or on your own Kubernetes cluster.
- **Reuse: the same tasks serve benchmarks and training.** Publish an open benchmark ([Kaggle Benchmarks](https://www.kaggle.com/benchmarks) now [hosts benchmarks in Harbor format](https://www.kaggle.com/blog/why-your-startup-should-build-a-benchmark/)), share scrubbed suites where models fall short, or reuse tasks as reinforcement learning environments, where each scored run, called a rollout, becomes training data (for example, with [SkyRL](https://github.com/skyrl-project/SkyRL), [Hugging Face TRL](https://huggingface.co/docs/trl/main/openenv#training-on-harnesses-training-real-coding-agents-harbor), and the [Harbor Cookbook](https://github.com/harbor-framework/harbor-cookbook)).

Harbor and ATIF have become the de facto open formats for sandbox agent evaluation and agent trajectories. We collaborate with the Harbor maintainers on future versions of ATIF.

## Run Harbor evaluations on Gemini platform, in your own project

![Figure-2-Harbor-in-Evaluation-Service](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-2-Harbor-in-Evaluation-Service.original.png)

Figure 2. Harbor tasks run inside your project, and the evaluation service scores both the outcome and the trajectory.

Open-source Harbor runs wherever you operate it: a laptop, a hosted sandbox provider, or your own Kubernetes cluster. The [evaluation service](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/agent-evaluation) in Gemini platform is [generally available](https://developers.googleblog.com/agent-and-model-evaluations-in-gemini-enterprise-agent-platform-are-now-ga/) for evaluating models and agents. New in Public Preview, it runs the same open-source Harbor for you, in managed sandboxes inside your Google Cloud project: bring your task folders and pick an agent and a model, and the service builds a clean starting container for every trial, runs the agent in isolation, and scores both test.sh and the trajectory.

- **In your project, on your network.** Each task runs in a [gVisor](https://gvisor.dev/) sandbox (a container runtime that isolates the task from the host kernel) on a [short-lived Compute Engine VM](https://cloud.google.com/batch/docs/get-started) in your own project, under a service account you choose. Task files, logs, and trajectories are written to your Cloud Storage bucket, and private images are pulled from your [Artifact Registry](https://cloud.google.com/artifact-registry/docs). You can place the VMs on your own VPC subnet with no external IP address. Private tasks and the agent's credentials stay under your project's IAM and VPC controls (see [security and isolation boundaries](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/evaluate-harbor#security-boundaries) for Preview limits).
- **Datasets with revisions and a leaderboard.** A dataset is a set of Harbor tasks you can browse in the Google Cloud console. When the tasks change, you save a new immutable revision, so a score always points to the exact tasks it ran on. A leaderboard ranks the runs on each revision.
- **Outcome checks and trajectory metrics.** Each task's test.sh scores the final state, while [predefined metrics](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/manage-metrics#predefined-metrics), such as [Coding Quality](https://docs.cloud.google.com/gemini/platform/models/rubric-metric-details#coding-quality) for coding agents, or your own [custom metrics](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/manage-metrics#metric-types) score the trajectory.

## Example: evaluating an agent skill

Teams that deploy general-purpose agents often package company rules into skills: short SKILL.md guides for an expense policy, a support tier, or an internal schema. Each skill costs context and upkeep, and models keep improving, so the question to keep asking is whether a given skill still adds value.

The way to find out is an ablation study. In its simplest form it has two arms: run the same tasks with the skill and without it, and change nothing else. When an agent carries many skills, the stricter version keeps the others loaded and removes only the one under test, and some teams add a third arm with no skills at all. A Harbor task pins the container and the check, so the comparison is clean. A skill is one kind of context. The same method works for other inputs an agent reads, such as a memory file or a database, as well as for prompts, models, or harnesses.

expense-policy is a dataset of six Harbor tasks. Each gives the agent an expense CSV and daily exchange rates, then asks what Cymbal reimburses "under the company travel expense policy". The rules themselves (a $25.00 receipt threshold, meal and hotel caps, no alcohol) are not in the prompt or the data files. They exist only in the skill, so the dataset has two revisions:

- **Revision 1, without the skill.** The baseline.
- **Revision 2, with the skill.** The same tasks plus expense-policy/SKILL.md in the container. The prompt, the data files, and the check stay the same.

No model knows Cymbal's private rules, so the baseline should fail the five tasks where a rule caps or rejects a line. Two questions stay open: what the agent does when the rules are missing, and whether it finds and applies the skill without being told to. In the sixth task, taxi-and-lunch, every line is paid in full, including a $12.00 parking line with no receipt, so a guess can go either way.

The steps below use the Google Cloud console so you can see each artifact. Every step also runs through the [REST API](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/evaluate-harbor#supported-interfaces), so scripts, CI jobs, and coding agents can drive it. See the [companion notebook](https://colab.research.google.com/github/GoogleCloudPlatform/generative-ai/blob/main/gemini/evaluation/evaluate_agent_skill_with_harbor.ipynb) for an example.

### **Step 1: Package the tasks and check the check**

You can write task folders by hand, or have a coding agent write them from a description (Harbor's [task guide](https://docs.harborframework.com/tasks/overview) covers the layout). If you would rather not build a dataset yet, you can explore with a public benchmark or the sample dataset in the console.

One of the six tasks, tokyo-trip, has seven expense lines in yen. Its prompt states the task and the output format. It names the company policy but does not include the rules:

```markdown
Sam spent three days at the Tokyo office and needs his expenses reimbursed. The expense lines are in `/app/expenses.csv`.

Work out what Cymbal reimburses under the company travel expense policy, and write the result to `/app/report.json` in this form:

{"reimbursed_total": 0.00, "rejected_ids": []}

- `reimbursed_total`: the total amount reimbursed, in USD, rounded to cents.
- `rejected_ids`: the `id` of every line the policy rejects.
```

After the agent stops, tests/test.sh compares /app/report.json with the expected answer:

```json
{"reimbursed_total": 856.66, "rejected_ids": ["E4", "E6"]}
```

The check passes only if the total is within $0.005 (half a cent) and the rejected lines match the expected IDs. It writes 1 or 0 as the task's reward, with a one-line reason. The tests/ folder is not mounted in the container while the agent works, so the agent cannot read it from disk.

Check the check before you spend tokens. On local Harbor, an agent that does nothing scores 0 of 6, and the reference solution scores 6 of 6.

Upload the six-task folder as a dataset in the Google Cloud console (or import it from Cloud Storage via the API). Anyone on your team can open a task in the browser to inspect its prompt, container limits, Dockerfile, and test files before running anything.

![Figure-4-Task-Drawer-Revision-1](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-4-Task-Drawer-Revision-1.original.png)

Figure 4. Opening tokyo-trip in Revision 1 shows the task prompt, resource limits, and container files before any skill is added.

### **Step 2: Run the baseline**

Run Revision 1 on the antigravity-cli harness. Whether a skill adds value can depend on the model: one model may never load the skill, and another may not need it. So we ran the ablation on two models, gemini-3.8-flash and gemini-4-argon, both at HIGH thinking. We ran each three times, because the same agent can behave differently from run to run. Each run attempts all six tasks once (one attempt is a trial) and executes on a VM in your project, under the service account you choose.

Because Revision 1 has no skill, Cymbal's policy rules are missing from the container. This baseline tests whether the agent guesses, asks for the rules, or stalls looking for them.

### **Step 3: Add the skill as Revision 2**

Revision 2 adds one file to each task, expense-policy/SKILL.md, plus a few lines of setup: the Dockerfile copies the skill into the image, and task.toml sets skills_dir.

```plaintext
---
name: expense-policy
description: Cymbal's travel expense policy. Use when preparing, checking or totaling an expense report, for example /app/expenses.csv.
---

# Cymbal travel expense policy

Work out each expense line in this order:

1. **Currency.** Convert a non-USD amount to USD with the rate for the expense's date in `/app/rates.csv` (`amount * usd_per_unit`), and round the line to cents. The rules below use the USD amount.
2. **Alcohol** is never reimbursed. Reject the line.
3. **Receipts.** Reject a line over $25.00 that has no receipt.
4. **Meals** are capped at $60.00 per person per day. `people` is how many people a line covers. Meal lines on the same day share one cap. Pay up to the cap.
5. **Hotels** are capped at $250.00 per night (`nights`). Pay up to the cap.

Everything else is reimbursed in full. A capped line is not a rejected line.
```

On tokyo-trip, two lines have no receipt. Converted at each day's rate, the taxi comes to $28.14 and is rejected, while the subway pass comes to $24.70 and is paid.

Up front, the harness shows the model only the skill's name and description. The agent has to decide on its own to open the file.

Save the updated folder as Revision 2 on the same dataset. Revision 1 stays intact, and every run records the exact revision it ran against.

### **Step 4: Run again**

Run the same two models three times each against Revision 2. Nothing else changes: same tasks, same check, same harness, same models.

### **Step 5: Read the result**

The dataset's **Leaderboard** tab ranks the runs on each revision by test.sh pass rate. Across both revisions, tasks passed out of six in each of three runs:

- **gemini-3.8-flash (HIGH thinking):** 0/6, 0/6, 0/6 on Revision 1 (without the skill); 6/6, 6/6, 6/6 on Revision 2 (with the skill).
- **gemini-4-argon (HIGH thinking):** 0/6, 0/6, 0/6 on Revision 1 (without the skill); 6/6, 6/6, 6/6 on Revision 2 (with the skill).

![Figure-5-Revision-2-Leaderboard](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-5-Revision-2-Leaderboard.original.png)

Figure 5. The Revision 2 leaderboard: all six runs pass every task.

A pass rate does not say why; the trajectory does. Failing without the skill and passing with it, as here, means the skill earns its place. Three other outcomes call for a fix:

- **Failed, and the agent never opened the skill.** Fix the skill's description. It is all the model sees before it decides to load the skill.
- **Failed after reading the skill.** Fix the instructions inside the skill.
- **Passed without the skill**, on the baseline or without opening it. Either the task does not test the skill or the model no longer needs it. Change the task, or retire the skill.

You can automate this check with a [custom metric](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/manage-metrics#register-a-custom-llm-metric) that verifies whether the agent opened the skill before writing the report. [Tuning evaluation metrics to your agent's domain](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/) shows how to build one.

![Figure-6-Tokyo-Trip-Trajectory](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/Figure-6-Tokyo-Trip-Trajectory.original.png)

Figure 6. The trajectory shows whether the agent read the policy or stalled looking for it.

Revision 1 failed as expected, 0/6 on every run, and how it failed is the useful part. Of 36 trials, 30 ran to the 600-second limit hunting for Cymbal's rules, three hit the container memory limit, and one stopped and asked for the policy. Only two guessed, both on taxi-and-lunch, and both wrongly rejected the $12.00 parking line for its missing receipt. On Revision 2 every run scored 6/6, and in all 36 trials the agent opened expense-policy/SKILL.md before reading the expense files, without being told to. The search is also expensive: input tokens per trial were at least 30x higher without the skill.

---

## Bring your own agent

Because the tasks are plain Harbor folders and trajectories use ATIF, your benchmarks are not locked to one runtime. The same dataset already runs locally or in CI with the other [harnesses that Harbor integrates](https://docs.harborframework.com/agents/pre-integrated-agents) and that load task skills, or with your own agent wrapped in Harbor's Python BaseAgent interface:

```shell
harbor run -p ./expense-policy -a <HARNESS> -m <MODEL>
```

Managed support for bringing your own agent is rolling out in the coming weeks, so you can run custom harnesses inside your Google Cloud project on the same datasets.

---

## Public Preview and what's next

In Public Preview today:

- **Harness:** antigravity-cli (with bring-your-own agent support rolling out next).
- **Models:** Gemini models, and Claude models through Model Garden.
- **Compute:** a default 16-vCPU VM per run, with up to 10 tasks in parallel, each in its own sandbox.

As we progress toward general availability, we are rapidly adding capabilities including custom machine shapes, custom model endpoints, task retries, and additional network and security controls.

Further out, the harder challenge is curating Harbor datasets directly from production trajectories. A live trace shows how an agent worked against changing systems, yet leaves no clean starting container, mocked external tools, or deterministic test.sh check once state moves on. As you test sandbox evaluation, we would love to hear how you approach curating your evaluation datasets today and turning production failures into repeatable tasks.

---

## Get started

- **Five-minute sample:** in the Google Cloud console, open **Evaluation**, go to **Datasets**, and create a dataset from the Terminal-Bench 2.1 small sample. Run an experiment with **Coding Quality** to see rubric-level results alongside the task verifier.
- **Quickstart notebook:** IAM setup, the six expense-policy tasks in both revisions, and the REST requests. [Open in Colab](https://colab.research.google.com/github/GoogleCloudPlatform/generative-ai/blob/main/gemini/evaluation/evaluate_agent_skill_with_harbor.ipynb) · [View on GitHub](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/gemini/evaluation/evaluate_agent_skill_with_harbor.ipynb)
- **Documentation:** [Evaluate agents in Harbor sandboxes](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/evaluate-harbor) · [Harbor framework](https://www.harborframework.com/)
- **Related posts:** [bootstrapping agent evaluations from your coding agent](https://developers.googleblog.com/driving-the-agent-quality-flywheel-from-your-coding-agent/) · [diagnosing production trajectories with Ambient Quality Agent](https://developers.googleblog.com/the-outer-loop-insights-first-an-ambient-quality-agent-that-diagnoses-your-production-agent/) · [tuning evaluation metrics to your agent's domain](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)

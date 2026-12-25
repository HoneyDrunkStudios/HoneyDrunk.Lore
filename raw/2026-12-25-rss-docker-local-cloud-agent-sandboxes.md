---
source: "https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/"
title: "Docker Sandboxes, Local vs. Cloud: Where Each Agent Task Should Run"
author: "Jin Kim"
date_published: "2026-12-21"
date_clipped: "2026-12-25"
category: "Security & Ethical Hacking"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling"]
---

# Docker Sandboxes, Local vs. Cloud: Where Each Agent Task Should Run

Developers don’t work on just one surface. Their sandboxing options shouldn’t either.

Developers are increasingly on both surfaces, riffing with agents locally and sending long-running background jobs to the cloud. That’s why [Docker Sandboxes](https://www.docker.com/products/docker-sandboxes/) runs the same microVM in both places. Here’s how we split them and how you can split work across surfaces.

**KEY TAKEAWAYS**

- Inner-loop agent work (riffing with an agent, reviewing every diff) runs best on your laptop; delegated outer-loop work runs best in the cloud.
- Local sandboxes make it easy to work with local models and all your context. Cloud sandboxes run up to 24 hours and **run on many machines at once**.
- sbx move copies a sandbox between laptop and cloud. It becomes easy to move between surfaces with one command, with the same CLI, and the same isolation.

## Cloud or local sandboxing: which should you use?

Developers split their work into two loops. The inner loop is the fast cycle of editing code, running it, and checking the result. The outer loop is everything after you push that code: CI, code review, and the merge. Agent work often splits along the same line.

Inner-loop agent work is a lot of riffing and conversing. You and the agent trade small changes, you read every diff, and you push back when something looks wrong. For example, when developing a game, the inner-loop work is about riffing with an agent on the concept, making gameplay changes, and adding new elements. Here, the value comes from how fast that exchange is, so the agent needs to sit close to you and to the code you’re working on.

Outer-loop agent work is delegation. You give an agent a task, step away, and let the agent provide an output. Often, you’re trying to get a finished output from a long background task without needing to monitor it for hours. In our gaming example, this might be a five-hour background job tasked with improving the quality of the game’s graphics by giving an agent a reference image and letting it iterate repeatedly to get closer to the reference bar. Here, the speed of the exchange matters much less than how long the agent can keep working and how many copies of it can run at once.

That gives you a simple rule of thumb. If you’re working with the agent, run it locally. If you’re handing work off, run it in the cloud.

### When to run Docker Sandboxes locally

The cloud gets mindshare in agent infrastructure, but a lot of agent work is still interactive, and interactive work runs best where you already are. Your laptop has what an agent needs when you’re pairing with it: the code open in your editor, the app you’re running, and your models. Local sandboxes are also free, so there’s no meter running while you riff and ideate.

**Pairing on the code in front of you.** The tightest feedback loop is on the machine you’re already using. When you mount your project folder into the sandbox, the agent works on the same files your editor has open, and you can check each change in your running app right away.

**Local models.** Docker Sandboxes allows you to [work with local models easily](https://docs.docker.com/ai/sandboxes/configuration/models/). To point an agent at a model running on your own machine, use `--model`.

**The strictest outbound network rules.** Local network policy can filter by HTTP method and path, so you can, for example, let an agent read from an API without letting it write to it. Cloud policy works at the network level only for now, so keep a task local when it needs rules that fine-grained.

### When to use Docker Sandboxes in the cloud

The teams furthest along with background agents mostly didn’t start with feature work. According to [Ona’s summary of their published accounts](https://ona.com/guides/background-agents), Stripe and Spotify started with migrations and flaky-test fixes, and Ramp’s agents patched about 100 vulnerabilities in a single week. What those jobs share is a tight scope and a clear pass or fail signal, so an agent can work on them for hours without a person checking every step. That’s the kind of work Cloud Sandboxes from Docker are built for.

**Long-running tasks.** Some jobs take hours: a dependency upgrade across every service, or a test suite you want to run until it’s green. Start the task before you log off and let it keep going. A cloud session runs for up to 24 hours and doesn’t stop when your laptop sleeps.

**Many tasks at once.** Sometimes you want the same patch across 30 repos, or the same task tried three ways so you can keep the best diff. In the cloud, each attempt gets its own microVM, secrets, and network policy, and none of them compete with your laptop for CPU.

**Evals (agent benchmarks).** **Each run needs** a clean environment for every task, and it needs many of them at once. We’ve tested this with Harbor, the open-source eval framework: it can [run each eval task in its own Docker Sandbox](https://www.docker.com/blog/harbor-docker-sandboxes-run-safe-reproducible-agent-evals/), and we’ve run 64 concurrent tasks on Cloud Sandboxes.

## Same boundary, different machine

Whichever you pick, the isolation is the same. Local and cloud sandboxes both run a dedicated microVM with its own kernel and a private Docker daemon. What changes is what that VM can reach, how long it lives, and what it costs. The full comparison is in the [docs](https://docs.docker.com/ai/sandboxes/cloud/local-vs-cloud/).

|  | Local Sandboxes | Cloud sandboxes |
| --- | --- | --- |
| Start | `sbx run claude` | `sbx --cloud run claude` |
| Workspace | Host folders or a private clone | Clone or copy files in. No host paths |
| Ports | Bound to your machine | Public HTTPS URL |
| Lifetime | Persists until you remove it | 1 hour by default, up to 24 |
| Cost | Free | Per second, from 0.07 an hour |

## Move a sandbox from local to cloud in one command

Most tasks don’t stay in one loop. A task often starts as a conversation, and once you and the agent agree on the approach, it turns into work you’d rather hand off. Other times, a cloud run hits a problem you want to look at up close. When local and cloud are separate environments, crossing between them means rebuilding the setup on the other side and hoping it behaves the same way.

Docker Sandboxes removes that step. **Our hypervisor runs** natively on macOS, Windows, and Linux, and the same microVM runs on **Docker’s cloud machines**. As far as we know, no other agent sandbox runs one isolation model on your laptop and in the cloud. So you don’t have to decide where a task lives before you start it. When the answer changes, you move the sandbox with one command:

```
$ sbx move my-sandbox --to cloud
```

`sbx move` copies the sandbox’s filesystem and creates a new sandbox on the other side. It works in both directions, and the source stays in place until you remove it.

Here’s what that looks like in practice.

Scope it locally, finish it in the cloud. Spend 20 minutes with an agent on your laptop working out a dependency upgrade on one service. Once the approach works, move the sandbox to the cloud, have the agent apply it to the rest, and close your laptop. The pull request is waiting in the morning.

Keep a long session going after you leave. You’re an hour into a session and the test suite needs a few more passes. Instead of keeping your laptop open on the train, move the sandbox, restart the agent in the cloud, and let it keep working on the same files for up to 24 hours.

Bring a cloud run back to debug it. A cloud run gets stuck on something you need to see up close, like a bug that only shows up in your running app or a test that needs your GPU. Move the sandbox back to your laptop and work through it with the agent, starting from the files the cloud run left behind.

The move copies files, not everything about the sandbox. Three things stay behind, and it helps to know them before your first hand-off.

**Host mounts.** Only what lives inside the sandbox moves, so a folder mounted from your laptop stays on your laptop. If you plan to hand off, start in **a sandbox with no host folder attached** (`sbx create` without a workspace path) and clone the repo inside it, or push your branch first.

**Running processes.** The move copies the filesystem, not memory, so anything running in the sandbox stops. Restart the agent on the other side.

**Secrets and network policy.** Local and cloud keep their own stores, so a credential you approved on your laptop doesn’t quietly appear on a cloud machine. Set up secrets and network policy at the destination before the agent needs them.

## Why we didn’t pick just one side

We could have built a cloud sandbox and told you to leave the laptop behind. We didn’t, because the laptop isn’t going away. You’ll pair with agents locally and delegate to the cloud, often on the same day and sometimes on the same task.

So we built one sandbox for both places. That way, where an agent runs comes down to the work, not to which environment is safer.

How much you can trust an agent shouldn’t depend on which machine it landed on.

## Get started with Docker Sandboxes

The easiest way to see where your own work falls is to try both. Start on your laptop, where sandboxes are free and don’t need Docker Desktop:

```
# macOS
$ brew install docker/tap/sbx

# Windows
$ winget install Docker.sbx

$ sbx login
$ sbx run claude ~/my-project
```

When you’re ready to hand work off, use Cloud sandboxes with Docker. Compute is metered by the second, a paused sandbox costs nothing, and you bring your own model key. For a limited time, new accounts get [$250 in Cloud Sandboxes credit](https://www.docker.com/c/sbx-promo/).

```
$ sbx --cloud run claude
```

Kits are ready for Claude Code, Codex, Copilot, OpenCode, and more, so you can start with the agent you already use.

Pair on your laptop. Delegate to the cloud. Same boundary either way.

## Frequently asked questions

### Cloud sandbox or local sandbox for AI agents: which should I choose?

Run the agent locally when you’re pairing with it, when it needs your GPU, USB, or local models, or when you want the **strictest outbound network rules**. Run it in the cloud for delegated work: **long-running tasks, the same task across many repos**, and evals. Docker Sandboxes runs the same microVM in both places, so you can start local and move the sandbox later.

### How long can a cloud sandbox run, and what does it cost?

A Docker Cloud Sandbox runs for one hour by default and up to 24 hours. Compute is metered by the second, a paused sandbox costs nothing, and pricing starts at $0.07 an hour. Cloud Sandboxes need sbx 0.45.1 or later and sbx flex or sbx+ plans.

### What moves with `sbx move`, and what doesn’t?

`sbx move` copies the sandbox filesystem and creates a new sandbox on the other side, in either direction. Host mounts, running processes, and secrets and network policy don’t come along. Start in **a sandbox with no host folder attached** if you plan to hand off, restart the agent at the destination, and set up secrets there.

### Is a cloud sandbox as isolated as a local one?

Both run a dedicated microVM with its own kernel and a private Docker daemon, so the isolation boundary is identical. What differs is reach: a local sandbox can mount host folders and use host hardware, and a cloud sandbox exposes ports on a public HTTPS URL and has no path to your machine.

---
source: "https://snyk.io/blog/building-snyk-software-factory-ai-agents/"
title: "What Building the Snyk Software Factory Taught Us"
author: "Manoj Nair"
date_published: "2026-12-16"
date_clipped: "2026-12-20"
category: "DevOps & CI/CD"
source_type: "web"
additional_categories: ["Developer Tooling & AI Coding", "AI / LLM Research & Tooling"]
discovered_via: "https://tldr.tech/dev/2026-12-17"
---

# What Building the Snyk Software Factory Taught Us

In early December, [the NSA advised an immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), warning that "adversaries are already collecting encrypted information to decrypt once the capabilities become available."

Within hours, a Snyk Code rule to detect quantum-vulnerable cryptography was merged. By the next morning it was live in 21 languages, across the IDE, CLI, pull requests and source control integrations. It was built and tested using Forge, the agent-powered system we now use to build software.

The same week, Snyk API & Web shipped a finding for TLS servers that don't negotiate post-quantum key exchange. Another team prototyped an agentic toolkit for building a cryptographic bill of materials the same day the advisory landed, and Snyk Labs open-sourced it.

That speed came from changing how Snyk builds software. Every CISO I met this year asked how to let developers and their agents move as fast as they want without losing control of what ships. We were building that answer, and the only credible way to deliver it was to change how we build faster than our customers were changing how they build.

This is how transforming our own R&D helped turn Evo from a vision into a platform, and what we haven't finished.

## **Building for the agent era**

Our work on securing agents started in 2025 with a small research team I led, including researchers who joined us from Invariant Labs, an ETH Zurich spinout. They found some of the first attack surfaces agents create. In toxic flows, an agent connected to MCP servers is steered by what it reads into leaking data. In toxic skills, 36.82% of the 3,984 agent skills we scanned carried a security flaw, and 76 contained malicious payloads.

That work became [Evo by Snyk](https://snyk.io/evo/), and it gave us the principle we still build on: the generator cannot be the validator. Code an agent writes needs a check from something other than that agent. Evo was the vision and delivering it meant building our own software the way our customers now build theirs, and quickly, so we understood the problems we were solving.

Bringing our research and incubation work together with the rest of the platform in May was the first step. The harder one is changing how the teams work. Jana Werner and Phil Le-Brun describe that shift in [Harvard Business Review](https://hbr.org/2025/11/become-an-octopus-organization) as moving from a Tin Man organization, built for predictability and top-down planning, to an octopus, where intelligence sits with the people closest to the work. For us, that means people and their agents.

To make that shift, I spent a lot of my time thinking through and setting the strategy: what we were trying to achieve, what mattered most and what we would stop doing. We wrote it down as an operating system for R&D, which includes a two-way leadership contract and a ranked list of what gives way when work collides. It is written for every Snyker and for their agents, so an engineer's agent can query it directly. The first line of the contract is "Everyone Builds."

## **Context and focus before speed**

Our engineers had coding agents, but an agent pointed at a repository only knows what the repository tells it. That was the gap. In August, fewer than half of our active repositories had an AGENTS.md file describing how the code is built, tested and organized. We made this a top priority and by September, more than 95% did, across R&D.

One team had already shown what was possible. It moved its product onto a new data model in an eight-week sprint, with nearly all of the code written by agents. Not every team could work that way overnight, or should, but it gave the rest of us a working example.

We also had to decide what not to speed up. Agents amplify whatever you point them at. In July we published our deprioritization list. Some of it was work with real momentum behind it, but it didn't fit our strategic direction or the value we wanted to deliver to customers. The dead weight went too. One team deleted 80,000 lines of dead code, about 12% of its codebase, along with 64 stale feature flags.

Agents can help a team do more. Deciding what is worth doing is still a leadership job.

## **The system around the agent**

Once agent use took off, individual tools weren't enough. We built shared infrastructure to move fast and verify the result: sandboxes where agents run autonomously with no access to credentials, test environments that come up in about a minute, and a shared map of how our services connect. Forge, our always-on software factory, brings them together. An engineer describes a change in plain text, and agents return a merge-ready pull request with evidence for a human to review.

As agents took on more of the building, the productivity gains started to show up in everyday work. Agent reviews covered 1,600 pull requests across 150 repositories in four days. One review agent suggested an optimization the team didn't know existed, cutting a production index migration on a 2-million-row table from more than 30 minutes to 105 seconds. Agents got the 1.2-million-line engine behind one of our flagship products, building and passing its tests on Mac in seven hours, on a codebase that had only ever run on Linux. Another team finished a migration that had stalled for a year: 3,000 files across seven repositories.

For the same group of engineers, merged pull requests per person per working day more than doubled, from 0.44 in May to 0.94 in September. Between June and September, the share of our AI work run by agents on their own grew from 1.9% to 37.8%, and by October 56% of merged pull requests carried an AI-signed commit.

Our own trend line only tells us we changed. An outside benchmark tells us how that compares. DX, the developer productivity platform Atlassian acquired last year, benchmarks engineering organizations across the industry. Against that benchmark, our median merged pull requests per engineer per week rose 148% between Q4 2025 and Q3 2026. The benchmark rose 75.5%. Our rate of improvement was roughly twice the benchmark's.

## **How the platform changed**

A little over a year ago, Evo was a vision. In 2026 it became four shipped capabilities: AI-SPM to govern AI applications, Agentic Development Security to govern what agents pull in, do and generate, Continuous Offensive Security to prove what an attacker could actually exploit, and five Agentic AppSec agents. In November, Forrester named Snyk a Leader in The Forrester Wave™: Agentic Development Security Tools, Q4 2026, with the highest score in the Strategy category.

Across the whole platform, we shipped more than 140 releases in 2026, including the four Evo launches, and more than 63 features reached general availability.Changing how we build is what made that possible, and it shows up in the product in two ways.

The first is speed. The post-quantum rule reached customers the morning after the guidance came out, built using Forge within a day. The same speed is widening our coverage. Snyk Open Source shipped five new ecosystems to preview in a single development cycle, and now adds support for a new language in weeks instead of months.

The second is building on our security intelligence to get better results than an agent can alone. Evo's Remediation Agent works from more than a decade of Snyk's security intelligence, and it produces a mergeable fix 90% of the time, against 59.6% for an LLM on its own. Every mergeable fix is one less ticket in a developer's backlog.

## **What we learned**

While agents made us faster, they also showed us everywhere the system around them wasn't ready yet.

- **Agent-written code needs a check from something other than the agent.** Our own data said what we tell customers. Pull requests with an AI-signed commit failed our open source dependency check more often than the rest, 2.7% of the time against 1.7%. With that check in the loop, CI volume rose about sixfold while the first-time pass rate held near 94%, reverts fell from 1.5 to 0.4 per 100 merged pull requests, and AI-signed pull requests had the same 30-day revert rate as the rest.
- **Use the factory before it's ready.** We pushed every team onto Forge while it still had gaps, and plenty of engineers preferred their own local setups. That was the point. Every place it broke told us what to harden next, and Forge learns from each failure.
- **Speed moves the bottleneck.** Once teams were building on Forge, agents produced pull requests faster than people could review them. Review capacity, not build capacity, became the constraint, which is why automated review is where we're investing next.
- **Our own transformation feeds our product.** What we learn building this way goes straight back into what we build for customers.

We are not a finished octopus. Some arms are further along than others, and each one is still sensing where it's stuck and adapting. We're still building, still changing how we work, and still learning from it, and the platform gets better each time. Agents do the work. Something independent proves it holds. Humans own the bar. If you're running the same transformation, tell us where your bottleneck moved first.

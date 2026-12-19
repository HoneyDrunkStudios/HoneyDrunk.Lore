---
source: "https://blog.n8n.io/new-in-n8n-agents-guardrails/"
title: "New in n8n Agents: Guardrails"
author: "Paul Gordon, n8n"
date_published: "2026-12-18"
date_clipped: "2026-12-19"
category: "Workflow Automation"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling", "Security & Ethical Hacking"]
---

# New in n8n Agents: Guardrails

Every agent prompt has had a line like this somewhere: “Never share customer email addresses.” “Don’t make refunds over $100.” “Stay on topic.”

Most of the time, the model listens. But “most of the time” isn’t good enough once an agent is updating your CRM, messaging customers or calling a payment API. Instructions in a prompt are requests. When something goes wrong, you need rules.

That’s what guardrails are. They’re rules you attach to an n8n agent that check what it sends and receives, and decide what happens when a rule is broken, without relying on the model to remember.

## What’s in the Guardrails section

**Ready-made checks.** Start with the ones most teams need: blocked keywords, personal data (PII), secret keys like API tokens, URLs outside an allowlist, jailbreak attempts, content that isn’t safe for work, and requests that drift off the topics you define.

**Your own checks, as workflows.** If a default doesn’t fit, build the check as an n8n workflow. The agent sends the message to your workflow, your logic decides, and the workflow responds. If the check fails or times out, the agent stops the call instead of letting it through.

**A response for every rule.** For each guardrail, choose what happens: block the request, redact the match and carry on, or send it for review.

**Approvals where people already work.** Reviews can go to a person or channel in Slack or Microsoft Teams, or to an approval workflow that auto-approves the clear cases and asks a person about the rest. Tools can also require approval on their own.

**Budgets.** A session budget stops an agent that’s spending too much in one conversation; a monthly budget flags it for review. Model-based guardrail checks count toward the budget too.

## Set up your first guardrail

1. Open your agent and go to the **Guardrails** section.
2. Click **Add guardrail** and pick what to check.
3. Configure it: for example the keywords to block or the allowed domains.
4. Choose the response: block, redact or send to review.
5. Choose what it checks (messages from the user, the agent’s replies, messages to tools, results from tools) and which tools to run on. By default, a guardrail checks everything, so you start safe and loosen it if you need to.

By default n8n Agents have no guardrails until you add one, so nothing changes for existing agents.

## A quick example

Say you’ve built an HR helper agent that answers questions and can update records in your HR system. You could add three guardrails:

- **PII detection** on messages to tools, set to redact, so personal details don’t get passed to tools that don’t need them.
- **Topical alignment** on user messages, set to block, so the agent sticks to HR questions.
- An **approval** on the “update record” tool, routed to the HR team’s Slack channel.

When someone asks the agent to change a salary, the request lands in Slack. Someone from HR approves or rejects it there, and the agent carries on accordingly. Afterwards, the agent session shows exactly which guardrail ran and what it did.

## Good to know

- **They aren’t a guarantee.** Pattern checks like keywords and secret keys are predictable. Checks that use a model, like jailbreak and NSFW detection, depend on the model and won’t catch everything.
- **They add a little cost and time.** Model-based and workflow checks run on every covered message.

## Get started

Guardrails are available for n8n Agents from n8n 3.7.

Pick an agent you’d like to put in front of more people. Add one guardrail for personal data and one for the topic it should stick to, then try to break them in the test chat. Open the session afterwards to see what happened.

[Read about guardrails and approvals in the docs](https://docs.n8n.io/build/build-and-manage-agents/guardrails-and-approvals) and tell us which rules you need in [the community forum thread](https://community.n8n.io/t/guardrails-for-n8n-agents-block-redact-or-approve-what-your-agent-does/337883). It's the first of a few updates on running agents safely in production.

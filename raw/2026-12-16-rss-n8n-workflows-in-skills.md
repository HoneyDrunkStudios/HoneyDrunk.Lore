---
source: "https://blog.n8n.io/workflows-in-your-skills/"
title: "Workflows in your skills"
author: "Liam Hampton"
date_published: "2026-12-15"
date_clipped: "2026-12-16"
category: "Workflow Automation"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling"]
---

# Workflows in your skills

If you've ever given an agent a skill, you'll know how this goes. The skill says "always look the order up before you reply", and most of the time the agent does exactly that. Then in true agent fashion, one day it decides it already knows the answer and tells a customer their parcel is out for delivery when actually, it is still sat in a warehouse.

That's because a skill is just instructions, and an agent will follow instructions most of the time but not every time. This can be costly as it burns tokens reasoning its way through the same steps on every run. A way around this has been to run scripts attached to those skills, but scripts are hard to read, hard to edit, and they need a sandbox to run safely. Added to that, n8n doesn't run scripts from skills anyway.

Workflows in skills help to fix that issue, and it's now rolling out in preview in n8n.

> ⚠️ **Preview feature.** Workflows in skills is part of agentic context management in n8n, which is in preview. Things may change between releases, so try it out, but avoid relying on it in production for now.

## What are workflows in skills?

You now have the ability to chose specific workflows that a skill uses reliably every time. While you're writing the skill's instructions, type `@`, pick a workflow from the list and it drops in as a chip right where you describe that step. When an agent picks up the skill, every workflow mentioned in it comes along as an accessible tool, just as if you'd attached the workflow to the agent yourself.

The skill tells the agent when to check an order, the workflow does the lookup, where the workflow handles the part that has to be correct every single time. I like to think of it as the instructions living in the skill and the exact steps living in a workflow.

![Diagram showing the agent/assistant/mcp reading the skill and calls the workflow to look up the order.](https://storage.ghost.io/c/0d/78/0d78b34c-0c5f-4975-900e-61d00ccb1c2d/content/images/2026/12/Workflows-in-skills2x-1.png)![Selecting “Lucky code” workflow from within a skill in the n8n portal.](https://storage.ghost.io/c/0d/78/0d78b34c-0c5f-4975-900e-61d00ccb1c2d/content/images/2026/12/workflows-in-skills-at-mention-editor.png)

## Why use a workflow as part of your skill?

In a skill, scripts and workflows are there for the same reason. They let your agent carry out a specific task the same way every time, rather than working it out from a paragraph of text. A workflow just gives you a lot more on top of that.

- **Reuse it across skills.** With scripts, you often end up copying the same code into differnt skills and fixing it in multiple places when it needs to change. A workflow lives in your project, so several skills can point to the same one, and any update you make is seen through them all.
- **It does the same thing every time.** Give it the same input and you'll get the same result back, no matter how the model is behaving on that day.
- **Token efficient.** The work happens in the workflow, so the model isn't burning tokens reasoning its way through each step.
- **You can see what happened.** Every run shows up in the workflow's executions (as long as the workflow saves them), so you can see how long it took and where it failed. In n8n agents, you'll also see the call in the session trace.
- **Your credentials stay where they are.** The workflow uses the credentials set on the workflow, so nothing sensitive ends up in the skill and the model doesn’t see it.

## What this means in n8n

In my last post I talked about [Skill Sync](https://blog.n8n.io/skill-sync-in-n8n/), which keeps the skills in your Skills Hub in line with GitHub. Workflows in skills is the next piece, where the skill says what needs doing and a workflow you already trust goes and does it.

- **It works wherever skills work.** You can use it with n8n agents, n8n Assistant and MCP clients connected to the n8n MCP server, as long as the client supports the skills extension for MCP (which is still in beta).
- **It's for project skills only.** Workflows belong to a project, so only skills scoped to a team or personal project can mention them. If your skill is global, you'll need to change its scope from the skill's options menu first.
- **Each of these calls the workflow a little differently.**
  - In **n8n agents**, the workflow has to start with a **When Executed by Another Workflow** trigger and live in the same project as the agent. If you want to publish the agent, you'll need to publish the workflow too.
  - **n8n Assistant** runs it with the execute workflow tool it already has, which works with more trigger types.
  - For **MCP clients**, the workflow needs **Available in MCP** turned on.
- **n8n will tell you when something's off.** If a workflow doesn't show up in the list or can't run from where you're using the skill, you'll get a note explaining why rather than it quietly disappearing.

## A few things to note

- **Where can I use it?** n8n Cloud Starter and Pro, plus self-hosted Community, Registered Community and Business, but not Enterprise just yet.
- **It's in preview.** Things can change and break, so don't rely on this for production use.. yet! It's rolling out gradually too, so you might not see it on every instance straight away. On self-hosted, you can turn it on with the `152_workflows_in_skills` feature flag in `N8N_FEATURE_FLAG_OVERRIDES` and a restart.
- **Which credentials does the workflow use?** It runs with whatever credentials are set on the workflow, no matter who or what calls it.
- **Can I see who called the workflow?** In n8n agents you can, through the session trace. From inside the workflow itself you can't right now.
- **Can a skill mention a workflow from another project?** Not yet. For now the skill, the workflow and the agent all need to live in the same project.

## What's to come?

Workflows in skills is a big step towards skills you can actually rely on. You write your outline in the skill, hand the steps that have to be 100% accurate over to a workflow and, if you're using Skill Sync, keep GitHub as the source of truth. There's plenty more on the way too.

- **First-class custom MCP servers,** so you can bundle skills, workflows and agents into one server and share it with agents outside n8n.
- **Sharing skills on the Skills Hub,** with Skill Sync keeping them up to date.

**Workflows in skills is available in n8n version 3.5.0+.**

Give it a go and let us know what you think (or what breaks) on the [community forum](https://go.n8n.io/workflows-in-skills-feedback) or get in contact with me on LinkedIn and send over the feedback!

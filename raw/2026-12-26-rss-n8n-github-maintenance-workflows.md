---
source: "https://blog.n8n.io/how-to-maintain-an-open-source-github-project-with-n8n/"
title: "How to Maintain an Open Source GitHub Project with n8n"
author: "Oli Morris"
date_published: "2026-12-18"
date_clipped: "2026-12-26"
category: "Workflow Automation"
source_type: "rss"
additional_categories: ["DevOps & CI/CD"]
---

# How to Maintain an Open Source GitHub Project with n8n

Maintaining an open source project today means reviewing far more pull requests than issues, which means reviewing far more code. When I launched [CodeCompanion.nvim](https://github.com/olimorris/codecompanion.nvim), a [Neovim](https://neovim.io) plugin for coding with LLMs and agents, issues outnumbered PRs. Now people point their coding agent at a problem and open a pull request instead.

I started using [n8n](https://n8n.io/integrations/github/) to cope with my [GitHub repos before I joined the company](https://blog.olimorris.com/2025/10/04/using-agents-in-n8n-to-automate-your-github-repo/), and my workflows now save me many days a year. The two workflows I rely on most right now are:

- An [n8n agent](https://blog.n8n.io/introducing-n8n-agents/) that reads each new pull request and politely closes the ones your project doesn't accept.
- A weekly snapshot of the traffic data which GitHub deletes after 14 days.

You’ll notice I said “*rely on most right now*”. What you need depends on where your project is, and CodeCompanion is past its hype stage, with regular contributors and little discussion traffic.

To follow along, you’ll need n8n 3.0.0 or later and access to n8n Agents, which are in preview.

![CodeCompanion.nvim GitHub stars, climbing steeply for two years, then levelling off near 7,000.](https://storage.ghost.io/c/0d/78/0d78b34c-0c5f-4975-900e-61d00ccb1c2d/content/images/2026/12/codecompanion-star-history.webp)

CodeCompanion's star history: two years of steep growth, then a plateau.

## Workflow 1: Triage pull requests against your project's rules

Every project has PRs it won't accept. For CodeCompanion, that's new adapters, which connect the plugin to an LLM or agent. They're easy to write and share, and I don't want the core repo to turn into a library. It’s not always clear whether a PR adds a *new* adapter or *refactors* an existing one, so I let an n8n agent make that call for me.

It can get much worse. In February 2024, a YouTube Git tutorial used the [Express.js](https://github.com/expressjs/express) repo as its practice project. The authors told their students to open a PR that updates the `README.md` file, and the project received hundreds of PRs as a result (check the [closed PRs](https://github.com/expressjs/express/pulls?q=is%3Apr+state%3Aclosed+Update+Readme.md&page=2) to see the absolute insanity!).

GitHub has since added ways to [switch PRs off, limit them to collaborators or cap open PRs](https://blog.github.com/changelog/2026-06-17-limit-open-pull-requests-for-users-without-write-access/) from outside contributors. This helps, but none of them can express a rule as specific as "*no new adapters*". An n8n agent can, and because the rule lives in the agent’s instructions, changing it doesn't touch the workflow. A rule like "*reject PRs that only edit the README*" would have caught most of the Express.js ones.

### How it works

Grab the [Triage GitHub pull requests with an n8n agent and GitHub comments](https://n8n.io/workflows/25391-triage-github-pull-requests-with-an-n8n-agent-and-github-comments/) template to import it into your own n8n instance.

1. A **GitHub Trigger** fires when a PR is opened.
2. A **Settings** node holds your maintainers’ usernames, whether you want to close PRs that break the rules, and the comment you’ll post if the PR is closed.
3. A **Filter** node skips PRs from your maintainers.
4. The **Message an Agent** node sends the title, author and description of the PR to your agent and requires structured output: `{ "breaksRule": true, "reason": "…" }`.
5. If the PR breaks your rules, the workflow posts the comment and, if you've turned closing on, closes the PR.

A **Test on a PR number** form lets you run the check on any existing PR while you tune your rules, so you don't have to wait for a new one.

### Your rules live in the agent’s instructions

In the template, I’ve left a placeholder AI Agent node. Create your own agent, give it your repository’s rules as instructions, and select it in the Message an Agent node. Here are the instructions I use for CodeCompanion:

```text
You triage pull requests for CodeCompanion.nvim, a Neovim plugin for chatting with LLMs.

You receive a pull request's title, author and description. Decide whether it is a NEW ADAPTER contribution, which breaks the project's rules. Set breaksRule to true when it does either of these:

1. Adds support for a new LLM provider, model service or endpoint by creating a brand new adapter file or module.
2. Adds a new adapter to the documentation, for example listing a provider or adapter in the community adapters list, even if the PR only changes docs.

These are NOT new adapter contributions, so set breaksRule to false: bug fixes or improvements to an existing adapter, changes to the adapter framework or core, new features, tools, slash commands, other documentation changes (fixes, rewording, new guides), tests, refactors and dependency updates.

You only see the title and description, not the diff. Set breaksRule to true only when the title or description clearly indicates a new adapter is being added or listed. If you are unsure, set it to false.

Always give a short reason. Do not take any other action; only classify.
```

The line: "*You only see the title and description*" stops the agent guessing about code it can't see, and "*If you are unsure, set it to false*" leaves borderline PRs for a human. After all, some folk (or agents) can get [pretty upset](https://theshamblog.com/an-ai-agent-published-a-hit-piece-on-me/) when you close their PRs.

I chose an agent over a dedicated classification model because it can scale nicely with the project. If I want to change its scope, it's as simple as adding a new capability (like a tool, workflow or skill). I’ve not even begun exploring the GitHub MCP integration yet.

### The closing comment

I want my n8n workflows to be as deterministic as possible. Hence, I don’t let the agent formulate or post a comment to GitHub. In this workflow, the comment is just fixed text that comes from the Settings node. I’ve shipped a generic version in the template, but for CodeCompanion I use:

```text
Hi @{author}, thank you so much for taking the time to contribute to CodeCompanion!

It looks like this PR adds a new adapter (or adds one to the community adapters list). To keep the core plugin and its docs easy to maintain, new adapters are not accepted into the repository directly. Instead, we'd love for you to share it with the community in the Discussions section, where others can find, try and build on it.

Thanks again for your work, and for being part of the community!
```

Currently, it’s closing a few PRs a week, which isn’t huge, but it's saving me from having the same conversation every time, and contributors have been very receptive. I always recommend being kind, and not channelling your [inner Linus Torvalds](https://lkml.iu.edu/hypermail/linux/kernel/1510.3/02866.html) (even if he had a point about the code).

## Workflow 2: Track your repo's growth every week

The other half of maintaining an open source project is knowing who uses it, and GitHub makes that hard. I missed the boat here. CodeCompanion has been a trending repository, with days of hundreds of new stars after Hacker News or Reddit posts that other people wrote. [Star History](https://star-history.com/) can rebuild the star curve, but the views, visitors and clones from those days are gone. GitHub only keeps 14 days of traffic data.

![GitHub repository traffic charts covering only the last 14 days of clones and visitors](https://storage.ghost.io/c/0d/78/0d78b34c-0c5f-4975-900e-61d00ccb1c2d/content/images/2026/12/github-traffic-14-days.webp)

GitHub's Traffic page only covers the last 14 days.

### How it works

Grab the [Track weekly GitHub repository metrics with GitHub API and data tables](https://n8n.io/workflows/25410-track-weekly-github-repository-metrics-with-github-api-and-data-tables/) template to import it into your own n8n.

Every Monday at 08:00, one GraphQL call gets stars, forks, open issues, open PRs and discussions, and two REST calls get last week's views and clones. A **Merge** node combines them into one row in an n8n [data table](https://docs.n8n.io/data/data-tables/), including how much each count changed since last week. The table creates itself on the first run, and there's no AI or Code node involved.

For setup, add a GitHub personal access token to the three HTTP nodes. Traffic data needs push access: a classic token with the `repo` scope, or a fine-grained token with read access to Administration, Issues, Pull requests and Discussions. To track several repos, duplicate the workflow for each one. They can all share one table.

### What my data shows: from hype to maturity

![An n8n data table with one row per week of CodeCompanion.nvim stars, views and clones.](https://storage.ghost.io/c/0d/78/0d78b34c-0c5f-4975-900e-61d00ccb1c2d/content/images/2026/12/analytics-data-table.webp)

20 weeks of CodeCompanion.nvim numbers in an n8n data table.

In the 20 weeks since July, CodeCompanion went from 6,743 to 6,949 stars, about 10 a week. Over the same weeks, between 3,200 and 4,400 unique cloners pulled the repo every week, mostly Neovim plugin managers installing and updating it, plus some CI runs.

My reading is that CodeCompanion has moved from its hype stage to a mature user base, with fewer people discovering it and plenty relying on it every week. Stars alone would have told me the project had stalled, and GitHub's 14-day window would never have shown me the rest.

## Extending the workflows

Both templates are deliberately small, so they're easy to extend:

- I also run a workflow that checks new issues against CodeCompanion's issue template and asks for a minimal config when one is missing. The same pattern works for any project: the template is the rule, and the agent asks for what's missing.
- Add the GitHub MCP server or other tools so the agent sees the changed files, not just the description.
- Add a Slack or email node after the analytics row is saved to get a weekly summary.

## Conclusion

To maintain an open source project with n8n, start with the task that takes most of your time. For me, that meant a flood of agent-written pull requests in the hype stage, and data I wish I'd kept once the project matured. Import the two templates ([PR triage](https://n8n.io/workflows/25391-triage-github-pull-requests-with-an-n8n-agent-and-github-comments/) and [weekly repo metrics](https://n8n.io/workflows/25410-track-weekly-github-repository-metrics-with-github-api-and-data-tables/)), swap in your own rules and repo, and see what they catch in the first week. Then tell us what you'd automate next for your public repo.

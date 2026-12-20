---
source: "https://devblogs.microsoft.com/aspire/aspire-agent-skills-plugins/"
title: "Aspire skills are now an agent plugin"
author: "Ella Hathaway"
date_published: "2026-12-09"
date_clipped: "2026-12-20"
category: "Developer Tooling & AI Coding"
source_type: "rss"
additional_categories: [".NET Ecosystem", "AI / LLM Research & Tooling"]
---

# Aspire skills are now an agent plugin

Aspire skills teach your coding agent how Aspire works. We update them often in [microsoft/aspire-skills](https://github.com/microsoft/aspire-skills), to keep up with changes in Aspire and to help your agent work with Aspire more effectively.

Before Aspire 17.0, those updates were slow to reach you. `aspire agent init` copied the skills into your repo (`.github/skills`, `.claude/skills`, or both) from a bundle that shipped inside the CLI. When we changed a skill, you only got it after we updated that bundle and you upgraded your CLI and ran `aspire agent init` again.

Aspire 17.0 changes that. Instead of copying files, `aspire agent init` now adds an Aspire plugin to your agent’s settings. The plugin includes the Aspire skills, plus extensions for agents that support them. The CLI just tells your agent where the plugin lives and turns it on. Your agent downloads it and keeps it updated like any other plugin.

## What `aspire agent init` does now

For Claude Code and GitHub Copilot, `aspire agent init` writes two entries to the agent’s `settings.json`: the `aspire-skills` marketplace under `extraKnownMarketplaces`, pointing at `microsoft/aspire-skills`, and `aspire@aspire-skills` under `enabledPlugins`.

OpenCode doesn’t have a plugin marketplace, so for OpenCode the CLI adds the official Aspire skills catalog URL to its settings instead.

So the next time we change a skill, your agent picks it up from `microsoft/aspire-skills` through its normal plugin updates, without waiting for a new CLI release.

|  | Before Aspire 17.0 | Aspire 17.0 |
| --- | --- | --- |
| How skills arrive | Files copied into your repo | Plugin installed by your agent |
| How they update | Update the CLI, run `aspire agent init` again | Your agent updates the plugin |
| Where they live | Agent folders, like `.agents/skills` | Wherever your agent installs plugins |

## New options

With no files to place, `--skill-locations` is gone. These options describe what you want configured instead:

- `--agents` picks which agents to configure: `claude`, `copilot`, `opencode`, or `all`.
- `--scope` picks where the plugin is registered. `project` (the default) writes to the agent’s settings in your repo, ready to commit so your team gets it too. `global` writes to the agent’s user-level settings in your home directory, so it’s available across all your projects.
- `--remove-skill-copies` deletes the skill folders earlier versions copied into your repo. See [Cleaning up the old copies](https://devblogs.microsoft.com/aspire/aspire-agent-skills-plugins/#cleaning-up-the-old-copies).

`--skills` is still here, but its choices changed. You used to pick individual Aspire skills by name from the bundle in the CLI. In Aspire 17.0 there’s a single `aspire` choice, which registers plugins from your skill sources. Out of the box, that’s the official `aspire-skills` plugin. The `playwright-cli` and `dotnet-inspect` choices work the same as before.

For example, to set up the Aspire plugin for Claude Code across all your projects:

```bash
aspire agent init --agents claude --skills aspire --scope global
```

## Bring your team’s skills

The Aspire skills teach an agent how Aspire works, but your agent also needs to know how *your* platform works: your internal integrations, your deployment conventions, the service template everyone is supposed to start from.

In Aspire 17.0, you can list your organization’s own plugins under `skillSources` in `aspire.config.json`. One run of `aspire agent init` then sets up both the official Aspire plugin and yours.

Your team doesn’t have to agree on an agent, either. One `skillSources` entry can serve everyone: Claude Code and GitHub Copilot users get the marketplace plugins, and OpenCode users get the version in your catalog.

```json
{
  "skillSources": {
    "contoso": {
      "repository": "contoso/agent-skills",
      "plugins": ["platform", "deployment"],
      "ref": "main",
      "openCodeV1Catalog": "https://contoso.example/agent-skills/opencode/v1/catalog.json",
      "openCodeV2Catalog": "https://contoso.example/agent-skills/opencode/v2/catalog.json"
    }
  }
}
```

`repository` can be a GitHub `owner/repo` or any HTTPS or SSH Git URL. You can enable several plugins from one marketplace and pin a branch or commit with `ref`.

Plugins can run code, so before it registers a custom source, the CLI shows you its name, Git location, ref and plugins, and asks you to add only sources you trust. It also won’t overwrite choices already in your agent’s settings. If something conflicts, like a plugin you’ve disabled or a marketplace with the same name pointing somewhere else, it reports the conflict instead. The [configuration reference](https://aspire.dev/reference/cli/configuration/#configure-ai-agent-plugins-and-skill-sources) has the details.

The official Aspire source, named `default`, is always included alongside yours. If you’d rather leave it out, set `"default": { "enabled": false }`.

`skillSources` pairs well with the [team configuration sources](https://aspire.dev/whats-new/aspire-17/#custom-templates-integrations-and-skills) that also arrived in Aspire 17.0. Put your skill sources in your team’s shared configuration, and every developer who adopts it gets the same agent setup the first time they run `aspire agent init`.

## Cleaning up the old copies

If earlier versions of the CLI copied Aspire skills into your repo, like `aspire` and `aspireify`, `aspire agent init` offers to delete them. It only asks once the official Aspire plugin is enabled for every agent you selected, at the scope you picked, so your agent is never left without Aspire skills. Any other skills you keep alongside them aren’t touched.

You may have edited those folders, so the prompt warns you that deleting a folder deletes your edits too, and the default answer is no.

If you did customize a copied skill, consider moving that guidance into a plugin your team publishes through `skillSources`. That way it’s shared across every repo instead of living in one.

## Try it

Upgrade to Aspire 17.0 and run:

```bash
aspire agent init
```

For every option, see the [`aspire agent init` reference](https://aspire.dev/reference/cli/commands/aspire-agent-init/) and the [agent setup guide](https://aspire.dev/get-started/aspire-skills/). We’d love to hear how it goes. Share feedback on [GitHub](https://github.com/microsoft/aspire), hang out with us on [Discord](https://aka.ms/aspire-discord), or find us on [X](https://x.com/aspiredotdev) and [BlueSky](https://bsky.app/profile/aspire.dev).

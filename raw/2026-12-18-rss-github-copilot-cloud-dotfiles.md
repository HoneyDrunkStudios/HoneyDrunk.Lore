---
source: "https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/"
title: "Customize GitHub Copilot in the cloud with dotfiles"
author: "unknown"
date_published: "2026-12-17"
date_clipped: "2026-12-18"
category: "Developer Tooling & AI Coding"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling"]
---

# Customize GitHub Copilot in the cloud with dotfiles

You can now bring your personal skills, custom agents, and custom instructions into Copilot in the cloud by pushing them to your dotfiles repository. Your customizations follow you across cloud sessions, no matter which client you use to start them, including github.com and GitHub Mobile.

Previously, customizations saved in your `~/.copilot` directory were only available locally. Skills and agents defined in a repository were available in cloud sessions for that repository, but weren’t personal to you or available across your projects.

With dotfiles:

- Copilot in the cloud reads a `.copilot` directory from your dotfiles repository, the same repository you may already use for Codespaces dotfiles.
- Personal skills, custom agents, and custom instructions follow the same folder structure as your local `.copilot` directory.
- Your personal skills and custom agents appear in the **Installed** tab on the [Customize page](https://github.com/copilot/customize?tab=installed). Custom agents also appear in the agent picker when you start a cloud session from github.com.

### [To get started](https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/#to-get-started)

1. Create a personal repository for your dotfiles, or use one you already have. For help setting it up, copy the prompt in [Personalizing your cloud sessions](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/personalize-cloud-sessions#enabling-dotfiles-for-your-cloud-sessions) and run it in a local Copilot session.
2. Go to [Copilot in the cloud settings](https://github.com/settings/copilot/coding_agent), select your dotfiles repository, and enable **Sync your customizations to the cloud**.
3. View your synced customizations on the [Customize page](https://github.com/copilot/customize).

This is available now on github.com and GitHub Enterprise Cloud, and will be supported in GitHub Enterprise Server 3.25.

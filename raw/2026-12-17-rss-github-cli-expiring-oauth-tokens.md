---
source: "https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/"
title: "GitHub CLI: Expiring tokens by default for new sign-ins"
author: "GitHub"
date_published: "2026-12-16"
date_clipped: "2026-12-17"
category: "Security & Ethical Hacking"
source_type: "rss"
additional_categories: ["DevOps & CI/CD"]
---

# GitHub CLI: Expiring tokens by default for new sign-ins

Starting with GitHub CLI 2.108, when you sign in with `gh auth login` through the OAuth device flow in your browser, GitHub CLI will request short-lived OAuth access tokens by default. Since October, you've been able to [opt in to expiring tokens](https://blog.github.com/changelog/2026-10-21-github-cli-opt-in-to-expiring-auto-refreshing-oauth-tokens/). GitHub CLI automatically refreshes them when needed, so you can stay signed in while limiting how long a leaked access token can be used.

## Sign in again to switch

Your existing credentials won't automatically change. We strongly recommend that you sign out with `gh auth logout`, then sign in again with `gh auth login` to switch to expiring tokens. You no longer need the `--expiring` flag.

## Using expiring tokens with Git

If you use Git over HTTPS, use `gh auth setup-git` to configure GitHub CLI as your credential helper so it can refresh tokens for Git. We recommend Git 2.46 or later so GitHub CLI can tell credential caching helpers not to store expiring tokens. See [using expiring tokens with Git](https://docs.github.com/github-cli/github-cli/authenticating-with-github-cli#using-expiring-tokens-with-git) for details.

## Things to watch out for

If a script or extension needs your CLI access token, retrieve it with `gh auth token` when needed instead of caching it. GitHub CLI refreshes the token it manages, but it can't update a copy your script has already saved.

## Who can use it

Expiring tokens are available on github.com, ghe.com, and GitHub Enterprise Server 3.23 and later. On earlier versions of GitHub Enterprise Server, GitHub CLI falls back to a non-expiring token.

The new default applies to new OAuth sign-ins. Tokens you supply yourself aren't affected.

## Opting out

If you need a non-expiring token, use `gh auth login --no-expiring`, or set `expiring_credentials` to `disabled` in your GitHub CLI configuration. The `--expiring` flag of `gh auth login` is now deprecated.

For troubleshooting or to share feedback, see the [pinned expiring tokens issue in the `cli/cli` repository](https://gh.io/cli-expiring-tokens).

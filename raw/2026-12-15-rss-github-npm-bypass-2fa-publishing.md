---
source: "https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/"
title: "npm to end direct publishing with bypass-2FA tokens"
author: "GitHub"
date_published: "2026-12-14"
date_clipped: "2026-12-15"
category: "Security & Ethical Hacking"
source_type: "rss"
additional_categories: ["DevOps & CI/CD"]
---

# npm to end direct publishing with bypass-2FA tokens

npm is targeting **February 28, 2027**, to end direct publishing with granular access tokens (GATs) that bypass two-factor authentication (2FA). When the change takes effect, npm will automatically expire all bypass-2FA GATs with direct-publishing access.

If your workflow uses one of these tokens, switch to [trusted publishing](https://docs.npmjs.com/trusted-publishers) to keep publishing directly from CI. Alternatively, your workflow can use a new bypass-2FA GAT for [staged publishing](https://docs.npmjs.com/staged-publishing), where a maintainer approves each release with 2FA. Direct publishing with 2FA remains available.

See the [npm migration roadmap in GitHub Community](https://github.com/orgs/community/discussions/215216) for planned improvements to staged and trusted publishing and to share migration blockers.

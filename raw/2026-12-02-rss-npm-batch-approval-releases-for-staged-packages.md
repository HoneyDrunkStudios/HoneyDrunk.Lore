---
source: "https://blog.github.com/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages/"
title: "npm batch approval releases for staged packages"
author: "GitHub"
date_published: "2026-11-30"
date_clipped: "2026-12-02"
category: "DevOps & CI/CD"
source_type: "rss"
additional_categories: ["Security & Ethical Hacking"]
---

# npm batch approval releases for staged packages

> Capture note: Readable article text fetched directly over HTTPS. Navigation, comments, images and embedded media omitted; figure-only details remain at the original source. Claims and benchmarks are the source authors' reports.

npm’s Staged Publishing Plans let package maintainers bundle multiple staged versions—up to one version per package—into a single grouped batch and release them together under one two-factor authentication (2FA) approval. Instead of approving each version separately, a multi-package monorepo release now requires just one approval, bound to the exact set of packages and versions shown at the time of approval.

Previously, staged publishing issued a 2FA challenge per release, so releasing many packages at once meant one challenge per package and version. This also created a window where some packages were published while their dependent siblings weren’t yet, which could break installs mid-release. Publishing Plans enables coordinating an entire batch as a single release.

This capability is also a step toward making staged publishing a viable mandatory fallback for monorepo publishers who use bypass-2FA granted access tokens.

To learn more, see [Staged publishing for npm packages](https://docs.npmjs.com/staged-publishing) in the npm documentation.

Join the discussion within [GitHub Community](https://github.com/orgs/community/discussions/categories/npm).

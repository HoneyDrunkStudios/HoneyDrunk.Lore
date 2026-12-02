---
source: "https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/"
title: "Upcoming GitHub platform limits protect the customer experience"
author: "GitHub"
date_published: "2026-12-01"
date_clipped: "2026-12-02"
category: "DevOps & CI/CD"
source_type: "rss"
---

# Upcoming GitHub platform limits protect the customer experience

> Capture note: Readable article text fetched directly over HTTPS. Navigation, comments, images and embedded media omitted; figure-only details remain at the original source. Claims and benchmarks are the source authors' reports.

Starting **January 5, 2027**, GitHub will introduce platform limits for key enterprise and organization capabilities. These limits are intended to help maintain platform stability, availability, and performance.

GitHub is committed to keeping our platform secure while delivering reliable experiences our customers expect. As platform usage grows, these boundaries help prevent edge cases that can impact platform reliability and scale for all our customers.

### [Limits taking effect](https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/#limits-taking-effect)

| Capability | Soft limit | Hard limit |
| --- | --- | --- |
| Users per organization | 25,000 | 50,000 |
| Teams per organization | 25,000 | 50,000 |
| Organizations per enterprise (GitHub Enterprise Cloud) | 500 | 1,000 |
| Users per enterprise (GitHub Enterprise Cloud) | 50,000 | 100,000 |

### [How the limits work](https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/#how-the-limits-work)

As an organization or enterprise approaches a soft limit, administrators will see in-product banners and receive email notifications with guidance.

At a hard limit, existing organizations, users, teams, and resources are not deleted, but actions that would increase usage such as adding a member or creating an organization may be blocked until usage is below the applicable limit.

Audit logs record entries when soft and hard limits are reached, so you have a clear record of when thresholds were hit.

For organizations and enterprises that are already above the standard limits when these changes take effect, GitHub may assign custom limits based on their current usage. For customers beyond these limits, your account team will work with you to ensure your usage continues undisrupted.

These changes apply to github.com across the Free, Team, and Enterprise Cloud plans as well as data resident ghe.com Enterprise Cloud plans and are not applicable to GitHub Enterprise Server.

For more information, see the documentation for [enterprise and organization team limits](https://docs.github.com/enterprise-cloud@latest/organizations/managing-organization-settings/organization-and-enterprise-account-limits).

---
source: "https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/"
title: "Secret scanning adds Anthropic and Baseten detectors"
author: "GitHub"
date_published: "2026-12-26"
date_clipped: "2026-12-28"
category: "Security & Ethical Hacking"
source_type: "rss"
---

# Secret scanning adds Anthropic and Baseten detectors

This update expands secret scanning's detection coverage:

- **New detectors:** Secret scanning now alerts you when it detects Anthropic OAuth tokens and client secrets, Baseten API keys, LogicMonitor SCIM tokens, and Stone Pagamentos Transactional PRD API keys in your repositories.
- **Push protection by default:** When push protection is enabled, it now blocks Anthropic OAuth tokens and client secrets by default.

## Secret scanning partner

When a Baseten API key is found in a public repository, GitHub reports it to Baseten through the [secret scanning partnership program](https://docs.github.com/code-security/secret-scanning/secret-scanning-partnership-program/secret-scanning-partner-program) so the key can be revoked or rotated.

| Provider | Secret type |
| --- | --- |
| Baseten | `baseten_api_key` |

## Detectors added

| Provider | Secret type |
| --- | --- |
| Anthropic | `anthropic_oauth_access_token` |
| Anthropic | `anthropic_oauth_client_secret` |
| Anthropic | `anthropic_oauth_refresh_token` |
| Baseten | `baseten_api_key` |
| LogicMonitor | `logicmonitor_scim_token` |
| STONE PAGAMENTOS S.A. | `transactional_prd_api_key` |

`Partner` alerts notify the secret issuer when a secret is found in a public repository through the [secret scanning partnership program](https://docs.github.com/code-security/secret-scanning/secret-scanning-partnership-program/secret-scanning-partner-program). `User` alerts notify you when a secret is found in your repository.

## Push protection defaults expanded

The following detectors are now included in push protection by default. When push protection is enabled, commits that contain these secrets are blocked.

| Provider | Secret type |
| --- | --- |
| Anthropic | `anthropic_oauth_access_token` |
| Anthropic | `anthropic_oauth_client_secret` |
| Anthropic | `anthropic_oauth_refresh_token` |

These updates are free for public repositories and available for organization-owned private and internal repositories with GitHub Secret Protection.

## Learn more

Learn more about [secret scanning](https://docs.github.com/code-security/secret-scanning/introduction/about-secret-scanning) and see the [full list of supported secrets](https://docs.github.com/code-security/secret-scanning/introduction/supported-secret-scanning-patterns).

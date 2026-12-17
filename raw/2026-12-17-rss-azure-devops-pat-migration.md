---
source: "https://devblogs.microsoft.com/devops/reduce-pat-usage-in-azure-devops-2026-refresh/"
title: "Reduce PAT usage in Azure DevOps: 2026 refresh"
author: "Josef Sin"
date_published: "2026-12-11"
date_clipped: "2026-12-17"
category: "Security & Ethical Hacking"
source_type: "rss"
additional_categories: ["DevOps & CI/CD"]
---

# Reduce PAT usage in Azure DevOps: 2026 refresh

> **Refreshed guidance:** This post updates [Reducing personal access token (PAT) usage across Azure DevOps](https://devblogs.microsoft.com/devops/reducing-pat-usage-across-azure-devops/) from January 2025. Since then, the organization policy previewed in that post has shipped, so administrators can now block PAT creation for everyone outside an allowlist. Global PATs are also being retired and stop working on January 27, 2027. Personal access tokens (PATs) are long-lived, plaintext secrets tied to a user account. Anyone who holds a PAT can act as that user until it expires or is revoked. That makes PATs the highest-risk of the common ways to authenticate to [Azure DevOps Services](https://azure.com/devops).

Microsoft Entra tokens are the safer default. They expire after about 1 hour and are subject to Conditional Access. We recommend PATs only where Microsoft Entra ID isn’t available. For a comparison of the options, see [Authentication methods for Azure DevOps integrations](https://learn.microsoft.com/azure/devops/integrate/get-started/authentication/authentication-guidance).

This post is for organization and tenant administrators, and for teams that own the tools and scripts that still use PATs. It covers 3 steps: move workloads to Microsoft Entra, restrict new PATs, and contain the workloads that can’t move yet.

## Step 1: Move workloads to Microsoft Entra authentication

Most PAT usage falls into 3 patterns, and each has a Microsoft Entra alternative:

| Where the PAT is used today | Use instead |
| --- | --- |
| Azure Pipelines accessing Azure DevOps resources, such as repos, feeds, or REST APIs in another organization | An [Azure DevOps service connection with workload identity federation](https://learn.microsoft.com/azure/devops/pipelines/library/add-devops-entra-service-connection) |
| Services, bots, and scheduled automation | A [managed identity or service principal](https://learn.microsoft.com/azure/devops/integrate/get-started/authentication/service-principal-managed-identity) |
| Git operations and ad hoc REST calls | [Git Credential Manager configured for OAuth](https://learn.microsoft.com/azure/devops/repos/git/set-up-credential-managers), or a [one-off Microsoft Entra token from the Azure CLI](https://learn.microsoft.com/azure/devops/cli/entra-tokens) |

Start with shared automation and production services. These PATs usually have the broadest scopes and the longest lifetimes, and they often outlive the person who created them.

## Step 2: Restrict new PATs

After you have alternatives in place, stop new PATs from accumulating. All of these policies are off by default. For step-by-step instructions, see [Manage personal access tokens using policies](https://learn.microsoft.com/azure/devops/organizations/accounts/manage-pats-with-policies-for-administrators).

**Organization policy** (Project Collection Administrators, under **Organization settings** > **Policies**):

- Turn on **Restrict personal access token (PAT) creation**. Users who aren’t on the allowlist can no longer create or regenerate PATs. Existing PATs keep working until they expire. If your teams still depend on packaging PATs, you can allow packaging-scoped PATs only.

**Tenant policies** (Azure DevOps Administrators, under **Organization settings** > **Microsoft Entra**):

- Turn on **Restrict global personal access token creation**, so new PATs are tied to a specific organization.
- Turn on **Restrict full-scoped personal access token creation**, so new PATs must use custom, limited scopes.
- Turn on **Enforce maximum personal access token lifespan**, and set a short maximum.

Also keep **Automatically revoke leaked personal access tokens** on. Unlike the policies above, it’s on by default, and it revokes Azure DevOps PATs found in public GitHub repositories.

Global PATs are also being retired. All existing global PATs stop working on **January 27, 2027**. For details and steps to find yours, see [Retirement of Global Personal Access Tokens in Azure DevOps](https://devblogs.microsoft.com/devops/retirement-of-global-personal-access-tokens-in-azure-devops/).

## Step 3: Contain legacy workloads that can’t migrate yet

Some tools still support only PATs. Treat each remaining PAT as a tracked exception:

- **Grant exceptions through a group.** Add a dedicated Microsoft Entra group to the policy allowlist, rather than individual users. Give each exception an owner and a migration date.
- **Limit each PAT.** Create organization-scoped PATs with the minimum scopes and the shortest practical lifetime. Use 1 PAT per tool, so you can revoke one without breaking others.
- **Store PATs securely.** Keep them in [Azure Key Vault](https://learn.microsoft.com/azure/key-vault/general/overview). Never put them in code, pipeline YAML, or logs.

If a tool you depend on has no Microsoft Entra alternative, tell us in the [Developer Community](https://developercommunity.visualstudio.com/AzureDevOps).

> **Azure DevOps Server:** Microsoft Entra ID authentication is available for Azure DevOps Services only. On Azure DevOps Server, use Windows authentication where possible, and apply the same least-privilege practices to any PATs you keep.

## Summary

- Microsoft Entra tokens are short-lived and subject to Conditional Access. PATs are long-lived secrets that work for anyone who holds them.
- Move pipelines to service connections with workload identity federation, services to managed identities or service principals, and Git and ad hoc calls to Microsoft Entra tokens.
- Turn on the organization policy that restricts PAT creation, plus the tenant policies that block global and full-scoped PATs and cap PAT lifespan.
- Track every remaining PAT as an exception with an owner, a migration date, minimal scopes, and secure storage.
- Replace any global PATs before January 27, 2027.

## Learn more

- [Authentication methods for Azure DevOps integrations](https://learn.microsoft.com/azure/devops/integrate/get-started/authentication/authentication-guidance)
- [Authenticate to Azure DevOps with Microsoft Entra ID](https://learn.microsoft.com/azure/devops/integrate/get-started/authentication/entra)
- [Manage personal access tokens using policies](https://learn.microsoft.com/azure/devops/organizations/accounts/manage-pats-with-policies-for-administrators)
- [Use personal access tokens](https://learn.microsoft.com/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate)

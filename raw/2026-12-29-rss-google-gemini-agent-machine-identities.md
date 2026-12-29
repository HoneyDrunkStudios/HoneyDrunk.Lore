---
source: "https://developers.googleblog.com/securing-machine-to-machine-access-to-gemini-enterprise-agents/"
title: "Securing machine-to-machine access to Gemini Enterprise agents"
author: "Madhav Sood, Neeraj Agrawal"
date_published: "2026-12-08"
date_clipped: "2026-12-29"
category: "Security & Ethical Hacking"
source_type: "rss"
additional_categories: ["AI / LLM Research & Tooling"]
---

# Securing machine-to-machine access to Gemini Enterprise agents

Enterprise AI usually starts with a human in a chat window, where every request carries a human identity. The bigger operational unlock happens when agents move into the background, called automatically by IT ticketing workflows, CI/CD pipelines, Cloud Run services, or orchestrator agents across clouds.

Moving from human chat to autonomous machine-to-machine (M2M) workflows raises an immediate security question: **how do you control each workload's blast radius?** A single [Gemini Enterprise](https://cloud.google.com/products/gemini-enterprise-agent-platform) app often hosts specialized agents across IT, Finance, HR, and Legal. An incident-triage bot shouldn't be able to query sensitive finance or compensation agents just because they live in the same app. Because the Gemini Enterprise UI doesn't assign per-agent permissions to machine identities, teams often fall back on risky shortcuts: opening agents to **All users**, granting broad project roles, or exporting static Service Account keys.

You don't have to trade isolation for automation. By combining [Gemini Enterprise](https://cloud.google.com/products/gemini-enterprise-agent-platform)'s per-agent Cloud IAM policies with Google Cloud's keyless identity primitives, you can keep sensitive agents restricted and grant least-privilege access to individual services or external workloads. In this post, we walk through three production M2M authentication patterns that you can deploy and verify using our [companion GitHub repository](https://github.com/madhav0407/gemini-enterprise-m2m-agent-samples).

## Enforcing two-layer least privilege

To isolate agents inside a shared Gemini Enterprise app, set each sensitive agent's sharing scope to **Restricted**. Every programmatic request from a machine caller then passes through two independent Cloud IAM checks:

1. **Layer 1: Project API gate (Discovery Engine User):** Granted on the Google Cloud project so the caller can reach Gemini Enterprise endpoints and attribute quota. Avoid granting broad project editor or admin roles to machine callers, because those roles bypass restricted sharing across every agent in the app.
2. **Layer 2: Per-agent access (Agent User):** Granted directly on an individual agent through its own IAM policy. A bot authorized for one restricted agent can call it, while calls to any other restricted agent in the same app are rejected with a 403 error.

![figure-1-two-iam-layers](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/figure-1-two-iam-layers.original.png)

In our [companion GitHub repository](https://github.com/madhav0407/gemini-enterprise-m2m-agent-samples), we verify this isolation with two restricted agents in the same Gemini Enterprise app: an **IT Incident Lookup Agent** hosted on [Vertex AI Agent Engine](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview) and a native low-code **Finance Expense Policy Agent**.

At setup time, an administrator grants Layer 2 access by reading the agent's current IAM policy, adding the machine caller, and writing the policy back (currently in Preview). For the full steps, see [Share an agent using the Discovery Engine API](https://cloud.google.com/gemini/enterprise/docs/share-custom-agents#share-with-service-account). Updating replaces the full policy, therefore always preserve the returned policy version, etag and any existing bindings (our sample repository includes a helper script that handles this automatically):

```shell
ADMIN_TOKEN="$(gcloud auth print-access-token)"
AGENT_URL="https://discoveryengine.googleapis.com/v1alpha/projects/${PROJECT_ID}/locations/global/collections/default_collection/engines/${ENGINE_ID}/assistants/default_assistant/agents/${AGENT_ID}"

# 1. Read the current policy to capture version, etag, and existing bindings
curl -sS -H "Authorization: Bearer ${ADMIN_TOKEN}" \
  -H "X-Goog-User-Project: ${PROJECT_ID}" \
  "${AGENT_URL}:getIamPolicy?options.requestedPolicyVersion=3"

# 2. Write back the version, etag, and every existing binding from step 1 unchanged
#    (for example, any agentOwner binding), adding only the machine principal
#    to the agentUser members
curl -sS -X POST -H "Authorization: Bearer ${ADMIN_TOKEN}" \
  -H "Content-Type: application/json" \
  -H "X-Goog-User-Project: ${PROJECT_ID}" \
  "${AGENT_URL}:setIamPolicy" \
  -d '{
    "policy": {
      "version": VERSION_FROM_STEP_1,
      "etag": "ETAG_FROM_STEP_1",
      "bindings": [
        {
          "role": "roles/discoveryengine.agentUser",
          "members": ["EXISTING_AGENT_USER_MEMBERS", "MACHINE_PRINCIPAL"]
        }
      ]
    }
  }'
```

With both layers in place, the workload can call the agent at runtime. Every custom agent registered in Gemini Enterprise (whether built with ADK, A2A, or Workflow Builder) exposes a [built-in A2A endpoint](https://cloud.google.com/gemini/enterprise/docs/invoke-agent-a2a) for direct headless execution without interactive confirmation prompts:

```shell
curl -sS -X POST \
  -H "Authorization: Bearer ${CALLER_TOKEN}" \
  -H "Content-Type: application/json" \
  -H "X-Goog-User-Project: ${PROJECT_ID}" \
  "https://discoveryengine.googleapis.com/v1/projects/${PROJECT_ID}/locations/global/collections/default_collection/engines/${ENGINE_ID}/assistants/default_assistant/agents/${AGENT_ID}/a2a/v1/message:send" \
  -d '{
    "message": {
      "messageId": "req-001",
      "role": "ROLE_USER",
      "content": [{"text": "Check status for INC-100."}]
    }
  }'
```

## Choosing an M2M authentication pattern

Where your calling workload runs determines two things: how it gets its short-lived caller token, and which machine identity you add to the agent's IAM policy:

![table-1-m2m-authentication-patterns](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/table-1-m2m-authentication-patterns.original.png)

## Pattern 1: Direct Google identity

Suppose a service on Cloud Run, GKE, or Cloud Workflows needs to call the restricted **IT Incident Lookup Agent**, while staying blocked from the **Finance Expense Policy Agent** in the same app.

Because the caller already runs on Google Cloud, attach a dedicated Service Account to the workload and skip static JSON keys:

- **On Google Cloud:** [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/application-default-credentials) fetch short-lived tokens automatically from the metadata server.
- **From your local machine:** Impersonate the Service Account for testing (using the Service Account Token Creator role).

Grant that Service Account project-level access (**Layer 1**) and per-agent access on the IT agent (**Layer 2**). Calls to the IT agent now succeed, while calls to the Finance agent with the same token are rejected with a 403 error. See the [Pattern 1 sample](https://github.com/madhav0407/gemini-enterprise-m2m-agent-samples/tree/main/01-authentication/01-direct-google-identity).

## Pattern 2: Direct Workload Identity Federation

When your caller runs outside Google Cloud (such as in Microsoft Entra ID, ServiceNow, AWS, or GitHub Actions), [Workload Identity Federation (WIF)](https://cloud.google.com/iam/docs/workload-identity-federation) lets it authenticate directly with external OIDC or AWS credentials. You don't need to create or manage any Google Cloud Service Accounts.

First, create a Workload Identity Pool and OIDC provider that map each external token's subject and department claims to Google attributes, and grant the pool project-level access (**Layer 1**). Then add either a single bot or an attribute group to the agent's IAM policy (**Layer 2**):

```json
{
  "role": "roles/discoveryengine.agentUser",
  "members": [
    "principal://iam.googleapis.com/projects/123456789012/locations/global/workloadIdentityPools/ge-m2m-external-pool/subject/it-bot-1",
    "principalSet://iam.googleapis.com/projects/123456789012/locations/global/workloadIdentityPools/ge-m2m-external-pool/attribute.department/it-ops"
  ]
}
```

- **Single workload:** Grants access to one specific bot identified by its token subject, while blocking other bots in the same pool.
- **Attribute group:** Grants access to every bot whose verified token carries a matching claim (here, the IT operations department), while blocking bots from other departments such as finance.

At runtime, the workload exchanges its external OIDC token once at Google's Security Token Service (STS) and calls Gemini Enterprise directly. Because a federated token isn't tied to a home Google Cloud project, always pass your project ID in the quota project header as shown in the earlier curl command. See the [Pattern 2 sample](https://github.com/madhav0407/gemini-enterprise-m2m-agent-samples/tree/main/01-authentication/02-wif-direct-principal).

## Pattern 3: WIF with Service Account impersonation

Some security teams prefer external workloads to present a Google Cloud Service Account identity so they can:

- Share a single agent IAM binding across multiple external pools
- Enforce shorter token lifetimes (such as 15 minutes instead of the 1-hour STS default)
- Keep Cloud Audit Logs standardized on Service Account emails

In Pattern 3, create a dedicated Service Account and grant the **Workload Identity User** role on that Service Account only to the authorized WIF attribute group (here, the finance department). Then grant that Service Account project-level access (**Layer 1**) and per-agent access on the Finance Expense Policy Agent (**Layer 2**).

At runtime, the caller exchanges its STS token at the IAM Credentials API for a short-lived Service Account token (or uses a generated credential configuration file so Google's auth libraries run both hops automatically). Bots outside the finance department are turned away before a Service Account token is ever minted, and the resulting token can reach only the Finance agent. See the [Pattern 3 sample](https://github.com/madhav0407/gemini-enterprise-m2m-agent-samples/tree/main/01-authentication/03-wif-sa-impersonation).

## Get started

Securing M2M access to Gemini Enterprise agents doesn't require opening sensitive agents to **All users** or distributing static Service Account keys:

- **Running on Google Cloud?** Attach a dedicated Service Account and use keyless ADC (**Pattern 1**).
- **Calling from Azure, AWS, ServiceNow, or CI/CD?** Default to **Pattern 2 (Direct WIF)**. Use **Pattern 3 (WIF + Service Account impersonation)** when your governance model requires a Service Account identity.

Explore the complete code, sample ADK and Workflow Builder agents, and automated verification scripts in the [gemini-enterprise-m2m-agent-samples GitHub repository](https://github.com/madhav0407/gemini-enterprise-m2m-agent-samples). For step-by-step setup, see [Share an agent using the Discovery Engine API](https://cloud.google.com/gemini/enterprise/docs/share-custom-agents#share-with-service-account) and [Call an agent using its A2A endpoint](https://cloud.google.com/gemini/enterprise/docs/invoke-agent-a2a), and visit the [Gemini Enterprise documentation](https://cloud.google.com/gemini/enterprise/docs/overview) to learn more about building and governing enterprise agents.

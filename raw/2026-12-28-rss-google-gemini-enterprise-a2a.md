---
source: "https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/"
title: "Beyond the chat window: Calling Gemini Enterprise agents with A2A"
author: "Neeraj Agrawal, Madhav Sood"
date_published: "2026-12-17"
date_clipped: "2026-12-28"
category: "AI / LLM Research & Tooling"
source_type: "rss"
additional_categories: ["Workflow Automation"]
---

# Beyond the chat window: Calling Gemini Enterprise agents with A2A

Publishing a custom [Agent Development Kit (ADK)](https://google.github.io/adk-docs/) agent to [Gemini Enterprise](https://cloud.google.com/gemini/enterprise/docs/overview) gives employees an immediate, governed place to chat with it in the web app.

Right after launch, almost every engineering team hears the same next request from the business: **"Can our other apps call this agent too?"**

- ServiceNow wants to trigger your service-level agreement (SLA) compliance auditor agent automatically when a P1 incident opens.
- An engineering team wants to query it from a Slack or Microsoft Teams bot.
- A product team wants to embed it inside a custom internal portal with real-time streaming.
- Another ADK orchestrator wants to invoke it as a governed remote sub-agent.

Teams don't want to deploy and maintain a duplicate copy of the agent just for API callers. At the same time, calling the underlying runtime directly bypasses the per-agent sharing controls, centralized visibility, and governance you configured in **Gemini Enterprise**.

In this guide, you'll see how **Gemini Enterprise** and the open **Agent2Agent (A2A)** protocol solve this without writing standalone A2A server code or giving up per-agent access control. You'll learn when to pick the managed A2A proxy versus v1 streamAssist, configure least-privilege **Identity and Access Management (IAM)**, and invoke your registered agent using runnable curl, Python, and ADK code, or jump straight to the [official A2A endpoint guide](https://cloud.google.com/gemini/enterprise/docs/invoke-agent-a2a).

---

## Built-in A2A endpoints without standing up an A2A server

The [Agent2Agent (A2A) protocol](https://a2a-protocol.org/) gives applications and multi-agent systems a standard way to exchange structured messages over HTTPS. Many developers assume adopting A2A means wrapping their Python ADK agent inside a standalone A2A server, managing an AgentCard endpoint, and deploying another service.

**In Gemini Enterprise, you don't have to.**

Custom agents registered in Gemini Enterprise (including ADK agents hosted on **Agent Runtime on Gemini Enterprise Agent Platform**, remote A2A agents, and Dialogflow agents) and **Workflow Builder chat agents** (`lowCodeAgentDefinition`) are A2A-compatible by default. Gemini Enterprise automatically exposes a managed A2A proxy speaking **A2A protocol version 0.3.0** over HTTP+JSON under the /v1 path prefix in front of each registered agent (figure 1).

![fig1-a2a-gateway-architecture](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/fig1-a2a-gateway-architecture.original.png)

Figure 1. External apps, custom portals, and ADK orchestrators call registered Gemini Enterprise agents through one governed A2A 0.3.0 (HTTP+JSON) proxy with optional Agent Registry discovery and least-privilege IAM.

Without modifying your agent code, Gemini Enterprise exposes three HTTP+JSON endpoints covered in this guide under `discoveryengine.googleapis.com` (or LOCATION-`discoveryengine.googleapis.com` for us and eu apps):

- **`POST A2A_ENDPOINT_URL/v1/message:send`**: Runs your agent synchronously and returns the full response for business-to-business (B2B) workflows, webhooks, and backend jobs.
- **`POST A2A_ENDPOINT_URL/v1/message:stream`**: Streams incremental response chunks in real time for custom chat UIs and bots.
- **`GET A2A_ENDPOINT_URL/v1/card`** *(optional, admin or agent owner)*: Serves an auto-generated A2A AgentCard describing the agent's name, description, and input/output modes.

---

## When to use the A2A proxy versus the v1 streamAssist API

Developers building on Gemini Enterprise often start with the [`v1 streamAssist` API](https://cloud.google.com/gemini/enterprise/docs/invoke-agent-streamassist) and pass a target agent ID inside agentsSpec. That works well for Google-managed agents and native Workflow Builder workflows, **but custom agents behave differently in v1** **`streamAssist`**.

When a headless caller sends a v1 streamAssist request targeting a registered custom **ADK**, **A2A**, or **Dialogflow** agent, the interactive assistant planner pauses at the initial agent hand-off and returns HTTP 200 with "Confirmation is required to execute the agent." Because a headless webhook or B2B job has no user to click a confirmation button in the Gemini Enterprise web UI, the call stops before your agent code runs (figure 2).

![fig2-streamassist-vs-a2a-flow](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/fig2-streamassist-vs-a2a-flow.original.png)

Figure 2. Comparing how v1 streamAssist pauses custom ADK, A2A, and Dialogflow agents at the initial hand-off gate versus how the managed A2A proxy invokes them directly in one hop.

Because the managed A2A proxy forwards responses directly from your agent instead of passing them through an assistant synthesis layer, strict Markdown tables, policy codes, and machine-readable JSON return verbatim on both `message:send` and `message:stream`. Per-agent sharing controls configured in Gemini Enterprise also apply at this front door, returning `HTTP 403 Permission Denied` for unshared restricted agents.

Use the following decision matrix to choose the right generally available (GA) endpoint for each agent type:

![fig3-api-decision-matrix](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/fig3-api-decision-matrix.original.png)

Figure 3. Decision matrix comparing the managed A2A proxy and v1 streamAssist across custom, Workflow Builder, and built-in Gemini Enterprise agents.

## Least-privilege IAM and per-agent sharing

Set up least-privilege IAM so callers can invoke only the agents shared with them:

1. **Grant a caller role:** Assign **Discovery Engine User** (`roles/discoveryengine.user`), **Gemini Enterprise User** (`roles/discoveryengine.agentspaceUser`), or a custom role with discoveryengine.assistants.assist (plus `serviceusage.services.use` on the quota project when sending `X-Goog-User-Project`).
2. **Share restricted agents:** If an agent isn't shared app-wide, [share it with the caller](https://cloud.google.com/gemini/enterprise/docs/share-custom-agents) in Gemini Enterprise.
3. **Avoid granting admin or editor roles:** Don't assign `roles/discoveryengine.editor` or `roles/discoveryengine.agentspaceAdmin` to runtime callers. Both include `discoveryengine.agents.manage`, which bypasses per-agent sharing.
4. **Skip** **`/v1/card`** **at runtime:** For custom and Workflow Builder chat agents, `GET /v1/card` requires `discoveryengine.agents.manage` or agent ownership. Standard callers receive `HTTP 403`, so call `message:send` or `message:stream` directly. *(Core Assistant allows* `/v1/card` *for* `roles/discoveryengine.user`*.)*
5. **Configure cross-project ADK access (one-time):** If your ADK agent runs in another project, grant your app's Discovery Engine service agent (`service-PROJECT_NUMBER@gcp-sa-discoveryengine.iam.gserviceaccount.com`) the `roles/discoveryengine.serviceAgent` role in the agent project. For details, see [Configure cross-project ADK agent access](https://cloud.google.com/gemini/enterprise/docs/configure-cross-project-adk-agents).
6. **Add the quota project header:** Send `-H "X-Goog-User-Project: PROJECT_ID"` when using **Application Default Credentials (ADC)** or federated credentials.

---

## Hands-on: Call your registered agent via A2A

### **Step 1: Get your A2A endpoint URL**

Build `A2A_ENDPOINT_URL` using your `LOCATION`, `PROJECT_ID`, `ENGINE_ID`, and `AGENT_ID` (or core_assistant):

```shell
https://LOCATION-discoveryengine.googleapis.com/v1/projects/PROJECT_ID/locations/LOCATION/collections/default_collection/engines/ENGINE_ID/assistants/default_assistant/agents/AGENT_ID/a2a
```

- **Global apps:** Omit LOCATION- and use `https://discoveryengine.googleapis.com/...`.
- **Optional discovery:** You don't need Agent Registry, but if your agent is published there, you can fetch this URL dynamically with `roles/agentregistry.viewer`.

### **Step 2: Send a message (or stream incrementally)**

**Option A: Quick test with curl**

Send a `POST` request to `A2A_ENDPOINT_URL/v1/message:send` using the `A2A 0.3.0 HTTP+JSON` schema:

```shell
ACCESS_TOKEN=$(gcloud auth application-default print-access-token)



curl -s -X POST \

  -H "Authorization: Bearer ${ACCESS_TOKEN}" \

  -H "Content-Type: application/json" \

  -H "X-Goog-User-Project: PROJECT_ID" \

  "A2A_ENDPOINT_URL/v1/message:send" \

  -d '{

    "message": {

      "messageId": "inc-10042",

      "role": "ROLE_USER",

      "content": [

        {

          "text": "Return the P1 SLA escalation table and JSON summary."

        }

      ]

    }

  }'
```

- **Read the reply:** Parse message.content[].text. Reuse message.contextId in follow-up calls to keep session context.
- **Stream responses:** Send the same JSON body to A2A_ENDPOINT_URL/v1/message:stream (with curl -N) and append message.content[].text chunks as they arrive.

**Option B: Minimal Python client**

This google-auth client builds the URL directly, skips /v1/card, and handles both message and task responses:

```python
# pip install google-auth requests

import uuid

import google.auth

from google.auth.transport.requests import AuthorizedSession



project_id = "PROJECT_ID"

location = "global"       # "global", "us", or "eu"

engine_id = "ENGINE_ID"

agent_id = "AGENT_ID"     # Numeric agent ID or "core_assistant"

query_text = "Return the P1 SLA escalation table and JSON compliance summary."



creds, _ = google.auth.default(

    scopes=["https://www.googleapis.com/auth/cloud-platform"]

)

session = AuthorizedSession(creds)

headers = {"X-Goog-User-Project": project_id}



host = (

    "discoveryengine.googleapis.com"

    if location == "global"

    else f"{location}-discoveryengine.googleapis.com"

)

endpoint_url = (

    f"https://{host}/v1/projects/{project_id}/locations/{location}/"

    f"collections/default_collection/engines/{engine_id}/"

    f"assistants/default_assistant/agents/{agent_id}/a2a"

)



body = {

    "message": {

        "role": "ROLE_USER",

        "content": [{"text": query_text}],

        "messageId": str(uuid.uuid4()),

    }

}



resp = session.post(

    f"{endpoint_url}/v1/message:send",

    headers=headers,

    json=body,

)

resp.raise_for_status()

payload = resp.json()



if "message" in payload:

    reply = "".join(

        part.get("text", "") for part in payload["message"].get("content", [])

    )

    print("Context ID:", payload["message"].get("contextId"))

    print("Agent Reply:\n", reply)

elif "task" in payload:

    task = payload["task"]

    print("Task returned:", task.get("id"), task.get("status", {}).get("state"))
```

*(Optional, admins or owners only)*: Fetch the auto-generated `AgentCard` with `GET A2A_ENDPOINT_URL/v1/card`.

### **Step 3: Wire into an ADK multi-agent orchestrator**

If your agent is in **Agent Registry**, another ADK orchestrator can attach it as a remote sub-agent (pip install "google-adk[a2a]>=1.29.0"):

```python
from google.adk.agents import Agent

from google.adk.integrations.agent_registry import AgentRegistry



registry = AgentRegistry(project_id="PROJECT_ID", location="LOCATION")

remote_agent = registry.get_remote_a2a_agent(

    agent_name="agents/AGENT_RESOURCE_ID"

)



root_agent = Agent(

    name="incident_orchestrator",

    model="gemini-3.5-flash",

    instruction="Delegate SLA compliance checks to the remote auditor agent.",

    sub_agents=[remote_agent],

)
```

## Production caveats and common pitfalls

Keep four subtle protocol and runtime behaviors in mind before going to production:

1. **message-only flow versus mid-turn interactive pauses:** The A2A proxy removes the initial v1 `streamAssist` hand-off confirmation pause. However, the stateless message:send and message:stream pattern shown earlier doesn't handle agents that pause **mid-turn** for interactive user input, action confirmation, or 3-legged OAuth (3LO) authorization. When asynchronous task handling is enabled, **mid-turn** pauses return a task object (such as `TASK_STATE_INPUT_REQUIRED` or `TASK_STATE_AUTH_REQUIRED`) instead of a message object.
2. **A2A 0.3.0** **HTTP+JSON schema validation:** If you hit `HTTP 400` Unknown name "`parts`" or an invalid enum error for role, your client is likely sending an A2A JSON-RPC or A2A 1.0 SDK payload. This proxy speaks A2A 0.3.0 HTTP+JSON, which requires "`role`": "`ROLE_USER`", text inside `content[].text` (not parts), and a unique `messageId`.
3. **Exact card path and capabilities.streaming:** Send requests to GET A2A_ENDPOINT_URL/v1/card (not `/.well-known/agent-card.json` or /v1:getCard, which return 404). Also note that capabilities.streaming in the card can be omitted or false even though `POST A2A_ENDPOINT_URL/v1/message:stream` works.
4. **Built-in system agents vary by method:** `core_assistant` works across /v1/card, :send, and :stream, whereas certain built-in Google-managed system agents return 501 UNIMPLEMENTED on /v1/card or 400 INVALID_ARGUMENT on synchronous :send or :stream.

---

## Get started

Registering a custom ADK, A2A, or Dialogflow agent (or publishing a Workflow Builder chat agent) in Gemini Enterprise doesn't lock it inside a chat tab. It gives your organization a built-in, governed A2A 0.3.0 (HTTP+JSON) API ready for ServiceNow, Slack, custom portals, and multi-agent orchestrators.

- Read the official [Call an agent using its A2A endpoint guide](https://cloud.google.com/gemini/enterprise/docs/invoke-agent-a2a).
- Compare with [Call a specific agent with the StreamAssist API](https://cloud.google.com/gemini/enterprise/docs/invoke-agent-streamassist) for Deep Research and multi-step Workflow Builder workflows.
- Learn how to register and govern custom agents in [Register and manage an ADK agent](https://cloud.google.com/gemini/enterprise/docs/register-and-manage-an-adk-agent) and [Share agents from Google Cloud console](https://cloud.google.com/gemini/enterprise/docs/share-custom-agents).
- Explore sample agents in the [ADK samples repository](https://github.com/google/adk-samples).

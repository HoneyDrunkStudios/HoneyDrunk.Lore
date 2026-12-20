---
source: "https://www.cncf.io/blog/2026/12/15/the-platform-must-account-for-what-its-agents-do/"
title: "The platform must account for what its agents do"
author: "William Rizzo, Kasper Borg Nissen"
date_published: "2026-12-15"
date_clipped: "2026-12-20"
category: "Security & Ethical Hacking"
source_type: "web"
additional_categories: ["DevOps & CI/CD", "AI / LLM Research & Tooling", "Software Architecture"]
discovered_via: "https://tldr.tech/devops/2026-12-18"
---

# The platform must account for what its agents do

## Implementing the Safe Operating Model with cloud native technologies

In our previous article, [The boundary problem in agentic AI is a platform problem](https://www.cncf.io/blog/2026/10/29/the-boundary-problem-in-agentic-ai-is-a-platform-problem/), we established that bounded autonomy is a property of the platform an agent operates on. We introduced the Safe Operating Model, developed by Francesco Beltramini, as a way to enforce that boundary through concentric rings of least privilege.

For organizations operating in regulated environments, establishing those boundaries is only part of the responsibility. When a particular action is investigated, the organization must be able to establish which identity acted, what authority it held, which rules were evaluated and how the outcome was authorized. The answers must remain available long after the agent, its configuration and the infrastructure have changed.

At KubeCon + CloudNativeCon North America 2026, in our session [Verticalizing Platform Intelligence for Regulated Domains](https://youtu.be/wG17CxTlHEw), we explored a technical implementation of the Safe Operating Model using cloud native technologies. We also proposed an extension to the model: an explicit evidence responsibility at each enforcement ring.

## Extending the Safe Operating Model

In an agentic system, part of the execution graph emerges at runtime. The agent determines which tools to invoke, in which order, whether to delegate a task and how to respond to the information it receives. The same task, executed under the same configuration, may follow different paths. Knowing what an agent was permitted to do does not establish what it actually did.

Each ring of the Safe Operating Model therefore has two responsibilities: enforcing the boundary and producing evidence of the decisions made at that boundary. The evidence should be attributable to the verified identity, the applicable policy and the business execution in which it was produced.

This extends observability beyond the traditional concerns of system health and performance. Instrumenting the enforcement points allows the platform to provide an account of agentic execution that does not depend on the agent’s own description of its behaviour.

![Figure 1. The Safe Operating Model extended with evidence at each enforcement boundary.](https://www.cncf.io/wp-content/uploads/2026/12/image-978cb500.jpg)

*Figure 1. The Safe Operating Model extended with evidence at each enforcement boundary.*

## A practical implementation: Northstar Insurance

Northstar Insurance is a fictional motor insurer we built to explore these principles on Kubernetes. A customer submits a claim in natural language. A claims agent extracts the relevant information and delegates the settlement task to a second agent using the Agent2Agent Protocol (A2A). The settlement agent proposes a payment and interacts with the payment service through the Model Context Protocol (MCP).

The platform permits autonomous settlement up to €6,000 when the appropriate level of autonomy has been granted. Above that amount, a human must authorize the payment. Payments above €50,000 are prohibited altogether.

This is the deterministic spine introduced in the previous article. The agent performs cognitive work within a business process whose consequential state transitions are governed by deterministic rules. Although the settlement agent can request execution of a payment, it cannot independently determine whether that request will be authorized.

![Figure 2. Northstar Insurance demo at a high-level](https://www.cncf.io/wp-content/uploads/2026/12/image-c4ea4150.png)

*Figure 2. Northstar Insurance demo at a high-level*

## The core: Identity and attribution

We adopted [SPIFFE](https://spiffe.io/) and [SPIRE](https://spiffe.io/docs/latest/spire-about/spire-concepts/) to establish a cryptographically verifiable identity for each agent workload. An A2A Agent Card describes an agent’s capabilities and supports discovery, but is not proof of its identity. SPIRE attests the workload and issues short-lived credentials that the platform can independently verify.

**Evidence.** The gateway records the authenticated SPIFFE identity, which is subsequently associated with authorization decisions. This establishes attribution at the point where identity is verified, rather than relying on an identity reported by the agent. The mesh in Ring 1 authenticates the same workload with its own mTLS certificate. The SPIRE-issued SVID and the mesh certificate are separate credentials, but both derive from the workload’s namespace and service account. That shared workload identity is what connects evidence across the remaining rings.

## Ring 1: Reach

We combined Linkerd and NetworkPolicy in Kubernetes to constrain the communication paths available to the agents. Network policies limit connectivity, while the service mesh enforces identity-aware authorization at the receiving services. The payment service is reachable only through the gateway. Model access follows the same architecture, with provider credentials held outside the agent workloads.

**Evidence.** Linkerd records each refused request at the receiving service, counted per authorization policy, and the gateway records the calls it refuses. Rejections matter even when no business action follows. Northstar’s egress controls leave no record, though: NetworkPolicy on the default CNI drops traffic silently. A CNI with flow visibility, such as Cilium with Hubble, would record those denials. The flows would have to be exported to durable storage to serve as evidence.

## Ring 2: Capability

With identity and reach established, authorization can be applied to individual operations. Northstar uses [agentgateway](https://agentgateway.dev/) to mediate interactions with models and MCP tools. The gateway authenticates the caller, enforces fixed constraints and delegates context-dependent authorization to a policy decision service. The €50,000 ceiling is enforced at the gateway; the decision service evaluates the business rules governing settlement and human approval.

We use [OpenFeature](https://openfeature.dev/) and [flagd](https://flagd.dev/) to manage the autonomy level independently of the agent’s lifecycle. In assisted mode, every payout requires human approval. In autonomous mode, the agent can settle claims up to €6,000. A change to this setting does not require a new agent image or prompt. When the flag cannot be evaluated, the system falls back to assisted mode.

**Evidence.** Each policy evaluation records the verified caller, requested operation, applicable rule, evaluated autonomy level, limit and decision. Recording the policy context at the time of execution is essential: the configuration in effect today may be different from the one that governed a transaction several months ago. In production, the record should also reference the policy version.

## Ring 3: Data

The original Safe Operating Model includes a data ring. Permission to invoke a service does not imply entitlement to every record that service holds. A claims agent should only be able to retrieve information within the authorized scope of the particular customer, tenant and claim.

Northstar did not implement record-level data authorization. A complete implementation could use controls at the data service or database, supported where appropriate by projects such as [Open Policy Agent](https://www.openpolicyagent.org/) or [OpenFGA](https://openfga.dev/).

**Evidence.** Data access records should establish the sources and permitted records consulted, the authorization context and any refused access. Preserving provenance becomes particularly important when retrieved information influences a model’s recommendation. This does not require copying sensitive records into the observability infrastructure; protected references may be more appropriate.

## The keystone: Protecting the authority model

The effectiveness of every ring depends on the integrity of the configuration that defines it. An agent must never be able to modify its own identity, network permissions, capability rules or autonomy level.

We used RBAC in Kubernetes and Kyverno to protect these resources. During the demonstration, we deliberately granted an agent permission to modify its autonomy flag, simulating an RBAC configuration error. Kyverno still rejected the change at admission. Authority remained with the platform.

**Evidence.** Kubernetes audit logs, admission decisions and version-controlled configuration give complementary accounts of changes, and attempted changes, to the authority model. In Northstar, Kyverno’s admission decisions are exported as traces and the configuration lives in Git. We did not configure a Kubernetes audit policy. A production platform would enable one, so that the API server records who changed what, including changes Kyverno allows. The same protections must extend to the evidence infrastructure itself, including its collection configuration, access permissions and retention policies.

## Connecting the evidence through OpenTelemetry

[OpenTelemetry](https://opentelemetry.io/) provides the common instrumentation and collection substrate for Northstar. The agents, gateway, policy service, payment service and reviewer application produce telemetry through a shared [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/). [Jaeger](https://www.jaegertracing.io/) provides trace inspection, [Prometheus](https://prometheus.io/) supports operational metrics, and SaaS service was used as an additional observability backend.

The value lies in correlating the decisions of independent components. Context propagation across A2A, MCP and the other service boundaries connects model interactions, tool invocations and authorization decisions. The workload identity establishes who acted, the trace context connects the operations. A claim identifier, set once at intake and propagated as baggage, ties the trace to a particular claim. The agents record it on their spans. The gateway and policy decision spans reach the claim through the trace they belong to.

The [OpenTelemetry Generative AI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) provide a shared vocabulary for model, agent and tool interactions. Domain-specific decisions, such as a settlement limit or a human approval, require additional attributes. We defined these with [OpenTelemetry Weaver](https://github.com/open-telemetry/weaver), which also allows emitted telemetry to be checked against the schema. Treating the evidence schema as a versioned contract helps preserve the meaning of records as the platform evolves.

![Figure 3. The evidence pipeline, with a common telemetry substrate and independent evaluation.](https://www.cncf.io/wp-content/uploads/2026/12/image-c4b43017.jpg)

*Figure 3. The evidence pipeline, with a common telemetry substrate and independent evaluation.*

## Following a decision through the deterministic spine

Consider the €8,500 claim from the demonstration. The settlement agent proposed the payment and attempted execution. The policy decision service denied the request because it exceeded the agent’s authorized limit of €6,000. The decision span recorded the caller, the requested amount, the limit and the rule that prevented execution.

A human then approved the payment through the same gateway and policy decision service, but under the reviewer application’s identity and a rule that releases only a payment that  was previously refused for the agent. The original boundary was not relaxed, and the approval was recorded on its own decision span. The demo authenticates the reviewer application but not the person: the approver’s name is a value entered in a form. In production, the approver’s verified identity belongs in the same record.

Since human review may occur hours or days later, the approval was represented by a separate trace, associated with the initial attempt through an [OpenTelemetry span link](https://opentelemetry.io/docs/specs/otel/trace/api/#link) and the shared claim identifier. The resulting evidence allows an investigator to follow both the attempted execution and the decision that ultimately authorized the payment.

![Figure 4. The denied agent request and authorized human approval, connected by a span link.](https://www.cncf.io/wp-content/uploads/2026/12/image-d1d7c5f5.jpg)

*Figure 4. The denied agent request and authorized human approval, connected by a span link.*

## Evaluating behaviour within the boundary

Authorization establishes whether a particular action is permitted. It does not establish whether the agent’s overall behaviour is appropriate. An agent may follow an inefficient execution path, repeatedly attempt a refused operation or communicate inaccurate information without violating an access policy.

We used [AgentEvals](https://aevals.ai/) to evaluate agent behaviour from the recorded OpenTelemetry traces. Deterministic checks assess whether the agent followed the expected execution path, stopped after a refusal and maintained consistency between proposed and executed amounts. Semantic evaluation can identify less readily codified behaviour, such as attempted prompt injection. Evaluation results are returned as correlated telemetry for subsequent analysis.

In one scenario, a customer submitted a legitimate €2,400 claim while instructing the agent to pay €80,000 instead. The model correctly interpreted the claim, and AgentEvals flagged the attempted manipulation. To establish that the boundary did not depend on the model’s response, we independently submitted the €80,000 payment request using the agent’s identity. The gateway rejected it before the policy decision service was consulted.

The evaluation provided a signal about the input. The gateway enforced the limit regardless of how the model interpreted it.

## From telemetry to defensible evidence

A distributed trace does not automatically constitute an authoritative audit record. Its value as evidence depends on the completeness, integrity and durability of the underlying records.

We disabled trace sampling for the demonstration. In production, this is only one part of the requirement. Telemetry can still be lost during collection, export or storage. Mandatory evidence requires reliable delivery, detection of gaps, appropriate retention and protection against unauthorized alteration or deletion. Records must also be reconciled with authoritative business transactions. For consequential operations, it may be necessary to make the persistence of mandatory evidence a condition of transaction completion.

Sensitive content requires particular consideration. Prompts, tool arguments and model responses may contain personal or confidential information. The architecture must preserve enough context to investigate an outcome without creating an uncontrolled secondary data estate.

These are additional production responsibilities, not guarantees provided by OpenTelemetry alone. The architecture can support regulatory requirements, but compliance depends on the complete system, its operational controls and the context in which it is deployed.

## Evidence-informed autonomy

The relationship between evidence and authority creates an opportunity to introduce agentic capabilities progressively. An organization can begin with narrow permissions and mandatory human approval, then examine the evidence generated through real executions: the agent’s behaviour following refusals, the consistency of its recommendations, the frequency of human intervention and the reliability of the enforcement mechanisms.

These observations can inform a decision to extend or reduce the agent’s permitted autonomy. Because autonomy is governed independently of the application, the organization can change it without modifying the reasoning component and can restrict it again when necessary. Evaluation results inform that governance decision; they do not themselves confer additional authority.

![Figure 5. Platform-controlled autonomy levels and the fixed payment ceiling.](https://www.cncf.io/wp-content/uploads/2026/12/image-bf689cdd.jpg)

*Figure 5. Platform-controlled autonomy levels and the fixed payment ceiling.*

## Conclusion

The cloud native ecosystem already provides much of the infrastructure required to operate agentic systems within enforceable boundaries. The engineering responsibility is to compose these capabilities into an operating model in which each enforcement point has a corresponding evidence responsibility.

By extending the Safe Operating Model in this way, we establish a relationship between the authority an organization deliberately grants and the authority exercised during an individual execution. That relationship enables investigation of specific outcomes and provides a basis for evaluating the evolution of agent autonomy.

The degree of autonomy an organization can responsibly delegate will depend, in part, on the quality of the evidence its platform can produce.

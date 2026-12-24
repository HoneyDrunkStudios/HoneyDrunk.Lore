# Kubernetes Platform Governance and CI/CD

This page tracks Kubernetes governance, policy-as-code, GitOps, CI/CD, image promotion, and cluster release controls across AKS/EKS-style environments.

## 2026-08-17 compile additions: AKS/EKS governance and microservice delivery

### Source-backed claims
- Microsoft Learn frames Kubernetes governance around targets, scopes, and policy directives across cloud environment, cluster deployment infrastructure, clusters, and applications; automation is required because manual policy checks are inefficient and inconsistent. Source: `raw/2026-08-17-web-governance-options-for-a-kubernetes-cluster-eks-to-aks.md`; page: [[cloud-sovereignty-and-platform-governance]]. confidence: 1 Microsoft Learn architecture source, last-confirmed 2026-08-17.
- Kubernetes policy enforcement can use built-in admission controllers, ValidatingAdmissionPolicy, admission webhooks, OPA/Gatekeeper, Kyverno, Kubewarden, and GitOps tooling; Gatekeeper adds OPA-backed admission/audit, Kyverno adds Kubernetes-native validate/mutate/generate/cleanup and image verification, and Kubewarden runs Wasm policies in multiple languages. Source: `raw/2026-08-17-web-governance-options-for-a-kubernetes-cluster-eks-to-aks.md`. confidence: 1 source, last-confirmed 2026-08-17.
- The AKS/EKS comparison says EKS governance commonly combines policy-as-code admission controllers, AWS validation/configuration controls, customer-managed IAM least privilege, and AWS Config conformance packs; AKS can combine Kyverno/Gatekeeper with Azure Policy for Kubernetes, Azure Policy initiatives, AKS Deployment Safeguards, and Azure Kubernetes Fleet Manager. Source: `raw/2026-08-17-web-governance-options-for-a-kubernetes-cluster-eks-to-aks.md`. confidence: 1 source, last-confirmed 2026-08-17.
- Microsoft Learn's microservices CI/CD article recommends independent per-service build/deploy pipelines, trunk-based development with release branches per microservice, PR-stage full checks, production-like deployment after passing CI, quality gates at each stage, and side-by-side deployment of service versions where needed. Source: `raw/2026-08-17-web-microservices-ci-cd-pipeline-on-kubernetes-with-azure-devops-and-helm.md`; page: [[github-actions-platform-operations]]. confidence: 1 Microsoft Learn architecture source, last-confirmed 2026-08-17.
- The CI/CD source recommends secretless authentication where possible, including workload identity federation for Azure Pipelines or GitHub Actions and Microsoft Entra Workload ID for deployed workloads; long-lived pipeline variables, Kubernetes secrets, client secrets, and certificates should be avoided where managed identity or federated credentials fit. Source: `raw/2026-08-17-web-microservices-ci-cd-pipeline-on-kubernetes-with-azure-devops-and-helm.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-08-17.
- The CI/CD source contrasts push deployments with GitOps pull deployments: push offers direct deterministic pipeline control, while GitOps reduces direct cluster access and adds consistency, auditability, self-healing, and drift detection. Source: `raw/2026-08-17-web-microservices-ci-cd-pipeline-on-kubernetes-with-azure-devops-and-helm.md`. confidence: 1 source, last-confirmed 2026-08-17.
- The source recommends production cluster isolation from dev/test clusters, namespace-level logical isolation in non-production clusters, network policies, resource quotas, Entra/RBAC, non-root containers, restricted Pod Security admission for production workloads, minimal/distroless images, SBOM generation, vulnerability scanning, image signing by immutable digest, and Ratify/Azure Policy admission validation. Source: `raw/2026-08-17-web-microservices-ci-cd-pipeline-on-kubernetes-with-azure-devops-and-helm.md`; page: [[container-supply-chain-and-compliance]]. confidence: 1 source, last-confirmed 2026-08-17.

### Typed entities
- platform: Kubernetes
- managed service: Azure Kubernetes Service / AKS
- managed service: Amazon Elastic Kubernetes Service / EKS
- policy engine: Open Policy Agent / OPA
- policy engine: Gatekeeper
- policy engine: Kyverno
- policy engine: Kubewarden
- policy language: Rego
- policy language/runtime: WebAssembly / Wasm
- tool: gator CLI
- governance control: Azure Policy for Kubernetes add-on
- governance control: Azure Policy initiative
- governance control: AWS Config conformance pack
- governance control: AKS Deployment Safeguards
- service: Azure Kubernetes Fleet Manager
- deployment practice: GitOps
- tool: Flux
- tool: Argo CD
- package manager: Helm
- config tool: Kustomize
- identity: Microsoft Entra Workload ID
- control: workload identity federation
- control: Ratify image-signature admission
- artifact: SBOM

### Explicit relationships
- Kubernetes governance depends-on targets, scopes, and policy directives being enforced by cluster and cloud controls.
- Gatekeeper uses OPA/Rego for Kubernetes admission validation and audit, while Kyverno uses Kubernetes resources to validate, mutate, generate, clean up, and verify resources.
- Azure Policy for AKS extends Gatekeeper and reports cluster compliance back into Azure Policy; Kyverno and Kubewarden remain separate policy-engine options.
- GitOps complements Kubernetes governance by making Git the desired-state source and reconciling cluster state through an in-cluster operator.
- Push deployment depends-on pipeline-to-cluster access; GitOps supersedes that direct access when pull-based reconciliation, drift detection, and reduced attack surface are more important.
- Secretless CI/CD uses workload identity federation and managed workload identity to reduce long-lived credential exposure.
- Container promotion depends-on immutable version tags, registry namespace isolation, scanning, SBOMs, signing, and admission validation.

### HoneyDrunk implications
- If HoneyDrunk runs AKS/EKS workloads, choose one primary policy engine per cluster family and define exception workflows before teams build ad hoc webhook stacks.
- For microservice delivery, scope CI triggers, images, Helm charts, release branches, and approvals per service so one team's release does not widen another team's blast radius.
- Prefer GitOps for clusters where direct pipeline access is too broad; prefer push only when deterministic deployment control and pipeline audit are stronger requirements.
- Require OIDC/workload identity for build and runtime cloud access before exposing Kubernetes deployment paths to agents or scheduled automation.

### Quality notes
- Microsoft Learn sources are architecture guidance and include access-warning scaffolding in the raw captures. Promoted claims came from article body content only. Validate current AKS/EKS feature availability, policy syntax, and pricing before implementation.

## 2026-09-12 KYAML as stricter manifest representation

### Sources
- [InfoQ: Kubernetes promotes KYAML as safer manifest syntax](../raw/2026-09-12-rss-tldr-devops-kubernetes-promotes-kyaml-as-a-safer-more-consistent-way-t.md)

### Typed entities
- `format`: KYAML
- `tool`: kubectl
- `output format`: `-o kyaml`
- `tool`: Kubernetes yamlfmt
- `tool`: Google yamlfmt
- `platform`: Kubernetes v1.34 / v1.35

### Claims
- InfoQ reports that Kubernetes introduced KYAML as an alpha feature in v1.34 and moved it to beta enabled by default in v1.35; KYAML is a strict subset of YAML, not a new configuration language. confidence: 1 trade/secondary source citing Kubernetes project guidance, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-tldr-devops-kubernetes-promotes-kyaml-as-a-safer-more-consistent-way-t.md]
- KYAML makes manifests more explicit by using braces for objects, brackets for arrays, and double-quoted strings while remaining valid YAML that older Kubernetes tooling can consume. confidence: 1 source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-tldr-devops-kubernetes-promotes-kyaml-as-a-safer-more-consistent-way-t.md]
- The source frames KYAML as especially useful for generated manifests and AI-assisted Kubernetes changes because constrained syntax reduces formatting/type ambiguity and diff noise. confidence: 1 source, last-confirmed 2026-09-12. [source: raw/2026-09-12-rss-tldr-devops-kubernetes-promotes-kyaml-as-a-safer-more-consistent-way-t.md]

### Explicit relationships
- KYAML complements policy-as-code and GitOps by reducing syntactic degrees of freedom before admission validation and review.
- Agent-generated Kubernetes manifests depend-on deterministic formatting, schema validation, and type clarity because agents have less contextual judgment than experienced cluster operators.
- KYAML does not supersede conventional YAML, Helm/Kustomize validation, admission policy, or cluster conformance tests.

### HoneyDrunk implications
- If agents generate Kubernetes manifests, test KYAML formatting as an optional normalization step before review, policy checks, and GitOps reconciliation.
- Do not mandate KYAML globally until toolchain support, Helm/Kustomize diffs, developer ergonomics, and CI validators are tested on representative manifests.

### Quality notes
- InfoQ is secondary reporting over Kubernetes project material; validate against upstream docs before enforcing a formatting policy.

## 2026-09-15: Native histogram production and consumption

### Typed entities

project: Kubernetes; concept: native histogram; concept: dual exposition; library: component-base metrics.

### Claims and evidence

- The captured Kubernetes announcement says native histograms reach beta and are enabled by default in v1.37, using adaptive exponential buckets and bounded growth in component-base metrics. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-tldr-devops-kubernetes-v1-37-native-histograms-graduates-to-beta.md)
- It describes classic buckets remaining available alongside native spans for compatible collectors. Producing native data does not establish collector, query, dashboard, or alert compatibility across the entire telemetry path. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-tldr-devops-kubernetes-v1-37-native-histograms-graduates-to-beta.md)

### Explicit relationships

Native histograms use structured series; adoption depends-on compatible collection and query paths. Dual exposition supports transition and relates to [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official-project release summary, not live cluster verification. Expected cardinality or storage reductions remain unmeasured for HoneyDrunk. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which Kubernetes collectors, exposition formats, queries, and alerts can consume native histograms, and what workload measurements demonstrate useful storage or cardinality changes? See [[indexes/gaps]].


## 2026-09-22: AKS burst capacity retains separate workload and identity limits

### Typed entities

project: AKS; project: Azure Container Instances; concept: virtual node; concept: delegated subnet; concept: confidential workload policy; library: Helm.

### Claims and evidence

- Microsoft describes a newer virtual-node implementation using Helm, selectors, and tolerations to schedule selected AKS pods onto ACI alongside traditional pools. It requires a delegated subnet sized for peak addressing and describes up to 200 pods per virtual node. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-azure-aci-virtual-node-burst-capacity.md)
- Confidential-workload tooling derives policy from a deployment manifest; hardware isolation and attestation retain separate network and identity responsibilities. Traditional pools remain relevant for steady workloads and DaemonSets; ACI costs and platform limits still apply. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-azure-aci-virtual-node-burst-capacity.md)

### Explicit relationships

Burst scheduling uses virtual nodes; placement depends-on selectors, tolerations, subnet capacity, and feature compatibility. Confidential execution depends-on policy plus separate network/identity boundaries.

### Decision and quality notes

Vendor implementation account with an unsupported personal companion demo. Trial one bursty job and verify current limits, costs, and workload compatibility rather than replacing all pools. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which bursty AKS job fits ACI feature, addressing, identity, networking, and cost constraints, and how will its isolation policy and unsupported demo dependencies be validated? See [[indexes/gaps]].


## 2026-10-12: flux9s presents live Flux relationships with opt-in mutation

### Typed entities

project: flux9s; project: Flux Operator; project: Kubernetes; library: kube-rs; concept: Watch API; concept: read-only default.

### Claims and evidence

- The flux9s author announces version 1.0 with Watch API-driven resource views, a read-only startup mode, dependency graphs, reconciliation history, and FluxReport health views. FluxInstance and ResourceSet inventories feed downstream discovery; optional label-based CRD discovery exposes additional Flux ecosystem resources as view-only. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-flux9s-ga-flux-cluster-state-from-the-terminal.md)

### Explicit relationships

flux9s uses Kubernetes watches and Flux inventories; operational access depends-on kubeconfig authority. Graph inspection complements GitOps reconciliation.

### Decision and quality notes

Maintainer release account, not installation or cluster verification. A read-only interface default does not reduce the underlying credential permissions, and opting into mutation needs its own operational scope. No cluster access performed. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which Flux versions, watch/reconnect cases, inventory edges, log permissions, and least-privilege kubeconfig tests qualify a HoneyDrunk flux9s pilot? See [[indexes/gaps]].


## 2026-10-25: Release promotion retains verification history between rollout waves

### Typed entities

person: Jesse Suen; project: ApplicationSet Progressive Syncs; project: Rancher Fleet; project: OCM; concept: release promotion; concept: verification history; concept: blast radius.

### Claims and evidence

- Suen distinguishes GitOps synchronization and rollout sequencing from tracking an identified release, its verification history, and eligibility for the next cluster cohort. Existing tools already have wave/partition health gates; the argument is to assess the remaining promotion contract rather than assume every controller broadcasts blindly. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-scaling-gitops-with-release-promotion.md)
- The contributed account describes an unnamed fleet of over 200 clusters where validation took weeks and propagation about an hour. It proposes starting with a small group, requiring explicit checks before advancing, and keeping later groups on the previous version after failure. Those fleet sizes and timings are anecdotal context, not universal thresholds or a measured tool comparison. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-scaling-gitops-with-release-promotion.md)

### Explicit relationships

Release promotion uses version identity, cohort state, and retained evidence; safe rollout depends-on tested failure-to-advance behavior. See [[distributed-systems-patterns]] and [[github-actions-platform-operations]].

### Decision and quality notes

Practitioner/vendor-associated contributed guidance. Do not infer that a new promotion product is necessary if existing tooling satisfies the contract. Halt behavior is distinct from restoring databases, secrets, and in-flight effects after a failed wave. No cluster or release configuration was changed. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which release workflow records immutable version/cohort identity and verification history, proves failed-wave halting, and validates shared-state compatibility and recovery? See [[indexes/gaps]].


## 2026-11-02: GitOps fleet contracts need rendered diffs and reversible reconciliation

### Typed entities

project: Argo CD; library: ApplicationSet; library: Cluster API; library: Helm; concept: spoke-owned identity; concept: no-prune; concept: control-plane outage. file: raw/2026-11-02-rss-one-hub-34-clusters-lessons-from-a-gitops-control-plane-at-scale.md.

### Claims and evidence

- The practitioner describes one hub managing 34 clusters from a small per-cluster contract that derives applications, roles, DNS, and tags. Spokes control admission and workload identity; AWS uses short-lived cross-account access, while the Oracle registration still requires a vaulted stored credential. The second-provider exception is part of the model. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-one-hub-34-clusters-lessons-from-a-gitops-control-plane-at-scale.md)
- CI renders individual charts, app-of-apps against every cluster contract, cluster definitions, and referenced charts with exact values, then presents a target-branch manifest diff. Resource-preservation settings and no-prune cluster objects restrict destructive propagation; existing spoke workloads can continue during hub/Git outages while deployment changes stop. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-one-hub-34-clusters-lessons-from-a-gitops-control-plane-at-scale.md)
- Drift averages of 24.3 and 0.9 incidents per month use different measurement methods. Onboarding comparisons of 4.0 days across eight earlier clusters and 1.7 hours across eleven later clusters use different windows and also remove approvals. Neither supports a clean percentage improvement attributable solely to GitOps. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-one-hub-34-clusters-lessons-from-a-gitops-control-plane-at-scale.md)

### Explicit relationships

Fleet reconciliation depends-on explicit cluster contracts, spoke authority, whole-graph rendering, and deletion safeguards. A hub compromise inherits managed-fleet reach. See [[container-supply-chain-and-compliance]] and [[distributed-systems-patterns]].

### Decision and quality notes

Contributed first-person account with small, non-comparable samples. Useful design evidence for blast-radius limits and reviewable rendered changes; it does not establish a fleet-size threshold or that no-prune replaces backups or release promotion. No clusters, credentials, or infrastructure were touched. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which fleet tests render every effective cluster contract, verify spoke-owned identity and provider exceptions, bound deletion blast radius, and measure outage/onboarding/drift outcomes with consistent methods? See [[indexes/gaps]].


## 2026-11-12: Argo cost attribution lags syncs and depends on workload and price scope

### Typed entities

project: Cost Intelligence for Argo CD; project: OpenCost; project: Infracost; library: Helm; concept: application cost attribution; concept: lookback window; concept: platform RBAC. file: raw/2026-11-12-web-see-what-your-argo-cd-applications-cost.md.

### Claims and evidence

- The Octopus release account describes a community Apache-2.0 project that receives successful-sync notifications, queries the preceding 24 hours of managed-workload OpenCost data and projects observed hours onto a 30-day month. The measurement immediately after a sync mostly describes the previous version; full change exposure arrives later. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-see-what-your-argo-cd-applications-cost.md)
- Daily history is retained separately, with a stated 400-day default. OpenCost's same-cluster workload view excludes external cloud services unless separate Infracost estimates are supplied; shared/carbon figures sit outside the total and provider versus list pricing is visible. Mock OpenCost uses invented prices, not billing evidence. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-see-what-your-argo-cd-applications-cost.md)
- The early 0.1.0 release lists Argo CD 3.4-3.6, OpenCost 1.121.1+ and Helm 3.8+ requirements, only the local Argo/OpenCost cluster and potentially changing Helm values/schema. Git-managed Argo settings need committed configuration rather than relying on auto-patches that reconciliation can undo. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-see-what-your-argo-cd-applications-cost.md)
- The platform page exposes cross-team spend through a placeholder Application's visibility, potentially including a default readonly role; its access differs from the initially admin-only application tab. Rightsizing suggestions concern requests, not limits, and do not prove a safe reduction. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-see-what-your-argo-cd-applications-cost.md)

### Explicit relationships

Application attribution uses Argo resource ownership and OpenCost measurements; interpretation depends-on window, pricing and external-service scope. Access depends-on effective RBAC. See [[distributed-systems-patterns]].

### Decision and quality notes

Vendor-maintained early community project, explicitly unaffiliated with Argo/CNCF/OpenCost. Monthly projections and linear forecasts are estimates, not invoice reconciliation or causal proof of a release impact. No Helm install, database, cluster or permissions were changed; password-bearing shell examples are not copied. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which same-cluster cost replay reconciles workload ownership, 24-hour sync lag, sparse hours, actual pricing, external estimates and effective platform-page RBAC before trusting Argo cost attribution? See [[indexes/gaps]].


## 2026-11-25: AKS portal exposes Gateway API controller choice and route resources

### Typed entities

project: AKS; project: Application Routing with Gateway API; project: Application Gateway for Containers; concept: Gateway; concept: HTTPRoute. file: raw/2026-11-25-rss-enable-and-manage-gateway-api-on-azure-portal.md.

### Claims and evidence

- Microsoft describes an AKS Networking/Ingress profile portal flow for Application Routing with Gateway API or Application Gateway for Containers. Enabling either installs the managed Gateway API add-on prerequisite when absent; the profile exposes enabled controllers. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-enable-and-manage-gateway-api-on-azure-portal.md)
- Gateway and HTTPRoute resources are visible/manageable under Kubernetes resources, including listeners/backends. The portal experience helps inspection but does not prove controller equivalence, successful traffic routing or a safe migration from existing Ingress configuration. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-enable-and-manage-gateway-api-on-azure-portal.md)

### Explicit relationships

Portal enablement depends-on the selected controller and managed Gateway API prerequisites; application traffic uses configured listeners and routes. See [[distributed-systems-patterns]].

### Decision and quality notes

First-party portal feature article dated November 18; no AKS or routing configuration changed and no blanket GA/status assertion inferred beyond the capture. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which AKS/controller version verifies portal enablement, Gateway/HTTPRoute status, listener/backend behavior, RBAC and safe coexistence or rollback from current ingress? See [[indexes/gaps]].


## 2026-11-30: AKS AI hosting splits Foundry lifecycle from cluster operation

### Typed entities

project: AKS; project: Microsoft Foundry; project: AKS AI Manager; concept: pod sandbox; concept: GPU node pool; concept: preview availability; file: raw/2026-11-30-rss-run-models-and-agents-on-your-own-kubernetes-clusters-aks-at-microsoft.md.

### Claims and evidence

- Microsoft’s Ignite account labels Foundry open-weight deployment to owned AKS limited preview and hosted-agent public preview targeted for early December. The target date is not evidence the public preview has shipped; Foundry handles agent lifecycle while the operator retains cluster, networking, registry and storage duties. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-run-models-and-agents-on-your-own-kubernetes-clusters-aks-at-microsoft.md)
- The source describes Agent Sandbox, pod snapshots and a newer Kata runtime as previews, while managed GPU node pools are GA. Other GPU, confidential-node, recovery and Fleet capabilities carry distinct statuses; the umbrella announcement is not an all-GA feature set. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-run-models-and-agents-on-your-own-kubernetes-clusters-aks-at-microsoft.md)
- It says new managed-NAT clusters get StandardV2 where available, while existing clusters retain their gateway. Recovery and isolation features still require application-level validation and do not migrate every existing cluster automatically. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-run-models-and-agents-on-your-own-kubernetes-clusters-aks-at-microsoft.md)

### Explicit relationships

Governed agent hosting depends-on cluster operations and session isolation; GPU management uses pool-specific capabilities. See [[edge-ai-and-ai-infrastructure-2026]] and [[ai-coding-agent-security]].

### Decision and quality notes

First-party dated announcement updated November 23, not a current availability probe or security evaluation. No cluster, preview signup or workload was created. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which eligible AKS fixture verifies actual preview access, per-session isolation, snapshot privacy, workload identity, GPU compatibility, egress controls and recovery without assuming automatic existing-cluster upgrades? See [[indexes/gaps]].

## When a canary has enough traffic to judge

The example uses Istio weights to control exposure independently of replica counts. Argo Rollouts evaluates version-specific Datadog metrics because stable traffic can mask canary errors. The example’s error threshold is illustrative. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-rss-progressive-delivery-at-scale-reducing-deployment-risk-with-argo-rollo.md)

Entities: Argo Rollouts, Istio and Datadog (projects), canary promotion (decision).

Define what happens when the observation window has too few requests. Restoring traffic to stable leaves database changes and external effects in place.

## Protecting autoscaler decisions during a rollout migration

The analysis quotes Spotify reporting a reconciliation loop that repeatedly reduced capacity while login recovery traffic reached 200 times its prior level. The author suspects that an Argo CD rule for ignoring replica counts matched Deployments but missed Rollouts. The exact configuration and change order remain hypotheses.

Entities: Argo CD (project), Argo Rollouts (project), replica ownership (concept).

Relationship: Safe synchronization depends-on replica ownership.

Test each workload kind with the autoscaler above its minimum. Run both comparison and synchronization, then observe who writes the replica count over several cycles. Recovery depends on removing competing writes and allowing room for queued demand. Treat the reported surge as one incident observation.

confidence: 1 source, last-confirmed 2026-12-24 (secondary reconstruction quoting the incident report). [Source](../raw/2026-12-24-web-spotify-outage-kubernetes-controllers.md)

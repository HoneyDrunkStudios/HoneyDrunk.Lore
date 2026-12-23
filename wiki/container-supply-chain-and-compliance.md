# Container Supply Chain and Compliance

## Purpose

This page tracks container-image supply-chain evidence, SBOM quality, provenance, and regulatory compliance obligations that affect build and release workflows.

## 2026-06-28 compile additions: CRA and SBOM generation

### Source-backed claims
- Docker's CRA overview says the EU Cyber Resilience Act applies a horizontal cybersecurity baseline to products with digital elements sold in the EU, with vulnerability and severe-incident reporting obligations starting on 2026-09-11 and full enforcement on 2027-12-11. Source: `raw/2026-06-28-rss-docker-blog-eu-cyber-resilience-act-cra-overview.md`. confidence: 1 vendor/legal overview source, last-confirmed 2026-06-28.
- The same Docker source says commercial container images and runtimes distributed into the EU can qualify as products with digital elements, making SBOMs, vulnerability handling, support periods, secure defaults, provenance, and integrity controls operational requirements rather than optional hygiene. Source: `raw/2026-06-28-rss-docker-blog-eu-cyber-resilience-act-cra-overview.md`. confidence: 1 source, last-confirmed 2026-06-28.
- Docker's SBOM workflow source argues that build-time SBOM generation is usually more complete than post-build scanning because the generator sees resolved dependency graphs, package-manager state, and build context before artifacts are flattened. Source: `raw/2026-06-28-rss-docker-blog-sbom-generation-for-container-workflows.md`. confidence: 1 vendor source, last-confirmed 2026-06-28.
- The SBOM source defines useful SBOM output by completeness, accuracy, freshness, verifiability, and format compliance; loose or stale SBOM files are weaker than attestations bound to a specific image digest. Source: `raw/2026-06-28-rss-docker-blog-sbom-generation-for-container-workflows.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The SBOM generator itself is build attack surface because it can read source, dependency trees, and artifacts; generation tools should be pinned to immutable references, checksum-verified, monitored for advisories, and run in reproducible CI. Source: `raw/2026-06-28-rss-docker-blog-sbom-generation-for-container-workflows.md`. confidence: 1 source, last-confirmed 2026-06-28.

### Typed entities
- regulation: EU Cyber Resilience Act / CRA
- artifact: Software Bill of Materials / SBOM
- format: SPDX
- format: CycloneDX
- attestation: in-toto attestation
- standard/control: SLSA provenance
- artifact/control: OpenVEX
- product: Docker Hardened Images
- product: Docker Scout
- concept: build-time SBOM generation
- concept: post-build scanning
- date: 2026-09-11 CRA reporting obligations
- date: 2027-12-11 CRA full enforcement

### Explicit relationships
- CRA compliance depends-on vulnerability reporting, secure-by-design defaults, SBOM documentation, support periods, and conformity evidence.
- Build-time SBOM generation complements hardened base images by preserving resolved dependency and provenance evidence for application layers.
- Digest-bound attestations supersede detached SBOM files when consumers need to verify which artifact the SBOM describes.
- SBOM tooling depends-on the same supply-chain controls as other CI dependencies because compromised generators can falsify or leak build data.
- [[ai-coding-agent-security]] depends-on container supply-chain controls when agents create, modify, or publish deployable images.

### HoneyDrunk implications
- Inventory whether HoneyDrunk ships any container images, runtimes, or software products into the EU before 2026-09-11 so vulnerability-reporting clocks and support-period commitments are not discovered during an incident.
- Add build-time SBOM attestation and digest binding to the container pipeline backlog before treating SBOMs as compliance evidence.
- For high-impact images, prefer hardened, attestable base layers and verify OpenVEX/scanner behavior locally instead of assuming reduced CVE noise is correct.
- Pin SBOM generators and container-build actions to immutable references in release-capable workflows.

### Quality notes
- Docker is vendor-authored and promotes Docker products, but the compliance dates and SBOM-quality criteria are decision-useful for build-system planning.
- Legal applicability still needs counsel or compliance review before HoneyDrunk treats CRA obligations as confirmed for a specific product.
- Privacy filter: no secrets, customer data, internal hostnames, or exploit details were copied.

## 2026-07-05 compile additions: Argo CD source integrity and internal mTLS

### Source-backed claims
- InfoQ reports that Argo CD 3.5 release-candidate work adds repo-server internal mTLS, Git commit signature/source integrity validation before sync, and native ApplicationSet UI list/filter/detail/preview support. Source: `raw/2026-07-05-rss-tldr-devops-argo-cd-3-5-tightens-supply-chain-security-with-internal-m.md`. confidence: 1 trade/news source, last-confirmed 2026-07-05.
- The source says Argo CD Source Integrity can require valid Git signatures through Application spec or CLI configuration, closing a gap where tampered or unsigned manifests could otherwise be deployed if a repository was compromised. Source: `raw/2026-07-05-rss-tldr-devops-argo-cd-3-5-tightens-supply-chain-security-with-internal-m.md`. confidence: 1 source, last-confirmed 2026-07-05.
- The same source says impersonation and Source Hydrator moved to beta, improving audit trails for server operations and supporting dry-source/rendered-manifest separation in multi-repository GitOps patterns. Source: `raw/2026-07-05-rss-tldr-devops-argo-cd-3-5-tightens-supply-chain-security-with-internal-m.md`. confidence: 1 source, last-confirmed 2026-07-05.

### Typed entities
- product: Argo CD
- feature: repo-server mTLS
- feature: Source Integrity
- feature: ApplicationSet UI
- feature: impersonation
- feature: Source Hydrator
- concept: Git commit signature verification
- concept: GitOps supply chain

### Explicit relationships
- GitOps deployment security depends-on both transport security between controller components and source integrity for manifests.
- Source Integrity complements SBOM/provenance controls by verifying the Git source that drives cluster state before sync.
- Source Hydrator supports separation between unhydrated source templates and rendered manifests with different repository access controls.

### HoneyDrunk implications
- If HoneyDrunk adopts Argo CD, require source-signature policy, internal component trust model, ApplicationSet preview/review flow, and impersonation audit mapping before production use.
- For any GitOps-style agent deployment, keep dry source, rendered output, signer identity, and sync authority distinct in run receipts.

### Quality notes
- InfoQ is secondary trade reporting. Verify exact Argo CD version, API fields, and release status against primary Argo CD docs before implementation.

## 2026-08-26 compile additions: Docker Verified Publisher as agent-era provenance signal

### Source-backed claims
- Docker says Docker Verified Publisher applications are now self-serve through Docker Hub, while Docker still manually reviews each accepted publisher identity. Source: `raw/2026-08-26-rss-tldr-devops-docker-verified-publisher-apps-are-now-self-serve-3-minute.md`. confidence: 1 Docker vendor source, last-confirmed 2026-08-26.
- The Docker source frames publisher verification as a trust signal for machine-speed software selection across images, MCP servers, models, sandboxes, agents, and other Docker Hub content, but warns that consumers still need artifact review, digest pinning, provenance/signature checks, and CVE review. Source: `raw/2026-08-26-rss-tldr-devops-docker-verified-publisher-apps-are-now-self-serve-3-minute.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-08-26.
- Docker Verified Publisher analytics can expose which repositories and versions get adoption and which company domains pull them, making trusted distribution both a supply-chain and commercial-discovery surface. Source: `raw/2026-08-26-rss-tldr-devops-docker-verified-publisher-apps-are-now-self-serve-3-minute.md`. confidence: 1 vendor source, last-confirmed 2026-08-26.

### Typed entities
- program: Docker Verified Publisher / DVP
- registry: Docker Hub
- content type: container image
- content type: MCP server
- content type: model
- content type: sandbox
- content type: agent
- control: digest pinning
- control: provenance/signature verification
- artifact: publisher analytics report

### Explicit relationships
- Publisher verification complements artifact-level provenance, signatures, digest pinning, and vulnerability review; it does not supersede them.
- Agent-era software selection depends-on publisher identity because agents can choose dependencies, containers, MCP servers, and models faster than humans can manually inspect every option.
- Docker Hub distribution overlaps-with go-to-market analytics when pull domains and version trends are exposed to verified publishers.

### HoneyDrunk implications
- For container or MCP consumption, prefer verified publishers only as one input; still pin digests, inspect artifacts, review licenses, and scan vulnerabilities.
- If HoneyDrunk publishes Docker Hub content, evaluate DVP for trust/discoverability, but account for analytics privacy and commercial exposure before relying on pull-domain reports.

### Quality notes
- Docker is vendor-authored and commercial. The durable Lore claim is that publisher identity is a useful but incomplete supply-chain control.

## 2026-09-04 compile additions: registry worm controls and provenance limits

### Source-backed claims
- The Shai-Hulud pipeline-security source argues that package registries and infrastructure registries share a dangerous execution assumption: resolving and installing a package means running publisher-provided code with the privileges of the requesting developer machine or CI runner. Source: `raw/2026-09-04-rss-tldr-infosec-shai-hulud-whoever-controls-your-package-registry-control.md`; page: [[ai-coding-agent-security]]. confidence: 1 sponsored/security-practice source, last-confirmed 2026-09-04.
- The source says a later registry-worm variant used a legitimate signed release pipeline, creating valid provenance attestations for poisoned versions and demonstrating that attestation proves origin/build path but not whether the release should have happened. Source: `raw/2026-09-04-rss-tldr-infosec-shai-hulud-whoever-controls-your-package-registry-control.md`. confidence: 1 source, last-confirmed 2026-09-04.
- Recommended defensive posture includes pinning provider/module/package dependencies to immutable references, routing resolution through curated private registries, replacing standing CI/developer secrets with short-lived deployment credentials, and constraining runner egress to required registries/state backends/cloud APIs. Source: `raw/2026-09-04-rss-tldr-infosec-shai-hulud-whoever-controls-your-package-registry-control.md`. confidence: 1 source, last-confirmed 2026-09-04.

### Typed entities
- incident family: Shai-Hulud
- variant: ChainDrop
- registry: npm registry
- registry class: Terraform provider/module registry
- control: immutable reference pinning
- control: private allowlisted registry
- control: short-lived deployment credential
- control: runner egress allowlist
- standard/control: SLSA provenance

### Explicit relationships
- SLSA provenance complements source integrity but does not supersede release authorization review when an attacker controls legitimate publishing credentials.
- Registry consumption depends-on publisher trust, dependency immutability, credential scope, and runner egress together.
- CI runners and developer laptops overlap-with production security boundaries when they hold publish, registry, or cloud credentials.

### HoneyDrunk implications
- For release-capable workflows, require immutable pins for Terraform modules/providers, GitHub Actions, container bases, MCP packages, and npm dependencies where possible.
- Treat public registries as untrusted input unless HoneyDrunk controls an allowlisted mirror or review gate for the dependency class.
- Remove long-lived publishing/cloud credentials from CI runners before assuming package signatures or attestations are enough.

### Quality notes
- The source is sponsored and includes historical/incident narrative. Lore retained defensive controls and provenance-limit lessons, not malware mechanics.

## 2026-09-18: Build history can retain credentials beyond filesystem cleanup

### Typed entities

project: Baseten; project: GitHub; concept: container build history; concept: credential revocation; concept: least-privilege build identity.

### Claims and evidence

- Strix reports a broadly privileged GitHub token in the build history of an anonymously downloadable container image. The authors say the token originated in a 2023 build and retained repository administration and push access in July 2026; deleting a secret-bearing file would not remove its separate metadata copy. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-strix-container-history-secret-exposure.md)
- The report says Baseten restricted registry access and rotated the credential after disclosure. Its defensive guidance covers old tags, anonymous access, layers and configuration/history, secret mounts that do not persist consumed credentials, and narrow expiring build identities. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-strix-container-history-secret-exposure.md)

### Explicit relationships

Credential exposure can be caused by build-command expansion into image history. Recovery depends-on revocation as well as artifact cleanup; rebuilding an image cannot revoke previously copied credentials. See [[ai-coding-agent-security]].

### Decision and quality notes

Researcher-reported incident and remediation, not an independent assessment of current Baseten exposure. No credential material, exploit payload, or unnecessary infrastructure identifiers are included. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which old images, public registry paths, layers, and build-history records need secret scanning, and can exposed build identities be promptly revoked with narrow replacement permissions? See [[indexes/gaps]].


## 2026-09-27: Artifact trust requires build context and deployment verification

### Typed entities

project: Mandiant; concept: artifact provenance; concept: cache trust boundary; concept: workload identity; concept: deployment admission.

### Claims and evidence

- Mandiant describes developer endpoints, repositories, artifacts, runners, and deployment as connected trust boundaries. A valid signature can coexist with a compromised workflow; provenance verification should bind the artifact digest to the expected build identity and source context. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-ci-supply-chain-trust-boundaries.md)
- The guidance combines immutable action/image references, short-lived workload credentials, isolated single-use runners, and cache-write separation by trust level. Untrusted pull requests should not inherit deployment credentials or privileged runners; dependency screening and deployment admission checks complement initial acceptance. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-ci-supply-chain-trust-boundaries.md)

### Explicit relationships

Deployment admission uses artifact identity and build provenance; release trust depends-on runner, cache, repository, and publishing boundaries. See [[github-actions-platform-operations]] and [[ai-coding-agent-security]].

### Decision and quality notes

Defensive enterprise guidance, not evidence of a HoneyDrunk vulnerability. Package-age delays, scanner results, and signatures are partial controls. Consistent with the existing provenance-limit claim; no incident or safety guarantee is inferred. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Do HoneyDrunk release workflows isolate cache writes and untrusted PR execution, bind provenance to expected source/build identities, and verify the exact artifact at deployment admission? See [[indexes/gaps]].


## 2026-09-28: Storage reuse isolation includes existing disks and snapshot caches

### Typed entities

project: Cloudflare Containers; concept: thin-provisioned storage; concept: residual data; concept: snapshot cache; concept: remediation verification.

### Claims and evidence

- Cloudflare reports that uncleared reused storage blocks allowed partial writes to leave prior-tenant bytes readable even though containers ran in separate virtual machines. The report attributes the cross-tenant exposure to the storage reuse boundary. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-container-storage-reuse-isolation.md)
- Remediation included changing allocation behavior, replacing previously mapped disks, and clearing cached image snapshots. Researchers independently checked that the demonstrated technique stopped working, according to the report. Cloudflare reports no evidence of malicious exploitation within retained telemetry and says customers needed no configuration changes. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-container-storage-reuse-isolation.md)

### Explicit relationships

Uncleared block reuse caused residual-data exposure; the reported repair fixed the demonstrated path by addressing allocation and existing resources. Isolation depends-on storage lifecycle as well as VM boundaries. See [[ai-coding-agent-security]].

### Decision and quality notes

One vendor incident account; the reported researcher check is not a separately reviewed source. No-evidence-of-exploitation is limited by telemetry. Do not infer exposure of HoneyDrunk systems or a universal failure of VM isolation. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Do HoneyDrunk sandbox tests cover partial storage initialization, cross-tenant block reuse, existing disk mappings, and cached snapshots after an isolation fix? See [[indexes/gaps]].


## 2026-09-28: Provider provenance and remediation extend beyond dependency removal

### Typed entities

project: Aikido; project: Terraform; project: Go; concept: Graphalgo campaign; concept: package impersonation; concept: conditional payload; concept: credential recovery.

### Claims and evidence

- Aikido reports Graphalgo activity targeting Terraform providers and Go modules through look-alike identities and fabricated ecosystem sites. Some payloads activated only for particular inputs, so ordinary smoke tests could miss their behavior; manipulated commit dates could make packages appear older in downstream tooling. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-terraform-provider-supply-chain-defense.md)
- For affected systems, the researchers recommend host isolation, credential rotation, investigation of credential use, and rebuilding the environment. Removing the dependency alone may leave a separately launched payload active. These recommendations are attributed incident-response guidance, not evidence that any HoneyDrunk system is affected. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-terraform-provider-supply-chain-defense.md)

### Explicit relationships

Dependency trust depends-on namespace and repository provenance; recovery depends-on execution and credential scope as well as package removal. See [[dotnet-dependency-security-and-nuget]] for related dependency-review boundaries.

### Decision and quality notes

Researcher report; campaign scope and attribution are not independently reproduced. Defensive lessons only: no payloads, personal identifiers, or secrets promoted. Apparent age and plausible naming are not provenance evidence. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Do HoneyDrunk infrastructure workflows verify provider ownership, review dependency changes, isolate credentials, and retain enough execution evidence to investigate and rebuild after a compromised dependency? See [[indexes/gaps]].


## 2026-09-30: Containers Are No Longer a Security Boundary

### Typed entities

project: Linux; concept: shared kernel; concept: container isolation; concept: microVM.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-container-shared-kernel-isolation-risk.md) records the following attributed summary:

The authors describe a Linux AF_UNIX use-after-free vulnerability and explain why namespaces, cgroups, and syscall filtering still depend on the host kernel. A reachable kernel flaw can undermine container isolation and affect other workloads on the node. They advocate stronger isolation for sensitive or untrusted execution.

### Capture interpretation for HoneyDrunk

For HoneyDrunk agent workloads, review shared-kernel exposure and consider microVM isolation alongside patching and least privilege. The article’s broader assertion that attackers can escape containers at will is the authors’ threat-model argument, not a conclusion established for every runtime or configuration. No exploit instructions are retained in this capture.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Container isolation depends-on the host kernel; untrusted execution uses a threat-model-specific isolation boundary. See [[ai-coding-agent-security]].

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which HoneyDrunk untrusted workloads share a kernel, and what patching, privilege, and microVM checks match their threat model? See [[indexes/gaps]].


## 2026-10-10: Compromised publishing pipelines defeat provenance-only trust

### Typed entities

project: GMO Flatt Security; library: @subql/common; project: GitHub Actions; concept: trusted publishing; concept: lifecycle execution; concept: credential exposure.

### Claims and evidence

Flatt reports malicious @subql/common 5.8.3 publication through a compromised GitHub Actions trusted-publisher workflow on October 5. Its analysis describes execution both at install and import, persistent credential theft, and follow-on workflow abuse. Disabling lifecycle scripts limits install-time execution but does not prevent malicious import behavior. Provenance attests a build path rather than proving that a compromised path produced safe code. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-software-supply-chain-attack-on-subql-common-overview-and-response-gui.md)

### Explicit relationships

Trusted publishing depends-on pipeline integrity; incident recovery depends-on credential exposure assessment and host containment. See [[ai-coding-agent-security]].

### Decision and quality notes

Primary researcher/vendor early report, not independent reproduction or evidence that HoneyDrunk installed the package. No malicious endpoints, payloads, personal email, credential paths, or runnable exploit material promoted. Historical safe-version and npm-default/config claims are not current remediation instructions; verify the pinned client and upstream advisory before operational action. Source-specific claims remain provisional; derived queries add no independent support. Open question: Do HoneyDrunk lockfiles and installation/import logs show exposure to the reported package, and which protected-workflow, release-review, runner-isolation, and credential-recovery controls are verified? See [[indexes/gaps]].


## 2026-10-12: Tensorlake incident report adds persistence and recovery-order concerns

### Typed entities

project: StepSecurity; library: tensorlake; project: npm; project: GitHub Actions; concept: provenance; concept: endpoint persistence; concept: incident containment.

### Claims and evidence

- StepSecurity's October 8 report identifies tensorlake 0.5.144 as a malicious release published through its real repository with provenance. It describes developer-targeted install execution, credential theft, propagation, and persistence in agent/editor configuration. Its reported token-monitor component reacts destructively to credential rejection, making containment and credential-response sequencing an incident-specific concern. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-tensorlake-npm-package-compromised-a-worm-with-a-hostage-token-that-wi.md)

### Explicit relationships

Package trust depends-on source and release-path integrity beyond provenance; recovery depends-on understanding endpoint persistence. See [[ai-coding-agent-security]].

### Decision and quality notes

Single security-vendor incident report, not local exposure evidence or a current remediation runbook. Retain the reported affected version for investigation, but do not treat the historical fallback version as currently safe. No payload, destructive command, attacker endpoint, contact identifier, or credential material copied into wiki prose; no remediation executed. Source-specific claims remain provisional; derived queries add no independent support. Open question: Do HoneyDrunk dependency and endpoint records show the reported Tensorlake release or persistence, and what current incident guidance and verified containment state govern credential recovery? See [[indexes/gaps]].


## 2026-10-16: Credential ownership changes can expand registry authority

### Typed entities

project: Docker Hub; concept: personal access token; concept: account conversion; concept: credential ownership; concept: registry supply chain.

### Claims and evidence

- Docker reports that account-to-organization conversions reassigned PAT ownership without rotating the secret or requiring the named owner's consent. A holder could then use the transferred token with the target's registry permissions; Docker distinguishes this from web-console or password/MFA account takeover. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-docker-hub-security-advisory-personal-access-tokens-transferred-during.md)
- The advisory reports a September 30 fix removing transfers and October 8 deactivation of transferred tokens except explicit owner opt-outs. Its investigation found no evidence of exploitation, while acknowledging that unused transferred credentials leave no authentication-log trace. These are vendor findings, not proof that no exposure occurred. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-docker-hub-security-advisory-personal-access-tokens-transferred-during.md)

### Explicit relationships

Registry trust depends-on credential lifecycle and consent; reassigned credentials can undermine image provenance. See [[ai-agent-identity-and-workload-auth]].

### Decision and quality notes

First-party dated incident report. No HoneyDrunk exposure conclusion follows from this capture or an absent notification. Attack steps, account identifiers, and contact details are omitted; current incident guidance requires a separate refresh before response work. Source-specific claims remain provisional; derived queries add no independent support. Open question: Do HoneyDrunk registry records show converted accounts or transferred credentials, and do ownership-change tests prove consent, credential replacement, and audit coverage? See [[indexes/gaps]].

## 2026-11-09: Clean reputation lookups do not establish package safety

### Typed entities

project: OpenSourceMalware; project: VirusTotal; concept: lifecycle hook; concept: provenance; concept: unknown reputation; file: raw/2026-11-08-rss-why-conventional-reputation-feeds-miss-software-supply-chain-attacks.md.

### Source-backed claims

- OpenSourceMalware reports 450 network indicators queried at ingestion and 174 historical indicators across ten campaigns. The retrospective includes 107 payload hashes and 13 shared-service indicators; those populations/timing must stay separate from day-zero network findings. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-why-conventional-reputation-feeds-miss-software-supply-chain-attacks.md)
- The retrospective reports 124/174 unseen-or-zero-detection results and 131/174 when one/two detections also fall below the study threshold. Unknown/404 and scanned-clean have different evidentiary meaning. Selected-cohort results do not establish a universal SOC threshold or population-wide miss rate. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-why-conventional-reputation-feeds-miss-software-supply-chain-attacks.md)
- Proposed triage inspects lifecycle execution, release/publisher provenance, unexpected egress and accessible credentials rather than reputation alone. Shared legitimate hosting establishes neither maliciousness nor safety; authorized network activity requires context. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-why-conventional-reputation-feeds-miss-software-supply-chain-attacks.md)

### Explicit relationships

Package admission depends-on provenance and execution context; reputation enriches evidence rather than superseding behavior analysis. See [[ai-coding-agent-security]] and [[dotnet-dependency-security-and-nuget]].

### Decision and quality notes

Platform-authored selected-cohort study, not an independent test of all scanners. No benign control/false-positive comparison supports categorical scanner/perimeter wording. Scan-coverage discussion mixes 35 web endpoints with 27 domains; those denominators are distinct. Blanket install-time network-anomaly wording is treated as an investigation hypothesis. IOC destinations, payload hashes, account identities and runnable incident details are omitted. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which dependency-admission evaluation separates unknown from scanned-clean reputation, pins cohort/time/thresholds, includes benign controls and correlates provenance with lifecycle egress and credential exposure? See [[indexes/gaps]].


## 2026-11-27: Brewlet separates application artifacts from approved runtime generations

### Typed entities

project: Brewlet; project: Kubernetes; project: containerd; concept: RuntimeImage; concept: NodeProfile; concept: runtime rotation; file: raw/2026-11-26-rss-introducing-brewlet-manage-golden-images-at-platform-speed.md.

### Claims and evidence

- Microsoft introduces Brewlet as an experimental MIT-licensed project: application code/dependencies and launch metadata are packaged separately from a digest-pinned, platform-approved runtime offered on selected node pools. Admission, provisioning and a shim prepare ordinary container execution. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-introducing-brewlet-manage-golden-images-at-platform-speed.md)
- Rotation affects new containers; existing processes keep their starting runtime generation. Automatic restarts require both workload opt-in and the operator restart feature, and paused or constrained controllers can retain old generations. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-introducing-brewlet-manage-golden-images-at-platform-speed.md)
- A runtime change can replace interpreter or trust-store material without rebuilding the application artifact, but does not fix vulnerable libraries packaged with the application. Shared runtime files do not imply shared process heaps or writable filesystems; image volumes may be sufficient for simpler needs. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-introducing-brewlet-manage-golden-images-at-platform-speed.md)

### Explicit relationships

Runtime distribution uses platform-owned generations; patch completion depends-on workload replacement and compatibility verification. See [[kubernetes-platform-governance-and-cicd]].

### Decision and quality notes

Experimental vendor project, not a supported platform migration or demonstrated isolation assessment. No cluster changes, runtime pull or rollout occurred. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which disposable pool test verifies digest/identity admission, application compatibility, opted-in and paused rollouts, trust-store changes, app-owned dependency exposure and generation rollback? See [[indexes/gaps]].


## 2026-12-02: Docker VMM reports workload-specific gains and an incremental default rollout

### Typed entities

project: Docker Desktop; library: Docker VMM; concept: bind mount; concept: memory reclamation; file: raw/2026-12-01-rss-announcing-docker-vmm-ga.md.

### Claims and evidence

- Docker announces VMM GA in Desktop 4.101 for macOS, Windows x86 and Linux, with a standalone managed VM and memory reclamation. Existing installations retain their backend unless switched; alternative backends remain supported. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-announcing-docker-vmm-ga.md)
- Reported speedups compare specific bind-mount and VM-disk tasks on two machines with fixed VM allocation. Windows source files were on the Windows drive; the article itself says WSL filesystem placement is faster for WSL 2. These figures do not establish overall application throughput, Linux performance or local agent containment. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-announcing-docker-vmm-ga.md)

### Source interpretation resolution

Preserved source framing (paraphrased): The enablement section describes VMM as the default for new installs with GA.

superseded-by: [qualified interpretation](#resolution-2026-12-02-docker-vmm-rollout); timestamp: 2026-12-02T09:06:26-05:00; reason: The more specific constraints in the same source narrow the broader wording.

<a id="resolution-2026-12-02-docker-vmm-rollout"></a>

Selected interpretation: The introduction explicitly describes a gradual transition for new installs and no automatic change for existing users. Select that narrower rollout interpretation; GA alone does not prove every new installation already uses VMM. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-announcing-docker-vmm-ga.md)

### Explicit relationships

Container performance depends-on backend, host filesystem placement and workload; isolation depends-on the VM boundary plus mount/network policy. See [[ai-coding-agent-security]].

### Decision and quality notes

First-party performance report; hardware-specific figures stay provisional. No backend changed. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which pinned host/backend fixture compares equivalent source placement, cold/warm I/O, memory reclamation, integration tests and denied host access? See [[indexes/gaps]].

## Checking the Python packages in a running deployment

In the Linux Python preview, Secure Build uses the latest deployment’s package inventory to report critical advisories. Affected packages and advisory counts measure different things. One package can account for several findings. The CLI can return a cached report, and its table shows at most 20 findings.

Entities: Azure App Service (project), GitHub Advisory Database (project), requirements.txt (file).

Match deployment ID and scan time before acting. After an advisory or a redeploy, request a fresh scan and inspect the full JSON. Keep broader severity checks in CI. If the report lists no fix, verify the advisory before choosing mitigation or replacement.

confidence: 1 source, last-confirmed 2026-12-23 (Microsoft preview notice). [Source](../raw/2026-12-23-rss-azure-app-service-secure-build-python.md)

# .NET Dependency Security and NuGet

## Decision-useful summary
.NET 10 makes NuGet dependency/audit output more actionable by enabling transitive auditing (`NuGetAuditMode=all`) and package pruning by default for `net10.0+` projects. Package pruning removes redundant platform-provided packages from the restore graph when the target framework's runtime libraries already supply them, reducing false-positive vulnerability reports and restore noise. For HoneyDrunk, this is directly relevant to SDK/service upgrades and agent-generated dependency changes: audit fewer phantom transitive CVEs, but still validate multi-targeting and direct references before deleting packages. [source: raw/2026-05-19-rss-net-blog-nuget-package-pruning-cleaner-dependencies-and-actionable-vul.md]

## Claims
- In .NET 10, `NuGetAuditMode` defaults to `all`, so NuGet audits transitive dependencies by default; package pruning is enabled by default for projects targeting .NET 10 or later. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-net-blog-nuget-package-pruning-cleaner-dependencies-and-actionable-vul.md]
- Package pruning removes transitive packages from the restore graph when the .NET Runtime Libraries already provide the package/version range for the target framework; pruned packages are not downloaded, do not appear in restore outputs, and are not reported as transitive audit dependencies. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-net-blog-nuget-package-pruning-cleaner-dependencies-and-actionable-vul.md]
- Direct `PackageReference` items in the pruning range are not silently deleted; NuGet applies `PrivateAssets='all'` and `IncludeAssets='none'`, and raises `NU1510` when a direct reference can be removed for every target framework. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-net-blog-nuget-package-pruning-cleaner-dependencies-and-actionable-vul.md]
- Microsoft reports telemetry where .NET 10 defaults produce 70% fewer transitive vulnerability reports, measurably higher restore success, and up to 50% per-project restore-time reduction where pruning applies; these are vendor telemetry claims and should be verified locally. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-net-blog-nuget-package-pruning-cleaner-dependencies-and-actionable-vul.md]
- If any target framework in a multi-targeted project is `net10.0` or later, package pruning applies to all target frameworks in that project, so multi-targeted libraries need extra restore/audit review. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-net-blog-nuget-package-pruning-cleaner-dependencies-and-actionable-vul.md]

## Typed entities
- ecosystem: .NET
- tool: NuGet
- feature: NuGet Package Pruning
- property: `RestoreEnablePackagePruning`
- property: `NuGetAuditMode`
- warning: `NU1510`
- target framework: `net10.0`
- concept: transitive dependency audit
- concept: false-positive vulnerability report
- package: `System.Text.Json`
- package: `System.Text.Encodings.Web`
- package: `System.Formats.Asn1`
- file: raw/2026-05-19-rss-net-blog-nuget-package-pruning-cleaner-dependencies-and-actionable-vul.md

## Explicit relationships
- NuGet Package Pruning uses .NET Runtime Libraries package lists to decide which dependencies are platform-provided.
- `NuGetAuditMode=all` depends-on pruning to keep expanded transitive audit output actionable instead of noisy.
- `NU1510` identifies direct package references that can be removed, but deletion depends-on target-framework review.
- Multi-targeted projects can be affected across all TFMs when any TFM is `net10.0+`.
- [[microsoft-dotnet-ai-stack]] and [[dotnet-runtime-and-mobile-2026]] depend-on cleaner NuGet restore/audit behavior when adopting .NET 10/11-era platform packages.

## HoneyDrunk implications
- For .NET 10+ projects, treat a newly quieter NuGet audit as “less graph noise,” not proof that dependency risk disappeared; inspect remaining transitive warnings as higher-signal.
- Add a dependency-cleanup pass after net10 upgrades: remove direct packages flagged by `NU1510` only after confirming every TFM/runtime path is covered.
- Watch agent-generated package edits: agents may add redundant platform packages that pruning later hides; keep dependency policy explicit in repo docs/analyzers.

## Confidence and quality notes
- Quality posture: decision-usable for upgrade planning and dependency-audit policy. Vendor telemetry claims need local measurement.
- Privacy filter: no private project/package inventory copied.

## 2026-05-26 cross-ecosystem note

- npm 11.15.0 staged publishing and install-source allowlist flags are not NuGet features, but they reinforce the same dependency-security posture: package publication should use short-lived trusted identity plus human approval for release, and package installation should restrict nonregistry sources by default where possible. confidence: 1 GitHub changelog source, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-tldr-infosec-staged-publishing-and-new-install-time-controls-for-npm-2.md; page: [[ai-coding-agent-security]]]

Typed entities added: ecosystem: npm; control: staged publishing; control: install source allowlist.

Relationship added: npm staged publishing complements OIDC trusted publishing; install-source allowlists complement package cooldown/proxy and NuGet audit/pruning by reducing dependency-source ambiguity.

## 2026-08-12 cross-reference note

- Microsoft August 2026 servicing updates include security fixes for .NET 10.0.11, 9.0.19, and 8.0.30 across information disclosure, security feature bypass, denial of service, elevation of privilege, and remote code execution classes. confidence: 1 Microsoft servicing source, last-confirmed 2026-08-12. [source: raw/2026-08-12-web-dotnet-framework-august-2026-servicing-updates.md; page: [[dotnet-runtime-and-mobile-2026]]]

Typed entities added: runtime: .NET 10.0.11; runtime: .NET 9.0.19; runtime: .NET 8.0.30; concept: runtime servicing inventory.

Relationship added: runtime servicing complements NuGet audit because project security posture depends on both package graph and installed/shared runtime patch level.

## 2026-08-13 compile additions: NuGet API key lifetime reduction

### Source-backed claims
- Microsoft says new NuGet.org API keys will be limited to a 30-day maximum duration starting 2026-08-17, and new 365-day API keys will no longer be available. Source: `raw/2026-08-13-web-strengthening-nuget-supply-chain-security-reducing-api-key-lifetime-ne.md`. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-13.
- Microsoft says NuGet.org API keys created before 2026-08-17 will expire on 2026-11-01, so existing package-publishing automation needs inventory and rotation or migration before that date. Source: `raw/2026-08-13-web-strengthening-nuget-supply-chain-security-reducing-api-key-lifetime-ne.md`. confidence: 1 source, last-confirmed 2026-08-13.
- The source recommends NuGet Trusted Publishing, where CI authenticates to NuGet.org with OIDC and NuGet issues short-lived publishing credentials for the operation rather than relying on long-lived repository secrets. Source: `raw/2026-08-13-web-strengthening-nuget-supply-chain-security-reducing-api-key-lifetime-ne.md`; page: [[ai-coding-agent-security]]. confidence: 1 source, last-confirmed 2026-08-13.

### Typed entities
- ecosystem: NuGet.org
- credential: NuGet API key
- control: NuGet Trusted Publishing
- protocol: OpenID Connect / OIDC
- date: 2026-08-17 new API key lifetime change
- date: 2026-11-01 pre-change key expiration

### Explicit relationships
- NuGet Trusted Publishing supersedes long-lived NuGet API keys for supported CI publishing workflows.
- Shorter API key lifetime reduces disclosure blast radius but depends-on automation that can rotate keys safely when OIDC is not available.
- Package publishing credentials complement package-graph auditing because compromised publishing can create malicious versions even when dependencies are otherwise clean.

### HoneyDrunk implications
- Inventory any HoneyDrunk NuGet publishing workflows before 2026-08-17 and migrate GitHub Actions/GitLab workflows to Trusted Publishing where possible.
- If an API key remains necessary, scope it narrowly, rotate within 30 days, keep it out of logs, and confirm expiration alerts reach an actively monitored account.

### Quality notes
- Microsoft source is authoritative for NuGet.org policy direction. Verify current Trusted Publishing provider support before changing release pipelines.


## 2026-09-19: Routine dependency batches require a separate security path

### Typed entities

project: Dependabot; project: GCToolkit; concept: routine version update; concept: security update; concept: ecosystem coverage.

### Claims and evidence

- GitHub’s GCToolkit example groups routine version updates by ecosystem and reduces cadence to weekly or monthly to reduce review and CI repetition. Every shipped ecosystem needs coverage; large groups can be split by role or update type. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-dependabot-routine-security-cadence.md)
- Routine schedules and ordinary groups do not establish vulnerability-driven security-update cadence. Dependency graph, Dependabot alerts, and security updates must be enabled for the assumed security path. The article also discusses cooldowns and repeated dependencies across monorepo directories. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-dependabot-routine-security-cadence.md)

### Explicit relationships

Maintenance batching uses ecosystem-specific groups; security response depends-on a separately enabled vulnerability-update path. This complements NuGet auditing rather than replacing it.

### Decision and quality notes

Cross-ecosystem vendor guidance. Exact configuration support and group failures need repository-level checks; a quieter queue alone does not demonstrate reduced risk. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Do all shipped HoneyDrunk ecosystems have routine-update coverage and separately enabled dependency graph, alerts, and security updates, with reviewable groups and failure visibility? See [[indexes/gaps]].


## 2026-09-22: Generated public APIs retain runtime dependency contracts

### Typed entities

person: Andrew Lock; library: NetEscapades.EnumGenerators; concept: generated public API; concept: PrivateAssets; concept: ExcludeAssets; concept: metapackage.

### Claims and evidence

- Lock's March design account traces consumer failures to generated public methods referencing option types from an attribute assembly whose runtime assets consumers had excluded. PrivateAssets controls propagation while ExcludeAssets controls inclusion; hiding tooling does not remove public API type dependencies. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-dotnet-generator-runtime-dependency-boundaries.md)
- The described remedy separates generator and optional runtime packages with a convenience metapackage. Generator-only use can emit enum-specific options; including the runtime package enables shared types. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-dotnet-generator-runtime-dependency-boundaries.md)

### Explicit relationships

Generated API consumption depends-on referenced runtime types. Runtime-asset exclusion caused downstream failures; separating generator and runtime packages fixed the described packaging boundary.

### Decision and quality notes

Historical beta-era practitioner account, not current package-release verification. Inspect emitted signatures and test packed-library consumers for each supported target. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which generated public signatures expose runtime option or attribute types, and do packed-library consumer tests cover PrivateAssets, ExcludeAssets, and generator-only versus shared-runtime packages? See [[indexes/gaps]].


## 2026-09-26: NuGet author-certificate rotation preserves trust for older signatures

### Typed entities

project: NuGet; project: Microsoft; concept: trusted-author allowlist; concept: certificate fingerprint; concept: NU3034; file: nuget.config.

### Claims and evidence

- Microsoft announces a new NuGet author-signing certificate starting September 23, 2026. Explicit trusted-author allowlists and verification commands pinning Microsoft fingerprints are the affected cases; packages already signed retain their original signatures. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-nuget-microsoft-signing-certificate-rotation.md)
- The captured migration guidance adds the new certificate while retaining older accepted certificates and checks every applicable nuget.config scope. Otherwise newly signed packages can fail with NU3034. Projects without explicit author-fingerprint restrictions are described as unaffected. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-nuget-microsoft-signing-certificate-rotation.md)

### Explicit relationships

Pinned package verification depends-on accepted signer certificates across configuration scopes. Certificate rotation uses overlapping trust for existing signed artifacts; it is distinct from NuGet publishing API-key lifetime.

### Decision and quality notes

Official dated migration record. Consult the original for exact fingerprints and trust commands, then validate old and newly signed packages; no fingerprint or policy change is invented here. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which HoneyDrunk CI and developer NuGet scopes pin Microsoft author fingerprints, and do both old and newly signed packages verify after the trust-policy migration? See [[indexes/gaps]].


## 2026-10-16: October servicing capture is a versioned patch-discovery record

superseded-by: [October out-of-band patch evidence](dotnet-runtime-and-mobile-2026.md#2026-10-27-october-out-of-band-servicing-advances-patch-levels-and-the-net-11-release-stage); timestamp: 2026-10-27T10:10:17-04:00; reason: The newer official October 25 announcement lists 8.0.33, 9.0.22, and 10.0.14 and says two October 13 fixes were incomplete. The earlier release matrix is preserved as history, not evidence of complete remediation.

### Typed entities

project: .NET; project: .NET Framework; concept: runtime servicing; concept: security advisory; concept: deployment inventory.

### Claims and evidence

- Microsoft lists .NET 10.0.13, 9.0.21, and 8.0.32 in the October servicing announcement, covering security and non-security fixes. The capture links detailed release/security information and separate .NET Framework updates without including enough advisory detail to establish severity or affected configurations. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-net-and-net-framework-october-2026-servicing-releases-updates.md)

superseded-by: [2026-11-11-november-servicing-distinguishes-runtime-package-and-generated-code-remediation](#2026-11-11-november-servicing-distinguishes-runtime-package-and-generated-code-remediation); timestamp: 2026-11-11T08:39:34-05:00; reason: The newer November 10 release matrix advances captured patch levels and distinguishes package/generated-code remediation. Earlier October history remains, including its intervening out-of-band update.

### Explicit relationships

Patch assessment depends-on deployed runtime/package inventory and primary advisories; local SDK updates do not establish deployment remediation. See [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

Official dated release matrix. These are captured versions, not an evergreen latest-version recommendation or proof of HoneyDrunk patch status. Earlier servicing entries remain historical snapshots; no CVE count or severity is invented. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which deployed HoneyDrunk runtimes and self-contained artifacts are affected by the October advisories, and what rebuild, regression, and rollout evidence confirms remediation? See [[indexes/gaps]].


## 2026-10-23: Package integrity depends on trusted evidence and enforced verification

### Typed entities

project: Trail of Bits; project: NuGet; project: Sigstore; project: Go checksum database; concept: lockfile hash; concept: signer identity; concept: repository compromise.

### Claims and evidence

- Trail of Bits tests 25 dependency managers against simulated malicious repository responses while keeping private signing keys uncompromised. Its findings separate content-hash enforcement, repository/developer signatures, identity-based attestations, and transparency logs. A hash learned only from the compromised server or a signature never checked is not equivalent to independently trusted verification. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-package-managers-have-an-integrity-problem.md)
- The tested ecosystems differ in whether default install paths enforce stored hashes, require extra configuration, or treat hashes as identifiers. The NuGet discussion makes lockfile and signer policy explicit configuration questions. Trusted publishing may mean repository authentication without artifact attestation; signer identity and release version are separate trust decisions. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-package-managers-have-an-integrity-problem.md)
- The experiment is one package, version, and platform per manager, including less common Ubuntu configurations for some tools. A lockfile's presence does not establish cryptographic enforcement, and a verified signature does not prove that signed code is benign. Registry signing also retains trust in the registry signing authority. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-package-managers-have-an-integrity-problem.md)

### Explicit relationships

Package integrity depends-on trusted hashes/identities and fail-closed verification; provenance uses signatures and transparency evidence. See [[container-supply-chain-and-compliance]] and [[ai-coding-agent-security]].

### Decision and quality notes

Original research report with bounded threat model; captured findings are historical observations, not a live vulnerability matrix or universal default-policy claim. Author-key compromise and secure package-manager updates lie outside parts of the experiment. Do not adopt its broad NuGet signature wording or Windows execution-policy footnote as verified security guarantees. Pinned positive/negative restore tests and current official docs are needed before policy changes. No package feed or trust setting was changed. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which pinned restore paths reject tampered content, missing/untrusted signatures, changed lockfiles, and wrong attestation identities while preserving intended update and certificate-rotation behavior? See [[indexes/gaps]].


## 2026-10-27: Brotli exposure follows actual decompression paths and bundled dependencies

### Typed entities

project: Brotli; project: Node.js; project: Bun; project: Envoy; concept: CVE-2026-111497; concept: transitive decompression; decision: artifact-level patch verification.

### Claims and evidence

- Wiz describes an out-of-bounds write in the Brotli decoder reached by processing attacker-controlled compressed input. Exposure includes direct APIs and automatic decompression of fetched responses; merely finding an installed runtime does not establish an exploitable path. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-broccoli2shell-everything-you-need-to-know-about-the-critical-brotli-d.md)
- The captured matrix spans upstream/backported Brotli libraries and multiple downstream runtimes and proxies. Its recommended remediation includes rebuilding bundled or statically linked artifacts, redeploying containers, restarting processes, and checking the loaded component; temporary decompression restrictions do not replace patching. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-broccoli2shell-everything-you-need-to-know-about-the-critical-brotli-d.md)

### Explicit relationships

Runtime exposure depends-on untrusted-input reachability and the loaded decoder. Patch closure depends-on rebuilt artifacts as well as package inventory. See [[dotnet-runtime-and-mobile-2026]] and [[container-supply-chain-and-compliance]].

### Decision and quality notes

Security-vendor synthesis. Cloud prevalence percentages describe Wiz observations, not HoneyDrunk exposure. Exact downstream patch tables are a dated discovery lead requiring vendor-specific confirmation before action; no patch or exploit was run. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which deployed artifacts actually decompress untrusted Brotli input, and which loaded-library, rebuild, restart, and regression evidence closes each affected path? See [[indexes/gaps]].

## 2026-11-11: November servicing distinguishes runtime, package and generated-code remediation

### Typed entities

project: .NET servicing; library: System.Formats.Cbor; concept: Identity scaffolding; concept: generated application; decision: packaging-specific security remediation. file: raw/2026-11-11-rss-net-and-net-framework-november-2026-servicing-updates.md.

### Claims and evidence

- The November 10 Microsoft capture lists .NET 11.0.0, 10.0.15, 9.0.23 and 8.0.34, with version-specific security advisories and separate .NET Framework resources. The table spans runtime, ASP.NET and Visual Studio components; a version appearing there does not establish that every deployment has every listed exposure. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-net-and-net-framework-november-2026-servicing-updates.md)
- For CVE-2026-118747 the capture requires a separate System.Formats.Cbor package update; the .NET 9 package fix is 9.0.24 rather than runtime 9.0.23. Runtime installation alone is insufficient for an application carrying the affected package. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-net-and-net-framework-november-2026-servicing-updates.md)
- For CVE-2026-118741 the source requires updated Identity scaffolding/templates or their SDK and correction, rebuild and redeployment of previously generated applications. Updating templates or the host runtime does not retroactively repair generated code. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-net-and-net-framework-november-2026-servicing-updates.md)

### Explicit relationships

November servicing supersedes older captured patch-level guidance; remediation depends-on deployed packages and generated source as well as runtime. See [[dotnet-runtime-and-mobile-2026]].

### Decision and quality notes

Official servicing summary, not an advisory-by-advisory exposure assessment or live package inventory. No severity, exploitability or fix completeness is inferred beyond the capture. The existence of final .NET 8/9 servicing artifacts does not extend their captured end-of-support date. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which deployed artifact inventory verifies November runtime patches, explicit Cbor package fixes and repaired Identity-generated code across framework-dependent, self-contained and container releases? See [[indexes/gaps]].


## 2026-11-19: Staged publication separates artifact upload from public release

### Typed entities

project: NuGet.org; project: NuGet Trusted Publishing; concept: staging-only permission; concept: promotion; concept: non-atomic group; file: raw/2026-11-19-rss-introducing-staged-publishing-on-nuget-org.md.

### Claims and evidence

- Microsoft describes staging-only keys or Trusted Publishing policies that can submit artifacts but cannot normal-push them publicly. An authorized two-factor-enabled web session promotes validated packages; this is not a fresh two-factor challenge per action. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-introducing-staged-publishing-on-nuget-org.md)
- Staging is not a private restore feed, and group promotion is not atomic across package distribution. Owner-scoped visibility, expiration, independent failures and dependency availability need release planning. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-introducing-staged-publishing-on-nuget-org.md)
- The article shows basic stage push support in .NET 11 RC2; listing/group command examples are roadmap syntax, while promotion remains a website action. These are captured version claims, not proof of current SDK commands. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-introducing-staged-publishing-on-nuget-org.md)

### Explicit relationships

Release preparation uses staging; publication depends-on explicit promotion and artifact validation. See [[github-actions-platform-operations]] and [[ai-coding-agent-security]].

### Decision and quality notes

Primary announcement, no package upload, permission or promotion test. No registry, account or workflow settings changed; external review guidance does not override local publishing rules. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which staging rehearsal verifies owner/permission denial, immutable artifacts, expiration, individual failures and dependency restore timing before group promotion? See [[indexes/gaps]].

## 2026-11-20: Template signature enforcement depends on source, SDK and platform policy

### Typed entities

project: .NET SDK; project: NuGet; concept: template package; concept: signatureValidationMode; concept: repository signing; concept: certificate trust; file: raw/2026-11-20-web-template-package-installation-verifies-nuget-signatures.md.

### Claims and evidence

- The compatibility note lists signature verification for downloaded NuGet-source templates in SDK 8.0.134/8.0.428, 9.0.124/9.0.321, 10.0.115/10.0.404 and 11.0.100. When enabled, verification failure prevents installation and force does not bypass it. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-template-package-installation-verifies-nuget-signatures.md)
- Unsigned acceptance depends on signatureValidationMode and repository allRepositorySigned policy. Verification is always enabled on Windows, enabled by default with an opt-out on Linux, and disabled by default with an opt-in on macOS in this captured documentation. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-template-package-installation-verifies-nuget-signatures.md)
- Installing a local nupkg or folder is outside this downloaded-package verification path. Trust-store failures differ from tamper/signature failures; a valid signature establishes neither benign template code nor permission to run it. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-template-package-installation-verifies-nuget-signatures.md)

### Explicit relationships

Template installation depends-on SDK, source, platform and signature policy; integrity verification uses trusted certificates. See [[ai-coding-agent-security]] and [[container-supply-chain-and-compliance]].

### Decision and quality notes

Official compatibility capture updated November 12, publication date unknown. It narrows generic NuGet assumptions without replacing the earlier bounded integrity research. No templates installed or trust settings changed. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which pinned SDK/OS/feed/local-package matrix rejects tampered or policy-disallowed templates, verifies force behavior and diagnoses certificate-store failures without weakening signature policy? See [[indexes/gaps]].

## NuGet fallback version selection in .NET 11

Microsoft documents that .NET 11 restore uses configured package sources to find the lowest higher version when the requested version is missing. A higher version available only in the global packages folder no longer qualifies. An exact cached match remains usable even if no configured source has it. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-web-restore-doesn-t-search-the-global-packages-folder-for-a-higher-package.md)

Entities: NuGet (project), package restore and global packages folder (concepts).

Evidence limit: Compatibility guidance. The examples distinguish a higher version on a feed (NU1603) from no eligible higher version (NU1102).

## Coordinating Linux restores across SDK versions

The compatibility note places the Linux lock directory change at SDK 11.0.200. NuGet moves the default from a per-user scratch path under `/tmp` to `~/.nuget/locks`. Concurrent restores sharing package files can use different locks across that boundary. The `NUGET_SCRATCH` setting overrides both defaults and names the parent of locks. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-web-nuget-locks-directory-moved-on-linux.md)

Entities: NuGet (project), shared cache locks (concept).

Coordination depends on all writers resolving the same lock directory. Check the SDK running restore separately from the project target framework.

## Diagnosing missing JSON assemblies in VSTest

Microsoft’s .NET 11 notice documents removal of the transitive Newtonsoft.Json dependency from Microsoft.NET.Test.SDK. A project that used the undeclared types can fail at compile time. An adapter or collector that relied on the runner’s copy can compile and then fail on load. VSTest uses System.Text.Json on .NET and JSONite on .NET Framework.

Entities: VSTest (project), Microsoft.NET.Test.SDK and Newtonsoft.Json (libraries), runtime assets (concept).

Declare the dependency in the project or extension that uses it and include its runtime assets. Test discovery and collector startup from clean output. The notice also removes public communication APIs including `Message.Payload`. Restoring a package cannot recreate those APIs. See [[dotnet-runtime-and-mobile-2026]].

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-web-dotnet-vstest-newtonsoft-json.md)

Earlier claim · Test projects could use the copy of Newtonsoft.Json supplied by the test SDK without declaring it.

> superseded-by: [Detailed evidence](../raw/2026-12-19-web-dotnet-vstest-newtonsoft-json.md) · 2026-12-19T09:07:20-05:00 · Microsoft documents the removal in .NET 11. Check both compile-time references and packaged runtime assets when moving to the affected toolchain.

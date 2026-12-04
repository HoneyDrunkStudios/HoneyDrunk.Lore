# Post-Quantum Security and Cryptography

## Purpose

Track post-quantum cryptography adoption signals that affect HoneyDrunk infrastructure, developer machines, SSH/TLS/VPN choices, and agent-runner security posture.

## 2026-06-22 compile additions: SSH, TLS, and VPN readiness

### Source-backed claims
- Brandon Rozek's post frames post-quantum adoption around harvest-now/decrypt-later risk: encrypted traffic captured today may be decrypted later if classical key exchange remains vulnerable to future quantum computers. Source: `raw/2026-06-22-rss-brandonrozek-com-on-post-quantum-security-adoption.md`. confidence: 1 practitioner source, last-confirmed 2026-06-22.
- The source identifies hybrid SSH key exchange `mlkem768x25519-sha256` in OpenSSH as an adoption path, and notes that newer OpenSSH clients warn when a server does not offer post-quantum key exchange. Source: `raw/2026-06-22-rss-brandonrozek-com-on-post-quantum-security-adoption.md`. confidence: 1 practitioner source, last-confirmed 2026-06-22.
- The source identifies hybrid TLS key exchange `X25519MLKEM768` and says Firefox/Chrome support has existed since 2024; current browser/server support and Cloudflare traffic percentages should be rechecked before operational decisions. Source: `raw/2026-06-22-rss-brandonrozek-com-on-post-quantum-security-adoption.md`. confidence: 1 practitioner source, last-confirmed 2026-06-22.
- WireGuard is not post-quantum by default in this source. A static `PresharedKey` can add a post-quantum-ish layer if generated out of band, while Rosenpass is presented as a way to rotate WireGuard pre-shared keys more frequently. Source: `raw/2026-06-22-rss-brandonrozek-com-on-post-quantum-security-adoption.md`. confidence: 1 practitioner source, last-confirmed 2026-06-22.

### Typed entities
- concept: post-quantum cryptography / PQC
- threat: harvest-now/decrypt-later
- protocol/tool: OpenSSH
- key exchange: `mlkem768x25519-sha256`
- protocol: TLS
- key exchange: `X25519MLKEM768`
- protocol/tool: WireGuard
- field: `PresharedKey`
- tool: Rosenpass

### Explicit relationships
- Harvest-now/decrypt-later risk depends-on the confidentiality lifetime of captured traffic.
- Hybrid SSH and TLS key exchange combine classical and post-quantum components to reduce migration risk while preserving compatibility.
- WireGuard pre-shared keys complement classical WireGuard handshakes but static keys do not provide the same forward-secrecy posture as regularly rotated keys.
- PQC adoption does not supersede ordinary certificate, key-management, patching, and endpoint controls.

### HoneyDrunk implications
- Inventory SSH servers/clients, TLS endpoints, and WireGuard/VPN usage before treating PQC as done or irrelevant.
- Prioritize systems where captured traffic has long confidentiality lifetime: private repos, credentials, legal/business documents, and source snapshots.
- Verify current OpenSSH, browser, server, CDN, and VPN support before changing defaults; PQC support is moving quickly.

### Quality notes
- Practitioner source. Decision-useful as a readiness checklist, but operational dates, browser/CDN percentages, and software behavior should be refreshed from primary docs before implementation.

## 2026-07-04 compile additions: threat-model framing for pure and hybrid PQ

### Source-backed claims
- Soatok's threat-model guide argues that hybrid post-quantum plus classical key exchange is mainly a hedge against post-quantum algorithm breaks before a cryptography-relevant quantum computer exists; once Q-Day occurs, classical ECDH no longer contributes meaningful long-term confidentiality against harvest-now/decrypt-later attacks. Source: `raw/2026-07-04-web-soatok-s-informal-guide-to-threat-models-dhole-moments.md`. confidence: 1 practitioner cryptography source, last-confirmed 2026-07-04.
- The same source says objecting to non-hybrid ML-KEM RFC publication does not by itself improve security for users already configured to prefer hybrid KEMs, while it can block organizations that need stable IETF/FIPS/CNSA-aligned references for compliance. Source: `raw/2026-07-04-web-soatok-s-informal-guide-to-threat-models-dhole-moments.md`. confidence: 1 source, last-confirmed 2026-07-04.
- The source frames PQ+PQ hybrids, optionally with ECDH, as the more intellectually consistent diversity hedge for teams worried about future algorithm breaks in one PQ family. Source: `raw/2026-07-04-web-soatok-s-informal-guide-to-threat-models-dhole-moments.md`. confidence: 1 practitioner source, last-confirmed 2026-07-04.

### Typed entities
- algorithm: ML-KEM
- algorithm: HQC
- primitive: ECDH
- concept: Q-Day
- concept: hybrid PQ+ECDH
- concept: PQ+PQ hybrid
- standard context: IETF RFC
- standard context: CNSA 2.0
- standard context: FIPS 140-3

### Explicit relationships
- Hybrid PQ+ECDH mitigates migration and pre-Q-Day algorithm-break risk but does not supersede pure PQ once classical key exchange is quantum-broken.
- PQ+PQ hybrids complement ECDH hybrids when algorithm diversity after Q-Day is the threat model.
- Compliance publication needs can affect security adoption even when the technical security delta is small for already-hybrid deployments.

### HoneyDrunk implications
- When tracking PQ readiness, separate three threat models: migration compatibility, pre-Q-Day PQ algorithm failure, and harvest-now/decrypt-later after Q-Day.
- Do not treat "hybrid" as a single security property; record which primitives are combined and what failure each component is intended to hedge.

### Quality notes
- Practitioner source with strong opinions. Use as threat-model vocabulary, not as the sole basis for cryptographic standard selection.

## 2026-09-14: Origin-specific TLS keyshare selection

### Typed entities

project: Cloudflare; concept: TLS 1.3; concept: X25519MLKEM768; concept: HelloRetryRequest.

### Claims and evidence

- Cloudflare's captured deployment account selects origin TLS keyshares from observed server capabilities, preferring X25519MLKEM768 where supported. It reports HelloRetryRequest rates falling from roughly 52% to 3.7% and over 150 ms removed from p90 handshake latency during rollout; these are deployment-specific vendor measurements. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-tldr-devops-automatic-key-exchange-faster-post-quantum-secure-origin-h.md)

### Explicit relationships

Origin keyshare selection uses observed endpoint capabilities; hybrid key agreement does not establish post-quantum certificate authentication.

### Decision and quality notes

Treat edge-to-origin and browser-to-edge compatibility separately. This source supports a migration measurement pattern, not universal latency gains or complete post-quantum authentication. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: What origin TLS capability, retry-rate, keyshare-size, fallback, and certificate-authentication evidence is needed before changing HoneyDrunk post-quantum transport assumptions? See [[indexes/gaps]].


## 2026-10-04: MTC issuance couples certificates and transparency

### Typed entities

project: Cloudflare CA; project: Chrome; library: Boulder; library: Azul; concept: Merkle Tree Certificate.

### Claims and evidence

Cloudflare describes draft MTC issuance through append-only logs, cosigned tree heads, and inclusion proofs. Landmark-relative certificates depend on authenticated metadata distributed out of band; standalone certificates remain needed when landmarks are unavailable. Early 2027 Chrome root-store inclusion is a target subject to application and evaluation. Its bootstrap-CA Chrome experiment used classical signatures, not completed production post-quantum authentication. confidence: 1 source, last-confirmed 2026-10-04 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-04-rss-building-a-post-quantum-certificate-authority-with-merkle-tree-certifi.md)

### Explicit relationships

MTC authentication depends-on trusted cosigners and inclusion proofs; landmark efficiency depends-on update freshness and fallback.

### Decision and quality notes

Single authored source; source-specific claims remain provisional. Related reports and derived queries add no independent confirmation. No HoneyDrunk integration or independently reproduced outcome is established. Open question: Which clients, independent mirrors, monitoring, landmark freshness, and fallback tests would qualify MTCs for HoneyDrunk? See [[indexes/gaps]].

## 2026-11-09: .NET 11 RC2 crypto APIs retain experimental and platform boundaries

### Typed entities

library: .NET 11; concept: CompositeMLKem; concept: HPKE; concept: CMS KEM recipient; file: raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md.

### Source-backed claims

- CompositeMLKem and Hpke are experimental with separate SYSLIB5006/SYSLIB5009 diagnostics. CompositeMLKem requires supported ML-KEM platforms/combinations; the described HPKE supports classical DHKEM suites, not ML-KEM or hybrid suites. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md)
- EnvelopedCms KEM recipients are limited to pure ML-KEM on non-Windows platforms. Separately added X25519/AES key-wrap surfaces do not remove protocol, key-lifecycle or platform validation. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md)

### Explicit relationships

Crypto integration depends-on algorithm/suite support, platform and protocol compatibility. See [[dotnet-runtime-and-mobile-2026]] for snapshot/migration limits.

### Decision and quality notes

Official RC2 documentation, not a crypto review or production recommendation. No diagnostic suppression, key generation or crypto migration was performed. The same document is not independent corroboration. Source-specific claims remain provisional; repeated reports and derived queries add no independent support.

## Docker hybrid key exchange by endpoint

Docker reports hybrid key exchange on Hub web and sign-in connections when the client supports it. At capture time, image pulls from Docker Hub and the cloud scheduling service still lacked it. Image-signature verification uses separate keys with a planned migration. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-docker-and-the-move-to-post-quantum-cryptography.md)

Entities: Docker Hub and Docker Hardened Images (projects), hybrid key exchange and artifact signing (concepts).

Evidence limit: The early-2027 coverage goal is prospective. TLS negotiation depends on both peers and on the particular image and cryptographic provider.

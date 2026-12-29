# Lore daily ingest and compile · 2026-12-29

2026-12-29T09:04:25-05:00 · Codex ran the Honeyclaw workflow on the existing ingest branch.

Compiled **15 public captures into 10 existing articles**. The [source index](../wiki/indexes/sources.md) covers all 1,952 raw documents. Rebuilt [topics](../wiki/indexes/topics.md) from 67 articles, added [14 questions](../wiki/indexes/gaps.md#2026-12-29) and recorded the [audit entry](../wiki/indexes/audit.md#2026-12-29-daily-compile).

## Evidence and decisions

- GitHub’s examples overstate what happens to active runs. A new arrival replaces pending work by default. Stopping an active run requires the cancellation setting. See [[github-actions-platform-operations#Distinguishing pending replacement from cancellation]].
- The .NET logging example declares event 10 but shows 13 in JSON. Use the declaration when testing that method. See [[dotnet-runtime-and-mobile-2026#Checking structured fields that disappear from log text]]. Both corrections preserve the conflicting text with dated supersession notes.
- Three GitHub documents support the default queue behavior. Three Unity manual pages support tracing a texture before removing a copy. These are two sets of same-publisher guidance. Neither measures a local deployment or device.
- Reviewed all 13 May query reports. Their 75 distinct named raw documents already appear in concept articles. The reports repeat existing findings and suggestions. No new durable claim qualified for crystallization.

## Gaps and quality

The 14 new questions cover timing, campaign attribution, allocation measurement, rendering, catalog moves, DNS propagation, agent routing and permissions, pagination, ordering, uploads, logging, connection reuse and deployment trust. The May 17 queue policy question still applies. No questions closed.

No articles created, merged or rewritten. Flagged the two conflicting examples above. Keep the agent’s campaign attribution and autonomous author’s allocation figures provisional. The gameplay cue also needs scene-specific verification. Use the proposed checks to design tests. No product, device or cloud service was tested.

No secrets or unsafe personal data required redaction. Omitted personal attribution, sample identities and credential examples from the wiki. Preserved the raw files unchanged.

**Blockers.** None for this ingest. The separate Birdclaw sourcing run could not refresh X and used no cache. This batch has no new X evidence.

## Captures and updated articles

- [2026-12-29-rss-gameplay-capture-event-timing.md](../raw/2026-12-29-rss-gameplay-capture-event-timing.md) → [[unity-3d-and-realtime-vfx-patterns#Timing an edit from a gameplay event]]
- [2026-12-29-rss-github-dns-rearchitecture.md](../raw/2026-12-29-rss-github-dns-rearchitecture.md) → [[distributed-systems-patterns#Checking DNS replication and resolver routing separately]]
- [2026-12-29-rss-google-adk-mcp-semantic-routing.md](../raw/2026-12-29-rss-google-adk-mcp-semantic-routing.md) → [[enterprise-agent-business-semantics#Reconciling deliveries against a pinned snapshot]]
- [2026-12-29-rss-google-gemini-agent-machine-identities.md](../raw/2026-12-29-rss-google-gemini-agent-machine-identities.md) → [[google-agent-platform-and-gemini-api-2026#Restricting a machine caller to one agent]]
- [2026-12-29-rss-indie-game-marketing-agent-results.md](../raw/2026-12-29-rss-indie-game-marketing-agent-results.md) → [[gamedev-production-and-community-signals#Attributing registrations during an automated campaign]]
- [2026-12-29-rss-n8n-api-pagination.md](../raw/2026-12-29-rss-n8n-api-pagination.md) → [[api-testing-and-verification#Detecting a successful but incomplete page walk]]
- [2026-12-29-rss-unity-shop-simulation-gc-measurement.md](../raw/2026-12-29-rss-unity-shop-simulation-gc-measurement.md) → [[unity-3d-and-realtime-vfx-patterns#Checking what a zero allocation sample covered]]
- [2026-12-29-web-azure-sequential-convoy.md](../raw/2026-12-29-web-azure-sequential-convoy.md) → [[azure-service-bus-and-functions-messaging#Checking business order inside a message session]]
- [2026-12-29-web-azure-valet-key.md](../raw/2026-12-29-web-azure-valet-key.md) → [[distributed-systems-patterns#Limiting a direct upload to one destination]]
- [2026-12-29-web-blender-asset-catalogs.md](../raw/2026-12-29-web-blender-asset-catalogs.md) → [[technical-art-community-and-talent-signals#Moving a Blender catalog without changing its identity]]
- [2026-12-29-web-dotnet-compile-time-logging.md](../raw/2026-12-29-web-dotnet-compile-time-logging.md) → [[dotnet-runtime-and-mobile-2026#Checking structured fields that disappear from log text]]
- [2026-12-29-web-dotnet-httpclient-factory-lifetimes.md](../raw/2026-12-29-web-dotnet-httpclient-factory-lifetimes.md) → [[dotnet-runtime-and-mobile-2026#Choosing when an HTTP connection should refresh]]
- [2026-12-29-web-github-actions-reusable-workflows-oidc.md](../raw/2026-12-29-web-github-actions-reusable-workflows-oidc.md) → [[github-actions-platform-operations#Identifying both workflows in a deployment grant]]
- [2026-12-29-web-github-actions-workflow-concurrency.md](../raw/2026-12-29-web-github-actions-workflow-concurrency.md) → [[github-actions-platform-operations#Distinguishing pending replacement from cancellation]]
- [2026-12-29-web-unity-urp-render-graph-optimization.md](../raw/2026-12-29-web-unity-urp-render-graph-optimization.md) → [[unity-3d-and-realtime-vfx-patterns#Removing a redundant camera color copy]]

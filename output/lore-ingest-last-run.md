# Lore daily ingest and compile · 2026-12-28

2026-12-28T09:04:15-05:00 · Codex ran the Honeyclaw workflow on the existing ingest branch.

Compiled **15 raw captures into nine existing articles**. The [source index](../wiki/indexes/sources.md) covers all 1,937 documents. Rebuilt [topics](../wiki/indexes/topics.md) from 67 articles, added [12 questions](../wiki/indexes/gaps.md#2026-12-28) and recorded the [audit entry](../wiki/indexes/audit.md#2026-12-28-daily-compile). The gap index now holds 1,443 dated questions.

## Evidence and decisions

- Resolved one contradiction in the .NET guide. Its consumer examples supersede the blanket claim that every operation after closure throws. [[dotnet-runtime-and-mobile-2026#Choosing what a full channel discards]] covers the overload policy and [[dotnet-runtime-and-mobile-2026#Draining a completed channel]] covers normal shutdown.
- The GitHub deployment example and the longer queue option describe different settings. Both remain valid within their stated scope.
- Six documents support checking destination effects after redelivery. Three pages of one Unity manual support testing exact shader matches. Neither check establishes local behavior.
- Reviewed 13 May query reports. All 75 distinct raw files named in them already appear in articles. The reports repeat prior evidence and suggestions. No new durable claim qualified for crystallization.

## Gaps and quality

The new questions cover secret response, agent access and routing, replay and isolation, HUD fidelity, first export, channel loss, logging cost and release controls. Two existing questions cover the shader and upgrade checks. None closed this run.

No articles created, merged or rewritten. Flagged the channel overview, the IBM timing comparison and the single-response pricing anecdote in their articles. Keep uncorroborated results provisional. The proposed checks can guide tests. No device, service or model was exercised.

No secrets or unsafe personal details required redaction. The wiki omits personal attribution and sample identities. The original Channels capture contains trailing spaces on lines 145 and 395 inside code examples. Preserved both lines as captured.

**Blockers.** None for the captured inputs. The separate Birdclaw report records a failed live X refresh and no cache conversion. This pass adds no live X coverage.

## Captures and updated articles

- [2026-12-28-rss-github-anthropic-baseten-secret-scanning.md](../raw/2026-12-28-rss-github-anthropic-baseten-secret-scanning.md) → [[ai-coding-agent-security#Distinguishing secret alerts from blocked pushes]]
- [2026-12-28-rss-google-gemini-enterprise-a2a.md](../raw/2026-12-28-rss-google-gemini-enterprise-a2a.md) → [[google-agent-platform-and-gemini-api-2026#Recognizing a paused Gemini Enterprise handoff]]
- [2026-12-28-rss-ibm-granite-switch-agent-routing.md](../raw/2026-12-28-rss-ibm-granite-switch-agent-routing.md) → [[agent-evaluation-and-benchmarks#Scoring route choices independently of model agreement]]
- [2026-12-28-rss-n8n-event-driven-workflow-automation.md](../raw/2026-12-28-rss-n8n-event-driven-workflow-automation.md) → [[distributed-systems-patterns#Recovering an event after duplicate history expires]]
- [2026-12-28-rss-unity-hud-capture-validation.md](../raw/2026-12-28-rss-unity-hud-capture-validation.md) → [[unity-3d-and-realtime-vfx-patterns#Comparing a saved HUD frame with gameplay]]
- [2026-12-28-rss-unity-text-extractor-free-tier.md](../raw/2026-12-28-rss-unity-text-extractor-free-tier.md) → [[creator-business-models#Measuring the first usable export]]
- [2026-12-28-web-azure-bulkhead-isolation.md](../raw/2026-12-28-web-azure-bulkhead-isolation.md) → [[distributed-systems-patterns#Reserving capacity for unaffected callers]]
- [2026-12-28-web-azure-competing-consumers.md](../raw/2026-12-28-web-azure-competing-consumers.md) → [[azure-service-bus-and-functions-messaging#Separating queue ownership from completion]]
- [2026-12-28-web-dotnet-channels-backpressure.md](../raw/2026-12-28-web-dotnet-channels-backpressure.md) → [[dotnet-runtime-and-mobile-2026#Choosing what a full channel discards]]
- [2026-12-28-web-dotnet-library-logging.md](../raw/2026-12-28-web-dotnet-library-logging.md) → [[dotnet-runtime-and-mobile-2026#Guarding expensive log arguments]]
- [2026-12-28-web-github-actions-build-attestations.md](../raw/2026-12-28-web-github-actions-build-attestations.md) → [[github-actions-platform-operations#Verifying the artifact and the SBOM separately]]
- [2026-12-28-web-github-actions-deployment-controls.md](../raw/2026-12-28-web-github-actions-deployment-controls.md) → [[github-actions-platform-operations#Separating environment approvals from deployment records]]
- [2026-12-28-web-unity-branching-shader-tradeoffs.md](../raw/2026-12-28-web-unity-branching-shader-tradeoffs.md) → [[unity-3d-and-realtime-vfx-patterns#Choosing how a shader keyword switches branches]]
- [2026-12-28-web-unity-profile-shader-variants.md](../raw/2026-12-28-web-unity-profile-shader-variants.md) → [[unity-3d-and-realtime-vfx-patterns#Tracing variants from the build to a player frame]]
- [2026-12-28-web-unity-upgrade-regression-testing.md](../raw/2026-12-28-web-unity-upgrade-regression-testing.md) → [[unity-3d-and-realtime-vfx-patterns#Replaying player actions across an engine upgrade]]

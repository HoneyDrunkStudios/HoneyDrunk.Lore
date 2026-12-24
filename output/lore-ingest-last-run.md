# Lore daily ingest and compile · 2026-12-24

2026-12-24T09:05:05-05:00 · Codex ran the Honeyclaw workflow on the existing ingest branch.

Compiled 15 raw documents into 15 existing articles. Two Unity examples share one article. The Anthropic study informs both retrieval and session memory. No new articles, duplicate pages, merges or full rewrites. Updated the [audit trail](../wiki/indexes/audit.md) and reconciled [1,892 sources](../wiki/indexes/sources.md) with [67 topics](../wiki/indexes/topics.md).

## Corrections and version changes

- [[git-storage-and-version-control-infrastructure#Choosing a Git connectivity check for small pushes]] — Git 2.98 restores the earlier default for following file history.
- [[unity-3d-and-realtime-vfx-patterns#Keeping feet fixed when sprite frames are trimmed]] — Use a 13-pixel horizontal anchor in the cropped frame and 16 in the restored cell.
- [[opentelemetry-genai-observability-and-ecosystem#Checking HTTP telemetry after an ASP.NET Core 11 upgrade]] — The old hosting defaults apply before version 11. Exception events still need filtering.
- [[distributed-systems-patterns#Recovering a lost acceptance response]] — The sample waits total 127.5 seconds before storage latency, despite its one-minute estimate.
- [[azure-agent-automation-and-identity#Separating registry push and pull permissions]] — The guide’s unique build tag recommendation takes precedence over the public image example.

Each entry retains the earlier wording or interpretation with a dated correction and its evidence.

## Gaps and quality

Logged [16 questions](../wiki/indexes/gaps.md#2026-12-24), bringing the total to 1,403. No local gap closed. Reviewed all 13 May query outputs. Their 75 distinct named raw sources already appear in the articles. The recaps and proposed tests added no new durable facts.

Three sources support checking permissions at execution. Three support checking submission retries separately from worker effects. These are design principles. The individual product details and study results remain provisional.

Flagged the atlas example, the incomplete polling sample and the dated deployment walkthrough. The water benchmark changed two things at once. The proposed Spotify configuration remains speculative. The Factory simulation shows why a separate verification task alone cannot establish reviewer independence. Use these cases to design tests. No engine, service or benchmark was run.

**Privacy and integrity.** The capture filter found no credential values requiring redaction. The compiled notes omit personal biographies, profile links, mailing-list identifiers and credential examples. All 1,892 original documents retained their file hashes.

**Blockers.** None.

## Sources and updated articles

- [2026-12-24-rss-80lv-water-lilies-surfacing-lighting.md](../raw/2026-12-24-rss-80lv-water-lilies-surfacing-lighting.md) → [[technical-art-community-and-talent-signals#Relighting painted surfaces without losing brushwork]]
- [2026-12-24-rss-github-copilot-reusable-skills.md](../raw/2026-12-24-rss-github-copilot-reusable-skills.md) → [[github-copilot-and-app-token-changes#Finding review pages beyond a changed snippet]]
- [2026-12-24-rss-github-git-2-98.md](../raw/2026-12-24-rss-github-git-2-98.md) → [[git-storage-and-version-control-infrastructure#Choosing a Git connectivity check for small pushes]]
- [2026-12-24-rss-infoq-architecture-trends-2026.md](../raw/2026-12-24-rss-infoq-architecture-trends-2026.md) → [[ai-agent-harnesses#Deciding which controls survive a model upgrade]]
- [2026-12-24-rss-sprite-atlas-pivots-godot-unity-phaser.md](../raw/2026-12-24-rss-sprite-atlas-pivots-godot-unity-phaser.md) → [[unity-3d-and-realtime-vfx-patterns#Keeping feet fixed when sprite frames are trimmed]]
- [2026-12-24-rss-unity-webgl-water-rendering.md](../raw/2026-12-24-rss-unity-webgl-water-rendering.md) → [[unity-3d-and-realtime-vfx-patterns#Measuring the cost of water reflections]]
- [2026-12-24-web-anthropic-components-agent-memory.md](../raw/2026-12-24-web-anthropic-components-agent-memory.md) → [[llm-wiki-and-knowledge-formats#When a compiled wiki helps source search]] and [[agent-context-management-and-session-continuity#Checking a remembered rule before reuse]]
- [2026-12-24-web-aspnet-core-11-otel-http-tags.md](../raw/2026-12-24-web-aspnet-core-11-otel-http-tags.md) → [[opentelemetry-genai-observability-and-ecosystem#Checking HTTP telemetry after an ASP.NET Core 11 upgrade]]
- [2026-12-24-web-azure-asynchronous-request-reply.md](../raw/2026-12-24-web-azure-asynchronous-request-reply.md) → [[distributed-systems-patterns#Recovering a lost acceptance response]]
- [2026-12-24-web-azure-container-apps-github-actions.md](../raw/2026-12-24-web-azure-container-apps-github-actions.md) → [[azure-agent-automation-and-identity#Separating registry push and pull permissions]]
- [2026-12-24-web-deepmind-agent-action-oversight.md](../raw/2026-12-24-web-deepmind-agent-action-oversight.md) → [[ai-coding-agent-security#Measuring interruptions separately from unsafe actions]]
- [2026-12-24-web-dotnet-ca1873-expensive-logging.md](../raw/2026-12-24-web-dotnet-ca1873-expensive-logging.md) → [[dotnet-runtime-and-mobile-2026#Avoiding work when a log level is disabled]]
- [2026-12-24-web-harness-ci-egress-controls.md](../raw/2026-12-24-web-harness-ci-egress-controls.md) → [[github-actions-platform-operations#Restricting build traffic on shared hosts]]
- [2026-12-24-web-jaana-dogan-agent-run-software-company.md](../raw/2026-12-24-web-jaana-dogan-agent-run-software-company.md) → [[multi-agent-architectures#Checking whether a reviewer also wrote the change]]
- [2026-12-24-web-spotify-outage-kubernetes-controllers.md](../raw/2026-12-24-web-spotify-outage-kubernetes-controllers.md) → [[kubernetes-platform-governance-and-cicd#Protecting autoscaler decisions during a rollout migration]]

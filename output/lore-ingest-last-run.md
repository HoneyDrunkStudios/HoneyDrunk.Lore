# Lore daily ingest and compile · 2026-12-17

2026-12-17T09:05:16-05:00 · Codex ran the Honeyclaw workflow on the existing daily ingest branch.

**Coverage.** Ingested 15 raw sources into eight existing articles. Created no articles and found no duplicate articles to merge. Rebuilt [sources](../wiki/indexes/sources.md), [topics](../wiki/indexes/topics.md) and [gaps](../wiki/indexes/gaps.md) and extended the [audit trail](../wiki/indexes/audit.md). The catalog covers 1,817 raw documents and 67 topics.

**Crystallization.** All 13 query files are unchanged since May. Their 75 distinct raw citations already appear in concept pages. No new durable facts qualified.

## Changes in guidance

No existing wiki claims conflicted with the new evidence. Two publisher notices describe changes over time. Dated supersession notes preserve both earlier positions.

- [[github-copilot-and-app-token-changes#Refreshing GitHub CLI credentials]] records the change from October opt-in to default expiry for eligible new device-flow sign-ins. Existing credentials keep their previous behavior.
- [[azure-agent-automation-and-identity#Replacing global Azure DevOps PATs]] records shipment of the organization restriction previously described as a preview. The January 27, 2027 retirement date applies to global PATs and remains prospective.

## Gaps and quality

Added [13 questions](../wiki/indexes/gaps.md#2026-12-17) for 1,333 total. Reused the October 28 Git storage question and November 27 agent comparison question. No local evidence gap closed.

No whole pages needed rewriting or flagging. Single-source claims remain provisional. Three publishers support testing skills by model. Google’s baseline lacked the policy itself, so the reported improvement cannot isolate the value of packaging it as a skill. Two Microsoft captures support Cosmos DB preview status. Only one describes response timing.

For release reviews, check the exact Foundry version tested and the configuration that survives an App Service rollback. The Git hosting figures are secondary reporting and the joystick recovery is one team's account. This pass checked archived evidence only. No live provider, deployment or device behavior was verified.

**Privacy and integrity.** All 1,817 raw files matched their initial SHA-256 hashes. No redactions were required. The compiled notes omit personal examples and contributor lists.

**Blockers.** None.

## Sources and updated articles

- [2026-12-17-rss-80lv-motion-capture-animation.md](../raw/2026-12-17-rss-80lv-motion-capture-animation.md) → [[technical-art-community-and-talent-signals#Polishing a grip through a camera orbit]]
- [2026-12-17-rss-anthropic-scaling-agent-teams.md](../raw/2026-12-17-rss-anthropic-scaling-agent-teams.md) → [[multi-agent-architectures#Measuring time to the same score]]
- [2026-12-17-rss-azure-app-service-linux-rollback.md](../raw/2026-12-17-rss-azure-app-service-linux-rollback.md) → [[azure-agent-automation-and-identity#What a Linux App Service rollback restores]]
- [2026-12-17-rss-azure-devops-pat-migration.md](../raw/2026-12-17-rss-azure-devops-pat-migration.md) → [[azure-agent-automation-and-identity#Replacing global Azure DevOps PATs]]
- [2026-12-17-rss-blender-hybrid-storyboards.md](../raw/2026-12-17-rss-blender-hybrid-storyboards.md) → [[technical-art-community-and-talent-signals#Finding the limits of a hybrid storyboard]]
- [2026-12-17-rss-cosmosdb-dotnet-distributed-transactions.md](../raw/2026-12-17-rss-cosmosdb-dotnet-distributed-transactions.md) → [[azure-agent-automation-and-identity#When a Cosmos DB write is final]]
- [2026-12-17-rss-dotnet-application-design-for-growth.md](../raw/2026-12-17-rss-dotnet-application-design-for-growth.md) → [[dotnet-runtime-and-mobile-2026#Testing a component before the dataset grows]]
- [2026-12-17-rss-foundry-prompt-agent-cicd.md](../raw/2026-12-17-rss-foundry-prompt-agent-cicd.md) → [[azure-agent-automation-and-identity#Pinning the Foundry version under test]]
- [2026-12-17-rss-github-cli-expiring-oauth-tokens.md](../raw/2026-12-17-rss-github-cli-expiring-oauth-tokens.md) → [[github-copilot-and-app-token-changes#Refreshing GitHub CLI credentials]]
- [2026-12-17-rss-github-code-scanning-autofix-api.md](../raw/2026-12-17-rss-github-code-scanning-autofix-api.md) → [[github-copilot-and-app-token-changes#Tracking a queued code scanning fix]]
- [2026-12-17-rss-github-copilot-skill-evals.md](../raw/2026-12-17-rss-github-copilot-skill-evals.md) → [[agent-evaluation-and-benchmarks#Separating skill selection from answer quality]]
- [2026-12-17-rss-google-harbor-sandbox-agent-evals.md](../raw/2026-12-17-rss-google-harbor-sandbox-agent-evals.md) → [[agent-evaluation-and-benchmarks#Testing what a skill adds in Harbor]]
- [2026-12-17-rss-infoq-git-storage-at-scale.md](../raw/2026-12-17-rss-infoq-git-storage-at-scale.md) → [[git-storage-and-version-control-infrastructure#Many small repositories or one busy repository]]
- [2026-12-17-rss-unity-character-design.md](../raw/2026-12-17-rss-unity-character-design.md) → [[technical-art-community-and-talent-signals#Recognizing a character at gameplay size]]
- [2026-12-17-rss-unity-joystick-pointer-recovery.md](../raw/2026-12-17-rss-unity-joystick-pointer-recovery.md) → [[unity-3d-and-realtime-vfx-patterns#Recovering a joystick after focus loss]]

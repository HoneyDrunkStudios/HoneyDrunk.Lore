# Lore daily ingest and compile · 2026-12-19

2026-12-19T09:07:20-05:00 · Codex ran the Honeyclaw workflow on the existing daily ingest branch.

Compiled 15 captures into 14 existing articles. The two Azure sources share one article. No new articles, merges or full rewrites were needed. Rebuilt [sources](../wiki/indexes/sources.md), [topics](../wiki/indexes/topics.md) and [gaps](../wiki/indexes/gaps.md) and updated the [audit trail](../wiki/indexes/audit.md). Coverage is 1,847 documents and 67 concept pages.

## Evidence decisions

- [[github-copilot-and-app-token-changes#When an Actions workflow can use App federation]] preserves the prior private-key requirement. GitHub’s preview adds an alternative only for eligible same-organization workflows.
- [[dotnet-runtime-and-mobile-2026#Locating an image after a local SDK publish]] preserves the earlier Docker and Podman default. The .NET 11 SDK can load a local image into a native runtime first.
- [[dotnet-dependency-security-and-nuget#Diagnosing missing JSON assemblies in VSTest]] records the loss of an implicit dependency. Check compilation and extension loading separately.
- [[ai-assisted-software-practice#Separating post-merge rework from confirmed defects]] flags a section heading’s claim of no review effect. The reported interval includes both benefit and harm. Count follow-up edits separately from confirmed defects.

Each section retains the earlier claim with a dated supersession note. No other conflicts surfaced.

## Gaps and quality

Logged [14 new questions](../wiki/indexes/gaps.md#2026-12-19) for 1,360 total. Reused the November 27 question about rework and escaped defects. No local question closed.

All 13 May query outputs repeated compiled evidence. Their 75 distinct named raw citations already appear in concept pages. No query warranted crystallization.

Three sources support [[ai-agent-identity-and-workload-auth#What to verify before a tool acts|checking where an action can be denied]]. Product details remain provisional. Flagged the review study’s model-only defect labels, the robot demonstration’s missing trial counts and the research survey’s reliance on later recall. These sources can guide tests. This pass did not verify live services, deployments or devices.

**Privacy and integrity.** All 1,847 raw documents matched their starting hashes. The VSTest capture already contained a redaction marker. No additional redactions were needed. Wiki additions omit author details, personal examples and credential-handling snippets.

**Blockers.** None.

## Sources and updated articles

- [2026-12-19-rss-azure-cosmosdb-ransomware-recovery.md](../raw/2026-12-19-rss-azure-cosmosdb-ransomware-recovery.md) → [[azure-agent-automation-and-identity#Choosing a clean Cosmos DB recovery point]]
- [2026-12-19-rss-azure-foundry-hosted-agent-network-checks.md](../raw/2026-12-19-rss-azure-foundry-hosted-agent-network-checks.md) → [[azure-agent-automation-and-identity#Tracing a Foundry agent list timeout]]
- [2026-12-19-rss-blender-unity-splat-to-glb.md](../raw/2026-12-19-rss-blender-unity-splat-to-glb.md) → [[unity-3d-and-realtime-vfx-patterns#Checking collision on a converted splat]]
- [2026-12-19-rss-gamedev-word-scoring-regression-tests.md](../raw/2026-12-19-rss-gamedev-word-scoring-regression-tests.md) → [[gamedev-production-and-community-signals#Scoring repeated letters without double counting]]
- [2026-12-19-rss-github-apps-actions-workload-federation.md](../raw/2026-12-19-rss-github-apps-actions-workload-federation.md) → [[github-copilot-and-app-token-changes#When an Actions workflow can use App federation]]
- [2026-12-19-rss-huggingface-ash-jetson-sim-to-real.md](../raw/2026-12-19-rss-huggingface-ash-jetson-sim-to-real.md) → [[robotics-foundation-models-and-embodied-ai#What the Ash arm demonstrations establish]]
- [2026-12-19-rss-infoq-agent-identity-authorization.md](../raw/2026-12-19-rss-infoq-agent-identity-authorization.md) → [[ai-agent-identity-and-workload-auth#Checking a delegated read after cancellation]]
- [2026-12-19-rss-infoq-linkedin-database-pin-migrations.md](../raw/2026-12-19-rss-infoq-linkedin-database-pin-migrations.md) → [[distributed-systems-patterns#Draining database pins before cutover]]
- [2026-12-19-rss-n8n-agent-guardrails.md](../raw/2026-12-19-rss-n8n-agent-guardrails.md) → [[mcp-tool-governance-and-app-surfaces#Checking which n8n messages a rule covers]]
- [2026-12-19-rss-openai-human-oversight-of-agent-research.md](../raw/2026-12-19-rss-openai-human-oversight-of-agent-research.md) → [[ai-research-automation-and-recursive-self-improvement#Measuring recall of agent research decisions]]
- [2026-12-19-rss-unity-vr-training-authoring-tools.md](../raw/2026-12-19-rss-unity-vr-training-authoring-tools.md) → [[ai-assisted-game-development-pipelines#Previewing narration edits against a Unity scene]]
- [2026-12-19-web-agent-pull-requests-after-merge.md](../raw/2026-12-19-web-agent-pull-requests-after-merge.md) → [[ai-assisted-software-practice#Separating post-merge rework from confirmed defects]]
- [2026-12-19-web-dotnet-sdk-local-container-runtime.md](../raw/2026-12-19-web-dotnet-sdk-local-container-runtime.md) → [[dotnet-runtime-and-mobile-2026#Locating an image after a local SDK publish]]
- [2026-12-19-web-dotnet-vstest-newtonsoft-json.md](../raw/2026-12-19-web-dotnet-vstest-newtonsoft-json.md) → [[dotnet-dependency-security-and-nuget#Diagnosing missing JSON assemblies in VSTest]]
- [2026-12-19-web-procedural-pixel-art-buildings.md](../raw/2026-12-19-web-procedural-pixel-art-buildings.md) → [[technical-art-community-and-talent-signals#Keeping pixel buildings editable through geometry]]

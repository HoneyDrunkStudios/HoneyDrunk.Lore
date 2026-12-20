# Lore daily ingest and compile · 2026-12-20

2026-12-20T09:05:30-05:00 · Codex ran the Honeyclaw workflow on the existing daily ingest branch.

Compiled 15 raw captures into 13 existing articles. No new articles, duplicate pages to merge or full rewrites. Rebuilt [sources](../wiki/indexes/sources.md), [topics](../wiki/indexes/topics.md) and [gaps](../wiki/indexes/gaps.md) and updated the [audit trail](../wiki/indexes/audit.md). Coverage is 1,862 raw documents and 67 concept pages.

## Reconciled claims

- Aspire 17 replaces copied skills with agent-managed updates. OpenCode uses a catalog. Claude Code and Copilot use plugins.
- Foundry’s connected AKS preview adds a hosting option. The earlier managed hosting release remains generally available in the cited account.
- ASP.NET Core 11 RC 2 adds validation of signed authentication time when an age limit is requested. The .NET 11 mobile note confirms the earlier removal of the Mono fallback and specifies the build error.
- The Claude Code sample counts failures before testing whether the count exceeds three. With an empty counter, it stops retrying on the fourth failure.
- Meta’s explicit risk categories include groups of exactly 100 in the higher-risk category. The prose omits that boundary.

Each affected section retains the earlier wording or meaning with a dated supersession note. No other conflicts surfaced.

## Gaps and quality

Logged [13 new questions](../wiki/indexes/gaps.md#2026-12-20) for 1,373 total. Reused the November 7 Windows sandbox question and the November 27 delivery experiment. No local question closed.

All 13 query files summarize May research. Their 75 distinct named raw sources already appear in concept pages. No new durable finding warranted crystallization.

Three accounts support [[ai-assisted-software-practice#Who verifies a generated change|independent verification]]. Three Azure guides from the same publisher support [[distributed-systems-patterns#When a replay can repeat a write|testing replay after a lost acknowledgment]]. Single-source details remain provisional.

Flagged the rig and balance reports for limited evidence. The facial tests used different inputs, and the simulation lacks raw runs. The other rig example and the balance account disclose autonomous generation. Snyk’s observational metrics cannot establish causation. Use the new questions to design checks. This pass did not test devices, services or deployment settings.

**Privacy and integrity.** All 1,862 raw documents matched their starting hashes. The capture filter found no credentials requiring redaction. Wiki additions omit personal examples, contact details, sample credentials and embedded setup prompts.

**Blockers.** None.

## Sources and updated articles

- [2026-12-20-rss-aspire-agent-skills-plugin.md](../raw/2026-12-20-rss-aspire-agent-skills-plugin.md) → [[microsoft-dotnet-ai-stack#Migrating copied Aspire skills]]
- [2026-12-20-rss-azure-foundry-hosted-agents-on-aks.md](../raw/2026-12-20-rss-azure-foundry-hosted-agents-on-aks.md) → [[azure-agent-automation-and-identity#Sizing Foundry sessions on a connected AKS cluster]]
- [2026-12-20-rss-docker-cline-sandbox-isolation.md](../raw/2026-12-20-rss-docker-cline-sandbox-isolation.md) → [[ai-coding-agent-security#Recovering work from a Cline sandbox]]
- [2026-12-20-rss-game-sfx-seeded-variations.md](../raw/2026-12-20-rss-game-sfx-seeded-variations.md) → [[gamedev-production-and-community-signals#Rebuilding a family of sound effects]]
- [2026-12-20-rss-glb-face-rig-export-testing.md](../raw/2026-12-20-rss-glb-face-rig-export-testing.md) → [[technical-art-community-and-talent-signals#Checking a blink after GLB export]]
- [2026-12-20-rss-godot-unity-rig-basis-conversion.md](../raw/2026-12-20-rss-godot-unity-rig-basis-conversion.md) → [[unity-3d-and-realtime-vfx-patterns#Checking handedness on an animated rig]]
- [2026-12-20-rss-unity-balance-bot-simulation-bias.md](../raw/2026-12-20-rss-unity-balance-bot-simulation-bias.md) → [[gamedev-production-and-community-signals#Checking a balance bot before tuning a level]]
- [2026-12-20-web-aspnet-oidc-authentication-freshness.md](../raw/2026-12-20-web-aspnet-oidc-authentication-freshness.md) → [[dotnet-runtime-and-mobile-2026#Validating sign-in age in ASP.NET Core 11]]
- [2026-12-20-web-azure-idempotent-message-consumers.md](../raw/2026-12-20-web-azure-idempotent-message-consumers.md) → [[distributed-systems-patterns#Handling a conflict after message redelivery]]
- [2026-12-20-web-claude-code-long-running-sessions.md](../raw/2026-12-20-web-claude-code-long-running-sessions.md) → [[claude-platform-2026#Checking which Claude Code sessions run a hook]]
- [2026-12-20-web-cncf-agent-authorization-evidence.md](../raw/2026-12-20-web-cncf-agent-authorization-evidence.md) → [[ai-agent-identity-and-workload-auth#Reconstructing an approval after a denial]]
- [2026-12-20-web-dotnet-mobile-coreclr-migration.md](../raw/2026-12-20-web-dotnet-mobile-coreclr-migration.md) → [[dotnet-runtime-and-mobile-2026#Finding initialization assumptions after a mobile upgrade]]
- [2026-12-20-web-github-agent-host-protocol.md](../raw/2026-12-20-web-github-agent-host-protocol.md) → [[ai-agent-harnesses#Reconciling an agent session across devices]]
- [2026-12-20-web-meta-anonymizing-unstructured-data.md](../raw/2026-12-20-web-meta-anonymizing-unstructured-data.md) → [[ai-policy-and-governance-2026#Measuring residual identification risk in text]]
- [2026-12-20-web-snyk-agent-development-workflow.md](../raw/2026-12-20-web-snyk-agent-development-workflow.md) → [[ai-assisted-software-practice#Comparing dependency failures with later reverts]]

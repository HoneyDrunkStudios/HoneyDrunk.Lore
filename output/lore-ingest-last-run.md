# Lore daily ingest and compile · 2026-12-15

2026-12-15T09:16:30-05:00 · Honeyclaw workflow executed by Codex on the existing daily-ingest branch.

**Coverage.** Ingested 30 raw sources, 15 from each capture date below. Updated 15 existing articles and the [source](../wiki/indexes/sources.md), [topic](../wiki/indexes/topics.md), [gap](../wiki/indexes/gaps.md) and [audit](../wiki/indexes/audit.md) indexes. Created no articles. The catalog covers 1,787 documents and 67 canonical articles.

**Crystallization.** At the start of this pass, all 13 queries and their canonical articles matched the December 4 review. All 75 distinct raw references from those queries remain cited in the wiki. No new facts qualified.

**Two supersessions.** The December 14 GitHub notice adds [[ai-coding-agent-security#PyPI coverage in GitHub package firewall]]. The December 8 OpenTelemetry announcement documents [[opentelemetry-genai-observability-and-ecosystem#Signed Linux repositories and injector activation]]. Both earlier claims retain their dates, evidence and a timestamped pointer to the replacement.

**Gaps.** Added [27 dated questions](../wiki/indexes/gaps.md#2026-12-15), bringing the total to 1,310. Reused the existing questions about worker recovery, surviving-zone capacity and host instrumentation. Signing and hosting are answered at publication level. No local verification question closed.

**Quality.** Rewrote or flagged zero whole articles. A single capture supports each new source-specific observation, so treat these as provisional. Three sources each support the .NET lifecycle date, the extraction interface and the use of known failures to test graders. The .NET publications share a publisher. InfoQ retells Canva’s incident and the Azure reliability capture revisits the same guidance. Neither counts as independent confirmation. Use these records to select tests and check release assumptions. No deployment, device or provider behavior was verified here.

**Privacy and integrity.** No new redactions required. Two scanner matches in the vLLM example are named cancellation arguments. The Jellyfin capture already contains two redaction markers. Neither sample is a copy-ready implementation. All 30 raw files match their original hashes. Git reports eight lines of trailing whitespace in the immutable URP frame-data example. Generated Markdown passes the whitespace check.

**Blockers.** None.

## December 7 captures

- [2026-12-07-rss-add-semantic-search-to-jellyfin-with-the-net-ai-stack.md](../raw/2026-12-07-rss-add-semantic-search-to-jellyfin-with-the-net-ai-stack.md) → [[microsoft-dotnet-ai-stack#Who can see a semantic search hit]]
- [2026-12-07-rss-catch-token-misuse-with-agent-anomaly-detection.md](../raw/2026-12-07-rss-catch-token-misuse-with-agent-anomaly-detection.md) → [[agent-evaluation-and-benchmarks#Distinguishing heavy use from wasted tokens]]
- [2026-12-07-rss-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk.md](../raw/2026-12-07-rss-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk.md) → [[ai-coding-agent-security#Model inputs in CodeQL analysis]]
- [2026-12-07-rss-copilot-usage-metrics-api-adds-user-pull-request-activity.md](../raw/2026-12-07-rss-copilot-usage-metrics-api-adds-user-pull-request-activity.md) → [[github-copilot-and-app-token-changes#How to interpret per-user pull request counts]]
- [2026-12-07-rss-how-to-use-docker-sandboxes-with-zed-and-claude-code.md](../raw/2026-12-07-rss-how-to-use-docker-sandboxes-with-zed-and-claude-code.md) → [[ai-coding-agent-security#What the Zed sandbox isolates]]
- [2026-12-07-rss-new-github-apps-and-oauth-apps-require-expiring-user-tokens.md](../raw/2026-12-07-rss-new-github-apps-and-oauth-apps-require-expiring-user-tokens.md) → [[github-copilot-and-app-token-changes#User token expiry for new app registrations]]
- [2026-12-07-rss-progressive-delivery-at-scale-reducing-deployment-risk-with-argo-rollo.md](../raw/2026-12-07-rss-progressive-delivery-at-scale-reducing-deployment-risk-with-argo-rollo.md) → [[kubernetes-platform-governance-and-cicd#When a canary has enough traffic to judge]]
- [2026-12-07-rss-recreating-hitachi-ckp-110-retro-tv-radio-inspired-by-silent-hill-town.md](../raw/2026-12-07-rss-recreating-hitachi-ckp-110-retro-tv-radio-inspired-by-silent-hill-town.md) → [[technical-art-community-and-talent-signals#Choosing geometry for a close-up prop]]
- [2026-12-07-rss-the-art-of-sending-less-reducing-mobile-api-payloads-without-breaking.md](../raw/2026-12-07-rss-the-art-of-sending-less-reducing-mobile-api-payloads-without-breaking.md) → [[api-testing-and-verification#Testing a smaller mobile response]]
- [2026-12-07-web-add-a-texture-to-the-frame-data-in-urp.md](../raw/2026-12-07-web-add-a-texture-to-the-frame-data-in-urp.md) → [[unity-3d-and-realtime-vfx-patterns#Passing a texture between URP passes]]
- [2026-12-07-web-diagnose-and-solve-problems-in-azure-container-apps.md](../raw/2026-12-07-web-diagnose-and-solve-problems-in-azure-container-apps.md) → [[azure-agent-automation-and-identity#Choosing the scope of Container Apps diagnostics]]
- [2026-12-07-web-dnx-scripts-bypass-global-json-sdk-selection.md](../raw/2026-12-07-web-dnx-scripts-bypass-global-json-sdk-selection.md) → [[dotnet-runtime-and-mobile-2026#Which SDK runs dnx]]
- [2026-12-07-web-introduction-to-the-render-graph-system-in-urp.md](../raw/2026-12-07-web-introduction-to-the-render-graph-system-in-urp.md) → [[unity-3d-and-realtime-vfx-patterns#When a URP texture can outlive a graph]]
- [2026-12-07-web-nuget-locks-directory-moved-on-linux.md](../raw/2026-12-07-web-nuget-locks-directory-moved-on-linux.md) → [[dotnet-dependency-security-and-nuget#Coordinating Linux restores across SDK versions]]
- [2026-12-07-web-reliability-in-azure-container-apps.md](../raw/2026-12-07-web-reliability-in-azure-container-apps.md) → [[azure-agent-automation-and-identity#Recovery after a Container Apps zone failure]]

## December 15 captures

- [2026-12-15-rss-80lv-tokyo-izakaya-environment.md](../raw/2026-12-15-rss-80lv-tokyo-izakaya-environment.md) → [[technical-art-community-and-talent-signals#Dressing an alley for two lighting conditions]]
- [2026-12-15-rss-dotnet-december-2026-servicing.md](../raw/2026-12-15-rss-dotnet-december-2026-servicing.md) → [[dotnet-runtime-and-mobile-2026#December servicing beyond the shared framework]]
- [2026-12-15-rss-dotnet-vllm-aspire.md](../raw/2026-12-15-rss-dotnet-vllm-aspire.md) → [[microsoft-dotnet-ai-stack#When a model scales down before becoming ready]]
- [2026-12-15-rss-github-copilot-programmatic-tool-calling.md](../raw/2026-12-15-rss-github-copilot-programmatic-tool-calling.md) → [[github-copilot-and-app-token-changes#Permissions during programmatic tool calls]]
- [2026-12-15-rss-github-npm-bypass-2fa-publishing.md](../raw/2026-12-15-rss-github-npm-bypass-2fa-publishing.md) → [[github-actions-platform-operations#Direct npm publishing and the proposed expiry date]]
- [2026-12-15-rss-github-package-firewall-pypi.md](../raw/2026-12-15-rss-github-package-firewall-pypi.md) → [[ai-coding-agent-security#PyPI coverage in GitHub package firewall]]
- [2026-12-15-rss-google-tuning-agent-evaluation-metrics.md](../raw/2026-12-15-rss-google-tuning-agent-evaluation-metrics.md) → [[agent-evaluation-and-benchmarks#Calibrating a judge when failures are rare]]
- [2026-12-15-rss-infoq-canva-worker-backpressure.md](../raw/2026-12-15-rss-infoq-canva-worker-backpressure.md) → [[distributed-systems-patterns#Worker concurrency during dependency failures]]
- [2026-12-15-rss-infoq-maestro-mcp-mobile-testing.md](../raw/2026-12-15-rss-infoq-maestro-mcp-mobile-testing.md) → [[mobile-ai-and-react-native-2026#Testing visible but disabled controls]]
- [2026-12-15-rss-marquardt-postmortems-as-evals.md](../raw/2026-12-15-rss-marquardt-postmortems-as-evals.md) → [[agent-evaluation-and-benchmarks#Turning an incident into a private regression case]]
- [2026-12-15-rss-opentelemetry-signed-linux-packages.md](../raw/2026-12-15-rss-opentelemetry-signed-linux-packages.md) → [[opentelemetry-genai-observability-and-ecosystem#Signed Linux repositories and injector activation]]
- [2026-12-15-rss-unity-hell-maiden-timeline-roguelite-levels.md](../raw/2026-12-15-rss-unity-hell-maiden-timeline-roguelite-levels.md) → [[unity-3d-and-realtime-vfx-patterns#Authoring timed encounters with Timeline]]
- [2026-12-15-rss-unity-vespertales-flood-fill-lighting.md](../raw/2026-12-15-rss-unity-vespertales-flood-fill-lighting.md) → [[unity-3d-and-realtime-vfx-patterns#Separating tile reach from light intensity]]
- [2026-12-15-web-azure-gateway-offloading.md](../raw/2026-12-15-web-azure-gateway-offloading.md) → [[distributed-systems-patterns#Identity after gateway TLS termination]]
- [2026-12-15-web-azure-queue-based-load-leveling.md](../raw/2026-12-15-web-azure-queue-based-load-leveling.md) → [[distributed-systems-patterns#When a queue passes overload downstream]]

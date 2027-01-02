# Gamedev Production and Community Signals

## Decision-useful summary
The game-development community feed produced a mix of process advice, tooling experiments, migration methodology, Web3 fairness architecture, job-market signal, AI-assisted production case studies, hybrid app/engine case studies, and novelty projects. Durable points: structured phased production reduces drift; Flash-to-HTML5 migrations should reverse-engineer behavior and rewrite cleanly rather than port decompiled ActionScript; dynamic blockchain games need explicit trust boundaries; small cross-platform libraries, newsletters, and AI-assisted experiments are discovery signals, not adoption proof. [sources: raw/2026-05-04-rss-dev-to-unity-our-4-phase-game-development-process-from-concept-to-laun.md; raw/2026-05-06-rss-dev-to-gamedev-legacy-flash-to-modern-html5-a-developer-s-migration-gu.md; raw/2026-05-06-rss-dev-to-gamedev-when-a-digital-horse-runs-the-fairness-problem-behind-a.md; raw/2026-05-05-rss-dev-to-gamedev-first-release-of-ldl-0-1-a-small-library-with-a-big-sou.md; raw/2026-05-05-rss-dev-to-gamedev-i-built-a-minecraft-mod-where-every-sword-is-an-aws-ser.md; raw/2026-05-04-rss-tech-artists-org-lighting-td-atlantis-animation-santa-cruz-de-tenerife.md; raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md; raw/2026-05-11-rss-dev-to-unity-building-coach-ivy-embedding-a-unity-avatar-inside-a-flut.md; raw/2026-05-11-rss-dev-to-unity-game-dev-digest-issue-330-unity-ai-game-art-and-more.md]

## Claims
- Ocean View Games describes a four-phase game-development process from concept to launch intended to reduce drift, missed deadlines, and budget overruns in messy creative/technical work. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-04-rss-dev-to-unity-our-4-phase-game-development-process-from-concept-to-laun.md]
- Ocean View Games' Flash migration guide says lost-source Flash projects should use decompiled SWFs as reference evidence, document screens/interactions, then rewrite cleanly for HTML5 rather than directly porting decompiled ActionScript. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-dev-to-gamedev-legacy-flash-to-modern-html5-a-developer-s-migration-gu.md]
- The same guide positions Phaser + TypeScript as a practical sweet spot for many 2D Flash-to-HTML5 game migrations, with Unity WebGL reserved for complex applications where full-engine weight is justified. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-dev-to-gamedev-legacy-flash-to-modern-html5-a-developer-s-migration-gu.md]
- Flash migration performance budgets should be set by the weakest target hardware, especially in education deployments; parity testing matters because lesson plans may depend on exact interactions. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-dev-to-gamedev-legacy-flash-to-modern-html5-a-developer-s-migration-gu.md]
- A Web3 horse-racing design article argues that AI can run dynamic simulations off-chain while blockchain records ownership/rules/final records, but fairness depends on making the trust boundary visible, inspectable, replayable, or challengeable. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-dev-to-gamedev-when-a-digital-horse-runs-the-fairness-problem-behind-a.md]
- The Web3 horse-racing article frames game uncertainty as structured uncertainty: outcomes should not be fully predictable or fully random, and auditability should constrain excitement tuning. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-dev-to-gamedev-when-a-digital-horse-runs-the-fairness-problem-behind-a.md]
- LDL 0.1 (Little Directmedia Layer) is presented as a small cross-platform C-oriented library/API intended to run across roughly 30 years of computer history. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-05-rss-dev-to-gamedev-first-release-of-ldl-0-1-a-small-library-with-a-big-sou.md]
- A Minecraft mod article demonstrates a novelty AI-assisted build where swords represent AWS services such as Lambda, S3, and EC2-like scaling concepts. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-05-rss-dev-to-gamedev-i-built-a-minecraft-mod-where-every-sword-is-an-aws-ser.md]
- Atlantis Animation posted a Lighting TD role in Santa Cruz de Tenerife, indicating ongoing demand for technical art / lighting specialists in animation production. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-04-rss-tech-artists-org-lighting-td-atlantis-animation-santa-cruz-de-tenerife.md; raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md]
- Game Dev Digest issue #329 is a broad newsletter aggregation across game design, tools, AI, programming, and Unity/C# news; it is useful for discovery but weaker as primary evidence. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-04-rss-dev-to-unity-game-dev-digest-issue-329-game-design-tools-ai-programmin.md]
- The CivicSurvival case study shows a large AI-assisted Cities: Skylines II mod using Unity DOTS/ECS, custom RAG/MCP navigation, Roslyn analyzers, logs, and audits; it is useful as process evidence but self-reported and not an independent benchmark. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md]
- Coach Ivy shows a product-led architecture decision for mobile game-like UX: use Flutter for normal app/product surfaces and embed Unity only for the reactive 3D avatar layer. confidence: 1 source, last-confirmed 2026-05-11. [source: raw/2026-05-11-rss-dev-to-unity-building-coach-ivy-embedding-a-unity-avatar-inside-a-flut.md]
- Game Dev Digest issue #330 reinforces that Unity AI, GPU-driven art/VFX, localization, tagging, virtual file systems, and asset bundles are active Unity discovery topics, but the Digest itself is an aggregator. confidence: 1 source, last-confirmed 2026-05-11. [source: raw/2026-05-11-rss-dev-to-unity-game-dev-digest-issue-330-unity-ai-game-art-and-more.md]
- Game Dev Digest issue #331 surfaces Unity discovery topics around Unity AI Assistant quality, Unity MCP, AI UI generation/prototyping, grass systems, GC-spike avoidance with Native Collections/Burst, logging pipeline customization, behavior-tree/editor tools, deterministic voxel grids, floating-origin multiplayer worlds, mesh fracture, runtime sprite baking, prefab thumbnails, and Unity path tracing; treat it as a link queue, not primary evidence. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-17-rss-dev-to-unity-game-dev-digest-issue-331-ai-opinions-grass-system-how-to.md]

## Typed entities
- organization: Ocean View Games
- game: The Great Fire of London
- platform/runtime: Adobe Flash
- technology: HTML5
- library: Phaser
- language: TypeScript
- tool: JPEXS Free Flash Decompiler
- concept: behavior specification
- concept: parity testing
- concept: structured uncertainty
- concept: trust boundary
- platform: blockchain
- ecosystem: Polkadot / Substrate
- library: LDL / Little Directmedia Layer
- game/platform: Minecraft
- platform: AWS
- service: AWS Lambda
- service: Amazon S3
- service: Amazon EC2
- organization: Atlantis Animation
- role: Lighting TD
- source/series: Game Dev Digest
- project/mod: CivicSurvival
- game: Cities: Skylines II
- concept: AI-assisted gamedev process
- framework/runtime: Flutter
- concept: hybrid mobile app/engine architecture
- source/series: Game Dev Digest issue #330
- source/series: Game Dev Digest issue #331
- tool: Unity AI Assistant
- protocol/tooling: Unity Model Context Protocol / Unity MCP
- library: Native Collections
- compiler/runtime feature: Burst
- library/tool: FishNet floating origin
- concept: deterministic voxel grid
- concept: runtime sprite baking

## Explicit relationships
- Flash-to-HTML5 migration depends-on source-code availability, asset extraction, behavior documentation, target technology choice, responsive UI work, performance optimization, and parity testing.
- Decompilation contradicts direct-port assumptions because decompiled ActionScript should be reference evidence, not the maintainable codebase.
- Phaser + TypeScript uses web-native rendering/runtime patterns to replace Flash display-list style 2D applications.
- Off-chain AI simulation depends-on blockchain settlement/recording for dynamic Web3 game trust.
- Blockchain records final truth but contradicts expectations that it can cheaply run complex AI/race simulations on-chain.
- phased game-development process fixed project drift by giving concept-to-launch structure.
- LDL uses one API to target a wide historical range of platforms.
- Minecraft AWS sword mod uses AI-assisted development as an implementation accelerator and maps AWS services to game mechanics.
- Lighting TD role depends-on technical art and production-lighting skills.
- Game Dev Digest reinforces discovery coverage but depends-on linked sources for primary evidence.
- CivicSurvival uses AI-assisted implementation with RAG/analyzers/logs to constrain large gamedev system changes.
- Coach Ivy uses a Flutter app shell plus embedded Unity avatar layer to separate product state from character/3D rendering.
- Game Dev Digest uses newsletter aggregation to surface discovery queues, but depends-on primary links for evidence.
- Unity AI Assistant/MCP discovery depends-on direct Unity docs and local editor tests before adoption.

## HoneyDrunk implications
- For internal game prototypes, start with a lightweight phase gate: concept, prototype, production, launch/learn.
- If reviving legacy interactive content, specify behavior first and rewrite cleanly; do not treat recovered/decompiled code as architectural truth.
- For any AI+blockchain/game experiment, write the trust-boundary contract before the economy: what is recorded, replayable, independently checkable, and operator-dependent.
- Novel AI/game demos are good marketing and learning artifacts; do not mistake them for product-market validation.
- Track technical-art talent and reusable shader/VFX resources if Lore/Grid visual production ramps up.
- Treat AI-assisted gamedev case studies as process patterns; validate with HoneyDrunk-specific builds and playtests before adopting wholesale.
- Use Game Dev Digest #331 as a scouting queue for Unity MCP/editor-agent experiments and performance tooling, but inspect the linked primary sources before committing time.
- For character-led app concepts, decide early whether Unity is the whole app or a bounded embedded scene; bounded is usually easier to maintain when commerce/navigation/content flows dominate.

## Confidence and quality notes
- Quality posture: mixed; process/migration/trust-boundary claims are decision-useful, Web3 article is architectural opinion, newsletter aggregation is low-authority, and self-reported case studies need local validation.
- Weak claims: AWS Minecraft mod and LDL need repo/docs inspection before technical adoption; Polkadot/Substrate claim is source-author interest, not an independent recommendation.
- Privacy filter: no private person details copied beyond public author/org/role names.

## 2026-05-18 compile additions

### Claims
- Albion Online is a long-running Unity MMO architecture case study: a small team sustained cross-platform PvP by using a single Unity project, strict simulation/visualization separation, platform-specific controls/UI, CI validation, local full-stack dev loops, and community-informed platform/server decisions. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-unity-blog-architecting-albion-online-how-sandbox-interactive-built-a-.md]
- Sandbox Interactive reports that splitting Albion Online from one US global server to Asia and Europe servers improved latency, made combat more reactive, and boosted player numbers, while fragmenting the community somewhat. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-unity-blog-architecting-albion-online-how-sandbox-interactive-built-a-.md]
- Unity for Humanity 2026 is a real-time-3D/social-impact funding signal, with projects spanning self-care games, climate/AR education, VR rehab, MR burn training, language preservation, adaptive sports, and care-worker empathy training. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-unity-blog-unity-for-humanity-2026-winner-announcement.md]

### Typed entities
- game: Albion Online
- studio: Sandbox Interactive
- pattern: community-informed live operations
- pattern: regional server split
- program: Unity for Humanity
- concept: real-time 3D for social impact

### Explicit relationships
- Cross-platform live games depend-on CI validation, input-specific control design, and weakest-device performance baselines.
- Community feedback caused Albion Online server-region expansion, but final product decisions remained with the studio.
- Impact-game funding depends-on measurable audience/problem fit, prototype/distribution plans, and social-good alignment.

## 2026-05-23 compile additions

### Claims
- Game Developer's Patch Notes #53 reports imminent Bungie layoff concerns, a new studio by former BioWare developers, GTA VI still targeting November, Xbox leadership changes, and Nex Playground expansion; the captured article is noisy but useful as industry-market signal. confidence: 1 trade-press source, last-confirmed 2026-05-23. [source: raw/2026-05-23-rss-game-developer-layoffs-imminent-at-bungie-former-bioware-devs-launch-n.md]
- Game Developer reports Take-Two expects approximately $8B in FY27 revenue, driven by Grand Theft Auto VI, and notes Grand Theft Auto V is nearing 230M lifetime sales. confidence: 1 trade-press source, last-confirmed 2026-05-23. [source: raw/2026-05-23-rss-game-developer-take-two-expects-to-earn-8b-in-fy27-thanks-to-grand-the.md]

### Typed entities
- company: Bungie
- company: BioWare
- company: Take-Two Interactive
- franchise/game: Grand Theft Auto VI
- franchise/game: Grand Theft Auto V
- product/company: Nex Playground
- concept: game industry layoffs
- concept: AAA launch revenue concentration

### Explicit relationships
- Take-Two FY27 outlook depends-on Grand Theft Auto VI launch performance.
- AAA market expectations can distort game-industry revenue signals because one franchise launch dominates annual projections.

### HoneyDrunk implications
- Treat AAA financial headlines as market climate/context, not directly transferable indie revenue evidence.
- Layoff/new-studio signals may matter for talent availability and partner scouting, but need primary/local follow-up before action.

## 2026-05-24 compile additions

### Claims
- Game Developer reports Subnautica 2 sold four million copies within a week of its 2026-05-14 Early Access launch, including two million copies in the first 12 hours per Gematsu/press-release reporting. confidence: 1 trade-press source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-game-developer-subnautica-2-hits-four-million-sales.md]
- The same source notes Subnautica 2 had “very positive” Steam reviews and launched successfully despite a high-profile legal dispute between ousted Unknown Worlds leadership and Krafton. confidence: 1 trade-press source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-game-developer-subnautica-2-hits-four-million-sales.md]

### Typed entities
- game: Subnautica 2
- studio: Unknown Worlds
- company: Krafton
- platform: Steam
- launch model: Early Access
- concept: community-feedback-driven development

### Explicit relationships
- Subnautica 2 Early Access performance reinforces that established IP plus community feedback can produce strong early sales despite corporate/legal turbulence.
- Early Access success depends-on ongoing community feedback, but initial sales also depends-on franchise reputation and launch visibility.

### HoneyDrunk implications
- Treat Subnautica 2 as AAA/established-IP market signal, not indie baseline; the durable lesson is that Early Access must be paired with credible community-feedback loops.

## 2026-05-30 compile additions

### Claims
- The RuneScape networking teardown shows 2004 Jagex optimized multiplayer protocol design around hard dial-up constraints: small opcodes, variable/fixed packet bodies, waypoint deltas, bit-packed movement/update flags, relative coordinates, and cached byte-aligned detail buffers. confidence: 1 reverse-engineering source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-jkm-dev-how-2004-runescape-fit-a-multiplayer-rpg-into-56k-dial-up.md; page: [[realtime-game-network-protocol-design]]]
- The durable production lesson is constraint-driven architecture: tight protocol co-design is right when client/server ship together and bandwidth is binding, while verbose self-describing protocols remain right when independent deployability/debugging/change velocity are binding. confidence: 1 reverse-engineering source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-jkm-dev-how-2004-runescape-fit-a-multiplayer-rpg-into-56k-dial-up.md; page: [[realtime-game-network-protocol-design]]]
- Black Eye 2.0 reinforces camera systems as production infrastructure: fragile special-case camera code slows iteration, while adaptive/directable camera behaviors can support gameplay, cinematic, trailer, and virtual-production work from one system. confidence: 1 80 Level interview source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-80-level-how-black-eye-2-0-is-rethinking-how-video-game-camera-systems.md; page: [[game-camera-systems]]]

### Typed entities
- game: RuneScape
- company: Jagex
- page: [[realtime-game-network-protocol-design]]
- product/tool: Black Eye 2.0
- page: [[game-camera-systems]]
- concept: constraint-driven architecture
- concept: adaptive camera system

### Explicit relationships
- Realtime game protocol design depends-on the binding constraint: bandwidth, latency, server assembly cost, debuggability, or independent deployability.
- Camera systems depend-on iteration-friendly authoring models because gameplay and cinematic needs change throughout production.

### HoneyDrunk implications
- For multiplayer or networked simulation prototypes, choose protocol verbosity/compactness based on actual deployment/versioning constraints.
- Treat cameras and networking as first-order production systems early in game prototypes, not polish-layer details.

## 2026-05-31 compile additions

### Claims
- The data-driven ability/combat system source argues that abilities should be first-class data assets with composed primitives for costs, cooldowns, targeting, effects, tags, and instancing rather than bespoke handwritten scripts per ability. confidence: 1 source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-dev-to-gamedev-building-a-data-driven-ability-combat-system.md]
- The source recommends a small canonical runtime model: `AbilityDefinition`, `EffectSpec`, `AttributeSet`, tag taxonomy, and `TargetingDescription`, with runtime components for ability ownership, cooldowns, effect buffers, and targeting. confidence: 1 source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-dev-to-gamedev-building-a-data-driven-ability-combat-system.md]
- For multiplayer combat, the source recommends server-authoritative resolution, client-side prediction for feel-critical actions, sanitized target snapshots, rate limits, batching, reconciliation, and lag-compensated targeting where appropriate. confidence: 1 source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-dev-to-gamedev-building-a-data-driven-ability-combat-system.md]
- The source treats balancing as a telemetry/live-ops loop: every activation, resolve outcome, cancel, tick, rollback, and major attribute change should emit events, and numeric changes should roll out through remote config/experiments with a kill switch. confidence: 1 source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-dev-to-gamedev-building-a-data-driven-ability-combat-system.md]

### Typed entities
- concept: data-driven ability system
- artifact: `AbilityDefinition`
- artifact: `EffectSpec`
- artifact: `AttributeSet`
- artifact: gameplay tag taxonomy
- artifact: `TargetingDescription`
- pattern: server-authoritative combat
- pattern: client-side prediction
- pattern: lag compensation
- product/service: Unity Remote Config
- product/service: PlayFab Experiments
- product/service: GameAnalytics

### Explicit relationships
- Ability systems use data assets to separate designer tuning from engine execution.
- Server-authoritative resolution depends-on sanitized client intents and authoritative attribute mutation.
- Client prediction complements authoritative resolution when feel matters but cannot supersede server validation.
- Live balancing depends-on telemetry, staged rollout, and rollback controls rather than manual guesswork.

### HoneyDrunk implications
- If HoneyDrunk prototypes combat, start with an ability schema, tag taxonomy, telemetry event taxonomy, and server-authority contract before adding many effects.
- Treat designer scripting hooks as curated APIs; direct attribute writes from scripts should be blocked outside the effect system.

## 2026-06-01 compile additions

### Claims
- The mobile reward-economy source defines a reward economy as the system of reward types, timing, value, and behavioral purpose across daily rewards, missions, battle passes, level rewards, rewarded ads, gacha, and events; it distinguishes reward delivery from the currency economy. confidence: 1 DEV.to gamedev source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-how-to-build-a-reward-economy-for-a-mobile-game.md]
- The source argues each reward type should have a distinct behavioral role: daily rewards drive return visits, missions direct behavior, battle passes anchor long-term engagement, level rewards celebrate progress, ads monetize attention, gacha acquires rare items, and events re-engage players. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-how-to-build-a-reward-economy-for-a-mobile-game.md]
- The source recommends balancing reward sources against each other because stacking too many high-value rewards devalues the economy; gacha drop rates and pity systems are framed as trust/ethics requirements. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-how-to-build-a-reward-economy-for-a-mobile-game.md]

### Typed entities
- concept: mobile reward economy
- reward type: daily login reward
- reward type: mission reward
- reward type: battle pass reward
- reward type: level reward
- reward type: rewarded ad
- reward type: gacha
- reward type: event reward
- control: gacha drop-rate disclosure
- control: pity system

### Explicit relationships
- Reward economy depends-on currency economy but is not identical to it.
- Battle pass rewards use season XP and tier structure to create retention loops.
- Gacha trust depends-on published rates and pity rules.
- Events can cause inflation when injected rewards exceed available sinks.

### HoneyDrunk implications
- For mobile/free-to-play concepts, define reward behavioral intent and sink/source balance before implementation.
- Treat gacha, ads, and FOMO events as trust-sensitive systems requiring policy/design review, not only economy math.

## 2026-06-02 compile additions

### Claims
- GameMaker launched GMRT and GM-CLI to support larger teams, broader language backgrounds, preferred external environments, automation, API access, GitHub Actions, MCP Server use, and optional Claude Code-assisted workflows. confidence: 1 Game Developer trade-press source quoting GameMaker, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-game-developer-gamemaker-incorporates-claude-code-to-enable-ai-assiste.md]
- GameMaker head Russell Kay described the AI tooling as opt-in and complementary, with developers deciding whether to use it; the underlying production signal is that game tools are adding CLI/API/MCP automation surfaces around engines that were historically IDE-centric. confidence: 1 Game Developer trade-press source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-game-developer-gamemaker-incorporates-claude-code-to-enable-ai-assiste.md]

### Typed entities
- engine/tool: GameMaker
- runtime: GMRT
- command-line tool: GM-CLI
- product: Claude Code
- protocol: MCP Server
- platform: GitHub Actions
- company: Opera

### Explicit relationships
- GameMaker GM-CLI uses command-line/API access to enable automation and AI-assisted workflows outside the IDE.
- Optional AI assistance complements, but does not supersede, conventional engine/runtime/toolchain workflows.

### HoneyDrunk implications
- When evaluating engines, include CLI/API/build automation and MCP/scriptability as first-class criteria because AI-assisted workflows need machine-operable project surfaces.

## 2026-06-03 compile additions

### Claims
- Turnkit's article frames hybrid turn-based multiplayer as a production-speed tradeoff: a generic server owns turn enforcement, hidden-data visibility, reconnects, and event flow while teams avoid duplicating every rule on a custom authoritative server. confidence: 1 self-authored product/source article, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-dev-to-kill-the-double-coding-tax-a-hybrid-approach-to-authoritative-m.md]
- Game Developer's Control Resonant interview describes Remedy's "vision propagation" practice: a creative director and discipline leads workshop core pillars early, then leads translate that vision into team-level ownership and production decisions. confidence: 1 trade-press interview source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-game-developer-how-to-direct-unconventional-games-like-control-resonan.md]
- The Control Resonant source frames production alignment as especially important for unconventional genres/settings because new mechanics and strange worlds have few obvious external references; top-down forcing is presented as less effective than team investment and the ability to drop ideas that do not work. confidence: 1 trade-press interview source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-game-developer-how-to-direct-unconventional-games-like-control-resonan.md]

### Typed entities
- product/service: Turnkit
- game: Control Resonant
- studio: Remedy Entertainment
- person: Mikael Kasurinen
- concept: vision propagation
- concept: discipline leads
- concept: unconventional game production
- concept: hybrid turn-based multiplayer

### Explicit relationships
- Hybrid turn-based server patterns trade strict server-authored game rules for lower duplicated implementation cost and generic authority services.
- Vision propagation depends-on early shared pillar work and lead-level ownership rather than a director repeatedly restating the same top-down instruction.
- Unconventional game production depends-on stronger internal alignment because fewer genre conventions can serve as external decision rails.

### HoneyDrunk implications
- For small turn-based prototypes, consider generic authority services only after deciding what cheating/collusion risk is acceptable for the match type.
- For unusual HoneyDrunk game concepts, write core pillars and ownership boundaries early, then let discipline leads/tool owners translate them into concrete constraints and kill criteria.

### Quality notes
- Turnkit is a self-authored product source; Remedy is a trade-press interview. Both are production-pattern signals, not universal process proof.

## 2026-06-04 compile additions

### Claims
- Ludeo's Indie Program lets Steam developers convert gameplay clips into instantly playable snippets and offers creator marketing support, integration help, creator access, grants up to $10,000, and possible top-campaign support up to $50,000. confidence: 1 trade-press source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-80-level-ludeo-converts-clips-of-your-games-into-instantly-playable-sn.md]
- Ludeo is positioned as a creator-driven discovery funnel: playable snippets reduce the gap between watching a creator clip and trying the game, similar in intent to playable ads, cloud-streamed demos, browser demos, and instant trials. confidence: 1 trade-press source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-80-level-ludeo-converts-clips-of-your-games-into-instantly-playable-sn.md]
- Unity Pipeline Automation reinforces that production scale in 3D/games often shifts bottlenecks from scene creation to repeatable asset processing, validation, format conversion, and notification pipelines. confidence: 1 Unity source, last-confirmed 2026-06-04. [source: raw/2026-06-04-rss-unity-blog-what-is-unity-pipeline-automation.md; page: [[unity-3d-and-realtime-vfx-patterns]]]

### Typed entities
- company/product: Ludeo
- program: Ludeo Indie Program
- platform: Steam
- concept: playable gameplay snippet
- concept: creator-driven discovery
- product: Unity Pipeline Automation
- workflow: asset processing pipeline

### Explicit relationships
- Playable snippets use creator content as a direct acquisition funnel rather than only awareness media.
- Creator discovery depends-on reducing friction from watch intent to playable experience.
- 3D production pipelines depend-on asset validation, conversion, processing, and collaboration automation as projects scale.

### HoneyDrunk implications
- For small game launches, evaluate playable-snippet marketing only after checking SDK/integration cost, player-data/privacy terms, platform constraints, and whether the game has compelling short moments.
- Treat creator marketing support as distribution signal, not proof that a game concept will retain players after the snippet.

## 2026-06-10 compile additions: Hollowbody solo-production lessons

### Source-backed claims
- Hollowbody's production shows a solo developer using retro visual constraints, fixed-camera survival horror conventions, Unity, and PlayMaker to keep a cyberpunk horror project shippable. Source: `raw/2026-06-10-web-80-level-how-hollowbody-blends-silent-hill-inspirations-with-cyberpunk-horror.md`. confidence: 1 source, last-confirmed 2026-06-10.
- The creator's strongest postmortem lesson is to spend more time battle-testing movement, combat, game feel, and greybox layout before investing heavily in atmosphere and finished art. Source: `raw/2026-06-10-web-80-level-how-hollowbody-blends-silent-hill-inspirations-with-cyberpunk-horror.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: Hollowbody
- person: Nathan Hamley
- project: Headware Games
- concept: solo game production
- concept: survival-horror greyboxing

### Explicit relationships
- Solo production depends-on disciplined scope constraints and fast pivoting.
- Survival-horror atmosphere depends-on movement/combat/layout fundamentals being tested first.

### HoneyDrunk implications
- For HoneyDrunk game prototypes, require playable feel and navigation evidence before art-complete milestones.
- Retro constraints can be a production strategy, not just a nostalgic art choice.

### Quality notes
- Source is practitioner/trade press. The lesson is useful as production guidance, not a universal rule.

## 2026-06-18 compile additions: Epic Lore version control and UE6 interoperability direction

### Source-backed claims
- Epic's Lore version control system is described as an open-source, centralized, content-addressed system optimized for projects that combine code with large binary assets, using Merkle trees, immutable revision chains, binary-first storage, deduplication, and sparse/on-demand hydration. Source: `raw/2026-06-18-web-80-lv-epic-games-presented-open-sourced-version-control-system.md`. confidence: 1 trade-press source quoting Epic positioning, last-confirmed 2026-06-18.
- Epic positions Lore against Git-plus-LFS and proprietary binary-asset systems by emphasizing first-class chunked storage, offline/sparse workflows, multi-tenant isolation, open specifications, and extensibility across C/C++, C#, Rust, Go, Python, and JavaScript. Source: `raw/2026-06-18-web-80-lv-epic-games-presented-open-sourced-version-control-system.md`. confidence: 1 source, last-confirmed 2026-06-18.
- Game Developer reports Epic's UE6 direction as merging UE5 and UEFN into a unified engine, shifting toward Verse, interoperable content/code/economies, AI pipeline features, first-class glTF/USD formats, and open specifications where standards do not exist; early access is described for late 2027. Source: `raw/2026-06-18-web-gamedeveloper-com-unreal-engine-6-will-merge-ue5-and-uefn-into-one-eng.md`. confidence: 1 trade-press source, last-confirmed 2026-06-18.

### Typed entities
- product: Epic Lore version control
- engine: Unreal Engine 6 / UE6
- tool/platform: Unreal Editor for Fortnite / UEFN
- language: Verse
- standard: glTF
- standard: USD
- concept: binary-first version control
- concept: smart asset interoperability
- concept: cross-game economy portability

### Explicit relationships
- Binary-first version control depends-on content-addressed chunk storage, deduplication, sparse hydration, and locking/replication workflows for large asset teams.
- Epic Lore complements or competes with Git LFS and proprietary game-asset version-control systems.
- UE6 interoperability depends-on Verse APIs, asset conventions, open formats, and ecosystem/economy rules, not only renderer/editor features.
- Fortnite integration may complement UE6 distribution for some projects while contradicting a fully platform-neutral strategy for others.

### HoneyDrunk implications
- Keep Epic Lore on the watchlist for future large-binary game/film repositories, but do not migrate without testing Windows workflows, locking, offline behavior, Git interop, hosting, backups, and editor integration.
- Treat UE6/Verse/UEFN convergence as strategic direction, not immediate production guidance. Any HoneyDrunk Unreal planning should preserve exit options until tooling, licensing, and interoperability details are concrete.

### Quality notes
- 80 Level and Game Developer are trade-press sources summarizing Epic announcements. Validate against Epic's primary docs before tool or engine commitments.

## 2026-06-20 compile additions: UE6 reaction signal

### Source-backed claims
- 80 Level's State of Unreal reaction roundup reinforces that Epic's UE6 direction is being interpreted as a production-ecosystem shift, not only an engine feature release: UE5/UEFN convergence, Verse, interoperable content, MCP/AI editor workflows, Epic Lore version control, faster iteration, lower cook times, and broader mobile/Fortnite-connected distribution are grouped as one strategic direction. Source: `raw/2026-06-20-web-80-level-state-of-unreal-ue6-reactions-hype-skepticism-and-what-it-mea.md`. confidence: 1 trade-press reaction roundup, last-confirmed 2026-06-20.
- The same roundup records skepticism around Blueprint/Actor deprecation, Verse/Scene Graph migration, accessibility for non-programmer creators, authorship expectations, and disruption to existing Unreal teams; Epic's roadmap language says early UE6 versions keep Actors and Blueprints while conversion tools mature, with early access targeted for late 2027. Source: `raw/2026-06-20-web-80-level-state-of-unreal-ue6-reactions-hype-skepticism-and-what-it-mea.md`. confidence: 1 source, last-confirmed 2026-06-20.

### Typed entities
- engine: Unreal Engine 6 / UE6
- platform: Unreal Editor for Fortnite / UEFN
- language/runtime: Verse
- framework: Scene Graph
- feature: Blueprints
- feature: Actors
- protocol/tooling: Model Context Protocol / MCP
- product/tool: Epic Lore version control
- concept: interoperable content
- concept: AI-assisted editor workflow

### Explicit relationships
- UE6 depends-on Verse, Scene Graph, interoperable content conventions, and UEFN convergence to become a unified creation ecosystem.
- Blueprint deprecation contradicts Unreal's existing accessibility story unless conversion tools, editor affordances, and training paths preserve creator productivity.
- MCP-powered editor workflows complement engine automation but increase the need for source-control, authorship, and production-policy decisions.

### HoneyDrunk implications
- Treat UE6 as a late-2027+ strategic watchlist item. Do not anchor current production plans on UE6-specific promises without primary Epic docs and migration tests.
- If HoneyDrunk evaluates Unreal for future work, include Verse readiness, Blueprint migration, Epic Lore/Git interop, AI tool policy, and non-programmer workflow impact in the spike criteria.

### Quality notes
- 80 Level is secondary/trade-press reaction coverage. Useful for sentiment and risk mapping, not sufficient for engine migration decisions.

## 2026-06-21 compile additions: Epic Lore primary repository reinforcement

### Source-backed claims
- The GitHub capture for `EpicGames/lore` reinforces the prior Epic Lore entry with a primary repository surface: Epic describes Lore as an open-source next-generation version-control system. Source: `raw/2026-06-21-web-epic-games-github-epicgames-lore-lore-is-a-next-generation-open-source.md`. confidence: 1 primary repository capture, last-confirmed 2026-06-21.

### Typed entities
- repository: `EpicGames/lore`
- product: Epic Lore version control
- platform: GitHub

### Explicit relationships
- The primary GitHub repository complements the earlier 80 Level/trade-press source for Epic Lore, but repository maturity, docs, releases, hosting, and client tooling still require direct inspection before adoption.

### HoneyDrunk implications
- If large-binary version control becomes relevant, inspect the Epic Lore repository directly rather than relying on trade-press summaries.

### Quality notes
- Primary repository capture is stronger than trade press for project existence, but adoption still needs local workflow testing.

## 2026-06-22 compile additions: small-scope market signal

### Source-backed claims
- Game Developer reports that `Thank You For Your Application`, an indie narrative interview simulator, recouped its five-figure development/localization/marketing budget within about 22 hours and had roughly 135,000 Steam wishlists at launch. Source: `raw/2026-06-22-rss-gamedeveloper-com-larger-budgets-and-longer-schedules-do-not-lead-to-b.md`. confidence: 1 trade-press/interview source, last-confirmed 2026-06-22.
- The same source uses the game as a counter-signal to the assumption that larger budgets and longer schedules automatically produce better outcomes; treat it as a single-case market signal, not a general indie revenue rule. Source: `raw/2026-06-22-rss-gamedeveloper-com-larger-budgets-and-longer-schedules-do-not-lead-to-b.md`. confidence: 1 source, last-confirmed 2026-06-22.

### Typed entities
- game: `Thank You For Your Application`
- genre: narrative interview simulator
- platform: Steam
- metric: wishlist count
- concept: small-scope indie production
- concept: budget recoup timing

### Explicit relationships
- Small-scope games can outperform budget expectations when concept, market timing, wishlists, and launch visibility align.
- One successful indie launch does not supersede the need for market validation, scope control, localization cost planning, and platform strategy.

### HoneyDrunk implications
- For small game concepts, prioritize a sharp playable premise, wishlist/marketing validation, and scope control over expanding budget or schedule by default.
- Track launch metrics such as wishlist count, conversion, budget, localization cost, and recoup window when evaluating comparable indie opportunities.

### Quality notes
- Trade-press/interview source. Useful as market-signal evidence, but not enough to forecast HoneyDrunk launch performance.

## 2026-06-23 compile additions: mobile UA optimization and survival-horror sequel design

### Source-backed claims
- Unity's Playrix/Township case study says Unity Ads D28 IAP ROAS optimization helped Playrix scale Township campaigns, especially on Google Play, by accepting higher CPI when longer-term retention/revenue per install supported D28 performance versus D7-only optimization. Source: `raw/2026-06-23-rss-unity-blog-how-playrix-is-growing-township-with-unity-ads-d28-iap-roas.md`. confidence: 1 Unity/vendor case study, last-confirmed 2026-06-23.
- Game Developer's Alien: Isolation 2 interview reports that Creative Assembly views the long gap after the original game as helpful because the original built a stronger audience over time and the team can return with clearer sequel expectations. Source: `raw/2026-06-23-rss-game-developer-how-a-12-year-wait-made-alien-isolation-2-a-better-sequ.md`. confidence: 1 trade-press interview source, last-confirmed 2026-06-23.
- The Alien: Isolation 2 capture contains recoverable article/interview content but substantial Game Developer navigation and related-content boilerplate, so production claims should remain interview-signal rather than deep design doctrine until cleaner article extraction is available. Source: `raw/2026-06-23-rss-game-developer-how-a-12-year-wait-made-alien-isolation-2-a-better-sequ.md`; page: [[browser-snapshot-source-quality]]. confidence: 1 source-quality-qualified source, last-confirmed 2026-06-23.

### Typed entities
- company: Playrix
- game: Township
- product: Unity Ads
- product/optimizer: D28 IAP ROAS optimizer
- product/platform: Unity Vector
- metric: D7 ROAS
- metric: D28 ROAS
- studio: Creative Assembly
- game: Alien: Isolation 2
- genre: survival horror

### Explicit relationships
- D28 optimization depends-on long-term retention and revenue curves; it can complement D7 optimization when scale and payback windows justify higher early acquisition costs.
- Survival-horror sequel design depends-on audience memory, franchise expectations, pacing, stealth/action balance, and the original hook's durability.
- Vendor case studies and trade interviews complement market scouting but do not supersede local game KPI or prototype evidence.

### HoneyDrunk implications
- For mobile/user-acquisition work, compare D7 and D28 curves before judging campaign success; shorter payback windows may undercount long-term value.
- For sequel/spiritual-successor thinking, audience buildup and time-between-releases can be an asset when the original concept has durable identity.
- Treat ad-network case studies as directional; require cohort economics, platform split, creative mix, and budget constraints before applying them.

### Quality notes
- Unity is a vendor/studio case study. Game Developer is trade/interview content with noisy extraction.

## 2026-06-28 compile additions: Temtem Pioneers genre blend

### Source-backed claims
- 80 Level's Crema interview says `Temtem: Pioneers` blends survival crafting, creature collection, real-time combat, solo/offline play, and co-op, with bosses adapting to the number of players present. Source: `raw/2026-06-28-rss-80-level-developing-valheim-style-creature-collection-mmo-adventure.md`. confidence: 1 trade/interview source, last-confirmed 2026-06-28.
- The same source says Crema moved from its prior Temtem style into Unreal Engine 5 and had to adapt pipeline/tooling, open-world design, camera flexibility, higher-detail models, and animations because players can view the world from more angles and distances. Source: `raw/2026-06-28-rss-80-level-developing-valheim-style-creature-collection-mmo-adventure.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The interview positions player motivation around combat-to-taming loops, biome discovery, traversal mounts, resource gathering support, and community feedback from early backer alpha builds. Source: `raw/2026-06-28-rss-80-level-developing-valheim-style-creature-collection-mmo-adventure.md`. confidence: 1 source, last-confirmed 2026-06-28.

### Typed entities
- studio: Crema
- game: Temtem
- game: Temtem: Pioneers
- engine: Unreal Engine 5
- genre: survival crafting
- genre: creature collection
- mode: solo/offline
- mode: co-op
- concept: adaptive boss scaling
- milestone: early backer alpha

### Explicit relationships
- Survival crafting and creature collection complement each other when combat, taming, traversal, and resource gathering reinforce the same exploration loop.
- Engine migration depends-on pipeline retraining, camera/fidelity expectations, and asset-detail changes.
- Co-op/solo parity depends-on encounter scaling and shared progression design rather than only network support.

### HoneyDrunk implications
- For genre-blend prototypes, test the core loop first: why combat, collection, building, and exploration feed each other.
- Treat engine migration as production-risk work even when the new engine better fits the target game.
- If co-op is promised, define scaling and offline/solo experience early; adding it late affects combat, pacing, and content cost.

### Quality notes
- 80 Level is trade/interview evidence. Useful as production-signal scouting, not proof of market performance or engine fit for HoneyDrunk.

## 2026-06-29 compile additions: Skybound franchise game strategy

### Source-backed claims
- Game Developer's Skybound podcast capture says Skybound expanded into video games through in-house studio Quarter Up and the release of `Invincible VS.`, treating every franchise entry point as a quality bar rather than only a licensing channel. Source: `raw/2026-06-29-rss-game-developer-inside-skybound-s-video-game-strategy-ft-david-da-alper.md`. confidence: 1 trade/podcast source, last-confirmed 2026-06-29.
- The same source frames franchise expansion as risky even for known IP because competitive games need production quality, market fit, and international strategy; Brazil is called out as a territory consideration in the captured summary. Source: `raw/2026-06-29-rss-game-developer-inside-skybound-s-video-game-strategy-ft-david-da-alper.md`. confidence: 1 source with noisy extraction, last-confirmed 2026-06-29.

### Typed entities
- company: Skybound Entertainment
- studio: Quarter Up
- game/IP: Invincible
- game: Invincible VS.
- person: David Alpert
- person: Jon Goldman
- concept: transmedia franchise expansion
- market: Brazil

### Explicit relationships
- In-house game studios can complement IP licensing when franchise quality control and long-term capability matter.
- Known IP does not supersede production execution; adaptation success depends-on gameplay quality and audience fit.
- International expansion depends-on territory-specific market knowledge, not only global brand recognition.

### HoneyDrunk implications
- For future HoneyDrunk IP or mascot experiments, treat game adaptation as product strategy, not just content reuse.
- Require prototype quality and market-fit evidence before assuming an existing audience will carry a game.

### Quality notes
- Trade/podcast capture includes heavy site boilerplate. Claims are kept to the article summary and high-level strategy, not fine-grained business details.

## 2026-07-05 compile additions: Red Rover restructuring and Unity June release surface

### Source-backed claims
- Game Developer reports that Red Rover Interactive is laying off an undisclosed number of employees across Newcastle and Oslo as part of a restructuring intended to put the company on more sustainable footing during the next development phase for `Enginefall`. Source: `raw/2026-07-05-rss-game-developer-enginefall-developer-red-rover-interactive-is-making-la.md`. confidence: 1 trade/news source, last-confirmed 2026-07-05.
- The same source says Red Rover had raised USD 5 million when it broke cover and later a USD 15 million Krafton-led investment for `Enginefall`, which is slated for 2026 and had more than 300,000 Steam wishlists in the report. Source: `raw/2026-07-05-rss-game-developer-enginefall-developer-red-rover-interactive-is-making-la.md`. confidence: 1 trade/news source with noisy extraction, last-confirmed 2026-07-05.
- Unity's June 2026 "Made with Unity" roundup lists broad Unity commercial/community output across Day of the Devs, Wholesome Direct, Steam Next Fest, early-access launches, and full releases including `33 Immortals` and `Zenless Zone Zero` 1.0. Source: `raw/2026-07-05-rss-unity-blog-games-made-with-unity-june-2026-in-review.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 Unity vendor/community roundup source, last-confirmed 2026-07-05.

### Typed entities
- studio: Red Rover Interactive
- game: Enginefall
- company/investor: Krafton
- location: Newcastle, UK
- location: Oslo, Norway
- platform: Steam
- engine/platform: Unity
- event: Day of the Devs Summer Game Fest 2026
- event: Wholesome Direct 2026
- game: 33 Immortals
- game: Zenless Zone Zero

### Explicit relationships
- Survival/crafting shooter production depends-on financing runway, launch timing, wishlists, and team sustainability, not only visible market interest.
- Layoffs at a funded studio can contradict surface-level confidence from investment and wishlist metrics.
- Unity release roundups complement engine-market scouting by showing breadth of shipped titles but do not prove engine fit for a specific HoneyDrunk prototype.

### HoneyDrunk implications
- Treat wishlist counts and funding as incomplete production-health indicators; monitor burn, scope, launch window, team stability, and partner constraints together.
- Use Unity roundup lists as genre/market scouting leads, not as proof that Unity is the right runtime for any specific title.

### Quality notes
- Game Developer capture contains site boilerplate but recoverable article claims. Unity source is vendor-authored and promotional; useful for market-surface scouting only.

## 2026-07-06 compile additions: EVE Online Carbon open source

### Source-backed claims
- Game Developer reports that Fenris Creations, formerly CCP Games, has open sourced Carbon, the cross-platform game-engine framework behind EVE Online's persistent universe, player-driven economy, and large-scale PvP battles. Source: `raw/2026-07-06-rss-game-developer-eve-online-s-cross-platform-game-engine-framework-is-no.md`. confidence: 1 trade/news source, last-confirmed 2026-07-06.
- The report says the open-source release spans more than two dozen Carbon modules, including Destiny for physics simulation/pathfinding, Trinity for graphics, and components for networking, UI, audio, resource management, scripting, scheduling, and scalable-online-experience tooling. Source: `raw/2026-07-06-rss-game-developer-eve-online-s-cross-platform-game-engine-framework-is-no.md`. confidence: 1 source with press-release basis, last-confirmed 2026-07-06.
- Fenris says it will continue using Carbon for EVE Online and the in-development space survival MMO EVE Frontier. Source: `raw/2026-07-06-rss-game-developer-eve-online-s-cross-platform-game-engine-framework-is-no.md`. confidence: 1 trade/news source, last-confirmed 2026-07-06.

### Typed entities
- company/studio: Fenris Creations
- former company name: CCP Games
- game: EVE Online
- game: EVE Frontier
- engine/framework: Carbon
- module: Destiny
- module: Trinity
- concept: persistent virtual world
- concept: large-scale PvP simulation

### Explicit relationships
- Carbon uses Destiny and Trinity as major subsystems for simulation/pathfinding and rendering.
- Open-sourcing Carbon complements prior large-scale MMO architecture signals, but repository maturity, license terms, build tooling, and Windows ergonomics require primary inspection.
- EVE Online's live-world architecture depends-on specialized simulation, networking, UI, scheduling, and resource-management systems rather than a renderer alone.

### HoneyDrunk implications
- Treat Carbon as a useful source-reading and architecture reference for persistent-world systems, not as an adoption candidate without deep repository review.
- If HoneyDrunk studies MMO or large-scale simulation patterns, inspect Carbon modules directly for boundaries between simulation, rendering, tools, and operations.

### Quality notes
- Game Developer capture contains boilerplate and appears partly press-release based. Claims are useful for discovery; adoption or technical claims need the GitHub repositories and license review.

## 2026-07-07 compile additions: solo card-shop simulation production

### Source-backed claims
- 80 Level's interview says `TCG Card Shop Simulator` centers on shop management, card pack opening, card collection, selling, tournaments, trading, decoration, and a playable TCG planned for 1.0. Source: `raw/2026-07-07-web-solo-developer-on-creating-a-simulation-game-about-a-local-game-store.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 trade/interview source, last-confirmed 2026-07-07.
- The developer says the core loop was built from item/restocking, pack opening, collection, and customer systems, then expanded feature-by-feature, while Unity Asset Store packages handled commodity needs such as localization and pathfinding. Source: `raw/2026-07-07-web-solo-developer-on-creating-a-simulation-game-about-a-local-game-store.md`. confidence: 1 source, last-confirmed 2026-07-07.
- The interview identifies performance, loading time, profiling, culling, unnecessary rendering, and porting bandwidth as major constraints; General Arcade helped with porting so the solo developer could focus on the 1.0 playable TCG. Source: `raw/2026-07-07-web-solo-developer-on-creating-a-simulation-game-about-a-local-game-store.md`. confidence: 1 source, last-confirmed 2026-07-07.
- The developer says Reddit feedback and unplanned YouTuber/streamer pickup drove attention after Early Access, making influencers a future marketing-planning consideration. Source: `raw/2026-07-07-web-solo-developer-on-creating-a-simulation-game-about-a-local-game-store.md`. confidence: 1 source, last-confirmed 2026-07-07.

### Typed entities
- game: TCG Card Shop Simulator
- developer: Ding Shen Sia
- studio/vendor: General Arcade
- engine: Unity
- package/tool: I2 Localization
- package/tool: A* Pathfinding Pro
- platform/community: Reddit
- role/channel: YouTubers and streamers

### Explicit relationships
- Solo simulation games depend-on a tight core loop before feature expansion; shop systems, collection, customers, and automation must reinforce one another.
- Asset Store packages complement solo development by replacing commodity systems, but do not remove integration/performance responsibility.
- Porting support can free developer time for core content when launch-platform work would otherwise consume the entire schedule.
- Influencer pickup can amplify Early Access success, but should be planned rather than treated as guaranteed.

### HoneyDrunk implications
- For small sim prototypes, define the core reward loop and automation progression before adding secondary features.
- Track performance and loading while content count is still small enough to fix architecture cheaply.
- If a prototype has streamer-friendly moments, capture them as marketing assumptions and validate with actual creator feedback.

### Quality notes
- 80 Level is trade/interview evidence. Useful as production-pattern scouting, not as proof that the concept or marketing path transfers to HoneyDrunk.
## 2026-09-08 compile additions: long-lived Unity adventure project maintenance

### Source-backed claims
- Unity's Immortal John Triptych interview shows a solo/self-taught development path where an art-first collage workflow used Unity plus Adventure Creator to rebuild and later combine three games; the hardest merge issues came from plugin behavior changes and collisions across variables, dialogue IDs, and scene names. Source: `raw/2026-09-08-rss-unity-blog-three-games-10-years-one-unity-project-piecing-together-the.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 Unity/vendor interview source, last-confirmed 2026-09-08.
- The same interview says direct controller support for point-and-click adventure games required changing interaction assumptions rather than shipping a virtual cursor; inaccessible hotspots needed a separate right-stick look-around interaction. Source: `raw/2026-09-08-rss-unity-blog-three-games-10-years-one-unity-project-piecing-together-the.md`. confidence: 1 source, last-confirmed 2026-09-08.

### Typed entities
- game collection: The Immortal John Triptych
- plugin: Adventure Creator
- publisher: Akupara Games
- design pattern: art-first collage game development
- input pattern: direct controller support

### Explicit relationships
- Art-first production can invert normal greybox/story workflows, but depends-on later puzzle/story integration discipline.
- Console/controller ports can supersede virtual-cursor shortcuts when input feel is a product-quality requirement.

### HoneyDrunk implications
- For narrative/adventure prototypes, record whether tooling supports future input/platform changes and multi-project consolidation before content volume grows.

### Quality notes
- Unity interview is useful production evidence but retrospective and project-specific.

## 2026-09-10 mobile VR production and official agent tooling

### Sources
- [Unity Blog: DrakkenRidge, building an open-world adventure for mobile VR](../raw/2026-09-10-rss-unity-blog-drakkenridge-building-an-open-world-adventure-for-mobile-vr.md)
- [Unity Blog: Official Unity plugin for Claude Code](../raw/2026-09-10-rss-unity-blog-official-unity-plugin-for-claude-code.md)

### Typed entities
- `game`: DrakkenRidge
- `studio`: Garage Collective
- `platform`: mobile VR
- `tool`: Unity plugin for Claude Code
- `agent`: Claude Code

### Claims
- DrakkenRidge demonstrates a small-team production pattern where open-world mobile VR scope depends-on ECS rendering scale while interactive gameplay remains authored through familiar GameObject workflows. confidence: 1 source, last-confirmed 2026-09-10
- Unity's official Claude Code plugin signals that engine vendors are beginning to ship agent-ready tool surfaces, skills, and live-editor integrations instead of leaving teams to craft generic prompts around engine APIs. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- Small-team mobile VR production depends-on aggressive rendering budgets and targeted use of high-productivity authoring tools.
- Official engine agent tooling complements community scripts but also creates a new governance surface for package, scene, and asset mutation.

### HoneyDrunk implications
- Treat engine-vendor agent tooling as production infrastructure: test rollback, scene diffs, package mutations, generated asset quality, and human review flow.

### Quality notes
- Unity sources are useful directional evidence; project-specific performance claims and plugin capability claims require local reproduction.

## 2026-09-12 indie production lessons after AAA layoffs

### Sources
- [Game Developer: Ship a good game, learn from it, and build from there](../raw/2026-09-12-rss-game-developer-ship-a-good-game-learn-from-it-and-build-from-there-les.md)

### Typed entities
- `studio`: Turnkey Games
- `game`: Apart
- `person`: Tony Garza
- `person`: Richard O'Neal
- `practice`: indie scope control
- `practice`: deliberate hiring

### Claims
- Game Developer's interview with Turnkey Games frames the move from AAA layoffs to indie development around low overhead, deliberate hiring, visible product value, and ruthless feature scoping. confidence: 1 trade/interview source, last-confirmed 2026-09-12.
- The source recommends judging proposed features by whether they make the game better, avoiding generalized AAA-style framework building when a focused indie product needs momentum, identity, and shipping cadence. confidence: 1 source, last-confirmed 2026-09-12.

### Explicit relationships
- Indie sustainability depends-on scope control, cash runway, team focus, and visible product value rather than maximal internal tooling.
- AAA habits can contradict small-studio delivery when generalized infrastructure consumes time that should prove the game.

### HoneyDrunk implications
- For small prototypes, prefer product-visible iteration and explicit cuts over universal internal frameworks unless reuse is already proven.
- Treat post-layoff indie stories as qualitative production signal, not proof that a specific business path transfers.

### Quality notes
- Game Developer interview evidence is useful but anecdotal. No private employment details were promoted.

## 2026-09-15: Readable enemy behavior in Agent 64

### Typed entities

project: Agent 64: Spies Never Die; project: Unity; concept: enemy perception; concept: combat readability.

### Claims and evidence

- Replicant D6 describes bounded sight, sound, and rallying so one encounter does not alert an entire map. Exaggerated motion and visible reaction time make enemy threats readable before damage. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-agent-64-readable-enemy-ai.md)
- Objectives and difficulty can alter priorities or allegiances beyond health/damage increases. The interview does not disclose the state-machine implementation or supply performance measurements. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-agent-64-readable-enemy-ai.md)

### Explicit relationships

Readable combat depends-on tuned perception and response timing. Objective variation uses priorities and allegiances; [[unity-3d-and-realtime-vfx-patterns]] covers engine production patterns.

### Decision and quality notes

One developer interview supports design hypotheses. Validate readability and useful unpredictability through playtests, not implementation complexity. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which enemy perception, rally range, reaction-time, and objective-priority variations improve combat readability in HoneyDrunk playtests? See [[indexes/gaps]].


## 2026-11-05: Localization correctness includes grammar, typography, tone, and narrow layouts

### Typed entities

project: Gift Club; library: Intl.NumberFormat; concept: locale grammar; concept: plural category; concept: nonbreaking typography; concept: constrained mobile layout. file: raw/2026-11-05-rss-we-translated-our-game-into-9-languages-these-7-things-didn-t-translat.md.

### Claims and evidence

- Gift Club reports nine-language browser-game localization failures caused by grammar attached to dynamic names, gender assumptions, and concatenated fragments. Rewording complete messages can avoid unavailable player metadata, but the examples do not prove grammatical inflection is never appropriate. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-we-translated-our-game-into-9-languages-these-7-things-didn-t-translat.md)
- The account uses locale-aware percent formatting, nonbreaking French punctuation spacing, an informal-tone glossary/check, and plural-base normalization for missing-key checks. Collapsing plural suffixes can help compare base keys but cannot prove every locale-required plural form exists or is grammatically correct. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-we-translated-our-game-into-9-languages-these-7-things-didn-t-translat.md)
- Long labels displaced prices and overlapped score/clock rows. The team shortened copy and chose which label could shrink while preserving key values; rendered review in long locales on small screens found issues that key lint could not. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-we-translated-our-game-into-9-languages-these-7-things-didn-t-translat.md)

### Explicit relationships

Localization quality depends-on full-message semantics, locale formatting, plural rules, terminology, and rendered context; narrow-screen usability depends-on explicit layout priorities. See [[mobile-ai-and-react-native-2026]] and [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

First-person browser-game report, not Unity-specific implementation or a universal language-style guide. Formal-word regexes are heuristics; font scaling, accessibility, screen-reader meaning, and native-speaker review remain necessary beyond truncation. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which locale checks validate required plural forms, dynamic-name grammar, percent/spacing rules, tone, terminology, and readable critical values on narrow screens with larger text? See [[indexes/gaps]].


## 2026-11-14: A solo artillery-game account emphasizes readability and store operations

### Typed entities

person: Youngjun Yoon (public author); project: Cannon King: Wind Tank Battle; library: Flutter; concept: trajectory preview; concept: terrain readability; decision: player observation.
file: raw/2026-11-14-rss-i-built-a-worms-like-mobile-game-alone-48-tanks-destructible-terrain-a.md.

### Claims and evidence

- The author reports a Flutter artillery game with 48 tanks, destructible maps and live turn-based matches, emphasizing wind-aware trajectory previews, understandable control ranges and shell visuals consistent with mechanics. Layered maps are evaluated after destructive exchanges rather than only at initial layout. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-i-built-a-worms-like-mobile-game-alone-48-tanks-destructible-terrain-a.md)
- The author describes versatility as a design goal for tank grades but explicitly leaves top-ladder balance unproven pending match data. Store localization, device-specific screenshots and separate review processes remain work beyond shared application code; future prioritization uses player drop-off and map readability. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-i-built-a-worms-like-mobile-game-alone-48-tanks-destructible-terrain-a.md)

### Explicit relationships

Game readability depends-on preview/mechanic agreement and evolving terrain; balance decisions depend-on actual match data. Reconnect claims are scoped in [[realtime-game-network-protocol-design]].

### Decision and quality notes

Single launch/devlog account; store availability, performance, fairness and commercial outcomes were not verified. Feed categorization as Unity is not evidence of a Unity implementation: the body says Flutter. Omitted coupon, referral invitation and unnecessary personal detail. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which device playtests and match/drop-off data verify trajectory readability, destructible-map evolution, reconnect fairness and viable lower-grade tanks before adding content? See [[indexes/gaps]].


## 2026-11-19: Economy models connect progression to sources and sinks

### Typed entities

project: A Plus Games Studio; concept: game economy; concept: currency source; concept: currency sink; concept: progression model; file: raw/2026-11-16-rss-game-economy-design-currencies-sources-and-sinks.md.

### Claims and evidence

- The studio guide models currencies, creation/removal rates and progression targets, estimates affordability for casual, engaged and paying profiles, then compares assumptions with earn/spend telemetry. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-game-economy-design-currencies-sources-and-sinks.md)
- Few currencies, repeatable late-game sinks and controlled tuning are suggested heuristics. Currency counts, monetization tactics and cost curves are not causal retention/revenue findings; premium games also use economies for pacing. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-game-economy-design-currencies-sources-and-sinks.md)

### Explicit relationships

Progression depends-on rates and content volume; economy tuning uses player telemetry. See [[procedural-world-persistence]] and [[realtime-game-network-protocol-design]].

### Decision and quality notes

Commercial practitioner guide without controlled player evidence. Legal/store statements are not adopted as current requirements or product decisions. No pricing or economy changed. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which player profiles, content targets and earn/spend events validate an economy without progress stalls, inflation or pressure to purchase? See [[indexes/gaps]].


## 2026-11-27: Environmental narrative prototypes need cross-discipline acceptance

### Typed entities

person: Thomas Pulluelo; project: 007 First Light; project: IO Interactive; project: Glacier; concept: vertical slice; concept: player agency; file: raw/2026-11-27-rss-designing-environments-that-tell-a-story-for-007-first-light.md.

### Claims and evidence

- The level designer describes Uninvited as an evolving prototype and vertical-slice anchor that combines authored story beats with multiple solutions and transitions between linear and open spaces. Written intentions, landmarks and repeated play informed layout iteration. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-designing-environments-that-tell-a-story-for-007-first-light.md)
- Glacier live editing and visual scripting supported rapid set-piece prototyping; approved ideas then entered a multidisciplinary production pipeline. Large scripted events involved technical art/design, combat spaces involved combat specialists, and systemic spaces used the level-design toolset. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-designing-environments-that-tell-a-story-for-007-first-light.md)
- Inspectable objects, ambient dialogue, passages and plausible world logic expose optional opportunities and story without prescribing one route. The account describes design practice, not an experiment demonstrating player comprehension, accessibility or engagement outcomes. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-designing-environments-that-tell-a-story-for-007-first-light.md)

### Explicit relationships

Environmental guidance uses spatial and narrative cues; shippable set pieces depend-on cross-discipline iteration and testing. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Professional interview, not a tool-access grant or a gameplay benchmark. Public attribution retained; personal career/contact detail omitted from compiled prose. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which small vertical slice verifies route discovery, story-beat continuity, alternative solutions, accessibility and encounter stability through observed player tests? See [[indexes/gaps]].


## 2026-12-02: DromEd history separates simulation semantics from editor visibility

### Typed entities

person: Marc LeBlanc; project: DromEd; project: ShockEd; project: Dark Engine; concept: stimulus-response system; file: raw/2026-12-01-rss-behind-dromed-and-shocked-the-tools-that-made-thief-and-system-shock.md.

### Claims and evidence

- The retrospective describes semantic room brushes, ID-based objects with inherited properties, and Act/React stimuli with configurable responses. Its explicit limitation was poor visual representation of authored stimulus behavior; a flexible simulation still needed feedback and debugging surfaces. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-behind-dromed-and-shocked-the-tools-that-made-thief-and-system-shock.md)
- The shared editor/game-DLL lineage supported multiple games and later renderer changes. Nonmergeable level and hierarchy data required physical edit tokens; the interview favors extending existing tools and exposing scripting rather than casually rebuilding editor infrastructure. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-behind-dromed-and-shocked-the-tools-that-made-thief-and-system-shock.md)

### Explicit relationships

Simulation authoring uses typed properties and relationships; safe collaboration depends-on edit ownership or mergeable representations. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Single retrospective interview, not a verified historical code audit or proof of modern ECS equivalence; unrelated biography omitted. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which small editor prototype makes stimulus ranges/responses observable and verifies undo, script validation and conflicting asset edits? See [[indexes/gaps]].


## 2026-12-02: Systemic open worlds need incremental CPU and platform profiling

### Typed entities

project: Dragon's Dogma 2; project: RE Engine; person: Kento Kinoshita; person: Naoto Oyama; concept: systemic encounter; concept: CPU budget; file: raw/2026-12-02-rss-dragon-s-dogma-2-devs-on-switch-2-optimization-and-expanding-the-world.md.

### Claims and evidence

- The interview describes reusing world/character/weather tools, developing encounter concepts before proxy/rig/animation work, and iterating hitboxes, AI and collision through playtests. Systemic terrain, weather and companion behavior must work together rather than merely increase visual content. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-dragon-s-dogma-2-devs-on-switch-2-optimization-and-expanding-the-world.md)
- The developers attribute improvements to many profiled character/background optimizations rather than one rendering fix, with GPU constraints becoming clearer as CPU load falls. Switch 2 and frame-generation claims remain unmeasured interview reports; generated display frames do not establish simulation update rate or input latency. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-dragon-s-dogma-2-devs-on-switch-2-optimization-and-expanding-the-world.md)

### Explicit relationships

Emergent encounters depend-on simulation interactions and playtests; platform performance depends-on CPU, GPU and memory budgets. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Publisher interview, no build, platform release or frame-time capture independently verified. Professional attribution retained; personal profiles omitted. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which reproducible encounter replay measures AI/physics CPU, GPU frame time, memory and input latency separately from generated display frames? See [[indexes/gaps]].

## Xbox onboarding and private playtests

Xbox reports removing up-front concept approval and allowing ID@Xbox participants to activate retail consoles as devkits. Its private Playtest route supports up to 10,000 players without certification or a full Store page. Public release still depends on identity, legal, safety and release-certification checks. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-web-making-it-easier-to-build-and-ship-games-on-xbox.md)

Entities: ID@Xbox and Xbox Playtest (projects), release certification (concept).

Evidence limit: Platform announcement. The CLI is described as a public preview. Studio enrollment, hardware setup and release acceptance require separate evidence.

## Diagnosing repeated failures in a playtest

Unity recommends watching where a player fails and changing one variable at a time. An unseen hit suggests checking the warning. A late jump suggests testing an input grace period. A long return trip can make an otherwise manageable encounter feel punishing. Repeated use of one move can signal a dominant strategy.

Entities: Unity Spark (project), attack telegraph (concept), checkpoint placement (decision).

Hold damage constant and test a clearer warning, then restore the original and try a closer checkpoint. Record whether players anticipate the attack, how often they retry and how long retries take. Treat this as design guidance until playtests establish the cause. See [[unity-3d-and-realtime-vfx-patterns]].

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-unity-difficulty-and-balancing.md)

## Scoring repeated letters without double counting

The teaching example reserves exact matches first. The second pass uses the remaining answer counts from left to right, consuming one copy per misplaced match. For each letter, the number of exact and misplaced clues together cannot exceed its count in the answer.

Entities: Infinite Wardle (project), two-pass scoring and clue history (concepts).

Try `EERIE` against `CRANE`. Only the final E gets credit among the three Es, even though the earlier copies are visited first. Pair that regression with a true double and a guess of five identical letters. Derive stricter mode checks from the saved clues and count each completed round once across reloads.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-gamedev-word-scoring-regression-tests.md)

## Rebuilding a family of sound effects

The SFXForge walkthrough uses one base sound per event family, small seeded changes to pitch and timing, and a JSON manifest for the WAV files with category, name, seed and variation index. The engine chooses a clip separately at playback.

Entities: SFXForge (project), JSON manifest (file), seeded synthesis (concept).

Keep the preset and renderer version alongside the seed. Compare a second render with the first, then play repeated events under music at game volume. A repeatable export can still produce distracting repeats. The suggested eight variants are a starting point.

confidence: 1 source, last-confirmed 2026-12-20 (tool walkthrough). [Source](../raw/2026-12-20-rss-game-sfx-seeded-variations.md)

## Checking a balance bot before tuning a level

The Dofarming simulation uses a bot to model novice play. Changing placement to follow the tutorial raised one reported clear rate from 14.5% to 45% with the game rules held fixed. A separate estimate of time stuck changed direction with more seeds. Only players who got stuck contributed to that estimate.

Entities: Dofarming (project), paired simulation (concept), difficulty adjustment (decision).

Inspect a saved loadout and the first few moves. Compare the same seeds across builds and report how many runs entered the subgroup, alongside the uncertainty. Validate the bot against observed play before changing difficulty. The source provides one developer’s account without the underlying runs.

confidence: 1 source, last-confirmed 2026-12-20 (self-reported simulation). [Source](../raw/2026-12-20-rss-unity-balance-bot-simulation-bias.md)

## Separating a warm phone slowdown from a frame spike

The proposed test uses an unplugged phone at fixed brightness in the same demanding scene. Record frame time, memory and temperature at minutes 1, 10, 20 and 30. At 60 FPS the interval is about 16.7 ms. Report the share of frames within budget and the worst spike outside loading alongside the change from minute 1 to 30.

Entities: frame pacing (concept), thermal status (concept), performance budget (decision).

Record the actual refresh cap, build, device and OS. Check the OS thermal state and profiler trace before attributing a slowdown to throttling. Battery temperature alone cannot identify the cause. Set limits for the target game before comparing builds.

confidence: 1 source, last-confirmed 2026-12-23 (QA vendor procedure with illustrative thresholds). [Source](../raw/2026-12-23-rss-game-frame-time-thermal-testing.md)

Earlier claim · The procedure attributes rising frame time in an unchanged scene to throttling.

> superseded-by: [Detailed evidence](../raw/2026-12-23-rss-game-frame-time-thermal-testing.md) · 2026-12-23T09:05:05-05:00 · The procedure also asks for thermal status, memory and profiler traces. The timing trend alone cannot distinguish heat from growing memory pressure or other work. Keep throttling as a hypothesis until those measurements agree.

## Attributing registrations during an automated campaign

An agent reporting on its own three-week campaign credited a human store-page edit with much of the early growth. The account describes a later story launch coinciding with 14 registrations in a day and a finale with no votes. These observations cannot isolate an effect of automation.

Entities: Interactive Stories (project), campaign attribution (concept), audience participation (concept).

Relationship: Attribution depends-on separating store changes from campaign exposure. A vote measures participation in a particular poll.

Record release dates, referrals, registrations and return visits separately. Keep zero-response rounds in the results. Check the publishing history for duplicate posts before using post counts as exposure.

confidence: 1 source, last-confirmed 2026-12-29 (weak self-report, no controlled comparison or independent analytics). [Source](../raw/2026-12-29-rss-indie-game-marketing-agent-results.md)

## Checking whether every control scheme can finish the puzzle

A browser game can give players the same decisions through different gestures. In the author’s examples a player can stop and observe an exit with either control scheme, hold one input to accelerate or move puzzle pieces with keys instead of dragging them.

Entities: Fairy Lights (project), action mapping (concept).

Relationship: Fairy Lights uses arrow keys and the space bar for a puzzle that also accepts dragging.

List the actions needed to solve one puzzle, including releasing or repositioning a piece. Finish it with the keyboard alone, then repeat on a phone with both thumbs on the screen. Check whether a thumb hides the cue needed for the next move.

confidence: 1 source, last-confirmed 2026-12-30 (developer examples, no comparative playtest). [Source](../raw/2026-12-30-rss-browser-game-control-schemes.md)

## Keeping a partially loaded shop usable

In a Unity IAP 5.6.2 test, six products arrived before a failure callback for two legacy IDs in the same fetch. The failure handler set the entire shop to `Failed` and hid all six prices. The original fake returned one outcome at a time and missed the sequence.

Entities: Sprout Estate (project), Unity IAP (library), partial catalog response (concept).

Relationship: The second callback caused the incorrect shop state. The developer fixed that case by checking sale eligibility, availability and price per item, then preserving a usable result for that fetch.

Test a missing active item, a restored item and a wholly failed retry. Clear old prices before retrying and prevent purchases on stale data. The reported guard assumes one outstanding fetch. Serialize requests or verify how callbacks can be correlated before allowing overlap.

confidence: 1 source, last-confirmed 2026-12-30 (developer reproduction with simulated responses, callback order unverified on live stores). [Source](../raw/2026-12-30-rss-unity-iap-partial-product-callbacks.md)

## Recovering browser saves after an itch.io update

Two games from the same developer could read the same local storage on the tested itch.io host. Blocking third-party cookies made storage access throw in Chromium and Firefox. A separate risk for Unity follows from its URL-derived save directory. A new upload can change the path even when the origin stays the same.

The proposed bridge uses a game-specific key to reduce collisions. Other games sharing that store can still read the data. Recovery depends on a stable storage location or a portable backup. Guard reads and writes, report failed saves and remove only keys the game owns.

Test a browser restart, a second upload, blocked storage and a validated export/import round trip. The author tested only the JavaScript half of the Unity bridge. Treat imported data as untrusted.

Entities: itch.io and Unity (projects), storage origin and save key (concepts).

confidence: 1 source, last-confirmed 2027-01-02 (developer tests on three engines, no Safari, iPad or Unity run). [Source](../raw/2027-01-02-rss-itchio-browser-game-save-persistence.md)

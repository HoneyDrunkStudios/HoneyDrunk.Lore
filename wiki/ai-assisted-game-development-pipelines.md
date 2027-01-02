# AI-Assisted Game Development Pipelines

## Decision-useful summary
Recent game-development sources show AI being applied to animation iteration, large mod/codebase construction, and agent-backed tooling rather than only ideation. The most decision-usable pattern is not “AI makes games automatically”; it is AI plus constrained workflows: source-control discipline, contextual retrieval, explicit retargeting/asset pipelines, analyzers/build gates, logs, and live human testing. [sources: raw/2026-05-07-rss-dev-to-gamedev-building-an-ai-assisted-animation-pipeline-in-ue5-with-.md; raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md; raw/2026-05-06-rss-dev-to-unity-after-genie-3-38-alternatives-for-ai-scene-generation.md]

## Claims
- A MagicknessT dev log describes an AI-assisted gameplay animation workflow using HY-Motion/HY Animotion to generate animation, export FBX, optionally trim/refine in Blender, import to Unreal Engine 5 with an existing SMPLH skeleton, retarget through a custom SMPLH/Mixamo retargeter, and export finalized gameplay animations. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-dev-to-gamedev-building-an-ai-assisted-animation-pipeline-in-ue5-with-.md]
- The MagicknessT workflow stores the retarget pose inside the UE5 retargeter asset so future animations can reuse the setup instead of rebuilding the retargeting path. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-dev-to-gamedev-building-an-ai-assisted-animation-pipeline-in-ue5-with-.md]
- CivicSurvival is a Cities: Skylines II total-conversion mod built with AI assistance around Unity DOTS/ECS, Burst, Harmony patches, TypeScript/React, Coherent UI, CivicRAG, custom analyzers, and audit/report tooling. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md]
- CivicSurvival's author says AI was weakest at visually verified, undocumented engine/rendering problems; the drone-rendering issue required decompiled reference mapping, many diagnostic attempts, human visual judgment, and a pragmatic motion-blur workaround rather than a clean model-discovered root cause. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-dev-to-gamedev-how-i-knowing-only-if-vibecoded-civicsurvival-a-158k-li.md]
- AI scene-generation scouting lists are useful as sourcing queues, but adoption requires validating availability, licensing, affordability, quality, and workflow fit. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-dev-to-unity-after-genie-3-38-alternatives-for-ai-scene-generation.md]

## Typed entities
- project/game: MagicknessT
- project/mod: CivicSurvival
- game: Cities: Skylines II
- engine: Unreal Engine 5
- engine/framework: Unity DOTS/ECS
- tool: HY-Motion / HY Animotion
- tool: Blender
- tool: Mixamo
- skeleton: SMPLH
- tool/system: CivicRAG
- analyzer type: Roslyn analyzer
- UI runtime: Coherent UI
- technology: Harmony patches
- concept: AI-assisted animation
- concept: retargeting
- concept: FBX export
- concept: live beta testing
- concept: visual verification

## Explicit relationships
- HY-Motion uses AI generation to produce animation candidates that flow through FBX, Blender, UE5, and retargeter assets.
- UE5 retargeter asset stores retarget pose, which reduces repeated setup for future gameplay animations.
- CivicSurvival uses RAG/navigation and Roslyn analyzers to constrain AI-assisted Unity DOTS/ECS development.
- AI-assisted static/code analysis contradicts live gameplay validation because it cannot judge fun, tutorial clarity, dramaturgy, or visually subtle rendering artifacts by itself.
- AI scene-generation tool lists depend-on license/cost/workflow validation before adoption.

## HoneyDrunk implications
- For animation-heavy prototypes, prefer repeatable AI-to-engine pipelines with retarget poses/assets committed and documented; one-off generations are weaker than reusable paths.
- For AI-built game systems, make repeated rules executable: analyzers, build checks, lint gates, and structured logs.
- Budget for human-in-the-loop visual/gameplay QA even if agents produce most code or assets.

## Confidence and quality notes
- Quality posture: useful as scouting and workflow-pattern evidence; all claims are single-source and should be validated in HoneyDrunk projects before commitment.
- Weak claims: CivicSurvival metrics and MagicknessT pipeline benefits are self-reported.
- Privacy filter: public project/tool names retained; no private tester/contact details copied.

## 2026-09-18: Engine-maintained procedures and project verification

### Typed entities

project: Unity; project: Codex; project: official Unity plugin; concept: engine-version-aware skill; concept: asset verification.

### Claims and evidence

- Unity announces an official Codex plugin with 31 initial engine-team-maintained skills and stated Unity 6-or-later compatibility. The catalog spans UI, sprites, rendering, audio, physics, navigation, monetization, multiplayer, and localization; the CLI skill covers Editor and project/package operations. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-web-unity-official-codex-plugin.md)
- The announcement connects task guidance with project inspection and result verification, including prebuild sprite-atlas checks and URP Render Graph renderer-feature validation. Its install description does not require per-project configuration, but no independent correctness or productivity gain is demonstrated. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-web-unity-official-codex-plugin.md)

### Explicit relationships

Agent-assisted engine work uses version-aware procedures and project inspection; acceptance depends-on generated assets and features working in the actual engine. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Unity announcement snapshot, not an installation or a live compatibility check. Engine-authored guidance complements the existing visual/gameplay QA requirement. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which Unity/plugin versions and representative scene, sprite-atlas, and URP tests would establish compatibility and useful verification coverage in a HoneyDrunk project? See [[indexes/gaps]].


## 2026-09-19: XR agent feedback uses actual Editor and device observations

### Typed entities

person: Dilmer Valecillos; project: Unity CLI; library: Unity Pipeline; project: Meta VR CLI; concept: live C# evaluation; concept: headset performance trace.

### Claims and evidence

- Unity’s interview describes Unity CLI/Pipeline and Roslyn live C# evaluation for inspecting or changing Editor state without the usual project recompilation and domain-reload cycle. Platform documentation and actual headset state provide feedback for coding assistants. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-unity-cli-xr-device-feedback.md)
- The account uses Meta VR CLI for installing builds, collecting logs/screenshots, and capturing performance traces, with Project Setup Tool checks and Runtime Optimizer comparisons. Conventional profilers remain part of investigation; the interview also describes using different models for authoring and review. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-unity-cli-xr-device-feedback.md)

### Explicit relationships

Agent-assisted XR work uses engine and device evidence; performance diagnosis depends-on target hardware observations. See [[unity-3d-and-realtime-vfx-patterns]] for existing live-evaluation access boundaries.

### Decision and quality notes

Written vendor interview only; linked videos and profiles were not ingested. Different review models do not establish independent correctness, and agent interpretation does not replace profiling. Tool versions and permissions remain unverified. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which versioned Editor and Quest-device observations, live-evaluation permissions, and profiler comparisons would verify an agent-generated XR change before acceptance? See [[indexes/gaps]].


## 2026-09-26: Generated sprite acceptance depends on frames and engine playback

### Typed entities

project: FrameSprite; concept: sprite sheet; concept: stable pivot; concept: alpha quality; concept: loop timing; concept: accepted animation.

### Claims and evidence

- FrameSprite proposes separate checks for character identity, motion, framing, alpha, geometry, and engine handoff. Visually convincing video can still yield cropped limbs, unstable pivots, background artifacts, or missing contact poses in a sprite sheet. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-sprite-animation-export-validation-gates.md)
- The proposed comparison holds reference, facing, action, and cell size fixed while retaining prompts, video, frames, timing, dimensions, and cleanup effort. Video frame rate, frame sampling, and game playback speed are distinct; equal endpoint images do not prove a natural loop, and duplicate endpoints can add a pause. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-sprite-animation-export-validation-gates.md)

### Explicit relationships

Animation acceptance depends-on exported frames and game-scale engine playback. Cost comparison uses accepted animation and cleanup effort. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Commercially interested workflow proposal, not an independent generation benchmark. Validate final artifacts and motion in the target engine before comparing model cost or quality. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which identity, alpha, crop, pivot, contact-pose, loop-timing, and engine-playback checks define an accepted HoneyDrunk animation, and is cleanup effort recorded per accepted result? See [[indexes/gaps]].


## 2026-09-30: When the design doc and the code disagree, which one is wrong?

### Typed entities

person: IdleCultivation; concept: specification drift; concept: implementation reference; decision: discrepancy reconciliation.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-game-specification-code-drift-reconciliation.md) records the following attributed summary:

A game developer describes reconciling design specifications with implemented behavior case by case. Some differences are defects; others reflect useful discoveries missing from the documents. Claims that features already exist and references to nonexistent project names were especially costly, so the project adds checks that technical names resolve. The author favors present-tense specifications and removing completed construction plans.

### Capture interpretation for HoneyDrunk

For HoneyDrunk game development, record why each disagreement is resolved and validate implementation references. This is one developer’s workflow; its preference for replacing historical prose does not supersede Lore’s requirement to preserve superseded claims.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Specification reconciliation uses implementation evidence; reference validity depends-on resolving actual technical names. See [[ai-assisted-software-practice]].

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Can HoneyDrunk game specifications resolve technical names and record why each implementation discrepancy is accepted or fixed? See [[indexes/gaps]].


## 2026-10-03: Mesh repair gates follow asset role and actionable geometry evidence

### Typed entities

person: Alza; concept: mesh QA; concept: non-manifold edge; concept: repair rollback; concept: asset role.

### Claims and evidence

A forum discussion reports a hole-fill repair reverting because it would create non-manifold edges; debris removal independently eliminated the open boundaries. Participants distinguish deformation/skinned-mesh constraints from static-prop tolerance and argue that defect counts need offending-geometry locations. Reported generated-mesh defect incidence must travel with magnitude and sampling context; topology flow and manifoldness are different properties. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-an-ai-generated-boat-that-fails-qa-and-the-fix-that-refused-to-run.md)

### Explicit relationships

Repair acceptance depends-on asset role and before/after invariants; rollback fixed an unsafe candidate change. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Self-reported forum measurements, not independently available per-model data or a general AI-versus-human ranking. Watertight output does not prove that hole filling succeeded; asset-role acceptance cannot be inferred from platform alone. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk asset-role profiles and selectable defect locations gate mesh repairs and record the operation that actually removed each defect? See [[indexes/gaps]].


## 2026-10-03: Unity extends shared official guidance to Grok Build

### Typed entities

project: Unity; project: Grok Build; project: unity-agent-plugin; concept: engine-maintained skill.

### Claims and evidence

Unity announces the official plugin for Grok Build with the same 30-plus engine-team skills offered for Claude Code and Codex, maintained in one repository and described as compatible with Unity 6 and later. Topics span UI, rendering, audio, physics, monetization, multiplayer, web, and localization. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-meeting-you-where-you-work-unity-plugin-for-grok-build.md)

### Explicit relationships

Agent guidance uses a shared Unity skill repository; acceptance depends-on project and engine checks. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Official announcement extends earlier Codex coverage without contradicting it. Shared guidance does not guarantee identical agent behavior or build success; install/trust commands were not executed. Usage metrics and linked demos are not independent validation. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Do chosen HoneyDrunk agent/plugin versions apply matching Unity guidance and pass project build, device, and visual checks? See [[indexes/gaps]].


## 2026-10-18: Genre-specific wire schemas constrain structure without proving game quality

### Typed entities

project: Spawn Point; project: Godot; library: Pydantic; concept: discriminated union; concept: guided decoding; concept: wire-format adapter.

### Claims and evidence

- Spawn Point v5 replaces a broad model-facing GameBrief with genre-specific wire types and converts them back to the existing internal model. The author reports roughly threefold shorter system prompts and smaller edit prompts; closing objects and choosing a genre first constrain incompatible field combinations in the tested decoding setup. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-how-splitting-one-giant-json-schema-into-per-genre-schemas-shrank-my-p.md)
- The report also records lower pass rates on older and human-written prompt sets, differing quantized results, and possible wrong-genre choices. Improvements on the new-capability set are not a like-for-like comparison because v4 lacked the shooter genre. Schema conformance does not establish the playable game satisfies the request. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-rss-how-splitting-one-giant-json-schema-into-per-genre-schemas-shrank-my-p.md)

### Explicit relationships

Spawn Point uses constrained wire schemas and Godot components; acceptance depends-on full-pipeline evaluation across old and new tasks. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Author-reported small-set results with run variance; neither ratios nor decoder ordering generalize without pinned-backend tests. This is a Godot project despite the Unity feed category. The existing internal schema is not evidence all application invariants are enforced. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk structured-output pilot tests decoder branch order, closed nested objects, wire round-trips, wrong-genre selection, and playable acceptance across prior tasks and quantizations? See [[indexes/gaps]].


## 2026-10-23: Spawn Point farm generation couples deterministic assets with behavioral acceptance

### Typed entities

project: Spawn Point; project: Godot 4; library: NumPy; concept: procedural terrain; concept: save isolation; concept: quantized regression set; concept: browser input.

### Claims and evidence

- The author describes generating farm ground as a single image from masks, blur, noisy thresholding, and seeded details. A missing SciPy dependency broke CI; replacing it with NumPy exposed a boundary-padding artifact. Y-sorting plus foot-level collision footprints addressed occlusion without making tree canopies impassable. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-i-taught-my-game-generator-to-make-cozy-farms-drawing-every-tile-in-py.md)
- Farm persistence records world state in Godot user storage; automated recording/playtest agents must not contaminate player saves, and restart must clear the intended save. A shooter-style aim policy caused the farmer to face enemies instead of movement, showing why shared components still need genre-specific semantics. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-i-taught-my-game-generator-to-make-cozy-farms-drawing-every-tile-in-py.md)
- A training patch improved incidental pest requests but regressed peaceful farms and named farmers because synthetic data overrepresented pests and default names. The next patch balanced cases and replayed prior examples; residual fish-as-pest output needed code normalization. Small sealed/development/real-prompt results and quantized builds remain distinct. Browser tests needed protocol-generated input for pointer capture; phone-sized headless Chrome was not physical-phone testing. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-i-taught-my-game-generator-to-make-cozy-farms-drawing-every-tile-in-py.md)

### Explicit relationships

Spawn Point uses model-generated briefs and deterministic Godot/assets; quality depends-on save isolation, genre semantics, regression data, and real input delivery. See [[procedural-world-persistence]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Same project and author as the October 18 schema report, not independent replication. Its new farm examples extend that history without erasing earlier regressions. No generated game, screenshot, hardware compatibility, or numeric result was independently validated. Exact percentages are not promoted as release guarantees. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which game-generation acceptance checks isolate bot/player saves, verify restart and direction semantics, test clean dependency installs, preserve peaceful/named-character cases, and distinguish browser emulation from physical-device input? See [[indexes/gaps]].


## 2026-10-23: Unity CLI telemetry describes automation activity rather than accepted outcomes

### Typed entities

project: Unity CLI; project: Unity Pipeline; project: Unity agent plugin; concept: telemetry cohort; concept: command event; concept: connected Editor.

### Claims and evidence

- Unity reports aggregated CLI activity from July 20 through October 13, excluding employees and telemetry opt-outs. Its automation category includes known AI tools, MCP mode, and other piped/scripted runs; a large automation share therefore is not a pure measure of autonomous coding agents. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-meeting-you-where-you-work-inside-200m-unity-cli-events.md)
- The most frequent commands interact with a running Editor, inspect connected Editor status, and discover Pipeline instances. The article describes a setup-to-agent-handoff pattern and shared official plugin skills, with a separate signed-in-user/agent cohort window. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-meeting-you-where-you-work-inside-200m-unity-cli-events.md)

### Explicit relationships

Unity CLI uses Pipeline to operate a connected Editor; interpreting activity depends-on cohort and classification definitions. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Vendor telemetry, not success rate, accepted game quality, productivity, or a representative count of all Unity developers. Events, command runs, and unique users are distinct denominators; market/country rankings are unnecessary here. This extends the earlier plugin account without adding independent tool validation. No Editor command or install was run. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which Unity agent workflow measures accepted scene/build outcomes, failures, repair effort, and human review time separately from command/event counts? See [[indexes/gaps]].


## 2026-10-25: Generated 3D parts require reviewed DCC and engine handoffs

### Typed entities

project: Tripo P2.0; project: Tripo H3.1; project: Astra; project: Blender; project: Unity; concept: part assembly; concept: deformation review; decision: asset admission.

### Claims and evidence

- The Tripo interview divides work between specialized mesh generation and agent-driven DCC/engine assembly. Separately generated body, head, hair, or props allow component-specific refinement before assembly, rigging, animation, and integration. Reported controls include mesh density, topology, part separation, materials, scale, orientation, and pivot. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-how-tripo-p2-0-astra-work-together-in-blender-and-unity.md)
- The interview calls generated assets production-ready in broad promotional language, but later locates present workflow fit in early-to-mid production and acknowledges manual refinement of deformation, facial expressions, secondary motion, and hero assets. Its explicit QA includes silhouette, proportions, part alignment, joints in motion, and consistent materials. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-how-tripo-p2-0-astra-work-together-in-blender-and-unity.md)

### Explicit relationships

Generated asset admission depends-on human art direction, DCC cleanup, and target-engine checks; Tripo generation uses Astra-assisted downstream workflows. See [[technical-art-community-and-talent-signals]] and [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Vendor interview, not licensed production acceptance or a reproducible speed comparison. superseded-by: [qualified asset-readiness interpretation](#2026-10-25-generated-3d-parts-require-reviewed-dcc-and-engine-handoffs), 2026-10-25T10:07:03-04:00; the universal production-ready interpretation is superseded by the same source’s narrower production-stage answer and explicit cleanup caveats, with the earlier wording preserved above. No asset was generated, purchased, imported, or admitted. Fan-game examples establish neither redistribution rights nor project suitability. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which generated asset passes provenance/licensing, silhouette, topology, UV/material, scale/pivot, rig deformation, animation, and target-device performance review before admission? See [[indexes/gaps]].

## 2026-11-07: Solo-studio operations benefit from bounded automation and explicit evidence status

### Typed entities

person: wabiplant (public author); project: Muse; project: Acid Rogue Shooting; concept: private metrics dashboard; concept: reversible automation; decision: human playtest. file: raw/2026-11-07-rss-running-a-one-person-game-studio-with-ai-agents-what-actually-works.md.

### Claims and evidence

- The author describes scheduled private consolidation of store/ad/search metrics, anomaly detection, and bounded store-page experiments, with titles/build changes retaining human approval. This is an operations account rather than evidence that generated games meet quality or commercial targets. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-running-a-one-person-game-studio-with-ai-agents-what-actually-works.md)
- Reported examples include discovering an absent tracking-permission API in an ad plugin, verifying a refusal path on a phone, and archiving unreferenced Unity assets before rebuild/playtesting. The author also reports shared-desktop input collisions, limited GUI visibility, and the need to separate verified, failed, and unchecked results. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-running-a-one-person-game-studio-with-ai-agents-what-actually-works.md)

### Explicit relationships

Unattended operations depend-on scoped authority and honest evidence status; asset cleanup uses recoverable archives and behavioral checks; game feel depends-on human play. See [[gamedev-production-and-community-signals]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Single self-reported practitioner account; no plugin source, financial data, phone acceptance, size reduction, or store outcome was independently verified. Omitted personal location, contact/portfolio details, and private dashboard data. The source's rebuilding-version-control example is not adopted as a safe cleanup procedure here. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which bounded studio-operations pilot verifies data-source freshness, reversible changes, approval scope, recoverable asset archives, device refusal paths, GUI ownership, and honest unchecked-result reporting? See [[indexes/gaps]].


## 2026-11-14: Simulation balance needs both random teams and adversarial lineups

### Typed entities

project: EQUAL HEROES ARENA; project: Ant Games (public studio author); concept: per-hero tuning dial; concept: seeded simulation; concept: lineup search; decision: balance audit.
file: raw/2026-11-14-rss-auto-battler-without-rarity-tuning-100-heroes-to-equal-win-rates-by-si.md.

### Claims and evidence

- The developer describes one bounded multiplier per hero applied from authored baselines to stats and skill values, with generated skill text. Standard six-skill builds are selected before power tuning; random-team measurements and best-team search then feed log-space updates with normalization. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-auto-battler-without-rarity-tuning-100-heroes-to-equal-win-rates-by-si.md)
- The self-reported 400,000-battle comparison narrows random-team hero win rates from 30.4-71.4% to 42.7-55.3%, but 12 heroes still lie outside 45-55%. The reported ladder rating-scale error persists independently of hero tuning; stored best-team scores are against the searched league, not proof of global optimality. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-auto-battler-without-rarity-tuning-100-heroes-to-equal-win-rates-by-si.md)

### Explicit relationships

Balance evaluation uses seeded scenarios and searched opponents; perceived roster viability depends-on lineup distribution and build choice. Hero tuning does not fix ladder calibration. See [[agent-evaluation-and-benchmarks]] and [[gamedev-production-and-community-signals]].

### Decision and quality notes

Single promotional developer account with an agent-authored audit, not independent reproduction. The title's equality goal is not an achieved exact 50% result. Sampling uncertainty, held-out teams, exploitative strategies and player data remain necessary before using the procedure as a balance guarantee. No game or simulation was run. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which held-out seeded teams, adversarial lineup searches and live pick/win data separate build quality, hero balance and ladder calibration without reusing the tuning distribution as the only oracle? See [[indexes/gaps]].


## 2026-11-15: Capybara Island treats memory provenance and world records as separate authorities

### Typed entities

project: Capybara Island; library: three.js; library: Ollama; concept: sourced memory; concept: belief revision; concept: event-driven cognition. file: raw/2026-11-15-rss-building-ai-characters-with-memory-feelings-and-beliefs-that-change-in.md.

### Claims and evidence

- The developer describes six characters driven by weighted events, a short-lived between-thought note, fast/deep model routing and hybrid recall over memories labeled by origin. Remembered material can be strengthened or marked faded; dreams and self-reports retain their provenance. Nightly reconciliation compares memories and beliefs against world records rather than making narration authoritative. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-building-ai-characters-with-memory-feelings-and-beliefs-that-change-in.md)
- The account reports repeated opening ideas falling from 48% to 30% in short same-start thought sequences with continuity notes, and 24 of 24 rendered look requests succeeding at roughly ten seconds each. These are small developer tests, not evidence of sentience or long-term autonomous reliability. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-building-ai-characters-with-memory-feelings-and-beliefs-that-change-in.md)

### Explicit relationships

Capybara Island uses sourced memory and world-state checks; belief revision depends-on observed evidence. See [[agent-context-management-and-session-continuity]], [[procedural-world-persistence]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Single self-report. A replayable world record and deeper physics remain planned in the article; do not promote them to shipped features. Spending ceilings, sealed execution and stream failover are described but not independently tested. Omit residents’ personal-style narrative details from general design claims. Open question: Which replayable seeded character evaluation verifies provenance, false-memory correction, belief revision, memory decay, sensory limits and bounded model cost over long runs? See [[indexes/gaps]].


## 2026-11-25: Unity frames generated surface features separately from maintained foundations

### Typed entities

project: Unity CLI; project: Unity Industry; concept: C# Eval; concept: comprehension debt; decision: build-versus-buy boundary. file: raw/2026-11-24-rss-real-time-3d-with-unity-industry-what-to-vibe-code-with-unity-cli-and-.md.

### Claims and evidence

- Unity describes CLI Eval and Editor APIs supporting generated scene/UI/editor-tool scripts and workflow glue without the usual domain reload. Its examples keep engine behavior, proprietary CAD translation, asset governance and long-term operational responsibility in maintained infrastructure. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-real-time-3d-with-unity-industry-what-to-vibe-code-with-unity-cli-and-.md)
- The essay argues that creation speed does not remove review, security, testing, release ownership or maintenance costs, especially for confidential assets and multi-user tools. Its build-versus-buy chart is explicitly illustrative rather than numerical ROI evidence. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-real-time-3d-with-unity-industry-what-to-vibe-code-with-unity-cli-and-.md)

### Explicit relationships

AI-assisted authoring uses documented Editor surfaces; production value depends-on maintained foundations and reviewable ownership. See [[unity-3d-and-realtime-vfx-patterns]] and [[ai-assisted-software-practice]].

### Decision and quality notes

Vendor positioning with illustrative demos, not proof that managed products are always the best economic/security choice. No procurement, infrastructure, asset conversion or Editor action occurred. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which representative Unity workflow measures reviewed authoring effort, maintenance ownership, CAD fidelity, access control and total cost before choosing generated tooling versus managed services? See [[indexes/gaps]].


## 2026-11-25: Unity asset CLI beta ties retrieval and generation to entitlements and spend

### Typed entities

project: Unity CLI; project: Unity Asset Library; concept: asset entitlement; concept: generation quote; concept: provenance. file: raw/2026-11-25-rss-access-asset-store-and-ai-generators-using-the-unity-cli.md.

### Claims and evidence

- Unity describes open-beta CLI access to Asset Store discovery/import and AI generation, with an Asset Library plugin fetching individual assets and their dependencies from free or already-owned packs rather than importing an entire package. It exposes metadata such as triangle counts and rigging; these are inspection inputs, not acceptance tests. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-access-asset-store-and-ai-generators-using-the-unity-cli.md)
- The announcement describes 60+ generation models, free quotes before credit spend and per-file model/prompt/cost records. A Unity login carries the user's entitlements and spending identity; generator access is described for paid plans using included credits. Asset Store free access and generator eligibility are different scopes. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-access-asset-store-and-ai-generators-using-the-unity-cli.md)

### Explicit relationships

Asset automation uses the signed-in Unity identity; safe generation depends-on approved spend, license entitlement and recorded provenance. See [[creative-tool-extension-packaging]] and [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

First-party open-beta announcement. No asset purchased, downloaded, generated or imported, and no eligibility/credit balance verified. CLI 1.0 GA does not make every connected asset/generation service GA. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which Unity CLI beta fixture verifies per-asset dependency completeness, license/entitlement boundaries, quote-to-spend approval, provenance and clean removal on a disposable project? See [[indexes/gaps]].


## 2026-11-30: ComfyUI technical checks and owner selection remain distinct gates

### Typed entities

person: Yousef Remli; project: ComfyUI; project: Godot; library: SDXL; library: IPAdapter; library: ControlNet; concept: generation manifest; concept: contact sheet; file: raw/2026-11-30-rss-my-comfyui-art-pipeline-has-a-review-loop-here-is-what-actually-runs.md.

### Claims and evidence

- The experiment uses generation recipes, measurable asset checks, contact sheets and owner selection; kept assets retain source manifests and hashes. Automatic QA-driven retries and resumable orchestration are proposed rather than implemented. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-my-comfyui-art-pipeline-has-a-review-loop-here-is-what-actually-runs.md)
- The author reports that identity conditioning alone retained unwanted poses or weapons, while authored pose guides and separate weapon layers improved control but left visual defects and memory failures. A dedicated ControlNet manifest field was empty even though the embedded graph recorded its use. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-my-comfyui-art-pipeline-has-a-review-loop-here-is-what-actually-runs.md)
- The experiment loaded resources into a Godot scene but promoted nothing to approved output; its registry still needed SDXL licence confirmation. Earlier and later cumulative attempt/error totals describe different snapshots, not one consistent failure-rate estimate. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-rss-my-comfyui-art-pipeline-has-a-review-loop-here-is-what-actually-runs.md)

### Explicit relationships

Asset admission depends-on provenance, technical checks, visual selection and licence review; identity conditioning does not guarantee pose or attachment correctness. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Single experimental devlog. Technical validity is not visual consistency, scene loading is not production admission, and conditioning weights are local observations rather than portable defaults. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which reproducible art fixture verifies manifest/graph agreement, pose and weapon consistency, bounded failure recovery, memory use and licence approval before asset promotion? See [[indexes/gaps]].

## Reviewing automated 3D conversion

Unity’s OpenFlight example uses OpenSceneGraph to extract geometry and motion metadata before Asset Transformer rebuilds hierarchy, pivots and materials for GLB and USDZ. A comparison viewer lets reviewers inspect the hierarchy and test moving parts. A separate CAD demonstration removes geometry according to the intended camera views. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-unity-automated-3d-data-preparation.md)

Entities: Unity Industry AI Workflows (project), Asset Transformer SDK (library), conversion approval (decision).

Compare motion, scale, UVs and silhouettes from every supported camera before reusing a conversion script. Treat the MCP plugins as experimental. The demonstrations supply examples of inspection criteria without establishing a transferable time saving.

Unity consistently describes Pipeline Automation as a way to trigger repeatable processing of 3D assets. The December workflow adds an agent interface to the existing pipeline model. These publications share a publisher and provide no independent performance comparison. confidence: 3 sources, last-confirmed 2026-12-16. [Overview](../raw/2026-06-04-rss-unity-blog-what-is-unity-pipeline-automation.md) · [Pipeline concepts](../raw/2026-06-07-web-basic-concepts-unity-pipeline-automation.md) · [Conversion examples](../raw/2026-12-16-rss-unity-automated-3d-data-preparation.md)

## Previewing narration edits against a Unity scene

Elm Park Labs reports that experts and developers use one versioned script for narration, questions and dialogue. Opening it in Unity produces a change plan that flags removed steps still referenced by the scene. Apply writes the changes. A separate graph check finds steps without scene references.

Entities: AptiveXR and Unity (projects), module script (file), applying a scene edit (decision).

Use a fixture with one deleted wired step and one new unwired step. Review both before applying, then replay the sequence in each training mode. The guest post describes a team workflow. It gives no independent estimate of time saved or missed references. See [[unity-3d-and-realtime-vfx-patterns]].

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-unity-vr-training-authoring-tools.md)

## Catching taps that cross a screen transition

A playtest report describes two taps on Next consuming the first shot on the following screen. The game checked that the aim screen was visible and at least 320 ms old. In the separate browser demo, a second tap after a 125 ms wait spent no shot with the guard enabled. A later deliberate tap spent one.

Entities: Pocket Orbit (project), Playwright (library), input guard (concept).

Relationship: A second press after navigation caused an unintended shot.

Replay normal input from a clean load with and without the guard. Check the shot count after each press and bound the delay for legitimate retries. The report separates WebKit touch emulation from a Chromium demo. Tune timing on actual devices.

confidence: 1 source, last-confirmed 2026-12-25 (single developer report, no physical device evidence). [Source](../raw/2026-12-25-web-game-double-tap-regression.md)

## Checking Unity migration warnings against the receiver type

The unity_guard scanner uses simple C# declarations to identify possible legacy physics calls. Its example flags `velocity` on a rigidbody and leaves `CharacterController.velocity` alone. It deliberately skips receivers whose types it cannot infer.

Before accepting a suggested rename, compile against the pinned editor, load the scene and exercise the configured input backend. Profile suspected allocations in the player. The reported tests cover the author’s own fixtures.

Entities: unity_guard (project), Unity 6 (project), receiver type (concept).

confidence: 1 source, last-confirmed 2027-01-02 (AI-written product demonstration, no compiler or Unity Editor run). [Source](../raw/2027-01-02-rss-unity-6-agent-code-static-analysis.md)

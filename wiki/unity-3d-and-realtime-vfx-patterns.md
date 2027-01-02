# Unity 3D and Realtime VFX Patterns

## Decision-useful summary
Unity-related sources clustered around practical production patterns: planning no-code/interactive 3D projects, reducing 3D-tool adoption friction through Unity Studio, real-time fire/fluid-like VFX in Ignitement, GPU-driven rendering for high-speed racing, reusable/free educational VFX shader resources, AI-scene-generation scouting, web runtime tradeoffs, shipped-game ecosystem signal, and hybrid mobile architecture where Unity owns an embedded 3D/avatar layer inside a conventional app shell. These are useful as inspiration and evaluation inputs, but many are vendor/community posts rather than neutral benchmarks. [sources: raw/2026-05-04-rss-unity-blog-making-fire-feel-alive-real-time-fluid-simulation-in-ignite.md; raw/2026-05-04-rss-unity-blog-the-hidden-costs-of-traditional-3d-tools-and-the-smarter-wa.md; raw/2026-05-05-rss-unity-blog-10-questions-to-ask-before-starting-your-first-3d-project.md; raw/2026-05-05-rss-unity-blog-rendering-at-500-km-h-in-gear-club-unlimited-3.md; raw/2026-05-05-rss-realtimevfx-master-material-vfx-free-use-unity.md; raw/2026-05-06-rss-dev-to-unity-after-genie-3-38-alternatives-for-ai-scene-generation.md; raw/2026-05-06-rss-dev-to-unity-benchmark-webxr-2-0-vs-unity-webgl-vs-unreal-engine-html5.md; raw/2026-05-06-rss-unity-blog-games-made-with-unity-march-2026-in-review.md; raw/2026-05-11-rss-dev-to-unity-building-coach-ivy-embedding-a-unity-avatar-inside-a-flut.md; raw/2026-05-11-rss-dev-to-unity-game-dev-digest-issue-330-unity-ai-game-art-and-more.md]

## Claims
- Ignitement uses real-time fluid-simulation-inspired fire/lava VFX to make fire feel reactive and integrated, trading against the cost of full 3D simulations and the limitations of traditional particles. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-04-rss-unity-blog-making-fire-feel-alive-real-time-fluid-simulation-in-ignite.md]
- Unity argues that no-code 3D tooling such as Unity Studio can reduce financial, operational, and organizational overhead for teams creating interactive 3D experiences. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-04-rss-unity-blog-the-hidden-costs-of-traditional-3d-tools-and-the-smarter-wa.md]
- Unity's first-3D-project checklist frames planning around audience, objective, assets, interactivity, platform, success metrics, and maintainability before implementation. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-05-rss-unity-blog-10-questions-to-ask-before-starting-your-first-3d-project.md]
- Gear.Club Unlimited 3 targets 60 fps arcade racing while streaming large environments at up to ~500 km/h, using a matured custom rendering pipeline and GPU-driven architecture across consoles/PC and ray tracing targets. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-05-rss-unity-blog-rendering-at-500-km-h-in-gear-club-unlimited-3.md]
- A RealTimeVFX community post shares a free educational Unity master material/shader but explicitly warns it is not optimized and may cause project issues. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-05-rss-realtimevfx-master-material-vfx-free-use-unity.md]
- A DEV.to Unity post lists AI scene-generation alternatives after Google Genie 3, including open/world-model options, 3D asset generators, prompt-to-game tools, NPC tools, payments/hosting options, and budget-based playbooks; treat as scouting rather than validated benchmark. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-dev-to-unity-after-genie-3-38-alternatives-for-ai-scene-generation.md]
- A DEV.to benchmark claims WebXR/Babylon.js had smaller payloads and faster startup than Unity WebGL and Unreal HTML5 in tested metaverse workloads, while Unity WebGL traded higher payload/memory for familiar tooling and built-in physics/networking. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-dev-to-unity-benchmark-webxr-2-0-vs-unity-webgl-vs-unreal-engine-html5.md]
- Unity's March 2026 “Games made with Unity” roundup lists many shipped/early-access Unity titles and IGF-recognized projects, indicating broad indie/commercial ecosystem activity but not engine suitability by itself. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-unity-blog-games-made-with-unity-march-2026-in-review.md]
- Unity official Discord snapshots for 2026-05-04 through 2026-05-06 were ingested but mostly captured Discord UI scaffolding, not decision-grade announcement content. confidence: 3 sources, last-confirmed 2026-05-06. [sources: raw/2026-05-04-clipper-discord-official-unity.md; raw/2026-05-05-clipper-discord-official-unity.md; raw/2026-05-06-clipper-discord-official-unity.md]
- Coach Ivy's DEV.to case study describes a hybrid Flutter + Unity mobile architecture: Flutter owns onboarding, food logging, subscriptions, analytics, navigation, and app state, while an embedded Unity view owns a reactive 3D avatar, animations, facial expressions, BlendShapes, camera/lighting, and mood reactions. confidence: 1 source, last-confirmed 2026-05-11. [source: raw/2026-05-11-rss-dev-to-unity-building-coach-ivy-embedding-a-unity-avatar-inside-a-flut.md]
- Game Dev Digest issue #330 is a newsletter aggregation that points to Unity AI/Open Beta, game-art/VFX/Jobs/shader workflows, GPU mesh particles via compute shaders/Render Graph, and Unity asset/tool links; useful for discovery, not primary evidence. confidence: 1 source, last-confirmed 2026-05-11. [source: raw/2026-05-11-rss-dev-to-unity-game-dev-digest-issue-330-unity-ai-game-art-and-more.md]

## Typed entities
- project/engine: Unity
- product: Unity Studio
- game: Ignitement
- game: Gear.Club Unlimited 3
- studio: Eden Games
- concept: real-time fluid simulation
- concept: GPU-driven rendering
- concept: ray tracing
- concept: WebXR
- library/engine: Babylon.js
- platform/export: Unity WebGL
- platform/export: Unreal Engine HTML5
- concept: AI scene generation
- model/tool: Google Genie 3
- model/tool: Tencent HunyuanWorld 2.0
- model/tool: Hunyuan3D 2.1
- model/tool: Rosebud AI
- model/tool: Convai
- asset: free Unity master material VFX shader
- event/award: IGF awards 2026
- platform: Nintendo Switch 2
- framework/runtime: Flutter
- project/app: Coach Ivy
- platform/service: Ready Player Me
- tool/library: SALSA LipSync
- concept: embedded Unity mobile view
- concept: Flutter-to-Unity message bridge
- product/tool: Unity AI
- concept: GPU mesh particles
- technology: Unity Render Graph

## Explicit relationships
- Ignitement uses real-time fluid-simulation-inspired VFX to improve fire/lava responsiveness.
- Unity Studio is positioned as reducing adoption friction for interactive 3D teams.
- Gear.Club Unlimited 3 depends-on GPU-driven rendering and custom streaming/rendering architecture for high-speed environments.
- Free Unity master material VFX shader contradicts production-readiness expectations because the author says it is educational and not optimized.
- WebXR/Babylon.js contradicts Unity WebGL on startup/payload efficiency in the cited benchmark, while Unity WebGL depends-on engine tooling familiarity to justify overhead.
- AI-scene-generation scouting depends-on validating availability, licensing, cost, and quality before adoption.
- Unity release roundup reinforces Unity ecosystem breadth but does not supersede project-specific engine evaluation.
- Flutter + Unity hybrid apps depend-on a clear ownership boundary: native/cross-platform app shell for product flow, Unity for the real-time character/3D layer, and a message bridge for event/state synchronization.
- Unity AI and GPU/VFX items from newsletter aggregations depend-on linked primary sources before adoption decisions.

## HoneyDrunk implications
- Use Unity Studio/no-code claims as a discovery prompt, not as proof of lower total cost; test with a small project before committing.
- For high-speed or VFX-heavy game concepts, capture techniques from Ignitement/GCU3 but budget for custom render/VFX engineering.
- Treat free VFX shader resources as learning/reference material unless profiled and optimized.
- For browser-first 3D/XR prototypes, compare WebXR/Babylon.js against Unity WebGL early; payload and mobile startup may dominate toolchain comfort.
- AI scene-generation lists are useful sourcing queues, not vendor selections; verify licenses and actual workflow fit.
- If HoneyDrunk wants character-led mobile experiences, use the Coach Ivy split as a reference pattern: keep commerce/navigation/app state outside Unity unless the 3D layer truly needs ownership.
- For Unity AI/GPU-particle tooling, follow the Digest links only as a queue; validate Unity version, package maturity, profiling, and licensing before bringing anything into production.

## Confidence and quality notes
- Quality posture: decision-usable as scouting notes; vendor bias likely in Unity blog claims, DEV.to case studies are self-reported, and newsletter/link-roundup items need primary-source follow-up before major decisions.
- Privacy filter: Discord UI dumps summarized without copying user/chat details.

## 2026-05-18 compile additions

### Claims
- Albion Online operates from a single Unity project across PC, Mac, Linux, iOS, Android, and Xbox Series X|S, with platform-specific UI profiles, abstracted input, and identical gameplay logic while visual fidelity scales by platform. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-unity-blog-architecting-albion-online-how-sandbox-interactive-built-a-.md]
- Sandbox Interactive separates Albion Online's client into input, simulation prediction/authoritative-server synchronization, and visualization layers; the core simulation is independent of Unity and rendering should not bottleneck game logic. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-unity-blog-architecting-albion-online-how-sandbox-interactive-built-a-.md]
- Albion Online uses Jenkins daily builds for every platform plus validation for missing references, mesh limits, and game-data errors; every developer can run the full server-client stack locally. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-unity-blog-architecting-albion-online-how-sandbox-interactive-built-a-.md]
- Unity for Humanity 2026 awarded 10 winners and 3 honorable mentions from 515+ applications with a $600,000 prize pool, showing real-time 3D use across health, climate, education, accessibility, rehabilitation, and cultural preservation. confidence: 1 source, last-confirmed 2026-05-18. [source: raw/2026-05-18-rss-unity-blog-unity-for-humanity-2026-winner-announcement.md]

### Typed entities
- game: Albion Online
- studio: Sandbox Interactive
- engine: Unity Built-In Render Pipeline
- engine: Unity Scriptable Render Pipeline / SRP
- tool: Jenkins
- pattern: decoupled simulation and visualization
- pattern: single-project cross-platform Unity build
- event/program: Unity for Humanity 2026 Grant
- fund: Unity Charitable Fund
- project: Project Ember
- project: HandSolo
- project: Reclaim! Azhe-giiwewining
- project: Amaru Reimagined

### Explicit relationships
- Albion Online uses one Unity project with platform-specific UI/input/visual profiles to support cross-platform PvP.
- Decoupled simulation depends-on authoritative server logic and client prediction, and prevents rendering from constraining game-state rules.
- Android/mobile performance baseline constrains cross-platform feature work for Albion Online.
- Unity for Humanity uses grant funding to support real-time-3D social-impact prototypes and distribution.

### HoneyDrunk implications
- For any multiplayer/cross-platform Unity prototype, separate simulation rules from Unity visualization early; do not let scene/render concerns become the game-state authority.
- Pick the weakest target device as the performance baseline if cross-play fairness matters.
- Treat Unity for Humanity projects as sourcing for impact/AR/VR/rehab patterns, not direct technical benchmarks.

## 2026-05-19 compile additions

### Claims
- A DEV.to Unity comparison frames Unity as stronger for fast prototyping, mobile-first development, 2D/stylized 3D, AR/VR, cross-platform deployment, and small-team flexibility; it frames Unreal as stronger for AAA visuals, high-performance 3D, cinematic rendering, complex simulations, structured pipelines, and engine-level control. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-dev-to-unity-unity-vs-unreal-comparison-pros-cons-key-differences.md]
- The same source says engine choice should be driven by target platform, visual direction, team expertise, production timeline/budget, long-term maintenance, monetization, and live-update requirements rather than a generic “best engine” answer. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-dev-to-unity-unity-vs-unreal-comparison-pros-cons-key-differences.md]

### Typed entities
- engine: Unity
- engine: Unreal Engine
- concept: engine selection criteria
- concept: mobile-first development
- concept: AAA visual fidelity
- concept: live updates

### Explicit relationships
- Unity and Unreal Engine contradict one-size-fits-all engine selection; suitability depends-on platform, visuals, team skills, budget, maintenance, and live-ops needs.
- Unity is positioned as supporting fast/mobile/stylized workflows; Unreal is positioned as supporting cinematic/high-end simulation workflows.

### HoneyDrunk implications
- Keep the existing HoneyDrunk engine-selection gap open: this source reinforces evaluation criteria but is not procurement-grade evidence or a benchmark.

## 2026-05-20 compile additions

### Claims
- A DEV.to/Ocean View Games mobile-engine comparison argues Unity is the pragmatic choice for most commercial mobile projects because of mature mobile rendering/URP, smaller baseline build sizes than Unreal, faster iteration than Unreal, C# talent availability, and first-party/vendor monetization and analytics SDK maturity. confidence: 1 biased/self-disclosed Unity-specialist source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-dev-to-unity-unity-vs-godot-vs-unreal-for-mobile-games-a-practical-com.md]
- The same source recommends Godot mainly for indie/solo 2D mobile games where zero license cost, small exports, and rapid iteration matter more than first-party ad/IAP/analytics tooling. confidence: 1 biased/self-disclosed source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-dev-to-unity-unity-vs-godot-vs-unreal-for-mobile-games-a-practical-com.md]
- The same source recommends Unreal for projects prioritizing visual fidelity, PC/console-first production, or teams with strong C++ depth; it flags Unreal mobile tradeoffs around baseline app size, desktop-first workflow, build times, and lack of Lumen/Nanite on mobile. confidence: 1 biased/self-disclosed source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-dev-to-unity-unity-vs-godot-vs-unreal-for-mobile-games-a-practical-com.md]

### Typed entities
- engine: Unity
- renderer: Unity Universal Render Pipeline / URP
- engine: Godot
- engine: Unreal Engine
- feature: Lumen
- feature: Nanite
- language: C#
- language: C++
- language: GDScript
- product/service category: mobile ad mediation SDK
- product/service category: in-app purchase SDK
- product/service category: analytics SDK

### Explicit relationships
- Unity uses mature mobile SDK/tooling ecosystems to reduce commercial mobile integration risk.
- Godot depends-on lighter/community-maintained mobile monetization integrations for many commercial free-to-play needs.
- Unreal's Lumen and Nanite advantages contradict mobile-first assumptions because those headline features do not run on mobile in the cited comparison.
- Engine choice depends-on target hardware, monetization model, team language depth, build-size constraints, and visual goals.

### HoneyDrunk implications
- This strengthens Unity as the default commercial-mobile candidate, but it is not neutral evidence; require a HoneyDrunk prototype benchmark before closing the engine-selection gap.
- For lightweight 2D/mobile experiments with minimal monetization, Godot remains worth testing.
- Avoid Unreal for mobile-first prototypes unless high-end visuals or PC/console-first production is the real target.

## 2026-05-21 compile additions

### Claims
- Unity Studio added collaboration features for direct 3D annotations and real-time multi-user editing so stakeholders, designers, and technical reviewers can give feedback in the actual interactive scene rather than static renders, PDFs, or screen recordings. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-unity-blog-accelerate-3d-workflows-new-collaboration-and-export-tools-.md]
- Unity Studio-to-Editor Export lets teams move no-code/web-created Studio projects into the Unity Editor while preserving hierarchies, materials, lighting setups, and basic logic, positioning Studio as an on-ramp rather than a throwaway prototype tool. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-unity-blog-accelerate-3d-workflows-new-collaboration-and-export-tools-.md]
- Unity frames the addressed 3D scaling bottlenecks as fragmented feedback loops, developer bottlenecks for simple content changes, and disconnected prototype-to-production toolchains. confidence: 1 vendor source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-unity-blog-accelerate-3d-workflows-new-collaboration-and-export-tools-.md]

### Typed entities
- product: Unity Studio
- feature: direct 3D annotations
- feature: real-time multi-user editing
- feature: Studio-to-Editor Export
- engine/tool: Unity Editor
- concept: no-code 3D creation
- concept: prototype-to-production handoff

### Explicit relationships
- Unity Studio uses collaboration features to reduce fragmented 3D review loops.
- Studio-to-Editor Export connects no-code ideation to advanced Unity Editor production work.
- Unity Studio depends-on Unity Editor handoff when projects need custom C# logic, backend integration, or performance optimization.

### HoneyDrunk implications
- Unity Studio is worth a small spike for collaborative 3D review/prototyping, but vendor claims need validation on HoneyDrunk assets and target devices.
- Treat Studio-to-Editor Export as the key adoption test: if exported hierarchy/materials/logic are clean enough for developers, Studio can reduce throwaway prototype cost; if not, it becomes another conversion layer.

## 2026-05-23 compile additions

### Claims
- Unity and Attain's mobile-gaming ad partnership combines Unity mobile inventory with Attain's permissioned real-time purchase data from 14M+ consumers to target purchase-based audiences and measure incremental sales outcomes; Unity cites approximately 256M unique monthly active U.S. devices running Made with Unity mobile apps. confidence: 1 vendor source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-unity-blog-turning-purchase-data-into-outcomes-in-mobile-gaming-unity-.md]
- Unity Vector now supports D28 Ad Revenue ROAS and D28 Hybrid ROAS campaigns, completing Unity's D28 ROAS suite across IAP, ad-revenue, and hybrid monetization models; beta uplift numbers are vendor/internal and should be treated as directional. confidence: 1 vendor source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-unity-blog-unity-vector-expands-to-d28-roas-ad-revenue-and-hybrid-mone.md]
- A RealtimeVFX boat-wake forum post captures a common realtime-water production problem: mesh-trail wake approaches can conflict with distance-field water-outline/fade controls and force tradeoffs between edge fading and wake density. confidence: 1 forum source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-realtimevfx-looking-for-help-on-my-boat-wake.md]

### Typed entities
- product: Unity Vector
- company: Attain
- concept: D28 ROAS
- concept: D28 Ad Revenue ROAS
- concept: D28 Hybrid ROAS
- concept: purchase-based audience targeting
- concept: boat wake VFX
- technique: mesh trail
- technique: distance-field water shader

### Explicit relationships
- Unity Vector uses 28-day revenue prediction to optimize user acquisition for IAP, ad-revenue, and hybrid mobile-game monetization.
- Attain purchase data complements Unity mobile inventory for sales-outcome measurement.
- Mesh-trail wakes can conflict with distance-field water effects when they share shader/field resources.

### HoneyDrunk implications
- Unity's ad stack is increasingly outcome/ROAS-oriented; useful if HoneyDrunk evaluates mobile UA, irrelevant for prototype engine choice unless monetization is in scope.
- For stylized water, avoid overcommitting to mesh trails until shader resource conflicts with outlines/distance fields are tested.

## 2026-05-30 compile additions

### Claims
- Unity's 2026 render-pipeline strategy concentrates new graphics feature investment in URP, maintains HDRP mainly for stability and Nintendo Switch 2 platform reach, and begins Built-In Render Pipeline deprecation in Unity 6.5. confidence: 1 Unity source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-unity-render-pipelines-strategy-for-2026.md]
- Unity says URP is used by the vast majority of Unity games released in the past three years and is the default target for faster performance/build time, stability, extensibility, and dynamic 3D lighting improvements. confidence: 1 Unity source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-unity-render-pipelines-strategy-for-2026.md]
- Planned URP work includes physical light units, pre/auto exposure, physical sky and dynamic sky manager, realtime global illumination, screen-space reflections, and on-tile post-processing for mobile, with scalability/build-size/performance caveats. confidence: 1 Unity source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-unity-render-pipelines-strategy-for-2026.md]
- HDRP gets no new features in the described strategy, but Unity plans official HDRP support for Nintendo Switch 2 in Unity 6.5 for enrolled Nintendo developers, focused on stability and platform reach. confidence: 1 Unity source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-unity-render-pipelines-strategy-for-2026.md]
- Built-In Render Pipeline will remain available at least through Unity 6.7 LTS, with official support at least until end of 2028 and 2029 for Unity Enterprise/Industry licenses; final removal version is not yet decided, but Unity strongly discourages Built-In for new titles. confidence: 1 Unity source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-unity-render-pipelines-strategy-for-2026.md]
- Black Eye 2.0 is an Unreal-targeted camera-system signal, not a Unity tool, but its separation of camera intent from transform execution is relevant to Unity/Cinemachine-style production camera planning. confidence: 1 80 Level interview source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-80-level-how-black-eye-2-0-is-rethinking-how-video-game-camera-systems.md; page: [[game-camera-systems]]]

### Typed entities
- render pipeline: Unity Universal Render Pipeline / URP
- render pipeline: Unity High Definition Render Pipeline / HDRP
- render pipeline: Unity Built-In Render Pipeline
- release: Unity 6.5
- release: Unity 6.7 LTS
- platform: Nintendo Switch 2
- feature: realtime global illumination
- feature: screen-space reflections
- feature: physical light units
- feature: dynamic sky manager
- concept: camera intent
- page: [[game-camera-systems]]

### Explicit relationships
- URP supersedes Built-In Render Pipeline as Unity's recommended default for new projects.
- HDRP maintenance depends-on stability and platform reach rather than new feature expansion.
- Built-In Render Pipeline deprecation depends-on migration feedback before final removal timing.
- Black Eye 2.0 camera-system lessons complement Cinemachine/Unity camera thinking despite targeting Unreal Engine.

### HoneyDrunk implications
- New Unity prototypes should default to URP unless there is a clear reason not to.
- Inventory any Built-In Render Pipeline projects before Unity 6.5/6.7 LTS planning; migration effort should be budgeted before support windows tighten.
- For Switch 2/HDRP ambitions, verify developer-program constraints and HDRP support in Unity 6.5 rather than assuming public availability.

## 2026-05-31 compile additions

### Claims
- The RealtimeVFX ShaderBoy/ShapeMesh source describes baking animated Maya procedural shader/component-color data into image sequences so stylized assets can move to Unity, Unreal, Blender, Houdini, Alembic, or other renderers that cannot use the original Maya shader network. confidence: 1 community/tooling source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-realtimevfx-baking-animated-maya-procedural-shaders-into-texture-seque.md]
- The source covers export controls such as texture resolution, frame range, file extension, output directory, shader-network rewiring, temporary shader swatches, API access, and cleanup of temporary nodes. confidence: 1 community/tooling source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-realtimevfx-baking-animated-maya-procedural-shaders-into-texture-seque.md]

### Typed entities
- DCC: Maya
- toolset: ShapeMesh
- feature/API: ShaderBoy / Bake Shader
- engine: Unity
- engine: Unreal Engine
- DCC: Blender
- DCC: Houdini
- format/workflow: Alembic
- concept: procedural shader baking
- artifact: texture sequence

### Explicit relationships
- Maya procedural shader networks depend-on baking when downstream engines/DCCs cannot reproduce animated procedural color logic.
- Texture sequences supersede nonportable procedural shader graphs for cross-DCC/engine export, at the cost of storage and resolution/frame-range decisions.

### HoneyDrunk implications
- For stylized animated assets, consider bake-to-texture-sequence as an interchange strategy before rebuilding procedural shader logic in every target engine.
- Validate storage size, playback performance, and material rewiring quality on representative Unity/Unreal scenes before using this in production.

## 2026-06-01 compile additions

### Claims
- The image-to-3D for Unity source frames AI-generated 3D assets as first drafts, not production-ready Unity assets; the practical flow is generate, inspect topology/materials/scale, fix issues in a DCC, then import into Unity. confidence: 1 DEV.to technical-art source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-image-to-3d-for-unity-what-to-check-before-importing-an-ai-generated-m.md]
- The source's import checklist includes coherent mesh structure, silhouettes beyond the front view, sensible scale/origin, UV/material quality, polygon count, texture naming, and whether the asset can be animated or needs retopology. confidence: 1 source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-image-to-3d-for-unity-what-to-check-before-importing-an-ai-generated-m.md]

### Typed entities
- workflow: AI image-to-3D
- engine: Unity
- concept: mesh coherence
- concept: silhouette validation
- concept: retopology
- concept: UV/material inspection
- artifact: AI-generated 3D model

### Explicit relationships
- AI-generated 3D models depend-on DCC cleanup before reliable Unity import.
- Image-to-3D output contradicts production-ready asset assumptions when topology, UVs, scale, or animation constraints are unverified.

### HoneyDrunk implications
- Add an import checklist for AI-generated 3D assets before any asset enters a Unity prototype branch.
- Treat AI image-to-3D as ideation/blockout unless retopology, UVs, scale, materials, and animation readiness pass inspection.

## 2026-06-03 compile additions

### Claims
- CozyBlanket Pro is relevant to Unity/engine asset pipelines because it combines retopology, UV unwrapping/packing, texture baking, multiple UV sets, UDIMs, custom bake cages, and high-to-low poly assignments before export to downstream DCC/engine workflows. confidence: 1 80 Level source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-80-level-sparseal-announces-new-ai-assisted-retopology-tool.md]
- CozyBlanket Pro is planned for Windows, macOS, Linux, iPadOS, Android, and web, but not all platforms will be supported at launch; treat platform fit as unknown until beta/release details are available. confidence: 1 source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-80-level-sparseal-announces-new-ai-assisted-retopology-tool.md]

### Typed entities
- product: CozyBlanket Pro
- company: Sparseal
- concept: AI-assisted retopology
- concept: UV packing
- concept: texture baking
- artifact: custom bake cage
- artifact: UDIM

### Explicit relationships
- AI-generated or high-poly assets depend-on retopology, UV, and baking workflows before performant Unity/engine import.
- Cross-platform technical-art tools complement Unity pipelines only when export, scale, material, and topology outputs validate cleanly in target scenes.

### HoneyDrunk implications
- Add retopology/UV/bake tooling to the AI asset validation shortlist alongside image-to-3D generation tools.
- Validate any CozyBlanket Pro output through Unity import, material setup, animation readiness, and target-device profiling before production use.

## 2026-06-04 compile additions

### Claims
- Unity Pipeline Automation is a Unity Cloud service for creating, triggering, and monitoring custom cloud pipelines for real-time 3D production and live operations, including CAD translation, asset processing, validation, and notifications. confidence: 1 Unity source, last-confirmed 2026-06-04. [source: raw/2026-06-04-rss-unity-blog-what-is-unity-pipeline-automation.md]
- Unity Pipeline Automation models workflows as directed graphs with dependencies, parameterized inputs, conditional logic, dynamic runtime-generated parallel steps, output references between actions, and nested reusable pipelines. confidence: 1 Unity source, last-confirmed 2026-06-04. [source: raw/2026-06-04-rss-unity-blog-what-is-unity-pipeline-automation.md]
- Unity Pipeline Automation integrates Unity services and third-party tools, including Unity Virtual Private Cloud deployments and messaging/notification systems, while offloading heavy processing from local artist/engineer workstations. confidence: 1 Unity source, last-confirmed 2026-06-04. [source: raw/2026-06-04-rss-unity-blog-what-is-unity-pipeline-automation.md]
- The 80 Level colored-penumbra source reports a UE5 shader-editing approach for colored shadow penumbra that is lightweight, works with dynamic lights, and avoids post-process light/shadow guessing, but has global saturation control and does not work with baked lighting. confidence: 1 trade-press source summarizing a technical-art guide, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-80-level-how-to-implement-colored-penumbra-shadows-in-ue5.md; page: [[technical-art-community-and-talent-signals]]]

### Typed entities
- product: Unity Pipeline Automation / UPA
- service: Unity Cloud
- service: Unity Asset Manager
- product: Unity Asset Transformer
- infrastructure: Unity Virtual Private Cloud / VPC
- format: USD
- workflow: CAD data translation
- engine: Unreal Engine 5
- technique: colored shadow penumbra
- feature: dynamic lights
- feature: baked lighting

### Explicit relationships
- Unity Pipeline Automation uses directed-graph workflow orchestration to automate 3D production pipelines.
- CAD translation workflows depend-on asset retrieval, format conversion, processing, and upload into asset management.
- Dynamic task generation complements large asset batches by parallelizing work from input arrays.
- Colored penumbra shader edits complement stylized lighting, but depend-on dynamic lighting and wide penumbras to be visible.

### HoneyDrunk implications
- Treat Unity Pipeline Automation as a candidate only when asset-processing bottlenecks are measurable; a small studio can overbuy orchestration before it has pipeline scale.
- If HoneyDrunk builds repeatable 3D intake, express the pipeline as a graph with inputs, outputs, failure nodes, and notifications before adopting a service.
- Preserve colored-penumbra as a stylized-lighting reference for Unreal/technical-art research; validate engine-version maintenance cost before editing engine shaders.

## 2026-06-05 compile additions

### Claims
- Blender 5.2 LTS entered beta with features relevant to Unity/engine-adjacent technical art: Cycles texture cache for texture-heavy scenes, Geometry Nodes hair/cloth dynamics, Thin Wall mode in Principled BSDF, Grease Pencil updates, built-in LoopTools features, new Geometry Nodes capabilities, and remotely hosted asset libraries. confidence: 1 80 Level trade-press source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-blender-5-2-lts-moves-into-beta.md]
- The Blender source says the stable Blender 5.2 LTS release target is July 8, 2026; beta features should be tested but not assumed stable until release. confidence: 1 80 Level trade-press source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-blender-5-2-lts-moves-into-beta.md]
- Real Fake Interiors is a Unity shader and room-baking tool for fake 3D interiors from square, rectangular, and tall source rooms, supporting HDRP, URP, Built-In Render Pipeline, WebGL, depth/color baking, coarse-to-fine raymarching, blue-noise jitter, and per-instance material variation. confidence: 1 RealtimeVFX product/community source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-released-real-fake-interiors-unity3d-bake-tool-shader-fake-rooms-that-lo.md]
- Real Fake Interiors advertises no runtime components and shader-only runtime behavior after baking, which makes it a performance-scouting candidate for dense facade/interior illusions but still requires profiling on target Unity scenes. confidence: 1 RealtimeVFX product/community source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-released-real-fake-interiors-unity3d-bake-tool-shader-fake-rooms-that-lo.md]

### Typed entities
- DCC/tool: Blender 5.2 LTS
- feature: Cycles texture cache
- feature: Geometry Nodes hair/cloth dynamics
- feature: Thin Wall mode
- feature: Grease Pencil Fill tool
- feature: remote asset libraries
- product/tool: Real Fake Interiors
- company/author: Amplify Creations
- engine: Unity
- render pipelines: HDRP, URP, Built-In Render Pipeline
- platform/export: WebGL
- technique: fake interiors
- technique: raymarching
- technique: blue-noise jitter

### Explicit relationships
- Blender 5.2 beta complements Unity/engine asset workflows by improving DCC-side simulation, texture memory, Grease Pencil, and asset-library access.
- Remote asset libraries depend-on explicit internet-access preference and asset provenance review.
- Real Fake Interiors uses baked depth/color room data plus shader raymarching to fake interior volume without real room geometry.
- Shader-only fake interiors complement mobile/browser performance goals only if raymarching cost and material variation are profiled under target camera distances.

### HoneyDrunk implications
- Test Blender 5.2 LTS features on copies of representative assets before adopting the beta in production pipelines.
- If HoneyDrunk needs city/building facades or stylized interior depth at low geometry cost, Real Fake Interiors is worth a small Unity profiling spike across URP/WebGL/target hardware.

### Quality notes
- Blender beta coverage is trade press pointing to official release notes; validate final behavior against the stable 5.2 LTS release. Real Fake Interiors is a product/forum post and should be profiled before production use.

## 2026-06-07 compile additions

### Claims
- Unity Pipeline Automation basic concepts define Apps, Actions, Events, Pipelines, Steps, Automations, Jobs, and Job File Storage as the core model for cloud RT3D workflow automation. confidence: 1 Unity Docs source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-basic-concepts-unity-pipeline-automation.md]
- Unity Pipeline Automation actions are versioned, can require configurable hardware profiles, expose input/output parameters, and can reference output parameters from previous steps. confidence: 1 Unity Docs source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-basic-concepts-unity-pipeline-automation.md]
- Pipeline steps can run actions, trigger other pipelines, suspend/resume work, and express dependencies as a DAG with sequential, parallel, and grouped steps. confidence: 1 Unity Docs source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-basic-concepts-unity-pipeline-automation.md]
- Job File Storage is temporary shared storage mounted for a job and purged when the job ends; durable artifacts must be moved to Asset Manager, Unity Version Control, S3, or another persistent system. confidence: 1 Unity Docs source, last-confirmed 2026-06-07. [source: raw/2026-06-07-web-basic-concepts-unity-pipeline-automation.md]

### Typed entities
- product: Unity Pipeline Automation
- concept: App
- concept: Action
- concept: Event
- concept: Pipeline
- concept: Automation
- concept: Job
- concept: Job File Storage
- service: Unity Asset Manager
- service: Unity Asset Transformer
- storage: S3 bucket

### Explicit relationships
- Pipeline actions use versioning to prevent app/action updates from breaking existing pipelines.
- Pipeline steps use dependencies to form DAGs for sequential and parallel asset-processing work.
- Automations use schedules or app events to trigger pipelines through automation bot service accounts.
- Job File Storage complements transient processing but contradicts durable artifact assumptions unless outputs are uploaded elsewhere.

### HoneyDrunk implications
- If HoneyDrunk pilots Unity Pipeline Automation, specify persistent artifact destinations before running asset conversions; temporary job storage is not archival.
- Treat pipeline action versions and automation bot roles as part of the change-control surface.
- Express any candidate 3D intake pipeline as parameters, step dependencies, hardware profile needs, outputs, and failure behavior before buying into the service.

### Quality notes
- Unity Docs is stronger than the earlier vendor blog for product model details, but Pipeline Automation remains beta. Validate roles, pricing, app availability, API behavior, and artifact retention before production use.

## 2026-06-08 compile additions

### Claims
- Unity's "making of Unity Studio" source says Unity Studio is a web-based, no-code 3D editor for creating and sharing interactive 3D applications in the browser, with beta feedback driving drag-and-drop animations, a visual material editor, CAD/3D file integration, collaboration tools, and deeper Unity ecosystem integrations. confidence: 1 Unity source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-the-making-of-unity-studio-empowering-your-3d-vision.md]
- Unity frames Unity Studio's core product challenge as balancing simplicity and power: hiding rendering complexity for non-developers while retaining deeper controls and Unity Editor ecosystem handoff where needed. confidence: 1 Unity source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-the-making-of-unity-studio-empowering-your-3d-vision.md]
- Cairn's No-Piton Surface solution shows a Unity gameplay/material alignment pattern: 3D blendmaps and Texture3D distance-field volumes can represent gameplay-relevant surfaces on complex kitbashed mountains where vertex colors or one global 2D projection are insufficient. confidence: 1 Unity developer deep dive, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-technical-art-deep-dive-how-cairn-renders-gameplay-specific-rock-mater.md]
- Cairn's team used a Compute Shader sharing the rock shader's code path to sample whether a piton can be planted at a raycast hit position, then added nearby fallback samples to avoid unfair precision at boundary pixels. confidence: 1 Unity developer deep dive, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-technical-art-deep-dive-how-cairn-renders-gameplay-specific-rock-mater.md]

### Typed entities
- product: Unity Studio
- feature: drag-and-drop animation
- feature: visual material editor
- feature: CAD/3D file integration
- feature: collaboration tools
- engine: Unity
- game: Cairn
- studio: The Game Bakers
- concept: No-Piton Surfaces
- technique: Texture3D blendmap
- technique: distance-field volume
- technique: Compute Shader
- workflow: shader/gameplay logic sharing

### Explicit relationships
- Unity Studio uses no-code browser editing to reduce 3D authoring friction for designers, educators, and reviewers.
- Unity Studio depends-on deeper Unity ecosystem integration when no-code defaults are insufficient for advanced interactive workflows.
- 3D blendmaps supersede 2D blendmap projection when gameplay-relevant materials must wrap caves, concave geometry, and kitbashed surfaces.
- Shared shader and compute sampling logic prevents rendered material state from contradicting gameplay permission checks.

### HoneyDrunk implications
- Keep Unity Studio on the prototype/review shortlist, but judge it by CAD import, collaboration, export/handoff, and whether generated projects remain clean enough for Unity Editor production work.
- For Unity gameplay surfaces, store material/gameplay masks in a representation both rendering and gameplay can sample or derive from, rather than duplicating authoring rules.

### Quality notes
- Unity Studio source is vendor-authored and should be validated with HoneyDrunk assets. Cairn source is a concrete developer post from a shipped game and is strong as technique inspiration, not a general engine benchmark.

## 2026-06-09 compile additions

### Claims
- The Surface Forge/80 Level POM source frames Parallax Occlusion Mapping as a predictable per-pixel-cost alternative or complement to geometry displacement for flat surfaces needing depth, self-occlusion, self-shadowing, or decal depth. confidence: 1 80 Level technical-art source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-creating-rich-surface-details-like-crimson-desert-with-pom-silhouettes.md; page: [[technical-art-community-and-talent-signals]]]
- POM and Nanite displacement are presented as complementary: Nanite can handle macro geometry and silhouettes, while POM can provide art-directable fine crevice/self-shadow detail or decal depth. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-creating-rich-surface-details-like-crimson-desert-with-pom-silhouettes.md]
- The POM source warns that distance fading by lerp does not save GPU cost; material LOD or StaticSwitch-based variants must compile out the POM path to reclaim shader cost. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-creating-rich-surface-details-like-crimson-desert-with-pom-silhouettes.md]
- Jawad Srour's procedural manta ray project uses Unity VFX Graph and Shader Graph for GPU-generated swimming motion, procedural texturing, randomized attributes, optimization, and LOD swapping without baked animations or skeletal rigs. confidence: 1 80 Level source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-procedural-manta-ray-system-made-with-unity.md]
- The Alley of Peace environment-art breakdown reinforces modular-kit workflow, tileable materials in Substance Designer, world-position tint variation, grungy vertex-paint masks, RGB mask windows, decals, intentional prop placement, and LUT/color-grade iteration as environment production patterns. confidence: 1 80 Level source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-recreating-nostalgic-alley-of-peace-set-in-italy.md; page: [[technical-art-community-and-talent-signals]]]

### Typed entities
- technique: Parallax Occlusion Mapping / POM
- product/tool: Surface Forge
- engine: Unreal Engine 5
- technique: Nanite displacement
- control: StaticSwitch material LOD
- tool: Unity VFX Graph
- tool: Unity Shader Graph
- workflow: procedural GPU animation
- workflow: modular environment kit
- DCC/tool: Substance 3D Designer
- DCC/tool: Substance 3D Painter
- technique: world-position color tinting
- technique: vertex paint breakup mask
- artifact: LUT color grade

### Explicit relationships
- POM complements Nanite displacement by adding fine self-shadowing/detail where real geometry would be expensive or impossible, such as decals.
- StaticSwitch material variants supersede in-shader zero-intensity fades when the goal is actual performance savings.
- Unity procedural creature systems use VFX Graph and Shader Graph to move animation work to the GPU, but depend-on topology and LOD strategy.
- Modular environment art depends-on scale references, reusable kits, material variation, decals, lighting, and composition iteration.

### HoneyDrunk implications
- Add POM with self-shadowing and StaticSwitch LOD to the technical-art spike list for stylized stone/brick/decal-heavy scenes.
- For procedural ambient creatures or crowds in Unity, prototype GPU-driven deformation and LOD early; mesh topology can make or break the result.
- Keep environment-art workflows anchored in large-shape composition and lighting before asset microdetail; this directly affects review quality in prototypes.

### Quality notes
- 80 Level sources are trade/practitioner scouting signals. They are useful technique references but require local engine-version, shader-cost, and target-hardware validation.

## 2026-06-10 compile additions: Hollowbody Unity retro-horror pipeline

### Source-backed claims
- Hollowbody was built in Unity with PlayMaker visual scripting, using a deliberately constrained retro/PS2-inspired art pipeline of low-poly assets and mostly diffuse textures to keep solo production tractable. Source: `raw/2026-06-10-web-80-level-how-hollowbody-blends-silent-hill-inspirations-with-cyberpunk-horror.md`. confidence: 1 source, last-confirmed 2026-06-10.
- The creator used Unity's built-in renderer, many real-time non-shadow-casting tinted fill lights, focal key lights, and heavy post-process color grading during lighting iteration rather than relying on baked lightmaps. Source: `raw/2026-06-10-web-80-level-how-hollowbody-blends-silent-hill-inspirations-with-cyberpunk-horror.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Fixed-camera survival horror level design required modifying realistic spaces with roadblocks and funnels because real-world streets and rooms often felt too wide or long for the camera/combat style. Source: `raw/2026-06-10-web-80-level-how-hollowbody-blends-silent-hill-inspirations-with-cyberpunk-horror.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: Hollowbody
- person: Nathan Hamley
- project: Headware Games
- library/tool: Unity
- library/tool: PlayMaker
- concept: fixed-camera survival horror

### Explicit relationships
- Hollowbody uses Unity and PlayMaker.
- Retro art constraints reduce solo production scope and lighting/rendering cost.
- Fixed camera design depends-on level geometry tuned for composition, navigation, and combat readability.

### HoneyDrunk implications
- For small-team Unity horror prototypes, constrain asset fidelity early and spend saved time on movement, combat feel, and greybox iteration.
- Validate camera framing and navigation against actual player movement before committing final environmental dressing.

### Quality notes
- 80 Level is a trade interview. Treat technique claims as practitioner evidence requiring local prototype validation.

## 2026-06-11 compile additions: Blender 5.2 Geometry Nodes and mobile live-game optimization

### Source-backed claims
- Blender 5.2 LTS Geometry Nodes release notes add experimental physics focused on hair/cloth, geometry bundles attached to geometry, list types, collection-child listing, sound-frequency sampling, Geometry Nodes modifiers on empty objects, Mesh Bevel, attribute transfer/renaming/name listing, string fields/tools, and recursive closures with call-stack limits. Source: `raw/2026-06-11-web-blender-developer-documentation-blender-5-2-lts-geometry-nodes.md`. confidence: 1 official Blender docs source, last-confirmed 2026-06-11.
- Geometry Bundles allow arbitrary data, including fields and closures, to travel with geometry across modifier/object boundaries, which Blender frames as a step toward declarative systems across multiple objects. Source: `raw/2026-06-11-web-blender-developer-documentation-blender-5-2-lts-geometry-nodes.md`. confidence: 1 official Blender docs source, last-confirmed 2026-06-11.
- Unity's Game of Thrones: Dragonfire case study says Warner Bros. Games Boston used custom load-stage profiling, CSV aggregation, Chrome Trace Events, OpenTelemetry traces, Unity Profiler, Profile Analyzer, RenderDoc, and Memory Profiler to reduce loading, hitching, rendering, and memory bottlenecks on mobile. Source: `raw/2026-06-11-web-unity-blog-building-westeros-for-mobile-in-game-of-thrones-dragonfire-unity.md`. confidence: 1 Unity source, last-confirmed 2026-06-11.
- Dragonfire optimized a 2000x4000 map by chunking/loading only relevant map regions, replacing some terrain GameObjects with direct mesh rendering, organizing asset bundles by area/feature/shared assets, alerting on bundle-size growth, using shared bundles to avoid duplicated dependencies, and using Protobuf/binary patching to reduce deserialization and patch payloads. Source: `raw/2026-06-11-web-unity-blog-building-westeros-for-mobile-in-game-of-thrones-dragonfire-unity.md`. confidence: 1 Unity source, last-confirmed 2026-06-11.

### Typed entities
- DCC/tool: Blender 5.2 LTS
- feature: Geometry Nodes physics
- feature: Geometry Bundles
- feature: Lists
- feature: Sample Sound Frequencies node
- feature: Mesh Bevel node
- feature: Transfer Attributes node
- game: Game of Thrones: Dragonfire
- studio: Warner Bros. Games Boston
- tool: Unity Memory Profiler
- tool: Unity Profile Analyzer
- tool: RenderDoc
- format: Chrome Trace Events
- format: Protocol Buffers / Protobuf
- workflow: binary patching

### Explicit relationships
- Blender Geometry Bundles use attached arbitrary data to support multi-object declarative Geometry Nodes systems.
- Blender list and string nodes complement procedural technical-art workflows by making variable-length and text-like data available in node graphs.
- Dragonfire mobile performance depends-on loading only needed map/content data and measuring each load stage with trace/profiler tools.
- Shared asset bundles reduce redundant downloads and memory pressure when assets are used across biomes/features.
- Protobuf supersedes JSON for design-data startup paths when deserialization cost and payload size dominate.

### HoneyDrunk implications
- Keep Blender 5.2 Geometry Nodes on the technical-art watchlist, especially bundles/lists/sound sampling/empty-object modifiers for procedural tools.
- For mobile/live Unity prototypes, add bundle-size alerts, Memory Profiler snapshots, and traceable load-stage timing before content scale hides bottlenecks.
- Prefer schema/binary data formats for large runtime tables when JSON parsing becomes a measured startup bottleneck.

### Quality notes
- Blender docs are strong feature evidence, but production adoption should wait for target Blender release stability. Unity case study is vendor/studio evidence and should be validated against HoneyDrunk target devices.

## 2026-06-14 compile additions: Unity Studio for interactive training prototypes

### Source-backed claims
- Unity's Unity Studio training-design article frames browser-based interactive 3D training as a way for non-simulation specialists to import existing CAD/3D assets, build guided scenarios, share browser prototypes, and iterate with subject matter experts before formal rollout. Source: `raw/2026-06-14-rss-unity-blog-how-training-designers-build-interactive-3d-training-unity.md`. confidence: 1 vendor illustrative article, last-confirmed 2026-06-14.
- The article emphasizes visual scripting for procedure logic such as required safety checks, out-of-order warnings, fault responses, and unlocking later steps after correct completion. Source: `raw/2026-06-14-rss-unity-blog-how-training-designers-build-interactive-3d-training-unity.md`. confidence: 1 source, last-confirmed 2026-06-14.
- The article is explicitly based on a fictional persona, so it is product-positioning evidence rather than a real customer case study or performance benchmark. Source: `raw/2026-06-14-rss-unity-blog-how-training-designers-build-interactive-3d-training-unity.md`. confidence: 1 vendor source, last-confirmed 2026-06-14.

### Typed entities
- product: Unity Studio
- workflow: browser-based interactive 3D training
- input: CAD/3D assets
- role: training designer
- role: subject matter expert / SME
- technique: visual scripting
- concept: guided training scenario

### Explicit relationships
- Unity Studio uses existing 3D/CAD assets to reduce the handoff gap between training design and interactive prototype creation.
- Visual scripting complements training workflows by encoding ordered procedures, warnings, consequences, and progression gates without custom code.
- Browser sharing complements SME review by making the same prototype inspectable without specialized installs.

### HoneyDrunk implications
- Treat Unity Studio as a rapid review/prototype surface for training or 3D process walkthroughs, not as proof of production simulation fidelity.
- For any HoneyDrunk training prototype, validate CAD import quality, browser/device performance, interaction complexity, accessibility, LMS/export needs, and whether Unity Editor handoff remains necessary.

### Quality notes
- Vendor-authored fictional-persona source. Useful for product-direction scouting only; no real deployment metrics were promoted.

## 2026-06-15 compile additions: GPU crowd systems and browser VFX texture tools

### Source-backed claims
- Kaley Cho's 80 Level breakdown describes an Unreal/Houdini crowd pipeline that uses Vertex Animation Textures (VAT), Hierarchical Instanced Static Meshes, a CSV/Data Table seat-transform source, material per-instance custom data, and shader-driven animation blending for 6,072 spectators. Source: `raw/2026-06-15-web-80-level-novel-high-performance-framework-for-gpu-driven-crowd-systems.md`. confidence: 1 practitioner/trade source, last-confirmed 2026-06-15.
- The VAT/HISM comparison reports the same stadium moving from 28.37 FPS, 34.15 ms game thread, and 21,369 draw calls with skeletal mesh actors to 57.31 FPS, 0.66 ms game thread, and 276 draw calls with VAT/HISM on an RTX 3070 at 1080p/90% screen percentage. Source: `raw/2026-06-15-web-80-level-novel-high-performance-framework-for-gpu-driven-crowd-systems.md`. confidence: 1 practitioner/trade source with local benchmark, last-confirmed 2026-06-15.
- The source warns that 8-bit VAT position textures introduce visible vertex jitter and that 16-bit floating point raster depth is required for this use case. Source: `raw/2026-06-15-web-80-level-novel-high-performance-framework-for-gpu-driven-crowd-systems.md`. confidence: 1 practitioner/trade source, last-confirmed 2026-06-15.
- A RealtimeVFX community post surfaces VFXParlor, a free browser-based VFX texture site with regular and node-based editors for grayscale/procedural textures and PBR map processing. Source: `raw/2026-06-15-web-realtimevfx-new-free-online-vfx-procedural-textures-with-node-base-edi.md`. confidence: 1 community/forum source, last-confirmed 2026-06-15.

### Typed entities
- person: Yeonju "Kaley" Cho
- DCC/tool: Houdini
- engine: Unreal Engine
- technique: Vertex Animation Textures / VAT
- component: Hierarchical Instanced Static Mesh / HISM
- artifact: CSV seat transform table
- concept: shader-driven animation blending
- tool/site: VFXParlor
- concept: browser-based VFX texture editor
- concept: node-based texture editor

### Explicit relationships
- VAT plus HISM moves crowd deformation and batching work from CPU skeletal systems to GPU shader and instancing pipelines.
- Procedural Houdini seat extraction complements Unreal Data Tables by making stadium geometry the source of seat transforms.
- 16-bit VAT position data supersedes 8-bit VAT data when precision artifacts become visible.
- Browser VFX texture editors complement desktop DCC tools for lightweight grayscale/procedural texture creation, but do not supersede production material validation.

### HoneyDrunk implications
- For stadium/crowd/ambient-agent scenes, prototype VAT/HISM or equivalent GPU instancing before committing to many skeletal actors.
- Record game-thread time, draw calls, GPU time, texture precision, LOD, and per-instance variation when evaluating crowd techniques.
- Keep VFXParlor on the quick-prototype texture-tool list, but validate export formats, licensing, bit depth, offline/privacy posture, and texture quality before production use.

### Quality notes
- 80 Level source is a detailed practitioner breakdown but project/hardware-specific. RealtimeVFX source is community discovery signal and needs tool validation.

## 2026-06-16 compile additions: industrial digital twins as machine information systems

### Source-backed claims
- Unity argues industrial digital twins are shifting from visualization surfaces toward Machine Information Systems that connect live machine signals, MES/enterprise context, structured documentation, spatial 3D context, and maintenance history. Source: `raw/2026-06-16-web-unity-from-digital-twins-to-industrial-ai-building-the-machine-information-system.md`. confidence: 1 vendor source, last-confirmed 2026-06-16.
- The Unity source frames structured documentation, component metadata, and machine context as a foundation for grounded industrial AI, not a separate AI initiative. Source: `raw/2026-06-16-web-unity-from-digital-twins-to-industrial-ai-building-the-machine-information-system.md`. confidence: 1 vendor source, last-confirmed 2026-06-16.
- Unity's second e-book topic positions MCP as a possible integration layer for industrial AI agents that need access to machine state, enterprise context, manufacturer documentation, and historical operational knowledge. Source: `raw/2026-06-16-web-unity-from-digital-twins-to-industrial-ai-building-the-machine-information-system.md`. confidence: 1 vendor source, last-confirmed 2026-06-16.

### Typed entities
- concept: Machine Information System / MIS
- concept: industrial digital twin
- protocol: Model Context Protocol / MCP
- standard: Asset Administration Shell / AAS
- data source: MES
- data source: live machine signals
- product: Unity Industry
- organization: realvirtual.io

### Explicit relationships
- Industrial digital twins are evolving from visualization-only systems into integration layers for operations, documentation, and AI reasoning.
- Grounded industrial AI depends-on structured operational context and authoritative documentation.
- MCP can complement industrial digital twins by exposing machine state and documentation through consistent agent interfaces.

### HoneyDrunk implications
- For industrial/3D workflow scouting, evaluate digital twins by data integration, metadata, lifecycle documentation, and agent grounding, not only scene fidelity.
- Treat MCP in industrial systems as read-only/advisory first until action authority, safety controls, and operator accountability are explicit.

### Quality notes
- Vendor e-book announcement; useful as product-direction signal but not independent proof of deployment outcomes.

## 2026-06-17 compile additions: Houdini GPU fluid and MPM workflow signal

### Source-backed claims
- 80 Level reports Joe Raasch's Houdini R&D with Theory Accelerated Paradigm, a GPU liquid solver plugin from the Axiom pyro-plugin team, using VDBs, points, or particle networks as fluid sources and supporting variable viscosity, surface tension, and whitewater generation. Source: `raw/2026-06-17-web-80-lv-theory-accelerated-s-liquid-solver-tested-with-marvel-s-wolverine.md`. confidence: 1 80 Level/practitioner source, last-confirmed 2026-06-17.
- The source reports Paradigm test renders in Houdini Karma around one minute per frame for most shots and roughly three minutes per frame for the most demanding water-tank sequence, with the artist noting a 24 GB VRAM home-machine limit. Source: `raw/2026-06-17-web-80-lv-theory-accelerated-s-liquid-solver-tested-with-marvel-s-wolverine.md`. confidence: 1 source, last-confirmed 2026-06-17.
- The dismemberment workflow combined Houdini MPM material-point simulation for breakage with MPM Debris Source emitting particles along breaking regions to drive the fluid sim, showing a practical Houdini link between material fracture behavior and fluid emission. Source: `raw/2026-06-17-web-80-lv-theory-accelerated-s-liquid-solver-tested-with-marvel-s-wolverine.md`. confidence: 1 source, last-confirmed 2026-06-17.
- The same source notes SideFX teased Houdini 22 with 3D Gaussian splats as a headline feature and an online keynote planned for 2026-06-22. Source: `raw/2026-06-17-web-80-lv-theory-accelerated-s-liquid-solver-tested-with-marvel-s-wolverine.md`. confidence: 1 secondary news source, last-confirmed 2026-06-17.

### Typed entities
- tool/plugin: Theory Accelerated Paradigm
- tool/plugin: Axiom
- DCC: Houdini
- renderer: Karma
- solver: Houdini MPM solver
- node/tool: MPM Debris Source
- concept: GPU liquid solver
- concept: whitewater generation
- concept: 3D Gaussian splats
- product/version: Houdini 22

### Explicit relationships
- Paradigm uses GPU compute to accelerate liquid simulation inside Houdini.
- MPM breakage can drive fluid emission through debris-source particles.
- VRAM limits constrain how far GPU fluid simulations can scale on workstation hardware.
- Houdini 22's teased Gaussian-splat feature complements broader browser/engine Gaussian-splat watchlist work, but should not be treated as stable workflow guidance before release details.

### HoneyDrunk implications
- For cinematic fluid/VFX experiments, benchmark Paradigm or similar GPU solvers on actual target workstation VRAM before assuming production-scale capacity.
- Track whether Houdini 22 Gaussian splats can bridge scanned/AI-generated 3D assets into technical-art pipelines after SideFX publishes concrete release notes.
- Keep MPM-to-fluid emission as a Houdini R&D pattern for gore, debris, mud, lava, or breakage-driven effects, but validate art direction and render cost locally.

### Quality notes
- 80 Level is secondary/practitioner reporting with useful workflow detail. Render timings and hardware limits are anecdotal and should be reproduced before production planning.

## 2026-06-20 compile additions: Addressables bundle splitting and compression

### Source-backed claims
- GameDev Tool Lab's Unity Addressables guide emphasizes that labels select requested assets, but AssetBundles are the actual downloaded, cached, updated, and loaded units; clean label design alone does not prevent unrelated assets from downloading together. Source: `raw/2026-06-20-web-gamedev-tool-lab-a-practical-guide-to-unity-addressables-bundle-splitt.md`. confidence: 1 practitioner source, last-confirmed 2026-06-20.
- The guide recommends grouping many small files used together, such as VN/adventure scenario text, by chapter/event/language/delivery unit, while splitting large assets with clear addition/update/sales units such as characters, costumes, stages, VFX, and voice packs. Source: `raw/2026-06-20-web-gamedev-tool-lab-a-practical-guide-to-unity-addressables-bundle-splitt.md`. confidence: 1 source, last-confirmed 2026-06-20.
- The same source separates bundle granularity from compression choice: LZMA is easier to recommend when one bundle is effectively one asset and the whole bundle is loaded, while LZ4 should be the default for multi-asset bundles or cases where stable load-time and partial access matter. Source: `raw/2026-06-20-web-gamedev-tool-lab-a-practical-guide-to-unity-addressables-bundle-splitt.md`. confidence: 1 source, last-confirmed 2026-06-20.

### Typed entities
- Unity package/system: Addressables
- artifact: AssetBundle
- setting: Pack Together
- setting: Pack Separately
- setting: Pack Together By Label
- compression: LZ4
- compression: LZMA
- concept: bundle splitting
- concept: download unit
- concept: update unit
- concept: shared dependency bundle

### Explicit relationships
- Addressables labels depend-on AssetBundle layout to determine real download/update behavior.
- Pack Together By Label depends-on disciplined label responsibility; mixed management/search/event/runtime labels can create unintended bundle layouts.
- LZ4 complements grouped multi-asset bundles because chunked access reduces whole-stream decompression risk.
- LZMA complements one-asset bundles when download size is the binding constraint and full-bundle reads are expected.

### HoneyDrunk implications
- For Unity prototypes with downloadable content, design labels and bundles together; document whether each label may affect bundle layout.
- Measure download size, load time, memory, file count, dependency duplication, and cache behavior on real devices before locking Addressables policy.
- For character/content-heavy games, split by future addition/update unit early so post-release content does not force large bundle churn.

### Quality notes
- Practitioner guidance; decision-useful as a checklist, but final settings require profiling with HoneyDrunk assets and target devices.

## 2026-06-21 compile additions: 2D sprite volume through normal maps

### Source-backed claims
- 80 Level's Astral Hearts tutorial source shows a Unity 2D lighting workflow where normal maps can give flat sprites a stronger sense of volume under scene lighting. Source: `raw/2026-06-21-web-80-level-learn-how-to-add-sense-of-volume-to-your-2d-sprites-in-unity.md`. confidence: 1 trade/practitioner source, last-confirmed 2026-06-21.

### Typed entities
- engine: Unity
- technique: 2D sprite normal maps
- concept: 2D lighting
- project: Hellcrown
- source/community: Astral Hearts

### Explicit relationships
- Normal maps complement 2D sprite art by letting lighting imply volume without replacing sprites with 3D meshes.
- Sprite normal workflows depend-on art direction, light setup, texture authoring quality, and runtime/mobile performance.

### HoneyDrunk implications
- For stylized 2D prototypes, test normal-mapped sprites early if lighting mood is central; validate on target devices before committing the art pipeline.

### Quality notes
- 80 Level is a trade source surfacing a tutorial. Use as practical technique lead, not as performance evidence.

## 2026-06-23 compile additions: Unity Ads and D28 ROAS optimization

### Source-backed claims
- Unity's Playrix/Township case study says Playrix used Unity Ads, Unity Vector, and D28 IAP ROAS optimization to scale Township campaigns, with Google Play/Android called out as a strong growth area. Source: `raw/2026-06-23-rss-unity-blog-how-playrix-is-growing-township-with-unity-ads-d28-iap-roas.md`; page: [[gamedev-production-and-community-signals]]. confidence: 1 Unity vendor case study, last-confirmed 2026-06-23.
- The case study frames D28 optimization as useful when longer-term revenue/retention makes higher early CPI acceptable versus D7-only optimization. Source: `raw/2026-06-23-rss-unity-blog-how-playrix-is-growing-township-with-unity-ads-d28-iap-roas.md`. confidence: 1 source, last-confirmed 2026-06-23.

### Typed entities
- product: Unity Ads
- product: Unity Vector
- optimizer: D28 IAP ROAS
- game: Township
- company: Playrix
- platform: Google Play
- metric: CPI
- metric: D7 ROAS
- metric: D28 ROAS

### Explicit relationships
- Unity monetization/user-acquisition tooling complements engine/runtime technical patterns when live-ops games need acquisition and revenue optimization.
- D28 ROAS optimization depends-on reliable long-term cohort measurement and does not supersede creative, platform, or budget constraints.

### HoneyDrunk implications
- If HoneyDrunk evaluates mobile UA, keep D7 and D28 cohort metrics separate and require payback-window assumptions before choosing campaign optimization targets.

### Quality notes
- Vendor case study. Useful for UA vocabulary and measurement questions, not enough to predict local campaign performance.

## 2026-06-29 compile additions: D7 and D28 IAP ROAS together

### Source-backed claims
- Unity's D7/D28 source argues that D7 and D28 IAP ROAS campaigns are complementary rather than mutually exclusive: D7 captures fast early revenue signals while D28 captures longer monetization curves. Source: `raw/2026-06-29-rss-unity-blog-d7-or-d28-iap-roas-campaigns-the-answer-is-both.md`. confidence: 1 Unity vendor source, last-confirmed 2026-06-29.
- Unity reports internal analysis that only 38% of D28 in-app-purchase converters spend in the first week, so D7-only optimization can miss many high-value late spenders. Source: `raw/2026-06-29-rss-unity-blog-d7-or-d28-iap-roas-campaigns-the-answer-is-both.md`. confidence: 1 vendor internal-data claim, last-confirmed 2026-06-29.
- Unity Vector is positioned as using attributed and unattributed cross-game/cohort behavior to optimize both early and later ROAS windows without the campaigns bidding against each other. Source: `raw/2026-06-29-rss-unity-blog-d7-or-d28-iap-roas-campaigns-the-answer-is-both.md`. confidence: 1 vendor source, last-confirmed 2026-06-29.

### Typed entities
- product: Unity Ads
- product: Unity Vector
- optimizer: D7 IAP ROAS
- optimizer: D28 IAP ROAS
- metric: LTV
- metric: ROAS
- concept: late monetization cohort

### Explicit relationships
- D7 and D28 campaign windows complement each other when early converters and late high-value spenders are distinct cohorts.
- D28 optimization depends-on enough retention and long-window attribution data to learn effectively.
- Vendor UA optimizers depend-on product economics and measurement quality; they do not supersede local cohort analysis.

### HoneyDrunk implications
- If HoneyDrunk evaluates mobile UA, collect D1/D7/D28 retention, spend, payback, and creative-level metrics before choosing optimizer windows.
- Treat Unity's 38% figure as a vendor benchmark, not a forecast for HoneyDrunk titles.

### Quality notes
- Vendor marketing and internal-data source. Useful for measurement vocabulary and campaign design questions, not for budget commitments.

## 2026-07-04 compile additions: Unity XR hands-first tooling and Android XR glasses

### Source-backed claims
- Unity XR Hand Capture records live joint data from XRHandSubsystem on device and imports it into the Editor as reusable `XRHandShape` assets for static gesture components or custom detection logic. Source: `raw/2026-07-04-web-hand-tracking-in-unity-xr-hand-capture-simulation.md`. confidence: 1 Unity source, last-confirmed 2026-07-04.
- Hands Simulation in XR Interaction Simulator adds editor-side hand-tracking development, including built-in and custom gestures, reducing headset-dependent iteration for hands-first interactions. Source: `raw/2026-07-04-web-hand-tracking-in-unity-xr-hand-capture-simulation.md`. confidence: 1 source, last-confirmed 2026-07-04.
- Unity announced support for XREAL AURA wired XR glasses in the Android XR ecosystem, marking Unity's first XR glasses support and requiring design attention to hands-first input, puck trackpad input, optical see-through display, smaller field of view, and no eye tracking. Source: `raw/2026-07-04-web-unity-adds-xr-glasses-support-for-android.md`. confidence: 1 Unity source, last-confirmed 2026-07-04.
- Unity's Android XR updates include Spatial Entities, single APK deployment across Galaxy XR and XREAL AURA, SpaceWarp UI improvements for uGUI/TextMeshPro, dimming control, puck trackpad input, and XR Hand Capture. Source: `raw/2026-07-04-web-unity-adds-xr-glasses-support-for-android.md`. confidence: 1 source, last-confirmed 2026-07-04.

### Typed entities
- package: Unity XR Hands
- package: XR Interaction Toolkit / XRI
- feature: XR Hand Capture
- feature: Hands Simulation
- class/data: `XRHandSubsystem`
- asset: `XRHandShape`
- device: XREAL AURA
- platform: Android XR
- feature: Spatial Entities
- feature: Application SpaceWarp
- input: puck trackpad

### Explicit relationships
- XR Hand Capture uses real device joint data to supersede purely manual finger-shape approximation for custom gestures.
- Hands Simulation complements on-device headset testing by moving earlier hand-interaction iteration into the Unity Editor.
- XREAL AURA support depends-on Android XR/OpenXR/Vulkan workflows but has device-specific UI, input, field-of-view, and tracking constraints.
- Single APK deployment complements multi-device Android XR support by reducing build-management overhead when feature detection is handled gracefully.

### HoneyDrunk implications
- For hands-first XR prototypes, capture gestures from real users/devices early and keep tolerance tuning as a design loop, not just engineering cleanup.
- Test Unity Android XR content separately on glasses and headset form factors; interaction, UI placement, FOV, dimming, and no-eye-tracking assumptions can change the design.

### Quality notes
- Unity sources are vendor-authored and useful for platform/tooling scouting. Device availability, package versions, performance, and interaction quality need local target-device validation.

## 2026-07-05 compile additions: Unity June 2026 release breadth and community VFX tooling

### Source-backed claims
- Unity's June 2026 roundup lists many games launched or showcased as Made with Unity across action, cozy, roguelike, simulation, strategy, survival, and other categories, reinforcing Unity's continued breadth across indie and commercial release surfaces. Source: `raw/2026-07-05-rss-unity-blog-games-made-with-unity-june-2026-in-review.md`; page: [[gamedev-production-and-community-signals]]. confidence: 1 Unity vendor/community roundup source, last-confirmed 2026-07-05.
- The RealtimeVFX procedural-node-editor source is a low-detail material/VFX tooling signal: node-based browser or online tools are being used for PBR material generation and VFX image creation, but the source does not provide enough detail for pipeline adoption. Source: `raw/2026-07-05-rss-realtimevfx-check-my-new-material-made-we-my-own-procedural-node-edito.md`; page: [[technical-art-community-and-talent-signals]]. confidence: 1 low-detail forum source, last-confirmed 2026-07-05.

### Typed entities
- engine: Unity
- event: Day of the Devs Summer Game Fest 2026
- event: Wholesome Direct 2026
- game: 33 Immortals
- game: Zenless Zone Zero
- concept: procedural node editor
- concept: PBR material
- community: RealtimeVFX

### Explicit relationships
- Unity release breadth complements engine scouting but does not supersede target-platform profiling, team familiarity, or content-pipeline fit.
- Node-based material tools complement VFX prototyping, but production use depends-on export quality, licensing, versioning, and integration with engine material conventions.

### HoneyDrunk implications
- When evaluating Unity for a prototype, compare genre/runtime needs against shipped comparable titles, but require local performance and tooling proof.
- For material/VFX prototyping, preserve node-editor candidates as watchlist items until export and licensing checks are complete.

### Quality notes
- Unity is vendor-authored; RealtimeVFX is a low-detail community thread. Both are scouting signals.

## 2026-07-07 compile additions: Unity mesh optimization and solo simulation production

### Source-backed claims
- The Unity mesh optimization source recommends reducing unnecessary geometry, using LODs, modular static meshes, GPU Instancing, SRP Batcher, Static Batching, and rendered vertex density rather than raw polygon count as the primary optimization lens for mobile scenes. Source: `raw/2026-07-07-web-unity-mesh-optimization-guide-reduce-vertex-count-remove-redundant-ver.md`. confidence: 1 practitioner/DEV source, last-confirmed 2026-07-07.
- The source proposes a practical rendered-vertex-density warning threshold of more than 1,000 rendered vertices per 10,000 pixels and calls out mobile-friendly vertex-to-triangle and triangle-size heuristics. Source: `raw/2026-07-07-web-unity-mesh-optimization-guide-reduce-vertex-count-remove-redundant-ver.md`. confidence: 1 source, last-confirmed 2026-07-07.
- The same source says unused vertex attributes and unnecessary Read/Write mesh copies can waste memory, and recommends Unity's Optimize Mesh Data plus disabling Read/Write when runtime CPU access is not needed. Source: `raw/2026-07-07-web-unity-mesh-optimization-guide-reduce-vertex-count-remove-redundant-ver.md`. confidence: 1 source, last-confirmed 2026-07-07.
- 80 Level's `TCG Card Shop Simulator` interview says the solo developer used Unity and Asset Store tools such as I2 Localization and A* Pathfinding Pro, prioritized the shop/restocking, card pack, collection, and customer loops, and treated profiling/culling/rendering reduction as ongoing performance work. Source: `raw/2026-07-07-web-solo-developer-on-creating-a-simulation-game-about-a-local-game-store.md`; page: [[gamedev-production-and-community-signals]]. confidence: 1 trade/interview source, last-confirmed 2026-07-07.

### Typed entities
- engine: Unity
- feature/control: Optimize Mesh Data
- setting: Read/Write Enabled
- technique: rendered vertex density
- technique: LOD pipeline
- technique: GPU Instancing
- technique: SRP Batcher
- game: TCG Card Shop Simulator
- package/tool: I2 Localization
- package/tool: A* Pathfinding Pro

### Explicit relationships
- Mesh optimization depends-on visible screen contribution, shader attribute needs, CPU mesh access, and batching behavior rather than polygon count alone.
- Optimize Mesh Data can remove unused attributes, but depends-on build-time knowledge of all materials/shaders that may be assigned at runtime.
- Asset Store tools complement solo development when buying commodity localization/pathfinding systems preserves time for core game loops.
- Simulation-game performance depends-on profiling live scale: items, decorations, customers, workers, cards, loading, and rendering can grow together.

### HoneyDrunk implications
- For Unity mobile or dense-scene prototypes, add rendered-vertex-density, Read/Write, unused-attribute, and LOD checks to performance review.
- If runtime material swaps are part of a prototype, verify Optimize Mesh Data does not strip attributes required later.
- Prefer proven Asset Store or package solutions for commodity systems in solo/small-team prototypes, but review license, maintenance, and platform support.

### Quality notes
- DEV/community optimization guidance is useful but should be validated on target devices. 80 Level is trade/interview evidence and not a generalized production forecast.

## 2026-07-08 compile additions: genre-aware Unity mobile profiling and Houdini UV test textures

### Source-backed claims
- The DEV Unity optimization source argues mobile Unity optimization should start from genre-specific bottlenecks rather than a generic checklist: crowd/swarm games are animation and draw-call bound, match/puzzle games are often overdraw/UI/effect bound, and physics puzzles are timestep/collider bound. Source: `raw/2026-07-08-rss-dev-to-unity-choosing-a-genre-specific-optimization-strategy-for-unity.md`. confidence: 1 practitioner/DEV source, last-confirmed 2026-07-08.
- For crowd/swarm games, the source recommends GPU instancing plus baked animation/animation texture approaches and distance-based animation update LOD before ordinary pooling/GC cleanup. Source: `raw/2026-07-08-rss-dev-to-unity-choosing-a-genre-specific-optimization-strategy-for-unity.md`. confidence: 1 source, last-confirmed 2026-07-08.
- For match/puzzle games, the source recommends capping/pooling match effects, consolidating Canvas layers, disabling raycast targets on visual-only UI, and testing worst-case cascades rather than average frames. Source: `raw/2026-07-08-rss-dev-to-unity-choosing-a-genre-specific-optimization-strategy-for-unity.md`. confidence: 1 source, last-confirmed 2026-07-08.
- For physics-heavy games, the source recommends testing fixed timestep, collider simplification, and `Physics.autoSyncTransforms` behavior against the maximum active rigidbody state rather than a settled scene. Source: `raw/2026-07-08-rss-dev-to-unity-choosing-a-genre-specific-optimization-strategy-for-unity.md`. confidence: 1 source, last-confirmed 2026-07-08.
- 80 Level reports SideFX Labs' UV Grid Texture COP for Houdini Copernicus can generate customizable procedural test textures for UV layout, orientation, texel density, distortion, seams, and island distribution, previewable through UV Visualize SOP. Source: `raw/2026-07-08-rss-80-level-new-copernicus-node-for-testing-uv-layouts-on-3d-models.md`; page: [[technical-art-community-and-talent-signals]]. confidence: 1 trade/tooling source, last-confirmed 2026-07-08.

### Typed entities
- engine: Unity
- platform: Unity mobile
- technique: GPU instancing
- technique: animation texture baking
- API: `Graphics.DrawMeshInstanced`
- API: `Graphics.RenderMeshIndirect`
- setting: `Time.fixedDeltaTime`
- setting: `Physics.autoSyncTransforms`
- tool: Houdini Copernicus
- toolkit: SideFX Labs
- node: UV Grid Texture COP
- tool: UV Visualize SOP

### Explicit relationships
- Genre-specific profiling supersedes generic optimization order when a game has a predictable worst-case frame.
- Crowd games depend-on instancing and animation cost controls as population count grows.
- Puzzle games depend-on overdraw/effect discipline when cascades and UI layers stack.
- Physics games depend-on timestep and collider budgets when active rigidbodies peak.
- UV test textures complement texture and mesh QA by making distortion, orientation, texel density, and seams visible before content integration.

### HoneyDrunk implications
- For Unity prototypes, define the genre's worst realistic frame and build a profiler scenario for it before optimizing average play.
- Add genre-specific profiling commands or debug setup to prototype repos so agents and humans can reproduce the actual performance stress case.
- For technical-art asset review, use UV-grid/test-texture passes before committing production materials to a model.

### Quality notes
- DEV source is practitioner guidance and should be validated on target devices. SideFX Labs signal is useful tooling discovery; verify Houdini version and node availability before relying on it.

## 2026-08-12 compile additions: Unity Copilot workflow and generated material sync

### Source-backed claims
- Unity's Copilot guidance recommends structuring work around context-window limits: keep a main chat for orchestration, use focused background agents for coding and validation, and iterate after review rather than accepting generated changes blindly. Source: `raw/2026-08-12-rss-unity-blog-5-tips-for-using-github-copilot-with-unity.md`; page: [[ai-assisted-software-practice]]. confidence: 1 Unity-authored source, last-confirmed 2026-08-12.
- The same Unity source recommends project setup through `.github` custom instructions, agents, and skills that include Unity version, render pipeline, architecture patterns, shaders, UI Toolkit, and game-system context. Source: `raw/2026-08-12-rss-unity-blog-5-tips-for-using-github-copilot-with-unity.md`; page: [[ai-agent-harnesses]]. confidence: 1 source, last-confirmed 2026-08-12.
- Unity recommends using `/plan` before implementation, treating AI-generated code like a PR, using explain/review loops, and using AI as a tutor for unfamiliar Unity concepts such as Shader Graph. Source: `raw/2026-08-12-rss-unity-blog-5-tips-for-using-github-copilot-with-unity.md`. confidence: 1 source, last-confirmed 2026-08-12.
- A Tech-Artists.org discovery post reports ComfyUI-MaterialSync can send generated PBR texture maps to Unreal Engine, Blender, and Maya; Unity is not listed in the captured feature set, so it is adjacent DCC/pipeline scouting rather than direct Unity support. Source: `raw/2026-08-12-rss-tech-artists-org-comfyui-materialsync-for-blender-maya-and-unrealengin.md`; page: [[technical-art-community-and-talent-signals]]. confidence: 1 low-detail community source, last-confirmed 2026-08-12.

### Typed entities
- engine: Unity
- tool: GitHub Copilot
- artifact: `.github` custom instructions
- workflow command: `/plan`
- Unity domain: render pipeline
- Unity domain: Shader Graph
- Unity domain: UI Toolkit
- agent role: coding agent
- agent role: validation agent
- project: ComfyUI-MaterialSync
- engine: Unreal Engine
- application: Blender
- application: Maya

### Explicit relationships
- Unity agent workflows depend-on engine/version/render-pipeline context because generated code often needs project-specific assumptions.
- Planning and review loops complement background agents by preserving intent and catching Unity-specific regressions before merge.
- Domain-specific skills can complement broad project instructions when shader, UI Toolkit, or gameplay-system detail would otherwise overload the context window.
- DCC material-sync tools can complement Unity asset pipelines indirectly, but direct engine support should not be inferred without primary evidence.

### HoneyDrunk implications
- For Unity repos, keep concise project instructions with Unity version, render pipeline, packages, architecture, validation commands, and scene/test entry points.
- Use separate implementation and validation agents only when the review target and playable/profiling evidence are explicit.
- Do not route Unity material workflows through ComfyUI-MaterialSync until a primary repository confirms Unity support or a DCC-to-Unity bridge is tested.

### Quality notes
- Unity source is vendor-authored but directly relevant to Unity workflow setup. MaterialSync remains low-detail scouting.

## 2026-08-13 compile additions: Grabbit 2 editor physics and stylized environment references

### Source-backed claims
- Grabbit 2 is described as a Unity 6 editor plugin that runs a physics simulation in edit mode for level design and set dressing without requiring pre-existing colliders or Rigidbodies on selected objects. Source: `raw/2026-08-13-web-how-grabbit-2-simulates-physics-inside-the-unity-editor.md`. confidence: 1 80 Level interview/source, last-confirmed 2026-08-13.
- The source says Grabbit 2 isolates editor-time simulation by manually stepping Unity physics, disabling/restoring other Rigidbodies and project physics settings, using spatial caches to limit nearby objects, pooling temporary colliders, and recovering interrupted sessions. Source: `raw/2026-08-13-web-how-grabbit-2-simulates-physics-inside-the-unity-editor.md`. confidence: 1 source, last-confirmed 2026-08-13.
- Grabbit 2 uses automatic convex decomposition with Balance, Precision, and Performance collider strategies, can bake generated convex colliders for runtime, and exposes five editor modes: Select, Create, Place, Arrange, and Scatter. Source: `raw/2026-08-13-web-how-grabbit-2-simulates-physics-inside-the-unity-editor.md`. confidence: 1 source, last-confirmed 2026-08-13.
- The 80 Level stylized environment source reinforces a cross-engine environment workflow: concept translation, modular pieces, organized naming, trimsheets, painterly textures, foreground/midground/background composition, and reusable foliage/material assets. Source: `raw/2026-08-13-web-breakdown-turning-a-2d-concept-into-a-detailed-stylized-3d-scene.md`; page: [[technical-art-community-and-talent-signals]]. confidence: 1 trade/interview source, last-confirmed 2026-08-13.

### Typed entities
- engine: Unity 6
- plugin/tool: Grabbit 2
- prior tool: Grabbit 1
- concept: editor-time physics simulation
- technique: convex decomposition
- mode: Select
- mode: Create
- mode: Place
- mode: Arrange
- mode: Scatter
- protocol/integration: Model Context Protocol
- engine/reference: Unreal Engine
- artifact: trimsheet

### Explicit relationships
- Editor-time physics set dressing depends-on simulation isolation, non-destructive state restore, undo support, collider generation, and spatial performance controls.
- Convex decomposition complements Unity physics constraints by approximating concave meshes with multiple convex pieces.
- Baked generated colliders can supersede temporary editor-only colliders when runtime collision is needed.
- Optional MCP hooks complement Unity editor tools by letting an assistant call real placement/scatter operations instead of guessing transforms.

### HoneyDrunk implications
- If HoneyDrunk builds Unity set-dressing tools, use Grabbit 2 as a reference for recovery, undo, spatial caching, collider strategies, and scene-toolbar workflow expectations.
- Treat MCP-enabled editor operations as mutating project tools: require opt-in, editor-only scope, clear previews/undo, and logged commands before agent use.
- For stylized scenes, define modularity, trimsheets, naming, and reuse rules early so generated or hand-authored assets remain maintainable.

### Quality notes
- 80 Level/interview evidence is useful for product/workflow scouting. Validate plugin license, Unity version support, performance, generated collider quality, and MCP behavior before adoption.

## 2026-08-14 compile additions: Unity 3D-as-2D sample

### Source-backed claims
- Unity's Bunny Blitz sample demonstrates Unity 6.3+ 3D-as-2D workflows where projects using the URP 2D Renderer can render and sort compatible 3D elements alongside sprites, receive 2D lighting, and use 2D masks. Source: `raw/2026-08-14-web-unity-blog-the-3d-as-2d-sample-project-bunny-blitz-is-available-now.md`. confidence: 1 Unity source, last-confirmed 2026-08-14.
- The sample uses Sorting Group, perspective camera depth, Z-axis positioning, custom 2D Renderer injection for out-of-focus blur, Shader Graph sprite-based shaders with 3D-as-2D compatibility, 2D Lights, Tilemaps, Sprite Shapes, VFX Graph, MatCap materials, and 2D physics gameplay. Source: `raw/2026-08-14-web-unity-blog-the-3d-as-2d-sample-project-bunny-blitz-is-available-now.md`. confidence: 1 source, last-confirmed 2026-08-14.

### Typed entities
- engine: Unity 6.3+
- sample project: Bunny Blitz
- renderer: URP 2D Renderer
- workflow: 3D-as-2D
- component: Sorting Group
- tool: Shader Graph
- tool: VFX Graph
- feature: 2D Lights
- feature: Tilemaps
- feature: Sprite Shapes
- feature: 2D physics

### Explicit relationships
- 3D-as-2D workflows complement sprite-based games by adding 3D characters/props while preserving 2D sorting, lighting, masks, and physics.
- Perspective camera depth and Z-positioning can supersede flat sprite layering when a 2D game needs stronger environmental depth.
- Shader compatibility depends-on 3D-as-2D support in the material/shader path, not just placing a 3D object in a 2D scene.

### HoneyDrunk implications
- For 2D Unity prototypes with high animation or camera-depth needs, evaluate Bunny Blitz before building custom sprite/3D sorting rules.
- If using 3D-as-2D, document render pipeline, shader compatibility, sorting layers, physics boundary, and mask/lighting expectations for agents and artists.

### Quality notes
- Unity source is authoritative for sample availability and workflow direction. Validate package/Unity version, performance, platform targets, and asset license before production use.

## 2026-08-24 compile additions: Unity CLI, Pipeline, and Burst/Jobs boundaries

### Source-backed claims
- Unity's CLI source says the standalone `unity` binary can install/manage editors, modules, projects, and auth from the terminal, with structured JSON/TSV output, clear exit codes, unattended install flags, service-account auth, and `unity doctor` diagnostics for automation and CI. Source: `raw/2026-08-24-rss-unity-blog-meet-the-unity-cli-manage-unity-from-your-terminal.md`. confidence: 1 Unity source, last-confirmed 2026-08-24.
- The experimental `com.unity.pipeline` package lets the CLI drive a running Unity Editor or development Player over a local API, discover static methods marked with `[CliCommand]`, and run `unity command eval` C# code inside the live Editor/Player behind a security token. Source: `raw/2026-08-24-rss-unity-blog-meet-the-unity-cli-manage-unity-from-your-terminal.md`; page: [[ai-assisted-game-development-pipelines]]. confidence: 1 Unity source, last-confirmed 2026-08-24.
- Unity frames the CLI/Pipeline/eval combination as an execution surface for AI agents: observe a project, act through registered commands or live C# eval, enter Play mode, inspect logs/runtime state, and verify changes without copy-pasted console output. Source: `raw/2026-08-24-rss-unity-blog-meet-the-unity-cli-manage-unity-from-your-terminal.md`. confidence: 1 vendor source, last-confirmed 2026-08-24.
- The Unity Burst/Jobs source argues Jobs and Burst are useful only when CPU computation is a real bottleneck, work can be isolated over many independent value-type elements, Unity API access stays outside the job kernel, data-copy costs are measured, and completion can be delayed or chained rather than waited on immediately. Source: `raw/2026-08-24-rss-dev-to-unity-where-unity-burst-and-jobs-actually-help-a-practical-guid.md`. confidence: 1 practitioner source, last-confirmed 2026-08-24.
- The same Burst/Jobs source recommends persistent NativeContainer ownership, fixed-index outputs, one-frame or request-ID invalidation for stale results, dependent reductions for deterministic ordering, explicit batch-size measurement, and whole-frame profiling that includes collection, scheduling, `Complete()` wait, and result application. Source: `raw/2026-08-24-rss-dev-to-unity-where-unity-burst-and-jobs-actually-help-a-practical-guid.md`. confidence: 1 source, last-confirmed 2026-08-24.

### Typed entities
- CLI: Unity CLI / `unity`
- package: `com.unity.pipeline`
- API attribute: `[CliCommand]`
- command: `unity command eval`
- engine/runtime: Unity Editor
- runtime: development Player
- compiler: Unity Burst
- API: C# Job System
- API: `IJobFor`
- data type: `NativeContainer`
- pattern: one-frame latency invalidation

### Explicit relationships
- Unity CLI uses structured output and exit codes to make Unity agent-operable from terminal and CI surfaces.
- Pipeline commands and eval complement MCP-style tools by exposing project-specific Unity operations and live engine state.
- Eval access depends-on security tokens, local/dev-only scope, and command logging because it can execute arbitrary project C#.
- Burst and Jobs complement GameObject workflows only when data boundaries, synchronization, ownership, and latency tolerance are designed explicitly.
- Immediate `Complete()` calls can contradict the intended overlap benefits of scheduled jobs.

### HoneyDrunk implications
- For Unity repos, define agent-callable commands for safe project inspection, tests, profiling, and Play-mode checks before allowing general eval.
- Treat `unity command eval` as a powerful dev-only capability requiring token custody, logging, and no production Player exposure.
- Add Burst/Jobs adoption gates to performance reviews: profiler evidence, value-type data boundary, delayed completion, deterministic result handling, disposal/resize safety, and target-hardware measurement.

### Quality notes
- Unity CLI/Pipeline source is vendor-authored and partly experimental; validate CLI channel, package version, security token behavior, and local Windows ergonomics. Burst/Jobs source is practitioner guidance and should be checked against compiling samples and target device profiles.

## 2026-08-26 compile additions: VR live ops, UGC constraints, and massive-object rendering

### Source-backed claims
- Unity's Gorilla Tag case study says Another Axiom ships maps, cosmetics, and modes on a two-week cadence across supported VR platforms, with performance, comfort, uptime, and game-breaking bug avoidance as primary live-ops constraints. Source: `raw/2026-08-26-rss-unity-blog-keeping-a-vr-giant-fresh-gorilla-tag-s-two-week-live-ops-ca.md`; page: [[gamedev-production-and-community-signals]]. confidence: 1 Unity/vendor interview source, last-confirmed 2026-08-26.
- The Gorilla Tag source says the team constrains UGC/custom maps with polygon caps, active-object limits, performance-impact constraints, and component whitelisting, expanding the allowed pool as internal tools stabilize. Source: `raw/2026-08-26-rss-unity-blog-keeping-a-vr-giant-fresh-gorilla-tag-s-two-week-live-ops-ca.md`. confidence: 1 source, last-confirmed 2026-08-26.
- The same source says URP plus one uber shader with variants reduced draw calls/non-batchable objects, Addressables helped split the APK/OBB asset footprint on Quest, and Unity Build Automation made consistent headset testing across branches practical. Source: `raw/2026-08-26-rss-unity-blog-keeping-a-vr-giant-fresh-gorilla-tag-s-two-week-live-ops-ca.md`. confidence: 1 source, last-confirmed 2026-08-26.
- Unity's Mega Cat Studios rendering source recommends profiling CPU versus GPU bottlenecks before optimizing and treats draw-call reduction as central when object counts explode. Source: `raw/2026-08-26-rss-unity-blog-rendering-at-scale-efficient-strategies-for-massive-object-.md`. confidence: 1 Unity/vendor-authored practitioner source, last-confirmed 2026-08-26.
- The rendering source describes static batching, GPU instancing, vertex animation textures, occlusion culling, centralized update loops, cached references, texture duplication audits, and latest-LTS upgrades as practical levers, with URP generally preferred over HDRP for mobile and untethered devices unless high-fidelity requirements justify HDRP. Source: `raw/2026-08-26-rss-unity-blog-rendering-at-scale-efficient-strategies-for-massive-object-.md`; page: [[technical-art-community-and-talent-signals]]. confidence: 1 source, last-confirmed 2026-08-26.
- The RealtimeVFX AOE breakdown describes a UE5 Niagara workflow where component-type effect systems share user parameters such as color, scale, duration, and component-specific controls, then assemble full AOE/projectile variants through data tables rather than one-off effect authoring. Source: `raw/2026-08-26-rss-realtimevfx-modular-approach-to-aoe-vfx-breakdown.md`; page: [[technical-art-community-and-talent-signals]]. confidence: 1 community/practitioner source, last-confirmed 2026-08-26.

### Typed entities
- game: Gorilla Tag
- studio: Another Axiom
- engine: Unity
- render pipeline: Universal Render Pipeline / URP
- render pipeline: High Definition Render Pipeline / HDRP
- platform: Meta Quest 2
- system: Addressables
- service: Unity Build Automation
- artifact: Opaque Binary Blob / OBB
- technique: static batching
- technique: GPU instancing
- technique: vertex animation textures / VAT
- technique: occlusion culling
- engine: Unreal Engine 5 / UE5
- tool/system: Niagara
- artifact: data table

### Explicit relationships
- Multiplatform VR live ops depends-on on-device QA, stable frame rate, comfort checks, branch discipline, build automation, and fast stabilization windows.
- UGC safety/performance depends-on asset budgets, active-object limits, component whitelists, and gradual expansion of allowed tools.
- URP and shader/material consolidation complement draw-call reduction for mobile/untethered targets.
- Static batching, GPU instancing, and VAT solve different CPU/GPU/animation bottlenecks and can contradict the real bottleneck if applied without profiling.
- Modular VFX systems use data tables and shared parameters to scale content variation without creating bespoke systems for every effect.

### HoneyDrunk implications
- For VR or live-service prototypes, define a representative headset target, frame-rate target, UGC budget, release branch cadence, and stabilization period before increasing content frequency.
- For dense Unity scenes, require CPU/GPU profiler captures before choosing batching, instancing, VAT, culling, Jobs/Burst, or asset-reduction work.
- Treat OBB/Addressables packaging and catalog growth as production constraints, not late cleanup, when cosmetics or downloadable content are central.
- For combat VFX, evaluate a modular data-table-driven library early if many projectiles/AOEs/buffs/debuffs need fast variation.

### Quality notes
- Unity sources are vendor/interview evidence but concrete and production-shaped. RealtimeVFX is community practitioner evidence and should be validated in the target engine/pipeline before standardization.

## 2026-09-04 compile additions: mixed-reality medical training and Unity Industry data layer

### Source-backed claims
- Unity's Project Ember article describes a mixed-reality burn-care training platform from Buckinghamshire Healthcare NHS Trust that overlays realistic digital burns onto physical mannequins, allowing instructors to vary burn severity, size, location, cause, age, and skin tone without manufacturing new prosthetics. Source: `raw/2026-09-04-rss-unity-blog-how-project-ember-is-transforming-burn-care-training-throug.md`. confidence: 1 Unity/vendor case-study source, last-confirmed 2026-09-04.
- Project Ember includes a dynamic skin-tone engine intended to improve equitable clinical training by representing burn presentation across a broader range of patient skin tones. Source: `raw/2026-09-04-rss-unity-blog-how-project-ember-is-transforming-burn-care-training-throug.md`. confidence: 1 source, last-confirmed 2026-09-04.
- Unity's August 2026 Immersive Edge wrap-up says Unity Studio supports real-time browser collaboration with up to 12 simultaneous editors per draft, named cursors, participant cameras, selection outlines, and follow mode. Source: `raw/2026-09-04-rss-unity-blog-the-immersive-edge-august-2026-industry-content-wrap-up.md`. confidence: 1 Unity vendor source, last-confirmed 2026-09-04.
- The same wrap-up describes Unity's industrial 3D data layer as Asset Manager, Asset Transformer, and Pipeline Automation, with Asset Transformer supporting 70-plus formats and governance through org/project RBAC plus Pipeline Automation SOC 2 Type 1 coverage. Source: `raw/2026-09-04-rss-unity-blog-the-immersive-edge-august-2026-industry-content-wrap-up.md`. confidence: 1 source, last-confirmed 2026-09-04.
- Unity's wrap-up describes Ditmara as an open engine-agnostic digital-twin reference architecture with six layers and 43 components, spanning sensors/protocols, ingestion, processing, services, cloud infrastructure, MBSE integration, and a bidirectional closed loop. Source: `raw/2026-09-04-rss-unity-blog-the-immersive-edge-august-2026-industry-content-wrap-up.md`. confidence: 1 source, last-confirmed 2026-09-04.

### Typed entities
- project: Project Ember
- organization: Buckinghamshire Healthcare NHS Trust
- domain: mixed-reality medical training
- feature: dynamic skin-tone engine
- product: Unity Studio
- product: Unity Asset Manager
- product: Unity Asset Transformer
- product: Unity Pipeline Automation
- architecture: Ditmara
- concept: digital twin
- standard/reference: ISO 23247
- organization: Digital Twin Consortium

### Explicit relationships
- Mixed-reality training uses Unity real-time alignment to connect physical mannequins with digital injury states.
- Dynamic scenario generation supersedes fixed prosthetic-only training when educators need many patient/injury variations.
- Unity Studio collaboration complements 3D design review by making feedback state visible inside the browser draft.
- Unity's industrial data layer depends-on asset conversion, versioned asset management, orchestration, RBAC, and governance before immersive apps scale.
- Ditmara complements digital-twin planning by naming architecture layers and closed-loop feedback paths before implementation.

### HoneyDrunk implications
- For training/simulation prototypes, model scenario variability and representational coverage early instead of treating content diversity as later asset work.
- Use Unity Studio collaboration as a low-code review candidate, but validate export/handoff, permissions, browser performance, and asset fidelity with HoneyDrunk content.
- If HoneyDrunk explores industrial/digital-twin work, start from a reference architecture and data-governance checklist before selecting rendering or XR presentation tools.

### Quality notes
- Unity sources are vendor/case-study evidence. Medical-training claims require clinical validation before any patient-care or education outcome assumptions.
## 2026-09-08 compile additions: XR, shaders, and real-time VFX learning paths

### Source-backed claims
- A Tech-Artists.Org CGHOW thread is collecting free Unreal Engine 5 Niagara tutorials covering system architecture, custom modules, scratch pads, shader/material tricks, dynamic parameters, Blueprint control, ribbon UV tiling, and performance-oriented real-time VFX workflows. Source: `raw/2026-09-08-rss-tech-artists-org-realtimevfx-in-unreal-engine-5-niagara-tutorials-brea.md`; page: [[technical-art-community-and-talent-signals]]. confidence: 1 community/practitioner source, last-confirmed 2026-09-08.
- A DEV.to/beefed.ai XR article frames reprojection and spacewarp as comfort-preserving approximations, not substitutes for stable full-rate rendering; it emphasizes motion-to-photon latency under roughly 20 ms, late asynchronous timewarp, depth/motion-vector buffers, compositor timing, and artifact metrics such as dropped/reprojected frames and jitter. Source: `raw/2026-09-08-rss-dev-to-gamedev-implementing-reprojection-and-spacewarp-systems-for-xr.md`. confidence: 1 practitioner article, last-confirmed 2026-09-08.
- A DEV.to/beefed.ai Shader Graph article argues Shader Graph versus handwritten HLSL should be decided by identical-spec generated-code inspection and target-device GPU timing, with optimization focused first on texture samples, pass count, stage placement, branching/keyword design, precision, overdraw, and variant stripping. Source: `raw/2026-09-08-rss-dev-to-unity-how-optimized-is-unity-shader-graph-in-unity-6-where-hlsl.md`; page: [[technical-art-community-and-talent-signals]]. confidence: 1 practitioner article, last-confirmed 2026-09-08.
- Unity's Immortal John Triptych interview describes combining three Adventure Creator projects made across different Unity/plugin versions into one launcher; Unity version upgrades were relatively smooth, while Adventure Creator movement changes plus variable/dialogue/scene-name collisions drove most integration risk. Source: `raw/2026-09-08-rss-unity-blog-three-games-10-years-one-unity-project-piecing-together-the.md`; page: [[gamedev-production-and-community-signals]]. confidence: 1 Unity/vendor interview source, last-confirmed 2026-09-08.

### Typed entities
- engine: Unity
- engine/tool: Unreal Engine 5 Niagara
- community: Tech-Artists.Org
- community: RealtimeVFX
- creator/resource: CGHOW
- concept: dynamic Niagara user parameters
- concept: ribbon texture tiling
- runtime/API: OpenXR
- technique: asynchronous timewarp / ATW
- technique: spacewarp
- artifact: motion vector buffer
- artifact: depth buffer
- tool: Unity Shader Graph
- language: ShaderLab/HLSL
- plugin: Adventure Creator

### Explicit relationships
- Niagara tutorials complement modular VFX practice by making programmer-controlled parameters and reusable material/rendering techniques explicit.
- XR reprojection depends-on compositor timing, pose prediction, depth/motion-vector quality, and target-device profiling.
- Shader Graph and HLSL are alternative authoring paths whose performance depends-on generated passes, samples, branches, precision, variants, and the real scene bottleneck.
- Long-lived Unity projects depend-on asset/plugin upgrade strategy and namespace/data hygiene, not only Unity editor version migration.

### HoneyDrunk implications
- For VFX pipelines, collect reusable Niagara/Unity VFX Graph patterns around exposed gameplay parameters, material controls, and performance budgets.
- For XR prototypes, measure compositor timing, frame jitter, reprojected-frame count, HUD drift, and artifact quality on the target headset before relying on ATW/spacewarp.
- For shaders, require generated-code inspection and GPU-millisecond A/B tests before rewriting Shader Graph into HLSL.
- For decade-scale Unity projects, document plugin versions, migration risks, naming conventions, and controller/input assumptions early.

### Quality notes
- Unity interview evidence is useful but retrospective and project-specific. DEV.to and Tech-Artists.Org are practitioner/community sources and should be validated through local reproduction.

## 2026-09-10 Unity VR scale and Claude Code plugin

### Sources
- [Unity Blog: DrakkenRidge, building an open-world adventure for mobile VR](../raw/2026-09-10-rss-unity-blog-drakkenridge-building-an-open-world-adventure-for-mobile-vr.md)
- [Unity Blog: Official Unity plugin for Claude Code](../raw/2026-09-10-rss-unity-blog-official-unity-plugin-for-claude-code.md)

### Typed entities
- `project`: DrakkenRidge
- `studio`: Garage Collective
- `engine`: Unity
- `technology`: Unity ECS
- `technology`: Entities Graphics
- `tool`: Unity plugin for Claude Code
- `tool`: Unity MCP server

### Claims
- Garage Collective reports using Unity ECS, Entities Graphics, and texture atlasing in DrakkenRidge to render large mobile-VR environments with thousands of objects and very low SetPass-call counts. confidence: 1 source, last-confirmed 2026-09-10
- DrakkenRidge uses a hybrid architecture: ECS for most distant/repeated world rendering and GameObjects/MonoBehaviours for close-up VR interactions, physics, climbing, and combat. confidence: 1 source, last-confirmed 2026-09-10
- The project applies distance-based authoring with culling values, entity groups, entity LODs, Burst Jobs, impostors in some cases, and physics enabled mainly when nearby, visible, or directly interacting. confidence: 1 source, last-confirmed 2026-09-10
- Unity's Claude Code plugin includes skills for Unity UI systems, TextMeshPro, sprites, atlases, tilemaps/rule tiles, URP, Shader Graph, render graph validation, audio, navigation, physics, IAP, LevelPlay, live games, multiplayer services, WebGL/WebGPU optimization, and localization. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- Mobile VR scale depends-on draw-call control, culling, entity LODs, and selective physics activation.
- Hybrid ECS/GameObject architecture complements VR interaction needs by keeping high-touch objects in familiar authoring patterns.
- Unity Claude Code plugin uses domain-specific skills and live Editor tooling to reduce generic AI coding mistakes in Unity projects.

### HoneyDrunk implications
- For mobile VR or dense XR scenes, measure SetPass calls, visible-entity counts, physics activation, and interaction distance bands early.
- Trial Unity's Claude Code plugin in disposable branches/projects before granting write access to production Unity assets or scenes.

### Quality notes
- Unity blog sources are first-party/guest technical narratives; validate performance numbers and plugin behavior locally before adopting as standards.

## 2026-09-12 audio-driven procedural scene generation

### Sources
- [80 Level: EchoForge uses spatial sound to build 3D worlds in Unity](../raw/2026-09-12-rss-80-level-echoforge-uses-spatial-sound-to-build-3d-worlds-in-unity.md)

### Typed entities
- `project`: EchoForge
- `engine`: Unity
- `model`: YAMNet
- `concept`: audio scene graph
- `technique`: spatial audio semantic recognition
- `venue`: SIGGRAPH 2026 ACM Student Research Competition

### Claims
- EchoForge converts spatial audio into a Unity 3D scene by combining sound-event classification with spatial cues and procedural object placement; the authors position it as an approximate semantic reconstruction rather than an exact source recreation. confidence: 1 80 Level/project-interview source, last-confirmed 2026-09-12.
- The source reports EchoForge won first place in the undergraduate ACM Student Research Competition at SIGGRAPH 2026 and frames future work around SELD, source separation, moving sound inference, richer procedural vocabularies, and real-time operation. confidence: 1 source, last-confirmed 2026-09-12.

### Explicit relationships
- Audio-driven scene generation depends-on both semantic sound recognition and spatial localization; classification without location is not enough to construct navigable 3D state.
- Procedural reconstruction complements accessibility and creative prototyping when it exposes confidence/source regions instead of pretending noisy audio is ground truth.

### HoneyDrunk implications
- If HoneyDrunk explores sound-to-scene tools, start with approximate semantic visualization and confidence overlays before promising exact world reconstruction.

### Quality notes
- 80 Level is interview/trade evidence. The project is research-prototype signal and should be reproduced locally before product or accessibility commitments.

## 2026-09-14: Reconstructed asset acceptance gates

### Typed entities

project: Voor AI; concept: reconstructed GLB asset; concept: asset validation contract.

### Claims and evidence

- Voor AI's captured proposal separates glTF conformance from project budgets, geometry, UV, scale, and material checks, preserving machine-readable validation artifacts. It adds visual reference and hidden-surface review because file conformance does not establish silhouette or dimensional accuracy. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-dev-to-gamedev-how-to-validate-a-reconstructed-3d-mesh-before-it-enter.md)

### Explicit relationships

Reconstructed asset acceptance depends-on format validation and visual review; a producing pipeline uses versioned asset contracts.

### Decision and quality notes

Promotional practitioner guidance remains provisional. No suggested package or command was executed. Establish representative accepted/rejected assets before enforcing a gate. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: What versioned GLB contract, geometry budgets, scale requirements, visual references, and hidden-surface checks should gate reconstructed HoneyDrunk assets? See [[indexes/gaps]].

## 2026-09-14: Android backend measurements and ABI verification

### Typed entities

project: Unity; concept: IL2CPP; concept: Mono; concept: Android ABI.

### Claims and evidence

- A single Unity 6000.4.0f1 project comparison reports Mono builds at 108.9 seconds and about 27.3 MB versus IL2CPP at 230.4 seconds and about 14.3 MB. Different ABIs confound a backend-only comparison. The author found a 32-bit-only Mono artifact despite a combined architecture request and rejected noisy emulator runtime timings. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-dev-to-unity-unity-il2cpp-vs-mono-on-android-measured.md)

### Explicit relationships

Android installation compatibility depends-on packaged ABIs; build-setting intent does not establish artifact contents.

### Decision and quality notes

Low-confidence, setup-specific performance evidence. Inspect APK libraries and run representative physical-device checks; no runtime speed winner is supported. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which Android build lanes should inspect packaged ABIs and run physical-device startup/runtime measurements before selecting or changing Unity scripting backends? See [[indexes/gaps]].

## 2026-09-14: Sente authoring and runtime share a board model

### Typed entities

project: Sente; project: Oxobox Games; project: Unity; concept: serialized board model; concept: Timeline authoring.

### Claims and evidence

- Unity's captured Oxobox interview describes separating a logical board from scene rendering and reusing it for templates, random boards, editor tools, and in-game editing. String-encoded boards enable spreadsheet-based puzzle authoring. Custom Timeline tracks cover dialogue, expressions, camera paths, board transitions, branching/retries, and localization. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-unity-blog-building-a-data-driven-board-to-power-sente-s-six-player-st.md)

### Explicit relationships

Sente uses a shared logical board representation; scene rendering depends-on that model rather than owning it.

### Decision and quality notes

One implementation interview supports an authoring pattern, not engine or multiplayer performance claims. Test round-trip fidelity and model ownership in a small content workflow. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Can a versioned board or simulation model support spreadsheet authoring, editor/runtime editing, localization, and deterministic round-trip validation in HoneyDrunk prototypes? See [[indexes/gaps]].

## 2026-09-15: Quest device feedback and staged releases

### Typed entities

project: Unity; project: UG; project: Meta Quest; concept: staged player cohort; concept: device profiling.

### Claims and evidence

- Unity's UG interview describes frequent test builds, staged player cohorts, crash symbols, rate-limited exception uploads, and production event history for failures not exposed in the Editor. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-unity-blog-deploying-and-optimizing-ug-for-meta-quest.md)
- The team reports runtime scene searches and bursts of networked-object spawning as stall causes. Areas of interest, low-poly assets, shader reuse, client-version checks, and attestation appear in its deployment/performance account; its 72-fps goal is project-specific. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-unity-blog-deploying-and-optimizing-ug-for-meta-quest.md)

### Explicit relationships

Targeted optimization uses device profiles and production event history. Release promotion depends-on tested cohorts; network interest areas constrain work on standalone VR hardware.

### Decision and quality notes

Vendor-hosted team interview, not a universal performance prescription. Diagnose the studio target devices and workload before adopting service choices or frame-rate goals. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which Quest cohorts, crash-symbol pipeline, telemetry limits, spawn/search profiles, and device-specific frame budgets should gate a HoneyDrunk VR release? See [[indexes/gaps]].

## 2026-09-15: UGUI geometry and overdraw candidates

### Typed entities

project: Unity UGUI; concept: tight sprite mesh; concept: transparent-mesh culling; concept: sliced frame; concept: overdraw.

### Claims and evidence

- GameOptim proposes tight sprite meshes with the Image sprite-mesh option for transparent corners, transparent-mesh culling for fully hidden graphics, and sliced frames with center fill disabled. Overdraw visualization identifies candidate UI geometry. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-unity-ugui-overdraw-optimization.md)
- The writeup provides no numerical timing comparison and does not independently establish alpha propagation, mesh parameters, or rendering defaults across Unity versions and Canvas configurations. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-unity-ugui-overdraw-optimization.md)

### Explicit relationships

UI overdraw optimization uses geometry that matches visible content. Adoption depends-on preserved appearance and measured GPU cost on representative hardware.

### Decision and quality notes

Practitioner candidates, not universal rendering rules or measured savings. Compare generated geometry, appearance, and timings before adopting. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which UGUI backgrounds, hidden graphics, and hollow frames benefit from geometry changes without visual regressions on the target Unity and Canvas configuration? See [[indexes/gaps]].


## 2026-09-19: Reproducible Unity builds retain project and CI responsibilities

### Typed entities

project: Unity CLI; project: Unity Editor; file: ProjectVersion.txt; concept: C# build method; concept: license teardown; concept: NUnit XML.

### Claims and evidence

- Unity’s CI article describes Editor provisioning, tests, builds, and license management through a common CLI; ProjectVersion.txt selects the required Editor when installation is allowed. Platform modules remain an explicit environment requirement. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-unity-cli-reproducible-cicd.md)
- Project C# build methods still own scenes, symbols, versioning, and validation, while CI owns checkout, secrets, caches, reporting, and artifact publication. The source calls for preserving NUnit test reports, builds, Editor logs, and CLI logs before ephemeral runners disappear, and returning activated licenses in unconditional teardown. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-unity-cli-reproducible-cicd.md)

### Explicit relationships

Reproducible engine builds use versioned provisioning and project build logic; diagnosis depends-on retained artifacts. License release depends-on teardown even after failure. See [[github-actions-platform-operations]].

### Decision and quality notes

Unity vendor workflow summary. Installed syntax, licensing support, signing-file handling, and failure behavior need local validation. No signing material or account details are reproduced. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which Unity Editor/module versions, project build methods, retained reports, signing-file cleanup, and unconditional license-return checks make local and CI failures reproducible? See [[indexes/gaps]].


## 2026-09-19: Mobile entity scaling benefits from selective data-oriented changes

### Typed entities

project: Deep Rock Galactic Survivor; project: Piktiv; library: Unity Burst; library: Addressables; concept: flow field; concept: vertex animation; concept: KD-tree.

### Claims and evidence

- Unity’s Piktiv interview describes six automated biome performance scenarios measuring CPU, GPU, and memory under a constrained iPad budget. Damage numbers use particle digit sprites instead of repeated text-mesh generation; flow fields replace per-agent navigation, and a KD-tree reduces physics-query work with a moving-entity rebuild tradeoff. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-unity-survivor-mobile-optimization.md)
- Single-animation enemies use texture-baked vertex animation and GPU instancing. Burst jobs, native containers, and custom batching reduce CPU work without a full ECS conversion. Addressables separate biome assets but require asynchronous-loading architecture, while the mobile branch receives ongoing one-way PC merges. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-unity-survivor-mobile-optimization.md)

### Explicit relationships

Entity-scale optimization depends-on target-device profiling; selective data-oriented changes use bounded workloads. Memory partitioning uses Addressables and depends-on asynchronous-loading design.

### Decision and quality notes

Project-specific engineering account. It reinforces profiling and selective adoption without quantifying transferable speedups or proving that full ECS is unnecessary for other games. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which automated device scenarios isolate HoneyDrunk entity-count costs, KD-tree rebuilds, animation limits, asset-loading peaks, and PC-to-mobile merge regressions before adopting these techniques? See [[indexes/gaps]].


## 2026-09-19: Canvas update-frequency separation trades batching costs

### Typed entities

project: Unity UGUI; project: GameOptim; concept: Canvas.BuildBatch; concept: static Canvas; concept: dynamic Canvas.

### Claims and evidence

- GameOptim describes rotating decorations and unchanged icons sharing a Canvas, with frequent transform changes causing batching work for otherwise stable content. Its case separates changing elements into a small dynamic Canvas and retains stable icons, frames, and backgrounds in another Canvas. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-unity-canvas-update-frequency.md)
- The reported main-thread rendering marker changes from 0.43 ms to 0.09 ms in that scenario. The vendor relates the marker to waiting on Canvas.BuildBatch and calls for device profiling; separate Canvases cannot batch together and add overhead. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-unity-canvas-update-frequency.md)

### Explicit relationships

UI partitioning uses update frequency; acceptance depends-on actual timeline, draw calls, and device cost. It complements the earlier geometry/overdraw techniques.

### Decision and quality notes

Tool-vendor case study. Neither timings nor marker interpretation are universal; weigh CPU savings against rendering cost and complexity. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which frequently changing UI elements trigger measured Canvas batching work, and does separating them improve device frame time after draw-call and Canvas overhead are included? See [[indexes/gaps]].


## 2026-09-19: Modular live operations retain replication and asset contracts

### Typed entities

project: Hologryph; project: SAND Raiders of Sophie; library: Entitas; library: Addressables; library: Unity Burst; concept: authoritative replication.

### Claims and evidence

- Unity’s Hologryph interview describes an authoritative server, matching procedural generation, replication, and streaming. Modular Trampler compartments support data/configuration content additions while new mechanics require isolated programming. The game uses modified Entitas ECS with custom dependency injection/networking, not Unity Entities. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-unity-sand-modular-live-ops.md)
- Burst jobs cover terrain, movement, and culling. Parameterized VFX graphs support artist-created weapon variants; Addressables and a custom transfer pipeline manage streaming and alignment between separate client/server projects. Fixed-scenario performance automation complements profiling. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-unity-sand-modular-live-ops.md)

### Explicit relationships

Sustainable content addition uses modular data and parameterized art; client/server correctness depends-on replication, procedural agreement, and aligned assets. See [[realtime-game-network-protocol-design]].

### Decision and quality notes

Studio-reported vendor interview, not a transferable performance guarantee or a requirement for smaller projects. Its ECS choice is project-specific and does not contradict selective non-ECS optimizations elsewhere. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which gameplay/content boundaries, client-server asset transfers, procedural agreement checks, and fixed performance scenarios would keep HoneyDrunk live-operations changes repeatable? See [[indexes/gaps]].


## 2026-09-22: Deferred collision work needs ownership before scheduling

### Typed entities

concept: collision reservation; concept: deferred mutation; concept: reset invalidation; concept: simulation ordering; decision: reserve bodies before queued consumption.

### Claims and evidence

- The browser-game author describes overlapping A/B and B/C contacts scheduling two merges before B is removed. The implementation reserves both body identifiers synchronously, then checks body existence again at callback execution; reset can invalidate queued work. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-gamedev-deferred-collision-reservations.md)
- Reservations prevent double consumption in the described design but do not establish deterministic contact ordering. Animation callbacks are not physics transaction boundaries. Seven reported rule tests are explicitly distinct from missing overlapping-callback and reset integration evidence. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-gamedev-deferred-collision-reservations.md)

### Explicit relationships

Deferred consumption depends-on exclusive reservation before scheduling; reset invalidates queued work. Pure transition rules use a separate ownership and scheduling layer.

### Decision and quality notes

One AI-assisted browser-game practitioner post, not a Unity API recipe or independent concurrency validation. Use an engine-controlled mutation queue where replay or simulation timing requires it. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: What overlapping-contact, callback-order, reset, and reservation-release integration tests establish exclusive body consumption in a HoneyDrunk deferred simulation queue? See [[indexes/gaps]].


## 2026-09-22: Successful process exit is weaker than a validated build artifact

### Typed entities

person: Othmane Ettaib; project: Unity 6000.4.0f1; concept: BuildReport; concept: asynchronous import; concept: APK manifest; concept: CI artifact assertion.

### Claims and evidence

- Ettaib reports Unity 6000.4.0f1 Android batch cases where exit code zero did not establish a usable artifact, including a logged preprocessing exception, interrupted asynchronous import, and an adjusted minimum Android API setting. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-web-unity-build-report-artifact-validation.md)
- The proposed wrapper checks BuildReport success and total error count, prints relevant step messages, and exits unsuccessfully on validation failure. It inspects the APK manifest/SDK settings separately and distinguishes scheduled editor imports from completed command-line import work. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-web-unity-build-report-artifact-validation.md)

### Explicit relationships

CI acceptance depends-on process status, BuildReport, and artifact assertions. Import completion depends-on the actual asynchronous execution contract.

### Decision and quality notes

One version/environment-specific account. Reproduce preprocessing behavior before generalizing; separate build correctness from runtime correctness and verify required launch properties. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which Unity CI lanes can return zero despite build/import errors, and what BuildReport checks, import-completion tests, and APK manifest/SDK assertions prevent publishing unusable artifacts? See [[indexes/gaps]].


## 2026-09-26: Content directories separate artifact identity from dependency references

### Typed entities

project: Unity 6.6; project: Unity 7; library: Addressables; concept: content directory; concept: stable identifier; concept: manifest; concept: `Loadable<T>`.

### Claims and evidence

- Unity introduces content directories for content shipped with the Player in Unity 6.6. Individual artifacts replace bundle-sized loading units; builds reuse the asset-import framework, caching, parallelism, and accelerator support. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-unity-content-directory-artifact-dependencies.md)
- Content-addressed artifacts use stable references resolved through a manifest to avoid cascading content-hash changes through dependencies. `Loadable<T>` supports deferred engine-level references; Unity says existing Addressables projects can switch the local-content backend without application-code changes. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-unity-content-directory-artifact-dependencies.md)
- The capture describes remote artifact delivery as future Unity 7 work. Demonstration results use a particular game, beta Editor, and machine, so they do not establish general migration compatibility or performance gains. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-unity-content-directory-artifact-dependencies.md)

### Explicit relationships

Artifact loading uses manifest-resolved identifiers; build reuse depends-on artifact and dependency structure. Local content delivery and remote-delivery roadmap use different availability boundaries.

### Decision and quality notes

Official implementation explanation and vendor case study. Test a representative scene for dependency churn, memory residency, build reuse, and migration compatibility; do not promote the remote roadmap to an available feature. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which Unity and Addressables versions, dependency-change scenarios, memory-residency checks, and scene tests qualify a HoneyDrunk local-content migration without assuming future remote delivery? See [[indexes/gaps]].


## 2026-09-27: Environment budgets follow camera readability and feedback

### Typed entities

project: Mega Cat Studios; project: Backyard Baseball; project: Unity; concept: gameplay readability; concept: shared material; concept: reactive effect.

### Claims and evidence

- Mega Cat Studios describes using color, lighting, and contrast to separate active play from decoration while rebuilding Backyard Baseball in 3D. Full surrounding environments serve replay cameras; geometry and texture budgets follow object size and camera distance. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-unity-environment-readability-material-budgets.md)
- Shared materials reduce rendering overhead in the described workflow, while controlled decals add surface detail without changing collision. Impact-reactive effects reinforce player actions, and lighting/material blending maintains coherent day and night presentations. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-unity-environment-readability-material-budgets.md)

### Explicit relationships

Environment art uses camera-dependent asset budgets and reactive effects; readability depends-on play-space contrast. See [[game-camera-systems]] and [[technical-art-community-and-talent-signals]].

### Decision and quality notes

July 28, 2026 evergreen production case study, not quantitative benchmark evidence. Decal settings and shared materials still need target-scene validation. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which gameplay and replay cameras, day/night states, decal settings, interaction feedback, and target-device measurements should define HoneyDrunk environment geometry and material budgets? See [[indexes/gaps]].


## 2026-09-27: Internal HDR range and display output require separate validation

### Typed entities

project: Unity URP; project: GameDevToolLab; concept: internal HDR; concept: HDR display output; concept: Paper White; concept: color conversion.

### Claims and evidence

- The guide distinguishes internal HDR rendering from HDR display output: values above one can drive bloom and tone mapping for SDR displays. Intermediate buffers or shader clamps can lose range that a later EXR export cannot recover; floating-point storage does not prevent duplicate color transforms. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-unity-hdr-rendering-output-validation.md)
- Its diagnostics distinguish output availability, active mode, and pending mode-change requests. Paper White describes reference white rather than unconditional peak brightness, and custom pass behavior depends on placement relative to gamut and luminance conversion. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-unity-hdr-rendering-output-validation.md)

### Explicit relationships

Output validation depends-on buffer range, pass ordering, and color transforms; HDR display availability does not establish active output mode.

### Decision and quality notes

The author checked sample declarations but did not test Unity 6.3 runtime behavior. Proposed emissive-value comparisons are test designs, not results; this section is explicitly flagged for runtime verification before implementation use. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which Unity/URP version and target displays pass emissive-range, transform-order, pending-output-mode, Paper White, UI brightness, alpha, and SDR-fallback tests for HoneyDrunk? See [[indexes/gaps]].


## 2026-09-27: Simulation authoring tools and device budgets precede content scale

### Typed entities

project: RUST LTD; project: H3VR2; project: Unity; library: ECS; library: Burst; concept: authoring validation; concept: player-visible simulation value.

### Claims and evidence

- RUST LTD describes rebuilding H3VR2 architecture and authoring tools before scaling content. Small component simulations use custom local models while broader physics and ECS/Burst systems serve different workloads; data-driven behavior and reusable validation replace isolated per-object tuning. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-unity-simulation-tooling-performance-budgets.md)
- The interview describes early rendering budgets for level density, textures, lighting, and hero assets, with modular levels checked against probe-based lighting. Custom Inspector tools support calculation, validation, and analysis while hiding irrelevant parameters; asset configuration becomes the operational source of truth. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-unity-simulation-tooling-performance-budgets.md)

### Explicit relationships

Simulation production uses authoring validation and data-driven configuration; content scale depends-on target-device performance budgets and player-visible value. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Practitioner interview with team-reported benefits, not independent performance measurements. Retain detail only when it improves authoring or player-visible behavior; the capture supplies no universal frame-time budget. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which target-device budgets, asset-configuration validators, lighting trials, and player-visible acceptance cases should precede content expansion in HoneyDrunk simulation projects? See [[indexes/gaps]].


## 2026-09-29: Shared Unity projects still need platform-specific interaction validation

### Typed entities

project: Unity; project: Scritchy Scratchy; concept: input semantics; concept: device haptics; concept: aspect-ratio layout; concept: particle instancing.

### Claims and evidence

- Unity interviews a team porting Scritchy Scratchy from one shared project rather than long-lived platform branches. Shared fixes and content come with conditional platform code; hardware input abstraction still requires deliberate controller interaction rather than mechanical pointer mapping. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-unity-cross-platform-input-and-particle-budgets.md)
- The team iterated mobile haptics and tablet layouts, profiled texture-derived scratch particles as a mobile bottleneck, and used GPU instancing for that workload. Validation included devices near the supported lower hardware boundary. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-unity-cross-platform-input-and-particle-budgets.md)

### Explicit relationships

Cross-platform interaction depends-on input semantics and device iteration; particle optimization uses profiling evidence. Shared code does not remove SDK, signing, store-build, or cloud-save work.

### Decision and quality notes

Game-specific vendor interview, not a universal frame-time fix. Different games on this page use different branching strategies; these are contextual choices, not contradictory platform requirements. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which controller semantics, haptic behavior, tablet layouts, particle budgets, and lower-bound devices define HoneyDrunk cross-platform acceptance? See [[indexes/gaps]].


## 2026-09-29: Static release checks report shipping relevance and limits of evidence

### Typed entities

project: ShipCheck; project: Unity; concept: release readiness; concept: static analysis coverage; concept: shipping dependency graph; concept: runtime loading.

### Claims and evidence

- ShipCheck author Daniel Delgado separates project health, release readiness, and confidence in the evidence. Uninspectable legacy scenes should produce an evidence limitation rather than a precise-looking readiness score. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-unity-static-release-evidence-and-dependency-graphs.md)
- The scanner starts from enabled build scenes, follows serialized references, and considers standard runtime-loading locations to reduce unused-demo noise without assuming scene references are complete. Dependency detection inspects declared namespaces and installed packages rather than equating directory names with namespaces. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-unity-static-release-evidence-and-dependency-graphs.md)

### Explicit relationships

Release findings depend-on shipping relevance and inspection coverage; static dependency graphs use scene references and runtime-loading conventions. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Author-reported tests on several projects, not independent accuracy measurement or proof of a playable release. Flag: runtime loading and unsupported serialization leave coverage gaps even after a successful scan. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which runtime-loaded assets, serialization formats, package/namespace mappings, and playable-build checks complement HoneyDrunk static Unity release scans? See [[indexes/gaps]].


## 2026-10-03: Camera-relative shockwave halves address transparent sort interference

### Typed entities

person: gaonpapa; concept: transparent particle sorting; concept: camera-relative shockwave.

### Claims and evidence

A RealtimeVFX contributor proposes splitting a ring shockwave into camera-relative front/back halves and killing particles selectively so the two halves can bracket the explosion in sort order. The described three-layer order avoids the interference seen when a whole ring competes with an explosion using only two sort values. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-an-idea-for-avoiding-sort-issues-in-a-common-explosion-fx-setup.md)

### Explicit relationships

Shockwave composition uses camera-relative partitioning; sort stability depends-on renderer behavior. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Community proposal; missing visual attachments were not inspected. This is a candidate technique, not proof across renderers or camera transitions. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which camera crossings, intersecting effects, and target-renderer scenes validate split-ring sorting without seams? See [[indexes/gaps]].


## 2026-10-03: Unity cleanup follows acquisition, ownership, and last use

### Typed entities

project: Unity 6.3; library: Addressables 2.10; library: Collections 2.6; library: Memory Profiler 1.1; concept: resource ownership.

### Claims and evidence

The guide pairs ordinary managed reachability with GC, owned Unity instances with Destroy, acquired Addressables handles with Release/ReleaseInstance, and owned native/GPU allocations with disposal after final use. Handle or NativeArray struct copies do not create independent ownership; pools and ordinary prefab clones still extend required asset lifetime. Deferred destruction, asynchronous loads, disposal jobs, and shared bundle dependencies affect when memory can be reclaimed. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-unity-6-3-memory-management-when-to-use-gc-destroy-and-dispose.md)

### Explicit relationships

Cleanup depends-on acquisition and outstanding consumers; repeatable validation uses settled Player snapshots. See [[procedural-world-persistence]].

### Decision and quality notes

Secondary guide scoped to 6000.3 conventional GameObject/MonoBehaviour work. The Japanese examples reportedly compiled, but the English edition was not recompiled, run in Player, or measured on devices. Compare repeated transitions at the same settled state; near-zero GC Alloc or an unchanged OS memory number is not a complete leak diagnosis. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Do HoneyDrunk Player transition tests detect retained handles, material clones, borrowed-view disposal, pending jobs, and premature shared-asset release? See [[indexes/gaps]].


## 2026-10-03: Unity EDM takes ownership of mobile native dependency resolution

### Typed entities

project: Unity; library: External Dependency Manager; library: EDM4U; concept: native mobile dependency.

### Claims and evidence

Unity announces a free official UPM EDM package for Unity 2022.3 and later, forked from EDM4U and compatible with its XML dependency declarations. The announcement records Google EDM4U deprecation on October 26, 2026. Projects choose an active manager; SDK-bundled EDM4U should remain until the SDK migrates. EDM orchestrates dependencies resolved through Gradle, CocoaPods, or Swift Package Manager. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-unity-announces-external-dependency-manager-package.md)

### Explicit relationships

Mobile builds depend-on native dependency resolution; Unity EDM supersedes EDM4U as the announced maintenance destination.

### Decision and quality notes

Official announcement, not a tested migration. Choosing EDM does not delete EDM4U or prove all SDK/build combinations compatible; the cited package docs target 2.1. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which HoneyDrunk SDKs bundle EDM4U, and do pinned Android/iOS builds pass after choosing Unity EDM? See [[indexes/gaps]].


## 2026-10-04: Playable ads need delivery-container validation

### Typed entities

project: Unity 2022; concept: WebGL repacking; concept: MRAID; concept: interaction-gated audio.

### Claims and evidence

LUMENFORM reports inlining WebGL payloads and loader into HTML with no external requests, interaction-gated audio, and an MRAID CTA tested in a local harness. Size budgets and stripping shape delivery. The 3D microsite is also labeled 18 files, so single-file delivery is not established for every showcased demo. Browser/local harness checks do not prove acceptance in a real ad-network SDK. confidence: 1 source, last-confirmed 2026-10-04 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-04-rss-shipping-single-file-html5-playable-ads-my-unity-2022-webgl-pipeline.md)

### Explicit relationships

Playable delivery depends-on payload budget, bridge behavior, and interaction-gated audio.

### Decision and quality notes

Single authored source; source-specific claims remain provisional. Related reports and derived queries add no independent confirmation. No HoneyDrunk integration or independently reproduced outcome is established. Open question: Which network-specific limits, real SDK harnesses, offline-request checks, stripped-code regressions, and CTAs qualify a HoneyDrunk playable? See [[indexes/gaps]].


## 2026-10-05: Accessible game interaction needs player and platform evidence

### Typed entities

project: Ocean View Games; concept: game accessibility; concept: input remapping; concept: captions; concept: assistive technology.

### Claims and evidence

- The practitioner guide adapts perceivable, operable, understandable, and robust design to games: redundant visual/audio cues, remappable controls, hold/toggle alternatives, adjustable timing and sensitivity, captions, predictable navigation, and persistent settings. Web menus can use semantic elements and focus management. confidence: 1 source, last-confirmed 2026-10-05 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-05-rss-building-accessible-games-wcag-for-interactive-content.md)
- It distinguishes automated checks from disabled-player testing and recommends defining the required target during discovery with platform/device evidence throughout development. Native accessibility integrations and browser screen-reader behavior require different testing. confidence: 1 source, last-confirmed 2026-10-05 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-05-rss-building-accessible-games-wcag-for-interactive-content.md)

### Explicit relationships

Accessible gameplay depends-on input flexibility and perceivable cues; conformance evidence depends-on target platform and actual user testing.

### Decision and quality notes

Practitioner guidance, not a conformance audit or legal determination. Specific WCAG thresholds, procurement obligations, Unity feature support, and flash safety require primary standards/platform verification before implementation; no universal rule for all games is inferred. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which target-device, assistive-technology, input-only, sound-off, and player tests establish the selected HoneyDrunk accessibility requirements? See [[indexes/gaps]].


## 2026-10-10: Echo Weaver profiles asset loading and layered 2D rendering

### Typed entities

project: Echo Weaver; project: Unity 6; library: URP; concept: sprite atlas; concept: frame budget.

### Claims and evidence

The Echo Weaver team reports atlas compression, build-time stripping and per-frame recreation of decoration, adjacent-chunk preloading, composited sprites, fewer lighting layers, and lower-end refraction variants. Instantiation work is spread across frames rather than removed from the main thread. Frame Debugger inspection guides material and draw-call consolidation. Its built-in object pooling replaces a custom pool, and playtests led to coarser timer presentation and persistent shortcut discovery cues. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-echo-weaver-building-a-time-loop-metroidbrainia-in-unity-6.md)

### Explicit relationships

Rendering optimization uses frame inspection; streamed presentation depends-on neighboring chunks and bounded instantiation. See [[procedural-world-persistence]].

### Decision and quality notes

Single project interview. The reported memory result and visual compromises are workload-specific. Linked API examples are not verified implementation guidance; no Unity upgrade or HoneyDrunk optimization is established. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which target-device frame, load, atlas, lighting/refraction, and player-readability measurements justify HoneyDrunk 2D rendering changes? See [[indexes/gaps]].


## 2026-10-10: Silver Pines trades simple geometry for intensive handmade animation

### Typed entities

person: Linus Larsson; project: Silver Pines; project: Wych Elm; library: ProBuilder; library: Powersprite Animator; concept: rotoscoping.

### Claims and evidence

Larsson describes a two-person level team using Unity/ProBuilder geometry, billboard props, painted-over photographs, and mood-bearing blockouts before playtesting. Character production combines rotoscoping, bone rigs with manual correction, and freehand frames; the player alone reportedly uses over 1,800 drawn frames. Reversed reference motion contributes uncanny animation, while composition and landmarks maintain spatial coherence. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-how-silver-pines-used-rotoscoping-to-create-its-unsettling-horror.md)

### Explicit relationships

Silver Pines uses ProBuilder and sprite animation; small-team production depends-on constrained geometry and explicit animation labor budgets. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Artist/developer interview, not measured production savings. Simple modeling tools do not eliminate animation labor. No personal contact details or unrelated biography promoted. Source-specific claims remain provisional; derived queries add no independent support. Open question: Can HoneyDrunk mood-bearing blockouts and animation samples meet readability and production-time budgets before committing to a rotoscoped art pipeline? See [[indexes/gaps]].


## 2026-10-12: Worker-thread allocations require evidence beyond the main-thread view

### Typed entities

project: Unity; project: GOT Online; project: Mono; concept: managed allocation; concept: retained heap.

### Claims and evidence

- GameOptim says GOT Online Mono mode marks worker-thread allocation functions with a Thread prefix and exposes function, object-type, size, count, and heap-comparison views. It reports that worker allocations may be absent from the expected Unity Profiler GC.Alloc view while still contributing to collection pressure or retained heap growth. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-how-can-unity-developers-track-managed-heap-allocations-on-worker-thre.md)

### Explicit relationships

GOT Online uses Mono allocation statistics; memory diagnosis depends-on thread coverage and retained-object evidence.

### Decision and quality notes

Vendor tutorial without a pinned Unity profiler comparison. Do not generalize the visibility claim to all Unity versions or IL2CPP. Allocation volume alone does not establish a leak; cloud-upload permissions and representative device measurements remain unverified. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which Unity version and scripting backend reproduce worker-allocation visibility, retention, overhead, and privacy-safe capture on HoneyDrunk target devices? See [[indexes/gaps]].


## 2026-10-12: Standalone VR needs thermal-duration device evidence

### Typed entities

project: Unity; project: Vive Focus 3; concept: frame budget; concept: thermal soak; concept: stereo rendering; concept: displayed-frame timing.

### Claims and evidence

- The practitioner article frames 90 Hz as roughly 11.1 ms per frame and 72 Hz as 13.9 ms before allowing runtime headroom. It recommends device profiling that distinguishes CPU and GPU limits, reduced steady-state allocations, stereo-compatible batching/shaders, and heavy-scene tests lasting at least 30 minutes to expose thermal degradation. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-standalone-vr-gives-you-11-milliseconds-a-frame-the-editor-will-not-wa.md)
- For timing-sensitive stimuli, the author argues for recording actual displayed-frame timing and missed-frame evidence alongside session measurements. Its illustrative overlay instead samples Unity delta time and counts large intervals, so it is not itself a compositor-confirmed dropped-frame or presentation-timestamp instrument. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-standalone-vr-gives-you-11-milliseconds-a-frame-the-editor-will-not-wa.md)

### Explicit relationships

Sustained VR performance depends-on target hardware, thermal state, and CPU/GPU headroom; timing-sensitive measurements depend-on actual presentation evidence.

### Decision and quality notes

Practitioner guidance, not measured HoneyDrunk device acceptance or clinical validation. MSAA, foveation, light, and postprocessing choices require SDK/content-specific tests; the clinical anecdote does not establish medical fitness. No private personal narrative retained. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which target headset, refresh rate, compositor timing, stereo shader, scene, and thermal-soak checks establish HoneyDrunk sustained frame and stimulus fidelity? See [[indexes/gaps]].


## 2026-10-16: GOT stutter classification is a specific diagnostic heuristic

### Typed entities

project: Unity; project: GOT Online; concept: frame-time threshold; concept: function-stack statistics.

### Claims and evidence

- GameOptim says GOT Online classifies a frame only when its duration exceeds both 83.33 ms and twice the mean duration of the preceding three frames. Overview reports expose execution time, percentage, and call counts for relevant function stacks. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-how-can-unity-developers-identify-and-analyze-stuttering-frames-with-g.md)

### Explicit relationships

GOT classification uses two simultaneous thresholds; root-cause investigation depends-on stack evidence and target-device timing.

### Decision and quality notes

Vendor feature description without local validation. Inference: this heuristic can miss sustained slow frames and misses below 83.33 ms; it is not a universal VR frame-budget or compositor-timing acceptance test. Existing device/thermal guidance remains applicable. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned GOT/Unity/device tests cover threshold edges, sustained slowness, overhead, and compositor timing beyond the reported stutter heuristic? See [[indexes/gaps]].


## 2026-10-16: XR accessibility needs complete alternative task paths

### Typed entities

project: Unity; concept: XR accessibility; concept: input abstraction; concept: per-user settings; concept: task completion.

### Claims and evidence

- The practitioner guide proposes multiple routes for essential tasks: seated and one-handed operation, remapping and hold/toggle alternatives, reachable controls, visual equivalents for sound, adjustable text, and comfort options. Scene logic responds to activation intent rather than a specific controller gesture. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-your-xr-app-quietly-assumes-a-standing-adult-with-two-hands.md)
- It recommends testing the full scenario seated, one-handed, and with sound off, alongside disabled-user participation and task-completion measurements. In shared scenes, personal caption and height settings should not mutate everyone's world state. Its illustrative code is an architectural sketch rather than a complete implementation. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-your-xr-app-quietly-assumes-a-standing-adult-with-two-hands.md)

### Explicit relationships

Accessible XR depends-on alternative input/output paths and user testing; shared-world integrity depends-on keeping personal presentation settings local.

### Decision and quality notes

Practitioner guidance, not accessibility certification or medical validation. The example toggle flag does not implement complete hold/release behavior. Public personal/clinical anecdotes and contact details are excluded; target-platform and user evidence remain necessary. Source-specific claims remain provisional; derived queries add no independent support. Open question: Can each essential HoneyDrunk XR task finish seated, one-handed, and sound-off with personal settings isolated and measured by users with relevant access needs? See [[indexes/gaps]].


## 2026-10-16: Foxy Dumplings case study separates platform adapters from shared gameplay

### Typed entities

project: Foxy Dumplings; project: Soft Crunch Games; project: Unity; concept: platform adapter; concept: control capability; concept: cloud-save conflict.

### Claims and evidence

- The team describes building all target platforms from one project/branch/commit with platform services behind interfaces and runtime/build configuration. The article concerns development toward a planned 2027 release, not an already shipped cross-platform product. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-how-soft-crunch-games-built-foxy-dumplings-for-every-platform.md)
- Independent complete control schemes account for capability differences such as touch versus right-click. Device profiling drove render-target resolution/HDR/depth choices and font-atlas upload changes; the reported gains and atlas sizes are specific to this game. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-how-soft-crunch-games-built-foxy-dumplings-for-every-platform.md)
- The described save system combines shared binary saves with platform cloud services and Unity Cloud Save, timestamp-based slot reconciliation, deletion tombstones, and synchronization at the main menu. Offline retry and suspend handling are discussed; clock-skew correctness and durable completion under forced suspension are not demonstrated. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-how-soft-crunch-games-built-foxy-dumplings-for-every-platform.md)

### Explicit relationships

Shared gameplay uses platform service interfaces; portable controls depend-on actual input capabilities. Save convergence depends-on conflict and deletion semantics. See [[procedural-world-persistence]].

### Decision and quality notes

Developer case study published by Unity, not independent performance or shipping evidence. Build-matrix coverage and native save behavior need target-device tests; encryption alone does not establish authentication or conflict correctness. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk platform matrix proves complete controls, save tombstones, clock-skew conflict handling, offline recovery, and forced-suspend durability? See [[indexes/gaps]].


## 2026-10-16: Input acceptance is separate from sampling and rebinding

### Typed entities

project: Unity 6.3; library: Input System 1.20; concept: action ownership; concept: input buffer; concept: pointer ownership; concept: binding override.

### Claims and evidence

- The documentation-based guide separates Dynamic Update input collection from physics consumption. A boolean pending request means at least one event, not a timed queue; consumers must clear it even when gameplay rejects the action. Mouse displacement and stick velocity require different time treatment, and analog magnitude should not be normalized away. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-unity-6-3-input-system-a-practical-guide-to-gameplay-ui-and-rebinding.md)
- Pause/time scale, enabled actions, and gameplay acceptance are distinct. Clearing transition-frame input does not fully handle held confirm/attack buttons; release-before-reacceptance may be needed. UI pointer ownership should persist from press to release, and text focus is separate from hover. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-unity-6-3-input-system-a-practical-guide-to-gameplay-ui-and-rebinding.md)
- Shared project-wide actions are borrowed resources; PlayerInput consumers and rebinding must use the intended player action instance. Interactive rebinds require disposal on every exit and restoration according to current modal state. Persisted binding overrides need stable-ID migration, correct load order, and per-profile targeting; successful JSON parsing does not prove all bindings migrated. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-unity-6-3-input-system-a-practical-guide-to-gameplay-ui-and-rebinding.md)

### Explicit relationships

Gameplay input depends-on centralized acceptance and single-consumer semantics; rebind persistence uses the same runtime action asset. UI ownership uses pointer identity and interaction lifetime.

### Decision and quality notes

The source explicitly says its code was not compiled or tested in Unity or on hardware. Retain design constraints as review leads, not a verified drop-in implementation. UI Toolkit-only and uGUI/mixed setups differ; local multiplayer and touch require additional configuration. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which Unity device tests cover held-button menu/focus transitions, variable render/physics rates, UI drag ownership, rebind cancellation, profile isolation, and binding-ID migration? See [[indexes/gaps]].


## 2026-10-17: Engine upgrades need behavioral and installed-update baselines

### Typed entities

project: Unity; concept: engine migration; concept: device baseline; concept: serialized asset diff; decision: upgrade acceptance.

### Claims and evidence

- The practitioner recommends a tagged reproducible baseline, written critical flows, and weakest-device startup, frame-time, memory, and size measurements before changing the editor. Packages, native plugins, shaders, input, and generated platform projects need a compatibility audit; compilation alone can miss behavior changes. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-a-unity-upgrade-compiles-fine-that-is-the-problem.md)
- The proposed migration isolates automatic editor serialization from manual fixes, progresses through major versions, and compares physical-device behavior including updating an existing install, saved data, permissions, purchases, and suspend/resume. Staged release and old-client backend tolerance are part of the process. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-a-unity-upgrade-compiles-fine-that-is-the-problem.md)

### Explicit relationships

Upgrade acceptance depends-on device and save-migration evidence; serialized asset review uses isolated migration changes. See [[procedural-world-persistence]].

### Decision and quality notes

Practitioner experience, not a Unity support policy or a tested HoneyDrunk upgrade. The preferred LTS cadence is the author's judgment; exact supported targets require current platform requirements. No editor, package, or saved data was changed. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which pinned Unity upgrade has reproducible old/new device baselines, plugin compatibility, installed-save migration, and staged recovery evidence? See [[indexes/gaps]].


## 2026-10-23: Native plugin boundaries include thread, lifecycle, and release configuration

### Typed entities

project: Unity; library: AndroidJavaProxy; library: IL2CPP; concept: native bridge; concept: callback queue; concept: code stripping; concept: platform lifecycle.

### Claims and evidence

- The practitioner proposes one C# feature interface with Android, iOS, and Editor-fake implementations. Native code translates platform calls; Android dependencies/merged manifests/R8 rules and iOS frameworks/plist settings belong in reproducible build configuration. iOS callbacks and returned strings require explicit static callback routing and memory ownership. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-the-unity-native-plugin-bug-is-never-the-call-it-is-the-thread.md)
- Native callbacks may arrive off the Unity main thread. The proposed bridge queues Unity-facing work for Update rather than directly touching UI or scene objects from a native callback. Pause/resume and release artifacts need physical-device checks; native/reflection entry points can be stripped even when Editor behavior looks correct. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-the-unity-native-plugin-bug-is-never-the-call-it-is-the-thread.md)

### Explicit relationships

Native bridge correctness depends-on thread affinity, lifetime, and preserved entry points; reproducible packaging uses platform-specific build configuration. See [[creative-tool-extension-packaging]] and [[api-testing-and-verification]].

### Decision and quality notes

Practitioner guidance, not compiled or device-tested code. The title's absolute claim that bugs are never the call is rhetorical; the body also identifies build, memory-ownership, and lifecycle failures. The sample queue is unbounded and omits cancellation, shutdown, and exception policy, so it is not a production dispatcher specification. Actual stripping depends on the configured backend and platform; this is not evidence every release uses identical settings. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which native bridge tests prove bounded main-thread dispatch, callback lifetime after stop/dispose, pause/resume, string ownership, and clean signed release behavior with platform stripping rules on real devices? See [[indexes/gaps]].


## 2026-10-23: MethodReload narrows edits and retains device-specific binding limits

### Typed entities

project: Unity; library: com.unity.pipeline; concept: MethodReload; concept: interpreted method body; concept: IL2CPP stripping; concept: development player.

### Claims and evidence

- Unity describes experimental MethodReload in Pipeline 0.7.0-exp.1 for Unity 6+. Public void/IEnumerator entry methods must be tagged before compilation so a woven dispatcher can invoke replacement interpreted bodies. Fields, type layout, call sites, and general structural edits still require the normal compile/reload path. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-skipping-domain-reload-faster-iteration-using-the-methodreload-feature.md)
- The interpreter supports a limited C# subset and is slower than compiled code. Device pushes use player preprocessor definitions and require exposed members already present in the IL2CPP player; missing calls warn and may throw. Running coroutines retain their creation-time body. The watcher changes asset-refresh behavior and re-applies overrides after reconnect; release builds use compiled bodies. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-skipping-domain-reload-faster-iteration-using-the-methodreload-feature.md)
- Source contradiction retained: the final tip says an edit working in the Editor will work on hardware. Earlier limitations explicitly say Editor bindings can resolve on demand while device builds lack stripped/unexposed members. Editor interpreter success checks language coverage but cannot establish device API availability or runtime acceptance. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-skipping-domain-reload-faster-iteration-using-the-methodreload-feature.md)

### Explicit relationships

MethodReload uses compile-time dispatch and interpreted replacements; device success depends-on player members, platform defines, and lifecycle. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Experimental vendor feature, not installed or device-tested here. superseded-by: [device-qualified reload assessment](#2026-10-23-methodreload-narrows-edits-and-retains-device-specific-binding-limits), 2026-10-23T18:55:13-04:00; the universal Editor-to-hardware promise is superseded by the more specific binding/stripping limitations retained above. Verify original compiled behavior after a clean build and bound watcher/device authority. A method-body reload does not recreate state or prove production performance. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which MethodReload experiment tests player defines, stripped/missing APIs, coroutine replacement, refresh restoration, reconnects, and parity with a clean compiled device build? See [[indexes/gaps]].


## 2026-10-25: Audio-reactive UI separates signal ownership and target-platform behavior

### Typed entities

person: twitched; project: Cascade Audio Studio; library: Cascade; project: Unity UI Toolkit; concept: tween handle; concept: additive motion; concept: simulated audio analysis.

### Claims and evidence

- The author synchronizes visual genre changes through one shared morph value, separates loudness-driven scale from beat-driven movement, and retains effect-loop handles for pause/resume. The turntable stores its angle directly rather than reading a resolved style value that lagged one frame, and measures scratch speed each frame to stop stale motion when the pointer stops. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-audio-reactive-ui-in-unity-ui-toolkit-fire-lasers-and-rain-that-follow-the-music.md)
- In this web build, the ring and beats use a tempo-based simulated signal rather than live spectrum analysis; reverse scratches are silent, only the level mixer fader affects sound, and playback waits for a user gesture. These are reported demo/platform constraints, not proof that every Unity web audio implementation has identical limitations. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-rss-audio-reactive-ui-in-unity-ui-toolkit-fire-lasers-and-rain-that-follow-the-music.md)

### Explicit relationships

Cascade uses UI Toolkit scheduling; responsive animation depends-on distinct property ownership and explicit state. Native and web behavior depends-on target audio capabilities. See [[api-testing-and-verification]].

### Decision and quality notes

Library-author demonstration, not a performance benchmark or engine support matrix. Randomized loop lengths do not prove mathematically nonrepeating motion. No demo, package, audio path, or physical input was tested; visual animation is distinct from real audio-analysis acceptance. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which target builds verify real versus simulated audio analysis, pause/resume, rapid morph interruption, scratch-stop behavior, audio unlock, and weakest-device frame cost? See [[indexes/gaps]].


## 2026-10-27: Late display translation is a bounded migration tactic for legacy UI strings

### Typed entities

project: Battle of Pirates; project: Unity UGUI; file: Resources translation dictionary; concept: LateUpdate translation; concept: original-string restoration.

### Claims and evidence

- The developer reports adding English with a late-running display component and a tab-separated dictionary rather than wrapping literals across about 130 C# UI files. Exact translations and longest-first boundary-aware fragments also cover displayed server messages. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-how-i-added-english-to-my-solo-dev-unity-mmo-without-touching-130-ui-f.md)
- The account skips input-field text, preserves rich-text segments and dictionary boundary spaces, and stores originals for switching back. It compares string references to skip unchanged text. This does not prove zero runtime cost or correctness across dynamic UI creation, arbitrary user text, pluralization, or other UI systems. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-how-i-added-english-to-my-solo-dev-unity-mmo-without-touching-130-ui-f.md)

### Explicit relationships

Display translation uses original-string state and boundary-aware matching; acceptance depends-on UI lifecycle and user-input exclusion. See [[gamedev-production-and-community-signals]].

### Decision and quality notes

Solo-developer shipping account, not independently played or profiled. Treat it as a temporary legacy migration pattern; no general localization replacement or zero-risk guarantee is adopted. Example player identity omitted. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which localization tests cover dynamic and destroyed UI, rich text, input fields, user/server messages, language switching, plural forms, and target-device frame cost? See [[indexes/gaps]].


## 2026-10-27: Quest mesh budgets are profiling hypotheses rather than universal frame guarantees

### Typed entities

project: Unity; project: Meta Quest; concept: stereo rendering; concept: draw-call budget; concept: thermal profiling; decision: measured scene optimization.

### Claims and evidence

- The practitioner checklist proposes simplification, LODs, spatial mesh combining/atlases, compatible batching, lighting/overdraw reduction, and on-device verification. Its 72 Hz target corresponds to about 13.9 ms per frame, but CPU and GPU bottlenecks need separate measurements. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-meta-quest-72-fps-the-unity-mesh-optimization-checklist.md)
- The article proposes draw-call, triangle, texture-size, foveation, and memory-saving figures while advertising a mesh tool. Those thresholds and savings lack a reproducible workload in the capture and do not establish current platform requirements or guaranteed frame rate. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-meta-quest-72-fps-the-unity-mesh-optimization-checklist.md)

### Explicit relationships

Optimization acceptance depends-on target hardware, rendering path, scene content, and sustained device measurements. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Promotional practitioner source flagged for overbroad claims. Texture size is not itself shaded-pixel count, stereo does not universally double every cost, and the Android define in the sample is broader than Quest. Keep prior thermal-duration device guidance; do not adopt blanket zero-light, fixed-size, or no-quality-loss rules. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which worst-case Quest scenes measure CPU/GPU time, thermal duration, culling effects, texture memory, stereo compatibility, and visual quality before applying numerical mesh budgets? See [[indexes/gaps]].


## 2026-10-27: Lua allocation growth and retained C# references require different investigations

### Typed entities

project: Unity; project: GOT Online; library: xLua; library: ToLua; concept: allocation call stack; concept: retained managed reference; concept: destroyed Unity object.

### Claims and evidence

- GameOptim separates overall Lua heap/object trends, per-frame allocation call stacks, and C# objects retained in Lua-plugin caches. Growth is an investigation signal rather than proof of a leak; compare sampling points and whether retained references are still needed. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-how-can-you-diagnose-lua-memory-issues-in-unity-games.md)
- The described tooling can reverse allocation stacks and compare cached managed-object counts, including destroyed UnityEngine.Object wrappers. The article reports poorer source location under bytecode, including a zero ending-line field, and names uLua, ToLua, SLua, and xLua support with a native-library-name override. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-rss-how-can-you-diagnose-lua-memory-issues-in-unity-games.md)

### Explicit relationships

Leak diagnosis depends-on allocation sites and cross-runtime reference ownership rather than heap size alone. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Tool-vendor tutorial; bytecode line behavior and supported bridges are tool-specific claims, not universal Lua guarantees. Source/symbol handling and reporting accuracy require pinned build validation. No Unity Editor, native library, or profiling session was run. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned Lua bridge and device build verifies allocation attribution, bytecode symbols, cached-reference release, destroyed-object counts, and repeated scene-lifecycle recovery? See [[indexes/gaps]].


## 2026-10-27: Scaled Unity workflows combine modular assets with explicit build validation

### Typed entities

project: Mega Cat Studios; project: Backyard Baseball; project: Unity; library: Addressables; file: assembly definition; concept: asset ownership; concept: import validation.

### Claims and evidence

- Mega Cat describes small additive scenes, self-contained prefabs/components, purpose-based assets, Addressables, and assembly definitions to limit dependencies and scene conflicts. It retains a prototype phase prioritizing playability and says architectural complexity should earn its cost. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-scaling-unity-workflows-lessons-from-medium-to-large-projects.md)
- The account combines requirement-oriented unit tests, import rules, manual QA, small changes, regular integration, text serialization, and explicit scene/prefab ownership. These controls reduce conflict and regression risk but do not guarantee semantic merge correctness or no runtime regressions. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-scaling-unity-workflows-lessons-from-medium-to-large-projects.md)

### Explicit relationships

Production scaling uses modular dependencies and owned assets; release safety depends-on executable gameplay and asset checks. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Studio case study published by Unity. Its claim that OnValidate always fires before building is not adopted as a build gate; use explicitly invoked validation for required checks. Addressables and YAML auto-merging need lifecycle and semantic tests. No game was played, built, or inspected in Unity. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which Unity release checks explicitly validate asset imports/references, Addressables lifetime, additive-scene state, assembly boundaries, gameplay regressions, and semantic prefab merges? See [[indexes/gaps]].


## 2026-10-28: Unity logical collection differs from resident-memory reclamation

### Typed entities

project: Unity 6; library: Boehm GC; concept: managed heap; concept: resident memory; concept: large-object allocation; project: CoreCLR.

### Claims and evidence

- The Unity learning article distinguishes unreachable-object collection and free-list reuse from releasing physical pages. Retained virtual or dirty memory after collection can reflect reusable heap capacity; heap size alone does not prove a live-object leak. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-understanding-memory-management-in-unity.md)
- For the described Boehm-based Unity runtime, conservative non-moving collection does not compact live objects. Large allocations need contiguous blocks, and freed blocks can later be repurposed. Repeated manual collection to force reclamation can disrupt reuse and add CPU cost. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-understanding-memory-management-in-unity.md)
- The article explicitly makes large-object thresholds and reclamation cadence dependent on platform, build, and engine version. It discusses CoreCLR as a changing runtime direction, not proof that every current Unity build uses a compacting collector. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-understanding-memory-management-in-unity.md)

### Explicit relationships

Managed allocation uses reusable heap blocks; resident footprint depends-on collector and OS behavior; profiling depends-on exact engine, backend, and device. See [[csharp-memory-safety-and-unsafe-code]].

### Decision and quality notes

Unity-hosted educational article, updated September 18. Flag its simplified OS commitment/page-size explanation and mixed C-style allocation example as teaching material, not portable API facts. Exact thresholds, cadence, and locality benefits need implementation or device evidence. No Unity Editor/device tests run. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which pinned Unity/backend/device measurements separate live objects, reserved heap, resident/dirty pages, fragmentation, and frame-time cost across repeated lifecycle and collection cycles? See [[indexes/gaps]].


## 2026-11-01: Utility AI forecasting and authored openings tune play experience

### Typed entities

project: Mushroom Wars 2; concept: Utility AI; concept: arrival forecast; concept: opening book; concept: reaction delay. file: raw/2026-10-31-rss-how-the-bot-in-mushroom-wars-2-works-forecasting-openings-and-honest-d.md.

### Claims and evidence

- The developer describes scoring targets using future production, travel time, potential reinforcement, and counterattack risk rather than current unit counts alone. A pure inexpensive forecast is reused across many candidate decisions. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-how-the-bot-in-mushroom-wars-2-works-forecasting-openings-and-honest-d.md)
- Authored randomized openings bridge early-game weaknesses; synchronized attacks schedule departures backward from a common arrival time. Difficulty tuning changes perception/reconsideration delay while multiplayer onboarding bots avoid the campaign resource advantages. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-how-the-bot-in-mushroom-wars-2-works-forecasting-openings-and-honest-d.md)
- A replay-trained ability-use network was abandoned after unsatisfactory results. Forecast-based utility and filtered short simulations are proposed middle options, not demonstrated universal replacements for learned policies. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-how-the-bot-in-mushroom-wars-2-works-forecasting-openings-and-honest-d.md)

### Explicit relationships

Bot planning uses future-state estimates; fair difficulty depends-on observable delay and player expectations; short simulation depends-on deterministic rules. See [[realtime-game-network-protocol-design]].

### Decision and quality notes

Single developer production account. Reaction distributions and reinforcement shares are suggested tuning values, not measured human norms. Sample forecast omits full game rules and candidate safety checks. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which bot playtests verify forecast accuracy, opening variety, reinforcement assumptions, synchronized arrival, perceived fairness, and decision cost on the weakest target? See [[indexes/gaps]].


## 2026-11-01: Editor inference trades package isolation against GPU lifecycle and memory work

### Typed entities

project: Sound Finder; library: ONNX Runtime; concept: compute shader; concept: GPU buffer pool; concept: domain reload; concept: editor budget. file: raw/2026-10-31-rss-running-neural-networks-in-a-unity-editor-tool-with-compute-shaders.md.

### Claims and evidence

- Sound Finder describes a C#/HLSL editor-only inference runtime to avoid shipping runtime/native dependencies into customer builds. It compares intermediate stages against external references before timing kernels; it explicitly did not benchmark Unity Sentis. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-running-neural-networks-in-a-unity-editor-tool-with-compute-shaders.md)
- The author reports command-buffer batching increased live pooled buffers and slowed diffusion/decoding, while attempted half-precision math failed to improve the tested DX11/DX12 paths. Quantized disk weights can expand back to full GPU precision, so smaller downloads do not imply smaller resident GPU use. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-running-neural-networks-in-a-unity-editor-tool-with-compute-shaders.md)
- Editor responsiveness uses main-thread GPU queues, per-update time slices, asynchronous readbacks, and disposal on domain reload. The optional Stable Audio path still has visible blocking stages. Model redistribution and optional-download licensing remain separate package concerns. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-running-neural-networks-in-a-unity-editor-tool-with-compute-shaders.md)

### Explicit relationships

Editor inference depends-on numerical reference checks, graphics backend, buffer lifetime, reload cleanup, and UI budgets. See [[edge-ai-and-ai-infrastructure-2026]].

### Decision and quality notes

Single asset-author account tested on Windows and a laptop RTX 4060; timing/correlation claims are not general correctness or speed guarantees. Do not infer legal clearance or a faster Sentis alternative. No model was downloaded or executed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which editor/backend tests verify model-stage error tolerances, peak/resident GPU memory, pending readbacks, reload cleanup, UI responsiveness, and selected weight redistribution terms? See [[indexes/gaps]].


## 2026-11-01: Production limits need real content and weakest-device validation

### Typed entities

project: Mushroom Wars 2; concept: renderer capacity; concept: allocation-free battle; concept: baked path; concept: guest identity. file: raw/2026-11-01-rss-220-000-units-instead-of-4-000-and-other-production-stories-from-mushr.md.

### Claims and evidence

- The developer reports an old unit-capacity formula combined with off-map content and rendering layers to reserve/process about 220,000 units. Correcting capacity and drawing only active particles repaired the low-end memory problem; build-time map-capacity validation is proposed prevention. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-220-000-units-instead-of-4-000-and-other-production-stories-from-mushr.md)
- The same account describes pooled allocation-free battles with GC disabled and collection between battles, plus editor-baked static-map spline paths. A missed allocation can exhaust memory with GC disabled, and prebaked routes do not generalize to dynamic worlds. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-220-000-units-instead-of-4-000-and-other-production-stories-from-mushr.md)
- An iOS guest-progress incident is attributed to reinstall removing PlayerPrefs and changing a device identifier; Keychain storage reportedly stopped the complaints. The account also notes developer-account transfer can disrupt access. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-rss-220-000-units-instead-of-4-000-and-other-production-stories-from-mushr.md)

### Explicit relationships

Content growth caused a capacity failure; runtime stability depends-on measured allocation and memory bounds; account recovery depends-on durable identity beyond disposable preferences.

### Decision and quality notes

Single developer retrospective; reported capacities and timing are project-specific. Do not treat GC disabling as a default, Keychain persistence as guaranteed across lifecycle/transfer, or a stored identifier as proof of authentication. Native platform evidence is still required. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which weakest-device/content checks verify computed capacities, active draw counts, battle allocations, baked-path validity, and guest recovery across reinstall and account transfer? See [[indexes/gaps]].


## 2026-11-02: Memory diagnosis must retain metric and sampling boundaries

### Typed entities

project: GameOptim GOT Online; project: Unity; concept: GPU PSS; concept: resource snapshot; concept: reserved managed heap; concept: sampling overhead. file: raw/2026-11-02-rss-how-can-you-tell-whether-a-unity-crash-is-from-gpu-memory-resource-foo.md.

### Claims and evidence

- GameOptim describes separate views for driver-reported GPU memory, resource inventory, and reserved managed-heap capacity. These are diagnostic views with potentially overlapping accounting, not proven disjoint quantities to sum; reserved capacity alone does not establish a retained-object leak. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-how-can-you-tell-whether-a-unity-crash-is-from-gpu-memory-resource-foo.md)
- The vendor says Android 10/11 GPU PSS refreshes on a five-minute cadence and detailed Resource-mode totals are a simulated 60-frame-step sum. Manual Dumps claim full current-frame resource detail, while periodic samples are partial. These tool/platform claims need validation before attributing a spike to one frame. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-how-can-you-tell-whether-a-unity-crash-is-from-gpu-memory-resource-foo.md)
- The account describes managed-heap collection for IL2CPP builds on Unity 2019.4+ with Script Debugging, using retained-object/allocation-path views. Resource mode combined with Overview adds stutter and lower frame rate, so diagnostic runs are unsuitable as unqualified gameplay-performance baselines. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-rss-how-can-you-tell-whether-a-unity-crash-is-from-gpu-memory-resource-foo.md)

### Explicit relationships

Memory diagnosis uses metric provenance and depends-on sampling resolution, retained-object evidence, build mode, and device crash logs. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Promotional vendor tutorial flagged for overly absolute independent-pool and crash-cause language. Its Mono terminology on IL2CPP is a reporting label, not proof of the actual backend/runtime. The five-minute OS assertion and allocation details were not independently verified. No SDK installation, device test, dump upload, or crash reproduction occurred. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which device/build/driver tests correlate GPU accounting, resource snapshots, reserved versus live managed memory, kill logs, sample cadence, and diagnostic overhead without double-counting or treating capacity as a leak? See [[indexes/gaps]].


## 2026-11-02: Unity import presets are profiling hypotheses with platform constraints

### Typed entities

project: Unity; library: Addressables; concept: import preset; concept: CPU-readable asset copy; concept: mip streaming; concept: upload buffer. file: raw/2026-11-02-web-configuring-your-unity-project-for-stronger-performance.md.

### Claims and evidence

- Unity recommends platform-specific import overrides, Presets, and AssetPostprocessor audits for textures, meshes, and audio, plus pruning unsupported graphics APIs, architectures, quality levels, and unused hierarchy/mesh data. IL2CPP trades potential runtime gains against slower builds; frame targets trade responsiveness against device power and thermal limits. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-configuring-your-unity-project-for-stronger-performance.md)
- The guide distinguishes mesh import compression, primarily affecting disk size, from vertex compression that can affect runtime data, and notes override interactions. Read/Write asset copies, excess texture dimensions, unnecessary mipmaps, and large resource sets are candidates to measure rather than unconditional settings to disable for every runtime use. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-configuring-your-unity-project-for-stronger-performance.md)
- Texture/mip streaming and async upload buffering trade memory, CPU, and loading stalls; Addressables can separate initial download from later content delivery. Those mechanisms require measured lifetime/budget behavior and do not automatically guarantee fewer total resident bytes or a single draw call. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-configuring-your-unity-project-for-stronger-performance.md)

### Explicit relationships

Import policy uses platform presets and depends-on actual asset access, target format support, renderer batching, and measured memory/loading. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Official evergreen guide with no publication/version baseline. Flag its ATSC spelling, dated device examples, broad power-of-two and atlas claims, and absolute ring-buffer lifetime wording as requiring version/platform verification. Treat recommendations as profiling candidates; no universal compression support, 26-fold saving, or IL2CPP speedup is inferred. No Unity settings or assets changed. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which target-device captures compare import presets, readable-copy needs, compression overrides, actual batching, upload-buffer lifetime, mip budgets, Addressables unload behavior, thermals, and visual quality? See [[indexes/gaps]].


## 2026-11-05: Live game configuration needs compatibility, rollback, and bounded asset delivery

### Typed entities

project: Ares Interactive; project: Baseball Hits 26; project: The Walking Dead Aftermath; library: Unity Addressables; library: AssetBundles; concept: versioned remote configuration; concept: save migration. file: raw/2026-11-05-rss-how-ares-interactive-runs-live-ops-without-waiting-on-client-updates.md.

### Claims and evidence

- The Baseball Hits 26 team describes validated, logged, versioned configuration domains with staging, rollback, segmentation, and scheduled events. Addressables deliver optional stadium bundles while a default stadium ships locally; shared assets avoid repeated download data. These are reported team practices rather than measured universal live-ops gains. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-how-ares-interactive-runs-live-ops-without-waiting-on-client-updates.md)
- Swift Games separates client-compatible remote configuration bundles, versioned saves with migration chains, and server time from code/art that require a build. Its Addressables groups handle feature loading and memory; remote live data instead uses a separate platform-specific AssetBundles pipeline with hashes, checksums, and a minimum compatible client version. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-how-ares-interactive-runs-live-ops-without-waiting-on-client-updates.md)
- Scoped contexts own assets/subscriptions and release them at teardown; plain C# logic enables tests outside the Engine. CI distinguishes development/live identities and fails uploads on missing configuration. Both accounts combine simulator layout checks with physical-device and connectivity testing. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-rss-how-ares-interactive-runs-live-ops-without-waiting-on-client-updates.md)

### Explicit relationships

Safe live updates depend-on version compatibility, reversible configuration, save migration, and environment identity; feature lifetime uses explicit asset ownership. See [[gamedev-production-and-community-signals]] and [[realtime-game-network-protocol-design]].

### Decision and quality notes

Unity-published team interviews. Stadium delivery and Swift live-data delivery are different pipelines; neither proves arbitrary remote code/art updates. Reported turnaround times do not establish an SLA. Checksums alone are not evidence of authenticated content. Simulator results do not replace devices. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which live-update tests prove client-version rejection, authenticated bundles, rollback and feature shutdown, save migrations, environment separation, teardown, and weakest-device offline recovery? See [[indexes/gaps]].

## 2026-11-07: SEED profiles player-built scenes and separates PC batching from mobile memory

### Typed entities

project: SEED; project: Klang Games; project: Unity 6.3; library: URP; library: Addressables; concept: GPU Resident Drawer; concept: Mesh LOD. file: raw/2026-11-07-rss-how-seed-renders-a-world-players-never-stop-building.md.

### Claims and evidence

- The Unity interview describes a server-authoritative simulation with a rendering client, modular buildings batched through BatchRendererGroup/jobs/Burst, and custom features within URP. Close-up object-ID render-target picking adds nearby tap choices on mobile; wider views switch to physics queries. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-how-seed-renders-a-world-players-never-stop-building.md)
- Restored live-world snapshots exposed PC render-thread costs: animated LOD cross-fading kept objects off GPU Resident Drawer instancing in the reported setup. Disabling the animated transition while retaining manually set cross-fades restored the intended path; SRP batching and instanced draws are different mechanisms. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-how-seed-renders-a-world-players-never-stop-building.md)
- Mobile work instead found duplicated textures/material dependencies and oversized collections via memory snapshot diffs. Per-platform Addressables provide simpler assets under the same load code; the team reports replacing mobile LOD Groups with Mesh LOD to reduce resident geometry and authoring work. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-how-seed-renders-a-world-players-never-stop-building.md)

### Explicit relationships

Rendering capacity depends-on realistic content, actual draw paths, platform-specific memory, and picking behavior; profiling uses restored world snapshots. See [[procedural-world-persistence]] and [[realtime-game-network-protocol-design]].

### Decision and quality notes

Vendor-published team interview. Specific version/scene findings do not establish universal LOD incompatibility or guaranteed savings. Restored player data needs privacy controls before reuse; no snapshot, Editor session, device test, or asset change occurred. Gameplay feel and memory limits still require target hardware. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which sanitized world fixtures verify actual instancing under LOD transitions, picking at both zoom levels, mobile tap disambiguation, duplicate dependencies, resident geometry, and weakest-device frame/memory budgets? See [[indexes/gaps]].

## 2026-11-09: Stutter diagnosis needs correlated GPU and thread evidence

### Typed entities

project: Unity; project: GameOptim GOT Online; concept: cycles per pixel; concept: memory traffic; concept: thread wait; file: raw/2026-11-08-rss-how-do-you-tell-whether-a-unity-stutter-is-from-gpu-shader-cost-bandwi.md.

### Source-backed claims

- GameOptim combines cycles/pixel, per-frame GPU read/write volume and a CPU timeline to distinguish candidate shader, memory-traffic and blocking bottlenecks. Its GPU counters require supported Mali chips; missing data means unavailable rather than zero. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-how-do-you-tell-whether-a-unity-stutter-is-from-gpu-shader-cost-bandwi.md)

superseded-by: [qualified current scope](#resolution-2026-11-19-gpu-coverage); timestamp: 2026-11-19T07:32:28-05:00; reason: The November 17 capture reports some Adreno and PowerVR support in addition to Mali; supersedes availability only, preserving the earlier article and diagnostic caveats.
- The described timeline covers the main thread plus at most four subthreads. Same-frame correlation and repeated scene measurements guide controlled optimization, but averaged counters and a limited timeline cannot establish causation or rule out other threads, compilation, CPU work or I/O. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-rss-how-do-you-tell-whether-a-unity-stutter-is-from-gpu-shader-cost-bandwi.md)

### Explicit relationships

Stutter attribution depends-on supported counters, shared timing, representative workload and before/after experiments. Timeline waits can coexist with GPU backpressure; see [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Promotional vendor tutorial, not a HoneyDrunk trace. Decisive high-cycles/idle-thread wording and the claim that Timeline is the only way to see blocking are retained only as limited heuristics. Per-frame bytes need a time denominator to become a bandwidth rate. No universal threshold, battery result or device acceptance follows. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which supported-device capture correlates GPU counters, byte/time units, complete thread waits, thermals and a controlled change to distinguish shader cost from memory traffic and blocking? See [[indexes/gaps]].

## 2026-11-11: Long-lived 3D assets need provenance, variants and dependency ownership

### Typed entities

project: Unity Asset Manager; library: Unity Addressables; concept: digital twin; concept: asset provenance; concept: component variant; decision: reuse eligibility. file: raw/2026-11-11-rss-10-teams-3-programs-and-7-years-efficiently-managing-3d-assets-in-defe.md.

### Claims and evidence

- The i3 Corps account describes maintaining equipment models across many applications and years of CAD/photogrammetry revisions. Common component baselines plus variant-specific changes reduce repeated modeling and validation; provenance is needed to identify what a new engineering input supersedes. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-10-teams-3-programs-and-7-years-efficiently-managing-3d-assets-in-defe.md)
- The team reports using Addressables catalogs, on-demand loading and local caching to share models across applications on constrained classroom machines. This is an account of their configured pipeline, not proof that arbitrary catalogs or builds automatically deduplicate every asset. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-10-teams-3-programs-and-7-years-efficiently-managing-3d-assets-in-defe.md)
- Asset ownership and data classification govern reuse and permitted storage. The team moved from a bespoke catalog toward Unity Asset Manager, while precise change propagation through volatile dependency chains remains work in progress. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-10-teams-3-programs-and-7-years-efficiently-managing-3d-assets-in-defe.md)

### Explicit relationships

Asset reuse depends-on provenance, ownership and variant compatibility; training applications use shared catalogs. See [[technical-art-community-and-talent-signals]] and [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Vendor-hosted customer account, not an independent storage benchmark or compliance certification. Government-specific controls are context, not a HoneyDrunk deployment requirement. Preserve license/ownership and dependency evidence before adopting a shared library; no protected model or personal contact detail is copied. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which representative asset catalog verifies source provenance, ownership, classification, variant dependencies, actual cross-build deduplication and rollback when shared components change? See [[indexes/gaps]].


## 2026-11-12: SEED recapture preserves scene-specific rendering evidence

### Typed entities

project: SEED; project: Klang Games; project: Unity 6.3; library: URP; library: Addressables; concept: GPU Resident Drawer; concept: Mesh LOD. file: raw/2026-11-12-rss-how-seed-renders-a-world-players-never-stop-building.md.

### Claims and evidence

- The November 12 recapture repeats the same Unity interview: restored player-built scenes exposed animated LOD-crossfade instancing loss on PC, while mobile work emphasized duplicate dependencies and resident geometry. The team's per-platform Addressables and Mesh LOD choices remain workload-specific evidence, not universal compatibility or savings guarantees. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-rss-how-seed-renders-a-world-players-never-stop-building.md)

### Explicit relationships

Profiling uses realistic restored worlds; platform acceptance depends-on actual draw paths, picking behavior and device memory. See [[procedural-world-persistence]].

### Decision and quality notes

Same publisher/interview as November 7; extra images, captions and marketing do not add independent confirmation. Existing sanitized-scene/device validation gap retained. No player snapshot, Editor or device was accessed. Source-specific claims remain provisional; recaptures and derived queries add no independent support.


## 2026-11-19: Live upgrades need retained-save and content compatibility evidence

### Typed entities

project: Unity 6 LTS; project: Addressables; concept: upgrade baseline; concept: save compatibility; concept: content catalog compatibility; file: raw/2026-11-16-rss-unity-6-lts-upgrade-notes-what-to-audit-before-you-migrate-a-live-proj.md.

### Claims and evidence

- Juego Studios recommends a scoped upgrade branch, clean-checkout build, pre-upgrade frame/memory/load/build baselines, package/native-SDK inventory and pipeline-specific rendering checks. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-unity-6-lts-upgrade-notes-what-to-audit-before-you-migrate-a-live-proj.md)
- The checklist includes old saves on new clients, cached bundles/catalogs, supported older clients, platform toolchains, install-over-old and purchase restore where relevant. Screenshots and weakest-device regressions are separate from compilation. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-unity-6-lts-upgrade-notes-what-to-audit-before-you-migrate-a-live-proj.md)

### Explicit relationships

Upgrade confidence depends-on retained data, catalogs, platforms and measured baselines. See [[procedural-world-persistence]] and [[gamedev-production-and-community-signals]].

### Decision and quality notes

Commercial practitioner checklist, not Unity release documentation or an executed regression pass. Pipeline/version details need owning documentation. No Editor, save or asset changed. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which retained-save/catalog fixtures and target-device baselines prove an engine upgrade preserves old clients, cached content, install-over-old and purchase restoration? See [[indexes/gaps]].


## 2026-11-19: GPU counters depend on architecture and capture conditions

### Typed entities

project: GameOptim GOT Online; concept: Mali; concept: Adreno; concept: PowerVR; concept: texture cache miss; concept: thermal throttling; file: raw/2026-11-17-rss-can-you-compare-gpu-counter-data-across-mali-adreno-and-powervr-device.md.

### Claims and evidence

- The newer GameOptim capture reports counters on some Mali, Adreno and PowerVR chips, extending earlier Mali-only coverage. Definitions and support vary; missing data is not zero and raw counters are not interchangeable across devices. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-can-you-compare-gpu-counter-data-across-mali-adreno-and-powervr-device.md)
- Mali queue ratios, Adreno frequency/cache metrics and PowerVR modules are profiler-specific guidance. The 15-percent cache-miss target is a vendor recommendation. Frequency decline alone does not prove thermal causation, nor absent non-base-level samples prove disabled mipmaps. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-can-you-compare-gpu-counter-data-across-mali-adreno-and-powervr-device.md)
- The capture warns that USB/charging distorts its power readings. Repeated same-device measurements need controlled scene, instrumentation, clock/thermal state and power setup. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-can-you-compare-gpu-counter-data-across-mali-adreno-and-powervr-device.md)

### Explicit relationships

Counter interpretation depends-on chip support, definitions and capture state; diagnosis uses correlated evidence. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Promotional profiler guide, no device trace or hardware-vendor cross-check. Absolute diagnostic language is treated as hypotheses. New coverage supersedes dated Mali-only availability; the existing stutter-correlation gap remains. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation.


## 2026-11-19: Unity CLI 1.0 promises stable automation contracts

### Typed entities

project: Unity CLI 1.0; library: com.unity.pipeline; project: Unity Hub; concept: readiness; concept: dialog handling; concept: JSON contract; file: raw/2026-11-17-rss-the-unity-cli-1-0-is-here.md.

### Claims and evidence

- Unity announces CLI/Pipeline 1.0 out of beta with unified listing/stream JSON, nonprompting CI, readiness/dialog/error states and project-pinned version ranges. It promises 1.x command/flag/output compatibility with deprecation time. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-the-unity-cli-1-0-is-here.md)
- The post describes live-Editor builds, audits, skill setup/sync, cached docs and CLI rollback. Build Server licensing is described as extended to automation; the Linux containerized Editor and further agent services remain coming soon. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-rss-the-unity-cli-1-0-is-here.md)

### Explicit relationships

Automation uses CLI/Pipeline; completion depends-on readiness, exit state and task evidence. See [[ai-assisted-game-development-pipelines]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

First-party release announcement; usage, licensing and compatibility are dated vendor statements, not local acceptance. No install, Editor, build or cloud setup performed. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which pinned CLI/Pipeline suite verifies JSON, busy/dialog/network errors, CI behavior, live-Editor artifacts and platform/license eligibility? See [[indexes/gaps]].


<a id="resolution-2026-11-19-gpu-coverage"></a>

### Coverage resolution: later profiler support supersedes Mali-only scope

The November 9 claim remains as an account of its source. For the later reported product scope, select the November 17 vendor capture covering some Mali, Adreno and PowerVR chips. Recency and explicit architecture coverage favor the newer account; neither proves support for a particular device. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [newer source](../raw/2026-11-17-rss-can-you-compare-gpu-counter-data-across-mali-adreno-and-powervr-device.md)


## 2026-11-19: Remote content updates depend on the shipped player contract

### Typed entities

project: Unity Addressables; concept: content state file; concept: client-versioned catalog; concept: shader stripping; concept: CDN rollback; file: raw/2026-11-19-rss-shipping-a-unity-content-update-without-a-full-store-release-an-addres.md.

### Claims and evidence

- The checklist limits remote content to assets/data compatible with code and types already shipped, retains each release content-state baseline and separates bundle groups by update cadence. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-shipping-a-unity-content-update-without-a-full-store-release-an-addres.md)
- Actual release clients need shader/type validation, size/download failure handling and oldest-supported-client tests. Versioned catalogs and retained bundles enable planned rollback, but caches and locally persisted state still need verification. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-shipping-a-unity-content-update-without-a-full-store-release-an-addres.md)

### Explicit relationships

Remote delivery depends-on player compatibility and immutable release baselines; rollback uses retained catalogs/bundles. See [[procedural-world-persistence]] and [[gamedev-production-and-community-signals]].

### Decision and quality notes

Commercial practitioner checklist, not verified engine/store policy or a content release. A catalog pointer change does not alone prove complete rollback. No build, asset or CDN changed. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which actual release/oldest-client rehearsal checks content-state identity, missing types/shaders, flaky downloads, cache invalidation and rollback after persisted state changes? See [[indexes/gaps]].

## 2026-11-20: Remote touch testing preserves transitions independently of video

### Typed entities

project: HyperSonic Remote; project: Unity; library: HyperSonicReceiver; concept: touch phase queue; concept: input-only channel; file: raw/2026-11-20-rss-building-an-input-first-remote-for-unity-separating-the-touch-channel-.md.

### Claims and evidence

- The tool author separates UDP touch events from optional TCP/JPEG video. Input-only operation removes video processing and contention; the reported 3.6-4.2 ms one-way estimate comes from halved round-trip measurements on one quiet local network, not measured end-to-end finger-to-display latency. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-building-an-input-first-remote-for-unity-separating-the-touch-channel-.md)
- A per-finger transition queue exposes Began and Ended for at least one frame so a fast tap cannot disappear between Unity updates. The author supplies a separate touch list plus uGUI/Input System bridges rather than a general public injection path into legacy Input.touches. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-building-an-input-first-remote-for-unity-separating-the-touch-channel-.md)
- The receiver advertises Bonjour with broadcast fallback and supports a USB relay with OS prerequisites. Claimed Unity 2022.3+ compatibility and automatic startup do not establish compatibility with every input framework. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-building-an-input-first-remote-for-unity-separating-the-touch-channel-.md)

### Explicit relationships

Input forwarding uses ordered phase transitions; video delivery depends-on a separate channel. Adapter acceptance depends-on the UI/input stack. See [[realtime-game-network-protocol-design]] and [[api-testing-and-verification]].

### Decision and quality notes

Single tool-author demonstration; no app installed or device tested. Protocol latency estimates, platform compatibility and commercial terms are not local acceptance. Omitted pricing and unnecessary packet details. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which pinned receiver/device/UI-stack tests preserve rapid taps, multi-touch ordering, cancellation and reconnect behavior while measuring true input-to-render latency with video on and off? See [[indexes/gaps]].

## 2026-11-20: Indic localization depends on shaping and contextual device review

### Typed entities

project: Juego Studios; project: Unity; library: HarfBuzz; concept: Indic text shaping; concept: glyph atlas; concept: linguistic QA; file: raw/2026-11-20-rss-shipping-your-mobile-game-in-hindi-tamil-or-bengali-a-text-rendering-c.md.

### Claims and evidence

- Juego Studios distinguishes codepoint coverage from complex OpenType shaping for Indic scripts. Its checklist calls for the exact engine/UI-version text pipeline to render native-speaker-selected conjunct, vowel-mark and nukta cases across all widget types. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-shipping-your-mobile-game-in-hindi-tamil-or-bengali-a-text-rendering-c.md)
- Shaped output glyphs, embedding rights, fallback fonts, vertical padding and line breaking need separate checks. An atlas made only from source characters can miss shaping output; number grouping, numeral choice and mixed-language terminology require an explicit glossary. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-shipping-your-mobile-game-in-hindi-tamil-or-bengali-a-text-rendering-c.md)
- The author recommends contextual readability review and profiling font-atlas/fallback memory on representative low-end phones. Engine-level availability claims do not establish that a particular Unity TextMeshPro/UI configuration shapes correctly. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-shipping-your-mobile-game-in-hindi-tamil-or-bengali-a-text-rendering-c.md)

### Explicit relationships

Localization depends-on shaping, licensed glyph coverage and device-tested layout; translated strings use a shared terminology policy. See [[gamedev-production-and-community-signals]] and [[godot-2026-mobile-and-4-7-cycle]].

### Decision and quality notes

Commercial studio checklist, not independent engine certification. No fonts imported, shaping APIs selected or device screenshots accepted. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which native-speaker-approved Indic corpus and pinned UI/font/device matrix verifies shaping, cluster-safe wrapping, vertical clipping, numeric conventions, font rights and atlas memory? See [[indexes/gaps]].


## 2026-11-23: Multiplayer Services 2.5 fixes cancellation and deployment reporting

### Typed entities

library: com.unity.services.multiplayer 2.5.0; concept: ServerSessionConnector; concept: matchmaker cancellation; concept: deployment status; file: raw/2026-11-22-web-changelog-multiplayer-services-2-5-0.md.

### Claims and evidence

- The November 16 2.5.0 changelog adds dedicated-server session connectors and CLI operations when com.unity.pipeline is installed. Direct defaults listen on all interfaces and can publish the first LAN address; internet reachability requires explicit addressing and qualification. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-web-changelog-multiplayer-services-2-5-0.md)
- Matchmaker cancellation retries ticket deletion up to three times, suppresses status handling during deletion and treats missing tickets as cancelled. Exhausted deletion retries throw Unknown with the underlying error and can leave a live ticket. Authoring deployment now reports overall failure despite continuing remaining queue work, reads disk changes and rejects empty/null configs. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-web-changelog-multiplayer-services-2-5-0.md)
- The historical changelog includes removed Multiplay Hosting APIs and older pre-initialization behavior. It explicitly states hosting support was removed in 2.0.0 and later; 2.4.1 restores a null pre-initialization Instance result. Historical entries are not current support promises. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-web-changelog-multiplayer-services-2-5-0.md)

### Explicit relationships

Session automation depends-on server authorization, environment and network setup; cancellation success depends-on remote ticket deletion. See [[realtime-game-network-protocol-design]].

### Decision and quality notes

Versioned package history; no Unity Editor, service or CLI operation run. Dedicated-server connectors do not imply restoration of removed Unity Multiplay Hosting. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which pinned Multiplayer Services pilot tests cancellation/delete failures, residual tickets, CLI deployment exit status, profile switches and explicit server publish addresses? See [[indexes/gaps]].


## 2026-11-23: NGO 2.14 fixes buffer growth and late-join state consistency

### Typed entities

library: com.unity.netcode.gameobjects 2.14.0; concept: NetworkList; concept: FastBufferWriter; concept: observer visibility; concept: NetworkTime; file: raw/2026-11-23-web-unity-netcode-gameobjects-2-14-changelog.md.

### Claims and evidence

- The November 9 2.14.0 changelog fixes bitwise writes lost during FastBufferWriter growth, zero-size writer growth hangs and offset/default-length reader overrun. It also fixes tick-boundary/negative-time handling; these entries describe repaired behavior in that version, not proof of historical project exposure. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-unity-netcode-gameobjects-2-14-changelog.md)
- The release fixes late-join animation transitions, duplicate pending NetworkList changes, throttled variable updates after NetworkShow, rejected-parent transform restoration, observer-scoped scene migration, hidden-object scene placement and mixed-authority nested transforms. Session-owner promotion and derived NetworkManager lifecycle initialization also receive fixes. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-unity-netcode-gameobjects-2-14-changelog.md)

### Explicit relationships

Network consistency depends-on versioned serialization, authority and visibility transitions. See [[realtime-game-network-protocol-design]].

### Decision and quality notes

Official cumulative package changelog; historical deprecations/removals remain version-qualified. No Unity scene, packet stream or player session tested. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which pinned NGO scene/buffer suite checks growth/offset boundaries, negative ticks, late joins with unsent collections, hidden scene moves and rejected parenting under packet loss? See [[indexes/gaps]].


## 2026-11-23: Unity Physics 1.5 fixes incremental broadphase dependencies and queries

### Typed entities

library: com.unity.physics 1.5.0; library: com.unity.entities 1.5.0; concept: incremental broadphase; concept: job dependency; concept: collider blob replacement; file: raw/2026-11-23-web-unity-physics-1-5-changelog.md.

### Claims and evidence

- The September 8 1.5.0 notes set Entities dependency 1.5.0 and minimum Editor 6000.0. They fix a dropped dynamic-tree JobHandle during broadphase update, including manually invoked physics systems, and stale query state after in-place collider-blob replacement or static mesh sub-AABB changes. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-unity-physics-1-5-changelog.md)
- The release also fixes collider casting, joint-limit authoring and switching multithreaded/single-threaded static BVH updates. Simulation type changes should use PhysicsSimulationStep rather than editing SimulationSingleton directly. These DOTS package notes are distinct from built-in GameObject physics behavior. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-unity-physics-1-5-changelog.md)

### Explicit relationships

Correct physics queries depend-on complete job dependencies and updated broadphase state. See [[procedural-world-persistence]].

### Decision and quality notes

Official cumulative package history; no Editor, simulation or target-device run. An empty historical Security heading is not a vulnerability advisory or zero-findings assertion. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which exact Editor/Entities/Physics suite verifies collider replacement, static mesh edits, manual system dependencies and thread-mode switching against expected collision queries? See [[indexes/gaps]].


## 2026-11-25: Hyper Visor isolates clocks and physics worlds for a shared XR interaction model

### Typed entities

project: Hyper Visor; project: Owlchemy Labs; library: Unity PhysicsScene; library: URP; concept: world-local clock; concept: stencil portal. file: raw/2026-11-24-rss-tearing-through-reality-the-tech-behind-hyper-visor-on-xreal-aura.md.

### Claims and evidence

- Owlchemy describes separate player, gameplay and pause physics worlds coordinated by a GameModule, with scene-handle world lookup, world-owned spawning and clocks. FixedUpdate orders logic and explicit PhysicsScene.Simulate calls; timeScale is reserved for device-focus transitions, so pause targets can stay interactive while gameplay stops. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-tearing-through-reality-the-tech-behind-hyper-visor-on-xreal-aura.md)
- A common energy-stream sphere/raycast targets gameplay and UI, while stencil masks separate rendered worlds. Runtime-parsed level scripts and prefab reloads shorten iteration. The team reports roughly 100 rigidbodies and about 7 ms app time on XREAL AURA, developed on Unity 6.2 and shipped on 6.5; those are case-specific observations. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-tearing-through-reality-the-tech-behind-hyper-visor-on-xreal-aura.md)

### Explicit relationships

Pause isolation depends-on world-local time and simulation ownership; XR legibility uses device-specific display/FOV tests. See [[procedural-world-persistence]] and [[game-camera-systems]].

### Decision and quality notes

Primary developer account hosted by Unity, not a reproduced performance result or generic XR recipe. Quest aspect-ratio cropping was comparatively tuned and does not replace target-glasses testing; no headset run occurred. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which target-device XR fixture verifies world clocks, pause/resume, focus recovery, multi-world queries, stencil correctness and bright-background/FOV readability? See [[indexes/gaps]].


## 2026-11-25: Unite Tokyo recap separates CLI availability from Unity 7 and Pipeline plans

### Typed entities

project: Unity CLI 1.0; project: Unity 7; project: Unity Pipeline API; concept: ECS for All; concept: neural texture compression; project: Unity Fellowship. file: raw/2026-11-25-rss-unite-tokyo-2026-keynote-recap-built-for-the-speed-of-your-ideas.md.

### Claims and evidence

- The keynote recap reports CLI 1.0 generally available with official agent plugins, while Pipeline API remains beta with GA planned for 2027. Unity 7's ECS/GameObject integration and Inspector editing are forward-looking; neural texture compression is experimental for 6.7 LTS with fuller release planned for 7. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-unite-tokyo-2026-keynote-recap-built-for-the-speed-of-your-ideas.md)
- Atrio demonstrations illustrate Surface Cache GI, neural texture memory savings and graphics-backend gains, but do not establish project-independent performance. Asset Library expands individual asset discovery, with materials/animations/sounds still coming soon in this recap; source-specific service stages must be checked separately. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-unite-tokyo-2026-keynote-recap-built-for-the-speed-of-your-ideas.md)

### Explicit relationships

Roadmap interpretation depends-on feature-specific release stages; automation uses CLI while Pipeline and engine futures retain distinct gates. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Vendor keynote recap dated November 17, retrospectively captured. Same-origin CLI coverage adds no independent support beyond existing 1.0 announcement. Fellowship funding/application and hardware schedules are dated announcements, not verified current opportunities or device acceptance. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which pinned Unity/CLI/Pipeline feature matrix verifies released versus beta/experimental capabilities and representative rendering/import behavior before relying on keynote demonstrations? See [[indexes/gaps]].


## 2026-11-27: Prebaked severance trades asset memory for predictable event timing

### Typed entities

project: THE IRONY; project: SYLOPON; library: Unity; concept: skinned mesh; concept: Marching Cubes; concept: BVH; decision: precompute timing-sensitive geometry; file: raw/2026-11-26-rss-creating-realistic-dismemberment-gore-effects-in-unity.md.

### Claims and evidence

- The developers describe baking cut meshes and surface-search structures in the Editor, then pooling severed parts and copying the current bone pose before physics begins. This avoids variable runtime-cut completion latency at scripted execution moments, at the cost of authoring work and stored meshes. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-creating-realistic-dismemberment-gore-effects-in-unity.md)
- Their spray renderer combines a decaying pressure curve with heartbeat modulation, reconstructs dense particles through a compute-shader density grid and Marching Cubes, and uses a tube surface for thin streams below grid resolution. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-creating-realistic-dismemberment-gore-effects-in-unity.md)
- Persistent stains accumulate brush density in lightmap-UV masks; world-space brush influence and an Editor-built static-surface BVH limit affected surfaces, with per-surface batching. The account describes persistence during a playthrough, without establishing save/reload serialization. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-creating-realistic-dismemberment-gore-effects-in-unity.md)

### Explicit relationships

Event timing depends-on prebaked meshes; stain recording uses spatial filtering and accumulated masks. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

First-person production interview, no profiler traces, hardware budget or independent Unity reproduction. Rendering detail is a candidate technique rather than a universal performance claim. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which target-device scene verifies pose transfer, thin-stream continuity, UV seams, stain accumulation memory and save/reload behavior within a measured frame budget? See [[indexes/gaps]].


## 2026-11-27: UnGodly reports a shared rendering base with platform-specific work

### Typed entities

project: UnGodly; project: Azra Games; library: Unity 6.3 LTS; library: URP; library: Addressables; concept: responsive combat; file: raw/2026-11-26-rss-the-gods-are-dead-but-not-forever-inside-azra-games-ungodly.md.

### Claims and evidence

- Azra describes Unity 6.3 LTS, URP Forward+, mixed baked/real-time lighting and Addressables as its shared technical foundation. Rendering, memory and content-delivery choices are balanced against readable real-time party combat. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-the-gods-are-dead-but-not-forever-inside-azra-games-ungodly.md)
- The developer reports mobile, Mac, PC and spatial-device support, with adaptive fold/orientation work and up-to-60-FPS performance on selected phones. The article also says interface orientation support is still expanding; the report does not establish equivalent behavior across all devices or screens. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-the-gods-are-dead-but-not-forever-inside-azra-games-ungodly.md)
- The design framing favors meaningful short sessions and character relationships alongside deeper play. These are product intentions and a promotional developer account, not retention, monetization fairness or user-satisfaction evidence. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-rss-the-gods-are-dead-but-not-forever-inside-azra-games-ungodly.md)

### Explicit relationships

Cross-platform development uses a shared engine; acceptance depends-on device-specific controls, layouts, content and performance. See [[gamedev-production-and-community-signals]].

### Decision and quality notes

Developer guest post on the engine vendor site. Device/release and FPS statements remain dated source claims; no store listing, build or physical device was tested. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which supported-device build matrix verifies combat readability, sustained frame/memory cost, fold/orientation transitions, input parity and content-update recovery? See [[indexes/gaps]].


## 2026-11-27: Stateful native workers distinguish observations from recoverable checkpoints

### Typed entities

project: SOKYU; project: CFAST 7.7.7; library: DASSL; library: Unity; concept: single in-flight request; concept: accepted observation; concept: worker generation; file: raw/2026-11-27-rss-cfast-unity-dev-report-4-building-a-stateful-fortran-fire-simulation-w.md.

### Claims and evidence

- The developer describes a pinned CFAST derivative running as a separate Fortran process, retaining solver and physical state across sequential STEP boundaries. Input changes can rebase/reinitialize numerical history while retaining accepted physical state; snapshots expose selected observations rather than a complete restart checkpoint. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-cfast-unity-dev-report-4-building-a-stateful-fortran-fire-simulation-w.md)
- Requests carry run/generation/model identity, step sequence and time bounds; entire input batches are validated before mutation. Results are published by close-and-rename on the same filesystem, then independently validated and accepted by the Unity session owner. Atomic publication does not imply crash durability. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-cfast-unity-dev-report-4-building-a-stateful-fortran-fire-simulation-w.md)
- The described integration allows one native request in flight, separates frame/game/solver/polling time, rejects retired-session updates and owns worker/log/workspace cleanup. Reported Stage02 tests apply to supported macOS ARM64 modes, not Windows, LAN, real-time deadlines, scientific validation or automatic full-state restoration. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-cfast-unity-dev-report-4-building-a-stateful-fortran-fire-simulation-w.md)

### Explicit relationships

Continuous simulation depends-on native state ownership; gameplay uses validated observations; recovery depends-on a separate checkpoint design. See [[distributed-systems-patterns]].

### Decision and quality notes

Developer report with code excerpts and self-reported test/review totals. No worker compiled, process started, Unity test run or fire-engineering accuracy assessment occurred. Model hashes identify artifacts rather than physical correctness. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which pinned worker test covers malformed batches, stale generations, timeout/late results, atomic publication, shutdown, input-change continuity and explicit unsupported restart/platform paths? See [[indexes/gaps]].


## 2026-11-27: Singleton seams improve testability without proving lifecycle safety

### Typed entities

project: Unity; library: NUnit; concept: adapter; concept: capability interface; concept: facade; concept: Awake order; file: raw/2026-11-27-rss-gamemanager-is-a-singleton-and-cannot-be-touched-handling-dependencies.md.

### Claims and evidence

- The tutorial proposes three scoped seams around a legacy GameManager: a narrow adapter for new code, small capability interfaces when the singleton may be changed, and extracted pure C# services behind compatible facade methods. These avoid requiring a full DI-framework rewrite to test domain logic. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-gamemanager-is-a-singleton-and-cannot-be-touched-handling-dependencies.md)
- Pure calculations can use injected fakes without loading a scene. That verifies domain behavior separately from the production adapter, which still depends on singleton availability, Unity object lifetime, initialization order and event-subscription cleanup. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-gamemanager-is-a-singleton-and-cannot-be-touched-handling-dependencies.md)
- Static-review inference: the shown ScoreService lazy property initializes a service only after a GameManager instance is reachable. Instance is assigned inside GameManager.Awake, so GameManager.Instance.AddScore from an earlier Awake can still dereference null; unchanged legacy code also does not imply zero integration regression risk. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-gamemanager-is-a-singleton-and-cannot-be-touched-handling-dependencies.md)

### Resolved source interpretation

Preserved source framing (paraphrased): lazy initialization guarantees safety regardless of Awake order, and no legacy edits mean zero regression risk. [source](../raw/2026-11-27-rss-gamemanager-is-a-singleton-and-cannot-be-touched-handling-dependencies.md)

superseded-by: [qualified interpretation](#resolution-2026-11-27-22); timestamp: 2026-11-27T09:11:57-05:00; reason: source property and Awake assignment provide direct counterevidence to the unconditional guarantee.

<a id="resolution-2026-11-27-22"></a>

Selected interpretation: the lazy member cannot make the static Instance reference exist; initialization and integration still require lifecycle tests. This is bounded static/source review, not executed runtime verification.

### Explicit relationships

Testable domain logic uses narrow dependencies; safe facade integration depends-on explicit singleton/bootstrap lifetime. See [[ai-assisted-software-practice]].

### Decision and quality notes

Practitioner tutorial with illustrative tests, not executed Unity validation. Flagged misleading initialization and zero-risk wording; no production code copied or changed. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which Unity lifecycle tests cover callers before manager Awake, duplicate/destroyed managers, scene changes, domain-reload settings, adapter availability and subscription cleanup? See [[indexes/gaps]].


## 2026-11-28: Prototype boundaries separate domain rules from scene lifetime

### Typed entities

project: Unity; library: NUnit; concept: disposable architecture; concept: event lifetime; concept: MonoBehaviour bridge; decision: test domain and lifecycle separately; file: raw/2026-11-28-rss-2-week-deadline-where-does-clean-architecture-fit.md.

### Claims and evidence

- The practitioner proposes a small orchestration singleton, focused components, event-driven presentation and pure C# domain rules behind a weapon interface. A reusable base is an option for repeated needs; its timing/ROI matrix is opinion, not measured delivery evidence. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-2-week-deadline-where-does-clean-architecture-fit.md)
- The sample constructs the model in PlayerBridge.Awake and subscribes only when UIHealthView.OnEnable finds it. Static-review inference: if the view enables before that model exists, it can remain unsubscribed until re-enabled; the example also does not publish initial health. Pure-model NUnit examples do not exercise scene initialization or destroyed-object behavior. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-2-week-deadline-where-does-clean-architecture-fit.md)

### Explicit relationships

UI presentation depends-on an initialized model and balanced event subscriptions; domain tests use narrow weapon dependencies. See [[ai-assisted-software-practice]].

### Decision and quality notes

Illustrative tutorial; no Unity or NUnit run. Flagged lifecycle assumptions and unsupported schedule guarantees. Singleton advice is a prototype tradeoff, not a new studio rule. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which scene tests verify view-before-model initialization, initial health display, disable/re-enable, model replacement and destruction without stale subscriptions? See [[indexes/gaps]].


## 2026-11-28: Smoke rendering reuses accepted state while preserving required updates

### Typed entities

project: SOKYU; project: CFAST; library: Unity; concept: accepted simulation state; concept: volumetric smoke; concept: mesh reuse; concept: component timing; file: raw/2026-11-28-rss-cfast-unity-dev-report-3-from-fire-simulation-to-real-time-smoke-rende.md.

### Claims and evidence

- Report #3 separates compartment smoke volumes driven by layer heights/optical density from opening particles driven by signed transport, density, geometry and source-layer optical state. Closing a transport path or setting flow to zero does not erase accumulated smoke or existing particles. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-cfast-unity-dev-report-3-from-fire-simulation-to-real-time-smoke-rende.md)
- The author reports pixel-matching indoor smoke across three modes under matched layer/camera/stage inputs (150 images, nine executions). Earlier differing door conditions changed simulation inputs, so visible differences alone did not isolate a renderer defect. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-cfast-unity-dev-report-3-from-fire-simulation-to-real-time-smoke-rende.md)
- The first empty-particle shortcut skipped required appearance/boundary updates and was rejected. The corrected 13-empty-opening Editor measurement fell from 0.09370 ms to 0.04965 ms (0.04405 ms saved, about 47% for that operation); it is not an overall FPS or standalone-Player result. Mesh reuse requires unchanged particle and transform inputs. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-cfast-unity-dev-report-3-from-fire-simulation-to-real-time-smoke-rende.md)
- The renderer consumes accepted observations between native updates; a stalled worker cannot provide new physical state. CFAST compartment transport does not supply a detailed local CFD velocity field; FDS coupling remains exploration. This extends the already compiled Report #4 architecture without adding independent corroboration. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-rss-cfast-unity-dev-report-3-from-fire-simulation-to-real-time-smoke-rende.md)

### Explicit relationships

Smoke visualization uses accepted simulation observations; safe empty-state optimization depends-on retained boundary/appearance updates and actual particles. Report #3 complements the Report #4 worker contract above. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Single developer account, no reproduced profiling or scientific validation. Initial candidate timings remain rejected evidence; final component timing is narrowly scoped. No certified fire-prediction or training effectiveness inferred. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which pinned standalone capture verifies empty/unchanged/moving particles, boundary updates, stale worker state and matched-input visuals while measuring CPU, GPU and full-frame time separately? See [[indexes/gaps]].


## 2026-12-02: Eddie and I combines authored beats with forgiving embodied interaction

### Typed entities

project: Eddie and I; project: Unity; library: Timeline; library: Meta Movement SDK; library: CARL; concept: gesture fallback; file: raw/2026-12-01-rss-building-responsive-vr-storytelling-in-eddie-and-i.md.

### Claims and evidence

- The production account uses an embodied menu to teach interaction, then character/environment cues and progressively stronger hints to guide a linear story. Gesture training included multiple people and negative examples; retries and fallback paths prevent recognition failure from permanently blocking progress. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-building-responsive-vr-storytelling-in-eddie-and-i.md)
- Timeline sequences alternate with interactive state machines; interchangeable prop representations and shorter animation beats preserve continuity. Quill environments, Maya characters, shadow-receiving surfaces and simplified animation data address embodiment and Quest performance. Observed sessions with varied participants changed both interaction and narrative. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-building-responsive-vr-storytelling-in-eddie-and-i.md)

### Explicit relationships

Responsive narrative uses authored sequences and interaction states; gesture usability depends-on varied examples, feedback and fallback. See [[gamedev-production-and-community-signals]].

### Decision and quality notes

Vendor-hosted production interview; omitted videos and graphs prevent reconstruction of exact rigs/recognizers. No headset acceptance performed. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which headset playtest verifies diverse signing styles, failed recognition fallback, hint escalation and prop/animation transitions within sustained frame budgets? See [[indexes/gaps]].


## 2026-12-02: URP holograms combine projected patterns with complementary edge signals

### Typed entities

person: Kaz Chang; library: Unity URP; library: Shader Graph; concept: fullscreen hologram; concept: world-space projection; file: raw/2026-12-01-rss-how-to-create-hologram-effects-in-unity-urp-with-shader-graph.md.

### Claims and evidence

- The breakdown derives procedural UVs from world positions/normals, combines normal-based and color-based edge detection, and adds randomized dot masks and animated surface lines. An object mask excludes the background and adjustable thresholds control the edge detail. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-how-to-create-hologram-effects-in-unity-urp-with-shader-graph.md)
- A Global Volume Bloom override contributes the displayed glow. Written text describes a fullscreen effect without per-object material replacement, but the capture omits the actual graph/video and does not establish renderer-feature requirements, precision near degenerate projection bases or mobile cost. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-how-to-create-hologram-effects-in-unity-urp-with-shader-graph.md)

### Explicit relationships

Hologram appearance uses procedural projection, edge signals and post-processing. See [[technical-art-community-and-talent-signals]].

### Decision and quality notes

Artist explanation, not a complete runnable graph. The introduction mentions two effects, but only the captured fullscreen breakdown supports detailed claims. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which pinned URP render fixture verifies normal/color inputs, projection stability, background masks, resolution changes and Bloom/edge pass cost? See [[indexes/gaps]].


## 2026-12-02: SHIFT models full-site LiDAR coverage as a static instant

### Typed entities

project: Outsight; project: SHIFT Simulator; library: Unity; library: Job System; library: UI Toolkit; concept: LiDAR coverage; concept: sensor occlusion; file: raw/2026-12-02-rss-simulating-the-invisible-how-outsight-uses-unity-to-prove-lidar-sensor.md.

### Claims and evidence

- The production report models manufacturer-specific LiDAR rays in a large populated site, exports sensor-format recordings and uses the same perception pipeline to inspect coverage. Sensor mix, placement, orientation and crowd geometry affect blind spots. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-simulating-the-invisible-how-outsight-uses-unity-to-prove-lidar-sensor.md)
- The full-site simulator intentionally samples a static instant over several seconds; its reference scene includes more than 80,000 people. A dynamic companion tool and comparison with installed live sensors are future work. Desktop threaded ray workloads do not establish identical browser performance. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-rss-simulating-the-invisible-how-outsight-uses-unity-to-prove-lidar-sensor.md)

### Explicit relationships

Coverage estimation uses sensor ray models and populated geometry; deployment confidence depends-on live calibration. See [[robotics-foundation-models-and-embodied-ai]].

### Decision and quality notes

Vendor guest report; the broad real-time platform introduction must not be read as real-time motion simulation in SHIFT. No people/site data copied or physical deployment validated. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which calibrated sensor/site fixture compares static occlusion and exported recordings with live data and tests browser/desktop limits separately from dynamic behavior? See [[indexes/gaps]].

## Passing a texture between URP passes

Unity’s 6000.3 example uses a ContextItem to carry a texture handle between passes in one graph. The producer stores the handle, a later pass retrieves it, and Reset clears it to nullHandle. Each pass still declares its attachment. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-web-add-a-texture-to-the-frame-data-in-urp.md)

Entities: Unity URP (project), frame data (concept).

The demonstration disables pass culling to keep otherwise unused work visible. Check the real consumer with normal culling enabled.

## When a URP texture can outlive a graph

URP uses the resources declared while recording to schedule execution and remove unused passes. An internal texture belongs to one graph instance. Reuse across cameras or frames requires importing a resource whose lifetime the caller manages. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-web-introduction-to-the-render-graph-system-in-urp.md)

Entities: Unity URP (project), resource lifetime (concept).

Passing a handle in frame data does not extend the underlying allocation. Check the owner before retaining any cross-frame state. See [[unity-3d-and-realtime-vfx-patterns#Passing a texture between URP passes]].

## Authoring timed encounters with Timeline

AstralShift replaced a difficult-to-edit spawner list with Timeline tracks for a 12-minute progression before the final boss. Designers move or mute clips and inspect counts and sprites. A custom class in exported builds uses the schedule to manage spawners. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-unity-hell-maiden-timeline-roguelite-levels.md)

Entities: Hell Maiden and Unity Timeline (projects), encounter scheduling (concept).

The account describes a custom runtime. Confirm that muted tracks and overlapping events produce the intended schedule in a player build.

## Separating tile reach from light intensity

Vespertales uses a tile flood to find reachable cells, continuous light positions for intensity and sub-tile wall tests for shadows. Using the continuous position fixed visible snapping between tiles. A worker computes a shared light map. The main thread uploads it one frame later. The author measured about 8.5 ms of worker time and 0.23 ms per frame on the main thread. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-unity-vespertales-flood-fill-lighting.md)

Entities: Vespertales (project), UniTask (library), flood fill and occlusion (concepts).

The computation moved off the main thread. Test motion lag and total CPU cost before adopting the reported resolution or sampling rate.

## Preparing for CoreCLR with Unity 6.7 LTS

Unity’s December 9 announcement describes two years of LTS fixes and critical platform updates. Project Auditor flags dependencies on Mono behavior ahead of Unity 7. A new project uses fast Enter Play Mode by default and initially restricts additions to packages compliant with Unity Core Standards. Package settings remain adjustable. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-unity-6-7-lts.md)

Entities: Unity 6.7 LTS (project), Project Auditor (project), CoreCLR migration (decision).

Run the audit on a copy and test repeated Play Mode entries for retained state. The November keynote calls neural texture compression experimental for 6.7. The release overview mentions the feature without announcing a change in maturity. Retain the narrower status pending a feature-specific update. confidence: 2 sources, last-confirmed 2026-12-16 (Unity publications). [Keynote](../raw/2026-11-25-rss-unite-tokyo-2026-keynote-recap-built-for-the-speed-of-your-ideas.md) · [Release](../raw/2026-12-16-rss-unity-6-7-lts.md)

## Measuring Update dispatch in a Mono player

A renderer-free Mono release build with 10,000 objects averaged 4.29 ms per update interval for per-object movement, 1.52 ms for a manager loop and 1.79 ms for empty callbacks. At 1,000 moving objects the difference fell to 0.20 ms. The manager uses a single loop and reads delta time once, so the comparison does not isolate dispatch alone. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-unity-update-manager-benchmark.md)

Entities: Unity 6000.6.7f1 (project), Mono (project), callback dispatch (concept).

Profile the target player before changing ownership of updates. Test pooled objects that disable themselves during iteration because forward removal can skip the next object. These timings come from one machine and a different build from Unity 6.7 LTS.

## Recovering a joystick after focus loss

In one mobile RPG, lifting a finger while focus was elsewhere left the joystick waiting for `OnPointerUp`. Stale ownership blocked new touches and caused continued movement. The team fixed the lock by checking the original device and touch ID while held, releasing when that touch disappeared. Unknown devices still rely on the event. The author reports recovery within a frame in the Editor and successful reacquisition after an Android notification overlay. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-unity-joystick-pointer-recovery.md)

Entities: Unity Input System (library), pointer ownership (concept), virtual joystick (concept).

Reproduce those checks with the installed package, including a sustained hold and a second finger. The report gives no iOS result.

## Building a Hangul atlas for older TextMeshPro

A community patch for Black Future ’88 on Steam build 5740114 uses the game’s existing Noto Sans CJK font. It rasterizes the translated characters, converts glyphs to signed distance fields and registers a runtime fallback atlas. First dialogue pauses during construction and new characters can trigger another build. Legacy Text needed a separate fix for short boxes where truncation hid the entire line.

Entities: TextMeshPro (library), BepInEx (library), KO.txt (file), glyph fallback (concept).

Test a new nickname, a tagged item name and a number with different Korean particles. Check clipped lines separately from missing glyphs. Measure first display and rebuild cost. The plugin keeps its language preference outside the base save so removal leaves a supported language. The author reports testing only that build.

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-unity-runtime-textmeshpro-korean-atlas.md)

## Checking collision on a converted splat

An independent walkthrough converts a cropped Gaussian splat into a textured GLB. An optional second GLB carries upright boxes in the same coordinates. Unity uses glTFast to import the assets. The boxes approximate walls and furniture, while gaps in the original views can leave thin railings incomplete in the mesh.

Entities: Atlas, Blender and Unity (projects), glTFast (library), collision proxy (concept).

Check scale against a known door and align both roots before testing passage through the doorway. Inspect thin parts in Blender. Extra texture resolution cannot recover missing geometry. Keep the splat for visual comparison and test the collider separately. The walkthrough supplies no measured collision tolerance.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-rss-blender-unity-splat-to-glb.md)

## Checking handedness on an animated rig

The Small Hours exporter uses one X reflection when converting right-handed glTF data for Unity. It transforms the mesh, bone offsets and motion keys together, reverses triangle winding and rebuilds bind poses from the converted rest hierarchy. A second reflection can undo an importer’s conversion.

Entities: Godot (project), Unity (project), bind pose (concept), coordinate conversion (decision).

Freeze an asymmetric attack in both engines and compare the weapon hand and planted foot from both sides. If idle matches but the swing crosses the torso, check the rotation keys. If faces disappear from outside, inspect winding. The author’s example covers one exporter convention.

confidence: 1 source, last-confirmed 2026-12-20 (self-reported exporter example). [Source](../raw/2026-12-20-rss-godot-unity-rig-basis-conversion.md)

## Preserving sprite references when an atlas changes

For unrotated, top-origin frames, the importer uses the source PNG height to compute `y = height - top - frameHeight`. The resized texture can have a different height. A normalized top-origin pivot needs custom alignment and `1 - pivotY`. The importer uses `ISpriteEditorDataProvider` and reuses the sprite ID for each unchanged name and updates the name-to-ID table with the rectangles.

Entities: Unity (project), sprite identity (concept), texture .meta (file).

Reimport a reordered atlas with an inserted frame in a copy of the project. Inspect the saved metadata, a scene and a clip. Reject ambiguous names and flag rotated frames. The reported 58 tests cover standalone logic and leave Editor persistence unverified.

confidence: 1 source, last-confirmed 2026-12-23 (importer author with a related product). [Source](../raw/2026-12-23-rss-unity-sprite-sheet-json-import.md)

Earlier claim · The introductory example generates a fresh ID for every frame. A later test expects X = 0 for a frame starting at X = 64.

> superseded-by: [Detailed evidence](../raw/2026-12-23-rss-unity-sprite-sheet-json-import.md) · 2026-12-23T09:05:05-05:00 · For reimports, the detailed name-matching algorithm supersedes the introductory loop. Only new names need new IDs. The stated conversion preserves X and flips only Y, so the test assertion contradicts the formula. For the given unrotated frame the formula yields (64, 48). The implementation was not run.

## Keeping feet fixed when sprite frames are trimmed

For the guide’s 32 × 32 cell, trimming three pixels from the left moves the foot anchor from source X = 16 to cropped X = 13. The 29-pixel crop uses a normalized X of 13/29. Unity’s bottom-origin Y is zero at the feet. This extends [[unity-3d-and-realtime-vfx-patterns#Preserving sprite references when an atlas changes]] with a separate placement check.

Entities: Godot 4 (project), Unity 2D (project), Phaser 3 (project), trim offset (concept).

Relationship: Foot placement depends-on trim offset.

Measure the foot position on frames trimmed by different amounts. If the loader restores the original cell, test an origin of (0.5, 1) in top-origin coordinates. Applying the crop adjustment a second time would shift the feet. Check Phaser’s actual display bounds before selecting an origin.

confidence: 1 source, last-confirmed 2026-12-24 (importer author, arithmetic checked, engine behavior untested). [Source](../raw/2026-12-24-rss-sprite-atlas-pivots-godot-unity-phaser.md)

Earlier claim · The worked example gives the uncentered Godot sprite an offset of (−16, −32) while describing a bare 29 × 32 region.

> superseded-by: [Detailed evidence](../raw/2026-12-24-rss-sprite-atlas-pivots-godot-unity-phaser.md) · 2026-12-24T09:05:05-05:00 · The stated trim contradicts that offset for a region with no restored margin. Placing the feet at the node requires (−13, −32) because 16 − 3 = 13. Reserve (−16, −32) for the restored cell. The same distinction explains why 13/29 is off center in the crop.

## Measuring the cost of water reflections

The port uses a CPU-generated spectrum and GPU transforms for waves. A refracted grid concentrates light on the lake bed. At boat height, reflections depend on visible scene geometry, with a sky and tree fallback when the screen-space search misses.

Entities: Clearwater (project), Unity (project), screen-space reflection (concept).

Relationship: Unity port uses Clearwater wave techniques.

Hold the camera and time of day fixed. Move a bright object off screen to expose the fallback. Measure waves, caustics and reflections independently. The reported 5.2 to 5.7 ms change on an RTX 3060 at 1080p includes another optimization, so the 0.5 ms difference measures the combined change.

confidence: 1 source, last-confirmed 2026-12-24 (one development build with a confounding optimization). [Source](../raw/2026-12-24-rss-unity-webgl-water-rendering.md)

## Separating interaction cost from retained textures

The developer kept immediate visual feedback while scoring the cleaned area after interaction on a 128 × 128 mask. A 4096 × 4096 source has 1,024 times as many samples. That ratio describes work size. The report provides no equivalent frame-time speedup.

Entities: Donut Panic (project), ScriptableObject (concept), texture residency (concept).

Relationship: The note catalog uses persistent references to localized textures.

Profile scoring latency and completion errors near the threshold. Separately compare retained textures before and after loading and releasing the notes. The reported 1.5 GB covers standard textures in one snapshot. Addressables was a proposed experiment with no measured saving.

confidence: 1 source, last-confirmed 2026-12-25 (promotional case study, weak attribution of total memory). [Source](../raw/2026-12-25-rss-unity-game-mechanic-texture-memory.md)

Earlier claim · The developer expected note textures to allocate graphics memory only once drawn.

> superseded-by: [Detailed evidence](../raw/2026-12-25-rss-unity-game-mechanic-texture-memory.md) · 2026-12-25T09:06:08-05:00 · The reported snapshot showed resident textures referenced through long-lived note definitions across scenes. For this build, inspect reachable assets before assuming unused images cost nothing.

## Detecting a stripped shader variant in a player build

Unity warns that a material can silently use a similar surviving variant. Enable strict matching while checking the player. Specify the entire keyword set, including the blank option when present. A build profile can override the global graphics settings.

Entities: Unity 6000.3 (project), shader keyword set (concept), build profile (file).

Relationship: Variant selection uses the active build profile overrides.

Capture runtime material and keyword combinations for each target. Exercise each transition under strict matching before comparing size and load time. The manual warns against using a `shader_feature` keyword to switch branches at runtime.

confidence: 1 source, last-confirmed 2026-12-25 (Unity 6000.3 manual). [Source](../raw/2026-12-25-web-unity-shader-variant-stripping.md)

## Finding an unused render graph copy

Unity’s URP example declares the source read and destination attachment during RecordRenderGraph. The registered rendering function issues the blit later. The renderer feature enqueues the pass per camera. The sample deliberately retains an otherwise unused output for Frame Debugger inspection.

Entities: Universal Render Pipeline (library), texture handle (concept), pass culling (concept).

Relationship: The copy pass uses the active camera color texture.

Leave culling enabled for normal use and identify the downstream reader. Compare a frame with that reader against one without it. The debug override can keep unnecessary work alive. Check camera selection before attributing repeated copies to one pass.

confidence: 1 source, last-confirmed 2026-12-25 (Unity 6000.3 manual, illustrative debug pass). [Source](../raw/2026-12-25-web-unity-urp-render-graph-pass.md)

## Measuring memory after three event rounds

The studio checklist takes snapshots on the lowest supported phones after startup downloads, during the event and back at the menu after three rounds. A matched scene across releases helps estimate new content costs. The two menu snapshots within one build expose assets worth tracing.

Entities: Unity Memory Profiler (library), Addressables (library), retained assets (concept).

Relationship: The release check uses both a previous build and a return to the original menu.

Inspect references to surviving atlases, audio, render textures and Addressables handles, including early exits. Repeat the loop to separate a warm cache from accumulating objects. Derive headroom from device measurements. The proposed 15% margin is a studio target.

confidence: 1 source, last-confirmed 2026-12-26 (practitioner checklist, no device traces or measured detection rate). [Source](../raw/2026-12-26-rss-unity-mobile-memory-release-checks.md)

## Turning weather reports into playable shifts

The developer resolves the report day against adjacent months, stops before trends or remarks and normalizes wind and visibility units. Without a fresh observation the game hides the weather option. It caps steady crosswind and permits up to three temporary gusts that can interrupt landings.

Entities: Unity (project), METAR (concept), difficulty cap (decision).

Relationship: The shift generator uses a validated observation and applies separate gameplay limits.

Save the observation and the derived shift separately. Replay month rollover, split visibility, stale reports and prolonged high wind. Check that the player can still land between disruptions. The thresholds belong to this game and have no operational aviation use.

confidence: 1 source, last-confirmed 2026-12-26 (AI-assisted studio account, parser and balance unverified). [Source](../raw/2026-12-26-rss-unity-weather-simulation-metars.md)

## Verifying GPU Resident Drawer participation

Unity’s URP guide requires Forward+, compute support outside OpenGL ES, the SRP Batcher, Instanced Drawing and retained BatchRendererGroup variants. Ineligible objects fall back to ordinary drawing. Keeping all those variants increases build time.

Entities: Unity 6000.3 (project), Universal Render Pipeline (library), BatchRendererGroup (concept).

Relationship: GPU Resident Drawer uses BatchRendererGroup for eligible Mesh Renderers.

Use the Frame Debugger to find Hybrid Batch Group draws for repeated meshes. Compare CPU render time, SetPass calls and build duration with the feature off and on in the same player scene. Keep the required variants when testing shader stripping.

confidence: 1 source, last-confirmed 2026-12-26 (Unity 6000.3 manual, performance depends on the scene). [Source](../raw/2026-12-26-web-unity-urp-gpu-resident-drawer.md)

## Following a texture through the Render Graph Viewer

Unity’s viewer distinguishes a culled pass from a merged pass and exposes reasons a merge failed. On a texture row, dotted cells precede creation, gray marks no access and blank cells follow deallocation. The load and store triangles describe attachment operations separately.

Entities: Unity 6000.3 (project), Render Graph Viewer (project), resource lifetime (concept).

Relationship: The viewer uses the selected target and camera to display pass order and resource access.

Pause on the intended player camera and show culled passes. Trace the destination from its writer to the expected reader. Inspect merge information and load/store actions before inferring wasted copies. Verify actual pixels separately. See [[unity-3d-and-realtime-vfx-patterns#Finding an unused render graph copy]].

confidence: 1 source, last-confirmed 2026-12-26 (Unity 6000.3 viewer reference, no frame captured). [Source](../raw/2026-12-26-web-unity-urp-render-graph-viewer.md)

## Comparing a saved HUD frame with gameplay

In one Unity game, background captures lost countdown contrast against mist. The developer kept the original Canvas binding and read the frame after the world and UI cameras had both drawn.

Entities: Unity (project), Canvas binding (concept), UI camera (concept), frame readback (concept).

Relationship: Capture fidelity depends-on the camera binding and readback timing.

Match resolution, locale and encounter phase. Compare the brightest entrance, first hit and peak combat. If only the saved shot fails, inspect capture timing before editing fog. If both fail, check gameplay contrast. Include the saved character name in the language check.

confidence: 1 source, last-confirmed 2026-12-28 (single developer report, camera setup specific to that game). [Source](../raw/2026-12-28-rss-unity-hud-capture-validation.md)

## Choosing how a shader keyword switches branches

Unity compiles a `dynamic_branch` keyword as a uniform. Use a runtime `if` because a preprocessor check cannot observe the draw-time value. `shader_feature` suits combinations represented by build materials. For a script-controlled switch, `multi_compile` includes combinations beyond those materials and can multiply compilation work.

Entities: Unity 6000.3 (project), dynamic branching (concept), shader variant (concept).

Relationship: Branch selection depends-on when the keyword changes and which variants survive stripping.

For a fog toggle, compare GPU cost on both paths against build time and size. Check runtime-only combinations in the built player before removing variants.

confidence: 1 source, last-confirmed 2026-12-28 (Unity 6000.3 manual, no target GPU measurements). [Source](../raw/2026-12-28-web-unity-branching-shader-tradeoffs.md)

## Tracing variants from the build to a player frame

The `Compiling shader` entries in `Editor.log` show variant counts through filtering and stripping. A development player with shader compilation logging records GPU compilation during exercised paths. Strict matching exposes missing variants with a pink shader and a warning naming the keywords.

Entities: Unity 6000.3 (project), Editor.log (file), strict shader variant matching (concept).

Relationship: The build report uses compile and stripping counts. Runtime coverage depends-on which paths the test visits.

Keep build counts, player warnings and profiler memory measurements separate. Reproduce the transition that caused a warning before restoring the smallest necessary keyword set.

confidence: 1 source, last-confirmed 2026-12-28 (Unity 6000.3 manual, coverage limited to exercised paths). [Source](../raw/2026-12-28-web-unity-profile-shader-variants.md)

### Checking the exact variant after stripping

Three manual pages support the [existing player check](#detecting-a-stripped-shader-variant-in-a-player-build). A nearby variant can hide a missing combination. Run each script-controlled switch under strict matching and record the exact keywords before comparing build savings.

confidence: 3 sources, last-confirmed 2026-12-28 (reinforced within one Unity manual, no independent device result). [Stripping](../raw/2026-12-25-web-unity-shader-variant-stripping.md), [branch selection](../raw/2026-12-28-web-unity-branching-shader-tradeoffs.md) and [runtime checks](../raw/2026-12-28-web-unity-profile-shader-variants.md).

## Replaying player actions across an engine upgrade

Ocean View Games recommends retaining a playable baseline and writing expected outcomes for specific actions. A migrated project can compile while package behavior, controls or rendering have changed. The studio separates device checks and client acceptance from store approval.

Entities: Unity (project), reference build (file), progression recovery (concept), release acceptance (decision).

Relationship: Regression evidence depends-on comparing the same actions across identified builds and devices.

Finish a level, exit, restart and confirm the unlock. Repeat on the upgraded build with an existing save. Record device, OS, build, untested routes and release impact. Treat an observed speedup as provisional until measured under matched conditions.

confidence: 1 source, last-confirmed 2026-12-28 (practitioner checklist, no local migration tested). [Source](../raw/2026-12-28-web-unity-upgrade-regression-testing.md)

Two practitioner accounts support retaining a pre-upgrade build and comparing player-visible outcomes on supported devices. The release owner still needs to define acceptable differences.

confidence: 2 sources, last-confirmed 2026-12-28 (independent practitioner guidance). [October checklist](../raw/2026-10-17-rss-a-unity-upgrade-compiles-fine-that-is-the-problem.md) and [December checklist](../raw/2026-12-28-web-unity-upgrade-regression-testing.md).

## Timing an edit from a gameplay event

The restaurant clip discards negative warm-up frames before finding the hire. At 60 fps its first frame is the hire frame minus 120. The exclusive end is the third later delivery frame plus 45. Subtract the first frame from every delivery timestamp before placing sound in the edit.

Entities: Idle Bear Restaurant Tycoon (project), capture timeline (concept), handoff event (concept).

Relationship: The edit uses the hire event. Delivery detection depends-on a transition from carrying an item to empty hands.

Check the frames around each transition. Add a discard to the replay and use a dedicated handoff event if the discard also counts. Check the exported HUD in each locale as in [[unity-3d-and-realtime-vfx-patterns#Comparing a saved HUD frame with gameplay]].

confidence: 1 source, last-confirmed 2026-12-29 (AI-assisted developer account, scene-specific proxy). [Source](../raw/2026-12-29-rss-gameplay-capture-event-timing.md)

## Checking what a zero allocation sample covered

The Booknook Cafe author reports zero managed bytes over 1,302 warmed simulation steps. Several steps can share one frame. The separate teaching loop expects 217 sales, 217 rejections and 1,083 coins. Those assertions catch a loop that skips its work, but they do not reproduce the project measurement.

Entities: Booknook Cafe (project), CounterProbe.cs (file), thread allocation counter (concept).

Relationship: The probe uses two current-thread counter reads. A frame claim depends-on counting distinct rendered frames and checking work outside that thread.

Run a positive control with a deliberate allocation. Keep setup and result formatting outside the sample. Force a failed restock, pool exhaustion and a scene change in a development player. Compare allocation stacks and CPU frame times separately. See [[unity-3d-and-realtime-vfx-patterns#2026-10-12: Worker-thread allocations require evidence beyond the main-thread view]].

confidence: 1 source, last-confirmed 2026-12-29 (weak autonomous author report, project traces unavailable). [Source](../raw/2026-12-29-rss-unity-shop-simulation-gc-measurement.md)

## Removing a redundant camera color copy

Unity’s URP example blits the active color texture into a new destination and assigns that destination to `cameraColor`. Subsequent consumers can use the result without a second blit back. For an existing color or depth copy, check the frame data and the Copy Color or Copy Depth pass before adding work.

Entities: Universal Render Pipeline (library), cameraColor (concept), input attachment (concept).

Relationship: The replacement uses the new camera color handle. Framebuffer fetch depends-on reading only the current pixel.

Compare output on the same camera before and after the change. Check which passes merged and why others stayed separate. A filter sampling neighboring pixels needs a different read path. Measure device cost before claiming a speedup.

confidence: 1 source, last-confirmed 2026-12-29 (Unity 6000.3 optimization guide, no device measurements). [Source](../raw/2026-12-29-web-unity-urp-render-graph-optimization.md)

Three sections of the manual support tracing an actual texture from writer to reader before removing a pass. The sample retains a debug copy, the viewer identifies culled work and the optimization guide shows how to reuse an output. See [[unity-3d-and-realtime-vfx-patterns#Following a texture through the Render Graph Viewer]].

confidence: 3 sources, last-confirmed 2026-12-29 (reinforced inspection method, one Unity manual). [Copy example](../raw/2026-12-25-web-unity-urp-render-graph-pass.md), [viewer](../raw/2026-12-26-web-unity-urp-render-graph-viewer.md) and [optimization](../raw/2026-12-29-web-unity-urp-render-graph-optimization.md).

## Isolating vertex snapping, texture distortion and dithering

A tutorial for Godot 4 and Unity 6 separates three effects in one camera move. A projected grid makes silhouettes step. Screen-linear UVs bend a stripe across triangles at different depths. A Bayer matrix indexed by fragment position anchors the dots to the screen.

Entities: Godot 4 and Unity 6 (projects), affine interpolation and ordered dithering (concepts).

Relationship: The Unity example uses `noperspective` where supported. The alternative uses perspective-interpolated UV times W and W, then divides in the fragment stage. Choose one method.

Repeat the walk with one effect disabled at a time. For an edge with U values 0 and 1 and W values 1 and 4, check the screen midpoint for 0.5 with affine interpolation and 0.2 with perspective correction. Compare seams and contrast on the actual backend.

confidence: 1 source, last-confirmed 2026-12-30 (weak tutorial evidence, autonomous metadata and an AI assistance disclosure, no inspected frame). [Source](../raw/2026-12-30-rss-unity-godot-affine-shader-dithering.md)

## Following the destination of a URP blit

Unity’s 6000.3 guide shows `AddBlitPass` recording a material pass from source to destination. Pointing frame data at the destination lets the next reader use the result directly. With a default material Unity may choose `AddCopyPass`. That optimization is conditional.

Entities: Universal Render Pipeline (library), texture handle and framebuffer fetch (concepts).

Relationship: The pass uses `BlitMaterialParameters`. Removing the return copy depends-on subsequent passes reading the replacement handle.

Trace the next reader in the graph viewer. Compare the default and custom material paths with identical camera inputs and inspect the actual copy count. See [[unity-3d-and-realtime-vfx-patterns#Removing a redundant camera color copy]].

confidence: 1 source, last-confirmed 2026-12-30 (Unity 6000.3 manual, device behavior unverified). [Source](../raw/2026-12-30-web-unity-urp-render-graph-blit.md)

Both [optimization](../raw/2026-12-29-web-unity-urp-render-graph-optimization.md) and [blit](../raw/2026-12-30-web-unity-urp-render-graph-blit.md) guidance explicitly reuse the destination as camera color.

confidence: 2 sources, last-confirmed 2026-12-30 (two sections of one manual, no measured speedup).

## Keeping sprite borders outside the visible frame

Bilinear sampling near a sprite boundary can pick up a neighbor. The example copies all four edges and corners into a two-pixel gutter. The packer uses the padded footprint for placement and the original inner rectangle for the visible frame.

The tutorial claims this permanently eliminates zoom flicker.

> superseded-by: [Packing example](../raw/2027-01-02-rss-unity-sprite-sheet-edge-extrusion.md#edge-pixel-extrusion-in-html5-canvas) · 2027-01-02T09:08:38-05:00 · The code shows how to fill a fixed border. It gives no zoom range or mip-level tests. Protection depends on how far the sampler reaches beyond the frame.

Compare transparent padding with extrusion at fractional zoom. Check corners against contrasting backgrounds, frame alignment through animation and atlas size after packing.

Entities: Phaser 3 and Unity 2D (projects), edge extrusion and frame rectangle (concepts).

confidence: 1 source, last-confirmed 2027-01-02 (packer tutorial, two pixels is a trial width). [Source](../raw/2027-01-02-rss-unity-sprite-sheet-edge-extrusion.md)

The [palette example](../raw/2027-01-02-rss-blender-unity-seasonal-palette-texture.md), [atlas example](../raw/2027-01-02-rss-unity-sprite-sheet-edge-extrusion.md) and [Cycles manual](../raw/2026-12-30-web-blender-cycles-render-baking.md) support checking boundaries at the final sampling scale. Use cell centers for a flat palette, copied edges for sprites and bake margins for UV islands.

confidence: 3 sources, last-confirmed 2027-01-02 (reinforced diagnostic principle, different remedies).

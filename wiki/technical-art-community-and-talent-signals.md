# Technical Art Community and Talent Signals

## Decision-useful summary
Polycount RSS items are noisy because the capture includes large forum scaffolding, but embedded schema.org snippets still provide usable public signals: active hiring for first-person weapon animation/rigging, artists offering Blender/ZBrush/Substance/Unity skillsets, and recurring environment-art challenges for real-time 3D practice and critique. Treat these as market/community signals, not vetted candidates or procurement data. [sources: raw/2026-05-07-rss-polycount-3d-artist-graphic-designer-fashion-designer.md; raw/2026-05-07-rss-polycount-paid-fps-weapon-animator-rigger-needed.md; raw/2026-05-07-rss-polycount-the-bi-monthly-environment-art-challenge-march-april-101.md]

## Claims
- A Polycount “Artists Looking For Work” post describes a public 3D artist/designer profile with Blender, ZBrush, Substance Painter, Unity, game-asset, and product-design experience. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-polycount-3d-artist-graphic-designer-fashion-designer.md]
- A Polycount freelance posting requests a paid first-person weapon animator/rigger for a tactical FPS project built in s&box / Source 2, with weapon model, rigged first-person arms, materials/textures, and reference examples available. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-polycount-paid-fps-weapon-animator-rigger-needed.md]
- Polycount's 101st bi-monthly environment-art challenge is positioned as a real-time 3D artist skill/practice/critique challenge open to all skill levels and based on provided concepts. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-polycount-the-bi-monthly-environment-art-challenge-march-april-101.md]
- The Polycount RSS captures include substantial forum JavaScript/theme scaffolding, so extracted schema snippets are more reliable than surrounding raw body text for these sources. confidence: 3 sources, last-confirmed 2026-05-07. [sources: raw/2026-05-07-rss-polycount-3d-artist-graphic-designer-fashion-designer.md; raw/2026-05-07-rss-polycount-paid-fps-weapon-animator-rigger-needed.md; raw/2026-05-07-rss-polycount-the-bi-monthly-environment-art-challenge-march-april-101.md]

## Typed entities
- platform/community: Polycount
- role: 3D artist
- role: graphic designer
- role: fashion designer
- role: first-person weapon animator/rigger
- project type: tactical FPS
- engine/platform: s&box / Source 2
- tool: Blender
- tool: ZBrush
- tool: Substance Painter
- engine: Unity
- concept: real-time environment art challenge
- source type: RSS/forum capture

## Explicit relationships
- technical-art hiring depends-on specialized animation, rigging, modeling, texturing, and engine-integration skill.
- Polycount RSS snippets provide public community/talent signals but depend-on follow-up vetting before outreach or hiring decisions.
- environment-art challenges reinforce skill-development/community-feedback channels for real-time 3D artists.
- forum capture scaffolding weakens content quality and should not supersede cleaner direct forum/API extraction.

## HoneyDrunk implications
- Polycount can be a sourcing surface for technical artists and challenge inspiration, but any candidate/job signal needs manual follow-up and portfolio review.
- If HoneyDrunk needs FPS/weapon animation or Source 2/s&box adjacent expertise, the role taxonomy here is worth preserving for future sourcing queries.
- Improve RSS extraction for forum sources by pulling schema.org JSON-LD fields directly and discarding theme scaffolding.

## Confidence and quality notes
- Quality posture: low-to-medium; useful as public market signal, not direct action evidence.
- Weak claims: candidate/job details are public snippets only and may be stale quickly.
- Privacy filter: no contact details copied; public usernames omitted unless needed for a later explicit sourcing query.

## 2026-05-23 compile additions

### Claims
- Anthropic's Blender Development Fund support is earmarked for Blender core development and foundational extensibility such as the Blender Python API; this is a creator-tool ecosystem signal rather than a direct product feature. confidence: 1 Blender Foundation source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-blender-releases-anthropic-joins-the-blender-development-fund-as-corpo.md]
- A RealtimeVFX boat-wake help thread shows continued practitioner demand for better real-time water-interaction approaches beyond simple mesh trails, especially when distance-field shader effects are already in use. confidence: 1 community source, last-confirmed 2026-05-23. [source: raw/2026-05-22-rss-realtimevfx-looking-for-help-on-my-boat-wake.md]

### Typed entities
- organization: Blender Foundation
- company: Anthropic
- tool/API: Blender Python API
- community: RealtimeVFX
- concept: realtime water interaction
- concept: technical-art community signal

### Explicit relationships
- Blender Python API enables custom workflows for artists and developers.
- AI-lab funding of Blender supports the creative-tool substrate that LLM/MCP automation depends-on.

### HoneyDrunk implications
- Keep Blender automation on the technical-art roadmap; vendor ecosystem money is moving toward extensible creative tools.

## 2026-05-24 compile additions

### Claims
- 80 Level highlighted Ju Hwan Jeon's Persian Female Warrior character as a high-detail real-time Unreal Engine 5 render using 3ds Max, ZBrush, Substance 3D Painter, Marmoset Toolbag, Marvelous Designer, and Photoshop in the production stack. confidence: 1 art/trade source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-80-level-this-stunning-3d-persian-warrior-character-was-rendered-in-re.md]
- The source frames the artist goal as reimagining ancient Persian attire with modern ornaments while preserving a strong/elegant character silhouette; use this as art-direction reference signal, not as production-performance evidence. confidence: 1 art/trade source, last-confirmed 2026-05-24. [source: raw/2026-05-24-rss-80-level-this-stunning-3d-persian-warrior-character-was-rendered-in-re.md]

### Typed entities
- artist: Ju Hwan Jeon
- project/artwork: Persian Female Warrior
- engine: Unreal Engine 5
- tool: 3ds Max
- tool: ZBrush
- tool: Substance 3D Painter
- tool: Marmoset Toolbag
- tool: Marvelous Designer
- tool: Photoshop
- concept: real-time character art
- concept: historically inspired character design

### Explicit relationships
- Real-time character art uses sculpting, modeling, texturing, garment, lookdev, and engine-rendering tools in combination.
- Art-direction reference signals do not supersede technical performance benchmarks for target scenes/devices.

### HoneyDrunk implications
- Preserve this as a character-art reference/toolchain signal for UE5-real-time character work; benchmark separately before assuming similar fidelity is viable in interactive scenes.

## 2026-05-30 compile additions

### Claims
- Black Eye 2.0's product/interview signal frames camera work as a technical-art and production-workflow concern: gameplay, cinematic, trailer, and virtual-production teams need shared camera behaviors rather than isolated code/keyframe systems. confidence: 1 80 Level interview source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-80-level-how-black-eye-2-0-is-rethinking-how-video-game-camera-systems.md; page: [[game-camera-systems]]]
- The source argues smaller teams benefit when camera tools provide subject tracking, adaptive framing, clean blending, collisions, and multi-character support without custom code for every case; treat as product-interview evidence requiring validation. confidence: 1 80 Level interview source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-80-level-how-black-eye-2-0-is-rethinking-how-video-game-camera-systems.md]
- Unity's 2026 render-pipeline strategy is a technical-art pipeline signal: Asset Store and education content are being encouraged toward URP compatibility as Built-In deprecation begins. confidence: 1 Unity source, last-confirmed 2026-05-30. [source: raw/2026-05-30-web-unity-render-pipelines-strategy-for-2026.md; page: [[unity-3d-and-realtime-vfx-patterns]]]

### Typed entities
- product/tool: Black Eye 2.0
- prior tool: Cinemachine
- engine: Unreal Engine
- concept: camera authoring
- concept: adaptive framing
- render pipeline: Unity URP
- render pipeline: Unity Built-In Render Pipeline
- content ecosystem: Unity Asset Store

### Explicit relationships
- Camera authoring depends-on both technical-art workflow and runtime systems engineering.
- URP migration affects technical artists because shader/material/content compatibility shifts with render-pipeline defaults.

### HoneyDrunk implications
- Track camera-system authoring as a technical-art competency, not only gameplay engineering.
- Prefer URP-compatible Unity assets and shader references when sourcing new Unity technical-art content.

## 2026-05-31 compile additions

### Claims
- BFX's RealtimeVFX post shows a technical-art portability pattern: bake Maya procedural shader channels driven by animation controls into texture sequences before exporting to other engines or DCC packages. confidence: 1 community/tooling source, last-confirmed 2026-05-31. [source: raw/2026-05-31-rss-realtimevfx-baking-animated-maya-procedural-shaders-into-texture-seque.md; page: [[unity-3d-and-realtime-vfx-patterns]]]

### Typed entities
- person/source handle: BFX
- toolset: ShapeMesh
- API/tool: ShaderBoy
- concept: animated procedural shader export
- artifact: texture sequence

### Explicit relationships
- Technical-art portability depends-on converting DCC-specific procedural behavior into engine-readable textures when shader graph parity is not available.

### HoneyDrunk implications
- Preserve shader-baking workflows as technical-art sourcing terms for future Maya/Unity/Unreal pipeline research.

## 2026-06-01 compile additions

### Claims
- The image-to-3D for Unity source reinforces a technical-art validation role for AI-generated assets: mesh structure, multi-angle silhouette, UV/material quality, scale/origin, texture organization, polygon budget, and animation readiness must be checked before engine import. confidence: 1 DEV.to source, last-confirmed 2026-06-01. [source: raw/2026-06-01-web-image-to-3d-for-unity-what-to-check-before-importing-an-ai-generated-m.md; page: [[unity-3d-and-realtime-vfx-patterns]]]

### Typed entities
- workflow: AI image-to-3D asset review
- engine: Unity
- concept: technical-art import checklist

### Explicit relationships
- Technical-art review gates AI-generated models before Unity import.

### HoneyDrunk implications
- Preserve "AI asset intake checklist" as a future technical-art workflow term.

## 2026-06-02 compile additions

### Claims
- Adobe Photoshop API v2 in Firefly Services adds production creative-automation features relevant to technical art and content operations: linked smart objects, 5GB file support, UXP scripting, customizable action workflows, richer document/layer/artboard metadata, ICC color support, and flexible storage. confidence: 1 Adobe documentation source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-adobe-developer-adobe-photoshop-api-firefly-services.md; page: [[creative-automation-and-firefly-services]]]
- Photoshop API v1 end-of-life on 2026-07-31 makes v2 migration a technical-art pipeline concern for any existing server-side Photoshop automation. confidence: 1 Adobe documentation source, last-confirmed 2026-06-02. [source: raw/2026-06-02-web-adobe-developer-adobe-photoshop-api-firefly-services.md; page: [[creative-automation-and-firefly-services]]]

### Typed entities
- page: [[creative-automation-and-firefly-services]]
- product/API: Adobe Photoshop API v2
- platform: Firefly Services
- scripting runtime: UXP
- concept: linked smart object
- date/decision: 2026-07-31 Photoshop API v1 end of life

### Explicit relationships
- Server-side creative automation depends-on technical-art review for asset governance, color, layout, localization, and brand rules.
- Photoshop API v2 supersedes v1 for new automated content workflows.

### HoneyDrunk implications
- Track Firefly/Photoshop API v2 as a candidate for templated promotional/content-variant pipelines if HoneyDrunk needs scalable asset production.

## 2026-06-03 compile additions

### Claims
- 80 Level reports Sparseal is developing CozyBlanket Pro, a separate product from CozyBlanket focused on geometry cleanup, optimization, retopology, UV unwrapping, GPU-based UV packing, texture baking, and scene/object statistics. confidence: 1 80 Level source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-80-level-sparseal-announces-new-ai-assisted-retopology-tool.md]
- CozyBlanket Pro's topology prediction AI is described as continuously analyzing high- and low-poly meshes to provide real-time autocomplete suggestions, while keeping manual topology/UV tools available. confidence: 1 trade-press/source-author source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-80-level-sparseal-announces-new-ai-assisted-retopology-tool.md]
- Sparseal states CozyBlanket Pro's topology predictor and unwrapping algorithms are proprietary, built in-house, and not based on third-party AI inference services or licensed third-party solutions; this is vendor/product positioning and should be validated before procurement decisions. confidence: 1 source, last-confirmed 2026-06-03. [source: raw/2026-06-03-rss-80-level-sparseal-announces-new-ai-assisted-retopology-tool.md]

### Typed entities
- company: Sparseal
- product: CozyBlanket Pro
- product: CozyBlanket
- product: Uniform
- product: Wafer
- workflow: AI-assisted retopology
- workflow: UV unwrapping
- workflow: GPU-based UV packing
- workflow: texture baking
- artifact: UDIM
- concept: topology prediction AI

### Explicit relationships
- AI-assisted retopology complements technical-art cleanup by suggesting topology while manual editing remains the authority.
- UV packing, texture baking, retopology, and DCC network bridges are technical-art workflow concerns, not just artist UI features.
- Proprietary in-house AI claims do not supersede licensing, privacy, and output-quality validation.

### HoneyDrunk implications
- Track CozyBlanket Pro as a technical-art scouting candidate for AI-generated or scanned mesh cleanup, but wait for open beta/licensing/platform details before adoption.
- If HoneyDrunk builds AI asset intake, retopology and UV/bake validation should be part of the checklist, not an optional polish step.

### Quality notes
- 80 Level is trade press and the product is closed beta. Claims are useful scouting signals, not tested production evidence.

## 2026-06-04 compile additions

### Claims
- Oscar Sanz's colored-shadow-penumbra UE5 guide, surfaced through 80 Level, is a technical-art shader modification signal: it targets the colored transition edge of dynamic-light shadows to improve visual clarity and stylization. confidence: 1 trade-press source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-80-level-how-to-implement-colored-penumbra-shadows-in-ue5.md; page: [[unity-3d-and-realtime-vfx-patterns]]]
- The same source says the approach is lightweight and supports all light types, but needs dynamic lights, wide penumbras, and global saturation control; baked lighting is outside scope. confidence: 1 trade-press source, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-80-level-how-to-implement-colored-penumbra-shadows-in-ue5.md]
- A Tech-Artists.org forum post announces Houdini HDAs for real-world terrain generation after Mapbox-to-Houdini became unavailable, claiming automated terrain plus splatmaps and 1 m/px or 10 m/px USA resolution / 30 m/px global resolution. confidence: 1 forum/product post, last-confirmed 2026-06-04. [source: raw/2026-06-04-web-tech-artists-org-real-world-terrain-for-houdini-replaces-mapbox-to-hou.md]

### Typed entities
- person: Oscar Sanz / Chosker
- engine: Unreal Engine 5
- technique: colored shadow penumbra
- DCC: Houdini
- artifact/tool: Houdini Digital Asset / HDA
- workflow: real-world terrain generation
- artifact: splatmap
- deprecated/missing tool: Mapbox-to-Houdini

### Explicit relationships
- Shader-level lighting modifications depend-on engine-version compatibility and dynamic-lighting constraints.
- Houdini terrain HDAs complement Unity/Unreal terrain workflows by generating engine-importable terrain and splatmaps.
- Forum/product posts require follow-up validation before procurement or pipeline standardization.

### HoneyDrunk implications
- Add "colored penumbra" and "dynamic-light shader edits" to stylized lighting research terms.
- If real-world terrain becomes relevant, validate Houdini HDA source/licensing, geographic data source, resolution, export formats, and engine-import quality before adopting.

## 2026-06-05 compile additions

### Claims
- Blender 5.2 LTS beta is a technical-art ecosystem signal because its updates touch texture-heavy rendering, Geometry Nodes simulation, Grease Pencil, mesh editing, audio sampling, and remote asset-library workflows. confidence: 1 80 Level source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-blender-5-2-lts-moves-into-beta.md; page: [[unity-3d-and-realtime-vfx-patterns]]]
- Real Fake Interiors is a Unity technical-art product signal for shader/bake-based environment optimization: fake depth interiors can reduce real geometry needs for building/window scenes while preserving per-instance variation controls. confidence: 1 RealtimeVFX product/community source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-released-real-fake-interiors-unity3d-bake-tool-shader-fake-rooms-that-lo.md; page: [[unity-3d-and-realtime-vfx-patterns]]]

### Typed entities
- DCC/tool: Blender 5.2 LTS
- concept: remote asset libraries
- product/tool: Real Fake Interiors
- technique: fake interior shader
- workflow: room bake

### Explicit relationships
- Blender beta features affect technical artists because DCC-side rendering/simulation/tooling changes can alter engine export and lookdev workflows.
- Fake-interior shaders complement environment art optimization by trading geometry for baked data and shader work.

### HoneyDrunk implications
- Preserve Blender 5.2 and fake-interior shader terms for future technical-art sourcing queries and prototype spikes.

### Quality notes
- Both sources are scouting signals, not validated HoneyDrunk pipeline evidence.

## 2026-06-08 compile additions

### Claims
- Unity's HP Anyware sunset guide says HP has ended new-customer sales of HP Anyware, Anyware Trust Center and Trusted Zero Clients reach end of support on 2026-10-31, and broader HP Anyware support/maintenance continues through 2029-10-31, making unsupported remote postproduction infrastructure a security/compliance risk. confidence: 1 Unity/Parsec source citing HP support dates, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-hp-anyware-is-being-sunset-a-practical-guide-for-postproduction-teams.md]
- The same source positions Parsec as a low-latency remote editorial/finishing option with GPU-side encoding, peer-to-peer encrypted streaming where media remains on the organization's storage, multi-monitor support, tablet input, SSO/SCIM/RBAC/audit logging in enterprise contexts, and High Performance Relay for firewall-constrained deployments. confidence: 1 Unity/Parsec source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-hp-anyware-is-being-sunset-a-practical-guide-for-postproduction-teams.md]
- Parsec does not currently support Linux hosts and is not optimized for fully air-gapped deployments, so Linux-only or isolated postproduction machines may need a hybrid remote-access plan. confidence: 1 Unity/Parsec source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-hp-anyware-is-being-sunset-a-practical-guide-for-postproduction-teams.md]
- Ryan Amos's technical-artist interview frames recurring production inefficiencies as lack of visibility, weak structure, inconsistent naming/folders, poor documentation, late validation, and manual repetitive work; he treats repeated breakage as a pipeline problem rather than an artist problem. confidence: 1 80 Level interview source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-technical-artist-on-building-tools-pipelines-and-blending-art-with-eng.md]
- The same interview recommends making profiling data actionable for artists through automated telemetry, frame reports, graphs/trends, clear targets, editor-integrated tools, inherent documentation, and artist feedback loops. confidence: 1 80 Level interview source, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-technical-artist-on-building-tools-pipelines-and-blending-art-with-eng.md]
- Cairn's Unity technical-art deep dive describes a No-Piton Surface workflow that moved from 2D blendmaps to runtime-generated low-resolution Texture3D distance-field/blendmaps, then used a Compute Shader sharing shader logic to sample gameplay-valid piton-placement positions consistently with rendered rock material. confidence: 1 Unity developer deep dive, last-confirmed 2026-06-08. [source: raw/2026-06-08-web-technical-art-deep-dive-how-cairn-renders-gameplay-specific-rock-mater.md; page: [[unity-3d-and-realtime-vfx-patterns]]]

### Typed entities
- product: HP Anyware
- product: HP Anyware Trust Center
- product: HP Trusted Zero Clients
- product: Parsec
- protocol: PCoIP
- control: SAML SSO
- control: SCIM
- control: RBAC
- control: audit logging
- concept: remote postproduction workstation
- role: technical artist
- person: Ryan Amos
- tool: Unreal Insights
- tool: PIX
- workflow: automated performance telemetry
- game: Cairn
- studio: The Game Bakers
- technique: 3D blendmap
- technique: Texture3D distance field
- technique: Compute Shader gameplay sampling

### Explicit relationships
- HP Anyware support sunset causes migration pressure for postproduction teams that depend-on secure remote editorial/VFX/finishing workstations.
- Parsec complements centralized media storage by streaming frames rather than project files, but does not supersede Linux-host or air-gap requirements.
- Technical-art pipeline quality depends-on early validation, visible performance costs, documentation, naming/folder standards, and editor-integrated tools.
- Automated performance telemetry converts low-level profiling data into artist-actionable reports.
- Cairn's No-Piton Surfaces use shared shader/compute logic to align gameplay permissions with material rendering.

### HoneyDrunk implications
- If HoneyDrunk ever supports remote artists/editors, inventory host OS, isolation needs, color/peripheral requirements, identity controls, and audit logging before selecting Parsec or another remote workstation stack.
- Treat technical-art tools as production infrastructure: build validation and visibility early instead of relying on artists to catch pipeline drift manually.
- For gameplay-specific materials, prefer shared data/logic between render shaders and gameplay validation to avoid visual/gameplay mismatch.

### Quality notes
- Unity/Parsec source is vendor-positioned; validate support dates against HP and feature/compliance claims against Parsec docs before procurement. 80 Level interview is practitioner evidence. Cairn is a strong shipped-game technical-art case study but project-specific.

## 2026-06-09 compile additions

### Claims
- Surface Forge's POM silhouette work identifies production pitfalls for POM in Unreal: missing self-shadowing, tangent-space light-direction rotation errors, normal-map rotation mismatch, brute-force step counts, and ineffective distance fades that do not compile out shader work. confidence: 1 80 Level technical-art source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-creating-rich-surface-details-like-crimson-desert-with-pom-silhouettes.md; page: [[unity-3d-and-realtime-vfx-patterns]]]
- The same source recommends heightmap quality, conservative height ratios, step-count dithering with Temporal AA, clean 0-1 face UVs for silhouette clipping, and StaticSwitch material LODs for POM performance. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-creating-rich-surface-details-like-crimson-desert-with-pom-silhouettes.md]
- Alex Arabi's Alley of Peace breakdown shows portfolio-scale environment production discipline: six-week half-time planning, reference/Google Maps scale checks, modular blockout, early Unreal camera composition, asset list from narrative questions, and iterative feedback across artists and non-artists. confidence: 1 80 Level interview source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-recreating-nostalgic-alley-of-peace-set-in-italy.md]
- The Alley source emphasizes technical-art material variation systems: world-position color tinting for repeated assets, vertex-paint breakup masks for wear, trim sheets for windows, secondary-UV RGB masks for grime/sun damage/edge wear, and decals to blend modular pieces. confidence: 1 source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-recreating-nostalgic-alley-of-peace-set-in-italy.md]
- The Unity manta ray source is a small but useful signal that Shader Graph and VFX Graph can support procedural GPU character/creature systems when mesh topology, randomization, optimization, and LOD swapping are designed together. confidence: 1 80 Level source, last-confirmed 2026-06-09. [source: raw/2026-06-09-web-procedural-manta-ray-system-made-with-unity.md]

### Typed entities
- person/creator: ArghanionsPuzzlebox
- product/tool: Surface Forge
- person/artist: Alex K. Arabi
- role: Environment Artist
- school: The Game Assembly
- location/reference: Vicolo della Pace / Sanremo, Italy
- person/artist: Jawad Srour
- technique: POM silhouette clipping
- technique: step-count dithering with TAA
- technique: trim sheet
- technique: RGB mask
- workflow: modular blockout
- workflow: GPU procedural animation

### Explicit relationships
- POM production quality depends-on heightmap authoring, tangent-space correctness, self-shadowing, silhouette UV assumptions, and material-LOD compilation.
- Portfolio environment workflows use modular kits, narrative-driven asset lists, material variation, set dressing, and lighting/post-processing to create cohesive scenes.
- GPU procedural animation depends-on mesh topology and LOD policy, not only shader graph logic.

### HoneyDrunk implications
- Add POM, trim-sheet/RGB-mask variation, world-position tinting, and vertex-paint breakup masks to technical-art reference patterns.
- For art reviews, ask for blockout, scale reference, material variation plan, focal path, lighting plan, and optimization/LOD notes before judging final polish.
- Keep 80 Level artist breakdowns as talent/practice signals, but require local replication before treating any technique as pipeline standard.

### Quality notes
- All three June 9 technical-art sources are public practitioner/trade-press signals. No private portfolio contact data was copied.

## 2026-06-10 compile additions: Hollowbody lighting and solo production signal

### Source-backed claims
- Hollowbody's retro visual identity uses low-poly assets, diffuse-texture emphasis, selective hero-asset detail, real-time fill/key lighting, and color grading to create a cyberpunk survival-horror mood inside solo-production constraints. Source: `raw/2026-06-10-web-80-level-how-hollowbody-blends-silent-hill-inspirations-with-cyberpunk-horror.md`. confidence: 1 source, last-confirmed 2026-06-10.
- The creator identifies game feel, movement/combat battle-testing, and greybox refinement as areas that should have received more time before atmosphere/art production. Source: `raw/2026-06-10-web-80-level-how-hollowbody-blends-silent-hill-inspirations-with-cyberpunk-horror.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: Hollowbody
- person: Nathan Hamley
- project: Headware Games
- concept: retro survival-horror art direction
- concept: greybox refinement

### Explicit relationships
- Hollowbody art direction depends-on production constraints as much as aesthetics.
- Movement/combat feel should precede final atmosphere work in survival-horror production.

### HoneyDrunk implications
- In portfolio or reference reviews, value evidence of constraint-driven lighting/composition decisions, not only final asset polish.
- For small horror prototypes, make game-feel proof a gate before final art pass.

### Quality notes
- Public trade source only; no private contact or portfolio data was copied.

## 2026-06-12 compile additions: Blender 5.2 assets and Cycles

### Source-backed claims
- Blender 5.2 LTS adds remotely hosted online asset libraries and extends the Essentials asset library with online-hosted assets, available in Blender when Allow Internet Access is enabled. Source: `raw/2026-06-12-web-blender-developer-documentation-assets-blender-developer-documentation.md`. confidence: 1 official Blender source, last-confirmed 2026-06-12.
- Blender 5.2 Cycles adds a texture cache for many-image scenes, generating `.tx` files that can reduce memory use and startup time at the cost of disk usage and some rendering-performance impact. Source: `raw/2026-06-12-web-blender-developer-documentation-cycles-blender-developer-documentation.md`. confidence: 1 official Blender source, last-confirmed 2026-06-12.
- Blender 5.2 Cycles exposes texture-cache controls for viewport simplification, OSL texture use, raycast attributes at intersection points, subsurface anisotropy updates, cast-shadows options for worlds, and geometry-memory/sync improvements. Source: `raw/2026-06-12-web-blender-developer-documentation-cycles-blender-developer-documentation.md`. confidence: 1 official Blender source, last-confirmed 2026-06-12.

### Typed entities
- DCC/tool: Blender 5.2 LTS
- renderer: Cycles
- feature: online asset libraries
- asset library: Essentials
- feature: Cycles texture cache
- artifact: `.tx` file
- feature: Raycast node attributes
- shader feature: subsurface anisotropy
- language/runtime: Open Shading Language / OSL

### Explicit relationships
- Blender online asset libraries depend-on user preference for internet access, so remote asset workflows have an explicit network/privacy control.
- Cycles texture cache trades disk and some render performance for lower image-texture memory pressure and faster startup in texture-heavy scenes.
- Raycast attributes connect geometry-node-style sampling with renderer-specific Cycles behavior; EEVEE does not provide the same output in this source.

### HoneyDrunk implications
- Validate Blender 5.2 texture-cache behavior on representative texture-heavy assets before adopting it as default lookdev/render guidance.
- Treat remote asset libraries as a governed asset-source surface: provenance, licensing, network access, and cache location matter for production work.

### Quality notes
- Official release documentation is high-quality for feature existence. Performance effect remains scene-dependent and requires local measurement.

## 2026-06-15 compile additions: GPU crowd and VFX texture sourcing

### Source-backed claims
- The 80 Level GPU crowd breakdown shows a complete technical-art pipeline spanning Houdini transform extraction, VAT baking, Unreal material logic, HISM spawning, UI-driven per-instance animation state, and performance profiling. Source: `raw/2026-06-15-web-80-level-novel-high-performance-framework-for-gpu-driven-crowd-systems.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 practitioner/trade source, last-confirmed 2026-06-15.
- VFXParlor is a free browser-based VFX texture tool with node-based editing and PBR map processing surfaced through RealtimeVFX community discussion. Source: `raw/2026-06-15-web-realtimevfx-new-free-online-vfx-procedural-textures-with-node-base-edi.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 community source, last-confirmed 2026-06-15.

### Typed entities
- page: [[unity-3d-and-realtime-vfx-patterns]]
- DCC/tool: Houdini
- engine: Unreal Engine
- technique: VAT
- technique: HISM
- tool/site: VFXParlor
- community: RealtimeVFX

### Explicit relationships
- Technical-art crowd pipelines depend-on DCC preprocessing, engine data import, shader logic, instancing, profiling, and artist-facing controls.
- Browser procedural texture tools complement community VFX sourcing by lowering setup cost for experimentation.

### HoneyDrunk implications
- Preserve VAT/HISM crowd systems and browser procedural texture editing as technical-art sourcing terms for future prototype spikes.

### Quality notes
- Both sources are public scouting signals. No private portfolio/contact data was copied.

## 2026-06-16 compile additions: Blender weekly technical-art signals

### Source-backed claims
- Blender's 2026-06-15 weekly update lists recent module changes including online asset-browser warning behavior, Geometry Nodes simulation catalog for dynamics assets, Grease Pencil input nodes, profile markers, GPU mipmap-update disable capability, USD normals export based on Blender's internal data model, and Texture Paint `update_pixels` parallelization. Source: `raw/2026-06-16-web-blender-15-june-2026-weekly-updates.md`. confidence: 1 official Blender Developer Forum weekly source, last-confirmed 2026-06-16.

### Typed entities
- DCC/tool: Blender
- module: Geometry Nodes
- module: Grease Pencil
- module: Texture Paint
- module: USD export
- feature: dynamics-assets simulation catalog
- feature: Grease Pencil input nodes
- feature: GPU mipmap-update disable
- feature: `update_pixels` parallelization

### Explicit relationships
- Blender weekly development signals complement release notes by showing near-term implementation movement across modules.
- Geometry Nodes dynamics catalogs and Grease Pencil input nodes reinforce Blender's procedural and 2D/3D hybrid technical-art direction.

### HoneyDrunk implications
- Keep Blender weekly updates as low-weight scouting input; promote only release-note or measured workflow changes into production guidance.

### Quality notes
- Official weekly update source. It is change-list evidence, not a stable-release adoption recommendation.

## 2026-06-19 compile additions: environment art co-development structure

### Source-backed claims
- The 80 Level/Virtuos environment-art co-development source argues that narrow asset-count briefs often produce technically correct but creatively disconnected work because environment art also carries lighting, set dressing, narrative logic, and world-believability decisions. Source: `raw/2026-06-19-web-80-lv-you-re-having-the-wrong-conversation-about-environment-art.md`. confidence: 1 trade/vendor source, last-confirmed 2026-06-19.
- The source describes three engagement levels for environment-art co-development: asset and prop production, modular kit building, and full end-to-end level art ownership, with scope expanding only as mutual trust and shared context grow. Source: `raw/2026-06-19-web-80-lv-you-re-having-the-wrong-conversation-about-environment-art.md`. confidence: 1 source, last-confirmed 2026-06-19.
- The source identifies common co-development failure modes as joining too late, art-direction drift, and underestimating the internal senior creative bandwidth required for review and alignment. Source: `raw/2026-06-19-web-80-lv-you-re-having-the-wrong-conversation-about-environment-art.md`. confidence: 1 source, last-confirmed 2026-06-19.

### Typed entities
- company: Virtuos
- project: Subnautica 2
- project: Dune: Awakening
- project: Kena: Bridge of Spirits
- workflow: environment art co-development
- workflow: modular kit building
- workflow: full end-to-end level art ownership
- concept: art direction drift

### Explicit relationships
- Environment art co-development depends-on shared style guides, lookdev, modular language, and regular art-director alignment.
- Modular kit building complements asset production by leaving reusable infrastructure after the engagement ends.
- Full level-art ownership depends-on trust and embedded creative dialogue; it should not supersede smaller-scope onboarding for a new partner.

### HoneyDrunk implications
- For game/interactive-world work, judge art partners by creative translation and pipeline fit, not only asset throughput.
- Plan internal art-direction review bandwidth before outsourcing or co-development; review time is part of the production cost.
- Use modular kit and lookdev deliverables as early gates before committing to large-scale environment production.

### Quality notes
- Source is vendor/trade content with portfolio examples. Useful as production-structure signal, not neutral procurement evidence.

## 2026-06-21 compile additions: Blender weekly signal

### Source-backed claims
- Blender Devtalk's 2026-06-08 weekly update is a low-weight technical-art signal covering ongoing Blender development work; promote only specific stable release-note items or measured workflow impacts into production guidance. Source: `raw/2026-06-21-web-blender-devtalk-8-june-2026.md`. confidence: 1 official forum weekly source, last-confirmed 2026-06-21.

### Typed entities
- DCC/tool: Blender
- source: Blender Devtalk weekly update
- concept: technical-art weekly signal

### Explicit relationships
- Blender weekly updates complement release notes by showing near-term development movement, but they do not supersede stable documentation.

### HoneyDrunk implications
- Keep Blender weekly updates as scouting input for technical-art tooling; wait for release notes or local tests before changing workflow defaults.

### Quality notes
- Official forum source, but still weekly/status material rather than stable adoption guidance.

## 2026-06-22 compile additions: painterly shaders and DCC bridge constraints

### Source-backed claims
- 80 Level's Lotus Design watercolor lantern source is a stylized technical-art reference: a Blender scene uses a watercolor shader, vertex paint, and multicolored hand-painted-like shadows to create a painterly 3D look. Source: `raw/2026-06-22-rss-80-lv-check-out-painterly-3d-lantern-created-with-a-watercolor-shader-.md`. confidence: 1 trade/art source, last-confirmed 2026-06-22.
- A Tech-Artists.org FBX Python SDK thread surfaces a DCC export limitation: `EXP_FBX_EMBEDDED` globally embeds media, while selectively excluding specific `FbxVideo` assets without losing filenames/relative filenames is not straightforward through the Python SDK. Source: `raw/2026-06-22-rss-tech-artists-org-fbx-python-sdk-selective-embedding.md`. confidence: 1 forum/practitioner source, last-confirmed 2026-06-22.
- A Tech-Artists.org post announces a free Maya-Blender Asset Bridge with a GitHub link, but the capture contains too little detail to evaluate license, quality, security, or pipeline fit. Source: `raw/2026-06-22-rss-tech-artists-org-free-maya-blender-asset-bridge.md`. confidence: 1 low-detail forum source, last-confirmed 2026-06-22.

### Typed entities
- DCC/tool: Blender
- technique: watercolor shader
- technique: vertex paint
- concept: painterly 3D lighting
- SDK: FBX Python SDK
- class/entity: `FbxVideo`
- export flag: `EXP_FBX_EMBEDDED`
- DCC/tool: Maya
- DCC/tool: Blender
- tool: Maya-Blender Asset Bridge

### Explicit relationships
- Painterly 3D looks depend-on shader design, vertex-paint data, lighting, and art direction, not only texture assets.
- FBX media embedding depends-on SDK-level export behavior; missing selective embedding support can force risky filesystem or C++/binary-level workarounds.
- DCC bridge tools complement manual export/import workflows but depend-on license, version support, data fidelity, and security review before pipeline adoption.

### HoneyDrunk implications
- Preserve watercolor shader, vertex-paint shadow coloration, and painterly 3D as stylized-look research terms.
- For asset-pipeline automation, validate FBX media-reference behavior before relying on embedded files in build/release tools.
- Inspect the Maya-Blender bridge repository, license, supported data types, and failure modes before treating it as usable tooling.

### Quality notes
- 80 Level is visual-reference/trade evidence. Tech-Artists threads are practitioner discovery sources and need follow-up before production use.

## 2026-06-23 compile additions: beginner Blender learning and Materialist shelf

### Source-backed claims
- The Polycount "Learning Blender and Texturing" capture is a large forum page with heavy scaffolding and discussion noise; it is useful mainly as a community-learning/source-quality signal rather than a specific production technique. Source: `raw/2026-06-23-rss-polycount-learning-blender-and-texturing.md`. confidence: 1 noisy forum capture, last-confirmed 2026-06-23.
- A Tech-Artists.org post announces Materialist, a free Maya material-manager shelf; the capture is short and should be treated as discovery only until the linked tool, license, compatibility, and workflow behavior are inspected. Source: `raw/2026-06-23-rss-tech-artists-org-free-tool-materialist-a-material-manager-shelf-for-ma.md`. confidence: 1 low-detail forum source, last-confirmed 2026-06-23.

### Typed entities
- DCC/tool: Blender
- community: Polycount
- DCC/tool: Maya
- tool: Materialist
- concept: material manager shelf
- concept: noisy forum capture

### Explicit relationships
- Forum captures complement technical-art scouting by revealing learning pain points and tool discovery, but they rarely supersede tool docs or measured pipeline tests.
- Material-management shelves complement DCC workflow automation, but depend-on license, version support, dependency review, and data-fidelity tests.

### HoneyDrunk implications
- Keep beginner Blender/texturing friction in mind for onboarding and documentation, but do not promote the Polycount capture into workflow guidance.
- Inspect Materialist directly before adding it to any Maya pipeline watchlist or automation backlog.

### Quality notes
- Both sources are community/forum captures; one is noisy and one is low-detail.

## 2026-06-28 compile additions: alien vegetation workflow

### Source-backed claims
- 80 Level's Morgane Muller interview describes a student alien-island vegetation workflow using SpeedTree, Substance 3D Designer, WorldCreator, Unreal Engine PCG, Lumen, Movie Render Queue, and reference research into savannah vegetation and geology. Source: `raw/2026-06-28-rss-80-level-setting-up-vegetation-for-alien-planet-in-3d.md`. confidence: 1 trade/interview source, last-confirmed 2026-06-28.
- The source says the workflow created different plant types with different SpeedTree approaches, used procedural variance for diversity without breaking the overall plant identity, and grouped plants into sub-biomes for Unreal PCG scattering. Source: `raw/2026-06-28-rss-80-level-setting-up-vegetation-for-alien-planet-in-3d.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The texturing workflow used SpeedTree-derived gradient, RGB element, AO, normal, opacity, noise, and ID maps inside Substance 3D Designer to drive color variation, masks, highlights, and volume cues. Source: `raw/2026-06-28-rss-80-level-setting-up-vegetation-for-alien-planet-in-3d.md`. confidence: 1 source, last-confirmed 2026-06-28.
- The final scene used Unreal lighting controls including Lumen, directional light, skylight/HDRI, volumetric fog, sky atmosphere, post-processing, black-and-white composition checks, and cinematic aspect framing. Source: `raw/2026-06-28-rss-80-level-setting-up-vegetation-for-alien-planet-in-3d.md`. confidence: 1 source, last-confirmed 2026-06-28.

### Typed entities
- artist: Morgane Muller
- tool: SpeedTree
- tool: Substance 3D Designer
- tool: WorldCreator
- engine: Unreal Engine
- feature: Unreal PCG
- renderer/lighting: Lumen
- tool: Movie Render Queue
- concept: procedural variance
- concept: sub-biome scattering
- concept: BMS and Gestalt theory

### Explicit relationships
- Believable stylized vegetation depends-on real biome research, procedural variation, texture masks, and composition/lighting discipline.
- SpeedTree-derived maps complement Substance Designer graphs by giving procedural textures plant-structure awareness.
- Unreal PCG scattering depends-on asset grouping and sub-biome rules, not only random placement.

### HoneyDrunk implications
- For environment-art studies, capture technical maps and scattering rules as reusable workflow knowledge, not just final renders.
- Validate whether SpeedTree/Designer/Unreal PCG is overkill for small prototypes; use the workflow as a reference when vegetation diversity matters.
- For stylized alien biomes, preserve a real-world ecological basis so the scene reads as plausible instead of arbitrary.

### Quality notes
- 80 Level is trade/interview evidence and the project is educational. Useful as technical-art reference, not production pipeline proof.

## 2026-06-29 and 2026-07-03 compile additions: Godot sculpting, open-source character tools, VFX sketches, and Photoshop automation

### Source-backed claims
- The Polycount Clayform thread describes an experimental GPU-based 3D sculpting tool built in Godot, with core sculpting brushes, masking, brush context panel, symmetry, transforms, undo/redo, mesh import/export, subtools, a `.clay` file format, and tileable texture wrap sculpting. Source: `raw/2026-06-29-rss-polycount-clayform-sculpting-app.md`. confidence: 1 forum/practitioner source, last-confirmed 2026-06-29.
- RealtimeVFX `Smitaa: Sketch #68` is a low-detail WIP concept for an Unreal Engine 5 Niagara and post-process material effect where a casting character fragments into colored voxel chunks and a particle ghost silhouette. Source: `raw/2026-06-29-rss-realtimevfx-smitaa-sketch-68.md`. confidence: 1 low-detail community WIP source, last-confirmed 2026-06-29.
- PoseStudio is presented as a free/open-source entry-level 3D character and scene design tool using Vulkan, with the team seeking feedback on posing, rigging, animation, import/export, UI simplicity, documentation, and contribution clarity. Source: `raw/2026-07-03-web-realtimevfx-i-m-working-on-a-new-free-open-source-3d-character-and-scene-desig.md`. confidence: 1 community project source, last-confirmed 2026-07-03.
- Adobe's Photoshop API Python article shows the REST workflow of exchanging credentials for an access token, using cloud storage URLs, starting a Photoshop API job such as Remove Background, and polling job status until success or failure. Source: `raw/2026-07-03-web-adobe-developer-integrating-the-photoshop-api-with-python.md`. confidence: 1 Adobe Developer Blog source, last-confirmed 2026-07-03.

### Typed entities
- tool/project: Clayform
- engine: Godot
- format: `.clay`
- technique: tileable texture wrap sculpting
- engine: Unreal Engine 5
- system: Niagara
- tool/project: PoseStudio
- graphics API: Vulkan
- API: Adobe Photoshop API
- language: Python

### Explicit relationships
- Godot can be used as an application platform for DCC-style tools, not only games, when viewport, materials, post-processing, and UI are useful.
- Community WIP threads complement technical-art scouting but do not supersede finished tools, licenses, or benchmarks.
- Photoshop API automation depends-on cloud storage handoff and asynchronous job polling rather than local Photoshop scripting.

### HoneyDrunk implications
- Clayform and PoseStudio are watchlist tools only until repository, license, build, format compatibility, and export behavior are verified.
- For automated image pipelines, Photoshop API may fit batch cloud transformations but requires credential custody, storage URL policy, cost, and polling/error handling.
- Keep stylized fragmentation/particle silhouettes as VFX reference language for future Unreal/Niagara experiments.

### Quality notes
- Forum/community WIP sources are weak evidence. Adobe is primary API guidance but uses a 2023 article captured in 2026, so current API behavior should be rechecked before implementation.

## 2026-07-05 compile additions: node-based material and VFX pipeline builders

### Source-backed claims
- A RealtimeVFX forum post shows an online procedural node editor being used to generate a PBR material, with free and premium node tiers; the thread is low-detail community feedback rather than production documentation. Source: `raw/2026-07-05-rss-realtimevfx-check-my-new-material-made-we-my-own-procedural-node-edito.md`. confidence: 1 low-detail forum source, last-confirmed 2026-07-05.
- A Tech-Artists.org post describes a node-based VFX/animation pipeline framework intended to let TDs design publishing and workflow logic visually while implementation remains in plugins, improving workflow readability, debugging, and extension without core-pipeline changes. Source: `raw/2026-07-05-rss-tech-artists-org-visual-workflow-builder-for-vfx-animation-pipelines.md`. confidence: 1 low-detail forum/source-discovery post, last-confirmed 2026-07-05.

### Typed entities
- community: RealtimeVFX
- concept/tool: online procedural node editor
- concept: PBR material generation
- community: Tech-Artists.org
- role: technical director / TD
- concept/tool: visual workflow builder
- DCC: Maya
- language: Python
- concept: plugin-backed pipeline framework

### Explicit relationships
- Procedural material editors complement technical-art prototyping when node graphs can generate reusable VFX or PBR texture sources.
- Visual pipeline builders complement plugin-based DCC pipelines by separating workflow graph design from core implementation.
- Forum discovery posts depend-on follow-up repository, demo, license, data model, and failure-mode review before production adoption.

### HoneyDrunk implications
- Keep procedural browser/node editors on the material-prototyping watchlist, but validate export formats, licensing, node restrictions, and offline/privacy posture before use.
- If HoneyDrunk builds DCC pipeline automation, consider visual workflow graphs for TD readability only after the plugin API and versioning model are stable.

### Quality notes
- Both sources are community-discovery signals with limited technical depth. They should seed follow-up, not workflow adoption.

## 2026-07-07 compile additions: Blender roadmap visibility

### Source-backed claims
- Blender Foundation introduced a public Blender Roadmap as a curated, up-to-date overview of major ongoing projects and recently completed features, with project cards linking to project pages, issues, pull requests, or development blog posts. Source: `raw/2026-07-07-web-introducing-the-blender-roadmap.md`. confidence: 1 Blender Foundation source, last-confirmed 2026-07-07.
- The roadmap is explicitly not a complete view of Blender development; triage, maintenance, bug fixes, documentation, and module work remain outside the curated featured-project view. Source: `raw/2026-07-07-web-introducing-the-blender-roadmap.md`. confidence: 1 source, last-confirmed 2026-07-07.

### Typed entities
- organization: Blender Foundation
- artifact: Blender Roadmap
- site: `code.blender.org/roadmap/`
- site: `developer.blender.org/`
- concept: featured project card

### Explicit relationships
- Roadmap visibility complements pipeline planning by linking high-level feature direction to technical implementation artifacts.
- Curated roadmap entries do not supersede module-level issue tracking, maintenance work, or release-note verification.

### HoneyDrunk implications
- For Blender pipeline scouting, use the roadmap as a first stop for upcoming feature direction, then follow linked project pages/issues before making toolchain assumptions.
- Treat roadmap absence as non-evidence; maintenance or module work may still affect HoneyDrunk workflows.

### Quality notes
- Blender Foundation is authoritative for roadmap existence and intent. Feature availability and timelines still need direct project-page or release validation.

## 2026-07-08 compile additions: Houdini UV QA, world-surface blending, and large landscape shortcuts

### Source-backed claims
- 80 Level reports SideFX Labs' UV Grid Texture COP as a procedural Houdini Copernicus node for testing UV layout quality, orientation, texel density, distortion, seams, and island distribution. Source: `raw/2026-07-08-rss-80-level-new-copernicus-node-for-testing-uv-layouts-on-3d-models.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 trade/tooling source, last-confirmed 2026-07-08.
- A Polycount discussion on isometric/top-down Unity environments reinforces that ground, road, sidewalk, gravel, and building workflow choices are context-dependent; modular, unique, tileable, and hybrid approaches can all be right depending on view distance, layout, engine, and content goals. Source: `raw/2026-07-08-rss-polycount-ground-and-buildings-pipeline-workflow-approaches.md`. confidence: 1 community discussion source, last-confirmed 2026-07-08.
- The same thread points to texture blending through vertex paint, heightmaps, normals, world masks, baked masks, world-aligned textures, and logic-driven masks as likely approaches for natural transitions between roads, grass, mud, leaves, and similar surface details. Source: `raw/2026-07-08-rss-polycount-ground-and-buildings-pipeline-workflow-approaches.md`. confidence: 1 community discussion source, last-confirmed 2026-07-08.
- A Polycount landscape thread suggests Forest Pack-style scattering, Arnold stand-ins/proxies, camera-dependent LOD, OSL/noise masks, UVW randomization, texture variants, and large unique textures plus close-up foliage coverage as pragmatic options for a 3ds Max/Arnold aerial-to-ground landscape shot. Source: `raw/2026-07-08-rss-polycount-how-to-create-a-realistic-landscape.md`. confidence: 1 community discussion source, last-confirmed 2026-07-08.

### Typed entities
- tool: Houdini Copernicus
- toolkit: SideFX Labs
- node: UV Grid Texture COP
- tool: UV Visualize SOP
- engine: Unity
- tool: Blender
- tool: Substance
- tool: 3ds Max 2027
- renderer: Arnold
- plugin: Forest Pack
- shader concept: world-aligned texture
- shader concept: vertex paint / heightmap / world mask texture
- shader concept: OSL noise

### Explicit relationships
- UV-grid procedural textures complement asset QA by surfacing layout defects before material authoring hides them.
- Environment-surface workflows depend-on camera distance, surface topology, material transitions, procedural variation goals, and engine constraints.
- Texture blending uses masks and source geometry/terrain data to transition between surfaces more naturally than hard modular tile boundaries.
- Large landscape shots can trade perfect ground detail for scattering, proxy/LOD strategy, unique broad textures, and foliage coverage near camera.

### HoneyDrunk implications
- For top-down Unity environment prototypes, decide early whether roads/ground are modular, unique meshes, terrain decals/masks, or hybrids; the decision should come from camera, loading, and generation needs.
- Keep surface-transition shader/mask tests as technical-art spikes before a procedural map or raid layout depends on them.
- Treat Polycount advice as scouting language; run small proof scenes in the actual engine/render path before turning it into production workflow.

### Quality notes
- Community forum sources are useful for terminology and workflow options but low authority. No user images or personal contact details were promoted.

## 2026-08-12 compile additions: ComfyUI material sync and Blender 4.5 LTS

### Source-backed claims
- A Tech-Artists.org discovery post reports ComfyUI-MaterialSync as a custom ComfyUI node that sends generated PBR texture maps to Blender, Maya, and Unreal Engine, then creates or assigns materials automatically. Source: `raw/2026-08-12-rss-tech-artists-org-comfyui-materialsync-for-blender-maya-and-unrealengin.md`. confidence: 1 low-detail community discovery source, last-confirmed 2026-08-12.
- The post lists Blender, Maya, and Unreal support, automatic PBR map detection, material creation/texture assignment, and one-click sync from ComfyUI as current features, but does not provide enough captured detail to assess repository quality, license, or security. Source: `raw/2026-08-12-rss-tech-artists-org-comfyui-materialsync-for-blender-maya-and-unrealengin.md`. confidence: 1 low-detail source, last-confirmed 2026-08-12.
- Blender 4.5 LTS was initially released on July 15, 2025, is supported until July 2027, and is positioned by Blender as an LTS release with full Vulkan support and quality-of-life improvements. Source: `raw/2026-08-12-web-blender-4-5-lts.md`. confidence: 1 Blender Foundation source, last-confirmed 2026-08-12.
- The captured Blender 4.5 LTS page lists maintenance releases through 4.5.12 on July 21, 2026, indicating active LTS servicing. Source: `raw/2026-08-12-web-blender-4-5-lts.md`. confidence: 1 Blender Foundation source, last-confirmed 2026-08-12.

### Typed entities
- project: ComfyUI-MaterialSync
- tool: ComfyUI
- application: Blender
- application: Maya
- engine: Unreal Engine
- material type: PBR texture maps
- release: Blender 4.5 LTS
- graphics API: Vulkan
- date: 2025-07-15 initial Blender 4.5 LTS release
- date: 2027-07 support horizon

### Explicit relationships
- ComfyUI-MaterialSync connects generative texture workflows to DCC/engine material assignment, but depends-on repository, license, installer, and security review before pipeline use.
- Blender 4.5 LTS supersedes earlier non-LTS assumptions for Blender pipeline scouting when long support windows and Vulkan support matter.
- LTS maintenance releases complement production-pipeline stability, but add-on compatibility still depends-on project-specific testing.

### HoneyDrunk implications
- Treat ComfyUI-MaterialSync as a technical-art lead, not an approved dependency, until the source repository, license, installer behavior, file/network access, and supported host versions are reviewed.
- For Blender-based tools, prefer 4.5 LTS as the current stable baseline candidate, then validate add-ons, Python scripts, GPU/Vulkan behavior, and export paths on actual project assets.

### Quality notes
- Blender Foundation is authoritative for Blender release posture. The MaterialSync source is low-detail forum evidence and needs primary repository review.

## 2026-08-13 compile additions: stylized 3D environment workflow

### Source-backed claims
- 80 Level's Angelo Ciervo interview describes a stylized environment workflow moving from 2D concept and mood boards into Unreal Engine blockout, Blender modular asset breakdown, mid-poly production, Substance 3D Designer/Painter texturing, trimsheets, decals, World Creator terrain, and final composition/lighting work. Source: `raw/2026-08-13-web-breakdown-turning-a-2d-concept-into-a-detailed-stylized-3d-scene.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 trade/interview source, last-confirmed 2026-08-13.
- The workflow emphasizes production organization: consistent naming across Blender and Unreal, reusable modular pieces, texel-density management, plugin-assisted export, and treating reusable materials/trim sheets/foliage as long-term assets. Source: `raw/2026-08-13-web-breakdown-turning-a-2d-concept-into-a-detailed-stylized-3d-scene.md`. confidence: 1 source, last-confirmed 2026-08-13.
- The source frames painterly look development as a combination of brush-stroke texture alphas, roughness/color variation, vertex painting, decals, fog/cloud cards, foliage shaders, and controlled foreground/midground/background detail. Source: `raw/2026-08-13-web-breakdown-turning-a-2d-concept-into-a-detailed-stylized-3d-scene.md`. confidence: 1 source, last-confirmed 2026-08-13.

### Typed entities
- artist: Angelo Ciervo
- engine: Unreal Engine
- DCC/tool: Blender
- tool: Substance 3D Designer
- tool: Substance 3D Painter
- tool: ZBrush
- tool: World Creator
- plugin/tool: Blender For Unreal Engine
- concept: stylized environment art
- artifact: trimsheet
- technique: painterly material texturing

### Explicit relationships
- Stylized environment production depends-on concept translation, modular asset planning, organized naming, reusable materials, and engine-context lighting checks.
- Painterly material style uses texture, shader, roughness, decal, and composition controls together rather than one texture pass alone.
- Technical-art organization complements art direction because large environments fail when assets, UVs, folders, and material variants are not controlled.

### HoneyDrunk implications
- For stylized environment prototypes, keep blockout, naming, trimsheet, reusable foliage/material, and engine round-trip rules explicit before asset count grows.
- Treat 80 Level workflow interviews as reference language and checklist seeds; validate performance, licensing, and engine-specific constraints in actual prototype scenes.

### Quality notes
- Trade/interview source. Useful for workflow vocabulary and art-direction references, not proof of HoneyDrunk pipeline fit.

## 2026-08-14 compile additions: Photoshop Workfront Fusion module deprecation

### Source-backed claims
- Adobe Workfront Fusion documentation says some legacy Adobe Photoshop modules stop working after 2026-07-30 because of Photoshop API deprecations; affected scenarios should migrate to updated modules such as `Create or edit a composite`, `Execute Photoshop actions, scripts, and transformations`, and `Generate a manifest`. Source: `raw/2026-08-14-web-adobe-help-center-adobe-photoshop-modules-for-workfront-fusion.md`. confidence: 1 Adobe documentation source, last-confirmed 2026-08-14.
- The Photoshop connector requires an active Photoshop account, Firefly Services license, and Adobe Developer Console credentials; connection setup may use JWT or server-to-server credentials depending on configuration. Source: `raw/2026-08-14-web-adobe-help-center-adobe-photoshop-modules-for-workfront-fusion.md`. confidence: 1 source, last-confirmed 2026-08-14.

### Typed entities
- product: Adobe Workfront Fusion
- connector: Adobe Photoshop connector
- API: Adobe Photoshop API
- license: Firefly Services
- module: `Create or edit a composite`
- module: `Execute Photoshop actions, scripts, and transformations`
- module: `Generate a manifest`
- deprecated module family: Photoshop legacy modules

### Explicit relationships
- Updated Photoshop modules supersede legacy Fusion modules after the 2026-07-30 API deprecation deadline.
- Photoshop automation depends-on Adobe account/license state and credential custody, not only scenario design.

### HoneyDrunk implications
- If HoneyDrunk automates Photoshop through Workfront Fusion, inventory scenarios for legacy module names before assuming existing automations still run.
- Treat Adobe connector credentials as production secrets and prefer server-to-server setup where it fits lifecycle and audit needs.

### Quality notes
- Adobe documentation is authoritative for the connector. No credential values or private workflow details were present in the raw source.

## 2026-08-20 compile additions: browser-native particle/VFX authoring

### Source-backed claims
- A RealtimeVFX community/product post describes NixieFX as a browser-based particle editor for web-game VFX with engine-style authoring features, local JSON projects, Three.js and PixiJS runtimes, and diagnostics for export/runtime limitations. Source: `raw/2026-08-20-rss-realtimevfx-nixiefx-a-browser-based-particle-editor-for-three-js-and-p.md`; page: [[browser-native-gpu-creative-tools]]. confidence: 1 community/product post, last-confirmed 2026-08-20.

### Typed entities
- tool/product: NixieFX
- runtime/library: Three.js
- runtime/library: PixiJS
- artifact format: JSON
- workflow: web-game VFX authoring

### Explicit relationships
- Browser-native VFX authoring complements technical-art workflows when effects need source-controllable data and runtime diagnostics.
- Separate Three.js and PixiJS render paths mean technical-art QA still needs runtime-specific visual checks.

### HoneyDrunk implications
- Evaluate browser VFX tools with representative effects, target browsers/devices, export diffs, licensing, and runtime parity checks before using them in production prototypes.

### Quality notes
- Community source. Useful scouting signal; verify implementation, license, export schema, and runtime behavior before adoption.

## 2026-08-24 compile additions: Blender 5.2 LTS release

### Source-backed claims
- Blender Foundation released Blender 5.2 LTS on 2026-07-14 with two years of support until July 2028, positioning it as a long-term-production baseline rather than a short-cycle feature release. Source: `raw/2026-08-24-rss-blender-releases-blender-5-2-lts-release-blender.md`. confidence: 1 Blender Foundation source, last-confirmed 2026-08-24.
- Blender 5.2 LTS highlights include experimental procedural physics approaches for hair and cloth in Geometry Nodes, new Geometry Nodes, Compositor string nodes, remote Asset Library hosting, Cycles texture cache, Principled BSDF Thin Wall mode, Grease Pencil fill algorithm/tool updates, sculpting additions, attribute-preserving voxel remesh changes, and VR location scouting. Source: `raw/2026-08-24-rss-blender-releases-blender-5-2-lts-release-blender.md`. confidence: 1 source, last-confirmed 2026-08-24.

### Typed entities
- release: Blender 5.2 LTS
- organization: Blender Foundation
- feature area: Geometry Nodes
- feature area: Cycles
- feature area: EEVEE
- feature area: Grease Pencil
- feature area: Sculpting
- feature: remote Asset Libraries
- feature: VR location scouting

### Explicit relationships
- Blender 5.2 LTS supersedes Blender 5.2 beta scouting for production-baseline planning.
- Remote Asset Libraries complement distributed creative pipelines by allowing hosted asset access instead of only local libraries.
- Geometry Nodes simulation and compositor/rendering changes can affect Blender-to-engine export, lookdev, and procedural content workflows.

### HoneyDrunk implications
- For Blender-based technical-art tooling, evaluate 5.2 LTS as the next long-support baseline after add-on, export, Python API, GPU, and asset-library tests.
- Track remote Asset Libraries and Geometry Nodes simulation work for future shared asset/procedural pipeline spikes.

### Quality notes
- Blender Foundation is authoritative for release/support posture. Feature fit still needs local pipeline validation with HoneyDrunk assets and add-ons.

## 2026-08-26 compile additions: modular VFX libraries and rendering optimization craft

### Source-backed claims
- A RealtimeVFX practitioner describes scaling combat VFX by decomposing AOE and projectile effects into reusable UE5 Niagara component types, each with shared user parameters, then composing variants through data tables. Source: `raw/2026-08-26-rss-realtimevfx-modular-approach-to-aoe-vfx-breakdown.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 community/practitioner source, last-confirmed 2026-08-26.
- The same source says the approach supported many unique variants across projectiles, AOEs, buffs, debuffs, and impacts for a small team with limited artist capacity. Source: `raw/2026-08-26-rss-realtimevfx-modular-approach-to-aoe-vfx-breakdown.md`. confidence: 1 source, last-confirmed 2026-08-26.
- Unity's Mega Cat Studios rendering source reinforces technical-art involvement in optimization: material count, shader texture references, duplicate texture imports, VAT memory, GPU-compute culling, and limited untethered-device resources all require coordination between art and engineering. Source: `raw/2026-08-26-rss-unity-blog-rendering-at-scale-efficient-strategies-for-massive-object-.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 Unity/vendor-authored practitioner source, last-confirmed 2026-08-26.

### Typed entities
- engine: Unreal Engine 5
- system: Niagara
- artifact: data table
- effect type: AOE VFX
- effect type: projectile VFX
- technique: user parameters
- technique: vertex animation textures / VAT
- technique: shader texture-reference audit
- target: untethered devices

### Explicit relationships
- Modular VFX libraries depend-on shared parameter contracts so component variants can be recombined safely through data.
- Data-table assembly complements small-team production by separating effect composition from bespoke authoring.
- Technical-art optimization complements engineering profiling when rendering cost comes from materials, textures, animation representation, and asset duplication.

### HoneyDrunk implications
- For effect-heavy prototypes, define reusable VFX component taxonomies and parameter names before the effect count grows.
- Add material/texture duplication review and VAT memory tradeoff checks to dense-scene optimization passes.

### Quality notes
- RealtimeVFX is useful community evidence and Unity is vendor/practitioner evidence. Both are workflow signals requiring local proof scenes.

## 2026-09-04 compile additions: Blender assistant tools and technical-artist career transition signals

### Source-backed claims
- A Tech-Artists.Org post describes `claude-in-blender`, a Blender N-panel add-on used by a VFX artist to ask Claude Code for small Python tools such as mesh generators, Geometry Nodes starters, and custom operators while continuing normal Blender work. Source: `raw/2026-09-04-rss-tech-artists-org-claude-in-blender-quick-blender-tools-with-claude-code.md`. confidence: 1 community/practitioner source, last-confirmed 2026-09-04.
- The author frames the useful workflow as small-tool generation followed by manual parameter adjustment, not handing a large end-to-end art task to the model. Source: `raw/2026-09-04-rss-tech-artists-org-claude-in-blender-quick-blender-tools-with-claude-code.md`; page: [[ai-assisted-game-development-pipelines]]. confidence: 1 source, last-confirmed 2026-09-04.
- A Tech-Artists.Org career thread suggests senior generalist experience can transfer into technical art through workflow empathy and problem-solving, while studio attitudes toward AI-assisted tool building vary widely and should be asked directly during hiring or vendor/studio evaluation. Source: `raw/2026-09-04-rss-tech-artists-org-is-moving-from-senior-generalist-artist-to-technical-.md`. confidence: 1 community discussion source, last-confirmed 2026-09-04.

### Typed entities
- tool/add-on: `claude-in-blender`
- application: Blender
- product/tool: Claude Code
- role: VFX artist
- role: Senior Generalist Artist
- role: Technical Artist
- engine/tooling: Unity
- engine/tooling: Unreal Engine
- language: Python
- language: C#
- language: C++

### Explicit relationships
- In-editor assistant tools complement technical-art work when they generate small local tools that artists can inspect and tune.
- Generalist art experience can complement technical-art roles by improving tool UX for other disciplines.
- Studio AI policy can contradict individual workflow expectations; hiring/adoption decisions depend-on explicit policy fit.

### HoneyDrunk implications
- Prefer assistant-assisted DCC tooling experiments that generate small, inspectable Blender/Unity/Unreal tools with undo/review paths.
- When hiring or partnering for technical art, ask directly about acceptable AI use, code/tool ownership, review expectations, and target specialization.
- Treat community career advice as signal only; validate compensation, role scope, and engine/language demand against actual job posts before planning.

### Quality notes
- Tech-Artists.Org evidence is community discussion and individual workflow experience. It is useful qualitative signal, not labor-market proof.
## 2026-09-08 compile additions: Niagara tutorials, procedural materials, and shader decisions

### Source-backed claims
- CGHOW opened a Tech-Artists.Org master thread for free UE5 Niagara tutorials and breakdowns, with stated coverage across Niagara system architecture, custom modules, scratch pads, particle logic, emitters, shaders/materials, vector fields, distortion, dissolve/erosion materials, dynamic parameters, and game-ready effects. Source: `raw/2026-09-08-rss-tech-artists-org-realtimevfx-in-unreal-engine-5-niagara-tutorials-brea.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 community/practitioner source, last-confirmed 2026-09-08.
- The same thread's early tutorial notes frame Niagara user parameters plus Blueprint control as a handoff boundary: a VFX asset is more production-ready when a programmer can tune color, life, size, and other variables without duplicating assets. Source: `raw/2026-09-08-rss-tech-artists-org-realtimevfx-in-unreal-engine-5-niagara-tutorials-brea.md`. confidence: 1 source, last-confirmed 2026-09-08.
- 80 Level's interview on a translucent jelly-bear material describes a Substance 3D Designer workflow combining SDF-based shape construction, ZBrush height maps, Shape Splatter v2, layered color/AO/specular/fake-translucency passes, roughness detail, and in-Designer PBR render/post-adjustment for reusable procedural material variation. Source: `raw/2026-09-08-rss-80-level-how-to-create-a-haribo-style-translucent-jelly-bear-candy-mat.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 artist interview source, last-confirmed 2026-09-08.
- The Shader Graph optimization source says moving logic into a Custom Function or handwritten HLSL is only justified when identical rendering specs, generated code, and target-device GPU timings show a meaningful gain beyond noise and maintenance/portability cost. Source: `raw/2026-09-08-rss-dev-to-unity-how-optimized-is-unity-shader-graph-in-unity-6-where-hlsl.md`; page: [[unity-3d-and-realtime-vfx-patterns]]. confidence: 1 practitioner article, last-confirmed 2026-09-08.

### Typed entities
- person/creator: Ashif Ali / CGHOW
- tool/system: Unreal Engine 5 Niagara
- tool/system: Blueprint
- concept: VFX programmer handoff
- tool: Substance 3D Designer
- tool: ZBrush
- technique: signed distance field / SDF
- technique: Shape Splatter v2
- material: fake translucent jelly
- tool: Unity Shader Graph
- language: HLSL

### Explicit relationships
- Exposed VFX parameters complement programmer integration by allowing gameplay systems to vary effects without bespoke duplicated assets.
- Procedural material workflows depend-on reusable shape construction, color layering, roughness/specular tuning, and render/post-process consistency.
- Shader authoring decisions depend-on measured bottlenecks and generated-code inspection, not assumptions that nodes or handwritten code are inherently faster.

### HoneyDrunk implications
- For technical-art workflows, treat exposed effect parameters and Blueprint/script control as acceptance criteria for reusable effect assets.
- For material R&D, keep procedural graph recipes when they allow fast shape/style variation and document which effects are faked versus physically simulated.
- For shader optimization tasks, require identical-spec A/B captures, generated code, variant counts, GPU time, and image-quality checks.

### Quality notes
- 80 Level is artist-interview evidence; DEV.to is practitioner guidance; forum sources are community evidence and should be validated through local reproduction.

## 2026-09-10 Maya API gap and Unity technical-art automation

### Sources
- [Tech-Artists.Org: Array attributes in Maya Python API 2 MPxNode](../raw/2026-09-10-rss-tech-artists-org-array-attributes-in-maya-python-api-2-mpxnode.md)
- [Unity Blog: Official Unity plugin for Claude Code](../raw/2026-09-10-rss-unity-blog-official-unity-plugin-for-claude-code.md)

### Typed entities
- `tool`: Maya Python API 2.0
- `class`: MPxNode
- `concept`: array compound attribute
- `tool`: Unity plugin for Claude Code
- `workflow`: engine-specific technical-art automation

### Claims
- The Maya forum source records an unresolved practitioner problem: a Python API 2.0 MPxNode with array compound attributes manually computes but does not evaluate correctly during animated playback. confidence: 1 source, last-confirmed 2026-09-10
- Unity's Claude Code plugin includes technical-art-relevant skills for sprites, atlases, tilemaps/rule tiles, Shader Graph custom nodes, URP render graph validation, audio, navigation, physics, WebGL/WebGPU optimization, and localization. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- Maya custom-node reliability depends-on correct dependency graph evaluation behavior, especially for animated playback.
- Engine-specific agent skills complement technical-art automation only when generated changes are inspectable and reversible.

### HoneyDrunk implications
- Treat the Maya source as a gap, not an answer; reproduce with a minimal scene before writing any local MPxNode guidance.
- For Unity technical-art automation, require visible diffs, Editor-state capture, and asset rollback before adopting agent-authored changes.

### Quality notes
- The Maya source is a question without a captured solution and is therefore low-confidence gap evidence. Unity plugin claims require local install validation.

## 2026-09-11 Adobe packaging and rejected short VFX troubleshooting source

### Sources
- [Adobe Developer Blog: How to Customize Your Adobe Creative Cloud Extension Package](../raw/2026-09-11-rss-adobe-developer-blog-how-to-customize-your-adobe-creative-cloud-extens.md)

### Typed entities
- `platform`: Adobe Creative Cloud
- `extension runtime`: CEP
- `package format`: ZXP
- `manifest`: MXI
- `file type`: `csxs`
- `file type`: `ordinary`

### Claims
- Adobe's CEP packaging source says extension-package customization is driven by an `.mxi` manifest that must match the package folder structure and declare files, destinations, product compatibility, UI access, license text, and related metadata. confidence: 1 old Adobe developer source, last-confirmed 2026-09-11
- The 2026-09-11 sourcing pass rejected a RealtimeVFX Niagara Data Channel Writer forum question as too short and unresolved for durable wiki promotion, reinforcing the quality bar for troubleshooting captures. confidence: 1 sourcing receipt, last-confirmed 2026-09-11

### Explicit relationships
- Creative-tool package reliability depends-on declared install manifests, file roles, destination paths, and host compatibility.
- Short unresolved forum questions can surface gaps but do not supersede tested technical-art guidance without a reproduction or solution.

### HoneyDrunk implications
- Keep [[creative-tool-extension-packaging]] as a manifest checklist seed, but verify current Adobe UXP/CEP status before using MXI guidance.
- For VFX troubleshooting sources, require a reproduction, engine version, and confirmed workaround before promoting to reusable technique pages.

### Quality notes
- Adobe source is official but old. The rejected VFX item is referenced only as source-quality evidence from `output/lore-sourcing-last-run.md`; the rejected raw file is not present in the current source batch.

## 2026-09-12 Blender hair rigging and audio-to-scene research signals

### Sources
- [80 Level: This free Blender tool makes hair rigging easier](../raw/2026-09-12-rss-80-level-this-free-blender-tool-makes-hair-rigging-easier.md)
- [80 Level: EchoForge uses spatial sound to build 3D worlds in Unity](../raw/2026-09-12-rss-80-level-echoforge-uses-spatial-sound-to-build-3d-worlds-in-unity.md)

### Typed entities
- `application`: Blender 4.5 LTS
- `tool`: free Blender hair-rigging extension
- `asset type`: stylized hair cards
- `project`: EchoForge
- `concept`: procedural soundscape visualization
- `accessibility domain`: deaf and hard-of-hearing visualization

### Claims
- The Blender hair-rigging source describes a free Blender 4.5 LTS extension that creates deform bone chains from selected hair tips, with controls for bone count, coverage, root depth, chain direction, strand following, and open or closed hair geometry. confidence: 1 80 Level/tool source, last-confirmed 2026-09-12.
- EchoForge is relevant to technical-art R&D because it turns semantic/spatial audio analysis into procedural 3D layout hints, including visible source/confidence regions rather than exact reconstruction claims. confidence: 1 80 Level/project-interview source, last-confirmed 2026-09-12.

### Explicit relationships
- Hair-rigging automation complements technical-art production when it preserves artist control over root/tip selection, chain count, and geometry type.
- Audio-to-scene tools complement accessibility and previsualization workflows when uncertainty is represented as part of the authored output.

### HoneyDrunk implications
- Trial small Blender rigging extensions on disposable assets first, checking undo behavior, naming, deformation quality, and export compatibility.
- Treat soundscape-to-scene generation as a research prompt for interactive visualization rather than production-ready worldbuilding.

### Quality notes
- 80 Level sources are discovery/interview evidence. Extension behavior and EchoForge fidelity require local reproduction before pipeline adoption.

## 2026-09-15: Remote asset packaging boundaries

### Typed entities

project: Blender; concept: remote asset library; file: self-contained blend asset; concept: static HTTP catalog.

### Claims and evidence

- Blender's July 22 account describes static HTTP hosting of JSON listings, previews, and assets, with on-demand download, optional remote access, advance downloads for offline use, and compatibility constraints in listings. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-blender-developer-remote-asset-libraries.md)
- Each asset must be self-contained in one blend file with external media packed and no links to other blend files; importing an asset downloads the whole file. Multi-file assets, authorization hooks, and richer versioning are discussed as possible extensions without guaranteed schedules. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-blender-developer-remote-asset-libraries.md)

### Explicit relationships

Remote asset libraries use static listings and depend-on self-contained packaging. This adds packaging detail to the existing Blender release record and links to [[unity-3d-and-realtime-vfx-patterns]] for engine-side asset use.

### Decision and quality notes

Official-project summary supports the described design at publication. A possible authorization extension is not an access-control guarantee for a deployed catalog. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: What packaging, offline-cache, compatibility, download-size, and access-control checks would qualify a static Blender asset catalog for HoneyDrunk? See [[indexes/gaps]].

## 2026-09-15: Experimental node-based hair and cloth

### Typed entities

project: Blender; concept: Geometry Nodes; concept: XPBD solver; concept: rest geometry; concept: effector.

### Claims and evidence

- Blender's July 30 account describes experimental 5.2 LTS hair and cloth assets built around an XPBD solver. Rest geometry relates original and deformed hair attachment surfaces; colliders, forces, tagged geometry, and staged custom behavior provide effectors. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-blender-geometry-nodes-physics.md)
- Users can modify node groups or work directly with the solver using typed bundles and attributes. Multiple solvers are an architectural aim; fluid, rigid-body integration, solver interoperability, and further collision work remain ongoing development in this account. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-blender-geometry-nodes-physics.md)

### Explicit relationships

Approachable simulation assets use solver-backed node groups. Hair attachment depends-on rest/deformed geometry relationships; planned integration does not establish shipped interoperability.

### Decision and quality notes

Official-project summary retaining experimental status. It extends existing Blender release coverage without upgrading stability or treating plans as released features. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which procedural hair/cloth assets need solver, collision, rest-geometry, export, and stability validation before Blender node physics enters production? See [[indexes/gaps]].

## 2026-09-18: Shared geometry core and cross-host determinism

### Typed entities

project: Edgy; project: Cinema 4D; project: Blender; concept: host adapter; concept: deterministic geometry; concept: batched Boolean subtraction.

### Claims and evidence

- The Edgy developer describes a shared points-and-polygons core without host-specific types, deterministic input/seed checks across Cinema 4D and Blender, and host adapters for presentation and material assignment. Shared parameter tables reduce preset drift while preserving user choices such as seed and eligible edges. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-edgy-cross-host-procedural-geometry.md)
- The account describes batched Boolean cutters and reports cutter count dominating one workload. Adaptive tessellation reduced one scene from 40 to 13 seconds; floating-point changes complicated animation cache reuse. These are author measurements rather than general performance guarantees. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-edgy-cross-host-procedural-geometry.md)

### Explicit relationships

Cross-host procedural geometry uses a shared computational core and adapters; consistent presets depend-on shared parameter generation. See [[creative-tool-extension-packaging]] for distribution concerns.

### Decision and quality notes

Creator interview summary. Validate geometry/export budgets and deterministic outputs with representative real-time assets before adopting the technique. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which cross-host geometry fixtures verify seeded outputs, material adapters, preset intent, animation-cache stability, and real-time export cost for a shared procedural core? See [[indexes/gaps]].


## 2026-09-19: Scene passes expose production tradeoffs before polish

### Typed entities

person: Irmak Çavun; project: Unreal Engine; project: Substance 3D Designer; concept: modular environment; concept: layered master material.

### Claims and evidence

- Çavun describes evaluating representative models, textures, lighting, and composition together in-engine before detailed polish. Larger modular pieces and smaller snapping elements support assembly, while parameterized aging/damage materials and a tile-damage generator support variation. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-technical-art-environment-production-passes.md)
- The scene uses a shared layered Unreal master material with RGB masks, vertex paint, and texture paint; water, sky, and decals are exceptions. Final passes refine blending, a small decal set, and light sources individually before reviewing their combined result. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-technical-art-environment-production-passes.md)

### Explicit relationships

Environment iteration uses representative scene passes; asset variation uses reusable materials and controlled parameters. See [[unity-3d-and-realtime-vfx-patterns]] for separate engine-specific evidence.

### Decision and quality notes

Single artist portfolio breakdown. Reported efficiency does not establish runtime performance, prove cross-engine equivalence, or prohibit unique textures. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which representative environment passes and material variants reveal art-direction changes early, and what runtime, memory, and visual checks qualify the shared-material approach for HoneyDrunk assets? See [[indexes/gaps]].


## 2026-09-19: Texture-cache design trades memory against loading and replay

### Typed entities

person: Brecht Van Lommel; project: Blender Cycles; concept: texture tile cache; concept: mip level; concept: kernel replay.

### Claims and evidence

- Van Lommel’s May design article describes a Blender 5.2 LTS texture cache loading needed tiles and mip levels from generated tx files. GPU misses are batched, missing tiles loaded, and kernels relaunched; replay must avoid unintended side effects. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-blender-cycles-texture-cache.md)
- Render-tile progress drives eviction. Smaller render tiles can relieve memory pressure at a performance cost, and reduced texture resolution can improve viewport memory/load time. Benefits depend on scene composition and texture versus geometry memory. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-blender-cycles-texture-cache.md)

### Explicit relationships

Texture residency uses generated cache files and demand loading; useful savings depend-on scene composition, storage, and replay behavior.

### Decision and quality notes

Historical development design, not a newly verified release status. Preserve the later Blender release coverage above; the May unfinished-work status does not supersede it. Same-project sources do not independently validate performance. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which representative Blender scenes and devices need cache-generation, storage, tile-size, resolution, and memory/render-time measurements before texture caching becomes a pipeline default? See [[indexes/gaps]].


## 2026-09-22: Material reuse starts with modular planning and renderer checks

### Typed entities

person: Nore Pollentier; project: Blender; project: Unreal Engine; project: ZBrush; project: Substance; concept: modular asset family; concept: channel-packed texture.

### Claims and evidence

- Pollentier's Ankara environment breakdown plans references, modularity, and materials before blockout. Mesh pivots accommodate irregular architecture, wall topology supports vertex painting, and height/occlusion detail precedes final color. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-technical-art-modular-material-production.md)
- The workflow reuses trims, tiling textures, decals, and variants, packs channels for material needs, checks base materials before post-processing, and repeatedly inspects exports in the engine. Texel density and displacement choices remain project-specific. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-rss-technical-art-modular-material-production.md)

### Explicit relationships

Reusable environments use modular mesh and material families; appearance validation depends-on the target renderer. See [[unity-3d-and-realtime-vfx-patterns]] for related cross-engine production evidence.

### Decision and quality notes

One production interview, consistent with earlier modular-workflow accounts but not a controlled performance benchmark. Preserve editable source assets and validate target-renderer appearance and cost. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which reusable mesh/material families, pivot rules, packed texture channels, and in-engine appearance/cost checks should define a HoneyDrunk environment-art pilot? See [[indexes/gaps]].


## 2026-09-22: Prop budgets follow silhouette and material readability

### Typed entities

person: Rajan Verma; project: Marmoset Toolbag 5; concept: silhouette budget; concept: baked detail; concept: UV allocation; concept: material readability.

### Claims and evidence

- Verma describes a game-ready antique camera constrained to about 25,000 triangles and one 2K texture sheet. Geometry retains silhouette-critical form while baking carries smaller details; UV allocation follows presentation importance. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-technical-art-camera-prop-material-budget.md)
- Leather, paint, metal, glass, and bellows receive separate material treatment. Wear follows handling and construction rather than uniform noise; roughness, subtle color, and controlled highlights distinguish dark materials under final presentation lighting. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-technical-art-camera-prop-material-budget.md)

### Explicit relationships

Asset budgets use presentation priorities; material readability depends-on plausible surface variation and final lighting. Baking preserves detail while reducing final geometry.

### Decision and quality notes

One artist production example, not a universal geometry/texture target. Define the intended view and lighting before assigning budgets or copying the numerical limits. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which target views, silhouette features, UV priorities, wear evidence, and final-lighting checks should determine geometry and texture budgets for HoneyDrunk props? See [[indexes/gaps]].


## 2026-09-26: Reusable rust materials begin with physical structure and controlled variation

### Typed entities

person: Loic Anquetil; project: Substance 3D Designer; concept: procedural rust; concept: pitted material; concept: exposed parameter.

### Claims and evidence

- Anquetil's interview describes using close-up references to establish corrosion granularity, relief, and small variations before emphasizing color. A foundational pitted material connects breakup, height, roughness, and color; later variants add paint, dirt, and corrosion stages. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-procedural-rust-material-structure-and-reuse.md)
- Exploratory grayscale-noise combinations are rebuilt into controlled procedural graphs. Exposed parameters, logical node groups, and readable graphs support reuse by other artists; modifying existing noise graphs is presented as practical production work. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-procedural-rust-material-structure-and-reuse.md)

### Explicit relationships

Material variation uses a shared structural foundation; artist reuse depends-on controlled parameters and readable graphs. See [[unity-3d-and-realtime-vfx-patterns]] for target-engine validation.

### Decision and quality notes

Practitioner interview linked to a commercial asset collection. No runtime performance, engine compatibility, or universal realism result is established; evaluate a small inspectable material family. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which reference-driven rust structure, exposed parameters, and target-engine appearance and cost checks would qualify a reusable HoneyDrunk material family? See [[indexes/gaps]].


## 2026-09-27: Layered creature materials require controlled lighting and displacement

### Typed entities

person: Nikhil K S; project: Mari; project: Arnold; concept: material layering; concept: masked displacement; concept: coat wetness.

### Claims and evidence

- The artist starts from an existing sculpt, UVs, and rig, combining Mari tileables, procedural variation, and projected photographic detail. Base-color variation informs roughness and specular maps, while a separate coat controls wetness without making all regions uniformly glossy. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-creature-material-layering-and-displacement.md)
- Individually masked, restrained displacement layers combine with subsurface scattering, roughness, and color in Arnold. Deliberate lighting checks and localized painted or sculpted detail preserve shape control when automatic conversion is insufficient. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-creature-material-layering-and-displacement.md)

### Explicit relationships

Creature look development uses editable material layers; convincing surface response depends-on displacement amplitude and lighting. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

One offline-rendering case study. Reusable authoring ideas do not establish real-time shader equivalence or cost; greater displacement is not itself evidence of realism. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which editable layer structure, displacement limits, lighting references, and real-time shader cost and appearance tests would qualify these creature-material techniques for HoneyDrunk assets? See [[indexes/gaps]].


## 2026-09-28: Environment prototypes need asset, template, and audio integration checks

### Typed entities

person: Volodymyr Donchenko; project: Unreal Engine; project: 3ds Max; project: Blender; concept: asset reuse; concept: spatial audio; concept: template adaptation.

### Claims and evidence

- Donchenko describes reusing a 3ds Max asset collection and lighting palette in an Unreal Engine technical demo. Blender tooling and baked vertex colors supported procedural material import; flight and AI templates still required manual adaptation. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-hovercraft-environment-and-audio-production.md)
- The production account separates attenuated location-based sound from continuously looping background music. The score was composed, mixed, exported, and tested in the scene, making audio integration part of the environment prototype rather than only a final export task. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-hovercraft-environment-and-audio-production.md)

### Explicit relationships

Environment production uses reusable assets and templates; coherent playback depends-on separate spatial-sound and background-score behavior. See [[gamedev-production-and-community-signals]].

### Decision and quality notes

Creator demo account rather than a shipped-game benchmark. Broad rendering-performance claims are not promoted; asset adaptation, workstation limits, and in-scene evaluation remain production costs to measure. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Which asset imports, material conversions, template adaptations, spatial-audio behaviors, music loops, and target-device costs should a HoneyDrunk environment prototype validate before content expansion? See [[indexes/gaps]].


## 2026-09-29: Scene-stored bake settings and engine export conventions

### Typed entities

project: Blender; library: Fyr Baker; concept: texture baking; concept: projection cage; concept: channel packing; concept: export preset.

### Claims and evidence

- 80 Level describes Fyr Baker storing bake configuration with a Blender scene, regenerating selected outputs, and retaining generated maps for preview and export. Transfers include cage-controlled high-to-low projection, material channels, identifiers, and vertex colors. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-blender-texture-bake-configuration-and-export.md)
- The article highlights channel packing, export naming, and engine-oriented presets. It specifies Blender 5.1 or newer and distinguishes the cross-platform add-on from its native renderer, which is limited to supported Windows GPU systems. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-blender-texture-bake-configuration-and-export.md)

### Explicit relationships

Repeatable baking uses scene-stored configuration; engine material reconstruction depends-on packed-channel and export conventions. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Trade-press capture with developer-attributed performance claims, not an independent comparison or an established replacement for existing tools. Platform compatibility must be checked per renderer and device. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which Blender version, GPU backend, cage behavior, packed channels, and engine material reconstruction tests qualify Fyr Baker for HoneyDrunk asset iteration? See [[indexes/gaps]].


## 2026-09-29: Layered destruction preserves parent identity and motion before activation

### Typed entities

person: Jae Jun Yi; project: Houdini; concept: layered fracture; concept: parent identity; concept: inherited motion; concept: activation condition.

### Claims and evidence

- Jae Jun Yi describes refracturing selected pieces of an approved Houdini simulation while preserving parent identifiers and transferring position, orientation, velocity, and related motion data. New fragments follow inherited motion until activation starts their own simulation. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-houdini-layered-destruction-motion-continuity.md)
- The workflow permits local detail or timing changes without rebuilding every approved movement. Stretched constraints and overlapping fragments can still cause violent activation; the artist describes reduced collision sizes as one mitigation. Large overall motion changes may require rerunning the base simulation. confidence: 1 source, last-confirmed 2026-09-29 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-29-rss-houdini-layered-destruction-motion-continuity.md)

### Explicit relationships

Layered refinement depends-on parent identity and transferred state; independent fragment motion depends-on activation conditions. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Practitioner interview suited to baked destruction and controlled cinematic views, not a general interactive-destruction solution or independent performance validation. Source-specific claims remain provisional single-source evidence; related accounts and derived query outputs add no independent confirmation. Open question: Which parent-identity, inherited-motion, activation, collision, and constraint tests preserve approved HoneyDrunk destruction shots through local fracture refinements? See [[indexes/gaps]].


## 2026-09-30: UE5 Shader Optimization: Materials, Custom HLSL, and Global Shaders with RDG

### Typed entities

project: Unreal Engine 5; library: HLSL; concept: shader permutation; concept: pipeline state object.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-shader-runtime-permutation-pso-costs.md) records the following attributed summary:

This UE5 guide distinguishes runtime GPU cost, shader compilation and permutation cost, and first-use pipeline-state hitches. Material graphs already compile into HLSL; moving logic to custom code can inhibit optimizations rather than improve performance. The guide recommends choosing the simplest suitable authoring layer and profiling reproducible scenes on target hardware. Static switches trade runtime branching for compiled variants, while PSO preparation addresses a separate class of hitch.

### Capture interpretation for HoneyDrunk

For HoneyDrunk technical art, measure the expensive pass and workload before rewriting shader logic. The stated engine baseline is documentation-based, not proof that every example was compiled or run.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Shader optimization depends-on target-hardware profiling; static switches trade runtime branches for compiled variants. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Which target scenes separate HoneyDrunk GPU cost, shader compilation/permutation cost, and first-use PSO hitches? See [[indexes/gaps]].


## 2026-10-03: Basalt environment variety comes from reuse and art direction

### Typed entities

person: Artur Artinian; project: Sonata of the Stones; library: Unreal Engine; concept: asset reuse; concept: RGB mask.

### Claims and evidence

Artinian describes a basalt environment built from roughly five unique meshes: one pillar has six subtly different sculpted faces, with grouped variants and rotation/scale supporting composition. Tileable stone plus RGB edgewear/dirt/variation masks, decals, asymmetry, low-camera framing, and additional lighting break repetition while retaining material identity. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-02-rss-recreating-armenia-s-natural-monument-made-up-of-basalt-columns-in-3d.md)

### Explicit relationships

Environment variety uses reused geometry and masks; scene readability depends-on composition and lighting. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Artist interview and scene-specific account. No runtime performance figures or independently inspected project; dramatic lighting and limited unique assets do not guarantee device-budget compliance. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Can a HoneyDrunk environment reuse a small asset set while passing repetition, silhouette, lighting, and target-device checks? See [[indexes/gaps]].


## 2026-10-03: Character anchors and tiered effects preserve multiplayer readability

### Typed entities

project: Marvel Rivals; project: NetEase Games; concept: visual anchor; concept: NPR/PBR shading; concept: asset tier.

### Claims and evidence

The Marvel Rivals art team describes preserving silhouettes, logos, signature equipment, and color anchors across redesigns and skins. Ability effects scale with gameplay role while a custom NPR/PBR model stabilizes character readability. Destruction uses controlled fragment segmentation and VFX-driven debris rather than physical simulation; cross-platform quality tiers and rendering budgets constrain lighting and effects. confidence: 1 source, last-confirmed 2026-10-03 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-03-rss-behind-the-scenes-how-the-marvel-rivals-art-team-builds-a-character.md)

### Explicit relationships

Character recognition depends-on visual anchors; scalable effects use asset tiers and controlled debris. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Team interview, not an engine implementation or independent performance benchmark. The approach is project-specific and does not establish that all debris or destruction gameplay can discard physics. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which visual anchors, ability-tier cues, destruction cover rules, and rendering budgets qualify HoneyDrunk character variants across platforms? See [[indexes/gaps]].


## 2026-10-10: Stylized props allocate topology to final silhouettes and test final lighting

### Typed entities

person: Raphael Fabris; library: Maya; library: ZBrush; library: Substance 3D Painter; project: Unreal Engine; concept: silhouette topology; concept: renderer validation.

### Claims and evidence

Fabris describes replacing blockout topology after sculpted silhouette changes, placing geometry around silhouette and bevel detail for a nondeforming prop, and treating a bent rail separately. His process uses organized fill-layer hand painting and early checks in the final Unreal lighting scene because Painter and engine presentation differ. UV reuse trades density against visibly mirrored detail. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-how-to-make-a-stylized-game-ready-minecart-prop-using-hand-painted-tex.md)

### Explicit relationships

Final topology depends-on deformation and silhouette; texture evaluation uses the target renderer. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Artist case study, not a universal topology recipe or verified runtime asset budget. Tool recommendations are attributed practice, not procurement guidance. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which deformation, silhouette, UV repetition, texel-density, and final-engine lighting checks qualify a HoneyDrunk stylized prop? See [[indexes/gaps]].


## 2026-10-12: Modular lighthouse art uses shared materials and staged composition

### Typed entities

person: Albert Serrano; project: Unreal Engine; library: Blender; library: ZBrush; library: Substance 3D Designer; library: Substance 3D Painter; concept: modular environment; concept: vegetation atlas.

### Claims and evidence

- Serrano describes a Blender blockout checked in Unreal for proportions and camera composition, followed by tileable materials, trims, reusable sculpted wood modules, and a plant atlas with engine-adjustable color. A second camera area reuses the established material set. An extra vertex-color channel applies tinted plaster between wall surfaces; selective decals, particles, lighting and water motion finish the scene. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-web-how-to-build-an-atmospheric-stylized-lighthouse-scene-with-a-custom-mo.md)

### Explicit relationships

The lighthouse scene uses modular assets and shared materials; visual continuity depends-on composition and material blending. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Artist interview without runtime measurements or an inspected project. Lightweight intent is not a proven frame budget, and an Unreal material workflow does not establish a Unity implementation. Public creative attribution retained; unrelated biography and contact profiles omitted. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk modular environment passes texel-density, repetition, blend-channel, overdraw, camera-readability, and target-engine performance checks? See [[indexes/gaps]].


## 2026-10-16: Geometry Nodes workshop separates shipped building blocks from design proposals

### Typed entities

project: Blender; concept: Geometry Nodes; library: nodebpy; project: Molecular Nodes; concept: GPU evaluation; concept: asset review; concept: explicit export.

### Claims and evidence

- The October 5 workshop report distinguishes recent node additions from work-in-progress modal tools, exposed bakes/views, export nodes, dynamic sockets, and GPU evaluation. Proposed export writes require explicit triggering; optional automatic writes would reset off each session. GPU work prioritizes Vulkan/Metal and keeping data resident because CPU/GPU transfers can erase gains. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-geometry-nodes-workshop-september-2026.md)
- The report describes Molecular Nodes storing node groups as Python through nodebpy, while built-in Blender asset integration remains unresolved. Diff/merge drivers and splitting assets into separate blend files are proposed collaboration approaches. nodebpy opens blend files, so the report calls for sandboxing untrusted input. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-geometry-nodes-workshop-september-2026.md)
- Experimental cloth still lacks self-collision and has a weak bending constraint. The workshop favors solver-specific groups with compatible effector interfaces before a generalized multiphysics abstraction. These are design priorities and limits, not delivered production guarantees. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-geometry-nodes-workshop-september-2026.md)

### Explicit relationships

Node asset review uses explicit source representation and versioning; safe export depends-on explicit write controls. GPU benefit depends-on residency and supported operations. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Primary workshop account, not release acceptance. Preserve earlier Blender release history; do not label every discussed node as shipped. Reproduce round trips and final-engine results before choosing an asset pipeline. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned Blender/nodebpy versions pass asset round-trip, sandbox, export, physics-limit, and CPU/GPU transfer tests for HoneyDrunk content? See [[indexes/gaps]].


## 2026-10-16: Creature-chef workflow retains editable sculpt and garment stages

### Typed entities

person: Yuriy Barchuk; project: Breakfast - Chef Extraordinaire; library: ZBrush; library: Marvelous Designer; library: Maya; project: Unreal Engine 5.7; concept: retopology.

### Claims and evidence

- The artist describes blocking silhouette and non-human anatomy before adapting garment patterns around tail and legs. Flattened garment patterns are retopologized, UVs transferred, and the mesh conformed back to the simulation before sculpt cleanup and thickness. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-sculpting-scales-simulating-clothes-for-creature-chef-in-zbrush-marvel.md)
- Scale details use separate sculpt layers and morph targets for reversible intensity changes, followed by cleanup and hand-painted variation over procedural textures. Retopology, baking, posing, and final-engine lighting remain separate stages; the head/body texture allocation prioritizes their visual importance. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-sculpting-scales-simulating-clothes-for-creature-chef-in-zbrush-marvel.md)

### Explicit relationships

Editable creature assets use staged topology, UV, and sculpt representations; final appearance depends-on baking and engine lighting. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Single artist production account, not an asset license, performance benchmark, or proof of game-ready deformation. Exact subdivision, texture, and foliage settings are case-specific. Personal biography and contact profiles are omitted. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk creature asset passes garment/UV round-trip, mouth and tail deformation, texture-memory, source-license, and target-engine lighting checks? See [[indexes/gaps]].


## 2026-10-17: World layouts prove traversal and systemic scope before environment production

### Typed entities

person: Nathan Cheever; project: Mafia III; project: New Bordeaux; concept: route hierarchy; concept: world state; concept: proxy blockout.

### Claims and evidence

- Cheever describes planning routes, landmarks, districts, infrastructure, and possible world states, then testing a 3D proxy at representative and maximum traversal speeds before costly environment production. Painted projections on simple geometry enabled rapid layout and sightline iteration; district artist/designer ownership preserved local design history. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-hidden-design-decisions-behind-believable-open-world-cities.md)
- The retrospective distinguishes planned opportunities from shipped systems: electrical infrastructure remained noninteractive, while trains were removed because traffic, physics, and NPC edge cases exceeded their priority. More than 30 major layout iterations are reported for New Bordeaux. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-rss-hidden-design-decisions-behind-believable-open-world-cities.md)

### Explicit relationships

Readable world layout depends-on traversal metrics and landmarks; systemic scope uses edge-case and production-cost evidence. See [[procedural-world-persistence]] and [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Attributed practitioner retrospective. The checklist transfers as a design hypothesis, not a universal map-size or iteration-count target. Planned infrastructure affordances are not evidence those interactions shipped. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which HoneyDrunk blockout proves route readability, maximum-speed traversal, meaningful dead ends, world-state changes, and affordable systemic edge cases? See [[indexes/gaps]].


## 2026-10-18: Hand-painted shadows use a separate projection pass in a Blender film workflow

### Typed entities

project: BONI IS SCARED; project: EUTHANAZIES; project: Blender; project: Kitsu; concept: shadow-mask reprojection; concept: shot review; concept: hybrid 2D/3D production.

### Claims and evidence

- The studio interview describes building 3D characters, rigs, cameras, and environments, then stylizing with drawn textures/normals, smear frames, and painted shadows. A static-camera render without depth of field provides the surface for drawing shadow masks, which are reprojected before the final animated-camera render with depth of field. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-web-creating-a-thriller-animated-series-with-hand-drawn-textures-in-blende.md)
- The team reports Geometry Nodes setups for cables/snow, curve-based environment deformation, version control, and Kitsu playblast review to coordinate distributed artists. The completed trailer establishes a proof of concept; a story-focused pilot remains dependent on further production. confidence: 1 source, last-confirmed 2026-10-18 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-18-web-creating-a-thriller-animated-series-with-hand-drawn-textures-in-blende.md)

### Explicit relationships

Hybrid film rendering uses 3D composition and 2D reprojection; distributed shot review depends-on versioned publishes. See [[ai-assisted-game-development-pipelines]] and [[game-camera-systems]].

### Decision and quality notes

Practitioner interview, not a realtime rendering benchmark or a delivered full series. Unnecessary personal biography, financial circumstances, and contact details were omitted. Camera movement, deforming surfaces, occlusion, labor, and target-engine feasibility need a representative shot test. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk stylized shot verifies reprojection through motion, deformation and occlusion, versioned review, artist effort, and any required realtime-engine adaptation? See [[indexes/gaps]].


## 2026-10-23: Painterly shading manipulates normals inside renderer-specific graphs

### Typed entities

person: Theodore Daley; project: YMA Painterly; project: Cinema 4D; project: Houdini; project: Redshift; project: Octane; concept: object-space normal; concept: painterly material.

### Claims and evidence

- The artist interview describes using object-space normals and vector transformations to mix hand-painted textures into a material, with controls for base/accent colors, brush scale, contrast, and normal influence. Normal strength can return to the underlying geometric normal rather than permanently changing mesh geometry. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-how-to-make-3d-look-like-a-stylized-painting-with-shaders-in-houdini-c.md)
- The described package has 12 shader presets and tileable 4K textures, with separate Cinema 4D Redshift/Octane and Houdini Redshift versions, including Solaris. The creator reports reorganizing a large node network into labeled groups and focused controls; renderer math and node differences required version-specific work. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-how-to-make-3d-look-like-a-stylized-painting-with-shaders-in-houdini-c.md)

### Explicit relationships

YMA Painterly uses painted textures and normal transformations; renderer portability depends-on the target graph and renderer. See [[unity-3d-and-realtime-vfx-patterns]] and [[creative-tool-extension-packaging]].

### Decision and quality notes

Commercial artist interview with affiliate disclosure; product counts and compatibility are source-reported. This is a DCC rendering workflow, not a Unity shader, realtime performance result, universal OpenPBR portability proof, or a purchase recommendation. Unnecessary biography and personal/social links were omitted. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which representative painterly asset verifies deformation and motion stability, lighting response, render cost, licensing, and any required target-engine shader adaptation? See [[indexes/gaps]].


## 2026-10-23: Bluey hybrid rendering makes camera constraints part of the art pipeline

### Typed entities

project: Bluey's Happy Snaps; project: Gameloft Brisbane; project: Unreal Engine; project: Maya; concept: layered character card; concept: SDF texture; concept: Control Rig; concept: camera constraint.

### Claims and evidence

- The studio interview describes layered camera-facing character planes, SDF masks and shader-driven eyes, skinned skeletons, and Unreal Control Rig. Artists author a hero view, transfer animation across directional views, then adjust it; held props and acute camera views need flattening to preserve the 2D illusion. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-bluey-s-simple-2d-look-required-gameloft-s-most-technically-challenging-art-pipeline.md)
- Environments use authored colors, highlights/shadows, multiple UV layers, and controlled outlines rather than general dynamic lighting. Character rigs and outlines were performance costs on low-end targets, prompting other asset/LOD/compression tradeoffs. Rig revisions could invalidate animation, and brand approval covered interactions and cinematic behavior as well as assets. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-bluey-s-simple-2d-look-required-gameloft-s-most-technically-challenging-art-pipeline.md)

### Explicit relationships

Hybrid 2D/3D rendering depends-on camera, rig, material, and interaction constraints; production reuse uses coordinated asset/version approval. See [[game-camera-systems]] and [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Studio interview, not a reusable shader implementation or independent performance benchmark. The interview varies between seven and eight authored angles, so the durable claim is multi-view authoring rather than an exact universal count. A freely explored world still has camera/NPC constraints; unlit style is not inexpensive by definition. Personal/social links and unnecessary biography were omitted. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which hybrid character prototype verifies all allowed camera angles, prop interactions, rig-update compatibility, outline readability, and weakest-target frame cost before committing to a multi-view art pipeline? See [[indexes/gaps]].


## 2026-10-27: Blender animation operators preserve versioned playback and pose-conversion semantics

### Typed entities

project: Blender 5.2 LTS; concept: pose rotation mode; concept: playback loop mode; concept: in-between operator; concept: rig migration.

### Claims and evidence

- The captured 5.2 release notes add constraint copying, bone duplication/renaming, object-mode in-between tools, Graph Editor selection/visibility/modifier controls, and a default change to Only Insert Available. They describe idempotent animation_pause separately from the play toggle and several playback end/restore/bounce modes. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-blender-5-2-lts-animation-rigging.md)
- Pose-library conversion has explicit rotation-mode limits: quaternion/axis-angle to Euler uses a nearby Euler representation; Euler to quaternion/axis-angle assumes XYZ order; Euler-to-Euler assumes matching order. Preroll does not override the negative-frame preference. These details matter when automating or migrating animation assets. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-blender-5-2-lts-animation-rigging.md)

### Explicit relationships

Rig/animation compatibility depends-on versioned operator defaults and rotation conventions. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Official release-note snapshot with unknown publication date; the page title alone does not establish installed version, final availability, or exporter compatibility. No Blender, rig, saved action, or engine export was exercised. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which saved-rig and automation tests verify keying defaults, mixed rotation orders, bone rename/constraints, playback state, preroll, and exported animation after a pinned Blender upgrade? See [[indexes/gaps]].


## 2026-10-28: Blender pipeline notes require format-specific round trips

### Typed entities

project: Blender 5.2 LTS; concept: glTF; concept: USD; concept: Alembic; concept: color space; concept: export compatibility.

### Claims and evidence

- The captured Blender notes list glTF point-cloud handling, meshopt export, iridescence and dispersion material extensions, export-stopping hooks, and node sorting by name. These producer features do not establish support in a downstream renderer or importer. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-blender-5-2-lts-pipeline-i-o.md)
- USD changes include working-space conversion on import, color-space tagging on export, configurable flushing, and NURBS export as meshes. Alembic additions include visibility and camera F-curves; movie metadata support limits panoramic cameras to full equirectangular views. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-blender-5-2-lts-pipeline-i-o.md)

### Explicit relationships

Asset interchange depends-on producer and consumer format support; USD import uses working-space conversion; Alembic animation uses F-curves. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Official release-note snapshot with unknown publication date. Flagged source defects: the importer list repeats a meshopt export statement, and one Alembic link contains a repository-path typo. Do not infer meshopt import support or released-binary acceptance from those lines; no raw edits made. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which pinned Blender and engine round trips verify extension support, colors, node references, animation/visibility, memory peaks, and meshopt import behavior? See [[indexes/gaps]].


## 2026-11-01: Blender 5.3 splat notes describe upcoming import and rendering with material limits

### Typed entities

project: Blender 5.3; concept: Gaussian splat; concept: point cloud; concept: PLY; concept: SPZ; concept: color management. file: raw/2026-11-01-web-blender-5-3-rendering.md.

### Claims and evidence

- The upcoming-development snapshot describes Gaussian splat PLY/SPZ import, point-cloud attributes, Geometry Nodes processing, and Workbench/EEVEE/Cycles rendering. It explicitly lacks export support and notes coordinate-convention adjustments for some SPZ producers. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-blender-5-3-rendering.md)
- The notes flag performance, sRGB-trained radiance versus linear rendering errors, and incorrect Apply Transform handling of new splat attributes. Shader-node and per-project OpenColorIO additions are separate from validated asset interchange or relighting quality. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-blender-5-3-rendering.md)

### Explicit relationships

Splat appearance depends-on point attributes, transforms, render space, and producer conventions; future 5.3 behavior does not supersede the separate 5.2 LTS pipeline snapshot.

### Decision and quality notes

Official development notes explicitly captured before final release. Treat features as upcoming, preserve limitations, and validate a pinned build; no installed Blender or engine round trip was exercised. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned Blender 5.3 build and splat fixtures verify PLY/SPZ orientation, attribute-preserving transforms, low-opacity/high-radiance color, performance, and the lack of export? See [[indexes/gaps]].


## 2026-11-02: Upcoming Blender project context changes linked-asset handling

### Typed entities

project: Blender 5.3; concept: project root; concept: linked packed ID; concept: color configuration; concept: stable saving. file: raw/2026-11-02-web-blender-5-3-core.md.

### Claims and evidence

- The captured upcoming Blender 5.3 notes describe an opt-in project root identified by .blender_project, project-relative path templates/custom variables, asset libraries, and project-selected OpenColorIO including default and ACES choices. These are pre-release notes, not proof of a shipped stable baseline. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-blender-5-3-core.md)
- A packed linked ID used by another directly linked packed ID is now considered directly linked; only directly linked packed IDs are written to the current blend file. The append option is renamed Make Linked Local, and packed dependencies are not automatically localized just because that option is enabled. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-blender-5-3-core.md)
- Other notes include mixed global/editor undo, timeline-marker batch rename, and initial stable-saving support. Initial support is narrower than guaranteed byte-for-byte reproducibility across all files, edits, versions, and plugins. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-blender-5-3-core.md)

### Explicit relationships

Project context uses root-relative assets and color configuration; multi-stage linking depends-on packed-ID dependency semantics and append policy. See [[creative-tool-extension-packaging]] and [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Official upcoming-release notes with no original publication date. Preserve the earlier Blender 5.3 pre-release posture and test pinned builds before asset-pipeline changes. No project files, plugins, or asset references were migrated. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which pinned Blender 5.3 fixtures validate project relocation, variables, color configuration, nested packed links, append localization, undo, and stable-save limits across the actual production asset chain? See [[indexes/gaps]].


## 2026-11-05: Upcoming EEVEE lighting and backend changes need renderer-specific regression scenes

### Typed entities

project: Blender 5.3; project: EEVEE; project: Workbench; concept: Material Lighting nodes; concept: panoramic camera; concept: Sky Texture sun disc; concept: Vulkan backend. file: raw/2026-11-05-web-blender-5-3-eevee-viewport.md.

### Claims and evidence

- Upcoming Blender 5.3 notes add Material Lighting nodes and EEVEE panoramic camera modes, with depth of field, raytracing, and viewport volumetric temporal reprojection still unsupported for panoramic rendering. The capture explicitly identifies release-candidate status, not a final stable release. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-blender-5-3-eevee-viewport.md)
- Sky Texture Sun Disc now contributes to lighting, changing the look of existing scenes when enabled. The notes say disabling Sun Disc restores the prior look; this is a documented visual migration condition rather than a silent rendering fix. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-blender-5-3-eevee-viewport.md)
- The notes make Vulkan default on Windows excluding ARM and on Linux, lowering the stated minimum to Vulkan 1.1 with some optional features. Workbench hardware raytraced shadows require supported Metal/Vulkan hardware and expose capability detection. The shown three-run Linux/NVIDIA measurements vary by scene and include regressions, so they do not establish universal gains. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-blender-5-3-eevee-viewport.md)

### Explicit relationships

Scene migration depends-on lighting, camera-mode feature coverage, backend, driver, and capability tests; backend defaults do not supersede production validation. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Official pre-release notes with empty extracted visual comparison cells. Performance table is one system; no render, driver, Blender install, or asset was modified. Retain earlier release history and distinguish Workbench shadows from unsupported panoramic EEVEE raytracing. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned Blender 5.3 scenes compare sun-disc appearance, panoramic limitations, Material Lighting graphs, ARM/backend fallback, ray-query capability, and visual/performance regressions on production hardware? See [[indexes/gaps]].

## 2026-11-07: Upcoming compositor stacks change preview and output semantics

### Typed entities

project: Blender 5.3; concept: compositor effects stack; concept: Group Output viewer; concept: playback cache; concept: Bloom asset; concept: bundle nodes. file: raw/2026-11-07-web-blender-5-3-compositor.md.

### Claims and evidence

- The captured release-candidate notes replace a single scene compositor group with sequential effect groups, use Group Output for viewing when no Viewer exists, and default the tree to Group Input/Output without Render Layers. Scenes referenced within groups render; File Output defaults to the blend-name template. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-web-blender-5-3-compositor.md)
- The notes add playback caching, transform gizmos, a built-in Bloom asset, and 17 Geometry Nodes including bundle utilities. Preview no longer updates Render Result; final rendering no longer writes Viewer images, with interactive execution afterward when the viewer is visible. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-web-blender-5-3-compositor.md)
- Reported playback and Kuwahara speedups are hardware/path-specific: the changelog separates CPU, NVIDIA, and Apple cases. These are upper or test-system claims rather than a general tenfold compositor improvement. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-web-blender-5-3-compositor.md)

### Explicit relationships

Compositor migration depends-on stack order, node IO, preview/final-result semantics, output names, and backend tests. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Official upcoming-release notes with unknown original publication date; retain the existing Blender 5.3 pre-release posture. Built-in compositor Bloom is distinct from restoring every legacy EEVEE pipeline. No blend file, installed version, node graph, render, or image was modified. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned Blender 5.3 scenes verify effect order, nested scene inputs, Group Output/Viewer fallbacks, final versus preview images, output filenames, cache invalidation, and per-backend performance? See [[indexes/gaps]].

## 2026-11-09: Upcoming Blender pipeline notes add persistent USD import configuration

### Typed entities

project: Blender 5.3; concept: USD Collection Importer; concept: Gaussian splat; concept: glTF; concept: Alembic; concept: color interoperability; file: raw/2026-11-08-web-blender-5-3-pipeline-i-o.md.

### Source-backed claims

- Upcoming 5.3 notes describe a USD importer associated with a Collection, configured in its properties and persisted in the blend file. This Collection Importer currently supports USD only; other format coverage is future work. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-blender-5-3-pipeline-i-o.md)
- The snapshot adds USD/glTF Gaussian-splat import, glTF KTX2/BasisU and int/float/bool custom-property animation pointers. Alembic changes cover subdivision, point-cloud export, velocities, arbitrary attributes and remembered active/default color attributes. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-blender-5-3-pipeline-i-o.md)
- glTF export fixes, sRGB ICC embedding and OpenEXR interoperability/DWA handling are also listed. Splat import does not establish splat export or target-engine compatibility, and support in one format does not imply every-format parity. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-blender-5-3-pipeline-i-o.md)

### Explicit relationships

Repeatable reimport uses saved collection settings; interchange fidelity depends-on format, extensions, attributes, transforms and color management. Existing pre-release splat limits remain; see [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Official upcoming-release notes with unknown publication date. Preserve 5.3 pre-release status. Linked commits establish reported changes, not production asset acceptance; no build/asset round trip was exercised. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned Blender 5.3 fixtures verify collection reimport, USD/glTF splat limits, KTX2, custom-property animation, Alembic attributes and ICC/OpenEXR color fidelity in target tools? See [[indexes/gaps]].

## 2026-11-11: Blender geometry nodes add low-level grid and curve building blocks

### Typed entities

project: Blender 5.3; concept: volume grid; concept: Construct Curves; concept: curve offsets; concept: Miter Scale; concept: negative-determinant normals. file: raw/2026-11-11-web-blender-5-3-geometry-nodes.md.

### Claims and evidence

- The captured 5.3 notes add Rasterize Points, Poisson Solver, topology Boolean, voxel deactivation and grid-name nodes, plus sampling improvements. These are building blocks aimed toward custom fluid simulations, not a claim of a complete fluid workflow. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-blender-5-3-geometry-nodes.md)
- Construct Curves consumes positions and offsets describing exclusive curve ranges: offsets 0, 3, 10, 12 define curves of 3, 7 and 2 points. Miter Scale and NURBS/Grease Pencil inputs expand curve and drawing control. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-blender-5-3-geometry-nodes.md)
- Utility nodes add short lists, indexed vector components and geometry material lists. Realize Instances gains Preserve Normals for negative-determinant transforms, Bake gains path templates, and node-search usability changes accompany the feature set. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-web-blender-5-3-geometry-nodes.md)

### Explicit relationships

Procedural asset construction uses grid/curve topology; production migration depends-on pinned scene and export tests. See [[ai-assisted-game-development-pipelines]] and [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Official release-note capture with unknown publication date; clipping does not establish installed version or final release readiness. No scene, bake or simulation was run. Validate offsets, interpolation, normals and artifact paths before production use. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which pinned Blender scenes verify curve offset boundaries, grid sampling/topology, miter appearance, mirrored-instance normals and bake path templates across production exports? See [[indexes/gaps]].


## 2026-11-12: Blender animation transfer has explicit constraint and range boundaries

### Typed entities

project: Blender 5.3; library: Rigify; concept: world-space animation; concept: rotation-mode conversion; concept: constrained bone; concept: Spline IK. file: raw/2026-11-12-web-blender-5-3-animation-rigging.md.

### Claims and evidence

- The captured 5.3 notes add multi-object/bone world-space animation copy/paste, using the preview range or scene range fallback. Pasting to constrained objects or bones is explicitly unsupported. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-blender-5-3-animation-rigging.md)
- The new anim.rotation_mode_convert operator replaces the deprecated Rigify pose.convert_rotation path, supports selected objects/bones and is exposed through Python. Notes also describe multi-selection shape-key duplication and a pose-paste influence slider. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-blender-5-3-animation-rigging.md)
- Playback scrubbing pauses/resumes playback and wrap-playhead is configurable. Rigify spine/head B-Bone segment settings preserve prior defaults; forward-compatible Spline IK reads cap future chains at 255 bones rather than importing all future behavior. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-blender-5-3-animation-rigging.md)

### Explicit relationships

Animation transfer depends-on selected targets, copy range, constraints and rotation representation. Rigify conversion is superseded by the new operator in the captured 5.3 notes. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Official release-note capture with unknown publication date; release availability and exact build are not established. No animation, rig, Blender instance or asset was edited. Test transforms and exports against the production toolchain. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which pinned Blender 5.3 rig fixtures verify preview/scene range, constrained-target rejection, rotation conversion fidelity, shape-key selection and exported animation across target tools? See [[indexes/gaps]].


## 2026-11-14: Blender Python changes require identity, ordering and color-aware fixtures

### Typed entities

project: Blender 5.3; library: OpenEXR; library: OpenTimelineIO; concept: color interop ID; concept: extension asset library; concept: stable data ordering; decision: script compatibility.
file: raw/2026-11-14-web-blender-5-3-python-api.md.

### Claims and evidence

- The captured 5.3 notes add Image.colorspace_settings.interop_id while retaining name compatibility, and describe built-in OpenEXR and opentimelineio modules. Interop IDs allow color-space remapping across OCIO configurations; names and rendering results still need cross-config checks. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-blender-5-3-python-api.md)
- Extension asset-library APIs expose extension identity, availability and repository-token use. bpy.data.all_ids order changes and is explicitly an implementation detail; scripts must not use that enumeration order as persistent identity or deterministic export ordering. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-blender-5-3-python-api.md)
- Other listed APIs include object/pose-bone rotation conversion, named constraints, context markers, storage buffers, 2D KDTree support, node root panels, viewport depth writing, multiline labels and read-only undo history. Listed APIs do not establish extension compatibility or release readiness. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-blender-5-3-python-api.md)

### Explicit relationships

Asset interoperability uses color IDs and supported modules; reproducible scripts depend-on explicit identity/order and pinned API capabilities. Extension access depends-on repository and library availability. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Official release notes with unknown publication date, separate from the already compiled animation/rigging page. Retain the existing 5.3 pre-release/availability caveat; no Blender instance, asset or extension was changed. Token-enabled libraries need a separate credential/authorization review. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which pinned Blender 5.3 fixtures verify OCIO interop mapping, module availability, stable ID-based export ordering, extension-library access and rotation/GPU/UI compatibility without exposing repository tokens? See [[indexes/gaps]].


## 2026-11-15: TRELLIS.2 geometry LoRA aligns adaptation targets with available asset labels

### Typed entities

project: TRELLIS.2; library: PEFT; project: Google Scanned Objects; concept: geometry LoRA; concept: object-level holdout. file: raw/2026-11-15-rss-the-definitive-fine-tuning-guide-for-3d-generation-models.md.

### Claims and evidence

- The authors adapt sparse-structure and shape flow DiTs while freezing original weights and texture generation. GSO diffuse maps contain baked lighting rather than separate material labels, so they are unsuitable targets for texture adaptation. The workflow caches latents, renders 16 views per object and holds out nine of 188 footwear objects. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-the-definitive-fine-tuning-guide-for-3d-generation-models.md)
- On those nine held-out objects, the report gives mean F-score at a 2%-of-scan-bounding-box-diagonal threshold of 0.276 to 0.803, Chamfer distance 0.174 to 0.033 and normal consistency 0.530 to 0.804. Training uses separate A100 80 GB runs of 7.2 and 3.6 hours; training loss alone is not geometry acceptance. Custom forward behavior requires direct PEFT adapter injection in the illustrated approach. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-the-definitive-fine-tuning-guide-for-3d-generation-models.md)

### Explicit relationships

TRELLIS.2 uses geometry adapters; trustworthy adaptation depends-on material-label validity, object-level holdouts and geometry evaluation. See [[ai-assisted-game-development-pipelines]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Small category-specific author experiment. The results section links the sparse-structure config label to the shape config URL, so resolve artifact identity before execution. Containers use mutable latest tags; gated DINOv3 access, licenses, secrets and cloud budget need review. No commands, jobs, assets or training were run; placeholder credentials are omitted. Open question: Which pinned licensed asset/adapter/container set verifies the sparse-versus-shape config identity, unseen-category geometry, material preservation, rotation alignment and full training cost? See [[indexes/gaps]].


## 2026-11-19: Blender UI notes alter ordering and automation-visible controls

### Typed entities

project: Blender 5.3; library: bpy UILayout; concept: Outliner sorting; concept: sidebar search; concept: Markdown comment node; concept: keymap; file: raw/2026-11-17-web-blender-5-3-user-interface.md.

### Claims and evidence

- The captured notes describe default custom Outliner ordering, hierarchy-preserving parent drag, sidebar search, Markdown Comment nodes, multiline/Markdown layout widgets and warnings on collapsed nodes. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-blender-5-3-user-interface.md)
- Node Cut moves to Ctrl+X and Dissolve to Shift+X; named theme properties are removed and macOS background Dock behavior changes. Such controls affect shortcuts/add-ons independently of rendering. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-blender-5-3-user-interface.md)

### Explicit relationships

UI automation depends-on versioned keymaps and ordering; add-on layouts use versioned bpy widgets. See [[creative-tool-extension-packaging]] and [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Official snapshot with unknown publication date; not proof of installed or generally available 5.3. No Blender instance or add-on tested. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which exact Blender build validates Outliner order/drag, changed shortcuts, sidebar search and add-on layout/theme compatibility? See [[indexes/gaps]].


## 2026-11-19: Maya auditing complements viewport evidence but does not sandbox Python

### Typed entities

project: mcp-for-maya; project: Maya; concept: inspect-compute-execute-verify; concept: deterministic validator; concept: dirty-scene guard; concept: checkpoint; file: raw/2026-11-19-rss-mcp-for-maya-an-mcp-server-that-makes-llm-agents-inspect-audit-a-maya.md.

### Claims and evidence

- The author describes batched scene inspection, eleven deterministic validators and separate viewport-buffer versus playblast captures. A validator error is recorded while others continue; batch mode reports a GUI-session requirement rather than silently substituting a renderer image. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-mcp-for-maya-an-mcp-server-that-makes-llm-agents-inspect-audit-a-maya.md)
- Camera restoration and dirty-scene guards aim to preserve artist work. Checkpoints flatten references and rollback reopens/rebinds a path; arbitrary Python remains available, so audit scores are not a security sandbox or lossless scene-history proof. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-rss-mcp-for-maya-an-mcp-server-that-makes-llm-agents-inspect-audit-a-maya.md)

### Explicit relationships

Scene editing depends-on inspection and post-edit evidence; safe recovery depends-on actual checkpoint semantics. See [[mcp-tool-governance-and-app-surfaces]] and [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Single author forum account with no package/code execution. Public README images and scores are not independent verification; no Maya state changed. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which disposable Maya scene suite verifies GUI/batch errors, camera restoration, dirty-file denial, validator exceptions and reference-aware rollback before accepting edits? See [[indexes/gaps]].

## 2026-11-20: Object-space normal medians approximate bevel paint under geometric limits

### Typed entities

person: Rafaelito Sanchis; project: Unreal Engine; concept: object-space normal median; concept: derivative gate; concept: bevel wear; file: raw/2026-11-20-rss-hand-painted-edge-wear-in-ue5-without-baking-curvature-median-of-the-o.md.

### Claims and evidence

- The material author takes the middle absolute object-space normal component, scales it near the 45-degree bevel value, and thresholds the ramp for paint width/softness. World-position noise varies width, while a surface-rate gate aims to exclude sloped flat faces. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-hand-painted-edge-wear-in-ue5-without-baking-curvature-median-of-the-o.md)
- The author requires bevels or smooth edge normals, uniform actor scale and a mesh authored in an axis-aligned orientation. Screen derivatives exclude the Path Tracer; pixel-width softness and subpixel fading address temporal flicker. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-hand-painted-edge-wear-in-ue5-without-baking-curvature-median-of-the-o.md)
- The reported roughly 350 pixel-shader instructions describe the complete lit UE 5.5 SM6 example, not an isolated universal cost. Organic/faceted meshes need masking, and the full slope gate on internally rotated meshes remains unverified. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-rss-hand-painted-edge-wear-in-ue5-without-baking-curvature-median-of-the-o.md)

### Explicit relationships

Bevel paint uses object-space normals; reliable gating depends-on mesh geometry, orientation and raster derivatives. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Primary creator forum explanation with explicit untested cases; no material downloaded or rendered. Treat the method as a bounded approximation rather than general curvature reconstruction. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which mesh/render matrix checks slope false positives, authored orientation, nonuniform scale, hard edges, temporal flicker and isolated GPU cost before adopting the bevel-paint function? See [[indexes/gaps]].


## 2026-11-23: Blender modeling changes version native operator and snapping behavior

### Typed entities

project: Blender 5.3; concept: Quad-Sphere; concept: native Loop Tools; concept: edit selection dimensions; file: raw/2026-11-22-web-blender-5-3-modeling-uv.md.

### Claims and evidence

- The captured 5.3 notes add a Quad-Sphere primitive and finish moving Loop Tools into native operators, naming Relax Edge Loops, Curve Edge Loops Between Selected and Fit Edge Loops To Annotation. Edit mode exposes editable selection dimensions and origin snapping. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-web-blender-5-3-modeling-uv.md)

### Explicit relationships

Modeling automation depends-on versioned operator names, pivot and coordinate-space behavior. See [[creative-tool-extension-packaging]].

### Decision and quality notes

Versioned project release notes with unknown publication date; capture date is not a GA claim. No Blender operation executed. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which exact Blender build checks native Loop Tools names, edit dimensions, pivot space and origin snapping against existing scripts and keymaps? See [[indexes/gaps]].


## 2026-11-23: Blender painting changes brush defaults and attribute display

### Typed entities

project: Blender 5.3; concept: Multires; concept: automasking; concept: Weight Paint defaults; concept: per-brush unified setting; file: raw/2026-11-22-web-blender-5-3-sculpt-paint-texture.md.

### Claims and evidence

- The captured notes describe Multires texture/color-attribute display in Sculpt Mode, automasking in Vertex/Weight Paint and Front Face Falloff deprecation. Unified-setting opt-ins move to individual brushes; existing paint procedures need brush-specific inspection. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-web-blender-5-3-sculpt-paint-texture.md)
- Weight Paint defaults include Add Weight, renamed Set Weight, changed spacing/accumulation and enabled Multi-Paint, Auto-Normalize and Mirror Vertex Groups. The notes also describe high-resolution/UDIM undo improvements and a Cut Curves brush; these are not measured local performance gains. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-web-blender-5-3-sculpt-paint-texture.md)

### Explicit relationships

Painting results depend-on brush assets and defaults; automasking supersedes the deprecated falloff option for the documented modes. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Project release notes, no brush/material/rig exercised. Unknown publication date and build-specific behavior require qualification. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which pinned painting/rig fixture verifies Multires attributes, per-brush settings, automasking and changed weight normalization/mirroring defaults? See [[indexes/gaps]].


## 2026-11-23: Remote Blender assets use version replacement and scoped authentication

### Typed entities

project: Blender 5.3; concept: remote asset library; concept: asset extension; concept: version replacement; concept: access token; file: raw/2026-11-23-web-blender-5-3-assets.md.

### Claims and evidence

- The captured notes allow asset libraries as extensions, optionally sharing repository authentication. The Extensions platform accepts CC0 asset libraries; that is an admission rule for that platform, not a relicensing of all remote assets. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-blender-5-3-assets.md)
- Remote listings can select replacement blend files tagged with version suffixes such as @b5_3, assigning old assets to earlier releases and replacements to newer ones. External-asset rename/catalog moves and shelf diagnostics also change. Library access tokens need independent secret handling and download authorization. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-blender-5-3-assets.md)

### Explicit relationships

Remote asset selection depends-on versioned library listings and provenance; authentication does not establish license rights. See [[creative-tool-extension-packaging]].

### Decision and quality notes

Project release notes, unknown publication date and no remote library downloaded. No tokens, extension settings or licenses changed. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which pinned remote-library fixture verifies version replacement, token non-disclosure/revocation, cache behavior and per-asset license provenance across Blender versions? See [[indexes/gaps]].


## 2026-11-23: Cycles dispersion and viewport denoising have distinct hardware requirements

### Typed entities

project: Blender 5.3; project: Cycles; concept: dispersion; concept: transmission anisotropy; library: NVIDIA DLSS; file: raw/2026-11-23-web-blender-5-3-cycles.md.

### Claims and evidence

- The 5.3 notes add Principled BSDF transmission dispersion and roughness anisotropy for Glass/Principled transmission. NVIDIA DLSS denoising is a viewport feature using upscaling and temporal reuse, with driver 620+ stated as a prerequisite. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-blender-5-3-cycles.md)
- The notes also describe viewport pause during final renders, improved baking on small/thin triangles/margins, GPU optimizations and RTX Spark Windows 11 support. They do not quantify local speed/quality or establish that the viewport denoiser is an offline-final-render replacement. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-blender-5-3-cycles.md)

### Explicit relationships

Cycles features depend-on build, shader configuration and GPU/driver support. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Project release notes; no renderer/driver installed or scene rendered. Device names and performance claims remain source-scoped. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which exact Cycles/GPU/driver scene matrix checks dispersion correctness, transmission anisotropy, temporal denoising artifacts, bake margins and export behavior? See [[indexes/gaps]].


## 2026-11-25: Blender Project Setup distinguishes 5.3 configuration from 5.4 plans

### Typed entities

project: Blender 5.3; concept: project root; file: .blender_project/project.toml; concept: path variable; library: OpenColorIO. file: raw/2026-11-24-rss-project-setup-what-s-in-and-what-s-next.md.

### Claims and evidence

- The Blender development article describes opt-in project roots discovered up the opened blend file's directory tree via .blender_project/project.toml. Project settings take precedence over preferences; 5.3 scope includes project path variables, asset libraries, color configuration and splash/recent-file context. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-project-setup-what-s-in-and-what-s-next.md)
- Per-project extension repository/add-on settings and broader path-template coverage are 5.4 priorities, with project selection/save workflows also planned. They are not established 5.3 capabilities by this article. Text-readable configuration supports version-control review but does not prove portability of every dependency. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-project-setup-what-s-in-and-what-s-next.md)

### Explicit relationships

Project Setup uses explicit root/configuration discovery; portability depends-on supported path fields and retained asset/color dependencies. See [[creative-tool-extension-packaging]].

### Decision and quality notes

First-party development account dated November 13. Existing pre-release and subsequent build-specific notes remain scoped to their dates; this retrospective capture does not establish an installed stable version. No Blender project created. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which pinned Blender project tests verify root discovery, preference precedence, moved paths, OCIO/assets and separation of shipped project settings from planned extension-repository behavior? See [[indexes/gaps]].


## 2026-11-25: Blender splats use distinct raster and path-tracing representations

### Typed entities

project: Blender 5.3; project: EEVEE; project: Cycles; concept: Gaussian splat; concept: spherical harmonics; concept: point cloud. file: raw/2026-11-24-rss-splatting-the-gaussians-into-blender.md.

### Claims and evidence

- Blender's October 30 article describes initial 5.3 Gaussian-splat import from PLY/SPZ and USD, represented as point clouds with position, vector scale, quaternion rotation and radiance/spherical-harmonic attributes. Workbench, EEVEE and Cycles all render splats, but the source links a 5.3 beta rather than proving stable release acceptance. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-splatting-the-gaussians-into-blender.md)
- EEVEE's initial dithered transparency is noisy and affected by overdraw; Cycles uses stochastic ray intersections compatible with indirect lighting but may differ from the rasterized fit. Relighting estimates normals from the smallest scale and remains early; culling, editing ergonomics and albedo extraction remain improvement areas. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-24-rss-splatting-the-gaussians-into-blender.md)

### Explicit relationships

Splat rendering uses point attributes; appearance depends-on renderer, fitted data and radiance interpretation. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Same originating project as existing Blender rendering notes, not independent corroboration. Earlier export/transform/color limitations are not removed by silence in this retrospective article; no scene rendered or export tested. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which pinned splat scene compares Cycles/EEVEE appearance, sample noise, overdraw and relighting while retaining known transform, color and export limitations? See [[indexes/gaps]].


## 2026-11-25: Blender Layered Actions workshop describes planned animation-oriented views

### Typed entities

project: Blender Layered Actions; concept: animation filtering; concept: Action Slot; concept: channel pinning; concept: minimal grouping. file: raw/2026-11-25-rss-layered-actions-workshop-september-2026.md.

### Claims and evidence

- The workshop report proposes gathering animated channels with metadata before building an Action-oriented hierarchy, avoiding repeated shared mesh/material data. Minimal grouping hides single-child summaries; only keyed content appears in this editor hierarchy, while layer management belongs in a separate panel. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-layered-actions-workshop-september-2026.md)
- Editor-local pinning, custom groups, stacked graph layers, Action/Slot management across editors and an Action Editor focused on viewing/editing actions are design outcomes for incremental implementation. Evaluated curves and editor consolidation remain uncertain rather than promised released features. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-layered-actions-workshop-september-2026.md)

### Explicit relationships

Layered Actions depends-on the filtering-system replacement; proposed views use animation relationships instead of mirroring the Outliner. See [[creative-tool-extension-packaging]].

### Decision and quality notes

Design-workshop account dated November 3, not a released API/UI contract. Do not infer that every proposed feature ships in 5.3 or build automation around mockups; no action or rig edited. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which released Blender revision implements each Layered Actions proposal and preserves channel visibility, pin scope and assignment behavior on shared-data rigs? See [[indexes/gaps]].


## 2026-11-25: Maya validator separates inspection from guarded scene-changing actions

### Typed entities

project: Maya Asset Validator; project: Autodesk Maya; library: PySide2; library: PySide6; concept: static polygon validation; file: .validator-intent.json. file: raw/2026-11-25-web-maya-asset-validator.md.

### Claims and evidence

- The captured README describes ten static-mesh checks for names/transforms, topology, UVs, close vertices, short edges and small/holed faces. Running checks does not edit meshes; Selection/Hierarchy/Scene scopes differ, and an empty Selection checks nothing. Report state becomes stale after scene changes. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-web-maya-asset-validator.md)
- The package uses Maya-provided Python/Qt/API with PySide2 for 2024 and PySide6 for 2025-2026, per the author's exercised compatibility. Overlap intent is recorded in a scene sidecar; rename/new-identity are separate undoable actions. Distance and face-area checks use centimeter-based, pre-transform mesh measurements; UV checks use map1. Unreal integration is outside this package. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-web-maya-asset-validator.md)

### Explicit relationships

Validation uses scoped Maya mesh inspection; trustworthy handoff depends-on transform, unit, UV and stale-report interpretation. See [[creative-tool-extension-packaging]] and [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Project README with unknown publication date, not independent Maya compatibility or asset/license acceptance. License is not established by this capture; verify before vendoring. No package downloaded, installer run or scene changed. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which licensed disposable Maya package test verifies 2024-2026 bindings, empty-scope behavior, units/transforms, stale results, intent sidecars and undo for the guarded fixes? See [[indexes/gaps]].


## 2026-11-27: Catis Town allocates detail by repetition, silhouette and focal importance

### Typed entities

person: Wang Yifan; project: Catis Town; project: Unreal Engine 5; library: Substance 3D Designer; concept: modular kit; concept: trim sheet; file: raw/2026-11-26-web-building-a-cozy-sunny-medieval-town-scene-using-custom-modular-assets.md.

### Claims and evidence

- The artist describes locking composition and a blockout before detailed assets, using reusable modules, trim sheets and tileable materials for repeated architecture and high-to-low bakes for focal props. Geometry is reserved where silhouettes need it; roof/path relief largely uses materials and displacement. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-web-building-a-cozy-sunny-medieval-town-scene-using-custom-modular-assets.md)
- The workflow combines procedural base materials with localized hand-painted wear, using plausible exposure/use to place dirt and damage. Scene variation comes from vertex painting, decals and material states; major props are placed for composition and small clutter can use simulation followed by manual adjustment. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-web-building-a-cozy-sunny-medieval-town-scene-using-custom-modular-assets.md)
- AI images served only as early mood references; final sunlight, fog, exposure and color were adjusted in UE5 and rendered with Movie Render Queue. The artist explicitly credits another artist as the principal composition reference, so this study is not a license to copy that composition or reuse assets. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-web-building-a-cozy-sunny-medieval-town-scene-using-custom-modular-assets.md)

### Explicit relationships

Environment production uses staged blockout and selective detail; convincing wear depends-on material and environmental causes. See [[gamedev-production-and-community-signals]].

### Decision and quality notes

Artist interview and learning project, no measured game-device budget or reusable asset license. Professional attribution retained; personal background/contact metadata omitted. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which original small-scene exercise verifies composition, modular seams, silhouette detail, material variation and target-renderer cost with independent reference and asset provenance? See [[indexes/gaps]].


## 2026-11-27: VR architecture separates flexible authoring from final render cost

### Typed entities

person: Stanislav Petrushin; project: Into the Radius 2; project: Unreal Engine 5; concept: Level Instance; concept: Custom Primitive Data; concept: material LOD; file: raw/2026-11-27-rss-breakdown-designing-large-scale-soviet-era-architectural-system-for-vr.md.

### Claims and evidence

- The artist describes headset-tested architectural blockouts and four independent layers for essential structure, detailed rooms, configurable openings/lights and gameplay/support actors. Basic interior shells provide low-cost depth and shared wall collision while detailed rooms supply visuals and floor collision. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-breakdown-designing-large-scale-soviet-era-architectural-system-for-vr.md)
- Finalized shells and closed-window variants reduce actor overhead; shared materials with consistent Custom Primitive Data indices vary appearance without unnecessary material-instance proliferation. Selective simpler shaders, distant material LODs, shadow choices and texture/lightmap budgets trade authoring flexibility against measured cost. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-breakdown-designing-large-scale-soviet-era-architectural-system-for-vr.md)
- The comparison used a fixed camera and forced LOD0 in Editor scenes that also changed during production. Draw calls rose while several timing metrics improved; this is combined relative evidence, not per-technique causality or packaged VR FPS. The portfolio showcase restores full textures, Lumen and landscape-only Nanite, unlike the game lighting budget. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-rss-breakdown-designing-large-scale-soviet-era-architectural-system-for-vr.md)

### Explicit relationships

Modular authoring uses independently replaceable layers; optimization depends-on representative timing and headset-scale checks. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Production interview with explicit non-identical-scene and Editor-only limits. Image-only result tables were not inferred; no asset download, license grant or target headset validation. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which packaged headset scene verifies collision/decal alignment, CPD index contracts, actor/material tradeoffs, memory and sustained frame time separately from the portfolio renderer? See [[indexes/gaps]].


## 2026-11-28: Pseudo-spherical cards preserve texture history rather than true sphere coordinates

### Typed entities

person: Alina Ledeneva; project: TYBALT; library: Unreal Engine 5; concept: stereographic UV projection; concept: camera-facing card; concept: accumulated 2D transform; file: raw/2026-11-28-web-faking-a-spherical-planet-with-a-tileable-texture-in-ue5.md.

### Claims and evidence

- The artist describes a flat camera-facing card: World Position Offset handles orientation while hemisphere-derived stereographic UVs provide apparent curvature for regular tileable textures. The geometry remains flat. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-web-faking-a-spherical-planet-with-a-tileable-texture-in-ue5.md)
- Blueprint accumulates offset/rotation, transforms offsets in the current texture basis and rotates around a moving pole pivot. Near the pole it retains the last valid longitude direction and adjusts vertical sign. Different camera paths can reach the same viewpoint with different texture areas; this path dependence is an explicit approximation, not true spherical mapping. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-web-faking-a-spherical-planet-with-a-tileable-texture-in-ue5.md)
- A material-only offset version omits accumulated rotation and suits constrained distant/decorative views. The full history-bearing version supports broader orbits, but needs state ownership and reset behavior beyond a single material parameter formula. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-web-faking-a-spherical-planet-with-a-tileable-texture-in-ue5.md)

### Explicit relationships

Continuous pseudo-sphere motion depends-on accumulated transform history; limited-view backgrounds use a simpler offset approximation. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Artist breakdown, no UE project, material graph or performance test inspected. Public professional attribution retained; unnecessary contact/profile links omitted. No geometric parallax or universal orbit correctness inferred. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which camera-path fixture verifies pole crossings, actor rotation, resets/teleports, multi-camera state ownership and expected path dependence against the intended background-art use? See [[indexes/gaps]].


## 2026-11-30: Cozy Town optimizes composition for one chosen camera

### Typed entities

person: Pedro Henrique Placido Silva; person: Kemineko; project: Cozy Town; library: Blender; library: Houdini; library: SpeedTree; concept: camera-driven blockout; concept: UDIM; file: raw/2026-11-30-web-turning-whimsical-2d-town-into-cozy-3d-world.md.

### Claims and evidence

- The artist interview describes early camera/blockout decisions, deliberately adjusted object sizes/distances and detail budgets for that view. Materials and lighting were iterated together rather than detailing one object before the whole composition worked. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-web-turning-whimsical-2d-town-into-cozy-3d-world.md)
- The reported workflow combines grouped UDIM packing, material/curvature variation, authored vegetation, stylized lights and separately composed fog. It is a portfolio rendering workflow, not evidence of a reusable runtime scene, asset licence or target-device performance. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-web-turning-whimsical-2d-town-into-cozy-3d-world.md)

### Explicit relationships

Composition uses camera-specific geometry and lighting; reuse depends-on asset rights and view/runtime requirements. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Artist interview; no image metrics, project inspection or asset download. Public professional attribution is retained, while personal biography/contact links are omitted. Tool mentions do not imply a required HoneyDrunk stack. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which licensed prototype verifies composition from intended cameras, UDIM/material compatibility, fog/lighting cost and runtime budgets before reusing a portfolio-render workflow? See [[indexes/gaps]].


## 2026-12-02: Inlightan prioritizes silhouette and presentation over assumed runtime readiness

### Typed entities

person: Ilya Stogov; project: Inlightan; library: ZBrush; library: Substance 3D Painter; library: Unreal Engine 5; concept: silhouette hierarchy; file: raw/2026-12-01-rss-creating-a-mystical-mushroom-tree-in-unreal-engine-5.md.

### Claims and evidence

- The artist decomposed an attributed concept through overpainting and blockout, then used large/medium/small shape hierarchy, sculpted tileable detail and reused leaf meshes with vertex color variation. The reported roughly 120K-triangle Nanite asset preserves close-view shape readability. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-creating-a-mystical-mushroom-tree-in-unreal-engine-5.md)
- Lighting, fog and subsurface appearance were tuned for a portfolio presentation. The artist frames three-point lighting as cinematic-only; this capture establishes the chosen presentation workflow, not a general engine restriction or a measured game-ready budget. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-rss-creating-a-mystical-mushroom-tree-in-unreal-engine-5.md)

### Explicit relationships

Readable detail depends-on silhouette and camera distance; reuse depends-on asset rights and target runtime validation. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Artist report, no asset or omitted images inspected. Retain professional attribution; personal history and contact details omitted. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which licensed target-view scene verifies Nanite/material compatibility, close-view silhouette, texture memory and lighting/fog frame cost? See [[indexes/gaps]].


## 2026-12-02: Mosaic materials share authored depth across light, animation and activation

### Typed entities

person: Oday Abuzaeed; library: Substance 3D Designer; library: Unreal Engine; concept: tessera data; concept: flipbook; concept: proximity activation; file: raw/2026-12-02-web-making-an-animated-mosaic-mural-using-substance-3d-unreal-engine.md.

### Claims and evidence

- The material study stores depth/position data quantized per mosaic tile to drive stylized light masks. A cropped/transformed flipbook uses the same depth for occlusion and is composited before the light pass, keeping the fox and mural under the same authored illumination. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-web-making-an-animated-mosaic-mural-using-substance-3d-unreal-engine.md)
- Seeded grid distribution and instance IDs support whole-flower activation from player proximity using multiple overlap samples. The reported derivative/flood-fill-like method is an approximation, not a general connected-component algorithm; nested loops and about 30 comparisons per flower have no published runtime budget or temporal persistence contract. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-web-making-an-animated-mosaic-mural-using-substance-3d-unreal-engine.md)

### Explicit relationships

Coherent mural rendering uses shared authored data and pass order; activation depends-on coordinate mapping and instance thresholds. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Artist breakdown, no complete graph/code or performance measurements captured. Do not infer physical global illumination or persistent flower state. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which material fixture verifies coordinate transforms, flipbook boundaries, whole-instance activation, derivative stability and worst-case shader cost across target views? See [[indexes/gaps]].


## 2026-12-02: Procedural diorama assets preserve editable shape before high-detail rendering

### Typed entities

person: Will Hoskin; library: Houdini Solaris; library: Karma; library: Substance 3D Painter; concept: USD variants; concept: miniature material cues; file: raw/2026-12-02-web-recreating-the-scale-model-look-of-a-rally-diorama-in-houdini.md.

### Claims and evidence

- The diorama workflow builds separate procedural assets, assembles them in Solaris and exposes parameters as USD variants. Curves and low-cost initial shapes precede heavier geometry/noise; groomed strands simulate cotton dust and wire-like vegetation while smoothed VDB characters and subsurface materials evoke molded plastic. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-web-recreating-the-scale-model-look-of-a-rally-diorama-in-houdini.md)
- Attribute-driven color and 3D-space decal projection support asset revisions, while intentional softness and roughness detail sell miniature scale. The reported two-and-a-half-week effort is one artist's experience, not a production estimate, and Karma/groom results do not establish realtime asset budgets. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-02-web-recreating-the-scale-model-look-of-a-rally-diorama-in-houdini.md)

### Explicit relationships

Editable scene variation uses procedural asset parameters and USD assembly; reuse depends-on licenses and renderer/export constraints. See [[ai-assisted-game-development-pipelines]].

### Decision and quality notes

Artist workflow report, no HIP/USD files or omitted imagery inspected. Personal profiles and unrelated biography omitted; public professional attribution retained. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which licensed asset/export fixture verifies USD variants, groom conversion, material/scale consistency and render/runtime memory budgets after geometry revisions? See [[indexes/gaps]].

## Two motion passes for a painterly car chase

The artist uses a brush-masked render pass driven by the cars’ movement for foreground streaks, and a separate camera-space pass for the background smear. This lets the compositor adjust the sense of speed while keeping the vehicle silhouettes readable. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-breakdown-stylized-high-speed-car-chase-with-yma-painterly-shaders.md)

Entities: YMA Painterly (library), Octane and After Effects (projects), motion passes (concept).

Evidence limit: One artist’s offline shot breakdown. The capture gives no real-time frame budget.

## Screen-space occlusion in high-depth-complexity scenes

Game Developer reports that EVE Frontier uses CORTAO and distinguishes the author’s reference implementation from the studio’s engine-specific version. The technique uses screen-space rays to resolve fine occlusion in scenes such as dense foliage. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-rss-devs-can-now-utilize-the-high-end-ambient-occlusion-technique-seen-in-.md)

Entities: CORTAO and EVE Frontier (projects), screen-space ambient occlusion (concept).

Evidence limit: Interview evidence for the design and adoption. Lower-end GPU performance is the developer’s assessment. The capture supplies no device timings.

## Building directional flow in a mosaic material

The artist uses warped line patterns to carve a direction through an irregular cell pattern. Per-fragment slopes and height variation change the direction of reflections, so the sweeping pattern remains visible without hand-placing individual tiles. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-how-to-create-an-iridescent-mosaic-tile-material-in-substance-3d-desig.md)

Entities: Substance 3D Designer (project), fragment orientation (concept).

Evidence limit: One authored material and rendered presentation. Readability depends on the lighting and viewing distance.

## Choosing geometry for a close-up prop

The artist uses geometry for the large speaker area and height decals for densely repeated vents in a smaller area. Separate texture sets supported close shots. The emissive screen needed adjustment when viewed in Marmoset Toolbag. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-rss-recreating-hitachi-ckp-110-retro-tv-radio-inspired-by-silent-hill-town.md)

Entities: Hitachi CKP-110 study (project), Substance 3D Painter (project), height decals (concept).

Compare the silhouette and glow at the intended camera distance in the target renderer. This is one portfolio workflow.

## Dressing an alley for two lighting conditions

The artist uses a human-scale blockout and fixed camera views to prioritize the visible doorway over a full interior. Morning shadows and warm nighttime spill changed the focus on the same set. Wear on shutters and crates conveyed which businesses were active. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-80lv-tokyo-izakaya-environment.md)

Entities: Izakaya Alleyway (project), Unreal Engine (project), shot composition (concept).

Review both lighting passes from the planned views before adding hidden geometry. Free camera movement could change the choice.

## Framing the return to the castle

The artist uses 15–20 mm lenses for views that establish the castle and sometimes 150–200 mm for portraits. The artist wanted the knight’s expression to suggest anger at a distance and reveal exhaustion up close. The artist adjusts glare and lens distortion for each shot after lighting the scene in EEVEE. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-80lv-painterly-blender-lighting.md)

Entities: Knight Dusk End (project), Blender 3.6 EEVEE (project), shot composition (concept).

Compare the wide shot and close-up at delivery size before adjusting bloom. The artist withheld the painting technique, so this account supports a framing test only.

## Stylizing individual lights in EEVEE

Blender’s compiler uses a Light Iteration Zone for nodes between Material Lighting and Light Accumulation. A ramp inside that zone can change each light before summation. Shader to RGB sees the combined result. Matching diffuse shading also requires the falloff mask, light color, size-adjusted power and shadows. confidence: 1 source, last-confirmed 2026-12-16 (archived capture). [Source](../raw/2026-12-16-rss-blender-eevee-material-lighting-nodes.md)

Entities: Blender EEVEE (project), Light Iteration Zone (concept), per-light shading (concept).

First match the built-in diffuse result with two overlapping lights, then vary one ramp. The project calls the core feature complete and describes indirect lighting controls as future work. Treat this separately from the earlier [[technical-art-community-and-talent-signals#Framing the return to the castle|Blender 3.6 workflow]].

## Polishing a grip through a camera orbit

The Resonance team used reference video to animate untracked fingers in MotionBuilder. Differences between the recorded and virtual props changed the reach. In the boat sequence the player could orbit the character, exposing any slip as one hand released the pole and the other took the load. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-80lv-motion-capture-animation.md)

Entities: Resonance (project), MotionBuilder (project), hand contact (concept).

The review uses the original acting as a timing reference. Inspect the plant, weight transfer and regrip from the full playable camera range. This interview gives no reliable estimate of labor per second of animation.

## Finding the limits of a hybrid storyboard

Blender Story Tools uses a Sequencer Edit Scene to assemble timed shots. Scene Time Synchronization keeps a shot aligned with the edit while an artist revises it. Grease Pencil poses can share a 3D set across views. A layered drawing can supply parallax until a wide pan or tilt exposes distortion. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-blender-hybrid-storyboards.md)

Entities: Blender Story Tools and Grease Pencil (projects), Edit Scene (concept).

Block the widest camera move first. Redraw at the first visible distortion or move that layer into geometry. The project lists a dedicated Sequencer datablock and improved voiceover support as future work. See [[game-camera-systems]].

## Recognizing a character at gameplay size

Unity’s design guide uses a solid silhouette to check outline and negative space, then a grayscale scene to check separation from the background. It recommends consistent proportions and a distinctive walk or idle pose when adapting a shared model. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-unity-character-design.md)

Entities: Unity Spark (project), silhouette and value contrast (concepts).

Show the cast at the intended camera distance with facial detail and color removed. Test a moving clip after the still. Treat suggested shape associations as design hypotheses until viewers identify the characters reliably.

## Making a miniature performance read at 24 fps

The FOOL team animated at 24 fps. The film uses dollhouse references for texture scale in a roughly 1:6 world. The team duplicated one Maya rig for the twins. One twin moved mechanically, while the other resisted an external pull. Framing usually hid their size until the filmmakers wanted the set to feel overwhelming.

Entities: FOOL (project), Maya (project), perceived scale (concept).

Try a short shot with a fixed frame rate. Vary the timing of the resistance and the camera distance separately. Ask viewers who controls the movement. The interview gives too little detail about its audience test to predict an emotional effect size.

confidence: 1 source, last-confirmed 2026-12-18 (archived capture). [Source](../raw/2026-12-18-rss-80lv-fool-stylized-animation-pipeline.md)

## Keeping pixel buildings editable through geometry

In a prototype, Lua functions assemble buildings from reusable shapes. The renderer voxelizes the geometry and uses material and surface direction to shade pixels, add shadows and edges, then quantize lighting before applying color. Retained height and direction information lets a moving light affect the rendered town.

Entities: Martian tycoon prototype (project), Lua building definition (file), voxelization (concept).

Change one building input at a time, such as a roof setback. Compare the silhouette at play scale and check the moving light across the changed edge. The author describes a prototype without timing data or a cross-build reproducibility test. See [[procedural-world-persistence]].

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-web-procedural-pixel-art-buildings.md)

## Checking a blink after GLB export

Motion Clerk uses Blender 4.5.3 to inspect exported GLB files. Its team reports 87 named shapes and six paired corrections in two exports. Only the first run fitted a bare mesh. The second used an existing face rig. Both held the smile through a blink, yet both showed lines under the eyelids.

Entities: Rig Desk (project), Blender (project), GLB (file), close-up acceptance (decision).

Reopen the exported file, hold the smile and key both lids through a full blink. Compare mouth movement and inspect the lid seam at shot scale. The vendor’s agent tested engineering builds with different inputs. The scores cannot establish an improvement in fitting or compatibility with other importers.

confidence: 1 source, last-confirmed 2026-12-20 (vendor test). [Source](../raw/2026-12-20-rss-glb-face-rig-export-testing.md)

## Controlling a character outline without changing the sculpt

The artist uses a linear texture for each UV map and a shared multiplier to vary the distance of a duplicate surface along its normals. The graph flips the duplicate’s faces, assigns the outline material and joins it to the original. The artist reports that including the outline in cloth simulation caused unwanted self-collisions. The artist posed the garment manually.

Entities: Blender (project), Geometry Nodes (concept), outline width (decision).

Try a separate collision mesh and inspect tight folds in motion at gameplay scale. The interview describes a posed still. It leaves cloth simulation and runtime cost open.

confidence: 1 source, last-confirmed 2026-12-23 (artist interview). [Source](../raw/2026-12-23-rss-blender-procedural-character-outlines.md)

## Relighting painted surfaces without losing brushwork

The Water Lilies artist blocked in color and shading, then repainted base color and normals together. The Blender composite uses separate light passes as masks over diffuse color. This lets the artist adjust the key and fill while keeping the painted strokes visible.

Entities: Blender (project), Substance 3D Painter (project), light pass (concept).

Relationship: Blender compositor uses light pass masks.

Compare a diffuse-only render with the composite at the intended crop. Then move the camera and light independently. Ordinary UVs allow another view, but the painted shading and sculpted water still favor the original composition.

confidence: 1 source, last-confirmed 2026-12-24 (artist interview about an offline render). [Source](../raw/2026-12-24-rss-80lv-water-lilies-surfacing-lighting.md)

## Moving a Blender catalog without changing its identity

Blender stores a catalog UUID on each assigned asset. An asset has at most one catalog, though browsing a parent also shows its descendants. Editing the path while preserving the UUID moves the catalog without rewriting the asset files. The optional simple name helps identify an assignment if the definition is lost.

Entities: Blender (project), blender_assets.cats.txt (file), catalog UUID (concept).

Relationship: Membership uses the UUID. Browser placement depends-on the catalog path saved in the library definition.

Save the catalog separately, reopen the library and check parent and child views against the original assets. Compare UUIDs before accepting a merged definition. The manual attributes its single-file limit specifically to Blender 3.0.

confidence: 1 source, last-confirmed 2026-12-29 (Blender 5.3 manual snapshot, version-specific file limits unverified). [Source](../raw/2026-12-29-web-blender-asset-catalogs.md)

## Diagnosing a missing bake or a seam in Cycles

For image baking, Blender’s 5.3 manual requires UVs and an active, selected Image Texture node with a destination image for each participating material. A missing target can leave one material blank. Filtering and mipmaps can expose a different problem at UV island borders.

Entities: Blender Cycles (project), bake target, projection cage and UV margin (concepts).

Relationship: Selected to Active uses the active low-resolution mesh as the destination. A custom cage depends-on matching face count and order. Max Ray Distance applies without a cage.

Check a color-only pass before adding lighting. Verify normal space and projection at full resolution, then compare Extend and Adjacent Faces margins at smaller mip levels. Change one setting per bake to isolate the seam.

confidence: 1 source, last-confirmed 2026-12-30 (Blender 5.3 manual, importer behavior unverified). [Source](../raw/2026-12-30-web-blender-cycles-render-baking.md)

## Keeping seasonal colors distinct across imports

The winter palette in this asset pack has 64 slots but only 61 distinct colors. Merging identical winter colors can make it impossible to restore the right spring color. Each face uses a stable UV address in an eight-by-eight grid. Scenery and animated meshes share the active palette.

Correct color depends on row orientation, material bindings and texture import settings. The Unity example samples cell centers with point filtering and no mipmaps. A coarse mip can already contain mixed colors before sampling.

Pick two winter slots that diverge in spring. Check both on a building and an animated character in the exported build. Hold lighting and pose fixed, then compare against an idle animation control. See [[unity-3d-and-realtime-vfx-patterns#Keeping sprite borders outside the visible frame]].

Entities: Blender, Unity URP and Godot (projects), palette slot (concept).

confidence: 1 source, last-confirmed 2027-01-02 (asset publisher’s example, Unity checked references without rendering). [Source](../raw/2027-01-02-rss-blender-unity-seasonal-palette-texture.md)

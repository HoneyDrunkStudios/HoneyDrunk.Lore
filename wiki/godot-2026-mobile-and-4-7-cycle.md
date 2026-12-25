# Godot 2026 Mobile and 4.7 Cycle

## Decision-useful summary
Godot's 2026 signal is mobile maturity plus active 4.7 stabilization and rendering feature growth. The 4.7 cycle moved through dev snapshots and beta with GUI/editor/rendering/export improvements; HDR output is planned for 4.7 on Windows, macOS, iOS, visionOS, and Linux/Wayland for Forward+ and Mobile renderers. 4.6.2 maintained the stable line. Mobile remains strategic: around half of game revenue, the largest market segment, and roughly 49% of surveyed Godot developers targeting mobile. [sources: raw/2026-05-04-rss-godot-engine-dev-snapshot-godot-4-7-dev-3.md; raw/2026-05-06-rss-godot-engine-dev-snapshot-godot-4-7-dev-4.md; raw/2026-05-05-rss-godot-engine-dev-snapshot-godot-4-7-dev-5.md; raw/2026-05-04-rss-godot-engine-dev-snapshot-godot-4-7-beta-1.md; raw/2026-05-05-rss-godot-engine-maintenance-release-godot-4-6-2.md; raw/2026-05-05-rss-godot-engine-godot-mobile-update-april-2026.md; raw/2026-05-07-rss-godot-engine-hdr-output-arrives-in-godot-4-7.md]

## Claims
- Godot 4.7 dev 3 included long-awaited features, especially GUI-related improvements, and requested broad testing before stabilization. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-04-rss-godot-engine-dev-snapshot-godot-4-7-dev-3.md]
- Godot 4.7 dev 4 highlighted nearest-neighbor scaling for 3D viewports, `Control.custom_maximum_size`, improved `Tree` drag-and-drop, inspector array layout fixes, 188 fixes from 88 contributors, and build commit `755fa449c`. confidence: 1 source, last-confirmed 2026-05-06. [source: raw/2026-05-06-rss-godot-engine-dev-snapshot-godot-4-7-dev-4.md]
- Godot 4.7 dev 5 landed near feature freeze and highlighted asset store API work, individual export template handling, RichTextLabel image scaling in `em`, inline text shader previews, rectangular area lights, audio bus UI revamp, Android export splash options, Wayland touch support, and raytracing pipeline refactors. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-05-rss-godot-engine-dev-snapshot-godot-4-7-dev-5.md]
- Godot 4.7 beta 1 marked the cycle's first beta snapshot and shifted emphasis toward regression fixes and bug-hunting sprints. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-04-rss-godot-engine-dev-snapshot-godot-4-7-beta-1.md]
- Godot 4.7 beta 2 resolved over 100 regressions since beta 1, included 153 fixes from 74 contributors, built from commit `777579205`, and still had known XR macOS quit-crash and GUI tooltip regressions. confidence: 1 source, last-confirmed 2026-05-12. [source: raw/2026-05-12-rss-godot-engine-dev-snapshot-godot-4-7-beta-2.md]
- Godot 4.7 adds HDR output support on Windows, macOS, iOS, visionOS, and Linux/Wayland for Forward+ and Mobile renderers; Android HDR remains planned for a future release, and Compatibility/Web are excluded due to graphics API limitations. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-godot-engine-hdr-output-arrives-in-godot-4-7.md]
- Enabling Godot HDR output depends on supported platform/driver/renderer choices: Direct3D 12 on Windows, Metal or Vulkan on Apple platforms, Vulkan with Wayland on Linux, and `Display > Window > HDR > Request HDR Output`. confidence: 1 source, last-confirmed 2026-05-07. [source: raw/2026-05-07-rss-godot-engine-hdr-output-arrives-in-godot-4-7.md]
- Godot 4.6.2 is a maintenance release for the latest stable line while the team continues 4.7 development; users are advised to back up or use version control before upgrades. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-05-rss-godot-engine-maintenance-release-godot-4-6-2.md]
- Godot's April 2026 mobile update says mobile games represent about half of global game revenue, are the largest market segment, and are targeted by about 49% of Godot developers in community polls. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-05-rss-godot-engine-godot-mobile-update-april-2026.md]
- Xogot shows Godot editor/runtime adapted for iPad and iPhone with an iOS-native interface layer. confidence: 1 source, last-confirmed 2026-05-05. [source: raw/2026-05-04-rss-godot-engine-godot-showcase-xogot-godot-for-ipad-iphone.md]

## Typed entities
- project: Godot Engine
- version: Godot 4.7 dev 3
- version: Godot 4.7 dev 4
- version: Godot 4.7 dev 5
- version: Godot 4.7 beta 1
- version: Godot 4.6.2
- project: Xogot
- organization: Xibbon
- platform: iOS
- platform: Android
- platform: visionOS
- platform: Windows
- platform: macOS
- platform: Linux/Wayland
- renderer: Godot Forward+
- renderer: Godot Mobile renderer
- renderer: Godot Compatibility renderer
- concept: mobile export
- concept: HDR output
- concept: tone mapping
- concept: AgX tonemapper
- concept: nearest-neighbor scaling
- concept: Tree drag-and-drop
- concept: RichTextLabel image scaling
- concept: inline shader previews
- concept: rectangular area lights

## Explicit relationships
- Godot 4.7 beta 1 supersedes earlier 4.7 dev snapshots for release-readiness posture.
- Godot 4.7 dev 4 and dev 5 preserve feature-detail evidence that supports evaluating 4.7 before final release.
- Godot 4.7 HDR output depends-on supported OS, rendering driver, and Forward+/Mobile renderers.
- Compatibility renderer limitations contradict Web HDR output availability in Godot 4.7.
- Godot 4.6.2 maintains the stable 4.6 line while Godot 4.7 depends-on regression testing before release.
- Xogot uses Godot Engine and an iOS interface layer to bring Godot editing to iPad/iPhone.
- Godot mobile work depends-on repeatable builds, fewer device-specific surprises, and smoother testing/export flows.

## HoneyDrunk implications
- Treat Godot 4.7 features as promising but pre-release until final/patch release; use 4.6.2 for stable production baselines.
- Mobile Godot is worth watching if HoneyDrunk explores iPad-first or mobile-first tooling/game prototypes.
- HDR output may matter for visual-forward prototypes, but it narrows renderer/platform choices and excludes Web for now.
- Nearest-neighbor 3D viewport scaling may matter for stylized/pixel-art 3D prototypes where crisp low-resolution presentation is part of the look.

## Confidence and quality notes
- Quality posture: decision-usable for tracking engine direction; not enough to pick Godot over Unity without project-specific constraints.
- Supersession: 4.7 beta 1 supersedes dev snapshots for release-stage signal, but dev snapshots preserve feature detail.
- Privacy filter: no private data copied.

## 2026-05-19 compile additions

### Claims
- Godot 4.6.3 RC 2 is a maintenance-release candidate focused largely on regressions since RC 1, with 21 improvements from 14 contributors and build commit `e880d6bbf`; fixes cover GridMap editing, compressed Pos3D track interpolation, editor/resource-gather issues, GDScript LSP/warnings, GUI/RichTextLabel/TextEdit, Wayland clipboard, and rendering/volumetric-fog/LightmapGI behavior. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-godot-engine-release-candidate-godot-4-6-3-rc-2.md]
- Godot release-candidate guidance explicitly treats preview/RC builds as pre-release software and recommends backups or version control before testing on projects. confidence: 1 source, last-confirmed 2026-05-19. [source: raw/2026-05-19-rss-godot-engine-release-candidate-godot-4-6-3-rc-2.md]

### Typed entities
- version: Godot 4.6.3 RC 2
- commit: `e880d6bbf`
- subsystem: GridMap editor
- subsystem: GDScript LSP
- subsystem: Wayland clipboard
- subsystem: Volumetric fog
- subsystem: LightmapGI

### Explicit relationships
- Godot 4.6.3 RC 2 supersedes Godot 4.6.2 as the latest 4.6-line release-candidate signal, but does not supersede 4.6.2 as stable production guidance until final release.
- Godot 4.6.3 RC 2 depends-on community regression testing before final maintenance release.

### HoneyDrunk implications
- Use 4.6.3 RC 2 only for validating whether specific 4.6.2 regressions are fixed; keep stable production baselines on released builds until 4.6.3 final.

## 2026-05-20 compile additions

### Claims
- A DEV.to/Ocean View Games comparison says Godot's purpose-built 2D renderer and interpreted GDScript give it a strong rapid-iteration story for 2D mobile projects, with export sizes roughly comparable to Unity in minimal projects. confidence: 1 biased/self-disclosed Unity-specialist source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-dev-to-unity-unity-vs-godot-vs-unreal-for-mobile-games-a-practical-com.md]
- The same comparison says Godot's mobile gaps are mostly ecosystem/tooling gaps: ad mediation, IAP, analytics, remote config, and store integrations are lighter or community-maintained compared with Unity. confidence: 1 biased/self-disclosed source, last-confirmed 2026-05-20. [source: raw/2026-05-20-rss-dev-to-unity-unity-vs-godot-vs-unreal-for-mobile-games-a-practical-com.md]

### Typed entities
- renderer: Godot 2D renderer
- renderer: Godot Compatibility renderer
- renderer: Godot Forward+ renderer
- language: GDScript
- language/runtime: Godot C#
- concept: mobile ad mediation
- concept: mobile IAP
- concept: mobile analytics

### Explicit relationships
- Godot 2D mobile suitability depends-on project scope and monetization/tooling needs.
- Godot's no-royalty/open-source licensing supports indie/solo economics but does not supersede commercial SDK maturity concerns.

### HoneyDrunk implications
- Godot should remain in the evaluation set for 2D/mobile prototypes and iPad-first tooling; for F2P/mobile commerce, Unity still has lower integration risk until Godot plugin maturity is verified.

## 2026-05-21 compile additions

### Claims
- Godot 4.6.3 final is the latest 4.6 maintenance release, built from commit `35e80b3a8`, with 86 fixes from 41 contributors and no known incompatibilities with 4.6.2. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-godot-engine-maintenance-release-godot-4-6-3.md]
- Godot 4.6.3 fixes include editor/GridMap/TileMap improvements, SplineIK crash cases, Android export/template fixes, source-generator transitive dependency prevention for C#, debugger read-error handling, RefCounted race mitigation, Object-signal thread-safety improvement, iOS one-click deploy with Xcode 26, TextEdit/IME and RTL GUI fixes, Jolt overlap removal, GLES3 batching/light selection, and Compatibility LightmapGI behavior. confidence: 1 source, last-confirmed 2026-05-21. [source: raw/2026-05-21-rss-godot-engine-maintenance-release-godot-4-6-3.md]

### Typed entities
- version: Godot 4.6.3 stable
- commit: `35e80b3a8`
- subsystem: TileMap inspector
- subsystem: GridMap editor
- subsystem: SplineIK
- subsystem: C# SourceGenerators
- subsystem: RefCounted
- subsystem: Object signals
- platform/tool: Xcode 26
- physics engine: Jolt
- renderer: GLES3
- subsystem: LightmapGI

### Explicit relationships
- Godot 4.6.3 stable supersedes Godot 4.6.3 RC 2 and Godot 4.6.2 for stable 4.6-line upgrade guidance.
- Godot 4.6.3 depends-on backups/version control before upgrade despite reporting no known 4.6.2 incompatibilities.

### HoneyDrunk implications
- If evaluating the 4.6 stable line, use 4.6.3 rather than 4.6.2/RC builds unless a plugin requires otherwise.
- Specific fixes make 4.6.3 relevant for Android/iOS export tests, C# projects, Jolt physics, and Compatibility/GLES3 rendering validation.

## 2026-05-22 compile additions

### Claims
- Godot 4.7 beta 3 is a pre-release stabilization snapshot built from commit `860821708`, with 85 fixes from 47 contributors since beta 2. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-godot-engine-dev-snapshot-godot-4-7-beta-3.md]
- Beta 3 highlights include fixes for a CSG auto-smoothing performance regression, Android Play Store crash reports, TRES UTF-8 BOM loading, debugger/inspector NAN display, PopupMenu accessibility, multi-input BaseButton Alt-click, Jolt body-test-motion filtering, Intel Iris Xe compute barriers, and an option to disable new volumetric-fog blending behavior. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-godot-engine-dev-snapshot-godot-4-7-beta-3.md]
- Godot maintainers say release blockers have decreased but still ask testers to report regressions before 4.7 final; beta snapshots remain pre-release and require backups/version control. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-godot-engine-dev-snapshot-godot-4-7-beta-3.md]

### Typed entities
- version: Godot 4.7 beta 3
- commit: `860821708`
- subsystem: CSG
- subsystem: Android exports/crashes
- subsystem: PopupMenu accessibility
- subsystem: Jolt physics
- hardware/GPU: Intel Iris Xe Graphics
- subsystem: volumetric fog

### Explicit relationships
- Godot 4.7 beta 3 supersedes beta 2 as the latest 4.7 pre-release stabilization signal, but does not supersede stable 4.6.3 for production guidance.
- Beta 3 depends-on community regression testing before final release.

### HoneyDrunk implications
- If testing Godot 4.7, use beta 3 rather than beta 2 for regression validation; keep production baselines on 4.6.3 stable until 4.7 final/patch maturity.

## 2026-05-26 compile additions

### Claims
- ZeroAllocPool is described as a native C++ GDExtension for Godot 4.6+ that reserves contiguous memory at level load and exposes GDScript-friendly index management for high-performance object pooling. confidence: 1 80 Level source, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-80-level-native-c-gdextension-for-high-performance-object-pooling.md]
- The developer positions ZeroAllocPool for object-heavy indie games where frequent `instantiate()`/`queue_free()` calls and GDScript-managed thousands-of-entity pools can produce heap/GC-related stutter. confidence: 1 80 Level/source-developer report, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-80-level-native-c-gdextension-for-high-performance-object-pooling.md]
- A reported stress test claims 15,000 active nodes improved from about 20 FPS under standard high-frequency allocation to locked 60 FPS with the C++ pool; treat as vendor/developer benchmark requiring local reproduction. confidence: 1 self-reported benchmark via 80 Level, last-confirmed 2026-05-26. [source: raw/2026-05-26-rss-80-level-native-c-gdextension-for-high-performance-object-pooling.md]

### Typed entities
- addon/library: ZeroAllocPool
- developer: ElBranda
- extension type: Godot GDExtension
- language: C++
- language: GDScript
- version: Godot 4.6+
- license: MIT
- concept: object pooling
- concept: zero-allocation runtime path
- concept: CPU cache locality

### Explicit relationships
- ZeroAllocPool uses native C++ GDExtension code to expose object-pool slot management to GDScript.
- Object-heavy Godot gameplay depends-on allocation discipline when frame-time stability matters.
- Developer benchmark claims do not supersede local profiling on HoneyDrunk scenes/entities.

### HoneyDrunk implications
- If Godot prototypes need bullets, particles, crowds, projectiles, pooled enemies, or VFX emitters, profile allocation churn before reaching for C++ pooling.
- Prefer engine-native/simple pooling first; consider ZeroAllocPool or a custom GDExtension only when GDScript pooling is proven hot.

## 2026-11-11: Godot load profiling favors less geometry work and correct preload lifetimes

### Typed entities

project: Planet Wanderer; library: Godot WorkerThreadPool; library: Godot ResourceLoader; concept: MultiMesh; concept: footprint proxy; decision: profile individual load stages. file: raw/2026-11-11-rss-my-godot-level-load-fell-from-34-5-s-to-2-7-s-and-the-best-fix-removed.md.

### Claims and evidence

- One developer reports reducing a landing load from 34.5 seconds to 2.7 on one Windows machine. Frame slicing kept UI responsive, MultiMesh reduced plant overhead, and worker jobs operated on arrays collected from scene data on the main thread. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-my-godot-level-load-fell-from-34-5-s-to-2-7-s-and-the-best-fix-removed.md)
- Using a low-detail far mesh for ground masks reduced the reported triangle walk from 8.3 seconds to 0.3. The observed plant counts changed slightly, so the evidence supports approximate footprint preservation rather than identical output. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-my-godot-level-load-fell-from-34-5-s-to-2-7-s-and-the-best-fix-removed.md)
- Early ResourceLoader requests removed later blocking reads, while freeing those resources before the final consumer caused another disk read. A proposed duplicate-material cache did not help because the initial props were unique; finer-grained timing identified disk access instead. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-my-godot-level-load-fell-from-34-5-s-to-2-7-s-and-the-best-fix-removed.md)

### Explicit relationships

Load time depends-on measured work and resource lifetime; proxy geometry supersedes unnecessary full-detail traversal for an accepted mask tolerance. See [[unity-3d-and-realtime-vfx-patterns]].

### Decision and quality notes

Single-PC runs with changing baselines; the source treats sub-half-second changes as noisy and leaves a Windows/Linux gap unexplained. Do not add the individual timings as if from one controlled run, generalize a 13x gain, or turn this Godot 4 account into an engine release-status update. Verify visual and placement tolerances alongside speed. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which repeatable cold/warm target-device loads verify frame responsiveness, proxy-mask tolerance, worker ownership, preload release timing and the unexplained Windows/Linux difference? See [[indexes/gaps]].

## Status of the W4 console middleware donation

The Foundation reports receiving W4’s console porting technology and taking over maintenance. Access depends on authorization from the console manufacturer. It plans a 2027 rollout, with PS5 and Xbox Series support anticipated and Switch support still being pursued. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-rss-godot-foundation-receives-donation-of-console-porting-technology-from.md)

Entities: Godot console porting middleware (project), console export templates and manufacturer authorization (concepts).

Evidence limit: The ownership transfer is announced. The capture supplies no shipped template, access grant or platform certification.

## Checking resources against a Godot export preset

A scene can resolve in the editor while its preset excludes a required file. Check the configured main scene, autoloads, resource IDs, imports and missing translations on a fresh checkout. The Release Guard author distinguishes success (0), configured errors (1) and invalid invocation or configuration (2). These codes belong to the scanner.

Entities: Godot (project), Release Guard (project), export preset (file).

Relationship: Export coverage depends-on both resolved references and preset inclusion.

Export and launch the actual package. Exercise runtime-built paths and C# references separately. The author reports Linux tests on 4.3 and 4.8, no Windows or macOS trials and no C# parsing. The scanner may write the script class cache.

confidence: 1 source, last-confirmed 2026-12-25 (tool author, limited platform evidence). [Source](../raw/2026-12-25-rss-godot-export-ci-checks.md)

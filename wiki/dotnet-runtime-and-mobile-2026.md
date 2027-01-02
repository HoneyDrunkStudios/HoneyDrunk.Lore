# .NET Runtime and Mobile 2026

## Decision-useful summary
.NET 11 is making runtime/process work more operationally useful: MAUI moves Android/iOS/Mac Catalyst/tvOS apps to CoreCLR by default, while `System.Diagnostics.Process` gains safer one-call execution/capture APIs, explicit handle inheritance, kill/detach lifetime controls, and trimmer-friendly `SafeProcessHandle` paths. For HoneyDrunk, this is relevant to mobile C# prototypes and local agent/tool runners that need deadlock-free process execution and orphan-process control. Preview status means measure before adopting. [sources: raw/2026-05-16-rss-net-blog-net-maui-moves-to-coreclr-in-net-11.md; raw/2026-05-16-rss-net-blog-process-api-improvements-in-net-11.md]

Release-stage reconciliation: the summary above retains the May preview perspective. superseded-by: [RC2 capture assessment](#2026-10-16-net-11-rc2-advances-the-captured-release-stage), 2026-10-16T16:55:15-04:00; newer first-party release evidence establishes RC2 with go-live support as the latest stage represented here. This supersedes the release-stage framing only, not the historical feature claims or the need for validation.

superseded-by: [2026-11-11-net-11-release-supersedes-rc-status-while-feature-previews-remain](#2026-11-11-net-11-release-supersedes-rc-status-while-feature-previews-remain); timestamp: 2026-11-11T08:39:34-05:00; reason: The November 10 official release announcement is newer than the RC2/RC3 captures. Only latest-release framing is superseded; dated preview observations and still-preview features remain.

## Claims
- Starting in .NET 11 Preview 4, CoreCLR is the default runtime for .NET MAUI apps on Android, iOS, Mac Catalyst, and tvOS; Blazor WebAssembly remains on Mono. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-net-blog-net-maui-moves-to-coreclr-in-net-11.md]
- The MAUI/CoreCLR move is intended to unify mobile with server/desktop runtime behavior and unlock tiered JIT, ReadyToRun, PGO, and a clearer NativeAOT path, but Microsoft reports community regressions in larger Android app startup/package size and recommends app-specific measurement. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-net-blog-net-maui-moves-to-coreclr-in-net-11.md]
- .NET MAUI apps can temporarily opt back to Mono with `<UseMonoRuntime>true</UseMonoRuntime>` if CoreCLR causes blocking compatibility or performance issues during the .NET 11 transition. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-net-blog-net-maui-moves-to-coreclr-in-net-11.md]
  - superseded-by: [MAUI Preview 6 removes the earlier Mono fallback](#2026-09-22-maui-preview-6-removes-the-earlier-mono-fallback); timestamp: 2026-09-22T16:00:45-04:00; reason: the July 14 Microsoft Preview 6 capture removes the property that the May 13 Preview 4 article allowed (including its stated servicing window). Both are vendor-origin evidence; newer publication and explicit milestone scope take precedence. The prior claim is retained as historical guidance, not an available Preview 6 fallback. [newer captured source](../raw/2026-09-20-web-dotnet-maui-coreclr-migration-validation.md)
- .NET 11 adds `Process.RunAndCaptureText[Async]`, `Process.Run[Async]`, `ReadAllText/Bytes/Lines[Async]`, and `ProcessExitStatus` to make starting a process and capturing output/error easier and less deadlock-prone. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-net-blog-process-api-improvements-in-net-11.md]
- .NET 11 adds process-control APIs including `Process.StartAndForget`, `ProcessStartInfo.KillOnParentExit`, `ProcessStartInfo.StartDetached`, `ProcessStartInfo.InheritedHandles`, `ProcessStartInfo.Standard*Handle`, and `SafeProcessHandle` start/wait/kill/signal helpers. confidence: 1 source, last-confirmed 2026-05-17. [source: raw/2026-05-16-rss-net-blog-process-api-improvements-in-net-11.md]

## Typed entities
- runtime: .NET 11
- runtime: CoreCLR
- runtime: Mono
- platform: .NET MAUI
- platform: Android
- platform: iOS
- platform: Mac Catalyst
- platform: tvOS
- API: `System.Diagnostics.Process`
- API: `Process.RunAndCaptureText[Async]`
- API: `Process.Run[Async]`
- API: `Process.ReadAllText/Bytes/Lines[Async]`
- API: `ProcessStartInfo.KillOnParentExit`
- API: `ProcessStartInfo.StartDetached`
- API: `ProcessStartInfo.InheritedHandles`
- API: `SafeProcessHandle`
- concept: NativeAOT
- concept: ReadyToRun
- concept: Profile-Guided Optimization
- file: raw/2026-05-16-rss-net-blog-net-maui-moves-to-coreclr-in-net-11.md
- file: raw/2026-05-16-rss-net-blog-process-api-improvements-in-net-11.md

## Explicit relationships
- .NET MAUI uses CoreCLR by default in .NET 11 for mobile/native app targets, superseding Mono default runtime assumptions for those targets.
- Blazor WebAssembly continues to use Mono and is not superseded by the MAUI CoreCLR transition.
- CoreCLR enables MAUI access to unified diagnostics such as `dotnet-trace` and `dotnet-counters`.
- `Process.RunAndCaptureText[Async]` supersedes hand-rolled sequential stdout/stderr reading for common process-capture cases.
- `InheritedHandles` and explicit standard handle redirection reduce accidental handle inheritance that can cause deadlocks or leaks.
- `KillOnParentExit` depends-on platform support and helps local harnesses avoid orphaned child processes.
- [[microsoft-dotnet-ai-stack]] uses .NET 11 runtime/platform changes as scouting evidence for AI-adjacent tooling and MCP server work.

## HoneyDrunk implications
- For MAUI/mobile experiments, benchmark startup, package size, Hot Reload/debugger behavior, and third-party libraries on target physical devices before trusting CoreCLR defaults.
- For OpenClaw/Grid local tool runners written in .NET, prefer `RunAndCaptureText[Async]` or line APIs over custom stdout/stderr drains.
- Use `KillOnParentExit` for agent-spawned subprocesses that must not survive the parent; use `StartDetached` only when survival is intentional and logged.
- Treat .NET 11 APIs as preview until GA/servicing posture is acceptable for the specific service.

## Confidence and quality notes
- Quality posture: decision-usable for scouting and codebase audits; implementation should wait on current docs/GA state for production.
- Weak spots: vendor-authored preview posts; performance claims require local measurement.
- Privacy filter: no private app metrics or process arguments copied.

## 2026-05-22 compile additions

### Claims
- The C# memory-safety redesign is planned as a C# 16 feature, previewing with .NET 11 and targeted for production in .NET 12; it changes unsafe from a pointer-context marker into a caller-facing safety contract. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-improving-c-memory-safety.md; page: [[csharp-memory-safety-and-unsafe-code]]]
- Under the new model, unsafe member calls and pointer dereferences must be wrapped in inner `unsafe { }` blocks, while unsafe signatures propagate caller obligations unless boundary methods discharge them. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-improving-c-memory-safety.md]
- .NET projects can combine the new safety model with `<AllowUnsafeBlocks>false</AllowUnsafeBlocks>` to prevent unsafe code and unsafe API calls at compile time. confidence: 1 source, last-confirmed 2026-05-22. [source: raw/2026-05-22-rss-net-blog-improving-c-memory-safety.md]

### Typed entities
- language: C# 16
- runtime: .NET 11 preview
- runtime: .NET 12 planned production
- project property: `<AllowUnsafeBlocks>`
- page: [[csharp-memory-safety-and-unsafe-code]]

### Explicit relationships
- .NET 11 preview includes runtime/mobile changes and is also the preview vehicle for stricter C# memory-safety semantics.
- C# caller-unsafe support depends-on compiler and library metadata adoption across producer and consumer assemblies.

### HoneyDrunk implications
- Track .NET 11 previews not only for MAUI/process APIs, but also for unsafe-code policy gates in tool/agent repos.

## 2026-05-30 compile additions

### Claims
- .NET MAUI 10 adds Android Material 3 opt-in styling through a single MSBuild property, `<UseMaterial3>true</UseMaterial3>`, while iOS, Mac Catalyst, and Windows continue using native design systems. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-give-your-net-maui-android-apps-a-material-3-makeover.md]
- Material 3 support requires .NET MAUI 10 / `net10.0-android`; Microsoft says the largest control wave landed in SR6 / Microsoft.Maui.Controls 10.0.60, covering Button, Entry, SearchBar, DatePicker, Slider, ProgressBar, ImageButton, Switch, Shell theming, and more. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-give-your-net-maui-android-apps-a-material-3-makeover.md]
- Material 3 currently affects supported default control appearance on Android; explicit app colors/styles and custom handlers still take precedence, and the app can opt back out by removing the property or setting it false. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-give-your-net-maui-android-apps-a-material-3-makeover.md]
- Microsoft states the active plan is for Material 3 to become the default Android styling after tracked gaps are resolved, but per-control opt-in, direct .NET MAUI APIs for Material color roles, and some navigation/collection surfaces remain tracked work. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-05-30. [source: raw/2026-05-30-rss-net-blog-give-your-net-maui-android-apps-a-material-3-makeover.md]

### Typed entities
- framework: .NET MAUI 10
- platform: Android
- design system: Material 3 / Material You
- property: `<UseMaterial3>`
- package: `Microsoft.Maui.Controls`
- release: 10.0.60 / SR6
- control: Entry
- control: SearchBar
- control: DatePicker
- control: Shell

### Explicit relationships
- .NET MAUI Android uses Material 3 opt-in to supersede Material 2 default styling for covered controls.
- Explicit app styles/custom handlers override Material 3 defaults.
- Material 3 default adoption depends-on closing tracked control/navigation/color-token gaps.

### HoneyDrunk implications
- For any MAUI Android app, run a visual regression pass across high-use screens before enabling Material 3.
- Keep `UseMaterial3` branch-scoped until unsupported controls, navigation chrome, brand colors, and Android API-level behavior are checked.

## 2026-06-05 compile additions

### Claims
- Microsoft's C# Dev Kit team replaced some C++/node-gyp native Node.js addons with .NET Native AOT shared libraries that export the Node-API entry point `napi_register_module_v1`. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-writing-node-js-addons-with-net-native-aot.md]
- The Native AOT Node addon pattern uses `[UnmanagedCallersOnly]` for exported entry points, `[LibraryImport]` P/Invokes against `node`, a `NativeLibrary.SetDllImportResolver` that resolves Node-API symbols from the host process, and Span/ArrayPool-based UTF-8 marshalling. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-writing-node-js-addons-with-net-native-aot.md]
- Microsoft reports the practical benefit was removing an old Python/node-gyp setup requirement for contributors and CI while keeping comparable performance for registry/string-marshalling work; Native AOT's larger memory footprint was described as negligible for the long-running VS Code extension process. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-writing-node-js-addons-with-net-native-aot.md]
- The source notes Native AOT and Node-API are cross-platform, but Native AOT cannot cross-compile across operating systems, so Windows, macOS, and Linux addons require matching build environments. confidence: 1 Microsoft/.NET Blog source, last-confirmed 2026-06-05. [source: raw/2026-06-05-web-writing-node-js-addons-with-net-native-aot.md]

### Typed entities
- product: C# Dev Kit
- runtime: .NET Native AOT
- platform/runtime: Node.js
- API: Node-API / N-API
- build tool: node-gyp
- attribute: `[UnmanagedCallersOnly]`
- attribute/API: `[LibraryImport]`
- API: `NativeLibrary.SetDllImportResolver`
- API: `NativeLibrary.GetMainProgramHandle`
- file extension: `.node`
- concept: native addon

### Explicit relationships
- .NET Native AOT can produce Node.js native addons when the shared library exports the Node-API registration entry point.
- Native AOT Node addons can supersede small C++/node-gyp addons when a team already depends on the .NET SDK and needs a narrow native API bridge.
- Node-API ABI stability complements Native AOT because Node only requires exported symbols and C ABI calls, not C++ implementation.
- Cross-platform addon distribution depends-on per-OS Native AOT builds.

### HoneyDrunk implications
- For HoneyDrunk VS Code/Node tooling that needs native Windows/macOS/Linux operations, consider .NET Native AOT addons before adding C++/node-gyp dependency chains.
- Keep the pattern narrow: interop code must catch exceptions before returning to Node, handle UTF-8 marshalling carefully, and ship platform-specific `.node` artifacts.

### Quality notes
- Source is an implementation case study from Microsoft. Validate debugging, packaging, signing, and CI matrix complexity before adopting.

## 2026-06-10 compile additions: .NET 11 Preview 5 and June servicing

### Source-backed claims
- .NET 11 Preview 5 includes runtime, SDK, libraries, ASP.NET Core, MAUI, C#, and EF Core updates, with runtime work including faster async suspension and SDK work including file-based app references, vulnerability checks, EOL checks, and an MCP Server template. Source: `raw/2026-06-10-web-dotnet-net-11-preview-5-is-now-available-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- .NET MAUI Preview 5 focuses on reliability and platform fixes, adds CancellationToken-aware animation overloads, adds a Windows Maps implementation backed by Azure Maps, and stabilizes .NET for Android API 37. Source: `raw/2026-06-10-web-dotnet-net-11-preview-5-is-now-available-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- The June 2026 .NET servicing release fixes CVE-2026-45591, CVE-2026-45491, and CVE-2026-45490 across supported .NET release trains, with runtime/ASP.NET Core updates for .NET 10, 9, and 8. Source: `raw/2026-06-10-web-dotnet-net-and-net-framework-june-2026-servicing-releases-updates-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-10.
- Microsoft reports no new .NET Framework security or non-security updates in the June 2026 servicing post. Source: `raw/2026-06-10-web-dotnet-net-and-net-framework-june-2026-servicing-releases-updates-net-blog.md`. confidence: 1 source, last-confirmed 2026-06-10.

### Typed entities
- project: .NET 11 Preview 5
- project: .NET MAUI
- project: .NET 10
- project: .NET 9
- project: .NET 8
- vulnerability: CVE-2026-45591
- vulnerability: CVE-2026-45491
- vulnerability: CVE-2026-45490
- decision: June 2026 .NET servicing priority

### Explicit relationships
- .NET 11 Preview 5 previews SDK and MAUI capabilities but should not supersede supported production trains.
- June 2026 servicing supersedes prior vulnerable .NET 10/9/8 patch levels for security posture.
- .NET Framework has no new June 2026 servicing action from this source.

### HoneyDrunk implications
- Audit HoneyDrunk .NET 8/9/10 services for June 2026 servicing uptake.
- Keep .NET 11 Preview 5 experiments isolated from production branches until API and tooling stability improve.
- Watch MAUI Windows Maps and Android API 37 if any mobile/desktop client work resumes.

### Quality notes
- Microsoft servicing posts are authoritative for release existence, but project-specific urgency depends on package/runtime inventory and exposure.

## 2026-07-03 compile additions: SkiaSharp 4.0 stable

### Source-backed claims
- SkiaSharp 4.148.0 is the first stable SkiaSharp v4 release, updating the native Skia engine through milestone m148 and adding variable font axes, color font palettes, animated WebP encoding, cleaner retired legacy APIs, and native object lifecycle fixes. Source: `raw/2026-07-03-web-dotnet-skiasharp-4-0-is-here-announcing-the-first-stable-release-net-blog.md`. confidence: 1 .NET Blog source, last-confirmed 2026-07-03.
- Microsoft reports initial hardware-accelerated OpenGL testing with up to 24% faster rendering for shadow-heavy UI scenes and about 6x faster CPU procedural Perlin-noise shaders, while warning absolute frame rates vary by GPU and driver. Source: `raw/2026-07-03-web-dotnet-skiasharp-4-0-is-here-announcing-the-first-stable-release-net-blog.md`. confidence: 1 vendor benchmark source, last-confirmed 2026-07-03.
- SkiaSharp now has a more predictable milestone cadence through stable and preview channels, with Uno Platform co-maintenance and Graphite backend work in preview. Source: `raw/2026-07-03-web-dotnet-skiasharp-4-0-is-here-announcing-the-first-stable-release-net-blog.md`. confidence: 1 source, last-confirmed 2026-07-03.

### Typed entities
- library: SkiaSharp
- version: 4.148.0
- engine: Skia m148
- library: HarfBuzzSharp
- feature: animated WebP encoding
- backend: Graphite
- partner: Uno Platform

### Explicit relationships
- SkiaSharp 4 supersedes v3 for teams that need the newer Skia engine, cleaned APIs, lifecycle fixes, and predictable milestone cadence.
- Graphics performance claims depend-on workload, GPU backend, driver, and UI composition.
- Uno Platform co-maintenance complements Microsoft ownership by adding active downstream renderer pressure.

### HoneyDrunk implications
- For .NET graphics, MAUI, Blazor, or creative-tool experiments, evaluate SkiaSharp 4 in a branch with visual regression and performance checks before upgrading shared code.
- Treat Graphite as preview-scouting until package maturity and target-platform behavior are verified.

### Quality notes
- Microsoft/.NET Blog source is authoritative for release existence. Performance and compatibility need local validation.

## 2026-07-04 compile additions: .NET 8/9 support deadline and WinApp CLI package identity

### Source-backed claims
- .NET 8 and .NET 9 both reach end of support on 2026-11-10; after that date Microsoft will stop servicing updates, security fixes, and technical support for those versions. Source: `raw/2026-07-04-web-net-8-and-net-9-will-reach-end-of-support-on-november-10-2026-net-blog.md`. confidence: 1 .NET Blog source, last-confirmed 2026-07-04.
- .NET 10 is an LTS release supported through November 2028 and is the recommended upgrade target from .NET 8 or .NET 9 in the captured source. Source: `raw/2026-07-04-web-net-8-and-net-9-will-reach-end-of-support-on-november-10-2026-net-blog.md`. confidence: 1 source, last-confirmed 2026-07-04.
- WinApp CLI lets .NET desktop applications test package identity through `dotnet run` after `winapp init`, and package applications as signed MSIX with `winapp pack`. Source: `raw/2026-07-04-web-packaging-and-package-identity-for-net-apps-with-winapp-cli-on-windows-net-blo.md`. confidence: 1 .NET Blog source, last-confirmed 2026-07-04.
- WinApp CLI initialization can add Windows App SDK and WinApp build tooling package references, generate `Package.appxmanifest` and assets, and allow apps to access Windows features gated behind package identity such as notifications, background tasks, file handlers, share target, and Windows AI APIs. Source: `raw/2026-07-04-web-packaging-and-package-identity-for-net-apps-with-winapp-cli-on-windows-net-blo.md`. confidence: 1 source, last-confirmed 2026-07-04.

### Typed entities
- runtime: .NET 8
- runtime: .NET 9
- runtime: .NET 10
- date: 2026-11-10 .NET 8/9 end of support
- tool: WinApp CLI
- command: `winapp init`
- command: `winapp pack`
- package: `Microsoft.WindowsAppSDK`
- package: `Microsoft.Windows.SDK.BuildTools.WinApp`
- artifact: MSIX
- file: `Package.appxmanifest`
- concept: package identity

### Explicit relationships
- .NET 10 supersedes .NET 8/9 as the supported LTS target after the 2026-11-10 support deadline.
- Unsupported .NET versions continue to run but no longer receive security servicing, which affects runtime inventory and patch policy.
- WinApp CLI complements ordinary .NET desktop tooling by registering package identity for local run/debug and generating MSIX distribution artifacts.
- Package identity enables Windows APIs that are unavailable to unpackaged desktop apps.

### HoneyDrunk implications
- Inventory HoneyDrunk .NET 8 and .NET 9 targets before 2026-11-10 and plan upgrades to .NET 10 or later.
- If HoneyDrunk desktop tools need Windows notifications, background tasks, file handlers, or Windows AI APIs, test WinApp CLI on a branch and review generated manifests/assets before adopting.

### Quality notes
- Microsoft/.NET Blog sources are authoritative for support timing and tooling direction. The Visual Studio installer behavior comment in the raw source was not promoted because it appears as user discussion rather than official guidance.

## 2026-08-12 compile additions: .NET 11 Preview 7 and August 2026 servicing

### Source-backed claims
- .NET 11 Preview 7 includes library/runtime/SDK/C#/ASP.NET Core/MAUI/EF Core/F#/Windows Forms updates, including IEEE 754 decimal floating-point types, generic complex support, HTTP request compression, HTTP connection eviction, DNS record resolution APIs, ZIP password-related APIs, and JSON polymorphism inference. Source: `raw/2026-08-12-rss-net-blog-net-11-preview-7-is-now-available.md`. confidence: 1 .NET Blog source, last-confirmed 2026-08-12.
- The same preview source says NativeAOT CLI support is enabled by default, MSBuild server is default, `dotnet test` gains run-level timeout and max-failed-tests controls, traversal-project support improves, and container publishing prefers platform-native local runtimes. Source: `raw/2026-08-12-rss-net-blog-net-11-preview-7-is-now-available.md`. confidence: 1 source, last-confirmed 2026-08-12.
- .NET 11 Preview 7 adds C# features such as labeled `break`/`continue`, union patterns, exhaustiveness checks for closed type parameters, Unsafe Evolution compatibility mode, and `nameof` improvements. Source: `raw/2026-08-12-rss-net-blog-net-11-preview-7-is-now-available.md`. confidence: 1 source, last-confirmed 2026-08-12.
- ASP.NET Core preview items include automatic pausing of Blazor circuits, `CacheView` SSR output caching, QuickGrid scrolling updates, OpenAPI 3.2 server-sent-events description support, and SignalR client auth refresh after redirects. Source: `raw/2026-08-12-rss-net-blog-net-11-preview-7-is-now-available.md`. confidence: 1 source, last-confirmed 2026-08-12.
- MAUI preview items include cross-platform passkey authentication, XAML incremental Hot Reload, route templates, AOT-safe RelativeSource improvements, and third-party backend support. Source: `raw/2026-08-12-rss-net-blog-net-11-preview-7-is-now-available.md`. confidence: 1 source, last-confirmed 2026-08-12.
- Microsoft August 2026 servicing posts provide security and non-security fixes for .NET 10.0.11, 9.0.19, and 8.0.30, with multiple CVEs affecting supported .NET trains and separate .NET Framework security updates. Source: `raw/2026-08-12-web-dotnet-framework-august-2026-servicing-updates.md`; page: [[dotnet-dependency-security-and-nuget]]. confidence: 1 Microsoft servicing source, last-confirmed 2026-08-12.

### Typed entities
- runtime: .NET 11 Preview 7
- runtime: .NET 10.0.11
- runtime: .NET 9.0.19
- runtime: .NET 8.0.30
- feature: IEEE 754 decimal floating-point types
- feature: NativeAOT CLI default
- tool behavior: MSBuild server default
- command: `dotnet test`
- framework: ASP.NET Core
- framework: .NET MAUI
- component: Windows Forms
- vulnerability class: information disclosure
- vulnerability class: security feature bypass
- vulnerability class: denial of service
- vulnerability class: elevation of privilege
- vulnerability class: remote code execution

### Explicit relationships
- .NET 11 Preview 7 previews future runtime and SDK direction but does not supersede supported production release trains.
- August 2026 servicing supersedes earlier .NET 10/9/8 patch levels for security posture.
- NativeAOT, MSBuild server, and test-run controls affect CI/runtime behavior and should be treated as toolchain changes, not only language/runtime changes.

### HoneyDrunk implications
- Inventory HoneyDrunk .NET 8/9/10 runtimes for August 2026 servicing uptake, especially internet-facing services and build images.
- Keep .NET 11 Preview 7 experimentation isolated from production branches until APIs, SDK defaults, and hosting behavior are validated.
- Before adopting NativeAOT or MSBuild server defaults broadly, verify build determinism, diagnostics, and CI worker behavior.

### Quality notes
- Microsoft release and servicing sources are authoritative for release existence. CVE-specific urgency depends on HoneyDrunk runtime inventory and exposure.

## 2026-08-14 compile additions: Microsoft.Testing.Platform report surface

### Source-backed claims
- Microsoft.Testing.Platform 2.3+ reporting can produce inline failure annotations, provider job summaries, live Azure DevOps result publishing, crash-resilient TRX files, HTML/JUnit/CTRF reports, and schema-versioned JSON test discovery. Source: `raw/2026-08-14-rss-net-blog-test-reporting-in-microsoft-testing-platform-from-red-build-t.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 .NET Blog source, last-confirmed 2026-08-14.
- Azure DevOps-only history options can annotate failures as known-flaky or regression-like, demote known flakes to warnings, and detect slow tests against historical runtime; these options require REST API access through the pipeline token. Source: `raw/2026-08-14-rss-net-blog-test-reporting-in-microsoft-testing-platform-from-red-build-t.md`. confidence: 1 source, last-confirmed 2026-08-14.
- MTP suppresses banners, ANSI escapes, and progress animation in agent/LLM environments and defaults stdout/stderr display to failed tests, making command output easier for automated tooling to consume. Source: `raw/2026-08-14-rss-net-blog-test-reporting-in-microsoft-testing-platform-from-red-build-t.md`. confidence: 1 source, last-confirmed 2026-08-14.

### Typed entities
- platform: Microsoft.Testing.Platform
- version: 2.3+
- reporter: GitHub Actions
- reporter: Azure DevOps
- report: TRX
- report: JUnit XML
- report: CTRF JSON
- file: `testconfig.json`
- file: `Directory.Build.props`

### Explicit relationships
- Structured test reports complement coding agents by replacing terminal scraping with versioned test metadata and source-linked failure annotations.
- Crash-resilient TRX reporting preserves partial evidence when a test host fails before normal serialization.
- Repo-level testconfig and MSBuild properties supersede per-developer shell-history settings for consistent local/CI reporting.

### HoneyDrunk implications
- For .NET repositories, consider centralizing MTP report settings once one-project validation confirms useful annotations and artifact shape.
- Keep GitHub and Azure DevOps reporter feature differences explicit; do not assume flaky-history triage exists on GitHub Actions yet.

### Quality notes
- Microsoft source is authoritative for MTP direction. Preview reporters and framework adapter requirements should be verified per repository.

## 2026-08-26 compile additions: .NET 11 launch schedule and C# 15 preview

### Source-backed claims
- .NET Conf 2026 is scheduled as a free online event from 2026-11-10 through 2026-11-12 and is positioned as the .NET 11 launch event. Source: `raw/2026-08-26-rss-net-blog-net-conf-2026.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-26.
- Microsoft says .NET 11 previews include runtime, libraries, SDK, ASP.NET Core, C#, .NET MAUI, Entity Framework Core, and other updates, with highlighted items including C# 15 union types, MAUI CoreCLR for Android/iOS/Mac Catalyst, richer Blazor SSR/form validation, smaller Blazor WebAssembly apps, Minimal API async validation and union type support, and OpenAPI 3.2 by default. Source: `raw/2026-08-26-rss-net-blog-net-conf-2026.md`. confidence: 1 source, last-confirmed 2026-08-26.
- The C# 15 preview source says C# 15 ships with .NET 11 in November and is available in .NET 11 Preview 7. Source: `raw/2026-08-26-rss-net-blog-explore-new-features-available-in-c-15-preview.md`; page: [[csharp-memory-safety-and-unsafe-code]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-08-26.

### Typed entities
- event: .NET Conf 2026
- runtime: .NET 11
- language version: C# 15
- framework: ASP.NET Core
- framework: Blazor
- framework: .NET MAUI
- framework: Entity Framework Core
- standard: OpenAPI 3.2

### Explicit relationships
- .NET Conf 2026 complements .NET 11 migration planning by giving a concrete launch window and expected session surface.
- .NET 11 preview features do not supersede supported production baselines until GA and repository-specific validation.
- MAUI CoreCLR and Blazor/Minimal API changes depend-on target app shape, platform support, and build/deployment tooling.

### HoneyDrunk implications
- Keep .NET 11 preview checks separate from .NET 8/9/10 servicing work until .NET 11 is GA.
- Before adopting C# 15 language features in public APIs, verify tooling, analyzers, OpenAPI/serialization output, and downstream consumer support.

### Quality notes
- Microsoft source is authoritative for event and preview direction. Sessions, final SDK behavior, and migration costs remain live facts.

## 2026-09-04 compile additions: MSTest Native AOT test lanes

### Source-backed claims
- MSTest 4.4 can publish test projects as Native AOT executables using source generation, so teams can run tests against the runtime shape they intend to ship instead of only a managed test host. Source: `raw/2026-09-04-rss-net-blog-test-what-you-ship-mstest-and-native-aot.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-04.
- Microsoft warns that a managed test pass can hide Native AOT or trimming problems, especially around serialization, reflection, dependency injection, configuration, plugins, and third-party dependencies; native lanes should start with representative smoke/regression tests and compare test counts against managed discovery. Source: `raw/2026-09-04-rss-net-blog-test-what-you-ship-mstest-and-native-aot.md`. confidence: 1 source, last-confirmed 2026-09-04.
- The source lists current MSTest Native AOT limitations including direct `[TestClass]` requirements, accessibility/static/generic constraints, unsupported generic/ref/out/in test methods, AssemblyFixtureProvider replacement needs, and unavailable integrations/extensions/reporters beyond supported outputs such as TRX and Code Coverage. Source: `raw/2026-09-04-rss-net-blog-test-what-you-ship-mstest-and-native-aot.md`. confidence: 1 source, last-confirmed 2026-09-04.

### Typed entities
- test framework: MSTest 4.4
- runtime mode: Native AOT
- property: `PublishAot`
- package: `MSTest.Sdk/4.4.0`
- test platform: Microsoft.Testing.Platform
- report: TRX
- report: Code Coverage

### Explicit relationships
- Native AOT testing complements .NET runtime adoption by checking publish-time/trimming behavior in the shipped artifact.
- Managed test success does not supersede native test evidence for AOT-published applications.
- Native test-lane scope depends-on RID, AOT-compatible test shape, reporter support, and dependency behavior.

### HoneyDrunk implications
- For HoneyDrunk .NET applications that target Native AOT, add a native lane gradually and gate it on representative scenarios plus managed/native discovery parity.
- Do not migrate all tests to Native AOT by default; keep a faster managed lane and reserve native execution for release, scheduled, or AOT-sensitive checks until cost is measured.

### Quality notes
- Microsoft source is authoritative for MSTest feature posture as captured. Validate SDK version, RID publishing, and reporter compatibility in each repo before standardization.
## 2026-09-08 compile additions: September servicing and .NET Conf Community Days

### Source-backed claims
- The September 2026 .NET servicing release updates .NET 10 to 10.0.12, .NET 9 to 9.0.20, and .NET 8 to 8.0.31, with security/non-security fixes and matching ASP.NET Core, EF Core, runtime, container-image, and Linux-package release artifacts. Source: `raw/2026-09-08-rss-net-blog-net-and-net-framework-september-2026-servicing-releases-updat.md`; page: [[microsoft-dotnet-ai-stack]]. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-08.
- The same servicing source lists CVE-2026-69805, CVE-2026-69439, CVE-2026-71328, CVE-2026-69522, CVE-2026-69304, CVE-2026-58649, CVE-2026-66822, and CVE-2026-69806 as addressed for applicable .NET versions; CVE-2026-69522 also applies to .NET Framework 4.6.2 through 4.8.1. Source: `raw/2026-09-08-rss-net-blog-net-and-net-framework-september-2026-servicing-releases-updat.md`. confidence: 1 source, last-confirmed 2026-09-08.
- .NET Conf 2026 Community Days CFP is open from 2026-09-08 to 2026-10-06, accepts 30-minute remote talks plus Q&A, prefers .NET 11 demonstrations, and covers web, native, mobile, desktop, AI, IoT, game development, containers, microservices, ML, data, DevOps, and open-source .NET projects. Source: `raw/2026-09-08-rss-net-blog-net-conf-2026-community-days-call-for-presenters-is-open.md`. confidence: 1 Microsoft .NET Blog source, last-confirmed 2026-09-08.

### Typed entities
- runtime: .NET 10.0.12
- runtime: .NET 9.0.20
- runtime: .NET 8.0.31
- runtime: .NET Framework 4.6.2-4.8.1
- event: .NET Conf 2026 Community Days
- date: 2026-10-06 CFP deadline

### Explicit relationships
- September servicing supersedes prior supported-runtime patch levels for security posture.
- .NET Framework servicing overlaps with modern .NET servicing where CVE-2026-69522 applies across both runtime families.
- Community Days depends-on practical implementation submissions and complements the Microsoft-led first two .NET Conf days.

### HoneyDrunk implications
- Patch or at least triage every supported HoneyDrunk .NET runtime and container image against the September 2026 release notes.
- If HoneyDrunk submits or tracks .NET Conf content, the relevant CFP deadline is 2026-10-06.

### Quality notes
- Official release notes are high-authority but operational applicability depends on local runtime inventory, package locks, and container base images.

## 2026-09-10 .NET 11 RC1 and C# union support

### Sources
- [.NET Blog: Announcing .NET 11 Release Candidate 1](../raw/2026-09-10-rss-net-blog-announcing-net-11-release-candidate-1.md)
- [.NET Blog: Use C# unions and closed hierarchies in ASP.NET Core](../raw/2026-09-10-rss-net-blog-use-c-unions-and-closed-hierarchies-in-asp-net-core.md)

### Typed entities
- `runtime`: .NET 11 RC1
- `language`: C# 15
- `framework`: ASP.NET Core
- `library`: System.Text.Json
- `feature`: union types
- `feature`: closed class hierarchies

### Claims
- .NET 11 RC1 was published on 2026-09-08 with a go-live license and tooling support in Visual Studio 2026 Insiders and VS Code C# Dev Kit. confidence: 1 source, last-confirmed 2026-09-10
- .NET 11 RC1 includes cross-stack updates spanning libraries, runtime, SDK, MSBuild, NuGet, C# 15, F#, ASP.NET Core, .NET MAUI, and Windows Forms. confidence: 1 source, last-confirmed 2026-09-10
- ASP.NET Core can serialize and bind C# 15 union types and closed hierarchies through System.Text.Json for JSON bodies, Minimal APIs, MVC, SignalR JsonHubProtocol, Blazor interop/persistence/prerendered parameters, and OpenAPI schemas. confidence: 1 source, last-confirmed 2026-09-10
- C# union support does not apply to query strings, route values, headers, or form fields, and SignalR MessagePack/Newtonsoft protocols do not support the union feature described in the source. confidence: 1 source, last-confirmed 2026-09-10

### Explicit relationships
- C# 15 union types use compiler exhaustiveness checks to model a fixed set of possible case types.
- Closed class hierarchies depend-on related controlled class families and can use inferred System.Text.Json polymorphism with a discriminator.
- ASP.NET Core OpenAPI generation represents union shapes as `anyOf`, which depends-on client support for polymorphic schemas.

### HoneyDrunk implications
- Treat .NET 11 RC1 as testable for production-shaped previews because of go-live support, but keep deployment behind package/runtime inventory and rollback checks.
- Prefer union types for established discriminator-free contracts or unrelated cases; prefer closed hierarchies with discriminators for new controlled related contracts.
- Add tests for unsupported binding paths before exposing unions through route/query/header/form surfaces.

### Quality notes
- Microsoft release and feature guidance is authoritative for framework behavior; validate preview tooling and generated OpenAPI output against local clients before adoption.

## 2026-09-14: Fetch Metadata protection in preview 6

### Typed entities

project: ASP.NET Core; concept: Fetch Metadata CSRF protection; concept: antiforgery tokens.

### Claims and evidence

- Lock's captured account describes Fetch Metadata-based CSRF protection in .NET 11 preview 6 and different adoption paths for Blazor SSR/Minimal APIs versus MVC/Razor Pages. Existing token validation can remain active; the author's removal experiment is explicitly unverified. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-andrew-lock-automatic-csrf-protection-based-on-fetch-metadata-headers-.md)

### Explicit relationships

ASP.NET Core uses browser request-context headers to classify request origins; CSRF configuration depends-on endpoint type and framework version.

### Decision and quality notes

Preview-era practitioner evidence only. Changing defenses requires primary release documentation and endpoint/browser tests; this capture does not justify removing token validation. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which endpoint types, cookie settings, browsers, and released ASP.NET Core versions must be tested before changing Fetch Metadata or token-based CSRF protection? See [[indexes/gaps]].

## 2026-09-14: Host capacity versus process allocation

### Typed entities

project: .NET; concept: host logical processor count; concept: process CPU allocation.

### Claims and evidence

- Lock distinguishes host logical processor totals from Environment.ProcessorCount, which the captured account says reflects process restrictions in modern .NET. His platform-specific host-count sample had not shipped in production. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-andrew-lock-finding-the-total-number-of-processors-on-a-machine-with-n.md)

### Explicit relationships

Capacity diagnostics depends-on an explicit host-versus-process definition; the sample uses OS-specific discovery.

### Decision and quality notes

Use this as a diagnostic-design distinction, with container and topology validation before implementation. A host total does not establish an appropriate worker concurrency limit. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which HoneyDrunk diagnostics need host CPU totals versus process allocation, and how will container limits, CPU topology changes, and caching be validated? See [[indexes/gaps]].

## 2026-09-14: Preview union serialization boundaries

### Typed entities

library: System.Text.Json; concept: union types; concept: closed class hierarchies.

### Claims and evidence

- In Lock's .NET 11 preview 7 walkthrough, primitive unions serialize directly while class members need suitable polymorphic configuration. Accessibility, nested inheritance, and deserialization complicate round trips. The capture mentions subsequent RC1 API changes without establishing their final behavior. confidence: 1 source, last-confirmed 2026-09-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-13-rss-andrew-lock-the-pain-of-serializing-unions-and-closed-class-hierarchie.md)

### Explicit relationships

Union JSON contracts depends-on System.Text.Json polymorphic configuration; this preview account qualifies the API-surface discussion in [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

This does not contradict later ASP.NET integration claims: versions and layers differ. Validate concrete bidirectional contracts on the chosen release; do not carry preview limitations forward as confirmed current behavior. Source count is provisional single-source support; repeated citations and derived summaries add no independent corroboration. Open question: Which union and closed-hierarchy request/response shapes need serialization, deserialization, nested-type, and generated-client tests on the actual .NET release? See [[indexes/gaps]].

## 2026-09-15: Preview buffer ownership transfer

### Typed entities

project: .NET; library: System.Text.StringBuilder; concept: buffer ownership transfer; project: Roslyn.

### Claims and evidence

- Lock's June 23 preview account describes StringBuilder.MoveChunks as transferring internal character chunks to a new builder and emptying the original, avoiding an intermediate ToString allocation. Retaining the original reference therefore does not retain ownership of the transferred content. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-andrew-lock-avoiding-tostring-allocations-with-stringbuilder-movechunk.md)
- The proposed Roslyn SourceText integration was not shipped functionality in this account, and source-generator target-framework constraints remained unresolved. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-andrew-lock-avoiding-tostring-allocations-with-stringbuilder-movechunk.md)

### Explicit relationships

MoveChunks uses ownership transfer; allocation savings depend-on the consumer accepting builder content. This extends the runtime topic without establishing Roslyn availability.

### Decision and quality notes

Practitioner preview summary. Benchmark allocation, storage reuse, and downstream immutability on the target SDK before adopting the pattern. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which text-generation paths can accept transferred builder chunks, and what target-SDK, allocation, reuse, and immutability tests decide whether MoveChunks helps? See [[indexes/gaps]].


## 2026-09-15: Concurrent subprocess output draining

### Typed entities

project: .NET; library: System.Diagnostics.Process; concept: redirected output; concept: pipe deadlock.

### Claims and evidence

- Lock describes a deadlock when a parent reads redirected stdout and stderr sequentially while the child fills the other pipe. His existing-API pattern starts both asynchronous reads before awaiting completion. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-andrew-lock-improvements-to-reading-process-outputs-exploring-the-net-.md)
- The July 7 .NET 11 preview account describes coordinated text, byte, and line capture, including stream identity for line APIs and bounded waiting through timeouts or cancellation. It does not establish final released SDK behavior. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-14-rss-andrew-lock-improvements-to-reading-process-outputs-exploring-the-net-.md)

### Explicit relationships

Subprocess capture depends-on draining both pipes. Coordinated readers address the deadlock mechanism behind the earlier Process API entry; [[ai-agent-harnesses]] uses subprocess wrappers as tool boundaries.

### Decision and quality notes

This adds mechanism and version context to existing Process coverage, not a contradictory release claim. Cancellation of a read is not evidence that a child process was terminated. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which agent/build subprocess wrappers can fill either redirected pipe, and how will concurrent draining, cancellation, child lifetime, and target-SDK behavior be tested? See [[indexes/gaps]].

## 2026-09-15: Closed hierarchy exhaustiveness in preview 5

### Typed entities

project: .NET; concept: closed class hierarchy; concept: exhaustive switch; concept: union; concept: compiler metadata.

### Claims and evidence

- Lock's preview 5 account describes closed bases limiting direct derivation to their assembly, allowing missing-case checks in switch expressions. Derived classes are not automatically closed; sealing all cases enables further impossible-conversion checks. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-andrew-lock-closed-class-hierarchies.md)
- Closed hierarchies use inheritance while unions describe permitted alternatives without that requirement. The article's language settings and temporary ClosedAttribute workaround belong to preview 5, not an established current installation recipe. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-andrew-lock-closed-class-hierarchies.md)

### Explicit relationships

Exhaustive switches depend-on compiler knowledge of permitted alternatives. This modeling account complements the later serialization limitations already recorded on this page.

### Decision and quality notes

Historical practitioner preview evidence. Generic restrictions and consuming-assembly metadata require target-SDK checks; no temporary workaround is recommended for adoption. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which domain alternatives benefit from closed hierarchies versus unions, and how do target-SDK switch, generic, derivation, and serialization checks behave? See [[indexes/gaps]].


## 2026-09-15: Device-bound session renewal

### Typed entities

concept: Device Bound Session Credentials; concept: device-bound key; concept: challenge-response; concept: cookie replay.

### Claims and evidence

- Lock describes DBSC as registering a device-bound public key and renewing short-lived cookies through proof of private-key possession. His refresh account checks signature, active session identity, and challenge before issuing another cookie. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-andrew-lock-device-bound-session-credentials.md)
- Unsupported browsers retain ordinary cookie behavior in this progressive-adoption account. The post reports implementation and ad-blocker difficulties and points toward framework support; device binding does not establish protection from every compromised-device scenario. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-andrew-lock-device-bound-session-credentials.md)

### Explicit relationships

Cookie renewal depends-on key possession and session validation. Replay resistance uses device binding; unsupported clients retain the ordinary cookie threat model.

### Decision and quality notes

Practitioner synthesis, not specification conformance or current browser coverage proof. No custom authentication implementation or security guarantee follows from ingestion. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which browser and ASP.NET Core versions support the intended DBSC flow, and how will renewal, fallback, blockers, and compromised-device limits be tested? See [[indexes/gaps]].


## 2026-09-15: Runtime performance evidence at release candidate

### Typed entities

project: .NET; library: BenchmarkDotNet; concept: JIT optimization; concept: runtime configuration; concept: representative hot path.

### Claims and evidence

- Toub's release-candidate-era survey covers JIT, runtime async, GC, startup, threading, collections, I/O, networking, JSON, diagnostics, and other library performance work. Identical-code comparisons use .NET 10 and .NET 11 Release builds; other examples compare alternatives on one runtime. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-dotnet-11-performance-improvements.md)
- The survey cautions that microbenchmarks vary with hardware, OS, runtime settings, and surrounding activity. Improvements in an affected pattern do not establish equivalent whole-application speedup. confidence: 1 source, last-confirmed 2026-09-15 (archived capture reviewed; no live refresh). [captured source](../raw/2026-09-15-rss-dotnet-11-performance-improvements.md)

### Explicit relationships

Upgrade performance conclusions depend-on representative hot paths and deployment configuration. JIT changes can affect existing code; API-level optimization uses different evidence than runtime-only comparisons.

### Decision and quality notes

Official engineering summary with reproduction-oriented examples, not a benchmark run in this pass. Release-candidate context does not establish production readiness. New source-specific claims remain provisional single-source evidence; repeated citations and derived summaries add no independent corroboration. Open question: Which HoneyDrunk hot paths and runtime configurations should compare .NET 10 and 11, and what application-level measurements and compatibility checks qualify an upgrade? See [[indexes/gaps]].

## 2026-09-18: Browser compute and worker lifetime

### Typed entities

project: Blazor; project: .NET 11; concept: Web Worker; concept: runtime isolation; concept: serialization boundary.

### Claims and evidence

- Lock describes a .NET 11 preview 3 worker project, JSExport methods, and asynchronous WebWorkerClient invocation to move CPU-intensive work off the browser UI thread. Merely awaiting a CPU-bound method does not relocate its computation. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-andrew-lock-blazor-web-workers.md)
- Each worker initializes an isolated .NET runtime; reuse can amortize startup while ownership, disposal, and complex-result serialization remain explicit concerns in the example. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-andrew-lock-blazor-web-workers.md)

### Explicit relationships

Responsive browser computation uses worker isolation; useful speedup depends-on startup, memory, serialization, and workload cost.

### Decision and quality notes

May preview evidence. The newly clipped article does not supersede the later RC1 coverage above or establish current template/package behavior. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details. Open question: Which Blazor workloads justify a reused worker, and what target-SDK tests measure startup, memory, serialization, disposal, and UI responsiveness? See [[indexes/gaps]].

## 2026-09-18: Union modeling in historical preview evidence

### Typed entities

project: C#; project: .NET 11; concept: union type; concept: exhaustiveness; concept: nullable alternative.

### Claims and evidence

- Lock describes preview 4 unions as a fixed choice among potentially unrelated types, with switch-expression exhaustiveness warnings and explicit null handling for nullable cases. The article discusses generated wrappers and UnionAttribute/IUnion conventions. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-andrew-lock-csharp-union-types.md)
- The captured installation and helper-type guidance is specific to the May preview. Its modeling distinction between explicit alternatives and informally interpreted object results does not establish current SDK or IDE support. confidence: 1 source, last-confirmed 2026-09-18 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-16-rss-andrew-lock-csharp-union-types.md)

### Explicit relationships

Union modeling uses enumerated outcomes; API adoption depends-on representation and serialization checks. The existing closed-hierarchy comparison remains the canonical related guidance.

### Decision and quality notes

Practitioner preview summary. Preserve newer RC1 and serialization qualifications; no contradictory release claim or new independent implementation verification. Reuse the 2026-09-15 closed-hierarchy/union validation question in [[indexes/gaps]]. Source-specific claims remain provisional single-source evidence; related sources and derived summaries are not independent confirmation of these details.


## 2026-09-19: Contextual options and rename-sensitive configuration

### Typed entities

person: Andrew Lock; library: Microsoft.Extensions.Options.Contextual; concept: contextual options; concept: generated context receiver.

### Claims and evidence

- Lock’s April example supplies caller context to an asynchronous options provider, using an OptionsContext partial type, IOptionsContextReceiver, and IContextualOptions. It contrasts arbitrary context with a fixed collection of named configurations. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-dotnet-contextual-options-tradeoffs.md)
- The example’s receiver depends on property-name strings, leaving rename-related coupling. The cited package is 10.4.0-preview.1.26160.2; its experimental API usage, including generated code, required explicit EXTEXP0018 suppression at publication. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-18-rss-dotnet-contextual-options-tradeoffs.md)

### Explicit relationships

Contextual configuration uses generated context and a receiver; adoption depends-on rename behavior and target-package maturity.

### Decision and quality notes

Historical April practitioner evidence, newly clipped in September. It does not establish present package maturity or replace newer runtime release evidence. Indirection is a design tradeoff rather than proof of reduced coupling. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which configuration cases need arbitrary caller context rather than named options, and what rename, asynchronous-loading, generated-code, and target-package tests would qualify contextual options? See [[indexes/gaps]].


## 2026-09-19: Constant byte spans require target-specific IL verification

### Typed entities

person: Andrew Lock; library: System.Memory; concept: `ReadOnlySpan<byte>`; concept: constant assembly data; concept: emitted IL.

### Claims and evidence

- Lock shows a compiler optimization where `ReadOnlySpan<byte>` points into constant assembly data without array allocation/copying, including a .NET Framework example using System.Memory. The walkthrough verifies address/length construction in emitted IL and relates UTF-8 literals to the mechanism. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-dotnet-readonlyspan-constant-data.md)
- The demonstrated portable case depends on immutable access, constant elements, and byte-sized primitives. Changing element types or using nonconstant values can introduce allocations; array-like source syntax alone does not establish allocation behavior. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-dotnet-readonlyspan-constant-data.md)

### Explicit relationships

Allocation avoidance depends-on compiler lowering and target build; constant spans use existing assembly data.

### Decision and quality notes

April technical reference, not a new runtime release. Inspect the actual compiled target and measure protocol-table or parsing workloads before claiming savings. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which fixed byte tables qualify for constant-span lowering, and what emitted-IL and allocation measurements verify every HoneyDrunk target/compiler configuration? See [[indexes/gaps]].


## 2026-09-19: Fetch Metadata distinguishes browser request context

### Typed entities

person: Andrew Lock; concept: Sec-Fetch-Site; concept: Sec-Fetch-Dest; concept: Sec-Fetch-Mode; concept: Sec-Fetch-User; concept: CSRF.

### Claims and evidence

- Lock explains site relationships, resource destinations, navigation/CORS modes, and user activation through Fetch Metadata headers. Same-site is broader than same-origin, so subdomain and port treatment matters when defining a policy. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-fetch-metadata-request-boundaries.md)
- The article distinguishes sending cross-origin requests from script access to responses: a no-CORS request can reach a server despite an opaque response. CORS alone is not complete CSRF protection. confidence: 1 source, last-confirmed 2026-09-19 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-19-rss-fetch-metadata-request-boundaries.md)

### Explicit relationships

Browser request policy uses context headers; safe rejection rules depend-on legitimate navigation, embedded resources, and integrations. This grounds the earlier ASP.NET Core preview discussion.

### Decision and quality notes

Practitioner background, not a complete production middleware configuration or a basis to remove antiforgery tokens. Related Lock articles are not independent verification of released framework behavior. Source-specific claims remain provisional single-source evidence; related articles and derived summaries add no independent support. Open question: Which same-site subdomains, ports, user navigations, embedded resources, and cross-site integrations must remain valid under HoneyDrunk browser-facing request policies? See [[indexes/gaps]].


## 2026-09-22: MAUI Preview 6 removes the earlier Mono fallback

### Typed entities

person: David Ortinau; project: .NET MAUI; project: CoreCLR; project: Mono; concept: Preview 6 migration; concept: device validation.

### Claims and evidence

- Microsoft's July 14 Preview 6 announcement says the former Mono-selection build property is removed for the MAUI transition on Android, iOS, and Mac Catalyst. Blazor WebAssembly remains on Mono; this is not a universal removal of Mono. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-web-dotnet-maui-coreclr-migration-validation.md)
- The article reports iOS/Mac Catalyst improvements and Android startup/package size within ten percent of Mono, while requiring application measurement. Its checklist covers Release builds, cold/warm startup on real devices against .NET 10, package size, platform integrations, reflection/dynamic-code libraries, debugging, and Hot Reload. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-20-web-dotnet-maui-coreclr-migration-validation.md)

### Explicit relationships

The July Preview 6 milestone supersedes the May fallback guidance for the described MAUI targets. Migration readiness depends-on actual artifacts, devices, libraries, and developer tooling.

### Decision and quality notes

Official historical preview evidence is newer than the May Preview 4 fallback account. Prefer its narrower updated behavior for that milestone; no current runtime or universal performance guarantee is asserted. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which MAUI applications still assume a Mono fallback, and what Release-artifact, device startup/size, reflection, platform integration, debugging, and Hot Reload results qualify a CoreCLR upgrade? See [[indexes/gaps]].


## 2026-09-22: ASP.NET device-bound sessions extend an existing cookie scheme

### Typed entities

person: Andrew Lock; library: Microsoft.AspNetCore.Authentication.DeviceBoundSessions; concept: application cookie scheme; concept: signed refresh challenge; concept: authentication forwarding.

### Claims and evidence

- Lock describes an experimental .NET 11 package layering short-lived device-bound session cookies and refresh over existing cookie authentication. Browser public-key registration and signed refresh challenges reduce the usefulness of copied credentials on another device. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-aspnet-experimental-device-bound-sessions.md)
- The walkthrough targets the actual ASP.NET Core Identity application scheme, constructs AuthenticationBuilder where necessary, and requires HTTPS. The article says the package remains experimental even when .NET 11 reaches general availability. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-aspnet-experimental-device-bound-sessions.md)

### Explicit relationships

Session refresh depends-on proof of key possession; integration uses registration/refresh handlers, derived schemes, and policy forwarding. This extends the earlier DBSC protocol explanation.

### Decision and quality notes

Practitioner walkthrough from the same author as earlier DBSC material; not independent proof of browser coverage or security guarantees. Validate normal sign-in, sign-out, renewal, and fallback. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: Which actual Identity application scheme and supported browser flows qualify the experimental DBSC package, including HTTPS, sign-out, refresh, fallback, and diagnostic visibility? See [[indexes/gaps]].


## 2026-09-22: Triggered memory dumps are bounded sensitive diagnostics

### Typed entities

person: Aaron Powell; project: .NET; concept: thread-pool probe; concept: MiniDumpWriteDump; concept: createdump; concept: diagnostic retention.

### Claims and evidence

- Powell demonstrates a dedicated thread measuring the delay of scheduled thread-pool work as a trigger for suspected saturation. The probe supplies diagnostic evidence rather than establishing the underlying cause of an unresponsive application. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-dotnet-triggered-memory-dump-diagnostics.md)
- The example uses MiniDumpWriteDump on Windows and createdump on Linux, subject to platform permissions and tracing restrictions. Repeated captures are limited because full dumps consume substantial storage and can contain credentials or sensitive process data. confidence: 1 source, last-confirmed 2026-09-22 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-22-rss-dotnet-triggered-memory-dump-diagnostics.md)

### Explicit relationships

Hang investigation uses delayed probes and captured process state; safe collection depends-on permissions, capture bounds, storage budgets, and access control.

### Decision and quality notes

Vendor sample, not a production-ready detector or predictable dump-size estimate. Keep dumps outside public Lore; validate trigger accuracy and deliberately scoped tracing access. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent support. Open question: What trigger accuracy, capture frequency, storage limits, access controls, retention, and platform tracing permissions would make automated memory dumps useful without exposing sensitive process data? See [[indexes/gaps]].


## 2026-09-26: MeterListener consumers must distinguish increments from observed totals

### Typed entities

person: Andrew Lock; library: System.Diagnostics.Metrics; concept: MeterListener; concept: observable counter; concept: histogram aggregation.

### Claims and evidence

- Lock's February example selects instruments, enables measurements, and registers MeterListener callbacks for supported numeric types. Synchronous counters supply increments; observable counters supply current totals when RecordObservableInstruments is invoked, so the consumer must not aggregate them identically. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-dotnet-meterlistener-observable-metric-semantics.md)
- Tags distinguish series, and concurrent callbacks require atomic updates or synchronization. Histogram aggregation requires an explicit policy; locking can create contention. Passing state avoids closures and repeated lookups in the demonstration. confidence: 1 source, last-confirmed 2026-09-26 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-24-rss-dotnet-meterlistener-observable-metric-semantics.md)

### Explicit relationships

Correct in-process aggregation depends-on instrument semantics, series tags, and callback concurrency. See [[opentelemetry-genai-observability-and-ecosystem]] for production telemetry context.

### Decision and quality notes

Evergreen February practitioner example, not a framework release or executed test. Use established telemetry libraries for production aggregation; use the distinctions to verify custom consumers. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Do HoneyDrunk custom metric consumers test counter deltas versus observable totals, tag-separated series, concurrent callbacks, and histogram aggregation without double-counting? See [[indexes/gaps]].


## 2026-09-27: NativeAOT profiler prototypes retain native interface obligations

### Typed entities

person: Andrew Lock; library: Silhouette; project: NativeAOT; project: CoreCLR; concept: profiling callback; concept: native error handling.

### Claims and evidence

- Andrew Lock demonstrates a C# CLR profiler compiled to a native library with NativeAOT. Silhouette supplies callback base classes and generated entry-point plumbing; initialization checks available profiling-interface versions before use. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-dotnet-nativeaot-silhouette-profiler.md)
- Native error semantics and callback behavior still matter, and the sample's exception conversion is not an unquestioned production pattern. Publishing the target separately avoids profiling the SDK through `dotnet run`; activation uses a profiler identifier and native-library path with distinct .NET Framework and CoreCLR variable families. confidence: 1 source, last-confirmed 2026-09-27 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-27-rss-dotnet-nativeaot-silhouette-profiler.md)

### Explicit relationships

Silhouette uses NativeAOT for native profiler entry points; safe profiling depends-on interface-version checks and native callback semantics. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

December 16, 2025 backfill, not a new release or production-readiness claim. Useful for focused diagnostic prototypes; no callback or runtime compatibility was tested locally. Source-specific claims remain provisional single-source evidence; related articles and derived queries add no independent confirmation of these details. Open question: Which target runtime, profiling-interface versions, callback/error paths, activation settings, and separately published applications would validate a HoneyDrunk Silhouette diagnostic prototype? See [[indexes/gaps]].


## 2026-09-28: Enum generator options and span APIs require target-specific checks

### Typed entities

person: Andrew Lock; library: NetEscapades.EnumGenerators; library: System.Memory; concept: enum parsing policy; concept: numeric fallback allocation.

### Claims and evidence

- Lock describes value-type options consolidating enum parsing and serialization settings, including numeric-string rejection, comparison behavior, and invariant casing for known enum values without a separate string transformation. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-dotnet-enum-generation-options-and-spans.md)
- For older targets, a System.Memory reference and MSBuild opt-in expose span overloads. Numeric fallback can still convert the span to a string when the platform lacks a suitable parsing overload, so a span API alone does not establish allocation-free parsing. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-dotnet-enum-generation-options-and-spans.md)

### Explicit relationships

Enum input acceptance uses explicit options; older-target span support depends-on references and build configuration. See [[dotnet-dependency-security-and-nuget]] for the separate package dependency contract.

### Decision and quality notes

January 2 backfill describing prerelease behavior. Package-reference detection was experimental and the closing version reference differs from the walkthrough. Flagged for version verification; do not silently choose one version or apply the examples to a deployed package. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Which deployed EnumGenerators version, target frameworks, numeric-input policy, and fallback allocation measurements qualify HoneyDrunk enum parsing and serialization? See [[indexes/gaps]].


## 2026-09-28: Generated metrics wrappers need API and allocation review

### Typed entities

person: Andrew Lock; library: Microsoft.Extensions.Telemetry.Abstractions; concept: generated metrics wrapper; concept: typed tags; concept: per-meter cache.

### Claims and evidence

- Lock examines Microsoft.Extensions.Telemetry.Abstractions 10.2.0 generated instrument factories, per-meter caching, tag construction, and call sites. In the demonstrated attributes, descriptions are unavailable and units require an experimental API opt-in. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-dotnet-metrics-source-generator-tradeoffs.md)
- Typed tag objects can expose argument mistakes, but the examined string/enum restrictions introduce conversion work. The generated approach changes the helper API while retaining underlying work; the author prefers manual helpers for this example without establishing a universal performance result. confidence: 1 source, last-confirmed 2026-09-28 (archived attributed summary reviewed; no live refresh). [captured source](../raw/2026-09-28-rss-dotnet-metrics-source-generator-tradeoffs.md)

### Explicit relationships

Metrics wrapper selection depends-on generated output, API coverage, and measured call-path cost. See [[opentelemetry-genai-observability-and-ecosystem]] for configuration versus measurement abstraction boundaries.

### Decision and quality notes

February 3 backfill with version-specific observations. No contemporary package refresh or controlled HoneyDrunk benchmark was performed. This is compatible with the existing distinction between SDK configuration and per-measurement wrappers. Source-specific claims remain provisional single-source evidence; related accounts and derived queries add no independent confirmation. Open question: Do generated and manual HoneyDrunk metric helpers preserve descriptions, units, tag fidelity, and acceptable allocations under representative workloads and pinned package versions? See [[indexes/gaps]].


## 2026-09-30: Creating standard and "observable" instruments: System.Diagnostics.Metrics APIs - Part 3

### Typed entities

person: Andrew Lock; library: System.Diagnostics.Metrics; concept: observable counter; concept: measurement tags.

### Claims and evidence

The [captured source](../raw/2026-09-30-rss-dotnet-observable-instrument-value-contracts.md) records the following attributed summary:

The article explains seven System.Diagnostics.Metrics instrument types with examples from .NET and ASP.NET Core. Ordinary counters report increments; observable counters return the cumulative total when a consumer polls. Ordinary up/down counters emit signed deltas, while their observable counterparts return the current value. Request-start and request-end measurements need matching tags so active-request series reconcile.

### Capture interpretation for HoneyDrunk

For HoneyDrunk telemetry, choose instruments based on whether the measurement is an event, total, current state, or distribution, then verify what the consumer observes. Treating observed totals as increments can produce misleading aggregation.

confidence: 1 source, last-confirmed 2026-09-30 (archived attributed summary reviewed; no live refresh).

### Explicit relationships

Instrument selection depends-on event versus cumulative/current values; active-request reconciliation uses matching tags. See [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Single authored source; source observations and capture recommendations remain provisional. No HoneyDrunk implementation or independently verified outcome is established. Older publication dates remain as recorded in the capture; the confirmation date means archival review. Related reports and derived queries add no independent support. Open question: Do HoneyDrunk metric consumers distinguish increments, cumulative totals, current state, and matching active-request tag sets? See [[indexes/gaps]].


## 2026-10-10: MSTest UI hosting tests the real dispatcher and packaging model

### Typed entities

library: MSTest.Sdk; library: Microsoft.Testing.Platform; project: UWP; project: WinUI 3; concept: UI dispatcher; concept: package identity; concept: AppContainer.

### Claims and evidence

Microsoft describes MSTest 4.5/MTP 2.5 UI tests running setup, test, and cleanup on the real app dispatcher; an STA thread alone does not create it. Unpackaged WinUI starts directly, while packaged/UWP hosts use a full-trust sidecar and AUMID activation. AppContainer pipe access targets the exact package SID. The host must propagate test failure to its exit code, and package identity is distinct from trust level. UWP still needs the desktop MSBuild/UWP build toolchain. confidence: 1 source, last-confirmed 2026-10-10 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-08-rss-uwp-and-winui-3-apps-ui-testing-with-mstest.md)

### Explicit relationships

UI tests depend-on the app dispatcher; packaged testing uses activation and machine policy. See [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Official hosting guidance and examples, not a passing HoneyDrunk CI lane. Test actual agent image, package model, runtime dependencies, non-elevated context where required, and a deliberately failing test exit code. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which exact Windows app/package model, clean-agent dependencies, dispatcher lifecycle, package-SID permissions, and failing-test exit checks qualify HoneyDrunk UI CI? See [[indexes/gaps]].


## 2026-10-12: Enumeration optimization depends on runtime and collection shape

### Typed entities

person: Andrew Lock; project: .NET; library: Reflection.Emit; concept: struct enumerator boxing; concept: DynamicMethod; concept: deabstraction.

### Claims and evidence

- Lock shows boxed struct enumerators when a List is traversed through IEnumerable on older tested runtimes. A generated DynamicMethod can call a concrete enumerator when its type cannot be referenced directly, but gains vary: the reported .NET 9 List case removes allocation while increasing execution time, whereas the custom linked-list case improves both. The tested .NET 10 cases already avoid those allocations and outperform the generated method. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-making-foreach-on-an-ienumerable-allocation-free-using-reflection-and-.md)

### Explicit relationships

Enumeration cost depends-on static type, concrete collection, and runtime optimization; dynamic enumeration uses emitted IL and explicit disposal.

### Decision and quality notes

January practitioner microbenchmarks, not fresh runtime validation or a universal allocation-free guarantee. Do not copy the illustrative IL helper into production without method-shape, fallback, disposal, and dynamic-code compatibility checks. Measure actual hot paths before accepting reflection complexity. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk hot paths still allocate on the pinned runtime, and do concrete-type alternatives, emitted-code compatibility, disposal/fallback tests, and end-to-end timing justify optimization? See [[indexes/gaps]].


## 2026-10-12: NativeAOT substitutions trade reachable features for binary size

### Typed entities

person: Andrew Lock; project: dd-dotnet; library: ClrMD; project: Sizoscope; file: ILLink.Substitutions.xml; concept: dead-code elimination.

### Claims and evidence

- Lock reports that a ClrMD upgrade retained an authentication dependency chain through a runtime-tested SymbolServer property. For dd-dotnet's stated unused path, replacing that property with false through a linker substitution enabled further elimination. In the reported NativeAOT setup, an explicit compiler substitution argument was needed rather than embedding the XML alone. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-stripping-extra-dependencies-in-net-nativeaot-apps-using-linker-substi.md)
- The case reports 22-25% smaller binaries relative to the upgraded pre-substitution builds. The final-versus-original comparison also changes .NET 8 to .NET 10, so its 14-16% overall reduction cannot be attributed to the substitution alone. confidence: 1 source, last-confirmed 2026-10-12 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-12-rss-stripping-extra-dependencies-in-net-nativeaot-apps-using-linker-substi.md)

### Explicit relationships

NativeAOT trimming depends-on reachable code; linker substitution changes behavior to enable elimination. Binary analysis uses size diagnostics and dependency evidence.

### Decision and quality notes

Single implementation report with platform/version-specific numbers. A substitution is safe only while the removed path remains outside the supported contract; upgrades can invalidate member matching or assumptions. No HoneyDrunk authentication path or dependency changed. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which HoneyDrunk NativeAOT binaries have measured dependency growth, and what pinned-member, substitution-effectiveness, supported-auth-path, and platform regression checks justify removing a path? See [[indexes/gaps]].


## 2026-10-16: .NET 11 RC2 advances the captured release stage

superseded-by: [October out-of-band release-stage evidence](#2026-10-27-october-out-of-band-servicing-advances-patch-levels-and-the-net-11-release-stage); timestamp: 2026-10-27T10:10:17-04:00; reason: The October 25 official announcement advances RC2 to RC3 for the listed security fixes. The RC2 observation remains dated history; RC3 is not GA.

### Typed entities

project: .NET 11 RC2; library: NuGet; library: .NET MAUI; concept: go-live support; concept: file locking.

### Claims and evidence

- Microsoft announced RC2 on October 13 with a go-live support license and Visual Studio 2026 Insiders / VS Code C# Dev Kit support. This advances the release stage beyond the page's May preview summary and September RC1 snapshot; it does not establish general availability. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-announcing-net-11-release-candidate-2.md)
- The announcement lists incremental CBOR reading, experimental composite ML-KEM/HPKE APIs, configurable initial HTTP/2 concurrency, and CLI configuration of minimum package publication age. It also flags iOS/tvOS file locking disabled by default and QuickGrid virtualization APIs leaving experimental status. Linked detailed release notes were not part of this capture. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-13-rss-announcing-net-11-release-candidate-2.md)

### Explicit relationships

RC2 supersedes the earlier release-stage snapshot; upgrade acceptance depends-on target-runtime compatibility and rollback evidence. NuGet publication-age controls relate to [[dotnet-dependency-security-and-nuget]].

### Decision and quality notes

Official announcement, not a tested upgrade. Feature names are scouting leads; no API signatures, cryptographic fitness, or production compatibility are inferred. Earlier preview/RC1 behavior remains dated history. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned SDK/package/device tests cover RC2 file-locking changes, package-age policy, mobile behavior, and rollback before a HoneyDrunk upgrade? See [[indexes/gaps]].


## 2026-10-16: dotnetup preview manages local toolchains separately from deployed runtimes

### Typed entities

project: dotnetup; project: .NET SDK; file: global.json; concept: release channel; concept: self-contained application.

### Claims and evidence

- Microsoft introduces dotnetup in preview as a user-local, non-administrator toolchain manager. Initialization changes shell setup and installs an SDK; project requirements can be derived from global.json. A major-version channel and a latest channel have different upgrade scope, while exact versions remain pinning choices. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-introducing-dotnetup-a-toolchain-manager-for-net.md)
- Updating the local toolchain does not patch self-contained deployed applications; those require republishing. Windows administrator installers and further CI integration are described as future work rather than delivered preview features. confidence: 1 source, last-confirmed 2026-10-16 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-16-rss-introducing-dotnetup-a-toolchain-manager-for-net.md)

### Explicit relationships

Toolchain selection uses project requirements and explicit channels; deployed runtime security depends-on application packaging and republishing. See [[dotnet-dependency-security-and-nuget]].

### Decision and quality notes

Official preview introduction, not a validated replacement for existing installers or CI setup. No installer commands ran and no shell profile changed. Cleanup behavior, channel policy, and rollback need local tests. Source-specific claims remain provisional; derived queries add no independent support. Open question: Which pinned dotnetup preview tests cover global.json selection, channel boundaries, cleanup, existing SDK coexistence, and self-contained republishing? See [[indexes/gaps]].


## 2026-10-17: Aspire Native AOT ships a matched dashboard runtime and asset set

### Typed entities

project: Aspire; library: Blazor; library: Fluent UI; library: Dapper.AOT; concept: Native AOT; concept: generated serialization metadata; concept: trimming.

### Claims and evidence

- Microsoft describes Aspire 13.6 packaging an OS/architecture-specific Native AOT dashboard targeting .NET 11 with matched browser assets and framework code. The executable needs no separately installed .NET runtime, while the CLI still ensures a runtime for other Aspire functionality and older AppHosts retain the managed dashboard path. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-web-bringing-native-aot-to-the-aspire-dashboard.md)
- The work combines experimental Blazor hooks, Fluent UI updates, Dapper.AOT, generated JSON resolver registration, and preserved reflection dependencies. The article explicitly says this does not make Native AOT generally supported for Blazor Web Apps; suppressing warnings does not preserve missing metadata. Its startup and size improvements are vendor measurements. confidence: 1 source, last-confirmed 2026-10-17 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-17-web-bringing-native-aot-to-the-aspire-dashboard.md)

### Explicit relationships

AOT correctness depends-on generated code, registered metadata, and preserved reflection paths; dashboard distribution uses matched native binaries and assets. See [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

Implementation account without local publish or authentication tests. Dashboard success is not general Blazor AOT support, and a runtime-independent executable is not a runtime-free CLI installation. Keep target-platform, authentication, persistence, and UI-path acceptance separate. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which HoneyDrunk AOT candidate has target-platform, serialization, reflection, authentication, UI, and persistence evidence without relying on suppressed warnings? See [[indexes/gaps]].


## 2026-10-23: MAUI scene migration requires lifecycle and integration checks

### Typed entities

project: .NET MAUI; project: Xcode 27; library: MauiUISceneDelegate; concept: scene manifest; concept: cold-start link; decision: platform support policy.

### Claims and evidence

- The October 19 Microsoft capture attributes the scene-lifecycle requirement to apps built with Xcode 27, rather than an OS update alone. Existing project files are not retrofitted by package/workload updates. The described migration reconciles a scene delegate and matching manifest for every shipping iOS/Mac Catalyst configuration, while preserving the application delegate and custom window behavior. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-get-your-net-maui-app-ready-for-xcode-27.md)
- The article requires matching Apple workloads and Xcode and identifies MAUI 10.0.110 as including relevant scene-side App Actions and WebAuthenticator handling. It separates scene adoption from newer SDK minimum OS targets. Custom URL/user-activity routing, notification cold starts, window readiness, and exactly-once App Actions completion need behavioral tests; a successful build alone is insufficient. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-get-your-net-maui-app-ready-for-xcode-27.md)
- The described MAUI CLI migration skill is experimental guidance downloaded from a public catalog. Installing guidance alone does not migrate an app. Debug/Release launch, authentication, warm/cold links, pause/resume, shortcuts, and Mac Catalyst remain separate verification obligations. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-21-rss-get-your-net-maui-app-ready-for-xcode-27.md)

### Explicit relationships

Scene lifecycle uses registered delegates and matching manifests; migration acceptance depends-on compatible toolchains and preserved callback behavior. See [[ai-assisted-software-practice]].

### Decision and quality notes

Archived vendor migration guidance, not live Apple support verification. Exact versions and support floors need a current primary-source check before implementation. Existing runner-image GA evidence does not prove application compatibility. No project, SDK, skill, or deployment target was changed. Source-specific claims remain provisional single-source evidence; repeated reports and query outputs add no independent support. Open question: Which MAUI targets and shipping plist configurations prove scene registration, supported OS policy, window readiness, authentication, warm/cold links, notification routing, and App Actions on matching Debug/Release toolchains? See [[indexes/gaps]].


## 2026-10-23: CBOR serialization still needs an application data contract

### Typed entities

library: System.Formats.Cbor; library: CborReader; library: CborWriter; concept: binary serialization; concept: conformance mode; concept: unknown field.

### Claims and evidence

- Lock introduces CBOR as a binary format with native byte strings, typed values, and definite or indefinite-length containers. Potential savings depend on data shape; the example contrasts binary values with JSON base64 overhead rather than demonstrating every payload becomes smaller. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-an-introduction-to-compact-binary-object-representation-cbor-in-net.md)
- The described .NET APIs read/write primitives and containers rather than automatically mapping arbitrary application objects. Conformance modes affect ordering and validation; PeekState inspects the next value and ReadEncodedValue can consume an unknown value. The example DBSC challenge serializes multiple top-level values before separate Data Protection encryption. confidence: 1 source, last-confirmed 2026-10-23 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-23-rss-an-introduction-to-compact-binary-object-representation-cbor-in-net.md)

### Explicit relationships

CBOR uses typed binary values; secure decoding depends-on size/depth limits, schema expectations, and conformance policy. See [[realtime-game-network-protocol-design]] and [[csharp-memory-safety-and-unsafe-code]].

### Decision and quality notes

Secondary introduction, not a verified package history, API-availability matrix, or benchmark. The title uses Compact while the body also names the standard Concise Binary Object Representation; use CBOR without inventing a new format. The decoder assumes known shapes and finite counts and is not a general indefinite-container parser. Serialization alone does not provide authenticity or confidentiality. No package was installed or sample compiled. Source-specific claims remain provisional; repeated summaries add no independent support. Open question: Which CBOR use case proves payload savings, unknown-field behavior, indefinite-container handling, resource limits, and authentication boundaries with the pinned .NET package? See [[indexes/gaps]].


## 2026-10-25: Generated validation metadata is a behavior boundary in Minimal APIs and Blazor

### Typed entities

library: Microsoft.Extensions.Validation; library: DataAnnotationsValidator; concept: source-generated metadata; concept: assembly discovery; concept: asynchronous validation; concept: localized error; file: Program.cs.

### Claims and evidence

- The captured ASP.NET Core 11.0 documentation uses AddValidation and generated metadata for Minimal APIs and Blazor, excluding MVC/Razor Pages from this pipeline. Missing service registration or undiscovered types means no automatic Minimal API validation; Blazor falls back to top-level DataAnnotations without nested/collection validation or generated localization. Missing metadata can be silent despite analyzers catching some configurations. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-validation-in-asp-net-core.md)
- Blazor graph roots use ValidatableType in regular C# files, with reachable types discovered automatically. A generator cannot inspect another generator’s output, so model types inside Razor components are unsupported. Separate model assemblies need their own validation registration/generator invocation, called from the host; host-only registration does not generate referenced-assembly metadata. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-validation-in-asp-net-core.md)
- The guide orders property validation before type-level and object validation, skipping later stages after earlier errors. Async rules can run concurrently without ordered completion; async invocation calls only the async implementation. Minimal APIs use that path, and Blazor field validation and EditForm submission use the asynchronous path in the described .NET 11 behavior. Localization requires a localizer factory and selected CurrentUICulture; registration alone does not choose culture. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-validation-in-asp-net-core.md)
- The snapshot says ValidatableType/SkipValidation attributes are experimental for .NET 10 with embedded-attribute workarounds in qualifying Web/Razor projects, but no longer experimental in .NET 11. Nullable Minimal API value-type validation is described as a limitation before .NET 11. These version-specific statements do not establish support in an older pinned project. confidence: 1 source, last-confirmed 2026-10-25 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-25-web-validation-in-asp-net-core.md)

### Explicit relationships

Automatic validation depends-on registration, discovery, assembly boundaries, and framework/version. Localized messages depend-on generated metadata plus resource and culture configuration. See [[api-testing-and-verification]].

### Decision and quality notes

Official 11.0-view snapshot with duplicated fallback tables and several links pointing to the 10.0 view; publication date is unknown. Duplicate passages are one source. Async support, nested graph coverage, member-path errors, cross-assembly discovery, and culture behavior need pinned-version tests before implementation. No package, framework version, warning suppression, or application code was changed. Source-specific claims remain provisional; repeated reports and query outputs add no independent support. Open question: Which pinned Minimal API/Blazor tests verify invalid-handler exclusion, nested/cross-assembly discovery, silent-metadata failures, async cancellation/order, member paths, and localized fallback behavior? See [[indexes/gaps]].


## 2026-10-27: October out-of-band servicing advances patch levels and the .NET 11 release stage

### Typed entities

project: .NET 8; project: .NET 9; project: .NET 10; project: .NET 11 RC3; concept: Brotli decompression; concept: Linux tarball ownership; decision: packaging-specific remediation.

### Claims and evidence

- Microsoft lists .NET 8.0.33, 9.0.22, 10.0.14, and .NET 11 RC3 for the October 25 out-of-band release. The announcement says the October 13 release incompletely addressed CVE-2026-70197 and CVE-2026-102870, with fixes supplied in this update. RC3 advances the captured release stage without establishing general availability. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-net-october-2026-out-of-band-security-updates.md)
- The post identifies Brotli memory-corruption exposure through request decompression, automatic HttpClient response decompression, and Brotli APIs; the two middleware/client decompression options are not enabled by default. It states .NET Framework is unaffected. Linux tarball ownership exposure differs: source-build artifacts on .NET 10/11, also ASP.NET Core runtime tarballs on .NET 8/9. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-net-october-2026-out-of-band-security-updates.md)
- Framework-dependent deployments need the updated targeted runtime and restart. Self-contained applications need rebuild/republish; containers need rebuilt redeployment; source-build and affected tarball consumers need refreshed artifacts. A host runtime listing alone does not verify bundled deployments. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-rss-net-october-2026-out-of-band-security-updates.md)

superseded-by: [2026-11-11-net-11-release-supersedes-rc-status-while-feature-previews-remain](#2026-11-11-net-11-release-supersedes-rc-status-while-feature-previews-remain); timestamp: 2026-11-11T08:39:34-05:00; reason: The final .NET 11 release replaces RC3 as the captured release stage; November servicing versions are recorded in the dependency-security page. Earlier fix-specific evidence is preserved.

### Explicit relationships

OOB servicing supersedes earlier captured patch levels and RC2 for these fixes. Remediation depends-on deployment packaging and loaded runtime. See [[dotnet-dependency-security-and-nuget]].

### Decision and quality notes

Official dated release announcement. Advisory links were not live-refreshed and no HoneyDrunk runtime inventory or upgrade was performed. Reported versions are captured release evidence, not an evergreen latest-version recommendation. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which framework-dependent, self-contained, container, source-build, and tarball deployments verify the OOB fixes with loaded-runtime and regression evidence? See [[indexes/gaps]].


## 2026-10-27: ASP.NET rate limiting needs bounded partitions and complete middleware wiring

### Typed entities

library: Microsoft.AspNetCore.RateLimiting; library: System.Threading.RateLimiting; concept: partition key; concept: chained lease; file: Program.cs; decision: explicit rejection behavior.

### Claims and evidence

- The 11.0-view documentation distinguishes fixed/sliding windows, token buckets, and concurrent-request limits. Global policies and explicitly attached named policies have different scope. Endpoint policies require routing before UseRateLimiter. HoneyDrunk inference: identity-based partitions also need authentication-order tests. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-rate-limiting-middleware-in-asp-net-core.md)
- Each distinct partition key caches limiter state, so unbounded attacker-controlled headers or keys can exhaust resources. DisableRateLimiting can bypass global and named limits. Status-code re-execution must be ordered so the re-executed endpoint is evaluated; test bypass and error paths as well as normal endpoints. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-rate-limiting-middleware-in-asp-net-core.md)
- A chained request must acquire all leases. Disposal releases concurrency permits but does not refund time-based permits already consumed before a later rejection. Direct per-partition token-bucket construction creates separate timers, unlike shared-timer helpers. Explicit 429 handling and available RetryAfter metadata avoid assumptions about rejection behavior. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-26-web-rate-limiting-middleware-in-asp-net-core.md)

### Explicit relationships

Fair load shedding depends-on authenticated bounded partitions, scope, ordering, and measured queue behavior. Rate limiting does not replace upstream DDoS defenses. See [[distributed-systems-patterns]].

### Decision and quality notes

Official versioned documentation. The named-chain snippet omits UseRateLimiter and app execution, so it is incomplete standalone code. RetryAfter is not provided by every limiter; request-ID, IP, Host, User-Agent, or API-key examples are not trusted identity policy. No code or load test was run. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned rate-limit tests prove bounded partitions, authenticated identity, middleware/re-execution ordering, disable attributes, chain permit accounting, queues, and explicit rejection semantics? See [[indexes/gaps]].


## 2026-10-27: HTTP resilience defaults must match operation safety and observability compatibility

### Typed entities

library: Microsoft.Extensions.Http.Resilience; library: Polly; library: HttpClient; library: Grpc.Net.ClientFactory; library: Application Insights; concept: retry-safe operation; concept: hedging.

### Claims and evidence

- Microsoft recommends one composed resilience handler rather than stacked handlers. The standard outer-to-inner pipeline is concurrency limiting, total timeout, retry, circuit breaker, and attempt timeout; documented defaults include three retries with exponential jitter, a 30-second total timeout, and a 10-second attempt timeout. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-build-resilient-http-apps-key-development-patterns.md)
- Standard retries apply to all HTTP methods by default, so writes can repeat after uncertain outcomes. DisableFor and DisableForUnsafeHttpMethods are explicit controls, while safe retries still need operation-specific idempotency. Hedging adds parallel attempts and per-endpoint controls, which can multiply effects and dependency load. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-build-resilient-http-apps-key-development-patterns.md)
- The capture distinguishes Polly TimeoutRejectedException from TimeoutException, names older gRPC client-factory incompatibility through 2.63.0, and notes Application Insights telemetry loss at 2.22.0 or earlier with a particular registration order. Upgrading or documented ordering changes address those described compatibility cases. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-build-resilient-http-apps-key-development-patterns.md)

### Explicit relationships

HTTP reliability depends-on operation semantics, composed timing, bounded concurrency, and telemetry. Service discovery and hedging also depend-on endpoint identity. See [[distributed-systems-patterns]] and [[opentelemetry-genai-observability-and-ecosystem]].

### Decision and quality notes

Official documentation snapshot; defaults and compatibility ranges need pinned-package tests. The dynamic reload example mixes HttpRetryStrategyOptions retrieval with HttpStandardResilienceOptions binding and nested configuration, so it is not a validated copy/paste recipe. Do not adopt its warning-suppression snippet as a fix. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned HTTP client tests prove no duplicate writes, bounded retry/hedge load, total versus attempt timeout, cancellation, dynamic option binding, gRPC compatibility, and complete telemetry? See [[indexes/gaps]].


## 2026-10-27: Service discovery resolves endpoint names without establishing transport trust

### Typed entities

library: Microsoft.Extensions.ServiceDiscovery; library: HttpClient; concept: logical service name; concept: scheme priority; concept: pass-through DNS; concept: endpoint configuration.

### Claims and evidence

- Microsoft describes host-level discovery registration plus per-client or default HttpClient integration. Configuration providers map logical names to endpoints, while the default pass-through provider returns a DnsEndPoint without performing external resolution, allowing platform DNS to complete the work. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-service-discovery-in-net.md)
- A https+http scheme preference selects HTTPS endpoints first and falls back to HTTP only if none are found. All schemes are allowed by default; explicit AllowedSchemes with AllowAllSchemes disabled can restrict selection. Preference and resolution do not alone establish authentication, certificate/host-name behavior, or acceptable downgrade policy. confidence: 1 source, last-confirmed 2026-10-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-10-27-web-service-discovery-in-net.md)

### Explicit relationships

Service routing uses configuration and platform DNS; secure transport depends-on allowed schemes, endpoint authority, and certificate validation. See [[azure-agent-automation-and-identity]].

### Decision and quality notes

Official library guide with unknown publication date. Configuration precedence, resolver refresh, metadata, TLS, and retry/hedging composition need pinned integration tests; examples with physical endpoints are not verified secure deployment recipes. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which discovery tests verify configuration precedence, refresh/failure, HTTPS-only policy, logical versus resolved host validation, platform DNS, and retry/hedging endpoint behavior? See [[indexes/gaps]].


## 2026-10-28: Blazor component licensing and framework contributions have different scopes

### Typed entities

project: Blazor; project: Infragistics; library: IgniteUI.Blazor.Lite; library: IgniteUI.Blazor.GridLite; concept: interactive render mode; concept: analyzer.

### Claims and evidence

- Microsoft announces more than 50 MIT-licensed open-source Infragistics Blazor controls as a subset of the broader commercial offering. Core controls and Grid Lite use separate packages, and Blazor Web Apps require an interactive render mode for these components. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-blazor-welcomes-open-source-contributions-from-infragistics.md)
- The announcement distinguishes analyzers already merged for .NET 11, including unnecessary StateHasChanged calls and stale authentication-state usage, from an Ignite UI setup scaffolder still under review. A published agent skill guides setup; neither it nor the announcement proves a particular app's accessibility or trimming behavior. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-rss-blazor-welcomes-open-source-contributions-from-infragistics.md)

### Explicit relationships

Ignite UI uses Blazor interactive rendering; setup depends-on package, theme, and service configuration; framework analyzers complement component libraries.

### Decision and quality notes

Official announcement dated October 27. License scope is the named open-source subset, not every Infragistics product. Merged contributions are not evidence of .NET 11 GA or a released scaffolder. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which exact component packages and licenses meet the chosen app needs, and do interactive rendering, accessibility, authentication updates, and trimmed publication pass local checks? See [[indexes/gaps]].


## 2026-10-28: HybridCache coordination and invalidation are not cluster-wide guarantees

### Typed entities

library: Microsoft.Extensions.Caching.Hybrid; library: IDistributedCache; concept: cache stampede; concept: logical tag invalidation; concept: local cache; concept: Native AOT.

### Claims and evidence

- The captured ASP.NET Core 10 reference describes primary in-process caching plus an optional out-of-process secondary cache. One HybridCache instance coordinates concurrent factory calls per key; separate instances do not share that coordination, and factory cancellation occurs when all waiting callers cancel. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-hybridcache-library-in-asp-net-core.md)
- Tag invalidation marks older values as misses without physically deleting their payloads. The wildcard invalidates all HybridCache data, not a prefix pattern. The reference explicitly says key/tag invalidation affects the current server and secondary storage but does not clear other servers' in-memory caches. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-hybridcache-library-in-asp-net-core.md)
- Keys must distinguish data and avoid unbounded raw user input. AddDistributedMemoryCache is not a shared secondary store and is skipped as redundant with the default primary cache. Instance reuse requires genuinely immutable values, while Native AOT requires compatible serialization and trimming configuration. confidence: 1 source, last-confirmed 2026-10-28 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-28-web-hybridcache-library-in-asp-net-core.md)

### Explicit relationships

HybridCache uses local memory and optional distributed storage; stampede coordination depends-on instance identity; safe reuse depends-on immutability. See [[distributed-systems-patterns]].

### Decision and quality notes

Official reference; prioritize explicit cache-scope caveats over broad performance descriptions. Tags are not deletion/erasure guarantees. Package, preview-buffer API, serializer, and AOT behavior require pinned-version checks; examples are not production tests. Source-specific claims remain provisional; derived summaries add no independent support. Open question: Which multi-instance tests establish stale-read bounds, tenant-safe keys, cancellation, payload retention after tag invalidation, serializer compatibility, and AOT behavior? See [[indexes/gaps]].


## 2026-11-01: Syncfusion toolkit licensing is separate from the commercial suite and pending setup tooling

### Typed entities

library: Syncfusion.Blazor.Toolkit; project: ASP.NET Core; concept: MIT license; concept: scaffolder; concept: render mode. file: raw/2026-10-31-rss-blazor-welcomes-open-source-contributions-from-syncfusion.md.

### Claims and evidence

- Microsoft describes the Syncfusion Toolkit for Blazor as an MIT-licensed component subset available for commercial use without a license key or Community License eligibility. The broader commercial suite is separate. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-blazor-welcomes-open-source-contributions-from-syncfusion.md)
- The account distinguishes merged framework/scaffolding fixes and end-to-end validation work from a toolkit setup scaffolder and assistant skill still under review. A setup contribution under review is not a released page generator. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-rss-blazor-welcomes-open-source-contributions-from-syncfusion.md)

### Explicit relationships

Toolkit adoption depends-on package-specific licensing, registration, theming, and render modes; framework contributions benefit applications beyond that toolkit.

### Decision and quality notes

Official collaboration announcement, distinct from the earlier Infragistics announcement. Vendor quality claims do not replace accessibility, trimming, or real-application tests. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which Syncfusion toolkit components and pinned package pass license-scope, server/client registration, rendering, accessibility, theming, and trimmed-publish checks? See [[indexes/gaps]].


## 2026-11-01: Dev Proxy exercises real HTTP resilience paths and exhausted outcomes

### Typed entities

project: Dev Proxy; library: Microsoft.Extensions.Http.Resilience; concept: RetryAfterPlugin; concept: LatencyPlugin; concept: unsafe retry. file: raw/2026-10-31-web-test-retries-and-timeouts-in-net-apps-that-use-microsoft-extensions-ht.md.

### Claims and evidence

- The Microsoft guide routes an unchanged app through Dev Proxy to observe retryable HTTP responses and delayed attempts. RetryAfterPlugin must precede GenericRandomErrorPlugin so early calls can be checked before the error plugin terminates handling. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-web-test-retries-and-timeouts-in-net-apps-that-use-microsoft-extensions-ht.md)
- Its default-handler example has three retries, a ten-second attempt timeout, and thirty-second total timeout; total timeout can prevent all planned attempts. Exhausted response-status retries return the last error response, while total timeout follows an exception path. Unsafe methods need explicit retry exclusions or demonstrated idempotency. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-10-31-web-test-retries-and-timeouts-in-net-apps-that-use-microsoft-extensions-ht.md)

### Explicit relationships

Resilience acceptance uses observable attempts and terminal handling; total timing depends-on all attempts/backoff. See [[distributed-systems-patterns]] and [[api-testing-and-verification]].

### Decision and quality notes

Official how-to, not a run against HoneyDrunk. A mocked inner handler can exercise a correctly composed pipeline; only mocks that bypass the pipeline miss it. Random 50% failures are exploratory, so deterministic sequences are preferable for repeatable assertions. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which real-pipeline tests verify proxy routing/plugin order, Retry-After, unsafe-method single execution, exhausted-response handling, cancellation, and total versus attempt timeout? See [[indexes/gaps]].


## 2026-11-01: dotnet test modes and extension arguments must match the actual test host

### Typed entities

library: Microsoft.Testing.Platform; library: Microsoft.Testing.Extensions.TrxReport; project: VSTest; file: global.json; concept: runner selection. file: raw/2026-11-01-web-testing-with-dotnet-test.md.

### Claims and evidence

- The reference distinguishes default VSTest mode from .NET 10+ MTP mode requiring MTP 1.7+. Legacy MTP-through-VSTest uses TestingPlatformDotnetTestSupport and forwarded arguments, can ignore VSTest options, and has an MTP 2/.NET 10 compatibility removal boundary. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-testing-with-dotnet-test.md)
- MTP mode uses global.json runner selection; from .NET 11 Preview 6 a recognized DOTNET_TEST_RUNNER environment value overrides that file for the process. Project/solution/module selectors and framework-specific flags must match the runner; mixed extensions can reject unsupported arguments. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-testing-with-dotnet-test.md)
- A report-trx flag does not install its extension: every targeted app must register TrxReport. Missing extensions can yield invalid-argument exit code 5, surfaced as MSBuild exit 1 in the legacy route; forwarding with a separator avoids parser ambiguity. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-testing-with-dotnet-test.md)

### Explicit relationships

Reliable test reporting depends-on selected runner, project capabilities, registered extensions, and exit propagation; shared arguments depend-on every target understanding them.

### Decision and quality notes

Official compatibility guide with version boundaries. Its generic non-MSTest conditional is illustrative and is not enough to identify every possible framework in a mixed solution. No local xUnit standard or CI runner was migrated. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned SDK/MTP/framework matrix verifies runner precedence, selectors, extension registration, argument forwarding, zero tests, and failure/exit reporting for every target? See [[indexes/gaps]].


## 2026-11-01: The .NET 11 SDK snapshot adds versioned CLI and test capabilities without reverting RC3

### Typed entities

project: .NET 11 SDK; library: Microsoft.Testing.Platform; concept: Native AOT CLI; concept: MSBuild server; concept: reproducible container; concept: package cooldown. file: raw/2026-11-01-web-what-s-new-in-the-sdk-and-tooling-for-net-11.md.

### Claims and evidence

- The October 28 documentation snapshot still labels itself updated for RC2. It describes Unix SDK symlink deduplication, a default AOT CLI with managed fallback, warm MSBuild behavior, file-based app improvements, and watch/device workflows; these are scoped capabilities rather than proof all commands run natively or Windows receives deduplication. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-what-s-new-in-the-sdk-and-tooling-for-net-11.md)
- Its MTP path adds device-aware testing, run-level timeout/failure limits, per-module results layout, traversal aggregation, and framework-template options. The separately distributed affected-test extension remains experimental and has selection/device/parallel/minimum-test incompatibilities. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-what-s-new-in-the-sdk-and-tooling-for-net-11.md)
- Container reproducibility depends-on stable inputs and SOURCE_DATE_EPOCH; package minimum-publication-age selection is source configuration with explicit failure when no eligible floating version exists. The documented wildcard optimization requires SDK 11.0.100 or Visual Studio 18.12, and its benchmark is not all-build performance. confidence: 1 source, last-confirmed 2026-11-01 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-01-web-what-s-new-in-the-sdk-and-tooling-for-net-11.md)

### Explicit relationships

SDK behavior depends-on exact SDK, runner, platform, and extension versions. The older RC2 label does not supersede the newer RC3 servicing evidence; package cooldown complements [[dotnet-dependency-security-and-nuget]].

### Decision and quality notes

Official feature snapshot flagged for a stale release-stage label relative to the dated OOB announcement. Telemetry/server statements need pinned behavior checks, not assumptions of no export or global opt-in. xUnit v3 template availability does not change HoneyDrunk test policy; no SDK or test framework changed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which SDK/device/CI checks verify AOT fallback, build-server environment precedence, actual test discovery/artifacts, affected-test exclusions, reproducible digests, and cooldown failure behavior? See [[indexes/gaps]].


## 2026-11-02: MTP extensions distinguish queued data from lifecycle and coverage results

### Typed entities

library: Microsoft.Testing.Platform; library: IDataConsumer; library: ITestCoverageResult; concept: extension UID; concept: artifact lifetime; concept: full-trust loading. file: raw/2026-11-02-web-build-extensions-for-microsoft-testing-platform-mtp.md.

### Claims and evidence

- The snapshot separates in-process test-host extensions from out-of-process controllers and requires compatible registration order and lifecycle. Regular IDataConsumer delivery is queued and serialized per consumer; awaiting PublishAsync is not proof that a result consumer has processed the message. MTP 2.3 experimental blocking consumers run inline and must avoid cross-UID reentrant delivery that deadlocks. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-build-extensions-for-microsoft-testing-platform-mtp.md)
- The bus excludes same-UID producer-to-consumer delivery. Producer declarations list exact runtime data types; standalone FileArtifact/SessionFileArtifact paths retain producer-owned file lifetimes, while per-test files use FileArtifactProperty. Custom consumers have public registration only on TestHost, and a custom IData payload without a matching consumer has no automatic output. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-build-extensions-for-microsoft-testing-platform-mtp.md)
- MTP 2.4 coverage messages preserve producer identity, scope, counts, reports, and threshold outcomes. Counts obey 0 <= covered <= coverable; absent measurements differ from no coverable data and measured zero coverage. The collector computes aggregation and thresholds; a failed threshold changes otherwise successful execution to exit 14. Application-end ITestCoverageResult access occurs after session bus processing in the sample. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-build-extensions-for-microsoft-testing-platform-mtp.md)
- Builder-hook auto-registration requires a public static void hook, an MSBuild integration entry point, and a uniquely identified buildMultiTargeting props item. Dynamic manifest loading is explicit opt-in and full trust. Experimental filter providers exclude server requests; experimental orchestrator middleware invokes next at most once and preserves its result/exception/cancellation rather than implementing retry loops. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-build-extensions-for-microsoft-testing-platform-mtp.md)

### Explicit relationships

Extension correctness depends-on process placement, unique registration/producer identities, cancellation, message completion, and idempotent cleanup. Coverage reporting uses correlated results; artifact discovery depends-on producer-owned file lifetime. See [[api-testing-and-verification]].

### Decision and quality notes

Official snapshot updated October 28 with several versioned and experimental APIs, plus a synthetic .NET 10/MTP 2.5.1 coverage sample rather than real instrumentation. Flag two internal documentation hazards: HasExitedGracefully prose says true means not graceful, and older snippets spell AddTestSessionLifetimeHandle while later ones use AddTestSessionLifetimeHandler. Do not infer behavior or copy those snippets without pinned API/source tests. No test framework or extension was installed. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which pinned MTP extension tests cover registration deduplication, UID routing, queued versus blocking delivery, cancellation/deadlock, artifact retention, coverage no-data/aggregation/exit codes, and actual lifecycle API names and graceful-exit semantics? See [[indexes/gaps]].


## 2026-11-02: MSTest profiles separate package inclusion from runtime activation

### Typed entities

library: MSTest.Sdk; library: Microsoft.Testing.Platform; library: MSTest.SourceGeneration; concept: extension profile; concept: test discovery; concept: reflection fallback. file: raw/2026-11-02-web-mstest-sdk-configuration.md.

### Claims and evidence

- MSTest.Sdk defaults to MTP with EnableMSTestRunner and TestingPlatformDotnetTestSupport enabled, supports UseVSTest opt-out, and marks test utility libraries IsTestApplication=false. Runner mode changes CLI/runsettings expectations; installing the SDK is not a drop-in guarantee for existing CI. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-mstest-sdk-configuration.md)
- None, Default, and AllMicrosoft select version-dependent extension package sets; AllMicrosoft still excludes opt-in/experimental or API-configured features and can include restrictive licenses. Azure DevOps/GitHub reporting packages in the default profile from 4.3 require explicit runtime flags, and GitHub reporting additionally requires the Actions environment. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-mstest-sdk-configuration.md)
- The snapshot places MSTest source-generation graduation at 4.4 and aligns framework/adapter/generator versions. Reflection-free support requires direct TestClass declarations and respects unsupported-shape diagnostics; richer/async cases retain fallback paths, which are not a promise of reflection availability under Native AOT. .NET Standard lacks the required runtime hooks. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-mstest-sdk-configuration.md)
- Experimental ITestFilter can be invoked concurrently and distinguishes Drop with no result from Skip with a result. Existing CLI/explorer selection precedes it, while Ignore follows it. This configuration evidence does not authorize migrating the local HoneyDrunk xUnit test standard. confidence: 1 source, last-confirmed 2026-11-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-02-web-mstest-sdk-configuration.md)

### Explicit relationships

MSTest configuration depends-on pinned SDK/MTP versions, runner mode, package profile, runtime activation, test shape, and actual discovery counts. See [[agent-evaluation-and-benchmarks]] and [[api-testing-and-verification]].

### Decision and quality notes

Official October 1 update captured November 2, including 4.5/preview scope and older 4.1.0 example project versions. Align actual versions instead of treating every example as enabling the newest feature. Earlier Windows-hosting and Native AOT records remain valid in their scopes. No test project or CI invocation was migrated. Source-specific claims remain provisional; repeated summaries and derived queries add no independent support. Open question: Which SDK/MTP/runner/profile matrix verifies actual package versions, runtime report flags, helper-library exclusion, generated versus fallback discovery, Native AOT failures, concurrent filters, and Drop versus Skip counts? See [[indexes/gaps]].


## 2026-11-05: MTP coverage needs collector-specific flags, version checks, and threshold semantics

### Typed entities

library: Microsoft.Testing.Platform; library: Microsoft.Testing.Extensions.CodeCoverage; library: coverlet.MTP; concept: coverage result model; concept: threshold exit code; concept: native instrumentation. file: raw/2026-11-05-web-code-coverage.md.

### Claims and evidence

- The reference describes MSBuild integration auto-registering coverage extensions when their packages are installed. Microsoft coverage supports managed/native and static/dynamic instrumentation, but native instrumentation is disabled by default. Its closed-source free-use licensing differs from an open-source license. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-code-coverage.md)
- Microsoft coverage uses coverage-specific options and defaults to binary coverage output; Coverlet MTP uses its own package, activation/options, and JSON output with additional formats. Microsoft coverage excludes test assemblies by default, unlike the cited historical VSTest default; installing an extension alone is not evidence it collected data. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-code-coverage.md)
- From MTP 2.4, compatible collectors may publish correlated measurements, thresholds, and report references. Collector participation and configuration remain explicit; a failed published threshold gives exit 14 on an otherwise successful run. Ignoring that code deliberately removes process-failure enforcement and is not adopted here. confidence: 1 source, last-confirmed 2026-11-05 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-05-web-code-coverage.md)

### Explicit relationships

Coverage interpretation depends-on pinned collector/MTP compatibility, activation, included assemblies, measurement semantics, and exit-code policy. See [[api-testing-and-verification]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Official reference updated October 28; its compatibility table ends at MTP 2.0 although the prose describes 2.4 features, so the table does not validate a 2.4 collector pairing. Reinforces existing extension documentation without independent behavioral execution. Coverage percentage is not test adequacy; no packages, runner, threshold, or framework changed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which pinned MTP/collector runs verify auto-registration versus activation, native/test-assembly scope, supported outputs, no-data results, and threshold exit 14 with the actual CI runner? See [[indexes/gaps]].

## 2026-11-07: Arm64 migration assessment does not establish native runtime acceptance

### Typed entities

project: GitHub Copilot upgrade agent; project: Windows Arm64; concept: native dependency; concept: architecture-specific build; decision: portability validation. file: raw/2026-11-07-rss-modernize-your-net-apps-for-windows-arm64-with-github-copilot.md.

### Claims and evidence

- The Microsoft announcement describes assessment and migration planning for x86/x64 .NET applications moving to Windows Arm64, including architecture assumptions, native binary availability, compatible package versions, code, and project configuration. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-modernize-your-net-apps-for-windows-arm64-with-github-copilot.md)
- The workflow can build migrated components and run tests when matching hardware or CI is available. The source explicitly requires Windows Arm64 runtime validation and scopes the scenario to compatibility/correctness rather than Arm-specific performance tuning. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-modernize-your-net-apps-for-windows-arm64-with-github-copilot.md)

### Explicit relationships

Portability acceptance depends-on native dependencies and execution on the target architecture; successful cross-builds do not supersede runtime tests. See [[ai-assisted-software-practice]].

### Decision and quality notes

Vendor capability announcement, not a completed HoneyDrunk migration or a cost/performance benchmark. No upgrade tool, package, project target, or runner changed. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which Windows Arm64 hardware/CI run validates native dependencies, architecture-specific loading, application behavior, packaging, and measured performance after a reviewed migration? See [[indexes/gaps]].


## 2026-11-07: Lazy initialization separates publication, repeated side effects, and exception caching

### Typed entities

library: `System.Lazy<T>`; library: LazyInitializer; concept: PublicationOnly; concept: ExecutionAndPublication; concept: cached factory exception; decision: initialization policy. file: raw/2026-11-07-rss-understanding-lazy-t-thread-safety-modes.md.

### Claims and evidence

- For the factory-taking overloads discussed by Andrew Lock, None is unsafe for concurrent access, PublicationOnly permits concurrent factories but publishes one successful value, and ExecutionAndPublication serializes the factory. Losing PublicationOnly results are discarded, so publication safety does not make duplicate side effects safe. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-understanding-lazy-t-thread-safety-modes.md)
- In that factory-overload scope, None and ExecutionAndPublication cache factory exceptions; PublicationOnly does not. A factory already in flight can still throw to its caller after another thread publishes success. LazyInitializer overloads differ in synchronization and do not cache exceptions in the described examples. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-understanding-lazy-t-thread-safety-modes.md)
- The author reports an approved cacheExceptions proposal as not implemented, with .NET 12 only a hoped-for target. That statement does not establish a released API or a committed ship date. confidence: 1 source, last-confirmed 2026-11-07 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-07-rss-understanding-lazy-t-thread-safety-modes.md)

### Explicit relationships

Initialization choice depends-on concurrency, factory side effects, duplicate allocation, failure policy, and exact overload; safe value publication does not imply exactly-once external effects. See [[distributed-systems-patterns]].

### Decision and quality notes

Practitioner explanation limited to supplied factories; do not generalize its exception table to every constructor overload. The locked LazyInitializer snippet declares _lock but passes _synclock, so it is flagged as inconsistent and not copied as buildable code. No proposed runtime API or performance advantage was validated. Source-specific claims remain provisional; repeated accounts and derived queries add no independent support. Open question: Which exact-overload concurrency tests verify factory invocation count, cached failures, retry behavior, in-flight exceptions, duplicate disposable results, and side effects before choosing lazy initialization? See [[indexes/gaps]].

## 2026-11-09: RC2 library documentation expands contracts without changing release status

### Typed entities

project: .NET 11; library: System.Text.Json; library: System.IO.Compression; library: MemoryCache; concept: structural union classifier; file: raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md.

### Source-backed claims

- The library page explicitly describes an RC2 snapshot, expanding Process launch/capture/lifetime/handle APIs and memory-backed stream adapters. OS-specific controls and exact cancellation/lifetime behavior still need tests. This older snapshot does not replace newer RC3 servicing evidence. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md)
- System.Text.Json distinguishes C# active-case union output/structural classification from F# discriminated unions. Structural classification uses root property names/required properties and rejects zero/ambiguous matches. F# support is reflection-only without source generation, trimming or Native AOT; JSONL requires topLevelValues true. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md)
- The page requires closed hierarchies for inferred polymorphism and states non-closed per-type opt-in fails. Retained inconsistent example: a later snippet opts in public abstract record Shape without closed. That snippet contradicts the explicit eligibility rule. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md)
- ZIP CRC32 validation can reject corrupt/truncated entries; empty GZip/Deflate streams write format headers/footers. Decimal/BigInteger floating-point conversions deliberately change results without a compatibility switch. Stored-data and interoperability fixtures matter. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md)
- MemoryCache metrics require TrackStatistics, use dotnet.cache.request.result and report estimated size in application-defined units rather than bytes. Async validation/change callbacks, factory-aware HybridCache options, DNS/HTTP APIs and observable HTTP metrics add integration surfaces rather than proven host integration. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-net-libraries-for-net-11.md)

### Explicit relationships

Serialization depends-on precise type shape, classifier and generator metadata; upgrade safety depends-on stored-format/numeric compatibility and metric semantics. See [[post-quantum-security-and-cryptography]] and [[csharp-memory-safety-and-unsafe-code]].

### Decision and quality notes

Official RC2 snapshot. superseded-by: [closed-type eligibility rule](#2026-11-09-rc2-library-documentation-expands-contracts-without-changing-release-status), 2026-11-09T09:22:16-05:00; the non-closed example above is superseded for implementation by the explicit constraint/failure behavior in the same source. Existing redaction placeholders damage some snippets; examples were not compiled. No general unsafe-project-setting relaxation, preview-crypto adoption or throughput promise is inferred. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which .NET 11 fixtures verify union/closed-hierarchy metadata, AOT limits, corrupt/empty archives, numeric conversion changes, async validation hosts and cache/HTTP metric semantics? See [[indexes/gaps]].


## 2026-11-09: RC2 runtime notes separate minimum CPU support, async preview, and mobile locking

### Typed entities

project: .NET 11; concept: CPU baseline; concept: ReadyToRun target; concept: Runtime Async; concept: ExecutionContext; concept: advisory locking; file: raw/2026-11-08-web-what-s-new-in-the-net-11-runtime.md.

### Source-backed claims

- The RC2 snapshot raises the x86/x64 minimum to v2 and Windows/Linux ReadyToRun targets to v3. A supported CPU below the R2R target may incur JIT startup overhead rather than being unsupported. Arm64 changes differ by OS: Linux minimum unchanged, Windows requires LSE. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-the-net-11-runtime.md)
- Runtime Async remains preview. The page distinguishes runtime-async compilation, project opt-out via UseRuntimeAsync and removed environment switches. Cleaner live stacks differ from exception-stack cleanup. Reduced ExecutionContext overhead is not permission to discard AsyncLocal correlation/security state. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-the-net-11-runtime.md)
- iOS/tvOS advisory locking is off by default, including same-process FileShare restrictions; Mac Catalyst retains defaults. Restoring locks can reintroduce suspension-termination risk. This does not establish identical behavior across every Mono/CoreCLR deployment. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-the-net-11-runtime.md)
- JIT/intrinsic, NativeAOT dispatch, CoreCLR WebAssembly, crash reporting and ConcurrentQueue fixes are also described. Up-to microbenchmark gains remain pattern/platform-specific; removal of the machine processor limit retains the GC's 1024-heap limit. confidence: 1 source, last-confirmed 2026-11-09 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-08-web-what-s-new-in-the-net-11-runtime.md)

### Explicit relationships

Runtime adoption depends-on OS/CPU/runtime/compilation mode; state concurrency must not depend on unavailable advisory locks. Telemetry correctness depends-on preserved ambient context.

### Decision and quality notes

Official documentation last updated for RC2, not a final-release/latest-RC claim. Preview and platform limits remain explicit. No upgrade, profiler run, device test or unsafe-code change was performed. Source-specific claims remain provisional; repeated reports and derived queries add no independent support. Open question: Which pinned runtime/device matrix verifies CPU/R2R fallback, Runtime Async diagnostics/ambient context, iOS/tvOS FileShare behavior, suspension safety and WebAssembly/AOT recovery? See [[indexes/gaps]].

## 2026-11-11: .NET 11 release supersedes RC status while feature previews remain

### Typed entities

project: .NET 11; library: .NET MAUI; library: System.Text.Json; concept: Runtime Async; concept: Native AOT; decision: versioned upgrade validation. file: raw/2026-11-11-rss-announcing-net-11.md.

### Claims and evidence

- The November 10 Microsoft announcement states that .NET 11 is released with two years of Standard Term Support, while .NET 10 remains an LTS option. It states that .NET 8 and 9 reach end of support on November 10. These are captured lifecycle statements, not a verified inventory of any deployed application. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-announcing-net-11.md)
- C# 15 is the net11.0 default; the release includes an AOT CLI host, warm MSBuild server, expanded Process APIs, Zstandard compression and memory-backed stream adapters. Runtime Async for application compilation remains preview even though the runtime libraries use it. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-announcing-net-11.md)
- MAUI uses CoreCLR by default; Apple platforms that prohibit JIT use precompiled code and the interpreter. Native AOT remains opt-in, Android Native AOT and DevFlow are experimental, incremental XAML Hot Reload is preview, and MAUI has a separate support lifecycle. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-announcing-net-11.md)
- ASP.NET union support covers JSON bodies rather than all binding sources; ambiguous shapes require classification. OpenAPI 3.2 defaults can require generator compatibility checks. F# union JSON support excludes source generation, trimming and Native AOT; EF Core 11 requires .NET 11 and its SQL Server vector features remain experimental. confidence: 1 source, last-confirmed 2026-11-11 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-11-rss-announcing-net-11.md)

### Explicit relationships

.NET 11 release supersedes the RC3 release-stage record; migration depends-on SDK, workloads, native dependencies, publishing mode and compatibility tests. See [[microsoft-dotnet-ai-stack]], [[csharp-memory-safety-and-unsafe-code]] and [[dotnet-dependency-security-and-nuget]].

### Decision and quality notes

Official release announcement. General availability does not graduate every optional feature or verify a HoneyDrunk upgrade. No SDK, database schema, project target or installed package was changed. Performance and support statements stay tied to the captured date. Source-specific claims remain provisional; derived queries and repeated announcements add no independent support. Open question: Which pinned .NET 11 upgrade matrix verifies SDK/workload compatibility, CPU and native dependencies, JSON/OpenAPI consumers, MAUI handlers and publishing modes while keeping experimental features explicitly opt-in? See [[indexes/gaps]].


## 2026-11-12: Arm64 recapture retains target-architecture validation

### Typed entities

project: GitHub Copilot upgrade agent; project: Windows Arm64; concept: native binary; concept: portability acceptance. file: raw/2026-11-12-web-modernize-your-net-apps-for-windows-arm64-with-github-copilot.md.

### Claims and evidence

- The November 12 web capture repeats the November 5 upgrade-agent announcement: assess architecture assumptions and native/package compatibility, review the plan and changes, then validate on Windows Arm64 hardware or matching CI. A cross-build remains a checkpoint; performance tuning and measured savings are outside the migration scenario. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-modernize-your-net-apps-for-windows-arm64-with-github-copilot.md)

### Explicit relationships

Migration acceptance depends-on runtime execution and native dependencies. See [[ai-assisted-software-practice]].

### Decision and quality notes

Same announcement as the November 7 RSS capture; no independent support added and the existing hardware/CI gap remains. No migration, SDK installation or hardware test was performed. Source-specific claims remain provisional; recaptures and derived queries add no independent support.


## 2026-11-12: ASP.NET Core 11 contracts require feature-specific compatibility checks

### Typed entities

project: ASP.NET Core 11; library: QuickGrid; library: SignalR; library: Microsoft.AspNetCore.OpenApi; library: Microsoft.Extensions.Validation; concept: JSON union; concept: automatic CSRF protection. file: raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md.

### Claims and evidence

- The captured notes describe OpenAPI 3.2 as the default, changed OpenAPI.NET dependency contracts and per-event itemSchema for SSE. TypedResults.ServerSentEvents selects SSE; returning IAsyncEnumerable<SseItem<T>> directly produces JSON. HTTP QUERY has native 3.2 representation and an extension for older document formats. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)
- C# unions apply to System.Text.Json bodies and the JSON SignalR protocol, not route/query/header/form binding or MessagePack/Newtonsoft hub protocols. Union OpenAPI cases use anyOf without the polymorphic discriminator; ambiguous JSON shapes need a classifier. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)
- QuickGrid URL state uses column titles and query parameters, so title renames break bookmarks. Multiple grids need distinct parameter names and PaginationState instances. The navigation switch restores button markup but the documented sort/page methods still read/write URLs. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)
- Blazor static-SSR client validation complements server validation, while asynchronous validators have cancellation/progress paths. Session-backed streaming SSR issues its session cookie before streaming; automatic CSRF middleware can remove the need for a manual UseAntiforgery call without removing CSRF protection. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)
- General SignalR authentication refresh is enabled per hub, with server identity acceptance hooks and .NET/TypeScript client support; Blazor enables its integrated circuit refresh automatically. Updated UI claims do not by themselves prove safe identity continuity, revocation or downstream authorization. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)
- The notes include native HTTP server tracing from the Microsoft.AspNetCore activity source, Vary: Accept-Encoding for compression-enabled responses, trailer-header timeout protection and default zstd when the compression/decompression middleware is configured. Application Runtime Async compilation, experimental DBSC and experimental UI features retain their separate maturity. confidence: 1 source, last-confirmed 2026-11-12 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)

### Explicit relationships

Migration depends-on generated clients, protocol/binding choices, middleware order, authorization and UI state contracts. See [[microsoft-dotnet-ai-stack]], [[opentelemetry-genai-observability-and-ecosystem]] and [[api-testing-and-verification]].

### Decision and quality notes

Official versioned documentation capture, but publication date is unknown and it retains preview boilerplate and inconsistent historical labels. The November 10 release announcement remains the release-stage authority; this page does not revert .NET 11 to preview. QuickGrid AnchorMode/ItemComparer and DBSC are explicitly experimental. No sample was built, SDK changed, service deployed or authentication path tested. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which pinned ASP.NET Core 11 upgrade fixtures verify OpenAPI consumers/SSE, union protocols, QuickGrid bookmarks and multi-grid isolation, SSR/session/CSRF behavior, async cancellation and identity-refresh refusal paths? See [[indexes/gaps]].

### Resolved source contradictions: navigation switch and union version

Preserved source framing: the QuickGrid subsection calls its switch a way to disable URL-based navigation.

- superseded-by: [switch scope](#2026-11-12-aspnet-core-11-contracts-require-feature-specific-compatibility-checks); timestamp: 2026-11-12T09:05:18-05:00; reason: the same subsection explicitly says the switch changes anchor/button rendering while sort/page methods still navigate and retain URL state. Prefer that detailed contract over the broad heading. [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)

Preserved source framing: the SSE subsection labels discriminated unions a preview C# 14 feature.

- superseded-by: [released C# 15 assessment](#2026-11-11-net-11-release-supersedes-rc-status-while-feature-previews-remain); timestamp: 2026-11-12T09:05:18-05:00; reason: the newer November 10 release announcement and this capture's main union section identify the .NET 11/C# 15 context. Treat the isolated SSE label as stale; do not infer that every union-shaped SSE example is a validated released API. [release source](../raw/2026-11-11-rss-announcing-net-11.md) [captured source](../raw/2026-11-12-web-what-s-new-in-asp-net-core-in-net-11.md)


## 2026-11-14: Lazy factory recapture retains overload-specific exception semantics

### Typed entities

library: System.Lazy<T>; library: LazyInitializer; concept: factory exception cache; concept: publication race; decision: initialization policy.
file: raw/2026-11-14-rss-understanding-lazy-t-thread-safety-modes.md.

### Claims and evidence

- The November 14 recapture repeats Andrew Lock's November 3 supplied-factory explanation: None and ExecutionAndPublication cache factory failures; PublicationOnly can run duplicate factories and does not cache failures, including failures completing after another caller published success. The proposed cacheExceptions option is described as approved but unimplemented, not a shipped .NET 12 capability. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-rss-understanding-lazy-t-thread-safety-modes.md)

### Explicit relationships

Initialization policy depends-on overload, side effects and exception handling; recapture does not strengthen independent support. See the November 7 canonical treatment above.

### Decision and quality notes

Same article as the November 7 capture. The locked LazyInitializer example still declares _lock while passing _synclock; no corrected runnable snippet is inferred. Retain the existing overload/concurrency gap rather than adding a duplicate. No runtime or proposal status was refreshed. Source-specific claims remain provisional; recaptures and derived queries add no independent support.


## 2026-11-14: PowerShell 7.7 announcement includes script compatibility changes

### Typed entities

project: PowerShell 7.7; project: .NET 11; concept: STS release; concept: version 7 UUID; concept: external schema fetch; decision: script migration review.
file: raw/2026-11-14-web-announcing-powershell-7-7-ga-release.md.

### Claims and evidence

- The November 10 announcement describes PowerShell 7.7 GA as an STS release built on .NET 11, adding New-TemporaryDirectory and command improvements plus Constrained Language Mode, remoting and help hardening. A release announcement does not establish the installed workstation version or exact lifecycle dates. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-announcing-powershell-7-7-ga-release.md)
- Documented behavior changes include New-Guid defaulting to UUID v7 instead of v4, stricter formatting-property/null argument validation, explicit-false switch handling, opt-in external Test-Json references, incompatible Export-Csv Append/NoHeader use, and broader recursive wildcard enumeration. Existing scripts may depend on the prior behavior. confidence: 1 sources, last-confirmed 2026-11-14 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-14-web-announcing-powershell-7-7-ga-release.md)

### Explicit relationships

Automation compatibility depends-on actual shell/runtime and argument behavior; external schema access uses an explicit opt-in. See [[github-actions-platform-operations]].

### Decision and quality notes

Official archived release announcement, no shell upgraded or compatibility suite run. Time-sortable identifiers have different ordering/randomness expectations; do not infer authorization or secrecy from a UUID. Verify pinned production scripts and module behavior before adopting. Source-specific claims remain provisional; recaptures and derived queries add no independent support. Open question: Which pinned PowerShell 7.7 script suite verifies UUID expectations, false switches, null validation, CSV flags, external-schema refusal and recursive enumeration before automation migration? See [[indexes/gaps]].


## 2026-11-15: C# Dev Kit 11 preview separates server gains from total editor cost

### Typed entities

project: C# Dev Kit; library: .NET Native AOT; concept: project cache; concept: incremental build. file: raw/2026-11-15-rss-a-faster-lighter-c-dev-kit.md.

### Claims and evidence

- Microsoft describes version 11.0 as pre-release in this October 6 article, replacing six managed services with one Native AOT server, caching project models and prioritizing the active file. Its Aspire comparison reports active-file readiness of 0.47 seconds versus up to 84.1 seconds, with whole-solution readiness at 3.0 seconds; cache construction occurs on first load. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-a-faster-lighter-c-dev-kit.md)
- Reported server-memory reductions of about 81–85% exclude Roslyn and VS Code. Incremental-build gains use up-to-date checks and Build Acceleration. MSBuild editing and C# Doctor add package/environment diagnostics; these are tooling features, separate from .NET runtime release maturity. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-a-faster-lighter-c-dev-kit.md)

### Explicit relationships

C# Dev Kit uses Native AOT and project caches; observed readiness depends-on cache state and solution shape. See [[ai-assisted-software-practice]].

### Decision and quality notes

Single vendor benchmark; no HoneyDrunk solution was measured. Stable .NET 11 does not establish stable Dev Kit 11 availability. Committing caches is a source suggestion requiring portability/privacy review, not an adopted repository policy. Open question: Which pinned Dev Kit build and cold/warm HoneyDrunk solutions verify readiness, incremental correctness, total process memory and cache portability/privacy? See [[indexes/gaps]].


## 2026-11-15: MSTest UI-host recapture refines version pins without adding independent support

### Typed entities

library: MSTest.Sdk; library: Microsoft.Testing.Platform; project: UWP; project: WinUI 3; concept: UI dispatcher; concept: AppContainer. file: raw/2026-11-15-rss-uwp-and-winui-3-apps-ui-testing-with-mstest.md.

### Claims and evidence

- This capture specifies MSTest.Sdk 4.5.1 and MTP 2.5.1. UITestMethod runs initialization, asynchronous test and cleanup on the app dispatcher; STA alone is insufficient. Unpackaged WinUI starts directly; packaged hosts use registration/AUMID activation through a full-trust sidecar, with exact package-SID pipe access for AppContainer. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-uwp-and-winui-3-apps-ui-testing-with-mstest.md)
- The generated RunAsync helper must propagate the test result to Environment.ExitCode. UWP still needs the desktop MSBuild/UWP build toolchain; packaged CI requires its actual user context, sideloading policy and runtime dependencies. UWP/AppContainer examples use InvokeTestingPlatform non-elevated. confidence: 1 source, last-confirmed 2026-11-15 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-15-rss-uwp-and-winui-3-apps-ui-testing-with-mstest.md)

### Explicit relationships

UI verification depends-on dispatcher ownership, packaging, trust and failure exit propagation. This recaptures the article discussed in the October 10 section; it adds no independent evidence. See [[api-testing-and-verification]].

### Decision and quality notes

No native UI or CI agent was exercised. Keep packaging separate from sandbox trust. Existing target-machine acceptance gaps remain; the later capture is not a second author or an independent test.


## 2026-11-19: Functions changes the build SDK while retaining the worker runtime

### Typed entities

project: Azure Functions; library: Azure.Functions.Sdk; library: Microsoft.Azure.Functions.Worker; concept: isolated worker; concept: chiseled image; file: raw/2026-11-16-rss-net-11-is-now-generally-available-in-azure-functions.md.

### Claims and evidence

- Microsoft announces C# .NET 11 Functions in the isolated worker model. Azure.Functions.Sdk replaces Microsoft.Azure.Functions.Worker.Sdk build integration; explicit Microsoft.Azure.Functions.Worker runtime and applicable binding packages remain. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-net-11-is-now-generally-available-in-azure-functions.md)
- The capture specifies SDK 1.0.1 or later and recommends Worker 2.50.0 or later, distinguishing template examples from minimums. It lists chiseled-only .NET 11 images, temporary F# unavailability, no .NET 10+ on Linux Consumption and ended in-process support as of November 10. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-net-11-is-now-generally-available-in-azure-functions.md)
- The build-SDK change alone need not rewrite Program.cs/functions/host.json on a current worker. Framework retargeting separately requires dependency, trigger, binding and deployment validation. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-16-rss-net-11-is-now-generally-available-in-azure-functions.md)

### Explicit relationships

Functions hosting depends-on worker model, runtime packages, build SDK and plan. See [[azure-agent-automation-and-identity]] and [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

First-party dated release statement, no restore, host, container or deployment test. Versions and plan restrictions are archival observations rather than a live deployment recipe. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which pinned Functions project verifies retained runtime/bindings, tooling startup, chiseled-image assumptions and hosting-plan/language compatibility? See [[indexes/gaps]].


## 2026-11-19: The .NET compatibility catalog is deliberately incomplete

### Typed entities

project: .NET 11; concept: binary compatibility; concept: source compatibility; concept: behavioral compatibility; concept: migration inventory; file: raw/2026-11-17-web-breaking-changes-in-net-11.md.

### Claims and evidence

- Microsoft distinguishes binary, source and behavioral incompatibility and labels the catalog a work in progress rather than a complete migration list. ASP.NET changes live in a separate catalog. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-breaking-changes-in-net-11.md)
- Listed surfaces include writable VSTest container artifacts, throwing host shutdown after BackgroundService failure, aggregated DI disposal exceptions, chained empty-string configuration precedence, archive checksums and Unix mutex/pipe behavior. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-breaking-changes-in-net-11.md)
- Mobile CoreCLR/debugger/traces, Android x86 removal, NativeAOT ABI changes and package/template validation have different compatibility dimensions. Index titles alone do not establish exact triggers or mitigations. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-breaking-changes-in-net-11.md)

### Explicit relationships

Migration confidence depends-on exercised APIs/platforms; successful build does not supersede behavioral checks. See [[csharp-memory-safety-and-unsafe-code]] and [[dotnet-dependency-security-and-nuget]].

### Decision and quality notes

Official index with unknown publication date; linked detail pages were not fetched. No compiler, migration or device validation. Existing runtime gaps remain; actual upgrades need detailed owning notes. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation.


## 2026-11-19: EF11 features and retained-data compatibility need separate checks

### Typed entities

project: EF Core 11; project: SQL Server; project: Azure Cosmos DB; project: SQLite; concept: vector projection; concept: transactional batch; concept: unmapped JSON loss; file: raw/2026-11-17-web-what-s-new-in-ef-core-11.md.

### Claims and evidence

- The EF11 snapshot still calls the release in development and requires .NET 11. It describes TPT/TPC complex/JSON mappings, nested-property keys/indexes and FullJoin/MaxBy/MinBy plus pruned joins/casts; benchmark gains are scenario-dependent vendor results. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-what-s-new-in-ef-core-11.md)
- SQL Server features include experimental vector indexes/search, explicit approximate search and vector properties omitted from normal entity materialization unless projected. Full-text/JSON features depend on server/version compatibility; unloaded vectors are not populated values. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-what-s-new-in-ef-core-11.md)
- Cosmos batches group by container/partition rather than making every SaveChanges globally atomic; Always requires one fitting batch. The serializer drops __jObject and no longer preserves unmapped JSON on round-trip, creating a data-loss boundary; undefined projections now throw unless handled. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-what-s-new-in-ef-core-11.md)
- SQLite ordered aggregation needs 3.44.0+ and UInt128 parameter support does not imply reader support. EF CLI combined create/apply, offline removal, config defaults and selected all-context commands are capabilities, not a migration plan or execution authority. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-17-web-what-s-new-in-ef-core-11.md)

### Explicit relationships

EF upgrade depends-on provider/server compatibility and retained-data tests; batches depend-on partition and vectors on projection. See [[cloud-data-platforms-and-analytics]] and [[agentic-retrieval-and-search]].

### Decision and quality notes

Official development snapshot without SQL/Cosmos/migration validation. Runtime GA does not establish EF11 GA. The hybrid-search sample has a ranking issue discussed in [[agentic-retrieval-and-search]]. Source-specific claims remain provisional; related reports and derived outputs are not independent confirmation. Open question: Which provider-pinned EF11 corpus checks unmapped-JSON preservation, partition batch failure, vector projection, SQL compatibility and reversible reviewed migration scripts? See [[indexes/gaps]].


## 2026-11-19: Numeric conversion compatibility can change on rebuild without retargeting

### Typed entities

project: .NET 11; library: Decimal; library: BigInteger; concept: correctly rounded conversion; concept: constant folding; concept: significant digits; file: raw/2026-11-19-web-decimal-and-biginteger-floating-point-conversions-are-correctly-rounde.md.

### Claims and evidence

- The captured compatibility note says Decimal/binary-floating conversions and BigInteger-to-floating conversions now round the exact source once to the destination. Rebuilt constants hosted by .NET 11 SDK or later can embed new values even when targeting an older framework. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-web-decimal-and-biginteger-floating-point-conversions-are-correctly-rounde.md)
- It distinguishes decimal literals from conversions of approximate binary literals, significant-digit legacy rounding from truncation and bit-pattern protocol requirements from numeric equality. It documents no compatibility switch and recommends updating expected serialized values/tests. confidence: 1 source, last-confirmed 2026-11-19 (archived capture reviewed; no live refresh). [capture](../raw/2026-11-19-web-decimal-and-biginteger-floating-point-conversions-are-correctly-rounde.md)

### Explicit relationships

Numeric compatibility depends-on source value, compiler host, rebuild and runtime path. See [[dotnet-dependency-security-and-nuget]] and [[csharp-memory-safety-and-unsafe-code]].

### Decision and quality notes

Official detailed note includes an authorization banner but substantive body is captured; no compiler or numeric boundary tests run. Legacy conversion helpers still have range/nonfinite constraints; do not infer all rounding APIs changed. Source-specific claims remain provisional; related/derived reports add no independent confirmation. Open question: Which SDK/runtime/target matrix verifies positive/negative midpoint and boundary conversions, folded constants, serialized expectations and explicit legacy protocol bit patterns? See [[indexes/gaps]].

## 2026-11-20: Host shutdown surfaces BackgroundService failures in .NET 11

### Typed entities

project: .NET 11; library: IHost; library: BackgroundService; concept: StopHost; concept: AggregateException; concept: process exit; file: raw/2026-11-20-web-ihost-runasync-and-ihost-stopasync-throw-when-a-backgroundservice-fail.md.

### Claims and evidence

- The detailed compatibility note says a failed ExecuteAsync under BackgroundServiceExceptionBehavior.StopHost now faults RunAsync, StopAsync and WaitForShutdownAsync and synchronous equivalents. One failure rethrows its exception; multiple service failures produce an AggregateException. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-ihost-runasync-and-ihost-stopasync-throw-when-a-backgroundservice-fail.md)
- Earlier shutdown tasks could complete successfully after a background-service failure; .NET 11 typically yields a nonzero process exit when the exception remains unhandled. Catching at the host boundary can restore zero exit, so process status depends on application handling as well as the runtime change. confidence: 1 source, last-confirmed 2026-11-20 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-20-web-ihost-runasync-and-ihost-stopasync-throw-when-a-backgroundservice-fail.md)

### Explicit relationships

Host failure propagation uses StopHost; reliable supervision depends-on process exit handling and retained diagnostics. This refines the November 19 breaking-change inventory. See [[github-actions-platform-operations]] and [[api-testing-and-verification]].

### Decision and quality notes

Official detailed documentation, last updated November 11 with unknown publication date. No host process tested; unrelated Ignore behavior or all shutdown exceptions are not generalized from this note. Preserving failure visibility remains the default interpretation. Source-specific claims remain provisional; related reports and derived queries add no independent confirmation. Open question: Which pinned host/process suite verifies single and simultaneous service failures, StopHost versus Ignore, synchronous/async shutdown, exception logging and observed supervisor exit status? See [[indexes/gaps]].


## 2026-11-23: Platform UI construction and ownership have different costs

### Typed entities

project: Barista Notes; library: .NET MAUI; library: .NET for iOS; library: .NET for Android; concept: verification cost; file: raw/2026-11-22-rss-ai-is-changing-the-cross-platform-decision-matrix.md.

### Claims and evidence

- The author compares a MauiReactor-based MAUI app with UIKit/Android Views in C# over a shared core. The first rewrite record excludes later parity fixes; the follow-up map feature used 121.2 platform-UI worker model minutes versus 87.6 for MAUI. Its coordinator used 616 minutes versus 209 combined implementation minutes, partly for the comparison harness. These are model-time records, not human hours or reliable dollar costs. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-ai-is-changing-the-cross-platform-decision-matrix.md)
- Matched full-ReadyToRun .NET 11 builds favored platform UI for startup and package size on the two tested phones. Android defaults instead gave platform UI a faster startup but a larger APK than the MAUI default. Android startup is not fully-interactive timing; dependency graphs, routes and runtime settings differ. NativeAOT warnings and an incomplete memory attempt prevent a whole-app safety conclusion. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-rss-ai-is-changing-the-cross-platform-decision-matrix.md)

### Explicit relationships

UI selection depends-on platform journeys, matched build settings and device validation; shared code does not remove per-platform ownership. See [[ai-assisted-software-practice]] and [[agent-evaluation-and-benchmarks]].

### Decision and quality notes

Primary one-app experiment with explicit accounting and sampling limits. No app, benchmark or device run here; experimental inspection tools are separate from supported framework behavior. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which representative app/device comparison includes later parity fixes, coordinator/review cost, accessibility, matched runtime settings and full user journeys before choosing separate platform UIs? See [[indexes/gaps]].


## 2026-11-23: VSTest container artifacts need a writable base independent of test success

### Typed entities

library: .NET SDK; project: VSTest; concept: VSTEST_ARTIFACTS_BASE_DIRECTORY; concept: private test-session directory; file: raw/2026-11-22-web-dotnet-test-needs-a-writable-vstest-artifacts-base-directory-in-contai.md.

### Claims and evidence

- Microsoft documents a private per-run artifacts directory in SDK 11.0.100 plus listed .NET 8/9/10 servicing SDKs. A missing Linux default base can warn and skip attachment post-processing while tests pass; Nano Server can fail before tests. Updating Microsoft.NET.Test.Sdk alone does not fix a missing base. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-web-dotnet-test-needs-a-writable-vstest-artifacts-base-directory-in-contai.md)
- Set writable VSTEST_ARTIFACTS_BASE_DIRECTORY, not the SDK-owned VSTEST_ARTIFACTS_DIRECTORY. Official SDK images set the base. Random per-run directories use owner-restricted modes/ACLs; these do not isolate same-user processes or administrators. Test exit zero alone is not coverage-artifact acceptance. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-22-web-dotnet-test-needs-a-writable-vstest-artifacts-base-directory-in-contai.md)

### Explicit relationships

Attachment processing depends-on private writable session storage; test correctness and artifact completeness require separate assertions. See [[github-actions-platform-operations]].

### Decision and quality notes

Official compatibility note updated November 12; no container/test run executed. Linux TMPDIR/XDG_RUNTIME_DIR do not override the documented base. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which exact SDK/custom-container CI matrix verifies base permissions, Nano Server startup and complete processed coverage artifacts independently of passing tests? See [[indexes/gaps]].


## 2026-11-23: Async ChangeToken callbacks silently rebind after recompilation

### Typed entities

library: Microsoft.Extensions.Primitives; concept: ChangeToken.OnChange; concept: Func<Task>; concept: notification coalescing; file: raw/2026-11-23-web-changetoken-onchange-async-overloads-rebind-existing-task-returning-ca.md.

### Claims and evidence

- Microsoft documents .NET 11 Task-returning OnChange overloads. Recompiling an existing async lambda can silently rebind from Action/async void to Func<Task>/async Task without ambiguity. Re-registration then waits for the returned task; changes during execution coalesce into a later callback. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-changetoken-onchange-async-overloads-rebind-existing-task-returning-ca.md)
- The change is compile-time overload selection, with no configuration/AppContext compatibility switch. An explicit Action cast retains old fire-and-forget semantics where deliberately required; it also retains async-void hazards. Timing, exception and notification expectations need versioned tests. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-changetoken-onchange-async-overloads-rebind-existing-task-returning-ca.md)

### Explicit relationships

Notification behavior depends-on compiled overload selection and callback completion. See [[distributed-systems-patterns]].

### Decision and quality notes

Official compatibility note; no code recompiled or recommendation to preserve unsafe legacy behavior by default. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which recompiled .NET 11 notification tests cover long-running callbacks, rapid changes, coalescing, exceptions and any intentional Action casts? See [[indexes/gaps]].


## 2026-11-23: DI disposal continues after failures and aggregates multiple exceptions

### Typed entities

library: Microsoft.Extensions.DependencyInjection; concept: reverse capture order; concept: AggregateException; concept: scope disposal; file: raw/2026-11-23-web-dependency-injection-scope-disposal-aggregates-exceptions.md.

### Claims and evidence

- The .NET 11 built-in container now attempts disposal of every captured service in reverse capture order for synchronous/asynchronous scopes and root providers. One failure is rethrown unchanged; multiple failures produce AggregateException after all attempts. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-dependency-injection-scope-disposal-aggregates-exceptions.md)
- Code must not rely on a first disposal exception preventing later cleanup. The note provides no compatibility switch; handlers need to distinguish single failures from multiple inner exceptions. This container behavior does not guarantee resources release if an individual Dispose implementation fails. confidence: 1 source, last-confirmed 2026-11-23 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-23-web-dependency-injection-scope-disposal-aggregates-exceptions.md)

### Explicit relationships

Cleanup completeness depends-on each disposable implementation; failure reporting uses single or aggregated exceptions. See [[distributed-systems-patterns]].

### Decision and quality notes

Official compatibility note; no host/container lifecycle test executed. Source-specific claims remain provisional; repeated announcements, historical changelog entries and derived queries add no independent support. Open question: Which sync/async scope/root-provider tests verify reverse-order cleanup, single/multiple failures and caller handling of AggregateException after upgrading? See [[indexes/gaps]].


## 2026-11-25: Invariant interpolation guidance includes code defects that block copy-paste use

### Typed entities

person: Andrew Lock; library: DefaultInterpolatedStringHandler; library: FormattableString; concept: invariant formatting; concept: multi-target compatibility. file: raw/2026-11-25-rss-invariant-culture-string-interpolation-with-interpolatedstringhandler.md.

### Claims and evidence

- The article distinguishes current-culture interpolation from explicit invariant formatting: string.Create with an invariant provider on modern .NET, FormattableString.Invariant on older targets, or a custom handler to unify a multi-target API. Its measured allocations are specific to the sample and target framework. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-invariant-culture-string-interpolation-with-interpolatedstringhandler.md)
- Static inspection finds that the shown modern handler's AppendLiteral calls itself rather than the inner handler, contradicting the prose's delegation claim and causing unbounded recursion if invoked. The minimal illustrative handler also has a constructor name that does not match its type. These examples are not safe executable guidance as captured. confidence: 1 source, last-confirmed 2026-11-25 (archived capture reviewed; no live refresh). [captured source](../raw/2026-11-25-rss-invariant-culture-string-interpolation-with-interpolatedstringhandler.md)

### Explicit relationships

Culture-stable output depends-on explicit formatting policy; custom handlers depend-on correct forwarding and target-specific tests. See [[api-testing-and-verification]].

### Decision and quality notes

Flagged source quality: recursive method and constructor mismatch. Preserve raw text unchanged; prefer the documented built-in API path pending corrected, compiled samples. No custom handler implemented or benchmark run. This is a source defect, not a previously published wiki claim requiring supersession. Source-specific claims remain provisional; related vendor captures and derived queries add no independent support. Open question: Which corrected multi-target interpolation sample compiles and verifies literal forwarding, culture, formatting/alignment, nulls and allocations without the captured recursion/constructor defects? See [[indexes/gaps]].


## 2026-11-27: Union JSON classification is part of the wire contract

### Typed entities

library: System.Text.Json; project: C# 15; concept: JsonUnionTypeStructuralClassifier; concept: closed hierarchy; concept: source generation; file: raw/2026-11-26-web-serialize-union-types-with-system-text-json.md.

### Claims and evidence

- The documentation describes .NET 11 serializing the active C# union case without a wrapper/discriminator and classifying incoming tokens by compatible cases. Web number-from-string defaults can make int/string alternatives ambiguous before either case is parsed. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-web-serialize-union-types-with-system-text-json.md)
- Structural classification uses recognized root property names and required/unmapped-member rules, not values or nested contents. Ambiguous/empty candidates, overlapping contracts and several nested/polymorphic/non-POCO combinations are rejected; reference preservation is unsupported in this path. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-web-serialize-union-types-with-system-text-json.md)
- A custom classifier can be registered through contract metadata, per-union attributes, options or source generation, with contract configuration taking precedence. Nullable cases and default no-active-case values have distinct null behavior; controlled object contracts may instead use an explicitly configured discriminator on a closed hierarchy. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-26-web-serialize-union-types-with-system-text-json.md)

### Explicit relationships

Union deserialization depends-on token and shape classification; wire evolution uses explicit compatibility tests. See [[csharp-memory-safety-and-unsafe-code]].

### Decision and quality notes

Official archived guide with unknown publication date; no sample compiled or JSON round trip executed. Related Microsoft pages are correlated documentation, not independent empirical validation. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which pinned JSON/source-generation corpus verifies web numeric strings, overlapping/required properties, null/default cases, classifier precedence and discriminator evolution? See [[indexes/gaps]].


## 2026-11-27: EF11 migration review must protect data and provider-specific behavior

### Typed entities

project: EF Core 11; library: Microsoft.Data.SqlClient 7; library: Microsoft.Data.Sqlite 11; project: Cosmos DB; concept: split-query concurrency; concept: provider migration; file: raw/2026-11-27-web-breaking-changes-in-ef-core-11-ef11.md.

### Claims and evidence

- The breaking-change capture says Cosmos no longer round-trips unmapped document properties, removes the raw JObject shadow property and synchronous I/O escape hatch, and changes generated composite IDs and undefined projection behavior. Preserving old ID escaping retains its collision risk; read/save round trips and existing key reachability require explicit migration evidence. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-web-breaking-changes-in-ef-core-11-ef11.md)
- SQL Server guidance moves the default compatibility to 160 and SqlClient to 7 with separate Azure authentication dependencies. Other documented changes include explicit EF Design references, changed build-generation properties and new migration class names, vector values requiring explicit projection, explicit primitive-collection configuration and owned-instance sharing checks. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-web-breaking-changes-in-ef-core-11-ef11.md)
- The source describes split-query correlation exceptions on concurrent modification and retry or transaction approaches. Its unconditional single-query consistency wording is too broad: query count alone does not establish snapshot isolation. Its combined integer/decimal truncation wording likewise needs type-specific checks rather than a blanket decimal rule. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-web-breaking-changes-in-ef-core-11-ef11.md)
- Microsoft.Data.Sqlite changes are separate from EF runtime targeting: the capture states net10.0-only Sqlite packages, discontinued bundle configurations and removed legacy UWP/Xamarin native targets. Encryption/provider replacement needs explicit native initialization, compatibility and license review rather than copying package examples blindly. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-web-breaking-changes-in-ef-core-11-ef11.md)

### Explicit relationships

Safe upgrades depend-on provider/data contracts and actual dependency graphs; query consistency depends-on transaction isolation. See [[dotnet-dependency-security-and-nuget]], [[cloud-data-platforms-and-analytics]] and [[agentic-retrieval-and-search]].

### Decision and quality notes

Official capture has unknown publication date, a July update label despite later examples, and a still-future vector opt-in note. Flagged overbroad numeric/isolation wording; no sample compiled, database modified, analyzer suppressed or package upgraded. The existing November release evidence remains the release-stage authority. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which provider-specific upgrade corpus verifies Cosmos unknown-field/key preservation, SQL authentication/compatibility, vector projection, concurrent split reads, numeric target types and encrypted/native SQLite recovery? See [[indexes/gaps]].


## 2026-11-27: DevFlow experimental tooling needs release-build and platform checks

### Typed entities

project: .NET MAUI DevFlow; library: Microsoft.Maui.DevFlow.Agent; project: .NET MAUI CLI; concept: broker; concept: in-app HTTP agent; concept: Blazor CDP; file: raw/2026-11-27-web-devflow-overview.md.

### Claims and evidence

- The overview explicitly labels DevFlow experimental and separates an in-process HTTP inspection/interaction agent, the maui CLI and a background discovery/port broker. The feature set includes tree/screenshots, interaction, profiling, app-file access, Blazor CDP and MCP tooling. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-web-devflow-overview.md)
- Its platform table lists Mac Catalyst, iOS Simulator and Linux/GTK as supported, with Android and Windows still in progress. A driver package mentioning those platforms does not override the narrower agent status; this is not physical iPhone acceptance. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-web-devflow-overview.md)
- The example guards agent registration with DEBUG and distinguishes current GTK4 packages from superseded backend names. That guard is a registration boundary, not proof that package binaries or every listener/CDP surface are absent from release artifacts; package and release inspection remain separate. confidence: 1 source, last-confirmed 2026-11-27 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-27-web-devflow-overview.md)

### Explicit relationships

Inspection uses an in-app agent and discovery broker; secure adoption depends-on debug/release separation and actual platform support. See [[mcp-tool-governance-and-app-surfaces]].

### Decision and quality notes

Official experimental overview with mixed-version links and an unpinned prerelease install example. No CLI installed, app inspected or platform capability tested; no universal device-driver support inferred. Source-specific claims remain provisional; repeated reports, recaptures and derived queries add no independent support. Open question: Which pinned platform/debug-release matrix verifies broker discovery, loopback/auth boundaries, listener/CDP absence in release, private-data filtering and current GTK package compatibility? See [[indexes/gaps]].


## 2026-11-28: SQL Server full-text setup and ranked queries are separate provider contracts

### Typed entities

project: EF Core 11; project: SQL Server; concept: full-text catalog; concept: full-text key index; concept: ranked table-valued function; file: raw/2026-11-28-web-full-text-search-in-the-sql-server-ef-core-provider.md.

### Claims and evidence

- The captured provider guide introduces model/migration management for full-text catalogs and indexes in EF Core 11. It requires a unique, non-null, single-column key index; language, change tracking and catalog accent settings are separate configuration. Earlier versions use explicit migration SQL with transaction suppression. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-web-full-text-search-in-the-sql-server-ef-core-provider.md)
- FreeText/Contains predicates filter, while FreeTextTable/ContainsTable return keys/ranks for relevance ordering and support topN/language choices. The examples show both explicit key joins and value projections; generic key types, translated SQL and result shapes require verification against the pinned package rather than inferred interchangeability. confidence: 1 source, last-confirmed 2026-11-28 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-28-web-full-text-search-in-the-sql-server-ef-core-provider.md)

### Explicit relationships

Ranked lexical search depends-on full-text infrastructure and matching key types; hybrid fusion uses separately ordered result lists. See [[agentic-retrieval-and-search]].

### Decision and quality notes

Official archived documentation, no SQL migration/query run. Table-level performance advice is qualitative and version-dependent; lexical Rank is not an ordinal rank for reciprocal rank fusion. Source-specific claims remain provisional; repeated captures and derived queries add no independent support. Open question: Which pinned SQL/EF fixture verifies catalog/index up/down migrations, unique key types, language/change tracking, result-shape translation, topN ordering and rollback behavior? See [[indexes/gaps]].


## 2026-11-30: Options lifetime and asynchronous startup validation are separate paths

### Typed entities

project: ASP.NET Core 11; library: IOptions; library: IOptionsSnapshot; library: IOptionsMonitor; library: IAsyncValidateOptions; concept: startup validation; file: raw/2026-11-30-web-options-pattern-in-asp-net-core.md.

### Claims and evidence

- The captured guide distinguishes singleton IOptions, scoped per-request IOptionsSnapshot and singleton IOptionsMonitor with reload/notification support. Named options are case-sensitive; binding, post-configuration and validation are separate steps. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-web-options-pattern-in-asp-net-core.md)
- Its ASP.NET Core 11 section describes asynchronous validation during host StartAsync with ValidateOnStart. Synchronous options access, factories and monitor reloads do not invoke async validators; cancellation and separate synchronous behavior need an explicit contract. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-web-options-pattern-in-asp-net-core.md)
- The dedicated validator sample requires Key3 greater than Key2 but rejects only Key3 less than Key2, incorrectly accepting equality, and passes a null-forgiven string to Regex.Match. It also contains a mismatched options-type registration in one variant; these are documentation sample defects, not ready-to-use validators. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-web-options-pattern-in-asp-net-core.md)

### Explicit relationships

Configuration safety depends-on lifetime-compatible consumers and correctly timed validation; startup async checks do not validate every later reload. See [[microsoft-dotnet-ai-stack]].

### Decision and quality notes

Official capture includes mutually inconsistent version/support banners; do not infer lifecycle support from that boilerplate. Source-level API observations require a pinned SDK check; no build, DI resolution or reload test was run. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which pinned options fixture verifies scoped/singleton use, named reloads, startup cancellation, async-versus-sync validation and null/equality boundaries in corrected validator registrations? See [[indexes/gaps]].


## 2026-11-30: Process.RunAsync is an exit-status API with explicit cancellation

### Typed entities

project: .NET 11; library: System.Diagnostics.Process; library: ProcessExitStatus; concept: process cancellation; concept: standard handles; file: raw/2026-11-30-web-process-runasync-method-system-diagnostics.md.

### Claims and evidence

- The captured API reference describes ProcessStartInfo and filename/argument-list overloads returning Task<ProcessExitStatus>. It states cancellation kills the process, and marks iOS/tvOS unsupported; it does not document process-tree termination guarantees here. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-web-process-runasync-method-system-diagnostics.md)
- The filename overload inherits parent standard handles by default; silent=true redirects input/output/error to the null device. The ProcessStartInfo overload rejects legacy RedirectStandardInput/Output/Error settings, so this method is not interchangeable with output-capture helpers. confidence: 1 source, last-confirmed 2026-11-30 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-11-30-web-process-runasync-method-system-diagnostics.md)

### Explicit relationships

Correct subprocess execution depends-on argument handling, cancellation and the appropriate handle/capture API. See [[ai-agent-harnesses]].

### Decision and quality notes

Official net-11.0 API capture retains a prerelease disclaimer. No subprocess was launched, output captured or child-tree behavior tested; exact installed runtime behavior remains a separate check. Source-specific observations remain provisional; repeated captures and derived queries add no independent support. Open question: Which pinned OS/runtime fixture verifies argument boundaries, cancellation/child lifetime, inherited versus null handles, nonzero exits and rejection of legacy redirection flags? See [[indexes/gaps]].


### 2026-11-30 source-internal resolution: strict options ordering

Preserved conflicting sample behavior: the dedicated validator rejects only `Key3 < Key2`, allowing equality, while its error text and the earlier delegate require `Key3 > Key2`.

superseded-by: [strict ordering interpretation](#resolution-2026-11-30-options-order); timestamp: 2026-11-30T16:16:54-05:00; reason: The explicit invariant and earlier greater-than delegate agree; the later less-than-only rejection is an inconsistent sample, not a change in the intended rule.

<a id="resolution-2026-11-30-options-order"></a>

Selected interpretation: a validator enforcing strict greater-than must also reject equality. confidence: 1 source, last-confirmed 2026-11-30 (source-internal comparison, not a runtime fix). [captured guide](../raw/2026-11-30-web-options-pattern-in-asp-net-core.md)


## 2026-12-02: Chained empty configuration becomes a present overriding value in .NET 11

### Typed entities

project: .NET 11; library: ChainedConfigurationProvider; library: IConfiguration; concept: empty versus missing configuration; file: raw/2026-12-01-web-empty-strings-in-chained-configuration-override-earlier-providers.md.

### Claims and evidence

- The captured compatibility guide says AddConfiguration now reports an empty string as found, overriding earlier outer providers and making an empty-valued section exist. Binding that empty value over a numeric setting can fail instead of falling back. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-web-empty-strings-in-chained-configuration-override-earlier-providers.md)
- Null handling in the chained IConfiguration indexer remains unchanged: null cannot be distinguished from a missing value there. Applications relying on the prior fallback must remove/normalize the empty key or represent absence; the guide provides no compatibility switch. confidence: 1 source, last-confirmed 2026-12-02 (complete archived capture reviewed; no live refresh). [captured source](../raw/2026-12-01-web-empty-strings-in-chained-configuration-override-earlier-providers.md)

### Explicit relationships

Configuration precedence depends-on presence semantics and provider order; typed binding uses the effective value.

### Decision and quality notes

Official archived compatibility guide; no local upgrade or runtime test. Keep the narrow chained-provider null rule separate from .NET 10 direct-provider null preservation. Source-specific claims remain provisional; recaptures and derivative queries add no independent support. Open question: Which pinned runtime/provider matrix verifies missing, null, empty and numeric binding behavior with the actual registration order? See [[indexes/gaps]].

## Missing TLS intermediates during client authentication

Microsoft documents that .NET 11 SslStream disables AIA downloads by default when a TLS server validates a client certificate without a custom chain policy. A missing intermediate can cause handshake failure. Validation then depends on the chain sent by the client or intermediates available to the server. An explicit chain policy retains its configured download behavior. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-03-web-sslstream-server-side-aia-certificate-downloads-disabled-by-default.md)

Entities: SslStream (library), AIA retrieval and client certificate validation (concepts).

Evidence limit: The change is scoped to server-side client-certificate validation. The capture supplies no evidence about a particular deployment’s certificate chain.

## CRC32 mismatch when reading a ZIP entry

Microsoft documents that .NET 11 validates an entry’s CRC32 when reading ZIP data. A mismatch with the stored checksum causes InvalidDataException. Code that consumes untrusted archives depends on handling read failures before accepting the extracted result. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-web-crc32-validation-added-when-reading-zip-archive-entries.md)

Entities: System.IO.Compression (library), CRC32 (concept).

Evidence limit: The check detects a checksum mismatch. It supplies no evidence of who produced the archive.

## Ignored configuration load failures and notifications

Microsoft documents that in .NET 11 an ignored file load failure no longer causes OnReload or fires the reload token. Code that must observe that failure uses the OnLoadException callback. A successful load still has its own notification path. confidence: 1 source, last-confirmed 2026-12-04 (archived capture). [Archived source](../raw/2026-12-04-web-fileconfigurationprovider-doesn-t-raise-reload-token-after-ignored-loa.md)

Entities: FileConfigurationProvider (library), reload token (concept).

Evidence limit: This concerns an ignored load exception in the file provider. It does not establish timing or ordering across other providers.

## Which SDK runs dnx

Microsoft lists SDK 10.0.302, 10.0.400 and .NET 11 for a script change. The `dnx` and `dnx.cmd` launchers use the SDK list to select the newest installed SDK directly. Explicit `dotnet dnx` still uses the muxer and the working directory’s `global.json` selection. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-07-web-dnx-scripts-bypass-global-json-sdk-selection.md)

Entities: .NET SDK (project), global.json (file), SDK selection (concept).

Record the entry point as well as the repository pin when reproducing a tool failure. See [[microsoft-dotnet-ai-stack]].

## December servicing beyond the shared framework

Microsoft’s December 8 bulletin lists 10.0.16 and 11.0.1. It calls for explicit updates to Microsoft.AspNetCore.Grpc.JsonTranscoding, System.Security.Cryptography.Cose and System.Net.Http.WinHttpHandler followed by a rebuild and redeployment. The bulletin lists the NuGet client issue for the .NET 10 SDK only. Remediation of the three libraries depends on updating the application packages. confidence: 1 source, last-confirmed 2026-12-15 (archived capture). [Archived source](../raw/2026-12-15-rss-dotnet-december-2026-servicing.md)

Entities: .NET 10 and 11 (projects), NuGet (project), package servicing (concept).

Check resolved package versions alongside runtime and build image inventories. The bulletin cannot establish deployment status.

Three Microsoft publications place the end of .NET 8 and 9 support on November 10, 2026. The December bulletin confirms that servicing ended. This strengthens the lifecycle date only. confidence: 3 sources, last-confirmed 2026-12-15 (one publisher). [July notice](../raw/2026-07-04-web-net-8-and-net-9-will-reach-end-of-support-on-november-10-2026-net-blog.md) · [November release](../raw/2026-11-11-rss-announcing-net-11.md) · [December bulletin](../raw/2026-12-15-rss-dotnet-december-2026-servicing.md)

## Testing a component before the dataset grows

A Visual Studio article uses Blazor grids, invoice exports and booking calendars to illustrate three design choices. Test remote paging and filtering with realistic data, prepare report calculations once for multiple formats and enforce edit permissions and booking conflicts on the server. confidence: 1 source, last-confirmed 2026-12-17 (archived capture). [Source](../raw/2026-12-17-rss-dotnet-application-design-for-growth.md)

Entities: Blazor (project), Syncfusion Blazor DataGrid (library), server-side validation (concept).

Keep business rules fixed when changing the renderer. Compare totals across PDF and spreadsheet output and replay an unauthorized edit outside the grid. The article promotes a component vendor and supplies no comparative benchmark. See [[api-testing-and-verification]].

## Locating an image after a local SDK publish

Microsoft’s .NET 11 compatibility note says automatic local container publishing probes `wslc` first on Windows and Apple’s `container` first on macOS. The native tool and service must be available. Docker and Podman remain fallbacks.

Entities: .NET SDK (project), LocalRegistry (concept), local image destination (decision).

If a successful build leaves the expected store empty, inspect the store selected by the SDK. Where a later step uses a particular runtime, set `LocalRegistry` explicitly to `Docker`, `Podman`, `Wslc` or `MacOSContainer` as appropriate. This change concerns loading local images.

confidence: 1 source, last-confirmed 2026-12-19 (archived capture). [Source](../raw/2026-12-19-web-dotnet-sdk-local-container-runtime.md)

Earlier claim · With LocalRegistry unset, the SDK selected between Docker and Podman.

> superseded-by: [Detailed evidence](../raw/2026-12-19-web-dotnet-sdk-local-container-runtime.md) · 2026-12-19T09:07:20-05:00 · The .NET 11 compatibility note changes the automatic probe order on Windows and macOS when the native service is available.

## Validating sign-in age in ASP.NET Core 11

Starting in .NET 11 RC 2 the OpenID Connect handler uses the effective `max_age` after `OnRedirectToIdentityProvider` to check signed `auth_time` in every applicable ID token. Missing, fractional or string values fail. The handler accepts an age up to `max_age` plus clock skew and a future time up to the skew allowance, including both boundaries. Requests without `max_age` gain no new check.

Entities: ASP.NET Core (project), OpenID Connect (concept), authentication freshness (concept).

Test both tokens in hybrid flows, including times just inside and outside each boundary. For pushed requests, set the age before the push. The check trusts the provider’s assertion and leaves refresh redemption and local cookie lifetime unchanged.

confidence: 1 source, last-confirmed 2026-12-20 (archived capture). [Source](../raw/2026-12-20-web-aspnet-oidc-authentication-freshness.md)

Earlier claim · The handler forwarded `max_age` without comparing it with the returned authentication time.

> superseded-by: [Detailed evidence](../raw/2026-12-20-web-aspnet-oidc-authentication-freshness.md) · 2026-12-20T09:05:30-05:00 · The compatibility note dates the new check to RC 2 and limits it to requests that include an age limit.

## Finding initialization assumptions after a mobile upgrade

Microsoft’s .NET 11 note specifies that mobile development uses CoreCLR on Android, iOS, tvOS and Mac Catalyst. Setting `UseMonoRuntime=true` causes NETSDK1242. Tools that look for Mono in packages, diagnostic events or stack frames may miss CoreCLR. The [Preview 6 note](../raw/2026-09-20-web-dotnet-maui-coreclr-migration-validation.md) already retired the earlier MAUI fallback.

Entities: CoreCLR (project), Mono (project), static initialization (concept).

For a type marked `beforefieldinit`, creating an instance can leave a static initializer pending until field access. `readonly` does not force earlier execution. Where construction requires that side effect, test the first instance in a fresh process and consider an explicit static constructor. An earlier static reference may still initialize the type first.

confidence: 1 source, last-confirmed 2026-12-20 (archived capture). [Source](../raw/2026-12-20-web-dotnet-mobile-coreclr-migration.md)

Earlier claim · Supported .NET 10 mobile projects used Mono by default and could select it explicitly.

> superseded-by: [Detailed evidence](../raw/2026-12-20-web-dotnet-mobile-coreclr-migration.md) · 2026-12-20T09:05:30-05:00 · The release compatibility note specifies a build error for that setting on the four listed .NET 11 targets. The .NET 10 behavior remains historical.

## Discarding camera results after a preview restarts

CameraView v9 requires Microsoft.Maui.Controls 11.0.10 or later. Shared analysis borrows one frame at a time on a background thread and can skip frames while busy. Stocktake copies luminance pixels and checks session identity again when the UI receives a decoded value. A changed scenario takes effect on the next session.

Entities: CommunityToolkit.Maui.Camera (library), Stocktake (project), frame lifetime (concept).

Restart the preview with a queued result and confirm it cannot select the previous item. Check the saved image separately. The viewfinder uses PreviewEffect, while PhotoEffect processes stills. The sample leaves EXIF-rotated photos unchanged even above its 1,024-pixel resize target.

confidence: 1 source, last-confirmed 2026-12-23 (maintainer walkthrough). [Source](../raw/2026-12-23-rss-dotnet-maui-cameraview-frame-analysis.md)

## Avoiding work when a log level is disabled

Microsoft lists CA1873 as a suggestion under the default .NET 10 and 11 analysis levels. A .NET 10 SDK project pinned to analysis level 8 or 9 can miss it. The caller evaluates arguments before the logger can check the level.

Entities: CA1873 (concept), Microsoft.Extensions.Logging (library), log level guard (decision).

Relationship: Log level guard uses IsEnabled.

Guard an expensive join with `IsEnabled` at the matching level, or pass existing values to a generated logging method as the example does. Moving the join into the argument list of a generated method still evaluates it. Count calls with the level disabled, then enable it and compare the rendered event and structured fields.

confidence: 1 source, last-confirmed 2026-12-24 (Microsoft analyzer reference, no local cost measurement). [Source](../raw/2026-12-24-web-dotnet-ca1873-expensive-logging.md)

## Choosing the runtime that starts an Aspire container

Microsoft describes Aspire probing Docker, Podman and then WSLc. The same AppHost can launch PostgreSQL and Redis on all three. The guide lists WSLc as a Windows CLI without a Docker API or Compose support. A successful AppHost launch leaves tools that require those interfaces untested.

Entities: Aspire (project), Podman (project), WSLc (project), runtime selection (decision).

Relationship: Aspire uses the first running engine in its detection order unless configured explicitly.

Check the selection with `aspire doctor`. If another step loads an image locally, compare its destination with the runtime that starts the container.

confidence: 1 source, last-confirmed 2026-12-25 (Microsoft walkthrough, version sensitive). [Source](../raw/2026-12-25-rss-aspire-podman-wslc.md)

### When a local image appears to be missing

The .NET 11 SDK can choose WSLc first on Windows for local publishing even when Aspire chooses Docker to run the app. The two orders describe different operations. Check both stores before rebuilding. Pin `LocalRegistry` for the SDK and `ASPIRE_CONTAINER_RUNTIME` for Aspire where the steps need to agree. See [[dotnet-runtime-and-mobile-2026#Locating an image after a local SDK publish]].

confidence: 2 sources, last-confirmed 2026-12-25 (inference from separate Microsoft guides). [SDK](../raw/2026-12-19-web-dotnet-sdk-local-container-runtime.md) and [Aspire](../raw/2026-12-25-rss-aspire-podman-wslc.md).

## Checking redaction rules against emitted fields

Microsoft describes erasure as the default fallback for classified data without a matching rule. For application logs, register the provider, enable redaction in logging and classify the fields. Test the configured rule, an unmatched classification and an unclassified control with synthetic values.

Entities: Microsoft.Extensions.Compliance.Redaction (library), data classification (concept), fallback redactor (concept).

Relationship: Redactor selection uses the classification set.

Inspect structured fields as well as rendered text. The guide marks HmacRedactor experimental and scopes correlation by key ID. Keep key material outside examples and check the installed package before relying on this API.

confidence: 1 source, last-confirmed 2026-12-25 (Microsoft guide dated August 2025, inconsistent examples). [Source](../raw/2026-12-25-web-dotnet-data-redaction.md)

Earlier claim · The guide presents its literal JSON key as usable configuration and illustrates a five-character mask.

> superseded-by: [Detailed evidence](../raw/2026-12-25-web-dotnet-data-redaction.md) · 2026-12-25T09:06:08-05:00 · The literal is 36 characters while the guide requires at least 44 Base64 characters. The custom redactor returns a four-character constant. Prefer the stated key requirement and the implemented mask length over those examples.

## Auditing outgoing HTTP logs by client

Microsoft describes a global registration for factory clients and a builder overload for one client. Extended logging replaces existing client loggers. The documented defaults use strict route parameter redaction, leave bodies off and select no headers or query parameters. Query selection is marked experimental.

Entities: Microsoft.Extensions.Http.Diagnostics (library), IHttpClientFactory (concept), client scope (decision).

Relationship: Extended client logging depends-on a registered redactor provider.

Configure one named client and compare it with an untouched control. Inspect structured tags on success and failure, including custom enrichment. Verify required diagnostics survive logger replacement. A byte cap limits buffering but cannot make the captured prefix safe.

confidence: 1 source, last-confirmed 2026-12-25 (Microsoft guide dated February 2026). [Source](../raw/2026-12-25-web-dotnet-http-client-logging.md)

### Checking privacy at the destination

A masked route alone cannot establish that an exported event is safe. Send different synthetic markers in a route, a classified field and an exception. Search the structured log and the exported trace event independently. See [[opentelemetry-genai-observability-and-ecosystem#Checking HTTP telemetry after an ASP.NET Core 11 upgrade]].

confidence: 3 sources, last-confirmed 2026-12-25 (reinforced inspection practice across three Microsoft documents). [Redaction](../raw/2026-12-25-web-dotnet-data-redaction.md), [client logging](../raw/2026-12-25-web-dotnet-http-client-logging.md) and [server telemetry](../raw/2026-12-24-web-aspnet-core-11-otel-http-tags.md).

## Testing the instant an entry expires

Microsoft’s sample cache accepts an entry only while UTC now is strictly earlier than expiry. Its test jumps from insertion to one minute past expiry. That test would also pass if the comparison incorrectly allowed equality.

Entities: Microsoft.Extensions.TimeProvider.Testing (library), FakeTimeProvider (concept), cache expiry (concept).

Relationship: The sample cache uses the injected TimeProvider for both insertion and lookup.

Start at a fixed UTC instant. Read one tick before the deadline, advance one tick and read again. Expect a hit followed by a miss. Run a separate case past the deadline. Bind delays and timers to the same provider and dispose timers after the test.

confidence: 1 source, last-confirmed 2026-12-26 (Microsoft sample, equality follows from its comparison). [Source](../raw/2026-12-26-web-dotnet-fake-time-provider-tests.md)

## Diagnosing state shared by factory clients

Microsoft describes a separate dependency injection scope for each pooled handler. Multiple requests can share that scope and its cookies. A singleton holding a typed client can retain an old handler across DNS changes. A second plain registration can disconnect a typed client from its configured name.

Entities: IHttpClientFactory (concept), HttpRequestMessage.Options (concept), typed client registration (decision).

Relationship: IHttpClientFactory uses a handler scope that can span multiple incoming requests.

Pass request-specific values with the message. Reuse one handler across two synthetic callers and check for carryover. Resolve typed clients through the real container and verify the intended base address for each. For HTTP/1.1 bursts, measure connections per handler before setting a limit.

confidence: 1 source, last-confirmed 2026-12-26 (Microsoft troubleshooting guide, factory-created clients only). [Source](../raw/2026-12-26-web-dotnet-httpclientfactory-troubleshooting.md)

## Choosing what a full channel discards

For a full bounded channel in default `Wait` mode, `WriteAsync` waits for room and `TryWrite` immediately returns false. `DropWrite` discards the incoming item. `DropNewest` evicts the newest buffered item and `DropOldest` evicts the oldest. The `itemDropped` callback can identify the lost item.

Entities: System.Threading.Channels (library), backpressure (concept), writer completion (concept).

Relationship: Loss behavior depends-on the full mode. Normal shutdown with multiple writers uses a single completion signal after the last producer finishes.

Fill a two-slot channel with A and B and submit C. Expect A/B for DropWrite, A/C for DropNewest and B/C for DropOldest. Drain the retained items with `ReadAllAsync` after completion.

confidence: 1 source, last-confirmed 2026-12-28 (Microsoft API guidance, expected sequences assume no concurrent reads). [Source](../raw/2026-12-28-web-dotnet-channels-backpressure.md)

### Reading after normal writer completion

- The overview says that using a closed channel always throws. [Archived overview](../raw/2026-12-28-web-dotnet-channels-backpressure.md#bounding-strategies)
- superseded-by: [[dotnet-runtime-and-mobile-2026#Draining a completed channel]] · 2026-12-28T09:04:15-05:00. The same guide’s method descriptions and finite producer example distinguish writer completion from an empty, closed read.

#### Draining a completed channel

On normal completion, let readers consume the remaining items. `ReadAllAsync` ends after the buffer drains. A subsequent `ReadAsync` on the drained channel can throw `ChannelClosedException`. Test faulted completion separately.

confidence: 1 source, last-confirmed 2026-12-28 (method-specific guidance takes precedence over the general note). [Consumer examples](../raw/2026-12-28-web-dotnet-channels-backpressure.md#consumer-patterns) and [multiple producers](../raw/2026-12-28-web-dotnet-channels-backpressure.md#multiple-producers-and-consumers).

## Guarding expensive log arguments

Microsoft recommends `ILogger<T>` for a single emitting class and `ILoggerFactory` when helpers need distinct categories. A generated logging method can check the level only after the caller evaluates its arguments.

Entities: Microsoft.Extensions.Logging (library), logger category (concept), source generation (concept).

Relationship: Avoiding a costly lookup depends-on placing `IsEnabled` before computing the argument. A generated method with `SkipEnabledCheck` relies on the caller for that guard.

Disable the level and count calls to the expensive lookup. Enable it again and verify the category and structured fields. Keep the guard with the lookup when extracting helpers.

confidence: 1 source, last-confirmed 2026-12-28 (Microsoft library guidance, no performance measurement). [Source](../raw/2026-12-28-web-dotnet-library-logging.md)

## Checking structured fields that disappear from log text

The .NET logging generator matches template names to arguments without regard to case or parameter order. An unmatched ordinary parameter can trigger `SYSLIB1015` and survive in structured state even when the formatted message omits it. The first exception parameter has a dedicated role.

Entities: Microsoft.Extensions.Logging (library), LoggerMessageAttribute (concept), structured log state (concept).

Relationship: Safe output depends-on classification, configured redactors and inspection of the provider’s emitted fields.

Use a synthetic private marker and inspect both the message and enumerated state. Verify the declared event ID and category alongside redaction. For disabled events see [[dotnet-runtime-and-mobile-2026#Guarding expensive log arguments]].

confidence: 1 source, last-confirmed 2026-12-29 (Microsoft generator guide, provider output untested). [Source](../raw/2026-12-29-web-dotnet-compile-time-logging.md)

> The sample JSON shows event ID 13 for a method declared with ID 10.
>
> superseded-by: [The method declaration](../raw/2026-12-29-web-dotnet-compile-time-logging.md#case-insensitive-template-name-support) · 2026-12-29T09:04:25-05:00 · Use 10 as the expected ID for that declaration. The attribute defines the event and the displayed JSON contradicts it. The capture gives no evidence of automatic renumbering.

## Choosing when an HTTP connection should refresh

Each factory call creates a client that stays attached to its handler. After the handler’s reuse window expires, new clients can pick up a replacement. Existing clients keep their handler. The guide also describes setting `PooledConnectionLifetime` on `SocketsHttpHandler` to rotate connections independently of handler replacement.

Entities: Microsoft.Extensions.Http (library), SocketsHttpHandler (concept), connection lifetime (decision).

Relationship: A singleton using a named client can request fresh clients from the factory. A retained client’s DNS refresh depends-on opening new connections.

Switch a test hostname between two endpoints. Compare a captured typed client, newly requested named clients and an explicitly bounded connection pool. Choose the interval from observed routing needs. The two-minute connection example is illustrative. See [[dotnet-runtime-and-mobile-2026#Diagnosing state shared by factory clients]].

confidence: 1 source, last-confirmed 2026-12-29 (Microsoft factory guide, no timing guarantee for DNS convergence). [Source](../raw/2026-12-29-web-dotnet-httpclient-factory-lifetimes.md)

Both Microsoft guides warn that pooled handler state can cross incoming request boundaries. Keep request data outside the pool and test with two distinct callers, including after handler replacement.

confidence: 2 sources, last-confirmed 2026-12-29 (two Microsoft guides). [Factory lifetimes](../raw/2026-12-29-web-dotnet-httpclient-factory-lifetimes.md) and [troubleshooting](../raw/2026-12-26-web-dotnet-httpclientfactory-troubleshooting.md).

## Finding who owns a disposable service

The built-in .NET container retains a disposable transient until its resolving scope ends. Repeated root resolutions can therefore retain instances until shutdown. An instance constructed by the caller and supplied directly to `AddSingleton` remains the caller’s disposal responsibility.

Entities: Microsoft.Extensions.DependencyInjection (library), captive dependency and disposal ownership (concepts).

Relationship: Cleanup depends-on who created the object and where it was resolved. A singleton that captures a scoped dependency extends its effective lifetime when validation permits resolution.

Enable scope validation. Count disposal after two short scopes and at shutdown. Include a separately constructed singleton as a control. For early release, test an explicitly owned factory result. Leave injected dependencies to their owner.

confidence: 1 source, last-confirmed 2026-12-30 (Microsoft DI guidelines, built-in container only). [Source](../raw/2026-12-30-web-dotnet-dependency-injection-lifetimes.md)

## Distinguishing an attempt timeout from a retry budget

Microsoft’s keyed Polly example adds retry before a 1.5-second timeout and handles `TimeoutRejectedException`. The timeout applies to each attempt. Three allowed retries permit up to four executions. The example configures no overall deadline.

Entities: Microsoft.Extensions.Resilience and Polly (libraries), attempt timeout and operation deadline (concepts).

Relationship: The keyed pipeline uses strategy registration order. Elapsed time depends-on attempts and delays. Check whether the selected handler adds an outer timeout.

Pass cancellation through to the operation and record start times, attempts and final side effects. Simulate a lost response after a write. Verify deduplication before enabling retries for that write.

confidence: 1 source, last-confirmed 2026-12-30 (Microsoft overview, example settings only). [Source](../raw/2026-12-30-web-dotnet-resilience-pipelines.md)

The [standard handler](../raw/2026-10-27-web-build-resilient-http-apps-key-development-patterns.md), [timeout tests](../raw/2026-10-31-web-test-retries-and-timeouts-in-net-apps-that-use-microsoft-extensions-ht.md) and [pipeline overview](../raw/2026-12-30-web-dotnet-resilience-pipelines.md) reinforce checking strategy order before calculating the time budget. The standard HTTP handler’s outer timeout can stop retries before all attempts run.

confidence: 3 sources, last-confirmed 2026-12-30 (reinforced distinction between attempt and operation limits, different configurations).

## Checking what a custom meter reports

A meter groups instruments. The example uses an injected `IMeterFactory` and a singleton helper to increment a counter for each price lookup. The displayed counts split by product ID. The number of series therefore depends on how many distinct tag combinations the app emits.

Choose a counter for requests, an up/down counter for changes in active work and a histogram for durations. Exercise known traffic locally with `dotnet-counters`, then compare the exported names, units and totals. Estimate the number of series before retaining a per-product tag.

See the [observable instrument examples](../raw/2026-09-30-rss-dotnet-observable-instrument-value-contracts.md) for the difference between adding an increment and returning a cumulative count when polled.

Entities: System.Diagnostics.Metrics (library), dotnet-counters (project), tag cardinality (concept).

confidence: 1 source, last-confirmed 2027-01-02 (local demonstration, exporter behavior untested). [Source](../raw/2027-01-02-rss-dotnet-metrics-instrumentation.md)

## Following work past an ASP.NET Core request timeout

The middleware uses an explicit endpoint or default limit. With explicit routing, register `UseRequestTimeouts` after `UseRouting`. When the limit expires, the middleware signals `HttpContext.RequestAborted`. The handler can still produce a response. The documented default is 504 when the timeout exception goes unhandled and the app has produced no response.

Stopping work depends on the handler and downstream calls observing cancellation. Run without a debugger. Compare a cooperative delay with a handler that finishes late. Record cancellation, response and durable effects separately. See [[dotnet-runtime-and-mobile-2026#Distinguishing an attempt timeout from a retry budget]].

Entities: ASP.NET Core (project), RequestAborted (concept), timeout policy (decision).

confidence: 1 source, last-confirmed 2027-01-02 (Microsoft middleware guide, endpoint behavior requires a test). [Source](../raw/2027-01-02-web-aspnet-core-request-timeouts.md)

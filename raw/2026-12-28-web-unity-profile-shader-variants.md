---
source: "https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reducing/shader-variants/shader-how-many-variants"
title: "Check how many shader variants you have"
author: "Unity Technologies"
date_published: "unknown"
date_clipped: "2026-12-28"
category: "Technical Art & Creator Tools"
source_type: "web"
date_updated: "2026-10-30"
additional_categories: ["Game Development / Unity"]
---

# Check how many shader variants you have

Use the shader logging and profiling tools in Unity.

You can use logging and profiling tools to check how many shader variants Unity compiles, and identify ways you can remove ([strip](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reducing/shader-variants/shader-variant-stripping)) variants to improve build times and reduce memory usage. You can do the following:

- [Get a list of shader variants the Editor uses](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reducing/shader-variants/shader-how-many-variants#get-shader-variants-editor-uses)
- [Get a list of shader variants Unity creates at build time](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reducing/shader-variants/shader-how-many-variants#get-shader-variants-unity-creates)
- [Get a list of shader variants Unity compiles at runtime](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reducing/shader-variants/shader-how-many-variants#get-shader-variants-unity-compiles)
- [Check how much memory shaders use at runtime](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reducing/shader-variants/shader-how-many-variants#check-memory-shaders-use-runtime)
- [Highlight missing shaders at runtime](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reducing/shader-variants/shader-how-many-variants#highlight-missing-shaders)

## Get a list of shader variants Unity creates at build time

After you build your project, open the `Editor.log` log file and search for `Compiling shader` to see which variants Unity compiles and strips. For the location of `Editor.log`, refer to [log files](https://docs.unity.com/en-us/engine/6000.3/manual/get-started/project-configuration/log-files).

For example:

```
Compiling shader "Sprites/Default" pass "" (vp)
    Full variant space:         8
    After settings filtering:   8
    After built-in stripping:   4
    After scriptable stripping: 4
    Processed in 0.00 seconds
    starting compilation...
    finished in 0.03 seconds. Local cache hits 0 (0.00s CPU time), remote cache hits 0 (0.00s CPU time), compiled 4 variants (0.09s CPU time), skipped 0 variants
    Prepared data for serialisation in 0.00s
```

If you use the Universal Render Pipeline (URP) or the High Definition Render Pipeline (HDRP), refer to the following:

- [Reducing shader variants in URP](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/built-in/shaders-in-universalrp/shader-stripping)
- [Reduce shader variants](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.0/manual/reduce-shader-variants.html) in HDRP

## Get a list of shader variants Unity compiles at runtime

To get a list of shader variants Unity compiles at runtime, record which pipeline state objects (PSOs) your application uses with the experimental `GraphicStateCollection` API. For more information, refer to [Trace and manage PSO data collections](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reduce-stalling/shader-prevent-stutter/shader-pso-trace-warming/shader-pso-trace).

You can also log compiled shader variants in the **Console** window and in a log file. Follow these steps:

1. Go to **Edit > Project Settings > Graphics**.
2. Under **Shader Loading**, enable **Log Shader Compilation**.
3. When you build your project, enable Development Build in the [build settings](https://docs.unity.com/en-us/engine/6000.3/manual/building-and-publishing/build-settings).
4. In the [Console Window](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-windows-views-reference/console-window/console), select **Editor** and enable **Full Log [Developer Mode Only]**.
5. Start the application you built.

Unity prints a `Compiled shader` message in the Console Window when it compiles a shader for the GPU.

## Check how much memory shaders use at runtime

Use the [Memory Profiler module](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/profiler/visualizing-data/memory/memory) or the [Memory Profiler package](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@1.0/manual/index.html) to check how much memory shaders are using at runtime. If a shader uses a lot of memory, you can experiment with stripping its variants.

## Highlight missing shaders at runtime

In Unity 2022.3 and above, you can force Unity to show a pink error shader during runtime, when a Material tries to use a missing shader variant.

1. Go to **Edit > Project Settings > Player**.
2. Under **Other Settings**, in the **Shader Settings** section, select **Strict shader variant matching**.

You can also enable this in C# scripts using [`strictShaderVariantMatching`](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/playersettings/strictshadervariantmatching).

When you do this, Unity shows a warning in the console with the missing variant and its keywords. You can use this during [stripping](https://docs.unity.com/en-us/engine/6000.3/manual/materials-and-shaders/shaders/shader-troubleshooting/shader-reducing/shader-variants/shader-variant-stripping) to check you don't remove shader variants your project needs.

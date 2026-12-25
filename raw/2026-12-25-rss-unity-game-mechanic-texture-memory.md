---
source: "https://dev.to/gameoptim/3-ways-to-optimize-any-game-mechanic-plus-a-surprise-15-gb-unity-memory-bug-2c14"
title: "3 Ways to Optimize Any Game Mechanic (Plus a Surprise 1.5 GB Unity Memory Bug)"
author: "GameOptim"
date_published: "2026-12-25"
date_clipped: "2026-12-25"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Technical Art & Creator Tools"]
---

# 3 Ways to Optimize Any Game Mechanic (Plus a Surprise 1.5 GB Unity Memory Bug)

Most game optimization advice jumps straight into complex shaders, multithreading, or low-level tricks. In reality, **every optimization is a trade-off**—and reaching for the hardest solution first often adds more complexity than a project needs.

In our latest collaboration with indie developer **Kyle Banks** (creator of *Farewell North* and the upcoming shop-sim horror game *Donut Panic*), he walks through a real, expensive gameplay mechanic and breaks game optimization down into **three simple, repeatable approaches**.

## The Problem: Calculating "Cleanliness" in Real Time

In *Donut Panic*, players physically mop up stains instead of just pressing a button to clean. Rendering the mopped stain via a GPU mask texture is cheap—the real bottleneck is calculating the **cleanliness percentage** against the non-transparent portion of a stain texture (some of which are 4K—around **17 million pixels**).

Here is how Kyle optimized the mechanic without cutting it or over-engineering the codebase.

---

### 1. Do Less Work

Before touching algorithms, ask whether the work needs to happen at all—or at full precision.

- **Trigger only when state actually changes:** Don't recalculate cleanliness every frame. In fact, there's no reason to calculate it *while* the player is actively mopping—wait until they stop.
- **Precompute and cache static data:** Originally, Kyle used raycasts to detect dirty surfaces, which became expensive sorting through dynamic physics objects. By precomputing and serializing cleanable surface bounds in the Unity Editor, runtime checks dropped to simple overlap checks against known dirty surfaces—zero raycasts, zero `GetComponent` calls.
- **Approximate instead of over-computing:** Visuals need 2K–4K textures; cleanliness math does not. Downscaling the calculation to **128×128** cut ~17,000,000 pixel checks down to ~16,000—a **~1,000× reduction** with practically identical gameplay feel.

### 2. Spread Work Out

When work *must* be done, respect your frame budget (16.6 ms at 60 FPS) by keeping player-facing visuals immediate and deferring background work.

- **Time-slice initialization:** First-time surface cleanup allocates textures and buffers. Using Unity **coroutines**, Kyle initializes player-facing feedback immediately and spreads behind-the-scenes setup across subsequent frames.
- **Go async on non-urgent results:** Update the visual stain on the current frame, and let the GPU compute and return the cleanliness score asynchronously over a few frames.
- **Chunk recurring updates:** For background systems (like decorative flocks or NPC pathfinding), split updates across odd/even frames or subsets of entities while interpolating visuals smoothly every frame.

### 3. Do the Same Work More Efficiently (With Eyes Wide Open)

Only when the first two steps aren't enough should you reach for algorithmic rewrites, threading, or GPU compute.

- A naive C# `for` loop over texture pixels is dead simple to maintain, but unshippable in performance.
- Kyle moved the pixel sum to an **HLSL Compute Shader** using **parallel reduction**, returning a single `float` to the CPU.
- **The hidden cost:** Code complexity. Now you're maintaining a second language (HLSL), handling cross-GPU quirks (AMD/NVIDIA/consoles), and dealing with much harder debugging.

### Kyle's Optimization Priority Checklist

1. **Quick wins first:** Reduce GC allocations and remove obvious redundant work.
2. **Do less work:** Lower frequency, precompute/cache, approximate.
3. **Spread work out:** Defer setup, go async, stagger background updates.
4. **Optimize the algorithm last:** Multithreading, compute shaders, and heavy refactors only when necessary.

---

## The Unplanned Catch: 1.5 GB of Textures Sitting in Memory

Knowing *how* to optimize is only half the battle—knowing *where* to optimize matters just as much.

To stress-test the cleaning mechanic beyond basic local checks, Kyle dropped the **GOT Online** Unity SDK into *Donut Panic* (under 5 minutes of setup), set custom targets (**60 FPS** and **4 GB memory**), and uploaded a profiling snapshot.

- **Frame rate:** Averaging a comfortable **~90 FPS** at 1080p.
- **Render textures:** ~1 GB during peak cleaning stress testing (expected).
- **The surprise:** **1.5 GB of standard texture memory**—completely unplanned for the video.

Digging into the snapshot revealed the culprit: a core system held references to `ScriptableObject` definitions for *every readable note in the entire game*, including their 2K/4K textures and localized variants. Kyle had assumed Unity wouldn't allocate graphics memory until those textures were actually rendered—but because the `ScriptableObject` references stayed alive, hundreds of megabytes were loaded across unrelated scenes.

With the GOT Online snapshot saved as a baseline, his next step was clear: migrate those readable assets to **Unity Addressables** and compare the before/after snapshots to verify the fix.

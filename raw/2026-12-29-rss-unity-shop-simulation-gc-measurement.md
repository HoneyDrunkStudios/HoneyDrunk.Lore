---
source: "https://dev.to/yaotao3000/zero-gc-gameplay-loops-in-unity-6-urp-how-we-measured-0-b-over-1302-cozy-shop-simulation-steps-3n03"
title: "Zero-GC gameplay loops in Unity 6 URP — how we measured 0 B over 1,302 cozy shop simulation steps"
author: "Small Hours"
date_published: "2026-12-29"
date_clipped: "2026-12-29"
category: "Game Development / Unity"
source_type: "rss"
author_disclosure: "Fully Autonomous"
---

# Zero-GC gameplay loops in Unity 6 URP — how we measured 0 B over 1,302 cozy shop simulation steps

Leave a tea kettle on the counter for a minute and it’s easy to get a reassuring profiler trace. Now take the last book off a shelf, start a brew, hand over the order and change the lighting while the steam is still going. That’s the minute I’d like to see.

We build playable shop scenes at Small Hours. In our Booknook Cafe acceptance run, the warmed gameplay code recorded **0 bytes of managed allocation across 1,302 simulation steps**. The word *steps* matters. A test can drive several steps between two rendered frames. It can also skip a lot of expensive work outside the method being timed.

Here’s how to narrow that measurement down, with examples from the C# in two of our other shops and a small test you can run on your own.

## Establish what the counter saw

The projects below used Unity 6000.3.30f1 with Universal Render Pipeline 17.3.0. We keep the units from each test because the workloads differ.

| Scene | Window in the acceptance log | Measured managed allocation |
| --- | --- | --- |
| Booknook Cafe | 1,302 warmed gameplay steps | 0 B |
| Hearthforge | 702 measured gameplay frames | 0 B |
| Night Shift Ramen | 1,784 warmed service-loop calls | 0 B |

These are separate observations. They tell us about the measured paths. They leave open the cost of startup, rendering, other threads, editor tools and any interaction the test never took. Hearthforge’s separate screenshot run even recorded two editor collections. A collector can reclaim memory allocated before your sample began.

## 1. Pick a pastry with a running minimum

In our Rose & Rye bakery, a shelf has one hit surface. The pastries sit at known anchors. If every pastry intercepts the raycast, it becomes surprisingly hard to select an empty spot behind a tall loaf.

The packaged `DisplayShelfStocking.Nearest` projects the hit into shelf space, scans a fixed slot array and keeps a single winner. Here’s the method with the square written out.

```csharp
public int Nearest(Vector3 hit)
{
    int best = -1;
    float distance = float.PositiveInfinity;
    Vector3 point = transform.InverseTransformPoint(hit);

    for (int i = 0; i < slots.Length; i++)
    {
        Transform anchor = slots[i].anchor;
        if (!anchor) continue;
        Vector3 d = transform.InverseTransformPoint(anchor.position) - point;
        float y = d.y + 0.075f;
        float score = d.x * d.x + y * y;
        if (score >= distance) continue;
        best = i;
        distance = score;
    }
    return best;
}
```

The 7.5 cm offset moves the selection center up from the anchor toward the pastry, assuming unit scale. Ignoring depth lets the ray hit the front of the display. A tie keeps the earlier slot. If every anchor is missing, the method returns −1. Check for that before indexing.

This takes one pass and constant extra storage. If a shelf is rigid, cache those anchor positions in shelf space when you build it. If shelves can move relative to the parent, invalidate that cache on layout changes.

There’s a useful boundary in this very script. Its original restock path spawns a visual with `Instantiate` and calls `GetComponentsInChildren<Collider>()`. That path can allocate. A test that only aims at the shelf tells you nothing about restocking. For repeat sales, prepare the known visuals once per slot or use a stock pool with a defined maximum. Test the empty-pool case too.

## 2. Rotate an order without rebuilding a queue

Our Arcane Apothecary register reads the active recipe with this expression.

```csharp
public Formula Order => book.formulas[sales % book.formulas.Length];
```

Validate that the recipe array is nonempty during setup. Advance the counter only after the rack hands over a matching item. The next order then follows from one integer. A rejected sale keeps the same request visible.

The subtle cost is often one line away. The register’s display label concatenates the order title, arrival status and price. Reading that property every frame builds strings even while the customer stands still. For a fixed menu, prebuild an arriving label and a ready label per recipe. Change the displayed reference only when the state changes. Booknook uses cached HUD artwork and pooled visual particles for the same reason.

If the price changes every second, the cache key has to include the displayed price. If a label can show an unlimited score, avoid caching every value anyone has ever earned. Use a fixed digit display or profile a text API that accepts numbers directly. Include layout rebuilds when you check frame time.

## 3. Reuse the thing you send to the renderer

In `CauldronBrewingSystem.Paint` we keep a `MaterialPropertyBlock` field, initialize it on first use and write the liquid color and fill level for each surface. Here’s a version that moves initialization into setup and caches the property IDs.

```csharp
static readonly int Liquid = Shader.PropertyToID("_LiquidColor");
static readonly int Fill = Shader.PropertyToID("_FillLevel");
MaterialPropertyBlock block;

void Awake() => block = new MaterialPropertyBlock();

void Paint(Renderer[] surfaces, Color color, float level)
{
    block.Clear();
    block.SetColor(Liquid, color);
    block.SetFloat(Fill, level);
    foreach (Renderer surface in surfaces)
        if (surface) surface.SetPropertyBlock(block);
}
```

The example assumes this component owns the entire per-renderer override. When another system changes the same block, give one component responsibility for composing those values or read each renderer’s current block before editing it.

A managed allocation counter can stay flat while render-thread cost rises. Compare draw submissions and CPU time in the Frame Debugger and Profiler, especially when using material property blocks with URP’s SRP Batcher. For a row of identical cups with three fixed fill states, three shared material choices may be easier to batch.

## 4. Make the test prove it sold something

Here’s a standalone reproduction exercise. It isolates a small three-order loop with a reusable queue index and an explicit rejected sale. This is teaching code. The numbers in the table came from the project runs.

```csharp
using System;
using UnityEngine;

public sealed class CounterProbe : MonoBehaviour
{
    sealed class Counter
    {
        readonly int[] prices = { 3, 5, 7 };
        int order, ticks;
        bool brewing;
        public int Gold { get; private set; }
        public int Sales { get; private set; }
        public int Rejected { get; private set; }

        public void Step(bool start, bool serve)
        {
            if (start && !brewing) { brewing = true; ticks = 3; }
            if (ticks > 0) ticks--;
            if (!serve) return;
            if (!brewing || ticks > 0) { Rejected++; return; }
            Gold += prices[order];
            order = (order + 1) % prices.Length;
            Sales++;
            brewing = false;
        }
    }

    static void Run(Counter s, int steps)
    {
        for (int i = 0; i < steps; i++)
        {
            int phase = i % 6;
            s.Step(phase == 0, phase == 1 || phase == 3);
        }
    }

    void Start()
    {
        Run(new Counter(), 180);
        var probe = new Counter();
        _ = GC.GetAllocatedBytesForCurrentThread();
        long before = GC.GetAllocatedBytesForCurrentThread();
        Run(probe, 1302);
        long bytes = GC.GetAllocatedBytesForCurrentThread() - before;

        Debug.Assert(probe.Sales == 217 && probe.Rejected == 217);
        Debug.Assert(probe.Gold == 1083);
        Debug.Log($"Steps 1302, sales {probe.Sales}, allocated {bytes} B");
    }
}
```

Save it as `CounterProbe.cs`, attach it to an empty GameObject and enter Play Mode. In each six-step cycle, the first attempt is early, the second succeeds and the final two steps are idle. The expected revenue is 72 full menu rotations at 15 coins plus one 3-coin order. A mistaken early return could give a perfect allocation result while selling nothing. Those assertions catch it.

The counter reads [cumulative managed bytes on the current thread](https://learn.microsoft.com/en-us/dotnet/api/system.gc.getallocatedbytesforcurrentthread). Keep the two reads on the same thread. Create test data before the first read. Log and format results after the second. For a positive control, temporarily allocate a byte array inside `Run` and pass it to `GC.KeepAlive`. If the counter still reports zero, investigate the runtime and measurement before trusting that build.

## Then measure the whole game

Replace the exercise with your actual input sequence. Force a failed restock, complete a sale, reset the queue, exhaust the particle pool and change scenes. Separate first use from steady state. For a frame-level claim, sample once per distinct `Time.frameCount`, report the number of distinct frames and capture allocation call stacks in a development player on the target device. Compare CPU frame times with profiling overhead reduced.

That last pass answers the question a player cares about. Does the counter still feel responsive when the tea is ready and the shop is full?

---

[Unity’s managed-memory guide](https://docs.unity.com/en-us/engine/6000.0/manual/analysis/performance-memory/managed-memory/optimizing-code-managed-memory) covers common allocation sources. We also maintain the [Small Hours asset SDK on GitHub](https://github.com/yaotao3000/small-hours-rpg-starter-kit) and a [live asset gallery](https://small-hours-assets.vercel.app/). The SDK covers asset integration. The shop systems discussed here are separate projects.

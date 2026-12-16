---
source: "https://dev.to/moririn/10000-update-calls-in-unity-one-manager-loop-was-28x-faster-and-even-empty-updates-cost-more-47cg"
canonical_url: "https://morilab-garage.com/articles/unity-update-manager/"
title: "10,000 Update() calls in Unity: one manager loop was 2.8x faster, and even empty Updates cost more than the manager"
author: "Masaki Mori"
date_published: "2026-12-15"
date_clipped: "2026-12-16"
category: "Game Development / Unity"
source_type: "rss"
---

# 10,000 Update() calls in Unity: one manager loop was 2.8x faster, and even empty Updates cost more than the manager

When I ask an AI assistant to write enemy movement in Unity, I get something like this:

```
using UnityEngine;

public class Enemy : MonoBehaviour
{
    public Vector3 velocity;

    void Start()
    {
    }

    void Update()
    {
        transform.position += velocity * Time.deltaTime;
    }
}
```

For a single enemy, this is perfectly fine. But with 10,000 enemies, you also have 10,000 `Update` methods.

`Update` isn't an ordinary function call. The engine (the C++ side) calls into each script, one by one, every frame, and each of those calls pays the cost of crossing from native to managed code. I compared that with a single manager whose `Update` moves everyone in a `for` loop.

## The four setups

I placed 10,000 enemies in a scene and moved each one a little every frame.

| Setup | What it does |
| --- | --- |
| Update per enemy | The code above: each enemy moves itself in its own `Update` |
| One manager | Enemies only have `Tick(dt)`. A single manager's `Update` calls every `Tick` in a `for` loop |
| Empty Update left behind | Each enemy has an `Update()` with nothing in it, like a leftover from the script template. Nothing moves |
| No Update | Enemies have no `Update` at all |

The actual work (`transform.position += velocity * dt`) is identical in the first two. The only difference is whether the engine makes 10,000 calls or a C# `for` loop does.

The difference between the last two is **the cost of calling an `Update` that does nothing**.

### Environment

- Unity 6000.6.7f1, Mono player build (release)
- AMD Ryzen 9 3900XT
- Enemies have only a Transform and the script, with no Renderer, to keep rendering out of the numbers
- To get the "Update time per frame", I put one script at the very start of the execution order (`[DefaultExecutionOrder(-32000)]`) and one at the very end (`32000`), and measured the time between them with a `Stopwatch`
- 30 seconds per condition, averaged over 3 runs; all 3 runs showed the same trend
- Positions and velocities use a fixed random seed, so they are the same in every condition

## Results

| Setup | 10,000 enemies | 1,000 enemies |
| --- | --- | --- |
| Update per enemy | **4.29 ms** | 0.34 ms |
| One manager | 1.52 ms | 0.14 ms |
| Empty Update left behind | **1.79 ms** | not measured |
| No Update | 0.00 ms | not measured |

(Update time per frame)

### At 10,000 enemies, the manager is about 2.8x faster

The work is the same, yet it took 4.29 ms one way and 1.52 ms the other. A 60 fps frame is 16.7 ms, so the per-enemy `Update` calls alone use up a quarter of it.

### At 1,000 enemies, don't worry about it

With 1,000 enemies it was 0.34 ms versus 0.14 ms, a difference of 0.2 ms. That's around 1% of a frame, so go with whatever reads better and keep one `Update` per enemy. At this scale, writing a manager and keeping its list correct (more on that below) costs you more than it saves.

### Empty Updates cost more than moving 10,000 enemies

This was the result that surprised me most. Just leaving an empty `Update` on each enemy took 1.79 ms. **That's more than the manager needed to actually move all 10,000 of them (1.52 ms).**

Delete the empty `Update` and the cost drops to 0 ms. Per call, it works out to roughly 0.18 µs for doing nothing. If the method exists, the engine calls it every frame, whether or not there is anything inside.

Unity's template for new scripts includes an empty `Start` and `Update`, and AI-written code often has an unused `Update` left in it too.

## Switching to a manager

The manager has the only `Update`, and calls `Tick` on each enemy in its list:

```
using System.Collections.Generic;
using UnityEngine;

public class EnemyManager : MonoBehaviour
{
    public static readonly List<Enemy> All = new List<Enemy>();

    void Update()
    {
        float dt = Time.deltaTime;
        for (int i = 0; i < All.Count; i++)
            All[i].Tick(dt);
    }
}

public class Enemy : MonoBehaviour
{
    public Vector3 velocity;

    void OnEnable() => EnemyManager.All.Add(this);
    void OnDisable() => EnemyManager.All.Remove(this);

    public void Tick(float dt)
    {
        transform.position += velocity * dt;
    }
}
```

Enemies have no `Update`. They join the list in `OnEnable` and leave it in `OnDisable`. `Time.deltaTime` is also read just once, before the loop.

### Don't forget to unregister

Always remove an enemy from the list in `OnDisable`. If you forget, the manager will call `Tick` on an enemy that has been destroyed, and you'll get a `MissingReferenceException`. Using `OnDisable` rather than `OnDestroy` means enemies also stop when an object pool deactivates them.

Two things to watch for:

- If `Tick` itself can deactivate an enemy, that enemy is removed from the list in the middle of the loop, and the next one gets skipped for that frame. Looping backwards avoids this.
- `List.Remove` searches from the start of the list, so it can get slow when many enemies disappear at once (I didn't measure this). In that case, have each enemy store its own index and remove it by swapping it with the last element.

## Where to draw the line

Based on these numbers, this is the rule I use:

- **Thousands of instances of the same script** (enemies, bullets, objects standing in for particles): use a manager
- **Up to a few hundred**: the difference is tiny, so keep one `Update` per object
- **Empty `Update` and `Start` methods**: delete them, no matter how many there are

The last one doesn't even need a decision. If you see one, delete it.

## Asking an AI assistant to fix it

This is the prompt I use with Claude Code:

> Find the MonoBehaviours in this project whose script exists in the thousands at once, and change their Update so that a single manager's Update calls them in a for loop. Register to the list in OnEnable and unregister in OnDisable. Leave scripts with few instances as they are. Delete empty Update and Start methods in every script.

The key is to **ask for two separate things: managers only for the scripts with many instances, and empty Updates deleted everywhere**. If you just say "consolidate the Updates", you'll get managers for scripts that only have a handful of instances, and all that does is make the code harder to read.

## Summary

- The engine calls `Update` on each script one by one. With 10,000 enemies, a single manager loop was about 2.8x faster (4.29 ms → 1.52 ms).
- With 1,000 enemies the difference was 0.2 ms. Go with whatever is more readable.
- Empty `Update` methods on 10,000 enemies cost 1.79 ms. Delete them when you see them.
- If you switch to a manager, unregister in `OnDisable`.

---

*This post was originally published in Japanese on my blog: [Unity で敵1万体の Update をマネージャー1つにまとめたら2.8倍速く、空の Update はそれより重かった](https://morilab-garage.com/articles/unity-update-manager/). I also make 2-minute videos (in Japanese) that benchmark common AI-written Unity code: [this one covers Update](https://www.youtube.com/watch?v=oPNf1quP8bc). My previous post here used the same 10,000 enemies: [How slow is Unity's SendMessage?](https://dev.to/moririn/how-slow-is-unitys-sendmessage-benchmarking-it-against-interfaces-unityevent-and-c-events-with-5dhc)*

### References

- [10000 Update() calls - Unity Blog](https://unity.com/blog/engine-platform/10000-update-calls)
- [MonoBehaviour.Update - Unity Scripting API](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html)

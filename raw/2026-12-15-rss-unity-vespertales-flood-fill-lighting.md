---
source: "https://unity.com/blog/vespertales-flood-fill-light"
title: "How Vespertales uses custom flood fill lighting in Unity"
author: "Jesús Morillo"
date_published: "2026-12-11"
date_clipped: "2026-12-15"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Technical Art & Creator Tools"]
---

# How Vespertales uses custom flood fill lighting in Unity

***Jesús Morillo, director and engineer at Nebli Games Studios, dives into the custom lighting solution he implemented for his upcoming game* [Vespertales](https://store.steampowered.com/app/4214260/Vespertales/)*, an upcoming atmospheric action RPG made with Unity 6.***

## Meet Vespertales

I’m Jesús Morillo from Nebli Games Studios, and I’ve been making games for more than ten years across mobile, PC, and console. Right now I’m building *Vespertales* in Unity.

*Vespertales* is an open-world action RPG in early development for PC. You play as Sandy, who suddenly wakes up inside his brother Matty’s dream, only to find it consumed by darkness. Fight nightmares and restore memories in a world where biomes shift according to Sandy’s emotional states. Between expeditions, players can return to their home base of Heartland to craft gear and rebuild the city.

In a game about taking a world back from darkness, light matters a lot. Torches and magic light up dungeons, and the dark has to feel dangerous. The catch is that I’d spent a decade making games without ever really learning how lighting works. This post covers how I ended up writing my own lighting system, caleld FloodFill Light, and the six steps that took it from “light spreads like water” to something that ships.

## **The problem: realistic lighting for a stylized world**

I started with Unity’s built-in lights in the [Universal Render Pipeline](https://unity.com/features/graphics), and they’re very good at what they’re designed for. But *Vespertales* is built on a tile grid with a hand-drawn look, and physically based lights didn’t match it. Simply put, Unity’s lights looked too realistic for the style I was going for. Shadows came from geometry, which sometimes gave me results I didn’t expect and that I had a hard time art-directing.

So, one day, I decided to build my own system (if it failed, I’d at least learn something). Before writing any code, I had to understand what a light really is in a renderer. It turns out a light is just numbers: a color (R, G, B), an intensity, and a falloff that tells it how quickly to fade with distance. Several lights add up. Then the shader does the last operation:

```
float3 lighting = ambient + lightA + lightB;
float3 finalColor = artwork * lighting;
```

Seen this way, lighting is just a map of numbers. If I could compute that map myself, in a way that understood my tiles, I’d have full artistic control over it.

![The shader multiplies the art by the light map. Everything else in this post is about building that light map.](https://mip.web.unity.com/img/J9pZsQfnkIK3EBbOlvWHdwR4SFr2cpUEEa_ru8jVUbM/w:1920/h:1080/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzUyZmY2MTZkMGZmODI1MjY5MjEwN2JkZDRkZmJhZmY5MmNjYjdjNTAtMTkyMHgxMDgwLnBuZw.avif)

The shader multiplies the art by the light map. Everything else in this post is about building that light map.

## **Step 1: Light that spreads like water**

The idea was inspired by *Minecraft*: light spreads across tiles the way water would there. Every light runs a FloodFill (a breadth-first search) from its tile. The fill spreads to the eight neighbors, gets dimmer as it goes, and stops when it reaches the light’s radius or hits a solid tile.

```
distance[light] = 0;
queue.Enqueue(light);

while (queue.Count > 0)
{
    Vector2Int tile = queue.Dequeue();
    foreach (Vector2Int next in Neighbors8(tile))
    {
        if (IsVoid(next)) { continue; }

        float step = IsDiagonal(tile, next) ? 1.41f : 1f;
        float newDistance = distance[tile] + step;

        if (newDistance >= radius) { continue; }          // don’t go past the radius
        if (newDistance >= distance[next]) { continue; }  // don’t make a path worse

        distance[next]   = newDistance;
        brightness[next] = 1f - newDistance / radius;
        queue.Enqueue(next);
    }
}
```

![In-development screenshot from Vespertales by Nebli Games Studios, made with Unity. Floodfill Light illuminating a scene tile-by-tile.](https://mip.web.unity.com/img/xtUcRCc_gcEgY0-mvop62fOxJhLqOs08jf_wt3hIA_c/w:2560/h:1440/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzU1MGU4ZTI0YjU1OWY0YjY0NmQxYWMxNjYwNGU4NzAwNTcxYTMwN2ItMjU2MHgxNDQwLnRpZg.avif)

Each number is the distance from the light. Diagonal steps cost 1.41, and the fill stops at the radius and at solid tiles.

### **From the CPU to every shader**

The system works in two big steps. First, the [CPU](https://unity.com/glossary/cpu) computes the light in a 48×48-tile window centered on the player. Every light runs its FloodFill, and all of them add into the same map. Then the map goes into a texture with one texel per tile, which is uploaded to the [GPU](https://unity.com/glossary/graphics-processing-unit-gpu) once per solve and published as a global:

```
// Once: create the window texture
lightTexture = new Texture2D(48, 48, TextureFormat.RGBAHalf, false, true);
// Every time there’s a new light map
lightTexture.SetPixels(lightMap);
lightTexture.Apply();
Vector2 windowOrigin = playerTile - new Vector2(24, 24);
Shader.SetGlobalTexture("_GlobalLightTexture", lightTexture);
Shader.SetGlobalVector("_GlobalLightOrigin", windowOrigin);
Shader.SetGlobalFloat("_GlobalLightTexSize", 48);
```

I chose `RGBAHalf` because light can go above 1. Two torches should be brighter than one, and those values also feed the bloom. On the GPU side, each shader turns its world position into a UV inside the window and takes one sample:

```
float2 uv    = (positionWS.xz - _GlobalLightOrigin.xy) / _GlobalLightTexSize;
half3  light = SAMPLE_TEXTURE2D(_GlobalLightTexture, sampler_GlobalLightTexture, saturate(uv)).rgb;
color.rgb *= _AmbientLight + light;
```

The shader doesn’t know anything about torches. It only asks, “How much light is at this point in the world?” One light or fifty, it’s always a single sample, and sprites, Spine characters, 3D props, and the floor all read the same texture.

World position minus window origin, divided by window size, gives the UV. That’s one texture sample per pixel, however many lights there are.

## **Step 2: Continuous position**

A FloodFill has to start on a tile, so at first I rounded each light’s position to its tile. I never noticed with torches, because they don’t move. As soon as I attached a light to something that moved, the halo started jumping: The object moved smoothly, but the light stayed still and then snapped to the next tile.

The fix was to stop using one position for two different jobs. The tile tells the flood where to start. The real position, with decimals, is where brightness is measured from.

```
public struct LightSource
{
    public Vector2Int tilePosition; // where the flood starts
    public Vector2    position;     // where the light really is
}

// Before: the light always sat at the center of its tile
Vector2 lightPos = new Vector2(light.tilePosition.x + 0.5f, light.tilePosition.y + 0.5f);
// Now: the real position
Vector2 lightPos = light.position;
```

The flood decides *where* light reaches, and the distance decides *how much*. The texture is still 48×48, but each texel’s value now changes smoothly. Bilinear filtering does the rest, so the halo can sit between two tiles.

Before: the light snaps to the tile center. After: same texture, same flood, but brightness is measured from the light’s real position.

## **Step 3: Hard shadows**

Water flows around a post. Light doesn’t. The flood happily wraps around walls, but real light travels in straight lines. So for every point the flood reaches, I ask one more question: does a straight line from the light to this point cross a wall? If it does, the point is in shadow.

Light travels in straight lines, so the pillar blocks it and casts a shadow on the floor.

To answer it, I use a slab test. Each wall is an axis-aligned bounding box, which you can think of as the overlap of two slabs, one on X and one on Y. I work out where along the line (`t`, from 0 at the light to 1 at the point) it enters and exits each slab. If those intervals overlap, the line passes through the box.

```
bool LineCrossesWall(Vector2 light, Vector2 point, Rect wall)
{
    (float xEnter, float xExit) = SlabEnterExit(light.x, point.x, wall.xMin, wall.xMax);
    (float yEnter, float yExit) = SlabEnterExit(light.y, point.y, wall.yMin, wall.yMax);

    float enter = Max(0f, xEnter, yEnter); // inside both slabs
    float exit  = Min(1f, xExit,  yExit);  // leaves one of them
    return enter <= exit;
}

(float, float) SlabEnterExit(float lineStart, float lineEnd, float slabMin, float slabMax)
{
    float tAtMin = (slabMin - lineStart) / (lineEnd - lineStart);
    float tAtMax = (slabMax - lineStart) / (lineEnd - lineStart);
    return (Min(tAtMin, tAtMax), Max(tAtMin, tAtMax));
}
```

![The slab test: When the X-slab and Y-slab intervals overlap along the line, the wall blocks the light.](https://mip.web.unity.com/img/jeWlzwPqcckG-35RFqidOUBAwFNAtRrLbZvvUKTJKpY/w:1920/h:1080/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzJlNWIxNjljNWNiZDJhZDdjMGM2NjM4MzkyNTczNDI3ZWFjMjc0MjAtMTkyMHgxMDgwLnBuZw.avif)

The slab test: When the X-slab and Y-slab intervals overlap along the line, the wall blocks the light.

## **Step 4: Sub-tile resolution**

With one texture pixel (texel) per tile, a shadow can only change from one whole tile to the next, so its edge was a staircase with tile-sized steps. The fix was to separate the two jobs again. The flood still moves tile by tile and decides where light reaches. Painting, though, now happens per texel, and each texel measures its own distance and checks its own shadow.

```
[Range(1, 8)] public int texelsPerTile = 4;
int size = mapSize * texelsPerTile; // 48 → 192

foreach (Vector2Int tile in reachedTiles) // the flood doesn’t change
{
    for (int sy = 0; sy < texelsPerTile; sy++)
    for (int sx = 0; sx < texelsPerTile; sx++)
    {
        Vector2 texel = tile + new Vector2((sx + 0.5f) / texelsPerTile,
        (sy + 0.5f) / texelsPerTile);
        if (LineCrossesAnyWall(light.position, texel)) { continue; }
        Paint(texel);
    }
}
```

At 4×4 texels per tile, the light map grows from 48² to 192² and each step shrinks to a quarter of a tile.

![Same flood, finer painting: 16 texels per tile turn the shadow’s steps into quarter-tile steps.](https://mip.web.unity.com/img/Ciuv34guYxdj-UxF-tfRoWJaYX4NLM2YwLYyhytemIc/w:1920/h:1080/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzE4NjM3YjY5NDBlYWQ4OWI3MGNlN2U1OGJjNzdmYTQ5NDIyMjg0ODUtMTkyMHgxMDgwLnBuZw.avif)

Same flood, finer painting: 16 texels per tile turn the shadow’s steps into quarter-tile steps.

## **Step 5: Smooth edges**

More resolution makes the steps smaller, but a diagonal made of 0s and 1s is always a staircase. I tried three techniques on the same edge:

- **Hard:** one ray per texel, cast from its center. Each texel is either blocked or not.
- **3×3 coverage:** nine rays per texel, and I count how many are blocked. If 3 of 9 are blocked, the texel is 67% lit. It’s the same idea as MSAA (multisample anti-aliasing).
- **+ Gaussian blur:** a binomial [1, 2, 1] kernel, so each texel ends up as 50% itself and 25% each neighbor. It runs on the CPU as a horizontal pass and a vertical pass.

Resolution made the steps smaller, and a little blur stopped them from looking like steps.

![From staircase to ramp: 3×3 coverage plus a separable [1, 2, 1] blur](https://mip.web.unity.com/img/I-n4MB8pQcD0LCFZzpFEe6H4LXjEzmY6rTZW1CEV304/w:1920/h:1080/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzYxOGZkMjdmNDNhNDk5OTVhODIyY2QwOGMwMTAyYjM3NjhhMThkZWYtMTkyMHgxMDgwLnBuZw.avif)

From staircase to ramp: 3×3 coverage plus a separable [1, 2, 1] blur

## **Step 6: background solve**

With the flood, shadows, coverage, and blur all in place, the lighting solve took about 8.5 ms, which was roughly half of a 60 fps frame before the game could do anything else. I moved the heavy work to a background thread with UniTask. The worker thread only crunches numbers and never touches the Unity API, and the main thread only uploads the result:

```
async UniTaskVoid SolveAsync()
{
    solving = true;
    try
    {
        // Other thread: just numbers
        await UniTask.RunOnThreadPool(() => Solve(buffer));

        // Back on the main thread
        texture.SetPixels(buffer);
        texture.Apply();
    }
    finally
    {
        solving = false;
    }
}
```

In my profiling, averaged over one second, the main thread now spends about **0.23 ms per frame** on lighting (gathering, uploading, and setting globals). The solve takes about **8.5 ms** on the worker thread (flood 0.9, shadows 3.0, write 1.2, blur 2.8), and that thread is busy about 57% of the time. The tradeoff is that results arrive one frame late. At 60 fps, the light from 16 ms ago looks the same as the light now.

Two frames to scale. Lighting now costs 0.23 ms on the main thread, leaving about 16.4 ms free for the rest of the game.

## **Results and what I learned**

Light in *Vespertales* started out spreading like water and ended up as a full system:

- **FloodFill**: light spreads across tiles.
- **Continuous position**: no more snapping from tile to tile.
- **Hard shadows**: light doesn’t bend around corners.
- **Sub-tile resolution**: smaller steps.
- **Smooth edges**: from staircase to ramp.
- **Background solve**: the heavy work runs on another thread.

A pattern kept repeating: Whenever something looked wrong, one piece of data was doing two jobs. Splitting the tile from the real position, the flood from the painting, and the data from its origin solved most of my problems.

I didn’t know how to build a lighting system when I started, and that’s why it was worth doing. I came out of it understanding lighting, with full artistic control over the look of my game and far more ideas than I have time for. The things we don’t know how to do are often the ones that teach us the most.

If you’d like to see FloodFill Light in action:

- Visit the [*Vespertales* website](https://nebligames.com/vespertales/)
- Wishlist [*Vespertales* on Steam](https://store.steampowered.com/app/4214260)
- Follow us on Instagram at [@nebligames](https://www.instagram.com/nebligames/)

***Explore more Made with Unity games on our [Steam Curator page](https://store.steampowered.com/curator/45049063-Made-With-Unity-Official/), and check out more stories from Unity developers on the [Unity Blog](https://unity.com/blog) and [Resource Hub](https://unity.com/resources). Download the [latest version of Unity](https://unity.com/releases/unity-6) to start building games of your own.***

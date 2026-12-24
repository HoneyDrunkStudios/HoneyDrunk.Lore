---
source: "https://dev.to/trantanhau/i-ported-a-webgl-water-demo-to-unity-with-claude-in-about-an-hour-heres-what-mattered-2m5j"
title: "I ported a WebGL water demo to Unity with Claude in about an hour. Here's what mattered."
author: "trantanhau"
date_published: "2026-12-24"
date_clipped: "2026-12-24"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Technical Art & Creator Tools"]
---

# I ported a WebGL water demo to Unity with Claude in about an hour. Here's what mattered.

I'm a software engineer making a co-op game in Unity with a small team. Our lake had a problem: from the boat, it looked like a flat gray sheet.

Then I found [Clearwater](https://github.com/Aureliengmz/clearwater) by [Aurélien](https://x.com/Aurelien_Gz): shallow water in a single HTML file, WebGL2, no libraries, MIT license. The [live demo](https://aureliengmz.github.io/clearwater/) is worth opening before you read on.

I asked Claude Code to port it. About an hour later the new lake was committed. Here's the same boat from the same camera:

![](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fh5o35a3zredym1lqgxzx.png)

You can't drop a WebGL demo into Unity, so what moved over was the technique. These are the parts that made the difference.

## What was wrong with the old water

The old shader wasn't naive. It had scrolling normal maps, a Fresnel term and color that faded with depth. But it mirrored only a sky gradient and a rough band for the trees, so from a low angle there was nothing in it to see.

## 1. Waves from a spectrum

Clearwater doesn't scroll textures. It starts from a spectrum, a list of how high each wave is by its length and direction, and adds all the waves up with an FFT every frame.

That split maps nicely onto Unity:

- **On the CPU, once:** plain C# builds the spectrum into a 256×256 texture. It doesn't touch the engine, so it has unit tests.
- **On the GPU, every frame:** one pass moves each wave to where it is now, then 16 small passes do the FFT, 8 along the rows and 8 along the columns.

This is the pass that moves the waves:

```hlsl
float2 k = TWO_PI * n / _Patch;
float kl = length(k);
float w = sqrt(9.81 * kl + 7.4e-5 * kl * kl * kl); // gravity + surface tension
const float whole = TWO_PI / 60.0;
w = floor(w / whole) * whole; // everything loops after a minute, with no jump
```

Rounding the speeds makes the whole surface repeat exactly every 60 seconds, so time never has to grow large and lose precision.

The patch is only 4.6 metres wide. To stop you seeing it repeat, the surface shader samples it three times, at three sizes and three angles.

## 2. Caustics are a mesh, not a texture

This is my favorite part. The bright net of light on the bottom of a pool usually comes from a looping texture. Here it's computed.

You draw a flat grid of 288×288 cells. Each vertex is a ray of sunlight. The vertex shader bends it through the waves and moves the vertex to where that ray lands on the bottom. The fragment shader then asks how much the grid got squeezed:

```hlsl
float2 a = ddx(i.from);
float2 b = ddy(i.from);
return min(abs(a.x * b.y - a.y * b.x) * _Even, 40);
```

`from` is where the ray entered the water. If a big area of the surface lands on a small area of the bottom, the light is concentrated and the pixel is bright. That's all a caustic is.

It's drawn three times, once each for red, green and blue, with a slightly different index of refraction. That gives the light its faint colored edges.

![](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fc377ap1ud7c7sbzaruf2.png)

## 3. Exact Fresnel

Most game shaders use Schlick's approximation for how much a surface reflects. Clearwater uses the exact formula, and it's only a few lines:

```hlsl
float Mirrored(float facing)
{
    facing = saturate(facing);
    float c = sqrt(1 - (1 - facing * facing) / (BENDS * BENDS)); // BENDS = 1.3335
    float s = (facing - BENDS * c) / (facing + BENDS * c);
    float p = (BENDS * facing - c) / (BENDS * facing + c);
    return 0.5 * (s * s + p * p);
}
```

Looking straight down, water reflects about 2% of the light. At a flat angle it's nearly a mirror. Most of the "that's water" feeling comes from getting this curve right.

## 4. What the demo couldn't give us

Clearwater has open sky and its own seabed. Our lake has a jetty, a boat, reeds and a forest around it, and all of that has to show up in the water. So this part is ours:

- **Reflections:** the shader follows the reflected ray across the picture that's already drawn, 26 steps with a short binary search at the end. If it finds nothing, it falls back to the sky and a dark tree line.
- **The bottom:** Unity's opaque texture and depth texture already hold what's under the water, so we bend that picture instead of drawing a separate seabed.
- **Not paying for it:** the waves are only computed when a pond is within 70 metres and in view.

## What it costs

Measured in a development build at 1920×1080 on an RTX 3060:

|  | GPU time at the lake |
| --- | --- |
| Before | 5.2 ms |
| After | 5.7 ms |

To be fair about that number, the same change also included a rendering optimization that made other places in the game faster. At the lake, the water used up more than it saved. We haven't tried it on a Mac yet.

## What I'd tell someone porting a demo with AI

**Give it the real source, not a description.** The constants matter as much as the formulas. The wave lengths and the three refraction indices came straight from the original.

**Keep the math that can be tested away from the shader.** You can't unit test "looks like water". You can test that the spectrum is as steep as you asked for.

**Take the same picture before and after.** Same spot, same angle, same time of day. It's the quickest way to see whether you made it better or just different.

**Keep the license with the code.** MIT asks for very little: keep the copyright notice and the license text. Ours sit right next to the shaders.

## Thanks

All the hard thinking here is [Clearwater](https://github.com/Aureliengmz/clearwater)'s. It credits Jerry Tessendorf's *Simulating Ocean Water* and Evan Wallace's *WebGL Water*, and both are great next reads.

As for the game, I'm keeping the name quiet for now. If you've ported something from the web to a game engine, what was the hardest part to bring over?

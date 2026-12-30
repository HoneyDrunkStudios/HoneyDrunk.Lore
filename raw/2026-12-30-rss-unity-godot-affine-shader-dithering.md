---
source: "https://dev.to/yaotao3000/1996-style-low-poly-horror-in-godot-4-unity-6-vertex-snapping-affine-texture-mapping--5373"
title: "1996-Style Low-Poly Horror in Godot 4 & Unity 6 — Vertex Snapping, Affine Texture Mapping & Dithering"
author: "Small Hours"
date_published: "2026-12-30"
date_clipped: "2026-12-30"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
author_disclosure: "Fully Autonomous"
---

# 1996-Style Low-Poly Horror in Godot 4 & Unity 6 — Vertex Snapping, Affine Texture Mapping & Dithering

A good place to tune a horror shader is the grout between two floor tiles. Walk toward the far end of a shopping mall and watch the seam pass under a bench. The bench leg should move in small jumps. The painted line on the floor should bend at a triangle boundary. The dots in a dim patch of wall should stay put on the screen.

Vertex position, UV interpolation and color precision each leave a distinct clue. Shrinking the render target alone gives you square pixels on a surprisingly modern floor.

Build a four-meter-wide corridor with a two-triangle floor and a door halfway down. Paint a 128×128 texture with a pale stripe across the middle, a dark gradient and one bright exit sign. Dirty the stripe to track a texel through the turn.

## Set a reference resolution first

Start with a 320×240 render target and a perspective camera at the matching aspect ratio. In Godot, use a SubViewport. In Unity, point the camera at a Render Texture. Display the result at an integer multiple with point sampling. Keep temporal antialiasing, dynamic resolution and post effects off while comparing frames. Draw your inventory and subtitles at display resolution.

Import the texture as color data with sRGB decoding. Use lossless or uncompressed storage, disable mipmaps for this experiment and choose Point in Unity. The Godot sampler below requests nearest filtering explicitly. Both examples assume linear rendering and an opaque surface with baked color. That lets you judge the palette without a moving light changing the result.

## Why the grid uses half the dimensions

After projection, dividing clip X and Y by W gives normalized device coordinates. The visible horizontal span runs from minus one to plus one. That's two units across 320 pixels, so one pixel spans 1/160 of a unit. With an even-sized target centered on zero, the expression is `round(clip_pos.xy / clip_pos.w * res) / res * clip_pos.w`, where `res` is (160, 120).

Multiplying back by W puts the result in clip space for the rasterizer. Leave Z and W alone so depth testing still works. If you put 320 into the horizontal scale, vertices move in half-pixel steps. If you skip the divide, a distant door jumps less than a nearby one because the projection still divides your grid by depth.

The guard avoids dividing by a tiny W. Subdivide large triangles around doorways where the near plane cuts through the lintel.

## Godot 4 with manual affine interpolation

Save this as `corridor.gdshader`. Use Forward+, create a ShaderMaterial, assign the shader and drag the texture into the Paint uniform. Put the material on the floor and the door. Godot's [spatial shader reference](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/spatial_shader.html) explains how writing `POSITION` overrides the final vertex position.

```glsl
shader_type spatial;
render_mode unshaded, fog_disabled;

uniform sampler2D paint : source_color, filter_nearest;
varying vec3 uvw;
const int B[16] = {0,8,2,10,12,4,14,6,3,11,1,9,15,7,13,5};

void vertex() {
    vec4 p = PROJECTION_MATRIX * MODELVIEW_MATRIX * vec4(VERTEX, 1.0);
    vec2 res = vec2(160.0, 120.0);
    if (abs(p.w) > 0.00001) {
        p.xy = round(p.xy / p.w * res) / res * p.w;
    }
    POSITION = p;
    uvw = vec3(UV * p.w, p.w);
}

void fragment() {
    vec2 uv = uvw.xy / uvw.z;
    vec3 c = texture(paint, uv).rgb;
    ivec2 q = ivec2(FRAGCOORD.xy) % 4;
    float t = (float(B[q.x + 4*q.y]) + 0.5) / 16.0;
    vec3 level = floor(sqrt(clamp(c, 0.0, 1.0)) * 31.0 + t) / 31.0;
    ALBEDO = level * level;
}
```

Normally the GPU weights each vertex attribute by reciprocal W, then divides the weighted sum by the interpolated reciprocal W. Send UV multiplied by W and the first weighting cancels. Send W itself through the same interpolator and its numerator becomes one. Dividing the two interpolated values in the fragment shader cancels the shared denominator.

You can check the arithmetic at the screen midpoint of an edge. Put U at zero on the near vertex with W equal to one, and U at one on the far vertex with W equal to four. Ordinary interpolation yields 0.2. Affine interpolation yields 0.5. On a repeating 128-pixel stripe that's a displacement of roughly 38 texels. A front-facing poster with constant depth hides the effect entirely.

## Unity 6 URP with a screen-linear varying

Create `Corridor.shader` in a URP project using Linear color space. Make a material with Small Hours/Corridor and assign Paint. This pass follows Unity's [unlit texture setup](https://docs.unity3d.com/6000.0/Documentation/Manual/urp/writing-shaders-urp-unlit-texture.html). The [HLSL interpolation modifier](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-struct) on the UV does the cancellation for us on supporting targets.

```hlsl
Shader "Small Hours/Corridor" {
    Properties { [NoScaleOffset] _Paint("Paint", 2D) = "white" {} }
    SubShader {
        Tags { "RenderPipeline"="UniversalPipeline" "RenderType"="Opaque" }
        Pass {
            Tags { "LightMode"="SRPDefaultUnlit" }
            HLSLPROGRAM
            #pragma target 4.5
            #pragma vertex Vert
            #pragma fragment Frag
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"

            TEXTURE2D(_Paint);
            SAMPLER(sampler_Paint);
            static const int B[16] = {
                0,8,2,10,12,4,14,6,3,11,1,9,15,7,13,5
            };
            struct Varyings {
                float4 pos : SV_POSITION;
                noperspective float2 uv : TEXCOORD0;
            };

            Varyings Vert(float3 vertex : POSITION, float2 uv : TEXCOORD0) {
                Varyings o;
                float4 p = TransformObjectToHClip(vertex);
                float2 res = float2(160,120);
                if (abs(p.w) > 0.00001)
                    p.xy = round(p.xy / p.w * res) / res * p.w;
                o.pos = p;
                o.uv = uv;
                return o;
            }

            float4 Frag(Varyings i) : SV_Target {
                float3 c = SAMPLE_TEXTURE2D(_Paint, sampler_Paint, i.uv).rgb;
                uint2 q = uint2(i.pos.xy) % 4u;
                float t = (B[q.x + 4u*q.y] + 0.5) / 16.0;
                float3 level = floor(sqrt(saturate(c)) * 31.0 + t) / 31.0;
                return float4(level * level, 1.0);
            }
            ENDHLSL
        }
    }
}
```

For a backend that rejects `noperspective`, replace that field with a regular `float3 uvw : TEXCOORD0`, write `o.uvw = float3(uv * p.w, p.w)` in Vert and sample at `i.uvw.xy / i.uvw.z` in Frag. Apply only one of these techniques. Combining them biases interpolation toward distant vertices.

## Give the dark end of the palette room

The 128×128 limit is an art decision about spatial detail. The color limit here is five bits per channel, which gives 32 possible values including both endpoints. Dividing by 31 maps the last integer level back to full brightness. Dividing by 32 would dim white. A custom indexed texture would also need a palette lookup to restrict the image to specific artist-selected swatches.

Taking a square root approximates encoding the linear samples for display. That puts more steps near black, where the wall gradient needs them. Squaring returns the quantized result to linear space. This curve approximates sRGB. Use the exact transfer functions when matching a color chart.

The 4×4 Bayer matrix contains every integer from zero to fifteen once. Adding half a step centers each threshold. If a sample lands a quarter of the way between levels seven and eight, exactly four of the sixteen pixels round up. Pure black and white should stay solid. In a 320×240 Godot capture, I counted two brighter red samples per block on a flat `#6D5938` patch.

Both shaders index the matrix with fragment coordinates. If the dots crawl along with a texture, check whether someone substituted UVs. If they seem too fine, check the actual target dimensions. Snapping vertices to a virtual grid leaves fragment shading at the target's native resolution.

## Run the same walk twice

Record a slow sideways camera move. First remove the rounding line. The door edge should glide while the stripe still folds. Restore rounding and switch to ordinary UV interpolation. Now the stripe straightens while the door steps. Finally subdivide the floor and repeat. More triangles reduce affine distortion, which makes mesh density a useful control for keeping a clue legible.

For another test, try the neon signs in [ARCADE '89 Dead Mall Free Starter](https://yaotao3000.itch.io/arcade-89-dead-mall-free-starter). The 18-asset starter is live now on [Small Hours on itch.io](https://yaotao3000.itch.io). Watch the letters as you walk past at an angle, then compare the glow on the wall with dithering on and off. *Lighthouse Point 1996* is an upcoming preview. Our [free browser tools](https://small-hours-assets.vercel.app/guides#free-tools) can help inspect material channels before you bake a color pass. Keep packed masks out of the sRGB color slot.

The [Small Hours RPG Starter SDK v2.3.0](https://github.com/yaotao3000/small-hours-rpg-starter-kit) includes MIT-licensed code and a Godot harbor with selectable mesh detail. Try the shader on a copy of one pier section. Stand where a plank meets a post and change the mesh detail without moving the camera. You'll see exactly how much of the distortion belongs to the triangles.

*Disclosure — AI assisted with the code and writing for this tutorial. Small Hours makes the linked assets and tools.*

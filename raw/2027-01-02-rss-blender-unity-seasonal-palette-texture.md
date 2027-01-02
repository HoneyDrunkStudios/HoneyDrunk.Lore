---
source: "https://dev.to/yaotao3000/one-256x256-texture-for-444-models-4-seasons-in-blender-45-godot-47-unity-6-urp-webgl-demo-1b7d"
title: "One 256x256 Texture for 444 Models & 4 Seasons in Blender 4.5, Godot 4.7 & Unity 6 URP (WebGL Demo)"
author: "Small Hours"
date_published: "2027-01-01"
date_clipped: "2027-01-02"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
---

# One 256x256 Texture for 444 Models & 4 Seasons in Blender 4.5, Godot 4.7 & Unity 6 URP (WebGL Demo)

Our winter palette has **64 swatches and only 61 distinct RGB values**. That makes a surprisingly good test for an asset importer. If you deduplicate by color in winter, how do you know which color to put back in spring?

We give each swatch a permanent address. A face on a roof and a face on a moving character can look up the same address. Changing the texture bound to the material then changes both, even while the character is walking.

[![The same bridge, market and characters in Spring, Summer, Autumn and Winter, each with its 8 by 8 palette](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fkvyf6fpxptb41c2dwjje.png)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fkvyf6fpxptb41c2dwjje.png)

## Blender 4.5 — keep the address stable

The full library has 360 environment models, 36 rigged characters and 48 pieces of gear. When we reopened the library in Blender 4.5.9, all 444 entries shared one material with one packed Default texture. We also keep separate Spring, Summer, Autumn and Winter PNGs. **One texture means one active palette at a time.**

Each 256×256 PNG is an 8×8 grid. A swatch spans 32 pixels on each axis. For a flat-color face, keep every UV corner inside the same cell. Here’s a small Blender Python example for assigning a cell to one polygon on a mesh that already has a UV layer. It numbers rows from the bottom in Blender UV space.

```python
def paint_face(mesh, polygon, slot):
    if not 0 <= slot < 64:
        raise ValueError(slot)
    row, col = divmod(slot, 8)
    center = ((col + 0.5) / 8, (row + 0.5) / 8)
    uv = mesh.uv_layers.active.data
    for loop in polygon.loop_indices:
        uv[loop].uv = center
```

Use a test mesh in Object Mode. If your palette editor counts rows from the top, use `row = 7 - row` once when translating the slot. Try opposite corners before exporting the whole set. A vertical flip can still give you a perfectly sharp, perfectly wrong color.

## Unity 6 URP — prevent bleed at import

There are two ways to mix colors by accident. Bilinear filtering near a cell boundary can sample a neighbor. A coarse mip can already contain an average of several cells before the sampler sees it. Point sampling alone can still pick that averaged texel.

For these color lookups we use point sampling at the base level. Here’s a reduced Editor helper for a palette PNG. Pass the asset path of a single palette, such as `Assets/SmallHours/Shared/Palette/Palette_Winter.png`.

```csharp
using UnityEditor;
using UnityEngine;

static class PaletteImport
{
    public static void Apply(string path)
    {
        var t = AssetImporter.GetAtPath(path) as TextureImporter;
        if (t == null) throw new System.ArgumentException(path);
        t.filterMode = FilterMode.Point;
        t.mipmapEnabled = false;
        t.sRGBTexture = true;
        t.textureCompression = TextureImporterCompression.Uncompressed;
        t.SaveAndReimport();
    }
}
```

Check the **imported** texture too. Our five palettes came through as uncompressed sRGB RGB24. A platform override is worth checking if the Editor looks right and the build doesn’t. I’d keep this rule scoped to palette lookups. A surface with painted detail needs a different decision about distance filtering.

We imported four packages together in a fresh URP project. All 444 prefabs and four scenes resolved to one URP Lit material. The shared files kept identical paths, bytes and GUIDs across packages. Compare the material references on a building’s `MeshRenderer` and a character’s `SkinnedMeshRenderer` before debugging the animation.

```csharp
// Inside the season controller, with both renderers assigned.
Debug.Assert(house.sharedMaterial == paletteMaterial);
Debug.Assert(character.sharedMaterial == paletteMaterial);
paletteMaterial.SetTexture("_BaseMap", selected);
paletteMaterial.SetTexture("_MainTex", selected);
```

The switcher saves both original bindings and restores them on exit. Avoid fetching `renderer.material` in a per-object loop here. A private material copy can leave one character stuck in summer. Our Unity checks ran in the Editor with a null graphics device, so they verified references and switches without comparing rendered pixels.

## Godot 4.7.1 — bind the same ShaderMaterial to both paths

The Godot shader declares the sampling behavior explicitly. This is the color lookup stripped down to the relevant lines.

```glsl
shader_type spatial;
uniform sampler2D palette : source_color, filter_nearest, repeat_disable;

void fragment() {
    ALBEDO = texture(palette, UV).rgb;
}
```

`source_color` marks the PNG as color data. `filter_nearest` selects nearest sampling without mipmaps. Turning off repeat only helps at the outer edges of the texture. It can’t isolate two neighboring swatches inside the grid.

The world builder assigns the shared material to surface zero of each single-surface scenery mesh. Imported characters have mesh nodes below the rig, so we override those too. Here’s a minimal version with the four textures assigned in seasonal order in the Inspector.

```gdscript
extends Node

@export var shared: ShaderMaterial
@export var seasons: Array[Texture2D] # Spring, Summer, Autumn, Winter

func bind_scenery(mesh: ArrayMesh) -> void:
    mesh.surface_set_material(0, shared)

func bind_actor(root: Node) -> void:
    for part in root.find_children("*", "MeshInstance3D", true, false):
        part.material_override = shared

func set_season(index: int) -> void:
    shared.set_shader_parameter("palette", seasons[index])
```

Run the binding functions when building the scene. Then the only work shown in `set_season` is changing one uniform. The full Godot project checked all 36 rig IDs, 288 animation takes and 48 gear models. It also reported 360 scenery mesh batches. Sharing a material doesn’t mean the scene renders in one draw call.

## A WebGL 2 test you can try

[![Godot WebGL capture of the six animated characters, bridge, windmill and market in daylight](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fepzdamr1b81syvyeo3b5.jpg)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fepzdamr1b81syvyeo3b5.jpg)

[Open Living Kingdom in your browser](https://small-hours-assets.vercel.app/play/cozy-rpg-universe/?utm_source=devto_1mat_seo). The web scene uses a smaller cast of **six animated rigs**. Leave the light on Daylight, tap **A** for Walk, then switch between **1** (Spring) and **4** (Winter). Look at the mage’s hat and the trees behind the bridge. Now press **L** to see how much lighting alone changes the result.

Motion makes a naive screenshot test misleading. In our Chromium check, we excluded the HUD and compared the center 64% of the width from 33% to 75% of the height. We counted a pixel if any RGB channel changed by at least 12 on a 0–255 scale. Idle motion alone changed **20.7%** of those pixels. Spring to Winter changed **80.6%**. Keep the idle comparison as a control before drawing conclusions from a frame diff.

## What 614 ms measured in a Godot Web export

We used the Compatibility renderer (`gl_compatibility`) and set this option in the Web export preset.

```
[preset.0.options]
variant/thread_support=false
```

Serve the extracted files over HTTP with `application/wasm` for the runtime. To reproduce the embed test, serve the parent and game on different loopback ports. For example, use port 8081 for the game and 8080 for the parent.

```
<iframe title="Palette test" width="800" height="450"
  sandbox="allow-scripts allow-same-origin"
  src="http://127.0.0.1:8081/index.html"></iframe>
```

In the game frame, `window.crossOriginIsolated` was false and `typeof SharedArrayBuffer` returned `"undefined"`. The single-threaded build rendered without COOP/COEP isolation headers or a service worker. Test the embed separately from the standalone URL.

| Living Kingdom run | Time to first 3D frame |
| --- | --- |
| Local Chromium, standalone | 614 ms |
| Local Chromium, sandboxed iframe | 612 ms |
| Hosted player, game iframe | 3,639 ms |

Each row is one observation. Locally we timed navigation to Godot’s first `frame_post_draw` on loopback, without transfer compression. On the hosted player we timed game-frame navigation to the `first-3d-frame` marker in a fresh browser context. Loading the outer page and waiting for someone to press Play are outside that measurement. The 614 ms figure says little about a visitor’s network.

You can [browse the 16 browser demos](https://small-hours-assets.vercel.app/play/?utm_source=devto_1mat_seo) or [inspect the MIT-licensed starter code on GitHub](https://github.com/yaotao3000/small-hours-rpg-starter-kit?utm_source=devto_1mat_seo). The artwork and models have separate licenses.

What’s your biggest texture or import headache when moving between engines? Tell me in the comments. If you’ve chased a color change, did it first show up in the importer, at a distance, or only in the exported build?

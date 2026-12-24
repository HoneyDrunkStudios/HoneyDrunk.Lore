---
source: "https://dev.to/blade_long/godot-4-vs-unity-2d-vs-phaser-3-coordinate-systems-pivots-atlas-json-compared-28a0"
title: "Godot 4 vs Unity 2D vs Phaser 3: Coordinate Systems, Pivots & Atlas JSON Compared"
author: "blade long"
date_published: "2026-12-23"
date_clipped: "2026-12-24"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
---

# Godot 4 vs Unity 2D vs Phaser 3: Coordinate Systems, Pivots & Atlas JSON Compared

Every sprite sheet exporter claims "engine-ready" output, and the claim is true only if you understand what each engine means by a frame. The PNG is the same file everywhere; the disagreement is in where (0, 0) sits, which way y grows, how the pivot is expressed, and which fields of the JSON description anything reads. This piece carries one trimmed frame through Godot 4, Unity 2D and Phaser 3 and lists exactly what each importer consumes. I build SpriteSheetGen, the sprite sheet toolset whose [Godot 4 workflow guide](https://spritesheetgen.com/guides/godot-4-sprite-sheet-workflow/) and [Unity and Phaser import guide](https://spritesheetgen.com/guides/unity-phaser-sprite-sheet-import/) document the exports below, and I maintain the three importers used as examples.

## The three coordinate conventions

**Godot 4** draws 2D with the origin at the top-left of the screen, x to the right and y downward. A texture region is a `Rect2(x, y, w, h)` in pixels measured from the top-left corner of the atlas, exactly as a TexturePacker JSON `frame` describes it. No flipping is needed.

**Unity 2D** stores `SpriteRect.rect` in texture pixels but measures from the bottom-left, because Unity's world y axis points up. A JSON rectangle must be converted with `y' = textureHeight − y − h`. Unity's pivot is normalized (0..1 on both axes), measured from the bottom-left of the sprite's rectangle, so a JSON pivot given from a top-left origin becomes `(x, 1 − y)`.

**Phaser 3** uses top-left screen coordinates and y down, like the JSON. Frame rectangles are passed through unchanged. The pivot is the `origin` property of a Game Object, normalized 0..1, default `(0.5, 0.5)`, and it is a property of the sprite, not stored per frame in the texture.

|  | Godot 4 | Unity 2D | Phaser 3 |
| --- | --- | --- | --- |
| Atlas origin | top-left | bottom-left (`SpriteRect.rect`) | top-left |
| y direction | down | up | down |
| Frame rectangle | `AtlasTexture.region` (`Rect2`, px) | `SpriteRect.rect` (px) | `frames[name].frame` (px) |
| Pivot | `Sprite2D.offset` / `AnimatedSprite2D.offset`, pixels, or `centered` | `SpriteRect.pivot`, normalized 0..1 | `GameObject.origin`, normalized 0..1 |
| Native JSON support | none; plugin or `.tres` | none; Sprite Editor or `ISpriteEditorDataProvider` package | TexturePacker hash/array via `load.atlas` |

## How the JSON describes one frame

A TexturePacker JSON Hash entry, a Phaser multi-atlas entry and an Aseprite entry share the same core: `frame` is the trimmed rectangle in the atlas, `sourceSize` is the untrimmed cell, `spriteSourceSize` says where the trimmed image sits inside that cell. TexturePacker may add a per-frame `pivot` or `anchor` (normalized), an `animations` block, `meta.frameRate` and `meta.loop`. Aseprite instead stores timing as per-frame `duration` and groups frames under `meta.frameTags`. SpriteSheetGen's own `export.json` is a grid manifest: `frameWidth`, `frameHeight`, `frames`, `columns`, `rows`, `fps` and a `pivot` such as `{ "x": 0.5, "y": 1.0 }`.

## Worked example: 32×32, trimmed 3 px on the left, pivot at the feet

The source cell is 32×32. The artist trimmed 3 empty pixels from the left edge, so the packed image is 29×32 and sits at atlas position (128, 64). The pivot is the bottom-centre of the *source* cell: (16, 32) in source pixels.

The TexturePacker entry for this frame:

```json
"walk_00": {
  "frame": { "x": 128, "y": 64, "w": 29, "h": 32 },
  "spriteSourceSize": { "x": 3, "y": 0, "w": 29, "h": 32 },
  "sourceSize": { "w": 32, "h": 32 },
  "anchor": { "x": 0.448, "y": 1.0 }
}
```

`anchor.x = 0.448` is 13 / 29: the feet centre is 16 px from the left of the source cell, and the trimmed image starts 3 px in, so it is 13 px from the left of the 29 px wide rectangle.

**Godot 4.** The frame is `AtlasTexture` with `region = Rect2(128, 64, 29, 32)`. With `AnimatedSprite2D.centered = true` the trimmed image's centre lands on the node origin, so the feet sit 16 px below it and the node origin is 1.5 px to the right of the source cell's centre. To put the feet exactly on the node origin, set `centered = false` and `offset = Vector2(-16, -32)`, the negated source pivot in pixels. The offset is per node, not per frame, which is fine because every frame in the animation shares the same source size and anchor.

**Unity 2D.** The importer converts the rectangle to `rect = (128, textureHeight − 64 − 32, 29, 32)`. The pivot becomes `(0.448, 1 − 1.0) = (0.448, 0)`, bottom-centre of the trimmed rectangle, which in Unity space is exactly the feet. Because Unity measures from the bottom, `1 − y` is the only flip needed, and a pivot at the feet is simply y = 0.

**Phaser 3.** `this.load.atlas("knight", "sheet.png", "sheet.json")` reads `frame`, `spriteSourceSize` and `sourceSize` unchanged; the loader keeps the trim data so the frame can be drawn at its place inside the untrimmed cell. The origin is set on the sprite: `sprite.setOrigin(0.448, 1)` puts the pivot on the feet of the trimmed image. If frames in the same animation are trimmed by different amounts, a single origin value no longer lines up, which is the reason the workflow guide recommends a fixed anchor so every cell shares the same baseline.

## Which fields each importer actually reads

The [Godot 4 importer](https://github.com/terror668/godot-spritesheetgen-importer) reads TexturePacker JSON Hash and Array (`frames`, `animations`, `meta.image`, `meta.frameRate`, `meta.loop`, per-frame `duration`), a SpriteSheetGen `export.json` (`columns`, `rows`, `frameCount`, `fps`, `animationName`, `settings.ends`) and plain uniform-grid PNGs. One limit worth stating plainly: it does **not** read Aseprite `frameTags`, so an Aseprite atlas arrives as one animation over all frames. Timing comes from `duration`, else `frameRate`, default 10. It writes a `.tres` `SpriteFrames` resource with one `AtlasTexture.region` per frame; pivot stays a node-level `offset` in Godot.

The [Unity importer](https://github.com/terror668/unity-spritesheetgen-importer) parses TexturePacker hash/array, Aseprite JSON with `frameTags`, Phaser multi-atlas JSON, `export.json` and code-described grids. It writes through `ISpriteEditorDataProvider`: Sprite Mode Multiple, one `SpriteRect` per frame, pivot from `pivot` or `anchor`, else `ImportOptions.DefaultPivot`. Aseprite and `export.json` frames carry no per-frame pivot, so they get Unity's centre unless you pass a default such as `(0.5, 1)` for feet. Rotated frames are skipped with a warning because Unity cannot store them. Sprite IDs of same-named sprites are kept across a re-slice, so scene references survive.

The [Phaser 3 / PixiJS loader](https://github.com/terror668/phaser3-spritesheetgen-loader) accepts all of the above plus `parseGrid()`, and emits Phaser multi-atlas JSON, animation configs for `anims.fromJSON()`, a spritesheet loader config for regular grids, PixiJS spritesheet JSON and TexturePacker hash. Pivots stay normalized 0..1; for PixiJS the pivot is written as `anchor`, and PixiJS carries no timing so `animations` are plain frame-name lists. Aseprite `frameTags` become animations with `forward`, `reverse` and `pingpong` respected.

## Translating one format into another

The three importers are three answers to the same two problems: where is the rectangle, and where is the pivot.

- Rectangle: Godot and Phaser copy `frame` as is. Unity flips y using the *source* PNG height (read from the header, so a `Max Size` import setting that downscales the texture does not skew slices).
- Pivot: TexturePacker's normalized `pivot`/`anchor` passes through to Phaser and flips to `(x, 1 − y)` for Unity. `export.json`'s single `pivot` becomes a Unity `DefaultPivot` or a Phaser `{ pivot }` option; Godot applies it as an `offset` you set on the node.
- Timing: `duration` wins over `frameRate` everywhere; `settings.ends: true` or `meta.loop: false` becomes `repeat: 0` in Phaser and a non-looping animation in `.tres`.
- Trim: `spriteSourceSize` and `sourceSize` are preserved for Phaser and PixiJS; Unity and Godot store only the trimmed rectangle, so trimming offsets must come back through the pivot (Unity) or the node offset (Godot).

That last point is the practical takeaway. If your frames are trimmed with varying amounts on different sides and you need exact placement, either pack with a fixed anchor and equal cells, so every `sourceSize` and offset is identical, or feed the atlas to a reader that keeps `spriteSourceSize`. The two guides linked above cover the fixed-anchor export and the per-engine import settings (Nearest filtering in Godot, `Point` and `Compression: None` in Unity, `pixelArt: true` in Phaser) for the pixel-art side of the same pipeline.

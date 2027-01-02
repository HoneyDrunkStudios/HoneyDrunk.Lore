---
source: "https://dev.to/z50234/preventing-texture-bleeding-in-phaser-3-and-unity-2d-sprite-sheets-with-2px-edge-extrusion-5f5h"
title: "Preventing Texture Bleeding in Phaser 3 and Unity 2D Sprite Sheets With 2px Edge Extrusion"
author: "z50234"
date_published: "2027-01-02"
date_clipped: "2027-01-02"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
---

# Preventing Texture Bleeding in Phaser 3 and Unity 2D Sprite Sheets With 2px Edge Extrusion

When you pack individual PNG animation frames into a single atlas and scale the camera in Phaser 3 or Unity 2D, hairline seams from neighboring frames show up fast. Bilinear filtering samples slightly outside each frame's UV rect and pulls in either transparent zeros or the edge of an adjacent sprite.

The reliable fix inside browser-based packers like [FastSpriteSheet](https://fastspritesheet.com/) is **pixel extrusion** (also called padding/gutter bleed) before serializing metadata for the target engine.

## Edge-Pixel Extrusion in HTML5 Canvas

Unlike transparent padding—which creates dark halos against opaque backgrounds when filtered—extrusion copies each frame's 1px border outward by `extrude = 2` pixels:

```javascript
export function drawFrameExtruded(ctx, img, dx, dy, w, h, extrude = 2) {
  ctx.drawImage(img, 0, 0, w, h, dx, dy, w, h);
  ctx.drawImage(img, 0, 0, w, 1, dx, dy - extrude, w, extrude);
  ctx.drawImage(img, 0, h - 1, w, 1, dx, dy + h, w, extrude);
  ctx.drawImage(img, 0, 0, 1, h, dx - extrude, dy, extrude, h);
  ctx.drawImage(img, w - 1, 0, 1, h, dx + w, dy, extrude, h);
  ctx.drawImage(img, 0, 0, 1, 1, dx - extrude, dy - extrude, extrude, extrude);
  ctx.drawImage(img, w - 1, 0, 1, 1, dx + w, dy - extrude, extrude, extrude);
  ctx.drawImage(img, 0, h - 1, 1, 1, dx - extrude, dy + h, extrude, extrude);
  ctx.drawImage(img, w - 1, h - 1, 1, 1, dx + w, dy + h, extrude, extrude);
}
```

## Engine-Specific Import Settings

Packing frames inside the [sprite sheet packer](https://fastspritesheet.com/sprite-sheet-packer) solves the texture side; engine import settings finish the job:

- **Phaser 3**: emit JSON Hash metadata pointing each `frame` rect to the *inner* `(dx, dy, w, h)` bounds while advancing shelf coordinates by `w + extrude * 2` and `h + extrude * 2`.
- **Unity 2D**: keep **Sprite Mode: Multiple**, match **Pixels Per Unit** across idle/run sheets, and disable unnecessary mipmaps on crisp pixel-art atlases. Our [Unity 2D sprite sheet setup guide](https://fastspritesheet.com/guides/unity-2d-sprite-sheet-setup) covers the full slicing checklist.

Two pixels of extruded border costs negligible atlas memory while permanently removing camera-zoom flicker.

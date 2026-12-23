---
source: "https://dev.to/blade_long/slicing-a-unity-2d-sprite-sheet-from-json-with-ispriteeditordataprovider-45mp"
title: "Slicing a Unity 2D sprite sheet from JSON with ISpriteEditorDataProvider"
author: "blade long"
date_published: "2026-12-23"
date_clipped: "2026-12-23"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
---

# Slicing a Unity 2D sprite sheet from JSON with ISpriteEditorDataProvider

You have a PNG sheet and a JSON file that says where every frame is. The Sprite Editor can slice it by hand or by grid, but a grid does not know about trimmed frames, and nobody wants to click 48 rectangles. The proper fix is an Editor script that writes the slices for you through the same API the Sprite Editor itself uses: `ISpriteEditorDataProvider`.

This post walks through the pieces that trip people up, with the code from an MIT-licensed importer I maintain, [unity-spritesheetgen-importer](https://github.com/terror668/unity-spritesheetgen-importer) (full disclosure: I also build SpriteSheetGen, the sprite-sheet tool site it reads exports from). If you only want a working tool, install the package; if you want to understand what it does, read on.

## Why not `TextureImporter.spritesheet`?

The old recipe that still floats around forums looks like this:

```csharp
var importer = (TextureImporter)AssetImporter.GetAtPath(path);
importer.textureType = TextureImporterType.Sprite;
importer.spriteImportMode = SpriteImportMode.Multiple;
importer.spritesheet = new[] { new SpriteMetaData { name = "walk_0", rect = new Rect(0, 0, 64, 64) } }; // deprecated
importer.SaveAndReimport();
```

`TextureImporter.spritesheet` is a flat `SpriteMetaData[]`. It has no notion of sprite identity beyond the array position and name, so every re-slice risks changing the fileIDs of sub-assets, and every scene or AnimationClip that referenced the old sprites shows "Missing". Unity has deprecated it (Unity 6 marks it obsolete) in favour of the data-provider API, which models the texture as a set of *named* sprite rectangles plus a separate name→fileID mapping.

## The four-step shape of the new API

Every slice through the data-provider API follows the same four steps:

```csharp
using UnityEditor;
using UnityEditor.U2D.Sprites;
using UnityEngine;
using UnityEngine.U2D;

// 1. Get a provider for this importer
var factory = new SpriteDataProviderFactories();
factory.Init();
ISpriteEditorDataProvider provider = factory.GetSpriteEditorDataProviderFromObject(importer);

// 2. Bind it to the texture
provider.InitSpriteEditorDataProvider();

// 3. Read / write sprite rectangles
var rects = new List<SpriteRect>();
foreach (var frame in frames)
{
    rects.Add(new SpriteRect
    {
        name = frame.name,
        spriteID = GUID.Generate(),
        rect = frame.rect,           // Unity coordinates, see below
        alignment = SpriteAlignment.Custom,
        pivot = frame.pivot,         // normalised, 0..1
    });
}
provider.SetSpriteRects(rects.ToArray());

// 4. Write it back to the importer
provider.Apply();
importer.SaveAndReimport();
```

`factory.Init()` is easy to forget because nothing tells you to call it; without it `GetSpriteEditorDataProviderFromObject` returns something that does not know how to talk to a `TextureImporter`. Always check that the provider can actually create sprites before writing:

```csharp
var edit = provider.GetDataProvider<ISpriteFrameEditCapability>();
if (edit == null || !edit.GetEditCapability().HasCapability(EEditCapability.CreateAndDeleteSprite))
    throw new NotSupportedException("This importer cannot create sprites.");
```

That check exists for a reason: `GetSpriteEditorDataProviderFromObject` also works on objects other than `TextureImporter`s, and not all of them let you add sprites.

## The Y flip

JSON atlas formats (TexturePacker, Aseprite, SpriteSheetGen's `export.json`) all measure `y` from the **top** of the image. Unity's `SpriteRect.rect` is a `Rect` in texture space with its origin at the **bottom-left**, y up. Forget this and every sprite is correct except that it is a strip mirrored vertically, a strip of whatever happens to be one frame-height below the intended one.

The conversion is one line:

```csharp
// frame: x, y, w, h as written in the JSON (y from the top)
var rect = new Rect(frame.x, textureHeight - frame.y - frame.h, frame.w, frame.h);
```

The subtlety is `textureHeight`. It must be the height of the **source** PNG, not the height of the `Texture2D` you have in the project. If the texture's **Max Size** is 1024 and the sheet is 2048 px tall, Unity downscales the pixels, but `SpriteRect.rect` is still expressed in source pixels. Measure against `importedTexture.height` and everything is squashed into the top quarter.

Reading the real size is cheap: the PNG IHDR chunk stores width and height as big-endian 32-bit integers at byte offsets 16 and 20, after an 8-byte signature and the 4+4 byte chunk length/type header. Twenty-four bytes and you are done, no decoding:

```csharp
public static class PngSize
{
    public static bool TryRead(Stream stream, out int width, out int height)
    {
        width = height = 0;
        var header = new byte[24];
        int read = 0;
        while (read < header.Length)
        {
            int n = stream.Read(header, read, header.Length - read);
            if (n <= 0) return false;
            read += n;
        }
        // 137 80 78 71 13 10 26 10 = PNG signature; "IHDR" at 12..15
        width  = (header[16] << 24) | (header[17] << 16) | (header[18] << 8) | header[19];
        height = (header[20] << 24) | (header[21] << 16) | (header[22] << 8) | header[23];
        return width > 0 && height > 0;
    }
}
```

Then compare that to `importer.maxTextureSize` and warn, so the artist learns that their 2048 sheet is being shrunk to 1024 rather than wondering why the sprite is blurry:

```csharp
if (srcW > importer.maxTextureSize || srcH > importer.maxTextureSize)
    Debug.LogWarning($"{name} is {srcW}x{srcH} but Max Size is {importer.maxTextureSize}; sprites will be downscaled.");
```

## Pivots, flipped the same way

`SpriteRect.pivot` is normalised inside the frame rectangle, 0 to 1 on both axes, and `alignment` must be `SpriteAlignment.Custom` for it to be honoured. Atlas JSON gives pivots (or "anchors") normalised with the origin at the top-left, so the same flip applies to the y component:

```csharp
var rect = new SpriteRect { name = f.name, rect = r, alignment = SpriteAlignment.Center };
if (f.hasPivot)
{
    rect.alignment = SpriteAlignment.Custom;
    rect.pivot = new Vector2(f.pivot.x, 1f - f.pivot.y);
}
```

A frame with no pivot in the JSON gets a default you choose, which is useful for characters: a default of `(0.5, 1)` in source terms (feet-centre, top-left origin) lands at Unity `(0.5, 0)`, exactly where a bottom-anchored character pivot should be.

## Keeping references stable: the name→fileID table

Here is the part that makes the modern API worth the switch. Since 2021.2 a sprite's identity inside the texture is not just its rectangle. Unity keeps a table that maps sprite *names* to the *fileIDs* used by scenes and AnimationClips. The provider exposes it through `ISpriteNameFileIdDataProvider`:

```csharp
// collect the IDs of sprites that already exist by name
var ids = new Dictionary<string, GUID>();
foreach (var existing in provider.GetSpriteRects() ?? new SpriteRect[0])
    if (!string.IsNullOrEmpty(existing.name))
        ids[existing.name] = existing.spriteID;

var pairs = new List<SpriteNameFileIdPair>();
foreach (var sprite in plan)
{
    GUID id;
    if (!ids.TryGetValue(sprite.name, out id)) id = GUID.Generate();
    sprite.spriteID = id;                 // reuse the old ID for a same-named sprite
    pairs.Add(new SpriteNameFileIdPair(sprite.name, id));
}
provider.SetSpriteRects(rects.ToArray());

var nameFileIds = provider.GetDataProvider<ISpriteNameFileIdDataProvider>();
if (nameFileIds != null)                  // null on versions without the table
    nameFileIds.SetNameFileIdPairs(pairs);
provider.Apply();
```

The rule is: **a sprite that keeps its name keeps its ID**. Add twelve attack frames between two existing ones in the atlas, re-slice, and the walk frames you had already wired into an Animator keep their fileIDs because their names did not change. Sprites that disappear from the sheet are dropped by `SetSpriteRects`, as they should be. The slices end up in the texture's `.meta` file, so commit it.

## Getting a consistent sheet in the first place

The slicer only works as well as the JSON it is given. If the frames come out of a video clip or an AI model, they are rarely aligned or cleanly keyed. The [step-by-step Unity and Phaser import guide](https://spritesheetgen.com/guides/unity-phaser-sprite-sheet-import/) covers the settings that matter for Unity (Sprite Mode Multiple, Point filter, no compression for pixel art), and the [sprite sheet cutter](https://spritesheetgen.com/sprite-sheet-cutter/) is handy in the other direction: split an existing sheet into individual frame PNGs by grid, with automatic grid detection, when you want to re-pack it.

## Testing it without a Unity licence

The editor layer is the only part that cannot run outside the Editor. Everything else, JSON parsing, the Y flip, pivot conversion, name matching, the PNG header reader, can live in plain C# with no `UnityEngine` types. The importer splits it exactly that way: `Editor/Parsing` is a .NET Standard 2.1 library (Unity's API profile), and the tests compile it and run with:

```shell
dotnet run --project "Tests~/SpriteSheetGen.Importer.Tests.csproj"
```

58 tests, no test framework packages, running on Ubuntu and Windows in GitHub Actions. A slicer test is just input and expected output:

```csharp
var sheet = new SpriteSheet(frames: new[] {
    new SheetFrame("walk_0", new SheetRect(64, 32, 32, 48), rotated: false),
});

var plan = Slicer.Plan(sheet, textureWidth: 256, textureHeight: 128);

var s = plan.Sprites.Single();
Assert.Equal(0, s.Rect.X);
Assert.Equal(128 - 32 - 48, s.Rect.Y);   // 48: bottom-left origin
Assert.Equal(32, s.Rect.W);
```

The editor layer that calls `InitSpriteEditorDataProvider`, `SetSpriteRects` and `SetNameFileIdPairs` is *not* exercised in CI, because there is no Unity licence on the runner. Be honest about that in your own README too: the four-step API is small and well documented, but "58 tests pass" does not prove the Editor calls work in your project, so try the package on a copy of a real project first.

One more thing worth knowing before you pack anything: Unity cannot store rotated sprites. TexturePacker's "rotation" option saves space by turning frames 90°, and there is no `SpriteRect` field for it. Turn rotation off in the packer, or accept that those frames are skipped and named in a warning.

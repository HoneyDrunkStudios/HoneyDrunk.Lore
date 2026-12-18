---
source: "https://dev.to/zzskm/adding-korean-to-a-unity-game-without-shipping-a-font-a-runtime-textmeshpro-atlas-k4n"
title: "Adding Korean to a Unity game without shipping a font (a runtime TextMeshPro atlas)"
author: "zzskm"
date_published: "2026-12-18"
date_clipped: "2026-12-18"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Technical Art & Creator Tools"]
---

# Adding Korean to a Unity game without shipping a font (a runtime TextMeshPro atlas)

Black Future '88 on Steam has no Korean localization, so I built an unofficial patch as a BepInEx 5 plugin. The repository ([zzskm/BF88-KoreanPatch](https://github.com/zzskm/BF88-KoreanPatch)) holds the plugin code, a PowerShell installer, and one text file with 1,343 Korean lines.

I wanted to avoid two common problems with fan patches: distributing copyrighted game assets (extracted text, fonts, images) and overwriting game files. Steam's file verification restores those files, so the plugin injects Korean at runtime instead. `translation/KO.txt` maps localization keys to Korean strings, and any untranslated key falls back to the English text already on the player's machine. You still need to own the game to use it.

## A TextMeshPro font with no font file

Regular Unity UI text was easy to fix. The game already ships Noto Sans CJK as a dynamic font, so pointing the font replacement table at it adds Hangul support immediately.

TextMeshPro (TMP) was the real blocker. The game's bundled TMP fonts lack Hangul, and its TMP version is too old to generate dynamic font assets at runtime. Baking a Hangul TMP font and shipping it would have been straightforward, but shipping font files was off the table.

Instead, [Fonts.cs](https://github.com/zzskm/BF88-KoreanPatch/blob/main/src/BF88KoreanPatch/Fonts.cs) builds a `TMP_FontAsset` at runtime from the game's own Noto font:

1. Collect all unique characters in `KO.txt` (748 Hangul syllables) plus ASCII, and rasterize them into Noto's dynamic texture at 48 px.
2. Read the alpha pixels back via a `RenderTexture`.
3. Convert each glyph bitmap into a signed distance field (SDF) using a Euclidean distance transform (Felzenszwalb and Huttenlocher).
4. Pack the SDF glyphs into a single 2048-pixel-wide atlas and wrap it in a `TMP_FontAsset`.

```csharp
font.RequestCharactersInTexture(new string(chars.ToArray()), RasterSize, FontStyle.Normal);
var src = ReadAlpha(font.material.mainTexture, out sw, out sh);
if (cell.W > 0 && cell.H > 0)
    cell.Sdf = MakeSdf(src, sw, sh, ci, cell.W, cell.H);
```

The font material clones an existing TMP SDF material from the game and swaps `_MainTex` for the new atlas. Registering the asset in both the game's resource cache and `TMP_Settings.fallbackFontAssets` ensures Hangul renders even where TMP text bypasses the game's font localization.

The trade-off is a brief pause the first time a dialogue box opens while the atlas builds. If a player nickname or an edited line introduces a missing character later, the plugin rebuilds the atlas with that character included.

## Fixing vanishing lines in legacy Text

Legacy Unity `Text` components failed in a different way. With `VerticalWrapMode.Truncate`, a line that barely exceeds its container height does not get clipped; it disappears completely. Because Noto Sans CJK has a taller line height than the original pixel font, a 43 px line vanished inside a 44 px box.

For single-line boxes containing Hangul (those shorter than 1.5 line heights), the plugin switches vertical overflow to `Overflow` while leaving taller multi-line boxes on `Truncate`:

```csharp
if (h <= 0f || h >= lineH * 1.5f) return;
t.verticalOverflow = VerticalWrapMode.Overflow;
```

## Resolving Korean particles at runtime

Korean grammatical particles come in pairs depending on whether the preceding syllable ends in a consonant (similar to *a/an* in English). With dynamic item names and numbers in game strings, a hardcoded particle is often wrong. Instead, `KO.txt` stores both forms in parentheses (for example `i/ga`) and resolves them at display time.

[Josa.cs](https://github.com/zzskm/BF88-KoreanPatch/blob/main/src/BF88KoreanPatch/Josa.cs) attaches `Josa.Resolve` as a Harmony prefix to the `Text.text` and `TMP_Text.text` setters. From each parenthesized pair, it scans backward past rich-text tags (like `<color=#ffcc00>`) and closing quotes or brackets to inspect the last meaningful character:

- **Hangul syllables:** `(codePoint - 0xAC00) % 28` gives the final consonant index (`0` means none).
- **Digits:** Mapped to the final consonant of their Korean reading. For instance, `1` (*il*) ends in *l* and `3` (*sam*) ends in *m*. Because the *ro/euro* particle uses *-ro* after a vowel or *l*, `1` takes *-ro* while `3` takes *-euro*.
- **Latin letters or icon tokens:** Left unchanged, keeping the pair as written.

```csharp
// final consonant of the Korean reading: yeong, il, i, sam, sa, o, yuk, chil, pal, gu
private static readonly int[] DigitJong = { 21, 8, 0, 16, 0, 0, 1, 8, 8, 0 };

if (c >= '0' && c <= '9') return DigitJong[c - '0'];
return -1;
```

## Hot-reloading lines

Fixing a typo used to require restarting the game. Now `KO.txt` sits next to the plugin, and the plugin checks its timestamp whenever the game regains window focus. If the file changed, it reloads the strings, clears the localization cache, and reapplies the current language. Alt-tabbing back from a text editor is enough to see the change the next time a screen opens.

## Drawing the flag in code

The language selector displays a flag sprite for each language. Rather than shipping a PNG, `FlagIcon.Create()` in [FlagIcon.cs](https://github.com/zzskm/BF88-KoreanPatch/blob/main/src/BF88KoreanPatch/FlagIcon.cs) draws a 96x64 South Korean flag directly into a `Texture2D` using coordinate math.

## Safe installs, updates, and removal

The official languages use IDs 0 through 5, so the plugin registers Korean as ID 60. If ID 60 were saved to the game's settings file and the player later uninstalled the patch, the game could fail trying to load a missing language.

To prevent this, the plugin never writes 60 to disk:

- **On save:** A prefix on `SettingsDAO.SaveQuietly` swaps the ID to `0` (English) before writing. The same prefix saves the Korean preference in the plugin's own config, and a finalizer restores `60` in memory.
- **On load:** A postfix on `SettingsDAO.Get` restores Korean if the plugin config enables it, while still respecting any other language the player picked manually. First launch after installation enables Korean automatically.

Two extra guards handle game updates and mismatched installs:

- **Startup fail-safe:** If Harmony patching throws an exception after a game update, the plugin unpatches itself, logs the failure, and lets the game boot cleanly in English.
- **DLL hash check:** Instead of bundling `Assembly-CSharp.dll`, the release zip stores the expected SHA-256 hash of that DLL in `manifest.txt`. The installer hashes the local DLL and prompts for confirmation if they differ.

## What it does not do

- Dialogue uses Noto Sans CJK instead of the game's pixel fonts, so it looks different from the original UI.
- The first dialogue box pauses briefly while the TMP atlas builds.
- The `.bat` installer scripts do not run on Steam Deck or Linux; installation requires copying the files manually and setting `WINEDLLOVERRIDES="winhttp=n,b" %command%` as the launch option.
- Tested only on Steam build `5740114`.

For troubleshooting, `BepInEx\config\bf88.koreanpatch.cfg` exposes two debug flags. `Debug.TraceText` logs the font, size, and bounding box of Hangul text. `Debug.DumpTmpAtlas` exports the runtime atlas to `tmp_atlas.png`. If you built a similar Unity patch, or hit a layout issue with this one, comment or open an issue on the repository.

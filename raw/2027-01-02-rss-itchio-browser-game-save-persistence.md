---
source: "https://bananafest-destiny.com/zoo/itch-io-browser-game-saves-lost-after-update"
title: "Why your browser game loses its saves on itch.io, and how to keep them"
author: "Bananafest Destiny"
date_published: "2026-12-31"
date_clipped: "2027-01-02"
category: "Game Development / Unity"
source_type: "rss"
---

# Why your browser game loses its saves on itch.io, and how to keep them

A Unity game on itch.io can lose every save when you update it. Other games crash when saving is blocked, or share their save slots with a stranger's game. We tested our own games in three browser engines on 31 December 2026. Here's each cause, the code that fixes it, and a checker that reads your ZIP.

If every player lost their save when you uploaded a new version, and you made the game in **Unity**, that's the usual cause. Unity names its save folder after your game's web address. itch.io gives each new upload a new address, so the game looks in a new, empty folder.

Plain `localStorage` isn't tied to that folder, and it survives an update. Here are the other ways saves go missing:

| What players tell you | The likely cause |
| --- | --- |
| "Everything reset after the update" | Unity's save folder moved. Or you renamed a Godot 4 project, or ticked SharedArrayBuffer support |
| "It never saves for me" | Their browser blocks it, or forgets it. Often Safari, an iPad, Brave or a private window |
| "The game won't even start" | It touches `localStorage` with no `try`, and the browser blocks that |
| "I have somebody else's save" | Two games use the same save name. All games on itch.io share one store |
| "My save isn't on the other site" | Each website gets its own store. That's normal |

## Check your ZIP

This looks at how your game saves, and for the mistakes on this page.

It reads code, and doesn't run it. For Unity and Godot, the saving is in compiled code it can't read, so it goes by the kind of build.

## What we tested

We have several games on itch.io. We saved something in one of them, Moonpeep, then closed the browser and came back.

| Browser | Save still there? | With third-party cookies blocked |
| --- | --- | --- |
| Chromium 161 | Yes | Any use of `localStorage` is an error |
| Firefox 162 | Yes | Any use of `localStorage` is an error |
| WebKit 27.2 on Linux | Yes | Not tested |

WebKit is the engine inside Safari, but this isn't Safari, which has a stricter rule, further down. We don't have one to test.

Then we opened a different game of ours, Derelict. **It could read what Moonpeep had saved**, in all three. itch.io [runs games from one address](https://itch.io/t/3099694/notice-for-html-game-devs-upcoming-change-to-cdn-domain), `html-classic.itch.zone`, and a browser keeps one store per address. So your game shares its store with every other game that player has opened there.

There's one exception. If you tick **SharedArrayBuffer support** on your edit page, your game moves to `html.itch.zone`. Decide that before you launch, because [the move leaves every save behind](https://itch.io/t/2025776/experimental-sharedarraybuffer-support).

## Save in a way that survives

Four rules cover most of it:

1. **Put your game's name in the save's name.** `moonpeep.save`, not `save`.
2. **Never call `localStorage.clear()`.** On itch.io it empties every game's saves. Remove your own by name.
3. **Put a `try` around every use.** When the browser blocks saving, just reading `localStorage` stops your code.
4. **Keep it small.** A browser [stores up to 5 MiB](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria) of this per address, and here that's shared too.

This does all four:

```
const KEY = "your-game-name.save"; // choose once, then never change it
let last = null;                   // holds the save if the browser won't

function save(state) {
  last = JSON.stringify(state);
  try {
    localStorage.setItem(KEY, last);
    return true;
  } catch {
    return false;                  // blocked, or full: tell the player
  }
}

function load() {
  try {
    last = localStorage.getItem(KEY) ?? last;
  } catch {}
  return fromText(last);
}

function fromText(text) {
  try {
    return JSON.parse(text);
  } catch {
    return null;                   // damaged: start a new game, don't crash
  }
}
```

We ran it inside a frame from another address, the way itch.io shows a game, in the same three engines. With cookies blocked in Chromium and Firefox, `save()` returned false and the game could carry on.

**If your game already uses a name like `save`,** read the old name once, write it under the new one, and leave the old one alone. It may belong to someone else's game by now, so check that it looks like yours first.

### Give players a code to keep

Nothing you store in a browser is safe for good. Someone clears their history, or moves to another computer. itch.io's founder gave developers [two choices](https://itch.io/t/3099694/notice-for-html-game-devs-upcoming-change-to-cdn-domain) when the site had to change its games' address in 2023, which cut games off from their old saves:

> You will either need to provide a way to export and import save game data in your game, or you will need to integrate with a hosted API that provides save data storage

The first is a few lines. Show the code in a text box, and let people paste it back:

```
const toCode = (state) => btoa(encodeURIComponent(JSON.stringify(state)));

function fromCode(code) {
  try {
    return fromText(decodeURIComponent(atob(code.trim())));
  } catch {
    return null;                   // not a save code
  }
}
```

A player can change that code and cheat. For most games that's fine. Just don't trust it for a leaderboard.

## Unity

[Unity's own page](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) says the web save folder's name is

> an MD5 hash generated from the URL of the directory containing the application's web page

And itch.io's founder [said in 2017](https://itch.io/t/140214/persistent-data-in-updatable-webgl-games):

> Games are always served from the same domain, but their path in the domain changes every time you upload a new build.

Put those together and each update starts from nothing. Developers report the same for `PlayerPrefs`, which Unity also keeps in the browser's IndexedDB.

The way out is to save in `localStorage` instead, under a name you choose. Put this in your project as `Assets/Plugins/WebSave.jslib`:

```
mergeInto(LibraryManager.library, {
  WebSaveWrite: function (key, text) {
    try {
      localStorage.setItem(UTF8ToString(key), UTF8ToString(text));
      return 1;
    } catch (e) {
      return 0;
    }
  },
  WebSaveRead: function (key) {
    var text = "";
    try {
      text = localStorage.getItem(UTF8ToString(key)) || "";
    } catch (e) {}
    var size = lengthBytesUTF8(text) + 1;
    var buffer = _malloc(size);
    stringToUTF8(text, buffer, size);
    return buffer;
  },
});
```

And call it from C#:

```
using System.Runtime.InteropServices;
using UnityEngine;

public static class WebSave {
  const string Key = "your-game-name.save";

#if UNITY_WEBGL && !UNITY_EDITOR
  [DllImport("__Internal")] static extern int WebSaveWrite(string key, string text);
  [DllImport("__Internal")] static extern string WebSaveRead(string key);
#else
  static int WebSaveWrite(string key, string text) {
    PlayerPrefs.SetString(key, text);
    PlayerPrefs.Save();
    return 1;
  }
  static string WebSaveRead(string key) { return PlayerPrefs.GetString(key, ""); }
#endif

  public static bool Save(object state) { return WebSaveWrite(Key, JsonUtility.ToJson(state)) == 1; }
  public static string Load() { return WebSaveRead(Key); }
}
```

It follows [Unity's example](https://docs.unity3d.com/Manual/web-interacting-code-example.html) for passing text both ways. We ran the JavaScript half on its own and it worked. **We don't have Unity, so we haven't run the two together.** Try it on a hidden itch.io page, and upload twice, before you rely on it.

Two more things about Unity:

- **Save big files?** Some developers [use a fixed folder](https://ddmeow.net/en/game-dev/save-persistent-itch-io/) such as `/idbfs/your-game-name/` in place of `persistentDataPath`. Commenters there say their files vanished on reload, so read the next point too.
- **Files can stay in memory and never be stored.** Unity has [a setting](https://docs.unity3d.com/Manual/web-templates-build-configuration.html) for that, `autoSyncPersistentDataPath: true`. It covers the normal folder. For any other folder, your code has to call `FS.syncfs` itself.

## Godot

Godot's `user://` folder isn't named after the web address, so an update doesn't move it. What to watch for depends on the version. We read this in [Godot's source code](https://github.com/godotengine/godot/blob/4.3-stable/platform/web/os_web.cpp), and didn't test it:

- **Godot 4** puts saves in a folder named after your project. Rename the project, and the old saves are left behind.
- **Godot 3** uses one folder with no name in it. On itch.io, `user://save.dat` would be the same file for every Godot 3 game. Call it `user://your-game-name.dat`.

[Its docs](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html) have a line for players as well:

> When playing a game presented in an iframe, third-party cookies must also be enabled.

`OS.is_userfs_persistent()` tells you whether saving should work, but the docs warn it can say yes when the answer is no.

## RPG Maker MV

MV names its saves `RPG File1`, `RPG File2` and so on, whichever game it is. [Its public code](https://github.com/rpgtkoolmv/corescript/blob/master/js/rpg_managers/StorageManager.js) shows it, in `StorageManager.webStorageKey`. Change those names before you upload, or your players' slots can be overwritten by another MV game.

## Safari

Safari is different, and you can't fix it from inside your game. [WebKit's page on tracking](https://webkit.org/tracking-prevention/) says:

> Third-party LocalStorage and IndexedDB are partitioned per first-party website and also made ephemeral.

On itch.io, your game is the third party. "Ephemeral" means the save is gone when the player quits the browser. There's no error, so your game can't tell. A developer whose iPad players "lost hours of progress" [found the same](https://itch.io/t/2636350/localstorage-doesnt-work-for-html5-games-on-ipad-by-default): every save worked, and none lasted.

Brave [described something similar](https://brave.com/privacy-updates/7-ephemeral-storage/) in 2021: it clears this kind of storage when the site is closed.

So for these players:

- offer the save code from above, and say so on the page
- or put the game on your own site too, where it isn't inside someone else's page. Even there, Safari can delete saves after seven days of using the browser without a visit

## What other game sites want

| Site | How it wants you to save |
| --- | --- |
| CrazyGames | Through [its Data module](https://docs.crazygames.com/requirements/account-integration/), or its automatic copy of local saves. One of its methods is required if your game has progress |
| Poki | `localStorage` is fine, in [a `try`](https://developers.poki.com/guide/requirements-quality). "Your game must stay playable" when it's blocked |
| GamePix | `localStorage`. [Its SDK copies it](https://partners.gamepix.com/sdk/doc/javascript) for you, if it loads before your game. It misses IndexedDB |
| Y8 | [Cloud saves](https://docs.y8.com/sdk/cloud-storage/) for players who sign in, up to 30 KB a value |
| Yandex Games | [Its player data](https://yandex.com/dev/games/doc/en/sdk/sdk-player), up to 200 KB. Progress has to survive a refresh |
| Playgama | Only through [its Storage](https://wiki.playgama.com/playgama/bridge-sdk/api), "never through localStorage" |
| Wavedash | [Cloud files](https://docs.wavedash.com/sdk/cloud-saves), if you want them |
| itch.io | Nothing of its own |

That's one more reason to keep saving in two functions of your own. Change what's inside them for each site, and leave the game alone. [Here's which sites need their code in your game](https://bananafest-destiny.com/zoo/do-you-need-an-sdk-for-crazygames-poki-y8).

## If you're the player

- Play in a normal window, not a private one.
- Allow third-party cookies for itch.io in your browser's settings.
- Use the same browser on the same computer each time.
- On an iPad or in Safari, expect browser saves on itch.io not to last. If the game has a download or a save code, use that.

## Test your own

1. Play until the game saves. Close the whole browser, open it, and look.
2. Upload a new version to a hidden page, and look again. This is the one that catches Unity.
3. Block third-party cookies in the browser's settings. The game should still start.

## What we couldn't check

We had no Safari, no iPad and no Unity. What we say about those comes from their makers' pages and from developers' reports. We haven't read how Construct or GameMaker name their saves, so test those with the steps above.

If your game doesn't start at all on itch.io, that's usually the files: [here's how to fix a blank screen](https://bananafest-destiny.com/zoo/itch-io-html5-game-blank-screen-403-too-many-files-in-zip).

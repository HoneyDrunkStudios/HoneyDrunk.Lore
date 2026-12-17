---
source: "https://dev.to/ancoachstudio/when-onpointerup-never-comes-fixing-a-virtual-joystick-that-got-stuck-in-unity-58lm"
title: "When OnPointerUp never comes: fixing a virtual joystick that got stuck in Unity"
author: "AncoachStudio"
date_published: "2026-12-17"
date_clipped: "2026-12-17"
category: "Game Development / Unity"
source_type: "rss"
---

# When OnPointerUp never comes: fixing a virtual joystick that got stuck in Unity

Players of our mobile action RPG started sending the same report a few days after an update: *the move pad sometimes locks in one direction, and the character keeps walking until I restart the game.*

We could not reproduce it by dragging fast, by lifting the finger off-screen, or by tapping buttons next to the pad. The cause turned out to be simpler, and a little uncomfortable: **Unity's Input System UI module does not guarantee an `OnPointerUp` for every `OnPointerDown`.**

This post walks through why, why it only became a "restart the game" bug after one of our own changes, and the small fix that covers it.

## The setup

The battle screen uses a floating joystick. Touching anywhere in the lower field area spawns the pad under the finger. To keep a second finger (pressing the attack or teleport button) from stealing the pad, the pad remembers **which pointer owns it** and rejects every other press until that pointer is released.

```csharp
public void OnPointerDown(PointerEventData e)
{
    if (_pointer != NoPointer) return;   // someone already owns the pad
    _pointer = e.pointerId;
    // ...move the ring under the finger, start reading direction
}

public void OnPointerUp(PointerEventData e)
{
    if (e.pointerId != _pointer) return;
    _pointer = NoPointer;                // release ownership
    // ...reset the handle, stop moving
}
```

This is a very normal pattern. It also assumes `OnPointerUp` always arrives.

## Where the "up" gets lost

Reading `InputSystemUIInputModule` (Input System package), there are a few paths where a pressed pointer is removed or reset **without** an up event being sent to the object that received the down:

1. **Focus loss.** When the application loses focus and `Run In Background` is off, the module stops processing the pointer. If the finger is lifted while focus is gone, the touch is later removed when focus returns, but the press is never "released" through the normal path.
2. **Module enable/disable.** `ResetPointers` on `OnEnable`/`OnDisable` sends exit events, not up events.
3. **Switching device types.** When mouse or pen input arrives, touch pointers are exited and removed.

On phones, case 1 is easy to hit without noticing: pull down the notification shade, a game-booster overlay, a system dialog, a low-battery popup. Hold the pad, something steals focus for a moment, lift your finger, come back.

Before our update this was harmless. The pad was fixed in place, so the next press on the ring sent a fresh down and up and everything recovered. After we added the ownership rule, the stale `_pointer` **rejected every new press**, and the ring itself is not raycastable (so touches pass through to buttons underneath). There was no path left to recover. The character kept walking in the last direction until the scene reloaded.

## The fix: trust the device, not the event

While the pad is held, we check every frame whether the finger that started the press is **actually still down** on the device. The UI event gives us the device and touch id at press time through `ExtendedPointerEventData`:

```csharp
public static void CapturePress(PointerEventData e, out InputDevice device, out int touchId)
{
    var ext = e as ExtendedPointerEventData;
    device  = ext != null ? ext.device  : null;
    touchId = ext != null ? ext.touchId : 0;
}

public static bool IsPressStillDown(InputDevice device, int touchId)
{
    if (device == null) return true;                          // unknown: fall back to the up event
    if (!device.added || !device.enabled) return false;       // device removed or disabled
    if (device is Touchscreen ts)
    {
        if (touchId == 0) return ts.press.isPressed;
        var touches = ts.touches;
        for (int i = 0; i < touches.Count; i++)
            if (touches[i].touchId.value == touchId)
                return touches[i].press.isPressed;
        return false;                                         // that touch is gone
    }
    if (device is Pointer p) return p.press.isPressed;        // mouse / pen
    return true;
}

void Update()
{
    if (_pointer == NoPointer || IsPressStillDown(_pressDevice, _pressTouchId)) return;
    Release(null);   // the up never came; release ownership ourselves
}
```

A few details that mattered:

- **Unknown device returns `true`.** If we cannot tell, we keep the old behaviour and wait for the up event, so the fix cannot release a pad that is genuinely held.
- **Match the touch by `touchId`, not by slot index.** Slots get reused; the id is what identifies the finger.
- **The check only runs while held**, and it is a short loop over a fixed array, so it allocates nothing per frame. We verified zero GC allocation over 100,000 checks.

## How we tested it

The hard part was reproducing a lost event on purpose.

**In the editor:** we added a virtual `Touchscreen` and drove it with `InputState.Change` so the real UI module processes the touches. Then we released the touch while the module was told it had no focus. On the old build the pad stayed at a fixed direction and the character drifted about 1.6 m in 30 frames with no finger down, and new presses were rejected. With the fix, the pad released within one frame. We also checked that a normal hold of 60 frames was never released by mistake and that a second finger never took the pad.

**On a real device:** with `adb`, we held the pad using `input motionevent DOWN/MOVE`, opened the notification shade with `cmd statusbar expand-notifications`, sent `UP` while the shade had focus, then returned to the game. The ring (which is only visible while held) disappeared, and the next touch worked normally.

We also ran the scenarios players described ("drag fast", "the buttons are too close") nine different ways. None of them locked the pad on their own: the module merges a same-frame release and re-press into a proper up. The trigger was always something taking focus. The fix covers all of those, whatever the trigger is.

## Takeaway

If you tie **state** (ownership, a lock, a hold) to a single `OnPointerUp`, give it a second way out that reads the real device. Input System UI can lose the up, and on mobile it happens more often than you would think.

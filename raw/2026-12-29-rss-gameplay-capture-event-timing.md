---
source: "https://dev.to/mantaarcade/timing-a-gameplay-clip-with-a-csv-and-three-deliveries-2djg"
title: "Timing a gameplay clip with a CSV and three deliveries"
author: "Manta Arcade"
date_published: "2026-12-28"
date_clipped: "2026-12-29"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Technical Art & Creator Tools"]
---

# Timing a gameplay clip with a CSV and three deliveries

The cook in our restaurant game gets hired once. The bear who owns the place keeps running between the griddle and the counter. To cut an 11.9-second clip of that routine in three languages, we used two things the game already knew about each frame. Did we just hire someone? Is the bear carrying anything?

The capture writes a CSV row per frame. Negative frame numbers belong to the warm-up, where a hire can already appear in the log. The hire has an explicit event. For the deliveries, the useful signal in this particular scene is the transition from carrying something to carrying nothing. Here’s the timing code stripped down to the two columns and the frame number.

```python
def cut(rows):
    rows = [r for r in rows if int(r["frame"]) >= 0]
    hire = next(int(r["frame"]) for r in rows if r["event"] == "hire")
    drops = [
        int(b["frame"])
        for a, b in zip(rows, rows[1:])
        if int(b["frame"]) > hire and int(a["carry"]) and not int(b["carry"])
    ]
    if hire < 120 or len(drops) < 3:
        raise ValueError("Need two seconds of lead-in and three deliveries")
    start = hire - 120
    return start, drops[2] + 45, [f - start for f in drops[:3]]
```

At 60 fps the hire lands two seconds into the edit. The three deliveries in the English cut land at frames 268, 469 and 669. The last 45 frames give you three quarters of a second to see the final handoff. The end index is exclusive.

One easy mistake is to place a sound effect at the frame number from the CSV. The editor starts counting at zero again after the cut. That subtraction in the last line is what keeps the coin sound with the toast.

The fragile part is the meaning of an empty paw. If the bear could drop food in a bin along the way, this code would count that too. Before using it for a different shop, I’d check the frames around each drop or log a dedicated handoff event.

The clip is from our game, Idle Bear Restaurant Tycoon, on [Android](https://play.google.com/store/apps/details?id=com.sognora.games.pixelfeast) and [iPhone](https://apps.apple.com/app/id6835945126).

*Written with AI assistance using our capture code and gameplay footage.*

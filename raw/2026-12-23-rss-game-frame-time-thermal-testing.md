---
source: "https://dev.to/testers_hub/game-performance-testing-fps-frame-time-and-heat-5cpg"
title: "Game Performance Testing: FPS, Frame Time and Heat"
author: "Testers HUB"
date_published: "2026-12-23"
date_clipped: "2026-12-23"
category: "Game Development / Unity"
source_type: "rss"
---

# Game Performance Testing: FPS, Frame Time and Heat

*A repeatable routine you can run on every build, without a lab full of devices*

Game performance testing means playing a real build on real target phones for long enough to see how frame time, temperature and memory change, then comparing the numbers against a budget you set before testing. An average FPS number from a two-minute run on your own flagship phone is not a performance test.

Below is the routine we use on mobile game builds, with the commands and a pass/fail sheet you can copy.

## What does game performance testing actually measure?

Four things, in this order of importance for players:

**1. Frame time consistency.** Players feel spikes, not averages. A game that holds 16 ms and spikes to 60 ms every few seconds feels worse than one that sits at a steady 33 ms.
**2. Sustained performance.** How the game runs after 20 to 30 minutes, once the phone is warm and the chip starts throttling.
**3. Memory and stability.** Memory growth across levels, and crashes or OS kills when the game goes to the background.
**4. Load times.** Cold start, level loads and returning from the background.

## How do you set a frame time budget?

Turn your target frame rate into milliseconds before anyone opens the build:

| Target | Frame time budget |
| --- | --- |
| 30 FPS | 33.3 ms |
| 60 FPS | 16.7 ms |
| 90 FPS | 11.1 ms |
| 120 FPS | 8.3 ms |

Then write the rule down, for example: "95% of frames under 16.7 ms in the main gameplay scene, no single frame over 100 ms outside loading screens." Now a tester can fail a build with a number instead of "it feels laggy".

On high-refresh-rate phones, check what the game actually targets. A game that uncaps to 120 or 144 Hz on a gaming phone can run hotter and throttle sooner than one capped at 60.

## Which devices should you test on?

Three tiers is the minimum that tells you something:

- **Low end:** the cheapest phone in your target market, usually an older Android with 3 to 4 GB of RAM.
- **Mid-range:** the phone most of your players actually own.
- **High-end:** one recent iPhone and one recent Android flagship.

If your analytics or store console shows your top device models, test those first. Emulators are fine for functional checks but tell you nothing about heat or throttling.

## How do you run a 30-minute heat test?

This is the check most teams skip, and the one players notice.

1. Charge the phone to about 80% and unplug it, because charging adds heat and changes the result.
2. Set brightness to a fixed level and turn off battery saver.
3. Play the heaviest scene (busy combat, many particles, a full lobby) for 30 minutes.
4. Log temperature and frame time every few minutes.

On Android, you can log battery temperature from a laptop while the tester plays:

```shell
# prints battery temperature every 30 s (value is in tenths of a degree C, so 412 = 41.2 °C)
while true; do
  echo "\((date +\%T)\)(adb shell dumpsys battery | grep temperature)"
  sleep 30
done
```

And check the thermal status the OS reports:

```shell
adb shell dumpsys thermalservice | grep -i "thermal status"
```

**For frame timing, use the profiler that matches your engine and platform rather than guessing:**

- **Unity:** the Profiler connected to a development build on the device.
- **Unreal:** stat fps and stat unit on device, then Unreal Insights for detail.
- **Godot:** the Profiler and Monitors tabs while running with remote debug on the device.
- **Android system level:** a Perfetto system trace or Android GPU Inspector.
- **iOS:** Xcode Instruments with the Game Performance template.

Write down three numbers at minute 1, 10, 20 and 30: frame time (or FPS), temperature, and memory. If frame time climbs while the scene stays the same, you are looking at throttling.

## What should a game performance bug report contain?

Performance bugs get closed as "cannot reproduce" when the report is vague. Include:

- Device model, OS version, build number and graphics settings
- Scene or level, and what was happening on screen
- Minutes into the session, battery level and whether it was charging
- Frame time or FPS before and during the drop
- A profiler capture or trace file, plus a short screen recording

Copy-paste pass/fail sheet:-

| Check | Pass rule (example) | Result |
| --- | --- | --- |
| Frame time, main scene | 95% of frames under budget |  |
| Worst spike outside loading | Under 100 ms |  |
| Minute 30 vs minute 1 frame time | Less than 20% slower |  |
| Device temperature at minute 30 | Note it, compare with last build |  |
| Memory after 5 level loads | No steady climb |  |
| Background for 2 minutes, then resume | No crash, no reload of progress |  |
| Cold start to main menu | Within your target |  |

Adjust the numbers to your game. What matters is that the rule exists before the test and stays the same build to build so that you can see regressions.

## FAQ

**How long should a game performance test run?**
At least 30 minutes of continuous play on each device tier. Short runs miss thermal throttling and memory growth.

**Can I do game performance testing on an emulator?**
Only for rough checks. Emulators use your computer's CPU and GPU, so frame times and heat do not match real phones.

**What is a good frame rate for a mobile game?**
It depends on the genre. A steady 30 FPS suits many casual and puzzle games; action and competitive games usually target 60. Consistency matters more than the peak number.

**How often should performance be retested?**
On every build that changes rendering, assets, the engine version or an SDK, and before every store submission.

If you want a second pair of eyes on your test plan, the Testers HUB team runs performance and stability QA for mobile and PC games on real devices, and offers a free test plan review.

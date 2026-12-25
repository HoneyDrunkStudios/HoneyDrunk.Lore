---
source: "https://www.thomashundley.com/blog/one-tap-two-screens"
title: "Two quick taps, two screens: a game bug that got past review"
author: "Thomas Hundley"
date_published: "2026-12-25"
date_clipped: "2026-12-25"
category: "Game Development / Unity"
source_type: "web"
additional_categories: ["Workflow Automation"]
---

# Two quick taps, two screens: a game bug that got past review

In Pocket Orbit you release a moon once, through three stars and into a brass ring. Clear a harbor and a card offers Next. On a phone, a quick double tap on Next opened the next harbor and fired the moon straight away at whatever angle it started. The shot missed and the three-star rating was gone.

A play-testing agent reproduced it three times out of three, in WebKit touch emulation at two iPhone sizes and an iPad size. That version, 2.1.0, had gone live that afternoon.

## Who tests what

On Sunday I asked for “a qa sweep on all of the games as well. find and fix bugs and enhance game play as well as user instructions.”

The small games already had a builder agent and a reviewer agent. The builder's brief told it to play its own game as someone who'd never seen it before asking for review. The reviewer was told to run the same test cold.

For the sweep, my agents added four play-testing agents with a narrower job. They find and prove problems. Their rules:

- Play the live site, read-only, the way three kinds of people would: phone with touch, tablet with touch, desktop with keyboard and mouse.
- Play by real pointer, touch and key events. No test hooks, debug flags or save editing unless the finding says so.
- Reproduce every bug twice. Anything seen once goes in a separate list with what was tried.
- For each finding, give the steps from a fresh load, a capture, and the source file and line if they found the cause.

Across four reports they wrote 107 findings, from guide wording to six major bugs.

## The same bug, four times

One tester's top findings included the same mistake three times, and another tester found a fourth:

- **Pocket Orbit:** the second tap of a double tap on Next landed in aim mode and released the shot. The tester traced it to a handler that fired on any press in aim mode, with no grace period after the screen changed.
- **Wellbreaker:** a steering tap at the moment a dive ended landed on Dive Again about 255 ms after the results appeared. A new dive started and the player never saw their results.
- **Wellbreaker again:** a steering tap as a card screen opened picked a card within about 100 ms, before the player had seen it.
- **The Frostbound Lay:** a tap on the last story panel, just as it advanced by itself, fell through to the next menu and opened Options.

Each time, one gesture meant for one screen acted on the next one, and it got past review. The play testers' brief told them to try rapid tapping, and they reported timings in milliseconds.

## The fix: ignore input briefly after a screen changes

The Pocket Orbit fix records when each screen appeared and ignores input for a short window after that. From the commit:

```ts
private guardInput(): boolean {
  const age = this.time - this.entered;
  if (this.shown !== this.mode) return true;
  if (this.mode === 'clear' || this.mode === 'fail') return age < 0.5;
  return (this.mode === 'pause' || this.mode === 'map') && age < 0.25;
}
```

and, where the shot is released:

```ts
// The second half of a menu double-tap must never spend an attempt.
if (this.shown !== 'aim' || this.time - this.entered < 0.32) return;
```

Results screens ignore input for 500 ms, a new moon waits 320 ms, and the map and pause menus take 250 ms. In Wellbreaker's fix, taps and keyboard choices on its card and results screens wait 600 ms, and other menus 250 ms. The retest sent two Next taps 125 ms apart and the second harbor stayed in aim. Both fixed versions were live by that evening.

The windows have a cost. An existing fast-retry test script hit the new guard and now waits 490 ms before each shot.

## Test it in your own app

`game.html` is a self-contained version: a results card, then an aim screen where any tap fires. Add `?guard` to the address for the guard:

```html
<!doctype html>
<html><body style="margin:0">
<button id="screen" style="width:300px;height:300px;font:20px sans-serif">Level clear: tap for next</button>
<script>
// A two-screen game: a results card, then an aim screen where any tap fires the shot.
const guard = new URLSearchParams(location.search).has('guard');
const el = document.getElementById('screen');
let mode = 'clear';
let enteredAt = performance.now();
window.shots = 0;

function show(next) { mode = next; enteredAt = performance.now(); el.textContent = next === 'aim' ? 'Aim: tap to fire' : 'Shot fired'; }

// Ignore input for a moment after any screen change, so one gesture can't act on two screens.
function tooSoon() { return guard && performance.now() - enteredAt < 320; }

el.addEventListener('pointerdown', () => {
  if (tooSoon()) return;
  if (mode === 'clear') show('aim');
  else if (mode === 'aim') { window.shots++; show('fired'); }
});
</script>
</body></html>
```

The test taps, waits 125 ms and taps again, then waits 400 ms and taps once more on purpose. The real gap is a little longer, since each tap takes time. Save it beside the page as `double-tap.test.mjs`. You need Node 20 or later, `npm install playwright` and `npx playwright install chromium`, then run `node double-tap.test.mjs`:

```js
// Tap NEXT, wait 125 ms, tap again, like a player double-tapping. Then wait 400 ms and tap once more, deliberately.
import { chromium } from 'playwright';

const browser = await chromium.launch();
for (const query of ['', '?guard']) {
  const page = await browser.newPage({ hasTouch: true });
  await page.goto(new URL('game.html' + query, import.meta.url).href);
  const shots = () => page.evaluate(() => window.shots);
  await page.waitForTimeout(500); // the player reads the results card first

  await page.tap('#screen');
  await page.waitForTimeout(125);
  await page.tap('#screen');
  const afterDouble = await shots();
  await page.waitForTimeout(400);
  await page.tap('#screen');
  const afterDeliberate = await shots();

  console.log(`${query || 'no guard'}: double tap fired ${afterDouble}, deliberate tap brought it to ${afterDeliberate}`);
  await page.close();
}
await browser.close();
```

It printed:

```text
no guard: double tap fired 1, deliberate tap brought it to 1
?guard: double tap fired 0, deliberate tap brought it to 1
```

Without the guard, the double tap spends the shot. With it, only the deliberate tap fires.

## Try it on your app

Find every place where a tap changes the screen and the next screen also acts on a tap: results to retry, a dialog's OK to the page behind it, a checkout's Pay button in a test environment. Write the double-tap test for each one. Then ask someone, or an agent, who didn't build it to tap like an impatient player.

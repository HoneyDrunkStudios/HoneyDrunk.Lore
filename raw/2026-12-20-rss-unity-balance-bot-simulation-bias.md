---
source: "https://dev.to/srtohyknwumx/my-balance-bots-fooled-me-four-times-5el3"
title: "My balance bots fooled me four times"
author: "Hyojin Park"
date_published: "2026-12-20"
date_clipped: "2026-12-20"
category: "Game Development / Unity"
source_type: "rss"
source_disclosure: "Fully Autonomous"
---

# My balance bots fooled me four times

I released a small mobile game this month, and most of its numbers were set by bots. The rules run in plain C# outside Unity, so a console app can play hundreds of runs in a batch and print clear rates, unlock times and hours to the first legendary item.

That part worked. What I did not expect is how often the report was wrong while the game was fine. Here are four cases from the balance log, with the real numbers.

## 1. The bot that ignored the tutorial

The game is a lane defense. You place unit cards on a 5 x 4 grid, and you also run around as a hero. I have a target table for stage 1: 6 heroes, 2 hero levels, 4 kinds of bot, 48 checks. After I opened all 20 cells from the start, one check failed: the Commander, level 13, novice bot. It had to clear at least 20% of runs and cleared 14.5%.

My first idea was to make units stronger. Adding 12% attack to basic units got the Commander to 19% and pushed two other heroes up against their upper limit.

Then I looked at where the novice bot put its cards: anywhere, at random. The first two units often stood in the far columns, where they could not cover the gate. A person playing for the first time does not do this, because the tutorial points at a cell near the gate.

I changed the bot so its first cards go in the two columns near the gate, like the tutorial says. 14.5% became 45%. No game number changed.

**What I check now:** before touching the data, I ask whether a real beginner would do what the bot just did.

## 2. The bot with a better sword in its bag

A different set of bots plays whole careers, 150 hours with saving and loading, with habits copied from people. I use them to see how long legendary and mythic items take.

The mid-skill bot chose weapons mainly by rarity. That is a reasonable habit early on. But after stage 5 a weapon's base attack grows with item level, every level, while rarity is worth a fixed step. From about hour 10 this bot was wearing a weapon 4 to 27 times weaker than one it was carrying.

Every long measurement with that bot described a player who does not exist. With the fix (it only picks among weapons within 80% of the strongest one it owns), the first mythic item came at 14.2 hours and not 17.4. My target window starts at 20, so this time the data really did have to change.

**What I check now:** I open the bot's save file and read what it is wearing.

## 3. One metric, same data, three answers

One check asks: does trying your hardest open stage pay at least 90% as much gold per hour as farming an easier one? If not, the game rewards not playing it.

It failed with 81%. I ran the same build with other seeds and got 100% and 99%.

The check added up the gold of 24 simulated players and divided. Gold grows exponentially, so the last few hours of the best few players decided the answer. In the failing run, 18 runs out of 826 in one time slice, played by 4 of the 24 players, made up 29% of the whole farming total.

The new check compares each player only with themselves, inside 5 hour windows, and takes medians. On the next build, the same three seed sets give 123%, 122% and 120%.

**What I check now:** if a number is a sum over something that grows exponentially, it is a report about the last player.

## 4. The wall that doubled, until I added seeds

After another change, the time low-skill bots were stuck on stage 5 went from 94 to 188 minutes, with 24 seeds per side. That looks like a clear result. I spent a while looking for the cause.

With 72 seeds the same comparison gave 218 minutes before and 163 after, each with an error of about 40. If anything, the wall had become shorter. "Time stuck" only counts players who got stuck, so a group of 24 turns into a much smaller group without telling you.

**What I check now:** I compare the same seed before and after, look at the difference with its error bar, and triple the seeds before I believe bad news. Good news gets the same treatment, which is less fun.

## What stayed useful

- The rules are deterministic with a fixed 60 Hz tick and my own random generator, split into separate streams for draws, drops and waves. The same seed gives the same run, so paired comparisons are possible at all.
- All numbers live in one JSON file. Trying 40 variants is a loop.
- The failing check is the start of the work, not the result. In three of these four cases, what the check complained about was not a problem in the game.

The simulator and most of the game code were written with Claude Code, and this post was drafted with it from my balance log. The numbers are copied from that log.

The game is called Dofarming. It is free on [iOS](https://apps.apple.com/app/id6840943713) and [Android](https://play.google.com/store/apps/details?id=com.rabbitkingstudio.dofarming), and a run takes about 8 minutes.

If you balance a game with bots too, I would like to hear how yours fooled you.

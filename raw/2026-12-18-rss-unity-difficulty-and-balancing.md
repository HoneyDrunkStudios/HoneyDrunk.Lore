---
source: "https://unity.com/blog/difficulty-and-balancing-in-video-games"
title: "Difficulty and balancing in video games: What to change"
author: "Unity Team"
date_published: "2026-12-17"
date_clipped: "2026-12-18"
category: "Game Development / Unity"
source_type: "rss"
---

# Difficulty and balancing in video games: What to change

***The specific levers behind difficulty and balance, and how to describe what’s actually wrong instead of asking for “easier.”***

“Make it easier.” “Make it harder.” They’re the most natural things to say to your AI agent when a game isn’t working the way you want it to, but they’re almost never enough. A level can be too hard because enemies are too fast, because you can’t see attacks coming, because checkpoints are too far apart, or because the controls are fighting you. Each of those needs a different fix.

This guide is about finding the real levers for adjusting a video game’s difficulty. If you’re building in Unity Spark, it’ll help you swap “too hard” for something specific you can ask for by focusing on the knobs you can actually turn to increase or decrease how challenging your video game is.

## Difficulty is made of levers, not one dial

When players say a game is hard, they’re usually reacting to one or two specific things. Here are the most common levers:

- **Speed:** how fast enemies, hazards, or timers move.
- **Count:** how many threats are on screen at once.
- **Health and damage:** how many hits it takes to defeat an enemy, and how many hits the player can take.
- **Timing windows:** how much time players have to react, and how precise their timing has to be.
- **Forgiveness:** how generous the game is about near-misses, late jumps, and edges.
- **Information:** how clearly the game warns players about danger.
- **Resources:** how much health, ammo, time, or currency players have to work with.
- **Cost of failure:** how much progress players lose when they fail.

Changing the right one makes a big difference. Changing the wrong one can make the game worse, even if it technically becomes easier.

## Information: Players can’t dodge what they can’t see

Clear visual cues and signals ensure that the challenges in your game are fair and designed to be overcome with skillful play rather than confused button-mashing.

### Clear warnings make difficulty feel fair.

Much of what players call “unfair” is really about information. If an attack hits before the player could possibly see it coming, it feels cheap, no matter how much damage it does. A short wind-up, a sound, or a flash before an attack gives players a chance to react.

### Match the danger to how it looks.

If a small, slow attack does huge damage, or a big, scary one barely hurts, players stop trusting what they see. Make dangerous things look dangerous.

### Don’t make a game harder by making it harder to read.

Hiding attacks in visual clutter, darkness, or effects can make a game harder, but it rarely makes it more fun. Keep threats readable and adjust the other levers instead.

## Timing and pressure: Space between challenges matters

Managing the pacing and density of hazards directly controls the intensity of gameplay moments.

### Gaps between attacks are a difficulty dial.

The longer the pause between [enemy attacks or hazards](https://unity.com/blog/how-enemy-ai-works-video-games), the more time players have to think and react. Shorter gaps raise the pressure. This is often a better lever than raising damage.

### Mixing threats is harder than adding more.

Two of the same enemy are usually manageable. Two different enemies with different patterns can be much harder, because players have to track both at once. If a fight feels overwhelming, check whether it’s the number of enemies or the mix.

### Speed up only after players have learned the pattern.

Making things faster is one of the quickest ways to add challenge. It works best once players understand what’s happening. Speeding up something they haven’t learned yet just feels chaotic.

## Health, damage, and forgiveness

Tuning health values and failure costs shapes how forgiving combat and mistakes feel to the player.

### Count hits, not numbers.

Instead of thinking about health as a big number, think about how many hits it takes. “This enemy should take three hits with the starting weapon” is clearer to tune – and to describe – than “give it 120 health.”

### Small upgrades can feel like nothing.

If a power-up or upgrade only changes things by a tiny amount, players won’t notice it. Make rewards big enough to feel.

### Be generous with near-misses.

In single-player games, many designers make the player slightly harder to hit than they look, and enemies slightly easier to hit. Small grace windows for jumps pressed a moment early or late do the same thing for platforming. Players feel skilled rather than cheated.

### Watch the cost of failure.

Sometimes a section isn’t too hard at all – it’s too expensive to fail. If losing sends players back several minutes, even a fair challenge can feel punishing. Before you make an enemy weaker, check how much players lose each time they fail, and whether a shorter trip back would solve the problem on its own.

## Balance: When one choice is always best

Balancing isn’t only about difficulty. It’s also about whether players have real choices.

### Watch for dominant strategies.

If one weapon, move, or route is clearly better than everything else, most players will use only that – even if it makes the game boring. The goal isn’t to make every option equal. It’s to make sure no single option is always the best.

### Make bigger risks pay off.

Risky choices should come with better rewards. A shortcut past a dangerous enemy, or a bonus for finishing without getting hit, gives skilled players something to aim for without making the game harder for everyone.

### Keep randomness on the fair side.

Randomness that players can see and react to – a random layout, a random enemy type – tends to feel fair. Randomness that decides the outcome after they’ve committed – a hit that randomly misses – tends to feel frustrating.

## Diagnose with testers, not guesses

[A tester can tell you a level is too hard](https://unity.com/blog/how-to-playtest-your-first-video-game). They usually can’t tell you why. That’s your job. Watch what they do.

### Players describe symptoms, not causes.

Here is how common player reactions align with gameplay elements that you can adjust to smooth out the experience.

- **Failing in the same spot again and again?** Look at that spot: enemy count, attack gaps, or a checkpoint that’s too far back.
- **Getting hit by things they “didn’t see”?** Look at warnings and readability.
- **Saying “I pressed jump!”?** Look at forgiveness: grace windows and hit areas.
- **Using one move for everything?** Look for a dominant strategy.
- **Bored, or waiting around?** Gaps between challenges may be too long, or patterns too simple.
- **Struggling in the first minute?** It might be the controls, not the challenge. Learning the controls is often the first difficulty spike.

### Change one lever at a time.

If you change enemy speed, health, and checkpoint distance at once, you won’t know which one helped. Change one, test again, and keep notes. Big changes can also make your earlier test results less useful, so retest after them.

### Try values live before you commit to them.

In Unity Spark, the assistant can create custom controls called [tweaks](https://docs.unity.com/en-us/unity-spark/create/assistant/tweaks) for values in your project, such as a slider for jump height or damage dealt. You can adjust these while the game runs, so you can test one lever, play, and nudge it again without describing every change in chat. Many changes made in Play mode revert when you exit, so once a value feels right, don’t forget to ask the assistant to make it the default.

### Mixed results might mean you’re close.

If some testers say “too hard,” some say “too easy,” and some say “just right,” you may be closer than you think. That’s a sign to fine-tune, or to add difficulty options, rather than to overhaul.

## Turning “too hard” into something you can ask for

When you describe a difficulty problem – to a tester, a collaborator, or Unity Spark – name the lever and the place. For example:

- Instead of “make level two easier,” try “in level two, the bats attack too often. Add about a second between dives.”
- Instead of “the boss is too hard,” try “the boss’s charge attack hits before I can react. Add a short wind-up with a sound before it charges.”
- Instead of “it’s too easy,” try “the player never runs low on health. Reduce health pickups in levels three and four by half.”

If you'd rather feel a change than describe it, you can also ask Unity Spark's assistant for a tweak, such as a slider to control an enemy’s speed, and adjust the value while you play.

Our guide to [UX and UI basics](https://unity.com/blog/video-game-ui-ux-basics) can help with the warnings and feedback side, and our [accessibility basics guide](https://unity.com/blog/video-game-accessibility-basics) covers difficulty options that let players choose their own challenge.

## Specific beats easier

“Too hard” is a feeling. Speed, count, warnings, forgiveness, resources, and the cost of failure are things you can change. The more precisely you can name the lever, the faster you’ll get to a game that feels challenging and fair.

**Ready to put these game balancing concepts into action?** You don’t need to be a developer. Try Unity Spark, Unity’s browser-based, AI game creation platform that allows you to describe your game, refine it in a real web editor, and publish it for others to play.

**Header image note:** A glowing balance scale tips slightly to one side beside a glass panel of small sliders set to different levels, on a dark background with soft orange and blue light. Image generated by Claude Opus 5.5, December 17, 2026.

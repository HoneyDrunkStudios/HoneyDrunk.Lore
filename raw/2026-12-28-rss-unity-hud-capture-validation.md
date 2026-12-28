---
source: "https://dev.to/xiaomangdev/capturing-unity-boss-fights-without-losing-the-hud-in-the-fog-4b60"
title: "Capturing Unity boss fights without losing the HUD in the fog"
author: "Xiao Mang · Indie Game Dev"
date_published: "2026-12-27"
date_clipped: "2026-12-28"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Technical Art & Creator Tools"]
---

# Capturing Unity boss fights without losing the HUD in the fog

During the Steam page rebuild for Eternal Xiuzhen, one screenshot looked like a rendering bug. The boss was sharp, but the mist washed out its name, health bar and attack countdown. You could see the horns more clearly than the timer you needed to survive the fight.

We were capturing the game in the background. Before asking for a change to the fight itself, we needed to answer a smaller question: **does the saved frame match what a player sees?**

## Check the capture path first

For this project, the reliable setup was to keep the original Canvas and its UI camera binding intact, draw the world and UI camera for the same frame, and capture the result after both had drawn. We retired the older capture mode for shots with the HUD visible.

The distinction matters for a boss entrance. An atmospheric effect can be intentional while the loss of contrast on the countdown is a problem. Removing the mist or pasting a clean bar over the screenshot would make it harder to tell which part of the pipeline needed attention.

## A three-shot check before a batch

1. **Boss entrance:** pick a frame with the brightest mist behind the boss. Check both ends of the health bar, the name and the attack countdown. A visible bar with an unreadable timer is still a failed shot.
2. **First hit:** check the target, hit effect and floating damage together. A combat scene captured before the first enemies spawn can have a perfectly good HUD and still be useless.
3. **Peak combat:** keep the original damage and resource numbers. Check that the player, the direction of the attack and at least some enemies remain visible between clusters of numbers.

We also run this check in the language of the target store page. One surprisingly easy detail to miss is the character name in the save file. Switching the UI language doesn’t rename the character.

## What I’d check on another Unity project

Start with a normal gameplay frame and a background capture at the same resolution and encounter phase. If both show the defect, investigate the in-game rendering. If only the capture does, compare the cameras, Canvas bindings and point at which the image is read back before touching game art. The exact setup will depend on how your project renders its UI.

Here’s the finished gameplay trailer for context. The field battles and boss fights are useful for comparing how much screen space the same HUD has to compete with.

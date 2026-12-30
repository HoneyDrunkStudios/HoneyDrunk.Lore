---
source: "https://dev.to/honestapps/designing-two-control-schemes-for-the-same-browser-game-4l8k"
title: "Designing two control schemes for the same browser game"
author: "HonestApps"
date_published: "2026-12-30"
date_clipped: "2026-12-30"
category: "Game Development / Unity"
source_type: "rss"
---

# Designing two control schemes for the same browser game

A browser game doesn't get to choose its audience's device. The same link can be opened on a laptop with a keyboard or on a phone held in two hands. When we build games at honestapps, we have to make sure both players understand what to do within seconds.

Here are a few patterns that come up repeatedly, using examples from our own games.

## Map actions to what the hand already does

In Backrooms, a first-person horror game, the phone controls split movement and viewing: the left thumb walks and the right thumb looks. On a keyboard, the arrow keys walk and turn. Both versions follow the conventions players already know from other first-person games, so we don't need a long explanation screen.

The important part is that the two schemes support the same decisions. Backrooms asks you to choose between two exits in every room, and standing still lets you tell which exit is dangerous. Pausing to observe has to be equally natural with thumbs and with keys.

## Reduce the number of inputs

Some games are easiest to support on every device because they need only one input. Wheelie Late uses a single hold for gas: hold space, hold the mouse, or hold the screen. A single-input game still needs careful tuning, because all of the skill sits in the timing of that one action.

## Give the keyboard an equivalent for direct manipulation

Direct dragging feels obvious with a mouse or finger. Fairy Lights lets you drag bulbs to untangle Christmas lights, and it also supports arrow keys and space. When adding a keyboard alternative, list each action the pointer can perform and make sure there is a key for it. Dropping even one action can leave a puzzle unsolvable for keyboard users.

## Show controls where the player starts

Put the controls on the screen before play begins, and keep them short. A line such as "Hold and drag to cut, then press O to open" is enough for a paper-cutting puzzle.

## Test both early

Switch between a desktop browser and a real phone during development, rather than waiting until the end. Problems with thumb placement and text size rarely show up in a resized desktop window.

You can try several of these games on either device from the [honestapps games list](https://honestapps.io/games).

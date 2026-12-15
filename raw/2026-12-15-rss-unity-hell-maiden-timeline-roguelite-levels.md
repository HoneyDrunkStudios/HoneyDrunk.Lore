---
source: "https://unity.com/blog/hell-maiden-unity-timeline-level-design"
title: "How Hell Maiden uses Unity’s Timeline for roguelite levels"
author: "The AstralShift team"
date_published: "2026-12-09"
date_clipped: "2026-12-15"
category: "Game Development / Unity"
source_type: "rss"
---

# How Hell Maiden uses Unity’s Timeline for roguelite levels

***Most Unity developers know Timeline as the tool for making cutscenes. Portugal-based studio AstralShift used it that way on its previous game,* Little Goody Two Shoes*. For their latest game, the roguelite* [Hell Maiden](https://store.steampowered.com/app/3372060/Hell_Maiden/)*, the team pushed it further: Every level’s 12-minute run – enemy waves, Poet Quests, mid-boss fights, traps, and dialogue – is laid out on Timeline tracks that designers can drag, stretch, and mute in the Unity Editor.***

***In today’s guest post, the AstralShift team explains how they replaced an unwieldy ScriptableObject setup with custom Timeline tracks and clips, and what that change has done for its weekly balancing passes.***

## **Transitioning into the roguelite genre**

We’re AstralShift, an independent game studio based out of Portugal, and we’re working on *Hell Maiden*, an action horde survival deck-builder inspired by Dante Alighieri’s *Divine Comedy*.

As a studio, our primary focus has always been on storytelling and the different ways we can convey meaning through our work, be it narratively, visually, or through gameplay. Following the release of our previous title, [*Little Goody Two Shoes*](https://store.steampowered.com/app/1812370/Little_Goody_Two_Shoes/), we set out to create a more action-packed experience while experimenting with a new genre: the **roguelite**.

As we soon realized, this transition called for a rethinking of the narrative structure we had been developing up to that point. We needed a more fluid and flexible framework that would allow us to deliver the story in a way that felt natural within the gameplay experience.

One Unity feature that made this transition alongside us was Unity’s [**Timeline**](https://docs.unity3d.com/Packages/com.unity.timeline@1.2/manual/index.html).

In *Little Goody Two Shoes*, we used Timeline exclusively for scripted cutscenes, many of which were rather complex and detail-oriented. This gave us the opportunity to become very acquainted with the tool throughout the game's development.

![Screenshot from Hell Maiden by AstralShift. Made with Unity. An anime-style bullet hell roguelite.](https://mip.web.unity.com/img/-Db0nFzgO9bD3CD3lEc-ddUhJSQ9bgwPFf-PicfeM7E/w:3840/h:2160/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uL2VjNTY2NDJmMTA1MTMxYjQxZTY4NGQ1NTg0MmNiNzE4MGY2Zjc1ZGEtMzg0MHgyMTYwLmpwZw.avif)

*Hell* *Maiden* | AstralShift | XD Inc.

## **Weaving story events into each 12-minute run**

It was that familiarity with the tool that inspired us to explore how we could use Timeline to tackle the unique challenges of *Hell Maiden*. One of our main goals was to weave narrative elements directly into the gameplay, which we achieved by incorporating story events into the run itself.

Several different types of events can occur throughout a run: **Poet Quests**, in which players must rescue a Poet of Limbo within a set time limit; **Mid-Boss Battles**, which spawn in pre-determined time slots; and the final **Boss Battles** themselves, which mark the end of the run.

We use Timeline to orchestrate the 12-minute progressions that make up each of our game levels, determining precisely when each of these story events takes place. Timeline also plays a key role in controlling enemy encounters, allowing us to determine not only which specific enemies appear, but also how many spawn at any given moment.

![Screenshot of the Unity Timeline for Hell Maiden’s Circle 3 progression. Various characters are overlaid on a timeline management system.](https://mip.web.unity.com/img/lbkmc9r5e2-4ukVBgU0g0ZtdozzcoNWsRgC6dLLPQvk/w:1922/h:948/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzYyNDZmNTZlMzc4OTczNjUxOTk4YWYyNTc1OTM2ZjdhOWU1OWRmNmEtMTkyMng5NDgucG5n.avif)

The Unity Timeline for *Hell Maiden*’s Circle 3 progression.

## **Why a ScriptableObject setup stopped scaling**

We use Unity's Timeline to visually represent each *Hell Maiden* level, with each level corresponding to a particular circle of Hell. As mentioned earlier, each run lasts exactly 12 minutes (not including the boss battle which caps off a run).

Our level progression is made up of an array of different spawners, each responsible for the elements that are included in each run: enemy waves, Poet Quests, traps, dialogues, challenges, and, eventually, the boss battle.

Initially, we used a **[ScriptableObject](https://docs.unity3d.com/6000.1/Documentation/Manual/class-ScriptableObject.html)** containing different spawners to organize the entire progression. This quickly became a nightmare to manage. We soon realized that we needed a visual representation of the level progression, something that would allow us to easily edit and fine-tune its contents as development progressed. This is where Timeline came in. If we could use Timeline for cutscenes with a few custom clips here and there, why not use it to structure each level?

## **Building a custom EnemyTrack and spawner clips in Timeline**

We began by creating an **EnemyTrack**, where we could place EnemySpawnerClips. Each clip contains information such as the number of enemies to spawn in a given wave, the enemy prefab to use, and which variant of that enemy should appear (we introduce different enemy recolors as the run progresses).

The contents of the timeline would then be parsed by a custom class to determine what spawners start when. This class was also responsible for managing the spawners themselves.

And it worked!

From there, we began creating additional EnemySpawnerClip types for the EnemyTrack. For example, one type spawns enemies in bursts from the middle of the screen, as opposed to the default behavior, where enemies enter from outside of the screen's limits.

![Screenshot from Hell Maiden by AstralShift. Made with Unity. An anime-style bullet hell roguelite.](https://mip.web.unity.com/img/RyjXgzgKZwE8euFidDOQd6bqjikWT-GpmOZMXsoStH4/w:3840/h:2160/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzJlM2RlNWIwMDMwNjY2Mjk5YTg3M2ZiNjNkZmIyMmQ4Y2UwZmM0Y2MtMzg0MHgyMTYwLmpwZw.avif)

*Hell Maiden* | AstralShift | XD Inc.

## **Making clips readable at a glance**

To make everything easier to identify at a glance, we color-coded our tracks and clips. The EnemyTrack and its default clips are red, while all other track and clip types use different colors. This allows us to distinguish between the various elements of the level progression at a quick glance.

We also modified the **ClipEditor** class to assign each clip a displayName based on the number of enemies spawned. Additionally, we retrieve the main sprite from the assigned enemy prefab, making each clip even easier to identify.

This way, we have all the information we need simply by looking at the Timeline.

![Hand-drawn illustrated sequence from Hell Maiden by AstralShift. Made with Unity. An anime character (the poet, Lucan) with clasped hands leans into the camera, crying tears of blood. They have red spiky hair adorned with a laurel made of leaves and silver. The ground behind them is littered with corpses.](https://mip.web.unity.com/img/7lsm-NhhhBFo76UqatwXgpcE7ohMaV4QPBZn2jZwW6Y/w:3840/h:2160/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uL2JiNGM4N2E2ODEwZWJmN2FmNDhiMDBjNzk1OTBmMDFiZTcyZDA1ZDMtMzg0MHgyMTYwLnBuZw.avif)

One of *Hell Maiden*’s hand-drawn animation sequences, depicting the great poet Lucan.

## **Parsing Timeline data only in game builds**

While we can easily consult and edit it directly in the [Unity Editor](https://unity.com/getting-started-with-unity), we only parse its contents in exported game builds. This eliminates the need to run the tool during gameplay.

Timeline has made it incredibly easy to tweak and iterate on the progression of each run. We often make adjustments on a weekly basis, which are then put to the test. Being able to stretch spawners, move them around, or even mute entire tracks when we want to exclude certain elements from a test scenario is invaluable.

The tool’s built-in functionality has proven incredibly useful, saving us a considerable amount of time in our daily development work and making the process of iterating on *Hell Maiden*'s level progression much more manageable.

![](https://mip.web.unity.com/img/e525f5pWwNaKqxV5lSXRCxffjADtcqGjV1ptg52q3U4/w:1600/h:900/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzBlMDViMGY5ZTY2ZGI0YjI0MThkZWI4NWE3NDY2NGJmMzY3NTJkZmYtMTYwMHg5MDAucG5n.avif)

Dante, one of *Hell Maiden*’s playable characters, surrounded by enemies while traversing the depths of the Third Circle of Hell.

## What Unity’s Timeline changed for *Hell Maiden*’s level design

Timeline allows us to easily adjust each run's progression and respond to balancing needs in a simple, visual way.

Having a clear overview of each run's structure also allows us to fine-tune the player experience, adjusting difficulty according to the player's expected progression and the different builds they can achieve. Our goal is to strike the right balance between challenge and satisfaction, ensuring that every run feels rewarding.

What started as an experiment turned out to be an unexpectedly powerful use of one of Unity's built-in tools. Timeline has become an invaluable part of our workflow, helping us bring our vision to life through both storytelling and gameplay.

We believe *Hell Maiden* offers a unique experience that challenges players' expectations of the genre, and we'll continue making the most of this tool as we work to bring that vision to life!

**Hell Maiden*’s Circle 3 expansion is [available on Steam](https://store.steampowered.com/news/app/3372060/view/676260062267705756) from December 9, and you can follow [AstralShift](https://astralshiftpro.com/) for updates on the next circle. Explore more Made with Unity games on our [Steam Curator page](https://store.steampowered.com/curator/45049063-Made-With-Unity-Official/), and check out more stories from Unity developers on the [Unity Blog](https://unity.com/blog) and [Resource Hub](https://unity.com/resources).***

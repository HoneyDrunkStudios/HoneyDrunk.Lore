---
source: "https://unity.com/blog/unity-6.7-lts-is-now-available"
title: "Unity 6.7 LTS: The best Unity to date, and a bridge to Unity 7"
author: "Adam Smith"
date_published: "2026-12-09"
date_clipped: "2026-12-16"
category: "Game Development / Unity"
source_type: "rss"
---

# Unity 6.7 LTS: The best Unity to date, and a bridge to Unity 7

***Unity 6.7 LTS is here with Project Auditor, Surface Cache GI, Neural Texture Compression, and Unity CLI. See what's new and how to prepare for Unity 7.***

Unity 6.7 LTS is available today, completing the Unity 6 family: a generation of the engine built to deliver a faster, more stable, and more reliable Unity, release after release. As a Long-Term Support release, 6.7 comes with two years of regular bug-fix patches and critical platform updates. If you’re on Unity 6, this is the version to be on.

If you’re planning to move to Unity 7 when it arrives in early 2027, 6.7 is the smoothest path there. Ready to upgrade? Our [upgrade guide](https://docs.unity.com/en-us/engine/6000.7/manual/upgrade-guides/upgrade-guide-unity67) will walk you through it, and the “What’s new?” documentation covers the full set of changes.

Below, we’ll unpack some of the highlights.

## A release that maximizes one generation and prepares you for the next

Unity 6.7 LTS carries the foundations of Unity 7, most notably the move toward our CoreCLR implementation, while delivering improvements across the entire development lifecycle. These improvements are inclusive of performance, graphics, platform reach, and the tools that help you build faster. Below are the highlights, organized around what they let you do.

### Build better - iterate faster and get ready for Unity 7

Unity 7 introduces a modernized engine core based on CoreCLR, and Unity 6.7 LTS is where you begin that journey.

![Project Auditor Window in 6.7](https://mip.web.unity.com/img/AEZxKYrQDK8ULVVqbHu94ckoVETwryJUFUUqhyEcPGE/w:1020/h:574/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uL2Y2NzNkMWUxNGM2YzA4ZTkwODc4NDI1ZmUyOTViODFlOGNhYjA1NGEtMTAyMHg1NzQucG5n.avif)

Project Auditor in Unity 6.7 LTS

#### Project Auditor: know exactly what to address before you move

New in Unity 6.7 is a Project Auditor view that identifies areas of your project that rely on Mono-specific behavior and flags what to resolve before moving to Unity 7's CoreCLR foundation. Instead of discovering migration work when you upgrade, you can see it now, plan for it, and arrive at Unity 7 ready to build. This new feature turns a future migration into a manageable, visible checklist today.

#### Faster iteration, built in

Unity 6.7 LTS continues the iteration-speed improvements that defined the Unity 6 family, including fast Enter Play Mode as the default for new projects, which is part of the complete move to CoreCLR in Unity 7, where traditional domain reloads go away entirely.

#### Native dictionary serialization and more

Long-requested quality-of-life improvements, including native serialization of Dictionary fields, are here. You are now able to author and edit Dictionary data directly in the Inspector, with no custom wrappers required.

### Build beautiful: high-fidelity visuals, no performance trade-off

![Surface Cache GI lighting effects in the new Atrio sample scene](https://mip.web.unity.com/img/v7sYoIdMkzbMzncIYqA0dBtPm5_MQ-5f_sEMuFxNKgQ/w:3840/h:2160/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzRjOTU1OWYwOTQwYTdmNzFlZDhiOGVhNTAyYjczYjMxNzRhOWZiNzQtMzg0MHgyMTYwLnBuZw.avif)

*Surface Cache GI lighting effects in the new Atrio sample scene*

A core promise of the Unity 6 family has been that you shouldn't have to choose between how good your game looks and how broadly it runs across your targeted device range. Unity 6.7 LTS delivers on that more fully than any previous version of Unity.

#### Surface Cache Global Illumination

Built for performance by default, Surface Cache GI brings dynamic, real-time indirect lighting to a wide range of hardware with no baking and no lightmap UV authoring. Surface Cache GI will scale from high-end consoles to mobile, with a focus on the widest possible platform reach.

#### Neural Texture Compression (NTC)

Native NTC uses a trained model to compress textures far beyond traditional formats at near-lossless quality, cutting runtime memory and shrinking download sizes. This further enables you to ship stunning visuals on the devices your players on supported devices.

These features are key to our continued commitment to enable you to put your creative vision into the hands of as many players as possible, without making sacrifices on the quality.

### Build faster: automate, and bring the agents you already use

Unity 6.7 LTS utilizes the Unity CLI to automate your workflows and open your project to the tools you already work in. Automate builds, script repetitive tasks, and let coding agents operate directly in your Unity project. It's a first step into a more open, more automatable Unity (also a core principle of Unity 7) and it is available to you now.

### Build anywhere: more platforms, bigger reach

Device and player reach has always been Unity's promise, and Unity 6.7 extends that promise with a new Steam build profile to streamline PC distribution, support for the latest XR devices (XREAL AURA and Meta VR Glasses), and leaner Android and iOS builds that get your game to more players with less friction.

### Built with trust at its core

Unity 6.7 LTS advances Unity Core Standards, our initiative to bring more transparency and trust to the package ecosystem. New projects in Unity 6.7 default to our most secure package settings, where only packages compliant with Unity Core Standards are added by default, so you start from the safest possible foundation.

If you want to add a non-compliant package, you can adjust your package settings at any time with a couple of clicks in **Project Settings** > **Package** **Manager**, and we are continuing to work with the providers of popular Unity packages and extensions to help bring them into a more secure and supported state. Secure by default, flexible by choice.

### Completing Unity 6, together

When we began the Unity 6 generation, we committed to shipping a faster, more stable engine that you could count on with every release. Unity 6.7 delivers on that promise, and is the most complete version of everything we brought to life in this generation.

![V Rising by Stunlock Studios. Built in Unity 6.](https://mip.web.unity.com/img/u9YmQaLpTB1XG18LVgKRgvvhXbL7ZC88OdecR4j397A/w:3840/h:2160/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzMxM2NiODRhOTczN2E5NjJlZjhlN2EyYTgyZTkxNzQyYmVhMGFjNTMtMzg0MHgyMTYwLmpwZw.avif)

“We've been working with Unity since the 5.x series back in 2015, and the Unity 6 series has definitely been the easiest to upgrade between versions, both major and minor.” – Stunlock Studios

It is also a new beginning. CoreCLR as the foundation, Project Auditor, faster iteration with our CLI – these are all steps toward Unity 7, the next generation of Unity engine technology, arriving in early 2027 and tailor made for the ever evolving industry we find ourselves in.

When Unity 7 arrives, if you are already on 6.7 LTS you will not be facing a breaking leap, you will be taking the next step on a path you are already on.

To everyone who has built on Unity 6, participated in our betas, filed the bugs, and told us plainly what was working and what wasn't – truly – *thank you*. This release is as much yours as it is ours. Upgrade to Unity 6.7 LTS today, and let us know what you think – we can't wait to see what you build with it!

***For more details on what’s included in the 6.7 LTS release, check out our [Discussions Post](https://discussions.unity.com/t/unity-6-7-is-now-available/1743329), and follow us on [Bluesky](https://bsky.app/profile/unity.com),* *[X](https://twitter.com/unitygames),* *[Facebook](https://www.facebook.com/unity3d),* *[LinkedIn](https://www.linkedin.com/company/unity),* *[Instagram](https://www.instagram.com/unitytechnologies/),* *[YouTube](https://www.youtube.com/c/unity), and* *[Twitch](https://www.twitch.tv/unitytech) where we’ll be posting deeper-dives into some of the features mentioned in this blog.***

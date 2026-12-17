---
source: "https://80.lv/articles/crafting-moves-that-feel-natural-using-motion-capture-for-resonance-a-plague-tale-legacy"
title: "Crafting Moves That Feel Natural Using Motion Capture for Resonance: A Plague Tale Legacy"
author: "Christophe Sayaveth, interviewed by Gloria Levine"
date_published: "2026-12-17"
date_clipped: "2026-12-17"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
---

# Crafting Moves That Feel Natural Using Motion Capture for Resonance: A Plague Tale Legacy

Christophe Sayaveth explained how motion capture guides animation in games, talked about the importance of readjusting the movements for a more believable result, and discussed the differences between making animations for games and film and TV.

## Introduction

I am Christophe; I have been in animation for almost 20 years now and joined metricminds 5 years ago as a Lead Animator, and now I act as an Animation Supervisor. I come from series and movies and worked on projects like Pac-Man and the Ghostly Adventures and Kong: King of the Apes for Netflix, as well as WandaVision, Jungle Cruise, and Eternals for Disney and Marvel.

7 years ago, I switched to games and joined Ubisoft, where I worked on Riders Republic and Mario + Rabbids: Sparks of Hope. I then finally joined metricminds almost 5 years ago and worked on Remnant 2, Alone in the Dark, WWE 2K25, WWE 2K26, and Resonance: A Plague Tale Legacy,  developed by Asobo Studio. I led and supervised metricminds' animation contribution, working with the team on cinematic body animation polish.

metricminds started out in 2001 as a motion capture studio based in Frankfurt, Germany. Since then, we have grown into a specialist production partner for cinematics. We worked on titles like The Witcher, Horizon Forbidden West, Remnant 2, and Resonance: A Plague Tale Legacy. We're artists, problem-solvers, and storytellers who are passionate about the worlds we create, the craft behind every frame, and the people who make it all happen.

## Resonance: A Plague Tale Legacy

metricminds collaborated with Asobo Studio on Resonance: A Plague Tale Legacy for approximately 15 months. Our responsibility focused on cinematic body animation polish: taking already strong motion-capture performances and refining them into the final in-game performances.

We had regular review sessions with Asobo's Animation Supervisor. These conversations went beyond simple retakes and approvals. We discussed acting choices, body mechanics, silhouette readability, physical weight, and the smaller details that could make a performance more convincing, especially when it came to prop manipulations and details on fingers.

Our main objective was to preserve the authenticity and intent of the original actors' performances. We didn't want to replace what had been captured with something unnecessarily different. Instead, we wanted to identify where the animation could be strengthened while remaining faithful to the original acting.

Video reference footage from their mocap shoot was essential. We always had it open when working on a scene, going frame by frame, sometimes zooming in to observe details such as how an actor's fingers relaxed, curled around a prop, or anticipated an action. Those details might seem insignificant individually, but they contribute enormously to the overall believability.

When the reference videos we had couldn't answer a particular question, we sometimes recorded ourselves performing the action. This helped us better understand the mechanics of a movement and find a good solution.

## Animation

Our starting point was the existing motion-capture performance. The goal wasn't to animate everything from scratch, but to refine what was already there.

We first studied the original reference footage and compared the captured performance with the character and environment. We then focused on areas where the performance needed additional attention: body mechanics, timing, weight shifts, contacts, finger animation (as they came with 0 animation on them), and hand interactions – and worked all those animation details in MotionBuilder.

We always had to pay special attention to make sure the motion in the game feels natural and believable. For example, the differences between the size of a prop (or a character) compared to the actors in the original recording and its final in-game version could affect the character's reach, hand placement, and overall body mechanics. These details needed to be adjusted without losing the intention of the original performance.

Once the animation was refined, we reviewed it with Asobo's Animation Supervisor. The feedback helped us identify further improvements in acting, readability, and physical detail.

## Setting Up the Movements

Our work was built around the existing motion-capture performances. We focused on refining the movement rather than replacing the original acting.

A lot of attention went into body mechanics, weight shifts, physical contacts, and making sure interactions with props felt believable. We also studied the actors' original movements closely to understand how weight and intention were communicated through small changes in posture and timing.

To add weight to a character or a prop, we would animate on top in the animation layer; for example, we would exaggerate ups and downs on the shoulders or the upper body of a character to make them feel heavier. That could also mean retiming something that was too fast a little bit – for example, a sequence of a sword swinging: actors don't use real or heavy swords, so they might be moving too fast compared to what it would look like if they were swinging a heavy sword.

In those cases, we sometimes need to work with the story tool in MotionBuilder, retiming the action, or, if doable, adjusting holds and anticipations, for example, in the animation layer.

## Main Challenges

One of the most challenging interactions involved Sofia, the main character, who sometimes travels on a small boat using a long stick to push herself forward.

She stands on the boat, holds the stick with both hands, plants it into the ground beneath the water, and pushes the boat forward. She then brings the stick back and repeats the action. Although the movement might sound relatively straightforward, it required a surprising amount of attention to detail, especially in the hands and fingers.

The character needed to maintain a believable two-handed grip throughout the movement, but also during the moments when she was using only one hand to hold the prop while repositioning the other hand. The fingers had to sit naturally around the stick, and the hands needed to feel properly connected to the prop as Sofia planted it, pushed against the ground, and brought it back.

We had to pay attention to the entire physical action rather than just making the larger body movement look correct. And this needed to be polished and clean from every angle, as players would be able to rotate the camera around the action.

Another challenging example involved the player character discovering an artifact: a cylindrical object made of several rotating parts. Since the fingers weren't tracked in the motion capture, we had to put considerable animation work into them to make the character's interaction with the object feel natural.

These examples illustrate something important about mocap polishing: even when the main body performance is already captured, the small details can require a lot of artistic attention.

## Timeframes

The amount of work varied considerably depending on the scene's length, the number of characters, and the complexity of the interactions.

Some of our scenes were around 30 seconds long, while others could be almost 2 minutes long. Because of that variation, it's difficult to give a meaningful average turnaround time for a single shot without considering its complexity. A relatively simple dialogue scene and a sequence involving several characters interacting with props can require very different amounts of attention, even if their durations are similar.

In terms of efficiency, I would say that understanding where to focus your efforts is essential. Preserving a strong original performance, studying reference properly, and concentrating on the details that genuinely affect the final result are much more effective than trying to polish every frame indiscriminately. We always have to be careful when trying to find the right balance between quality and quantity and know what to prioritize, as we have to make sure that we stay within our schedule.

## Animation for Games VS Other Media

Coming from a keyframe animation background, working with motion capture is quite different. With keyframe animation, you're often constructing the performance yourself, whereas with mocap you're starting from an actor's interpretation of the character.

That changes your responsibility as an animator. You're not simply correcting bad animation or replacing movements you don't like. You need to understand what the actor was trying to communicate, preserve that intention, and find opportunities to enhance it.

There is also an important difference in how you approach the camera. In some film and television shots, you can make adjustments that work particularly well from the final camera angle, even if the movement wouldn't look quite as convincing from another perspective.

On Resonance, some interactions needed to work much more broadly. Take Sofia's rowing sequence, for example: the player could rotate the camera around her while she was rowing. That meant the movement had to remain convincing from different angles instead of relying on a single carefully composed camera view.

It taught us to think beyond the immediate composition and pay close attention to the full physicality of the performance. We also had to keep our scenes technically clean and organized, while maintaining the artistic quality of the animation.

## Conclusion & Advice for Animators

I'd strongly encourage animators, both young and experienced, to get out of their chairs and physically act out movements themselves. Don't just look at a reference video. Stand up, mimic the actor, hold an imaginary prop (or find something that has a similar shape at your place), feel how the movement works in your own body (what's contracted, what's relaxed, what moves first, etc.) Understanding movement physically can reveal things that are difficult to notice when you're only watching footage on a screen.

And finally, I think it's important to understand that working with motion capture is not simply about polishing an animation that already exists. It's not just fixing things. It's also about enhancing the performance. You should always remain faithful to the actor's intention, but that doesn't mean you can't make the performance stronger, clearer, or more expressive. The question should always be: how can I make this look even better while preserving what the actor gave us?

For me, that's one of the most rewarding aspects of cinematic animation.

## [Christophe Sayaveth](https://www.linkedin.com/in/christophe-sayaveth/), Animation Supervisor at metricminds

### Interview conducted by [Gloria Levine](https://www.linkedin.com/in/gloria-levine-3b0ab320b/)

---
source: "https://80.lv/articles/dragon-s-dogma-2-devs-on-switch-2-optimization-and-expanding-the-world-for-dark-arisen/"
title: "Dragon’s Dogma 2 Devs on Switch 2 Optimization and Expanding the World for Dark Arisen"
author: "Capcom Developers"
date_published: "2026-12-01"
date_clipped: "2026-12-02"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Technical Art & Creator Tools"]
---

# Dragon’s Dogma 2 Devs on Switch 2 Optimization and Expanding the World for Dark Arisen

> Capture note: Readable article text fetched directly over HTTPS. Navigation, comments, images and embedded media omitted; figure-only details remain at the original source. Claims and benchmarks are the source authors' reports.

[Capcom Developers](https://80.lv/author/capcom-developers)

Interviewed by

[David Jagneaux](https://80.lv/author/david-jagneaux)

01 December 2026

[#Interviews](https://80.lv/articles/interview)[#Video Games](https://80.lv/articles/video-game)[#Game Development](https://80.lv/articles/game-development)[#Game Engine](https://80.lv/articles/game-engine)

Capcom explains how RE Engine powers Dragon’s Dogma 2: Dark Arisen’s dynamic snow, smarter Pawns, creature pipeline, systemic encounters, and Switch 2 optimization.

Dragon’s Dogma 2: Dark Arisen expands Capcom’s open-world RPG with the frozen northern region of Norgan, the new Relic Expedition System, additional monsters, and 12 Lost Rites dungeons. The release also brought the complete game to Nintendo Switch 2, requiring Capcom to preserve its CPU-intensive world simulation on substantially different hardware. They accomplished all of this through a combination of in-house game development tools like its own game engine, **RE Engine**, and [integrations of Autodesk modeling and animation tools.](https://blogs.autodesk.com/media-and-entertainment/2025/04/10/ideas-and-ingenuity-behind-capcoms-in-house-re-engine-tools-for-dragons-dogma-2/)

In our new interview, **Director Kento Kinoshita** and **Producer Naoto Oyama** explain how the team constructed Norgan’s systemic encounters, developed new monsters from initial concepts through final AI implementation, and reused tools originally created for the base game’s terrain, architecture, weather, and population of more than 1,000 NPCs.

They also address Dragon’s Dogma 2’s widely discussed performance challenges. According to Oyama, there was no single solution to the game’s CPU bottleneck; improvements instead came from profiling resource-intensive areas and accumulating numerous smaller optimizations to character behavior and other background processes.

For other Capcom interviews and breakdowns from this year, check out our coverage of [Resident Evil: Requiem](https://80.lv/articles/resident-evil-requiem-shows-the-full-potential-of-capcom-re-engine), [Pragmata](https://80.lv/articles/pragmata-interview-how-capcom-delivered-a-stunning-new-sci-fi-ip-with-re-engine), [Onimusha: Way of the Sword](https://80.lv/articles/how-capcom-built-onimushas-real-time-sword-combat-re-engine), and [Mega Man Star Force Legacy Collection.](https://80.lv/articles/how-capcom-rebuilt-mega-man-star-force-for-modern-platforms-using-re-engine)

**Dragon's Dogma 2: Dark Arisen significantly expands the original game with new locations, enemies, and gameplay systems. What were the team's main creative goals for the expansion, and how did lessons from developing and launching Dragon's Dogma 2 influence its direction?**

**Kento Kinoshita, Director:** Our main creative goal for this expansion within the series was to forge a brand-new experience by combining an open-field environment with the new Relic Expedition System. We also took on this challenge so that players who thoroughly poured their time into Dragon's Dogma 2 could enjoy exploration and combat even more than before.

By maintaining a level design philosophy that centers on narrative progression while weaving in plenty of open margin for freeform adventure, we stayed true to our vision of creating a fresh content experience—one that leverages the core strengths of Dragon's Dogma 2 while standing apart from the original Dragon's Dogma: Dark Arisen's Bitterblack Isle.

A major takeaway from what we achieved in Dragon's Dogma 2 was the direction of our gameplay systems—such as the underlying simulation mechanics—which were built around delivering a realistic sense of adventure. Another key insight was a deeper understanding of player engagement derived from the invaluable feedback provided by our community.

Following the release of the base game, we received a tremendous amount of feedback and requests from players. What resonated with us most strongly was their desire to explore more of this world, fight alongside their Pawns even more, and take on even more formidable enemies in combat. The adventure design of the Norgan region incorporates new trials and a sense of balance directly informed by these insights and player expectations.

### Capcom

**The new Norgan region introduces a colder, more hostile environment that contrasts with much of the original game's world. How did the team approach its art direction, environmental storytelling, architecture, terrain, weather, and overall atmosphere?**  
**Kento Kinoshita:** When approaching the art direction for Norgan, our foremost priority was to create an entirely new area for adventure that stands in stark contrast to the lush green forests of Vermund and the sheer canyon landscapes of Battahl in the base game.  
  
Rather than simply crafting a scenic landscape blanketed in snow and ice, we placed heavy emphasis on ensuring players could feel the history of the land—what kind of place it once was and the past it endured—through the environment as a whole.  
  
This is closely tied to the narrative setting. We worked and debated extensively with our art team to ensure that we didn't hinder the freedom of progression found in the base game, while still addressing the fundamental issues inherent to the world's cycle. By thoroughly fleshing out just how anomalous the events that transpired there were, we worked backward from the core of the story so players could visually perceive the gradual shift in the environment as they get closer to the truth.  
  
Furthermore, when it came to terrain and weather, we made a conscious effort to ensure they were not just visually striking, but also actively impacted exploration and gameplay. As the environment of Norgan shifts alongside the player's journey, it prompts new tactical decision-making and deepens overall immersion.

### Capcom

**Dragon's Dogma is known for encouraging emergent gameplay, where enemies, Pawns, physics, and environmental interactions can produce unexpected situations. How did you approach designing the new regions and dungeons to support that same sense of freedom and unpredictability?**

**Kento Kinoshita:** Two major reasons we chose a northern setting were to offer a visually distinct landscape and to establish a new environment for systemic interactions. The entire team brainstormed ideas so players could enjoy a fresh adventuring environment featuring dynamic weather, verticality, and mechanics unique to a frigid region.

We also made it a policy to incorporate approaches unique to this new environment into the enemies inhabiting the land. Whether it is the Snowfoot that steals Relics and leaves tracks behind, an ice dragon whose immense magical power influences the weather itself, or barbarians who use raging blizzards as cover to hunt down intruders—we designed these elements to spawn across wide areas rather than restricting them to narrow zones, allowing unexpected adventures to unfold organically.

As for environmental hazards and mechanics, we put a great deal of thought into both the spawning algorithms and how naturally they blend into the visuals so they don't appear in the exact same spots every time. The convergence of all these elements—weather conditions, environmental mechanics, and enemy encounters—creates experiences that surpass player expectations.

Meanwhile, for the Lost Rites dungeon added to the base game area, we established a distinct concept for each of the 12 dungeons. Alongside tiered difficulty levels, each dungeon is designed to shift how players need to think and strategize, turning those adaptations into a rewarding challenge.

**Can you walk us through the creature design pipeline, from early concepts and references to modeling, rigging, animation, VFX, and final implementation? Maybe for one of the new creatures?**  
**Kento Kinoshita:** Our pipeline begins by establishing overarching guidelines for what kinds of monsters should populate the world based on the depth of the narrative and the planned scale of the map, and then clarifying the core concept for the specific experience each enemy should deliver to the player.  
  
To give a concrete example, the concept behind the Norgan Giant was an "anomaly-scale creature that triggers avalanches." It brings together several key roles: serving as the first large-scale monster players encounter in the northern region, interacting directly with the environment, and enabling new combat strategies involving Pawns.  
  
In line with its role as an early-expansion encounter, we wanted to make sure it didn't feel overly alien. We gathered references and locked down its visual design around the idea that a bipedal giant would be fitting, complete with a coarse, thick coat of fur that gives it the feel of an indigenous beast.

### Capcom

**Kento Kinoshita:** Once the design is finalized, we move into creating a proxy model, followed by rigging, and then animation production. During the animation phase, we create a full suite of movements including locomotion, attacks, hit reactions, and death animations. Once the animations for its unique attacks are roughly implemented, we bring in the VFX and sound teams. Finally, we implement the creature into the game engine and iterate extensively on hitboxes, attack ranges, AI behavior trees, and terrain collision.  
  
In the case of the Norgan Giant, we also wanted to include a mechanic where players can proactively seize Relics from it. To achieve this, during the latter stages of development, we integrated a 'sword-pulling' mechanic that allows players to pull out a sword lodged in the giant's body—staggering the beast while simultaneously acquiring a Relic.  
  
Through hands-on playtesting, we continuously verify whether the core gameplay concept is functioning as intended, refining the balance to ensure the action difficulty and the discoverability of combat strategies feel just right.

**The series has a distinctive approach to large-scale monster encounters, where players can climb creatures, target individual body parts, and interact with them physically. What were the biggest animation, physics, and AI challenges when developing new monsters and boss encounters for Dark Arisen?**  
**Kento Kinoshita:** In Dragon's Dogma 2: Dark Arisen, we placed a heavy emphasis on total content volume to ensure high player satisfaction. Because of that, one of our biggest challenges was finding the right balance between guaranteeing a satisfying level of variety and experiential density while delivering the expansion to players as quickly as possible.  
  
In Norgan, we implemented mechanics that allow players to obtain Relics during combat in ways distinct from standard post-defeat loot drops. In parallel, for the 12 dungeons, we worked on reconstructing the visuals and behaviors of existing monsters to create "Corrupted" variants.  
  
We divided roles across the team to keep production moving efficiently: our animators took the lead on creating brand-new monsters, while our game designers and programmers reworked and tuned the behavior patterns for the corrupted monsters.  
  
Through close collaboration across multiple disciplines and team members, our goal was not merely to increase the number of visually distinct enemies, but to craft memorable, deeply satisfying combat encounters for the player.

### Capcom

**How did the team approach expanding or refining Pawn behavior for the new content, especially when navigating unfamiliar environments, responding to new enemy types, and reacting to unpredictable combat scenarios?**  
**Kento Kinoshita:** We focused on approaches that would foster an even stronger sense of camaraderie and trust during the time spent traveling with Pawns, which led us to add new Pawn actions and refine their AI decision-making.  
  
Notable examples include a new action where Pawns throw themselves in harm's way to shield the player during a crisis, as well as a cooperative move where a Pawn grabs your hand while you are climbing a monster to launch you toward a higher vantage point. We worked hard to create moments where seeing a Pawn's clutch performance makes the player instinctively think like "Well done!"  
  
How Pawns navigate unfamiliar environments and counter new enemies is crafted by hand for each scenario. For instance, when the player is in danger, depending on the Pawn's individual traits—such as their Vocation, Inclination, and Specialization—one Pawn might choose to stagger the enemy rather than directly shielding the Arisen. We tuned these systems extensively so that Pawns react flexibly according to their distinct personalities, allowing emergent combat drama to unfold differently for every player and situation.  
  
Additionally, during Norgan's severe blizzards, certain Pawns can take the lead and guide the party to a safe campsite. Overcoming harsh environments through that kind of cooperation, alongside the addition of new Pawn commands, is another set of ideas aimed at making players truly feel the spirit of adventuring together with their Pawns—not just in combat, but in exploration as well.

**From a technical perspective, what did the RE Engine enable for Dark Arisen that would have been particularly difficult with previous technology? Were there any new tools, rendering techniques, animation systems, or production workflows introduced specifically for the expansion?**

**Naoto Oyama, Producer:** Being able to bring an open-world expansion of this scale to completion within this timeframe owes a great deal to the tools and technology of the RE Engine. Since Resident Evil 7, one of the greatest strengths of developing on our proprietary RE Engine has been the ability to leverage tools built for past internal titles while also creating new, bespoke tools tailored to the specific needs of the project at hand. For instance, tools developed during the production of the Dragon's Dogma 2 base game—such as the character editor tool used to create over 1,000 NPCs, world-building tools for crafting open-world terrain, dungeons, and architecture, and weather simulation tools designed to give each region a distinct atmosphere—were all utilized in this expansion to achieve a highly efficient development workflow.

In addition to those existing assets, we of course created and expanded specialized tools specifically for this project. These include systems for simulating dynamic blizzards in Norgan severe enough to obscure visibility, snow deformation and accumulation that react dynamically to character movement, and wind mechanics where localized gusts physically impact the player's mobility.

### Capcom

**Dragon's Dogma 2 has received substantial performance improvements and technical updates since launch, including enhancements for modern PC hardware and consoles. What were the biggest bottlenecks the team identified, and how did you approach improving performance while preserving the simulation complexity and visual quality of the game?**

**Naoto Oyama:** Following the launch of the base game, the most significant challenge we faced was CPU processing load. In Dragon's Dogma 2, Pawns, numerous NPCs, and monsters all act autonomously, reacting dynamically to their surroundings and the player's situation. Running all of these simulations simultaneously across a seamless open-world field was a major factor behind the heavy performance load at launch. At the same time, the presence of these NPCs—which grounds the reality of the world—and the emergent events born from those simulations are core pillars of the game's appeal. Consequently, it was crucial to pinpoint how far we could optimize and streamline processing without compromising the fun and spontaneous accidents generated by NPC and monster behaviors.

In our post-launch optimization efforts, we started by profiling the most resource-intensive areas and focused on overhauling processes such as character behavior AI. Because there was no single "silver bullet" fix that would drastically improve performance on its own, we reduced the overall load by steadily accumulating numerous small optimizations over time, each offering incremental gains. Furthermore, as CPU overhead became lighter, GPU bottlenecks began to surface in certain areas. To address this, we tuned rendering settings to match general PC specifications and the specific hardware characteristics of each platform, taking an approach that maximized frame rate stability while preserving the core gameplay experience and visual fidelity as much as possible.

### Capcom

**Dark Arisen also brings Dragon's Dogma 2 to Nintendo Switch 2. What were the biggest challenges involved in adapting such a systems-heavy, visually detailed open-world RPG to the platform, and what optimization strategies or compromises proved most important?**  
**Naoto Oyama:** Our biggest challenge was optimizing the game to suit the hardware characteristics of the Nintendo Switch 2 while fully preserving the complex simulations and open-world sense of adventure that define Dragon's Dogma 2.  
  
As mentioned in the previous answer, Pawns, NPCs, and monsters all act autonomously in this title, alongside numerous simultaneous processes such as physics calculations and environmental interactions. Because of this, we couldn't simply lower the rendering load; we had to carefully profile the respective demands on the CPU, GPU, and memory, and rebalance processing across the entire system. During optimization, we adjusted rendering configurations and various background processes to fit the hardware while keeping the elements directly tied to gameplay fun and world immersion intact as much as possible.  
  
Fortunately, we had already accumulated practical experience and technical know-how in developing for the Nintendo Switch 2 within the RE Engine through recent titles such as PRAGMATA and Resident Evil Requiem. Thanks to that wealth of knowledge and technology built up within our in-house engine, we feel we were able to bring the game to the platform without making any compromises to the core gameplay specifications. Additionally, as a first-ever initiative within Capcom, we implemented FSR 3 Frame Generation for the Nintendo Switch 2 version. This allowed us to give players the option to freely toggle between a smooth 60fps experience via frame generation with the feature turned on, or a stable, graphics-prioritized experience with the feature turned off, depending on their personal preference.

## **Director [Kento Kinoshita](https://www.mobygames.com/person/523852/kento-kinoshita/)** **Producer [Naoto Oyama](https://www.mobygames.com/person/1663510/naoto-oyama/)**

#### Interview conducted by [David Jagneaux](https://www.linkedin.com/in/davidjagneaux/ "https://www.linkedin.com/in/davidjagneaux/")

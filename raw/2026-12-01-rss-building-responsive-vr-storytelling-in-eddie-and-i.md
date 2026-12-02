---
source: "https://unity.com/blog/eddie-and-i-unity-vr-storytelling"
title: "Building responsive VR storytelling in Eddie and I"
author: "Adam Axler"
date_published: "2026-12-01"
date_clipped: "2026-12-01"
category: "Game Development / Unity"
source_type: "rss"
---

# Building responsive VR storytelling in Eddie and I

> Capture note: Readable written article extracted from direct HTTPS; navigation, comments, images and embedded media omitted. Figure-only details remain at the original URL.

[*Eddie and I*](https://www.meta.com/experiences/eddie-i/1312946585233560/) is a Six Degrees of Freedom (6DoF) interactive [VR](https://unity.com/solutions/xr) narrative, built in [Unity](https://unity.com/products/unity-engine), about communication, empathy, and fear of the unknown. The story follows Ron, an eight-year-old deaf boy afraid of his first camping trip. His mother tells him about Eddie the Camper, a friendly monster who grew up in the forest. That night, Ron wakes in a surreal forest and meets you, fully embodied as Eddie.

A co-production of MOOSH Studio, Reynard Films, and Studio Geppetto, *Eddie and I* combines the crafted language of animation with systems that respond to a real person standing inside the story.

We spoke with [Maya Shekel](https://www.linkedin.com/in/maya-shekel-811811144/), founder of MOOSH Studio and creator of *Eddie and I*, and Dan Pollak, lead developer and head of interactions, about directing players without a heads-up display (HUD), recognizing sign language through hand tracking, moving between authored animation and interactive systems, and giving players freedom without losing narrative intent.

### **Teaching interaction before the story begins**

The [core gameplay loop](https://unity.com/blog/find-your-core-game-loop) asks players to observe Ron, interact with him through physical actions or American Sign Language (ASL), and see how he and the world respond.

Those mechanics begin before the story. In the opening menu, a player is already embodied as Eddie. They can point to select a language, water a flower to practice physical interaction, and imitate a gesture to begin.

“The menu is kind of a tutorial,” says Shekel. “We’re trying to introduce you to these interactions before you even start the narrative experience itself.”

Once the story begins, players learn five signs that will be needed later: “calm down,” “try,” “look,” “help,” and “friend.”

Rather than adding a HUD, written instructions, or voiceover, the team lets Ron and the environment communicate what players need to do.

### **Giving players freedom inside an authored story**

The overall narrative is linear, but player behavior inside each moment is not.

For Shekel, that’s a fundamental difference between directing animation and immersive work. In film, the director controls what appears inside the frame. In VR, a player is the camera and may be looking somewhere completely different.

Instead of controlling players, the experience redirects and responds to behavior.

Full-body embodiment reinforces that structure. A player is not operating a pair of floating hands, but playing a role as Eddie, and Ron needs help.

Shekel compares the player to an actor suddenly appearing onstage. “We didn’t want to feed you your lines,” she says. “We wanted you to feel what your next line was and what you should do.”

So players can still explore or hesitate, but eventually Ron will wait for a response.

Pollak expected players to try to break those sequences. Instead, the role itself helped preserve narrative intent. “You’re inside a monster’s body, and there’s a kid trying to interact with you,” he says. “You don’t want to disappoint him.”

### **Treating the character and environment as the interface**

Without traditional UI, the team treats Ron and the environment as the interface.

Ron’s gaze, gestures, animation, and position guide attention, while lighting, VFX, environmental motion, spatial composition, and audio reinforce them.

“It’s almost a form of interactive mise-en-scène,” Shekel says. “We’re composing the scene to direct attention, but the composition has to keep working even as the player moves through it.”

Fireflies became a recurring visual language. If a player forgets a gesture, the fireflies can help demonstrate it. If an important object is missed, they can direct the attention without becoming a traditional waypoint.

The campfire scene became a useful test. Ron needs several objects in a specific order, with a drawing behind him providing the clue. Many playtesters missed it.

Rather than revealing the answer immediately, the team layered guidance. Moonlight and sound first emphasize the drawing. If a player still misses it, fireflies lead toward the clue and can eventually appear beside the correct objects.

Feedback follows the same approach. A successful action may trigger sound or environmental feedback, but the most important response usually comes from Ron.

### **Making sign language and touch feel natural**

The team worked with Deaf and hard-of-hearing organizations, consultants, and sign-language experts from the beginning, testing with both Deaf and hearing participants.

The goal was not to suggest that a hearing person could spend 20 minutes in VR and understand what it feels like to be deaf. Instead, players become Eddie: the person who has to adapt and make the effort to communicate differently.

For gesture recognition, the team initially considered pose matching and manually defined sequences. But signs can involve movement over time, and different people naturally perform them differently.

Through its collaboration with Meta, the team adopted CARL, a trained gesture-recognition system that allowed them to record examples directly with the Quest headset.

“One of the first things we worked on was how to make the hand gestures and sign language feel natural for everyone,” Pollak says.

Variation quickly became a challenge. Pollak initially recorded a gesture and then asked Shekel to test it. Although both performed the sign correctly, the CARL model did not recognize Shekel’s version. The team began recording each gesture multiple times with several people, along with negative examples of what should not be recognized.

The system is deliberately forgiving. If recognition fails, players can try again, receive additional guidance, and eventually continue through a fallback rather than becoming permanently stuck.

Physical interactions got the same attention. Eddie’s full-body embodiment is built on Meta’s Movement SDK, while the team used the Meta XR SDK to build hand-tracked interactions around kinematic movement and custom poses. When you grab an object, Eddie’s hand locks into a recorded pose instead of letting the fingers visibly intersect with the mesh. Character shadows helped ground Eddie in the world.

That polish mattered for an experience that aims to reach people beyond traditional gaming audiences. “When you give it to an audience that isn’t specifically game-literate, you really don’t want the embodiment or immersion to break,” Pollak says.

“It wasn’t hard to do, but it was a lot of work to perfect,” he adds. “You need to think about what feels good, not necessarily what is physically accurate.”

### **Moving between authored animation and player response**

Underneath the experience is a series of [Timeline](https://docs.unity3d.com/Packages/com.unity.timeline@1.7/manual/index.html) sequences connected by custom interaction segments. During authored sequences, the story remains fixed. Between them, animation state machines, signals, triggers, and customized interaction logic allow Ron and the environment to respond.

“A lot of the time, it was easier to work with Timeline and then break out into the interactive parts,” Pollak says. “This way, you could keep the feeling of a 3D animated movie.”

The team also developed what it calls a “shadow switch” to move between procedural interaction and authored animation. Anything players pick up or throw remains interactive. When Ron or the environment needs to react, the system can replace that object with its animated counterpart without creating an obvious visual discontinuity.

“The goal was that you don’t get that feeling of, ‘Now we’re cinematic, now it’s a game,’” Pollak says. “It feels natural.”

Animation also had to become more modular. Many animators came from film, where their instinct was to create complete performances. In VR, the team had to interrupt, shorten, or transition those performances depending on player behavior. That meant building shorter idles and flexible animation beats that could move in and out of interactive states.

Bringing two visual pipelines together made that flexibility essential. Studio Geppetto created the environments in Quill, while the characters followed a traditional Autodesk Maya animation pipeline. Unity became the place where they met alongside hand tracking, full-body embodiment, VFX, lighting, sound, interaction, and narrative logic. A single prop could start in Quill, receive a rig in Maya, become interactive in Unity, and later transition back into an authored animation.

Shadows required another solution because the Quill materials did not receive them naturally. For some surfaces, the team captured the Quill floor and applied it to Unity [GameObjects](https://docs.unity3d.com/Manual/class-GameObject.html) that could receive character shadows, helping Eddie and Ron feel grounded in the painted world.

Running smoothly on Meta Quest pushed the design in the same direction. Detailed Maya animation was one of the biggest performance costs, so the development and animation teams repeatedly simplified animation data while preserving the quality of the original performances. Lightweight Quill shaders and traditionally animated 3D characters, rather than heavier frame-by-frame Quill character animation, kept the budget in check.

Scene loading became part of the storytelling. Rather than placing a black surface in front of the camera, the team fades the environment itself to black through its shaders. “It felt like moving from one stage to another in a theater,” Shekel says.

### **Iterating by watching real players**

With contributors working across several countries, [Unity Version Control](https://unity.com/features/version-control) helped programmers, animators, artists, and audio developers work in the same project.

“Even the non-programmers always had the Unity project available,” Pollak says.

For playtesting, direct observation was more useful than analytics.

The team tested with first-time VR players, Deaf and hard-of-hearing participants, hearing participants, and people both familiar and unfamiliar with signing. Filmed sessions helped reveal why apparently correct gestures sometimes failed recognition.

Testing also changed the narrative. The team rewrote some scenes when emotional beats did not land, while other scenes gained interaction when players felt too much like observers.

For Shekel, scripts, storyboards, and animatics provided the authored foundation. For Pollak, the key was repeatedly testing the assumptions built on top of it.

“If what you’re doing with your hands doesn’t feel natural, it doesn’t work,” Pollak says. “When those systems work, the technology recedes into the background. Instead of thinking about tracking, gesture recognition, or animation states, you can focus on the person standing in front of you – and on finding a way to communicate.”

[**Eddie and I**](https://www.meta.com/experiences/eddie-i/1312946585233560/) ***is available Meta Quest 3. Learn more on the [MOOSH Studio website](https://moosh-studio.com/projects/eddie-and-i), and explore more stories from Unity developers on the [Unity Blog](https://unity.com/blog) and [Resource Hub](https://unity.com/resources).***

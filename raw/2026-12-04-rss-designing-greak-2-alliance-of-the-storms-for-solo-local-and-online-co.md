---
source: "https://unity.com/blog/greak-2-unity-solo-local-online-co-op"
title: "Designing Greak 2: Alliance of the Storms for solo, local, and online co-op"
author: "Adam Axler"
date_published: "2026-12-03"
date_clipped: "2026-12-04"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Software Architecture"]
---

# Designing Greak 2: Alliance of the Storms for solo, local, and online co-op

Building a Metroidvania around cooperation becomes more complicated when the same game must also work for one player. For [*Greak 2: Alliance of the Storms*](https://store.steampowered.com/app/4216840/Greak_2_Alliance_of_the_Storms/), indie studio [Navegante](https://navegante.studio/) approached that challenge by designing around two characters, Greak and Adara, rather than two players, using [Unity](https://unity.com/products/unity-engine) to build one gameplay foundation for single-player, local co-op, and online co-op.

In this hand-drawn cooperative Metroidvania, a sorcerer separates Greak and Adara across parallel dimensions. Their complementary abilities help them defeat their enemy and save an ancient species from extinction, whether one person switches between them or two players share control.

We spoke with Navegante’s producer Anahit Fernandez, cocreative director and lead programmer Rodrigo Fernandez), senior software engineer Nestor Gomez , and multiplayer lead Timothee Engel, about designing around two characters rather than two players, sharing gameplay systems across solo, local, and online play, building online co-op with [Photon Fusion](https://www.photonengine.com/fusion), and testing and profiling the game.

### **Designing around two characters, not two players**

Greak and Adara gain new skills as they progress, and the interactions those skills enable must work whether one player alternates between them or two players act independently. Rather than build separate solo and co-op mechanics, Navegante kept character cooperation constant and changed how players control it.

“The fact that they’re siblings, the fact that they have these complementary aspects already in the first game means that multiplayer really was a natural extension of not only the systems, but the player experience as a whole,” Timothee explains.

The two-character design also lets the team tune each mode for a different player. As Rodrigo puts it, “In our minds, the single-player mode is more of the challenging aspect of the game. And if you want more of an entry-level experience, you can play co-op with somebody who hasn’t played before.”

The studio also built co-op because players asked for it. “We took a lot of time to listen to what the players wanted and all their feedback,” says Anahit. “Co-op was a popular request.”

An in-Editor screenshot of Navegante testing an online session across two Editors with ParrelSync

### **Keeping one gameplay foundation**

The team shares as much gameplay code as possible across all three modes. Each level, character ability, and world interaction uses the same underlying systems, avoiding a separate implementation for online or local multiplayer.

Timothee describes the principle behind that: A single-player game is “a multiplayer game session with only one active player.” Once you take that as the core principle, he says, “it allows you to really create one flow that ultimately has very little branching.”

Cooperative objects show how that works in practice. Navegante builds them around what it calls “Paired Usables”: objects that both characters must use at the same time to change their state. One example is Koru, a dinosaur-like mount that both characters can ride together, though only the one in front controls its movement. Puzzles ask players to decide who gets to ride Koru and when to ride together to cross complicated terrain.

“Since the game is designed around both characters, we use Paired Usables all over the game and keep them organized as regular objects for any mode,” Rodrigo explains. “For example, the prefab for the Save Station, which is also a Paired Usable, is the same for all three modes.” That reflects a deliberate choice to “avoid separating mechanics through the different modes,” he adds, so the team has to “keep all three modes working seamlessly together.”

The same standard applies to milestones. “Either it works on all three of them or it’s not finished,” Rodrigo notes, and a menu in the Editor lets the team boot into any mode when it presses Play, because “it’s very important to make it easy to switch between any mode at any time when developing.”

An in-Editor screenshot of the animation editor for baking root motion into a ScriptableObject

### **Bringing the architecture online with Photon Fusion**

*Greak 2: Alliance of the Storms* is Navegante’s first online multiplayer game. To support it, the team uses Photon Fusion in a Host/Client topology. The host has state authority over both characters, while each player retains input authority over their own character. Client-side prediction lets players move locally without waiting for each host response.

To keep the data flow simple, Timothee says, “everything that is interaction-based is networked by network variables that are changed by the simulation.” That keeps the game state rollbackable, and the team limits remote procedure calls (RPCs) to UI interactions rather than immediate input device actions.

Navegante also separates gameplay-critical simulation data from presentation: The team networks character, entity, and enemy state, including positions and health points, while particle effects, animation, and audio run locally.

In Unity, that split follows the model-view-controller pattern. Game logic that touches networked state runs in the FixedUpdateNetwork() method of Photon Fusion’s NetworkBehaviour, a C# class developers inherit from much like [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html), while visual feedback runs in Update() or Fusion’s Render().

In a typical single-player game, an animation with root motion can drive a character’s position, but in multiplayer, the position belongs to the simulated network state. So the team bakes root motion data at edit time, applies it deterministically in the simulation, and plays the in-place animation in `Update()`. That lets prediction hide latency for the remote player while animation still renders at whatever frame rate each machine can run.

The same logic applies to cutscenes built with [Timeline](https://docs.unity3d.com/Packages/com.unity.timeline@1.7/manual/index.html). An internal networked manager tells both players they’re in a cutscene, but, as Rodrigo notes, “it’s not critical to know which part of the cutscene is being played,” so each player handles playback locally. The networked manager tells the client only when the cutscene ends, and the client hides the sequence once it has played to the very end locally.

An in-Editor screenshot of how timelines are put together in the game to work for the three game modes

### **Building two versions of the same world**

In the parallel-dimension mechanic, Greak and Adara perceive different parts of the world: Each character sees and interacts with objects and enemies belonging to their dimension. Online, each player views the world from their own character’s perspective, but local co-op must communicate both dimensions on one screen. Because the dimensional rules follow each character, not the number of players, the same mechanic has to work in all three modes.

Rodrigo explains the local co-op choice: “We didn’t want to add a split screen when playing locally. We think the game fits very well on a single screen, especially when playing on Nintendo Switchᵀᴹ.”

Nestor Gomez says the effect runs in a vertex and fragment shader. The game passes in each character’s position, and the shader uses the distance to each one, within a defined radius of influence in screen space, to control the fragment’s alpha value.

For overlaps, Nestor notes, “distance to one character adds to the alpha and distance to the other character decreases alpha, and we tweaked the formula to get the effect we wanted.” In that overlap zone, the object also displays its silhouette in the owning character’s color, clarifying both which dimension it belongs to and that the dimensional effect applies to it. A distortion, an outline, and a texture complete the look.

Greak 2: Alliance of the Storms | Navegante | Team17

### **Profiling the shared architecture on target hardware**

With three modes relying on the same systems, Navegante profiles performance on target hardware. The [Unity Profiler](https://docs.unity3d.com/Manual/Profiler.html) and its Timeline view help the team examine individual frames, investigate CPU and GPU peaks, and identify costly systems. Custom profiler markers provide more precise measurements around the team’s own code.

By connecting the profilers directly to console builds, the team can evaluate the game’s behavior on actual hardware rather than relying exclusively on measurements from the [Unity Editor](https://unity.com/releases/unity-6).

On Nintendo Switch, the [Memory Profiler](https://docs.unity3d.com/Packages/com.unity.memoryprofiler@latest) revealed unused textures and textures with unnecessarily high resolutions. The team removed unneeded assets and overrode the maximum resolution of several textures, bringing memory usage under control for the platform.

Profiling also showed that the game was primarily CPU-bound, with the multiplayer layer limiting performance. To reduce the number of objects the game updates every frame, Navegante built a custom culling system. Because characters that are offscreen still need a consistent view of the world, such as when an enemy attacks them, the system calculates each object’s distance relative to both characters. The system disables objects outside a character’s camera view range, while objects within view update every frame. Rodrigo adds that it works “for all three different game modes.”

Because the networked solution uses state transfer, a disabled object doesn’t fall behind. It updates according to its latest state, though the object only reflects and processes that state once any of the characters sees it again. In some levels, the change produced a nearly 50% increase in frame rate.

Greak 2: Alliance of the Storms | Navegante | Team17

### **Building co-op from the beginning**

Navegante’s central lesson is to make multiplayer requirements part of the architecture from the start, because adding co-op to a single-player game later would have meant revisiting assumptions throughout its gameplay systems.

Rodrigo’s main takeaway for other developers is that “the game should be built from the foundation with online in mind and the rest of the [offline] modes will follow.”

The result is a shared foundation that supports solo, local, and online play without creating three versions of the game. Multiplayer becomes another way to experience character cooperation, rather than a separate set of mechanics.

**Greak 2: Alliance of the Storms *is targeting a 2027 release on Steam, Nintendo Switch, PlayStation® 5, and Xbox Series X|S. Learn more about the game on the [Team17 website](https://www.team17.com), and explore more stories from Unity developers on the [Unity Blog](https://unity.com/blog) and [Unity Resource Hub](https://unity.com/resources).***

*\*Nintendo Switch is a trademark of Nintendo.*

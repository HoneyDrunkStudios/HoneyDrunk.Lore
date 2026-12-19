---
source: "https://unity.com/blog/elm-park-labs-vr-training"
title: "How Elm Park Labs used AI to put experts in charge of VR training"
author: "Matt Rekuc"
date_published: "2026-12-18"
date_clipped: "2026-12-19"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Technical Art & Creator Tools", "Developer Tooling & AI Coding"]
---

# How Elm Park Labs used AI to put experts in charge of VR training

*This guest post comes from [Matt Rekuc](https://www.linkedin.com/in/mattrekuc/), Creative Technologist at [Elm Park Labs](https://www.elmparklabs.com/), the team behind [AptiveXR](https://www.aptivexr.tech/), a Unity-powered [VR and multiplayer training platform](https://unity.com/solutions/immersive-training).*

The bottleneck in building VR training is often the wait between the person who knows the procedure and the person who can change it in the app. At Elm Park Labs, we used AI to remove that wait.

We build AptiveXR, a Unity-powered VR and multiplayer training platform that teaches procedures step by step, across three modes, and equipment from multiple manufacturers. AI-built tools now let subject matter experts shape that training directly. The same AI-assisted workflow helped us raise frame rate on [Meta Quest 3](https://unity.com/blog/engine-platform/get-started-developing-for-quest-3-with-unity) to a steady 70+ FPS. AptiveXR is already in use at hospitals and universities.

![Aptive XR logo with the text "Virtual reality (VR) that supports ECMO training" beside a glowing blue network of connected nodes on a dark background.](https://mip.web.unity.com/img/PiZGY_3kDbMjZyDbtRTOeMdRqYqvErCuXO9KlGDCeSU/w:1547/h:840/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uL2YzYTBiYzI5NzIzNjNiNGY2MjkzNWY0NTljOWY0MDQ0ODRmYmY4ZmYtMTU0N3g4NDAucG5n.avif)

## **The challenge: Expert knowledge was stuck in handoffs**

Every AptiveXR module is a sequence of steps. Each step carries narration for three modes, Teach, Learn, and Assess, plus the scene wiring that makes it work: what the trainee grabs, where they place it, and which events complete the step. That information sat across many components and assets. Answering “what does this step actually do?” meant opening several Inspectors.

The instructions had the same problem. The correct process and wording come from our clients’ subject matter experts, not from developers. Their edits traveled through documents and emails, and a developer retyped each one into Unity. Paths and versions drifted from module to module.

## **We built the tools with AI, alongside the content**

We didn’t pause content work to write tooling. We built it in the same Unity project as the modules. An AI coding agent, connected to the editor through Unity MCP, read the codebase, wrote editor scripts, and ran checks.

Each request became a working feature in the same session: “show me every step with no wiring,” or “let me reorder steps by dragging.” We tested every feature against real scenes before we kept it. A small team shipped tooling that would normally need a dedicated tools engineer.

The result is AptiveXR Tools, one Unity editor window with steps that follow the order of the work: Manage, Narrate, Create, Connect, and Build. A node graph shows what each step triggers. Connect flags steps that nothing in the scene references yet, so gaps show up before testing. Build produces the headset APK and the multiplayer server from one panel.

### **AptiveXR steps:**

- **Manage** lists every module's main scene, grouped and color-coded by device, one click from open.
- **Connect** flags steps that nothing in the scene references yet, so gaps show up before testing.
- **Create** builds base grabbables, placements, selectables and tubing from a guided form so the developers can focus on making them clean and correct.
- **Build** produces the headset APK and the multiplayer server from one panel.

## AptiveXR Narration Editor, Unity window and AptiveXR Web Editor

![AptiveXR Tools Narrate tab in the Unity editor, showing the 11-step bicycle module and Step 1 narration, with a changelog below.](https://mip.web.unity.com/img/RNNTlRG-NWgOjnQvWZJN3zKwX1qn6mLSgYODftaS0fY/w:1189/h:669/r:157,0,1189,669/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uLzNkMzY0YzdkYzQxOWYzYzBhNjUwOTNjN2QwZTRkZTc2ZDdjYjQ0Y2ItMTUwMXg2NjkuanBn.avif)

### AptiveXR Tools Narrate tab in the Unity editor

![AptiveXR Narration Editor in a web browser, showing the 11-step bicycle assembly module with Teach, Learn, and Assess narration for Step 1.](https://mip.web.unity.com/img/eFzYIiruWSNK_MfCaI_MfZPhJNgXl6vcmFdgQQIzJWo/w:1363/h:767/r:0,49,1363,767/q:75/f:avif/aHR0cHM6Ly9jZG4uc2FuaXR5LmlvL2ltYWdlcy9mdXZiampscC9wcm9kdWN0aW9uL2RkYzYwOTE5ZjgwNDVhZTdkNjA0MDg3NmJiNTFhNWQwNjFlNTliMWItMTM2M3g4NjQucG5n.avif)

### AptiveXR Narration Editor in a web browser

## **Experts now edit the script themselves**

Each module’s narration, knowledge check questions, and dialogue live in one versioned script. Experts edit it in the AptiveXR Narration Editor, a lightweight web app. Developers open the same file in Unity. Experts can also write their own knowledge check questions, with the answer options and feedback.

The Unity editor doesn’t import an edited script blindly. The ‘Open’ function builds a plan that lists every added, removed, and changed step, and shows which removed steps are still wired into the scene. Only the ‘Apply’ function writes anything. A changelog records what changed and why, so the team and the client can trace the history of every module.

The biggest saving is the round trip. Wording changes no longer pass through a developer to be retyped. Experts write the process in their own words, and a developer reviews and applies the difference in minutes.

> “Our clients' experts know the procedures best. These tools let them shape the training directly, and the feedback from the hospitals and universities using AptiveXR has been positive.”

Kim Hanke - Elm Park Labs

Founder & CEO

## **Developers spend their time on realism**

Finding a step’s wiring, locating the right scene, and making a build used to mean a search. Now each takes a click or a few. Building the servers and applications in a few clicks cut our build process in half, so we iterate on development builds faster and release content sooner. That leaves more developer time for the interactions that make training feel real.

## **How AI helped to find the performance bottleneck**

Our training happens in a single room, with everything within arm’s reach and usually in view. On a standalone headset the frame rate dropped whenever trainees looked toward the busiest part of the room.

We used the same AI workflow to track down the source of the issue.

The agent pulled GPU and frame-timing data straight from the headset. The data showed memory bandwidth, not shading, was the limit, and it traced the extra GPU work to a few rendering features. One was a highlighting effect that drew across too many render layers. We rewrote it to use two layers, and we used [Unity Asset Transformer](https://unity.com/products/unity-asset-transformer) to reduce geometry cost.

Frame rates in our most complex scenes on the Quest 3 went from 45–64 FPS to a steady 70+ FPS, allowing us to release the content on time.

## **What comes next for AptiveXR**

We’re extending the same approach to other repetitive tasks and to content accuracy, so that more of each module is authored with our experts rather than for them.

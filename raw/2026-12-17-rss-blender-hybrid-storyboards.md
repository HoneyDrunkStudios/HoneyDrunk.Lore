---
source: "https://code.blender.org/2026/12/story-tools/"
title: "Story Tools: Hybrid Approach to Storyboards in Blender"
author: "Habib Gahbiche"
date_published: "2026-12-17"
date_clipped: "2026-12-17"
category: "Technical Art & Creator Tools"
source_type: "rss"
---

# Story Tools: Hybrid Approach to Storyboards in Blender

2D storyboarding relies on how quickly individual drawings can be produced. However, the process soon becomes tedious because so many drawings are needed, for example to show different camera angles even when the background stays the same. 3D storyboarding solves some of these issues but brings challenges of its own. Setting up rigged 3D characters can be time-consuming, especially when they need expressive or stylized faces.

**Story Tools** in Blender address both problems by combining features such as Grease Pencil, the Video Sequencer and the Animation toolset to create storyboards in a hybrid 2D/3D environment. This brings together the advantages of 3D (no need to redraw backgrounds for new camera angles) and those of 2D (quick drawings of posed characters and facial expressions).

## Storyboards and 3D Animation

Traditionally, a storyboard is a collection of untimed but ordered thumbnails, typically used to develop the story itself. In Blender, Story Tools combine elements of animatics and layout, becoming a sequence of timed 2D and 3D shots that show the pacing, framing and spatial staging of a story. It is usually developed from a script, thumbnails or both, and serves as the foundational edit for production.

*Storyboard from Cowboi by Blender Studio*

*Storyboard from Podracing by Maurits Valk*

## 2D or 3D? You Don’t Have to Choose

There is a wide variety of workflows when it comes to creating a storyboard, depending on the artist’s background, how refined the storyboard needs to be and what the project requires in general.

The following case studies show how artists work in the 2D/3D hybrid workflow provided by Story Tools.

### 3D scene setup / 2D characters

*Storyboard from Love, Death & Robots: How Zeke got religion*

With the goal of staying true to a 2D animation style, artists Renato Roldán and Rubén Sotomayor Criado showcased their 2D/3D workflow for storyboarding and animating in Blender during their BCON25 talk ‘[Love, Death, Robots and a little of Blender](https://conference.blender.org/2025/presentations/4079/)‘.

The 3D aspect in Blender helps with accurate framing of the environment as well as with 3D camera movement, which is sometimes more tedious in 2D, whereas the 2D aspect (Grease Pencil) simplifies showing posed characters in this 3D environment with facial expressions and even simple animations using the Sculpt tool, which is typically more time-consuming to do in 3D.

Other 2D techniques, such as moving the background instead of the foreground, can be also used to make the style look more like a 2D animation.

### 2D background / 2D characters / 3D scene setup

In the example below, Alexandre Heboyan shows how a shot is built using different ‘layers’ in the 3D viewport. With this approach, expressive characters and simple backgrounds can be drawn very quickly. The rest of the setup remains in 3D so that camera movement and the subsequent parallax effect are accurate and easy to achieve. The disadvantage is, of course, that camera movements, especially panning and tilting, are only valid within a certain range before distortions become too large and new drawings are needed.

![](https://code.blender.org/wp-content/uploads/2026/12/04_story_tools_alexandre-1024x543.jpg?x95207)

A *storyboard by Alexandre Heboyan*

## Implementation and Workflow

The central feature of Story Tools is the **Edit Scene** concept in the Video Sequencer. In the example below, the scene `Shot.004` is being edited while also being used in the sequencer timeline, which is itself part of the `Edit` scene.

![](https://code.blender.org/wp-content/uploads/2026/12/05_storytools_edit_scene-1024x558.png?x95207)

*The sequencer is part of the Edit Scene, while Shot.004 is a separate scene being edited in the same workspace*

**Note:** Ideally, we want to achieve this through a dedicated datablock like ‘Sequencer ID’, but that would be a large project to develop and implement in Blender. So the Edit scene concept was chosen as a compromise.

To make this work, **Scene Time Synchronization** was also introduced, which, when enabled, allows you to play different scenes from the Sequencer while keeping them in sync with the edit in the timeline.

*Automatic scene switching in the VSE showcase, ‘Cowboi’ storyboard*

Since many settings are stored in a scene (e.g. Render Settings, World, Palettes etc.), creating a new scene from scratch every time a new shot is needed can become tedious and repetitive work. For this reason, **Scene Assets** were introduced. Marking a scene as an asset makes it possible to instantiate a pre-configured environment as a template for storyboarding.

## Lifting the Limitations

The Story Tools project is currently focused on improving storyboarding workflows for artists who already use Blender for storyboarding but rely on a variety of extensions to get all the features they need. You can read more about the short-term goals of the project [here](https://projects.blender.org/blender/blender/issues/160377).

Storyboarding is typically at the very beginning of a production pipeline, so iterations tend to be frequent and cheap. Therefore, it is very important for the storyboarding workflow to be as fast as possible, so that throwing away complete shots costs as little as possible. This brings us to an important limitation of Blender compared to pure 2D software: it is more complex, with many tools and features.

This in turn makes finding the right feature somewhat harder, for example, finding the checkbox for the camera passepartout when you are drawing in full screen. Switching between tools can also be slow, such as when switching from Draw Mode to Sculpt Mode in Grease Pencil to find the Brush tool.

### Planned Improvements Overview

#### Grease Pencil

- [Transform tools](https://projects.blender.org/blender/blender/issues/161558): edit drawn strokes without having to switch to Sculpt Mode. In the long term, we aim to remove Sculpt Mode altogether.
- Better integration with EEVEE: get a similar look for Grease Pencil and regular objects when rendering in EEVEE, without extra steps such as adding modifiers or dummy objects.

#### Video Sequencer

- [Ripple editing](https://projects.blender.org/blender/blender/issues/153963): improve editing workflows in general, and storyboarding in particular.
- Better audio support: add features such as [voiceover](https://projects.blender.org/blender/blender/issues/153779), and play audio from the Sequencer (Edit Scene) when animation is played in the scene’s viewport.
- introduce a new data-block for video editing (e.g. a Sequencer ID).

#### Working with multiple scenes

- Preserving settings across scenes: most settings, such as World, Palette and Brushes, are currently stored per scene. Since each shot in an edit is typically a scene, artists have to set them up again every time they add a new shot.

### Resources

- [Story Tools extensions on Blender Extensions Platform](https://extensions.blender.org/search/?q=storyboard)
- [Story Tools training by Blender Studio](https://studio.blender.org/training/story-tools/)
- [Story Tools tutorials by Spitfire Storyboards](https://www.youtube.com/c/spitfirestoryboards)

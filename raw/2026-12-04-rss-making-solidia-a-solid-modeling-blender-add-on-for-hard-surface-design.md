---
source: "https://80.lv/articles/making-solidia-a-solid-modeling-blender-add-on-for-hard-surface-design"
title: "Making Solidia, a Solid-Modeling Blender Add-on for Hard-Surface Design"
author: "Eduardo Bartali"
date_published: "2026-12-04"
date_clipped: "2026-12-04"
category: "Technical Art & Creator Tools"
source_type: "rss"
---

# Making Solidia, a Solid-Modeling Blender Add-on for Hard-Surface Design

Eduardo Bartali talks about NKZ Solidia, a precision CAD modeling add-on that turns Blender into a complete solid-modeling workspace, from the first sketch to production-ready quad meshes – and there is an exclusive discount for the 80 Level readers.

## Introduction

Hi, I'm Eduardo Bartali, a freelance 3D Character and Technical Artist. I work under my brand, NETKINGZ, and have around ten years of experience: three as an in-studio creator and seven as a freelancer, working with clients such as Ferrari and Lamborghini.

I studied Visual Design and Industrial Design, and that background never really left me. My daily stack is ZBrush, Maya, 3ds Max, Blender, Houdini, Substance 3D Painter, Unity, and Unreal Engine 5, and over the years, I started building my own tools whenever a workflow slowed me down.

That is how the NKZ family of Blender add-ons was born: RefDeck, NavGlyph, and more – recently NKZ Retopia, which [80 Level covered](https://80.lv/articles/get-a-20-discount-on-this-blender-add-on-for-drawing-retopology-right-on-the-sculpt) earlier this year. [NKZ Solidia](https://superhivemarket.com/products/solidia?ref=586) is the biggest project I have ever built, and today I'd like to show you how it works, why I made it, and where it is going.

## The Idea Behind NKZ Solidia

Blender is my home, and polygon modeling is great for blocking out shapes quickly. But hard-surface design asks for something else: an exact fillet, a clean boolean, a hole moved by exactly 3 mm. With polygons, that precision means managing edge loops and support loops, which takes time I'd rather spend on the design itself.

Industrial designers solve this with solid modeling: you work with exact surfaces, real edges and real volumes, and the mesh comes only at the end. My goal with Solidia was simple to envision and hard to build: bring that way of working inside Blender, without leaving the scene, the materials, the renderer, and the shortcuts you already know.

So Solidia is not a converter or a bridge to another program. Every object you make with it is an exact solid that lives in your Blender scene. You can edit it, measure it, fillet it, and turn it into a clean quad mesh whenever you need one for games, rendering, or 3D printing.

## Solidia Mode: a Workspace Inside Blender

The first thing I designed was not a tool but a place. With one click, Solidia Mode turns the viewport into a dedicated modeling workspace: its own toolbars, its own look, a clean grid and an always-on selection of faces, edges and vertices of the solids. I call it a habitat. Blender stays right there in the background, and you can step out at any moment, but while you model you are never fighting the interface:

- After every action you are back in selection, ready for the next one;
- Right-click confirms, like Enter, so your hand never leaves the mouse;
- Every tool opens a small options panel with live values, so you can drag, type a number, or switch mode while you see the result on the model;
- Each tool remembers the last value you confirmed, so repeating a 2-mm fillet across a model takes one click;
- Undo is instant, even on heavy parts.

## Sketching, Planes & Snapping

Every solid starts from a sketch. Solidia has lines, arcs, circles, rectangles, polygons, splines, and freehand curves, plus text that you can turn into geometry. In the straight orthographic views (Top, Front, Right), the sketch snaps to the grid; in a perspective view, the points are free, and holding Ctrl snaps them.

Construction planes let you draw anywhere: on a face, on an angle, or on a plane you place yourself. Closed curves automatically become regions, the flat areas you will later extrude. Precision comes from the snapping system and the dimensions:

- Snap to vertices, midpoints, centers, edges, faces, and grid steps, with a button to show every snap point at once;
- Dimensions and measurements sit on the model, and you can edit them directly: change 50 cm to 20, and the shape follows;
- Typed values keep the unit you are looking at, so typing 20 next to a value in centimeters means 20 cm.

## Solid Modeling Tools

This is the core of the add-on. All the tools work on exact solids and update live on the model while you drag:

- Extrude/Push-Pull: pull regions into solids or push faces in and out, along the normal, along each face's own normal (great on curved surfaces), along an axis, or with a draft angle;
- Fillet and Chamfer: constant or variable radius, chamfers with two distances or an angle;
- Booleans: union, cut and intersect, with a check that warns you and highlights the problem area in red instead of giving you a broken result;
- Shell, Thicken, and Draft to turn a block into a real part;
- Loft, Sweep, Revolve, and Pipe for organic and tubular shapes, on curves drawn on any plane.

The goal is that a non-specialist can model a believable product in minutes. I'm a character artist, not a mechanical engineer, so every tool had to pass my own test: does it do what I expect on the first try?

## Curves, Imprint & Direct Modeling

Curves are not just for sketches. You can offset them, fillet their corners, join several pieces into one curve and use them as rails for sweeps and arrays.

**Imprint Curve** is one of my favorite tools. It projects curves onto a solid, as if each curve were extruded straight through it, and every line where it cuts the solid becomes a real edge. Curves on different planes are projected at once, each along its own plane, so you can draw a few curves around a sphere and in one step split it into bands and panels. Those new faces can then be extruded, filleted, or cut like any other.

**Direct modeling** lets you change a part without rebuilding it:

- Move Feature picks a hole, a boss, or a pocket and slides it on the face. A hole dragged to the edge of a part gets cut open, and when dragged back in, it closes again, even after you chamfered its rim;
- Faces can be moved, offset, and pushed to change thickness without touching the rest.

### Arrays, Symmetry & Pivot

Products are full of repetition, so arrays had to be first-class. Linear, grid, and radial arrays all have interactive handles in the viewport, and a radial array can lock its copies to the main axes with one button. Mirror and symmetry work on the solid itself, so the result is one clean part, not two halves.

I also added a small strip of pivot and 3D cursor tools: put the origin at the bottom, the center, the selection, or the cursor, and keep the move, rotate, and scale gizmo active while you do it. It sounds like a detail, but in a modeling session you use these dozens of times.

## From CAD to Quads: Retopology

An exact solid is perfect for design, but games, animation, and many render pipelines need quads. This is where my retopology background came in: Solidia includes its own retopology engines that turn a finished solid into a clean, all-quad mesh.

- **Flux** is the main engine. It follows the edges and fillets of the solid, so the flow of the quads respects the design.
- **Adapt** is an experimental engine that adapts the density to the shape.

You also get guides imprinted on the part, rings around holes, and support loops, plus export for 3D printing and production. In practice, you design with exact solids and hand off a mesh that an artist would be happy to receive.

## Making It Feel Fast

The hardest part of the project was not adding tools; it was making them feel immediate. Exact geometry is heavy, and a tool that freezes for a second every time you move the mouse is not a tool you want to use. A few things made the biggest difference:

- Live results with smart pacing. While you drag, Solidia shows a fast preview; as soon as the mouse rests, it computes the exact solid and shows any error. Pushing a curved band of a sphere went from almost a second per update to about 50 ms.
- Direct face replacement. On curved faces, Push-Pull rebuilds only the faces that change instead of running a full boolean every time. It's exact, and it's around ten times faster.
- Errors you can read. When something can't be done, the faces involved turn red, and the panel tells you why in plain words, and Undo clears it at once.
- Undo that doesn't wait. Going back and forth in history on a dozen solids dropped from about a quarter of a second to a few milliseconds.

Alongside performance, I spent a lot of time on small frustrations: the value no longer changes when you move the mouse to the options panel, sketches don't jump onto odd planes in perspective, and units stay as the ones you see.

## Early Access & What's Next

NKZ Solidia launches in Early Access on [Superhive](https://superhivemarket.com/products/solidia?ref=586) today, December 4, with the full user manual. 80 Level readers can get a discount with an exclusive coupon code: **solidia80lv**. Early Access is open: the tools are ready for real work, and everyone who buys now gets every update up to 1.0 and beyond.

Prices go up when version 1.0 is released, so Early Access is the best moment to get in. The road to 1.0 is about depth and polish: more control in sketching and dimensions, more direct-modeling tools, better retopology on complex parts and a lot of small workflow details.

After 1.0, I want to add exploded views and assemblies for product presentations, and a sketch-style look that shows your models like an industrial design drawing. During Early Access, feedback shapes the roadmap. If you find a bug or have an idea, write to me directly: I read everything.

## Conclusion

Solidia took months of daily work, and the biggest lesson was that precision is only half of the job: a tool also has to feel fast and predictable to become part of an artist's daily work. My advice to anyone building tools is the same I give myself: use your tool on a real model every day and fix what annoys you before adding the next feature.

Thank you to everyone who tested the early builds, and thank you to 80 Level for having me again.

## [Eduardo Bartali](https://www.netkingz.com/), 3D Character & Technical Artist

[Article figures and demonstrations](https://80.lv/articles/making-solidia-a-solid-modeling-blender-add-on-for-hard-surface-design)

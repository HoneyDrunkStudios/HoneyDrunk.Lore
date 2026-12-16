---
source: "https://code.blender.org/2026/12/material-lighting-nodes-eevee/"
title: "Material Lighting Nodes: Taking Control of Light in EEVEE"
author: "Anastasia Rudina"
date_published: "2026-12-11"
date_clipped: "2026-12-16"
category: "Technical Art & Creator Tools"
source_type: "rss"
---

# Material Lighting Nodes: Taking Control of Light in EEVEE

The standardization of physically based rendering (PBR) brought big improvements across the whole CG landscape. It’s much easier to achieve photorealistic results, share assets between different renderers, and rely on common concepts and workflows that 3D artists everywhere understand.

However, the assumptions built into physically based workflows came at a cost for non-photorealistic rendering, causing regressions in NPR workflows. In our attempt to fix that we introduced **[the Material Lighting nodes project for EEVEE](https://projects.blender.org/blender/blender/issues/139341)**. A first class tool fully integrated with the rest of the engine that provides total artistic control over shading.

This feature has been a long time in the making and took a lot of design work. We wanted the nodes to be powerful and artist-friendly, building a lot on the base of community feedback. We also needed to ensure that Material Lighting Nodes nicely integrate with industry-standard render techniques and optimizations, that come with implicit PBR assumptions.

## How Material Lighting Nodes work

Internally, Material Lighting nodes work much like the built-in BSDF nodes: they iterate over the lights and compute each one’s contribution. The difference is that it’s up for an artist to decide what happens with each light and how it contributes to a material.

When compiling a material tree, every node between a Material Lighting node and a Light Accumulation node is moved inside a Light Iteration Zone (similar to a Repeat Zone, but for lights). This ensures that only the nodes that depend on per-light information are computed for each light. Everything else is only computed once.

![Figure](https://code.blender.org/wp-content/uploads/2026/12/01_mat_light_nodes-1024x650.png?x95207)

What you see in the Shader editor

![Figure](https://code.blender.org/wp-content/uploads/2026/12/02_mat_light_nodes-1024x282.png?x95207)

What the shader compiler sees (blue nodes are evaluated once for each light)

## Practical Example: Diffuse BSDF Recreation

Material Lighting nodes give you much more freedom to stylize your renders. But like any new tool they take some learning. To show how all the building blocks come together in a workflow, let’s see how to recreate a simple Diffuse BSDF node.

To start, add a Light Evaluation node. It has some similarities with a Diffuse BSDF node, but it doesn’t include shadows or the light color/intensity itself.

![Figure](https://code.blender.org/wp-content/uploads/2026/12/mr_elephant.jpg?x95207)

Blender Demo File · 69.2 MB · CC-BY-ND
Mr. Elephant by [Glenn Melenhorst](https://glennmelenhorst.com)

[Download File](https://mirror.blender.org/demo/eevee/mr_elephant/mr_elephant.blend)

![Figure](https://code.blender.org/wp-content/uploads/2026/12/03_mat_light_nodes-1024x576.png?x95207)

You’ll notice a hard edge where the light’s contribution ends. This is because EEVEE, like nearly every real-time renderer, tweaks the light falloff for performance reasons. You can match the built-in BSDFs by multiplying the Light Evaluation Factor with the Mask value (which also includes the cone mask for spot lights).

![Figure](https://code.blender.org/wp-content/uploads/2026/12/04_mat_light_nodes-1024x576.png?x95207)

That looks closer to what you may expect, but the light color is still missing.

![Figure](https://code.blender.org/wp-content/uploads/2026/12/05_mat_light_nodes-1024x576.png?x95207)

**Light Info → Color** is the light’s Color property exactly as set in the UI. **Light Info → Power**, however, is not the Power value from the UI: it already accounts for the light’s size and other factors. Think of it as the multiplier that makes your light match the built-in BSDFs.

At this point, we just need to add shadows so that our node setup fully replicates Diffuse BSDF node:

**Material Lighting Nodes**

![Figure](https://code.blender.org/wp-content/uploads/2026/12/06_mat_light_nodes-1024x576.png?x95207)

**Diffuse BSDF**

![Figure](https://code.blender.org/wp-content/uploads/2026/12/07_mat_light_nodes-1024x576.png?x95207)

That may seem like a lot of work just to rebuild a node that already exists. But this setup gives you direct access to every component of the final result, so you can stylize each one on its own.

![Figure](https://code.blender.org/wp-content/uploads/2026/12/08_mat_light_nodes-1024x576.png?x95207)

While **Shader to RGB** only gives you the combined result of all lights, Material Lighting nodes let you stylize each light individually. You can apply ramps and offsets before the light color is added, stylize shadows separately, apply custom distance attenuation … whatever fits the art style you have in mind.

## What’s next

While the core feature is now complete, there are still areas we’d like to improve and new directions to explore. The next step is bringing the same level of stylization control to indirect lighting.

We also know how important control over self-shadowing, and shadow quality in general, can be for NPR workflows. To address this, we’re working on bringing hardware raytracing support to EEVEE.

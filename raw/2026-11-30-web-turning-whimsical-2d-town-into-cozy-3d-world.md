---
source: "https://80.lv/articles/turning-whimsical-2d-town-into-cozy-3d-world"
title: "Turning Whimsical 2D Town Into Cozy 3D World"
author: "Pedro Henrique Placido Silva; interview by Kseniya Serebrennikova"
date_published: "2026-11-26"
date_clipped: "2026-11-30"
category: "Technical Art & Creator Tools"
source_type: "web"
---

# Turning Whimsical 2D Town Into Cozy 3D World

Source: https://80.lv/articles/turning-whimsical-2d-town-into-cozy-3d-world

[Pedro Henrique Placido Silva](https://80.lv/author/pedro-henrique-placido-silva)

3D Artist

Interviewed by

[Kseniya Serebrennikova](https://80.lv/author/kseniya-serebrennikova)

26 November 2026

Pedro Henrique Placido Silva told us how he brought a charming fantasy town from a 2D illustration to a 3D scene, covering the full workflow from modeling and texturing to vegetation and final rendering.

### Introduction

My name is Pedro, and I'm a Brazil-based 3D Artist with 10 years of experience in 3D animation. I'm a generalist focused on environments. Most of my work is for advertising, but I've also collaborated on films and series as a modeler, surfacing artist, and lighting artist.

As a generalist, I'm most interested in creating original concept art for my 3D portfolio pieces. I'm inspired by 3D artists such as Victor Hugo, Rafael Chies, Letícia Guillet, and Julen Urrutia. I've always loved drawing, and in my personal projects, I strive to develop my own identity. I also teach a Substance 3D Painter course, for which I created an original project from scratch. Outside of art, I'm passionate about aviation.

### The Cozy Town Project

In Cozy Town, I sought to create a scene that would challenge me to get as close to the concept as possible, with a variety of materials and an interesting composition.

The concept art by [Kemineko](https://x.com/kemineko) has all of that, plus it's a beautiful, very creative, and playful illustrated universe.

### Getting Started

To begin modeling from an illustration that doesn't have well-defined perspective lines, it's necessary to assume some proportions that are freer from human-sized logic. When blocking the scene, I noticed that to work at the camera angle, I would have to "cheat" on the sizes of objects and distances. I like to start with simple shapes for all objects and evolve the scene as a whole, without worrying about detailing an object before anything else.

I like to take a render at each step to record the path and, at the end of the project, have this "speedpaint". I decide on the lighting at the beginning and refine it as I go along. When textures and shaders are added, the lighting must be readjusted. For the tower roof, I made a geometry node and then deformed it for more organic results. For the house bricks, I used Houdini to separate the faces, extrude them, and apply bevels – nothing that isn't impossible in Blender.

### Retopology

For UV, I used UVPackmaster, which is excellent for organizing everything into UDIMs, it's my favorite workflow for texturing multiple objects at once. With UVPackmaster, you can create groups for each object and automatically lay out each tile for each group.

### Texturing

All the materials are based on realistic materials. Adobe Stock was used extensively, and I adjusted the values. For the lantern, I wanted something reminiscent of Persian lanterns. I used a tile with randomness in size and brightness, and applied a color gradient.

The textures for the walls and floor include a selection of smooth and porous stones. I manually selected each stone by material, randomized the result to achieve a pleasing pattern, and applied a curvature mask to a color correction layer so the edges would have a lighter tone. The light color creates a play of light in the scene, which enriches the image. I used ZBrush to slightly round off the corners of the staircase.

### Composition

The plants were modeled in SpeedTree, I created some variations for the shrubs and hanging plants. The textures for the vegetation are atlases that I made in ZBrush and textured in Substance 3D Painter.

The flowers are models generated in SpeedTree and applied as meshes in "Split - Any" mode. I believe this is a more practical way to work. In future projects, I plan to better understand how to generate 100% procedural flowers. The scene was modeled for a camera angle that was decided at the beginning of the process; the objects were detailed according to the level of detail required. I separated the assets only when it came time to texture them, and I created groups using UDIM to speed up the process of applying materials. When applying materials, I always recommend using the Node Wrangler add-on – it's very handy for making life easier when working with Blender.

### Lighting & Rendering

The scene's lighting is based on a sky light to fill, with a saturated blue tone. I like to leave the sunlight with saturated shadows at the edges, so I duplicate the sunlight, make it warmer and redder, and increase the radius of the light, creating a more stylized effect. I directed some spotlights to areas with shadows that were too dark, improving the readability of objects like the tower. More stylized lights, like the green lamp, were a mix of point light and spot light.

The scene's volumetry is a general box for the scene as a whole, and at the bottom, I added a smaller box to create a fog of no more than one meter in height. The god rays are area lights with noise textures at the intensity.

For the render setup, I separated the general scene from the fog, and in Blender itself I did a basic color correction composition, added some bloom, and a sharpening filter.

### Conclusion

The biggest challenge was starting the project, because after starting the blocking phase, the path to modeling, UVing, and rendering is relatively easy. I ended up stopping a few times due to work and personal life; the texturing part took a while to start and is the most fun, in my opinion.

I like to tell people who are starting out in 3D to always try to have fun and trust the process, ask for the opinion of colleagues and friends who are partners, breathe during breaks to rest your eyes, and always remember to save the files.

### [Pedro Henrique Placido Silva](https://www.artstation.com/pedrohpsilva), 3D Artist

#### Interview conducted by [Kseniya Serebrennikova](https://www.linkedin.com/in/kseniiaserebrennikova/)

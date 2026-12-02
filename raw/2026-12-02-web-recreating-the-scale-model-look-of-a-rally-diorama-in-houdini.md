---
source: "https://80.lv/articles/recreating-the-scale-model-look-of-a-rally-diorama-in-houdini"
title: "Recreating the Scale Model Look of a Rally Diorama in Houdini"
author: "Will Hoskin"
date_published: "2026-11-26"
date_clipped: "2026-12-02"
category: "Technical Art & Creator Tools"
source_type: "web"
additional_categories: ["Game Development / Unity"]
---

# Recreating the Scale Model Look of a Rally Diorama in Houdini

> Capture note: Readable article text fetched directly over HTTPS. Navigation, comments, images and embedded media omitted; figure-only details remain at the original source. Claims and benchmarks are the source authors' reports.

[Will Hoskin](https://80.lv/author/will-hoskin)

3D Generalist

26 November 2026

[#Environment Art](https://80.lv/articles/environment-art)[#Interviews](https://80.lv/articles/interview)[#Props](https://80.lv/articles/props)[#3D Art](https://80.lv/articles/3d-art)[#Houdini](https://80.lv/articles/houdini)[#Substance 3D Painter](https://80.lv/articles/substance-painter)

Will Hoskin talked to us about recreating the look of a handmade rally diorama in 3D, using Houdini's procedural tools to craft cotton dust, wire trees, and plastic figures.

### Introduction

My name is Will Hoskin, and I'm a 3D Generalist at Frame 48. This project is an homage to handmade scale model rally dioramas. My goal was to leverage Houdini's procedural toolset to recreate the scale model look entirely in CG. I'm a huge fan of scale models, and I wanted to faithfully recreate the feeling and scale of a diorama.

I assembled the overall asset in Solaris, Houdini's native USD assembly and rendering tool. I approached the car, boat, trees, and figures as separate standalone assets that I later assembled into the complete scene.

All modeling was done in Houdini, with some texture painting in Substance 3D Painter for the terrain and the rally car. For the terrain, I used Samuel Krugg's [amazing KTT toolkit](https://samk9632.gumroad.com/l/KTTforHoudini) to create the hillside and the road.

For the car dust and boat spray, which imitate the cotton balls used in real dioramas, I started with basic shapes and used Houdini's groom toolset to create the hair splines. I then sculpted the base mesh into a more custom shape and used the sculpted version to deform the hair. The nice thing about the sculpting workflow is that it helped the cotton balls feel "pulled" apart by hand, which is an effect that I like.

For the trees, I used SideFX Labs' Tree tools. Instead of traditional leaves, I scattered patches of tangled plastic wire. I did the grass entirely in Houdini's groom toolset by painting onto the base terrain, generating hairs, and adding some randomization on top.

For the figures, I used Mixamo for the models and poses, then created an HDA that converts the character to a VDB, smooths out the shapes, and adds custom colors for the shirts, pants, shoes, etc.

My process for the car was similar to the figures. I took a base model of a rally car, then smoothed it out and merged certain pieces to mimic molded plastic. I used Substance 3D Painter to add the decals and plastic details. For shading, I used subsurface scattering in Karma to get the plastic feel, and added some light grunge in the roughness and bump map for detail.

### What kind of scale model was it inspired by exactly?

1:64 and 1:32 scale rally dioramas! There are a lot of great creators making scale model rally dioramas as a love letter to the action and intensity of rally racing. Two makers on Reddit stood out to me the most in my research. Here are their pages: [MiauMiau\_Chapitre](https://www.reddit.com/user/MiauMiau_Chapitre/submitted/) and [MrNugent](https://www.reddit.com/user/MrNugent/submitted/).

### Why was Houdini chosen for this project?

One reason I used Houdini is that I could build systems and tools for each asset, then use art-directable parameters to create different shapes and ideas. Since I used Solaris for layout, I used those parameters to create variants in USD, so I could have one HIP file per asset type.

### What was the modeling workflow in Houdini like?

My approach to modeling in Houdini is generally to start very loose and playful, keeping polycounts and processing times fast so that I can iterate. I find that if I try to match a reference 1:1 too early on, I get too distracted by adding details, rather than keeping it a flexible tool. I try to use splines/curves as much as possible, because they are more lightweight and can always be turned into geometry later.

Once I have a shape and procedural system that I like, I can increase the polycount and use Houdini's tools for adding procedural noise, adding variation, and scattering details. I also leaned heavily on Houdini's auto UV projection tools to speed up the UV process and allow me to go back and modify the models at any time without worrying.

### Could you tell us more about the texturing process?

The majority of the texturing was done procedurally using grunge maps and procedural noise. For assets such as the figurines with multiple colors, I used the Color/Cd attribute in Houdini to drive the subsurface color in my shader. Using attributes can be limiting for detailed, realistic texturing, but since I was trying to imitate something small, a little blurriness was fine. For the main car asset, I brought it into Substance 3D Painter to add decals and extra details.

In Substance 3D Painter, I used Warp Projection and 3D Curves to add the decals. Since the curves in Substance 3D project in 3D space, I was able to modify the model and the UVs freely without having to repaint anything. Finally, one of my favorite ways to add a blurry look in Substance 3D is to use the Blur Slope tool with high-frequency noise, which breaks up sharp lines without globally blurring the texture.

### How much time did it take you to finish the project?

Around two and a half weeks, while also working on other commercial projects.

### What were the main challenges you faced?

It took a lot of iteration to get the cotton-ball smoke to look the way I wanted. I tried a lot of different methods that weren't working, and ended up using a combination of three different methods stacked on top of each other.

### What did you enjoy working on the most?

I really enjoyed poking around the scene with a camera and finding interesting compositions. Usually in 3D we design the environment to work in service of the shot, so it was a nice change of pace to make the environment/asset first, and then approach it more like a photographer, looking for little interesting things to capture.

### Can you recommend any useful tutorials?

Everything from Konstantin Magnus is fantastic. His website, Procegen, is a hidden gem for learning Houdini; it's super well-structured and includes the scene files. Here are his [projects](https://procegen.konstantinmagnus.de/) and [YouTube](https://www.youtube.com/@KonstantinMagnus/videos).

### [Will Hoskin](https://willhoskin.artstation.com/), 3D Generalist

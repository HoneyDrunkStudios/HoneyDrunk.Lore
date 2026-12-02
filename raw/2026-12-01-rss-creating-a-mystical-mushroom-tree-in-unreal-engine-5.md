---
source: "https://80.lv/articles/creating-a-mystical-mushroom-tree-in-unreal-engine-5/"
title: "Creating a Mystical Mushroom Tree in Unreal Engine 5"
author: "Ilya Stogov"
date_published: "2026-12-01"
date_clipped: "2026-12-01"
category: "Technical Art & Creator Tools"
source_type: "rss"
---

# Creating a Mystical Mushroom Tree in Unreal Engine 5

> Capture note: Readable written article extracted from direct HTTPS; navigation, comments, images and embedded media omitted. Figure-only details remain at the original URL.

[Ilya Stogov](https://80.lv/author/ilyashk-workspace-826d9b62)

3D Environment Artist

Interviewed by

[Gloria Levine](https://80.lv/author/gloria-levine)

01 December 2026

Ilya Stogov explained his workflow for developing Inlightan, a unique-looking magical mushroom tree with an interesting organic look. By combining the big-medium-small rule, intricate necrotic patterns, and custom shaders, he was able to balance its whimsical design with eerie details.

## Introduction

Hey! My name is Ilya. I am a self-taught 3D environment artist, and I work in the video game industry. My journey started when I was 15 and first discovered motion design in Adobe After Effects. I quickly got into it but soon realized that 3D art was much more entertaining, and that was when I first opened Blender. I haven't taken any courses or mentorships, and my skills come from YouTube and online resources (80 Level played a huge role in my growth as well).

My passion for environment art in games comes from an amazing game called Horizon: Zero Dawn. The art of this astonishing world still inspires me to move forward and improve my skills.

I landed my first environment art role in 2023 when I joined a non-commercial team of university students to create a movement slasher game called [FairyPunk](https://store.steampowered.com/app/3722350/FAIRYPUNK/). I spent a year working on the project, but unfortunately, it never came out.

After that, I worked commercially as a level artist at [Next Genium](https://next-genium.com/), an indie Russian developer, for another year. I worked on several projects in different art styles, which taught me a lot about the diversity of game art.

Then I spent some time doing freelance work in architectural visualization at Nomix Studio, as well as helping develop the prototype for [SCOS: 13.86](https://store.steampowered.com/app/4940930/SKOS_1386/). I am currently a freelance artist, and I always try to improve my portfolio. I am really glad to share my latest piece, called Inlightan.

## The Inlightan Project

The idea for this project came from an amazing [concept art piece created by Marta Polak](https://www.artstation.com/artwork/AZk4Wz). The mushroom tree, which grows in corroded land as a glimmer of hope, reminded me of the Yggdrasil tree from God of War, a bridge between worlds. I decided that creating Inlightan in 3D would be great sculpting and texturing practice, so I messaged Marta and asked whether I could recreate her work in Unreal Engine. If you want to create something based on a concept, don't hesitate to contact the artists – they are often open to such collaborations.

I started by collecting references, which is often the most crucial part of production. I relied heavily on Marta's project, but I didn't want to recreate it exactly. Instead, I interpreted it in my own way.

## Preproduction & References

While collecting references, I always needed to keep in mind what exactly Inlightan is. It grows in Mistfield, a land without any light. The giant mushroom emerges from the ground, which has been spoiled by necrosis, and, after mutating, grows these glowing flowers, which are the light sources themselves. I studied what necrosis is in real life to better understand its shape, which heavily influenced the sculpting and texturing process.

After collecting my references, I started breaking Marta's concept down into sections. Turning a 2D concept into a 3D game model is often challenging because you don't know where to start or which parts the future model will consist of. That's where overpainting comes in – it really helped me figure out how to build this project. After that, I wrote down some methods I thought I would use for each part of the tree. Some of them changed during production, but at the start, it's useful not only to break the project down into parts but also to think about exactly how you would approach each one.

## Blockout & Sculpting

After finishing preproduction, I started with simple subdivision modeling to create the basic shape. My main challenge here was maintaining the silhouette. This is also a very important part of creating a 3D model: without a good, polished blockout, it's very hard to predict the final result. At this stage, I knew that perspective in 3D space works a bit differently compared to concept art, which is why the shape varies in some parts of the tree.

After that, I started sculpting the trunk, which was one of the most difficult parts of the project. I tried to follow the big-medium-small rule: the tree itself, as well as each individual part, needs to have big, readable shapes that act as areas of rest and define the structure, as well as medium and small details. This helps establish the shape and make the object look as clean and readable as possible.

As you can see, the sculpt differs from the blockout in a couple of ways. I used the ZSphere tool to add more curved vines and create a more interesting silhouette. I then merged them with the original shape using DynaMesh and sculpted the transitions to make the shape look solid.

## UVs & Topology

For such organic shapes, I simply used the Decimate tool in ZBrush because it creates reasonably optimized geometry, and retopologizing such an asset would take way too much time. I struggled with the UVs for the trunk quite a lot and ended up using a Blender add-on called UVPackmaster, which created fairly accurate UVs. They could always be better, but as long as they give you the desired result, that's fine. As I learned from my job experience, even in real production, you often use tools that aren't the best but are fast, which is often very important.

Every part of the tree was created for Nanite in Unreal Engine 5, and the total polycount is about 120K tris. Such dense topology allowed for better shape readability, as I didn't need to reduce the geometry for optimization. Keeping the object's scale in mind, I knew I needed to keep a lot of polygons for the model to read well from a very short distance, as the character can get really close to the trunk.

## Texturing

After the trunk was done, I started thinking about texturing. I really wanted to replicate this necrotic pattern, which I knew would rely on textures.

I sculpted a tileable prototype in ZBrush and then finalized it in Substance 3D Painter. I decided that this would be more effective than using traditional Substance 3D Designer, as I already knew how to sculpt the tiny details that make up the desired shape. One of the challenges here was maintaining the original shape and avoiding adding too much noise; otherwise, the silhouette would be lost. I also modified this texture a little and used it for the ground, as Inlightan grows from it. The same approach was used to create two additional trunks.

After finishing the most difficult part, I moved on to creating the leaves. The process was similar but much simpler, as their shape wasn't nearly as complicated. I sculpted the base using the blockout parts, decimated it, made the UVs by hand, and then started experimenting with texturing. The same goes for the fruits that grow on the tree.

I spent a lot of time on this because it was very difficult to achieve the result and feel I had in mind. Here's a breakdown of the layers, some of which are based on generators and masks, while others are hand-painted. I didn't use any premade tileable textures except for the one I made for the trunk. As you can see, I painted the bottom of the leaves with the trunk texture so that they blend almost seamlessly. Everything was textured in Substance 3D Painter.

## Shaders & Scene Assembly

The shader is pretty simple: just opaque, with no texture blending, for the trunk, and subsurface scattering for the leaves. I used some vertex painting with color variation to break up the repetition of the leaves, as there are only three meshes that were reused across the scene.

Water is just a plane with a simple shader featuring depth fade along the edges and reflections. I also painted a simple grass atlas to make the ground look more interesting by adding some foliage.

When working on the leaf shader, my main challenge was creating a believable subsurface map that would help establish this magical, glowing look. In the concept art, Inlightan is the light source itself. But once we get into 3D space, rendering works differently, which is something that needs to be kept in mind when working from a concept.

## Lighting

For the lighting, I decided to use a three-point setup borrowed from cinematography. Of course, this can only be used for cinematics or renders, not for real-time games, but my goal here was to achieve a good presentation rather than create a game-ready scene. As you can see, my tree relies heavily on rim light and only a little on fill and key lights. I adjusted the setup slightly in terms of the intensity of individual light sources to achieve the feel I needed. There's no directional light in the scene – only a sky light and a very simple skybox that I modified to suit my needs.

The fog was crucial in achieving the mystical feel of the environment. I always use the Easy Fog blueprint system created by William Faucher, as well as Easy Atmos, which I used for the tiny sparks around the tree. In the end, I tweaked some color correction settings in the Post Process Volume to achieve the right mood. Lighting is key to achieving the final look of an asset – as has been said many times before, it can either make or break a scene. It's always useful to study lighting examples from movies. I got the inspiration for this foggy mood from the amazing work by [Sviatoslav Zavershinski](https://www.artstation.com/cyberslavik), called [Dark Ruins – Relight](https://www.artstation.com/artwork/K3KX99).

## Conclusion

Inlightan was a great project for putting my sculpting and texturing skills to the test. As you can see, it went through a lot of iterations, and the silhouette is probably the only thing that stayed the same throughout the process.

It's always useful to try something new, whether it's a new type of asset or a different approach to CG. In the era of AI, I believe artistic uniqueness is what will be valued the most, which is why we, as artists, need to keep creating new things. I wish everyone trying to break into this industry the best of luck – it's tough at times, but you'll make it for sure!

1 of 4

## [Ilya Stogov](https://www.artstation.com/ilya_stogov3d), 3D Environment Artist

### Interview conducted by [Gloria Levine](https://www.linkedin.com/in/gloria-levine-3b0ab320b/)

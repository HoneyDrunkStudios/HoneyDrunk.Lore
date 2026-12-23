---
source: "https://80.lv/articles/creating-stylized-3d-fan-art-of-mystique-in-blender"
title: "Creating Stylized 3D Fan Art Of Mystique In Blender"
author: "Paulina Perez"
date_published: "2026-12-23"
date_clipped: "2026-12-23"
category: "Technical Art & Creator Tools"
source_type: "rss"
interviewer: "Amber Rutherford"
---

# Creating Stylized 3D Fan Art Of Mystique In Blender

Paulina Perez shared how she brought Marvel's comic-book version of Mystique into 3D with her own touch, walking through the entire process and demonstrating her procedural outline system in Blender.

## Introduction

I was just a girl who liked to play games more than anything else; it almost felt like my career choice was set in stone from the very beginning. I knew that I wanted to work in games, but I didn't even know how games were made at that time. I joined a local college with the only program that seemed relevant in my country at that time, a bachelor's degree with a very long name. There I discovered the wonders of Blender (which I hated at first), and as my studies progressed, I fell in love with bringing characters to life in 3D even though I was very bad at it.

After graduation, I worked for 3 years for mobile game companies, but when I was suddenly laid off, I decided to take the blow as an opportunity to improve in my craft and finally land my dream job. As a result, I joined Think Tank Training Center in 2024, and my mentorship project landed me a job at DARDO Studios working on Invincible VS. Dreams do come true, I said to myself back then. The techniques I used on this project are heavily influenced by everything I learned between April 2025 and June 2026 working on that amazing project and by all the personal projects I did on the side this past year.

## The Mystique Project

I'm very picky when it comes to choosing a concept. Following Hideo Kojima's advice, I make sure to like the project so much that I enjoy working on it for a long time. It's very important to me to keep unfinished projects to a minimum, as my goal is to always have a fresh portfolio that showcases my current skills with characters I can't get enough of. Lorenzo Tammetta's Mystique design from Realmguard really stood out to me because it ticked all the boxes. It has a strong silhouette, technical puzzles to solve, and unresolved parts that sparked my creative freedom to create my own version.

## Modeling

After selecting the main references, I started the standard sculpting workflow in ZBrush from a base mesh, which let me get the proper size and topology right away. I prioritized clean shapes and a readable silhouette. I made a custom insert mesh brush to instantiate skulls along a curve and then changed their scale and proportions slightly to match the concept. My initial idea for the skirt was to simulate it in Marvelous Designer, but after numerous attempts without good results, I decided to leave it as clean as possible in case I decided to add physics later.

After finishing the retopology, I worked on the UVs. I had some ideas in mind that didn't work as intended. That's why, of all the aspects of the model, this is the one I'm least proud of, despite being fully functional. The optimization could be improved, and according to best practices, all the islands should look in the same direction. One of those brilliant ideas I had was to make all the skulls with overlapping UVs and then move some of them in the UV space to have less repetition in the texture. But after going through the texturing phase, I decided to leave them with the original overlapping UVs; this left a giant empty space on my texture that you should avoid at all costs.

One perk of personal projects is that you can experiment, make mistakes, and sometimes making them is for the best. For example, with the hair, as I mentioned before, adding the hair cards was an afterthought; this is why, on the UVs, I had to fit these additional islands facing perpendicularly to the other ones; this is something you shouldn't do if you are planning to work with an anisotropic material, but for this project I didn't have any issues because I was using a very simple PBR material.

## Texturing

I was both dreading and excited about starting the texturing phase; one of the challenges of this project was developing the final look, since the concept only had plain colors, making it a challenge to translate it to 3D. To solve this conundrum, I started looking for games that succeeded in this before I did. Valorant, Overwatch, Fortnite, and more. What aspects did I want to replicate, and which did I want to change for this project, and how? This is how I ended up going for soft gradients and hand-painted outlines.

The procedural outline system, in my opinion, is what makes this project stand out from my previous ones. I've been using outlines in my projects for a while now, and I strongly disliked how destructive the process of making them was and how imperfect the results were. The traditional process involved duplicating the mesh, inverting the normals, and inflating the mesh. This works, but it causes visible clipping, and changing the thickness in certain areas is a tedious process; sometimes you mess up the mesh so badly that you need to go over the whole process again.

In my time at DARDO Studios, I learned about a similar procedural system in Maya; my idea was to replicate the result in Blender using Geometry Nodes. For this system to work, we need to paint a linear texture that drives how thick or thin the outline is along the model for each UV map in Substance 3D Painter. Now you can set up your Geometry Nodes graph. Add your map as an image texture, providing the correct UV map, and connect a Multiply node to control the overall thickness of the outline following the values of your image. Connect a Scale node to make the outline mesh scale along the normals using dynamic thickness, duplicate your original mesh and connect the previous Scale node to it (we are offsetting the duplicated mesh position here), add a Flip Faces node. Set the material for the outline and finally join both meshes.

Lately I've been delving into the more technical aspects of 3D art, learning on my own, and somehow, I think it's my duty to share my findings with the world, no matter how simple they may look. I'm sure they can help someone encountering the same kind of problem; I welcome you to use this setup on your projects.

## Lighting & Rendering

I used a very simple setup in Marmoset Toolbag for this project. I used low-contrast lighting to make the outlines stand out, and I intentionally avoided realistic dramatic shadows to create a comic-like look. 4 light sources were used in total: 1 HDRI (sky) with very low intensity, 1 spot key light with a slightly cool hue, and 2 blue rim lights to accentuate the silhouette.

I posed the character using Blender's Rigify and shape keys for the facial expression and to correct clipping artifacts. The real challenge of this stage was the skirt. I had the idea in the back of my mind to use physics for a realistic look. The problem with this approach was the collisions. If no collisions were used, the skirt just passed through the legs in an unnatural way, and if they were used because of my outline mesh, everything started colliding with itself in a weird way. My inelegant solution was to duplicate the skirt mesh, create a very subtle base using wind, and manually adjust the pose with proportional editing and smooth the mesh as much as I could.

With my character posed and rendered, I jumped into Photoshop. I created an interesting shape to add to the background, grounded the character with a small shadow, added a brightness/contrast filter, and added a very subtle, simple noise layer.

## Conclusion

I spent around 145 hours in the span of 3 months on this project. By far, the part I enjoyed the most was creating the outline system because I felt very accomplished figuring it out on my own! I think I thoroughly explained all the mistakes I made and how much I suffered completing this project. The knowledge I take from all of this is to pay attention to your gut when it comes to trying new approaches or improving something that once seemed "perfect"; odds are that the project is going to look even better, and in the worst-case scenario, you learned something by trying it out.

## [Paulina Perez](https://www.artstation.com/paulina_perez), 3D Artist

### Interview conducted by [Amber Rutherford](https://www.linkedin.com/in/allowedcolors/ "https://www.linkedin.com/in/allowedcolors/")

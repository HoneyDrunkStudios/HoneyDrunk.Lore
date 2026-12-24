---
source: "https://80.lv/articles/shaping-a-peaceful-arcane-style-scene-with-witches-in-a-water-lily-pond"
title: "Shaping a Peaceful, Arcane-Style Scene with Witches in a Water Lily Pond"
author: "Léa Béraud, interviewed by Amber Rutherford"
date_published: "2026-12-24"
date_clipped: "2026-12-24"
category: "Technical Art & Creator Tools"
source_type: "rss"
---

# Shaping a Peaceful, Arcane-Style Scene with Witches in a Water Lily Pond

Léa Béraud explains how Arcane's visual style inspired the scene with witches surrounded by water lilies, reveals how she broke the rules of water physics and human anatomy to stay true to the concept, and shares how she split the texturing process into two phases.

## Introduction

Hello everyone! My name is Léa Béraud, and I am a 3D Artist specializing in surfacing, with a strong interest in lookdev. I graduated from École des Nouvelles Images in France. During my studies, I had the opportunity to co-direct my graduation short film, Marseille, which was longlisted for the BAFTAs and selected at SIGGRAPH Asia, as well as around thirty other animation festivals.

After graduating, I spent a year working at the Jungler studio in Paris, where I am currently based, first as a Lighting and Compositing intern, and later as a Surfacing Artist on an upcoming animated feature film.

I have always loved creating images. My background is originally in graphic design, where I learned the principles of composition and how to convey ideas with simplicity and restraint. However, I have always been deeply fascinated by animated cinema, which is what motivated me to specialize in this field for the rest of my journey.

I love painting and sculpting, and I enjoy the entire creative process of translating a 2D concept into 3D. That is why lookdev appeals to me so much; I love exploring and pushing a software's capabilities to achieve awe-inspiring results that spark the imagination, tell a story, and bring an art direction to life.

![](https://cdn.80.lv/api/upload/content/f5/6b2becac230be.jpeg)

## The Water Lilies

After my last surfacing experience, I realized how much I enjoyed working on environments and hand-painted textures, and that I needed to improve my skills in both areas. While browsing ArtStation, I stumbled upon this concept by Richard Lay.

I immediately fell in love with it. Even though it still leaned a bit more toward character work than environment art, I just had to give it a shot. The concept art felt so soft, yet it carried an indescribable, subtle darkness. Richard Lay's colors, lighting, composition, and brushwork completely won me over.

![](https://cdn.80.lv/api/upload/content/13/6b2be44a1b3af.jpeg)

### Richard Lay

So, I started by analyzing the artist's painting technique to understand how he structures his brushstrokes. I also surrounded myself with painting references that I really love and that aligned with the skills I wanted to improve. That led me to look to the work of the matte painters and character artists at Fortiche on Arcane for inspiration.

![](https://cdn.80.lv/api/upload/content/29/6b2becbdeb347.jpeg)

![](https://cdn.80.lv/api/upload/content/47/6b2becc5e57eb.jpeg)

![](https://cdn.80.lv/api/upload/content/22/6b2bed06dd169.jpeg)

## Modeling

For the modeling stage, I started by quickly blocking out all the elements in Blender, matching the original concept's composition as closely as possible using Blender's Background Image feature.

![](https://cdn.80.lv/api/upload/content/58/6b2bed10b9f26.gif)

Working on the water lilies was quite time-consuming. I knew I would scatter a lot of them later on, but I wanted to make sure the "hero" ones were faithfully recreated in 3D. Every time I modeled one, I duplicated it and tweaked it slightly to match the concept. I ended up making 143 of them this way.

As for the characters, I was able to reuse some old rigged base meshes I already had. I posed them and then sculpted them more cleanly so their proportions matched the original concept. This is where translating 2D into 3D gets really interesting: many elements weren't realistically feasible without breaking the anatomical consistency of my models, yet I still wanted to stay true to the concept.

I had to make creative choices and compromise on the poses, and I even had to sculpt the water in a way that wouldn't exist in real life, simply because it did more justice to the artwork.

![](https://cdn.80.lv/api/upload/content/a5/6b2bed6a723b7.jpeg)

![](https://cdn.80.lv/api/upload/content/0c/6b2bed7161417.jpeg)

![](https://cdn.80.lv/api/upload/content/67/6b2bed7a1e027.jpeg)

Out of habit and for practicality, I decided to do the final sculpting passes in ZBrush to refine the proportions, cleanly sculpt the faces and water, and fix some awkward deformations caused by the old rig. I also did a quick pass in ZBrush on the water lilies, which had remained a bit too flat after the initial modeling stage.

Finally, I extruded parts of the characters' bodies to model their accessories, dresses, and other details, and used Blender's Cloth modifier to create a subtle drape for the train of the dress visible beneath the water.

![](https://cdn.80.lv/api/upload/content/7e/6b2bedcb91923.jpeg)

![](https://cdn.80.lv/api/upload/content/a8/6b2bedb86070f.jpeg)

![](https://cdn.80.lv/api/upload/content/7e/6b2bedbdb95ba.jpeg)

![](https://cdn.80.lv/api/upload/content/71/6b2bedc4723d3.jpeg)

The final major challenge was the hair. Being a huge fan of guide-based grooming, I had never sculpted hair before and wasn't sure how to approach it in Blender. I decided to go with curves using a custom bevel profile. Since I wanted the hair to follow the characters' scalps and then rest on the water's surface, the curves needed to snap to those assets.

I used Blender’s Draw curve to draw the curves directly onto the target geometry, and then shaped them using the bevel option. I really loved using this draw option to achieve a truly flowy, organic look, since I wanted to avoid a stiff appearance at all costs because in the concept the hair plays a huge role in creating that floating sensation and sense of symbiosis.

![](https://cdn.80.lv/api/upload/content/86/6b2bee367578d.jpeg)

## UV & Surfacing

UV unwrapping was pretty basic across the entire project, except for the hair, where each strand absolutely had to be unwrapped lengthwise along a straight line following the geometry. Every strand needed to be straight in my UV islands because I planned to use anisotropic noise later on to create a hair-strand effect.

![](https://cdn.80.lv/api/upload/content/2b/6b2beeede7569.jpeg)

Contrary to what one might expect for a project like this, the UVs weren't done via camera projection, but rather following standard production-ready asset workflows. I wanted the freedom to do close-ups later and even change camera angles for future renders.

With the UVs and modeling done, I moved on to my favorite part: texturing. To prepare for this stage, I first focused on practicing my brushwork like a concept artist. I watched quite a few tutorials on brushwork and general painting techniques, though I will touch on that later.

I started by setting up two separate Substance 3D Painter scenes, one for the characters and one for the water lilies, as I knew I would be stacking a lot of layers and didn't want the software to lag. Since these assets don't cast ambient occlusion or affect each other during baking, splitting them caused no issues at all.

After carefully analyzing my references, I decided to approach texturing in two distinct phases: an initial pass of base colorization and artificial lighting, followed by a hand-painted "repaint" pass. Almost all of my texturing was done while viewing only the Base Color channel.

I always start by blocking in my undertones and base colors, then refine the shading using various generators, primarily World Space Normal and Light generators on this project. This gave me a solid foundation with enough color and lighting information to transition into the repaint stage.

![](https://cdn.80.lv/api/upload/content/ce/6b2bef80635e3.gif)

For the repaint phase, I used the Very Normal Paint Smart Material, which gives me a quick setup to modify normal information directly in Substance 3D Painter. Using a paint layer that affects both the Base Color and Normal channels simultaneously, I use the color picker tool to sample the existing colors directly from the model as I paint.

![](https://cdn.80.lv/api/upload/content/d1/6b2bf00d7055e.gif)

I love this workflow because once you've built a strong foundation using a fairly traditional texturing pipeline, the painting part becomes seamless. You don't have to overthink colors or lighting; you can just focus entirely on brush selection and brushwork.

![](https://cdn.80.lv/api/upload/content/ca/6b2bf029934b3.gif)

Finally, it's essential to go back in and add fine details, working on certain areas of the Base Color or Normal maps independently. To me, this is what truly brings everything together. It's the stage where you add subtle touches like specular highlights on the gold trim, intricate patterns on the jewelry, highlights in the hair, and so on. This is also when I generate my specular/roughness pass.

Keep in mind that for this project, I wanted the Base Color map to be self-sufficient and carry all the visual information, so at the very end of my texturing process, I converted my Base Color directly into a black-and-white map and adjusted its values using a Levels filter inside a fill layer.

![](https://cdn.80.lv/api/upload/content/59/6b2bf0850c935.gif)

![](https://cdn.80.lv/api/upload/content/8f/6b2bf08b78c7d.jpeg)

![](https://cdn.80.lv/api/upload/content/26/6b2bf090c5a18.jpeg)

![](https://cdn.80.lv/api/upload/content/48/6b2bf098a480f.jpeg)

## Lighting & Compositing

Lighting was a crucial part of what made the original concept so visually appealing, since the intent behind the lighting is very clear, and I wanted to translate it faithfully. I was lucky enough to get advice from a friend who is a Lighting and Compositing Artist, [Florent Sabuco](https://www.artstation.com/florentsabuco), who helped me figure out the best approach so that both the lighting and compositing would do justice to the project.

The lighting setup itself is fairly straightforward: a rather sharp key light paired with two blockers to shape that directional light coming from the left and framing our subjects, followed by a subtle spill light around the key to soften and warm up its edges (the actual color grading of the lights was handled in compositing). I also added a very soft, subtle top light to fill in the darks a bit, and finally, a faint blue HDRI to slightly cool down the shadows.

Once the lighting was set, compositing is what truly gave the render its NPR (Non-Photorealistic Rendering) look. Using Blender's Compositor and multi-pass EXR files, I exported several AOVs to build the final look of the image. I mainly worked from the Diffuse Color pass, using my different light passes as masks to relight it.

![](https://cdn.80.lv/api/upload/content/b1/6b2bf1782f010.jpeg)

Repeat this process with as many light passes as you have, adding them gradually using Mix nodes. With a bit of color grading and a few other minor tweaks, you will achieve this kind of compositing node tree.

![](https://cdn.80.lv/api/upload/content/ad/6b2bf197c49a0.jpeg)

This technique allows me to preserve all the richness of the Base Color, which I spent a lot of time painting and which is the main focal point of the project, without flattening the image into a completely unlit look. This way, the lighting enhances the forms and adds depth to the render while still honoring the hand-painted brushwork.

![](https://cdn.80.lv/api/upload/content/91/6b2bf1e507b89.jpeg)

Above is the scene with Diffuse alone, and below is the final composited render.

![](https://cdn.80.lv/api/upload/content/26/6b2bf1ea57a12.jpeg)

## Conclusion

Finally, I duplicated the hair mesh of the character on the left and used a Solidify modifier followed by a Remesh modifier to create an invisible mesh that I filled with a volume shader, recreating that slightly misty effect I really loved in the concept.

I also added a few stray hairs and animated ripples using Blender's Grease Pencil. A very subtle Turbulence force field in the water lilies brings in a bit of gentle motion; then there's a slight camera animation; and the final render is here.

![](https://cdn.80.lv/api/upload/content/28/6b2bf2b2a257e.jpeg)

The entire project took me about three months. This was largely due to switching back to Blender after spending several months working in Maya and Guerilla. I had lost some of my muscle memory and ended up learning a lot along the way. I also took my time because hand-painted texturing requires patience.

Through this project, I specifically wanted to improve my painting skills, so I gave myself the time to properly study and practice. On that note, I highly recommend [Sinix Design's tutorials](https://www.youtube.com/user/sinixdesign), which are fantastic for leveling up in digital painting.

I loved working on this piece because I had the freedom to experiment, start over when needed, and deeply analyze the work of artists I admire.

If I had one piece of advice for anyone looking to tackle a similar project, it would be to accept that you will go through a lot of "ugly phases" before you start liking the result. You have to persevere and focus on enjoying the painting process itself, rather than rushing to get a pretty outcome right away.

## [Léa Béraud](https://www.linkedin.com/in/leaberaud/), Surfacing Artist

### Interview conducted by [Amber Rutherford](https://www.linkedin.com/in/allowedcolors/ "https://www.linkedin.com/in/allowedcolors/")

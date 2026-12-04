---
source: "https://80.lv/articles/how-to-create-an-iridescent-mosaic-tile-material-in-substance-3d-designer"
title: "How to Create an Iridescent Mosaic Tile Material in Substance 3D Designer"
author: "MJ"
date_published: "2026-12-04"
date_clipped: "2026-12-04"
category: "Technical Art & Creator Tools"
source_type: "rss"
---

# How to Create an Iridescent Mosaic Tile Material in Substance 3D Designer

MJ shared the process for creating iridescent mosaic tiles with gold accents using Substance 3D Designer, combining irregular fragments, a variety of angles for the surfaces, directional flow, and subtle gold detail to make a shiny reflection.

## Introduction

Hello! My name is MJ, and I'm a 3D Environment Artist currently working in Pangyo, South Korea. I've been working in the game industry for over 10 years, mainly focusing on textures and materials, while occasionally working on assets and level design.

I've enjoyed drawing since childhood and graduated from university with a degree in a related field. While looking for a job, I discovered game environment art and became fascinated by the idea of creating worlds where different climates and materials come together, allowing countless players to explore and experience them. That fascination has kept me working in this field ever since.

I initially focused on environment art and level design, but I was also interested in the finer material details that bring an environment to life. While experimenting with different techniques, I discovered Substance 3D software. I learned a great deal from tutorials by talented artists such as Daniel Thiger, Stan Brown, Enrico Tammekänd, and Eric Wiley, which helped me gradually develop my skills in Substance 3D Designer.

## Iridescent Mosaic

While exploring ideas for a fantasy exterior material, I wanted to create a mosaic tile surface with a relatively simple yet distinctive design.

I searched for references on Pinterest and other platforms, but couldn't find anything that exactly matched what I had in mind. Instead, I collected images that inspired me through their organic mosaic arrangements, broken fragment shapes, and iridescent colors.

My main goal was to create a continuous, organic flow from many small, irregular fragments. I also wanted each piece to have a slightly different surface angle and sharp edges to create variations in how light reflects across the material. For the colors, I focused on blue and violet tones to give the mosaic a mysterious, iridescent appearance.

Although I usually enjoy combining different tools in my workflow, I decided to create the material itself entirely in Substance 3D Designer.

## Creating the Base Mosaic Fragment Pattern

I started by creating an overall pattern of small, irregular fragments in Substance 3D Designer.

The node setup at this stage was relatively simple, but I focused on adjusting the density and shape variations of the fragments. I wanted to maintain an irregular appearance without making the surface feel overly complicated.

The size and distribution of the fragments were particularly important, as they influenced how clearly the final directional flow would read.

First, I combined several Cells 3 patterns to establish the basic distribution of the smaller fragments.

To prevent the shapes from looking too uniform, I processed Gaussian Noise through a Gradient Map and used the result with Vector Morph Grayscale. I also applied Warp and Directional Warp nodes using Perlin Noise to introduce additional distortion.

I then created a second pattern using a separate Cells 3 node, distorted it independently, and combined it with the main pattern. This added further variation to the shapes and boundaries of the fragments.

Finally, I used Histogram Scan to define the shapes more clearly and Bevel to slightly soften their edges, creating a foundation for the following stages.

## Creating the Directional Flow

One of the main challenges of this project was creating an organic, flowing pattern across the entire mosaic surface.

I started by generating repeated line patterns using Tile Generator nodes. I then used Vector Warp Grayscale and multiple Directional Warp nodes with noise and gradient patterns to gradually transform the straight lines into irregular, flowing curves.

Instead of placing individual fragments along the curves, I used these flowing line patterns to carve into the fragment pattern created earlier. This allowed me to establish a directional flow while preserving the irregular shapes of the individual pieces.

I also created a separate mask from the upper branch of the node graph to control the placement of gold details. I later used this mask to add small gold particles in the gaps between the mosaic tiles.

## Refining the Mosaic Fragment Shapes

After establishing the overall pattern, I refined the surfaces and edges of the individual fragments to introduce more variation.

I used Flood Fill to Gradient to create irregular slopes across the surface of each fragment, while Flood Fill to Random Grayscale introduced different height levels between the pieces.

I combined these results using several Blend nodes to give the fragments different heights and surface angles, creating a more varied, three-dimensional appearance.

These variations also played an important role in making each fragment reflect light differently.

I created the underlying surface beneath the mosaic tiles using a relatively simple process. First, I combined Moisture Noise 1 and BnW Spots 2 with a Blend node, then distorted the result using Multi Directional Warp Grayscale. I adjusted the height values with Histogram Range and used the result as the Height Map for the underlying surface.

I also used Highpass Grayscale to process the same pattern, adding subtle surface details to the mosaic fragments.

## Adding Small Broken Fragments

To make the mosaic surface feel more natural, I added small broken fragments around the larger tiles, as if pieces had chipped off from them.

I used Cells, Edge Detect, Flood Fill to Gradient, Transformation 2D, and Gradient Map nodes to create variations in the shapes of these smaller fragments.

I then used Shape Splatter to scatter them around the mosaic tiles and controlled their placement using masks.

These small fragments added a sense of chipped and scattered debris, along with additional irregular details, while preserving the overall flow of the mosaic pattern.

## Color & Reflective Details

For the color, I used individual channels from the Normal Map along with the Curvature Map to create variations across the mosaic fragments.

I experimented with different color combinations, starting with lighter, pearlescent tones before eventually choosing a deeper blue and violet palette. I wanted the subtle color differences to complement the varied surface angles of each fragment.

I also added small gold particles in some of the gaps between the mosaic tiles. To control their placement, I used the separate mask created earlier during the directional flow process and distributed the particles using a Tile Sampler node. These gold details added subtle accents without overpowering the overall mosaic pattern.

## Rendering

For the final rendering in Marmoset Toolbag, I subtly introduced Subsurface Scattering and an Emissive Map to create the appearance of tiny glowing particles. Together with the variations in roughness and reflections, these effects helped create the impression that the colors and highlights shift as the viewing angle changes.

I found that setting the key light too bright caused the reflections to become overpowering, making it difficult to see the color variations across the surface. Since I wanted to highlight both the color differences and the distinct reflective angles of the individual fragments, I reduced the intensity of the key light considerably compared to my usual rendering setup. This allowed the reflective details to remain visible without becoming too harsh.

I also placed a light with a contrasting color at a slightly different angle from the key light. This helped introduce colored highlights into the reflections and added more visual interest to a palette that might otherwise appear somewhat uniform.

The remaining fill lights were kept subtle, mainly to gently lift the darker areas and maintain a balance between the colors and reflections.

## Conclusion

The most interesting part of this project was exploring how countless small, irregular fragments could come together to form one continuous, organic pattern.

Rather than following the more conventional approach of arranging individual pieces along a predefined flow, I experimented with the process in reverse: creating the fragments first and then carving into them using the flowing line patterns. I particularly enjoyed exploring this approach.

I also enjoyed exploring how the shapes, colors, and roughness of the fragments could work together to create subtle, iridescent effects. I'm happy with how these elements came together in the final result.

I'd also like to express my sincere gratitude to the many artists who continue to inspire me and encourage me through their support of my personal projects.

## [MJ](https://www.artstation.com/mahnjimiyu), 3D Environment Artist

[Article figures and demonstrations](https://80.lv/articles/how-to-create-an-iridescent-mosaic-tile-material-in-substance-3d-designer)

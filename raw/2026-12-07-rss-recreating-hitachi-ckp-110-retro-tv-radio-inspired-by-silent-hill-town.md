---
source: "https://80.lv/articles/recreating-hitachi-ckp-110-retro-tv-radio-inspired-by-silent-hill-townfall"
title: "Recreating Hitachi CKP-110 Retro TV & Radio Inspired by Silent Hill Townfall"
author: "Lana Glendenning, interviewed by Amber Rutherford"
date_published: "2026-12-07"
date_clipped: "2026-12-07"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
---

# Recreating Hitachi CKP-110 Retro TV & Radio Inspired by Silent Hill Townfall

Lana Glendenning shared how she recreated the Hitachi CKP-110, a retro TV, radio, and cassette recorder inspired by Silent Hill Townfall, discussing her approach to detailed hard-surface modeling, subtle material variations, and the pink static effect made in Substance 3D Painter.

## Introduction

This prop is a recreation of the Hitachi CKP-110, originally inspired by the CRTV in Silent Hill Townfall. In this breakdown, I will share my modeling, UV, texturing, and rendering processes.

My name is Lana Glendenning. I have worked as a 3D Artist for three years and have just graduated with a BA in The Art of Video Games. My work includes contributing to the team that produced Project Juliet, which placed second in the Console and PC Game of the Year category at The Rookies 2026 Awards. As an Environment Artist, I developed scenes that brought the film's world to life. The project was inspired by Red Barrels' The Outlast Trials and received recognition from the studio for the quality of our work.

Before venturing into games, my background was in illustration. I have always been passionate about creating stories, so moving into the gaming industry felt like a natural progression. My illustrations always focused on form, composition, and storytelling. These skills transferred directly to building game-ready environments and props.

Part of my decision to move from illustration to 3D art came from playing games such as The Last of Us Part II, Alan Wake II, and the original Resident Evil 4. I found it fascinating how video games could evoke such powerful emotions. Unlike film, games place you directly within the experience, allowing you to become part of the stories. Naturally, I wanted to learn about and be part of this process.

Having completed my studies, I am now looking for my first break in the games industry.

## Inspiration

I have always been a fan of the Silent Hill franchise, so when Screen Burn Interactive announced the new installment, Silent Hill Townfall, I was keen to play it. I wanted to make a piece that would fit into that world. I took inspiration from the CRTV that the protagonist, Simon, uses. I looked into gadgets that were in the same vein as the CRTV.

I came across the Hitachi CKP-110. It functions as a television, radio, and cassette recorder. My goal for the piece was to create a highly detailed prop study focused on hard-surface modeling. I was also inspired by Ilgis Fatykhov's interpretation of the Hitachi CKP-110. Their ArtStation post helped me understand its form and intricacies.

I put together a reference board with real-world examples and images from Silent Hill Townfall. I replicated the shape of the device, but when texturing, I wanted to make my piece look dirtier.

My go-to modeling software is Autodesk Maya. I start with the blockout, experimenting with proportion and scale. With no detail at this point, it's the best place to experiment with getting my model to look like the reference photos. I find that a good place to gather references is eBay and other second-hand sellers. On these sites, sellers usually take extensive photos and list exact dimensions, which comes in handy when modeling.

My blockouts are usually quick, allowing me to get a general idea of what the piece is going to look like.

Once I'm happy with the general form, I model the final piece using the blockout as a reference.

Much like the blockout process, I start with the main parts, like the body, then add the screen, side panels, and knobs. Once the main features are in place, I add the finer details, like buttons and dials.

Part of the challenge of making these highly detailed props is knowing which details to model and which can be created with textures to avoid unnecessary geometry. The side speakers are a good example. On the lower part, I used geometry because it covers a large section. Above, I added the vents with decals in Substance 3D Painter. I did this because it's a much smaller section of the mesh. Also, there are twice as many vents. Modeling each of the 30-plus vents in such a small section would add too much topology for such a minor detail. So I used decals with a Height map to create depth instead.

The most challenging part of the modeling process was the large amount of detail. The Hitachi CKP has many buttons, screws, vents, and speakers, so keeping the topology correct by avoiding n-gons and non-manifold geometry was a difficult task. In particular, the main body has multiple dials, speakers on both the top and sides, and extra panels. I tackled complex shapes by creating basic outlines for each part, then adding details later. For example, for the side vent and dial, I offset the face and extruded it inward to create a gap. I modeled the panels separately to fit into the space where I had deleted the face. Creating the pieces separately makes the process easier and improves the topology.

## UV Unwrapping

My UV unwrapping process is fairly straightforward. I divided the mesh into two different UV sets: the main body and the front piece. I allocated two texture sets because it is a hero prop. If this were a background piece in an environment, I would usually allocate only one. I also keep these pieces separate for baking in Substance 3D Painter.

I usually start with the biggest piece, like the main body, and cut along all the hard edges. The hard edges are usually parts of the mesh that meet at a 90-degree angle. Anything greater than that should be smoothed. For example, the curve along the main body's edge isn't a sharp 90-degree angle, so I would typically smooth those edges and leave them uncut. If I cut along those edges, you would see a line running through the textures where the maps don't align correctly. I cut along the connecting section between the main body and the front piece because it is a sharp edge.

I laid out the UV tiles, leaving shell padding to avoid texture bleeding. This occurs when shells are packed too closely together.

## Textures

I textured in Substance 3D Painter, as it gives me a lot of freedom when working with precise details. When starting, I always add the base color to all parts of the model. I do this to check that all the values work harmoniously. This avoids hyperfixating on one specific part of the model, only to realize that the colors don't look right next to the rest of the piece.

Once I was satisfied with the color, I moved on to creating Height and Roughness. These masks are usually very subtle, adding an extra layer of realism.

Because the color palette of this piece is mainly monochromatic (black/gray), creating depth between the different parts of the prop was a challenge. I used ambient occlusion layered with the Clouds mask to make the edges look dusty. This helps define the edges of the model. I added more variation to the base color because when a texture is too flat, it looks fake. In real life, objects have multiple shades and aren't just one solid color. With my background as a fine artist, I always strive to make textures feel tangible.

The most time-consuming element was adding the painted-on details, such as the text and symbols. For the most part, I painted them on instead of creating separate decals. This gave me more flexibility to move and adjust their positioning. On the other hand, the scale at the top had a very complex design with multiple lines of text and symbols, so I created a 2048 × 2048 document in Krita. I then drew out the scale and added the text. I exported this as a PNG and adjusted its scale. I then added masks over the top to make it fit seamlessly into the other textures.

I wanted to hark back to the CRTV in Silent Hill Townfall, so I created the pink static effect seen in the game. This took multiple attempts, layering different texture masks. I adjusted the emissive layers and varied the brightness. I layered blues on top of the base color for more depth. One challenge I faced when importing the Emissive channel into Marmoset Toolbag was that the color wasn't as bright as it was in Substance 3D Painter. To fix this, I made the emissive a lot brighter than it looked in Painter to make sure I got a glow in Marmoset.

## Rendering

I render my props in Marmoset Toolbag, as it is a powerful tool for creating high-quality images. I used the [How to Render in Marmoset tutorial by Dolinskyi](https://www.youtube.com/watch?v=ZMxFdV9iEOw).

I started by creating a plane and importing the prop. I then added the main skylight and adjusted the backdrop and overall brightness. I prefer to keep the background darker, as it keeps the brightness consistent across the mesh. I added another spotlight as the main hero light. I made this light the brightest and added additional, dimmer spotlights on the opposite side. I don't like to have bright lights coming from every angle because I think the image looks flat. To accentuate the static effect, I added another light right in front of the screen so the red light interacts with the other materials. I keep the light sharpness relatively low, at about 5.00, because I think renders tend to look more photorealistic when the shadows are softer.

I boost the camera contrast by 0.002 for slight variation. The floor material was a variation of Rob Tuytel's plastered wall material.

## Conclusion

In conclusion, this project has been a useful learning experience and has allowed me to explore my modeling and texturing workflow over the past month.

My favorite part of this experience was texturing. Seeing the model come to life and learning to handle intricate details was rewarding. The main challenge I faced was during the modeling process. Balancing different details while keeping the topology correct was an arduous but rewarding task.

Thank you for reading. It's been a pleasure to write for 80 Level.

---
source: "https://80.lv/articles/breakdown-stylized-high-speed-car-chase-with-yma-painterly-shaders"
title: "Breakdown: Stylized High-Speed Car Chase with YMA Painterly Shaders"
author: "Theodore Daley"
date_published: "2026-12-02"
date_clipped: "2026-12-03"
category: "Technical Art & Creator Tools"
source_type: "rss"
---

# Breakdown: Stylized High-Speed Car Chase with YMA Painterly Shaders

Theodore Daley shared how he created a cinematic car chase inspired by Bullitt as a painterly 3D animation, showcased his custom-coded “smear and streak” motion blur system, and explained how he leverages YMA Painterly in this workflow.

## Introduction

My name is Theodore Daley, and I am a 3D artist and tool developer. Professionally, I have worked on projects ranging from God of War game cinematics to AMC and Marvel TV and film titles. In my spare time, I enjoy creating animations and shaders such as [YMA Toon Studio](https://80.lv/articles/create-eye-catching-3d-art-with-this-ultimate-toon-shader-collection) and [YMA Painterly](https://80.lv/articles/how-to-make-3d-look-like-a-stylized-painting-with-shaders-in-houdini-c4d).

## Translating Bullitt to a Stylized Space

The primary idea behind The Chase was to pay tribute to Peter Yates' 1968 classic, Bullitt. That car chase scene set the standard with its low-to-the-ground perspectives, the weight of the muscle cars, and a sense of real-world speed and danger.

While building YMA Painterly for Octane, I wanted to see if it could handle something more robust. My creative goal was to translate that specific cinematic language into a highly stylized, painterly 3D space. I wanted the audience to feel the vibration of the road and the heavy body roll of vintage muscle cars, all while making every frame look like a living, breathing painting in motion.

### Building the City Assets & Non-Standard UV Packing

I wanted to create the feeling of a city while relying more on the YMA Painterly shaders to add detail, so I modeled four basic buildings with enough visual breakup to use along the winding roads.

### The Non-Standard UV Blueprint

I tailored the UV layouts explicitly to serve the paint shader. Instead of giving each item as much UV space as I could fit, I unwrapped it to connect the UVs and help the brush strokes flow and scale across different assets.

For the cars, I projected UV maps along the muscular body lines of the vehicle chassis and along the hood. Instead of using a standard UV layout for the tires, I unwrapped them edge to edge like a rectangle. That way, since the textures are tileable, it would feel as if I were painting along the direction of the tire.

When it came to unwrapping the buildings and other assets, it was a fairly simple process. The biggest aspect I had to pay attention to was keeping all items within the bounds of the same UV scale and making sure the windows maintained the proper flow and scale proportions. Instead of overlapping the same window shape, I wanted them to feel as if I had painted each one individually. This let me quickly decide on the scale and ratio of the brush strokes over glass, cement, and brick in the shader and duplicate the settings.

Once I was happy with the building shapes, I knew I had to add some visual interest to these flat surfaces. I used YMA Painterly to help with this and then layered a basic instancing pipeline over each prop using Cinema 4D's Cloner objects:

- **Instancing 30–80 Alpha Cards Per Building**: I populated the surfaces to break up the silhouettes of the buildings, light poles, and fire hydrants using individual polygon cards with alpha brushes. I also set up a few of these clusters to face the camera, depending on what made the most sense for each shot.
- **YMA Painterly Alpha Brushes**: Each card was then assigned one of the three YMA Painterly brush shaders to introduce feathered paint borders directly in 3D space.
- **Instanced Colors**: At this stage, it was all about locking in my palette with subtle variations – off-whites for brick, aqua for glass, orange for accents, and dark gray for secondary props. This introduced localized color that mimics how a traditional painter adds small dabs of pigment to create pops of visual interest across the canvas.

## The Anatomy of a Blockout

For The Chase, I established a strict production layout divided into three distinct steps:

- **The Choreography Pass**: Mapping out a low-poly track and using basic bounding boxes to establish the relative velocities, obstacles, and paths of the cars.
- **The Framing Pass**: Setting up cameras with strict focal lengths (predominantly 35mm, 50mm, and 80mm) to ensure the spatial relationships felt compressed and cinematic.
- T**he Value & Lighting Pass**: Setting up lighting as if I were shooting in a real city to guarantee that the silhouettes of the vehicles remained perfectly readable against the background architecture, even during high-speed movement.

I leaned heavily on dynamic leading lines. The urban street geometry, telephone poles, and road markings were arranged to funnel the viewer's visual momentum directly toward the focal point. Each shot followed these steps, starting with basic cubes and building up from there until I had the final pass.

Using the shader pack's 4K tileable hand-painted brush textures, I was able to bypass traditional 2D paint-overs entirely, so it was more about figuring out which color palette felt best overall. Initial setups felt too cold and abstract. Eventually, I settled on a semi-neutral palette with pops of orange and aqua. This allowed the cars to stand out while still feeling as if a painter were dabbing colors to break up any flat areas.

## Every Element Shaded: YMA Painterly in Octane

Much like in the film, I wanted to focus on the two cars: the iconic green '68 Ford Mustang driven by Steve McQueen and the black Dodge Charger he chases. I decided to flip the roles from the film so the leading blues and greens of the Charger would give me more visual interest as the focus of a painting.

I originally played with various colors (oranges, blues, and reds), but ultimately went back to an interpretation of the black and green from the film. I used aquamarine and greens for the hero '68 Mustang, and deeper purples with a bit of black and blue for the Charger. Breaking them down this way also allowed me to figure out which complementary colors worked best in the surrounding environment.

The real magic happens through object-space normal manipulation. By dialing in the normal-strength slider within Octane itself, I was able to alter the geometric contours of the vehicles and the environment, forcing the renderer to catch highlights and cast shadows along traditional artistic brushstrokes rather than the geometry itself. Because this happens procedurally in the shader, the paint strokes have incredible tactile volume that reacts seamlessly to directional lighting as the cars race through changing environments.

I found that, many times, once I began lighting the assets, breaking traditional PBR values gave me the best painterly results. I ended up experimenting a lot with metalness, transmission, and specular weights in YMA Painterly and Octane.

- **Glass**: I disconnected the diffuse color channel entirely and cranked up the painterly normal strength and transmission to control the level of illustrative distortion through the windshields. I also changed the IOR to 1.9 after several tests. On top of that, I found that scaling the brush strokes to look more like one or two strokes with a brush rather than many tiny paint dabs gave me the result I was after.
- **Rubber**: For matte materials like tires, I shifted the specular layer down to almost nothing (0.05). This kept the shading soft and fairly non-reflective.
- **Car Paint & Metals**: I introduced subtle metalness to the car paint, capping it at 0.2. This gave the chassis the sheen and weight that felt right for my painted steel without becoming overly reflective or photorealistic. I set other metal surfaces to around 0.3.

## Vehicle Rigging

I tested several car rigs (even a few in Houdini) before settling on a plugin [called Car Rig for C4D](https://matteoforghieri.gumroad.com/l/carrigc4d). It was robust enough, and I could mimic the heavy suspension system to emulate the distinct chassis behavior of late-'60s American muscle cars right inside Cinema 4D. Then it was simply a matter of setting up a spline for the cars to follow, which I then duplicated to serve as the base of the road.

Instead of purely hand-keyframing every animation parameter, I connected rig components using C4D's XPresso system. This allowed me to manually control banking and drifting while leaving the rest to automation, such as car rumbling, suspension compression, and wheel turning connected to the tire rotation.

## Non-Photorealistic Motion Blur: Streaks vs. Smears

Standard digital motion blur completely shatters an illustrative art direction by introducing smooth, linear, photorealistic gradients. When I tested native linear motion blur, the crisp painterly lines immediately smudged into an unreadable gray haze, losing all texture and looking like a rendering glitch rather than a conscious art style.

After some trial and error, I felt like I had landed on a few elements (versions 8 and 11 in the video below) that I could build on and combine to create what ultimately became the look.

I basically decided, after looking at painting references, that the best approach would be to treat the foreground vehicle "streaks" and background architectural "smears" as completely separate creative layers.

### 1. Foreground Vehicle Streaking Custom AOV

For the fast-moving muscle cars, I wanted an expressive streak, as if I were painting quickly and leaving physical, hand-painted tails behind them as the cars drifted while trying to escape.

To execute this, I first created a low-poly cage of the car body, parented to the animation. Each vertex would serve as a point to emit from, so I wanted to test it on a lower-polygon version and iterate quickly.

I then set up a Tracer Object in C4D, which calculates position data from vertices, and combined it with XPresso code to control the duration and length of the splines created by the car's movement.

Next, I added planes to these splines, mapped with the YMA Painterly alpha brushes. At first, I had large alpha cards, but they felt cartoonish, so I ended up making them extremely thin – almost hair-like. I rendered them as pure red and green (one for each car). This pass effectively served as my own custom StreakAOV pass.

I landed on this method in After Effects:

- **Displacement Map**: The custom motion StreakAOV pass drives the displacement of the image. I could then animate it using positive and negative values, along with the R (left/right) and G (up/down) parameters across the timeline, to compress, expand, or shift the smear to match or enhance the velocity of the sequence.
- **Compound Blur**: I fed the same custom StreakAOV into a Compound Blur to manually feather the edges.
- **The Re-Composite**: A second pass of the car was matted out on top of the plate and set to Lighten mode. With these effects, I recombined the elements into each shot, creating an organic look while protecting the sharpness of the immediate surroundings.

### 2. Camera-Space Background Smear Custom AOV

For the background environments, I wanted a completely separate optical behavior. Instead of reacting to object movement, the background needed to "smear" smoothly, but only in camera space.

I parented a massive grid in the background to the camera so it remained locked to the viewport framing, regardless of how the background elements shifted. Next, I dynamically stretched the noise textures' length (U value) based on the speed and rotation of the camera pan or the rotational drift of the car using XPresso.

This made the noise dynamically squash and stretch like an accordion. I could then remap those values just by using a Multiply node in the XPresso chain. This meant that, by changing only a couple of numbers, I could control the scale, delay, or sensitivity to the movement itself.

I then used this as my custom screen-space smear AOV distortion pass in After Effects, applying it only to the background elements. I then very subtly used the Displacement Map and Turbulence Noise effects on an adjustment layer so that it affected everything below.

This created the look I was after: the background environment "smeared" based on how the camera whipped, while the foreground vehicles dynamically "streaked" purely based on their drift and speed.

## Camera Replicating Film

One of the biggest mistakes I wanted to avoid was the "infinite camera" you see in some CG work – allowing the viewport to pass through solid walls or pull off moves that violate the laws of physics. To ground The Chase, I treated my digital cameras exactly as a physical film crew would.

- **Hardcoded Mounts**: Cameras were either parented to a virtual "camera car" chasing the action or constrained to fixed locations along the road, mimicking a stationary operator panning with a long lens.
- **Camera Shake & Vibration**: I avoided generic noise modifiers. Instead, I layered subtle, high-frequency procedural vibration onto the camera's position to replicate the engine rumble of a tracking vehicle, combined with low-frequency rotational offsets to simulate a human operator struggling to keep a fast-moving object perfectly centered in the frame.
- **Optical Realism**: I restricted myself to a tight kit of classic cinema lenses – shooting everything on 50mm, 80mm, or 135mm focal lengths to match the compressed, telephoto look of late-'60s location shoots.

## Lighting Like on Set & Daubs of Paint

When lighting a painterly scene, standard global illumination can quickly become your enemy – too much soft bounce light flattens out the sculpted brush strokes and turns shadows into muddy gradients. To keep the visual language crisp and graphic, I approached lighting as a mix of a painter and a DP on set.

I anchored the scenes with one of only two sharp, low-angle HDRIs from Poly Haven, which provided 90% of my lighting. They both carved long, dramatic shadows across the city streets, similar to those cast by the sun in the mid-to-late afternoon.

I then added a few overhead cards to create pools of light and shadow, almost spotlighting areas for the eye to focus on. Most of the time in CG, we do this to create fake shadows from clouds, but I wanted harsh lines that felt more angular and sharp, like the city.

For the cars themselves, it really came down to where the buildings were placed and hiding a few lights behind them so that, as the cars drifted by, they would receive a bit more light. A lot of my time was spent just shifting the HDRI to create different areas of focus. I also used one bounce card to reflect some sunlight back to help fill in darker areas. Otherwise, I really wanted to keep things as natural as possible, knowing that I could push things a bit more in compositing.

Finally, once I had the lighting down, I played with the alpha brush cards of the buildings and secondary elements (light posts and phone lines). I would scale them, swap the colors, and change the seeds until I got exactly the overall impression I was after. This was purely a matter of taste and took some trial and error to get the right amount, as well as the proper color accents where I wanted them.

## Compositing Like a Painter

Since a lot of the heavy lifting was done in the shaders and through composition and the custom AOV passes I created, when it came down to the final composite, all I needed to do was push the overall look so it felt like you were watching a newly finished painting with vibrant, sharp colors.

## Color Correction & Final Look

I used Cryptomattes to isolate the main cars so they would be slightly brighter and more saturated. Then, across the entire shot, I added a bit of warmth to the shadows, increased the overall saturation even more, and pushed the Unsharp Mask to make the result feel more like concept art. In film, you typically want some softness and grain, but I wanted the exact opposite – a crisp and vibrant result.

## Procedural Sky Breakdown

I also integrated the painterly sky into each shot. That meant creating the sky in After Effects using the same three alpha brushes and a Gradient Ramp. This was then output as a still and reprojected into each 3D shot as a background plane or dome.

## Sound Design, Editing Speed & Title Typography

I had always planned for the intro and outro to have sound cues, as if we were only catching part of a much larger chase. Both cars drift into the first scene, and the sequence culminates with one car whipping past the lens before cutting straight to the title card.

For the music and sound effects, I partnered with [Echoic Audio](https://echoicaudio.com/). My only creative brief was to create the intro (where we hear the cars off camera) and outro (which would feature a smash cut to the title), drawing inspiration from Bullitt-era soundscapes. They hit the nail on the head with a soundtrack that felt like a battle of instruments, much like the muscle cars.

## Editing Like Bullitt

On the editorial side, since I was matching real-world speeds for every shot, I borrowed a classic trick directly from the Bullitt editing room: what do you do when you can't drive really fast on public roads? Speed it up in the edit to get the feeling you're after! This example is 160% faster, but each shot ranges from the original 100% (actual speed) to 170% faster than originally shot.

## Typography Matching

The typography is a deliberate nod to the film itself. I spent some time researching the exact typefaces used in the film, Breite Fette Information and most likely Anzeigen Grotesk. However, some of them no longer exist as digital options, so I got as close as possible with the YWFT Matter typeface and then used the graphic layout of the original Bullitt titles.

## Conclusion

Pulling off a stylized cinematic project as a solo artist is entirely an exercise in time management and controlling scope creep. Even though this was just 15 seconds long, it is incredibly easy to get bogged down in modeling micro-details that will ultimately flash past the screen in a fraction of a second. My motto throughout production became: "If it doesn't serve the composition or the pacing of the shot, don't waste time on it."

My other piece of advice is to study cinema history and traditional art movements before diving deep into node trees. Understand how directors use lenses to compress space, how camera operators frame motion to convey danger, and why painters simplify value and color. Then use your custom shaders and tools to translate those principles into your own 3D voice.

Thank you for reading! I hope this gave you a sense of all the steps that went into even just 15 seconds of work. And thanks to 80 Level for giving me the opportunity to share my work here! If you're interested, you can find my other work on [Instagram](https://www.instagram.com/theodoredaley_/), my [portfolio](https://www.theodoredaley.com/), and [YMA Painterly](https://80.lv/articles/how-to-make-3d-look-like-a-stylized-painting-with-shaders-in-houdini-c4d), which is out now!

## [Theodore Daley](https://www.theodoredaley.com/), 3D Artist & Tool Developer

---
source: "https://dev.to/motionclerk/we-had-gpt-63-astra-test-our-auto-face-rig-it-gave-us-35-stars-3e3j"
title: "We Had GPT-6.3 Astra Test Our Auto Face Rig. It Gave Us 3.5 Stars."
author: "Motion Clerk"
date_published: "2026-12-20"
date_clipped: "2026-12-20"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
source_disclosure: "AI-assisted"
---

# We Had GPT-6.3 Astra Test Our Auto Face Rig. It Gave Us 3.5 Stars.

We build Motion Clerk, a browser tool that auto-rigs humanoid GLB characters, face included. A face rig can look fine from the front and still fail in a close-up, so we gave ours to GPT-6.3 Astra, an AI agent we run for testing, and published both of Astra's reports. If you work with morph targets, check the numbers in "Why 3½ stars".

By the Motion Clerk team. Tests run on 17 December 2026.

**Short answer.** Motion Clerk's auto face rig works in your browser. It fits a compatible human face after it fits the body of an unrigged humanoid GLB. On 17 December 2026, Astra ran that fit on an unrigged character file in an engineering build of Rig Desk. The file had no rig and no face shapes.

Astra opened the export in Blender, found 87 named face shapes and scored the face 3½ out of 5. The blink left the smile in place. Astra named two faults: a fine seam under each lid, and texture seams beside the nostrils.

A second run the same day checked a Studio copy of the character that already had its face rig. That run scored 4.

[![Thora, a 3D character with brown hair and red lips, halfway through a blink while she smiles.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fd0nw9muqkgw1xlxzm2es.jpg)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fd0nw9muqkgw1xlxzm2es.jpg)

*Thora halfway through a blink, from the first run. Astra ran the test and chose the score.*

## Why we ran the test in public

Most 3D characters generated today can walk before they can blink. A character from Meshy or Tripo often arrives with a body, clothes and a painted smile, but nothing moves the jaw or the eyelids.

We wanted a test that could fail in public, so we gave Astra a character and a short brief: "Astra. This character cannot blink. Fix that. File your report."

The character was Thora. She arrived as an unrigged humanoid GLB with 280,460 vertices, no rig and no face shapes.

## What a face rig has to do

A face rig is the set of controls that lets a 3D character move its face. It needs a jaw that opens and eyelids that close, plus eyes, brows and mouth corners that move. It also has to hold an expression without tearing the mesh.

Automatic face rigging builds those controls from the mesh you bring. Motion Clerk fits the [body rig](https://motionclerk.com/auto-rigging) first. Then, on a compatible human face, it fits the face.

In this test the export carried 87 named face shapes. Of those, 52 follow Apple's [ARKit blendshape names](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation), 15 are visemes (mouth shapes for speech), 17 follow the [VRM expression names](https://github.com/vrm-c/vrm-specification/blob/master/specification/VRMC_vrm-1.0/expressions.md), and 3 are our own. This article does not test face capture apps or avatar apps with them.

[![Rig Desk fitting a face. Pink points cover Thora's face beside a face fitting record with eleven steps.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fkiscyn9qch1kv5tewgez.png)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fkiscyn9qch1kv5tewgez.png)

*Rig Desk partway through the first run's face fit. It bends a face template through the points it read on her face.*

[![Rig Desk's finished face fitting record beside Thora's face, with eleven steps from template to shapes.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fd3vd7w9ikzywsjn1kyk1.png)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fd3vd7w9ikzywsjn1kyk1.png)

*Rig Desk's face fitting record from the first run. There's no fixed time.*

## Why 3½ stars

Astra's first report opens with two lines:

> She blinked without dropping the smile.
>
> I can still see a seam under each lid, especially in Blender.

The first line covers the hard part. A weak blink drags the cheeks and pulls the smile down. Astra measured the exported mesh to check it.

The blink shapes moved the sampled mouth-corner points by less than 0.002 mm. The cheek squint eased during the blink and moved the corners 1.34 mm at most. For scale, the smile moves those areas by up to 15 mm.

The second line is the fault. At full blink the lids cover the irises, but a fine seam stays under each lid, and Astra did not confirm a sealed lid. She also found texture seams beside the nostrils.

Dane, another test character, showed the same dark line along each lid in Blender. Check for it on your own character before you promise a close-up.

[![Thora with her eyes closed and her smile held. A thin seam shows under each lid and dark marks beside the nose.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F9h06y8hj0l5oi8qrlvph.jpg)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F9h06y8hj0l5oi8qrlvph.jpg)

*Full blink with the smile held, from the first run. Look for the seam under each lid and the dark crescents beside the nostrils.*

## The second run: 4 stars

The same day, Astra checked a Studio copy of Thora that already had its face rig. This run tested the rig and its export. It did not measure fitting from a bare mesh.

[![Rig Desk with Thora's rig ready. Face cards below her include Smile, Laugh, Wink and Tongue out.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fdulm2sht8eu9cxjk307f.png)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fdulm2sht8eu9cxjk307f.png)

*Rig Desk on the second run. It found the face rig already in the file. A face card, such as Smile, Laugh or Wink, puts that expression on her face.*

Astra looked at the nose first, because an earlier export had shown two dark crescents there. The crescents were gone. She checked 3,777 nose edges and found no crossing triangles in four sampled poses. A sample cannot certify every pose, and her notes say so.

[![Thora's nose from the second run: textured skin on the left, the same view as triangle edges on the right.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fcn5ay9j4scn0vzrvyi5w.jpg)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fcn5ay9j4scn0vzrvyi5w.jpg)

*The second run's nose check. The textured nose sits beside the same view as triangle edges.*

All 87 face shapes survived a second export, and the blink left all 543 sampled mouth-corner points in place. Astra gave this run 4 out of 5:

> The blink never moved her smile.
>
> I can see a line under each lid.

The lines under the lids and a small triangular mark on the forehead cost the last star.

## Both runs at a glance

| Check | First run | Second run |
| --- | --- | --- |
| File | Unrigged character file | Studio copy that already had its face rig |
| Rig Desk build | Engineering build, 16 December 2026 | Engineering build, 17 December 2026 |
| Face fitted from a bare mesh | Yes | No |
| Smile held during the blink | Yes | Yes |
| Lids at full blink | Irises covered, a seam under each lid | A line under each lid |
| Nose | Texture seams beside the nostrils | No crescents, no crossing triangles in four sampled poses |
| Other marks | None reported | A small triangular mark on the forehead |
| Face shapes in Blender 4.5.3 | 87 named, plus 6 paired corrections | 87 named, plus 6 paired corrections, after a second export |
| Score | 3½ out of 5 | 4 out of 5 |

## Does the face rig export?

Yes, the face travels in the exported GLB.

[![Rig Desk after the face fit, with control dots on Thora's brows, eyes and mouth, and an Export button.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fi6nbdq1wj78s9tz1v70s.png)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fi6nbdq1wj78s9tz1v70s.png)

*Rig Desk after the first run's face fit, with the face control dots and the Export button. The orange note is the desk's own: auto-fit could not find an elbow, so it placed one halfway between the shoulder and the wrist. There's no fixed time.*

Astra opened both exports in Blender 4.5.3. Each file had 87 named face shapes plus six paired corrections, and both blink sliders closed the lids.

A blink shape needs keys before it plays on its own. To make the blink play, key both sliders at open, closed and open again. We haven't verified facial export to FBX.

[![Blender 4.5.3 with the exported GLB open. eyeBlinkLeft is at 0 in the Shape Keys panel, and Thora's eyes are open.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F9k6ldnfvk2rib9tal7xb.png)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F9k6ldnfvk2rib9tal7xb.png)

*The first run's export in Blender 4.5.3, with eyeBlinkLeft at 0. Her eyes are open.*

[![Blender 4.5.3 with eyeBlinkLeft at 1 in the Shape Keys panel. Thora's eyes are closed, with a dark line on each lid.](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fltmxm5036bmb0suhukaz.png)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fltmxm5036bmb0suhukaz.png)

*The first run's export in Blender 4.5.3, with eyeBlinkLeft at 1. A blink shape still needs keys before it plays in a scene.*

## If your Meshy character walks but won't blink

A walk cycle moves the body and leaves the face alone. Open your original GLB in Blender and look at the [Shape Keys panel](https://docs.blender.org/manual/en/latest/animation/shape_keys/introduction.html). An empty list means the file has no face shapes to play.

Keep the walking copy. Then bring the original unrigged humanoid GLB to an [auto face rig](https://motionclerk.com/face-rigging), and run these checks before you promise a close-up:

1. Fit the body first, then the face.
2. Hold a smile and blink. Watch the mouth corners.
3. Open the jaw in profile and check the lower lip.
4. Close both lids all the way and look for a seam.
5. If your tool exports the face, open the file in Blender and repeat steps 2 to 4.

If you see a seam, keep the blink out of close-ups and portrait shots. In the beta, put it in your assignment report with a screenshot of the full blink. Our guide shows [how to report a rig fault](https://motionclerk.com/guides/troubleshoot-character-rigging#step-9).

Blender is the only program where we have a face shape record so far. For body animation, see our import guides for [Blender](https://motionclerk.com/guides/import-animation-into-blender), [Godot](https://motionclerk.com/guides/import-animation-into-godot), [Unity](https://motionclerk.com/guides/import-animation-into-unity) and [Unreal](https://motionclerk.com/guides/import-animation-into-unreal). We have not tested a Tripo file yet.

## Questions people ask

### Does Motion Clerk's auto face rig work in the browser?

Yes. Rig Desk fits the body of an unrigged humanoid GLB, then fits a compatible human face, in your browser.

### How many face shapes does the export carry?

In this test, 87 named face shapes plus 6 paired corrections. Of those, 52 use ARKit names, 15 are visemes, 17 use VRM expression names and 3 are our own. Astra counted them in Blender 4.5.3 on 17 December 2026.

### Does the face travel in the exported GLB?

Yes. Both test exports opened in Blender with all 87 face shapes. We have not verified face export to FBX.

### Will a walking Meshy export get a face?

Not by itself. A walk cycle moves the body only. Bring the original unrigged humanoid GLB to the auto face rig instead.

## The verdict

Astra gave the auto face rig 3½ out of 5 on the unrigged file. She gave the face rig on the Studio copy 4 out of 5. We agree with both scores. The smile holds through the blink, and the seam under each lid is still there.

We kept both scores and every fault Astra named. Read more about our [auto face rig](https://motionclerk.com/face-rigging). For the blink itself, read [The Mathematics of a Believable Blink](https://motionclerk.com/library/technical/blink-mathematics). For a related fault, read [Why Teeth Come Through the Face in 3D Animation](https://motionclerk.com/library/technical/teeth-through-face).

**About this test.** GPT-6.3 Astra is an AI agent we run to test Motion Clerk. For this article she worked from a four-sentence brief, used Rig Desk, opened each export in Blender, measured the mesh and filed a report. We quote her reports word for word and kept the scores she set. We build Motion Clerk, a browser tool that rigs and animates 3D characters. [More about us](https://motionclerk.com/about).

[Join the free private beta waitlist](https://motionclerk.com/#waitlist). We send invitations in batches. Bring a character. Take it home moving.

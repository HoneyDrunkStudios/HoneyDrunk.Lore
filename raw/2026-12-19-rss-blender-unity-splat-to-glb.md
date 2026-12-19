---
source: "https://dev.to/atlasworldmodel/gaussian-splat-to-glb-a-blender-and-unity-pipeline-you-can-script-2hck"
title: "Gaussian splat to GLB: a Blender and Unity pipeline you can script"
author: "Atlas World Model"
date_published: "2026-12-18"
date_clipped: "2026-12-19"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
---

# Gaussian splat to GLB: a Blender and Unity pipeline you can script

A Gaussian splat looks great in a viewer, but game engines, physics and most editing tools want triangles. If you have a splat and need a mesh in Blender or Unity, the conversion is one API call plus some cleanup. I'll use Atlas, the World Labs 3D tool, because its `splats2Mesh` task is documented and returns a plain GLB.

## What you need

- A Gaussian splat as an `.spz` file, uploaded as an Atlas asset (you need its `assetId`).
- An Atlas API key in `WLT_API_KEY`, and the API base URL for your project in `WLT_API_BASE_URL`. The [Atlas quickstart](https://docs.atlas.worldlabs.ai/quickstart) explains how to get a key and make your first request; take the base URL from your project's settings.
- `curl` and `jq`.

Mesh quality starts with the splat. Thin structures (chair legs, wires), glass, sky and poorly covered areas turn into holes or floating blobs after conversion. If the splat is weak there, no mesh setting will fix it.

## Submit the conversion

The task is `POST /api/v2/tasks:splats2Mesh`. The request body takes the splat asset and the texture and decimation options:

```bash
curl --silent --request POST "$WLT_API_BASE_URL/api/v2/tasks:splats2Mesh" \
  --header "WLT-Api-Key: $WLT_API_KEY" \
  --header "Idempotency-Key: mesh-job-001" \
  --header "Content-Type: application/json" \
  --data '{
    "splatAsset": { "assetId": "asset_your_splat_id" },
    "textureMode": "image_texture",
    "textureSize": 4096,
    "targetFaces": 500000
  }' | tee op.json | jq -r '.id'
```

Send an `Idempotency-Key` header with each submission, as the API reference's own example does, and reuse the same key when you retry a request. The response is an operation with `done: false`.

## The options that decide quality

| Option | Values | Default | Effect |
| --- | --- | --- | --- |
| `textureMode` | `image_texture`, `vertex_color`, `none` | `image_texture` | UV texture atlas, baked per-vertex colors, or bare geometry |
| `textureSize` | 1 to 8192 | 4096 | Atlas width and height in pixels (`image_texture` only) |
| `targetFaces` | integer, 1 or more | not set | Decimates to at most this many faces. A value above the extracted count does nothing |
| `colliderBoxes` | options object | not set | Upright boxes for collision, returned as a second GLB |
| `orientedBoundingBox` | box in Three.js coordinates | whole scene | Meshes only the region inside the box |

How I'd choose:

- **Start with the 4096 default** and go to 8192 only for assets seen up close. A blurry texture usually means the texture is too small for the area covered, so mesh a smaller region before raising the size.
- **Use `vertex_color` for previews or if you plan to retopologize and bake your own textures.** It needs no UVs, but color detail is limited by vertex density.
- **Set `targetFaces` to your engine budget.** A lower count is also much easier to clean up in Blender. You can request a denser mesh later for final renders.
- **Crop with `orientedBoundingBox`** instead of deleting sky and distant background by hand.

## Wait for the result

Poll the operation until `done` is true. It is the only terminal signal, and a finished operation holds either `response` or `error`:

```bash
OP_ID=$(jq -r '.id' op.json)

for i in $(seq 1 90); do
  curl --silent "$WLT_API_BASE_URL/api/v2/operations/$OP_ID" \
    --header "WLT-Api-Key: $WLT_API_KEY" > op.json
  [ "$(jq -r '.done' op.json)" = "true" ] && break
  sleep 10
done
[ "$(jq -r '.done' op.json)" = "true" ] || { echo "timed out after 15 minutes"; exit 1; }

jq -e '.error == null' op.json > /dev/null || { jq '.error' op.json; exit 1; }
curl --silent --location --output scene.glb "$(jq -r '.response.mesh.url' op.json)"
```

The operations endpoint also takes a `wait` query parameter that blocks until the operation finishes, up to a server cap. Polling is steadier for long jobs. Output URLs from tasks are valid for 24 hours, so download right away or keep the asset ID and ask for a new read link later.

The response can also include `colliderBoxes` (a second GLB with one node per box, in the same coordinates as the mesh) and `anchorPositions`.

## Import into Blender

1. File, Import, glTF 2.0 (.glb/.gltf), then pick `scene.glb`.
2. Switch to Material Preview and check that the texture atlas is assigned.
3. If you asked for collider boxes, import that GLB as well. It lines up with the mesh without moving anything.

glTF is Y-up and Atlas outputs use the OpenGL/Three.js right-up-back convention, so meshes normally arrive upright. If a scene is flipped, fix it once on the root object instead of rotating pieces. The [step-by-step Blender export walkthrough](https://atlasworldmodel.com/blog/export-atlas-worlds-to-blender) covers the other routes into Blender, including the Atlas add-on.

## Import into Unity

To import GLB in Unity, use [Unity glTFast](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.0/manual/index.html), which supports the full glTF 2.0 specification.

1. Add `com.unity.cloud.gltfast` from the Package Manager.
2. Drag `scene.glb` into Assets. glTFast imports it as a prefab with meshes and materials.
3. Drop the prefab into the scene and compare its size against a 1-unit cube.
4. For collision, add a Mesh Collider to the mesh, or import the collider boxes GLB and add Box Colliders to its nodes. The boxes stay upright and rotate only around the vertical axis, so they suit walls, floors and furniture blocking, not exact collision.

Scale needs a check. Measure a known object such as a door (roughly 2 m) and scale the root if needed.

## Fix the usual mesh problems

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Holes in thin parts | Chair legs, wires and railings reconstruct poorly | Add views of those parts and rebuild the splat, or model them by hand |
| Floating blobs | Sky or poorly covered regions | Crop with `orientedBoundingBox`, then delete loose pieces in Blender |
| Blurry texture | Atlas too small for the area covered | Raise `textureSize`, or mesh a smaller region |
| Engine slows down | Too many faces | Lower `targetFaces` |

## Cost check

Per the Atlas API pricing table in the World Labs console (checked November 2026), mesh export costs 500 credits per world at 1,000 credits per dollar, so about $0.50. Prices change. Check the console before you budget a batch run.

## When to skip the mesh

Keep the splat when visual quality is the goal. Meshes derived from splats inherit the splat's weak spots, so use them where you need collision, editable geometry or an engine that can't render splats. If you want the options above explained with the full parameter list, the [splat-to-mesh options reference](https://atlasworldmodel.com/tools/splat-to-mesh) on my independent Atlas guide site has them, along with an Unreal import section. I run that site, and it isn't affiliated with World Labs.

The official [splats2Mesh API reference](https://docs.atlas.worldlabs.ai/api-reference/splats2-mesh) is the source of truth for field names and limits.

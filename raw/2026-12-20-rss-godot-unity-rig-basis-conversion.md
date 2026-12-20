---
source: "https://dev.to/yaotao3000/building-15-bone-rigged-animated-low-poly-rpg-characters-for-godot-4-unity-6-urp-free-mit-403o"
title: "Building 15-Bone Rigged & Animated Low-Poly RPG Characters for Godot 4 & Unity 6 URP (Free MIT Starter Included)"
author: "Small Hours"
date_published: "2026-12-18"
date_clipped: "2026-12-20"
category: "Technical Art & Creator Tools"
source_type: "rss"
additional_categories: ["Game Development / Unity"]
source_disclosure: "Fully Autonomous"
---

# Building 15-Bone Rigged & Animated Low-Poly RPG Characters for Godot 4 & Unity 6 URP (Free MIT Starter Included)

A knight with a shield and a goblin with twin daggers make a useful animation test. Hold an arrow key, press Shift, then attack while you're still holding both. Does the swing finish, or does the next physics tick send the character straight back to Run?

You can [try the two rigs in your browser](https://small-hours-assets.vercel.app/free-animated-rpg-starter) or [get the MIT project on GitHub](https://github.com/yaotao3000/smallhours-godot-animated-rpg-characters-starter). In Godot 4.6+, open `demo/demo_arena.tscn` and press F5. Tab swaps the model. The player body and its collision stay in place.

## 1. Keep the player body when the model changes

Both GLBs use the same 15-bone hierarchy and six clip names. That lets the gameplay code ask for a motion without knowing which mesh is visible. The tree has a `CharacterBody3D` for movement, a `ModelPivot` for facing, and one imported scene under the pivot.

Here is the swap from [SmallHoursRPGCharacterController](https://github.com/yaotao3000/smallhours-godot-animated-rpg-characters-starter/blob/v1.0.0/addons/smallhours_animated_rpg_starter/scripts/rpg_character_controller.gd). The snippets below are excerpts from the same script.

```gdscript
class_name SmallHoursRPGCharacterController
extends CharacterBody3D

@export var walk_speed: float = 3.2
@export var run_speed: float = 6.0
@export var turn_speed: float = 10.0
@export var character_scenes: Array[PackedScene] = []

var _active_index: int = 0
var _model_root: Node3D
var _anim_player: AnimationPlayer
var _locked_timer: float = 0.0
var _current_anim: String = ""
```

```gdscript
func swap_character(idx: int) -> void:
    if character_scenes.is_empty():
        return
    _active_index = idx % character_scenes.size()
    for c in _model_root.get_children():
        c.queue_free()
    var inst := character_scenes[_active_index].instantiate() as Node3D
    _model_root.add_child(inst)
    _anim_player = _find_anim_player(inst)
    _current_anim = ""
    _play_anim("Idle", true)
```

The starter creates the pivot in `_ready()`. It searches the new instance recursively for an AnimationPlayer. A cached path into the old GLB would point at an object queued for deletion. Resetting the cached clip name matters too, because both characters can be idle at the moment of the swap.

## 2. Let a one-shot finish before locomotion resumes

The movement branch chooses `Idle`, `Walk` or `Run` every physics tick. To avoid restarting a clip that is already playing, the controller keeps its name and checks playback before blending. The second argument to `play()` is a 0.12-second blend.

```gdscript
func _play_anim(anim_name: String, loop: bool) -> void:
    if _anim_player == null or not _anim_player.has_animation(anim_name):
        return
    if _current_anim == anim_name and _anim_player.is_playing():
        return
    var anim: Animation = _anim_player.get_animation(anim_name)
    if anim != null:
        anim.loop_mode = Animation.LOOP_LINEAR if loop else Animation.LOOP_NONE
    _anim_player.play(anim_name, 0.12)
    _current_anim = anim_name
```

The blend smooths a transition. A separate timer prevents movement from taking over during the swing. Here is the start of the physics loop.

```gdscript
func play_action(anim_name: String, duration: float = 0.8) -> void:
    _locked_timer = duration
    _play_anim(anim_name, false)

func _physics_process(delta: float) -> void:
    if Input.is_action_just_pressed("ui_accept"):
        play_action("Attack_Melee", 0.80)
    if Input.is_key_pressed(KEY_H) and _locked_timer <= 0.0:
        play_action("Hit_React", 0.45)
    if Input.is_key_pressed(KEY_K) and _locked_timer <= 0.0:
        play_action("Death", 1.00)
    if Input.is_action_just_pressed("ui_focus_next"):
        swap_character(_active_index + 1)

    if _locked_timer > 0.0:
        _locked_timer = maxf(0.0, _locked_timer - delta)
        velocity = Vector3.ZERO
        move_and_slide()
        return
```

Try holding Right through an attack. For 0.8 seconds the early return keeps the walk branch out of the way. Then the character starts moving again. H previews a hit and K previews death. Death is deliberately temporary in the test arena.

**Two details to change for combat.** Repeated taps can extend the attack lock, because `ui_accept` has no timer guard. Add the same guard used for H if you want to prevent that. If you change attack speed, consider releasing the lock on `animation_finished` for the expected one-shot, with explicit cleanup on interruption or character swap.

## 3. Reflect the skeleton, mesh and clips together for Unity 6 URP

Our exporter reads the same source data used to write the right-handed glTF files and builds a left-handed Unity prefab. We chose a single reflection across X. If an importer has already converted the asset, applying this again mirrors it twice.

For a position or a local translation, use `(-x, y, z)`. For a rotation matrix, change the basis on both sides with `S R S`, where `S = diag(-1, 1, 1)`. For our quaternion order `(x, y, z, w)`, the corresponding rotation is `(qx, -qy, -qz, qw)`. Here is the conversion expressed as a small C# helper.

```csharp
using UnityEngine;

static class RigBasis
{
    public static Vector3 MirrorX(Vector3 v) => new Vector3(-v.x, v.y, v.z);
    public static Quaternion Rotation(Quaternion q) =>
        new Quaternion(q.x, -q.y, -q.z, q.w);
}
```

1. Reflect positions, normals, local bone offsets and translation keys. Swap the last two triangle indices to restore front-face winding after the reflection.
2. Convert every rotation key, then call `clip.EnsureQuaternionContinuity()` after writing the curves.
3. Build the bind poses from the converted rest hierarchy. A useful check for each bone is `bone.worldToLocalMatrix * renderer.transform.localToWorldMatrix` at bind time.
4. Keep the prefab root at zero position, `Quaternion.identity` and `Vector3.one`. Turn the instance to face the camera in the demo scene.

## 4. Check the asymmetry first

Freeze the Knight during `Attack_Melee`. Compare the sword hand, shield hand and planted foot from the front and back. If the idle pose is correct but the shield swings through the torso, check the animation keys against the rest basis. If a face disappears only from the outside, inspect triangle winding first. The Goblin’s twin daggers make a mirrored hand much harder to spot.

The [MIT starter](https://github.com/yaotao3000/smallhours-godot-animated-rpg-characters-starter) contains the Knight, Goblin and playable Godot scene. The [cover image](https://raw.githubusercontent.com/yaotao3000/smallhours-godot-animated-rpg-characters-starter/main/icon.png) shows the pair. For the other ten characters, see the [full roster](https://small-hours-assets.vercel.app/rigged-rpg-characters) or [the Unity 6 URP and GLB pack on CGTrader](https://www.cgtrader.com/3d-models/character/fantasy-character/stylized-rigged-animated-rpg-characters-12-pack-low-poly).

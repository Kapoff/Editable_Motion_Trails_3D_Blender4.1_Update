# 06 Diagnosis A - Blender 5.2.5 LTS (pose-bone trail, handle edit, playback)

File: motion_trail_3D_B41_FIXED.py. Read-only diagnosis, nothing applied.
Test scripts (scratchpad): `C:\Users\alexe\AppData\Local\Temp\claude\s\757277609602\scratchpad\t1.py` (headless API check), `t3.py`/`t3b.py`/`t3c.py`/`t3d.py`/`t3e.py`/`t3f.py` (GUI Blender 5.2 sims: activate trail, move ctrl objects, read fcurves back).

## Method summary
- t1 (headless): armature + keyed pose bone, every add-on API call on it. All OK: `action_fcurves_find('pose.bones["Bone"].location',i)` finds fcurves, `IndirectChannel.exists()` True, `fc.group.name == "Bone"`, `action_group_channels(act,"Bone")` works, `keyframe_points`, `evaluate`, `lock`, `hide`, `update()`, handle writes all work. Action has 1 layer / 1 KEYFRAME strip / 1 slot (`OBArmature`). Pose bone `location` write + `fc.update()` + `frame_set` re-poses correctly. `tool_settings.lock_object_mode` still exists in 5.2.
- t3* (GUI sim, real depsgraph handler + draw callback): `pose.motion_trail_begin_tag` on a keyed bone (POSE mode) and on an object. 24 ctrl empties built in both. Sim notes: harness must register `bpy.context.preferences.addons.new().module = <module name>` or `render_identity` raises KeyError (line 4526, `MotionTrailPreferences.bl_idname`); that was a harness artifact, not a user bug (as long as add-on is installed normally).

## (1) Pose-bone trail: drag does not change trail/animation
Root cause: **UNKNOWN for co/cube; LIKELY same as (2) for sphere handles.**
- NOT reproduced for cube (co) ctrl: in POSE mode, click-select via `view3d.select` on the cube (mode switches to OBJECT with armature staying in POSE, as designed by `lock_object_mode=False` at line 6606), `transform.translate` -> bone fcurve key `co` written (loc Y 1.0 -> 4.0), trail follows. Also left-handle drag with ALIGNED handles writes (4.0 -> 6.0). So the 5.x slotted-action shim, IndirectChannel (1990-2007), IndirectAction, IndirectPoseBone, data-path prefix (6609-6616), `deref_channels` (1178), `write_controls_to_channels` (5347+) all work on 5.2 for a simple bone.
- Sphere handles (left/right) on keys with default handle type AUTO_CLAMPED: write gated by `is_handle_type_editable` (851) at 5395 (left), 5476 (right), rotation 5699, 5823 -> silently ignored. Identical to (2). Default new-key handle type is AUTO_CLAMPED (`preferences.edit.keyframe_new_handle_type`), checked in 5.2.
- Candidates for cube-co failure not tested/able to test: bone with parent/Connected (F-07, location greyed so keys not on `location`, trail shows identity/odd path), keys only on rotation (trail shows "extra" identity path), bone name shared by two armatures with same Action (shim returns first slot match, see below), bone whose ctrls got the wrong axes. "Odd extra elements" = most likely identity/tracking path (render_identity 4526) + hidden-then-shown time ctrls; cannot confirm without screenshot.
- Real, minor defect found: `action_fcurves_find` (51-59) ignores the object's slot ("first slot with a match wins", shortcut noted in code). Wrong curve if one Action has 2+ slots with same data_path (two armatures sharing action, or bone "Bone" on different objects).

Patch (defensive, optional; callers pass no slot, so thread object slot via IndirectChannel or just prefer the active slot of the active object):
```
-def action_fcurves_find(action, data_path, index=0):
+def action_fcurves_find(action, data_path, index=0, slot=None):
     if hasattr(action, 'fcurves'):
         return action.fcurves.find(data_path, index=index)
-    for bag in _action_bags(action):
+    for bag in _action_bags(action, slot):
...
-def _action_bags(action):
+def _action_bags(action, slot=None):
     for layer in getattr(action, 'layers', ()):
         for strip in layer.strips:
             if strip.type == 'KEYFRAME':
-                yield from strip.channelbags
+                if slot is None: yield from strip.channelbags
+                else:
+                    b = strip.channelbag(slot)
+                    if b: yield b
```
and `IndirectChannel.deref/exists` pass `bpy.data.objects[obj].animation_data.action_slot` (needs object name in IndirectChannel ctor: 6489-6543 call sites).
Difficulty 3, risk low-medium (touch all 40ish IndirectChannel ctor calls; default None keeps old behavior).

## (2) Object trails: cube can't rotate, green tangent handles can't be edited
Root cause: **CERTAIN (handles); LIKELY (cube rotation = same family or rotation-channel mismatch).**
- Handles: add-on writes handle value only if `handle_*_type in {'FREE','ALIGNED'}` (`is_handle_type_editable`, 851-852; uses 5395, 5476, 5497, 5563 (dead `if False` block 5489), 5699, 5823). New keys are AUTO_CLAMPED -> write skipped, ctrl snaps back (calculate_control_worlds). Confirmed in sim: after switching keys to ALIGNED, handle drags write correctly; AUTO_CLAMPED -> `handle_left` value unchanged after the add-on tries to write (also t1: value written to AUTO_CLAMPED handle is reverted by `update()`).
- Cube (co) rotate: in ROTATION trail mode a cube ctrl rotate via `transform.rotate` DID write `rotation_euler` key (0.6 -> 0.1, co write at 5766 is not handle-gated), even with AUTO_CLAMPED. So cube "can't rotate" is not an API break. Likely: (a) trail is in LOCATION mode (rotation ctrl only meaningful in ROTATION mode, per-trail `trail_mode`, 7225), (b) object `rotation_mode` != channel type keyed (e.g. keys on quaternion, object euler -> `self.channels_rotation[rotation_mode]` has Nones), (c) rotation handles = same AUTO issue as above.
- Dead code: `update_control_handle_hide` returns at 3559 (before body) - the commented "unfinished" auto hide.

Patch (B-5 / F-14 auto-free): add helper near 851 and use at the 4 gates.
```
 def is_handle_type_editable(handle_type):
     return handle_type in {'FREE','ALIGNED'}
+def make_handle_editable(key, side):
+    # AUTO/AUTO_CLAMPED -> ALIGNED (Blender graph editor does the same on drag), VECTOR -> FREE
+    t = getattr(key, 'handle_%s_type' % side)
+    if t in {'AUTO','AUTO_CLAMPED'}:
+        key.handle_left_type = key.handle_right_type = 'ALIGNED'
+    elif t == 'VECTOR':
+        setattr(key, 'handle_%s_type' % side, 'FREE')
+    return True
```
```
-                        if is_handle_type_editable(key.handle_left_type):
+                        if make_handle_editable(key,'left'):      # 5395, 5699
-                        if is_handle_type_editable(key.handle_right_type):
+                        if make_handle_editable(key,'right'):     # 5476, 5823
```
Run it only when ctrl is being moved (those code paths already are per updated_object). Optionally gate behind a new pref `auto_free_handles` default True.
Caveat: changes handle type permanently on dragged keys (same as graph editor); with ALIGNED, `align_right_handle/left_handle` (853-891) then keep tangent. Difficulty 2, risk low.

## (3) End handle drag during playback: no path update + laggy
Root cause: **LIKELY (lag); (no-update) = same as (2) when handle auto, NOT reproduced otherwise.**
- Sim (object, ALIGNED keys, 30 frames): dragging the last key's right handle during playback DID write fcurve (handle_right z 0 -> 2.0, trail followed) with both "increased" prefs on and off. So no-update on 5.2 = AUTO handle gate (2).
- Lag source: `draw_callback_px` 3912-3921 while `is_animation_playing`, both prefs default True (7301-7302; names/descriptions of the two props are swapped):
  - 3917 `self.target.id_data.location = self.target.id_data.location` inside a draw callback forces a depsgraph update every redraw -> `depsgraph_update_post` -> `root_trail_ordered_callback` (244) -> `scene_update` (3669) -> `validate_trail` + `process_trail_updates` each time (2x validate per redraw).
  - 3921 `read_sample_points` (5095, 1202) re-evaluates every channel on every frame of the preview range in pure Python every redraw (+ `calculate_control_worlds`). Cost O(frames x channels) per redraw.
  - Measured (30 frames, tiny scene): hacks ON ~110 draw+scene_update calls/s, ~1.8 ms/draw; OFF ~25 draws/s, 0 scene_update during idle playback. Scales linearly with preview range and rig complexity; on a real rig the forced depsgraph update (full pose eval) dominates -> lag; dragging a ctrl while playing queues transform modal + frame change + forced update.
Patch (minimal, throttle + default off):
```
-    increased_fcurve_update_while_playing : BoolProperty(..., default=True, ...)   # 7301
-    increased_ctrl_update_while_playing : BoolProperty(..., default=True, ...)     # 7302
+    ... default=False ...
```
and in 3912-3921 throttle:
```
                     if  bpy.context.screen.is_animation_playing:
+                        now = time.perf_counter()
+                        if now - getattr(self,'_last_play_sync',0) < 0.1: pass   # 10 Hz max
+                        else:
+                            self._last_play_sync = now
                         if  settings.increased_ctrl_update_while_playing:
                             self.target.id_data.location = self.target.id_data.location
                         if settings.increased_fcurve_update_while_playing:
                             self.read_sample_points()
```
(indent bodies under the else). Better long term: drop 3917 and call `read_sample_points` only on frame change/fcurve change; use `bpy.app.timers` instead of draw.
Difficulty 2 (throttle/default) to 4 (proper event-driven refactor), risk low (throttle), medium (refactor).

## Not checked
Real mouse drag (modal transform + playback) interplay, parent/Connected bones, rotation-mode bone trails, relative-parent root keys (`action_group_channels` 3115/3186/3305, KeyError if group missing), multi-slot actions, user's actual .blend. Sim used `ALIGNED` handles; hard-coded harness differs from true interactive input events.

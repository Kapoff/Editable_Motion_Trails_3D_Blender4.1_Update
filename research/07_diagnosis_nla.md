# 07 Diagnosis: NLA-only rig, trail creation (Blender 5.2.5)

## Verdict
Root cause of "many windows open/close, no trail": UNKNOWN. Not reproduced. Add-on code path does not open windows.

## Repro done
- Headless (`-b`): armature + bone, 2 actions as NLA strips (REPLACE + ADD, influence .5), no active action. Replayed invoke_trail logic, frame_set loop, keyframe_insert on bone, root-empty keyframe_insert + convert_to_samples (shim). No exception, hang, crash.
- GUI (`blender.exe`, timer-driven, add-on loaded, `pose.motion_trail_begin_tag` INVOKE_DEFAULT with VIEW_3D override): returns FINISHED, 1 window the whole time, 1 active trail, no exception, no crash, no loop. Scripts: scratchpad `nla.py`, `gui.py`.
- First GUI run had a KeyError `context.preferences.addons[...]` in render_identity (line ~4535): harness artifact (module not registered as add-on), not a user bug.

## What actually happens with NLA-only (certain)
- Line 2581-2585 `invoke_trail`: `animation_data.action` is None -> creates empty `bpy.data.actions.new('Action')` and assigns it on top of the NLA stack. Side effects: empty action, no slot until first key insert; stray action with `Action` name every attempt (orphans accumulate on repeated attempts).
- Line 6489-6509 `init_motion_trail`: channels looked up in that empty action -> `action_fcurves_find` returns None (shim line 51) -> no keys, flat trail (point) from `get_target_default_value` (line 6045). So "no trail results" is expected: trail only edits keys of the active action, ignores NLA.
- Line 5268 modal: `animation_data.action != self.action` disposes the trail if the action changes.
- Samples (6717) use frame_set + `target.matrix`, so NLA is evaluated fine; the problem is only the key/channel source.

## No window-opening code
- Grep: no subprocess, os.system, startfile, wm.window_new, screen.userpref_show, area.* ops.
- Only dialog: line 2532 `wm.invoke_props_dialog` when `use_preview_range` False (single dialog, then 2589 sets it True).
- Line 2594 `bpy.ops.pose.custom_motion_trail_end_tag('INVOKE_DEFAULT')` fires once per bone in execute loop (2543-2552).
- Window loop therefore likely external: crash+relaunch (Windows Error Reporting / launcher / crash recovery) or the user's specific rig/file (constraints, drivers, many bones, huge preview range -> long frame_set loop 6708 and 3130/3207 per frame, UI freeze looks like "windows"). Ask user for: Blender crash log (`%TEMP%\<file>.crash.txt`), preview range length, whether multiple bones selected, console output.
- Possible unobserved factor: my rig had no constraints/drivers/parents; unlikely but not excluded.

## Minimal safe fix (guard; likely, not proven to cure the user's loop)
In `POSE_OT_MotionTrailBeginTag.invoke_trail` (line ~2581) and its two callers (2551, 2569):

```diff
     def invoke_trail(self,context):
         animation_data = context.active_object.animation_data
+        if animation_data and not animation_data.action and len(animation_data.nla_tracks) > 0:
+            self.report({'WARNING'}, "Motion Trail: animation comes only from NLA (no active action). Not supported yet; push down/bake to an action first.")
+            return False
         if not animation_data:
             animation_data = context.active_object.animation_data_create()
```
```diff
-                    self.invoke_trail(context)
-                    print_time('trail activated for bone: ' + target.name)
+                    if self.invoke_trail(context) is False:
+                        continue
+                    print_time('trail activated for bone: ' + target.name)
```
Same `added=True` ordering fix: move `added = True` after the guard (both pose and object branches, lines 2547 and 2565).
Difficulty: trivial (~8 lines). Risk: low; only changes behavior when action is None and NLA tracks exist (previously produced a useless flat trail). Edge: objects with only empty NLA tracks still pass. Does not handle tweak mode (`use_tweak_mode` makes `action` the tweaked strip action, trail then edits that strip action, probably ok).

## Head/tail option for pose-bone trails
- Today trail samples bone head only: `calculate_parent_matrix_cache` line 6717 (`matrix_world @ target.matrix @ matrix_basis.inverted()`), tracking/sample pts come from `location` fcurves (read_sample_points 1210, 5104) i.e. head-relative; controls = fcurve keys of `location`.
- Head/tail already exists only in `POSE_OT_PathToMesh` (2447-2482): `tail=(0,bone.length,0)`, lerp by `head_to_tail`, `obj_matrix @ bone.matrix @ head_tail`.
- Display-only tail trail: medium-easy (~30-50 lines). Offset the rendered sample positions by `matrix @ Vector((0, length*mu, 0))` per frame in render paths (4394 render_sampled_points, 5047 render_nonrelative, 4749 render_relative) plus a per-frame cache from the frame_set loop at 6708. Editing controls at the tail: hard (keys are head `location`; needs inverse offset incl. rotation dependence, breaks dependency/relative-parent caches 3097-3250). Recommend display-only first.

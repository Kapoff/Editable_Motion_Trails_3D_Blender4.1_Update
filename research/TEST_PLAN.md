
## Wave 1

Install: copy `motion_trail_3D_B41_FIXED.py` to the Blender 5.2 `scripts\addons` folder, enable "Motion Trail 3D". Open Window > Toggle System Console before every test.

### W1-1 Console ReferenceError spam (#62)
tested headless: partial (handler removal and unregister cleanup yes; real undo-in-GUI no)
1. New scene, default cube. Insert location keys at frame 1 and 30 (select cube, hover viewport, press I).
2. Set preview range 1-30. In viewport press N, Motion Trail tab, start trail on the cube.
3. Press Ctrl+Z several times until the trail disappears (undo past trail start), then Ctrl+Shift+Z once or twice.
4. Edit > Preferences > Add-ons: disable "Motion Trail 3D".
5. Move the mouse over the 3D viewport, orbit, scrub the timeline for 10 seconds.
Expected: console shows no `ReferenceError: StructRNA of type POSE_OT_CustomMotionTrail has been removed`. After step 4 no trail drawing remains.
Failure: the ReferenceError line repeats in the console on every redraw, in step 3 or after step 4.

### W1-2 Undo after deleting a trail regenerates orphan empties (#63)
tested headless: partial (orphan cleanup function yes; GUI undo sequence no)
1. Cube with location keys at 1, 15, 30. Start trail (as W1-1 steps 1-2).
2. End the trail (deactivate button, or Esc). Control empties and the `<name> trail3D` collection disappear from the Outliner.
3. Press Ctrl+Z once.
4. Look at the Outliner (Blender File view, or View Layer).
Expected: no `Cube trail3D` collection and no `trailctrl__*` / `*.motion_trail_root` empties remain after the undo (they are removed right after the undo). Starting a new trail on the cube afterwards works and leaves exactly one `Cube trail3D` collection.
Failure: `Cube trail3D` collection with trailctrl__Cube empties is back in the Outliner and nothing owns it; viewport shows stray empties.
Also check: save the file with an orphan present (old build), reopen: orphans are removed on load.

### W1-3 AttributeError 'NoneType' has no attribute 'action' (#64)
tested headless: no (needs viewport operator context). Code path checked by reading only.
1. Scene with two objects: Cube with location keys, Cone with NO animation at all.
2. Select Cube, start the trail from the panel, then immediately (before releasing/while the trail starts) have Cone as the active object: easiest repro is select both objects, make Cone active (Ctrl+click Cone last), Cube also selected, and press the begin-trail button.
3. Watch the console and the status bar.
Expected: no Python traceback. Either a trail starts for each animated target, or a warning "Motion Trail: active object has no animation, cannot start trail" appears. No `trailctrl__*` empties or `* trail3D` collection are left behind for the failed target.
Failure: traceback `AttributeError: 'NoneType' object has no attribute 'action'` pointing at init_motion_trail, or leftover empties in the Outliner.

### W1-4 Handle drag during playback (#65)
tested headless: no (needs viewport and playback).
1. Cube with location keys at frames 1, 20, 40 (more than 2 keys). Preview range 1-40. Start a trail.
2. Press Space to play the animation (loops).
3. While playing, click and drag a green handle (or key sphere) of the trail.
Expected: playback pauses as soon as the drag starts; the trail curve follows the mouse live while dragging, and the new shape stays after release.
Failure: playback keeps running and the trail only updates on release or when the loop restarts; or the drag stutters badly.
Note: playback does not resume automatically, press Space to resume.

## Wave 2

Install as in Wave 1. Open Window > Toggle System Console. Blender 5.2.

### W2-1 Pose-bone keyframe handles missing / ctrl drag does not write (#66, #67)
tested headless: partial. Single-slot bone trails (default armature, child bone, offset+rotated armature) already worked in GUI-sim before the change: 24 ctrls, co drag writes. Only the multi-slot case was fixed and verified in sim; the user's own file is NOT reproduced.
Setup A (multi-slot, the fixed case):
1. Add armature "Armature" (bone "Bone"), pose mode, key Bone location at frames 1, 10, 20, 30 (different values).
2. Object mode, add a second armature, name it "Arm2". Open Dope Sheet > Action Editor, assign the SAME action to Arm2 (this creates a second slot "OBArm2"). In pose mode key Arm2 "Bone" location at 1, 10, 20, 30 with clearly different values (e.g. X + 10).
3. Preview range 1-30. Select Arm2 bone "Bone" in pose mode, start the trail.
Expected: key cubes sit on Arm2's own path (X + 10). Drag a cube: Arm2's bone follows and its trail updates; Armature's bone is unchanged.
Failure: cubes lie on Armature's path, or dragging moves the empty but Arm2 animation does not change and the empty snaps back.
Setup B (plain single bone, regression): one armature, bone keyed at 1, 10, 20, 30 on location (and rotation/scale if you like). Start trail in pose mode. Expected: per key one cube plus two sphere handles. Drag a cube: bone and trail follow. Drag a sphere handle: tangent changes (handle type becomes Aligned). If this fails in your real file, note: armature name, number of slots (Action Editor slot dropdown), whether bone is Connected, and send the console text.

### W2-2 Pose bone with empty active action plus NLA strips (#68)
tested headless: yes (GUI-sim, begin tag operator).
1. Armature with a keyed action. Push it down to an NLA strip (Action Editor > Push Down). Assign a new empty action to the armature (Action Editor > New), or leave the empty action that appears.
2. Select the bone in pose mode, press the begin-trail button.
Expected: status bar/console warning "Motion Trail: animation comes only from NLA (no keyed active action). Not supported yet; push down/bake to an action first." No trail, no stray control empties.
Failure: trail starts but shows only the preview line with no handles/controls.
Workaround: select the strip, Tab (tweak mode), start the trail, edit, Tab out.

### W2-3 Rotation trail mode and compatibility dropdown (#69)
tested headless: partial (GUI-sim): rotation-mode ctrl positions/rotations match the bone at each key (quaternion, Euler bone, Euler object) and a rotate on a cube writes the rotation fcurves. Not reproduced.
Notes: the Rotation Compatibility dropdown only affects what is written while dragging a rotation control (180 degree unwinding vs neighbours); it does not change display. So changing it with no drag shows no effect by design.
1. Bone (or object) with rotation keys at 1, 10, 20, 30 (about 0.8 rad apart). Set Trail mode to Rotation.
2. Rotate a cube control with R, add a full turn past 180 degrees, finish.
3. Change dropdown to Extended and repeat on another key.
Expected: Co Compatible keeps the written value within 180 degrees of the previous key; Extended does not. Trail arrows sit on the bone at each key.
Failure: arrows are offset or rotated differently from the bone at the key frame (send screenshot, rotation mode, parent/constraints of the bone).

### W2-4 Start/end cube move does not move deform bone for G (#71)
tested headless: yes (GUI-sim) for a same-armature Copy Location follower; follower moved with the rig bone. Not reproduced, likely rig-side.
1. Armature with bone "Bone" keyed (location) and a bone "DEF" with Copy Location (World Space) targeting "Bone". Start the trail on "Bone".
2. Drag a key cube (G) in the viewport.
Expected: Bone and DEF both move, immediately.
Failure: only Bone moves. Then check the real rig: constraint spaces, whether the deform skeleton is a separate armature object, drivers, and whether it follows after changing frame once (depsgraph issue) or never.


## Wave 3

### W3-1 Hide non-editable handles (#12, 00def3f)
tested headless: yes (GUI-sim): 8 handles, 2 visible after hiding Auto ones, 8 restored.
1. Bone or object with 3 keys whose handle types are Auto Clamped or Vector. Start a trail.
2. Panel: tick "Hide non-editable handles".
Expected: handle spheres of Auto/Vector keys disappear; Aligned/Free handles stay. Untick: all return.
Failure: handles stay, or show_handles off still shows handles after untick.

### W3-2 Control filter (#2, aa5ac27)
tested headless: yes: selected-only 3 of 30, near frame 20 range 2 gave 5, All restores; key data unchanged.
1. Dense keys (30+). Start trail. Panel: Control Filter = Selected Keys.
2. Select a few keys in Graph Editor/Dope Sheet.
Expected: only controls of selected keys visible. Set Near Current Frame, range 10, scrub: controls follow frame. All restores everything.
Failure: controls missing after returning to All, or keys modified.

### W3-3 Lock time with value (#3, 447c70c)
tested headless: yes: lock on gives value-only change; lock off retimes 10 to 14.
1. Trail with time controls visible. Tick "Lock time with value" (default on).
2. Drag a value cube.
Expected: key frame does not shift. Untick, drag same cube and a time control: time changes.
Failure: key retimes with lock on.

### W3-4 Extras overlay warning (#16, e5d4eaa)
tested headless: yes (handle auto-convert); warning label not visually checked.
1. Start trail. Viewport Overlays > Extras off.
Expected: panel shows "Overlays > Extras is off: controls hidden." Turn Extras on: warning gone, controls visible.
2. Drag an Auto Clamped handle: type becomes Aligned.
Failure: no warning, or handle does not drag.

### W3-5 Connected bone warning (#17, b7839c7)
tested headless: no (label only).
1. Armature, child bone with Connected on. Select it in pose mode, open panel.
Expected: warning label about connected bone. Disconnect in Edit mode: warning gone.
Failure: no label.

### W3-6 Tooltips and icons (#15, 0edcdbf)
tested headless: yes (icon names validated at register).
1. Hover each panel button and checkbox.
Expected: sensible tooltip text, no blank icons. Failure: missing tooltip or empty icon box.

### W3-7 Re-init trails after load (#20, d97df09)
tested headless: yes: save/load leaves stale entries, Re-init restored 2 trails (object and bone).
1. Start trail on an object and on a bone. Save, reopen file.
2. Open panel: "Re-init Trails" button appears. Click it.
Expected: both trails drawn again with controls. You can also start a new trail on a target with a stale entry without it being blocked.
Failure: no button, trails missing after click, or begin refuses.

### W3-8 Insert Key button (#25, 629f2e2)
tested headless: yes: poll false without trail, keys 4 to 5 after insert, control empties updated.
1. Start trail on a target. Move to a frame with no key.
2. Click the key icon next to the path-to-mesh button.
Expected: key at current frame on target, new controls appear, path unchanged. Without an active trail the button is disabled.
Failure: no key, or controls not updated until frame change.

### W3-9 Verification-only issues (#1, #4, #18, #21, #23)
tested headless: partial.
- #1: after dragging controls, controls have no animation_data (checked headless). GUI: Outliner Blender File > Actions shows no new Action.
- #4: delete a control empty in the viewport (X). Expected: trail keeps working, pool rebuilt, no console traceback.
- #18: with a time control, right drag raises time, left drag lowers it (checked headless).
- #21: Empty targets work headless. Still needs GUI for F-05, F-13, F-20.
- #23: edit an fcurve in Graph Editor, insert keyframe, change key type: controls follow (checked headless).
Failure for each: traceback in console or controls out of date.

## Wave 4

### W4-1 Bone tail tracking point (#60, c3aa5cb)
tested headless: yes: tracker world position equals bone tail (error 6e-8). Drawing not visually checked.
1. Armature with an animated bone. Pose mode, select bone, start a trail.
2. Properties > Bone tab > Motion Trail Tracking Points: click the bone-icon button.
3. Scrub the timeline.
Expected: a "bone_tail" tracker path is drawn at the bone tip, following it. Head trail still editable.
Failure: path at head, or traceback. Not done: editable trail at tail.

### W4-2 Smooth trail over range (#70, 5810252)
tested headless: yes: zigzag keys 0,5,0,5,0,5,0, range 5..25, 2 iterations gave 5,3.125,2.5,3.125,5 (range end keys fixed).
1. Object with jagged location keys. Start trail. Set Timeline preview range around the span to smooth.
2. Click the smooth icon (next to the key icon) in the trail panel. Adjust Iterations in the redo panel.
Expected: keys in range smoothed, trail and controls update, keys at range ends unchanged. Ctrl+Z restores.
Failure: controls out of date, keys outside range changed.

### W4-3 Retime from viewport (#57, existing feature)
tested headless: earlier (W3-3, W3-9).
1. Start trail on a key with free handles. Enable "Time Handles" in the panel.
2. Drag a time control along the trail (Lock time with value off for value controls).
Expected: key moves in time, value unchanged, like X move in the Action Editor.
Failure: key value changes, or key does not retime.

### W4-4 Not implemented
- #61: not reproducible; findings commented, awaiting reporter crash log.
- #59: large redesign, not feasible as small diff.

## Wave 5

### W5-1 Linked library object (#29, a2b9c94)
tested headless: yes: linked object gets no trail, no traceback. Warning text not seen.
1. File A: animated Cube, save. File B: Link the Cube (File > Link). Select it, click Motion Trail.
Expected: warning "linked from a library", no trail. Make Library Override, start trail: works.
Failure: traceback or controls created on linked data.

### W5-2 Path To Curve (#33, 2733ee4)
tested headless: yes: 30 points, 0 deviation from object path.
1. Animated object, preview range 1-30. Click the curve icon next to the Path To Mesh icon.
Expected: Bezier curve "path_<name>" through every frame position. Pose mode: select bones, adjust Head Tail in dialog.
Failure: no curve, or curve offset from the path.

### W5-3 Fit Control Size To View (#32, db16688)
tested headless: yes: scale changes with view distance (0.074 to 0.017).
1. Start trail. Zoom in or out. Panel > Fit Control Size To View.
Expected: controls resize to a readable size. Failure: no change or huge/tiny controls.

### W5-4 Stale parent warning (#5, 61a1006)
tested headless: partial: flag set on parent move at idle frame.
1. Parent Cube to an Empty, start trail on Cube. Move the Empty without changing frame.
Expected: Active Trails panel shows "Parent/constraint changed: click refresh". Click the refresh icon: warning clears, trail updates. Scrubbing the timeline with an animated parent must not show the warning.
Failure: no warning, warning stays after refresh, or warning on scrub. Pose bone parent edits are not detected.

### W5-5 Control hardening (#6, a4cf30e)
tested headless: partial: constraint removed from control.
1. Start trail. Add a constraint to a control empty, then Ctrl+P it to another object.
Expected: constraint removed, control back under the trail root, console note, trail still correct.
Failure: constraint or parent remains.

### W5-6 Not implemented
- #26, #27, #28: GUI-test only, no change (see issue comments).
- #30 loop-key, #31 sub-frame samples: too large, skipped.

## Wave 6

### W6-1 Install zip and smoke test (#43, #44, #51)
tested headless: partial (package import, register/unregister x3, path_to_curve; no real Install from Disk, no GUI).
1. Build zip: `blender -b --command extension build --source-dir motion_trail_3d --output-dir dist` (create `dist` first). Or use an existing `motion_trail_3d_v2-2.0.0.zip`.
2. Disable and remove the old legacy "Motion Trail 3D" add-on in Preferences > Add-ons (avoid two copies).
3. Edit > Preferences > Get Extensions > top-right dropdown > Install from Disk, pick the zip. Enable "Motion Trail 3D V2".
4. Open Window > Toggle System Console. Expand the add-on in the list: preferences (colors, sizes) show, no traceback.
5. Cube with location keys at 1, 15, 30. N panel > Motion Trail tab: start trail, drag a key sphere, press Ctrl+Z, end trail.
6. Disable then enable the extension 3 times; each time start and end a trail.
Expected: no console errors, no `bl_idname` / `ReferenceError` messages, panel appears and disappears with enable state, no orphan `trailctrl__*` empties after disable.
Failure: install error, add-on prefs missing or error about `bl_idname`, panel absent, tracebacks.

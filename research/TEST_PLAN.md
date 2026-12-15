# Motion Trail 3D V2 - manual GUI test plan

Target: Blender 5.2 (5.2.2 LTS). Add-on source: `motion_trail_3d/__init__.py` (extension package, manifest `motion_trail_3d/blender_manifest.toml`). Walk sections 0-9 in order; section 10 lists what is still open.

Conventions: "N panel" = viewport sidebar (N) > Motion Trail tab. "Start trail" = begin-trail button in that panel. "End trail" = deactivate button or Esc. Mark each step `[x] Pass` or `[x] Fail`; on Fail copy the console text.
"Headless" notes say what was already verified without GUI (so you know what is still unproven).

## Test scene recipe

Build once, save as `mt3d_test.blend`, reuse via File > Revert between sections.

- **Scene setup**: File > New > General. Timeline preview range: Timeline header, enable the clock (Use Preview Range), set Start 1, End 30.
- **Object "Cube"**: default cube. Frame 1, hover viewport, press I (location key). Frame 15: move cube X +3, Z +2, press I. Frame 30: move X +6, Z 0, press I. Result: location keys at 1, 15, 30.
- **Object "Cone"**: Add > Mesh > Cone. NO animation. Used only for the no-animation tests.
- **Armature "Armature"**: Add > Armature > Single Bone (bone named "Bone"). Pose mode, select Bone. Key location at frames 1, 10, 20, 30 with different values (frame 1 X 0, 10 X 2 Y 1, 20 X 4 Y -1, 30 X 6). Optionally also key rotation and scale at the same frames (rotation about 0.8 rad apart for rotation tests).
- **Extra rigs** are described inside the step that needs them (second armature, NLA, linked file, parent empty).
- Before every test: Window > Toggle System Console. Keep it visible.

## 0. Install / enable (Wave 6)

### 0.1 Build or locate the zip (#43, #44, #51)
Headless: partial (package import, register/unregister x3, path_to_curve; no real Install from Disk, no GUI).
1. Use `dist\motion_trail_3d_v2-2.0.0.zip` in the repo, or rebuild: create `dist`, then `blender -b --command extension build --source-dir motion_trail_3d --output-dir dist`.
Expected: zip exists.
- [ ] Pass  - [ ] Fail

### 0.2 Disable legacy copy (#43)
1. Edit > Preferences > Add-ons. Find legacy "Motion Trail 3D" (old single file `motion_trail_3D_B41_FIXED.py`). Untick it to disable, then expand and click Remove.
Expected: no legacy copy listed (avoids two copies and duplicate panels).
- [ ] Pass  - [ ] Fail

### 0.3 Install from Disk and enable (#44, #51)
1. Edit > Preferences > Get Extensions > top-right dropdown (v) > Install from Disk. Pick the zip.
2. Enable "Motion Trail 3D V2" if it is not enabled after install.
Expected: no install error, extension listed and enabled.
Failure: install error, error about `bl_idname`.
- [ ] Pass  - [ ] Fail

### 0.4 Add-on preferences (#51)
1. Window > Toggle System Console. In Preferences expand the add-on entry.
Expected: add-on preferences (colors, sizes) show, no traceback.
Failure: prefs missing or error about `bl_idname`.
- [ ] Pass  - [ ] Fail

### 0.5 Smoke test (#43, #44)
1. Scene recipe Cube. N panel > Motion Trail tab: start trail, drag a key sphere, press Ctrl+Z, end trail.
Expected: panel present, trail works, no console errors, no `bl_idname` / `ReferenceError` messages.
- [ ] Pass  - [ ] Fail

### 0.6 Enable/disable cycle x3 (#43, #44)
1. Disable then enable the extension 3 times. Each time start and end a trail on the Cube.
Expected: no console errors, panel appears and disappears with enable state, no orphan `trailctrl__*` empties after disable (Outliner > Blender File > Objects).
Failure: tracebacks, panel absent, orphans remain.
- [ ] Pass  - [ ] Fail

## 1. Object trails

### 1.1 No-animation active object does not crash (#64)
Headless: no (needs viewport operator context). Code path checked by reading only.
1. Scene: Cube (keys) and Cone (no animation).
2. Select both: click Cube, Ctrl+click Cone last so Cone is active and Cube also selected.
3. Press the begin-trail button. Watch console and status bar.
Expected: no Python traceback. Either a trail starts for each animated target, or warning "Motion Trail: active object has no animation, cannot start trail". No `trailctrl__*` empties or `* trail3D` collection left behind for the failed target.
Failure: traceback `AttributeError: 'NoneType' object has no attribute 'action'` pointing at init_motion_trail, or leftover empties in the Outliner.
- [ ] Pass  - [ ] Fail

### 1.2 Linked library object (#29, a2b9c94)
Headless: yes: linked object gets no trail, no traceback. Warning text not seen.
1. File A: animated Cube, save. File B: File > Link the Cube. Select it, click Motion Trail.
2. Make Library Override (Object > Relations > Make Library Override), start trail.
Expected: step 1 shows warning "linked from a library", no trail. Step 2 works.
Failure: traceback, or controls created on linked data.
- [ ] Pass  - [ ] Fail

### 1.3 Control hardening (#6, a4cf30e)
Headless: partial: constraint removed from control.
1. Cube trail active. Add a constraint to a control empty (Properties > Object Constraints), then Ctrl+P it to another object.
Expected: constraint removed, control back under the trail root, console note, trail still correct.
Failure: constraint or parent remains.
- [ ] Pass  - [ ] Fail

### 1.4 Empty targets (#21)
Headless: Empty targets work. Still needs GUI for F-05, F-13, F-20.
1. Add an Empty, key location at 1, 15, 30. Start trail.
Expected: trail with controls, drag works, no traceback.
- [ ] Pass  - [ ] Fail

## 2. Pose-bone trails

### 2.1 Single bone regression (#66, #67)
Headless: single-slot bone trails (default armature, child bone, offset+rotated armature) worked in GUI-sim: 24 ctrls, co drag writes.
1. Scene recipe Armature, pose mode, Bone selected. Start trail.
Expected: per key one cube plus two sphere handles. Drag a cube: bone and trail follow. Drag a sphere handle: tangent changes (handle type becomes Aligned).
Failure in your real file: note armature name, number of slots (Action Editor slot dropdown), whether bone is Connected, send the console text.
- [ ] Pass  - [ ] Fail

### 2.2 Multi-slot action (#66, #67)
Headless: partial. Only the multi-slot case was fixed and verified in sim; the user's own file is NOT reproduced.
1. Armature "Armature" with bone "Bone" keyed location at 1, 10, 20, 30.
2. Object mode, add second armature, name it "Arm2". Dope Sheet > Action Editor: assign the SAME action to Arm2 (creates second slot "OBArm2"). In pose mode key Arm2 "Bone" location at 1, 10, 20, 30 with clearly different values (e.g. X + 10).
3. Preview range 1-30. Select Arm2 bone "Bone" in pose mode, start trail.
Expected: key cubes sit on Arm2's own path (X + 10). Drag a cube: Arm2's bone follows, its trail updates; Armature's bone unchanged.
Failure: cubes lie on Armature's path, or dragging moves the empty but Arm2 animation does not change and the empty snaps back.
- [ ] Pass  - [ ] Fail

### 2.3 Rotation trail mode (#69)
Headless: partial (GUI-sim): rotation-mode ctrl positions/rotations match the bone at each key (quaternion, Euler bone, Euler object) and a rotate on a cube writes the rotation fcurves. Not reproduced.
1. Bone (or object) with rotation keys at 1, 10, 20, 30 (about 0.8 rad apart). Set Trail mode to Rotation. Start trail.
Expected: trail arrows sit on the bone at each key.
Failure: arrows offset or rotated differently from the bone at the key frame (send screenshot, rotation mode, parent/constraints of the bone).
- [ ] Pass  - [ ] Fail

### 2.4 Rotation Compatibility dropdown (#69)
Note: the dropdown only affects what is written while dragging a rotation control (180 degree unwinding vs neighbours); it does not change display. Changing it with no drag shows no effect by design.
1. In Rotation mode, rotate a cube control with R, add a full turn past 180 degrees, finish.
2. Change dropdown to Extended and repeat on another key.
Expected: Co Compatible keeps the written value within 180 degrees of the previous key; Extended does not.
- [ ] Pass  - [ ] Fail

### 2.5 Deform bone follows key drag (#71)
Headless: yes (GUI-sim) for a same-armature Copy Location follower; follower moved with the rig bone. Not reproduced, likely rig-side.
1. Armature with bone "Bone" keyed (location) and bone "DEF" with Copy Location (World Space) targeting "Bone". Start trail on "Bone".
2. Drag a key cube (G) in the viewport.
Expected: Bone and DEF both move, immediately.
Failure: only Bone moves. Check the real rig: constraint spaces, whether the deform skeleton is a separate armature object, drivers, and whether it follows after changing frame once (depsgraph issue) or never.
- [ ] Pass  - [ ] Fail

## 3. Handles and editing

### 3.1 Hide non-editable handles (#12, 00def3f)
Headless: yes (GUI-sim): 8 handles, 2 visible after hiding Auto ones, 8 restored.
1. Bone or object with 3 keys whose handle types are Auto Clamped or Vector. Start trail.
2. Panel: tick "Hide non-editable handles".
Expected: handle spheres of Auto/Vector keys disappear; Aligned/Free handles stay. Untick: all return.
Failure: handles stay, or show_handles off still shows handles after untick.
- [ ] Pass  - [ ] Fail

### 3.2 Control filter (#2, aa5ac27)
Headless: yes: selected-only 3 of 30, near frame 20 range 2 gave 5, All restores; key data unchanged.
1. Dense keys (30+). Start trail. Panel: Control Filter = Selected Keys.
2. Select a few keys in Graph Editor/Dope Sheet.
3. Set Near Current Frame, range 10, scrub. Then set All.
Expected: only controls of selected keys visible; near-frame controls follow the frame; All restores everything.
Failure: controls missing after returning to All, or keys modified.
- [ ] Pass  - [ ] Fail

### 3.3 Lock time with value (#3, 447c70c)
Headless: yes: lock on gives value-only change; lock off retimes 10 to 14.
1. Trail with time controls visible. Tick "Lock time with value" (default on). Drag a value cube.
2. Untick, drag the same cube and a time control.
Expected: step 1 key frame does not shift. Step 2 time changes.
Failure: key retimes with lock on.
- [ ] Pass  - [ ] Fail

### 3.4 Retime from viewport (#57, existing feature)
Headless: earlier (3.3, 3.8).
1. Trail on a key with free handles. Enable "Time Handles" in the panel.
2. Drag a time control along the trail (Lock time with value off for value controls).
Expected: key moves in time, value unchanged, like X move in the Action Editor.
Failure: key value changes, or key does not retime.
- [ ] Pass  - [ ] Fail

### 3.5 Auto Clamped handle converts on drag (#16, e5d4eaa)
Headless: yes (handle auto-convert).
1. Trail active. Drag an Auto Clamped handle.
Expected: type becomes Aligned.
Failure: handle does not drag.
- [ ] Pass  - [ ] Fail

### 3.6 Time control drag direction (#18)
Headless: checked.
1. With a time control, right drag, then left drag.
Expected: right raises time, left lowers it.
- [ ] Pass  - [ ] Fail

### 3.7 Controls do not create actions (#1)
Headless: controls have no animation_data after drag.
1. Drag several controls. Outliner > Blender File > Actions.
Expected: no new Action appears.
- [ ] Pass  - [ ] Fail

### 3.8 External key edits sync (#23)
Headless: checked.
1. With trail active, edit an fcurve in Graph Editor, insert a keyframe, change key type.
Expected: controls follow, no traceback.
Failure: traceback in console or controls out of date.
- [ ] Pass  - [ ] Fail

## 4. Playback

### 4.1 Handle drag during playback (#65)
Headless: no (needs viewport and playback).
1. Cube with location keys at frames 1, 20, 40 (more than 2 keys). Preview range 1-40. Start trail.
2. Press Space to play (loops).
3. While playing, click and drag a green handle (or key sphere) of the trail.
Expected: playback pauses as soon as the drag starts; trail curve follows the mouse live while dragging; new shape stays after release. Playback does not resume automatically: press Space.
Failure: playback keeps running and the trail updates only on release or loop restart; or drag stutters badly.
- [ ] Pass  - [ ] Fail

## 5. NLA guards

### 5.1 Pose bone, empty active action plus NLA strips (#68)
Headless: yes (GUI-sim, begin tag operator).
1. Armature with a keyed action. Action Editor > Push Down to an NLA strip. Assign a new empty action (Action Editor > New), or keep the empty action that appears.
2. Select the bone in pose mode, press begin-trail.
Expected: status bar/console warning "Motion Trail: animation comes only from NLA (no keyed active action). Not supported yet; push down/bake to an action first." No trail, no stray control empties.
Failure: trail starts but shows only the preview line with no handles/controls.
- [ ] Pass  - [ ] Fail

### 5.2 NLA tweak-mode workaround (#68)
1. Same rig as 5.1. Select the strip, Tab (tweak mode), start trail, edit a key, Tab out.
Expected: trail works in tweak mode, edit persists after leaving.
- [ ] Pass  - [ ] Fail

## 6. UI warnings and tooltips

### 6.1 Extras overlay warning (#16, e5d4eaa)
Headless: yes (handle auto-convert); warning label not visually checked.
1. Start trail. Viewport Overlays > Extras off.
2. Turn Extras on.
Expected: step 1 panel shows "Overlays > Extras is off: controls hidden." Step 2 warning gone, controls visible.
Failure: no warning.
- [ ] Pass  - [ ] Fail

### 6.2 Connected bone warning (#17, b7839c7)
Headless: no (label only).
1. Armature, child bone with Connected on. Select it in pose mode, open panel.
2. Disconnect in Edit mode.
Expected: warning label about connected bone; gone after disconnect.
Failure: no label.
- [ ] Pass  - [ ] Fail

### 6.3 Tooltips and icons (#15, 0edcdbf)
Headless: yes (icon names validated at register).
1. Hover each panel button and checkbox.
Expected: sensible tooltip text, no blank icons.
Failure: missing tooltip or empty icon box.
- [ ] Pass  - [ ] Fail

## 7. New buttons

### 7.1 Insert Key (#25, 629f2e2)
Headless: yes: poll false without trail, keys 4 to 5 after insert, control empties updated.
1. With no trail active, look at the key icon next to the path-to-mesh button.
2. Start trail on a target. Move to a frame with no key. Click the key icon.
Expected: step 1 button disabled. Step 2 key at current frame on target, new controls appear, path unchanged.
Failure: no key, or controls not updated until frame change.
- [ ] Pass  - [ ] Fail

### 7.2 Smooth trail over range (#70, 5810252)
Headless: yes: zigzag keys 0,5,0,5,0,5,0, range 5..25, 2 iterations gave 5,3.125,2.5,3.125,5 (range end keys fixed).
1. Object with jagged location keys. Start trail. Set Timeline preview range around the span to smooth.
2. Click the smooth icon (next to the key icon). Adjust Iterations in the redo panel.
3. Ctrl+Z.
Expected: keys in range smoothed, trail and controls update, keys at range ends unchanged; Ctrl+Z restores.
Failure: controls out of date, keys outside range changed.
- [ ] Pass  - [ ] Fail

### 7.3 Bone tail tracking point (#60, c3aa5cb)
Headless: yes: tracker world position equals bone tail (error 6e-8). Drawing not visually checked.
1. Armature with an animated bone. Pose mode, select bone, start trail.
2. Properties > Bone tab > Motion Trail Tracking Points: click the bone-icon button.
3. Scrub the timeline.
Expected: a "bone_tail" tracker path is drawn at the bone tip, following it. Head trail still editable.
Failure: path at head, or traceback. Not done: editable trail at tail.
- [ ] Pass  - [ ] Fail

### 7.4 Path To Curve (#33, 2733ee4)
Headless: yes: 30 points, 0 deviation from object path.
1. Animated object, preview range 1-30. Click the curve icon next to the Path To Mesh icon.
2. Pose mode: select bones, repeat, adjust Head Tail in the dialog.
Expected: Bezier curve "path_<name>" through every frame position.
Failure: no curve, or curve offset from the path.
- [ ] Pass  - [ ] Fail

### 7.5 Fit Control Size To View (#32, db16688)
Headless: yes: scale changes with view distance (0.074 to 0.017).
1. Start trail. Zoom in or out. Panel > Fit Control Size To View.
Expected: controls resize to a readable size.
Failure: no change or huge/tiny controls.
- [ ] Pass  - [ ] Fail

### 7.6 Re-init Trails after load (#20, d97df09)
Headless: yes: save/load leaves stale entries, Re-init restored 2 trails (object and bone).
1. Start trail on an object and on a bone. Save, reopen file.
2. Open panel: "Re-init Trails" button appears. Click it.
3. Also start a new trail on a target with a stale entry.
Expected: both trails drawn again with controls; begin is not blocked by the stale entry.
Failure: no button, trails missing after click, or begin refuses.
- [ ] Pass  - [ ] Fail

## 8. Undo and orphans

### 8.1 Undo past trail start, console spam, then disable (#62)
Headless: partial (handler removal and unregister cleanup yes; real undo-in-GUI no).
1. New scene, default cube. Insert location keys at frame 1 and 30 (select cube, hover viewport, press I).
2. Preview range 1-30. N > Motion Trail tab, start trail on the cube.
3. Ctrl+Z several times until the trail disappears (undo past trail start), then Ctrl+Shift+Z once or twice.
4. Edit > Preferences > Add-ons (or Extensions): disable "Motion Trail 3D".
5. Move mouse over the viewport, orbit, scrub the timeline for 10 seconds.
Expected: no `ReferenceError: StructRNA of type POSE_OT_CustomMotionTrail has been removed`. After step 4 no trail drawing remains.
Failure: ReferenceError line repeats on every redraw, in step 3 or after step 4.
Re-enable the extension afterwards.
- [ ] Pass  - [ ] Fail

### 8.2 Undo after deleting a trail leaves no orphans (#63)
Headless: partial (orphan cleanup function yes; GUI undo sequence no).
1. Cube with location keys at 1, 15, 30. Start trail.
2. End trail. Control empties and the `<name> trail3D` collection disappear from the Outliner.
3. Press Ctrl+Z once.
4. Check the Outliner (Blender File view, or View Layer).
5. Start a new trail on the cube.
Expected: no `Cube trail3D` collection and no `trailctrl__*` / `*.motion_trail_root` empties remain after the undo (removed right after it). New trail works and leaves exactly one `Cube trail3D` collection.
Failure: `Cube trail3D` collection with `trailctrl__Cube` empties is back and nothing owns it; stray empties in viewport.
- [ ] Pass  - [ ] Fail

### 8.3 Orphans removed on load (#63)
1. Old build only: save a file with an orphan trail collection present, reopen.
Expected: orphans removed on load.
- [ ] Pass  - [ ] Fail

### 8.4 Delete a control empty (#4)
Headless: partial.
1. Trail active. Delete one control empty in the viewport (X).
Expected: trail keeps working, pool rebuilt, no console traceback.
- [ ] Pass  - [ ] Fail

## 9. Stale warnings

### 9.1 Stale parent warning (#5, 61a1006)
Headless: partial: flag set on parent move at idle frame.
1. Parent Cube to an Empty. Start trail on Cube. Move the Empty without changing frame.
2. Click the refresh icon in the Active Trails panel.
3. Give the parent animation and scrub the timeline.
Expected: step 1 panel shows "Parent/constraint changed: click refresh". Step 2 warning clears, trail updates. Step 3 no warning on scrub.
Failure: no warning, warning stays after refresh, or warning on scrub. Pose bone parent edits are not detected (known).
- [ ] Pass  - [ ] Fail

## 10. Open / needs your info

- #61: not reproducible; findings commented. Need the reporter's crash log (Blender crash report text/`.crash.txt` plus steps).
- #66, #67 (pose-bone handles missing, ctrl drag does not write): need your real file: armature name, number of slots (Action Editor slot dropdown), whether bone is Connected, console text. Only the multi-slot case reproduced and fixed (step 2.2).
- #69 (rotation trail): need screenshot, rotation mode, parent/constraints of the bone if arrows are offset (steps 2.3, 2.4).
- #71 (deform bone G move): likely rig-side. Need constraint spaces, whether the deform skeleton is a separate armature, drivers, and whether it follows after one frame change or never (step 2.5).
- #59: not implemented, large redesign, not feasible as a small diff.
- #26, #27, #28: GUI-test only, no change (see issue comments).
- #30 loop-key, #31 sub-frame samples: skipped, too large.
- #60 not done: editable trail at the bone tail (tracker display only).
- Pose bone parent edits not detected by stale warning (9.1).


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

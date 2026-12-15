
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

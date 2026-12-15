# Motion Trail 3D V2

Editable 3D motion trails for objects and bones in Blender 5.2+. Edit animation by dragging keys, handles and timing directly in the 3D viewport.

## Credit and history

Continuation of **Motion Trail 3D** / **Editable Motion Trails 3D** by **Wayde Brandon Moss**, formerly sold on Superhive (Blender Market): https://blendermarket.com/products/motiontrail3d

The original is abandoned and unsupported. This fork is free and open source under the GPL (see `LICENSE`). Credit for the original design and code goes to Wayde Brandon Moss.

Video tutorial for the original: https://www.youtube.com/watch?v=clhqTFLaaNQ

Fork: https://github.com/Kapoff/Editable_Motion_Trails_3D_Blender4.1_Update

## Features

- Editable trails for objects and pose bones: drag keys and Bezier handles in the viewport, F-curves update live.
- Time handles to retime keys from the viewport.
- Tracking points (axes, bone tail, extra points) with trail-to-mesh.
- Path To Curve: create a Bezier curve from a trail.
- Smooth Trail Over Range, Insert Key, Re-init Trails (after file load), Fit Control Size To View.
- Control filter (selected keys / near current frame); option to hide non-editable handles.
- Warnings: Extras overlay hiding controls, Connected bones, stale trail after parent or constraint edits, linked library objects.
- Clean undo and unregister: orphan control empties removed, draw handlers dropped.
- Blender 5.2 support (slotted actions).

Per-change detail: `research/PROGRESS.md`.

## Install

Blender 5.2 or newer.

1. Get the zip (build below, or a release).
2. Blender: Edit > Preferences > Get Extensions > top-right dropdown > Install from Disk > pick `motion_trail_3d_v2-2.0.0.zip`.
3. Enable "Motion Trail 3D V2". Panel: 3D Viewport > N panel > Motion Trail tab.

Build the zip (the `dist` folder must exist first):

```
mkdir dist
blender --command extension build --source-dir motion_trail_3d --output-dir dist
```

## Known limitations

- NLA (strips, animation layers) not supported. Trails on NLA-only bones are refused.
- Controls are helper empties, not gizmos: no multi-select pivot or snapping beyond what Blender gives empties.
- Not a GPU overlay: very dense keys get cluttered (use the control filter).
- Linked library objects cannot get trails.

## Status

Most changes were verified headless only (Blender `-b`, no viewport). Real GUI testing covers only the checks in `research/TEST_PLAN.md`; expect rough edges. Not submitted to extensions.blender.org.

## Issues

https://github.com/Kapoff/Editable_Motion_Trails_3D_Blender4.1_Update/issues

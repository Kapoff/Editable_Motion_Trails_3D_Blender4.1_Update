# 04 Ranked issues (GitHub-ready)

Sources: 01_author_known_issues.md (A-xx), 02_forum_replies.md (F-xx, post #N), 03_linked_threads.md (L-xx, T1..T5).
Thread URL base: https://blenderartists.org/t/editable-motion-trails-3d/1197906/<N>
Code file: `motion_trail_3D_B41_FIXED.py` (line numbers from Grep, approximate).
Difficulty: 1 trivial .. 5 rewrite. Rank = difficulty asc, tie-break user demand.
Milestones: M1 Quick wins | M2 Stability + compat | M3 Features | M4 Extensions release | M5 Big/long-term.
Labels: bug, enhancement, compat, docs, perf, extension-platform.

Code facts used below (grep-verified):
- `bl_info` at line 5 (blender 5.2.0 already). Single file, no manifest.
- Scene-level prop only: `bpy.types.Scene.motion_trail3D_settings` (line 7547). No armature ID prop named "motion trail3D" found.
- `gpu.*` only (no `bgl`). `blf` imported (line 43), no `blf.` draw calls found by grep: text rendering path differs from 2020, F-06 likely gone or moved.
- Multi-viewport loop exists (4245-4251, iterates windows/areas).
- Trail frame range uses `scene.frame_preview_start/end` names on the trail settings (2352-2504), but those are the add-on's own IntProperty (line 2504), not scene preview range.
- `bpy.ops.object.mode_set` only at 2550 / 2567 (operator execute path, not draw).
- `frame_set` appears 28 times (perf item).
- `@persistent` deliberately not used (line 243); no `load_post` handler.

---
# LIST A: Author-outlined Known Bugs / Caveats (11)

## A-1. [rank 1] A-09 Verify control animation cleanup under 5.2 slotted actions
- Difficulty 1 | Labels: compat, enhancement | Milestone: M1
- Body:
  - Problem: Author says never animate controls; addon clears anim on pooled controls (3384-3389, root 5972-5973). 5.2 slotted actions may leave action/slot behind or break `animation_data_clear` assumptions. Auto-key leaves cost minimal.
  - Source: A-09 (post #1).
  - Fix: Test in 5.2 with auto-key ON, moving control; assert `ctrl.animation_data is None` after each transform. Add test + 1-line docs note.
  - Acceptance: with auto-key on, transforming any control leaves no action/slot on it; test script passes on 5.2.

## A-2. [rank 2] A-08 Reduce control clutter on dense keys
- Difficulty 2 | Labels: enhancement | Milestone: M3
- Body:
  - Problem: Dense keys produce clutter. Only current mitigation is selection sync. Also linked to mocap use (F-19).
  - Source: A-08; F-19 (#141); F-15 (#112).
  - Fix: Add option "Show controls: all / selected keys only / stride N / near current frame". Reuse hide flags (`update_control_hide*` 3553-3591) and `sync_channel_sel_to_ctrls` (1490-1614). UI near `selection_sync_type` (7278).
  - Acceptance: with 500 keys and mode "selected only", only selected keys' controls visible; toggling restores all; no keyframe data changed.

## A-3. [rank 3] A-07 Mixed value+time control selection treated as retime
- Difficulty 2 | Labels: bug, enhancement | Milestone: M3
- Body:
  - Problem: Selecting time controls while transforming the whole curve is interpreted as retiming.
  - Source: A-07.
  - Fix: In change detection (4295-4302, `time_objects_changed`, `sync_time_ctrl_locations` 5151): when co/handle ctrls also selected, ignore time ctrls or add option "Lock time controls while value controls selected" (default on).
  - Acceptance: box-select whole curve + time ctrls, grab: keys' values move, key frames unchanged (unless option off).

## A-4. [rank 4] A-05 Recover when a control object is deleted; clean orphans on file load
- Difficulty 3 | Labels: bug | Milestone: M2
- Body:
  - Problem: Deleting a trail control gives undefined behaviour. Persisted controls after file reload need manual "Delete Hierarchy".
  - Source: A-05; F-08 (#79, #168, #176); F-25 (#177).
  - Fix: Undo validation already rebuilds pool (3396-3457). Extend: on depsgraph update detect pooled object missing/users==0 and call `recalculate_triple_buffer(force_relink=True)` (6016-6021). Add `load_post` handler to remove orphan `trailctrl_*` collection (note 243: avoid `@persistent` side effects; register once from first trail like 7445).
  - Acceptance: delete one control: trail self-heals, no traceback. Save+reopen: no orphan controls remain or a single "Re-init trails" prompt shows (see B-9).

## A-5. [rank 5] A-03 Parent / constraint changes not live (stale cache)
- Difficulty 3 | Labels: enhancement, perf | Milestone: M3
- Body:
  - Problem: Parent matrices cached per frame by design (6685). Only local channel edits are live; parent/constraint edits need refresh.
  - Source: A-03.
  - Fix: In `depsgraph_update_post` (7450) detect `is_updated` on parent chain/constraint targets, mark trail "stale", show banner + one-click "Refresh" (no auto recompute, protects perf). Optional debounce auto-refresh.
  - Acceptance: edit parent transform: panel shows stale warning within 1 redraw; Refresh updates trail; no cost when nothing changed.

## A-6. [rank 6] A-06 Harden pooled controls against user parenting/constraints
- Difficulty 3 | Labels: bug | Milestone: M2
- Body:
  - Problem: Controls are pooled/volatile; user animating/constraining/reparenting is undefined.
  - Source: A-06.
  - Fix: Validation pass (near 3396-3457, pool 1691) resets parent, constraints, drivers on controls each update; lock rotation/scale where unused; document.
  - Acceptance: add constraint or parent to a control: auto-removed (with one console note) and trail stays correct.

## A-7. [rank 7] A-02 Bone with Inherit Rotation off gives wrong trail
- Difficulty 4 | Labels: bug | Milestone: M2
- Body:
  - Problem: Parent-space matrix (6685-6712, 6697) assumes inheritance; breaks when `use_inherit_rotation` off (also scale inherit flags).
  - Source: A-02.
  - Fix: Build parent-space explicitly from parent pose matrix + `bone.matrix_local`, honouring inherit flags; same code path as A-1 below (B-branch).
  - Acceptance: test rig with Inherit Rotation off, parent rotated by animation: trail passes through the bone's world positions to <1e-4.

## A-8. [rank 8] A-01 Bone with Use Local Location off (finish disabled branch)
- Difficulty 4 | Labels: bug | Milestone: M2
- Body:
  - Problem: Dead branch `if False and ...` / `disable_use_location` at 6697-6712 never finished (todo about target world space).
  - Source: A-01.
  - Fix: Derive parent-space via `parent.bone.matrix_local.inverted() @ bone.matrix_local`; fix control->channel write-back; remove `if False`.
  - Acceptance: rig with Use Local Location off: trail matches bone, and dragging a control writes correct fcurve values.

## A-9. [rank 9] A-10 Clamp retimed free handles to neighbours
- Difficulty 4 | Labels: enhancement | Milestone: M5
- Body:
  - Problem: Blender rewrites curve when free handles retime past neighbouring handles/keys.
  - Source: A-10. Code 5395-5500, 3580.
  - Fix: Clamp time-control movement to neighbour limits with visual clamp; result predictable.
  - Acceptance: dragging handle time beyond neighbour stops at limit; curve shape not rewritten.

## A-10. [rank 10] A-04 NLA support (tweak-mode first)
- Difficulty 5 | Labels: enhancement | Milestone: M5
- Body:
  - Problem: Trails edit active action only (2063-2067 poll, 5259, 6480). Also affected by 5.2 slots.
  - Source: A-04; F-33 (#115, #126, #128, #133; author #121, #132, #134, #140, #146). Dup: B-31.
  - Fix: Phase 1: allow tweak mode (`animation_data.use_tweak_mode`), use tweaked action + strip time map. Phase 2: full strip mapping (frame_start, scale, repeat).
  - Acceptance: phase 1: trail works on action in tweak mode with offset/scaled strip, edits land on correct frames.

## A-11. [rank 11] A-11 Controls not transformable during 60 fps playback
- Difficulty 5 | Labels: docs | Milestone: M5
- Body:
  - Problem: Blender skips depsgraph updates when playback drops frames; controls cannot be transformed.
  - Source: A-11. Code 3912, 4295, 5315 (playing special-case exists).
  - Fix: Document; optional "pause on grab" modal. Not fixable in core.
  - Acceptance: docs note + optional pause-on-grab works.

### List A status checks (author "fixed" claims, code grep)
See "Regression checks" in B-10. Not applicable to List A items.

---
# LIST B: Community complaints / suggestions / improvements (32, deduped)

## B-1. [rank 1] Hide non-editable (Auto/Linear) handles + handle size
- Difficulty 1 | Labels: enhancement | Milestone: M1
- Body: Handles too big; non-editable handles overlap and block selecting. Author proposed a hide toggle (delivered? unknown), "Rot Ctrl Scale" exists, H hides.
  - Sources: F-15 (#112, #113), F-23 (#113).
  - Fix: Verify toggle exists in 5.2 build; if not, add "Hide non-editable handles" using `is_handle_type_editable` (852) in hide logic (1484).
  - Acceptance: with toggle on, Auto/Linear handle controls hidden and unselectable.

## B-2. [rank 2] Extensions packaging + discoverability (dupe of List C)
- Difficulty 1 | Labels: extension-platform, docs | Milestone: M4
- Body: Zip-with-folder not recognised as add-on; cannot install on 4.1/4.2; sidebar tab missing in a port; add-on "not available for download"; wish for discoverability.
  - Sources: F-16 (#129, #135, #174, #180), L-21 (T3 #29), L-22 (T3 #8), L-23 (T4 #7), L-10, L-15.
  - Fix: Do List C. Add README install section.
  - Acceptance: drag-drop zip in Blender 5.2 installs; sidebar tab appears; listing/link public.

## B-3. [rank 3] Docs + tutorial: handles, timing/retiming, objects vs bones
- Difficulty 1 | Labels: docs | Milestone: M1
- Body: Users want written step-by-step docs; retiming workflow unclear; unaware objects supported (not only bones); Tracker Points object vs bone panel confusion.
  - Sources: F-17 (#55, #60, #85, #89, #91, #92), F-43 (#60, #81), F-44 (#105), F-42, L-25 (T4 #2), L-26 (T4 #5, #8), F-02/F-04 none.
  - Fix: docs/ in repo: quickstart, handle types, retime, tracker points, FAQ (handles not moving causes list from B-5), GIFs.
  - Acceptance: README links to docs covering each cited question.

## B-4. [rank 4] UI polish: icons, dropdown arrow, tooltip placement
- Difficulty 1 | Labels: enhancement | Milestone: M1
- Body: Dropdown arrow update, proper icons, tooltips in wrong place (3.0; may be Blender-side).
  - Sources: F-22, F-04 (#155).
  - Fix: Use built-in icons, check tooltip `description=` strings, retest on 5.2.
  - Acceptance: panel uses standard icons; tooltips render correctly on 5.2 (else mark Blender-side and close).

## B-5. [rank 5] Handles unmovable: auto-set handle type + in-viewport hints
- Difficulty 2 | Labels: enhancement, bug | Milestone: M1
- Body: Top onboarding pain. Causes: handle type Auto/Vector (need Free/Aligned), pose mode, object-mode lock, Extras overlay hidden, graph editor trip needed.
  - Sources: F-14 (#31, #57, #59, #85, #148, #162, #166), L-12 (T2 #7), F-39, F-27 (#155), F-26 (#110, #111, #121), T3.
  - Fix: Option "Auto-convert handle type on edit" (default on, undo-safe, sets FREE or ALIGNED); status-bar/panel warning when overlay Extras off or mode unsupported; hotkey operator to change handle type on selected key.
  - Acceptance: drag an Auto handle: it converts and moves, one undo step reverts both. Warning shown when blocking condition detected.

## B-6. [rank 6] Warn / map when bone "Connected" blocks handle movement
- Difficulty 2 | Labels: bug | Milestone: M1
- Body: Bone Connected greys out local location; handles will not move. Un-ticking fixes.
  - Sources: F-07 (#148), related F-14.
  - Fix: Detect `bone.use_connect` on target; show panel warning with one-click "Disconnect" or fallback to rotation. Note overlap with A-1 (A-02/A-01 bone flags).
  - Acceptance: connected bone shows warning; after fix, handles move.

## B-7. [rank 7] Time-handle drag direction inverted (3.6)
- Difficulty 2 | Labels: bug | Milestone: M2
- Body: Dragging time handles moves them opposite to drag. Design rule from author: dragging trail point left moves it left; time mapped to local handles, not fcurve math.
  - Sources: F-03 (#168), L-05 (T1 #195, #197).
  - Fix: Re-test on 5.2; if present fix sign in handle-time mapping (5395-5500).
  - Acceptance: drag handle left of key by N px: handle time decreases visibly in same direction.

## B-8. [rank 8] Rigify generate error: IDProperty "motion trail3D" does not support UI data
- Difficulty 2 | Labels: bug | Milestone: M2
- Body: Rigify generation fails with this error even with trail off (Blender 3.0). Workaround: disable add-on.
  - Sources: F-02 (#149, #150, #152, #153, #154).
  - Status check: grep finds no custom prop named "motion trail3D" on armatures; only `Scene.motion_trail3D_settings` (7547). Likely gone or in older build; test with Rigify in 5.2.
  - Acceptance: Rigify generation succeeds with add-on enabled and a trail active.

## B-9. [rank 9] "Re-init trails" button after load + keep tracked bones
- Difficulty 2 | Labels: enhancement, bug | Milestone: M2
- Body: After save/reopen trail curves vanish, only `trailctrl_*` helpers remain.
  - Sources: F-08 (#79, #80, #168, #176), F-25 (#177, #178). Overlaps A-4.
  - Fix: Persist tracked targets in scene settings; on load show/auto-run "Re-initialise trails". Remove orphan controls.
  - Acceptance: save, reopen, press button: trails return for same bones/objects, no manual reselect.

## B-10. [rank 10] Regression checks for items author said fixed in 2020
- Difficulty 2 | Labels: bug, compat | Milestone: M2
- Body (one checklist issue):
  - F-01 (Empty target `.data` None, #70/#71/#75): guard present at 3835 (`target_active_obj.data and ...`). Plausibly fixed. Test with Empty.
  - F-05 (multi-viewport draw, #123-#127): loop over windows/areas exists (4245-4251). Plausibly fixed. Test 2 viewports.
  - F-06 (control text rendering error on zoom/camera view, #139): no `blf.` draw calls found; path changed or text rendering removed. Test zoom close + camera view.
  - F-13 (jitter, update rate halved, #54, #88): not greppable; test jitter with offset rotation.
  - F-20 (range independence, #97, #99, #105, #121): trail range uses add-on's own `frame_preview_start/end` (2504, 2352...), not scene preview. Plausibly fixed; check last-loop-key editing.
  - Acceptance: each case has a manual test result on 5.2 recorded in issue.

## B-11. [rank 11] Audit: no `bpy.ops` mode switches in draw/modal paths
- Difficulty 2 | Labels: bug | Milestone: M2
- Body: Predecessor (Bart Crouch port) froze Blender with `mode_set` in handler.
  - Sources: L-17 (T3 #20, #21, #23, #30); also T1 #176 (`frame_set` in draw froze Ikeiwa port, F-46).
  - Status check: `mode_set` only at 2550/2567 (operator execute path). `frame_set` occurs 28 times: audit none run in draw callback.
  - Acceptance: no `mode_set`/`frame_set` reachable from draw handler; documented.

## B-12. [rank 12] Verify live trail update on fcurve/Graph Editor edits
- Difficulty 2 | Labels: enhancement | Milestone: M2
- Body: Built-in motion paths do not update on fcurve edits; this is the add-on's selling point.
  - Sources: L-01 (T1 #140).
  - Fix: Test Graph Editor edits, keyframe type changes, keyed value typing, 5.2 slots.
  - Acceptance: edit in Graph Editor: trail updates within a redraw.

## B-13. [rank 13] Speed / acceleration gradient colouring
- Difficulty 2 | Labels: enhancement | Milestone: M3
- Body: Old add-on drew speed/acceleration gradients; useful for spacing.
  - Sources: L-18 (T3 #20).
  - Fix: Per-vertex colour in GPU batch from segment length (`SMOOTH_COLOR` shader); preference toggle.
  - Acceptance: toggle shows blue-to-red ramp by per-frame displacement.

## B-14. [rank 14] Verify insert keyframe by clicking trail
- Difficulty 2 | Labels: enhancement | Milestone: M3
- Body: Select/move/insert keys on trail expected. Sources: L-19 (T3 #4), L-28 (T5 #26, Flexi Bezier segment drag).
  - Fix: Verify exists; else add "insert key at current frame on trail".
  - Acceptance: documented operator inserts key at current frame on active trail.

## B-15. [rank 15] Blender 4.x/5.x compatibility (top demand)
- Difficulty 3 | Labels: compat | Milestone: M2
- Body: Most-requested item (about 10 posters): "abandoned?", 4.0/4.1/4.2/5.0 broken (bgl removal), install failures, 3.0 "not working properly".
  - Sources: F-35 (#151, #159, #160, #161, #171, #179), F-36 (#155), F-37 (#171, #173, #174; fork eternal2dlife/Editable_Motion_Trails_3D_Blender4.1_Update), F-38 (#179).
  - Status: branch already drops `bgl` (gpu only) and has 5.2 bl_info; "UI lines can't draw above objects" (F-37) needs check: depth test code at 4346-4366.
  - Fix: test matrix 4.2 LTS / 5.0 / 5.2; fix draw-over-objects; slotted actions shim verified.
  - Acceptance: smoke script passes on target versions; trails draw above geometry.

## B-16. [rank 16] Pose-bone / object-mode bone trail support verified
- Difficulty 3 | Labels: enhancement | Milestone: M2
- Body: Pose mode is the main appeal; also trails in Object mode for armatures; bones with parents/constraints.
  - Sources: L-16 (T3 #16, #17, #19, #25, #27), L-06 (T1 #29, #168), L-20 (T3 #16).
  - Fix: test rigs (FK/IK/constraints); fix where parent chain breaks; relates to A-7, A-8.
  - Acceptance: trail correct on IK arm with constraints in Pose mode; Object-mode editing documented.

## B-17. [rank 17] Trail disappears when maximising viewport
- Difficulty 3 | Labels: bug | Milestone: M2
- Body: Ctrl+Space maximise and restore removes trail; re-enable needed. Author called it Blender bug.
  - Sources: F-10 (#112, #113, #116).
  - Fix: Handle area/region change (draw handler tied to region); retest in 5.2.
  - Acceptance: maximise/restore keeps trail visible.

## B-18. [rank 18] Linked (library) armatures
- Difficulty 3 | Labels: bug | Milestone: M3
- Body: Not working with linked armatures. Source: F-09 (#83, #84).
  - Fix: Use library override; detect `obj.library` and show message; ensure no writes to linked data.
  - Acceptance: with override armature trails work; with raw link a clear message shows.

## B-19. [rank 19] Loop-key mode (edit first/last key together)
- Difficulty 3 | Labels: enhancement | Milestone: M3
- Body: Seamless cycles; currently multi-select + snap. Sources: F-28 (#5, #7, #9, #12; author #6, #10).
  - Fix: Toggle linking first/last controls (ping-pong).
  - Acceptance: moving first key mirrors last; cycle seamless.

## B-20. [rank 20] Sub-frame sample resolution
- Difficulty 3 | Labels: enhancement, perf | Milestone: M3
- Body: Higher sample resolution on trail. Sources: F-29 (#47). Fix: sample step option 0.5/0.25 (cost vs `frame_set`). Acceptance: step option doubles points, perf documented.

## B-21. [rank 21] Viewport scale controls
- Difficulty 3 | Labels: enhancement | Milestone: M3
- Body: Author roadmap idea. Sources: F-30 (#94). Fix: scale control sizes with viewport zoom/distance. Acceptance: controls keep readable size when zooming.

## B-22. [rank 22] Trail <-> Bezier curve convert
- Difficulty 3 | Labels: enhancement | Milestone: M3
- Body: Users expect spline shaping; convert trail to Bezier curve object / curve to animation.
  - Sources: L-24 (T4 #1, #3), L-13 partial.
  - Fix: operator "Trail to Curve" (read-only first); "Curve to Trail" later.
  - Acceptance: exported curve matches trail within tolerance.

## B-23. [rank 23] Performance on heavy rigs and dense mocap
- Difficulty 4 | Labels: perf | Milestone: M3
- Body: AutoRig Pro, 60-frame trail unusable; dense mocap (100-5000 frames); trail creation uses whole-scene `frame_set` (28 uses); controls are Blender objects (main cost).
  - Sources: F-18 (#3, #117, #119, #138), F-19 (#141, #142), L-08 (T1 #102), F-41.
  - Fix: range-limited recompute; numpy sampling; lazy control creation (ties A-2); evaluate depsgraph without `frame_set`.
  - Acceptance: benchmark rig 500 frames: creation time and FPS documented and improved >=2x.

## B-24. [rank 24] Applied deltas / basic motion path fails
- Difficulty 4 | Labels: bug | Milestone: M3
- Body: Tool misbehaves with applied deltas (3.0). Source: F-11 (#155). Needs repro file. Acceptance: repro found and fixed or closed.

## B-25. [rank 25] Occasional crashes while working arcs
- Difficulty 4 | Labels: bug | Milestone: M3
- Body: Source: F-12 (#170). No repro. Fix: collect crash log, check undo/pool interplay (A-4, A-6, B-11). Acceptance: repro or close.

## B-26. [rank 26] Non-synced (per-handle) retiming and Disney-style tangent UX
- Difficulty 4 | Labels: enhancement | Milestone: M5
- Sources: F-31 (#61), L-11 (T1 #12, #27, #74). Overlaps A-9.

## B-27. [rank 27] Ghosting / onion skin with trails
- Difficulty 4 | Labels: enhancement | Milestone: M5
- Sources: L-02, L-03, L-04 (T1 #144, #149, #178), L-09 low fit. Fix: GPU batch of evaluated mesh at key frames.

## B-28. [rank 28] Trail follows curve with speed control
- Difficulty 4 | Labels: enhancement | Milestone: M5
- Sources: L-13 (T2 #1, #3). Overlaps B-22.

## B-29. [rank 29] Track skinned-mesh vertex / independent of intermediate bones
- Difficulty 4 | Labels: enhancement | Milestone: M5
- Sources: F-32, F-48 (#27, #29, #102). Author declined vertex tracking (perf); offsets delivered; workaround multi-trail dependency. Fix: docs only.

## B-30. [rank 30] NLA / Animation Layers support (dup of A-10)
- Difficulty 5 | Labels: enhancement | Milestone: M5
- Sources: F-33, A-04, F-45. See A-10 for plan; 3 posters, repeatedly promised.

## B-31. [rank 31] Gizmo-based controls instead of helper objects
- Difficulty 5 | Labels: enhancement, perf | Milestone: M5
- Sources: F-34 (#36, #39, #147), L-27 (T5 #26, T1 #176). Author: gizmo API lacks multi-select/pivot/snap/proportional edit. Would solve A-6, A-5, A-8, B-23 at once.

## B-32. [rank 32] Pin bones to world (Maya-style)
- Difficulty 5 | Labels: enhancement | Milestone: M5
- Sources: L-07 (T1 #168). Out of scope; separate tool. Keep as reference only.

## Not actionable
- F-21 monetisation complaint; L-10, L-15 pricing (business; keep license clear, see List C).
- F-24 smooth f-curve between keys: resolved (proportional editing works, #49).
- F-40 Disney tangent optimisation question; F-41..F-48 answered questions.
- L-14 physics-like path speed: out of scope.
- F-10 root cause is Blender bug (kept as B-17 for workaround only).
- A-11 playback fps (Blender limit): docs only (List A).

---
# LIST C: Blender Extensions platform conversion (ordered tasks)

1. C-1 Create package layout: `motion_trail_3d/` with `__init__.py` (register/unregister from current file), plus `blender_manifest.toml`. Move 7500-line file into modules incrementally (start: keep single `__init__.py`, split later). Acceptance: folder zips and installs via Install from Disk on 5.2.
2. C-2 Write `blender_manifest.toml`: `schema_version = "1.0.0"`, `id = "motion_trail_3d"`, `version = "x.y.z"` (convert `bl_info` (1,2,26,20) to semver, e.g. `1.2.26`), `name`, `tagline` (<64 chars, no trailing period), `maintainer = "Name <email>"`, `type = "add-on"`, `blender_version_min = "5.2.0"` (consider `"4.2.0"` if 4.2 LTS tested), `license = ["SPDX:GPL-3.0-or-later"]`, `tags = ["Animation"]`, `website`.
3. C-3 License: confirm author's license permits GPL-3.0-or-later (original is paid add-on by Wayde Moss; Blender Extensions require GPL-compatible). Add `LICENSE` file, copyright header in files. Acceptance: legal sign-off on relicense/permission.
4. C-4 Permissions: manifest `[permissions]`. Needs: none expected (no network, no file writes by add-on). If it writes files/exports (trail-to-curve, B-22) add `files = "reason"`. Do not add `network`.
5. C-5 Drop `bl_info` (line 5-13) once manifest exists; version bump hook edits manifest not bl_info (per user CLAUDE.md). Acceptance: no `bl_info` in package.
6. C-6 Wheel-free: confirm no third-party imports (current imports: bpy, gpu, mathutils, blf, bpy_extras only; numpy ships with Blender) so no `wheels = []`. Acceptance: grep shows no external imports.
7. C-7 Fix extension rules: relative imports in package, no `sys.path` edits, no writing to add-on dir, use `bpy.utils.extension_path_user(__package__)` if state is stored, `__package__`-based `AddonPreferences.bl_idname`. Check prefs class (grep `AddonPreferences`) uses `__package__`.
8. C-8 Clean register/unregister: ensure handlers (depsgraph_update_post 7450, draw callbacks) removed on unregister; test enable/disable/reload loop. Check `persistent` comment (243) and B-9 load handler.
9. C-9 Validate: `blender --command extension validate motion_trail_3d/`, then `extension build --source-dir motion_trail_3d --output-dir dist`. Acceptance: no errors, zip installs on clean profile.
10. C-10 Repo hygiene: add `.gitignore` for dist/, update README with Extensions install steps (covers F-16), add docs (B-3), screenshots/GIFs.
11. C-11 Submission: submit to extensions.blender.org (requires review; mention that Blender-object controls and `frame_set` use may get reviewer comments). Add tags and icon/preview images. Covers L-22, L-23.
12. C-12 Release pipeline: git tag + GitHub release zip, optional self-hosted `index.json` repository for users on other versions.
13. C-13 Cleanup: remove "B41_FIXED" from filename/version label; keep a changelog file.

---
# Counts
- List A: 11 items. List B: 32 items (+ not-actionable section, 10 entries). List C: 13 tasks.
- Per-item "claimed fixed" checks: F-01, F-05, F-06, F-13, F-20 in B-10 (all plausibly fixed; F-02 plausibly gone).

# 03 Linked threads (footer "related topics" of Editable Motion Trails 3D)

Source: https://blenderartists.org/t/editable-motion-trails-3d/1197906 (footer links; /t/<id>.json has no suggested_topics, ids taken from page HTML). All posts of each thread fetched via Discourse JSON and filtered for motion trail relevance. Relevance is mostly demand/context; few concrete bug reports.

Legend: Fix? = fixable/addable in add-on (Y / Partly / N = needs Blender core). Diff = 1 (trivial) to 5 (very hard).

## T1. The New Animation System 2020 : Character animation system
URL: https://blenderartists.org/t/the-new-animation-system-2020-character-animation-system/1146794 (217 posts; trail-relevant: #12 #22 #27-33 #74 #89 #90 #102 #140-149 #158 #168 #172-197)
- Wishlist thread for Blender animation rework; editable motion paths repeatedly requested (Disney Research editable-curve demo as the target UX).
- Devs tracked "Motion path viewport editing", "Motion path revamp", "Faster motion path"; no delivery seen in thread. Author GuiltyGhost (Wayde Moss) confirms add-on stays Python, lists caveats (uses Blender objects as controls).
- Users want ghosting/onion skin combined with trails, fcurve-tweak live updates, pose-mode bones.

| id | type | summary | source post | add-on? | diff |
|---|---|---|---|---|---|
| L-01 | pain point | Built-in motion paths do NOT update when fcurves are tweaked; trail should update live from fcurve edits | T1 #140 (Leonard_Siebeneicher) | Y (core selling point; verify live update on fcurve/graph edits, keyframe type changes, NLA) | 2 |
| L-02 | feature | Ghosting/onion skin filtered by keyframe type (Extreme, Breakdown, Keyframe...) combined with trails; ghosts visible only near those poses | T1 #144 #149 | Partly (draw proxy ghosts via GPU batch of mesh at key frames; heavy) | 4 |
| L-03 | feature | Live update of ghosts and trails to avoid trial-and-error | T1 #149 | Partly (depends on L-02) | 4 |
| L-04 | feature | Ghost via duplicated object evaluated at frame offset (author idea; constraints to other objects break) | T1 #178 (GuiltyGhost) | Partly | 4 |
| L-05 | UX design | Dragging trail point left must move trail left; time (spacing) control mapped to local handles, not forced onto fcurve math; "fudge it" | T1 #197 (GuiltyGhost) re #195 dinhdong | Y (design rule; check existing handle-drag mapping) | 3 |
| L-06 | feature | Editable motion path should work on armatures / pose bones (Maya parity); old Bart Crouch add-on never worked well with rigs | T1 #29, #168 | Y if not complete (verify pose-bone trails, bone with parents/constraints) | 3 |
| L-07 | feature | Pin arbitrary bones / objects to world while moving others (Maya-style) plus trails | T1 #168 | N/Partly (out of scope; separate tool) | 5 |
| L-08 | perf | "Faster motion path" needed for real-time editing; trail recalculation speed on dense rigs | T1 #102 | Y (cache, partial range recompute, numpy sampling) | 3 |
| L-09 | feature | Comprehensive animator QoL not trail-specific: nudge/breakdowner sliders, sparse bake, tangent gizmo, converge to next key (AnimBot-like) | T1 #90 (JoshAnim) | Partly (breakdowner on trail control? low fit) | 3 |
| L-10 | licensing/market | Users willing to pay; confusion on whether devs can integrate paid add-ons; add-on may be ported to core later | T1 #172-176 | N (business; keep extension license clear) | 1 |
| L-11 | feature | Disney-style editable tangent motion curves: edit path with Bezier-like handles then re-fit fcurves | T1 #12 #27 #74 | Y (core idea of add-on; compare handle UX to Disney demo) | 4 |

## T2. Animation motion trail
URL: https://blenderartists.org/t/animation-motion-trail/1208377 (7 posts)
- User looking for trail + follow-path with speed control (roller coaster / gravity); bought Motiontrail3D after Ikeiwa's port.
- Key complaint in #7: still need Graph Editor to set key handles to FREE before trail edit works.
- Linked competitor: https://github.com/Ikeiwa/Blender-Motion-Trails

| id | type | summary | source post | add-on? | diff |
|---|---|---|---|---|---|
| L-12 | pain point | Must open Graph Editor and set keyframe handles to Free before trail editing works; add-on should auto-convert handle type (or offer one-click/auto option) | T2 #7 (antonvdh) | Y (auto set handle_left/right_type = FREE on edit, optional preference, undo-safe) | 2 |
| L-13 | feature | Trail follows a path/curve object with speed (ease) control | T2 #1 #3 | Partly (bake curve to trail / sample Follow Path; speed editing via spacing) | 4 |
| L-14 | feature | Physics-like speed along path (gravity, rollercoaster) | T2 #5 | N (out of scope; mention Follow Path + eval time) | 5 |
| L-15 | pricing | Price/version history ($20, old versions free 2.81-2.9) discourages new buyers | T2 #4 #5 | N (publish decision) | 1 |

## T3. Help needed for Motion trails Addon 2.8 update
URL: https://blenderartists.org/t/help-needed-for-motion-trails-addon-2-8-update/1170284 (32 posts)
- Port saga of Bart Crouch Motion Trail (contrib) to 2.8: Ikeiwa and obsurveyor ports; hard crash in pose mode on mode_set; finally recommends Editable Motion Trails 3D (#30).
- Strong demand for pose mode support, acceleration/speed gradient coloring, and inclusion in core.
- Old add-on feature to learn from: draws curve from selected bones' transform in real time, select/move/insert keys, acceleration/speed gradient lines.

| id | type | summary | source post | add-on? | diff |
|---|---|---|---|---|---|
| L-16 | feature | Pose mode / selected bones trail support is the main appeal for animators | T3 #16 #17 #19 #25 #27 | Y (verify and test thoroughly in 5.2) | 3 |
| L-17 | bug warning | Bart Crouch port hard-froze Blender: bpy.ops.object.mode_set(mode='EDIT') inside draw/handler hangs with keyframes in pose mode. Avoid mode_set/operators in draw or modal paths | T3 #20 #21 #23 #30 | Y (code audit: no bpy.ops mode switches in draw/timer; use data API) | 2 |
| L-18 | feature | Speed/acceleration gradient coloring of trail (acceleration lines) | T3 #20 | Y (per-vertex color in GPU batch; spacing/speed ramp) | 2 |
| L-19 | feature | Insert keyframes by moving/clicking trail points; select + move interaction | T3 #4 | Y (verify exists) | 2 |
| L-20 | feature | Pose bone trails in Object mode for armatures (manipulate bones without entering Pose mode) | T3 #16 | Partly | 3 |
| L-21 | pain point | Add-on tab not visible in viewport on 2.83 (UI registration issue in port) | T3 #29 | Y (confirm sidebar/N-panel tab appears in 5.2, Extensions manifest) | 1 |
| L-22 | feature | Core inclusion wish (3ds Max has it long); in extensions context treat as discoverability: publish on extensions.blender.org | T3 #8 | Y (extensions platform listing, tags: Animation) | 1 |

## T4. Motion trails that I can shape like a spline?
URL: https://blenderartists.org/t/motion-trails-that-i-can-shape-like-a-spline/1537531 (10 posts)
- Newbie wants Maya-style editable trails for bee flight path; workaround answers (Follow Path constraint on Bezier, shape keys + drivers, hooks).
- Add-on recommended (#5, #7): Motiontrail3D "exactly what I am looking for" but "not available for download for some reason".
- #10 (Hadriscus): editable motion trails are on animation revamp agenda, long way off.

| id | type | summary | source post | add-on? | diff |
|---|---|---|---|---|---|
| L-23 | availability | Add-on listed as unavailable for download; users cannot find it. Ensure live, findable store/extension page with clear current-version download | T4 #7 | Y (distribution) | 1 |
| L-24 | feature | Spline-like shaping with handles in 3D viewport (the core ask); also users think "trail = Bezier curve" so offer convert-to-curve / curve-to-trail workflow | T4 #1 #3 | Y (export trail as Bezier curve object; import curve as animation) | 3 |
| L-25 | doc | Built-in Motion Paths are pose-bone-only in practice, objects need bone workaround; users unaware objects also supported (Motion Paths do support objects in 2.8+ but users report confusion) | T4 #2 | Y (docs/marketing: object support, no bone hack) | 1 |
| L-26 | discoverability | Users learn of trails via word of mouth in threads; link to short GIF demos / tutorial | T4 #5 #8 | Y (README/tutorial) | 1 |

## T5. The big favorite Blender add-ons / extensions thread
URL: https://blenderartists.org/t/the-big-favorite-blender-add-ons-extensions-thread/1150541 (131 posts; only #26 relevant)
- #26 (xan2622) lists Editable Motion Trails 3D ($): 3D viewport editable trail, author arcs in world space, controls are normal Blender objects, selectable/transformable, trail updates real time even if the... (truncated in listing). No bugs or requests. Rest of thread unrelated.
- Useful only as marketing signal: add-on is community-recommended; same list names Flexi Bezier Tools (interactive Bezier editing in object mode) as adjacent UX reference.

| id | type | summary | source post | add-on? | diff |
|---|---|---|---|---|---|
| L-27 | UX note | Controls are normal Blender objects (selectable/transformable via native tools) - praised but is a stated hack (T1 #176: needs "lots of code to compensate"). Consider optional GPU-drawn gizmo/handles instead of empties to cut clutter and outliner pollution | T5 #26, T1 #176 | Y (gizmo API GizmoGroup; big refactor) | 4 |
| L-28 | competitor UX | Flexi Edit Bezier (direct segment drag, add point on segment, delete, subdivide) is a good model for trail segment editing | T5 #26 | Partly (drag-on-segment to add key) | 3 |

## Competitors / techniques to study
| Name | Link | Notes |
|---|---|---|
| Blender built-in Motion Paths | https://docs.blender.org/manual/en/latest/animation/motion_paths.html | Read-only curve of baked points; must recalc on fcurve edits (T1 #140); no editing; bones/objects; range based. Core roadmap items: "Motion path viewport editing", "Motion path revamp", "Faster motion path" (Blender projects, Animation & Rigging module). |
| Bart Crouch Motion Trail (contrib) | https://github.com/Ikeiwa/Blender-Motion-Trails | Free, old, crash in pose mode, no handle editing; shows speed/accel gradients. |
| Animtoolbox (Wayde Moss/Guilty Ghost, also credited Blender Market) | https://blendermarket.com/products/animtoolbox | Has editable motion path (#8 in T4); free version exists; also TEMP CONTROLS (bake selected controls to temporary rig), bake anim to ctrls. Study the temp-control workflow. |
| Maya Editable Motion Trails | https://help.autodesk.com/view/MAYAUL/2024/ENU/?guid=GUID-0A0AA5F9-5B09-43CB-A2E2-C4C6EF1D6C8F | Parity target named across threads. |
| Disney Research editable curve demo | referenced in T1 #12 #27 | UX target for trail+timing handles. |
| Flexi Bezier Tools | listed T5 #26 | Segment-level curve editing UX. |
| Onion Skin Renderer (Maya) | https://github.com/Viele/onionSkinRenderer | Reference for ghost + trail combo (T1 #142). |
| Blender Market Motiontrail3D page | https://blendermarket.com/products/motiontrail3d | Original product; reviews/Q&A there may hold more issues (not read). |

Notes: Maya help URL and Blender Market slugs are from knowledge, not verified; check before citing.

## Counts
28 items (L-01..L-28). Direct add-on fixes/small adds (diff 1-2): L-01, L-10(N), L-12, L-17, L-18, L-19, L-21, L-22, L-23, L-25, L-26. Largest asks: ghosting+trails (L-02..04), pose-bone support (L-06/16), gizmo-based controls (L-27), curve import/export (L-24).

## Top 5 for add-on
1. L-12 auto-set key handles to Free (no Graph Editor trip).
2. L-01 live trail update on fcurve edits (core advantage over built-in paths).
3. L-16/L-06 solid pose-bone support in 5.2; L-17 avoid mode_set/ops in draw (prior crash).
4. L-24 trail <-> Bezier curve convert (spline-like shaping expectation).
5. L-18 speed/acceleration gradient + L-27 gizmo controls instead of empties.

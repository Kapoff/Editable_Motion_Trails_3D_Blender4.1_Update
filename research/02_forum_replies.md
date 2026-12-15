# Forum replies: Editable Motion Trails 3D (BlenderArtists)

Source: https://blenderartists.org/t/editable-motion-trails-3d/1197906 (Discourse JSON, all 177 fetched replies, #2..#180; #157/#158 missing = deleted/hidden). Range: 2019-12-25 .. 2025-12-19. Author = GuiltyGhost (Wayde Moss). Author's own Known Bugs / Caveats list in post #1 excluded (see 01_author_known_issues.md).

Post URL = `https://blenderartists.org/t/editable-motion-trails-3d/1197906/<N>`. Column "Post" = `#N` (post number).
Author resp: Y = answered, P = partial / promised only, N = no reply.
Fixable in add-on: yes / partial / no. Diff: 1 trivial .. 5 rewrite.
Within each group: easiest first.

## Bugs

| ID | Type | Summary | Who, date, post | Dup of | Author resp | Fixable | Diff |
|---|---|---|---|---|---|---|---|
| F-01 | bug | `AttributeError: 'NoneType' object has no attribute 'name'` in `motion_trail_scene_update` (`ptr_active_object.deref().data.name`) when trail target is an Empty (no `.data`). | Taros 2020-02-10 #70 | - | Y: hot-patch posted (#71,#75), fixed in next update | yes (verify guard exists in current code) | 1 |
| F-02 | bug | Rigify generate fails: `Generation has thrown an exception: IDProperty "motion trail3D" does not support UI data`, even with trail off. Workaround: disable add-on / delete custom prop from metarig. Blender 3.0. | garfield5mm 2021-12-10 #149, #150, #153; AndyCuccaro 2021-12-29 #152, #154 | - | N | yes (don't leave addon custom prop on armature / skip UI data) | 2 |
| F-03 | bug | Dragging time handles moves them opposite to drag direction (Blender 3.6). | AndyCuccaro 2023-10-04 #168 | - | N | yes | 2 |
| F-04 | bug | Button tooltips (description popups) appear in wrong place. Blender 3.0. | adamearle 2022-01-31 #155 | - | N (generic "post bugs" #156) | partial (may be Blender-side) | 2 |
| F-05 | bug | Frame numbers / handles drawn only in one 3D viewport, not others; handles need "Extras" overlay on. | Carlosedubarreto 2020-08-12 #123, #124 | - | Y: fixed (#125, #127) | yes (re-test multi-viewport) | 2 |
| F-06 | bug | Error thrown by control-text rendering when zooming close to controls or switching to camera view (author-reported after optimisation update; workaround = disable text rendering). | GuiltyGhost 2020-09-30 #139 | - | Y (self, fixed) | yes | 2 |
| F-07 | bug | Handles cannot be moved when bone has "Connected" on (bone local location greyed out). Un-ticking Connected fixes. Tried 2.81 + 2.92. | Art_Vandelay 2021-08-30 #148 | related F-14 | N | yes (detect + warn, or map to rotation) | 2 |
| F-08 | bug | After saving and reopening a file, trail curves vanish; only `trailctrl_*` helper objects remain, handles dead; must delete empties/collection and rebuild. Hit again in 3.6 and 2024. | stanland 2020-02-14 #79; AndyCuccaro 2023-10-04 #168, 2024-10-22 #176 | - | Y: "delete collection, reactivate" (#80); #177 says by design (slow to re-init on load), proposes re-init button (see F-25) | yes | 2 |
| F-09 | bug | Not working with linked (library) armatures. | blend_rend 2020-02-20 #83 | - | P: "fix before next update" (#84), no confirmation | partial | 3 |
| F-10 | bug | Trail disappears when maximising viewport (ctrl+space) and again on restore; must re-enable each time. | eeeeeJack 2020-05-31 #112 | - | Y: calls it Blender bug, will fix once Blender does (#113, #116) | partial | 3 |
| F-11 | bug | Tool misbehaves with applied deltas; "creating a basic motion path doesn't work" (Blender 3.0, with screenshot). | adamearle 2022-01-31 #155 | - | N | partial (needs repro) | 4 |
| F-12 | bug | Occasional Blender crashes while working arcs (3.3/3.6 era); advice: save before use. | OmarTheMediocre 2023-10-23 #170 | - | N | partial (no repro) | 4 |
| F-13 | bug | Trail/control jitter: bug halved the update/sync rate (author-found). Plus control/trail desync and offset-rotation jitter. | GuiltyGhost 2020-01-31 #54, 2020-02-26 #88 | - | Y (self, fixed) | yes (already fixed) | 2 |

## Complaints

| ID | Type | Summary | Who, date, post | Dup of | Author resp | Fixable | Diff |
|---|---|---|---|---|---|---|---|
| F-14 | complaint | "Cannot move handles / controls snap back / cannot select" (cluster). Causes found in thread: handle type Automatic (set Aligned/Free), object-mode lock, pose mode (must be object mode), green handle not moving, "Extras" overlay hidden, bone Connected (F-07), controls only selectable via Outliner on 3.3.3. Top onboarding pain. | Shiroi_Akuma 2019-12-31 #31; Mazu 2020-01-31 #57; Taros 2020-02-01 #59; antonvdh 2020-02-21 #85; Art_Vandelay 2021-08-30 #148; OmarTheMediocre 2023-09-15 #162, #166 | F-07 | Y (FAQ, #58, #86) | yes (auto-set handle type, status hints/warnings, works in pose mode) | 2 |
| F-15 | complaint | Handles too big; non-editable (Auto/Linear) handles overlap and block selecting editable ones; expects handles only for keyed positions. Fix per author: "Rot Ctrl Scale"; hide with H. | eeeeeJack 2020-05-31 #112 | see F-23 | Y (#113) | yes | 2 |
| F-16 | complaint | Install confusion: zip containing a folder does not show the add-on (needs unzip + install `.py`, or zip containing only the file). Newbie "how to install"; could not get it to work on 4.1 / 4.2. | Carlosedubarreto 2020-08-18 #129, 2020-09-02 #135; The_real_NEZO 2024-09-03 #174; Black_Spider 2025-12-19 #180 | - | Y for 2.8x (#130, #136); N for rest | yes (proper package/extension zip) | 1 |
| F-17 | complaint | Lack of docs/tutorials: want step-by-step video and written docs, not GIFs; refused purchase for that reason. Timing/retiming workflow unclear. | Taros 2020-01-31 #55, 2020-02-01 #60; antonvdh #85; SquareRoot 2020-02-27 #89; obsurveyor #91; AndyCuccaro 2020-03-04 #92 | - | Y: videos made (#93), promised main-post docs (#103) | partial (in-addon help links / tooltips) | 2 |
| F-18 | complaint | Slow on heavy rigs: AutoRig Pro, 60-frame trail, viewport unusable; trail creation caches via whole-scene frame_set. Also low FPS while trail enabled (disabling view restores speed). | aditiapratama 2019-12-25 #3; Rangiz 2020-07-07 #117, #119; Carlosedubarreto 2020-09-18 #138 | - | Y: optimisation update promised (#137), autokey cost fixed (#140), scene-independent caching depends on Blender patches (#120, #146) | partial | 4 |
| F-19 | complaint | Poor scaling for dense mocap (100-5000 frames, every frame keyed, 24-120 fps, Rigify). Author: Blender-object controls are the main cost. | Dene 2020-10-13 #141 | F-18 | Y (#142) | partial | 5 |
| F-20 | complaint | Trail range tied to timeline preview range; changing it deactivates trail; cannot edit last loop key without delete/recreate; "Preview start/end 0" confusing. Request: set range in add-on menu. | Zruud 2020-04-14 #97, #99; SidV 2020-05-25 #105 | - | Y: delivered range independence (#121) | yes (done in old version; re-check) | 2 |
| F-21 | complaint | Monetising a core-style feature. Not actionable. Author later made 2.81-2.9 version free (2024-05-03), said add-on is a financial failure. | Hookflash 2019-12-26 #15, #17; thedaemon #16 | - | Y (#18, #172) | no | - |

## Suggestions / feature requests

| ID | Type | Summary | Who, date, post | Dup of | Author resp | Fixable | Diff |
|---|---|---|---|---|---|---|---|
| F-22 | suggestion | UI polish: dropdown arrow update, proper icons (offered to help with icons). | adamearle 2022-01-31 #155 | - | N | yes | 1 |
| F-23 | suggestion | Toggle to hide Auto/Linear (non-editable) tangents. | GuiltyGhost 2020-05-31 #113 (in reply to #112) | F-15 | self-proposed, delivered? unknown | yes | 1 |
| F-24 | suggestion | Smooth f-curve between selected keys without deleting points (turned out proportional editing already works). | Metin_Seven 2020-01-29 #46, #48, #50; thedaemon #51 | - | Y (#49) | yes (resolved) | 1 |
| F-25 | suggestion | Button to re-initialise stale trails after loading a file (keeps tracked bones, no manual reselect). Agreed by user. | GuiltyGhost 2024-10-23 #177; AndyCuccaro #178 | F-08 | Y: "might be better", not shipped in thread | yes | 2 |
| F-26 | suggestion | Change handle type on selected key straight from viewport (hotkey); expose operator vs override hotkey. | SidV 2020-05-27 #110 | - | Y: promised (#111); custom view3D hotkeys shipped (#121) | yes | 2 |
| F-27 | suggestion | Make handle types easier to grab (screenshot given). | adamearle 2022-01-31 #155 | F-14, F-15 | N | partial | 2 |
| F-28 | suggestion | Loop-key mode: edit first/last key together ("ping-pong") for seamless cycles. Currently multi-select controls + snap. | skuax 2019-12-25 #5, #7, #9, #12 | - | Y: "can add if more convenient" (#6, #10); no delivery seen | yes | 3 |
| F-29 | suggestion | Higher sample resolution (sub-frame points) on trail. Author asked if wanted. | GuiltyGhost 2020-01-29 #47 (to Metin_Seven) | - | self | partial | 3 |
| F-30 | suggestion | Viewport scale controls (author idea for roadmap, asked for ideas; no user reply). | GuiltyGhost 2020-03-22 #94 | - | self | yes | 3 |
| F-31 | suggestion | Non-synced retiming (per-handle time) (author idea). | GuiltyGhost 2020-02-01 #61 | - | self | partial | 4 |
| F-32 | suggestion | Tracker point that follows a skinned mesh vertex, or independent of intermediate bones moving; offset controls to fingertip arc. Offsets delivered; vertex tracking declined (perf); workaround = multi-trail dependency. | yolao 2019-12-30 #27, 2019-12-31 #29, 2020-04-18 #102 | - | Y (#28, #30, #103) | no (vertex) / yes (workaround) | 4 |
| F-33 | suggestion | NLA / Animation Layers support: trail exits when action changes, disappears when switching layers; want trail per layer and visible across layers. Author promised repeatedly (needs Blender NLA patches); not delivered in thread. | jock 2020-06-08 #115; LethDavidson 2020-08-18 #126, #128, #133; author #121, #132, #134, #140, #146 | - | Y: promised | partial | 5 |
| F-34 | suggestion | Use gizmos instead of real helper objects (less scene litter, no keyframing temp objects). "Awkward navigating using Blender objects." Author: gizmo API lacks multi-select/transform; objects give pivots, snapping, proportional edit. | William 2020-01-13 #36, #39; thedaemon #38; mikkle 2021-08-21 #147 | - | Y (#37, #40) | partial | 5 |

Already delivered features requested in thread (for reference, not tasks): multiple trails + dependencies (#26, #35), control offsets (#29, #32, #44), realtime scale curves (#62), custom panel category + view3D hotkeys + control names/frame numbers + scene-range sync (#121), dense-key proportional editing (#88), show-hidden-controls button (#88), camera relative parenting (#67, #68).

## Compatibility

| ID | Type | Summary | Who, date, post | Dup of | Author resp | Fixable | Diff |
|---|---|---|---|---|---|---|---|
| F-35 | compat | Generic "is it abandoned / please update / news on newer Blender" (most requested). | antonvdh 2021-12-29 #151; JTMangione 2022-12-22 #159; mikkle #160; Beven 2023-08-01 #161; man-yui 2024-02-25 #171; MShepelenko 2025-11-25 #179 | - | Y: "updating, post bugs" (#156); 2024-05-03 free-notice (#172); #175 asks what users want | yes | 3 |
| F-36 | compat | Blender 3.0: gumroad said 2.8+, but not working properly (see F-04, F-11, F-22, F-27). | adamearle 2022-01-31 #155; antonvdh #151 | F-35 | P (#156) | yes | 3 |
| F-37 | compat | Blender 4.0/4.1/4.2: add-on does not work / cannot install. Community fork updated GPU API (bgl removal); math OK, "UI lines can't draw above objects", old problems remain. | man-yui #171; lightkin 2024-08-26 #173 (fork: eternal2dlife/Editable_Motion_Trails_3D_Blender4.1_Update); The_real_NEZO 2024-09-03 #174 | F-35 | N | yes | 3 |
| F-38 | compat | Blender 5.0 support requested. | MShepelenko 2025-11-25 #179 | F-35 | N | yes | 3 |
| F-39 | compat | Blender 3.3.3: handles seemed unselectable; was Extras overlay hidden, not a version bug. | OmarTheMediocre 2023-09-15 #162, #166 | F-14 | N | n/a | 1 |

### Version timeline (as reported in thread)

| Blender | Status | Source |
|---|---|---|
| 2.79b | original target (author) | #37 |
| 2.81a | works (buyer) | #13 |
| 2.82a | "Tracker Points not working" - user confusion (object vs bone panel), works | #100-#102 |
| 2.83 | works (author test) | #114 |
| 2.91/2.92 | works per author; user got same handle issue due to Connected bone | #144, #148 |
| 3.0 | gumroad "2.8+" claim; user: not working properly (UI, tooltips, applied deltas, basic path); Rigify export error | #149, #151, #155 |
| 3.3.3 | handle selection confusion, resolved (overlay) | #162, #166 |
| 3.6 | works; time-handle drag inverted, reload needs rebuild | #163, #168, #176 |
| 4.0 | user asks how to run it, no answer | #171 |
| 4.1/4.2 | broken (bgl/GPU API); fork by lightkin partly works; others cannot install | #173, #174 |
| 5.0 | requested | #179 |

Author status: last substantive update ~2020-10; announced 2022-04 to support newer versions; 2024-05 made old build free; 2024-10 asked what users want; no new build in thread through 2025-12.

## Questions (all answered unless noted)

| ID | Type | Summary | Who, date, post | Dup of | Author resp | Fixable | Diff |
|---|---|---|---|---|---|---|---|
| F-40 | question | How close to Disney "tangent space optimization of controls"? What is missing? | parel 2019-12-29 #23 | - | N | no | - |
| F-41 | question | Performance on production rigs. | aditiapratama #3 | F-18 | Y (#4) | no | - |
| F-42 | question | Reset a trail / orange timeline bars; trail frame range. | yolao 2019-12-29 #29 | F-20 | Y (#30) | no | - |
| F-43 | question | How to edit timing visually; rotation controls. | Taros 2020-02-01 #60, 2020-02-17 #81 | F-17 | Y (#61, #82) | no | - |
| F-44 | question | Relative parenting with IK arm; what is it for. | SidV 2020-05-25 #105 | - | Y (#106) | no | - |
| F-45 | question | Compatible with Animation Layers add-on? | jock #115 | F-33 | Y (#116) | no | - |
| F-46 | question | Difference vs Ikeiwa Blender-Motion-Trails; vs Bart Crouch original (Ikeiwa bone version froze: `scene.frame_set` in draw callback). | semiller 2020-02-05 #63; skuax #19; GuiltyGhost #18, #20 | - | Y | no | - |
| F-47 | question | Works in 2.91/2.92? | AndyCuccaro 2021-01-11 #143 | - | Y (#144) | no | - |
| F-48 | question | Tracker points with skinned mesh / fingertip arcs. | yolao #27, #102 | F-32 | Y (#28, #103) | no | - |

## Counts and top requests

Total items: 48 (bug 13, complaint 8, suggestion 13, compat 5, question 9). Fixed/delivered per author in thread: F-01, F-05, F-06, F-13, F-20, F-26 (partly), F-24.

Most-requested (distinct posters):
1. Update for newer Blender (3.x/4.x/5.x) / "still alive?" - F-35/36/37/38, about 10 posters.
2. Handles cannot be selected/moved (onboarding, handle type, mode, overlay, Connected bone) - F-14/F-07, 7 posters.
3. Docs/tutorials and install help - F-16/F-17, 8 posters.
4. Performance (heavy rigs, mocap, whole-scene frame_set) - F-18/F-19, 4 posters.
5. NLA / Animation Layers support, and persistence/re-init of trail after file reload - F-33 (3 posters, repeatedly promised), F-08/F-25 (3 posters).

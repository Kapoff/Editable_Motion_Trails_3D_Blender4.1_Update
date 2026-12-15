# Wave 3 progress

| Issue | Status | Commit |
|---|---|---|
| #12 B-1 hide non-editable handles | done | 00def3f |
| #1 A-1 | already-fixed (closed) | none |
| #15 B-4 tooltips/icons | done | 0edcdbf |
| #22 B-11 | closed after audit | none |
| #19 B-8 | closed, not reproducible | none |
| #18 B-7 | closed, not reproducible | none |
| #17 B-6 | done (warning labels), Refs | b7839c7 |
| #16 B-5 | done (warning + tooltip), Refs | e5d4eaa |
| #3 A-3 lock time with value | done | 447c70c |
| #2 A-2 control filter | done | aa5ac27 |
| #20 B-9 re-init trails | done | d97df09 |
| #23 B-12 | already-fixed (closed) | none |
| #21 B-10 | partial, left open (needs GUI) | none |
| #25 B-14 insert key | done | 629f2e2 |
| #4 A-4 | already-handled (closed) | d97df09 |
| #24 B-13 speed gradient | skipped (needs GPU visual check) | none |
| #62-#69, #71 | already-fixed by Wave 1/2, awaiting GUI test | see Wave 1/2 |
| #5, #6, #26-#33 | not attempted | none |
| #43-#55 | done in Wave 6 | see Wave 6 |

# Wave 4 progress

| Issue | Status | Commit |
|---|---|---|
| #60 bone tail trail | done as display-only tracker point, Refs (needs GUI) | c3aa5cb |
| #70 smooth over range | done, closed (headless verified) | 5810252 |
| #57 retime from viewport | already present (Time Handles), closed | none |
| #61 NLA window loop | investigated, not reproducible, commented | none |
| #59 GPU overlay | investigated, too large, commented | none |

# Wave 5 progress

| Issue | Status | Commit |
|---|---|---|
| #29 linked armature message | done, Refs (override untested) | a2b9c94 |
| #33 trail to Bezier curve | done, closed (headless verified) | 2733ee4 |
| #32 fit control size to view | done as button, Refs | db16688 |
| #5 stale parent warning | done, Refs (GUI check) | 61a1006 |
| #6 harden controls | done (constraints+parent), Refs | a4cf30e |
| #26, #27, #28 | GUI-test only, commented | none |
| #30 loop key, #31 sub-frame | skipped, too large, commented | none |

# Wave 6 progress (Extensions packaging)

| Issue | Status | Commit |
|---|---|---|
| #43 C-1 package layout | done, closed (headless register x3 + path_to_curve OK) | c9a8a8d |
| #44 C-2 manifest | done, closed (validate + build OK) | 2eb9ccb |
| #46 C-4 permissions | none needed, closed (no network, debug file write off by default) | 2eb9ccb |
| #47 C-5 drop bl_info | done, closed | c9a8a8d |
| #48 C-6 no external imports | verified, closed (bpy, gpu, mathutils, blf, bpy_extras only) | none |
| #49 C-7 extension rules | prefs bl_idname = __package__, no sys.path edits, closed | c9a8a8d |
| #50 C-8 clean register/unregister | register/unregister x3 OK headless; handlers also covered Wave 1; left open for GUI enable/disable loop | none |
| #51 C-9 validate/build | done, closed (zip builds, 76 KB); install-from-disk untested | 2eb9ccb |
| #52 C-10 repo hygiene | .gitignore dist/ + README done; docs/screenshots missing, left open | 3aca05d |
| #45 C-3 license | not done: needs author permission/legal; left open | none |
| #53 C-11 submission, #54 C-12 release, #55 C-13 cleanup | not done / #55 partial (filename renamed) | none |

Notes: `dist` folder must exist before `extension build`. Zip not committed.

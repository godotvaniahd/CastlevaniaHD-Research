# DLL_FCpanther (Extra Stage "Origins" panther) (`DLL_FCpanther`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FCpanther.dll` (base `0x88280000`, PE `_scratch/dllpe/DLL_FCpanther.pe`, decompile `re/dllFCpanther_decompiled.c`, annotated `_scratch/dllann/FCpanther.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FCpanther` in `EnemyParam04.dat` (HP / ATK / DEF via `StageObjects._dlc_stats`). In-game name: unknown. Placed by 00_10 (N and H) as 3 `enemies[]` entries. Sprites: `enemies_dlc/02/dll_fcpanther/fcpanther` (anims 0 `wait`, 1 `jump`, 2 `run`), FCcommon anim 3 for the death flame. Godot: `godot/enemies/dll_fcpanther/enemy_dll_fcpanther.gd` (`EnemyDllFcPanther`), test `tests/enemies/dll_fcpanther_test.gd`, render `tests/tools/dll_fcpanther_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param unused (`vt+0x10` = the base no-op); Load / Init read (gravity on, probes, event 4 mask `0x24012` = the spawn drop, body rect from frame 0 box 0, dir from the facing vector); spawn drop +8 px per call; placed on 00_10 (`STATIC_CLASSES` + `DLC_SPRITES`, `stage_enemies_probe 00_10`: 3 placed, not skipped); no sounds
- [x] 3. State machine: states 0..4 read and built (wait, run, low leap, high leap (Hard), death); every constant from the listing
- [x] 4. Draw: anims 0 / 1 / 2 (restarted at each state entry), flip 2 when facing right (the art faces left), part 1 flame offset (0, -8), random flame flip; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000
- [x] 5. Boxes: hit flags `+0x1dc` = `0x40000069` (Load `vt+0x220`: hurt + contact + elements 0x20 / 0x40 on the contact attack); OPD frame boxes; body rect for the terrain
- [x] 6. Shots: none (the preload hook `vt+0x4` is the base no-op); child objects: none
- [x] 7. Effects: death = FCcommon anim 3 on part 1 (child node, freed with the owner, tested)
- [x] 8. Hit and death: `vt+0x7c` (`0x88292000`) -> `+0x44d3` (wakes it from state 0 only), `vt+0x80` (`0x88292010`) -> `+0x44d4` -> state 4; removed at the part 1 anim end (`+0x44d1`)
- [x] 9. Sounds: none (no function of the class calls a sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcpanther_render.gd`: both facings, run, low leap at a ledge, Hard high leap, death flame; nothing left after 5 s) + effects-free test
- [x] 12. Tests pass (`dll_fcpanther_test.gd` 29 checks; `dll_*_test`, `enemy_terrain_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1 / Update death 0; Godot matches; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Flush-wall turn (right wall probe 8 px out, body 11 px from the wall): shipped = presses on, turns only by the lost timer, leaps at ledges (Godot reproduces; play check open).
  - [x] b. Shipped behaviour cross-checked against the PS3 class `DLL_FCpanther` (2026-12-11, vtable map + symbol index, Xenon decompile as the judge): **agrees, no fix.** Overrides map onto the Xenon routines in the table: Initialize / PostInitLoading = Load `0x88291580` / Init `0x882916d0`, PreUpdate = spawn drop vt+0x14 `0x88291910`, UpdateParallel = Update `0x88291960`, OnDamage / OnDead = vt+0x7c / vt+0x80; no PS3 SetCreateShotParamList / SetInitParameter / OnRebirth (= the Xenon base no-ops at vt+4 / vt+0x10 / Reset, no shots as step 6). PS3 states Wait / Dash / JumpCliff / JumpHigh / Dead = Xenon 0..4; stateDash order = the Xenon run `0x88291ba0`: isTouchWall -> switchFlip, isOutRoom (lost timer, home room) -> switchFlip, isFloorEnd -> JumpCliff (low leap), isTargetUp -> JumpHigh (Hard only, Xenon `vt+0x40`), isTargetNear = the wake box. PS3 changeFlipToTarget / getDfferenceToTarget exist but the Xenon DLL has no such routine (the only turn helper `0x88291f90` takes a direction; the wait state `0x88291ab8` never faces the player), so no branch is missed. No shots, no child objects
  - [x] c. More the demo can give for this file: **names only** (stateDash / stateJumpCliff / stateJumpHigh / isOutRoom / isTargetUp / isFloorEnd / switchFlip) for the routines table; no values, no shader or compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason. None settled: the flush-wall turn depends on the host body-rect resolve (probe 8 px vs body 11 px), which is wrapper code, not the class; the PS3 names show the same wall -> flip rule but not the geometry, so it stays INFERRED with the 00_10 play check

## Behaviour (CONFIRMED from the DLL unless tagged; px, seconds)
Fields: `+0x44c0` state, `+0x44c4` previous state, `+0x44cc` dir, `+0x44d0` entered, `+0x44d1` done, `+0x44d2` spawn drop done, `+0x44d3` damaged, `+0x44d4` death, `+0x44d5` "reversed after a leap" (set once, never cleared), `+0x44d8` lost timer; `+0x4418..+0x4444` are written by Load (`+0x4434` = 1, `+0x442c` = -1, host `+0x1ec` / `+0x1e8` copies) and never read by the class (online sync fields, unread).
- **Load `0x88291580`**: part 0 anim 0 (looped), part 1 FCcommon anim 3 (once), variant `+0x222` = 0, gravity on, probe slots floor `(dir x 18, 6)` (dir is 0 here), ceiling `(0, -18)`, left wall `(-8, -14)`, right wall `(8, -14)`, event 4 mask `0x24012` (spawn drop), event 0 mask 0, hit flags `0x40000069`.
- **Init `0x882916d0`**: dir from the facing vector (`+0xbc` x >= 0 -> +1 and part flip 2, else -1 and flip 0) through the turn helper `0x88291f90` (also floor probe `(dir x 18, 6)`); part 0 scale 1; part 1 hidden at `(0, -8)`, layer 5, flip 2 when rand(0, 1000) < 500; body rect = frame 0 box 0 `(int x0, int y0 + 1, int x1, int y1 + 1)` (same as FCskl).
- **Spawn drop `0x88291910`** (`vt+0x14`, event 4): until `+0x44d2` y += 8 per call; the call that finds `+0x43` (airborne) clear sets it and clears the mask (still moves 8).
- **Update `0x88291960`**: done -> nothing. Death flag -> state 4 (previous = old state, flag cleared). Else damaged flag and state 0 -> state 1. The damaged flag is cleared in every case. Then the state function.
- **State 0 wait `0x88291ab8`**: entry: vx 0, anim 0 looped, home room `+0x21f` = own room. Wakes (state 1) in the target's room with `|dx| < 80` and `|dy| < 128`. Does not face the player.
- **State 1 run `0x88291ba0`**: entry: when the previous state was 2 and `+0x44d5` is clear -> reverse dir once (`+0x44d5` = 1); vx = dir x 150, anim 2 looped. Every update: a wall probe ahead (right `+0x264` when dir >= 0, else left `+0x260`) turns it round; else the **lost timer** `+0x44d8`: when <= 0 and the home room is not the own room -> timer = 1.0 and turn; when > 0 it counts down by dt. A turn = dir reversed, floor probe `(dir x 18, 6)`, vx = dir x 150, and the update ends. No turn: floor probe result 0 (no floor ahead) -> state 2 (low leap); else **only on Hard** (`vt+0x40`): same room, `|dx| < 60` and the player 40..80 px above (`-80 < dy < -40`) -> state 3 (high leap). The panther never turns to face the player.
- **State 2 low leap `0x88291dc0` / State 3 high leap `0x88291ea8`**: entry vy = -120 / -250, anim 1 once (6 + 6 ticks then frame 3 held); a wall ahead -> vx = dir x 16; rising and the ceiling probe set -> vy = 0; ends (state 1, previous = 2 or 3) when vy >= 0 and not airborne. vx stays dir x 150 from the run. Gravity = the host resolve.
- **State 4 death `0x88291960` tail**: v = 0, timer 0, part 0 hidden, part 1 (flame) shown, gravity and the four probe slots off; done at the part 1 anim end.
- Reset (`vt+0x144`) is the base no-op: the room / zone reset re-runs Load + Init (Godot `_reset`).
- **Wall turn at a flush wall (INFERRED consequence)**: the right wall probe is 8 px out, the body rect (`-11 .. 11`) holds the body 11 px from a wall, so the probe point stays ~3 px short of a flush wall tile and the panther presses on without turning (Godot reproduces it, tested); it turns by the lost timer (away from the home room), at ledges it leaps. To be seen in play on 00_10 (roadmap line).

## Shots (rule 9)
None: no shot, no child object.

## Routines (checklist step 1)
DLL object 0x44dc bytes; vtable `0x88281da8` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FCpanther.pe 88280000 88281da8`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x882913f0` (ctor `0x88292ab8`, "DLL_FCpanther") | `STATIC_CLASSES` | FAITHFUL |
| +0x0 | destructor | `0x88291510` | free | FAITHFUL |
| +0x4 / +0x10 / +0x18 | preload / set.dat param / pre-think | `0x88297108` (base no-op) | - | n/a |
| +0x8 | Load | `0x88291580` | `_load_state` | FAITHFUL |
| +0xc | Init | `0x882916d0` | `_init_state` | FAITHFUL (layer 3, depth 10000, default palette) |
| +0x14 | pre-update (event 4) | `0x88291910` | `_spawn_drop` (base) | FAITHFUL |
| +0x1c | Update | `0x88291960` | `_think` (base) + `_run` | FAITHFUL |
| states 0..3 | wait / run / low leap / high leap | `0x88291ab8` / `0x88291ba0` / `0x88291dc0` / `0x88291ea8` | `_wait`, `_running`, `_leap` | FAITHFUL |
| helper | turn / set dir | `0x88291f90` | `_face` | FAITHFUL |
| +0x7c / +0x80 | damaged / death flags | `0x88292000` / `0x88292010` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| +0x144 | Reset | base no-op | `_reset` (re-runs Load + Init) | FAITHFUL |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Flush-wall behaviour (see above): check in play that the panther really does not turn at a wall tile.

Read against the original side by side 2026-12-27 (M8/06): all states `0x88291960..0x88291ea8` in the raw code: same as ours.

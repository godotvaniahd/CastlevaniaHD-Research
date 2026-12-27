# DLL_FuHiguruma "Higuruma" (Extra Stage "The Legend of Fuma" fire wheel) (`DLL_FuHiguruma`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `The_Legend_of_Fuma/dll/enemy/DLL_FuHiguruma.dll` (base `0x89100000`; decompile `re/dllFuHiguruma_decompiled.c`, annotated with `tools/dll_annot.mjs`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FuHiguruma` in `EnemyParam07.dat`: **HP 40, ATK 18, DEF 10, EXP 300**, bestiary picture 88 (CONFIRMED data). In-game name: unknown (no text decoded for the DLC pictures); "Higuruma" (fire wheel / cart) is the class name. Placed by 00_11 (4 copies, set.dat param 0, flip 0). Sprites: `enemies_dlc/03/dll_higuru/higuru` (`p_higuru.opd`: 2 frames, one anim "walk" 9 / 14 ticks, frame 32 x 32, body box (-11, -25, 22, 25), pivot at the feet) and the shared `dll_fumacom/fumacom` set for the death explosion. Godot: `godot/enemies/dll_fuhiguruma/enemy_dll_fuhiguruma.gd` (`EnemyDllFuHiguruma`, a ground walker on `EnemyDllBase`), test `tests/enemies/dll_fuhiguruma_test.gd`, render `tests/tools/dll_fuhiguruma_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: no set.dat param (vt+0x10 is the default stub), Init (dir / flip from the facing vector, anim speed 0, body rect from the first frame box -> host terrain lists), host first-frame drop + the DLL spawn drop (+8 px per call until not airborne) through the shared walker base
- [x] 3. State machine: states 0 / 1 / 2 / 5 read and built; states 3 and 4 (hops with vy -260 / -80) are read and built too but nothing in the DLL enters them (no writer in the whole decompile and the Think)
- [x] 4. Draw: pivot (0, 0) = feet, anim 0 looped at speed 1 (0 until the first update), mirrored when facing right (art faces left); 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000, palette 0
- [x] 5. Boxes: the one OPD box (-11, -25, 22, 25) = hurt + contact, flags **0x40000109** (bit 0x100 = element 3 = fire; the player's fire resist applies); 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: none except the death effect record (no damage object; nothing to break)
- [x] 7. Effects: death = effect record {sprite list 1 (fumacom), anim 5 "boss bakuhatsu", layer 5, life mode 1, scale 1} at (x, y - 8), a stage effect that frees itself (tested)
- [x] 8. Hit and death: `+0x84` -> DLL `vt+0x7c` (flag `+0x44d3`: wakes state 0 -> 1) and `+0x88` -> `vt+0x80` (flag `+0x44d4` -> state 5) CONFIRMED; 2026-11-08: the host never removes a set.dat DLL enemy (the request `+0x231` is the zone respawn reset `0x82257160`, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): after the death state the hidden object only idles, so `removed` (hidden, no boxes, no update) is the same on screen
- [x] 9. Sounds: none (the DLL pushes nothing into its sound lists)
- [x] 10. Docs: this file, FACTS.md; INFERRED / unread items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fuhiguruma_render.gd`: both facings, roll, gap hop, death explosion, nothing left after 5 s); effects-free test
- [x] 12. Tests pass (`dll_fuhiguruma_test.gd` 17 checks, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1 / `0x89111e58` 0; Godot matches; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. Open items:
    - dead hidden wheel removal: shipped removed (INFERRED)
    - draw depth / palette row: shipped via the shared wrapper reads (INFERRED)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees (2026-12-11): PS3 overrides map onto the Xenon vtable `0x89101d98` exactly (Initialize `+0x8`, PostInitLoading `+0xc`, no SetInitParameter = `+0x10` stub, PreUpdate `+0x14` spawn drop `0x89111860`, UpdateParallel `+0x1c` Think `0x891118b8`, Terminate `+0x28`, OnDamage / OnDead `+0x7c` / `+0x80` = `0x89112028` / `0x89112038`). PS3 states stateWait / stateDash / stateJump / stateJumpHigh / statePop / stateDead = Xenon 0 / 1 / 2 / 3 / 4 / 5; Xenon 3 / 4 (hops with vy -260 / -80) have no writer in the shipped DLL (doc step 3), which fits PS3-only entry helpers (isTargetUp, isTargetNear, getDfferenceToTarget) that the Xenon DLL does not contain; PS3 checkWallHeightForJump / isTouchWall / isTouchCliff / isFloorEnd = the step probe `0x891120b0`, wall probes, floor probe, room ahead `0x89112048`. No shots. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (INFERRED): 3 = stateJumpHigh (vy -260), 4 = statePop (vy -80), `0x891120b0` = checkWallHeightForJump; no shader / data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled. Dead-wheel removal and draw depth / palette row stay INFERRED: both are host wrapper reads (shared, `0x82256b88` / the part record), the DLL class carries nothing for them and the PS3 `stateDead` / `ReleaseEnemy` bodies are unread.

## Behaviour (CONFIRMED from the DLL unless tagged; units px, seconds)
Speed 150 (no Hard variant in the code). Walker on the host base resolve (gravity on in Load, `vt+0x28c(1)`, body rect from Init, DLC_ENEMIES.md "Walker / zone / shot blockers").
- **Load `0x89111580`**: wall probes (-16, -8) / (16, -8), ceiling probe (0, -32), floor probe (dir x 18, 6) (`0x89111fc8` sets it with the direction), event mask `+0x44a0 = 0x24012`, gravity on.
- **Think `0x891118b8`**: done -> nothing. Death flag -> state 5; else damaged-alive flag in state 0 -> state 1; then the state function.
- **State 0 `0x8911197c`**: v.x = 0, anim speed 0, then state 1 in the same update.
- **State 1 walk `0x891119b8`**: entry v.x = dir x 150, anim speed 1. Each update: room here (`+0x221`) vs the room at (x + dir x 64, y) (`0x89112048`): if they differ or the wall probe on the motion side is hit (`+0x264` right / `+0x260` left): **turn** (dir flips, part flip, floor probe follows, v.x = dir x 150), stay in state 1. Otherwise: ground ahead (floor result at (x + dir x 18, y + 6) != 0) and no step -> keep rolling; **no ground (ledge) or a step** -> state 2.
- **Step probe `0x891120b0`**: floor probe (`0x823c2d80`) chained up to 5 times at x + dir x 40 from y - 2; true when the summed lift is negative and below 16 px (a rise of 1..15 px ahead).
- **State 2 hop `0x89111ae0`**: entry v.y = -200 (host gravity does the rest). Each update: room ahead differs -> turn (v.x = dir x 150); else wall ahead -> v.x = 0. Ceiling probe hit while rising -> v.y = 0. Lands (-> state 1) when v.y > -0.00001 and the object is not airborne.
- **States 3 / 4 `0x89111c08` / `0x89111d30`**: as state 2 with entry v.y = -260 / -80 (state 4 also turns on a wall); never entered.
- **State 5 death `0x89111e58`**: v = 0, part hidden, gravity and the wall / floor probes off, effect record at (x, y - 8), done.

## Routines (checklist step 1)
DLL object 0x44dc bytes; vtable `0x89101d98` (own overrides read with `tools/dll_vt.mjs _scratch/dllpe2/DLL_FuHiguruma.pe 89100000 89101d98`); strings: list 0 `data/enemy/DLL_higuru/p_higuru.opd`, list 1 fumacom.

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)`, name "DLL_FuHiguruma" | `0x891113f8` | `STATIC_CLASSES` | FAITHFUL |
| +0x8 | Load: probes, gravity, event mask | `0x89111580` | `_load_state` | FAITHFUL |
| +0xc | Init: dir / flip, anim speed 0, body rect, flags 0x40000109 | `0x89111688` | `_init_state` | FAITHFUL (depth / layer / palette from the part record, 2026-11-08) |
| +0x14 | spawn drop (+8 px per call) | `0x89111860` | `EnemyDllBase._spawn_drop` | FAITHFUL |
| +0x1c | Think | `0x891118b8` | `EnemyDllBase._think` + `_run` | FAITHFUL |
| states 0 / 1 / 2 / 3 / 4 / 5 | new / walk / hop / hop B / hop C / death | `0x8911197c` / `0x891119b8` / `0x89111ae0` / `0x89111c08` / `0x89111d30` / `0x89111e58` | `_new`, `_walk`, `_hop`, `_dying` | FAITHFUL (3 / 4 unreachable) |
| helpers | direction setter, room ahead, step probe | `0x89111fc8`, `0x89112048`, `0x891120b0` | `_set_dir`, `_ahead_room`, `_step_up` | FAITHFUL |
| +0x7c / +0x80 | damaged-alive / death flags | `0x89112028` / `0x89112038` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| host | wrapper class `0x821e1960`, effect spawner `0x82259bf0` | exe | `EnemyDllBase`, `spawn_effect` | read in outline (DLC_ENEMIES.md) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Removal of the dead hidden wheel (INFERRED removed); draw depth / palette row (shared wrapper reads).
2. States 3 / 4 have no writer (dead code, kept).

Read against the original side by side 2026-12-27 (M8/06): all states `0x891119b8..0x891120b0` in the raw code: same as ours.

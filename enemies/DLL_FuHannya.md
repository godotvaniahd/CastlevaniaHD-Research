# DLL_FuHannya (Extra Stage "The Legend of Fuma" flying head) (`DLL_FuHannya`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `The_Legend_of_Fuma/dll/enemy/DLL_FuHannya.dll` (base `0x89000000`; decompile `re/dllFuHannya_decompiled.c`, annotated with `tools/dll_annot.mjs`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FuHannya` in `EnemyParam07.dat` (decoded with the base layout, json `EnemyParam_dlc07.json`): **HP 20, ATK 17, DEF 10**, bestiary picture 86 (CONFIRMED data). In-game name: unknown (no text decoded for the DLC pictures); "Hannya" (the mask) is the class name. Placed by 00_11 (15 copies, N and H; set.dat param 2, flip 0 / 1). Sprites: `enemies_dlc/03/dll_hannya/hannya` (`p_hannya.opd`: 4 frames, anims 0 "head left", 1 "head right") and the shared `dll_fumacom/fumacom` set (sprite list 1 of the DLL) for the death effect. Godot: `godot/enemies/dll_fuhannya/enemy_dll_fuhannya.gd` (`EnemyDllFuHannya`), test `tests/enemies/dll_fuhannya_test.gd`, render `tests/tools/dll_fuhannya_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param (vt+0x10 -> `+0x44e0` = vertical range in tiles), Init (dir / flip from the facing vector); floor drop: the DLL never raises `+0x229` (host `+0x11d` is written from it in the sync-out, CONFIRMED); 2026-11-08: no first-frame drop CONFIRMED (the base first update `0x82240cb0` drops after Init only when host `+0x11d` = DLL `+0x229` is set and feet probes are registered; Init's sync-out `0x822555b8(9)` copies it, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal")
- [x] 3. State machine: all 5 states (new / patrol / step / dive with 3 sub-states / death) read from the DLL; one register-state reading (step-up probe sign, see Behaviour)
- [x] 4. Draw: pivot (0, 0) (frame offset -16, -16, 32 x 32), anim 1 looped at speed 1, mirrored when facing right (art faces left), part layer 5; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000 (Init 0x89011640, listing), palette 0
- [x] 5. Boxes: one OPD box (-9, -8, 18 x 18) = hurt + contact, flags default `0x40000009` (the DLL never sets `+0x1dc`); 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: none except the death effect record (no damage object; nothing to break)
- [x] 7. Effects: death = effect record {sprite list 1 (fumacom), anim 5 "boss bakuhatsu" (5 frames, 8 / 8 / 8 / 7 / 7 ticks), layer 5, life mode 1 = the anim length} at the head position, a stage effect that outlives the head and frees itself (tested)
- [x] 8. Hit and death: `+0x84` -> DLL `vt+0x7c` (hit flag, no effect), `+0x88` -> DLL `vt+0x80` (death flag -> state 4) CONFIRMED; 2026-11-08: the host never removes a set.dat DLL enemy (the request `+0x231` is the zone respawn reset `0x82257160`, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): after the death state the hidden object only idles, so `removed` (hidden, no boxes, no update) is the same on screen
- [x] 9. Sounds: none (the DLL pushes nothing into its sound lists `+0xec` / `+0xdc`; the host death path plays none, as DLL_FCbat)
- [x] 10. Docs: this file, FACTS.md; INFERRED / unread items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fuhannya_render.gd`: both facings, param 0 / 2, patrol, dive, death explosion, nothing left after 5 s); effects-free test
- [x] 12. Tests pass (`dll_fuhannya_test.gd` 20 checks, `stage_empty_stages_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity 0 only (no effect); Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. Open items:
    - dead hidden head removal (no `vt+0x29c` call; built as removed on the death update): shipped removed on death update (INFERRED)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees (2026-12-11): PS3 `DLL_FuHannya::` self-overrides map by the destructor rule onto the Xenon own overrides of vtable `0x89001d78` (`tools/dll_vt.mjs`): Initialize -> `+0x8` Load, PostInitLoading -> `+0xc` Init, SetInitParameter -> `+0x10` param, UpdateParallel -> `+0x1c` Think `0x890116e0`, Terminate -> `+0x28` `0x890116d0` (16 bytes, trivial, not in the decompile), OnDamage / OnDead -> `+0x7c` / `+0x80` (12-byte flag setters = `0x89011fa8` / `0x89011fb8`), GetOpdPath -> `+0x170`; PS3 PreUpdate (4 bytes) = Xenon `+0x14` blr stub. PS3 states stateInit / stateMove / stateUpDown / stateAttack / stateDead = Xenon states 0 / 1 / 2 / 3 / 4; helpers GetForwardRoomNo / GetUpDownRoomNo / isTargetNear / switchFlip / changeFlipToTarget / setHitEnable = the room probes ahead 64 / at y + 48, the column test `0x89011f38`, the dir flips, part 0 hidden. No shot or child-object method in PS3 (no CreateShot override) = none in Xenon. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (INFERRED until read): state 1 = stateMove (patrol), 2 = stateUpDown (step), 3 = stateAttack (dive), 4 = stateDead; `0x89011fc8` = GetUpDownRoomNo, `0x89011f38` = isTargetNear. No shader / data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled. Dead-head removal stays INFERRED: PS3 `stateDead` (288 bytes) and `ReleaseEnemy` bodies are unread (no Ghidra pass) and the Xenon host side (never removes a set.dat DLL enemy) is already CONFIRMED; a read of PS3 `stateDead` is M8/03 work.

## Behaviour (CONFIRMED from the DLL unless tagged; units px, seconds, f1 = dt)
Speed s = 120 (Hard 160; `0x89001cd4` / `0x89001cd8`). Position = the frame pivot. "Room" = the stage room id (`0x823c3150`, DLL callback `+0x48`) of a point; `room(self)` is `+0x221`, `room(target)` `+0x220`.
- **Think `0x890116e0`**: skipped once done. Death flag -> state 4. Then the state function. State 0 (first update): state 1, `y0` = y, `y1` = y + param x 16.
- **State 1 patrol `0x890117d8`**: on entry v = (dir s, 0), clock 0, trigger mode = rand(0, 100000) < 50000 ? A : B (re-rolled at every entry), latch 0. Each update: if the room 64 px ahead (x + dir x 64, y) is not the head's room -> param 0: turn around (dir flips, v.x = dir s); param != 0: state 2. Otherwise: while the pause flag is set count the clock up to 1.5 s (then clear it); then the trigger: mode A -> dive as soon as the column test holds; mode B -> latch when the player enters the column, dive when it has left it again. **Column test `0x89011f38`**: same room as the target, |tx - x| < 64, |ty - y| < 512.
- **State 2 step `0x890119f8`**: entry: dir flips (facing follows), v.x = 0, toggle flips (first time to 1), v.y = +s (toggle 1) or -s (0). Down (toggle 1): continue while y1 - (v.y dt + y) > 0 and the room at (x, y + 48) is the head's room; else y = y1. Up (toggle 0): same with y0 and `rem < 0`. Then v.y = 0, state 1 (walking the other way). So with param 2 a head walks to the edge, drops 32 px, walks back, at the other edge climbs 32 px, and so on.
  - Register-state reading: the up-branch call of `0x89011fc8` passes f1 = the register left over from the entry code: -1.0 on the entry frame when the dir was >= 0 (the flip code loads -1 into f1), otherwise dt (> 0, so the probe is below the head). Built that way (`_step`); it only matters at room edges.
- **State 3 dive `0x89011b70`**: entry: v = (0, +-s toward the target's y), sub 0. Sub 0: continue while v.y x (ty - (v.y dt + y)) > 0 and the room at (x, y +- 48 by the sign of the remaining distance) is the head's room; then dir toward the target (dir = +1 when tx >= x), v = (dir s, 0), clock 0, sub 1. Sub 1: clock += dt; continue while clock < 1.5 and the room 64 px ahead is the head's room; then v.x = 0, v.y = +-s toward the home level (y1 if toggle else y0), sub 2. Sub 2: continue while (home - (v.y dt + y)) v.y > 0; then v.y = 0, y = home, pause flag set (1.5 s of patrol without triggering), state 1.
- **State 4 death `0x89011df0`**: v = 0, part 0 hidden, `vt+0x28c(0)` (drop flag 0), the effect record (name index 1 = `data/enemy/DLL_fumacom/p_fumacom.opd`, anim 5, layer 5, scale 1) at the head, entered and done set at once. The host spawns it in `0x82259bf0` (p_com00-style effect object class `0x821e08c8`, life mode 1 = the anim length, update `0x822339d8`).
- Stats are the EnemyParam row (HP 20, DEF 10); the generic OnDeath `0x82247990` rewards run in the stage.

## Routines (checklist step 1)
DLL object 0x44e8 bytes; vtable `0x89001d78` (own overrides read with `tools/dll_vt.mjs _scratch/dllpe2/DLL_FuHannya.pe 89000000 89001d78`); strings: list 0 `data/enemy/DLL_hannya/p_hannya.opd`, list 1 `.../DLL_fumacom/p_fumacom.opd`.

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)`, name "DLL_FuHannya" | `0x890113f8` (ctor `0x890121b0`) | `STATIC_CLASSES` | FAITHFUL |
| +0x0 | destructor | `0x89011520` | free | FAITHFUL |
| +0x8 | Load: part (1, loop, list 0), part flags +0x2a / +0x66 = 1, fields | `0x89011598` | `setup` | FAITHFUL (flags +0x2a / +0x66 meaning unread) |
| +0xc | Init: dir / flip from the facing, part layer 5 / depth / palette | `0x89011640` | `_init_state` | FAITHFUL (depth / layer / palette from the part record, 2026-11-08) |
| +0x10 | set.dat param -> `+0x44e0` | `0x89011590` | `param` | FAITHFUL |
| +0x1c | Think | `0x890116e0` | `_think` | FAITHFUL |
| state 1 / 2 / 3 / 4 | patrol / step / dive / death | `0x890117d8` / `0x890119f8` / `0x89011b70` / `0x89011df0` | `_patrol`, `_step`, `_dive`, `_die` | FAITHFUL (step-up probe sign: register reading) |
| helpers | column test, room probe at a vertical offset | `0x89011f38`, `0x89011fc8` | `_column`, `_room_dy` | FAITHFUL |
| +0x7c / +0x80 | damaged-alive / death flags | `0x89011fa8` / `0x89011fb8` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| +0x58 / +0x170 | take event / string table | `0x89011378` / `0x890114d0` | - | NOT BUILT (names for the host; the table is read above) |
| host | wrapper class `0x821e1960`, effect spawner `0x82259bf0` | exe | `EnemyBase`, `_spawn_fx` | read in outline (DLC_ENEMIES.md) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Removal of the dead, hidden head (no `vt+0x29c` call in the DLL; built as removed on the death update, INFERRED).
2. First-frame floor drop consumer of host `+0x11d`, draw depth, palette row (shared wrapper reads).
3. Part record flags `+0x2a` / `+0x66` set by Load.

Read against the original side by side 2026-12-27 (M8/06): all states `0x890116e0..0x89011df0` in the raw code: same as ours.

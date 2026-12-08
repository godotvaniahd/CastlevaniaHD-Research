# Mummy (`mum`; in-game name unknown, DLC package 00 row)

Class `mum` (factory 0x8233bd38, ctor 0x8233bb98, vtable 0x821e4910, size 0xf3cc). Placed in 00_04 only: **12 set.dat enemies + 2 zones** (pool 3 / 5, spawnLimit 13 / 39, zone byte 10 = 1: no pre-drop). Sprites: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (`p_mum.opd`, 36 frames, 10 anims). Built 2026-11-07 in `godot/enemies/mum/enemy_mum.gd` (tests `tests/enemies/mum_exe_test.gd`, render `tests/tools/mum_render.gd`).

## Stats (CONFIRMED 2026-11-07: the missing row was in the DLC package)
Base `EnemyParam.dat` has no `mum` row (the named spawner skips the stat setup `0x82240538` when the name is not in the row map, stats would stay at the ctor 0), but **DLC package 00 `data/enemy/EnemyParam01.dat` carries `asyu` and `mum`**: HP **20**, ATK **15**, DEF 0, reward 200 (o18), common drop none at 5 % (o46 = 50), rare none at 2 % (o48 = 20), soul category 6 index 44 (o26) at 2.5 % (o2c = 25), bestiary picture 24 (o02, o4c = 1), element resist (o30..o3e) -10 / 0 / -10 / -25 / 50 / 0 / -25 / 25, ailment resist 0. Godot: `EnemyParam_dlc01.json`; `StageObjects._enemy_json` falls back to the DLC rows when an `enemy.json` has `stats: null`.

## Behaviour (read from the exe 2026-11-07; position = feet, art faces left, mode 0 = left / 2 = right)
- **Parts**: part 0 = body (anims 0 spawn, 1 walk, 2 wind-up, 3 hold, 4 throw end, 5 recoil, 6 walk back, 9 die), part 1 = `0x82242600(this, 7)` the effect sprite (anim 7 / 8, the blue swing arc), mesh part = `0x82242c88(this, 0x23)` = frame 35 (die sand); Load hides part 1 and the mesh.
- **State function pointer `+0xf3ac`**: spawn `0x8233cb68` (anim 0, t += dt, 2.0 s; Draw wipes the sprite in over 15 columns, 8 ticks each, from the art-right (back) edge; frame 0 has no box) -> main `0x8233cca0` -> attack `0x8233cfc0` -> main; OnDeath `0x8233c6d8` -> death `0x8233d3f8`.
- **Main**: entry (and every re-entry): anim 1 loop at speed 0.5 only when not already anim 1, t = 0, wait = frand(2.5, 3.5); **seen -> face the player (dx < 0 left), not seen -> random side**; each update t += dt, a ledge 8 px ahead (no floor within 18 px, `0x8224e7c0`) or a wall ray at y - 32, length 8 (`0x8224eaf8`, listing: f1 = 8) while standing turns it round; velocity (+-15, 0); not "no gravity" (corrected 2026-12-03; built on the base terrain step 2026-12-04, BT-3): Init `0x8233be48` registers frame 1 box 0 through `0x82243b90`, `+0x11d` stays 1, so the base collision gives gravity, slope follow and wall push-out every update ([ENEMY_AI.md](../ENEMY_AI.md) "Base terrain per class", fix BT-3). When t > wait: seen -> attack, else main again. **Seen** (`0x8233d788`) = same room as the check point (x, y - 21) or (other room, distance < 300 and a clear ray, mode 3).
- **Attack**: entry anim 2 once + part 1 anim 7, face the player (not seen: right), stop; sub 0 until 0.72 s -> shot requested (+0xf3c0), anim 3, part 1 hidden; sub 1 waits for shot status 3 or 1 -> anim 4; sub 2 waits for 3 or 2 -> anim 5 + part 1 anim 8; sub 3 until 0.51 s -> anim 6, part 1 hidden; sub 4 until 0.5 s -> main. **The ribbon shot is not built** (status stays 3 = "no shot", which the exe reads when the shot is gone).
- **Box rule** (`0x8233c768`): only box 0 of the frame, registered as hit + attack (flags 0x40000009, power ATK) whatever the box count (walk frames: box 1 ignored).
- **Death** (`0x8233d3f8`): anim 9, SE `VX_MUMMY_OUT`; t < 0.3: `vt+0x6c` palette 0..3 every 0.075 s (INFERRED as the palette shift: Reset passes 0); 0.3..0.9: body hidden, the sand mesh (frame 35) collapses (top sinks max(0, 225 d^2 - 50 d), bottom corners spread +-(75 d^2 + 20 d), d = t - 0.3) and a sand piece spawns whenever count <= d x 50 (30 in all): frame 26 + rand % 4 at (frand(x - 32, x + 32), y - 5), rising 30..90 px/s, spinning, 0.3 s, alpha 0.7 -> 0. Reset `0x8233ca68`: parts back, palette 0, state 0.

## Shots
**Ribbon shot** (ctor `0x824ec878`, vtable `0x821ecc10`, spec row 0x2c, frame 25 `hand` 32 x 8; built 2026-11-08 as `MumRibbon`, test `mum_ribbon_test`; read with the helpers `0x824d3cb8` = vec2 add, `0x82454930` = vec2 normalise, `0x822d2870` = sin and the PE constants): **Rule 9: NOT breakable** (CONFIRMED: `+0xb0` = owner bit | 2 from the builder `0x82533088(0, 0x2c)`, never bit 8, and nothing in the class ORs it in; the `|= 8` at `0x824ee250` is the Minotaur rock class). Hit flags `0x40000002` (enemy owner), power = the mummy's ATK. **Built by the Aux `0x8233bf50`** when `+0xf3c0` is raised (0.72 s into the attack) at part 0 + (+-10, -32) (left: -10), the aim mode from the target delta (`0x8233d638`: dist < 300: dy >= -50 -> 1 if dy < 0 else 2, dy < -50 -> 0; dist >= 300 -> 1). Start `0x824ecc50`: direction (+-cos a, -sin a), a = 0.8 / 0.25 / -0.25 rad for mode 0 / 1 / 2 (`0x821c497c`, `0x82103a2c`, `0x821dd1cc`), v0 = dir x (80, 80) (table `0x821c6268` index 8 = the enemy owner, kx = 40 + 5 m, ky = 72 + m), P0 = spawn point (an enemy owner is not followed: `0x824ece80` follows only owners with object flag bit 1), M = E = P0; the start block plays `Function_82250ad8(0x90, x, y)` (SE 0x90 `SE_EN_MAMMY_UDENOBI` at the point, step 9). **Out `0x824ed238`**: t starts at 0.02 and gains dt, u = 5 t, s = u (2 - u) clamped to 1, n = v0 / |v0|, a = (50 nx, 50 ny + 55), E = P0 + v0 s + 0.5 a s^2, M = P0 + v0 (0.4 s) + 0.5 a (0.4 s)^2 - (0, 2 s); t > 0.2 -> status `+0x194` = 1, state return. **Return `0x824ed9c8`**: t from 0, s = max(1 - u^2, 0), same E / M; t > 0.15 -> status 2, end state `0x8249c280` = sets the removed flag `+0x17` (CONFIRMED: the shot frees itself). The ribbon (`0x824ece80`) is the quadratic Bezier P0 / M / E at t = i / 8 (9 points), evaluated BEFORE the state moves the control points (one update lag), drawn by `0x824ed0f0` as 8 quads of half width 4 with the hand frame sliced in four u bands (0.1..0.9, band = segment & 3); the hit regions (`0x824ee058`, while `+0x208`) are one box per point (9), half size 0.4 (lane 0 of the vector at `0x821f8938` = (0.4, 0.4, 2, 2); the rect words take only lane 0 of each sum: CONFIRMED 2026-11-22). The mummy reads `+0x194` (0 / 1 / 2) or 3 when the handle is gone (`0x8233bf50` tail).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11).

- [x] 1. Routines table (every row has a status; the ribbon shot class is a named gap)
- [x] 2. Spawn: no set.dat param (vt+0x4c is the base nop), Init, floor drop (probe 0 = frame 1 box 0 bottom, `EXE_DROP`, zones too), facing = set.dat flip, EnemyParam row (DLC package 00), placed in 00_04 (12 static + 2 zones, `skipped` empty)
- [x] 3. State machine: all four states read and built, the shot status waits run on the real status; the not-seen side is bit 3 of one RNG draw (listing 0x8233cca0: bit set = right), a 50 % pick, `rng.randi() % 2` is the same distribution (CONFIRMED 2026-11-09)
- [x] 4. Draw (2026-11-15, Opus): parts, pivots, sand mesh as before; **spawn wipe rebuilt from Draw `0x8233c2c8`**: part 0 through the grid builder vt+0x14(1 row, 15 columns) (`0x823d46c8`, whole-frame UVs, screen-order columns, mirrored u 1 -> 0; FACTS "Part grid draw"), then n = floor(t / 0.1333), k = 14 - n: columns 0..k-1 collapse to zero width (unmirrored: left x := right x; mirrored: right x := left x), column k is partial with f = t / 0.1333 - n (unmirrored: left edge = right - f x width, its u = f; mirrored: right edge = left + f x width, its u = f: the whole-frame u makes that column show the frame squeezed between its own u and f), columns > k whole; the base draw is not called in the spawn branch. **Depths**: part 1 (the swing arc) is drawn after part 0 by the base draw `0x82241ba0` (+0.001) = in front (Godot child order); the sand mesh is the frame part's own grid draw command at the part's depth, and from 0.3 s into the death the body part is hidden and the sand part shown (`0x8233d3f8`), so nothing of the mummy overlaps it. Godot `_wipe` (Polygon2D, 15 quads), `mum_exe_test`, render looked at
- [x] 5. Boxes: first box only, hit + attack 0x40000009, power ATK
- [x] 6. Shots: the ribbon shot built from the exe (`MumRibbon`: motion, status 0 / 1 / 2, 9 hit points, draw; breakable NO, CONFIRMED; hit box lanes and SE 0x90 read 2026-11-22; open in the doc: draw orientation / uv direction, no render looked at)
- [x] 7. Effects: sand pieces / mesh / palette flash built; piece spin = frand(-pi, pi) (listing `0x8233df74`: f2 = 3.14159 from `0x828f6e60`, f1 = -f2), `vt+0x6c` of the sprite part = palette shift (wrapper Load copies record +0x5c to `vt+0x6c` = sprite +0x54 palette shift, FACTS; Medusa uses it the same way); pieces free themselves (test)
- [x] 8. Hit and death: base vt+0x30 / vt+0x84 nop / vt+0x58, OnDeath, death state built; **removal read 2026-11-09: no class code frees it** (the death state `0x8233d3f8` has no timeout, Draw `0x8233c2c8` returns without drawing from 0.9 s, the base kill `0x82246df0` sets `+0x1d2` at the blow); the object lingers invisible and only a zone respawn reset (`0x82249ef8`: wait frand(3, 5) s counted from the moment `+0x1d2` is seen) revives it. Godot: `EnemyBase.killed` (set in `kill()`), `zone_wait_from_kill` (mum opts in; the zone loop in `stage_objects.gd` counts from it), `removed` after the last piece fades only hides it
- [x] 9. Sounds: death `VX_MUMMY_OUT` (0x821e48fc, `0x825993b0` by name) and the shot start `0x82250ad8(0x90, x, y)` = SE id 0x90 = `SE_EN_MAMMY_UDENOBI` (exe id table, `se.json`); no other sound call in the class (helper list), p_mum.opd steps carry no event bytes (the 17 tail bytes of every step are one constant, the anim headers too); the shared hit / death sounds are the base
- [x] 10. Docs: values tagged here, FACTS.md, every INFERRED has a roadmap line
- [x] 11. Render looked at (`mum_render.gd`: both facings, spawn wipe, walk, attack, death + 5 s: nothing left) + effects-free test
- [x] 12. Tests pass (`mum_exe_test.gd`, `stage_00_03_04_09_load_test`)
- [x] 13. Terrain and base hooks (BT-3, 2026-12-04): Init `0x82243b90` frame 1 box 0 probes on `EnemyTerrain`, `+0x11d` = 1 (gravity), base fall / landing / walls; own ledge / wall rays (standing only, `+0x126`) kept (`enemy_bt2_terrain_test`, `mum_exe_test`, `base_terrain_render.gd mummy`)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Routines
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe mum ` (2026-10-31). Status per row below (2026-11-07).

Generated by `tools/enemy_routines.mjs mum`: class `mum`, factory 0x8233bd38, ctor 0x8233bb98, vtable 0x821e4910 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x8233bc80 | 0xb8 | free (children freed with the owner) | FAITHFUL |
| +0x8 | Load (sprites, sound groups) | 0x8233bd88 | 0xc0 | `setup()` (parts 0 / 1 / mesh, hidden at load) | FAITHFUL |
| +0x24 | Draw | 0x8233c2c8 | 0x410 | `_wipe`, `_collapse` | FAITHFUL (2026-11-15: 15-column grid wipe with the exe's partial-column u; mesh alone on screen) |
| +0x68 | Init | 0x8233be48 | 0x108 | `_init_state`, `EXE_DROP` | FAITHFUL |
| +0x6c | Aux update (shots, parts) | 0x8233bf50 | 0x35c | check point (x, y - 21) in `_can_see`; shot build | FAITHFUL (ribbon shot built 2026-11-08, `MumRibbon`) |
| +0x70 | Think | 0x8233c2b0 | ~0x18 | `_think` | FAITHFUL |
| +0x78 | Reset / respawn | 0x8233ca68 | 0x100 | `_reset` | FAITHFUL |
| +0x88 | OnDeath | 0x8233c6d8 | 0x8c | `_on_death` | FAITHFUL |
| +0x9c | Register boxes | 0x8233c768 | 0x2fc | `hurt_boxes` / `contact_boxes` | FAITHFUL |

Class-private functions reached from the slots (12; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x8233bc80 | 0xb8 | +0x0 |  | free (children freed with the owner) |
| 0x8233bd88 | 0xc0 | +0x8 | 0x8233cb68 | `setup()` (parts 0 / 1 / mesh, hidden at load) |
| 0x8233be48 | 0x108 | +0x68 |  | `_init_state`, `EXE_DROP` |
| 0x8233bf50 | 0x35c | +0x6c |  | check point (x, y - 21) in `_can_see`; shot build |
| 0x8233c2b0 | ~0x18 | +0x70 |  | `_think` |
| 0x8233c2c8 | 0x410 | +0x24 | 0x8233cb68 | `_wipe`, `_collapse` |
| 0x8233c6d8 | 0x8c | +0x88 | 0x8233d3f8 | `_on_death` |
| 0x8233c768 | 0x2fc | +0x9c |  | `hurt_boxes` / `contact_boxes` |
| 0x8233ca68 | 0x100 | +0x78 | 0x8233cb68 | `_reset` |
| 0x8233cb68 | 0x138 | +0x8 |  | `_spawn` |
| 0x8233d3f8 | 0x240 | +0x88 | 0x8233dcd0 | `_death` |
| 0x8233dcd0 | 0x2f8 | +0x88 |  | `_spawn_piece` |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10ac | ref | 0x82250650 0x82382ed8 0x823c6648 | +4 0x823c65b0, +c 0x82239208 | 0x8233c768 | ;  | |
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x8233c768 | ;  | |
| 0x821e49c0 | ctor | 0x8233dcd0 | +0 0x8233dc78, +c 0x8233db80 | 0x8233dcd0 | ;  | |

Shared helpers called (not walked; most-used first):

0x822400e0(5) 0x82242798(2) 0x823c3150(2) 0x8225cec0(2) 0x82241df0(1) 0x825fc588(1) 0x82240b88(1) 0x82242c88(1) 0x82242600(1) 0x82241ba0(1) 0x82243b90(1) 0x824ec878(1) 0x8233d638(1) 0x82247990(1) 0x823d4098(1) 0x823c4c40(1) 0x8233cca0(1) 0x825993b0(1) 0x822334a8(1) 0x825c08c8(1) 0x825c0958(1) 0x822328e8(1)

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1): `0x8233bf50` writes P + (0, -21) (`0x821f9780`) (CONFIRMED); built AIM-2 (`enemy_aim_box_test`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".

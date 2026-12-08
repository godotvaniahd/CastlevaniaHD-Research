# DLL_PSkillerf (Extra Stage "The One Who Is Many" skeleton fish) (`DLL_PSkillerf`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `The_One_Who_is_Many/dll/enemy/DLL_PSkillerf.dll` (base `0x88700000`; decompile `re/dllPSkillerf_decompiled.c`, annotated with `tools/dll_annot.mjs`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_PSkillerf` in `EnemyParam_dlc02.json` (base layout): **HP 30, ATK 23, DEF 5** (CONFIRMED data). In-game name: unknown (no text decoded for the DLC pictures); "killer fish" is the class name. A live fish that swims sideways and dies into a skeleton. Placed by 00_03 (N and H). Sprites: `enemies_dlc/04/dll_pskillerf/uo` (`p_uo.opd`: 15 frames, anims 0 idle / 1 swim / 2 turn; frame 14 = the dead skeleton, used by no anim). Godot: `godot/enemies/dll_pskillerf/enemy_dll_pskillerf.gd` (`EnemyDllPSkillerf`), test `tests/enemies/dll_pskillerf_test.gd`, render `tests/tools/dll_pskillerf_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param unused (vt+0x10 is a 4-byte return), Init (dir / flip from the facing vector), **no floor drop** (Load calls `vt+0x28c(0)`: host `+0x11d` = 0, CONFIRMED), the fish floats
- [x] 3. State machine: all 5 states (new / wait / swim with 4 sub-states / death with 2 / dead) read from the DLL; the RNG callbacks are the host's (Godot RNG)
- [x] 4. Draw: part 0 = anim 0 looped (idle) / 1 (swim) / 2 (turn, once), part B0 = frame 14 (vt+0x38c(0xe, 0), the second part vector `+0x2c4`), mirrored when facing right (art faces left); 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000, palette 0
- [x] 5. Boxes: OPD boxes per frame (32 x 16 body, a 12 x 24 box on frame 8) = hurt + contact, flags default `0x40000009`; 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: none (the death puffs are plain p_com00 effects, no damage object, nothing to break)
- [x] 7. Effects: death = 3 p_com00 effects (particle record type 0, variant 3 = anim 3 "fire small", ctor `0x8222d4d0`) at x + (i - 1) x 20 + frand(-8, 8), y + frand(-8, 8), no velocity; stage children that free themselves (tested)
- [x] 8. Hit and death: `+0x84` -> DLL `vt+0x7c` (flag `+0x44e4`, never read) and `+0x88` -> `vt+0x80` (flag `+0x44e5` -> state 3) CONFIRMED; 2026-11-08: the host never removes a set.dat DLL enemy (the request `+0x231` is the zone respawn reset `0x82257160`, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): after the death state the hidden object only idles, so `removed` (hidden, no boxes, no update) is the same on screen
- [x] 9. Sounds: SE 0x38 at death (sound vector `+0xec` {0x38, x, y}); the swim, turn and hit make none
- [x] 10. Docs: this file, FACTS.md; INFERRED / unread items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_pskillerf_render.gd`: both facings, idle, swim, brake, turn, death skeleton + puffs, nothing left after 5 s); effects-free test
- [x] 12. Tests pass (`dll_pskillerf_test.gd` 15 checks)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity Load 0 (no effect), wall slots only; Godot: no lists; nothing to change)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Behaviour (CONFIRMED from the DLL unless tagged; units px, seconds, f1 = dt)
Max speed 59.94 (Hard 89.91), acceleration 71.85606 (Hard 0.03 x 3592.803 = 107.78409), wait 2 (Hard 1) (Load `0x88711638`). Position = the frame pivot (28, 16).
- **Host prelude (every Think, before the DLL update)**: the DLL asks for terrain probes through its `+0x268..+0x26b` enable bytes and `+0x238..+0x254` offsets (host `0x82252e88`, listing read): Load enables two, wall-left `0x823c2468` at (x - 32, y + 16) -> `+0x260` and wall-right `0x823c2720` at (x + 32, y + 16) -> `+0x264` (`StageHit.edge_l` / `edge_r`, non-zero = blocked). The other two (floor `0x823c2d80` -> `+0x258`, ceiling `0x823c29c8` -> `+0x25c`) stay disabled. Slot map of the 4 probes: enable `vt+0xcc/0xd0/0xd4/0xd8` (bytes `+0x268..+0x26b`), offsets `vt+0xe0/0xe8/0xf0/0xf8` (`+0x238/+0x240/+0x248/+0x250`), results `vt+0xbc/0xc0/0xc4/0xc8` (`+0x258/+0x25c/+0x260/+0x264`); reusable by every DLL enemy.
- **Think `0x88711848`**: death flag -> clock 0, state 3, sub 0. State 0 -> 1. State 1: clock += dt, at >= wait -> state 2. State 2: `0x88711948`; true -> state 1. State 3: `0x88711cc0`; true -> state 4 (nothing). Every state change zeroes the clock and the sub-state.
- **State 2 swim `0x88711948`**, dir = +-1, speed v, duration D: sub 0: clock 0, D = frand(0, 1) + 2, v = 0, anim 1 looped, sub 1. Sub 1: blocked ahead (dir >= 0: right probe, else left) -> v = 0, velocity 0, **turn** (sub 2, anim 2 once). Else if v <= max / 2 or the forward ray (callback `+0x449c` = `0x8224e890`: from (x + dir x 32, y + 16) along (dir, 0), 4096 px, mode 3, 16 px sampling, distance to the first solid cell, 0 when none) is longer than 16: v = min(v + acc dt, max), velocity = (v dir, 0), clock += dt, continue while clock < D; else sub 3 (brake). Sub 2: wait for the anim end, dir flips (+ record flip), anim 1 looped, sub 1; if D - clock >= 2 keep swimming, else anim 0 looped and the state ends. Sub 3 brake: v -= acc x 2.5 x dt; while v > 0 and not blocked velocity = (v dir, 0); else v = 0, velocity 0, and if D <= clock anim 0 looped, end; else turn (sub 2). A wall in sub 1 turns even when the time is up.
- **State 3 death `0x88711cc0`**: sub 0: part 0 hidden, part B0 (frame 14) shown; if part 0's anim id is 2 (turning) dir = -dir; B0 flip by dir; velocity 0; 3 puffs + SE 0x38. Sub 1: clock += dt; colour alpha = int((0.8 - clock before the add) x 318.75) & 0xff; at clock >= 0.8 B0 is hidden and the state ends.
- Stats are the EnemyParam row; the generic OnDeath `0x82247990` rewards run in the stage.

## Routines (checklist step 1)
DLL object 0x44ec bytes; vtable `0x88701d70` (own overrides read with `tools/dll_vt.mjs _scratch/dllpe2/DLL_PSkillerf.pe 88700000 88701d70`); strings: list 0 `data/enemy/DLL_PSkillerf/p_uo.opd`.

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)`, name "DLL_PSkillerf" | `0x887114e0` (ctor `0x88712188`) | `STATIC_CLASSES` | FAITHFUL |
| +0x8 | Load: part A0 anim 0, part B0 frame 14, drop flag 0, probe offsets, speeds | `0x88711638` | `setup` | FAITHFUL |
| +0xc | Init: dir / flip from the facing vector | `0x887117d8` | `_init_state` | FAITHFUL |
| +0x1c | Think | `0x88711848` | `_run` | FAITHFUL |
| state 2 / 3 | swim / death | `0x88711948` / `0x88711cc0` | `_swim`, `_dying` | FAITHFUL |
| +0x7c / +0x80 | damaged-alive / death flags | `0x88711928` / `0x88711938` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| host | probes, ray callback `+0x449c`, particle spawner `0x822592e8`, sound vector | exe | `_probes`, `_ray_ahead`, `_death_fx` | FAITHFUL (p_com00 variant table INFERRED to [0, 6) = anims 0..5; this class uses the default 3) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Removal of the dead, hidden fish (no `vt+0x29c` call in the DLL; built as removed when the fade ends, INFERRED).
2. Draw depth, palette row, box registration (shared wrapper reads).
3. No hit reaction exists in the DLL (flag `+0x44e4` is never read).

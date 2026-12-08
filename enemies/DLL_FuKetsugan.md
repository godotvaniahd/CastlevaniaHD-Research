# DLL_FuKetsugan "Ketsugan" (Extra Stage "The Legend of Fuma" hovering head with a stretching tail) (`DLL_FuKetsugan`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `The_Legend_of_Fuma/dll/enemy/DLL_FuKetsugan.dll` (base `0x89080000`; decompile `_scratch/dllpe2/FuKetsugan.c`, annotated with `tools/dll_annot.mjs`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FuKetsugan` in `EnemyParam07.dat`: **HP 40, ATK 18, DEF 15, EXP 300**, bestiary picture 87 (CONFIRMED data). Name from the sprite folder `dll_ketsugan` (the in-game text of the DLC pictures is not decoded). Placed by 00_11 (6 copies, set.dat param 0, flip unused). Sprites: `enemies_dlc/03/dll_ketsugan/ketsugan` (`p_ketsugan.opd`: 12 frames; anim 0 "fly" frames 0 / 1 at 14 / 18 ticks, 1 "atack 1" frames 0, 2, 3, 4, 5 at 4 / 4 / 6 / 6 / 6 (the tail grows), 2 "atack 2" (the `head 2` variant, never played), 3 "atack 1 end" = anim 1 reversed, 4 "atack 2 end") and the shared `dll_fumacom/fumacom` set for the death explosion. Godot: `godot/enemies/dll_fuketsugan/enemy_dll_fuketsugan.gd` (`EnemyDllFuKetsugan`, a flier on `EnemyDllBase`, `walker = false`), test `tests/enemies/dll_fuketsugan_test.gd`, render `tests/tools/dll_fuketsugan_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: no set.dat param (vt+0x10 default stub), no DLL spawn drop (event masks 0; `+0x229` never raised: fliers have no drop), Init (random start offset, anim 0), state 0 stores the home position and room
- [x] 3. State machine: 0 init / 1 idle weave / 2 chase / 3 tail attack / 4 return home / 5 death read from the DLL and built
- [x] 4. Draw: part 0 anim 0 looped, anims 1 and 3 once, never flipped (art as baked); the part draw offset (+0x40 / +0x44) = the weave replicated (radius 8, 0.4 s, blend x 2.5); draw depth `+0x43fe` x 0.002 x 2 and palette row `+0x5c` (= `+0x222` = 0) applied (`part_layer` / `part_depth`); the fields Init writes at `+0x4418..+0x4444` are the custom body region record (`+0x4418` = 1, part 0, DLL part list `+0x108`: DLC_ENEMIES.md "DLL part lists", read 2026-11-09); 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000, palette 0 **Applied in the code (`part_layer` / `part_depth` / palette row 0) and ticked 2026-11-09.**
- [x] 5. Boxes: OPD box rule (box 0 = body hurt + contact `0x40000009`, box 1 = contact only); the tail also pushes a DLL hit region = OPD box 1 of the part's current frame (vt+0x2cc(0) record 1; anim 1 / 3 only), flags `0x40000081`, power `vt+0x260` = DLL `+0x1f0` = host ATK `+0xa8` (CONFIRMED 2026-11-08, FACTS "DLL attack power"); the part offset (the weave) moves the registered boxes (2026-11-08: `0x82256b88` takes the box at the part point, position + offset; Godot fixed: boxes stayed at the object point); 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: none (the tail is a region record, not an object; nothing to break, rule 9: no)
- [x] 7. Effects: death = effect record {fumacom anim 5, layer 5, life mode 1, scale 1} at (x, y) + the draw offset, a stage effect that frees itself (tested)
- [x] 8. Hit and death: `+0x84` -> DLL `vt+0x7c` (flag `+0x44d2`, cleared every Think, never acted on) and `+0x88` -> `vt+0x80` (flag `+0x44d3` -> state 5) CONFIRMED; 2026-11-08: the host never removes a set.dat DLL enemy (the request `+0x231` is the zone respawn reset `0x82257160`, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): after the death state the hidden object only idles, so `removed` (hidden, no boxes, no update) is the same on screen
- [x] 9. Sounds: none (the DLL pushes nothing into its sound lists)
- [x] 10. Docs: this file, FACTS.md; INFERRED / unread items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fuketsugan_render.gd`: idle weave, chase, tail out, death explosion, nothing left after 5 s); effects-free test
- [x] 12. Tests pass (`dll_fuketsugan_test.gd` 22 checks, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity 0 only (no effect); Godot: no lists; nothing to change)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Behaviour (CONFIRMED from the DLL unless tagged; units px, seconds)
Speed 50 (Hard 80). A flier: the DLL writes the velocity, the host integrates it (no terrain probes, no gravity). The target is the player chosen through the DLL multi-player list (`+0x448c`, id `+0x44d8`); built as the single nearest player (INFERRED for co-op, as FCcrow).
- **Weave** (draw offset, part `+0x40 / +0x44`): the offset blends from a start point to a goal point, both on a circle of radius 8 at a random angle (host float rand `+0x43f8(0, 2 pi)`): `t = clamp(clock x 2.5, 0, 1)`; at clock >= 0.4 the offset becomes the goal, a new goal is drawn (if both components keep their sign against the previous goal, y is mirrored) and the clock restarts. Init draws the first offset on the circle.
- **State 0 (Think `0x89091750`)**: home position = `+0xa4 / +0xa8`, home room = own room (`vt+0xa4`), state 1.
- **State 1 idle `0x89091890`**: v = 0, weave. In range (`0x89092a10`: the target's room = the home room, |dx| < 128, |dy| < 128) and the default target id valid -> state 2.
- **State 2 chase `0x89091b00`**: entry anim 0 (restarted only if it was another), chase timer 0, velocity = 50 (Hard 80) x (unit vector toward (target x, target y - 80) + rand(-0.3, 0.3) per component); vector and jitter are redrawn at every 0.4 s weave step. While the target is in the home room: chase timer < 3 -> += dt and nothing else; after 3 s, if the target is within |dx| < 32 and 0 < dy < 112 below: v = 0, state 3. Target not in the home room: the lost timer grows and is > 0 on the next update -> state 4.
- **State 3 tail `0x89091fe8`**: entry anim 1 ("atack 1"; the part variant `+0x08` default is 0, so the `head 2` anim 2 is never used), v = 0, sub-state 0. Every later update pushes the hit region (OPD box 1 of the part's current frame, flags `0x40000081`); the anim ends after 26 ticks (0.43 s: tail box height up to 65, frames 2..5) -> anim 3 (the same frames reversed) 26 ticks -> state 2 (chase timer restarts: another 3 s before the next tail).
- **State 4 return `0x890922d8`**: entry anim 0, weave, velocity 50 (Hard 80) x (unit vector to the home position ((0, 1) when already there) + jitter), redrawn every 0.4 s. Each update: if either axis still has `v x (home - (pos + v dt)) > 0` keep flying, switching to state 2 when the target is in range; when neither does: v = 0, position = home, state 1.
- **State 5 death `0x89092798`**: v = 0, part hidden, gravity off (`vt+0x28c(0)`), effect record at (x, y) + the draw offset, done.

## Routines (checklist step 1)
DLL object 0x44f8 bytes; vtable `0x89081da0` (own overrides read with `tools/dll_vt.mjs _scratch/dllpe2/DLL_FuKetsugan.pe 89080000 89081da0`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)`, name "DLL_FuKetsugan" | `0x890913f0` | `STATIC_CLASSES` | FAITHFUL |
| +0x8 | Load: part 0, event masks 0, param 0 | `0x89091598` | `_init` | FAITHFUL |
| +0xc | Init: palette, depth, random start offset | `0x890915f8` | `_init_state` | FAITHFUL (depth, palette, base fields not replicated) |
| +0x1c | Think | `0x89091750` | `EnemyDllBase._think` + `_run` | FAITHFUL |
| states 1..5 | idle / chase / tail / return / death | `0x89091890` / `0x89091b00` / `0x89091fe8` / `0x890922d8` / `0x89092798` | `_idle`, `_chase`, `_attack`, `_return`, `_dying` | FAITHFUL (tail power INFERRED) |
| helpers | aim vector, in-range test, list lookups | `0x89092918`, `0x89092a10`, `0x89094d68` / `0x89094e00` | `_aim_to`, `_in_range` | FAITHFUL (single target) |
| +0x7c / +0x80 | damaged-alive / death flags | `0x89092b40` / `0x89092b50` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| host | wrapper class `0x821e1960`, effect spawner `0x82259bf0` | exe | `EnemyDllBase`, `spawn_effect` | read in outline (DLC_ENEMIES.md) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. (Closed 2026-11-08: tail power `vt+0x260` = host ATK `+0xa8`; the float `vt+0x254` = host `+0x208` re-hit time; removal, draw depth / palette row and the box offset closed too, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal".) Open: multi-player target selection (default id `+0x44bc`).

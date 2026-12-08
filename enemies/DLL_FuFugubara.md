# DLL_FuFugubara "Fugubara" (Extra Stage "The Legend of Fuma" walker that stops to fire a shot) (`DLL_FuFugubara`)

DLC enemy class (`DLL_*`), built 2026-11-06 (shot object built 2026-11-08, see "Shots") from the DLL `The_Legend_of_Fuma/dll/enemy/DLL_FuFugubara.dll` (base `0x88e80000`; decompile `_scratch/dllpe2/FuFugubara.c`, annotated with `tools/dll_annot.mjs`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FuFugubara` in `EnemyParam07.dat`: **HP 40, ATK 19, DEF 10, EXP 200**, bestiary picture 83 (CONFIRMED data). Name from the sprite folder `dll_fuguba` (the in-game text of the DLC pictures is not decoded). Placed by 00_11 (18 copies, set.dat param 0, flip 0 / 1). Sprites: `enemies_dlc/03/dll_fuguba/fuguba` (`p_fuguba.opd`: 5 frames; anim 0 "walk" frames 0 / 1 / 2 at 12 ticks, anim 1 "attack" frame 3 at 28 ticks, frame 4 "tama" 16 x 16 = the shot picture; art faces left) and the shared `dll_fumacom/fumacom` set for the death explosion. Godot: `godot/enemies/dll_fufugubara/enemy_dll_fufugubara.gd` (`EnemyDllFuFugubara`, a ground walker on `EnemyDllBase`), test `tests/enemies/dll_fufugubara_test.gd`, render `tests/tools/dll_fufugubara_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: no set.dat param (vt+0x10 default stub), DLL spawn drop on (event 4 mask `0x24012`, vt+0x14 `0x88e91830` = the shared walker drop), Init (dir from the facing vector, body rect from frame 0's box -> host terrain lists)
- [x] 3. State machine: 0 walk / 1 shoot / 2 death read from the DLL and built
- [x] 4. Draw: pivot (0, 0) = feet, anim 0 looped, anim 1 looped (`+0x2b` = 1), mirrored when facing right (art faces left); 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000, palette 0
- [x] 5. Boxes: one OPD box per frame (9 x 29..30) = hurt + contact, flags default `0x40000009`; no DLL hit region; 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: the shot record (`0x88e91e20`: {pos (x, y - 8), velocity (0, 0), type 0, id 0x50, facing flag dir < 0, power `vt+0x260`, flags `0x40000042`, life 5 s}) builds `DllShotFumaFugubara` (shot DLL `dllshotSoulFumaFugubara`, read 2026-11-08, see "Shots"); the second record of `vt+0x4` (`0x88e91d70`, power 5.0, life -1) is the preload entry (host ctor `0x82250b78`), not a shot. Rule 9 answered below: NOT breakable.
- [x] 7. Effects: death = effect record {fumacom anim 5, layer 5, life mode 1, scale 1} at (x, y - 8), a stage effect that frees itself (tested); the shot's burst is its own part swap (anim 0), no effect record
- [x] 8. Hit and death: `+0x84` -> DLL `vt+0x7c` (flag `+0x44cf`, never read) and `+0x88` -> `vt+0x80` (flag `+0x44d0` -> state 2) CONFIRMED; 2026-11-08: the host never removes a set.dat DLL enemy (the request `+0x231` is the zone respawn reset `0x82257160`, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): after the death state the hidden object only idles, so `removed` (hidden, no boxes, no update) is the same on screen
- [x] 9. Sounds: none (the DLL pushes nothing into its sound lists)
- [x] 10. Docs: this file, FACTS.md; INFERRED / unread items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fufugubara_render.gd`: both facings, walk, stand to shoot, death explosion, nothing left after 5 s); effects-free test
- [x] 12. Tests pass (`dll_fufugubara_test.gd` 16 checks, `dll_shot_fuma_fugubara_test.gd` 18, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1 / `0x88e91b78` 0; Godot matches; nothing to change)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Behaviour (CONFIRMED from the DLL unless tagged; units px, seconds)
Speed 40 (Hard 64). Walker on the host base resolve (gravity on in Load).
- **Load `0x88e91578`**: wall probes (-8, -14) / (8, -14), floor probe (dir x 4, 6), event 4 mask `0x24012` (spawn drop until on the floor), gravity on.
- **Direction setter `0x88e91ce8`**: dir >= 0 -> +1, part flip 2 (mirrored); else -1, flip 0; the floor probe follows.
- **Think `0x88e91880`**: done -> nothing. Death flag -> state 2. The damaged-alive flag is cleared and ignored. Then the state function.
- **State 0 walk `0x88e91998`**: entry anim 0 looped, v.x = dir x speed, timer 0. Each update: the wall probe on the motion side hit or no ground at the floor probe -> turn (dir flips, v.x = dir x speed). Timer < 1 -> += dt and return. Then, in the player's room, the player ahead (dir x dx > 0), |dx| < 128 and -32 < dy < 80 -> state 1.
- **State 1 shoot (inline in `0x88e91880`)**: entry anim 1 looped, v.x = 0, timer 0, the shot record (`0x88e91e20`). Each update timer += dt; > 1.0 -> state 0 (the 1 s walk delay applies again).
- **State 2 death `0x88e91b78`**: v = 0, part hidden, gravity and the three probes off, effect record at (x, y - 8), done.

## Routines (checklist step 1)
DLL object 0x44d8 bytes (approx.); vtable `0x88e81d88` (own overrides read with `tools/dll_vt.mjs _scratch/dllpe2/DLL_FuFugubara.pe 88e80000 88e81d88`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)`, name "DLL_FuFugubara" | `0x88e913f0` | `STATIC_CLASSES` | FAITHFUL |
| +0x8 | Load: probes, gravity, event mask | `0x88e91578` | `_load_state` | FAITHFUL |
| +0xc | Init: dir, body rect | `0x88e91668` | `_init_state` | FAITHFUL (depth / layer / palette from the part record, 2026-11-08) |
| +0x14 | spawn drop (leaf) | `0x88e91830` | `EnemyDllBase._spawn_drop` | FAITHFUL (shared walker drop) |
| +0x1c | Think + states 0 / 1 / 2 | `0x88e91880` / `0x88e91998` / inline / `0x88e91b78` | `_run`, `_walk`, `_shoot`, `_dying` | FAITHFUL |
| helpers | direction setter, shot record | `0x88e91ce8`, `0x88e91e20` | `_set_dir`, `_push_shot` | direction FAITHFUL; shot record counted only |
| +0x4 | second shot record builder | `0x88e91d70` | - | NOT BUILT (caller unread) |
| +0x7c / +0x80 | damaged-alive / death flags | `0x88e91d50` / `0x88e91d60` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| host | wrapper class `0x821e1960`, effect spawner `0x82259bf0`, shot list walk in the wrapper Update `0x82252a68` -> shot DLL `dllshotSoulFumaFugubara` (0, 0x50) (DLC_ENEMIES.md "Shot DLL registry") | exe | `EnemyDllBase`, `spawn_effect`, `DllShotFumaFugubara` | effect read in outline; shot object BUILT from the shot DLL |

## Shots (read 2026-11-08, Opus-traced shot DLL; CONFIRMED unless tagged)
- **Shot (0, 0x50) `dllshotSoulFumaFugubara`** (base `0x84f00000`, decompile `re/dllshotSoulFumaFugubara_decompiled.c`; Godot `DllShotFumaFugubara`, header = the full description, test `dll_shot_fuma_fugubara_test.gd`). A small ball of the shared `dll_fumacom` sheet (anim 2 "siromaru" = `vt+0x2cc(2, 1, 0)`, the shot DLL loads no other OPD; the enemy's own frame 4 "tama" is not used by it): spawns at (x, y - 8) with v = 0, dir from the facing flag, **falls at 640 px/s^2 until the ground probe (x, y + 4) hits, sits 4 px above the surface, then crawls at 80 px/s** along the floor (ground probe 12 px, follows slopes, falls off ledges); a wall probe 2 px ahead, the 3 s life, or player contact bursts it (v 0, hit box off = `vt+0x19c(0)`, part hidden one update later, removed one more). Host life 5 s.
- **Rule 9 (breakable?): NO.** Spec flags `0x40000042` and descriptor flags `0x42` have bit 3 clear; vtable slots +0x40 / +0x44 / +0x48 (player contact / attack) all run one burst handler `0x84f11f60`, so contact consumes it but there is no hurt box or HP. Evidence: the DLL's flag word never ORs 8 (the Fuma souls that are breakable do it in Init). INFERRED: the host calls slot +0x48 only for flag bit 3.
- INFERRED: the ground probe result (solid at the probe point, surface = top of the solid column above it), byte +0x204 = 0 (life 3 s), hit box = box 0 of the shown frame and off from the burst on, the damage = the enemy's ATK (`vt+0x260`). No sounds in the DLL.

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Draw depth / palette row; host box registration; removal of the dead hidden walker (INFERRED removed).

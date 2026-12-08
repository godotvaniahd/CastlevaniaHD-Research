# DLL_FCzombi (Origins zombie, zone-spawned)
Built 2026-11-06 on `EnemyDllBase` (walker), source `DLL_FCzombi.dll` (decompile `re/dllFCzombi_decompiled.c`): Load `0x88411570`, Init `0x88411678`, drop `0x884119b0`, Update `0x88411a00`, states `0x88411b68 / c80 / db0`, Reset `0x88411ff8`. Behaviour and values: wait hidden until the player is in the same room within 128 x 64; 1 s rise (y scale 0..1, blinking, flags 0x40000008, then 0x40000009); walk 60 px/s (Hard 90), turns at walls (wall probes (-8,-14) / (8,-14)), when out of its room (1 s cooldown) or past the zone rect; falls (state 3); death = FCcommon flame at (0, -16). HP / ATK / DEF from EnemyParam04. Host protocol: [DLC_ENEMIES.md](../DLC_ENEMIES.md). Tests `godot/tests/enemies/dll_fczombi_test.gd` (all pass), render `godot/tests/tools/dll_fczombi_render.gd` looked at.

## Enemy checklist (reformatted 2026-11-09 from the one-line list; steps 5, 7, 9, 10 closed)
- [x] 1. Routines table (below, every row has a status)
- [x] 2. Spawn: Init `0x88411678` (flip from the facing, part 0 hidden until the rise, random part 1 flip, body rect = frame 0 box 0 -> `+0x2b0` list registration), zone placement (generic zone class, `has_zone` / `zone_rect` from the wrapper), base first-frame drop + the DLL spawn drop (`0x884119b0`, +8 px per call), gravity on (Load)
- [x] 3. State machine: 0 wait hidden (same room, within 128 x 64), 1 rise (1 s), 2 walk (60 px/s, Hard 90; wall turns, room / zone-rect turns with a 1 s cooldown), 3 fall, 4 death flame; Reset `0x88411ff8` (zone respawn)
- [x] 4. Draw: part 0 anim 0, flip 2 = mirrored when dir >= 0, y scale 0 -> 1 during the rise (part record `+0x3c`) with blinking; layer 3 / depth 10000 / palette 0 applied (read 2026-11-08, `part_layer` / `part_depth`); **scale pivot read 2026-11-15**: the wrapper draw `0x82253d50` calls the host part draw (part vtable `0x821e1408` slot +0xc = `0x8225c688`), which draws the anim with `0x823d31c8(sprite, anim, int(part point + draw offset +0x18 / +0x1c), flip, ...)`; the sprite matrix `0x823d69e0` -> `0x823d6bc8(draw point, scale +0x28 / +0x2c, angle +0x38)` scales and turns about that draw point, and part 0 has no draw offset, so the rise scales about the object point (the feet pivot) as built (`EnemyDllBase._place_sprite`)
- [x] 5. Boxes (read 2026-11-09): Load sets the custom body region (`+0x4418` = 1: record part 0 of the DLL part list `+0x108`), so the host registers box 0 of part 0's CURRENT frame through `0x82256b88` -> `0x8225d078` -> `0x823d3700`: scaled about the part point by the part y scale (0 -> 1 during the rise: **the box grows with the rise**, was INFERRED not scaled), none while the part is hidden (the blink), flags = host `+0xf3fc` (the DLL's `vt+0x220` words: `0x40000008` during the rise = contact only, then `0x40000009`); Godot `boxes()` + test
- [x] 6. Shots: none
- [x] 7. Effects: the DLL pushes no effect record (its own code has no effect helper); the death flame is part 1 (FCcommon anim 3 "fire small", frames 6, 7, 4, 5, once, offset (0, -16), flip rand < 500 / 1000 at Init), a child node freed with the zombie (test: `fx` freed on reset)
- [x] 8. Hit and death: `vt+0x7c` / `vt+0x80` -> death state 4 (part 0 hidden, flame shown, gravity and wall probes off), Reset on the zone respawn
- [x] 9. Sounds: none: the DLL's own code (Load / Init / Update / states / direction / death / Reset) contains no sound call and pushes no sound record (grep + function list of `_scratch/dllann/FCzombi.c`); the generic enemy hit / death sounds are the engine base's
- [x] 10. Docs: this file, FACTS.md, DLC_ENEMIES.md; the INFERRED draw pivot has a line in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fczombi_render.gd`)
- [x] 12. Tests pass (`dll_fczombi_test.gd`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1 / Update death 0 / reset vt+0x144 1; Godot matches; nothing to change)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Routines (checklist step 1)
| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create`, class name "DLL_FCzombi" | `0x88410000` / ctor `0x88412b28` | `StageObjects.CLASSES` | FAITHFUL |
| +0x8 | Load: gravity, wall probes (-8, -14) / (8, -14), event mask `0x24012`, `+0x4418` = 1 | `0x88411570` | `_load_state` | FAITHFUL |
| +0xc | Init | `0x88411678` | `_init_state` | FAITHFUL |
| +0x14 | event 4: spawn drop | `0x884119b0` | base `_spawn_drop` | FAITHFUL |
| +0x1c | Update | `0x88411a00` | `_run` | FAITHFUL |
| states | 0 / 1 / 2 | `0x88411b68` / `0x88411c80` / `0x88411db0` | `_wait`, `_rise`, `_walk` | FAITHFUL |
| direction | flip + floor probe (dir x 4, 6) | `0x88411f78` | `_set_dir` | FAITHFUL |
| +0x80 | death request | `0x88411fe8` | base | FAITHFUL |
| +0x144 | Reset (zone respawn) | `0x88411ff8` | `_reset` | FAITHFUL |
| +0x148 | zone rect | `0x88410390` | `has_zone` / `zone_rect` | FAITHFUL |
| host | wrapper `0x821e1960`, probes, zone class `0x821e15b0` | exe | `EnemyDllBase` | read ([DLC_ENEMIES.md](../DLC_ENEMIES.md)) |

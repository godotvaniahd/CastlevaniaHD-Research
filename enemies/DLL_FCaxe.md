# DLL_FCaxe (Extra Stage "Origins" axe armor) (`DLL_FCaxe`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FCaxe.dll` (base `0x88080000`, PE `_scratch/dllpe/DLL_FCaxe.pe`, decompile `re/dllFCaxe_decompiled.c`, annotated `_scratch/dllann/FCaxe.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)) and its shot DLL `dllshotFCaxe` (base `0x83980000`, decompile `re/dllshotFCaxe_decompiled.c`, annotated `_scratch/dllshot/shotFCaxe.c`). Stats row `DLL_FCaxe` in `EnemyParam04.dat` (HP / ATK / DEF via `StageObjects._dlc_stats`). In-game name: unknown. Placed by 00_10 (N and H) as 9 `enemies[]` entries. **Sprites: the DLL names `data/enemy/DLL_FCarmor/p_FCarmor.opd`** (CONFIRMED from the DLL strings; this settles the "set inferred" note of the picture table): `enemies_dlc/02/dll_fcarmor/fcarmor` (anims 0 `walk`, 1 `axe walk` (the only one this class shows), 2 = the thrown axe, 3 `yari` = the lance armor), FCcommon anim 3 for the death flame, anim 2 for the axe's pop. Godot: `godot/enemies/dll_fcaxe/enemy_dll_fcaxe.gd` (`EnemyDllFcAxe`), shot `godot/enemies/dll_common/dll_shot_axe.gd` (`DllShotAxe`), test `tests/enemies/dll_fcaxe_test.gd`, render `tests/tools/dll_fcaxe_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param unused; Load / Init read (gravity on, probes, event 4 mask `0x24012` = the spawn drop, body rect from frame 0 box 0 of anim 1, dir from the facing vector); spawn drop +8 px per call; placed on 00_10 (`STATIC_CLASSES` + `DLC_SPRITES`, probe: 9 placed, not skipped); no sounds
- [x] 3. State machine: states 0..2 read and built (wait, patrol + throw, death); every constant from the listing
- [x] 4. Draw: anim 1 looped the whole time, flip 2 when facing right (dir toward the player each update), part 1 flame offset (0, -16), random flame flip; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000
- [x] 5. Boxes: hit flags never set by the DLL (wrapper default `0x40000009`), OPD frame boxes (anim 1 frame 3: -7 -28 15 28)
- [x] 6. Shots: the axe = `dllshotFCaxe` built as `DllShotAxe` (boomerang; **breakable: yes**, spec flags `0x4000002a` bit 3, a player attack reaches `vt+0x48` = the pop); the host's owner point `+0x48 / +0x4c` = the owner's position, refreshed every frame (CONFIRMED 2026-11-13); **hit slots read 2026-11-15** (DLC_ENEMIES.md "Shot hit slots"): `vt+0x38` tile, `vt+0x40` flag-0x10 region, `vt+0x48` player attack = `0x83992090` (pop); `vt+0x44` player contact = `blr`: the axe pops on walls / floors and player attacks and passes through the player it hurts (Godot fixed: it popped on contact and ignored tiles)
- [x] 7. Effects: death = FCcommon anim 3 on part 1 (child node, freed with the owner, tested); the axe's pop = FCcommon anim 2 (child of the shot, freed with it, tested)
- [x] 8. Hit and death: `vt+0x7c` -> `+0x44d7` (any state but 1 -> state 1, lost timer 0), `vt+0x80` -> `+0x44d8` -> state 2; removed at the part 1 anim end (`+0x44d5`); death sets the owner flag `+0x44e8` that the axe reads
- [x] 9. Sounds: none (no call of the class, nor of the shot DLL's Init / Update / hit slots, uses a sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcaxe_render.gd`: patrol, thrown axes out / back, death flame; nothing left after the axes' 10 s life) + effects-free tests
- [x] 12. Tests pass (`dll_fcaxe_test.gd`; `dll_*_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1 / `0x88092018` 0; Godot matches; nothing to change)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Behaviour (CONFIRMED from the DLL unless tagged; px, seconds)
Fields: `+0x44c0` state, `+0x44c4` sub-state in state 1 (0 pause, 1 walk right, 2 walk left), `+0x44c8` timer, `+0x44cc` dir (facing, toward the player), `+0x44d0` walk direction, `+0x44d4` entered, `+0x44d5` done, `+0x44d7` damaged, `+0x44d8` death, `+0x44dc` queued walk direction, `+0x44e0` throw timer, `+0x44e4` lost timer, `+0x44e8` owner flag byte.
- **Load `0x88091638`**: part 0 anim 1 looped, part 1 FCcommon anim 3 once, gravity on, probes floor `(walk dir x 4, 15)`, left wall `(-8, -14)`, right wall `(8, -14)` (no ceiling probe), event 4 mask `0x24012`, event 0 mask 0.
- **Init `0x88091758`**: dir from the facing vector (x >= 0 -> +1, flip 2; else -1, flip 0), walk dir = dir; part 1 hidden at `(0, -16)`, layer 5, random flip; body rect = frame box 0 `(int x0, int y0 + 1, int x1, int y1 + 1)`.
- **Update `0x88091a10`**: done -> nothing. Death flag -> state 2. Else damaged: any state but 1 -> state 1 and the lost timer = 0 (flag cleared). At its end the floor probe offset `(walk dir x 4, 15)` is re-set (also in the death state, harmless).
- **State 0 wait** (inline): vx 0; same room as the target with `|dx| < 256` and `|dy| < 256` -> state 1.
- **State 1 `0x88091b80`**: entry: vx 0, sub 0, timer = rand(0, 0.2), throw timer = rand(0, 5.0) (Hard 2.5), lost timer 0. Each update timer += dt. Sub 0 (pause): vx 0; after 0.2 s pick the walk direction (kept from a block, else dx = target - self: `dx > 96` or `-96 < dx < 0` -> right, else left, i.e. it approaches beyond 96 px and retreats within), set walk dir and sub 1 (right) / 2 (left), timer 0. Sub 1 / 2 (walk): vx = +40 / -40; a wall probe ahead or no floor ahead (probe result 0) -> vx 0 and the queued direction = the other way; after 0.2 s back to sub 0. Then facing = toward the player (dir +1 when `tp.x - x >= 0`, flip 2). **Lost timer**: target in the room with `|dx|`, `|dy|` < 256 -> 0, else += dt and > 5 s -> vx 0, state 0, sub 0 (the update goes on). **Throw timer** += dt, > 5 s (Hard 2.5 s) -> 0 and one axe: spec at `(x, y - 23)` (rand(0, 100) < 50) else `(x, y - 5)`, velocity 0, facing flag = dir < 0, power = `vt+0x260` (ATK), hit flags `0x4000002a`, pointer to `+0x44e8`, depth = part 0 depth, life 5; type 0 id 0x3d. The preload hook `0x88091580` pushes the same record with effect byte 1 only to preload the shot.
- **State 2 death `0x88092018`**: v = 0, timer 0, part 0 hidden, part 1 shown, gravity and the three probe slots off, owner flag `+0x44e8` = 1; done at the part 1 anim end.
- Reset (`vt+0x144`) is the base no-op: the room / zone reset re-runs Load + Init (Godot `_reset`).

## Shots (rule 9): the thrown axe `DllShotAxe` (dllshotFCaxe)
Registry key (type 0, id 0x3d) = descriptor `0x839919c0` (not type 8 like the bone / fireball). Sprites: the owner's OPD (FCarmor anim 2, frame 5, box `(-5, -6, 9, 9)`, mirrored with the facing flag: flip 2 when it flies left), part 1 FCcommon anim 2 (pop, random flip). Init `0x83991ad0`: dir = +1 when the spec facing flag is 0; the branch for player-owned axes (host `vt+0x57c`, rank byte `+0x204` > 3: 1 or 2 more axes; state 6 = gravity arc, vy -330 table) is not used by an enemy owner. Update `0x83991e38`: life += dt; > 10 s and state < 3 -> state 3. State 0: v = (dir 80, 0) for 1.6 s; 1: vx -= dir x 533.33 dt for 0.3 s (80 -> -80); 2: v = (-dir 80, 0), caught (state 5, removed through `vt+0x158`) when `(x - owner.x) dir < 0` and `owner.y - 28 < y < owner.y` and the owner flag byte is clear (`vt+0x20` `0x83991e08` copies the pointer's byte into `+0x32a`; with the owner dead the axe is never caught and flies on to its 10 s end); 3: v 0, part 0 hidden, flame; 4: waits for the flame's end; 5: removed. Hit slots `vt+0x38` (tile) / `+0x40` (flag-0x10 region) / `+0x48` (player attack) (`0x83992090`; `vt+0x44` player contact = `blr`): once (`+0x329`), flag `+0x328` = 1 (state 3 at the next Update), velocity 0, hit box off (`vt+0x19c(0)`). **Breakable: yes** (flags bit 3 `0x4000002a`; Godot `hurt_rect` + `take_player_hit`). Owner point = the owner's position (`+0x48 / +0x4c`, written every frame by the shell `0x8248faf8` through DLL `vt+0x88`; CONFIRMED 2026-11-13); INFERRED: tile contact ignored (host response `0x82482ac0` unread). The same hit slots exist in the bone and fireball shots (`0x83a92110`, `0x83a12018`): there too a hit makes the shot **pop** (flame) instead of vanishing (the bone one only when `+0x32a` is set); Godot's bone / fireball still remove it on contact (roadmap line).

## Routines (checklist step 1)
DLL object 0x44ec bytes; vtable `0x88081db0` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FCaxe.pe 88080000 88081db0`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x880913e8` (ctor `0x88092b00`, "DLL_FCaxe") | `STATIC_CLASSES` | FAITHFUL |
| +0x4 | preload spec (0, 0x3d) | `0x88091580` | - | n/a |
| +0x8 | Load | `0x88091638` | `_load_state` | FAITHFUL |
| +0xc | Init | `0x88091758` | `_init_state` | FAITHFUL (depth / palette not replicated) |
| +0x14 | pre-update (event 4) | spawn drop | `_spawn_drop` (base) | FAITHFUL |
| +0x1c | Update | `0x88091a10` | `_think` (base) + `_run` | FAITHFUL |
| states 0..2 | wait / patrol + throw / death | inline / `0x88091b80` / `0x88092018` | `_wait`, `_patrol`, `_dying` | FAITHFUL |
| shot | Init / Update / owner check / hit | `0x83991ad0` / `0x83991e38` / `0x83991e08` / `0x83992090` | `DllShotAxe` | FAITHFUL (tiles INFERRED) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Palette row / draw depth (shared wrapper read).
2. (Owner point closed 2026-11-13: the owner's position, every frame.) Which events the three hit slots belong to; tile response (host `0x82482ac0`, `0x82490cf0`).

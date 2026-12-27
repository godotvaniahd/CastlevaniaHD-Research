# DLL_FClance (Extra Stage "Origins" lance armor) (`DLL_FClance`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FClance.dll` (base `0x88200000`, PE `_scratch/dllpe/DLL_FClance.pe`, decompile `re/dllFClance_decompiled.c`, annotated `_scratch/dllann/FClance.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FClance` in `EnemyParam04.dat` (HP / ATK / DEF via `StageObjects._dlc_stats`). In-game name: unknown. Placed by 00_10 (N and H) as 6 `enemies[]` entries. **Sprites: the DLL names `data/enemy/DLL_FCarmor/p_FCarmor.opd`** (CONFIRMED from the DLL strings; the "not baked" note of the picture table is settled, the set is baked as `dll_fcarmor`, shared with [DLL_FCaxe](DLL_FCaxe.md)): `enemies_dlc/02/dll_fcarmor/fcarmor`, anim 0 `walk` (the armor with its lance in the picture; anim 3 `yari` is not used by this class), FCcommon anim 3 for the death flame. Godot: `godot/enemies/dll_fclance/enemy_dll_fclance.gd` (`EnemyDllFcLance`), test `tests/enemies/dll_fclance_test.gd`, render `tests/tools/dll_fclance_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param unused; Load / Init read (gravity on, probes, event 4 mask `0x24012` = the spawn drop, body rect from frame 0 box 0, dir from the facing vector); spawn drop +8 px per call; placed on 00_10 (`STATIC_CLASSES` + `DLC_SPRITES`, probe: 6 placed, not skipped); no sounds
- [x] 3. State machine: states 0..2 read and built (patrol, chase, death); every constant from the listing
- [x] 4. Draw: anim 0 looped the whole time, flip 2 when dir >= 0 (the art faces left), part 1 flame offset (0, -16), random flame flip; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000
- [x] 5. Boxes: hit flags never set by the DLL (wrapper default `0x40000009`), OPD frame boxes (frame 0: -6 -28 11 28); the lance is part of the body box (no separate attack box in the class)
- [x] 6. Shots: none; child objects: none
- [x] 7. Effects: death = FCcommon anim 3 on part 1 (child node, freed with the owner, tested)
- [x] 8. Hit and death: `vt+0x7c` -> `+0x44cf` (any state but 1 -> state 1, lost timer 0), `vt+0x80` -> `+0x44d0` -> state 2; removed at the part 1 anim end (`+0x44cd`)
- [x] 9. Sounds: none (no function of the class calls a sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fclance_render.gd`: both facings, patrol, chase, death flame; nothing left after 5 s) + effects-free test
- [x] 12. Tests pass (`dll_fclance_test.gd`; `dll_*_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1 / Update death 0; Godot matches; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Spawn quirk (INFERRED consequence of the confirmed frame order): shipped the floor probe reads "no floor" on the first update, so the lance turns against its set.dat facing; to check in play on 00_10 (roadmap line)
  - [x] b. Shipped behaviour cross-checked against the PS3 class `DLL_FClance` (2026-12-11, vtable map + symbol index, Xenon decompile as the judge): **agrees, no fix.** Overrides: Initialize / PostInitLoading = Init `0x882116a0` / Load `0x88211580`, **PreUpdate (124 B, not a stub) = the spawn drop vt+0x14** (event 4 mask `0x24012`, as shipped; the other ghost / fishman / meduhead / medusa classes have 4-B stubs and no drop, matching their docs), UpdateParallel = Update `0x88211930`, OnDamage / OnDead (flag setters) = vt+0x7c / vt+0x80 (`+0x44cf` / `+0x44d0`), **no OnRebirth (Reset = base no-op, as built)**, no SetCreateShotParamList (no shots). States 3 for 3 (PS3 stateWalk / stateNear / stateDead = patrol `0x88211a58` / chase `0x88211c70` / death); helpers isTouchCliff / isTouchWall / isFloorEnd = the three probes, switchFlip / changeFlipToTarget = turn helper `0x88211e78`, isTargetNear = the alert box. **Rule 9**: no shots, no child objects; nothing to break
  - [x] c. More the demo can give for this file: **names only** (stateNear = chase, isTargetNear = the alert box); no values, no shader or compiled data
  - [x] d. Open, none settled: the spawn quirk (first-update floor probe reads "no floor") depends on the host's frame order (probe resolve vs the spawn drop), which is wrapper code in the exe, not in the class; the PS3 names cannot decide it, so it stays a play check on 00_10 (roadmap line)

## Behaviour (CONFIRMED from the DLL unless tagged; px, seconds)
Fields: `+0x44c0` state, `+0x44c4` timer, `+0x44c8` dir (walk direction and facing), `+0x44cc` entered, `+0x44cd` done, `+0x44cf` damaged, `+0x44d0` death, `+0x44d4` next patrol turn time, `+0x44d8` lost timer.
- **Load `0x88211580`**: part 0 anim 0 looped, part 1 FCcommon anim 3 once, gravity on, probes floor `(dir x 4, 12)`, left wall `(-8, -14)`, right wall `(8, -14)` (no ceiling probe), event 4 mask `0x24012`, event 0 mask 0.
- **Init `0x882116a0`**: dir from the facing vector (x >= 0 -> +1, flip 2; else -1, flip 0) through the turn helper `0x88211e78` (dir, flip, floor probe `(dir x 4, 12)`); part 1 hidden at `(0, -16)`, layer 5, random flip; body rect = frame box 0 `(int x0, int y0 + 1, int x1, int y1 + 1)`.
- **Update `0x88211930`**: done -> nothing. Death flag -> state 2. Else damaged: any state but 1 -> state 1 and the lost timer = 0 (flag cleared).
- **Speed** 30 px/s (Hard 60) in both states, `vx = dir x speed`.
- **State 0 patrol `0x88211a58`**: entry: vx, timer 0, next turn time = rand(3, 5). A wall probe ahead (right when dir >= 0) or no floor ahead (floor probe result 0) turns it round at once; otherwise the timer runs and at the turn time it turns round (timer 0, new rand(3, 5)). Then: the target in the room with `|dx| < 128` and `-48 < target.y - y < 0` (target point = body middle, i.e. at the lance's height, up to 48 px above the feet) -> state 1.
- **State 1 chase `0x88211c70`**: entry: vx, timer = 1.0, lost 0. Blocked (wall / ledge ahead) -> timer 0 and turn round; else the timer runs and every 1.0 s it turns toward the player (`tp.x - x >= 0` -> right). Alert box as in state 0: true -> lost 0; false -> lost += dt and > 5 s -> state 0. The class never attacks: the lance is only the body.
- **State 2 death `0x88211930` tail**: v = 0, timer 0, part 0 hidden, part 1 shown, gravity and the three probe slots off; done at the part 1 anim end.
- Reset (`vt+0x144`) is the base no-op: the room / zone reset re-runs Load + Init (Godot `_reset`).
- **Spawn quirk (INFERRED consequence of the confirmed frame order)**: the spawn drop's last call moves it 8 px into the floor before the first Think, so on the first update the floor probe at `(dir x 4, 12)` reads "no floor" and the patrol turns it round: a lance placed on the floor starts walking **against** its set.dat facing. To be seen in play on 00_10 (roadmap line).

## Shots (rule 9)
None: no shot, no child object.

## Routines (checklist step 1)
DLL object 0x44dc bytes (alloc `0x882113f8`); vtable `0x88201d90` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FClance.pe 88200000 88201d90`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x882113f8` (ctor `0x88212aa8`, "DLL_FClance") | `STATIC_CLASSES` | FAITHFUL |
| +0x8 | Load | `0x88211580` | `_load_state` | FAITHFUL |
| +0xc | Init | `0x882116a0` | `_init_state` | FAITHFUL (layer 3, depth 10000, default palette) |
| +0x14 | pre-update (event 4) | spawn drop | `_spawn_drop` (base) | FAITHFUL |
| +0x1c | Update | `0x88211930` | `_think` (base) + `_run` | FAITHFUL |
| states 0..2 | patrol / chase / death | `0x88211a58` / `0x88211c70` / tail of the Update | `_patrol`, `_chase`, `_dying` | FAITHFUL |
| helper | turn / set dir | `0x88211e78` | `_turn` | FAITHFUL |
| +0x7c / +0x80 | damaged / death flags | stubs (`+0x44cf` / `+0x44d0`) | `_on_hit_alive`, `_on_death` | FAITHFUL |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Spawn quirk above: confirm in play that placed lances start against their set.dat facing.

Read against the original side by side 2026-12-27 (M8/06): all states `0x88211930..0x88211c70` in the raw code: same as ours.

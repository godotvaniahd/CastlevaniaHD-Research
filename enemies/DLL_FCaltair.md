# DLL_FCaltair (Extra Stage "Origins" eagle that carries a DLL_FCnomi rider) (`DLL_FCaltair`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `Origins/dll/enemy/DLL_FCaltair.dll` (base `0x88980000`, PE `_scratch/dllpe/DLL_FCaltair.pe`, decompile `re/dllFCaltair_decompiled.c`, annotated `_scratch/dllann/FCaltair.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FCaltair` in `EnemyParam04.dat` (via `StageObjects._dlc_stats`): **HP 10, ATK 20, DEF 0** (CONFIRMED data). In-game name: unknown. Placed by 00_10 (N and H) as 14 `enemies[]` entries, each at the point of a DLL_FCnomi rider (param 1; [DLL_FCnomi](DLL_FCnomi.md)). Sprites: the **DLL_FCnomi OPD** (`enemies_dlc/02/dll_fcnomi/fcnomi`) anim 3 `washi` (frames 2, 3 of 32 x 32 at 14 ticks each, body box (-12, -8, 20, 20)); FCcommon anim 3 for the death flame. Godot: `godot/enemies/dll_fcaltair/enemy_dll_fcaltair.gd` (`EnemyDllFcAltair`), test `tests/enemies/dll_fcaltair_test.gd`, render `tests/tools/dll_fcaltair_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param none (vt+0x10 = the base no-op `0x889917a0`; `+0x222` = 0 is the palette variant); Load / Init read (**no gravity, no probes, event masks 0 = no spawn drop and no pre-update**; part 0 anim 3, part 1 FCcommon anim 3 hidden, dir from the facing vector); placed on 00_10 (`STATIC_CLASSES` + `DLC_SPRITES`, probe: 14 counted with the nomi sprite, not skipped); no sounds
- [x] 3. State machine: states 0 (init pass), 1 (patrol, sub-states fly / hover), 2 (blink-out, unreachable from the DLL), 3 (death) read and built; every constant from the listing
- [x] 4. Draw: anim 3 looped, record flip 2 (mirrored) when dir > 0 (the art faces left, tested in the render: head left when unflipped), part 1 flame at offset (0, 0) with a random flip, layers 5; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000 (in front of the players)
- [x] 5. Boxes: OPD frame box of anim 3 (one box = hurt + contact), hit flags `0x40000089` (Load calls `vt+0x220` twice, `0x40000009` then `0x40000089`: the last store wins, as DLL_FCcrow); bit 0 = hurt box, bit 7 (0x80) = an element bit of the contact attack (COMBAT.md flags -> elements), handed to the player through `contact_flags()`; state 2 would set `0x40000008` (contact only)
- [x] 6. Shots: none fired; child objects: none (the rider is a separate DLL_FCnomi enemy that reads the eagle's position through the host link). **Rule 9: nothing to break.**
- [x] 7. Effects: death = FCcommon anim 3 on part 1 (child node, freed with the owner, tested)
- [x] 8. Hit and death: `vt+0x7c` (`0x88991c28`) sets `+0x44d6` (only matters in state 0: -> state 1), `vt+0x80` (`0x88991c38`) sets `+0x44d7` -> state 3; removed at the part 1 anim end (`+0x44d5`). The eagle keeps flying when hit; when it dies its rider finds no eagle and drops (FCnomi state 4 failure path)
- [x] 9. Sounds: none (no function of the class calls a sound callback)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; open items in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcaltair_render.gd`: one eagle facing each side, patrol, death flames; nothing left after 5 s) + effects-free test
- [x] 12. Tests pass (`dll_fcaltair_test.gd`; `dll_fcnomi_test`, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity 0 only (no effect); Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees** (2026-12-11, shipped Xenon decompile `re/dllFCaltair_decompiled.c` is the source of truth; PS3 names only a guide). PS3 `DLL_FCaltair` overrides (Initialize / PostInitLoading / PreUpdate / UpdateParallel / Terminate / OnDamage / OnDead / GetOpdPath / ReleaseEnemy + dtors) line up with our Load / Init / Update / damaged / death hooks by slot; no shot / child / effect classes on either side. Xenon facts read: (1) **state 2 is unreachable**: in Update `0x889917a8` the only writes to the state word (`+0x44c0`) are 0 -> 1 (damaged while state 0, lines 241-243), state 3 (death flag, line 250), and the state-0 init pass -> 1 (line 270); the dispatch (lines 274-281) calls `0x88991ac0` for state 2 but nothing in the file stores 2, so PS3 `stateDisappear` = our `_leave`, kept as read, correct. (2) State 0 / 1 match: state 0 = one pass (v = 0, home room = own room via `vt+0xa4`, then state 1 in the same update, lines 261-272) and state 1 `0x889918c0` = hover / fly sub-states with the Normal 1.0 s / 0.5 s timers, Hard (`vt+0x40`) never leaves fly, room-turn timer (lines 364-383, flip 0 / 2), vx = dir x 130 (line 384); PS3 stateMove / stateWait = fly / hover. (3) **No terrain probe or chase**: `0x889917a8`, `0x889918c0`, `0x88991ac0`, `0x88991b80` contain no wall probe, no target-distance test and no flip-to-target; the room-turn compares only home room `+0x21f` vs own room `+0x221`. PS3 `isTargetNear` / `isTouchWall` / `setCheckWall` / `changeFlipToTarget` have no Xenon counterpart (dead or dev-only helpers), so "no terrain probes, no chase" is correct. No fix needed.
  - [x] c. More from the demo: PS3 names for our fields / states (STEP_ID enum Move / Wait / Disappear / Dead; helpers `switchFlip`, `changeFlipToTarget`, `isOutRoom`, `isTargetNear`, `isTouchWall`, `setCheckWall`, `setHitEnable`, `setAttackEnable`, `initHit`). **CONFIRMED** by the PS3 ELF and Xenon DLL checks below. The eagle uses FCnomi sprites. Its initializer sets up the two parts and leaves the link to the rider. No fix needed.
  - [x] d. INFERRED items the demo can't settle: none - no open INFERRED items (sub-step a: none; the one open item, palette row / draw depth, is a shared wrapper read, not a demo question).

## OPD selection and rider link (M8/05 A4, CONFIRMED)

- `GetOpdPath(int)` at Xenon `vt+0x170` = `0x889914b8` (PE vtable `0x88981d60`, routine absent from the C dump). The unsigned comparison with 1 returns `data/enemy/DLL_FCnomi/p_FCnomi.opd` for index 0 (`0x88981d00`), `data/enemy/DLL_FCcommon/p_FCcommon.opd` for 1 (`0x88981d24`) and null otherwise. PS3 `dllfcaltair.ppu.sprx` slot 93 at `0xd2c` returns the same strings at `0x524f0` and `0x52518`. This confirms the list order used by Load and the shared sprite behind Godot's `_anim(3, 1.0)`.
- PS3 `PostInitLoading()` (slot 4, `0x490`) matches Xenon `vt+0xc` (`0x88991660`) by the palette copy to part 0, depth calculation, hidden part 1, random flip and layer 5 on both parts. Neither routine looks up a rider. FCnomi's state 4 pre-think helper `0x888925a0` calls host `+0x4474` with `DLL_FCaltair` (`0x88881dd4`), the rider point minus 26 on Y (`0x88881cf8`) and output handle `+0x44e8`. Godot's `enemy_dll_fcnomi.gd` makes the same `find_enemy` call.

## Behaviour (CONFIRMED from the DLL unless tagged; px, seconds)
Fields: `+0x44c0` state, `+0x44c4` previous state, `+0x44c8` sub-state, `+0x44cc` timer, `+0x44d0` dir, `+0x44d4` entered, `+0x44d5` done, `+0x44d6` damaged, `+0x44d7` death, `+0x44d8` blink toggle, `+0x44dc` room-turn timer, `+0x21f` home room.
- **Load `0x88991578`**: part 0 = `vt+0x388(3, loop, list 0)` (anim 3 of the enemy's own OPD = the FCnomi OPD), part 1 = `(3, once, list 1)` (FCcommon anim 3); `+0x222` = 0; hit flags `0x40000009` then `0x40000089`; event 4 / event 0 masks = 0; gravity never raised.
- **Init `0x88991660`**: facing vector x >= 0 -> dir +1, part 0 flip 2; else dir -1, flip 0. Part 0 palette `+0x5c` = `+0x222`, layer 5, depth from the host counter, scale 1; part 1 hidden at (0, 0), layer 5, flip 2 when rand(0, 1000) < 500.
- **Update `0x889917a8`**: done -> nothing. Death flag -> previous = state, state 3. Damaged and state 0 -> state 1. The damaged flag is cleared every update.
- **State 0** (inline): v = 0, home room `+0x21f` = own room (`vt+0xa4(+0x221)`), then state 1 in the same update.
- **State 1 `0x889918c0`** entry: Normal: rand(0, 10000) < 5000 -> sub 0 (fly) and timer = frand(0, 1.0); else sub 1 (hover) and timer = frand(0, 0.5) (host float rand `+0x43f8`); Hard: sub 0, timer 0. vy = 0. **Sub 1 (hover)**: vx = 0, timer += dt, > 0.5 -> sub 0, timer 0. **Sub 0 (fly)**: room-turn timer `+0x44dc` <= 0: when the home room differs from the room the eagle is in, timer = 1.0 and it turns (0 <= dir -> -1, flip 0; else +1, flip 2); > 0: timer -= dt. Then vx = dir x 130; Normal: timer += dt, > 1.0 -> sub 1, timer 0; **Hard never leaves sub 0** (it flies without stopping). The eagle never changes y (no terrain, no player chase): it flies back and forth along the row; only the room-turn keeps it near home.
- **State 2 `0x88991ac0`**: entry vx = dir x 130, vy = 0, timer 0, hit flags `0x40000008`; every update timer += dt; >= 0.3 -> done + part 0 hidden; else part 0 visibility toggles (`+0x44d8`). **Nothing in the DLL enters it** (the Update only sets 1 or 3): kept as read, tested by forcing the state.
- **State 3 `0x88991b80`**: v = 0, timer 0, part 0 hidden, part 1 shown, gravity off; done at the part 1 anim end.
- Reset (`vt+0x144`) = the base no-op: the host re-runs Load + Init (Godot `_reset`).
- Rider link: DLL_FCnomi (param 1) finds the eagle at (x, y - 26) by class name `DLL_FCaltair` through host `+0x4474` and reads its position (host `+0x58`) each frame ([DLC_ENEMIES.md](../DLC_ENEMIES.md) "Enemy link"): the rider hangs 26 px below the eagle point, which matches the sprites (eagle box y - 8 .. y + 12, rider box above its feet at y + 26).

## Routines (checklist step 1)
vtable `0x88981d60` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FCaltair.pe 88980000 88981d60`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x889913e8` (ctor, "DLL_FCaltair") | `STATIC_CLASSES` | FAITHFUL |
| +0x0 | destructor | `0x88991508` | free | FAITHFUL |
| +0x8 | Load | `0x88991578` | `setup` (`set_gravity(false)`) + `_init_state` | FAITHFUL |
| +0xc | PostInitLoading | `0x88991660` | `_init_state` | FAITHFUL (palette row / depth host-side, not replicated) |
| +0x10 / +0x14 / +0x18 | param / pre-update / pre-think | `0x889917a0` (no-op) | - | n/a |
| +0x1c | Update | `0x889917a8` | `_think` | FAITHFUL |
| state 1 | patrol | `0x889918c0` | `_patrol` | FAITHFUL |
| state 2 | blink-out (unreachable) | `0x88991ac0` | `_leave` | FAITHFUL (as read) |
| state 3 | death | `0x88991b80` | `EnemyDllBase._dying` | FAITHFUL |
| +0x7c / +0x80 | damaged / death flags | `0x88991c28` / `0x88991c38` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| +0x170 | GetOpdPath | `0x889914b8` | `DLC_SPRITES` + FCcommon | FAITHFUL |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Palette row (`+0x5c`) / draw depth (`+0x14`): shared wrapper read ("Wrapper reads", as every DLL enemy).

Read against the original side by side 2026-12-27 (M8/06): all states `0x889917a8..0x88991b80` in the raw code: same as ours.

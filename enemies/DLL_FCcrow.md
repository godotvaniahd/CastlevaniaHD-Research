# DLL_FCcrow (Extra Stage "Origins" crow) (`DLL_FCcrow`)

DLC enemy class built 2026-11-06 from `Origins/dll/enemy/DLL_FCcrow.dll` (base `0x88480000`, object 0x44e8 bytes, factory `0x884913e8`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md), shared Godot base `EnemyDllBase`). Stats row in `EnemyParam04.dat` (CONFIRMED data): bestiary picture 95, **HP 20, ATK 17, DEF 0, EXP 200**, no drops, element resist (-10, 0, -50, 0, 0, 0, 0, 0), ailment resist -100 x3. Placed by 00_10 (N and H). Sprites `enemies_dlc/02/dll_fccrow/fccrow` (anims 0 `wait`, 1 `fly` = frames 1..3 at 8 / 8 / 10 ticks). Godot: `godot/enemies/dll_fccrow/enemy_dll_fccrow.gd`, test `tests/enemies/dll_fccrow_test.gd`, render `tests/tools/dll_fccrow_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table
- [x] 2. Spawn: no set.dat param (variant 0), Init, hit flags `0x40000089`; 2026-11-08: no first-frame drop CONFIRMED (the base first update `0x82240cb0` drops after Init only when host `+0x11d` = DLL `+0x229` is set and feet probes are registered; Init's sync-out `0x822555b8(9)` copies it, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal")
- [x] 3. State machine: 5 states read; the RNG behind the host callbacks `+0x43f4` (int 0..100) / `+0x43f8` (float range) is the host's random source (the engine RNG is the equivalent, no game data); **the multi-player target list built 2026-11-09**: the wake (state 0, `0x884917c0`) locks the host target handle (`+0x44bc` -> `+0x44e4`) and raises the list request (`+0x4484`); the wake / near / face tests and the swoop read that player's record point and room through the helpers `0x88493ae0` (find) / `0x88493a48` (copy) / `0x88493b58` (point), falling back to the host target point `+0x9c` / room `+0x220` while the handle is -1 or missing; a handle that left the list is replaced by the host target (only while not hit); Godot `lock_id`, `_tp()`, test with two players
- [x] 4. Draw: pivot (0, 0), anims, flip; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000
- [x] 5. Boxes: OPD frame boxes (one box = body + contact), flags `0x40000089`; 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: none (the death flame is part 1, no damage)
- [x] 7. Effects: death flame (FCcommon anim 3, `EnemyDllBase`; tested to free itself)
- [x] 8. Hit and death: damaged-alive wakes a perched crow (state 1, previous state 0: no wait); death = state 4; rewards in the stage; the DLL never requests a reset and the host never removes a DLL enemy (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): the hidden crow only idles, = Godot `removed`
- [x] 9. Sounds: none in the DLL
- [x] 10. Docs: this file, FACTS.md; open items in ENEMY_ROUTINES.md
- [x] 11. Render looked at (perched both facings: beak toward the facing; swoop / charge / death flame)
- [x] 12. Tests pass (`dll_fccrow_test.gd` 18 checks, bat test after the base-class refactor)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity 0 only (no effect); Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. The event 4 mask and one-time vertical offset are traced below (2026-12-14).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees (2026-12-11): PS3 `DLL_FCcrow` overrides Initialize / PostInitLoading / PreUpdate / UpdateParallel / Terminate / OnDamage / OnDead / GetOpdPath / ReleaseEnemy (no SetCreateShotParamList, no SetInitParameter) = Xenon `vtable 0x88481da0` +0x8 Load, +0xc Init, +0x14 `0x88491790`, +0x1c Think `0x884917c0`, +0x28 (`0x88491780`), +0x7c / +0x80, +0x170, +0x4cc; +0x4 / +0x10 are the base default (no shots, no set.dat param), as in Godot. No shots (rule 9: none).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond method names: the logic is fully read from the Xenon DLL and the class has no shots, param or online hook.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none (no INFERRED items).

## Behaviour (CONFIRMED from the DLL; px, seconds)
- **Think `0x884917c0`**: death flag -> state 4; damaged flag while in state 0 -> state 1 with previous state 0. States: 0 perch, 1 hover, 2 swoop, 3 charge, 4 death.
- **State 0 `0x884917c0` inline**: vel 0; wakes (state 1) when the target is in the crow's room and `|dx| < 128`, `|dy| < 80` (`0x88491ee8`, constants `0x88481d14 / 0x88481d1c`).
- **State 1 hover `0x88491988`**: faces the target every update (dir = +1 when `target.x - x >= 0`, record flip 2 = mirrored); anim 1; vel 0; waits T = 1.5 s (Hard 0.8) (`0x88481ce4 / ce8`), but starts full (no wait) when it came from state 0. Then: target not near (same room, `|dx| < 80`, `|dy| < 48`, `0x88492000`) -> state 2; near -> `rand(0, 100) < 70` charge (state 3), else swoop.
- **State 2 swoop `0x88491ad8`**: aims at the target point minus `dir x rand(16, 48)` in x and plus `rand(-16, 32)` in y; vector clamped to +-64 per axis, x doubled; vx0 = 0, ax = dx / T^2 (doubled dx), vy0 = 2 dy / T, ay = -vy0 / T: a parabola over T (1.5 s, Hard 0.8) that ends at rest, then state 1.
- **State 3 charge `0x88491ce8`**: ax = dir x 120 (Hard 160) px/s^2 from rest for t = sqrt(2 D / 120) with D = rand(96, 144) (`0x88481d0c / d10`): it covers D px, then rest, state 1.
- **State 4 death `0x884917c0` inline**: as the bat (part 0 hidden, flame, done when the flame ends).

## Routines (checklist step 1)
Vtable `0x88481da0` (accessor thunks = shared DLL base, DLC_ENEMIES.md).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create` (name "DLL_FCcrow") | `0x884913e8`, ctor `0x88492260` | `STATIC_CLASSES` | FAITHFUL |
| +0x0 | destructor | `0x88491510` | free | FAITHFUL |
| +0x8 | Load: parts (0, 1, 0) + (3, 0, 1), flags `0x40000089`, `+0x44a0 = 0x4002` | `0x88491580` | `setup`, `EnemyDllBase._dying` | FAITHFUL (event 4 mask) |
| +0xc | Init (flip from facing, layer / depth, random flame mirror) | `0x88491650` | `_init_state` | FAITHFUL |
| +0x14 | PreUpdate, once y -= 6 | `0x88491790` | `_perch_shifted` | FAITHFUL (dll_fccrow_test) |
| +0x1c | Think + state 0 / 4 | `0x884917c0` | `_think`, `_perch`, `_dying` | FAITHFUL |
| states 1 / 2 / 3 | hover / swoop / charge | `0x88491988` / `0x88491ad8` / `0x88491ce8` | `_hover`, `_swoop`, `_charge` | FAITHFUL (host RNG) |
| helpers | face `0x88491e28`, wake test `0x88491ee8`, near test `0x88492000`, target list `0x88493ae0` / `0x88493a48` / `0x88493b58` | | `_face_target`, `_wake_test`, `_near`, `_tp` | FAITHFUL (locked player record, 2026-11-09) |
| +0x7c / +0x80 | damaged-alive / death flags | thunks | `_on_hit_alive`, `_on_death` | FAITHFUL |

## Event 4 and perch position (2026-12-14, CONFIRMED)

The Load instruction at `0x88491640` writes `0x4002` to **byte offset +0x44a0**. Ghidra shows `p[0x1128]` because the pointer indexes four-byte words. The event mask getter `vt+0x4b8` (`0x88493bd8`, event 4 branch `0x88493c24`) returns whether the requested category intersects that mask. The wrapper `0x822527b0` runs sync-in `0x82254f80` (2 includes position and velocity), DLL PreUpdate, then sync-out `0x822555b8` (0x4000 copies those fields back).

The constructor clears `+0x44d4` at `0x88491488`. PS3 `DLL_FCcrow::PreUpdate` matches Xenon `0x88491790` by slot and one-shot role. On the first call it sets that byte and subtracts **6 px** (`0x88481d34`) from `+0xa8`. First entry into state 0 clears the mask at `0x88491938`. The perch shift is separate from the base terrain drop, which has no registered feet here.

Read against the original side by side 2026-12-27 (M8/06): all states `0x884917c0..0x88492000` in the raw code, the 64 px clamp of the swoop (per axis) included: same as ours.

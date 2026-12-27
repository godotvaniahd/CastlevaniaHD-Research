# DLL_FCmeduhead (Origins Medusa head, zone-spawned flier)
Built 2026-11-06 on `EnemyDllBase` (flier mode); source `DLL_FCmeduhead.dll` (base `0x88800000`, decompile `re/dllFCmeduhead_decompiled.c`): factory `0x888113f0` (object 0x44e8 B), Load `0x88811588` (vt+0x8), Init `0x88811650` (vt+0xc), Update `0x88811848` (vt+0x1c), states `0x88811928` (0) / `0x88811a78` (1) / `0x88811b58` (2) / `0x88811c50` (3) / `0x88811e20` (4), weave `0x88811ec8`, damaged `0x88811f90` (vt+0x7c), death request `0x88811fa0` (vt+0x80), Reset `0x88811fb0` (vt+0x144), zone rect `0x88810398` (vt+0x148). Stats: EnemyParam04 row (bestiary picture 99): **HP 1, ATK 20, DEF 0, EXP 100**, no drops, resist (-10, 0, -50, 0, 0, 0, 0, 0) (CONFIRMED data). Placed by 00_10 as 4 `zones[]` entries (generic zone class). Sprites `godot/assets/enemies_dlc/02/dll_fcmeduhead/fcmeduhead` (anim 0: 2 frames, 8 ticks) + `fccommon`. Godot `godot/enemies/dll_fcmeduhead/enemy_dll_fcmeduhead.gd`, test `tests/enemies/dll_fcmeduhead_test.gd` (18 checks), render `tests/tools/dll_fcmeduhead_render.gd` (looked at: both zone sides, blink, weave, flame at the weave offset, nothing left after 5 s).

## Behaviour (CONFIRMED from the DLL unless tagged)
- **Load**: part 0 anim 0, part 1 anim 3 of `FCcommon`; hit flags `0x40008009` = hurt + contact + **0x8000** (the petrify ailment bit, `CvDamage` ailment table); no probes, no gravity, no drop.
- **Init**: dir +1 / flip 0 when the host facing x >= 0 else -1 / flip 2 (art faces right); part 0 hidden; weave phase = frand(0, period) (period 2.0, **Hard 1.5**), part 0 draw offset (0, 48 sin(2 pi phase / period)).
- **State 0 (wait)**: x snaps to the near zone edge (right half of the zone: x1, flies left; else x0, flies right; y unchanged), wait = distance to that edge / 45 s (`0x88801d0c` = 1 / 45); part 0 hidden with record anim speed **0** (never restored: the anim stays on frame 0 for good), flags `0x40000008` (contact only). The player is never looked at.
- **State 1 (blink-in)**: velocity (dir x 90, 0) set at once, 1.0 s with the part toggling every update, flags `0x40000008`; weave advances (phase += dt, wraps at the period); then shown, state 2.
- **State 2 (fly)**: velocity dir x 90, flags `0x40008009`, weave; leaves when it is past the far edge (dir right: x1 < x; left: x < x0).
- **State 3 (blink-out)**: 0.3 s toggling, flags `0x40000008`, then hidden, respawn on x0 (dir +1) or x1 (dir -1) with probability 50 % (rand(0, 10000) < 5000), y = frand(y0, y1), state 1. The calls vt+0x29c(1) / vt+0x228 after it are the host state reset request (wrapper `0x82257160`) and a float copy `+0x1ec -> +0x1e8`, not a removal.
- **State 4 (death)**: velocity 0, part 0 hidden, part 1 (FCcommon anim 3) shown at part 0's draw offset (part 1's `+0x40/+0x44` = a copy of part 0's after every Update, `0xc4` = next record `+0x40`), gravity off; done when the flame ends.
- vt+0x7c only sets `+0x44d2` (cleared by the Update): a hit changes nothing.

## Shots (rule 9)
None: the DLL pushes no shot spec. Nothing to break.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (this doc: functions with addresses)
- [x] 2. Spawn: Init (dir / flip, hidden, random weave phase), zone rect `+0x4464..`, no floor drop (masks 0, no vt+0x28c(1))
- [x] 3. State machine: 5 states read, every constant from the listing
- [x] 4. Draw: art faces right (flip 2 when dir = -1), weave = part draw offset, anim held on frame 0; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000, palette 0 **Applied in the code (`part_layer` / `part_depth` / palette row 0) and ticked 2026-11-09.**
- [x] 5. Boxes: frame boxes = hurt (flags bit 0, state 2 only) + contact; 2026-11-08 CONFIRMED from `0x82256b88` (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): the weave offset (sprite draw offset) moves the host box and a hidden part registers none, as built
- [x] 6. Shots: none (rule 9)
- [x] 7. Effects: death flame only, at the weave offset, frees itself
- [x] 8. Hit and death: vt+0x7c no effect, vt+0x80 -> state 4, Reset (state 0)
- [x] 9. Sounds: the DLL has none; 2026-11-08: CONFIRMED silent: the wrapper plays sound only in `0x82257310` (the consumer of the DLL's own SE / voice record vectors), the generic OnDeath `0x82247990` and the wrapper Think / Update play none, and this DLL pushes no record
- [x] 10. Docs: this file, FACTS.md; open items in ENEMY_ROUTINES.md
- [x] 11. Render looked at, effects free themselves
- [x] 12. Tests pass
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity 0 only (no effect); Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class `DLL_FCmeduhead` (2026-12-11, vtable map + symbol index, Xenon decompile as the judge): **agrees, no fix.** Overrides: Initialize / PostInitLoading = Init `0x88811650` / Load `0x88811588`, PreUpdate (4-byte stub) = no spawn drop, UpdateParallel = Update `0x88811848`, postUpdateParallelProcess (40 B) = part 1 copying part 0's `+0x40/+0x44` offset after every Update, OnDamage / OnDead = vt+0x7c / vt+0x80 `0x88811f90` / `0x88811fa0`, **OnRebirth = Reset vt+0x144 `0x88811fb0`** (built), no SetCreateShotParamList (no shots). States 5 for 5 (PS3 stateWait / Appear / Move / Disappear / Dead = Xenon 0..4), helpers: updateUpDown = weave `0x88811ec8`, isOutGeneratorWidth = the past-the-far-edge test in state 2, setAttackEnable = flags `0x40008009` / `0x40000008` (Xenon decompile lines 163 / 343 / 381 / 420). **Rule 9**: no shots, no child objects; nothing to break
  - [x] c. More the demo can give for this file: **names only** (updateUpDown for the weave, isOutGeneratorWidth, stateAppear / stateDisappear for blink-in / out); no values, no shader or compiled data
  - [x] d. none: no INFERRED items (step a), nothing to settle

Read against the original side by side 2026-12-27 (M8/06): all states `0x88811848..0x88811ec8` in the raw code: same as ours.

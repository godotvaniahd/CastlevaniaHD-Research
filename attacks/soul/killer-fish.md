# Killer Fish (soulset DLC package 2 row 3, local 0x36)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 2 id 3: MP o2a 5, ATK o22 20 .. o24 160, cap o34 9, re-hit o2e 16 f, element o12 5 (bits 0, 2), knock o10 0. Game text: "Launch torpedoes in water.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-13**.

## Source: `dllshotPSkillerfsoul` (registry (0, 0x36))
Registry `0x82486ab0(0, 0x36)` = `dllshotPSkillerfsoul` (base `0x84800000`, decompile `re/dllshotPSkillerfsoul_decompiled.c`, vtable `0x84801d98`, object 0x348 B; descriptor 0x8000010a, 10.0, 0.0), sprite list 0 = `data/shot/UB18/p_ub18.opd`. Cast object = host shell `0x8248e1c8` with the soul row: flags **0x800000a2** (element bits 0, 2 -> 0x20 | 0x80, knock 0), power 20 .. 160, re-hit 16 f (no DLL box records: the shell's flags hit, r-fireball.md "Which flags hit"). Rank: the rank byte `+0x204` = soul level - 1 at the DLL Init (the shell Init pushes its type byte first: DLC_ENEMIES.md "Shell <-> DLL sync phases").

This DLL uses the second base-library layout (as `dllshotPsBeelSoul` / `dllshotSoulFCdeath`): part list `+0x258`; colour vt+0x258, flip vt+0x24c, rotation vt+0x270, layer vt+0x278, vt+0x2cc(anim, loop, list) adds a part; part `+0x10` = **anim speed** (DLL getter vt+0x338 -> host part vt+0xec in the shell part sync `re/xe_decompiled.c` line 385643; part vt+0xec = anim speed, ATTACK_AND_CANDLES / soul docs); part `+0x5c` = palette row (getter vt+0x340 -> host part vt+0x6c).

## Water test
DLL `+0x248` is a host callback set by the shell through DLL vt+0x450 (`0x848116a8`: stores once) with **`0x823c2300`** (shell setup `re/xe_decompiled.c` line 385088) -> `0x823c2340` = **the stage water test** (tile bit 0x08 or a mask-8 collider; EFFECTS.md "Landing SE by floor", STAGES.md). Called as water(x, y) at the integer point. Gap pass 2 (2026-11-21): Godot has this full test as the player's `in_water_at` (sluice colliders + tile bit); the soul build used the tile bit only: SO-G10. **Built 2026-11-21 (SO-G10: `water_at` = the player's `in_water_at`, `soma_souls_g7_test`).**

## The torpedo (init `0x84811b90`, update `0x84811dd0`)
- **Init**: in-water byte `+0x31c` = water(**cast point**); then y -= **14**; dir = +1 for facing flag 0, else -1 (`+0x328`); v = 0; heading `+0x334` = 0 (dir > 0) or **pi** (dir < 0); target handle `+0x33c` = -1; life `+0x324` = rank x 0.125 + 1 clamped [1, 2] = **1.0 s at level 1 .. 2.0 s at level 9**. Part = **p_ub18 anim 0** (vt+0x2cc(0, 1, 0)), byte `+0x2a` = 1, flip **2** (dir >= 0) / **3** (dir < 0: mirrored and upside down, because the heading is pi), layer 5, rotation = heading, **anim speed 2.0**, colour **0xffffff00** (alpha 0). **In water: hit on** (+ vt+0x17c(1), byte `+0x207` = quad frame-box mode, DLC_ENEMIES.md "Frame-box mode of a DLL shot"); **out of water: hit off**.
- **Update** (skipped while vt+0x1c0 is set):
  - Target tracker `0x848125d0`, every frame: in state 2 with no target: the shell's target search (DLC_ENEMIES.md / [DLL_FCdeath.md](../../enemies/DLL_FCdeath.md) "shell tracker `0x82495ab8`") armed at the torpedo's point with range **300 px** (vt+0x4e4(1), vt+0x4f4(300.0), vt+0x4ec(position)); once it reports (busy flag clear), the target handle and point are taken (vt+0x518 / vt+0x510) and refreshed every frame while the target lives (vt+0x520 / vt+0x528 / vt+0x530); a player owner posts the search with flags 0x80000000, so it finds **enemies**. Outside state 2 the target is dropped.
  - **State 0** -> 1 (one update).
  - **State 1 (appear, 0.5 s)**: alpha = 510 t; at 0.5 s opaque, timer 0; out of water -> state 3; in water -> **SE 0x70**, state 2. (No movement: v = 0.)
  - **State 2 (run, in water)**: life `+0x320` += dt; past **1.0 s** -> hit off, state 3. Each frame water(current point); **not water -> hit off, state 3**. With a target: desired = atan2(ny, nx) of the normalised (target - position); the heading turns **0.15 rad per update** toward it the short way round (snaps when within 0.15; wrapped to [-pi, pi]) (**listing-checked** at `0x84812290..0x84812328`: Ghidra's C shows the in-range turn reversed). v = (cos h, sin h) x **269.73**; part rotation = -h.
  - **State 3 (end, 1 s)**: timer += dt to 1 -> state 4 (removed); alpha = 255 (1 - t).
    - **Cast in water** (`+0x31c` set): v x= **1.85 per update** (the torpedo shoots off along its heading while fading).
    - **Cast out of water**: the heading turns +0.015 rad per update (dir > 0) or -0.015 (dir < 0) (the nose dips), v = (cos h, sin h) x 269.73, rotation -h; every **0.05 s** an effect record {type **1** (p_com00 anim 1 puff), [14] = 1} at the point + frand(-4, 4) on each axis (vt+0x4d0 = frand), depth = part depth + 0.01, layer = part layer, colour = the current fade colour, plus **SE 0x37**.
- **Hit slots**: tile vt+0x38 and guard vt+0x40 = `0x84812768` (state 2 -> hit off, state 3); contact vt+0x44 / attack vt+0x48 = stubs: **pierces** enemies.
- **Level 9** (rank > 7): at the run start an afterimage trail of part 0 (vt+0x494: life 0.3, scale0 1.0, interval 0.02, colour 0xffffff40, depth part - 0.001; handle `+0x338`), moved every run / launch update (vt+0x498 with the rotation -heading), released 0.5 s into state 3 (vt+0x49c); the shared trail (ghosts interpolated, alpha x f, deleted with the shot: DLC_ENEMIES.md "Afterimage trails of a DLL shot", SO-G6).
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x36) -> shell + DLL init `0x84811b90`, update `0x84811dd0`, tracker `0x848125d0`, end `0x84812768`; water callback `0x823c2300` (built 2026-11-21: SO-B2-13, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 5; bullet slots; shared soul cast gates; level 1..9. No water gate on the cast: out of water the torpedo is harmless.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point - (0, 14); heading 0 / pi.
- [x] 5. Object state machine: 0.5 s fade-in, 1 .. 2 s run (by level) at 269.73 px/s homing 0.15 rad / update on an enemy within 300 px, leaves water / tile / guard / life -> launch x1.85 per update and 1 s fade; out of water: arcing flop with puffs.
- [x] 6. Boxes: p_ub18 anim 0 frame boxes in **quad** mode (vt+0x17c(1) `0x84811d90`: turned with the part; DLC_ENEMIES.md "Frame-box mode"), flags 0x800000a2, knock 0, hit on only when cast in water, off in state 3; pierces.
- [x] 7. Damage: soul formula on package 2 row 3 (20 .. 160), re-hit 16 f.
- [x] 8. Effects and draw: anim speed 2.0, flip 2 / 3, rotation -heading, alpha in / out, p_com00 type 1 puffs out of water.
- [x] 9. Sounds: SE 0x70 at the run start, SE 0x37 with each puff (out of water).
- [x] 10. Edge cases: the water flag is sampled at the cast point (before the 14 px lift); independent of Soma after the cast; frame-based turn and 1.85 multiplier (not dt-scaled).
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-13.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-13): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `killer_fish`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

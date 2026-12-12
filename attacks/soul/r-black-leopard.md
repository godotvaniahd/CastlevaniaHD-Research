# R. Black Leopard (soulset DLC package 4 row 10, local 0x46)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 10: MP o2a 12, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 20 f, element o12 3 (bits 0, 1), knock o10 +150. Game text: "Summon an 8-bit black leopard.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-24**.

## Source: `dllshotSoulFCpanther` (registry (0, 0x46))
Registry (0, 0x46) = `dllshotSoulFCpanther` (base `0x84080000`, decompile `re/dllshotSoulFCpanther_decompiled.c`, vtable `0x84081da8`; descriptor 0x42, 10.0, 1.0), sprite lists 0 `data/enemy/DLL_FCpanther/p_FCpanther.opd`, 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`. Cast object = host shell with the soul row: flags **0x80000062** (element bits 0, 1 -> 0x20 | 0x40, knock +150), knock 150, power 8 .. 64, re-hit 20 f. Second base-library layout ([killer-fish.md](killer-fish.md)); probes as in [fish-head.md](fish-head.md). Same skeleton as [r-hunchback.md](r-hunchback.md).

**Level scaling (host sync, 2026-11-21)**: the shell Init pushes the type byte into the DLL rank byte before the DLL Init (rank = **level - 1**) and the soul row values into the DLL's flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"); so for this soul: life = 3 + 0.25 (level - 1) = **3 .. 5 s**.

**Shell terrain mover**: vt+0x150(1) (DLL `+0xbc`) and vt+0x148 rect (0, 0, 8, -16) (`+0xac..+0xb8`) go to the shell; the shell's shot mover `0x82484eb0` clears its byte `+0x10c` and sets it when the floor test under the object fails (airborne; `+0x106` adds gravity), and the shell sync `0x82491d08` (mask 2, every pre-update) copies `+0x10c` into DLL `+0x244`, read by **vt+0x214 = airborne** (pairing **CONFIRMED 2026-11-21 (gap pass)**: the shell sync pull `0x824920e0`, mask 0x20000, reads DLL vt+0x154 (the byte vt+0x150 set) into shell `+0xb4` = the body-mover gate of the base tick `0x824823a0`, and DLL vt+0x14c (the rect vt+0x148 set) into shell `+0x11c / +0x120 / +0x124 / +0x128` in that order (vt+0x220 / 0x224 -> `+0x15e` tile test / `+0x15f` in the same block). The mover `0x82484eb0` reads that rect as: `+0x11c` = x offset of the vertical probes, `+0x120` = vertical half (floor probe `0x823c2d80` at (x + r0, y + r1 + 1), ceiling probe `0x823c29c8` at (x + r0, y - r1 - 1); 1 = `0x82102fdc` = 1.0, read from the image), `+0x124` = side half width (side tiles `0x823c31d8` / push `0x823c2720` right at x + r2 + 1, `0x823c2468` left at x - r2 - 1), `+0x128` = side probe y offset (y + floor lift + r3); while vx != 0 (sign s = vx sign, `0x821030c8` = -1.0) only the leading side is probed at x + s (r2 + 1), and the cell 16 px (`0x821bdd38`) back toward the centre only as a type test (a slope there cancels the push; pass 6, succ.md "Body mover"). So (0, 0, 8, -16) = a point body at the feet with side probes 9 px either side, 16 px up. Same mover and gate as `EnemyYorickSkull._mover` / `RockBoulder._mover` (succ.md "Body mover"); the 4.3 KB body was read to the end on 2026-11-22 (pass 6): the lift / push are applied to the position; Godot port = soma.md SO-P6-1).

## The leopard (init `0x84091ad8`, update `0x84091da0`)
- **Init**: dir = +1 for facing flag 0, else -1; probes: floor **(18 dir, 6)** (ahead of the paws), ceiling (0, -18), left (-12, -14), right (12, -14); **hit on**. Part 0 = **p_FCpanther anim 1** looped, flip 2 when dir >= 0, layer 3, depth 10000 (`0x840b1428`), palette row 1. Part 1 = p_FCcommon anim 2 (pop) at (0, -8), hidden, random flip, layer 3, depth 25000. **v = (150 dir, -120)**; life = rank x 0.25 + 3 (3 .. 5 s).
- **Update**: an end request -> state 3; life past the life (state < 3, not stopped) -> stop (v = 0, end request, hit off).
  - **States 0 (leap) / 2 (jump)**: vy += **640 dt**; the wall probe ahead hit -> vx = **32 dir**. Rising: a ceiling hit -> vy = 0. Falling: still airborne (vt+0x214) -> keep falling; else (state 0 also zeroes vy) -> **land**: state 1, timer 0, part anim **2** restarted.
  - **State 1 (run)**: v = (**150 dir, 16**) (a 16 px/s push into the floor). The wall probe ahead hit -> **turn**: dir flips (flip 0 when now facing left, 2 when right), floor probe x = **18 x dir**, vx = 150 dir. Else the floor probe ahead finds no floor -> **jump**: v = (150 dir, -120), state 2, part anim 1 restarted.
  - **State 3 (pop)**: v = 0, part 0 hidden, pop shown, probes off; **state 4**: pop ended -> state 5 -> removed.
- **Hit slots**: guard vt+0x40 = `0x84092140` (stop once); tile / contact / attack stubs: **pierces** enemies.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x46) -> shell + DLL init `0x84091ad8`, update `0x84091da0`, guard `0x84092140` (built 2026-11-21: SO-B2-24, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point, leap v (150 dir, -120).
- [x] 5. Object state machine: leap (gravity 640), run at 150 px/s, turns at walls, jumps (150 dir, -120) off ledges, 3 s life, pop.
- [x] 6. Boxes: p_FCpanther anim 1 / 2 frame boxes, flags 0x80000062, knock 150; pierces.
- [x] 7. Damage: soul formula on package 4 row 10 (8 .. 64), re-hit 20 f.
- [x] 8. Effects and draw: palette row 1, layer 3 depth 10000, FCcommon pop.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; the life / count scale with the level (see "Level scaling").
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-24.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-24): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `r_black_leopard`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFCpanther` (see enemies/DLL_FCpanther.md b); vtable overrides Initialize / PostInitLoading / UpdateParallel / OnHitShild (no OnHitObject: leopard pierces, as step 6); matches the soul panther DLL = leap, run, wall turn, ledge jump (update / guard routines); no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCpanther` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth

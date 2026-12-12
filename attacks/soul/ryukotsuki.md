# Ryukotsuki (soulset DLC package 7 row 10, local 0x57)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 10: MP o2a 15, ATK o22 23 .. o24 184, cap o34 9, re-hit o2e 30 f, element o12 130 (bits 1, 7), knock o10 -400. Game text: "Strike with the arm of Ryukotsuki.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-41**.

## Source: `dllshotFumaRyukotsusoul` (registry (0, 0x57))
Registry (0, 0x57) = `dllshotFumaRyukotsusoul` (base `0x85580000`, decompile `re/dllshotFumaRyukotsusoul_decompiled.c`, vtable `0x85581d58`; descriptor 0x8000004a, 10.0, 0.0), sprite list 0 = `data/enemy/DLL_ryukotsu/p_ryukotsu.opd` (the Ryukotsu boss sheet). Cast object = host shell with the soul row: flags **0x80021042** (element bits 1, 7 -> 0x40 | 0x1000, knock < 0 -> 0x20000), knock 400, power 23 .. 184, re-hit 30 f; rank = level - 1 (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Second base-library layout ([killer-fish.md](killer-fish.md)): part offset vt+0x260 (`+0x40/+0x44`), scale vt+0x264.

## The arm (init `0x85591a90`, update `0x85591d08`)
- **Init**: arms = **1 (levels 1..4), 2 (levels 5..8), 3 (level 9)**; dir = +1 for facing flag 0, else -1; v = 0; the cast object (child index 0) sits at cast point + (**5 dir, -15**). Per arm i: a part **p_ryukotsu anim 0xb**, not looped, layer 5, scale 1.0, offset (0, y_i) with y from the table `0x85581cf0` (levels 1..4: 0; 5..8: -10, +10; level 9: -10, +10, and the third arm at (**-10 dir**, 0)), flip 2 when dir > 0. **Hit on**; vt+0x1b0(0); vt+0x178(1); **SE 0x12d** at the arm.
- **Update**: state 0: life `+0x320` += dt; past **5 s** (1.5 s for a child) -> hit off, state 1. The cast object follows the owner point (Soma's body middle) + (5 dir, -15) every frame. State 0: when part 0's anim has ended (vt+0x2f4) -> state 1 -> removed (vt+0x158).
- **Hit slots**: tile / guard `0x85591e38` act only for a child (index != 0): the player's arm ignores walls and guard regions; contact / attack stubs: **pierces** enemies.
- **Boxes**: the frame boxes of every arm part (anim 0xb) while the anim plays, flags 0x80021042, knock 400, re-hit 30 f.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x57) -> shell + DLL init `0x85591a90`, update `0x85591d08`, child stop `0x85591e38` (built 2026-11-21: SO-B2-41, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 15; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: at cast point + (5 dir, -15), attached to Soma; 1 / 2 / 3 arms by level.
- [x] 5. Object state machine: one play of anim 0xb (5 s cap), then removed.
- [x] 6. Boxes: anim 0xb frame boxes of each arm, flags 0x80021042, knock 400; pierces, ignores walls.
- [x] 7. Damage: soul formula on package 7 row 10 (23 .. 184), re-hit 30 f.
- [x] 8. Effects and draw: arm parts stacked +-10 px (level 5+), the third mirrored-back arm at level 9, layer 5.
- [x] 9. Sounds: SE 0x12d at the cast.
- [x] 10. Edge cases: it moves with Soma during the strike; arm count scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-41.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-41): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none beyond the checklist template; values read from the Xenon routines / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_FumaRyukotsusoul` (see enemies/DLL_Ryukotsu.md b); overrides Initialize / PostInitLoading / UpdateParallel / OnHitObject = the Xenon soul DLL init `0x85591a90` / update `0x85591d08` / tile contact; the enemy audit's one fix `PS3-dll-ryukotsu-1` (spec word 5 is the draw layer, not a host life) does not touch this soul: its 5 s (1.5 s child) cap is an own constant read in the DLL update `0x85591d08` (re-read 2026-12-12), and the anim-end removal comes first; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_FumaRyukotsusoul` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth

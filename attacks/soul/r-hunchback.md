# R. Hunchback (soulset DLC package 4 row 8, local 0x44)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 8: MP o2a 10, ATK o22 6 .. o24 48, cap o34 9, re-hit o2e 30 f, element o12 2 (bit 1), knock o10 +100. Game text: "Summon an 8-bit hunchback.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-22**.

## Source: `dllshotSoulFCnomi` (registry (0, 0x44))
Registry (0, 0x44) = `dllshotSoulFCnomi` (base `0x83f80000`, decompile `re/dllshotSoulFCnomi_decompiled.c`, vtable `0x83f81da8`; descriptor 0x42, 10.0, 1.0), sprite lists 0 `data/enemy/DLL_FCnomi/p_FCnomi.opd`, 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`. Cast object = host shell with the soul row: flags **0x80000042** (element bit 1 -> 0x40, knock +100), knock 100, power 6 .. 48, re-hit 30 f (no DLL box records). Second base-library layout ([killer-fish.md](killer-fish.md)); probes as in [fish-head.md](fish-head.md) (results `+0x234` floor, `+0x238` ceiling, `+0x23c` left, `+0x240` right).

**Level scaling (host sync, 2026-11-21)**: the shell Init pushes the type byte into the DLL rank byte before the DLL Init (rank = **level - 1**) and the soul row values into the DLL's flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"); so for this soul: life `+0x32c` = 3 + 0.25 (level - 1) = **3 .. 5 s**.

## The hunchback (init `0x83f91ae0`, update `0x83f91d98`)
- **Init**: dir = +1 for facing flag 0, else -1 (`+0x324`); all four probes on: floor **(0, 1)**, ceiling **(0, -21)**, left **(-10, -12)**, right **(10, -12)**; vt+0x150(1) (byte `+0xbc`) and vt+0x148 rect `+0xac..+0xb8` = (0, 0, 6, -8) (the shell terrain mover inputs, see [r-black-leopard.md](r-black-leopard.md)); **hit on**. Part 0 = **p_FCnomi anim 2** looped, bytes `+0x2a/+0x2b/+0x29` = 1, flip **2 when dir <= 0** (this art faces right), **layer 3**, depth **10000** (`0x83fb1428`), palette row 1 (player owner). Part 1 = **p_FCcommon anim 2** (pop) at offset (0, -8), hidden, random flip (rand(0, 1000) < 500 -> 2), layer 3, depth 25000 (`0x83fb1434`). **v = (140 dir, -90)**; life `+0x32c` = rank x 0.25 + 3 (3 .. 5 s).
- **Update** (skipped while vt+0x1c0 is set): an end request -> state 4. Life past the life (state < 4, not stopped) -> stop (v = 0, end request, hit off).
  - **Hop states 0 / 2** (small hop) and **3** (big hop): vy += **640 dt**. The wall probe ahead (right when dir >= 0, else left) hit -> vx = **24 dir** (and in 0 / 2 the "big hop next" byte `+0x331` = 1). Rising: a ceiling hit -> vy = 0 (state 3 also records `+0x330` = wall ahead, the turn request). Falling: a floor hit -> **land**: state 1, timer 0, part anim **1** restarted (part `+0` = 1, `+0x1c` = 1, `+0x28` = 0); state 3 also sets `+0x331` when a wall is ahead and no turn is pending.
  - **State 1 (landed, 0.1 s)**: v = 0; after **0.1 s**: a pending turn (`+0x330`) flips dir and the part (dir -1 / flip 2 or +1 / flip 0). Then with `+0x331` clear: hop count `+0x332` += 1, every third hop (count % 3 == 0) -> big hop, else **small hop: state 2, v = (140 dir, -90)**; **big hop** (third hop or `+0x331` set): count 0, **state 3, v = (60 dir, -260)**; part anim **2** restarted.
  - **State 4 (pop)**: v = 0, part 0 hidden, pop shown, probes off; **state 5**: pop anim ended -> state 6 -> removed.
- **Hit slots**: guard vt+0x40 = `0x83f921f0` (stop once); tile / contact / attack stubs: walls only through the probes, **pierces** enemies.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x44) -> shell + DLL init `0x83f91ae0`, update `0x83f91d98`, guard `0x83f921f0` (built 2026-11-21: SO-B2-22, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 10; bullet slots; shared soul cast gates; level 1..9 (DLC package 4).
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point, v (140 dir, -90).
- [x] 5. Object state machine: hops (140 dir, -90) twice then (60 dir, -260), gravity 640, 0.1 s landing pause, wall ahead -> slow 24 px/s and a big hop / turn at the next landing; 3 s life; pop.
- [x] 6. Boxes: p_FCnomi anim 1 / 2 frame boxes, flags 0x80000042, knock 100, re-hit 30 f; pierces.
- [x] 7. Damage: soul formula on package 4 row 8 (6 .. 48).
- [x] 8. Effects and draw: palette row 1, layer 3 depth 10000, FCcommon pop at (0, -8).
- [x] 9. Sounds: none (no vt+0x404 call).
- [x] 10. Edge cases: independent of Soma after the cast; the life / count scale with the level (see "Level scaling").
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-22.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-22): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `r_hunchback`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `Shot_Dll_SoulFCnomi` (see enemies/DLL_FCnomi.md b); vtable overrides ReleaseShot / GetResourceNum / GetResourcePath / Initialize / PostInitLoading / UpdateParallel (base SetCreateShotParamList / Terminate / UpdateSerial, no hit overrides), the same Xenon DLL shot role the doc replicates; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCnomi` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth

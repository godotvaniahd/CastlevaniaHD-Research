# R. Zombie (soulset DLC package 4 row 13, local 0x49)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 13: MP o2a 8, ATK o22 6 .. o24 48, cap o34 9, re-hit o2e 20 f, element o12 2 (bit 1), knock o10 +100. Game text: "Summon an 8-bit zombie.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-27**.

## Source: `dllshotSoulFCzombi` (registry (0, 0x49))
Registry (0, 0x49) = `dllshotSoulFCzombi` (base `0x84200000`, decompile `re/dllshotSoulFCzombi_decompiled.c`, vtable `0x84201d90`; descriptor 0x42, 10.0, 1.0), sprite lists 0 `data/enemy/DLL_FCzombi/p_FCzombi.opd`, 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`. Cast object = host shell with the soul row: flags **0x80000042** (element bit 1 -> 0x40, knock +100), knock 100, power 6 .. 48, re-hit 20 f. Second base-library layout ([killer-fish.md](killer-fish.md)); probes as in [fish-head.md](fish-head.md); rank = level - 1 (DLC_ENEMIES.md "Shell <-> DLL sync phases").

## The zombie (init `0x84211ad8`, update `0x84211d38`)
- **Init**: dir = +1 for facing flag 0, else -1; player owner: y += **24**; probes floor (0, **8**), left (**-2, -14**), right (**2, -14**) (no ceiling probe); **hit on**. Part 0 = **p_FCzombi anim 0** looped, flip 2 when dir >= 0, layer 3, depth 10000 (`0x84231428`), palette row 1. Part 1 = p_FCcommon anim 2 (pop) at (0, -16), hidden, random flip, layer 3, depth 25000. v = 0; life `+0x32c` = 3 + 0.25 (level - 1) = **3 .. 5 s**.
- **Update**: an end request -> state 3; life past the life (state < 3, not stopped) -> stop (v = 0, end request, hit off).
  - **State 0**: floor probe moved to (0, 0); state 1.
  - **State 1 (fall)**: vy += **640 dt**; falling and the floor probe hits -> y += probe y + the floor distance (snap), vy = 0, **state 2**, floor probe (0, **8**).
  - **State 2 (walk)**: vx = **60 dir**; the wall probe ahead (right when dir >= 0, else left) hits -> **turn** (dir flips, flip 0 facing left / 2 right), vx = 60 dir. Floor probe hits -> y += 8 + the floor distance (follows slopes / steps down within 8 px); no floor -> vx = 0, **state 1** (falls), floor probe (0, 0).
  - **State 3 (pop)**: v = 0, part 0 hidden, pop shown, wall probes off; **state 4**: pop ended -> state 5 -> removed.
- **Hit slots**: guard vt+0x40 = `0x84212038` (stop once); tile / contact / attack stubs: **pierces** enemies.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x49) -> shell + DLL init `0x84211ad8`, update `0x84211d38`, guard `0x84212038` (built 2026-11-21: SO-B2-27, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 8; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point + (0, 24), falls to the floor.
- [x] 5. Object state machine: fall (640), walk 60 px/s, turn at walls, fall off ledges, life 3 .. 5 s, pop.
- [x] 6. Boxes: p_FCzombi anim 0 frame boxes, flags 0x80000042, knock 100; pierces.
- [x] 7. Damage: soul formula on package 4 row 13 (6 .. 48), re-hit 20 f.
- [x] 8. Effects and draw: palette row 1, layer 3 depth 10000, FCcommon pop at (0, -16).
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; the life scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-27.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-27): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none beyond the checklist template; values read from the Xenon routines / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFCzombi` (see enemies/DLL_FCzombi.md b); vtable overrides Initialize / PostInitLoading / UpdateParallel (rest inherited from `Shot_DllBase`, no extra OnHit override unless listed) match the Xenon soul DLL routines (init / update) documented here: 8-bit zombie rise, walk and end; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCzombi` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth

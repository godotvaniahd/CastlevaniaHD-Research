# R. Phantom Bat (soulset DLC package 4 row 14, local 0x4a)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 14: MP o2a 12, ATK o22 12 .. o24 96, cap o34 9, re-hit o2e 20 f, element o12 1 (bit 0), knock o10 +150. Game text: "Summon an 8-bit Phantom Bat.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-28**.

## Source: `dllshotSoulFCbigbat` (registry (0, 0x4a))
Registry (0, 0x4a) = `dllshotSoulFCbigbat` (base `0x84280000`, decompile `re/dllshotSoulFCbigbat_decompiled.c`, vtable `0x84281d90`; descriptor 0x42, 10.0, 0.0), sprite lists 0 `data/enemy/DLL_FCbigbat/p_FCbigbat.opd`, 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`. Cast object = host shell with the soul row: flags **0x80000022** (element bit 0 -> 0x20, knock +150), knock 150, power 12 .. 96, re-hit 20 f. Second base-library layout ([killer-fish.md](killer-fish.md)); no rank use.

## The bat (init `0x84291ad8`, update `0x84291d30`)
- **Init**: dir = +1 for facing flag 0, else -1; **v = (160 dir, -160)**; life `+0x320` = **3 s** (counts down); tile-test offset `+0x6c/+0x70` = 14 x normalize(v). Part 0 = **p_FCbigbat anim 1** looped, flip 2 when dir > 0, layer 5, depth 25000 (`0x842b144c`), **anim speed 1.5**, palette row 1. Part 1 = **p_FCcommon anim 4** (its pop), hidden, random flip, layer 5, depth 25000. **Hit on**.
- **Update**: a two-frame latch (`+0x32a` set by nothing in this class: unused) ; an end request -> state 3; life -= dt; at 0 (state < 3) -> stop (v = 0, end request, hit off).
  - **State 0 (rise, 0.25 s)**: flies (160 dir, -160); at 0.25 s v = 0, state 1.
  - **State 1 (hang, 0.1 s)**: still; then **v = (200 dir, 190)**, state 2.
  - **State 2 (swoop)**: vy -= **360 dt** (a dive that curves back up: lowest point after ~0.53 s); after **2 s** -> stop.
  - **State 3 (pop)**: v = 0, part 0 hidden, pop shown; **state 4**: pop ended -> state 5 -> removed.
  - Every update: tile-test offset = 14 x normalize(v).
- **Hit slots**: tile vt+0x38 and guard vt+0x40 = `0x84292020` (stop once -> pop); contact / attack stubs: **pierces** enemies.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x4a) -> shell + DLL init `0x84291ad8`, update `0x84291d30`, stop `0x84292020` (built 2026-11-21: SO-B2-28, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point, v (160 dir, -160).
- [x] 5. Object state machine: rise 0.25 s, hang 0.1 s, swoop (200 dir, 190) with -360 px/s^2 for 2 s, pops on a tile (14 px ahead) / guard / 3 s life.
- [x] 6. Boxes: p_FCbigbat anim 1 frame boxes, flags 0x80000022, knock 150; pierces.
- [x] 7. Damage: soul formula on package 4 row 14 (12 .. 96), re-hit 20 f.
- [x] 8. Effects and draw: anim speed 1.5, palette row 1, depth 25000 layer 5, FCcommon anim 4 pop.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; no level scaling in the DLL.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-28.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-28): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `Shot_Dll_SoulFCbigbat` (see enemies/DLL_FCbigbat.md b); vtable overrides ReleaseShot / GetResourceNum / GetResourcePath / Initialize / PostInitLoading / UpdateParallel (base SetCreateShotParamList / Terminate / UpdateSerial, no hit overrides), the same Xenon DLL shot role the doc replicates; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCbigbat` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth

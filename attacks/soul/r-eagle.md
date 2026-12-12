# R. Eagle (soulset DLC package 4 row 9, local 0x45)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 9: MP o2a 12, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 20 f, element o12 4 (bit 2), knock o10 +150. Game text: "Summon an 8-bit eagle.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-23**.

## Source: `dllshotSoulFCaltair` (registry (0, 0x45))
Registry (0, 0x45) = `dllshotSoulFCaltair` (base `0x84000000`, decompile `re/dllshotSoulFCaltair_decompiled.c`, vtable `0x84001d80`; descriptor 0x40000042, 10.0, 0.0), sprite lists 0 `data/enemy/DLL_FCnomi/p_FCnomi.opd` (the eagle is on the hunchback's sheet), 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`. Cast object = host shell with the soul row: flags **0x80000082** (element bit 2 -> 0x80, knock +150), knock 150, power 8 .. 64, re-hit 20 f. Second base-library layout ([killer-fish.md](killer-fish.md)).

**Level scaling (host sync, 2026-11-21)**: the shell Init pushes the type byte into the DLL rank byte before the DLL Init (rank = **level - 1**) and the soul row values into the DLL's flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"); so for this soul: life = 0.6 + 0.3 (level - 1) = **0.6 .. 3.0 s**; from **level 5** (rank >= 4) a tile contact does not pop it: tile slot `0x84011fb8` branch: dir = -dir, flip 2 / 0 by the new dir, v = (200 dir, 0), tile-test offset (16 dir, 0), latch byte `+0x32a` = 1; the update pops it only when the latch is set on two consecutive updates (`+0x32b`), so it **turns back at walls** and pops only when stuck.

## The eagle (init `0x84011ad8`, update `0x84011d88`)
- **Init**: a non-zero spec velocity sets dir from vx and v = normalize(v) x 200; a cast has none: **v = (200 dir, 0)** (dir = +1 for facing flag 0). Player owner: y -= **12**. Tile-test offset `+0x6c/+0x70` = **(16 dir, 0)** (slogra.md "Orient"). Life `+0x320` = rank x 0.3 + 0.6 (0.6 .. 3.0 s). Part 0 = **p_FCnomi anim 3** looped, flip 2 when dir > 0, layer 5, depth 25000 (`0x8403144c`), **anim speed 1.5**, palette row 1. Part 1 = p_FCcommon anim 2 (pop), hidden, random flip, layer 5, depth 25000. **Hit on**.
- **Update**: (a two-frame tile latch `+0x32a/+0x32b` used only by the rank >= 4 tile branch); an end request -> state 1. Life -= dt; at 0 in state 0 -> stop (v = 0, end request, hit off). **State 1**: v = 0, part 0 hidden, pop shown; **state 2**: pop ended -> state 3 -> removed.
- **Hit slots**: tile vt+0x38 = `0x84011f70`: rank < 4 -> stop (pop); guard vt+0x40 = `0x84011f30` (stop); contact / attack stubs: **pierces** enemies.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x45) -> shell + DLL init `0x84011ad8`, update `0x84011d88`, tile `0x84011f70`, guard `0x84011f30` (built 2026-11-21: SO-B2-23, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point - (0, 12), v (200 dir, 0).
- [x] 5. Object state machine: straight 200 px/s for 0.6 s (~120 px), pops on a tile (16 px ahead) / guard / life end.
- [x] 6. Boxes: p_FCnomi anim 3 frame boxes, flags 0x80000082, knock 150; pierces.
- [x] 7. Damage: soul formula on package 4 row 9 (8 .. 64), re-hit 20 f.
- [x] 8. Effects and draw: anim speed 1.5, palette row 1, depth 25000 layer 5, FCcommon pop.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; the life / count scale with the level (see "Level scaling").
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-23.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-23): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `r_eagle`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFCaltair` (see enemies/DLL_FCaltair.md b); vtable overrides Initialize / PostInitLoading / UpdateParallel / OnHitObject / OnHitShild; matches the soul altair DLL = straight 0.6 s flight, pop on tile / guard (update / tile / guard routines); no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCaltair` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth

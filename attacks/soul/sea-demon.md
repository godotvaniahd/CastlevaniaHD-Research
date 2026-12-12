# Sea Demon (soulset row 21, local 7)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 21: MP o2a 12, ATK o22 16 .. o24 96, cap o34 9, re-hit o2e 40 f, element o12 16, knock o10 -200. Game text: "Produce columns of ice.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: the Ice Fang object
Dispatcher `0x82488ae8` case 7 -> `0x8248b620(owner, cast point, facing flag, type, slot kind)`: launch vector (d (1 + cos(pi/2)), sin(pi/2)) = **(d, 1)** (`0x82755460` / `0x82755380` are cos / sin, not random), d = +1 for flag 0, -1 for flag 1; ctor `0x82503558` (0x150c B); `+0x9e` = type. **This is the same helper Charlotte's spell 12 Ice Fang uses**; her (30 d, -5) offset is added by her factory case 12 (`0x82489654`) before the call, so **the soul starts at Soma's cast point itself** (no offset). The object is [ice-fang.md](../spell/ice-fang.md), built as `CharlotteIceFang`: flies 45 deg down-forward at 200 px/s to the first non-jump-through floor tile, stops (y + 5), grows `count` ice spikes (fixed fan of directions, ignore the facing), 37-frame growth, shatter, removed 3.6 s after the stop; SE 0x50 / 0x45 / 0x43.

## Soul-specific values
- **Spike count** (init slot 24, player owner): 4 for type 0..2, 7 for type 3, 5 for type 4, 7 for type 5, 6 for type 6, 7 for types 7 and 8 (Sea Demon reaches type 8 = level 9). An enemy owner (the Sea Demon enemy, `sedm`) keeps its ctor value.
- **Damage row is Charlotte's**: setup `0x82503790` hard-codes category **8 row 12** (the Ice Fang learning row) for flags, power and re-hit, whoever the owner is: flags `0x82533088(8, 12)` = **0x80020222**, knock 200 (not the soulset row's element o12 16 / 0x80020202); power `0x82533878(8, 12, owner, type)`: categories 0, 2 and 8 share one branch whose mastery is the **owner's** (`0x82451ba8` for the local player, `+0xa5c` for a remote one), so for Soma d = 16 + (96 - 16) x 0.125 x type x Soma's soul mastery, + (d/64 + 0.25) x INT: the same numbers as the soulset row (16 / 96). Re-hit `0x82533c60(8, 12)` = 40 f (soulset o2e is 40 too).
- **Breakable enemy shots** (rule 9 reverse): the flight box and spikes pierce; breakable shots are hit like enemies (ice-fang.md step 6, CH-R9).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (Ice Fang `0x82506100`: flag 0x10 only). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 7 -> `0x8248b620` -> `0x82503558`; object slots = ice-fang.md (FAITHFUL in `CharlotteIceFang`).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; voice vt+0x45c(3, 7) = cue 0x25 (`VX_SOM_WAZA18`).
- [x] 4. Spawn: Soma's cast point, launch (d, 1) normalised, one object; spike count by type (above).
- [x] 5. Object state machine: ice-fang.md states 1..6 (flight 200 px/s, jump-through floors 1 / 8 ignored, growth 37 frames, shatter, 3.6 s).
- [x] 6. Boxes: flight 10 x 10, spike triangles; flags 0x80020222 knock 200.
- [x] 7. Damage: category 8 row 12 with Soma's mastery (above); re-hit 40 f.
- [x] 8. Effects and draw: ice-fang.md (dust, glints, palette ping-pong, shatter pieces).
- [x] 9. Sounds: SE 0x50 launch, 0x45 per spike, 0x43 shatter; voice cue 0x25.
- [x] 10. Edge cases: no floor below -> flies until the 60 s shot age; independent of Soma after the push; co-op per-player re-hit.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S3.
- [x] 12. Render + test: Built 2026-11-21 (SO-S3): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `sea_demon`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none beyond the checklist template; values read from the Xenon routines / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `ShotFang` (see spell/ice-fang.md b; the Sea Demon soul calls the same helper `0x8248b620` / ctor `0x82503558` as Charlotte's Ice Fang); own overrides Initialize / UpdateSerial / PostUpdate / Draw / OnHitCallback = the Xenon setup, step, part update, draw and event slots already paired there; the soul-only parts (spike count by type, Charlotte row 8/12 damage) sit in the shared Initialize; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `ShotFang` method names (already in ice-fang.md); no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth

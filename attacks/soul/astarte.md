# Astarte (soulset row 13, local 0x0)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 13: MP o2a 15, ATK o22 9 .. o24 54, cap o34 9, re-hit o2e 15 f, element o12 32, knock o10 300. Game text: "Charm female monsters.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Delta Spark object
Dispatcher `0x82488ae8` case 0x0 -> `0x8248c3b8` -> spawner `0x82501960` (0x194 B). The object is the one of Charlotte's [delta-spark.md](../spell/delta-spark.md), built as `CharlotteDeltaSpark`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: cast point + (**17** x s, **-14**) (`0x821bd490`, `0x821f96d0`), heading (s, 0); Charlotte's wrapper `0x8248d008` uses (25, -4) (`0x821bd494` 25, `0x821f8ae0` 4); s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: bolts by type from `0x821c4ff0` = 1 2 2 2 3 3 3 3 5 (cap 9).
- **Damage**: setup hard-codes category **8 row 17** (Delta Spark): flags 0x80000402, knock 300; owner's mastery; row 17 = 9 / 54, element 32, re-hit 15 f = the soulset row (9 / 54, o12 32, o10 300, o2e 15). (The game text "Charm female monsters" has no code behind it here: the soul builds the Delta Spark bolts.).
- **Object**: delta-spark.md (bolts fan out 50 px in 0.3 s, scale 1.5, pierce enemies, a tile or guard contact fades them).
- **Breakable enemy shots** (rule 9 reverse): yes: a breakable enemy shot ends a bolt like an enemy contact (delta-spark.md step 6); the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (Delta Spark `0x821edb40`: base after-hit -> `vt+0x80` blr). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x0 -> `0x8248c3b8` -> spawner `0x82501960` (0x194 B); object routines = delta-spark.md tables (FAITHFUL in `CharlotteDeltaSpark`).
- [x] 2. Costs and gates: MP 15 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice none (vt+0x45c(3, 0x0) returns 0: no cast voice).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: delta-spark.md.
- [x] 6. Boxes: delta-spark.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: delta-spark.md (built in `CharlotteDeltaSpark`).
- [x] 9. Sounds: SE 0x132 at the launch, 0x133 at the hold; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S8.
- [x] 12. Render + test: Built 2026-11-21 (SO-S8): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `astarte`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: (1) no INFERRED / INFERRED tag open in the doc; the object is Charlotte's Delta Spark, everything not soul-specific is read in spell/delta-spark.md (its own a-list: bolt headings / waits untagged, spawner body not read on PS3); (2) shipped soul values: spawn (17 s, -14), count by type 1 2 2 2 3 3 3 3 5, category 8 row 17, built as `CharlotteDeltaSpark`.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: same class pair as Charlotte's Delta Spark, PS3 `ShotTriangle` (spawner) + `ShotTriangleChild` (bolt; TaskInit / TaskWait / TaskShot / TaskStop / TaskDead = the five Xenon states), audited in spell/delta-spark.md (b: agrees, no fix; the Xenon spawner `0x82501960` is the soul-side entry beside Charlotte's `0x82501b48`); soul form differs only in spawn offset (17, -14 vs Charlotte's 25, -4), the fixed row 17 power and the owner's mastery; the "Charm female monsters" text has no code in either.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `ShotTriangle` / `ShotTriangleChild` (+ `Fire` / `Dead` / `ChangeTask`); no shader or compiled data; see delta-spark.md c.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing new: no INFERRED item here; bolt headings / waits stay open exactly as in delta-spark.md d (spawner body not read).

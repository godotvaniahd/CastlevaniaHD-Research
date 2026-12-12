# Thunder Demon (soulset row 36, local 0x15)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 36: MP o2a 15, ATK o22 8 .. o24 48, cap o34 9, re-hit o2e 15 f, element o12 32, knock o10 200. Game text: "Generate orbs of lightning.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Thunderbolt object
Dispatcher `0x82488ae8` case 0x15 -> `0x8248ba90` -> `0x824fd480` (0x3d8 B). The object is the one of Charlotte's [thunderbolt.md](../spell/thunderbolt.md), built as `CharlotteThunderbolt`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: cast point + (**40** x s, **-15**) (`0x821d8f34` 40, `0x821f9350` -15), direction (s, 0); Charlotte's twin wrapper `0x8248c930` uses (35, -5) (`0x821d8ecc`, `0x821f9130`); s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: one ball; flight duration `+0x3cc` = 0.1 x type + 0.5 s (0.5 at level 1, 1.3 at level 9).
- **Damage**: setup hard-codes category **8 row 13** (Thunderbolt): flags 0x80000402, knock 200; power with the owner's mastery; row 13 = 8 / 48, element 32, re-hit 15 f = the soulset row (8 / 48, o12 32, o10 200, o2e 15).
- **Object**: thunderbolt.md (anim 0 18 ticks fixed in place, ball decelerates from 100 px/s over the duration, echoes, end anim; pierces enemies).
- **Breakable enemy shots** (rule 9 reverse): yes: a breakable enemy shot ends the ball (vt+0x84: vx x -0.5, end state; thunderbolt.md "Contacts"); the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (Thunderbolt contact `0x824fe3b8`: filter p4 = 1 fails a flag-8 region). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x15 -> `0x8248ba90` -> `0x824fd480` (0x3d8 B); object routines = thunderbolt.md tables (FAITHFUL in `CharlotteThunderbolt`).
- [x] 2. Costs and gates: MP 15 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice vt+0x45c(3, 0x15) = cue 0x26 (`VX_SOM_WAZA19`).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: thunderbolt.md.
- [x] 6. Boxes: thunderbolt.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: thunderbolt.md (built in `CharlotteThunderbolt`).
- [x] 9. Sounds: SE 0x81 (x 2), 0x7f every 10 frames of flight; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S6.
- [x] 12. Render + test: Built 2026-11-21 (SO-S6): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `thunder_demon`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds only this box's own text); all values Xenon-CONFIRMED
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `ShotThuBol` (see attacks/spell/thunderbolt.md b); the soul spawns Charlotte's Thunderbolt object (`0x824fd480`), twin `ShotThuBol` (7 own overrides = the 7 Xenon slots); only the spawn offset (40, -15), duration 0.1 x type + 0.5 s and the category-8 row 13 are soul-specific and are data, not class code
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `ShotThuBol` name and `ShotCreate::Learning::CreateThunderBolt`; no data or shader
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; names confirm structure only

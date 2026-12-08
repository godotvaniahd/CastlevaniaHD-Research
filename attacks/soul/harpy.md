# Harpy (soulset row 47, local 0x20)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 47: MP o2a 10, ATK o22 9 .. o24 54, cap o34 3, re-hit o2e 1 f, element o12 4, knock o10 100. Game text: "Shoot razor-sharp feathers.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Featherblades object
Dispatcher `0x82488ae8` case 0x20 -> `0x824d6c10` called by the dispatcher with a pre-offset point (case 0x20: `0x824d3cb8` adds the offset). The object is the one of Charlotte's [featherblades.md](../spell/featherblades.md), built as `CharlotteFeatherblades`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: cast point + (**20** x s, **-17**) (`0x820f8cdc` 20 x the facing sign, `0x821f9750` -17); Charlotte's factory case 14 adds (20 d, -5) instead; s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: n = 1 / 2 / 3 blades for type < 4 / < 8 / else; Harpy cap 3 -> **one blade at every level**.
- **Damage**: the blade takes **this soul row** for every owner: `0x82533088(0, 0x20)` = element o12 4 -> 0x80, knock +100 -> **0x80000082**; power `0x82533878(0, 0x20, owner, type)` (9 .. 54); re-hit 1 f.
- **Object**: featherblades.md (hidden 0.1 s, 300 px/s along the heading, scale +0.1 per frame, ends after 1 s / a solid tile (kinds 1 / 8 excluded) / the first enemy hit).
- **Breakable enemy shots** (rule 9 reverse): yes: a breakable enemy shot ends the blade like an enemy hit (featherblades.md step 6); the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: the blade **fades** (Featherblades `0x824d7780` -> `vt+0x84` `0x824d77e0`). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x20 -> `0x824d6c10` called by the dispatcher with a pre-offset point (case 0x20: `0x824d3cb8` adds the offset); object routines = featherblades.md tables (FAITHFUL in `CharlotteFeatherblades`).
- [x] 2. Costs and gates: MP 10 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..3.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice none (vt+0x45c(3, 0x20) returns 0: no cast voice).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: featherblades.md.
- [x] 6. Boxes: featherblades.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: featherblades.md (built in `CharlotteFeatherblades`).
- [x] 9. Sounds: cue 0x3e for the middle blade; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S9.
- [x] 12. Render + test: Built 2026-11-21 (SO-S9): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `harpy`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

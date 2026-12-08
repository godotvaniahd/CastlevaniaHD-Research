# Dullahan (soulset row 66, local 0x33)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 66: MP o2a 15, ATK o22 12 .. o24 72, cap o34 9, re-hit o2e 30 f, element o12 640, knock o10 -300. Game text: "Unleash a vengeful spirit.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Ghost Chaser object
Dispatcher `0x82488ae8` case 0x33 -> `0x8248c610` -> `0x824d1708(0, 0x33, owner, point, facing, type, slot)`. The object is the one of Charlotte's [ghost-chaser.md](../spell/ghost-chaser.md), built as `CharlotteGhostChaser`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: cast point + (**20** x s, **-10**) (`0x821f8990` 20, sign flipped for facing flag 1; `0x821f8a60` -10); Charlotte's `0x8248d3a0` uses (25 d, 0) (`0x821f89c0`) and (8, 0x15); s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: one ghost head; spline path from the spawn (K1 = S + (30 f, -30), K2 by a ceiling ray 60 px ahead).
- **Damage**: category / id (0, 0x33) = **this soul row**: flags `0x82533088(0, 0x33)` = element o12 640 = bits 7 and 9 -> 0x1000 | 0x2000 (the curse ailment bit), knock -300 -> **0x80023002**, knock 300; power `0x82533878(0, 0x33, owner, type)` (12 .. 72); re-hit 30 f; the learning row 21 holds the same values (12 / 72 / 640 / -300 / 30).
- **Object**: ghost-chaser.md (re-picks a target within 250 px, spline legs, passes walls and enemies, dissolve).
- **Breakable enemy shots** (rule 9 reverse): as ghost-chaser.md step 6; the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (Ghost Chaser `0x821ec108` `+0x94` blr). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x33 -> `0x8248c610` -> `0x824d1708(0, 0x33, owner, point, facing, type, slot)`; object routines = ghost-chaser.md tables (FAITHFUL in `CharlotteGhostChaser`).
- [x] 2. Costs and gates: MP 15 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice vt+0x45c(3, 0x33) = cue 0x28 (`VX_SOM_WAZA21`).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: ghost-chaser.md.
- [x] 6. Boxes: ghost-chaser.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: ghost-chaser.md (built in `CharlotteGhostChaser`).
- [x] 9. Sounds: cue 0x5b at the spawn; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S12.
- [x] 12. Render + test: Built 2026-11-21 (SO-S12): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `dullahan`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

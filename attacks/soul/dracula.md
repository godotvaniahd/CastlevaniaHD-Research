# Dracula (soulset row 16, local 0x3)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 16: MP o2a 15, ATK o22 12 .. o24 72, cap o34 3, re-hit o2e 20 f, element o12 136, knock o10 -200. Game text: "Launch a torrent of magical power.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Dark Inferno object
Dispatcher `0x82488ae8` case 0x3 -> `0x8248c500` -> `0x824beaf0` (vtable `0x821eb540`). The object is the one of Charlotte's [dark-inferno.md](../spell/dark-inferno.md), built as `AlucardDarkInferno`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: **the same helper Charlotte's Dark Inferno and Alucard's dark magic use**: cast point + (25 x s, 0), heading (s, 0); s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: one orb; no level term in the object (cap 3).
- **Damage**: category 0 id 3 = **this soul row** for every caster: flags `0x82533088(0, 3)` = element o12 136 -> 0x1100, knock -200 -> **0x80021102**, knock 200; power `0x82533878(0, 3, owner, type)` (12 .. 72); re-hit 20 f.
- **Object**: dark-inferno.md (start anim + SE 0x161, loop at 40 px/s accel 10, accel +5 per tick up to 160 px/s for 3 s, 1 s fade; tile or a different room 40 px ahead stops it; boxes while alpha >= 0.8; glow copy at 1.5x).
- **Breakable enemy shots** (rule 9 reverse): as dark-inferno.md step 6 (the orb passes enemies; the shared host contact runs on breakable shots); the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x821eb540`: base after-hit `0x82484918` -> `vt+0x80` blr). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x3 -> `0x8248c500` -> `0x824beaf0` (vtable `0x821eb540`); object routines = dark-inferno.md tables (FAITHFUL in `AlucardDarkInferno`).
- [x] 2. Costs and gates: MP 15 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..3.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice vt+0x45c(3, 0x3) = cue 0x29 (`VX_SOM_WAZA22`).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: dark-inferno.md.
- [x] 6. Boxes: dark-inferno.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: dark-inferno.md (built in `AlucardDarkInferno`).
- [x] 9. Sounds: SE 0x161 at the start; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S10.
- [x] 12. Render + test: Built 2026-11-21 (SO-S10): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `dracula`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

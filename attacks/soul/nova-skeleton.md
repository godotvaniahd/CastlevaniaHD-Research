# Nova Skeleton (soulset row 40, local 0x19)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 40: MP o2a 15, ATK o22 8 .. o24 48, cap o34 9, re-hit o2e 30 f, element o12 72, knock o10 100. Game text: "Fire a beam at enemies.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Piercing Beam object
Dispatcher `0x82488ae8` case 0x19 -> `0x8250c098(owner, cast point, facing, &offset, type, variant 1, slot)` -> ctor `0x8250c130` (vtable `0x821ee0c0`, the Nitesco beam). The object is the one of Charlotte's [piercing-beam.md](../spell/piercing-beam.md), built as `CharlottePiercingBeam`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: beam offset (**33** x s, **-15**) (`0x821df930` 33, `0x821f9350` -15: the same as Shanoa's Nitesco; Charlotte (30, -5)), **variant 1** (Nitesco 3, Charlotte 2, the Nova Skeleton enemy 0); origin = Soma's body centre + offset every frame; in Soma's DLL states 7 / 8 (crouch), 0xa (slide), 0x13 (heavy landing), 0x18 (crouch swing), 0x1b (crouch hurt) the point is the feet point `0x82448998` + offset with y easing at 100 px/s (the state numbers are the shared ones: soma.md routines table); s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: one beam; max length 60 + 7.5 x type (60 .. 120 px).
- **Damage**: setup `0x8250c350` hard-codes **glyph row 3** (Nitesco) for every owner: flags 0x80000902, **knock 150**; power `0x82533878(3, 3, owner, type)` = the glyph formula **without a mastery factor**: d = 8 + 40 x 0.125 x type, + (d/64 + 0.25) x INT; re-hit 30 f (soulset row: 8 / 48, element 72, knock 100, re-hit 30: so the knock and the missing mastery differ from a soul-row reading). Variant 1 adds no glyph use points (only variant 3 does).
- **Object**: piercing-beam.md / nitesco.md (full 1.0 s, alpha -800 / s; reach 23 + 42 a; wall scan; streaks, flashes, tip sparkle).
- **Breakable enemy shots** (rule 9 reverse): a breakable enemy shot (region flag 8) **blocks** the beam: its end moves to the contact for 0.1 s (piercing-beam.md "Blocking contacts"); enemies are pierced; the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (Nitesco class `0x8250df58`: the beam stop runs on message 1 only, message 2 -> base -> blr; no use-counter points). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x19 -> `0x8250c098(owner, cast point, facing, &offset, type, variant 1, slot)` -> ctor `0x8250c130` (vtable `0x821ee0c0`, the Nitesco beam); object routines = piercing-beam.md tables (FAITHFUL in `CharlottePiercingBeam`).
- [x] 2. Costs and gates: MP 15 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice none (vt+0x45c(3, 0x19) returns 0: no cast voice).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: piercing-beam.md.
- [x] 6. Boxes: piercing-beam.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: piercing-beam.md (built in `CharlottePiercingBeam`).
- [x] 9. Sounds: SE 0xcf at the start; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the beam rides Soma's body centre every frame (no owner removal path: if Soma is gone it keeps its last origin, piercing-beam.md); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S14.
- [x] 12. Render + test: Built 2026-11-21 (SO-S14): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `nova_skeleton`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep of the doc: none; values CONFIRMED from the exe)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `ShotBeam` (see attacks/spell/piercing-beam.md b and glyph/nitesco.md: agrees, no fix; ctor `(owner, Point2, DIR, Vector2 offset, int type, int variant, uint slotkind)` 804 B). `ShotCreate::Soul::CreatePiercingBeam` (244 B) is the soul factory for the same 0x4c8 object with **variant 1** (Learning = 2, `Glyph::CreateNitesco` = 3) = Xenon `0x8250c098` -> ctor `0x8250c130` variant 1, same argument list; the soul-only terms (offset (33 s, -15), glyph row 3 damage without mastery, knock 150, length 60 + 7.5 type) are the shared object's setup read on Xenon. Rule 9 agrees (a breakable enemy shot blocks the beam, as in piercing-beam.md).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (`Soul::CreatePiercingBeam` = variant 1, confirming the variant table of piercing-beam.md); no data / shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item here; the variant-1 table is already corroborated by the piercing-beam audit.

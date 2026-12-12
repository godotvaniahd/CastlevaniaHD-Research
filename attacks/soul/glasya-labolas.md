# Glasya Labolas (soulset row 30, local 0x10)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 30: MP o2a 15, ATK o22 4 .. o24 16, cap o34 3, re-hit o2e 1 f, element o12 1026, knock o10 150. Game text: "Generate poisonous bubbles.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Acidic Bubbles object
Dispatcher `0x82488ae8` case 0x10 -> `0x8248b938` -> emitter `0x824ab048` (0x1ac B; spread `0x821dfbbc` = 15 deg, `+0x17c` = 1). The object is the one of Charlotte's [acidic-bubbles.md](../spell/acidic-bubbles.md), built as `CharlotteAcidBubbles`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: **byte-identical to Charlotte's wrapper `0x8248c6d8`**: the emitter sits on the owner's body centre + (30 d, -5) every frame (the offset is the emitter's own); s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: bubbles by type (`0x824ab1d8`, player owner) 6 / 7 / 7 / 8 / 8 / 10 / 10 / 12 / 12, one each 0.5 / count s; Glasya Labolas cap 3 -> **6 / 7 / 7**.
- **Damage**: the bubble hard-codes category **8 row 5** (Acidic Bubbles): flags 0x80004042, knock 150; owner's mastery; row 5 = 4 / 16, element 1026, re-hit 1 f = the soulset row (4 / 16, o12 1026, o10 150, o2e 1).
- **Object**: acidic-bubbles.md (60 px/s wobble, 1.5 s, scale 0.2 -> 0.5, first hit or a solid tile pops it; jump-through tiles ignored).
- **Breakable enemy shots** (rule 9 reverse): yes: a breakable enemy shot pops the bubble like an enemy (acidic-bubbles.md step 6); the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: the bubble **pops** (`0x821ead10` `0x82498bc8` -> `vt+0x84` `0x824ac178`). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x10 -> `0x8248b938` -> emitter `0x824ab048` (0x1ac B; spread `0x821dfbbc` = 15 deg, `+0x17c` = 1); object routines = acidic-bubbles.md tables (FAITHFUL in `CharlotteAcidBubbles`).
- [x] 2. Costs and gates: MP 15 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..3.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice none (vt+0x45c(3, 0x10) returns 0: no cast voice).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: acidic-bubbles.md.
- [x] 6. Boxes: acidic-bubbles.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: acidic-bubbles.md (built in `CharlotteAcidBubbles`).
- [x] 9. Sounds: SE 0x16a at the emitter, 0x16b at each pop; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the emitter rides Soma's body centre every frame while it emits; the bubbles are free after their spawn; co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S7.
- [x] 12. Render + test: Built 2026-11-21 (SO-S7): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `glasya_labolas`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED / INFERRED item open: the spawn (cast point + (30 d, -5) emitter), counts 6 / 7 / 7, row 5 damage (flags 0x80004042) and bubble pop rules are CONFIRMED and built (`CharlotteAcidBubbles`, SO-S7).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `ShotBubble` (emitter) + `ShotBubbleChild` (bubble) (see spell/acidic-bubbles.md b, CLEAN); the soul reaches them through `ShotCreate::Soul::CreateAcidicBubbles` (592 B), the same classes as Charlotte's spell, which matches the doc (soul = Charlotte's Acidic Bubbles object, byte-identical wrapper). Emitter / bubble overrides (Initialize 220 B, UpdateSerial 656 B, UpdateParallel 384 B; child Initialize 476 B, UpdateParallel 2108 B, OnHitCallback 124 B, OnHitObject 212 B, OnDamage 32 B, SetAttackCollision 540 B) are compared there. Rule 9 (no player break) unchanged: no hurt-rect / `OnHitVictim` override. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `ShotCreate::Soul::CreateAcidicBubbles`, `ShotBubble`, `ShotBubbleChild`; no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item here; the object body is settled in acidic-bubbles.md.

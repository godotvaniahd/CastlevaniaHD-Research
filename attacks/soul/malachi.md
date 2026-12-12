# Malachi (soulset row 29, local 0xf)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 29: MP o2a 20, ATK o22 12 .. o24 72, cap o34 3, re-hit o2e 30 f, element o12 136, knock o10 -200. Game text: "Summon a dark sphere that spews magical energy.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Nightmare object
Dispatcher `0x82488ae8` case 0xf -> `0x824c85c0(obj, 0, 0xf, owner, cast point, facing, type, slot)` (the weapon-type-15 class, vtable `0x821ebc18`). The object is the one of Charlotte's [nightmare.md](../spell/nightmare.md), built as `CharlotteNightmare`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: the ctor itself adds (32 x s, 0) (`0x821bf808` 32), so soul and Nightmare start at the same offset from the cast point; s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: one evil face; no level term.
- **Damage**: the ctor's category / id arguments are **(0, 0xf)** for the soul (Nightmare passes (8, 0)): flags `0x82533088(0, 0xf)` = element o12 136 -> 0x1100, knock -200 -> **0x80021102** (Nightmare: element 128 -> 0x80021002); power `0x82533878(0, 0xf, owner, type)` (12 .. 72); re-hit 30 f.
- **Object**: nightmare.md (scale-in 0.5 s, vx 80 -> 160 px/s for 2 s, slow-down / fade; tile contact or 20 s stop it; emission effects every 0.02 s; pierces enemies).
- **Breakable enemy shots** (rule 9 reverse): as nightmare.md step 6 (shared host contact on breakable shots); the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (shot base contact `0x82534be0` -> `+0x94` = blr `0x825f4170`). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0xf -> `0x824c85c0(obj, 0, 0xf, owner, cast point, facing, type, slot)` (the weapon-type-15 class, vtable `0x821ebc18`); object routines = nightmare.md tables (FAITHFUL in `CharlotteNightmare`).
- [x] 2. Costs and gates: MP 20 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..3.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice vt+0x45c(3, 0xf) = cue 0x23 (`VX_SOM_WAZA16`).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: nightmare.md.
- [x] 6. Boxes: nightmare.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: nightmare.md (built in `CharlotteNightmare`).
- [x] 9. Sounds: cue 0x94 every 0.2 s in states 0 / 1; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S11.
- [x] 12. Render + test: Built 2026-11-21 (SO-S11): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `malachi`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (values CONFIRMED from the exe; no INFERRED item)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_Evil` (see spell/nightmare.md b; the same class Charlotte's Nightmare and the Malachi enemy use; soul passes category 0 id 0xf). Own overrides: Initialize, UpdateSerial, PostInitLoading, UpdateParallel (update `0x824c89c8`), OnHitObject(uchar) (tile), OnShieldHitCallback (slot +0x90); no OnHitCallback / OnDamage: pierces, not breakable (agrees). The one mismatch in nightmare.md b is a Charlotte-side item, not the soul values here.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond spell/nightmare.md c; no shader or data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item in this file; flags 0x80021102 and power rows are Xenon-read.

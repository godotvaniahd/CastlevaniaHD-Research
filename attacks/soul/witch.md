# Witch (soulset row 65, local 0x32)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 65: MP o2a 12, ATK o22 12 .. o24 72, cap o34 9, re-hit o2e 8 f, element o12 64, knock o10 200. Game text: "Manipulate magical energy and launch it at enemies.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Energy Flow object
Dispatcher `0x82488ae8` case 0x32 -> `0x82507830(obj, 0, 0x32, owner, 0, cast point, facing, type)` (the `majo` orb class). The object is the one of Charlotte's [energy-flow.md](../spell/energy-flow.md), built as `CharlotteEnergyFlow`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: the cast point itself, as Charlotte's factory case 20 (`0x82507830(8, 0x14, ..)`); s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: one orb; no level term.
- **Damage**: category / id (0, 0x32) = **this soul row**: element o12 64 -> 0x800, knock +200 -> **0x80000802**, knock 200; power `0x82533878(0, 0x32, owner, type)` (12 .. 72); re-hit 8 f; learning row 20 holds the same values.
- **Object**: energy-flow.md (two counter-turning parts, drift and curl 0.7 s, target pick within 256 px, homing up to 160 px/s, life 2 s, trail sparks).
- **Breakable enemy shots** (rule 9 reverse): as energy-flow.md step 6; the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: the orb is **removed** on the next update (Energy Flow class `0x821edd38` `+0x94` `0x82508500` -> state 2), also on its first enemy (energy-flow.md corrected). Godot: CC-CH-2 / CC-SO-4; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x32 -> `0x82507830(obj, 0, 0x32, owner, 0, cast point, facing, type)` (the `majo` orb class); object routines = energy-flow.md tables (FAITHFUL in `CharlotteEnergyFlow`).
- [x] 2. Costs and gates: MP 12 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice none (vt+0x45c(3, 0x32) returns 0: no cast voice).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: energy-flow.md.
- [x] 6. Boxes: energy-flow.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: energy-flow.md (built in `CharlotteEnergyFlow`).
- [x] 9. Sounds: cue 0x7b; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S13.
- [x] 12. Render + test: Built 2026-11-21 (SO-S13): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `witch`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (every value CONFIRMED from the exe / DLL; the only INFERRED line is a cost cross-check, not a shipped value)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_WitchShot` (the `majo` orb, Charlotte's Energy Flow object = this soul's object; twin already audited in energy-flow.md b): `Initialize`, `PostInitLoading`, `UpdateSerial` (calls `ShotUtility::SearchNearEnemyInit` / `SearchNearEnemy` / `UpdateTargetPosition` = the homing pick), no soul-specific class on PS3; the soul-only parts here are the dispatcher case 0x32 spawn point and the soul-row damage (element 64, knock 200, power 12 .. 72), which are data, not a class. No mismatch (see attacks/spell/energy-flow.md b (TRIAGE 2026-12-11 CLEAN); vtable map + method names, no Ghidra)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (the PS3 class and override names above); no data / shader in this class
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle, no INFERRED item open; name-level matches stay INFERRED and the Xenon values stay CONFIRMED [name-only pairing, no value depends; closed for C.3]

# Moldy Corpse (soulset row 63, local 0x30)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 63: MP o2a 12, ATK o22 7 .. o24 56, cap o34 3, re-hit o2e 15 f, element o12 1024, knock o10 100. Game text: "Fling poisonous spores.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: Charlotte's Poison Spores object
Dispatcher `0x82488ae8` case 0x30 -> ctor `0x824dac28` (0x1ac B) called by the dispatcher itself (case 0x30). The object is the one of Charlotte's [poison-spores.md](../spell/poison-spores.md), built as `CharlottePoisonSpores`; everything not listed below (states, draw, boxes, effects) is read there.

## Soul-specific values
- **Spawn**: **the cast point itself** (no offset; `+0x9e` = type written by the dispatcher); Charlotte's wrapper `0x8248ca80` adds (30 d, -5) (`0x821bfa84`, `0x821f9130`) before the same ctor; s = -1 for facing flag 1, else +1. Cast point = Soma's bullet-soul cast point (body middle `0x82448730`).
- **Count / level terms**: n = 4 / 6 / 8 spores with flag 0 (hurting) for type < 4 / < 8 / else, plus n flag-1 (harmless) spores; Moldy Corpse cap 3 -> types 0..2 -> **4 + 4** at every level.
- **Damage**: the spore hard-codes category **8 row 15** (Poison Spores): flags 0x80004002, knock 100; power `0x82533878(8, 15, owner, type)` (categories 0 / 2 / 8 share the formula with the **owner's** mastery `0x82451ba8`, so for Soma = his soul mastery); row 15 = 7 / 56, element 1024, knock 100, re-hit 15 f: **the same values as the soulset row** (7 / 56, o12 1024, o10 100, o2e 15). The element 0x4000 bit is the poison ailment.
- **Object**: poison-spores.md (spores fan out, fade at rand(100, 200) x 0.1, first enemy hit turns a spore's hit off).
- **Breakable enemy shots** (rule 9 reverse): yes: a spore reacts to a breakable enemy shot as to an enemy (poison-spores.md step 6); the soul objects are player shots, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: the spore goes **harmless, without the push** (`0x824dc050`: the push needs the toucher's owner entity; `vt+0x84` `0x824dc360` hit off). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x30 -> ctor `0x824dac28` (0x1ac B) called by the dispatcher itself (case 0x30); object routines = poison-spores.md tables (FAITHFUL in `CharlottePoisonSpores`).
- [x] 2. Costs and gates: MP 12 at the accept; bullet slots; shared soul cast gates (SOULS.md "B cast in the DLL"); level 1..3.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); cast voice none (vt+0x45c(3, 0x30) returns 0: no cast voice).
- [x] 4. Spawn: as above.
- [x] 5. Object state machine: poison-spores.md.
- [x] 6. Boxes: poison-spores.md step 6 with the flags above.
- [x] 7. Damage: as above.
- [x] 8. Effects and draw: poison-spores.md (built in `CharlottePoisonSpores`).
- [x] 9. Sounds: cue 0x50 at the burst; cast voice above.
- [x] 10. Edge cases: a cut before the push loses the cast (MP paid); the objects do not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; slot key `+0x9f` shared by all objects of one cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S5.
- [x] 12. Render + test: Built 2026-11-21 (SO-S5): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `moldy_corpse`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep of the doc: none; the soul-specific values are CONFIRMED from the exe)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure by vtable map + symbol sizes, no Ghidra; name-level matches stay INFERRED): PS3 `ShotHoshi` (burst) + `ShotHoshiChild` (spore), the same object as Charlotte's Poison Spores (see attacks/spell/poison-spores.md b: agrees, no fix). `ShotCreate::Soul::CreatePoisonPore` (288 B, `(owner, Point2, DIR, int type, uint slot)`) is the soul factory beside `Learning::CreatePoisonPore` and builds the same 0x1ac burst (Xenon ctor `0x824dac28`), so the soul-only terms (spawn at the cast point with no offset, n = 4 / 6 / 8 hurting + n harmless spores by type, cap 3 -> 4 + 4) ride the compared burst `ShotHoshi::Update` (n by the type byte <= 3 / <= 7 / else). Rule 9 agrees: the soul objects are player shots, spores react to breakable enemy shots as in poison-spores.md. [name-only pairing, no value depends; closed for C.3]
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (`Soul::CreatePoisonPore`, `ShotHoshi`, `ShotHoshiChild`), nothing new: no data / shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item here; the soul values (cast point, count, row 15 damage) stay Xenon-CONFIRMED and the PS3 side adds no value source.

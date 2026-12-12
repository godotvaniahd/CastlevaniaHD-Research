# Lerajie (soulset row 64, local 0x31)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 64: MP o2a 12, ATK o22 6 .. o24 48, cap o34 9, re-hit o2e 12 f, element o12 4, knock o10 +150. Game text: "Fire magical bullets that ricochet.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: the Ricochet Rock class
Dispatcher `0x82488ae8` case 0x31 -> `0x82538fc0(obj 0x18c B, category 0, id 0x31, owner, cast point, facing, type, slot kind)` (vtable `0x821ef9b0`): the class of Jonathan's / Simon's **Ricochet Rock** subweapon (which passes category 1, id 4), [ricochet-rock.md](../subweapon/ricochet-rock.md), built as `BelmontRicochet`. The class takes its category / id from the ctor arguments, so the soul gets the soul row.

## Soul values
- **Spawn / flight** (ricochet-rock.md): cast point + (16 forward, -16); 400 px/s at pi/8 below forward; reflects off tiles at 400 px/s (one bounce per 16 px cell, slope normals by tile bits, FACTS "Ricochet Rock"), **SE 0x16** (`SE_SW_JEWEL`) per bounce; a solid object halves and reverses it, hit off, removed; removed at once if spawned inside a floor (`0x82539318`).
- **Life by level** (`0x82539430`, listing: `lbz r11, 0x9e(r3)` = type): harmful while age < **3 + 0.25 x type** s (3.0 at level 1 .. 5.0 at level 9), then a fade with the hit off; ricochet-rock.md gives removal at 4 + 0.25 type s (its "b" is this same type byte).
- **Damage**: category 0 id 0x31 = this soul row: power `0x82533878(0, 0x31, owner, type)` (6 .. 48, soul formula with mastery; no Brilliant Mail term, which is category 1 only); flags `0x82533088(0, 0x31)` = element o12 4 -> 0x80, knock +150 -> **0x80000082**, knock 150; re-hit 12 f; pierces enemies.
- **Trail colour**: the line trail `0x82539488` is blue for category 1 and **red for every other category** (new 0xff3030ff, old 0xff303000; FACTS "Ricochet Rock: line trail"), so the soul's rock trails red.
- **Breakable enemy shots** (rule 9 reverse): the rock pierces and its region runs the shared host contact (breakable shots hit like enemies); a solid object region ends it.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (shot base contact `0x82534be0` -> `+0x94` = blr `0x825f4170`). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x31 -> `0x82538fc0`; init `0x82539218`, spawn check `0x82539318`, life `0x82539430`, trail `0x82539488`, tile `0x825396b0`, solid `0x8253a318` (ricochet-rock.md; FAITHFUL in `BelmontRicochet`).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice (vt+0x45c(3, 0x31) = 0).
- [x] 4. Spawn: cast point + (16 forward, -16), 400 px/s at pi/8 down.
- [x] 5. Object state machine: reflect at 400 px/s, life 3 + 0.25 type s + 0.5 s fade.
- [x] 6. Boxes: the rock frame box (ricochet-rock.md), flags 0x80000082 knock 150; pierces.
- [x] 7. Damage: soul row 64 (6 .. 48), re-hit 12 f.
- [x] 8. Effects and draw: uy00 anim 0, red line trail (category != 1).
- [x] 9. Sounds: SE 0x16 per bounce.
- [x] 10. Edge cases: spawned inside a floor -> removed at once (no damage); independent of Soma after the push; one per cast.
- [x] 11. Docs: FACTS "Lerajie / Persephone souls" line (2026-11-21); build item SO-E5.
- [x] 12. Render + test: Built 2026-11-21 (SO-E5): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `lerajie`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (values CONFIRMED from the exe; no INFERRED item)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_RicochetRock` (the Ricochet Rock subweapon class, ricochet-rock.md; the soul passes category 0 id 0x31 to the same class). Own overrides: Initialize, UpdateSerial, PostInitLoading, UpdateParallel (flight / life / trail), OnHitObject(uchar) (= tile reflect `0x825396b0`), OnShieldHitCallback (= solid / guard slot `0x8253a318`); no OnHitCallback / OnDamage override: the rock pierces enemies and is not breakable (agrees with the shipped pierce and the rule 9 line).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: the soul reuses the subweapon class; names already match ricochet-rock.md, no shader or data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item; life 3 + 0.25 x type, red trail (category != 1) and flags are Xenon-read.

# Frozen Shade (soulset row 55, local 0x28)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 55: MP o2a 15, ATK o22 6 .. o24 24, cap o34 **1**, re-hit o2e 1 f, element o12 20, knock o10 +200. Game text: "Shoot pillars of ice.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: the Ice Needle object
Dispatcher `0x82488ae8` case 0x28 -> `0x8248bf68(owner, cast point, facing flag, type, slot kind)` -> spawner `0x824cfba0` (0x188 B) with ring offset (**22** x s, **-5**) (`0x821c20a0` = 22, `0x821f9130` = -5; s = -1 for facing flag 1, else +1). Charlotte's spell 7 Ice Needle uses the twin wrapper `0x8248c830`, identical except the offset x = 30 (`0x821bfa84`). Everything else (4 needles at 0.26 / 0.52 / 0.79 / 1.05 s, ring 2.75 s around body centre + offset refreshed every frame, back-off, 800 px/s flight, frost crystals that stay, SE 0x1f3 / 0x1f4 / 0x17c, boxes) is [ice-needle.md](../spell/ice-needle.md), built as `CharlotteIceNeedle`. The needle (`0x824cfe48` -> setup `0x824cff68`) takes flags, power and re-hit from **this soul row** for every owner: `0x82533088(0, 0x28)` = element o12 20 -> 0x280, knock +200 -> **0x80000282**; power `0x82533878(0, 0x28, owner, type)`; re-hit `0x82533c60(0, 0x28)` = 1 f.

- **Candle contact (2026-11-23, CONFIRMED)**: the needle **shatters** (Ice Needle `0x82498bc8` -> `vt+0x84` `0x824d0ce0`: SE 0x17c, state 3). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x28 -> `0x8248bf68` -> `0x824cfba0` (spawner), needle `0x824cfe48`, crystal `0x824d0f98` (ice-needle.md tables; FAITHFUL in `CharlotteIceNeedle`).
- [x] 2. Costs and gates: MP 15; bullet slots; shared soul cast gates; cap 1 (type 0).
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s); cast voice vt+0x45c(3, 0x28) = cue 0x25 (`VX_SOM_WAZA18`, `SomaSoulAttack.CAST_VOICE`).
- [x] 4. Spawn: one spawner at the cast point; ring centre = owner body centre + (22 s, -5) every frame (so the ring follows Soma).
- [x] 5. Object state machine: ice-needle.md (4 needles, ring, back-off, flight 800 px/s, tile end, 10 s fade).
- [x] 6. Boxes: needle frame boxes (ice-needle.md step 6), flags 0x80000282 knock 200; breakable enemy shots: the needle contact reacts to them as to enemies (CH-R9 rule, ice-needle.md); the needles are player shots.
- [x] 7. Damage: soul row 55, type 0: 6 + INT term per needle; re-hit 1 f (the slot key `+0x9f` is shared by the 4 needles: a needle that hits a target blocks its siblings only for 1 frame).
- [x] 8. Effects and draw: ice-needle.md (ring look, frost crystals that fade within 0.28 to 0.64 s, IN-T3).
- [x] 9. Sounds: SE 0x1f3 / 0x1f4 / 0x17c (ice-needle.md); voice cue 0x25.
- [x] 10. Edge cases: the ring follows the owner's body centre (`0x824d01c8`); if Soma dies the needles keep their last centre (no owner removal path); cut before the push loses the cast (MP paid).
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" (2026-11-21); build item SO-S2.
- [x] 12. Render + test: Built 2026-11-21 (SO-S2): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `frozen_shade`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (CONFIRMED from the exe 2026-11-21; the needle object itself is in ice-needle.md)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `ShotFreeze` (spawner) + `ShotFreezeChild` (needle) built by `ShotCreate::Soul::CreateIceNeedle` (412 B; the twin entry of `ShotCreate::Learning::CreateIceNeedle` for Charlotte's spell 7), see spell/ice-needle.md b (agrees, no mismatch): `ShotFreeze::Update` 580 B = spawner update `0x824cfd00` (4 needles), `ShotFreezeChild::UpdateParallel` 3636 B = needle update `0x824d0388`, `OnHitObject` = tile `0x824d0c68`, `OnDamage` = `0x824d0ce0` (the candle shatter), `AddEffect` = the frost crystal. The soul differences (ring offset (22 s, -5) vs 30, the soul-row flags 0x80000282 / power / re-hit 1 f) sit in the entry wrapper / table, Xenon-CONFIRMED
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond ice-needle.md c: classes already recorded there
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item open

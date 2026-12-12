# Fire Demon (soulset row 54, local 0x27)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 54: MP o2a 15, ATK o22 16 .. o24 96, cap o34 **1**, re-hit o2e 15 f (0.250 s), element o0e 12, knock o10 -300, o12 8. Game text: "Shoot devastating fireballs.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: the Flame Shot object
The soul and Charlotte's spell 11 Flame Shot build **the same object** through the same helper: dispatcher `0x82488ae8` case 0x27 -> `0x8248c068(owner, cast point, facing flag, type, slot kind)`; Charlotte's wrapper `0x8248cc58` only adds (22 dir, +8) to her cast point and then calls the same `0x8248c068`. Everything about the object (class `0x824ca6a0`, vtable `0x821ebda0`, fly `0x824cb050`, trails, start ring, glow lens, end bursts, contact end, box, flags, sounds) is in [flame-shot.md](../spell/flame-shot.md) and is built as `CharlotteFlameShot`; the damage there already reads **this** soul row (`0x824ca6a0` sets power / flags / re-hit from category 0 id 0x27 for every owner).

## Soul-specific values
- **Spawn** (`0x8248c068`): position = cast point + (**17** x s, **-14**) (`0x821bd490` = 17, `0x821f96d0` = -14), s = -1 when the facing flag is 1 else +1; heading (s, 0) (flag 0 = right, `0x821030c8` -1 / `0x82102fdc` +1). Charlotte's total (39, -6) = (22 + 17, 8 - 14) checks out against flame-shot.md. Allocation 0x19c B. One fireball per cast (no count term; cap 1 = level 1 only).
- **Cast point**: Soma's bullet-soul cast (SOULS.md "B cast in the DLL"): anim 0xef stand / 0xf0 air, shot pushed once the state time reaches 0.1835 s; cast point = body middle `0x82448730` (as for the built souls).
- **Cast voice**: dllSoma vt+0x45c(3, 0x27) = cue 0x24 (`VX_SOM_WAZA17`; soma.md routines table), already in `SomaSoulAttack.CAST_VOICE`.
- **Damage**: soul formula `0x82533878(0, 0x27, owner, type)`; cap 1 keeps type 0: d = 16 (+ (d/64 + 0.25) x INT). Flags `0x82533088(0, 0x27)`: element 8, knock -300 -> **0x80020102**, knock 300 (flame-shot.md "Cull" / "Hit flags"). Re-hit 15 f; but the flame ends on its first contact, so it hits once.
- **Breakable enemy shots** (rule 9, reverse): yes: the hurt-box contact `0x824cad10` ends the flame on a breakable enemy shot as on an enemy (flame-shot.md step 6); the soul object itself is a player shot, not breakable.

- **Candle contact (2026-11-23, CONFIRMED)**: the flame **ends** (`0x82484918` -> `vt+0x80` `0x824cad08` -> `0x824cad10`). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: dispatcher case 0x27 -> `0x8248c068` -> `0x824ca6a0`; object routines = flame-shot.md "Table rows" / "Cull" (FAITHFUL in `CharlotteFlameShot`).
- [x] 2. Costs and gates: MP 15 paid at the accept (`0x82450c88`); bullet slots B / Up / Side / Down; the shared soul cast gates (SOULS.md "B cast in the DLL"); cap 1.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s, cuts); voice cue 0x24.
- [x] 4. Spawn: cast point + (17 s, -14), heading (s, 0), one object.
- [x] 5. Object state machine: flame-shot.md (scale 0 -> 1 in 0.3 s, v += heading x 600 dt up to 400 px/s, ends on tile / guard / hurt-box contact, removed 1 s later; 60 s shared shot age).
- [x] 6. Boxes: square half 15 x scale (`0x824cadb0`), flags 0x80020102 knock 300; ends on breakable enemy shots too.
- [x] 7. Damage: soul row 54 / local 0x27, type 0: 16 + INT term; re-hit 15 f.
- [x] 8. Effects and draw: flame-shot.md (trails, start ring, glow lens, end bursts; all built in `CharlotteFlameShot`).
- [x] 9. Sounds: cue 0x39 at the launch, 0xab at the end (flame-shot.md); cast voice 0x24.
- [x] 10. Edge cases: a cut before the push loses the shot (MP paid); the flame does not depend on Soma after the push (no owner removal path, DLC_ENEMIES.md "Owner point"); co-op: per-player re-hit lists; one per cast.
- [x] 11. Docs: FACTS "Soul classes shared with Charlotte's spells" line (2026-11-21); build item SO-S1.
- [x] 12. Render + test: Built 2026-11-21 (SO-S1): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `fire_demon`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (CONFIRMED from the exe; the 10 s Godot cull vs the 60 s shot age is tracked in flame-shot.md DS-C1)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `ShotFrameShot` (see spell/flame-shot.md b, CLEAN) built by `ShotCreate::Soul::CreateFrameShot` (416 B, beside `Learning::CreateFrameShot` for Charlotte's spell) and by the enemy `Frdm` (the Fire Demon: `Frdm::UpdateParallel` builds `ShotFrameShot` + `Fire()`), the same object for every owner as the Xenon `0x8248c068` -> `0x824ca6a0`. Compared there: `Initialize` / `Terminate` / `PostInitLoading` / `UpdateParallel` / `SetAttackCollision` / `OnHitObject` / `OnHitShild` / `OnHitVictim` overrides and the `TaskShot` 3916 B / `TaskExplosion` 1148 B states. Only the soul-specific spawn offset (17 s, -14), the cast point and the soul row sit outside the object (player DLL / table side, Xenon-CONFIRMED)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond flame-shot.md c: the object names are already recorded there; the soul adds only `ShotCreate::Soul::CreateFrameShot` (type byte, owner) as the entry name
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item open here; the spell doc d lists the flame effects as already CONFIRMED from the Xenon listing

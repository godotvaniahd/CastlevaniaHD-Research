# Fireball (Charlotte spell 8)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 8 | **Fireball** | 8 | 7/56 | 1 | `0x8248d238` -> Bone Pillar fireball class (vtable `0x821ec4e0`) | **built** |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 8 Fireball | `0x8248d238` -> Bone Pillar fireball | `CharlotteFireball` | F; tile probe I |

## Facts (verbatim)
- **Fireball** (`CharlotteFireball`, CONFIRMED): the Bone Pillar's shot (the previous "stationary effect" reading was the decompile hiding the velocity: state 0 stores (300 x dir, 0)). Sprite `honeb` anim 5, cue
  SE_EN_HONEBASHIRA_KAENDAN, spawn cast point + (25 dir, 0), fire trail every 0.1 s (EFFECTS.md "Fire trail": 2 flame blobs per 0.1 s, `FxBlob.fire_trail`; replaced the HitSpark stand-in 2026-10-31), 10 s life, **the first hit (enemy hurt box, guard box) or a tile stops it** (slots +0x6c / +0x7c / +0x80 / +0x84 are all `0x824da878`: velocity 0, fade 8 / s). Damage (8, 8).
  The enemy-side `EnemyFireball` should vanish on the player the same way (it flies through; roadmap note).
- **Draws and hit effects shared with the Bone Pillar's fireball (2026-11-08, [honeb.md](../../enemies/honeb.md) "Fireball"):** the class draw `0x824da8e8` does not look at the owner: anim 5 twice at depth 10065.5 / 10131.1 (layer 3, behind every player, Charlotte included; Godot `DrawOrder.ENEMY_FIRE`, was WEAPON = in front), the optcam glow object `0x821eb500` (amount 1, power 1, additive, scale 1.5, layer 5), and the hit / tile slot `0x824da878` spawns a fire trail + one layer-5 flame. Godot: `EnemyFireball.build_draws` / `break_effects` used by `CharlotteFireball`.

- **Box and tile probe** (Opus 2026-11-18): the class region slot 30 is the shared frame-box region `0x824844b8`: every shown part registers every box of its current OPD frame, taken through `0x823d34e0` (box minus the frame pivot, mirrored with the part flip) **without scale or rotation** (the scaled path `0x823d3700` runs only when `+0x15a` is set, and no Charlotte class writes `+0x15a`: capstone scan of `0x82480000..0x82580000` finds writes only in `0x82481f30` (base), `0x8249230c`, `0x8252a99c`, `0x8252ddd0`) (frames 17..20 as built). The tile probe of the shared step is position + `+0x34 / +0x38`, and the fireball class never writes those (scan of `0x824da000..0x824daa00`), so the probe is the **object point** (base default zero vector `0x82931ac0`) (FI-T1); the class's own state 1 removes it after **10 s** (`0x82103b00`, update `0x824da3b0`).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 8 (FACTS "Attack-info builder"): o0c 8, o08 200 -> **0x80000102**, knock |o08| = 200. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84); Godot runs it for Charlotte too since CH-R9 built 2026-11-18 (`CharacterSpells.hit_bones` -> `on_hit` for `CharlotteSpellObj`, charlotte.md line 231) and CC-CH-1 built 2026-11-27 (candle burst). (The old "only Yoko / Shanoa" wording predated those.)

- **Candle contact (2026-11-23, CONFIRMED)**: the fireball **bursts** (`vt+0x80` `0x824da8e0` -> `0x824da878`: state 2). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. (frame boxes unscaled / unrotated, read 2026-11-18)
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (2026-11-21 audit): the Bone Pillar fireball draws: anim 5 twice (alpha x 0.8), optcam glow `0x821eb500` (amount 1, power 1, additive, 1.5x), fire trail 2 blobs / 0.1 s, hit / wall effects (`EnemyFireball.build_draws` / `break_effects`, honeb.md, built).
- [x] 9. Sounds (2026-11-21 audit): cue `SE_EN_HONEBASHIRA_KAENDAN` at the launch (`charlotte_fireball.gd` CUE); cast voice `VX_CHA_WAZA19` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED / GAP items here listed, each with what we shipped (no literal INFERRED / INFERRED tag in the body; these are the open ones):
    - FI-T1 tile probe (table status "I"): shipped = the object point (base zero vector); the class never writes +0x34 / +0x38.
    - CH-F1 hit flags / knock: shipped = no `hit_flags` / `knock_speed` meta on Charlotte objects; exe builder 0x80000102, knock 200.
    - CH-R9 contact reaction: shipped = Godot calls vt+0x80 / 0x84 only for Yoko / Shanoa (line 26); line 28 CC-CH-1 says the candle burst is CONFIRMED, so recheck.
    - EnemyFireball (enemy side): shipped = flies through the player; the exe-side vanish on hit is a roadmap note (line 18).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees (2026-12-11, vtable map + symbol sizes only, no Ghidra): PS3 `HonebFire` (`_ZTV9HonebFire`, `Shot` subclass) has 10 own overrides: ~HonebFire, Initialize (= Xenon setup `0x824da258`), Terminate, Draw (= `0x824da8e8`, 816 B), PostInitLoading, UpdateParallel (1500 B = update `0x824da3b0`, states 0 / 1 / 2 / 3), and four hit slots OnHitObject / OnHitShild / OnHitVictim / OnDamage, **each 400 B** = our four slots +0x6c / +0x7c / +0x80 / +0x84 all `0x824da878` (tile, guard, victim, damage -> state 2, velocity 0, no more hit region); everything else is base `Shot::` (PreUpdate, UpdateSerial, PostUpdate, OnHitCallback*), matching the shared base shot. Effect children: `NSShotHonebFire::AddFire` / `AddFireChild` / `AddSparkChild` = exactly three effect routines, as the Xenon class has three (fire trail `0x824d9eb0`, p_com00 flame factory `0x824d9fc8`, burst emitter `0x824da0a8`). Question "does a separate SPARK child exist that we skip?": no, our build already spawns the burst-emitter flame (`EnemyFireball.break_effects`: `FxBlob.fire_trail` + `FxBurst` of one layer-5 flame, used by `CharlotteFireball._hit_slot`), which is the only candidate for AddSparkChild; Xenon-to-PS3 pairing of the three by count, not by body (INFERRED, bodies not read). The apparent CH-R9 vs CC-CH-1 contradiction is STALE text: line 26 (2026-11-17) predates CH-R9 built 2026-11-18 (`CharacterSpells.hit_bones` calls `on_hit` for `CharlotteSpellObj`, charlotte.md line 231) and CC-CH-1 built 2026-11-27 (`CharlotteFireball.on_hit` -> `_hit_slot`, `candle_contact_charlotte_test`): both agree with the PS3 four-identical-hit-slots shape; no fix to the build (line 26 wording to be corrected in a docs pass).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: the class name `HonebFire` (Xenon "honeb" shot `0x821ec4e0`), the shared Bone Pillar family (`HoneB`, `HonebTower`), and the effect names AddFire / AddFireChild / AddSparkChild for the three Xenon effect routines. Possible follow-up (Ghidra, not run here): AddFire's args (Point2&, float, int, float) vs our trail offset 20 px / 2 blobs, and the PS3 `UpdateParallel` trail interval vs 0.1 s; both already CONFIRMED from the Xenon decompile, so a cross-check only. No shader / compiled data: the optcam glow is already read from the Xenon exe.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled, none can be: FI-T1 (tile probe = object point; the probe is in base `Shot` / `0x824823a0`, which the demo names but does not read for us without Ghidra; `HonebFire` has no tile-probe override); CH-F1 (hit flags / knock come from the attack-info builder `0x82533088`, outside `HonebFire`, so a Charlotte-side table with no PS3 class); EnemyFireball vanish-on-player (needs the Xenon enemy-side hit path, a RE question, not a demo one; the four identical hit slots only confirm the shot-side reaction); CH-R9 / CC-CH-1 resolved as stale text (above); "300 = px/s" and "part 0 = skull origin" stay INFERRED (units / part origin are not names).

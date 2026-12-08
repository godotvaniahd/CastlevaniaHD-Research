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
Builder `0x82533088` for category 8 row 8 (FACTS "Attack-info builder"): o0c 8, o08 200 -> **0x80000102**, knock |o08| = 200. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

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
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

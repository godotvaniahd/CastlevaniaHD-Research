# Skeleton (Soma bullet soul, local 0x17)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Skeleton (0x17) | dispatcher case -> `0x8248bbe0`; ctor `0x8249dc40`, init `0x8249dd88`, update = enemy bone; hit vt+0x2c / 0x80 stub `0x825f4170` | `SomaSoulShot` | F; boxes = OPD frame 0x11 + tier quads (read 2026-11-22, SO-P5-7) |

## Tick-box notes (source copy)
- Skeleton, Axe Knight, Merman, Sniper, Fleaman, Spittle Bone, Une: [x] 1 routines [x] 2 costs / gates [x] 3 cast state [x] 4 spawn [x] 5 object state machine [x] 6 boxes (breakable by the player: no, they are the player's shots; enemy shots that hit them: bone / axe / flea / flames / water pass through, the arrow is knocked away, SOULS.md "Hits of soul shots") [x] 7 damage (`0x82533878`) [x] 8 effects / draw (Fleaman burn, Merman water look, Une puff: read 2026-11-21 gap pass 2, built SO-G9; each soul's own checklist below) [x] 9 sounds (the cast pushes no SE: 0x186 belongs to the co-op combo Enter `0x830a9eb8`, the cast plays the voice vt+0x45c(3, soul) (soma.md step 9; summary line corrected 2026-11-22); per-soul cues from the objects: Spittle 0x6c, Une 0x99 / 0x38, Sniper 0x5a, Fleaman 0x9a / 0xab, Merman 0x9b) [~] 10 edge cases (above) [x] 11 docs [x] 12 test yes (`soul_fire_ch1_test`, `soul_fire_test`, `soma_souls_test`, `attack_spam_test`); render of the shot souls still open (`soma_souls_render` covers Bat / Ghost / Gergoth).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x821ea5f0` `0x8249e568`: message 2 -> base -> `vt+0x80` blr). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: the enemy bone class unchanged (spin, bounce, fade 2 per update after a contact; `EnemyBone`, built); no effect object in the class code (gap pass 2 scan, 2026-11-21).
- [x] 9. Sounds: `SE_EN_SKELTON_NAGE` at launch (bone state 0, `0x8249dfd0`, by cue name; `EnemyBone._ready`), bounce cue as the enemy bone; the cast pushes no SE (soma.md step 9).
- [x] 10. Edge cases: no owner read after the launch; enemies do not stop it (vt+0x80 stub); co-op: one bone per cast per player.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED hits only checklist step 1 / 11 wording; boxes read 2026-11-22 SO-P5-7)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `SkeltonBone` (see enemies/ya_skl.md b; the soul uses the enemy bone class `0x8249dc40`, vtable `0x821ea5f0`): PreUpdate / UpdateParallel (spin, gravity) / OnHitObject (bounce) / OnHitCallback (hit by a player) / SetAttackCollision (quad boxes) / OnHitShild = Xenon +0x10 / +0x68 / +0x6c / +0x30 / +0x78 / +0x7c; no `OnDamage` on the bone, so only the OnHitCallback path (rule 9 per ya_skl.md); the ya_skl audit fixes `PS3-ya_skl-1` / `-2` (additive p_com00 bursts) concern the enemy body, not the soul shot; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `SkeltonBone` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 38 | Skeleton | bullet | 12 | 6 | 48 | 9 | 2 |
| 39 | Skeleton Gunman | bullet | 8 | 9 | 72 | 9 | 1 |

| soul (id, case) | enemies | MP | effect (class) | status |
|---|---|---|---|---|
| Skeleton (38, 0x17) | 36 | 12 | bone, bone class with player tiers (`soma_soul_shot.gd`) | built; passes through (CONFIRMED); boxes = the OPD boxes of frame 0x11 + tier (17: (-6, -2, 4, 4) + (2, -2, 4, 4); 18: (-9, -3, 6, 6) + (3, -3, 6, 6); 19: (-15, -5, 12, 12) + (5, -5, 12, 12)), mirrored by the part flip (box getter vt+0x84) and turned with the bone angle as quads (vt+0x78 `0x8249ea50`); read 2026-11-22, the build's centres +-4 for every tier are wrong for tiers 1 / 2 and unturned (SO-P5-7) |

| point | exe / data (ours) | fan | result |
|---|---|---|---|
| Skeleton MP | o2a 12 (V-OBSERVED 12) | 5 | fan wrong |


# Merman (Soma bullet soul, local 0x22)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Merman (0x22) | holder (state 0 until released), `0x824f66c0` follow, shot update `0x824f7588` | `SomaSoulMerman` | F; water look I |

## Tick-box notes (source copy)
- Skeleton, Axe Knight, Merman, Sniper, Fleaman, Spittle Bone, Une: [x] 1 routines [x] 2 costs / gates [x] 3 cast state [x] 4 spawn [x] 5 object state machine [x] 6 boxes (breakable by the player: no, they are the player's shots; enemy shots that hit them: bone / axe / flea / flames / water pass through, the arrow is knocked away, SOULS.md "Hits of soul shots") [x] 7 damage (`0x82533878`) [x] 8 effects / draw (Fleaman burn, Merman water look, Une puff: read 2026-11-21 gap pass 2, built SO-G9; each soul's own checklist below) [x] 9 sounds (the cast pushes no SE: 0x186 belongs to the co-op combo Enter `0x830a9eb8`, the cast plays the voice vt+0x45c(3, soul) (soma.md step 9; summary line corrected 2026-11-22); per-soul cues from the objects: Spittle 0x6c, Une 0x99 / 0x38, Sniper 0x5a, Fleaman 0x9a / 0xab, Merman 0x9b) [~] 10 edge cases (above) [x] 11 docs [x] 12 test yes (`soul_fire_ch1_test`, `soul_fire_test`, `soma_souls_test`, `attack_spam_test`); render of the shot souls still open (`soma_souls_render` covers Bat / Ghost / Gergoth).

- **Candle contact (2026-11-23, CONFIRMED)**: the water shot is **removed** (`0x821ed440` `+0x94` `0x8249c280`: `+0x17` = 1), as on an enemy. Godot: CC-SO-3 (`SoulWater.on_hit`); [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: the enemy holder glow + release swell / fade, one droplet blob per shot, the enemy shot look (read 2026-11-21, gap pass 2; build SO-G9). **Built 2026-11-21 (SO-G9d, `soma_souls_g7_test`).**
- [x] 9. Sounds: SE 0x9b per shot (holder); the cast pushes no SE (soma.md step 9).
- [x] 10. Edge cases: a cut cast releases the holder early (fewer shots); the holder follows the cast point while held; each shot ends on its first enemy / guard / tile contact; 20 s cap on an unreleased holder; co-op: one holder per player.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open: the one INFERRED text (build's 'passes through enemies') was already corrected in the body (water shot is removed on contact, CONFIRMED); tick line 11 is the template wording
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_SplashNeedle` (holder) + `CShot_SplashNeedle_Needle` (the shots), spawned by `StdEnemy_Merman::Update` (`CShot_SplashNeedle::Create`) (see enemies/fm68.md b; the soul runs the enemy's holder and shot classes unchanged). Holder overrides Initialize, UpdateSerial, Draw (the water glow, no sprite), PostInitLoading, UpdateParallel (held follow, release, 20 s cap); needle overrides Initialize, UpdateSerial, Draw, PostInitLoading, UpdateParallel, OnHitObject(uchar) (= tile slot +0x6c), SetAttackCollision, OnShieldHitCallback (= guard slot +0x90), OnNoneShieldHitCallback (= enemy body slot +0x94): the three slots all = `0x8249c280` removal, agrees with 'removed on contact, hits one enemy'.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond enemies/fm68.md c; no shader or data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item left open.

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 49 | Merman | bullet | 15 | 4 | 32 | 3 | 4 |

| soul (id, case) | enemies | MP | effect (class) | status |
|---|---|---|---|---|
| Merman (49, 0x22) | 6 | 15 | spit holder 0x824f6388 + water shots (`soma_soul_merman.gd`) | built; 4 shots (released at the cast anim end, trigger read 2026-11-22: SOULS.md "B cast in the DLL" End) |

| point | exe / data (ours) | fan | result |
|---|---|---|---|
| Merman shot count | 4 at every level: holder every 0.24 s, released at the end of the 59-tick cast ("B cast in the DLL"; the holder has no level term) | 1 / 3 / 5 shots by level 1-4 / 5-8 / 9, 0.15 s apart | differ: exe kept (V check listed) |

## Facts (verbatim)
- **Merman**: as above (4 shots; box half-height 1 + 0.2 type; the holder follows Soma's cast point while held, `0x824f66c0`). A cast cut early (back-dash, hurt; landing in the air) releases the holder early: fewer shots. **Gap pass 2 (2026-11-21, Opus, CONFIRMED)**: the soul runs the enemy's holder and shot classes unchanged, so its look is the enemy's ([fm68.md](../../enemies/fm68.md) "Shot (spit)", built in `EnemyMermanHolder` / `EnemyMermanShot`): the holder draws the round water glow (no sprite) while held, and after the release (holder vt+0x68 `0x824f6ad8`) it swells (s += 1.5 dt) and fades (alpha -= 3 dt, pulse frand(0.8, 1.2)) before it is removed; every shot also makes one droplet blob (`0x824970a0`, velocity (+-frand(2, 5), frand(0, 1)), scale 0.7, `+0xbc` 0.1, colour 0x4080ffff) and **SE 0x9b**; the holder is removed after **20 s** if never released. **The water shot is removed on contact** (shot vtable `0x821ed440`: slots +0x6c tile, +0x90 guard region and +0x94 enemy body all = `0x8249c280`, removal flag `+0x17` = 1; FACTS "Shot contact event"): each shot hits **one** enemy once and stops at walls; it does not pass through (the build's "passes through enemies" was INFERRED and is wrong).


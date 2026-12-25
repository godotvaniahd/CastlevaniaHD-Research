# Spittle Bone (Soma bullet soul, local 0xb)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| Spittle Bone (0xb) | skull `0x82546448`, flame `0x82546bc8` | `SomaSoulSpittle` | F; pictures corrected 2026-12-25 (skull = p_es00 frame 0 turned with the swing, flames animated and additive); left-facing point mirror to check |

## Tick-box notes (source copy)
- Skeleton, Axe Knight, Merman, Sniper, Fleaman, Spittle Bone, Une: [x] 1 routines [x] 2 costs / gates [x] 3 cast state [x] 4 spawn [x] 5 object state machine [x] 6 boxes (breakable by the player: no, they are the player's shots; enemy shots that hit them: bone / axe / flea / flames / water pass through, the arrow is knocked away, SOULS.md "Hits of soul shots") [x] 7 damage (`0x82533878`) [x] 8 effects / draw (Fleaman burn, Merman water look, Une puff: read 2026-11-21 gap pass 2, built SO-G9; each soul's own checklist below) [x] 9 sounds (the cast pushes no SE: 0x186 belongs to the co-op combo Enter `0x830a9eb8`, the cast plays the voice vt+0x45c(3, soul) (soma.md step 9; summary line corrected 2026-11-22); per-soul cues from the objects: Spittle 0x6c, Une 0x99 / 0x38, Sniper 0x5a, Fleaman 0x9a / 0xab, Merman 0x9b) [~] 10 edge cases (above) [x] 11 docs [x] 12 test yes (`soul_fire_ch1_test`, `soul_fire_test`, `soma_souls_test`, `attack_spam_test`); render of the shot souls still open (`soma_souls_render` covers Bat / Ghost / Gergoth).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (shot base contact `0x82534be0` -> `+0x94` = blr `0x825f4170`). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: skull p_es00 + flames p_com00 anim 5 (above); no other effect object in the class code `0x82546168..0x82547070` (gap pass 2 scan, 2026-11-21).
- [x] 9. Sounds: SE 0x6c every 0.12 s from the skull (`0x82546ad8`); the cast pushes no SE (soma.md step 9).
- [x] 10. Edge cases: the skull follows Soma's cast point while the owner lookup (`0x8245cd58`) succeeds, else it keeps its last place; flames are independent once made; co-op: one skull per cast per player.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds only this box's own text); all values Xenon-CONFIRMED
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_SpittleBone / CShot_SpittleBoneFire` (see enemies/boosk.md b); `CShot_SpittleBone` = the skull emitter (`0x82546448`), `CShot_SpittleBoneFire` = the flame particle (`0x82546bc8`), player-shot base `CShot_PlayerShot::PreUpdate`; same two classes Boosk audited as agrees
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `CShot_SpittleBone`, `CShot_SpittleBoneFire` names; no data or shader
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; names confirm structure only

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| id | name | type | MP | ATK lv1 | ATK max | max lv | drop o2c |
|---|---|---|---|---|---|---|---|
| 25 | Spittle Bone | bullet | 12 | 5 | 40 | 3 | 4 |

| soul (id, case) | enemies | MP | effect (class) | status |
|---|---|---|---|---|
| Spittle Bone (25, 0xb) | 21 | 12 | skull 0x82546448 + flames 0x82546bc8 (`soma_soul_spittle.gd`) | built |

## Facts (verbatim)
- **Spittle Bone**: skull `0x82546448` (harmless, p_es00) at (cast.x + 25 s sin(a/2), cast.y - 14), following Soma; a += 2 pi 1.7 per second (static init `0x82852c80`), gone at a > 2 pi (0.588 s); a flame every 0.02 s (17 at 60 fps), SE 0x6c every 0.12 s. Flame `0x82546bc8` (p_com00 anim 5): angle c = a + pi facing left, -a facing right; pos skull + 30 (cos c, sin c), v = 30 (cos b, sin b) (sine and cosine were swapped until 2026-12-25) with b = c - pi/8, no gravity, life frand(1.6, 2.0) + 0.1 type, harmful for the first 80 %, box 8x8. The facing-left formula is a point mirror in the code (V check).


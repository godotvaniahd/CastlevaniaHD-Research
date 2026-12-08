# Energy Flow (Charlotte spell 20)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 20 | Energy Flow | 12 | 12/72 | 8 | `0x82507830(8, 0x14)` | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 20 | Energy Flow | `821edd38` | **built**, section 3c (the witch orb class) |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 20 Energy Flow | `0x82507830(8, 0x14)`, update `0x82508138` | `CharlotteEnergyFlow` | F; pick rule / target point I, trail N |

## Facts (verbatim)
- **Energy Flow** (`CharlotteEnergyFlow`, the witch `majo` orb class): factory case 20: `0x82507830(8, 0x14, ..)` at the cast point, `p_majo.opd` frame 0 on two counter-turning parts (+-2.4 pi rad/s), cue 0x7b, life 2 s. Update `0x82508138`: state 0: angle a from 3 pi / 2, a -= pi dt, v = (f sin a, cos a) x 60 (listing `0x82508424`, row 17 audit): it drifts back, rises and curls forward over the caster (0.7 s); at a < 0.8 pi: target pick (an enemy within 256 px, `0x82533fa0`), state 1: speed +100 / s up to 160, steering weight w from 0.1 (+0.2 / s) while < 0.3: heading = normalize(lerp(heading, to target, w)) (`0x82534650`); trail every 0.1 s (not built). Box 16 x 16 (`0x82507ee8`); passes walls (no push-out); ~~and enemies (stubs)~~ **corrected 2026-11-23 (CONFIRMED)**: the orb class `0x821edd38` has `+0x90` = `+0x94` = `0x82508500` (state `+0x198` = 2; update `0x82508138` state 2 sets `+0x17` = 1), so it is **removed after its first enemy body, candle or guard contact**: build CC-CH-2 (characters/charlotte.md). Pick rule = the 16 px search rings (EF-P1, FACTS "Search-circle target pick") and target point = enemy x, y + mid-y of box 0 (EF-T1): both CONFIRMED, see below (the old "nearest" / "first hurt box centre" guesses were wrong).

## Exe read (Opus 2026-11-18; CONFIRMED)
- **Target pick** (`0x82533fa0` + `0x82534460`, range 256): the finder registers query circles (region class `0x821e1934`, type 2) about the given point with radius **16, 32, 48, ... 256** (16 x k for k = 1 .. range / 16, plus one of radius = range when it is not a multiple of 16), on the side mask of the owner (player: 0x80000000, or 0x40000000 in PvP / for a skeleton-state owner), and the picker walks them **smallest first** and returns the first object whose region answers the query mask **0x40000008** (enemy hurt boxes; 0x4000000a in Survival, play mode word `+0xfb8` == 2) inside that circle. So the target is the enemy whose hurt box comes nearest, at 16 px resolution (ties inside one ring: the region list order). Build EF-P1.
- Target point of the steering: the enemy aim point `+0xf37c / +0xf380` (read 2026-11-22, writer = the enemy base update `0x82240cb0`; rule and the remaining gap AL-T2 in [summon-spirit.md](summon-spirit.md) "Aim point"); built as EF-T1.

## Exe read 2026-11-19 (Opus): target point and trail (CONFIRMED code)
- **Target point** (`0x82507da8`, every update before the steer `0x82534650(out, orb point, +0x19c, heading, w)`; `0x82534650` itself is the generic lerp-normalize steer and takes the point as given): target handle `+0x1a4`; player-owned orb (`+0x188` != 0): an **enemy** target (object flag bit 2) gives its **aim point** `+0xf37c` / `+0xf380`; a player target (flag bit 1) and every target of an enemy-owned orb (the Witch) give the host body point `0x82448730`. The enemy aim point is written by the enemy base update `0x82240cb0` unless the class sets its own (byte `+0xf378`, e.g. DLL_Ryukotsu `aim_point`): **x = the enemy position x, y = position y + the middle of box 0 (y range) of the first anim part's current frame** (part list `+0x108`, vt+0xe4), else of the first frame part (`+0xf8`, vt+0x84). CORRECTS the INFERRED "first hurt box centre" (x is the enemy x, not the box centre x).
- **Trail** (update: every 0.1 s, `0x821037d8`): a 0xb4-byte effect `0x82508510(orb point, orb velocity)` (vtable `0x821eddd0`, update `0x825087d0`, draw `0x82508aa8`): sprite `p_majo.opd` **frame 1 + rand(0, 1)** (8 x 8 sparks), toggling 1 <-> 2 every **0.08 s** (`0x821c5f20`), layer 5, **additive** (vt+0xb8(1) on the first update), life frand(0.2, 0.6) s (`0x82103d38`, `0x821c5144`), speed s0 = frand(5, 10) px/s (`0x821d8700`, `0x82103b00`) along the orb's heading at the spawn, speed -= 0.2 s0 per s; removed at the end of its life. Each frees itself.

Fix items (`godot/characters/charlotte/attacks/charlotte_energy_flow.gd`):
- **EF-T1** target point: enemy x, enemy y + mid-y of its first hurt box (or the enemy's own `aim_point` when it has one); Godot `CharlotteEnergyFlow` uses it for the steer. (Built 2026-11-20: shared `EnemyAimPoint` (`godot/characters/common/enemy_aim_point.gd`), also used by `AlucardSpirit._aim_point` for its steer, since its update `0x82547bd0` reads the same `+0xf37c` / `+0xf380`; test `enemy_aim_point_test`. The spirit target search stays on the region overlap.)
- **EF-T2** trail: one p_majo frame 1 / 2 spark every 0.1 s at the orb, flipping frames every 0.08 s, additive, life 0.2..0.6 s, drifting along the orb's spawn heading at 5..10 px/s slowing by 20 % of it per second.

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 20 (FACTS "Attack-info builder"): o0c 64, o08 200 -> **0x80000802**, knock |o08| = 200. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: the orb is **removed** on the next update (`+0x94` `0x82508500` -> state 2; also on its first enemy, step 6 corrected). Godot: CC-CH-2; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): 16 x 16 centred (`0x82507ee8`, `charlotte_energy_flow.gd` HALF 8), passes walls, ends on its first enemy / candle / guard contact (corrected 2026-11-23, CC-CH-2; was "passes walls and enemies"); flags 0x80000802 knock 200 (CH-F1), power category 8 row 20; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (built 2026-11-19) target point + spark trail (EF-T1 / T2)
- [x] 9. Sounds (2026-11-21 audit): SE 0x7b (`charlotte_energy_flow.gd` SE); cast voice `VX_CHA_WAZA31` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners); target loss = a fresh pick by growing 16 px circles (EF-P1), steering at the aim point (EF-T1).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

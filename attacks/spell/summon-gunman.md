# Summon Gunman (Charlotte spell 1)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 1 | Summon Gunman | 12 | 9/54 | 1 | `0x82577348` variant 0 (summon class, `0x82577520`) | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 1 | Summon Gunman | `821f28d0` (summon), `821f2c50` (member), `821ec258` (bullet) | **built**, section 3c |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 1 / 3 Summons | summon `0x82577348` v0 / v1, members `0x8257cb58` / `0x8257e638`, bullet `0x824d6ab0`, bone `0x82577fc0` / `0x82578360` | `CharlotteSummon`, `CharlotteSummonShot` | F; fade-in axis (SU-F1), bone box, bounce normal (SK-B1 / SK-N1) CONFIRMED |

## Facts (verbatim)
- **Summon Gunman / Summon Skeleton** (`CharlotteSummon` + `CharlotteSummonShot`): factory cases 1 / 3: summon `0x82577348` variant 0 / 1 at the cast point (the Sniper's summon class); n = 1 / 2 / 3 members for type < 4 / < 8 / else (`0x82577520`). Member i = 1..n (Gunman `0x821f2c50` `p_mg15.opd`, Skeleton `0x821f2d78` `p_mg14.opd`; `0x8257cb58` / `0x8257e638`): x = cast x + s (32 - 12 i), y = the first floor below cast y + 32 (scan -64..+63) - 16 / - 20 (no floor: - 6 more); wait 0.1 i s; fade in (a += 0.125 per frame, alpha 255 a, y-scale (1 - a) 8 + 1); state 2 plays A_GUN_0 / A_SKEL_1 and shoots on its first frame (Gunman cue 0x6d, bullet at + (10 s, 0), muzzle anim 5; Skeleton cue 0xc8, bone at + (0, -22), v = (50 s, -160)); fade out at the anim end. Members have no hit region. Bullet (`0x821ec258`, damage (8, 1)): + (16 s, -10), 750 px/s, invisible in flight, box 6 x 6, stops on a tile / enemy (`0x824d6ab0` / `0x824d6b40`) and shows `com00` anim 12. Bone (`0x821f2988`, `p_mg14` frame 20, damage (8, 3)): vy += 9.8 T, spin rand(0.05, 0.2) rad / frame, the enemy bone bounce rule (`0x82577fc0`), harmless + fading after the first bounce, ended by its contact slot (read 2026-11-21, souls gap pass 3, CONFIRMED from the decompile of `0x82578448` / `0x82578360` / `0x8224fdd0`): vt+0x30 `0x82578448` calls vt+0x84 `0x82578360` on **every contact the filter `0x8224fdd0(event, record, owner, 1, 1)` accepts**: the other region has flag **0x10** (guard), or it belongs to another object, has flags & 7 (an attack region) and that object's type word `+8` has bit 1, 3 or 5 (the Hellfire burst rule: players / shots / weapon objects); enemy body / breakable-shot regions (flags 0x18) do **not** end it (argument 4 = 1), so the bone damages enemies and flies on. vt+0x84: one p_com00 anim-0 effect (`0x8222d4d0`, scale 1.0) at the bone point, `+0x17c` / `+0xc0` / `+0x15` = 0 (hidden, regions off), vt+0x44(0), state 2 -> the update `0x82577e10` state 2 clears `+0x15`, vt+0x44(0) and sets the remove byte `+0x17`. The old text "removed on its first enemy hit" was wrong (SO-G18). Fade-in scale axes and the vt+0xa0 draw offset: CONFIRMED ("Exe read 2026-11-19" below, SU-F1); bone box (turned with the bone, not unrotated) and bounce normal: CONFIRMED 2026-11-18 (SK-B1 / SK-N1, summon-skeleton.md "Exe read"). **Built 2026-11-21 (SO-G18, `charlotte_test`).**

## Exe read 2026-11-19 (Opus): member fade axis and draw offset (CONFIRMED code + listing)
- **Fade in** (member update `0x8257cb58` state 1 -> `0x8257cf10`, listing `0x8257cf10..`): a += 0.125 per update (`0x821dc450`); part vt+0x54 (**x scale) = a** (0 -> 1), vt+0x58 (**y scale) = (1 - a) x 8 + 1** (9 -> 1, `0x821c0328`), colour white, alpha 255 a; at a >= 1: colour 0xffffffff, scale (1, 1), state 2. So the member appears as a tall thin streak that widens and shrinks to its size in 8 frames. **Fade out** (`0x8257d078`, state 3 after the shoot anim): a -= 0.125, the same x / y scale formulas and alpha, removed at a <= 0. CORRECTS the old "y-scale only" reading (x scale was not applied).
- **Draw offset** (part vt+0xa0 = draw offset, as halfh pieces): (0, -16) in states 0 / 1 (wait + fade in) and again when state 2 hands over to the fade out; (0, 0) while the shoot anim plays (state 2). The scale therefore pivots on a point 16 px above the member's anchor during the fades.
- Bone box / bounce normal: settled 2026-11-18 (SK-B1 / SK-N1, built).

Fix item **SU-F1** (`godot/characters/charlotte/attacks/charlotte_summon.gd`): fade in / out with x scale a and y scale (1 - a) 8 + 1 (a step 0.125 per frame at 60 fps), alpha 255 a, sprite offset (0, -16) during the fades and (0, 0) during the shoot anim.

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 1 (FACTS "Attack-info builder"): o0c 4, o08 -300 -> **0x80020082**, knock |o08| = 300 (0x20000: negative o08). Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: the bullet **stops** (`0x821ec258` `0x824d7780` -> `vt+0x84` `0x824d6b40`). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): the members have no region (`0x8257cf00`); the bullet box 6 x 6 centred (CONFIRMED, `CharlotteSummonShot` BULLET_HALF 3), flags 0x80020082 knock 300 (CH-F1), power category 8 row 1; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (built 2026-11-19) fade axes + draw offset (SU-F1)
- [x] 9. Sounds: every SE / voice with its trigger. (built 2026-11-19) cast voice WAZA14-style variant (CH-V1)
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners); the summon lives on after a caster hit (independent object, SU-F1 fades).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left). Render: fade-in (tall y-stretch then settle), shots, fade-out checked on both facings; the fade-in axis is CONFIRMED ("Exe read 2026-11-19" above, SU-F1).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

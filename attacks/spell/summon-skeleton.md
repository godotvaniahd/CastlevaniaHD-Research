# Summon Skeleton (Charlotte spell 3)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 3 | Summon Skeleton | 12 | 8/64 | 20 | `0x82577348` variant 1 | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 3 | Summon Skeleton | `821f28d0`, `821f2d78` (member), `821f2988` (bone) | **built**, section 3c |

## Exe read (Opus 2026-11-18; CONFIRMED)
- **Bone box**: the bone class region (slot 30 `0x825786e0`) takes every box of part 0's current frame (vt+0x84), turns its four corners by the part angle (vt+0x68, negated, through `0x8222acc0`) about the part point and registers a **quad** (class `0x821e1948`, power int(`+0x110`), flags `+0xb0`): the box spins with the bone (frame 20's 10 x 10 box as a rotated square), not an axis-aligned rect. Build SK-B1.
- **Bounce gate and normal**: the tile slot `0x82577fc0` normalizes the velocity and bounces **only when** the room id (`0x823c3150`) at position + 40 x unit(velocity) (`0x821f8910`) differs from the launch room `+0x174` (written at the throw by `0x82577e10`) or the overlay byte (`0x823c2230`) at position + probe offset (`+0x34`, 0 for this class) is set; else the contact is ignored and the bone flies on (read 2026-11-27, alucard.md AL-I-14); then it takes the normal from the shared shot contact normal `0x82483d08` (FACTS "Shot contact normal": wall when its depth <= the vertical depth, else floor / ceiling, axis vectors with y up). Build SK-N1.

## Exe read 2026-11-19 (Opus): member fade axis and draw offset (CONFIRMED code + listing)
- **Fade in** (member update `0x8257cb58` state 1 -> `0x8257cf10`, listing `0x8257cf10..`): a += 0.125 per update (`0x821dc450`); part vt+0x54 (**x scale) = a** (0 -> 1), vt+0x58 (**y scale) = (1 - a) x 8 + 1** (9 -> 1, `0x821c0328`), colour white, alpha 255 a; at a >= 1: colour 0xffffffff, scale (1, 1), state 2. So the member appears as a tall thin streak that widens and shrinks to its size in 8 frames. **Fade out** (`0x8257d078`, state 3 after the shoot anim): a -= 0.125, the same x / y scale formulas and alpha, removed at a <= 0. CORRECTS the old "y-scale only" reading (x scale was not applied).
- **Draw offset** (part vt+0xa0 = draw offset, as halfh pieces): (0, -16) in states 0 / 1 (wait + fade in) and again when state 2 hands over to the fade out; (0, 0) while the shoot anim plays (state 2). The scale therefore pivots on a point 16 px above the member's anchor during the fades.
- Bone box / bounce normal: settled 2026-11-18 (SK-B1 / SK-N1, built).

Fix item **SU-F1** (`godot/characters/charlotte/attacks/charlotte_summon.gd`): fade in / out with x scale a and y scale (1 - a) 8 + 1 (a step 0.125 per frame at 60 fps), alpha 255 a, sprite offset (0, -16) during the fades and (0, 0) during the shoot anim.

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 3 (FACTS "Attack-info builder"): o0c 2, o08 150 -> **0x80000042**, knock |o08| = 150. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: the bone flies on (`0x821f2988` `0x82578448`: filter p4 1). Godot: CC-CH-4; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Tile pre-check (Opus 2026-11-28, M2/22 (b)5; CONFIRMED)
The bone's load `0x82577d78` (vtable `0x821f2988`) sets `+0x15e` = 1: the base contact check `0x82482ac0` runs the forward room trace before the bounce slot `0x82577fc0` and its 40 px gate (AL-I-14), so a bone passes solid cells of its launch room when air of that room follows within 1024 px. Godot: **PC-O2 built 2026-11-28** (DLC_ENEMIES.md "Sonnet fix list PC-O" 2, `tile_precheck_owners_test`).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): the members have no region; the bone box = frame 20's 10 x 10 box turned with the bone (a quad, `0x825786e0`, built SK-B1: `CharlotteSummonShot.bone_quad` / `overlaps`), flags 0x80000042 knock 150 (CH-F1), power category 8 row 3; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (built 2026-11-19) fade axes + draw offset (SU-F1)
- [x] 9. Sounds (2026-11-21 audit): SE 0xc8 at the summon (`charlotte_summon.gd` SE_SKEL); cast voice `VX_CHA_WAZA14` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left). Render: fade-in, bones (arcing) and fade-out checked on both facings; the fade-in axis is CONFIRMED ("Exe read 2026-11-19" above, SU-F1).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

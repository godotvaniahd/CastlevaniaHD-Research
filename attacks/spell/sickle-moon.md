# Sickle Moon (Charlotte spell 22)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 22 | Sickle Moon | 10 | 11/88 | 15 | `0x824de900` (0x1bc), called directly by factory case 22 | **built** (3c, 2026-10-31) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 22 | Sickle Moon | `821ec830` | **built** from the exe, section 3c (no log needed; init vt+0x60 `0x824dee50`, update vt+0x68 `0x824df150`, region vt+0x78 `0x824dfde8`, contacts vt+0x6c / 0x7c / 0x80 `0x824dfd88`) |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 22 Sickle Moon | `0x824de900`, init `0x824dee50`, update `0x824df150`, region `0x824dfde8`, contact `0x824dfd88` | `CharlotteSickleMoon` | F (2026-10-31); spin sign, cull CONFIRMED (ROT-1, DS-C1), trail read + built (SM-T1) |

## Facts (verbatim)
- **Sickle Moon** (`CharlotteSickleMoon`, 2026-10-31, constants from `default.pe`): factory case 22 (`0x82489774`) calls the ctor `0x824de900` directly with dir flag 2 for facing flag 0 (right) else 0 -> heading (1, 0) / (-1, 0); damage (8, 0x16) = its row, re-hit 15 f, scale `+0x1ac` = **1.0 + 0.1 x type** (`0x821c6778`). Player owner: spawn at cast point + **(25 dir, -4)** (`0x821f89c0`, `0x821f8d50`), kept as an offset from the owner and re-applied every frame until the launch (it rides her). Sprite `skill/es/p_es00.opd` static frame 18 "minidevil" (24 x 24, centred). Update `0x824df150`: base angle = atan(-h.y / h.x) + (h.x > 0 ? pi : 0); state 1 for **1.5 s** (`0x821c67c8`): u = t / 1.5, angle = base +- 5 (u - 2) 2 pi u (5 turns, slowing to a stop), scale = level scale x u, alpha 255 u, cue **0x1b** every 0.3 s; at 1.5 s: accel = heading x **1500** px/s^2 (`0x821f9990`), cue **0x41**, state 2; every frame v += accel dt, |v| <= **500** (`0x821cbb08`). Hit region `0x824dfde8`: square, half **10 x scale** (`0x82103b00`), on from the first frame (it already hurts while spinning at her). Any contact - tile (vt+0x6c), guard box (+0x7c), enemy hurt box (+0x80), all `0x824dfd88` - ends it: hit off, cue **0x31**, for 0.3 s accel = -10 v, alpha (1 - 3.333 t) x 178.5, scale (1 + 5 t) x the contact scale, angle base -+ 6.667 x 2 pi t; then removed. The Imp's cast builds the same object (enemies/imp.md). Spin sign (Godot rotation = -exe angle, ROT-1), cull (shared 60 s shot age, DS-C1), trail (0x74-byte afterimage, SM-T1) and `+0x34` (the tile probe offset, SM-P1): all CONFIRMED, see "Spin / angle sign" and "Exe read 2026-11-19" below.

- **Cull** (Opus 2026-11-18): the class steps through the shared shot step `0x824823a0`; besides its own fade end (update `0x824df150`, alpha <= 0.3 path) and contact ends the only cull is the shared **60 s shot age**; the 10 s Godot cull is not in the exe (DS-C1).

- **Spin / angle sign** (Opus 2026-11-18): FACTS "Sprite angle handedness" (CONFIRMED 2026-11-07, sprite matrix `0x823d69e0` / `0x823d6bc8`): a positive part angle (vt+0x64) turns **counter-clockwise** on screen, so **Godot rotation = -exe angle**. The Godot build copies the exe's angle / spin values with their own sign (the INFERRED "both y-down" assumption), so its spin runs the wrong way: ROT-1 (charlotte.md fix list).

## Exe read 2026-11-19 (Opus): trail and the `+0x34` vector (CONFIRMED code)
- **Parts** (init `0x824dee50`): every part additive (sprite `+0x8c` = 1), colour white alpha **0xb2** (178), layer 5.
- **Trail**: the init makes a 0x74-byte sprite-frame afterimage object (`0x822509c0` with the moon part's OPD, class `0x821e1a5c`, frame `+0x70` = **0x12** (18, the moon frame), handle `+0x19c`); at the launch (state 1 -> 2) it is placed on the moon, `0x82233d28(life 0.1, scale0 1.0, interval 0.02)` starts it (EFFECTS.md "Afterimage trail": ghosts every 0.02 s that live 0.1 s, rgb kept, alpha x f, scale (1 - 1.0) f + 1.0 = 1), its angle = the moon part's angle; in state 2 it follows the moon every update; on the contact end (state 3, second update) the trail object is deleted (`0x822329c8`).
- **`+0x34`** (state 2) = normalize(v) x 3 x scale: the shared shot base's **tile probe offset** (as the Alucard Sword familiar's `+0x34` = normalize(v) x 8): the moon's tile contact is tested at position + normalize(v) x 3 x scale.
- Cull: settled 2026-11-18 (DS-C1, the shared 60 s shot age).

Fix items (`godot/characters/charlotte/attacks/charlotte_sickle_moon.gd`):
- **SM-T1** trail: `AfterimageTrail` on the moon sprite (frame 18), life 0.1 s, scale0 1.0, interval 0.02 s, from the launch until the contact; parts additive at alpha 178.
- **SM-P1** tile probe: test the tile at position + normalize(v) x 3 x scale (not the box edge).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 22 (FACTS "Attack-info builder"): o0c 1, o08 -200 -> **0x80020022**, knock |o08| = 200 (0x20000: negative o08). Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: the sickle **ends** (`vt+0x80` `0x824dfd88`: state 3, hit off). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): square half 10 x scale from the first frame (it hurts while spinning at her) (`0x824dfde8`, `charlotte_sickle_moon.gd` HALF); any contact ends it; flags 0x80020022 knock 200 (CH-F1), power category 8 row 22, re-hit 15 f; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (built 2026-11-19) trail + tile probe (SM-T1 / P1)
- [x] 9. Sounds (2026-11-21 audit): cue 0x1b every 0.3 s while spinning, 0x41 at the launch, 0x31 at the contact (`charlotte_sickle_moon.gd`); cast voice `VX_CHA_WAZA33` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners); it rides her (offset re-applied) until the launch.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

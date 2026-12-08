# Deathscythe (Charlotte spell 16)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 16 | Deathscythe | 25 | 6/18 | 1 | `0x8248ce98` -> `0x824f0e90` (0x1a8) | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 16 | Deathscythe | `821ecfe8` (spawner), `821ecf58` (scythe) | **built**, section 3c |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 16 Deathscythe | `0x824f0e90`, scythe `0x824efe18` / `0x824f0360` | `CharlotteDeathscythe` | F; vanish anim, spin side I |

## Facts (verbatim)
- **Deathscythe** (`CharlotteDeathscythe`): wrapper `0x8248ce98`: spawner `0x824f0e90` at cast point + (24 dir, 0) (`0x821cba90`). Spawner (`0x824f11a8` / `0x824f1008`): a scythe every 0.08 s (`0x821c5f20`) at + (8 dir, 0), heading (dir cos a, sin a), a = rand(-pi/4, pi/4), random spin side; type + 5 scythes (type capped at 8). Scythe `0x824efe18` (vtable `0x821ecf58`, `p_gs16.opd`, variant 0), update `0x824f0360`: appear = anim 3 (29 t, no box), cue 0x178; spin in place 1.0 s on frame 16 (box 16 x 16 centred); fly 96 px/s (`0x821f9290`) for 5 s (`0x821d8700`); anim 3 again, removed. Spin w rad per frame, w += 0.5 dt up to 0.4. Its tile callback `0x824f09b8` only stops enemy-owned scythes (Charlotte's pass walls); its hurt-box callback `0x824f08e8` -> `0x824f0a80` breaks a player scythe on its first enemy hit (effect, cue 0x177). The vanish plays anim 3 backwards (`0x8225cec0` mode 2), the box does not rotate, the spin side is a coin flip: all three CONFIRMED, see the 2026-11-19 reads below.

- **Box** (Opus 2026-11-18): the class region slot 30 is the shared frame-box region `0x824844b8`: every shown part registers every box of its current OPD frame, taken through `0x823d34e0` (box minus the frame pivot, mirrored with the part flip) **without scale or rotation** (the scaled path `0x823d3700` runs only when `+0x15a` is set, and no Charlotte class writes `+0x15a`: capstone scan of `0x82480000..0x82580000` finds writes only in `0x82481f30` (base), `0x8249230c`, `0x8252a99c`, `0x8252ddd0`): p_gs16 frame 16's box as built, **not rotated** with the spin (CONFIRMED; was INFERRED).

- **Spin / angle sign** (Opus 2026-11-18): FACTS "Sprite angle handedness" (CONFIRMED 2026-11-07, sprite matrix `0x823d69e0` / `0x823d6bc8`): a positive part angle (vt+0x64) turns **counter-clockwise** on screen, so **Godot rotation = -exe angle**. The Godot build copies the exe's angle / spin values with their own sign (the INFERRED "both y-down" assumption), so its spin runs the wrong way: ROT-1 (charlotte.md fix list).

## Exe read 2026-11-19 (Opus): vanish anim and spin side (CONFIRMED code)
- **Vanish** (scythe update `0x824f0360`, after the 5 s flight or a break): `0x8225cec0(0.0, part, anim 3, one-shot, restart, **mode 2**)` (enemy variants >= 2 use anim 0x1e). Mode 2 = reverse: the anim change runs `0x823d1f10`, which starts the clock at the anim's end (L = (ticks - 1) / 59.94) and the clock `0x823d3330` counts down; the one-shot ends at 0. So the vanish is **anim 3 played backwards** (29 ticks -> 0.467 s), then the object is removed. CONFIRMED (was INFERRED).
- **Spin side** (spawner `0x824f1008`): `+0x1a4` = (the spawner's own random stream `0x825c09a8(handle)` vt+0x10) & 1, passed to the scythe ctor `0x824efe18` as its spin-side byte: a **coin flip per scythe**. CONFIRMED (was INFERRED). Heading angle a = frand(-pi/4, pi/4) (`0x821df73c` / `0x821d536c`), x by the facing.

No new fix item (both match the build); retag CONFIRMED in `godot/characters/charlotte/attacks/charlotte_deathscythe.gd` comments (DS-V1).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 16 (FACTS "Attack-info builder"): o0c 1, o08 100 -> **0x80000022**, knock |o08| = 100. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: each scythe **bursts** (`0x824f0948` -> `0x82484918` -> `vt+0x80` `0x824f09b0` -> `0x824f0a80`, SE 0x177). Godot: CC-CH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. (frame boxes unscaled / unrotated, read 2026-11-18)
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (2026-11-21 audit): scythe spin (coin-flip side), vanish = anim 3 backwards (DS-V1, CONFIRMED 2026-11-19), angle sign ROT-1; no trail in the exe.
- [x] 9. Sounds (2026-11-21 audit): SE 0x178 at each appear, 0x177 at each break (`charlotte_deathscythe.gd`); cast voice `VX_CHA_WAZA27` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

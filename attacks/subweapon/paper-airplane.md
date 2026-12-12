# Paper Airplane (subweapon row 9)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 9 | Paper Airplane | `0x8252dac8` (`0x821ef4f0`) | uy04 frame 8; L5-8 anim 1 or 2 (rand), L9 anim 3 | drops + fades |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Paper Airplane | 4 | 32 | 1 f | 4 | 50 |

## Facts (verbatim)
- **Paper Airplane** (row 9): spawn + (forward 25, -10); vx = cos(a) x 300 forward, vy = -sin(a) x 300 (a counter-clockwise);
  **state 0**: a += 2.5 pi rad/s up to pi/2 (it rises); **state 1**: a += 6.25 pi rad/s up to 2pi x 0.98333 (a fast loop over the
  head, 0.24 s); **state 2**: glides at a fixed angle (300 px/s forward, 31 px/s down). Sprite rotates with a. Tile contact
  (`0x8252e200`, tile types without bit 0x10 / 0x20): v = (0, -100), state 3; solid object (`0x8252e260`): same and hit off;
  **enemy (`0x8252e2b0`): v = 0, hit off, state 3**; state 3 = falls (588 to 300), spins pi rad/s, fades over 0.3 s, removed.
  Life 5 s. One hit then it drops.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821ef4f0` (ctor `0x8252dac8`).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8252dac8` | shot base (category 1, id 9); spawn cast + (25,-10) | FAITHFUL | `BelmontPaperAirplane.SPAWN` |
| +0x08 | `0x8252dd30` | init: uy04 frame 8 (b < 4), L5-8 anim 1 or 2 (rand), L9 anim 3; **SE 0xb4** | FAITHFUL (random pick read 2026-11-15, PA-R1 built) | `BelmontPaperAirplane._start` |
| +0x14 | `0x824f5258` | pre-step shared with the Boomerang: 5 s life | FAITHFUL | `_update` |
| +0x60 | `0x8252de60` | second init | NOT READ | - |
| +0x68 | `0x8252df58` | update: state 0 rise (a += 2.5 pi/s to pi/2), state 1 loop (6.25 pi/s to 2pi x 0.98333), state 2 glide (300 fwd, 31 down), state 3 fall 588..300, spin pi, fade 0.3 s | FAITHFUL | `_update`, `_steer` |
| +0x6c | `0x8252e200` | tile (types without bit 0x10 / 0x20): v = (0,-100), state 3 | FAITHFUL | `_on_tile` |
| +0x90 | `0x8252e260` | solid object: same + hit off | FAITHFUL code; never called (C1) | `_on_solid` |
| +0x94 | `0x8252e2b0` | enemy: v = 0, hit off, state 3 | FAITHFUL | `_on_enemy` |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontPaperAirplane`** (`godot/characters/belmont/attacks/belmont_paper_airplane.gd`). Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- (closed 2026-11-15) The random anim pick: exe rand(-10, 10) = -10..9, anim 2 when >= 1 (PA-R1 built). The rest matches the doc.
- Probe offset not documented (Godot probe 0). C3. C1, C2 apply.

### Data closed 2026-11-10
- OPD p_uy04: frame 8 is 24 x 16, box (-10,-6) 20 x 12; anims 1, 2, 3 = frames 9..11 / 12..14 / 15..17, 3 steps x 6 ticks each, box (-10,-14) 20 x 20 on every frame.
- Hit flags `flags_of(1560)` = 0x20080. Row L1 4 .. L9 32, re-hit 1 f, `o08` 50.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1). The plane's "enemy" slot `0x8252e2b0` ends it on contact.

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x8252de60`; confirm the rand call in `0x8252dd30`. Expected: slot list + the exact random threshold.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** Probe offset (+0x34/+0x38) and the exact rand rule for the anim pick.
- **Step 6.** Boxes closed from data. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Sprite rotation with the angle is built; check the draw layer. Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: SE 0xb4 (init) is the only sound call in the class range.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** own `0x8252e260`: **it reacts to an enemy guard / shield region** (Axe Knight raised shield, Final Guard halberd, minoHD, DRA3) with this slot; Godot calls `_on_solid` from nothing today (shared fix 2 wires it); slot **+0x94** own `0x8252e2b0`: an enemy or a breakable shot triggers it as an enemy does. Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = +50 -> **no 0x20000** in the exe; Godot `flags_of` sets it (shared **G-F1**).
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10)
Read: init `0x8252dd30`, activation `0x8252de60` (slot +0x60, run once by `0x82482128`), box registration `0x824844b8` (decompile).
- **Init**: level byte b < 4 -> static frame 8 of the `uy04` set (`0x82483918`); b == 8 -> anim 3; else anim 2 when `0x825c08c8(-10, 10, owner)` >= 1, else anim 1 (`0x82483720`); no sprite -> removed. Hit flag on; **`+0x15a` = 1** (passed by `0x824844b8` to the part's box query `vt+0x84` as its 4th argument; read 2026-11-15: "box follows the sprite SCALE", pass 2); v = (sin a x f x 300, cos a x `0x821d82c0`) from the start angle `+0x17c`; SE 0xb4. Godot `_start` matches (frame / anim pick, SE).
- **Activation**: sprite depth = id x 0.001 + globals `0x82900ee8` + `0x8292d59c` (on the static part for b < 4, the anim part otherwise); facing left -> flip 2. **No spawn-in-solid test** (unlike Knife / Kunai / Ricochet).
- Shared: o08 = +50 -> no 0x20000 (G-F1); +0x90 `0x8252e260` on guard regions, +0x94 `0x8252e2b0` on enemies **and breakable shots** (stop, hit off, state 3).

### Godot fix list (Paper Airplane)
1. **PA-B1**: rotate the hit box with the sprite angle (closed 2026-11-15: `+0x15a` = box follows the sprite scale, never rotated; no change, pass 2) — today `BelmontShot.hit_rects` uses the unrotated OPD box ("boxes do not rotate", belmont_shot.gd GAPS).
2. Confirm Godot does no spawn-in-solid removal for the airplane (exe has none).
3. Shared fix 2 (guard region -> `_on_solid`, breakable shot -> `_on_enemy`), G-F1.

## Opus RE pass 2 (2026-11-15)
Read: the part box query `vt+0x84` = `0x8225c398` and its two getters `0x823d34e0` / `0x823d3700`, the RNG `0x825c08c8`, the writers of `+0x15a` (whole exe), the part slots used by the update `0x8252df58`. CONFIRMED.
- **`+0x15a` = "the hit box follows the sprite SCALE"** (not the rotation): with the flag the box query passes the part position (`vt+0x3c`) to `0x823d3700`, which scales the OPD box about that point by the sprite scale `+0x28 / +0x2c`; without it `0x823d34e0` returns the plain OPD box. **No box is ever rotated.** The Paper Airplane is the only writer of `+0x15a = 1` in the exe and none of its routines sets a scale (no part vt+0x50 call in init / activation / update), so its box is the plain OPD box. **PA-B1 closed: Godot's unrotated box is FAITHFUL**, no change.
- **Random sprite (levels 5..8)**: `0x825c08c8(a, b, seed)` returns `a + r mod (b - a)` = **a .. b - 1** (per-object stream, seed = object id). So `rand(-10, 10)` is -10..9 and **anim 2 comes in 9 of 20 throws (45 %), anim 1 in 11 (55 %)**. Godot `randi_range(-10, 10) >= 1` gives 10 / 21: PA-R1.
- **Probe**: init writes no `+0x34 / +0x38` (C3: probe (0, 0), CONFIRMED; Godot matches). No spawn-in-solid test (activation read 2026-11-10); Godot: check `_start` has none (fix 2 of 2026-11-10).
- **Rule 9 / step 6**: flags 0x80000002 | 0x80 (element 2), o08 +50 -> no 0x20000 (built); |50| -> shot `+0x18` (enemy use = roadmap C4); **+0x94 `0x8252e2b0` on enemies and on breakable shots (bit 8): v = 0, hit off, state 3 (falls, fades 0.3 s)**: one hit (enemy or breakable shot) and it drops; guard region (0x10) -> +0x90 `0x8252e260` (v = (0, -100), hit off, state 3; built via `CharacterSpells._is_guard`).

### Godot fix list (Paper Airplane, pass 2; replaces fix 1 of 2026-11-10)
1. [x] **PA-R1** (built 2026-11-16): `_start`: anim 2 when `randi_range(-10, 9) >= 1` (exe rand is a .. b - 1), else anim 1.
2. Keep the unrotated box (PA-B1 closed). Check `_start` has no spawn-in-solid removal.
3. Shared fix 2 remainder: breakable shots (`stage.bones`) -> `_on_enemy`.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: every slot read (init, activation, update, tile / solid / enemy slots 2026-11-10; box query and `+0x15a` 2026-11-15; +0x5c = shared release setter, unused).
- [x] 2. Costs and gates: shared, CONFIRMED + built + tested.
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot matches (G-S1 air fallback only).
- [x] 4. Spawn: (25, -10), 300 px/s, frame / anim by level, probe (0, 0); Godot built 2026-11-17 (all open IDs checked against the code): PA-R1 (random split 45 / 55).
- [x] 5. Object state machine: rise / loop / glide / drop states (2026-11-10), 5 s life, probe (0, 0), no spawn test; Godot matches.
- [x] 6. Boxes: read 2026-11-15 (plain OPD box, no rotation, no scale; stops on an enemy or a breakable shot; guard slot; flags); Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk; enemy use of `+0x18` = roadmap C4.
- [x] 7. Damage: shared formula, row 9; built and tested.
- [x] 8. Effects and draw: depth from globals, flip 2 facing left, sprite rotated with the angle, fall spin and 0.3 s fade; no particles or trails in the class; Godot matches.
- [x] 9. Sounds: SE 0xb4 is the only sound call; played.
- [x] 10. Edge cases: push at Enter, shots outlive the cast (shared doc 5); Godot matches.
- [x] 11. Docs: FACTS Paper Airplane line updated 2026-11-15.
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: Only PA-B1 (hit-box rotation), already closed 2026-11-15 (box follows sprite scale, never rotated); nothing open.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `CShot_PaperPlane` (Belmont paper airplane shot; vtable Initialize, shared CShot_PlayerShot::PreUpdate / Shot::Terminate); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. Only PA-B1 (hit-box rotation), already closed 2026-11-15 (box follows sprite scale, never rotated); nothing open.

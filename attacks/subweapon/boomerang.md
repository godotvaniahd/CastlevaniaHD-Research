# Boomerang (subweapon row 6)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 6 | Boomerang | `0x82515e30` (`0x821ee400`) | uy02 frame 0 (L9 1) | pierces |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Boomerang | 6 | 48 | 20 f | 1 | -200 |

## Facts (verbatim)
- **Boomerang** (row 6): spawn + (forward 12, -12); speed s = 400; angle a starts at **2pi/3** and grows **pi rad/s** (states 0-1);
  vx = -cos(min(a, 2pi)) x s forward, vy = 0.4 x s x sin(a): it flies forward and slightly down, turns at a = 3pi/2 and comes back;
  at a > 2pi + pi/3 (1.67 s) **state 2**: s += 100 px/s^2 up to **600**, then flies on straight (state 4). **Not caught** by the
  thrower (no catch code); **life 5 s** (`0x824f5258`). Tile contact (`0x82516928`, tile types without bit 0x10 / 0x20) and solid
  objects: vx 80 against its motion, vy x -0.7, state 3 = falls (588 to 300) and fades over 0.2 s, hit off, sound 0x32. Spin
  **6 pi rad/s**; **sound 0x18 `SE_SW_BOOMERANG` every 0.2 s**; blue trail (visual). Pierces.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821ee400` (ctor `0x82515e30`).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82515e30` | shot base (category 1, id 6); spawn cast + (12,-12) | FAITHFUL | `BelmontBoomerang.SPAWN` |
| +0x08 | `0x82516090` | init: uy02 frame 0 (L9 frame 1), speed 400, angle 2pi/3 | FAITHFUL | `BelmontBoomerang._start` |
| +0x14 | `0x824f5258` | pre-step shared with the Paper Airplane: 5 s life | FAITHFUL | `BelmontBoomerang._update` (`LIFE`) |
| +0x60 | `0x82516170` | activation: depth, flip 2 when facing left (read 2026-11-10) | FAITHFUL | - |
| +0x68 | `0x82516210` | update: angle += pi rad/s (states 0-1), vx = -cos(min(a, 2pi)) s, vy = 0.4 s sin a; a > 2pi + pi/3 -> speed up 100 px/s^2 to 600; spin 6 pi; **SE 0x18 every 0.2 s** | FAITHFUL; trail built (BO-T1, `RibbonTrail`, 2026-11-16) | `BelmontBoomerang._update` |
| +0x6c | `0x82516928` | tile contact (types without bit 0x10 / 0x20): vx 80 against the motion, vy x -0.7, state 3 (falls, fade 0.2 s), SE 0x32 | FAITHFUL | `_on_tile` |
| +0x90 | `0x825169b0` | solid object: same | FAITHFUL code; never called (C1) | `_on_solid` |
| +0x94 | `0x825f4170` (stub) | pierces; no catch code | FAITHFUL | - |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontBoomerang`** (`godot/characters/belmont/attacks/belmont_boomerang.gd`). Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- Trail (blue) not drawn (known gap). The Godot comment says "the first frame's state 0 uses twice that vy": `_start` calls `_steer(2.0)` (vy = 0.8 s sin a) for the creation frame, then `_steer(1 or 2)`; the doc formula is vy = 0.4 s sin a. Only the first frame differs (a few px).
- C1, C2 apply.

### Data closed 2026-11-10
- OPD p_uy02: frame 0 is 24 x 24, box (-12,-8) 20 x 20; frame 1 (level 9) is 32 x 32, box (-14,-13) 28 x 28.
- Hit flags `flags_of(1557)` = 0x20 | 0x20000 = 0x20020. Row L1 6 .. L9 48, `o08` -200, re-hit 20 f.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1).

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x82516170` (+0x60) and the first-frame handling in `0x82516210`. Expected: slot list.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** State 0 first-frame vy factor (Godot 2.0 vs doc 0.4 s sin a) and the turn: check the state transitions (0->1->2) in `0x82516210`; the 5 s life (`0x824f5258`) is shared.
- **Step 6.** Boxes closed from data. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Blue trail: class, spawn interval, colour (from `0x82516210`). Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: SE 0x18 and 0x32 only in the class range `0x82515e00..0x82517000`; both played. Open: none.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** own `0x825169b0`: **it reacts to an enemy guard / shield region** (Axe Knight raised shield, Final Guard halberd, minoHD, DRA3) with this slot; Godot calls `_on_solid` from nothing today (shared fix 2 wires it); slot **+0x94** none (pierces enemies and breakable shots). Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = -200 < 0 -> **0x20000 is right** in Godot.
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10, class-specific part)
Read: activation `0x82516170`, the trail part of the update `0x82516210` (decompile).
- **Activation +0x60**: sprite depth id x 0.001 + `0x82900898` + `0x8292c808`; facing left (`+0x194`) -> flip 2. No spawn test.
- **Trail = a ribbon swept by the spinning blade** (class `0x82234d08`, 100 bytes, depth **0.9**, handle `+0x19c`; first update creates it, every later update feeds it): each update adds an **edge pair** = position ± (cos s, sin s) x **10 x k** (s = the sprite spin angle `+0x184`, k = 1, **1.5 at level 9** `0x821c67c8`), so the band is 20 px (30 px) wide across the blade and turns with the spin. Colours: new `+0x3c` = `+0x44` = **0x4488cc88** (R G B A: light blue, alpha 0x88), old `+0x40` = `+0x48` = **0x2266aa00** (darker blue, alpha 0); times `+0x50` = **0.1**, `+0x54` = **0.3**. Ribbon draw read 2026-11-15 (pass 2 below, EFFECTS.md "Edge ribbon"): each segment is shown in the new colour for `+0x50` = 0.1 s, then fades over `+0x54` = 0.3 s (CONFIRMED).
- Shared: o08 = -200 -> 0x20000 right (Godot); +0x90 `0x825169b0` on guard regions (shared fix 2); pierces enemies / breakable shots.

### Godot fix list (Boomerang)
1. [x] **BO-T1 ribbon** (built 2026-11-16): a `RibbonTrail` (quad strip between two edge polylines) fed every frame with position ± (cos spin, sin spin) x 10 (x 1.5 at level 9); keep 0.4 s, colour lerp old (0x22, 0x66, 0xaa, 0x00) -> new (0x44, 0x88, 0xcc, 0x88) over the older 0.3 s (split CONFIRMED 2026-11-15, pass 2), z behind the boomerang; replaces the header GAPS line "the trail is not drawn".
2. Shared fix 2 (guard region -> `_on_solid`).

## Opus RE pass 2 (2026-11-15)
Read: init `0x82516090`, update `0x82516210` (whole), shot object update order (`0x824823a0`: **pos += v dt first, then the class update +0x68, then the tile probe**), edge ribbon class `0x82234d08` (EFFECTS.md "Edge ribbon", read 2026-11-15 for Yorick). CONFIRMED unless tagged.
- **Init**: p_uy02 frame 0, frame 1 at level 9; hit flag on; angles `+0x188` = `+0x18c` = 2 pi / 3; **first velocity vx = 400 x cos(2.0118) x (-1 facing right / +1 facing left) = 170.8 forward (**wrong, corrected 2026-12-28**: the constant is the double 2 pi / 3, so 400 x 0.5 = **200 forward**), vy = 400 x sin(2 pi / 3) x 2/7 (`0x821dfdf8` = 0.2857) = 99.0**. The first move uses it (the update runs after the move). Godot's first frame uses (200, 138.6) (BO-I1). **No probe offset** (C3: Boomerang probe (0, 0), CONFIRMED).
- **Update `+0x198` states**: 0 / 1: a `+0x188` += pi dt, `+0x18c` = min(a, 2 pi); 0 -> 1 when 400 x cos(a) < 0 (the first update); 1 -> 2 when a - 2 pi > pi / 3; 2: speed `+0x190` += 100 dt, > 600 -> 600 and state 4; 3 (bounced): hit off, `+0x174` += dt, vy += 588.011 dt while < 300, alpha 255 - 1275 t, removed after 0.2 s; the ribbon's new colours become 0x4488cc00 + that alpha each frame (the band brightens to alpha 255 and fades with the boomerang). While not bounced (`+0x195` = 0): vx = cos(`+0x18c`) x (-1 right / +1 left) x speed, **vy = sin(a) x speed x 0.2 x k, k = 1 in state 0 (unless it changes state this frame), else 2**. SE 0x18 every 0.2 s while state < 3. Godot matches all of this (its FIRST / ARC / SPEEDUP / FALLING / CRUISE).
- **Spin**: accumulator `+0x180` += s x b x SPIN x dt (s = +1 facing right, -1 left; **b = -1 after a bounce**); **sprite angle `+0x184` = pi/4 - `+0x180`** (`0x821d536c`): the blade starts turned 45 deg and the spin reverses after a bounce. SPIN = global `0x8292c880` (static init not found in the decompile; 6 pi rad/s per the earlier reading, kept). Godot: rotation from 0, no reversal (BO-S1; sign convention of the part angle not settled, keep Godot's per-facing sign).
- **Ribbon (BO-T1, now CONFIRMED)**: created on the first update (handle `+0x19c`), depth 0.9 (`0x821bd4a8`), layer 3 (ctor default); each update adds the edge pair position +- (cos t, sin t) x 10 x k (t = sprite angle `+0x184`, k = 1, 1.5 at level 9); colours a / b new 0x4488cc88, old 0x2266aa00; **hold 0.1 s, fade 0.3 s** (`+0x50` / `+0x54` of the edge ribbon: new colour for 0.1 s, then old + (new - old) x f over 0.3 s, segment dropped at 0.4 s, object gone when empty). Godot has the class: `EdgeRibbon` (`godot/enemies/common/edge_ribbon.gd`).
- **Rule 9 / step 6**: flags 0x80000002 | 0x20 | **0x20000** (o08 -200 < 0, built); |200| -> shot `+0x18` (enemy use = roadmap C4); +0x94 stub: **pierces enemies and breakable shots** (breaks bit-8 shots); guard region (0x10) -> +0x90 `0x825169b0` (bounce, built via `CharacterSpells._is_guard`); tile contact `0x82516928` (tiles without 0x10 / 0x20) -> the same bounce. Not caught by the thrower (no catch code).

### Godot fix list (Boomerang, pass 2; replaces fix 1 of 2026-11-10)
1. [x] **BO-T1 ribbon** (built 2026-11-16): `EdgeRibbon.make(parent, 0.9, [0x4488cc88, 0x2266aa00, 0x4488cc88, 0x2266aa00], 0.1, 0.3)`, fed every physics frame with `position +- Vector2(cos t, sin t) * 10 * k` (t = the sprite rotation, k = 1.5 at level 9); in the falling state set the ribbon's new colours to (0x44, 0x88, 0xcc, alpha 255 - 1275 t); top level, behind the boomerang; it frees itself when empty after the boomerang is gone.
2. [x] **BO-I1 first velocity** (built 2026-11-16 as 170.8, corrected to 200 on 2026-12-28): `_start`: vel = (170.8 x dir, 99.0) instead of `_steer(2.0)`.
3. [x] **BO-S1 spin** (built 2026-11-16): start rotation PI / 4 (in the exe's sense: sprite angle = PI / 4 - accumulator), reverse the spin after `_on_solid`.
4. Shared fix 2 remainder (`stage.bones` walk).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: every slot read (2026-11-10 + pass 2 2026-11-15: init, update, ribbon; +0x5c = shared release setter, unused); Godot gaps in the fix lists.
- [x] 2. Costs and gates: shared, CONFIRMED + built + tested.
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot matches (G-S1 air fallback only).
- [x] 4. Spawn: (12, -12), speed 400, angle 2 pi / 3, probe (0, 0); Godot built 2026-11-17 (all open IDs checked against the code): BO-I1 first-frame velocity.
- [x] 5. Object state machine: read whole 2026-11-15 (states, vy factor, speed-up, fall / fade, 5 s life); Godot matches incl. BO-S1 (built) (spin start / reversal).
- [x] 6. Boxes: read 2026-11-15 (pierces, breaks bit-8 shots, guard bounce, flags with 0x20000); Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk; enemy use of `+0x18` = roadmap C4.
- [x] 7. Damage: shared formula, row 6; built and tested.
- [x] 8. Effects and draw: ribbon fully read (EdgeRibbon hold 0.1 / fade 0.3, edges, colours, fall alpha); Godot built 2026-11-17 (all open IDs checked against the code): BO-T1.
- [x] 9. Sounds: SE 0x18 every 0.2 s while state < 3 and SE 0x32 on the bounce are the only sound calls in the class range; played.
- [x] 10. Edge cases: push at Enter, shots outlive the cast (shared doc 5); Godot matches.
- [x] 11. Docs: FACTS Boomerang line updated 2026-11-15; open builds in this fix list.
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: the only GAP hit is the already-built BO-T1 ribbon (built 2026-11-16, split CONFIRMED 2026-11-15); vtable `0x821ee400` / ctor `0x82515e30` read. No INFERRED value.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `CShot_Boomerang` vtable = the shared game-object shot layout (`Initialize`, `PreUpdate`, `UpdateSerial`, `PostUpdate`, `Draw`, `OnHitCallbackRoot` / `OnHitCallbackCommon` / `OnHitCallback`, `OnHitObject`-style hit hooks, `Destroy` / `Finish`, `GetRecoverHP`) = the Xenon vtable slots already tabulated in the routines table (init / pre-step / update / draw / hit events). Thrower catch / return state and tile bounce live in the same shot class (our `0x82516928` tile contact, state machine). Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `CShot_Boomerang`. No further source (trail colours are Xenon-read).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

# Wrecking Ball (subweapon row 10, held type 1)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 10 | Wrecking Ball | `0x825764a0` (`0x821f2838`) | uy02 frame 4 (L9 5), chain frame 20 | pierces |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Wrecking Ball | 9 | 72 | 12 f | 2 | -400 |

## Facts (verbatim)
- **Wrecking Ball** (row 10, **type 1 held**): pivot = cast point + (-4 x facing, -26) (follows the thrower's body y); ball =
  pivot + **72 px** at angle a, a starts 0 (pi facing left) and turns **2pi x 1.4 rad/s** (clockwise on screen when facing right);
  24 chain links drawn from the pivot (frame 20); sprite scale 1 + b / 16 + 0.4 tri f (set in the draw, CONFIRMED 2026-11-15); **sound 0x19 `SE_SW_MORNINGSTAR`
  every 0.7 s**; always harmful; no tile response. **Removed when the hold ends** (base vt+0x5c sets +0x16d, `0x825769b8`): the
  thrower keeps pose 0xde until B is released and 0.7 s passed. Ball position = pivot + (R cos A - 25 f sin A, (2/3) R sin A - 25 f cos A) (CONFIRMED 2026-11-15, pass 2: an ellipse plus an offset, not a circle).

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821f2838` (ctor `0x825764a0`); held item type 1.

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x825764a0` | shot base (category 1, id 10); pivot = cast + (-4 x facing, -26); 24 links | FAITHFUL | `BelmontWreckingBall.place`, `PIVOT` |
| +0x08 | `0x82576890` | init: uy02 frame 4 (L9 5), chain frame 20 (arg 0x14), scale set in the draw, not here (pass 2) | FAITHFUL | `_start` |
| +0x14 | `0x825769b8` | pre-step: follows the thrower's body y; **removed when the hold ends** (the doc called this "base vt+0x5c": the vtable puts `0x825769b8` at +0x14 and `0x8249c260` at +0x5c; the release flag is `+0x16d`) | FAITHFUL (doc address label corrected) | `follow`, `release` |
| +0x60 | `0x82576910` | second init | NOT READ | - |
| +0x68 | `0x82576ac8` | update: a += 2pi x 1.4 rad/s, ball on the ellipse-plus-offset path (pass 2), **SE 0x19 every 0.7 s** | FAITHFUL (WB-M1 built) | `_update` |
| +0x6c / +0x90 / +0x94 | stubs | always harmful, no tile / solid / enemy response (pierces) | FAITHFUL | - |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontWreckingBall`** (`godot/characters/belmont/attacks/belmont_wrecking_ball.gd`). Held cast: `BelmontSubweapons` `cast_hold` / `HOLD_MIN` / `b_held`; air refusal in `_request`. Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- First SE 0x19: with the **first update** (the timer `+0x174` starts at 1.0, ctor `0x82576528`; CONFIRMED raw and built 2026-12-27).
- Doc address label: "base vt+0x5c ... 0x825769b8" is the slot +0x14 (vtable dump); wording fixed here.
- (closed 2026-11-15) Links: ball + i (pivot - ball) / 24 (WB-L1 built); box not scaled (`+0x15a` clear, CONFIRMED).
- C2 applies (strike element: it could break shots). C1 does not (no solid response).

### Data closed 2026-11-10
- OPD p_uy02: frame 4 is 32 x 32, box (-8,-8) 16 x 16; frame 5 (level 9) box (-14,-14) 28 x 28; chain frame 20 is 16 x 16 with no box.
- Hit flags `flags_of(1561)` = 0x40 | 0x20000 = 0x20040 (strike), `o08` -400, re-hit 12 f. Row L1 9 .. L9 72, MP 5 (cheapest). Pose 0xde OPD 58 (24 t loop), ground only (V Xenia 2026-10-26).

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1). The ball is always harmful and pierces, so it re-hits breakable shots every 12 f once wired.

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x82576910`, the VMX body of `0x82576ac8` and `0x825769b8`. Expected: slot list, ball and link position formulas.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** (done 2026-11-15, pass 2) Ball path, link spacing, scale, unscaled box; first SE 0x19 corrected 2026-12-27: at once.
- **Step 6.** Boxes closed from data; scale of the box open. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Link positions / count (24), additive or palette effects, draw order of chain vs ball. Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: only SE 0x19 (update). Open: the first-play timing.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** empty: guard / shield regions do nothing to it (it passes); slot **+0x94** none (pierces enemies and breakable shots). Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = -400 < 0 -> **0x20000 is right** in Godot.
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10, class-specific part)
Read: activation `0x82576910`, pre-step `0x825769b8` (decompile). The VMX update `0x82576ac8` (ball / link positions) was not read.
- **Pre-step**: the release request `+0x16d` (set by the shared slot +0x5c `0x8249c260` when the held throw ends) **removes the ball at once** (`+0x17` = 1); otherwise the pivot follows the owner every frame: owner point (`0x82448730`) + (-4 x facing sign, -`0x821f9050`) = the documented (-4, -26) offset.
- **Activation**: ball part depth = id x 0.001 + `0x82901ee8` (65.536 in the image) + `0x8292f7bc`; chain part (second part list entry) depth = id x 0.001 + `0x8292f7bc`: **the chain and the ball are one depth step (65.536) apart**, so they draw on different sides of other objects; which side is in front depends on the depth sign convention (not settled: the knife trail uses sprite depth - 65.536 for "behind").
- Shared: o08 = -400 -> 0x20000 right; no +0x6c / +0x90 / +0x94 (passes walls, guard regions, pierces).

### Godot fix list (Wrecking Ball)
1. **WB-R1**: no change: `BelmontWreckingBall.release` sets `released` and `_update` removes it on the next update, as the exe's pre-step does.
2. **WB-Z1**: give the chain links and the ball different draw depths (one layer step apart) once the depth sign convention is settled (roadmap); today both use the ball's `z_index`.

## Opus RE pass 2 (2026-11-15)
Read (decompile with VMX lanes): ctor `0x825764a0`, init `0x82576890`, pre-step `0x825769b8`, update `0x82576ac8` (whole), draw slot +0x24 `0x82577098` (whole), part slots vt+0x38 / +0x40 (`0x8223f8c8` position, `0x8223f8f8` offset; drawn at position + offset), edge ribbon `0x82234d08` (EFFECTS.md). CONFIRMED unless tagged.
- **Ctor**: facing-left flag `+0x198`; swing angle A `+0x17c` = 0 (pi facing left); angular speed `+0x180` = +W (-W facing left), W = global `0x8292f834` = 2 pi x 1.4 (static init `0x82860990` stores `[0x82901ee0]` 6.28319 x `[0x821c4a98]` 1.4; CONFIRMED 2026-11-23); depth phase B `+0x184` = 0; timer `+0x174` = 0; R `+0x178` = 72 (`0x821cbad0`); 24 links `+0x170`; pivot `+0x19c / +0x1a0` = cast point + (-4 f, -26) (f = +1 right / -1 left); start position from the formula below.
- **Init**: ball frame 4 (5 at level 9) and chain part frame 20 of p_uy02; **no scale is set here** (the scale lives in the draw).
- **Pre-step**: release flag `+0x16d` -> removed; else **the pivot follows the thrower in x and y** every frame: owner point (`0x82448730`) + (-4 f, -26). Godot follows y only (WB-P1).
- **Update** (every frame): hit flag on; timer += dt, **> 0.7 s -> reset 0 and SE 0x19** (first sound 0.7 s after the throw; Godot matches); A += speed x dt; B += speed x dt wrapped to [0, 2 pi); tri = triangle(B) / (pi / 2) in [-1, 1] (B <= pi/2: B; up to 3 pi / 2: pi - B; above: B - 2 pi); **scale term `+0x18c` = 0.4 x tri x f**, **depth term D `+0x188` = 2500 x tri x f**. **Ball position** = pivot + (R cos A - 25 f sin A, (2/3) R sin A - 25 f cos A) (`0x821db770` = 2/3, `0x821be624` = -25): an ellipse 72 x 48 px plus a 25 px offset turning with A, not a circle. Link step `+0x190 / +0x194` = (pivot - ball) / 24. **Ribbon** (motion blur of the outer half of the chain): on the first update an edge ribbon (depth D) is created, then each frame it gets the edge pair (ball, ball + 12 x step = the midpoint between ball and pivot) and its depth is set to (23 / 24) D; colours a new 0x88ccffcc, a old 0xddeeff00, b new 0x88ccff88, b old 0xddeeff00; hold **0.05 s**, fade **0.2 s**.
- **Draw +0x24**: ball scale = **1 + b / 16 + 0.4 tri f** (0.6 .. 1.4 plus the level term), ball depth = id x 0.001 + **D**; chain: links i = 0 .. 23 (links 0..4 skipped when |D| <= 0.3) at **ball + i x step** (link 0 on the ball, 23 next to the pivot), depth id x 0.001 + **i x D / 24**, chain scale 1.
- **Depth sign settled (WB-Z1)**: the ball is drawn bigger exactly when D > 0, so **a larger depth value is nearer the camera (in front)**: the ball swings in front of Jonathan (scale up to 1.4) for half a turn and behind him (scale down to 0.6) for the other half; D = +-2500 is far beyond the layer step (65.536), so it passes in front of / behind everything. (Matches the knife trail: sprite depth - 65.536 = behind.)
- **Box**: the plain OPD frame box of the ball (`+0x15a` not set: the box is **not** scaled with the sprite, CONFIRMED). No tile / solid / enemy slots (+0x6c / +0x90 / +0x94 stubs): passes walls, guard regions, pierces enemies and breakable shots (breaks bit-8 shots). Flags 0x80000002 | 0x40 (element 1) | **0x20000** (o08 -400 < 0, built); |400| -> shot `+0x18` (enemy use = roadmap C4).

### Godot fix list (Wrecking Ball, pass 2; replaces WB-Z1 of 2026-11-10)
1. **WB-M1 path**: `position = pivot + Vector2(72 cos a - 25 f sin a, 48 sin a - 25 f cos a)` (f = dir), a += 2 pi x 1.4 x dir x dt as now (the exe stores the sign in the speed).
2. **WB-P1 pivot**: follow the thrower in x too: `pivot = cast + Vector2(-4 dir, -26)` every frame.
3. **WB-D1 depth / scale**: phase b += 2 pi x 1.4 x dir x dt wrapped to [0, TAU); tri = triangle(b) as above; ball `spr.scale = 1 + b_lvl / 16 + 0.4 tri dir`; ball z = in front of the player when tri x dir > 0, behind when < 0 (D = 2500 tri dir: use z_index above / below the player's); link i z from i x D / 24 (links near the pivot follow the ball's side, the link on the ball stays at the player's depth).
4. **WB-L1 links**: link i at `position + (pivot - position) * i / 24` for i = 0 .. 23 (link 0 on the ball; today link 0 sits on the pivot); hide links 0..4 when |D| <= 0.3.
5. **WB-R2 ribbon**: `EdgeRibbon.make(parent, depth, [0x88ccffcc, 0xddeeff00, 0x88ccff88, 0xddeeff00], 0.05, 0.2)` fed each frame with (ball, midpoint ball-pivot), z with the ball's side; frees itself after the ball is gone.
6. Keep the box unscaled. Shared fix 2 remainder (`stage.bones` walk).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: every slot read (ctor, init, pre-step, activation, update, draw +0x24; +0x5c = shared release setter `0x8249c260`, used by this class for the hold end).
- [x] 2. Costs and gates: shared, CONFIRMED + built + tested (held type 1, refused in the air).
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1), pose 0xde held until B up and 0.7 s; built.
- [x] 4. Spawn: pivot (-4 f, -26), R 72, start angle by facing, 24 links; Godot built 2026-11-17 (all open IDs checked against the code): WB-P1 (pivot x follow).
- [x] 5. Object state machine: update read whole 2026-11-15 (ellipse + offset path, depth phase, 0.7 s SE timer, release); Godot built 2026-11-17 (all open IDs checked against the code): WB-M1.
- [x] 6. Boxes: read 2026-11-15 (plain unscaled OPD box, pierces, passes walls / guards, breaks bit-8 shots, flags with 0x20000); Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk; enemy use of `+0x18` = roadmap C4.
- [x] 7. Damage: shared formula, row 10; built and tested.
- [x] 8. Effects and draw: draw read whole 2026-11-15 (scale, depth swing, link layout and depths, ribbon blur; depth sign settled); Godot built 2026-11-17 (all open IDs checked against the code): WB-D1, WB-L1, WB-R2.
- [x] 9. Sounds: SE 0x19 when the timer passes 0.7 s (first one 0.7 s after the throw), the only sound call; Godot matches.
- [x] 10. Edge cases: hold release removes it on the next pre-step; push at Enter; Godot matches.
- [x] 11. Docs: FACTS Wrecking Ball line updated 2026-11-15; depth sign line added.
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open; slots marked NOT READ in the doc stay open (Xenon read, not settled by names).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `CShot_WreckingBall` (vtable Initialize + shared CShot_PlayerShot::PreUpdate / Shot::Terminate); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open; slots marked NOT READ in the doc stay open (Xenon read, not settled by names).

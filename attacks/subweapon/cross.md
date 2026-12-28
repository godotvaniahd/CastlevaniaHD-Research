# Cross (subweapon row 3)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 3 | Cross | `0x8251bfb0` (`0x821ee8e8`) | uy00 frame 0 (L9 frame 2) | pierces |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Cross | 10 | 60 | 20 f | 0x41 | 200 |

## Facts (verbatim)
- **Cross** (row 3): spawn + (forward 12, -12); straight at **300 px/s**; **state 0** until 120 px past the spawn x; **state 2 turn**:
  angle a from 0 to pi at **2 pi rad/s** (x0.25 while 3pi/8 < a < 5pi/8), vx = cos(a) x 300 forward (so 300 -> 0 -> -300, about
  0.875 s); **state 1 return** at 300 backwards until 120 px behind the spawn x, then **state 3**: fade over 0.5 s (still harmful),
  removed. In states 1..3 touching the thrower's body **catches it** (state 4, removed, `0x8251c370`). Tile contact (`0x8251c978`)
  and solid objects (`0x8251c9b0`): **bounce** vx 80 against its motion, vy -120, hit off, sound 0x32, gravity 588 to 300, fade 0.5 s.
  Spin 6 pi rad/s (x1.3 in the slow window); **sound 0x13 `SE_SW_CROSS` every 0.2 s** while flying; afterimages every 0.04 s
  (visual). Life cap 60 s. Damage also x Staurolite.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821ee8e8` (ctor `0x8251bfb0`).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8251bfb0` | shot base (category 1, id 3); spawn cast + (12,-12) | FAITHFUL | `BelmontCross.SPAWN` |
| +0x08 | `0x8251c1c0` | init: uy00 frame 0 (L9 frame 2), vx 300 x facing | FAITHFUL | `BelmontCross._start` |
| +0x14 | `0x8251c370` | pre-step: after the outward leg the thrower's body touching it = catch (state 4, removed) | FAITHFUL (doc) | `BelmontCross._caught` |
| +0x60 | `0x8251c2d0` | activation: depth, flip 2 when facing left (read 2026-11-10) | FAITHFUL | - |
| +0x68 | `0x8251c518` | update: out 120 px, turn 0..pi at 2 pi rad/s (x0.25 in 3pi/8..5pi/8), back 120 px behind, fade 0.5 s; spin 6 pi (x1.3 slow); **SE 0x13 every 0.2 s**; afterimage every 0.04 s; 60 s cap | FAITHFUL; afterimages built (`BelmontCrossGhost`, `subweapon_trail_test`) | `BelmontCross._update` |
| +0x6c | `0x8251c978` | tile contact -> calls the solid branch | FAITHFUL | `_on_tile` |
| +0x90 | `0x8251c9b0` | bounce vx 80 against the motion, vy -120, hit off, SE 0x32, gravity 588 to 300, fade 0.5 s | FAITHFUL code; never called (C1) | `_on_solid` |
| +0x94 | `0x825f4170` (stub) | pierces | FAITHFUL | - |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontCross`** (`godot/characters/belmont/attacks/belmont_cross.gd`). Damage also multiplies Staurolite (stat 0x1a) in `damage_of`. Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- Afterimages every 0.04 s are not drawn (known gap, visual).
- C1: the solid-object bounce (`0x8251c9b0`) is unreachable; C2 applies.
- `_caught()` needs `thrower.body_rect()`; fine for the player, untested for DLC thrower classes (Julius / Richter / Simon use the same host).

### Data closed 2026-11-10
- OPD p_uy00: frame 0 is 24 x 24, box (-8,-8) 16 x 16; frame 2 (level 9) is 32 x 32, box (-12,-12) 24 x 24.
- Hit flags `flags_of(1554)` = 0x20 | 0x800 | 0x20000 = 0x20820 (slash + holy). Row L1 10 .. L9 60 (x Staurolite), re-hit 20 f.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1).

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x8251c2d0` (+0x60) and the unread parts of `0x8251c518`; confirm which slot is the afterimage spawn. Expected: complete slot list.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** The turn angle table (`0x8292cc14` = 2pi, `0x8292cc18` = 6pi, 3pi/8..5pi/8 window) is doc-confirmed; verify the catch rule (which states, body box source) and the 60 s cap in the update. Expected: confirm or fix.
- **Step 6.** Boxes closed from data. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Afterimages every 0.04 s (class, alpha, count, lifetime) from `0x8251c518`; spin direction mirrors with facing. Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: SE 0x13 (every 0.2 s) and SE 0x32 (bounce) only. Open: none.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** own `0x8251c9b0`: **it reacts to an enemy guard / shield region** (Axe Knight raised shield, Final Guard halberd, minoHD, DRA3) with this slot; Godot calls `_on_solid` from nothing today (shared fix 2 wires it); slot **+0x94** none (pierces enemies and breakable shots). Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = +200 -> **no 0x20000** in the exe; Godot `flags_of` sets it (shared **G-F1**).
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10, class-specific part)
Read: activation `0x8251c2d0`, the effect part of the update `0x8251c518` (decompile), ghost ctor `0x8251ca90` (listing, partly) and `0x8251cc88` (decompile; the ghost's update: ghost vtable `0x821ee980` slot, CONFIRMED in pass 2).
- **Activation +0x60**: sprite depth id x 0.001 + `0x82900a78` + `0x8292cb9c`; facing left (`+0x19c`) -> flip 2. No spawn test.
- **Update, while the state `+0x1a0` < 3** (out / turn / back, not the bounce or fade): **SE 0x13 every 0.2 s** (`+0x178` timer, `0x82103d38`), and **every 0.04 s** (`+0x17c`, `0x821d5368`) a **ghost object** (0xa0 bytes, `0x8251ca90(angle +0x180, pos)`, handle `+0x1a4`) carrying the current spin angle.
- **Ghost** (`0x8251cc88`, ghost vtable `0x821ee980`): on its first update draws the Cross sprite part at depth (base x 0.5 + id x 0.001), layer `vt+0xb8(1)`, and spawns **rand(2, 5) particles** (class `0x8251cf18`, 0xb0 bytes: body not read); lives while its timer `+0x44` <= 0.5 s. Ghost alpha / scale over its life not read.
- Shared: o08 = +200 -> no 0x20000 (G-F1); +0x90 `0x8251c9b0` (bounce) on guard regions (shared fix 2); pierces enemies / breakable shots.

### Godot fix list (Cross)
1. **CR-G1 ghosts**: every 0.04 s while flying out / turning / coming back (not in the bounce or fade), leave a ghost of the Cross sprite at the current angle that lasts 0.5 s and emits rand(2, 5) sparkles (look and sparkle class read in pass 2 below; built CR-G1 / CR-K1).
2. Check SE 0x13 every 0.2 s stops when the bounce / fade starts (exe: only while state < 3).
3. Shared fix 2 (guard region -> `_on_solid` bounce), G-F1.

## Opus RE pass 2 (2026-11-15)
Read (decompile + listing): init `0x8251c1c0`, pre-step `0x8251c370`, update `0x8251c518` (whole), ghost ctor `0x8251ca90` / vtable `0x821ee980` (update `0x8251cc88`, draw `0x8251ce28`), sparkle ctor `0x8251cf18` / vtable `0x821ee9bc` (update `0x8251d150`, draw `0x8251d350`), sprite part slots (vt+0x50 = set scale `0x8225c100`). CONFIRMED unless tagged.
- **Init**: p_uy00 frame 0, **frame 2 at level 9** (`0x82483918(.., 0x821ee1bc, level byte == 8 ? 2 : 0)`); hit flag on; previous position `+0x190/+0x194` = spawn; velocity (300 x facing sign, 0). **No probe offset written** (C3: Cross probe (0, 0), CONFIRMED; Godot matches).
- **States `+0x1a0`**: 0 out -> **2** turn when (prev x - spawn x) x dir > 120 (`0x821c3110`); 2 turn: angle `+0x184` += 2 pi dt (x 0.25 between 3 pi / 8 and 5 pi / 8), vx = cos(angle) x 300 x dir, at >= pi -> **1** back; 1 back -> **3** fade when (prev x - spawn x) x dir < -120; 3 fade: `+0x174` += dt, falls (vy += 588.011 dt while < 300) only after a bounce, alpha 255 - 510 t, removed after 0.5 s; **4 caught** -> removed. Godot uses its own enum order, same transitions.
- **Spin**: angle `+0x180` += **s x b x k x 6 pi x dt** with s = -1 facing right / +1 facing left, k = 1.3 in the slow turn, **b = -1 after a bounce** (`+0x19d`): **the spin reverses when the Cross bounces**. Godot does not reverse it (CR-S1); facing sign: Godot `rotation += SPIN x dir` matches (FACTS "Sprite angle handedness": a positive exe angle turns counter-clockwise, Godot rotation = -angle; s = -1 facing right -> clockwise; CONFIRMED 2026-11-23).
- **Catch (pre-step)**: in states 1, 2, 3 (back, turn, fade; not out, not caught) the **segment from the previous centre `+0x190/+0x194` to the current centre** is tested against the thrower's body rectangle (owner handle `+0xa4` -> `0x82448dc8` body box -> `0x825ff700` rect -> segment test `0x82600008`); a hit -> state 4 (removed next update). Only the centre path counts, not the Cross's 16 x 16 box. Godot tests `body_rect().intersects(world_box())` (catches earlier and from farther away): CR-C1.
- **SE 0x13 every 0.2 s and a ghost every 0.04 s** only while state < 3 (out / turn / back): timers `+0x178` (0.2) and `+0x17c` (0.04, `0x821d5368`), each reset to 0 when passed.
- **Ghost** (0xa0 bytes, update `0x8251cc88`, draw `0x8251ce28`): a copy of the Cross sprite with **frame 1 (frame 3 at level 9)** (p_uy00; the ghost frames next to the Cross frames 0 / 2), at the Cross position and **its angle at spawn**, flipped with the facing; first update: depth 65.536 x 0.5 + id x 0.001 + global, layer 1, and **rand(2, 5) sparkles** at its position; drawn each frame with **alpha 255 - 510 age**; removed after **0.5 s** (`0x82103838`). It does not move.
- **Sparkle** (0xb0 bytes, ctor `0x8251cf18`): p_uy00 **anim 0** played from the start (`0x8225cec0(part, 0, 1, 0, 1, 0.0)`); direction **a = frand(0, 2 pi)**, **v = 18 x (cos a, sin a)** px/s, life **frand(0.2, 0.8) s**; first update: depth as the ghost, layer 1, **rotation a**, part vt+0xec(0.3) = **anim speed 0.3** (anim part vtable `0x821e1408` slot +0xec = `0x8225d170`: stores part `+0x50` and sprite `+0x20`; the clock `0x823d3330` adds `+0x20 x dt`; FACTS "Sprite part slot vt+0xec"; CONFIRMED 2026-11-23: the sparkle anim runs at 0.3 x speed; Godot built 2026-11-23, BS-I-3), **scale 0.4**; each update pos += v dt, removed when age > life; alpha = **255 x (1 - age / life)**. No gravity.
- **Rule 9 / step 6**: flags 0x80000002 | 0x20 (o06 element 0) | Staurolite factor in the damage; o08 +200 -> no 0x20000 (G-F1 built); |200| -> shot `+0x18` (enemy-side use = roadmap C4); +0x94 stub: **pierces enemies and breakable shots** (breaks bit-8 shots, flies on); guard region (0x10) -> +0x90 `0x8251c9b0` bounce (built through `CharacterSpells._is_guard`). Tile contact `0x8251c978` -> the same bounce.

### Godot fix list (Cross, pass 2; replaces fix 1 of 2026-11-10)
1. [x] **CR-G1 ghosts** (built 2026-11-16, `BelmontCrossGhost`): every 0.04 s (timer reset to 0) while out / turning / back: a ghost node = p_uy00 frame 1 (3 at level 9) at the Cross position, rotation = the Cross rotation at that moment, flip with the facing, alpha 255 - 510 t, freed after 0.5 s; on its first frame it spawns rand(2, 5) = **2..4** sparkles (exe rand(a, b) = a .. b - 1: `randi_range(2, 4)`).
2. [x] **CR-K1 sparkles** (built 2026-11-16): p_uy00 anim 0 from the start, scale 0.4, rotation a, v = 18 (cos a, sin a), a = frand(0, TAU), life frand(0.2, 0.8), alpha 255 (1 - t / life), freed at the end; z with the ghosts (behind the Cross).
3. [x] **CR-C1 catch** (built 2026-11-16): `_caught()` = the segment from the previous position to the current position intersects `thrower.body_rect()` (states turn / back / fade, as now).
4. [x] **CR-S1** (built 2026-11-16): after `_on_solid` the spin direction is reversed.
5. Shared fix 2 remainder (`stage.bones` walk).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: every slot read (2026-11-10 + pass 2 2026-11-15: init, pre-step, update, ghost and sparkle classes; +0x5c = shared release setter, unused); Godot gaps in the fix lists.
- [x] 2. Costs and gates: shared, CONFIRMED + built + tested (MP `o10`, `level_of`, `slot_for`, `CharacterSpells.request`).
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot matches (G-S1 air fallback only).
- [x] 4. Spawn: (12, -12), speed 300, facing, frame 0 / 2, probe (0, 0) (2026-11-15).
- [x] 5. Object state machine: read 2026-11-15 (states, turn, fade, catch segment, 60 s cap); Godot built 2026-11-17 (all open IDs checked against the code): CR-C1, CR-S1.
- [x] 6. Boxes: read 2026-11-15 (pierces, breaks bit-8 shots, guard bounce, flags); Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk; enemy use of `+0x18` = roadmap C4.
- [x] 7. Damage: shared formula + Staurolite factor (stat 0x1a), row 3; built and tested.
- [x] 8. Effects and draw: ghost and sparkle classes read whole 2026-11-15; Godot built 2026-11-17 (all open IDs checked against the code): CR-G1, CR-K1.
- [x] 9. Sounds: SE 0x13 every 0.2 s only while state < 3, SE 0x32 on the bounce; Godot plays both and stops 0x13 in the fade.
- [x] 10. Edge cases: push at Enter, shots outlive the cast (shared doc 5); Godot matches.
- [x] 11. Docs: FACTS Cross line updated 2026-11-15; open builds in this fix list.
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag; vtable `0x821ee8e8` / ctor `0x8251bfb0` read, bounce / catch values CONFIRMED.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `CShot_Cross` vtable = the shared game-object shot layout (`Initialize`, `PreUpdate`, `UpdateSerial`, `PostUpdate`, `Draw`, `OnHitCallbackRoot` / `OnHitCallbackCommon` / `OnHitCallback`, `OnHitObject`-style hit hooks, `Destroy` / `Finish`, `GetRecoverHP`) = the Xenon vtable slots already tabulated in the routines table (init / pre-step / update / draw / hit events). Visual children `CEffect_CrossAfterimage` / `CEffect_CrossStar` are PS3 effect classes matching our trail / star effect; the thrower catch (state 4) and tile / solid bounce sit in the shot class. Values Xenon-CONFIRMED; no mismatch. (`CShot_ThunderCross*` / `Shot_BloodyCross` are other attacks, not this row.)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `CShot_Cross`, `CEffect_CrossAfterimage`, `CEffect_CrossStar`.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

**Path corrected 2026-12-28** by running the original ([shared/subweapon-shot.md](../shared/subweapon-shot.md) "Paths compared"): the 120 px tests of states 0 and 1 use the position before the move (`+0x190`, stored by the pre-step `0x8251c370`), the way back keeps the turn's last speed, a catch removes the Cross on the following update.

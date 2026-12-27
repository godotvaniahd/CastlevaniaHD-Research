# Grenade (subweapon row 11)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 11 | Grenade | `0x82527100` (`0x821eee78`) | uy02 frame 17 (L9 18) | explodes |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Grenade | 10 | 60 | 20 f | 8 | -400 |

## Facts (verbatim)
- **Grenade** (row 11): spawn + (forward 10, -8), velocity (forward 150, +100), probe (0, 3); **hit flag off while flying**; fuse
  **1 s** (`+0x178`; -1 = at once if spawned in a floor); gravity 588 to 300, spins with the fuse. Tile contact (`0x82527a98`)
  bounces: wall vx x -0.7, vy x 0.8; floor / ceiling vx x 0.7, vy x -0.8 (wall vs floor by the contact normal `0x82483d08`; slopes: vy x -0.8, vx x 0.9, reversed when it runs into the slope; then a 4 px push-out along the new velocity; CONFIRMED 2026-11-15, pass 2). At 0 the grenade
  stops and **explodes**: hit flag on, an explosion effect (`p_com01`, `0x82527898`) every 0.05 s, **1 + (b + 6) explosions** (0.35 s at L1,
  0.75 s at L9), **sound 0x1a `SE_SW_GRENADE`** 0.05 s after the blast starts (`+0x180`, `0x82527734..0x82527770`; built 2026-12-27), plus an extra hit box (`0x825274b0`, state 1): x +-(10 + 0.75 b), from y up
  16 + 6 x n (n = explosions so far) (box edges CONFIRMED 2026-11-15, pass 2).

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821eee78` (ctor `0x82527100`); the box slot +0x78 is class-specific.

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82527100` | shot base (category 1, id 11); spawn cast + (10,-8); v (150, +100) x facing | FAITHFUL | `BelmontGrenade.SPAWN`, `V0` |
| +0x08 | `0x82527380` | init: uy02 frame 17 (L9 18), hit flag off, probe (0,3), fuse 1 s (-1 if spawned in a floor) | FAITHFUL | `BelmontGrenade._start` |
| +0x14 | `0x82547078` | pre-step: life += dt, > 10 s -> removed (read 2026-11-15) | FAITHFUL | `_update` |
| +0x60 | `0x825273e8` | activation: depth; floor probe at the spawn -> fuse -1 (read 2026-11-15) | FAITHFUL | `_start` |
| +0x68 | `0x825276a8` | update: fuse, gravity 588..300, spin with the fuse; at 0: stop, hit on, **SE 0x1a**, an explosion effect (`0x82527898`, p_com01) every 0.05 s, b + 6 more | FAITHFUL; effect placement / look CONFIRMED 2026-11-15 (GR-E1 / GR-E2 built) | `_update`, `_explode`, `_blast_fx` |
| +0x6c | `0x82527a98` | tile: bounce wall (-0.7, 0.8), floor / ceiling (0.7, -0.8), slopes (0.9, -0.8: VMX) | FAITHFUL (slope sign rule + normal + push-out read 2026-11-15, GR-B1 / GR-B2 built) | `_on_tile` |
| +0x78 | `0x825274b0` | extra explosion box: x +-(10 + 0.75 b), from y up 16 + 6 n (n = explosions so far) | FAITHFUL (CONFIRMED 2026-11-15) | `blast_rect`, `hit_rects` |
| +0x90 | `0x82527f10` | solid object (only while its region is live): removed | FAITHFUL code; never called (C1) | `_on_solid` |
| +0x94 | `0x825f4170` (stub) | no enemy response | FAITHFUL | - |
| effect | `0x82527898` | explosion placer: column of int((b + 1) / 3) + 1 effects (`0x82527f78`, unread) at x, y - 4 n + cumulative 4 i (read 2026-11-10) | offsets CONFIRMED, effect look unread (GR-E1) | `_blast_fx` |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontGrenade`** (`godot/characters/belmont/attacks/belmont_grenade.gd`). The blast effect plays the p_com01 fire anim (`a000`). Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- (closed 2026-11-15) The explosion effect: placer `0x82527898` and effect `0x82527f78` read (p_com01 anim 0 once, column placement, jitter); built GR-E1 / GR-E2.
- (closed 2026-11-15) Blast box edges and the slope bounce factors read (pass 2); built.
- C1: `0x82527f10` unreachable; C2 applies (fire element: breakable shots).

### Data closed 2026-11-10
- OPD p_uy02: frame 17 is 16 x 16, box (-6,-6) 12 x 12; frame 18 (level 9) is 16 x 24, box (-6,-5) 12 x 12.
- Hit flags `flags_of(1562)` = 0x100 | 0x20000 = 0x20100 (fire), `o08` -400, re-hit 20 f. Row L1 10 .. L9 60, MP 12.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1). The grenade becomes harmful only at the blast; the blast box (fire) is the breaker.

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x82547078` (shared pre-step), `0x825273e8`, the effect `0x82527898` and the box routine `0x825274b0` (VMX). Expected: slot list + the effect class.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** (done 2026-11-15, pass 2) Slope bounce factors and the wall / floor decision read from `0x82527a98`.
- **Step 6.** Boxes closed from data; the blast box edges (VMX `0x825274b0`) are open. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Read effect `0x82527898`: sprite / anim id, per-blast offset, scale, additive, lifetime (done 2026-11-15: p_com01 anim 0 once, pass 2). Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: SE 0x1a only (update). Open: none.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** own `0x82527f10`: **it reacts to an enemy guard / shield region** (Axe Knight raised shield, Final Guard halberd, minoHD, DRA3) with this slot; Godot calls `_on_solid` from nothing today (shared fix 2 wires it); slot **+0x94** none (pierces enemies and breakable shots). Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = -400 < 0 -> **0x20000 is right** in Godot.
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10, class-specific part)
Read: explosion placer `0x82527898` (decompile). The effect class ctor `0x82527f78` (0x9c bytes) and its update were not read.
- **Each call** (every 0.05 s during the blast) places **n = int((b + 1) / 3) + 1** effect objects (`0x82527f78`) in a **vertical column at the grenade's x** (no random x): y starts at pos.y - 4 n and each next one adds 4 x its index to the previous y (offsets 0, +4, +8 cumulative: y0, y0 + 4, y0 + 12, y0 + 24); placement stops if an effect cannot be registered. Constant `0x821c070c` = 4.
- Shared: o08 = -400 -> 0x20000 right; +0x90 `0x82527f10` on guard regions (shared fix 2); pierces enemies / breakable shots.

### Godot fix list (Grenade)
1. **GR-E1**: `_blast_fx` places n = int((b + 1) / 3) + 1 effects per call in a column at the grenade x, y0 = y - 4 n, then y += 4 i (cumulative), instead of one effect at a random x (`randf_range(-r, r)`) and y - 6 x blasts. Effect look (`0x82527f78`) unread: keep the p_com01 anim until read (roadmap).
2. Shared fix 2.

## Opus RE pass 2 (2026-11-15)
Read: pre-step `0x82547078` (listing), activation `0x825273e8`, tile contact `0x82527a98` (decompile + listing for the factor tables), blast box `0x825274b0`, explosion effect ctor `0x82527f78` (+ listing tail) and its vtable `0x821eef10` (update `0x82528268`, draw `0x825282f8`), contact normal `0x82483d08` (shared doc 7). CONFIRMED unless tagged.
- **Pre-step**: life `+0x170` += dt, > **10 s** -> removed (shared with other classes; a grenade normally ends far earlier).
- **Activation**: sprite depth (id x 0.001 + globals); **floor probe at the spawn point** (`0x823c2d80` != 0) -> fuse = -1 (explodes on the first update). Godot uses `solid_at(position)` (same in practice).
- **Tile contact** (skipped while done `+0x17`, flag `+0x189` or exploding `+0x18c` > 0):
  - **slope tile** (t & 0xc0, floor or ceiling alike): vy x **-0.8**; vx x **0.9** keeping its sign, **or reversed (x -0.9) when it runs into the slope**: bit 4 clear and vx < 0, or bit 4 set and vx > 0 (`0x821f9210` 0.9, `0x821f9220` -0.8).
  - **flat tile**: n = contact normal `0x82483d08`; |n.y| > 0.5 (floor / ceiling): vx x **0.7**, vy x **-0.8**; |n.x| > 0.5 (wall): vx x **-0.7**, vy x **0.8**; neither: velocity unchanged.
  - Then always: position += normalize(new v) x **4** (push-out along the new velocity).
  Godot: slope factor without the sign rule, wall test "solid 4 px ahead and 4 up" instead of the normal (GR-B1, GR-B2).
- **Blast box +0x78 `0x825274b0`** (while exploding, state `+0x18c` = 1): the frame box (base `0x824844b8`) plus a box from x - (10 + 0.75 b) to x + (10 + 0.75 b), y - (16 + 6 n) to y (n = `+0x184`), registered with the shot's power / re-hit / flags (`0x823c4c40`). CONFIRMED (closes the old VMX edge guess); Godot `blast_rect` matches.
- **Explosion effect** (0x9c bytes, ctor `0x82527f78`; closes GR-E1's look): **p_com01 anim 0** played once from the start (`0x8225cec0(.., 0, 0, 1, 1)`), shown, depth as the grenade (id x 0.001 + globals), layer 1; position = the placer point + (**frand(-3, 3), -frand(0, 6)**) (a last frand(10, 14) result is discarded); it does not move; update removes it when the anim has ended; draw shows it at its position. Godot `_fx_at` plays `a000` once at the placer point: only the jitter is missing (GR-E2).
- **Rule 9 / step 6**: harmless in flight (hit flag off); while exploding the frame box and the blast box hit with flags 0x80000002 | 0x100 (element 3) | **0x20000** (o08 -400 < 0, built), |400| -> shot `+0x18` (enemy use = roadmap C4); +0x94 stub: **pierces enemies and breakable shots** (the blast breaks bit-8 shots); guard region (0x10) -> +0x90 `0x82527f10` (removed; only reachable while exploding).

### Godot fix list (Grenade, pass 2)
1. [x] **GR-B1 slope bounce** (built 2026-11-16): `vel.y *= -0.8`; `vel.x *= -0.9` when (`t & 4 == 0` and `vel.x < 0`) or (`t & 4 != 0` and `vel.x > 0`), else `vel.x *= 0.9`.
2. [x] **GR-B2 flat bounce** (built 2026-11-16): n = `contact_normal()` (shared fix 5): `abs(n.y) > 0.5` -> (x 0.7, x -0.8); `abs(n.x) > 0.5` -> (x -0.7, x 0.8); else unchanged; then the 4 px push-out (as now).
3. [x] **GR-E2 explosion jitter** (built 2026-11-16): each effect at the placer point + (randf_range(-3, 3), -randf_range(0, 6)).
4. Shared fix 2 remainder (`stage.bones` walk).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: every slot read (2026-11-10 + pass 2 2026-11-15: pre-step, activation, tile, blast box, effect class; +0x5c = shared release setter, unused); Godot gaps in the fix lists.
- [x] 2. Costs and gates: shared, CONFIRMED + built + tested.
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot matches (G-S1 air fallback only).
- [x] 4. Spawn: (10, -8), velocity (150, 100), probe (0, 3), fuse 1 s (-1 on a floor at the spawn point); built.
- [x] 5. Object state machine: read 2026-11-15 (fuse, 10 s cap, slope / flat bounce, push-out, blasts); Godot built 2026-11-17 (all open IDs checked against the code): GR-B1, GR-B2.
- [x] 6. Boxes: read 2026-11-15 (blast box edges CONFIRMED, pierces, breaks bit-8 shots, guard slot, flags with 0x20000); Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk; enemy use of `+0x18` = roadmap C4.
- [x] 7. Damage: shared formula, row 11; built and tested.
- [x] 8. Effects and draw: explosion effect read whole 2026-11-15 (p_com01 anim 0 once, jitter, depth); Godot built 2026-11-17 (all open IDs checked against the code): GR-E2 (jitter only).
- [x] 9. Sounds: SE 0x1a at the explosion is the only sound call in the class range; played.
- [x] 10. Edge cases: push at Enter, shots outlive the cast (shared doc 5); Godot matches.
- [x] 11. Docs: FACTS Grenade line updated 2026-11-15.
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag; vtable `0x821eee78` / ctor `0x82527100` read, bounce factors CONFIRMED 2026-11-15.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `CShot_Grenade` vtable = the shared game-object shot layout (`Initialize`, `PreUpdate`, `UpdateSerial`, `PostUpdate`, `Draw`, `OnHitCallbackRoot` / `OnHitCallbackCommon` / `OnHitCallback`, `OnHitObject`-style hit hooks, `Destroy` / `Finish`, `GetRecoverHP`) = the Xenon vtable slots already tabulated in the routines table (init / pre-step / update / draw / hit events). Fuse + explode-on-end behaviour sits in the one shot class. `CShot_Bomb` is a UI `Element`-derived effect (not a game-object shot), so not this row's twin. Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `CShot_Grenade`.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

**Build status (Sonnet, 2026-11-10):** GR-E1 placer built. **Open (2026-11-15):** GR-B1, GR-B2, GR-E2, shared fix 2, render.

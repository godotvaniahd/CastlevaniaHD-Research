# Ricochet Rock (subweapon row 4)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 4 | Ricochet Rock | `0x82538fc0` (`0x821ef9b0`) | uy00 anim 0 | pierces |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Ricochet Rock | 6 | 48 | 12 f | 4 | 150 |

## Facts (verbatim)
- **Ricochet Rock** (row 4): spawn + (forward 16, -16); velocity **400 px/s at pi/8 below forward** (vx = cos x 400, vy = sin x 400);
  probe = direction x 4. Tile contact (`0x825396b0`): reflects the velocity off the tile surface (wall: x flips, floor / ceiling: y
  flips; slopes by their steepness normals (+-1, +-s'), s' = 1 / 2 / 4 by (t >> 6) & 3, reflected only when moving into the surface, renormalised to 400; CONFIRMED 2026-11-15, pass 2), speed stays 400, **sound 0x16
  `SE_SW_JEWEL`** per bounce. Harmful for **3 + 0.25 b s**, then fades over 0.5 s (hit off) and is removed at 4 + 0.25 b s
  (`0x82539430`). Solid object (`0x8253a318`): halves and reverses the velocity, hit off, removed. Removed at once if spawned in a
  floor. Coloured trail (visual).

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821ef9b0` (ctor `0x82538fc0`).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82538fc0` | shot base (category 1, id 4); spawn cast + (16,-16) | FAITHFUL | `BelmontRicochet.SPAWN` |
| +0x08 | `0x82539218` | init: uy00 anim 0, v = 400 at pi/8 below forward, probe = direction x 4, removed at once if spawned in a floor | FAITHFUL | `BelmontRicochet._start` |
| +0x14 | `0x82539430` | pre-step: harmful 3 + 0.25 b s, fade 0.5 s, removed at 4 + 0.25 b s | FAITHFUL | `BelmontRicochet._update` |
| +0x60 | `0x82539318` | second init (spawn check) | NOT READ | - |
| +0x68 | `0x82539488` | update: line trail (blue, 0.5 s), life 3 + 0.25 b then 0.5 s alpha fade, removal | read 2026-11-10; trail built (R-T1, `subweapon_trail_test`) | `BelmontRicochet._update` |
| +0x6c | `0x825396b0` | tile contact: reflect off the tile normal (wall: x flips, floor / ceiling: y flips, slopes 45 / 22.5 degrees), speed stays 400, **SE 0x16** per bounce | FAITHFUL (slope table read 2026-11-15, RR-B1..B3 built) | `BelmontRicochet._on_tile` |
| +0x90 | `0x8253a318` | solid object: velocity halved and reversed, hit off, removed | FAITHFUL code; never called (C1) | `_on_solid` |
| +0x94 | `0x825f4170` (stub) | pierces | FAITHFUL | - |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontRicochet`** (`godot/characters/belmont/attacks/belmont_ricochet.gd`). Tile reflection uses a swept axis test (`prev`, V 2026-10-31). Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- (closed 2026-11-15) Slope reflection: read in pass 2 (1:1 / 1:2 / 1:4 normals), RR-B1 built. V (roadmap): "Ricochet Rock on slopes" is the open play check.
- The coloured trail is not drawn (known gap).
- C1 (solid object), C2 apply.

### Data closed 2026-11-10
- OPD p_uy00 anim 0 = frames 8..11, 2 ticks each (0.133 s per loop); all four frames: box (-4,-4) 8 x 8.
- Hit flags `flags_of(1555)` = 0x80 | 0x20000 = 0x20080. Row L1 6 .. L9 48, re-hit 12 f.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1).

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x82539318`, `0x82539488` (update, trail) and the VMX body of `0x825396b0`. Expected: slot list + the reflection maths.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** Read `0x825396b0` with the VMX listing (`tools/ghidra/ppcd.py`): the normal for every tile byte incl. 22.5 degree slopes and how the reflected velocity is renormalised (Godot renormalises to 400). Expected: the exact rule; fix `_on_tile`.
- **Step 6.** Box closed from data (8 x 8). Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Coloured trail: class, colour per level, spawn interval (from `0x82539488`). Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: only SE 0x16 occurs in the class range `0x82538f00..0x8253a400`; played per bounce. Open: none.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** own `0x8253a318`: **it reacts to an enemy guard / shield region** (Axe Knight raised shield, Final Guard halberd, minoHD, DRA3) with this slot; Godot calls `_on_solid` from nothing today (shared fix 2 wires it); slot **+0x94** none (pierces enemies and breakable shots). Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = +150 -> **no 0x20000** in the exe; Godot `flags_of` sets it (shared **G-F1**).
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10)
Read: update `0x82539488`, init `0x82539318`, ctor `0x82538fc0`, shot base ctor `0x82534a18` (decompile). The tile reflection body `0x825396b0` (3172 b, VMX) was not re-read.
- **Line trail** (update state "alive", `+0x17d` == 0): first update makes the trail class `0x82235320` (same effect as the Knife's, knife.md) with **depth 0.9** (`0x821bd4a8`, absolute) and handle `+0x188`; every later update adds the rock position `+0x2c`. Colours by `+0x168` (= the category the ctor passes to the shot base, `0x82534a18` `param_1[0x5a]`; Jonathan's factory passes category 1): **category 1: new `+0x3c` = 0x3030ffff, old `+0x40` = 0xffffff00 (blue -> clear)**; any other category: new 0xff3030ff, old 0xff303000 (red). Times `+0x48` = 0.2, `+0x4c` = 0.3 (keep 0.5 s, full colour for the newest 0.2 s, lerp k = (t - (now - 0.5)) / 0.3). Points keep coming during the fade (the trail follows the rock until it is removed).
- **Colour byte order settled**: the rock's own fade writes the sprite colour `-256 - int(510 t - 255)` = 0xffffffff at t = 0 down to 0xffffff00 at t >= 0.5 s, so **the low byte is alpha** (R G B A); the trail colours read the same way (0xff3030ff = opaque red, 0x3030ffff = opaque blue), which also fixes the Knife / Death reading (DeathEyeTrail is right).
- **Life**: age `+0x170` > 3 + 0.25 x b (`0x821be748` 3, `0x82103a2c` 0.25) -> `+0x174` += dt, colour as above, hit flag off; the doc's removal at 4 + 0.25 b stands (`+0x17d` -> `+0x17 = 1` the next update).
- **Init** `0x82539318`: sprite depth = id x 0.001 + the global depth bases `0x829010c0` + `0x8292d930`; sprite shown; facing-left flag -> sprite flip 2; **floor at the spawn point (`0x823c2d80`) -> removed at once**; hit flag on.
- Ctor: spawn = cast point + (x by facing: `0x821bdd38` / `0x821cb36c`, y - `0x821f89f0`) = the documented (16, -16) (constants not re-printed).

### Godot fix list (Ricochet Rock)
1. **R-T1 trail**: `BelmontRicochet` gets the same `LineTrail` as the Knife (knife.md K-T1): fed with `position` every physics frame from the first update until removal (also during the fade), keep 0.5 s / full 0.2 s, colours new (0x30, 0x30, 0xff, 0xff) -> old (0xff, 0xff, 0xff, 0x00) (R G B A); z = depth 0.9 relative to the shot layer (behind the rock).
2. Header line 5 ("The coloured trail is not drawn") -> replace with the trail.
3. Shared: no 0x20000 in the flags (o08 = +150, G-F1); +0x90 `0x8253a318` on guard regions (shared fix 2); pierces enemies / breakable shots (no +0x94).

## Opus RE pass 2 (2026-11-15)
Read (decompile + capstone listing for the table loads): activation `0x82539318`, tile contact `0x825396b0` (3172 b, whole), its flat-normal helper `0x8253a408` (whole). CONFIRMED unless tagged.
- **Activation +0x60 `0x82539318`**: sprite depth (id x 0.001 + globals), shown, flip 2 when facing left; a floor at the spawn point (`0x823c2d80` != 0) removes it; hit flag on.
- **Tile contact +0x6c `0x825396b0`** (tile byte t at the probe point P = position + probe):
  1. Done flag `+0x17d` set -> nothing. **A tile without slope bits that has bit 8, 4 (spikes), 0x20 (half cell) or 0x10 is ignored: the rock flies through it.**
  2. **Same 16 px cell as the last bounce** (`+0x180/+0x184` = P >> 4) -> nothing (one bounce per cell); the cell is stored after every call.
  3. Slope tile at P (t & 0xc0): use its normal (below). Flat tile: read the cells one step back along each axis, (P.x - 15 sign(vx), P.y) and (P.x, P.y - 15 sign(vy)); if both are empty -> flat normal; if one of them is a slope (the one along the smaller velocity component is tried first) -> that slope's normal; otherwise a line probe from P - v x (frame step) to P (`0x823c37d0` mode 3) moves the contact point and a slope there gives its normal, else the flat normal.
  4. **Flat normal** (`0x8253a408(point)`): x-back test at point.x -/+ 7 (against vx) and y-back test at point.y -/+ 7 (against vy) with "non-zero and (slope or none of bits 8 / 4 / 0x20 / 0x10)"; x-back solid only -> **floor / ceiling** (vy flips); y-back solid only, or neither -> **wall** (vx flips); both -> the smaller of the vertical probe depth (floor `0x823c2d80` / ceiling `0x823c29c8`) and the wall probe depth (`0x823c2720` / `0x823c2468`) decides (vertical <= wall -> floor / ceiling). The flip keeps the speed.
  5. **Slope normal** from the tile byte: steepness s = (t >> 6) & 3: **1 -> 1:1 (45 deg), 2 -> 1:2, 3 -> 1:4**; floor slopes (bit 2 clear): bit 4 set n = (-1, -s'), clear n = (1, -s'), ceiling slopes (bit 2 set): bit 4 set n = (1, s'), clear n = (-1, s'), with s' = 1 / 2 / 4 for s = 1 / 2 / 3 (y down; tables `0x821f8a50` -1, `0x821f8ab0` 1, `0x821f8940` 2, `0x821f8ae0` 4, `0x821f8d40` -2, `0x821f8d50` -4, read from the listing; the decompile's 3.0 lane is a mislabel). Reflection only when the rock moves **into** the surface (angle between v and n > 90 deg, `0x825c0d50`): v' = normalize(v - 2 (v . n^) n^) x **400** (`0x821f8ea0`).
  6. After a bounce: **probe = v^ x 4** (`0x821f8ae0`), **SE 0x16** at the rock.
  Godot `_on_tile`: the 45 deg normals match the exe for s = 1 (0x41 / 0x45 / 0x43 / 0x47); it ignores s = 2 / 3 (treats them as 45 deg), bounces off spikes / half cells, has no same-cell guard and uses a swept axis test for flat tiles (close to the back-cell rule, V-checked 2026-10-31): RR-B1..B3.
- **Rule 9 / step 6**: flags 0x80000002 | 0x80 (element 2), o08 +100 -> no 0x20000 (built); |o08| -> shot `+0x18` (enemy use = roadmap C4); +0x94 stub: **pierces enemies and breakable shots** (breaks bit-8 shots, flies on); guard region (0x10) -> +0x90 `0x8253a318` (velocity x -0.5, hit off, removed; built via `CharacterSpells._is_guard`).

### Godot fix list (Ricochet Rock, pass 2)
1. [x] **RR-B1 slope steepness** (built 2026-11-16): in `_on_tile`, n = (+-1, +-s') with s' = 1 / 2 / 4 for (t >> 6) & 3 = 1 / 2 / 3 and the signs above; reflect only when `vel.dot(n) < 0`; `vel = reflected.normalized() * 400`.
2. [x] **RR-B2 ignored tiles** (built 2026-11-16): return without bouncing when `t & 0xc0 == 0` and `t & (8 | 4 | 0x20 | 0x10) != 0`.
3. [x] **RR-B3 one bounce per cell** (built 2026-11-16): keep the last bounce cell `Vector2i(floor(P / 16))`; skip when equal; update it on every call.
4. (Optional, ~99 %) flat tiles: replace the swept axis test with the back-cell rule of step 4 (offsets 15 / 7 px); keep the swept test if a render shows no difference.
5. Shared fix 2 remainder (`stage.bones` walk).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: every slot read (2026-11-10 + pass 2 2026-11-15: activation, tile contact, flat-normal helper; +0x5c = shared release setter, unused); Godot gaps in the fix lists.
- [x] 2. Costs and gates: shared, CONFIRMED + built + tested.
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot matches (G-S1 air fallback only).
- [x] 4. Spawn: (16, -16), pi/8 launch, 400 px/s, probe x 4, spawn-in-floor removal (activation read 2026-11-15).
- [x] 5. Object state machine: read 2026-11-15 (whole tile contact, slope table, flat rule, ignored tiles, cell guard); Godot built 2026-11-17 (all open IDs checked against the code): RR-B1..B3 (B4 optional).
- [x] 6. Boxes: read 2026-11-15 (pierces, breaks bit-8 shots, guard slot, flags); Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk; enemy use of `+0x18` = roadmap C4.
- [x] 7. Damage: shared formula, row 4; built and tested.
- [x] 8. Effects and draw: line trail (blue for the player, 0.5 s) built (R-T1, `LineTrail`), fade 0.5 s by alpha, depth / flip at activation; the trail frees itself (`subweapon_trail_test`).
- [x] 9. Sounds: SE 0x16 per bounce is the only sound call in the class range; built.
- [x] 10. Edge cases: push at Enter, shots outlive the cast (shared doc 5); Godot matches.
- [x] 11. Docs: FACTS Ricochet line updated 2026-11-15; open builds in this fix list.
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `CShot_RicochetRock` (vtable Initialize + shared CShot_PlayerShot::PreUpdate / Shot::Terminate; the Lerajie soul cross-refs it); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open.

**Build status (Sonnet, 2026-11-10):** R-T1 trail built, G-F1 in. **Open (2026-11-15):** RR-B1..B3, shared fix 2, render.

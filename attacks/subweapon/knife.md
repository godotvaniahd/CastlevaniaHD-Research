# Knife (subweapon row 0)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 0 | Knife | `0x8252b0d8` -> `0x8252b158` (`0x821ef2f8`) | uy00 frame 15 | gone on enemy |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Knife | 4 | 24 | 1 f | 4 (element 2) | 50 |

## Facts (verbatim)
- **Knife** (CONFIRMED): spawned at hand + (forward 14, y -10); flies straight at **600 px/s** forward (`0x821c6d4c`), vy 0. The
  level byte `+0x9e` (= level - 1, as for souls) sets the count: **level 1-4 one knife, 5-8 two, 9 three**; the extra knives are
  spawned by the first one at offsets (15,-12) / (13,-8) for two, (14,-10) / (16,-14) / (12,-6) for three. (A character with
  vt+0x240 == 10 gets x -8 / y +6; not Jonathan.)
**Built 2026-10-26 (J3, J9, J4):** `BelmontSubweapons` + `BelmontShot` and one class per behaviour (CHARACTERS.md "Belmont parts"): all twelve subweapons, the held Wrecking Ball, the knife's tile bounce, candles, use counters from every subweapon hit; not seen in play. Tests `jonathan_subweapon_test`, `jonathan_knife_test`, `jonathan_subweapons_all_test`.

## Section copy (verbatim)
Class vtable `0x821ef2f8`; slots: +0x08 init `0x8252b578`, +0x14 pre-step `0x8252b7b0`, +0x30 collision event (shot base `0x82534be0`),
+0x60 `0x8252b6a8`, +0x68 update `0x8252b7e8`, +0x6c `0x8252bc00`, +0x90 `0x8252bc98`, +0x94 `0x8252bd18`. State `+0x180`:
- **Sprite**: part `data/opd/skill/uy/p_uy00` set up with argument 0xf (`0x82483918(this, p_uy00, 0xf)`) = **frame 15** (22 x 8 blade,
  hit box (-10,-2) 16 x 4); the OPD has one anim (Summon Spirit), so 0xf as a frame id fits. Frame CONFIRMED by the argument; `0x82483918` is the static-frame part loader, its id an OPD
  frame index (CONFIRMED 2026-11-19, FACTS "Alucard P_ARSW01").
- **Hit box** = the frame's OPD box, registered by the shot base collision loop (vtable +0x78 = `0x824844b8`, same as the weapon
  objects, ATTACK_AND_CANDLES.md 3b). Power `+0x110` and re-hit `+0x114` are set by the shot base ctor `0x82534a18` (damage below).
- **State 0, flight**: vx +-600, vy 0, no gravity, **no life timer** except a 60 s cap (`+0x170 += dt`, > 60 -> state 2,
  `0x821c3000`). Spawn check (slot +0x60): if a solid tile is at the spawn point (`0x823c29c8`) the knife is removed at once.
  Off-screen removal: none (CONFIRMED 2026-11-10: no room / camera cull in `0x824823a0`; the map border is a solid tile for the probe).
- **Collision event** (shot base `0x82534be0`, kind 2 = touch): the other region has flag 0x10 (an enemy guard / shield region, CONFIRMED: shared/subweapon-shot.md 3) ->
  slot +0x90 = **bounce**; the other is a hittable object (region flag 8 and object flags & 7) -> slot +0x94 = **gone at once**
  (state 2, hit flag `+0xc0` cleared, sprite hidden). So **a knife hits one enemy and ends; it does not pierce** (the two branches
  are CONFIRMED; flag 8 = enemy bodies and breakable enemy shots, 0x10 = guard regions: CONFIRMED 2026-11-10, shared doc 3).
- **Bounce (state 1)**: from a **tile** (slot +0x6c `0x8252bc00`, called by the object update when the probe point pos + (+-2, 0),
  +-5 at level 9, enters a tile): vx **120 backwards**, vy **-160**, sound **0x32 `SE_HIT_T_AVOID`**; from a solid object (slot +0x90):
  vx 120 x 0.6 = **72 backwards**, vy **-96**. Then hit flag off, gravity **588 px/s^2** up to 300 px/s fall, spins at **10 pi rad/s**
  (5 turns/s, `0x821df978`), colour fade over **0.6 s** (`t x 425 - 255`), then state 2 (gone). CONFIRMED (tile caller: object update
  `0x824823a0` -> `0x82482ac0` -> vt+0x6c). This is V's "bounces off a wall spinning and fades".
- **Candles** (CONFIRMED both sides): a player-owned shot registers its hit region with channel mask 3 (`0x824823a0` end, owner flag
  0x40000000 -> mask 3) and a candle queries channel mask 1 each frame (ATTACK_AND_CANDLES.md), so **every live subweapon hit box
  breaks candles** (also the flying Axe, flames, explosions). **Corrected 2026-11-23 (CONFIRMED):** the candle's query `0x823c5098` (flag word 1, not test-only) calls the found shot's
  contact slot with message 2 and the candle region (flags 8): the Knife's +0x94 runs and **the knife ends on the candle it breaks**
  (shared/subweapon-shot.md 3 "Candle contact"; built 2026-11-23, BS-I-1).
- Extra knives (level 5+, section "Throw" above) are spawned by the first one in its init and share the rules.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821ef2f8` (ctor `0x8252b0d8` -> body `0x8252b158`, 828 bytes, shot base `0x82534a18(.., category 1, id 0, 9, level byte)`).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8252b0d8` -> `0x8252b158` | position = cast point (first knife) or the first knife's position (extras) + an offset picked by (level band, index): b < 4 (14,-10); b 4..7 (15,-12), (13,-8); b = 8 (14,-10), (16,-14), (12,-6); x times the facing sign; **only the first knife** (index 0) gets the char-id-10 shift (-8,+6). Index is `param_6` (0xffffffff = no offset). Extras flag `+0x17d` = (b > 3 and index 0). Re-read 2026-11-10 | FAITHFUL (extras relative to the first knife, as Godot) | `BelmontKnife.spawn_points`, `BelmontSubweapons._push` (KNIFE, `knife_shift`) |
| +0x08 | `0x8252b578` (300 b) | init: frame 15 of p_uy00 (`0x82483918`, no frame -> removed), **SE 0xb4 at the knife position (unconditional)**, extras `0x8252b0d8(.., index 1..n)` (n = 1 for b 4..7, 2 for b = 8), handle list `+0x188`, vx = +-600 (`0x821c6d4c`), vy 0, timer 0 | FAITHFUL except the sound (M-K1) | `BelmontKnife._start` |
| +0x14 | `0x8252b7b0` | pre-step: `+0x170 += dt`, > 60 s -> state 2 (`0x821c3000`) | FAITHFUL (doc) | `BelmontKnife._update` (`life`) |
| +0x60 | `0x8252b6a8` | spawn check: solid tile at the spawn point (`0x823c29c8`) -> removed | FAITHFUL (doc) | `BelmontKnife._start` (`solid_at(position)`) |
| +0x68 | `0x8252b7e8` (1048 b) | update: state 0 flight **+ line trail (0.5 s, see Opus pass)**; state 1 bounce (gravity 588 to 300, spin 10 pi rad/s, fade `t x 425 - 255` over 0.6 s); state 2 gone (first knife waits for its extras) | FAITHFUL except the trail (K-T1), read 2026-11-10 | `BelmontKnife._update` / `_bounce` |
| +0x6c | `0x8252bc00` | tile contact: vx 120 back, vy -160, SE 0x32 `SE_HIT_T_AVOID` | FAITHFUL | `BelmontKnife._on_tile` |
| +0x90 | `0x8252bc98` | solid object: vx 72 back, vy -96, hit off | FAITHFUL code; never called (C1) | `BelmontKnife._on_solid` |
| +0x94 | `0x8252bd18` | enemy: hit flag `+0xc0` cleared, sprite hidden, state 2 (gone at once, no pierce) | FAITHFUL | `BelmontKnife._on_enemy` |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c / +0x58 | `0x8249c260` / `0x8249c270` | shared setters: +0x5c sets `+0x16d` (release request, read only by the Wrecking Ball), +0x58 sets `+0x16c` (removal request -> pre-step removes, extras forwarded) | FAITHFUL (no knife use), read 2026-11-10 | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontKnife`** (`godot/characters/belmont/attacks/belmont_knife.gd`). The same class serves the Kunai (`kunai = true`). Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- **M-K1 (CONFIRMED, decompile `0x8252b578`):** the exe plays **SE 0xb4 `SE_PL_ATK_KNIFE`** at every knife's position when it is created (also the extras; `Function_82599310(0xb4, pos, 0)` right after the frame is set). `BelmontKnife._start` plays 0xb4 only for the Kunai (`if kunai:`), so the Knife throw is silent (the throw voice is separate). Fix: play 0xb4 in the non-kunai branch too.
- C1 (+0x90 never fires), C2 (breakable shots not hit): see the roadmap block; both apply.
- Probe point: Godot `probe = direction x 2` (x 5 at level 9) matches "pos + (+-2, 0), +-5 at level 9" (no mismatch). Spawn offsets, counts, speed 600, bounce values, fade: all match the doc (no mismatch).

### Data closed 2026-11-10
- Spawn offsets clarified from the ctor `0x8252b158`: the offsets are **relative to the first knife's own position** for the extras (the first knife passes its own position `+0x2c` as the cast point of the extras), the first knife sits at cast + (14,-10) for one knife / (14,-10) for three / (15,-12) for two (index 0 of each band). knife.md "Facts" line "extra knives are spawned by the first one at offsets" is therefore right; Godot reads it right.
- Sprite box (OPD p_uy00 frame 15): 22 x 8, origin (-12,-4), hit box (-10,-2) 16 x 4 (matches the doc). Hit flags `flags_of(1551)` = 0x80 | 0x20000 = 0x20080 (element bit 2 = pierce, knock class).
- Damage by level (rule, row values): L1 4 + (4/64 + 0.25) x INT ... L9 24 (jonathan.md 4); tested in `jonathan_knife_test`.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1).

### Opus RE briefs (one per open step)
- **Step 1.** Read the unread bodies: pre-step `0x8252b7b0`, update `0x8252b7e8` (1048 b: states, what state 2 does, whether the object is removed through `+0x17 = 1`), `0x8252bc98` (solid) and the shared slot +0x5c `0x8249c260`; the handle list `+0x188` (extras' handles stored with `0x82268290`): what is it for (the first knife waiting for / removing the others?). Expected output: every slot FAITHFUL/INFERRED with the Godot function.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** Off-screen / room removal of the flying knife is not traced (Godot: 60 s cap only). Read the object manager cull (`0x824823a0` area, room / camera test) and what removes a shot that leaves the room. Expected output: the removal rule and Godot change.
- **Step 6.** Box and flags are closed from data; open are the points in the cross-cutting items. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Knife has no effect besides the bounce fade; confirm the exe has no trail or afterimage (the update body is unread) and the draw depth. Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Add SE 0xb4 (M-K1); then re-scan the update `0x8252b7e8` for calls through variables. The throw voice `vt+0x45c(2, kind)` is the Jonathan voice checklist (`jonathan_sounds_test`).
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass (2026-11-10)
Read: update `0x8252b7e8` (decompile), pre-step `0x8252b7b0`, solid `0x8252bc98`, enemy `0x8252bd18` and the contact event `0x82534be0` (capstone listing), trail class `0x82235320` (draw `0x82234bb0`, colour lerp `0x82235658` / `0x82235780`). Shared results (throw state, map edge, contact flags, hit flags): [shared/subweapon-shot.md](../shared/subweapon-shot.md).
- **Update state 0 (flight) = the trail.** On the first update the knife makes a **line trail** (class `0x82235320`, vtable `0x821e0ec4`, the same effect as Death's eye trails, death.md) and stores its handle in `+0x184`; every later state-0 update adds the knife position `+0x2c` with the current time (`0x82235518`). Trail values: new colour `+0x3c` = **0x800000B0**, old colour `+0x40` = **0x80000000**, `+0x48` = **0.2 s**, `+0x4c` = **0.3 s**, blend `+0x30` = 3, depth = the knife sprite's depth (`vt+0x7c`) - `0x82900df0` (65.536 in the image) + id (`+6`) x 0.001 (just behind the knife). Points older than `+0x48 + +0x4c` = **0.5 s** are dropped (`0x822355c8`); drawn with >= 2 points as a 1 px line strip (prim 3), vertex colour = lerp(old, new, k), k = (t_point - (now - 0.5)) / 0.3 clamped 0..1 (younger than 0.2 s: full new colour); the colour dword is written unchanged (listing `0x822358d4..0x822358ec`), so the byte reading is the one of `DeathEyeTrail` (bytes 80 00 00 B0 -> R 0x80, G 0, B 0, A 0xB0: a dark red line; R G B A order settled by the Ricochet Rock's fade, ricochet-rock.md). The bounce (state 1) adds no points, so the trail shrinks away in 0.5 s. If the trail cannot be made the knife carries on without it.
- **State 1 (bounce)**: hit flag `+0xc0` = 0; vy += 588.011 dt while vy < 300; angle `+0x178` += dir x dt x 10 pi (dir **-1** when the facing-left flag `+0x17c` is set, else **+1**: `0x8252b984` read again 2026-12-25; counter-clockwise, so a knife thrown right spins counter-clockwise, away from its flight), wrapped to 0..2 pi, sent to the sprite (`vt+0x64`); `+0x174` += dt, alpha from `t x 425 - 255` (`vt+0x8c`); `+0x174` > 0.6 -> state 2. CONFIRMED (matches the facts above).
- **State 2 (gone)**: a first knife with extras (`+0x17d`) prunes its child handle list `+0x18c` (count `+0x190`) and is removed (`+0x17 = 1`) only when every extra knife is gone; a knife without extras is removed at once. Forced removal (`+0x16c`) of the first knife calls each extra's `vt+0x58` (removes them too). Nothing visible.
- **Solid slot +0x90 `0x8252bc98`** (state 0 only): state 1, `+0x174` = 0, **probe x `+0x34` = 0** (no more tile contacts), vx = 120 x 0.6 x (+1 facing-left / -1 right) = 72 back, vy = -96, hit flag off. **Enemy slot +0x94 `0x8252bd18`**: hit flag off, state 2, sprite `vt+0x20(0)` (hidden).
- Contact flags (shared doc 3): slot +0x90 fires on **enemy guard regions (flag 0x10: Axe Knight shield, Final Guard halberd, ...)**, slot +0x94 on enemy bodies **and breakable enemy shots** (flag 8). So the knife bounces off a raised shield and ends on a breakable shot.
- Off-screen: no cull; the map border is a solid tile for the probe (shared doc 2), so a knife leaving the map bounces and fades; else the 60 s cap.
- Hit flags: o08 = +50 -> **no 0x20000** (Godot sets it, shared G-F1). Flags = 0x80000002 | 0x80 (element 2).

### Godot fix list (Knife)
1. **M-K1** `BelmontKnife._start`: play SE 0xb4 (`SE_PL_ATK_KNIFE`) at the knife position for every knife (also the extras), not only `if kunai`.
2. **K-T1 trail**: new `BelmontKnife` child effect on the first `_update` of the flight: a line trail fed with `position` every physics frame while not `bouncing`; keep 0.5 s, colour lerp old 0x80000000 -> new 0x800000B0 over k = (t - (now - 0.5)) / 0.3 clamped (read the bytes as `DeathEyeTrail` does: R, G, B, A; alpha = 0xB0 x k), 1 px polyline, z just behind the knife sprite, top level (world points); it frees itself when it has < 2 points after the knife is gone. Generalise `DeathEyeTrail` into a `LineTrail(keep_full, keep_fade, col_new, col_old)` and use it for both (Death: 0.3 / 0.3, 0x880000ff / 0x88000000).
3. **K-S1 solid**: `_on_solid` also sets `probe = Vector2.ZERO` (exe `+0x34 = 0`), and it runs only in the flight state (already); wire it from the guard-region contact (shared fix 2).
4. **G-F1**: no 0x20000 in the Knife's flags (`flags_of`, shared).
5. Breakable shots end the knife (`_on_enemy`) via the shared `stage.bones` walk (shared fix 2).
6. Render + free test (step 12, shared S6): include the trail and the extras.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above). Prepared 2026-11-10 (Sonnet); the open steps are for an Opus RE pass.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Done 2026-11-10 (Opus): every slot read (update, pre-step, solid, enemy, +0x58 / +0x5c, contact event); Godot gaps in the fix list.**
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active). **Done 2026-11-10 (shared, CONFIRMED + built + tested): MP = subweapon record `o10`, paid at the cast (`BelmontSubweapons._request`, `cost_of`); level = 1 + thresholds <= use counter (`level_of`); slot pick `slot_for` (0x82450c88); gates = `CharacterSpells.request` + `CharacterAttack.state_accepts` (jonathan.md 4, ATTACK_AND_CANDLES.md 1b); held-throw-in-air refusal belongs to the Wrecking Ball only.**
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules. **Done 2026-11-10 (Opus): shared throw state read in dllJonathan ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot matches (G-S1 fallback only).**
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params. **Done 2026-11-10: spawn offsets, count by level, facing flag, probe, spawn-in-solid removal read from the ctor / init and matched in Godot (`spawn_points`).**
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing. **Read 2026-11-10 (Opus): all states, map edge = solid, no room cull, 60 s cap; Godot built 2026-11-17 (all open IDs checked against the code): K-S1 (probe off after a solid bounce).**
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. **Read 2026-11-10 (Opus): flags 0x80000002 | 0x80, no 0x20000 (o08 > 0); guard region (0x10) -> bounce, enemy / breakable shot (8) -> gone. Godot built 2026-11-17 (all open IDs checked against the code): G-F1, shared fix 2. Enemy-side use of 0x20000 / `+0x18` not read (roadmap).**
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects. **Done 2026-11-10: shared formula `0x82533878` (CONFIRMED), row values, Brilliant Mail, INT term, element flags, use-counter points; built and tested (`jonathan_knife_test`).**
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. **Read 2026-11-10 (Opus): flight line trail (K-T1) + the bounce spin / fade; Godot built 2026-11-17 (all open IDs checked against the code): the trail. Sprite draw depth = the shot base default (not read further).**
- [x] 9. Sounds: every SE / voice with its trigger. **Read 2026-11-10: SE 0xb4 at init (every knife), SE 0x32 on a tile bounce, no sound on a solid bounce or an enemy hit; Godot built 2026-11-17 (all open IDs checked against the code): M-K1.**
- [x] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss. **Done 2026-11-10 (Opus): push at Enter, shots outlive the cast, extras removed with the first knife on a forced removal (shared doc 5); Godot matches.**
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line. **Done 2026-11-10: FACTS.md lines (Knife, shared damage, new Knife sound / extras lines); the open items of then (room cull, enemy / solid flags) were read 2026-11-10 (no cull; 8 = bodies and breakable shots, 0x10 = guard regions).**
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP tag open; vtable `0x821ef2f8` / ctor `0x8252b158`, slots read 2026-11-10, flags (8 / 0x10) read.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `CShot_Knife` vtable = the shared game-object shot layout (`Initialize`, `PreUpdate`, `UpdateSerial`, `PostUpdate`, `Draw`, `OnHitCallbackRoot` / `OnHitCallbackCommon` / `OnHitCallback`, `OnHitObject`-style hit hooks, `Destroy` / `Finish`, `GetRecoverHP`) = the Xenon vtable slots already tabulated in the routines table (init / pre-step / update / draw / hit events). Extra-knife handle list (`+0x188`) / collision event follow the same shot base. Values Xenon-CONFIRMED; no mismatch. (`ShotHarpyKnife` / `Shot_GurukaKnife` are enemy knives, not this row.)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `CShot_Knife`.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

**Build status (Sonnet, 2026-11-10):** fix 1 (M-K1, SE 0xb4 for every knife) and 3 (K-S1, probe off after a solid bounce) built; fix 4 (G-F1) built; tests `jonathan_knife_test` updated. **Open:** 2 (K-T1 trail), 5 (breakable shot -> `_on_enemy`, shared fix 2), 6 (render + free test).

**Build status 2 (Sonnet, 2026-11-10):** K-T1 built: `LineTrail` (`godot/combat/line_trail.gd`) fed by `BelmontShot.add_trail`, Knife only, stops feeding on a bounce; test `subweapon_trail_test` (points, colour, self-free after the owner is removed). Death keeps `DeathEyeTrail` (not generalised). Render not done.

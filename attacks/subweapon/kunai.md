# Kunai (subweapon row 8)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 8 | Kunai | `0x8252bdf0` (`0x821ef3b8`) | uy04 frame 1 | gone on enemy |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Kunai | 5 | 30 | 1 f | 4 | 100 |

## Facts (verbatim)
- **Kunai** (row 8): the first starts 12 px (`0x821bf80c`) along its own direction from the cast point, every extra 12 px along its own direction from the first (corrected 2026-12-28, ctor `0x8252bdf0`; "+ 0" was wrong); the first spawns **2 / 3 / 4 more** (b < 4 / 4..7 / 8); base angle **-pi/30**
  (6 degrees up), spread d = **pi/10**: 3 kunai at -24, -6, +12 degrees; 4 at -33, -18.6, +6.6, +21; 5 at -42, -24, -6, +12, +30
  (negative = up); **450 px/s**; probe = direction x 4 (10 at L9); sound 0xb4 each; removed at once if spawned in a ceiling tile.
  **Enemy (+0x94 `0x8252c950`): gone at once.** Tile contact (`0x8252c838`): vx 60 backwards, vy -80, sound 0x32; solid object
  (`0x8252c8d0`): vx 36 backwards, vy -48, hit off; both then state 1: gravity 588 to 200, spin 10 pi, fade 0.6 s, removed. Life
  cap 60 s.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821ef3b8` (ctor `0x8252bdf0`, 740 b).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8252bdf0` | shot base (category 1, id 8); spawn at the cast point; extras 2 / 3 / 4 (b < 4 / 4..7 / 8) | FAITHFUL | `BelmontKnife.kunai_angles`, `_push` KUNAI |
| +0x08 | `0x8252c1b8` | init: uy04 frame 1 (`kunai`), **SE 0xb4**, base angle -pi/30, spread pi/10, 450 px/s, probe = direction x 4 (10 at L9), removed at once if spawned in a ceiling tile | FAITHFUL (ceiling-only test: Godot removes on any solid, minor) | `BelmontKnife._start` |
| +0x14 | `0x8252c550` | pre-step (60 s life) | FAITHFUL | `_update` |
| +0x60 | `0x8252c400` | activation: depth, shown, sprite angle = -angle x facing sign, flip 2 facing left, ceiling / wall probe spawn test (read 2026-11-10, re-checked 2026-11-15) | FAITHFUL except KU-S1 | `BelmontKnife._start` (`kunai`) |
| +0x68 | `0x8252c588` | update: state 1 after a contact (gravity 588 to 200, spin 10 pi, fade 0.6 s) | FAITHFUL | `_update` |
| +0x6c | `0x8252c838` | tile: vx 60 back, vy -80, SE 0x32 | FAITHFUL | `_on_tile` |
| +0x90 | `0x8252c8d0` | solid object: vx 36, vy -48, hit off | FAITHFUL code; never called (C1) | `_on_solid` |
| +0x94 | `0x8252c950` | enemy: gone at once | FAITHFUL | `_on_enemy` |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontKnife`** (`godot/characters/belmont/attacks/belmont_knife.gd`). The Kunai shares the Knife class with `kunai = true`. Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- Spawn-in-solid test: exe "removed at once if spawned in a ceiling tile"; Godot removes on any solid pixel at the spawn point (`solid_at(position)`). Closed 2026-11-10: the activation `0x8252c400` uses the ceiling / wall probe `0x823c29c8` (blocking tiles only); KU-S1 built.
- Verified against the code: fan angles (-24/-6/+12, -33/-18.6/+6.6/+21, -42/-24/-6/+12/+30 degrees), 450 px/s, solid factor 0.6 (60 x 0.6 = 36, -80 x 0.6 = -48), gravity cap 200: all match.
- C1, C2 apply.

### Data closed 2026-11-10
- OPD p_uy04 frame 1 (`kunai`): 32 x 16, origin (-13,-7), box (-9,-3) 24 x 7. Hit flags `flags_of(1559)` = 0x20080. Row L1 5 .. L9 30, re-hit 1 f, `o08` 100.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1). The kunai "enemy" slot `0x8252c950` is the hook that ends it on contact.

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x8252c400`, `0x8252c550` and `0x8252c588`; confirm the ceiling-only spawn test. Expected: slot list.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** Confirm the spawn-in-solid test is ceiling-only and the probe sign for the angled flight.
- **Step 6.** Box closed from data. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Spin during flight? (the update is unread); draw layer. Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: SE 0xb4 (init) and 0x32 (tile) only in the class range `0x8252b000..0x8252e400` (a 0x49 call at `0x8252cc90` belongs to another class).
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** own `0x8252c8d0`: **it reacts to an enemy guard / shield region** (Axe Knight raised shield, Final Guard halberd, minoHD, DRA3) with this slot; Godot calls `_on_solid` from nothing today (shared fix 2 wires it); slot **+0x94** own `0x8252c950`: an enemy or a breakable shot ends it as an enemy does. Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = +100 -> **no 0x20000** in the exe; Godot `flags_of` sets it (shared **G-F1**).
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10)
Read: activation `0x8252c400` (slot +0x60, run once by `0x82482128`), pre-step `0x8252c550` (listing), update `0x8252c588` (decompile). Same structure as the Knife's update without the trail.
- **Activation**: sprite depth id x 0.001 + globals `0x82900e40` + `0x8292d494`; part shown; **sprite angle = flight angle `+0x178` x (+1, or -1 when facing left `+0x180`) x -1**, i.e. the kunai is drawn **rotated along its flight line**; facing left -> flip 2; spawn test with the **ceiling / wall probe `0x823c29c8`** (blocking tiles only, one-way floors do not count) -> removed at once. CONFIRMED.
- **Update**: state 0 (flight) does nothing (no trail, no spin); state 1 (bounce): hit flag off, vy += 588.011 dt while vy < **200**, angle += (+1 facing-left / -1) x dt x 10 pi wrapped 0..2 pi, alpha 255 - 425 t, t > 0.6 -> state 2; state 2: a first kunai with extras (`+0x181`) waits until its extras (`+0x190` list, count `+0x194`) are gone, then removed; forced removal forwards `vt+0x58` to the extras. Pre-step: age > 60 s -> state 2.
- Shared: o08 = +100 -> no 0x20000 (G-F1); +0x90 `0x8252c8d0` on guard regions, +0x94 `0x8252c950` on enemies **and breakable shots** (ends it).

### Godot fix list (Kunai)
1. **KU-R1**: in `BelmontKnife._start` for `kunai`, set `rotation = angle * dir` so the blade points along its flight (exe sprite angle = -a x f; CONFIRMED 2026-11-23: a positive exe part angle turns counter-clockwise and Godot rotation = -angle (FACTS "Sprite angle handedness"), so Godot rotation = a x f, the same line as the flight vx = cos a x f x 450, vy = sin a x 450 of the init `0x8252c1b8`).
2. [x] **KU-S1** (built 2026-11-16, `subweapon_normal_test`): spawn test with the ceiling / wall probe (blocking tiles, not one-way floors): `solid_at` -> a test that ignores one-way tiles (`StageHit.solid` minus `is_oneway`), same for the Knife's +0x60 (`0x8252b6a8` also calls `0x823c29c8`).
3. Shared fix 2 (guard region -> `_on_solid`, breakable shot -> `_on_enemy`), G-F1.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above). Prepared 2026-11-10 (Sonnet); the open steps are for an Opus RE pass.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Done 2026-11-10 (Opus): activation, pre-step, update read (tile / guard / enemy slots as the Knife's); Godot gaps in the fix list.**
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active). **Done 2026-11-10 (shared, CONFIRMED + built + tested): MP = subweapon record `o10`, paid at the cast (`BelmontSubweapons._request`, `cost_of`); level = 1 + thresholds <= use counter (`level_of`); slot pick `slot_for` (0x82450c88); gates = `CharacterSpells.request` + `CharacterAttack.state_accepts` (jonathan.md 4, ATTACK_AND_CANDLES.md 1b); held-throw-in-air refusal belongs to the Wrecking Ball only.**
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules. **Done 2026-11-10 (Opus): shared throw state read in dllJonathan ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot `CharacterSpells` / `BelmontSubweapons` match (G-S1 air fallback only).**
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params. **Done 2026-11-10: spawn at the cast point, fan angles by level, speed, probe.**
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing. **Read 2026-11-10 (Opus): flight without spin, bounce (fall cap 200, 10 pi, 0.6 s fade), spawn test = ceiling / wall probe; Godot built 2026-11-17 (all open IDs checked against the code): KU-S1.**
- [x] 6. Boxes: read 2026-11-10 / 2026-11-15: OPD box p_uy04 frame 1 (-9,-3,24,7); flags 0x80000002 | element bits, o08 +100 -> no 0x20000 (built); |100| -> shot `+0x18` (enemy use = roadmap C4); guard region (0x10) -> +0x90 `0x8252c8d0` (bounce, built via `CharacterSpells._is_guard`); **+0x94 `0x8252c950` on enemies and on breakable shots (bit 8): it ends** (one hit). Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk (breakable shots -> `_on_enemy`).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects. **Done 2026-11-10: shared formula, row 8, flags 0x20080; built and tested.**
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. **Read 2026-11-10 (Opus): sprite rotated along the flight line, no trail, depth from globals; Godot built 2026-11-17 (all open IDs checked against the code): KU-R1.**
- [x] 9. Sounds: every SE / voice with its trigger. **Done 2026-11-10: SE 0xb4 and 0x32; played.**
- [x] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss. **Done 2026-11-10 (Opus): push at Enter, shots outlive the cast, hurt / death / petrify after the Enter frame lose nothing (shared doc 5); Godot matches.**
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line. **Done 2026-11-10: FACTS.md Kunai line present (checked 2026-11-10); INFERRED items have roadmap lines.**
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP tag open; vtable `0x821ef3b8` / ctor `0x8252bdf0`, tile / solid / enemy slots read, FAITHFUL.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `CShot_Kunai` vtable = the shared game-object shot layout (`Initialize`, `PreUpdate`, `UpdateSerial`, `PostUpdate`, `Draw`, `OnHitCallbackRoot` / `OnHitCallbackCommon` / `OnHitCallback`, `OnHitObject`-style hit hooks, `Destroy` / `Finish`, `GetRecoverHP`) = the Xenon vtable slots already tabulated in the routines table (init / pre-step / update / draw / hit events). Same layout as `CShot_Knife` (doc: tile / guard / enemy slots as the Knife's). Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `CShot_Kunai`.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

**Build status (Sonnet, 2026-11-10):** KU-R1 (rotation = angle x dir; sign CONFIRMED 2026-11-23), M-K1 sound (shared class) and G-F1 built. **Open:** KU-S1 (spawn test ignoring one-way tiles), shared fix 2, render + free test.

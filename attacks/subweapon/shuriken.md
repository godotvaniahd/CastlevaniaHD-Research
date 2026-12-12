# Shuriken (subweapon row 7)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 7 | Shuriken | `0x8253c3d0` (`0x821efbb0`) | uy02 frame 6 (L9 7) | sticks + fades |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Shuriken | 5 | 30 | 1 f | 1 | 100 |

## Facts (verbatim)
- **Shuriken** (row 7): spawned at the cast point; the first one spawns **2 / 3 / 4 more** (b < 4 / 4..7 / 8) at the same point;
  shuriken i flies at **500 px/s** at angle **(i + 2) x 0.0942 rad below forward** (10.8, 16.2, 21.6, 27, 32.4 degrees); sound 0xb4
  `SE_PL_ATK_KNIFE` each. Tile contact (`0x8253cac8`): **sticks** (velocity 0, sprite stops, sound 0x32) and **stays harmful**; it
  fades over 0.8 s (`t x 318.75`), then hit off and removed (the first waits for the others). Enemy or solid object (+0x90 = +0x94
  `0x8253cb48`): sticks the same way but hit off at once. Life cap 60 s.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821efbb0` (ctor `0x8253c3d0`).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8253c3d0` | shot base (category 1, id 7); spawn at the cast point (no offset) | FAITHFUL | `BelmontSubweapons._push` (default branch, offset 0) |
| +0x08 | `0x8253c640` | init: uy02 frame 6 (L9 7); **SE 0xb4**; index 0 spawns 2 / 3 / 4 more (b < 4 / 4..7 / 8); v = 500 at (i+2) x 0.0942 rad below forward | FAITHFUL | `BelmontShuriken._start` |
| +0x14 | `0x8253c8c8` | pre-step (life 60 s) | FAITHFUL (doc) | `_update` |
| +0x60 | `0x8253c830` | activation (read 2026-11-15): sprite depth id x 0.001 + globals `0x829011b8` + `0x8292dafc`, **part hidden** (`vt+0x20(0)`): the star is invisible in flight (S-V1, question for V still open); no spawn test, no flip | FAITHFUL except S-V1 | `BelmontShuriken._start` |
| +0x68 | `0x8253c900` | update: stuck -> fade `t x 318.75` over 0.8 s; the first waits for the others | FAITHFUL; "first waits for the others" NOT BUILT (M-S1) | `BelmontShuriken._update` |
| +0x6c | `0x8253cac8` | tile contact: sticks (v 0, sprite stops, SE 0x32), stays harmful | FAITHFUL | `_on_tile` |
| +0x90 = +0x94 | `0x8253cb48` | enemy or solid object: sticks, hit off at once | FAITHFUL for enemy; solid never called (C1) | `_on_solid`, `_on_enemy` |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontShuriken`** (`godot/characters/belmont/attacks/belmont_shuriken.gd`). Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- **M-S1:** the doc says the first shuriken (the spawner) waits for the others before it is removed; Godot frees each star on its own timer. Visible only when the first one fades earlier than the others; the list of child handles is the same mechanism as the Knife's `+0x188` (open).
- Tile probe offset of the Shuriken is not documented; Godot uses the shot origin (probe 0). C3.
- C1, C2 apply. The `_on_solid` branch is also the enemy branch in the exe (both slots point to `0x8253cb48`).

### Data closed 2026-11-10
- OPD p_uy02: frame 6 is 24 x 24, box (-8,-8) 16 x 16; frame 7 (level 9) is 32 x 32, box (-12,-12) 24 x 24.
- Hit flags `flags_of(1558)` = 0x20 | 0x20000 = 0x20020. Row L1 5 .. L9 30, **re-hit 1 f**, `o08` 100.
- Angles (i+2) x 0.0942 rad = 10.8 / 16.2 / 21.6 / 27 / 32.4 degrees below forward, 500 px/s (matches the code).

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1). A stuck shuriken stays harmful after a tile contact (re-hit 1 f).

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x8253c830`, `0x8253c8c8`, `0x8253c900` and the child-handle list (the first waits for the others). Expected: slot list.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** Probe offset `+0x34/+0x38` for this class; the "first waits for the others" rule (M-S1); stuck-on-tile re-hit behaviour.
- **Step 6.** Boxes closed from data. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Sprite spin (does it rotate?), draw layer; the stuck fade is built. Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: SE 0xb4 (init, each star) and 0x32 (stick) only in the class range `0x8253c000..0x8253cc00`; both played. Open: none.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** own `0x8253cb48`: **it reacts to an enemy guard / shield region** (Axe Knight raised shield, Final Guard halberd, minoHD, DRA3) with this slot; Godot calls `_on_solid` from nothing today (shared fix 2 wires it); slot **+0x94** the same routine as +0x90 (`0x8253cb48`): an enemy or a breakable shot triggers it too. Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = +100 -> **no 0x20000** in the exe; Godot `flags_of` sets it (shared **G-F1**).
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10)
Read: init `0x8253c640`, activation `0x8253c830` (slot +0x60), pre-step `0x8253c8c8` (listing), update `0x8253c900`, tile `0x8253cac8`, enemy / guard `0x8253cb48`, dtor `0x8253c550`, preload `0x8253cb90`; base activation `0x82482128` (calls +0x60 once, on the first pre-step) and box registration `0x824844b8`.
- **Hidden in flight**: slot +0x60 runs once at activation and sets the sprite depth (id x 0.001 + the globals `0x829011b8` + `0x8292dafc`) and **hides the sprite part** (`vt+0x20(0)`, the shown byte: DLC_ENEMIES.md "Box registration", snip0.md); init sets `+0x159` = 1, which makes `0x824844b8` register the frame's hit box **even while the part is hidden**. The tile contact shows the part again (`vt+0x20(1)`) when the star sticks. So **a flying star is an invisible hit box; the star appears where it sticks** (wall, or an enemy / guard region via +0x94 / +0x90 -> `vt+0x6c(0xff)`) and fades there. CONFIRMED (code); see the question for V below.
- Init: frame **6, or 7 at level 9** (`0x82483918(p_uy02, 6 + (b == 8))`); extras 2 / 3 / 4 (b < 4 / 4..7 / 8) made by the first star (`+0x17e`) at its own position with index 1..n, handles in `+0x188` (count `+0x190`); hit flag on; velocity = 500 x (facing x sin-like, cos-like)(index x 0.0942 + `0x8292db04`) (`0x82755460` / `0x82755380`; `0x8292db04` is 0 in the image, a runtime value: the documented "(i + 2)" base stays as read by the earlier pass); SE 0xb4 at the star.
- Stick (`0x8253cac8`, once): part shown, `+0x17c` = 1, v = 0, SE 0x32. Enemy / guard (`0x8253cb48`): stick, hit off, `+0x159` = 0 (box no longer registered while... the part is shown, so it stops only by the hit flag).
- Update: stuck -> `+0x174` += dt, `+0x159` = 0, colour -256 - int(318.75 t - 255) (alpha 255 -> 0), t > **0.8 s** -> end flag `+0x17f`. Pre-step: age > 60 s -> `+0x17f`. End: hit off; a star with extras waits until every extra is gone (dead-count == `+0x190`), then removed. Forced removal (`+0x16c`) forwards `vt+0x58` to the extras; the dtor of the first star sets `+0x17` on every live extra. **The stuck star stays harmful during its fade** (only the enemy / guard path clears the hit flag), as documented.
- M-S1 (first waits): visible effect none (the waiting star is alpha 0 and harmless); only a forced removal of the first star takes the extras with it.

### Godot fix list (Shuriken)
1. **S-V1 (pending V's answer)**: hide the sprite in flight (`spr.visible = false` in `_start`) and show it in `_on_tile` when it sticks (also via `_on_solid` / `_on_enemy`); the hit box stays live while hidden (`hit_rects()` must not depend on `visible`).
2. [x] **S-R1** (built 2026-11-16; S-V1 waits for V): when the first star (`index == 0`) is removed by the thrower / room unload (not by its own end), also remove its extras (keep a child list in `_start`).
3. Shared: no 0x20000 (o08 = +100, G-F1); a breakable shot or a guard region sticks it (shared fix 2: `_on_enemy` / `_on_solid`, both = stick + hit off).
4. Render + free test (shared S6), showing the hidden flight.

### Question for V
- In the original, can you see the shuriken while they fly, or do they only appear when they stick in a wall / enemy? The exe hides the sprite part at activation and shows it on the stick.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above). Prepared 2026-11-10 (Sonnet); the open steps are for an Opus RE pass.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Done 2026-11-10 (Opus): every slot read (init, activation +0x60, pre-step, update, tile, enemy / guard, dtor, preload); Godot gaps in the fix list.**
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active). **Done 2026-11-10 (shared, CONFIRMED + built + tested): MP = subweapon record `o10`, paid at the cast (`BelmontSubweapons._request`, `cost_of`); level = 1 + thresholds <= use counter (`level_of`); slot pick `slot_for` (0x82450c88); gates = `CharacterSpells.request` + `CharacterAttack.state_accepts` (jonathan.md 4, ATTACK_AND_CANDLES.md 1b); held-throw-in-air refusal belongs to the Wrecking Ball only.**
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules. **Done 2026-11-10 (Opus): shared throw state read in dllJonathan ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot `CharacterSpells` / `BelmontSubweapons` match (G-S1 air fallback only).**
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params. **Done 2026-11-10: spawn at the cast point, 2 / 3 / 4 extra stars by level byte, angles and speed.**
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing. **Read 2026-11-10 (Opus): stick / fade 0.8 s / end / first waits / forced removal; Godot built 2026-11-17 (all open IDs checked against the code): S-R1 (minor).**
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. **Read 2026-11-10 (Opus): box registered while hidden (+0x159), no 0x20000, enemy / guard / breakable shot = stick + hit off; Godot built 2026-11-17 (all open IDs checked against the code): G-F1, shared fix 2.**
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects. **Done 2026-11-10: shared formula, row 7, flags 0x20020, re-hit 1 f; built and tested.**
- [~] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. **Read 2026-11-10 (Opus): sprite hidden in flight, shown on the stick, alpha fade, depth from globals; Godot open: S-V1 (V question pending).**
- [x] 9. Sounds: every SE / voice with its trigger. **Done 2026-11-10: SE 0xb4 and 0x32 are the only sound calls in the class range; played.**
- [x] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss. **Done 2026-11-10 (Opus): push at Enter, shots outlive the cast, hurt / death / petrify after the Enter frame lose nothing (shared doc 5); Godot matches.**
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line. **Done 2026-11-10: FACTS.md Shuriken line present (checked 2026-11-10); INFERRED items have roadmap lines.**
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open (INFERRED hits in the doc are closed checklist-step text; roadmap lines exist).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `CShot_Shuriken` (vtable Initialize + shared CShot_PlayerShot::PreUpdate / Shot::Terminate); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open (INFERRED hits in the doc are closed checklist-step text; roadmap lines exist).

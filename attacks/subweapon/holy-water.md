# Holy Water (subweapon row 2)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 2 | Holy Water | `0x82529f28` (`0x821ef188`); flame `0x8252a900` (`0x821ef220`) | uy01 frame 0; flame uy01 anim 0 | flames pierce |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Holy Water | 10 | 60 | 16 f | 0x40 (element 6) | 150 |

## Facts (verbatim)
- **Holy Water** (row 2): spawn + (forward 10, -8); velocity (forward 80, +50); **hit flag off while flying**; gravity 588 up to
  300 (update `0x8252a398`); life cap 10 s. Tile contact (`0x8252a668`) the first time: the bottle hides, splash particles
  (rand(3,6) + 2) and **sound 0x12 `SE_SW_HOLYWATER`**, one flame at the bottle; then, if the contact is a wall (contact normal |x| > 0.9 and y < 0.1 on a non-slope or sideways-blocking tile,
  CONFIRMED 2026-11-15, pass 2) the bottle stops (state 2, nothing more), else vy = 10 and **state 1 = burning**: the invisible
  bottle keeps sliding at vx 80 along the floor and **every 0.07 s spawns a flame** snapped to the floor (search down 6 x 4 px,
  `0x8252a3e0`); no floor found -> burning ends. Burning lasts **0.5 + 0.0625 b s** (7 flames at L1, 14 at L9, 40 / 80 px of
  fire). A wall contact during burning stops the bottle. Each **flame** (`0x8252a900`, 0x17c bytes) is its own shot (category 1,
  id 2 = Holy Water damage), uy01 anim 0 (12 frames x 3 ticks = 0.6 s; box 8 x 8 at (-4,-8) .. moving up), gone when the anim ends
  (5 s cap), sound **0xab `SE_EN_FIRE_OUT`** at spawn. Flames pierce; the per-target re-hit (16 f, key = slot kind) is shared.
  Solid object (+0x90): the bottle stops and hides.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Bottle class vtable `0x821ef188` (ctor `0x82529f28`, 332 b); flame class vtable `0x821ef220` (ctor `0x8252a900`, 0x17c bytes).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82529f28` | shot base (category 1, id 2); spawn cast + (10,-8) | FAITHFUL | `BelmontHolyWater.SPAWN`, `_push` |
| +0x08 | `0x8252a120` | init: sprite uy01 frame 0, hit flag off, velocity (80 x facing, +50) | FAITHFUL | `BelmontHolyWater._start` |
| +0x14 | `0x8252a288` | pre-step / burn time getter: 0.5 + 0.0625 b s | FAITHFUL | `BelmontHolyWater.burn_time` |
| +0x60 | `0x8252a218` | activation: sprite depth only (no spawn test), read 2026-11-10 | FAITHFUL | - |
| +0x68 | `0x8252a398` | update: state 0 flight (gravity 588 to 300), state 1 burning (flame every 0.07 s), state 2 done; 10 s life cap | FAITHFUL (doc) | `BelmontHolyWater._update` |
| helper | `0x8252a3e0` (648 b) | light a flame on the floor found within 6 x 4 px below; splash + SE 0x12 on the first call | FAITHFUL (doc); splash particles built (HW-T1, `jonathan_subweapons_all_test`) | `_flame_on_floor`, `_light` |
| +0x6c | `0x8252a668` (504 b) | tile contact: first time hide + splash (rand(3,6)+2 particles) + SE 0x12 + one flame; contact normal x < -0.9 -> wall: state 2; else vy = 10, state 1 | FAITHFUL (wall rule read 2026-11-15, HW-N1 built; vy 10, M-H1 built) | `BelmontHolyWater._on_tile` |
| +0x90 | `0x8252a860` | solid object: bottle stops and hides | FAITHFUL code; never called (C1) | `_on_solid` |
| +0x94 | `0x825f4170` (stub) | no enemy response (hit flag off while flying; the flames hit) | FAITHFUL | - |
| flame ctor / +0x08 | `0x8252a900` / `0x8252aac0` | own shot, category 1 id 2; uy01 anim 0 | FAITHFUL | `BelmontFlame._start` |
| flame +0x14 / +0x60 / +0x68 | `0x8252ac58` / `0x8252ab08` / `0x8252acf0` | pre-step; +0x60 plays **SE 0xab** `SE_EN_FIRE_OUT` at spawn; update: anim ends -> removed (5 s cap) | FAITHFUL | `BelmontFlame._start` / `_update` |
| flame +0x6c/+0x90/+0x94 | stubs | flames pierce, no tile / solid response | FAITHFUL | - |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontHolyWater`** (`godot/characters/belmont/attacks/belmont_holy_water.gd`). Flames: `BelmontFlame` (`belmont_flame.gd`). Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- **M-H1:** the doc (CONFIRMED text) says on a floor contact "vy = 10 and state 1 = burning: the invisible bottle keeps sliding at vx 80"; Godot sets `vel.y = 0.0` in `_on_tile` and again in `_update` state 1. Effect: the bottle does not carry the 10 px/s that the exe keeps (the flames are re-snapped to the floor every 0.07 s anyway, so the visible effect is small). Fix when the routine is read.
- Splash particles (rand(3,6) + 2 at the first contact) are drawn (`BelmontHolyWaterSplash`, HW-T1; the old gap is closed).
- (closed 2026-11-15) The wall test is the shared contact normal rule (pass 2, HW-N1 built). V Xenia 2026-10-26: Holy Water into a wall stops with one flame (matches).
- C1, C2 apply.

### Data closed 2026-11-10
- OPD: bottle uy01 frame 0 is 16 x 16, box (-4,-4) 8 x 8 (not live while flying). Flame = uy01 anim 0: 12 steps x 3 ticks = frames 2..13; boxes (-4,-8) 8 x 8 on frames 2..8, (-4,-11) on frame 9, (-4,-13) on frame 10, **no box on frames 11..13** (the flame stops hurting after 10 of 12 steps, 0.5 s of its 0.6 s). Godot takes the box from the current frame, so this is already modelled.
- Hit flags `flags_of(1553)` = 0x800 | 0x20000 = 0x20800 (element bit 6 = holy). Row L1 10 .. L9 60, re-hit 16 f.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1). The flames are player-owned attack regions like any subweapon box; a flame is not a target: its flags come from the builder `0x82533088` (owner 0x80000000 | 2 | element bits, no bit 8; CONFIRMED 2026-11-23), so nothing breaks it.

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x8252a218` (+0x60), `0x8252a288` (+0x14 / burn time), `0x8252aa18` / `0x8252aa70` (ctor variants), flame `0x8252ac58` / `0x8252acf0`. Expected: every slot with role and Godot function.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** (done 2026-11-15, pass 2) Tile contact `0x8252a668`: the wall test, vy = 10 (M-H1), the floor search `0x8252a3e0` (6 x 4 px steps) and what happens at slope tiles / one-way ledges; flame snap rules. Expected: the exact rule and a Godot fix.
- **Step 6.** Flame boxes closed from data (above). Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Splash particles at the first contact (`0x8252a3e0` / `0x8252a668`: rand(3,6)+2 particles): class, sprite, velocities, fade; flame sprite palette / additive; draw layer. Expected: values for a particle class + both facings. Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** Done by scan: SE 0x12 (splash, helper `0x8252a3e0`) and SE 0xab (flame spawn, `0x8252ab08`) both built. Open only: whether the bottle plays a throw sound (none found in the class range).
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** own `0x8252a860`: **it reacts to an enemy guard / shield region** (Axe Knight raised shield, Final Guard halberd, minoHD, DRA3) with this slot; Godot calls `_on_solid` from nothing today (shared fix 2 wires it); slot **+0x94** none (pierces enemies and breakable shots). Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = +150 -> **no 0x20000** in the exe; Godot `flags_of` sets it (shared **G-F1**).
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10, class-specific part)
Read: activation `0x8252a218` (slot +0x60), splash / flame helper `0x8252a3e0` (decompile), splash particle ctor `0x8252ad90` (capstone listing; class vtable `0x821ef2b8`, 0x9c bytes).
- **Activation +0x60**: only sets the sprite depth (id x 0.001 + globals `0x82900da8` + `0x8292d324`); no spawn-in-solid test.
- **Helper `0x8252a3e0(first)`**: first contact (`first` = 0): **SE 0x12** at the bottle and **rand(3, 6) + 2 splash particles** (`0x825c08c8(3, 6)`), then one flame (`0x8252a900`, 0x17c bytes, with the facing / level bytes). Later calls (`first` != 0): search the floor below the probe point in **6 steps of 4 px** (`0x821c070c`) (`0x823c2d80`), snap the flame point to the floor surface; no floor in 6 steps -> no flame (returns false).
- **Splash particle** (`0x8252ad90`): part of `data/opd/common/p_com00.opd` with anim / frame **rand(5, 11)** (part `vt+0x34`), shown, layer `vt+0xb8(1)`, depth 65.536 x 0.5 + id x 0.001 + global, `vt+0x50(0.3)` (= scale 0.3, corrected in pass 2); start = bottle position + (frand(-3, 3), frand(2, 6)) (corrected in pass 2: -frand(2, 6), 2..6 px above); direction a = frand(0, 10) x pi/8, **v = (sin a, cos a) x 100**. Its update (vtable `0x821ef2b8`) was not read (gravity / life / fade open).
- Shared: o08 = +150 -> no 0x20000 (G-F1); +0x90 `0x8252a860` on guard regions (bottle stops and hides), no +0x94 (the flying bottle is harmless anyway; flames carry the hits).

### Godot fix list (Holy Water)
1. **M-H1** (known): floor contact sets vy = 10 (burning slide), not 0.
2. **HW-P1 splash**: on the first contact spawn rand(3, 6) + 2 `HolyWaterSplash` particles: p_com00 anim / frame rand(5, 11), at the bottle + (frand(-3, 3), frand(2, 6)), v = (sin a, cos a) x 100 with a = frand(0, 10) x pi/8; superseded by HW-P1 of pass 2 (particle update read 2026-11-15). Header line 6 ("splash particles are not drawn") goes.
3. **HW-F1 flame snap**: later flames search the floor 6 steps of 4 px down from the probe point and are skipped when none is found (check `BelmontHolyWater` flame spawn against this).
4. Shared fix 2 (guard region -> `_on_solid`), G-F1.

## Opus RE pass 2 (2026-11-15)
Read: pre-step `0x8252a288`, update `0x8252a398` (listing), tile contact `0x8252a668`, init `0x8252a120`, the shared contact normal `0x82483d08` ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 7), splash particle ctor tail `0x8252af0c..0x8252b010` (listing + VMX overlay) and its class slots (update `0x824f5618`, draw `0x824f5758`, sprite part slots `0x8225c100` / `0x8225bf78`). CONFIRMED unless tagged.
- **Init `0x8252a120`**: frame 0 of the uy01 part (`0x82483918(.., 0x821ef160, 0)`, no frame -> removed), hit flag `+0xc0` = 0, velocity (80 x facing sign, 50) (`0x821d64d0`, `0x821c4524`), `+0x106` = 1. It writes **no probe offset**: the tile probe is the object position (C3: Holy Water probe = (0, 0), CONFIRMED; Godot matches).
- **Pre-step `0x8252a288`** (runs before the update and the move): life `+0x170` += dt, > **10 s** -> removed; a pending splash flag `+0x17e` (set by the first tile contact) -> helper `0x8252a3e0(0)` (SE 0x12, rand(3, 6) + 2 splash particles, one flame at the bottle) **one frame after the contact**; state 1: `+0x174` += dt, `+0x178` += dt, when `+0x178` > **0.07** -> helper(1) (flame on the floor 6 x 4 px below; none -> `+0x174` = 3.0, which ends the fire) and `+0x178` = **0** (the remainder is dropped, so at 60 fps a flame comes every **5th frame = 0.083 s**, not every 0.07 s); `+0x174` > 0.5 + 0.0625 b -> state 2. Godot `_update` state 1: same order and the same reset (FAITHFUL).
- **Update +0x68 `0x8252a398`** (state 0 only): `if vy < 300: vy += 588.011 dt` (no clamp: vy can end a little above 300). State 1 / 2: nothing (vy stays what the tile contact wrote). Godot `fall(dt, 300)` clamps: < 1 % difference, no fix.
- **Tile contact +0x6c `0x8252a668`** (runs while not done `+0x17d` and state 0 or 1): the first contact (sprite shown `+0x15`) hides the sprite (`vt+0x44(0)`), clears the hit flag, `+0x174` = 0 and sets the splash flag. Then the **contact normal** `n` = `0x82483d08(this)` (unit axis vector, y up, shared doc 7): **wall** when (`n.x > 0.9` or `n.x < -0.9`) and `n.y < 0.1` **and** the tile byte has no slope bits (`t & 0xc0 == 0`) or has bit 2 (blocks sideways) -> done `+0x17d` = 1, state 2, velocity 0; otherwise (floor, ceiling, slope) **vy = 10, state 1** (every contact while burning re-writes vy 10). So a bottle that hits a wall first lights one flame and stops; one that lands burns. The old "x < -0.9" reading missed the right-hand side, the y test and the slope bits.
- **State 2** writes nothing; the hidden, harmless bottle stays until the 10 s life cap. Godot removes it at once (no visible difference, no fix).
- **Splash particle** (class vtable `0x821ef2b8`; corrects the 2026-11-10 reading): p_com00 part, anim / frame **rand(5, 11)**, **scale 0.3** (part slot vt+0x50 `0x8225c100` = set scale, not an anim speed); start = bottle + (**frand(-3, 3), -frand(2, 6)**) (vaddfp / vsubfp in the listing: 2..6 px **above** the bottle); direction **a = frand(10, 14) x pi/8** (225..315 deg, an upward fan +-45 deg around straight up), **v = 100 x (cos a, sin a)** (`0x82755460` = cos, `0x82755380` = sin). Update `0x824f5618`: waits while its sprite is still loading (`+0x50`, `0x823d2520` = resource status, no gameplay delay), then age `+0x4c` += dt, **gone after 0.3 s**, `vy += 588.011 dt` (no cap), `pos += v dt`. Draw `0x824f5758`: colour dword `-0x100 - int(850 age - 255)` = 0xFFFFFFxx with **alpha xx = 255 - 850 age** (0 at 0.3 s), position, draw. Depth 65.536 x 0.5 + id x 0.001 + global, layer 1.
- **Rule 9 / step 6**: the bottle's hit flag is off in flight and its +0x94 is a stub (no reaction); the flames register channel-mask-3 attack regions (base update `0x824823a0`), so **flames break breakable enemy shots (bit 8) and burn on** (no +0x94). Flags 0x80000002 | 0x800 (element 6), o08 +150 -> no 0x20000; |150| goes to the shot `+0x18` (enemy-side use = roadmap C4). Guard region (0x10) -> bottle slot +0x90 `0x8252a860` (stops, hides; built through `CharacterSpells._is_guard`).

### Godot fix list (Holy Water, pass 2)
1. [x] **HW-N1 wall rule** (built 2026-11-16): `BelmontHolyWater._on_tile`: replace "solid pixel above the probe" with the shared contact normal (`BelmontShot.contact_normal()`, shared fix 5): wall = `abs(n.x) > 0.9 and n.y < 0.1 and (t & 0xc0 == 0 or t & 2 != 0)` (t = the tile byte at the probe); else vy = 10, state 1.
2. [x] **HW-P1 splash** (built 2026-11-16, `BelmontHolyWaterSplash`; replaces the 2026-11-10 values): rand(3, 6) + 2 = **5..7** particles (exe rand(a, b) = a .. b - 1, so `randi_range(3, 5) + 2`) one frame after the first contact; each p_com00 anim / frame rand(5, 11) = **5..10** at scale 0.3, start bottle + (frand(-3, 3), -frand(2, 6)), v = 100 (cos a, sin a), a = frand(10, 14) x PI / 8, gravity 588.011 (no cap), alpha 255 - 850 age, freed at age 0.3 s; z just behind the subweapon layer (exe layer 1).
3. [x] **HW-T1 splash / flame one frame late**: the splash, SE 0x12 and the first flame come from the pre-step after the contact (`+0x17e`), not inside `_on_tile` (1 frame; optional, keep if simple).
4. Shared fix 2 remainder: flames (and every other subweapon box) walk `stage.bones`.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: every slot read (pass 2026-11-10 + pass 2 2026-11-15: init, pre-step, update, tile contact, splash class; +0x5c = shared release setter `0x8249c260`, unused by this class); Godot gaps in the fix lists.
- [x] 2. Costs and gates: MP = subweapon record `o10`, paid at the cast (`BelmontSubweapons._request`, `cost_of`); level = 1 + thresholds <= use counter (`level_of`); slot pick `slot_for` (0x82450c88); gates = `CharacterSpells.request` + `CharacterAttack.state_accepts` (jonathan.md 4, ATTACK_AND_CANDLES.md 1b). Built and tested.
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot matches (G-S1 air fallback only).
- [x] 4. Spawn: (10, -8), velocity (80, 50), probe (0, 0) (init writes none, 2026-11-15); built.
- [x] 5. Object state machine: read 2026-11-15 (life 10 s, gravity, burn cadence, wall / floor rule, state 2 lingering); Godot built 2026-11-17 (all open IDs checked against the code): HW-N1 wall rule.
- [x] 6. Boxes: read 2026-11-15 (bottle harmless, flames pierce and break bit-8 shots, flags, guard slot); Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk; enemy use of `+0x18` = roadmap C4.
- [x] 7. Damage: shared damage formula, row 2, element holy 0x800; built and tested.
- [x] 8. Effects and draw: splash particle fully read 2026-11-15 (scale, fan, gravity, fade, life); Godot built 2026-11-17 (all open IDs checked against the code): HW-P1.
- [x] 9. Sounds: SE 0x12 (splash, helper `0x8252a3e0`) and SE 0xab (flame spawn, `0x8252ab08`) are the only sound calls in the class range; no throw sound; both built.
- [x] 10. Edge cases: push at Enter, shots outlive the cast (shared doc 5); Godot matches.
- [x] 11. Docs: FACTS Holy Water line updated 2026-11-15; open builds are in this fix list (roadmap M2/22 Subweapons).
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag; vtables `0x821ef188` (bottle) / `0x821ef220` (flame), values CONFIRMED.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `CShot_HolyWater` vtable = the shared game-object shot layout (`Initialize`, `PreUpdate`, `UpdateSerial`, `PostUpdate`, `Draw`, `OnHitCallbackRoot` / `OnHitCallbackCommon` / `OnHitCallback`, `OnHitObject`-style hit hooks, `Destroy` / `Finish`, `GetRecoverHP`) = the Xenon vtable slots already tabulated in the routines table (init / pre-step / update / draw / hit events). Child flame = `CShot_HolyWater_Fire` (same game-object layout, matches our flame vtable `0x821ef220`); `CShot_HolyWater_Splinter` is an `Element`-derived effect (our splash particles on first tile contact). Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `CShot_HolyWater`, `CShot_HolyWater_Fire`, `CShot_HolyWater_Splinter`.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

**Build status (Sonnet, 2026-11-10):** fix 1 (M-H1, vy = 10 in the burning slide) and G-F1 built. **Open (2026-11-15):** HW-N1, HW-P1 (pass-2 values), HW-T1, shared fix 2 remainder, render + free test.

## Flame look (read 2026-12-25, CONFIRMED; `jonathan_subweapons_all_test`)
Start `0x8252ab08`: **additive** (vt+0xb8(1)), colour `0xffffff80` (alpha 128), mirrored for a left throw. Update `0x8252acf0`: y scale **1 + 3 t** (part vt+0x58) about the flame's foot, anim rate dt x 59.94. The ctor sets `+0x15a` = 1 (`0x8252a99c`, "box follows the sprite scale"), so the hit box grows the same way: 8 px high at the start, 19 px at the last hurting frame. Built in `BelmontFlame`.

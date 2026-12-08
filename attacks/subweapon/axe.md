# Axe (subweapon row 1)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 1 | Axe | `0x8248b820` -> axe class `0x82498ea8` (`0x821ea310`) | ub01 frame 8/9/10 | pierces |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Axe | 8 | 64 | 25 f | 1 | -300 |

## Facts (verbatim)
- **Axe** (row 1): the factory calls `0x8248b820` with type byte -1, so the axe class takes the player-skill path (+0x1a8 / +0x1ac =
  1 / 1 = damage category 1 / id 1, the Axe row (CONFIRMED 2026-11-15: init `0x824990f0` passes `+0x1a8 / +0x1ac` to the builder / power / re-hit functions); Soma's Axe Knight soul passes -2 -> 0 / 8). The object is the **same as
  Soma's Axe Knight soul axe** (SOULS.md, ENEMY_AI.md "Axe shot"): cast point + (0, -10), lob (70, -200) px/s, gravity 588 to 600,
  spin, sound 0x53 every 20 frames, frame 8 / 9 / 10 for b < 4 / 4..7 / 8 (box 24 / 28 / 28), passes through enemies and walls,
  fade after 5 s. Re-hit Axe `o14` 25 f.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821ea310` (axe class, ctor `0x82498ea8`, 364 b; **the Axe Knight's axe class**; base shot `0x82481d60`; factory `0x8248b820` with type byte -1).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x82498ea8` | base `0x82481d60(this, .., owner, 0)`; `+0x188 = type`; category/id source: type -1 (player skill) -> `+0x1a8 = 1`, `+0x1ac = 1`; type -2 (Soma soul) -> 0 / 8 (**read 2026-11-10; the consumer of these fields is not read**); owner flag bit 2 (enemy) -> 1/1 and `+0x192 = 1`; `+0x191 = 0`; **`+0xb0` ORed with 8 for every owner** (hit-region target bit 8) | FAITHFUL (re-read); flag 8 for a player owner not built (M-A1) | `SomaSoulAxe.setup_soul` (extends `EnemyAxe`, `godot/enemies/axe_knight/enemy_axe.gd`); `BelmontSubweapons._push` AXE |
| +0x08 | `0x824990f0` | init: sprite p_ub01 frame 8 / 9 / 10 by b (< 4 / 4..7 / 8), its result ORed into the flags | FAITHFUL (SHOT_FLAGS) | `SomaSoulAxe.frame_for` |
| +0x14 | `0x824822b8` | base shot pre-step (gravity timer `+0x106`, `BASE_G`) | FAITHFUL (enemy_axe.gd header) | `EnemyAxe` |
| +0x1c / +0x78 | `0x824823a0` / `0x824844b8` | shared object update / hit-box registration | FAITHFUL (shared) | `EnemyAxe`, `SomaSoulAxe.hit_rects` |
| +0x2c | `0x8249a050` | player-skill attacker callback (no state change) (Soma doc) | FAITHFUL | `SomaSoulAxe` (re-hit via the host list) |
| +0x30 | `0x8249a140` | own region handler (filter `0x8224fdd0(.., 1, 1)`): only message 1 (the axe's own query found a region) acts: a flag-0x10 region, or an attack region of a player / shot / weapon object (entity bits 1 / 3 / 5) not linked to its owner -> velocity from that object's `+0x18` (0 -> reversed), then +0x84 (harmless, gravity on). Enemy-owned axe: struck by player attacks (built); **player-owned axe: struck by enemy guard regions and enemy shots (2026-11-22, not built: AT-P2-4)**; message 2 (its attack hit a body) always returns: pierces | enemy axe FAITHFUL; player axe built (AT-P2-4, `axe_struck_test`) | `EnemyAxe.take_player_hit` / `on_guarded` |
| +0x68 | `0x82499240` | update: state 0 launch (70, -200), 1 fly (gravity 588 to 600, spin, SE 0x53 every 20 frames), 2 removed; 5 s then fade | FAITHFUL (axe_am.md) | `EnemyAxe._physics_process` |
| +0x6c | `0x82499c30` (1056 b) | tile contact (4-point probe, slope factor `0x82483aa0` NOT BUILT per enemy_axe.gd); not called for kinds 1 and 8 | FAITHFUL (read 2026-11-10: bounces on solid / room change for the player axe too; see Opus pass) | `EnemyAxe` tile contact |
| (+0x90) | - | **not an axe slot** (read 2026-11-10, row fixed 2026-11-22): `0x821ea310 + 0x90` = `0x821ea3a0` is the next class's vtable (the Spittle Bone spray emitter, ctor `0x8249a4c8`); `0x8249a5e0` is its scalar deleting destructor (dtor `0x8249a638`, then `0x825fc588` free when bit 0 of r4). The axe class ends at +0x8c | READ | - |
| (+0x94) | - | not an axe slot: `0x825bd7c0` is slot +0x4 of the spray emitter vtable | READ | - |

### Godot implementation
Host `BelmontSubweapons._push` AXE branch: `SomaSoulAxe.new()`, `setup_soul(level, facing, dmg)`, `position = cast + (0,-10)`; object `SomaSoulAxe` (`godot/characters/soma/attacks/souls/soma_soul_axe.gd`) extends `EnemyAxe` (`godot/enemies/axe_knight/enemy_axe.gd`). Damage `damage_of(AXE, level)` (row 1). Tests: `jonathan_subweapons_all_test` (`_axe_and_damage`). No render tool.

### Mismatches found (Godot against the documented exe values)
- **M-A1 (CONFIRMED, decompile `0x82498ea8`):** the ctor ends with `param_1[0x2c] |= 8` for every owner, so the **player's** axe also carries region bit 8 (it is a contact target; SHOT_FLAGS lists the axe class as bit 8 without an owner condition). `SomaSoulAxe` (`enemy_owned = false`) does not expose flag 8 / `take_player_hit` to anything. Effect in play is small (own-side filter), but a second player or a dive kick may touch it: Opus brief.
- M-A2: the doc says "the Axe passes through walls"; the class has its own tile-contact routine `+0x6c = 0x82499c30` (1056 bytes, probes the tile under four points) and Godot inherits `EnemyAxe`'s bounce / contact code. Which of the two is right for the player-owned axe (flags `+0x191 = 0`, `+0x192 = 0`) is unresolved.
- M-A3: the spawn x offset is 0.0 x facing (CONFIRMED, factory `0x8248b820`; y -10 `0x821f8a60`). The axe hit stays 24 / 28 / 28 box (matches ENEMY_AI).
- C1, C2 apply (the axe is not told when it touches a solid object).

### Data closed 2026-11-10
- Ctor read: the category / id fields for the factory type byte -1 are `+0x1a8 = 1`, `+0x1ac = 1` (read assignment; init `0x824990f0` passes exactly these to `0x82533878` / `0x82533088` / `0x82533c60`: CONFIRMED 2026-11-15, pass 2 below).
- Hit flags `flags_of(1552)` = 0x20 | 0x20000 = 0x20020 (element bit 0 = slash, `o08` = -300). Row: L1 8 .. L9 64, re-hit 25 f.

### Rule 9 (does the attack break shots / breakables)
The Axe class always carries region bit 8 (M-A1). For the enemy axe the reaction is `take_player_hit` / `struck` (SHOT_FLAGS). For the **player** axe: answered 2026-11-22 (section "Player axe struck by guards and enemy shots" and fix 4 below): its own query (mask 0xc) finds enemy guard regions and enemy shot attack boxes, which knock it back harmless; co-op partners never (Survival: M5). As a **weapon** it breaks bit-8 shots (shared fix 2, built). Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1).

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x82499c30` (tile contact), `0x8249a5e0`, `0x8249a050` and decide for the player-owned axe (`+0x191 = 0`, `+0x192 = 0`) which tile kinds bounce / stop it; write the answer into the routines table and fix the "passes walls" line in axe.md / axe_am.md.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 4.** Spawn x offset: read where `0x8248b820` builds the position (`0x821f8a60` is the y); the throw passes the cast point, check whether an x term exists. Expected: x offset CONFIRMED or 0 confirmed.
- **Step 5.** Tile / solid response of the player axe (see 1), the lob velocity for a player owner (70,-200 x facing: does a player-skill type change it?), SE 0x53 trigger, fade (5 s then 240 alpha/s) were taken from the enemy axe docs: confirm for `+0x188 = 0` with player owner.
- **Step 6.** Box 24 / 28 / 28 from the Axe Knight doc (frames 8/9/10 of p_ub01, not re-checked in the OPD); knock `o08` -300. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** The axe sprite is p_ub01 frames 8/9/10, drawn by `ShotSprite`; both facings and spin direction for a player owner. Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 7.** Confirm that `0x82533878` reads `+0x1a8 / +0x1ac` = (1,1) for this object and that nothing else (Axe Knight ATK path, `0x8249a140`) changes the power for a player owner.
- **Step 9.** SE 0x53 every 20 frames and the launch / death sounds come from the enemy axe; re-scan `0x82499240` and `0x82499c30` for the player owner.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass (2026-11-10)
Read: factory `0x8248b820`, tile contact `0x82499c30`, update `0x82499240` (owner tests), after-hit `0x8249a140`, slot +0x90 `0x8249a5e0` / `0x8249a638` (decompile). Shared results: [shared/subweapon-shot.md](../shared/subweapon-shot.md).
- **Vtable length**: `0x821ea310 + 0x90` = `0x821ea3a0` is the **next class's vtable** (its slot 0 is the dtor `0x8249a5e0`). The axe class has no +0x90 / +0x94 slots and its own +0x30 (`0x8249a140`) replaces the subweapon contact event `0x82534be0`: ~~the axe ignores guard regions (no bounce off the Axe Knight shield)~~ (**wrong, corrected 2026-11-22**: the own handler +0x30 reacts to a flag-0x10 region found by the axe's own query, see "Player axe struck by guards and enemy shots") and pierces enemies and breakable shots (message 2 always returns). The table rows +0x90 / +0x94 above are not axe slots.
- **Spawn** (step 4): factory `0x8248b820`: facing sign = -1 for param 1 (left) else +1; offset = (sign x **0.0**, `0x821f8a60` y) -> **x offset 0 CONFIRMED** (`0x821030c4` = 0); sprite flip parameter 2 when facing right; `+0x9e` = level byte.
- **Tile contact** (step 5, `0x82499c30`, read whole): skipped for tile kinds 1 and 8; otherwise returns **only while** the room id 40 px ahead along the velocity (`0x823c3150`, test point `0x821f8910`) equals the launch room `+0x174`, the overlay byte at the axe point is 0 (`0x823c2230` = the gimmick overlay byte only, FACTS "Collision byte 0x823c2230"; corrected 2026-11-27, was "not in a solid tile": a plain wall inside the launch room is passed; Godot: `EnemyAxe.overlay_at`, AL-I-12 built) and `+0x191` is 0. Else it **bounces**: contact count `+0x178` += 1, gravity on (`+0x106`), spin `+0x170` /= count, velocity reflected with the slope factor `0x82483aa0` and damping (count < 3: `0x821c06c4` / `0x821dfbd0`; then divided by the count). So the **player's axe bounces off walls and room borders exactly like the knight's axe** (`+0x191` = 0 only removes the "always bounce" case). The old "passes walls" line was wrong. Godot `SomaSoulAxe` inherits `EnemyAxe` (room test, bounce): FAITHFUL except what enemy_axe.gd already names (slope factor `0x82483aa0` NOT BUILT) and **`type_at` not hooked for the subweapon axe** (`CharacterSpells._add_shot` fills `is_solid` / `room_of` only, so the `0x823c2230` byte falls back to solid / not solid).
- **Update owner tests** (`0x82499240`): SE 0x53 every 20 frames only for `+0x192` (enemy owner); launch SE 0x1f for a player owner (`+0x192` = 0) vs 0x54; age > 5 s -> fade. Godot matches (`EnemyAxe._se`, `enemy_owned`).
- **Struck reaction** (`0x8249a140`, also answers part of C4): when an attacker region touches the axe (`0x8224fdd0`, attacker kinds 1 / 1), the axe's new velocity = **the attacker object's `+0x18`** (|o08| of a subweapon, `rec+0x0c` of a weapon: Axe 200, swords 100, knuckles 50) times the unit vector of the contact's `+0x20` (`0x82454930`); if that is zero the velocity is just reversed; then slot +0x84 (count, gravity, harmless). Godot `EnemyAxe.take_player_hit` always reverses (`vel = -vel`).
- Hit flags: o08 = -300 -> 0x20000 (Godot right); element 0x20.

### Godot fix list (Axe)
1. [x] **A-T1** (built 2026-11-16) `CharacterSpells._add_shot`: also fill `type_at` for objects that have it (`stage.hit.type_at` in pixels), so the subweapon axe's in-solid test uses the tile byte. (2026-11-27: `0x823c2230` is the overlay byte only, so the bounce gate uses `overlay_at`, AL-I-12 built; `type_at` stays for the contact kind.)
2. [x] (built 2026-11-17: `EnemyAxe.hit_knock` / `hit_from` filled by `HitCheck.mark_attack`, which every player attack walk already calls before `take_player_hit`) **A-K1** `EnemyAxe.take_player_hit(power, flags, from, kick)`: new velocity = attacker knock x unit(contact direction) when the attacker has a knock value (subweapon |o08|, weapon `rec+0x0c`), else `-vel` (needs the attacker knock passed in: add a `knock` argument; the contact direction: Godot used attacker box centre -> axe until 2026-11-23; **the exe uses unit(rec[0] `+0x20`) = the attacking region's own vector** (CONFIRMED 2026-11-23: region call `0x823c4c40` stores its last argument at record `+0x20`, shots pass their velocity `+0x44` (`0x82484180`), weapon swings the DLL vt+0x3e0 pair, FACTS "Hit region knock vector"): built 2026-11-23, BS-I-2: `EnemyAxe.hit_vec`).
3. [x] (checked 2026-11-16, `bible_pages_test`: `SomaSoulAxe` has no `_on_solid` / `on_hit`) **A-G1** No guard-region bounce for the axe (it has no +0x90): keep it out of shared fix 2's `_on_solid` call; no `on_hit` either (pierces). **Superseded 2026-11-22 by AT-P2-4**: no +0x90, but its own +0x30 knocks it back from guard regions (and enemy shots).
4. M-A1 (bit 8 on the player axe): **corrected 2026-11-22**: bit 8 is not what lets the axe be struck (the +0x30 handler does not test it); the axe's own query does. Co-op partners' attacks are player-side and never queried by it (mask 0xc); in Survival (mask 0xf) another player's attack struck it the same way (M5). The enemy-side part is AT-P2-4.
5. [x] Render + free test (shared S6; `subweapon_render.gd`, `subweapon_free_test`, 2026-11-17).

## Opus RE pass 2 (2026-11-15)
Read: init `0x824990f0` (decompile), the bounce helper `0x82483aa0` (decompile). CONFIRMED.
- **Damage source (closes step 7)**: init computes the hit flags `0x82533088(+0x1a8, +0x1ac, owner, id)`, the re-hit time `0x82533c60(+0x1a8, +0x1ac, 0)` and the power `0x82533878(+0x1a8, +0x1ac, owner, level byte +0x9e)` from the fields the ctor set: for the player skill (factory type -1) **(1, 1) = category 1 (subweapon) row 1, the Axe record** (Soma's Axe Knight soul: 0 / 8). The same builder / power / re-hit functions as every shot-base subweapon. Godot uses row 1 (`damage_of`): FAITHFUL.
- **`0x82483aa0` is a vertical push-out, not a slope factor** (corrects enemy_axe.gd / axe_am.md "slope factor NOT BUILT"): with v = `+0x14c` x vy (`+0x14c` = the gravity direction sign): |v| > 1e-5 -> moving down: floor probe `0x823c2d80` at position + offset, moving up: ceiling probe `0x823c29c8`; if |depth| < 16 (`0x821bdd38`) then **y += depth** (the axe is set onto the floor / under the ceiling surface), else nothing. Called by the bounce in the tile contact `0x82499c30` with the contact offset.
- Init also loads the sprite (player owner: p_ub01 via `0x82483918(.., 8)` + frame by level; enemy owner: `0x824838c8(this, 0x1f)`).

### Godot fix list (Axe, pass 2; adds to the 2026-11-10 list)
6. [x] **A-S1 push-out** (built 2026-11-16; direction = vy before the reflection, CONFIRMED 2026-11-23: the tile contact `0x82499c30` calls `0x82483aa0` before it writes the new velocity to `+0x44 / +0x48`) (`EnemyAxe`, shared by the knight's axe and the subweapon axe): after the bounce reflection, run the vertical push-out: floor probe (moving down) / ceiling probe (moving up) at the contact point, y += depth when |depth| < 16. Fix the enemy_axe.gd header and axe_am.md line that call it a slope factor.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: the class ends at +0x8c (+0x90 is the next vtable, row fixed 2026-11-22); every slot read, own after-hit +0x30 replaces the shot contact event (2026-11-10); init and push-out helper 2026-11-15; +0x30 filter read whole 2026-11-22.
- [x] 2. Costs and gates: shared, CONFIRMED + built + tested.
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1).
- [x] 4. Spawn: factory `0x8248b820`: x offset 0.0 x facing (CONFIRMED), y `0x821f8a60`; Godot matches.
- [x] 5. Object state machine: same bounce / room-border routine as the knight's axe (2026-11-10), push-out read 2026-11-15; Godot built 2026-11-17 (all open IDs checked against the code): A-T1 (type_at hook), A-S1 (push-out).
- [x] 6. Boxes: pierces enemies and breakable shots (breaks bit-8 shots), flags with 0x20000 (o08 -300), struck reaction uses the attacker `+0x18`; Godot built 2026-11-17: A-K1, shared `stage.bones` walk. **Re-opened 2026-11-22**: the player axe is knocked back harmless by enemy guard regions and enemy shot attack boxes (AT-P2-4, A-G1 superseded).
- [x] 7. Damage: category 1 row 1 (the Axe record) through the shared builder / power / re-hit (init `0x824990f0`, read 2026-11-15); built and tested.
- [x] 8. Effects and draw: sprite p_ub01 frames 8 / 9 / 10 + spin (`EnemyAxe`, built); no trail / particle in the update (`0x82499240` scanned); draw depth = base shot default.
- [x] 9. Sounds: player owner SE 0x1f at launch, no SE 0x53 (enemy only); Godot matches.
- [x] 10. Edge cases: shared doc 5; Godot matches.
- [x] 11. Docs: FACTS Axe line + push-out line (2026-11-15).
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Player axe struck by guards and enemy shots (Opus RE pass 2026-11-22, CONFIRMED)
Read: own handler `0x8249a140` and its filter `0x8224fdd0` (decompile, whole), +0x84 `0x8249a3c0` (listing), query in the base update `0x824823a0`, query walk `0x823c5098`, pair test `0x823c4ec8`, GameObject base ctor `0x825bd588` (decompile). Answers the open "+0x90" row too (above).
- **Query**: the player axe (flags 0x80020022 | 8) queries every frame while its hit byte `+0xc0` is set, mask **0xc** (enemy-side attack regions and enemy-side guard / hurt regions; Survival 0xf adds the player side). A found region gives the axe message 1 with rec[0] = the found region (RETRO_SUBWEAPONS.md "Hurt region of a player shot" for the routing).
- **Filter `0x8224fdd0(msg, rec, owner +0xa4, 1, 1)`, message 1**: passes when rec[0] has flag **0x10** (a guard region: e.g. the Axe Knight shield 0x40000011, FACTS), or when rec[0] is not linked to the axe's owner, has attack bits (& 7) and its owner entity has flag bit **1 (player), 3 (shot) or 5 (weapon object)**. Enemy bodies (entity bit 2) do not pass. Message 2 is filtered too but `0x8249a140` returns on it.
- **Reaction** (`0x8249a140`): v = (owner entity `+0x18`, as float) x unit(rec[0] `+0x20`) (`0x82454930`); if that is the zero vector the axe's velocity is **reversed**; then vt+0x84 `0x8249a3c0`: contact count `+0x178` += 1, `+0x190` = 0, gravity on (`+0x106` = 1), hit byte `+0xc0` = 0 (**harmless**, and it stops querying). `+0x18` is 0 in the GameObject base (`0x825bd588`); only player shots (|o08|, `0x82533418`) and weapon objects set it, so for enemy guards and enemy shots the axe is **reversed** whenever the touching object's `+0x18` is 0 (the base ctor value); an object that sets `+0x18` knocks it along that region's vector instead (Godot `hit_knock` / `hit_vec` after BS-I-2 covers both cases).
- **So**: Jonathan's Axe (and Soma's Axe Knight soul axe, same class with a player owner) that touches an enemy guard region or the attack box of an enemy shot / enemy weapon object turns back (velocity reversed), stops hurting, falls and fades like a knocked knight axe. Godot `SomaSoulAxe`: **built 2026-11-22 (AT-P2-4, `axe_struck_test`)**, was never (A-G1). Side effect on the other side (not read here, enemy-shot docs): the enemy shot gets message 2 with rec[1] = the axe region (bit 8) -> its "attack hit a body" slot (shell vt+0x80 / DLL vt+0x44), as if it had touched a player.

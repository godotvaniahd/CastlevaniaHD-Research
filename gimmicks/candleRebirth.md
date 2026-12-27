# candleRebirth (level object)

Gimmick class `candleRebirth` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x82383488`, name fn `0x82383478`. **RE (Opus, 2026-11-13)**: the base `candle` class (built: `Candle` in `godot/stage/stage_objects.gd`) with its own Init, break counter, drop roll, tick state 4 (re-arm) and a shot on a failed roll; never placed in any stage set, so nothing needs building for the shipped stages (fix list below for completeness). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Never placed in any shipped stage json (normal, Hard, Survival).

## Godot
Built 2026-11-14 (Sonnet, fix list 1, **failed-roll shot NOT built**): `StageObjects._add_candle_rebirth` (`candleRebirth` case) builds the base `Candle` (p0 snap group, p1 variant) and `godot/gimmicks/gimmick_candle_rebirth.gd` (`GimmickCandleRebirth`) attaches the break counter (limit p2, signed), the 10 s re-arm (tick state 4), the drop roll (item p3 by the setItem packing, chance p4 per mille, default item 7 at 500) and no base drop. The class-0xb shot of a failed roll is not built (read 2026-11-16: the Grenade, fix 2): `failed_shots` counts it. Never placed, so not seen in any stage. Test `tests/gimmicks/candle_rebirth_test.gd`.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `QF.py` (`0x82383788`) (exe 0.0.2.4); older notes in [ATTACK_AND_CANDLES.md](../ATTACK_AND_CANDLES.md) "2. Candles" (its "respawn timing GAP" is answered here).

**Routines**: create `0x82383488` (alloc 0x1e4) -> base candle ctor `0x82380e90`, vtable `0x821e5cd0`, preloads shot class 0xb (`0x8248a828(0xb)`); differing slots: +0x00 dtor `0x82383528`, **+0x10 `0x82383600`** (base break check, or the failed-roll shot), **+0x1c tick `0x82383788`** (base tick `0x82381638` with state 4 changed), **+0x48 Init `0x82383580`**; vt+0x7c break `0x82383838` (was written +0x78; the base table has death at +0x78, break hook +0x7c, PS3 `onBroken` slot 32, corrected 2026-12-12), vt+0x80 drop roll `0x823838a0`.

**Init `0x82383580`**: the base candle Init (`0x82381100`: p0 snap, p1 variant index, p2 -> `+0xec`), then **break limit `+0x1d0` = p2**; when the params are longer than 0x13 bytes: **item id `+0x1d8`** = `0x821d4878`[p3 >> 16] + (p3 & 0xffff) (setItem packing) and **chance `+0x1dc` = p4 per mille**.

**Break (`0x82383838`)**: break count `+0x1d4` += 1; when the limit is >= 0 and the count exceeds it: re-arm flag `+0x1cc` = 0 and the drop roll; then the base break sync (`0x823829f8`, packet 0x20f).
**Drop roll (`0x823838a0`)**: chance = p4 and id = p3's item when both are set, else **500 per mille and item 7** (money tier 7); rand(0..999) < chance -> drop id (`+0x164`, spawned by the base); else **failed `+0x1e0` = 1**.
**Failed roll (`0x82383600`)**: instead of the base break check, once: a **shot of class 0xb = the Grenade** (`0x82488250(handle, candle point, side, 0, 0, 0, 0xb)`) from the candle point, velocity = unit(`+0x16c`) x **0.5** (batch 5, see below), side from the sign of `+0x16c`.
**Tick state 4 (`0x82383788`)**: after the break effect: re-arm flag clear -> dead (as the base candle); else count `+0x1c8` up to **10 s** (`0x82103b00`) -> back to state 1 (the candle stands again, sprite angle reset). So **a Rebirth candle comes back 10 s after each break until it has been broken more than p2 times**; then it drops p3 with p4 / 1000 chance (default item 7 at 50 %) or fires the class-0xb shot.

**Draw / sounds / collision**: base candle.

### Open (roadmap M4/09)
- None. (Read 2026-11-16, Opus batch 5: "Failed-roll grenade" below; the blast side read 2026-12-05: "Blast targets" below.)

### Failed-roll grenade (Opus batch 5, 2026-11-16; listing `0x82383600`, CONFIRMED unless tagged)
- **Class 0xb of host factory 1 (`0x82488250`) = row 11 = the Grenade subweapon** (ctor `0x82527100`, [attacks/subweapon/grenade.md](../attacks/subweapon/grenade.md); factory rows: [characters/jonathan.md](../characters/jonathan.md) "Projectiles"); it is the shot preloaded by the create fn (`0x8248a828(0xb)`).
- Once (`+0x1e0` cleared first): rand(0, 5) is drawn and discarded (`0x825c08c8`, an RNG step); **`0x82488250(own handle, candle point +0x144, side, level byte 0, 0, 0, 0xb)`**: owner = the candle, cast point = the drop point, **side (facing-left flag) = 1 when the burst vector x (`+0x16c`) <= 0, else 0**, level byte 0 (a level-1 grenade). Then on the new object: position `+0x2c / +0x30` = the candle point (overrides the ctor's hand offset), **hit flags `+0xb0` &= 0x3fffffff** (the two side bits cleared), **velocity `+0x44 / +0x48` = unit(burst vector) x 0.5** (`0x825c1108` = normalize with a 1e-5 length-squared floor via `0x82583368`; `0x821f88c0` = 0.5 in all lanes; the old "string label at `0x821f88b8`" was this 0.5 vector). The burst vector `+0x16c` is the attacker's push vector of the breaking hit ([candle.md](candle.md) "Burst vector sense").
- So the grenade starts **almost at rest** (0.5 px/s along the hit direction) at the candle point and then runs its own update: gravity, the 1 s fuse (-1 = at once when the point is inside a floor), bounce, explosion with SE 0x1a (grenade.md). Not breakable itself in flight (the grenade's hit flag is off while flying).

### Blast targets (Opus, 2026-12-05, gimmick INFERRED sweep; CONFIRMED)
- The grenade ctor `0x82527100` -> subweapon base `0x82534a18(this, .., owner handle, category 1, id 0xb, 9, level)` (`+0x168` = category 1, `+0x164` = id 0xb): flags `+0xb0` = `0x82533088(1, 0xb, owner, ..)`, power `+0x110` = `0x82533878(1, 0xb, owner, level)`, re-hit `+0x114` = `0x82533c60(1, 0xb, owner)`. The candle then clears bits 30-31 of `+0xb0`.
- The blast box slot `0x825274b0` (state 1 only) calls `0x823c4c40(re-hit +0x114, flags = +0xb0 (r4 at `0x82527688`), owner +4, room +0xa4, power int(+0x110), ..)`. With neither 0x80000000 nor 0x40000000 the region lands in the room's **neutral list `+0x40`** (COMBAT.md "Region lists").
- So the candle's blast **hurts players only**: every player's body query uses mask 0x15 (bit 4 = neutral attacker), every enemy query uses mask 1 (player-side list only), so it never hurts an enemy. That applies in every mode and to all players, including the one who broke the candle. The player damage path refuses only player-side regions outside Survival, not neutral ones.
- The flags keep 0x20000 (Grenade `o08` < 0) but lose bit 31, so the player-hit resolver (`0x8244c6f8`, FACTS "Hit flag 0x20000") makes it a **strong hit (thrown back)**.
- **Power**: `0x82533878` category 1 starts from the row base (`0x8246bc80(0xb)` = `o0a`, the L1 value **10** for the Grenade). It changes that only when the owner handle is a player-side enemy (`+8` bit value 4: power = owner `+0xa8`) or one of the 6 player handles (`0x8245cd58`: level lerp to `o0c`, Brilliant Mail, INT). The candle is neither, so the power is a flat **10**.
- The class is still never placed in a shipped stage json, so this is low priority.

### Godot fix list (Sonnet; only if a later set uses it)
1. `"candleRebirth"`: base candle + limit p2, item p3 / chance p4; re-arm 10 s after a break while count <= limit; then the roll; failed roll -> class-0xb shot (after the Open read).
2. (BUILT 2026-11-16: `StageObjects._candle_grenade`, candle_rebirth_test; open: the owner-less blast has no enemy hit path, enemy hits run through a player's CharacterSpells) Failed roll: spawn a level-1 `BelmontGrenade` (owner = the candle, no player) at the candle point, facing left when the burst x <= 0, velocity unit(burst vector) x 0.5 px/s (overrides the grenade's throw velocity), side bits of its hit class cleared (effect read 2026-12-05: neutral list, fix 3).
3. (BUILT 2026-12-05, godot 846fea6, `candle_rebirth_test`: `GimmickCandleRebirth.NeutralBlast` listed in `stage.bones`; the grenade's own re-hit time is not modelled; low, class never placed.) The candle grenade's blast must hurt **players** as a neutral attacker: put its blast box (`blast_rect` / `hit_rects` while exploding) into `stage.bones` like the other neutral attackers (Rock, guillotine; COMBAT.md "Godot check"). Flags `flags_of(GRENADE) & 0x3fffffff` (strong hit: 0x20000 without bit 31), power = the Grenade row's `o0a` unscaled (10; not `damage_of`, which adds level / mail / INT), re-hit as the grenade's own (`_configure`). No `take_player_hit` / enemy path: it never hurts enemies. Test: a player inside the blast box takes the hit and is thrown back; an enemy inside it takes none.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (fix 2 built 2026-11-16) (built except the class-0xb shot = Grenade row 11, READ 2026-11-16 batch 5: fix 2)
- [x] 2. Spawn and data (built)
- [x] 3. State machine (built: 10 s re-arm until the limit)
- [x] 4. Collision (RE done: base candle, built): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (RE done: base candle, built): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (fix 2 built 2026-11-16; blast side read 2026-12-05: neutral list, hurts players only (strong hit, power 10), never enemies; fix 3 built 2026-12-05: the blast hurts players only; low, class never placed) (built: break limit / roll; the failed-roll shot read 2026-11-16 (Grenade, velocity unit(burst) x 0.5), NOT built: fix 2): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: base candle, built): every emitter / particle / palette effect with the exe values; each frees itself
- [x] 8. Draw (RE done: base candle, built): parts, pivots, z order, animation ids, both facings
- [x] 9. Sounds (RE done: base candle, built): every SE with its trigger
- [x] 10. Save / persistence (RE done: base candle sync, built): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (this doc + FACTS line): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (`candle_rebirth_test`; no render: base candle sprites): a render of every state, a test per rule, effects free themselves when the object is removed
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Failed-roll shot (class 0xb = Grenade, burst vector x 0.5 start velocity, side from the burst sign, hit bits 30-31 cleared): shipped `StageObjects._candle_grenade` level-1 `BelmontGrenade` owner = the candle; the grenade's own re-hit time is not modelled (fix 3) and the owner-less blast has no enemy hit path (the exe blast never hurts enemies either).
    - Blast targets (neutral list, flat power 10, strong hit): CONFIRMED read 2026-12-05; shipped `GimmickCandleRebirth.NeutralBlast` in `stage.bones`, players only.
    - Drop roll defaults (500 per mille, item 7) and the 10 s re-arm until count > limit: CONFIRMED values, shipped as read. Class never placed in any shipped stage, so nothing was seen in play (low priority). No `INFERRED` items.
    - Doc label: the break override is written "vt+0x78 break `0x82383838`" but the base table puts death at +0x78 and the break hook at +0x7c (PS3 `onBroken` = slot 32 -> Xenon +0x7c); corrected here to +0x7c.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::CandleRebirth`** (34 slots), own rows: 2 dtors, PreUpdate (5) -> Xenon +0x10 (`0x82383600` failed-roll shot / base break check), PostUpdate (8) -> +0x1c tick (state 4 re-arm), SetParameter (19) -> +0x48 Init (`0x82383580`), `onBroken` (32) -> +0x7c break (`0x82383838`, count + limit), `itemDrop` (33, `0x00331008`, 188 B) -> +0x80 drop roll (`0x823838a0`). `onEnd` (31) is not overridden = state 4 "dead as the base candle". Exactly the 4 differing slots the Xenon doc lists plus the dtor.
    - **Doc label slip fixed**: Xenon doc wrote the break as vt+0x78; the PS3 override pattern (onBroken 32 = Xenon +0x7c, base table candle.md +0x7c "break hook") puts `0x82383838` at +0x7c (+0x78 is the base death). Text only, no behaviour change. `Candle::rebirth()` (`0x00326f58`, 124 B) is the base-class helper this class uses.
  - [x] c. More the demo can give for this file: a Ghidra read of `CandleRebirth::PreUpdate` / `itemDrop` and `Candle::rebirth` would name the grenade-spawn call (the class 0xb factory row) and the re-arm; the Grenade row is already read from Xenon. Never placed, so nothing remains blocking.
  - [x] d. Settled here: the +0x7c vs +0x78 break slot label (PS3 slot map + Xenon base table). Left open (with reasons): grenade re-hit time and enemy path of the blast (Xenon-read, never placed, a Godot modelling gap not an unknown); every value is CONFIRMED from Xenon so nothing the demo needs to settle.

Read against the original side by side 2026-12-27 (M8/06): drop slot `0x82383600` in raw code: same as ours. The state routine `0x82383788` was compared by its doc only.

Read against the original side by side 2026-12-27 (M8/06): re-arm `0x82383788` (10 s, then standing again) in raw code: same as ours.

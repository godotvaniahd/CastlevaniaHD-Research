# candleRebirth (level object)

Gimmick class `candleRebirth` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x82383488`, name fn `0x82383478`. **RE (Opus, 2026-11-13)**: the base `candle` class (built: `Candle` in `godot/stage/stage_objects.gd`) with its own Init, break counter, drop roll, tick state 4 (re-arm) and a shot on a failed roll; never placed in any stage set, so nothing needs building for the shipped stages (fix list below for completeness). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Never placed in any shipped stage json (normal, Hard, Survival).

## Godot
Built 2026-11-14 (Sonnet, fix list 1, **failed-roll shot NOT built**): `StageObjects._add_candle_rebirth` (`candleRebirth` case) builds the base `Candle` (p0 snap group, p1 variant) and `godot/gimmicks/gimmick_candle_rebirth.gd` (`GimmickCandleRebirth`) attaches the break counter (limit p2, signed), the 10 s re-arm (tick state 4), the drop roll (item p3 by the setItem packing, chance p4 per mille, default item 7 at 500) and no base drop. The class-0xb shot of a failed roll is not built (read 2026-11-16: the Grenade, fix 2): `failed_shots` counts it. Never placed, so not seen in any stage. Test `tests/gimmicks/candle_rebirth_test.gd`.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `QF.py` (`0x82383788`) (exe 0.0.2.4); older notes in [ATTACK_AND_CANDLES.md](../ATTACK_AND_CANDLES.md) "2. Candles" (its "respawn timing GAP" is answered here).

**Routines**: create `0x82383488` (alloc 0x1e4) -> base candle ctor `0x82380e90`, vtable `0x821e5cd0`, preloads shot class 0xb (`0x8248a828(0xb)`); differing slots: +0x00 dtor `0x82383528`, **+0x10 `0x82383600`** (base break check, or the failed-roll shot), **+0x1c tick `0x82383788`** (base tick `0x82381638` with state 4 changed), **+0x48 Init `0x82383580`**; vt+0x78 break `0x82383838`, vt+0x80 drop roll `0x823838a0`.

**Init `0x82383580`**: the base candle Init (`0x82381100`: p0 snap, p1 variant index, p2 -> `+0xec`), then **break limit `+0x1d0` = p2**; when the params are longer than 0x13 bytes: **item id `+0x1d8`** = `0x821d4878`[p3 >> 16] + (p3 & 0xffff) (setItem packing) and **chance `+0x1dc` = p4 per mille**.

**Break (`0x82383838`)**: break count `+0x1d4` += 1; when the limit is >= 0 and the count exceeds it: re-arm flag `+0x1cc` = 0 and the drop roll; then the base break sync (`0x823829f8`, packet 0x20f).
**Drop roll (`0x823838a0`)**: chance = p4 and id = p3's item when both are set, else **500 per mille and item 7** (money tier 7); rand(0..999) < chance -> drop id (`+0x164`, spawned by the base); else **failed `+0x1e0` = 1**.
**Failed roll (`0x82383600`)**: instead of the base break check, once: a **shot of class 0xb = the Grenade** (`0x82488250(handle, candle point, side, 0, 0, 0, 0xb)`) from the candle point, velocity = unit(`+0x16c`) x **0.5** (batch 5, see below), side from the sign of `+0x16c`.
**Tick state 4 (`0x82383788`)**: after the break effect: re-arm flag clear -> dead (as the base candle); else count `+0x1c8` up to **10 s** (`0x82103b00`) -> back to state 1 (the candle stands again, sprite angle reset). So **a Rebirth candle comes back 10 s after each break until it has been broken more than p2 times**; then it drops p3 with p4 / 1000 chance (default item 7 at 50 %) or fires the class-0xb shot.

**Draw / sounds / collision**: base candle.

### Open (roadmap M4/09)
- (Read 2026-11-16, Opus batch 5: "Failed-roll grenade" below.) Still open: what clearing the side bits of the grenade's `+0xb0` does to the blast's targets (the grenade's hit-class use of `+0xb0` with a gimmick owner is not traced).

### Failed-roll grenade (Opus batch 5, 2026-11-16; listing `0x82383600`, CONFIRMED unless tagged)
- **Class 0xb of host factory 1 (`0x82488250`) = row 11 = the Grenade subweapon** (ctor `0x82527100`, [attacks/subweapon/grenade.md](../attacks/subweapon/grenade.md); factory rows: [characters/jonathan.md](../characters/jonathan.md) "Projectiles"); it is the shot preloaded by the create fn (`0x8248a828(0xb)`).
- Once (`+0x1e0` cleared first): rand(0, 5) is drawn and discarded (`0x825c08c8`, an RNG step); **`0x82488250(own handle, candle point +0x144, side, level byte 0, 0, 0, 0xb)`**: owner = the candle, cast point = the drop point, **side (facing-left flag) = 1 when the burst vector x (`+0x16c`) <= 0, else 0**, level byte 0 (a level-1 grenade). Then on the new object: position `+0x2c / +0x30` = the candle point (overrides the ctor's hand offset), **hit flags `+0xb0` &= 0x3fffffff** (the two side bits cleared), **velocity `+0x44 / +0x48` = unit(burst vector) x 0.5** (`0x825c1108` = normalize with a 1e-5 length-squared floor via `0x82583368`; `0x821f88c0` = 0.5 in all lanes; the old "string label at `0x821f88b8`" was this 0.5 vector). The burst vector `+0x16c` is the attacker's push vector of the breaking hit ([candle.md](candle.md) "Burst vector sense").
- So the grenade starts **almost at rest** (0.5 px/s along the hit direction) at the candle point and then runs its own update: gravity, the 1 s fuse (-1 = at once when the point is inside a floor), bounce, explosion with SE 0x1a (grenade.md). Not breakable itself in flight (the grenade's hit flag is off while flying).

### Godot fix list (Sonnet; only if a later set uses it)
1. `"candleRebirth"`: base candle + limit p2, item p3 / chance p4; re-arm 10 s after a break while count <= limit; then the roll; failed roll -> class-0xb shot (after the Open read).
2. (BUILT 2026-11-16: `StageObjects._candle_grenade`, candle_rebirth_test; open: the owner-less blast has no enemy hit path, enemy hits run through a player's CharacterSpells) Failed roll: spawn a level-1 `BelmontGrenade` (owner = the candle, no player) at the candle point, facing left when the burst x <= 0, velocity unit(burst vector) x 0.5 px/s (overrides the grenade's throw velocity), side bits of its hit class cleared (INFERRED effect: neither side; check against the blast's target filter when built).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (fix 2 built 2026-11-16) (built except the class-0xb shot = Grenade row 11, READ 2026-11-16 batch 5: fix 2)
- [x] 2. Spawn and data (built)
- [x] 3. State machine (built: 10 s re-arm until the limit)
- [x] 4. Collision (RE done: base candle, built): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (RE done: base candle, built): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (fix 2 built 2026-11-16; owner-less blast has no enemy hit path, class never placed: README M8 "Gimmick INFERRED sweep") (built: break limit / roll; the failed-roll shot read 2026-11-16 (Grenade, velocity unit(burst) x 0.5), NOT built: fix 2): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: base candle, built): every emitter / particle / palette effect with the exe values; each frees itself
- [x] 8. Draw (RE done: base candle, built): parts, pivots, z order, animation ids, both facings
- [x] 9. Sounds (RE done: base candle, built): every SE with its trigger
- [x] 10. Save / persistence (RE done: base candle sync, built): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (this doc + FACTS line): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (`candle_rebirth_test`; no render: base candle sprites): a render of every state, a test per rule, effects free themselves when the object is removed

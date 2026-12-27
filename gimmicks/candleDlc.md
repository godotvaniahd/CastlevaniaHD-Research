# candleDlc (level object)

Gimmick class `candleDlc` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x82383260`, name fn `0x82383250`. **RE complete (Opus, 2026-11-13)**: it is the base `candle` class (built: `Candle` in `godot/stage/stage_objects.gd`, [ATTACK_AND_CANDLES.md](../ATTACK_AND_CANDLES.md) "2. Candles") with **only its set.dat Init replaced**; nothing built for this class yet (fix list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_03 (33), 00_09 (31), 00_11 (39).
- Hard sets: 00_03 (33), 00_09 (31), 00_11 (39).
- Survival sets: -.
- Totals: 103 normal / 103 Hard / 0 Survival.

## Godot
Built 2026-11-14 (Sonnet, fix list 1-3): `StageObjects._add_candle_dlc` (`candleDlc` case) builds the base `Candle` with the record from set.dat (p0 group, p1 dest, p3 anim, p4, p9 bits 1 / 2, glow p5 (one quad for nonzero p5), p6 break fx < 4), snap by p2 (64 px), layer by p7 (front = `DrawOrder.FRONT`, else the BG band one step behind the regular candles for depth 20000 < 20589.8), drop flags `(p9 >> 2) & 7` -> the base `_drop`; break sync / one-hit break / SE are the base candle's. Test `tests/gimmicks/candle_dlc_test.gd` (counts 33 / 31 / 39, record, snap, layers); no render (the sprites are the base candle's).

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` (exe 0.0.2.4).

**Routines**: create `0x82383260` (alloc 0x1c8) -> the base candle ctor `0x82380e90`, vtable `0x821e5c38`; compared slot by slot with candle's `0x821e5ba8` only **+0x00 dtor `0x823832d0`** and **+0x48 Init `0x82383328`** differ: load, region / break (`0x823814d8`), tick (`0x82381638`), draw, drop decision, break sync (packet 0x20f) and death are the base candle's ([ATTACK_AND_CANDLES.md](../ATTACK_AND_CANDLES.md) "2. Candles", candle.md).

**Init `0x82383328`** (ten words; the base candle reads the same fields from its variant table `0x821d73f0`, here they come straight from set.dat):
| param | field | meaning (base-candle name) |
|---|---|---|
| p0 | `+0xfc` | record byte 0 (group) |
| p1 | `+0x100` | record byte 1: dest sprite id (`data/gimmick/candle/dest%02d`, 0xff = none) |
| p2 | snap | 1 -> y = snapCeil(x, y, 64), 2 -> snapFloor(x, y, 64), else y as placed (`+0xf8`); position `+0xf4 / +0xf8` |
| p3 | `+0x114` | record byte 2 (start anim) |
| p4 | `+0x110` | record byte 3 |
| p5 | `+0x11c` / `+0x120` | nonzero p5 sets quad count 1 and half-size p5, zero leaves both at 0 |
| p6 | `+0x124` | break effect id 0..3 (only when < 4) |
| p7 | `+0x128` | != 0: **render layer 5 (FRONT)** instead of the base layer 2 |
| p8 | `+0x12c` | **draw depth** (f32; all placements 20000.0 = 0x469c4000, so behind the regular candles at 20589.8 + index x 0.001) |
| p9 | bits | 1 -> `+0x118` bit 1, 2 -> `+0x118` bit 0 (record byte 4), 4 / 8 / 0x10 -> `+0xec` bits 0 / 1 / 2 = the drop flags (tier +4 / fixed top tier / never heart mode) |

**Placements** (both sets identical): 00_03: p0 2, p1 0, p2 0 / 2, p3 0..12, p4 7..35, p6 1..3, p7 0 / 1, p8 20000, p9 2; 00_09: p0 3, p3 0 / 2, p4 3 / 9, p6 2 / 0, p9 2; 00_11: p0 7, p2 0 / 2, p3 0 / 2, p4 4 / 9, p6 0 / 1, p9 0. No glow (p5 0) anywhere.

**Hit and break / drops / sounds / save**: as the base candle (one player-attack hit breaks it, money / heart drop by the breaker's MP and rings, break effect + SE by `+0x124`, network-synced break, no respawn). Not a wall; not breakable by enemies (base rule).

### Open (roadmap M4/09)
- None in the class (the base candle's own open items stay in ATTACK_AND_CANDLES.md).

### Godot fix list (Sonnet; `godot/stage/stage_objects.gd`)
1. `"candleDlc"` -> `_add_candle_dlc(o)`: build a `Candle` with entry = [p0, p1, p3, p4, record byte 4 from p9 bits 1 / 2, glow (p5 != 0), glow size p5, break fx p6 (< 4)]; snap by p2 (64 px); drop flags = p9 bits 4 / 8 / 0x10 -> bits 0 / 1 / 2.
2. Layer: p7 != 0 -> front band (`DrawOrder` FRONT), else the BG band; depth p8 (20000: behind regular candles).
3. Tests: 00_03 / 00_09 / 00_11 counts (33 / 31 / 39), snapped positions, a p7 = 1 candle drawn in front, drops follow the base rules. Render: one of each p0 group.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built: base candle + `_add_candle_dlc`)
- [x] 2. Spawn and data (built: fix list 1)
- [x] 3. State machine (RE done: base candle, built): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (RE done: base candle region, built): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (RE done: base candle, built): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (built: base candle, drop flags from p9)
- [x] 7. Effects (built: base break fx by p6)
- [x] 8. Draw (built: layer p7 / depth p8 as band order)
- [x] 9. Sounds (RE done: base candle break SE, built): every SE with its trigger
- [x] 10. Save / persistence (RE done: base candle break sync, built): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (this doc + FACTS line): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (`candle_dlc_test`; no extra render: same sprites as the base candle)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Godot uses one glow quad for nonzero p5. All 103 placements have p5 = 0.
    - Layer / depth p7 / p8 (front band vs BG band): shipped as `DrawOrder` band order ("one step behind the regular candles") rather than the exact float depth 20000.0 vs 20589.8 + index x 0.001; same visible order.
    - Drop flags `(p9 >> 2) & 7` into the base `_drop`: shipped as the doc table (READ). No `INFERRED` items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::CandleDLC`** (34 slots), own rows **only** the 2 dtors and `SetParameter` (slot 19; 1 non-dtor override) = Xenon "compared slot by slot with candle's `0x821e5ba8` only +0x00 dtor `0x823832d0` and +0x48 Init `0x82383328` differ" (Xenon slot 18 = PS3 19). Everything else (load, region, update, draw, `onEnd` / `onBroken` / `itemDrop`, net receive) is inherited from `Gimic::Candle`, as in the Xenon vtable. `GetClassName` `0x0031fd3c`.
  - [x] c. PS3 `Gimic::CandleDLC::SetParameter` (`0x0035d41c`) tests p5 and stores 1 and p5 at `+0x114` and `+0x118` only when p5 is nonzero (`0x0035d474..0x0035d48c`).
  - [x] d. **CONFIRMED (M8/05 C.5)** one glow quad for nonzero p5. The Xenon constructor clears `+0x11c` and `+0x120` at `0x82380f34..0x82380f38`. Init `0x82383374..0x8238338c` writes 1 and p5 under the same condition as PS3. The inherited draw requests four vertices per `+0x11c` unit (`0x82381f24..0x82381f44`) and tests that count as its loop bound (`0x82382154..0x8238215c`). Depth bands remain a Godot draw-order convention.

Read against the original side by side 2026-12-27 (M8/06): uses the routines of the base candle (see candle.md): same as ours.

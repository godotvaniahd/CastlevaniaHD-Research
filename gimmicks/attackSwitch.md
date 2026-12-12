# attackSwitch (invisible attack sensor)

Class index 51, create `0x823b8bb8` (object 0x110 B), vtable `0x821e7db0`. Init `0x823b8ce8`, update `0x823b8e88`. No draw, no sprite. Godot: `godot/gimmicks/gimmick_attack_switch.gd`, test `chapter1_breakables_test.gd`. CONFIRMED unless tagged. Chapter 1: 1 in stage 00_02 (index 3, params `[56, 56]`), parent = the `hammer` object (index 2, itself a child of the lever switch 1; `hammer` is not built).

- **Params**: `p0` = box size; 0 or > 128 -> 48 (`0x30`). The rect is centred on `(x, y)`, half size `p0 >> 1` on both axes (init stores `x - hx, y - hy, x + hx, y + hy` in `+0x100..+0x10c`).
- **Update**: state 0 -> 1 (init). State 1: query the hit manager (`0x823c5098`) for player attack boxes (collision channel 0, the candle's test); the hit record `+0x18` must be >= 0 (same test as the break wall). On a hit: message **0x209** to the object returned by vt+0x70 (INFERRED: its parent; no byte), state 2, timer `+0xe8` = hit record `+0x1c` (the attack's hit time) or 0.5 s when <= 0. State 2: timer -= dt, back to state 1 when <= 0. So it re-triggers on every hit once the timer ran out.
- **Godot**: `take_hit` / `hurt_rect` on the `StageObjects.candles` list, `triggered` signal = the 0x209; the cool-down = the hitting region's re-hit time (the attack sets `next_rehit` in `CharacterAttack.hit_targets` right before the call; 0.5 s without), power-0 hits count (2026-11-14, as the break wall).
- The `hammer` (parent) is built; its 0x209 handling is in hammer.md (2026-11-14 audit below).

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e7db0`, slot by slot) against `godot/gimmicks/gimmick_attack_switch.gd`:
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x823b8c80` | node free | FAITHFUL |
| +0x0c | `0x82392698` (shared unload) | - | n/a |
| +0x1c | update `0x823b8e88` (states 0..2) | `take_hit`, cool-down | INFERRED (fix 1) |
| +0x48 | init `0x823b8ce8` | `add_to` | FAITHFUL |
| +0x70 | base `0x82372200` = returns `+0xe0`, the **parent handle** (listing): the 0x209 goes to the parent (settled, was INFERRED) | `triggered` -> `GimmickHammer.hit_gear` | FAITHFUL |
| other | stubs: no load, draw, region, message, online slot | - | n/a |
- The parent `hammer` is built (2026-11-13/14) and linked in `StageObjects._link_children`: the earlier "no visible effect" gap is closed.
- Not breakable (a sensor: it never goes away), no collision, no draw, no SE, nothing saved.

### Godot fix list (Sonnet) - applied 2026-11-14
1. Cool-down = the hitting attack's re-hit time (0.5 s only when it has none) and accept power-0 hits (as attackBreakWall fix 2).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (box size, default 48: built)
- [x] 3. State machine (armed / cool-down, 0x209 to the parent: built)
- [x] 4. Collision (none; sensor rect only)
- [x] 5. Interaction (player attacks: cool-down from the attack's re-hit time, power-0 hits count)
- [x] 6. Hit and break (not breakable: re-arms after each hit)
- [x] 7. Effects (none)
- [x] 8. Draw (none: invisible)
- [x] 9. Sounds (none)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`chapter1_breakables_test` incl. the re-hit cool-down and power 0; nothing to render)
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

# furiko (swinging pendulum platform)

Class index 0 (`0x821d7ac8`), create `0x8239fc00`, vtable `0x821e7080` (exe 0.0.2.4). Slots: +0x48 init `0x8239fcd8`, +0x08 load `0x8239fe10` (`data/gimmick/furiko/p_furiko.opd`), +0x10 collider setup `0x8239fe60`, +0x14 move `0x8239ff40`, +0x1c update `0x823a0138`, +0x24 draw `0x823a0208`, +0x40 message `0x823a0360`. CONFIRMED.

## set.dat params (5 x u32; p2..p4 are floats)
| p | field | meaning |
|---|---|---|
| p0 | +0xe8 | type 0..4 = row of table `0x821d5f9c` (6 B: rod frame, bob frame, u16 default length, u16 bob half-size) |
| p1 | +0x108 | rod length px; 0 = table default |
| p2 | +0x10c | amplitude in degrees (x pi/180); sign = start direction |
| p3 | +0x11c | period in seconds (rate = 2 pi / p3) |
| p4 | +0x118 | start phase (radians, wrapped to 0..2 pi) |

Type table (CONFIRMED): 0 = rod frame 2, bob 0, length 96, half 12; 1 = rod 3, bob 0, 160, 12; 2 = rod 4, bob 0, 224, 12; 3 = rod 5, bob 0, 288, 12; 4 = rod 6, bob 1 (64x64), 224, 25.
OPD: 7 frames: 0 = 48x48 weight, 1 = 64x64 weight, 2..6 = rods of 3..5 segments (lengths match the table).

Chapter 1 (stage00_00): (2288,256) type 3, amp 25, period 5.0; (2288,256) type 1, amp 25, period 3.5; (1968,2200) type 0, amp 35, period 3.5; (2352,2200) type 0, amp -35 (mirror phase), 3.5; (2288,656) type 4, amp 15, period 3.5. All p1 = 0, p4 = 0.

## Behaviour (CONFIRMED)
- Pivot = set.dat (x, y). Each frame (vt+0x14): phase += rate x dt (wrapped 2 pi); **angle = amplitude x sin(phase)**; bob position = pivot + length x (sin(angle), cos(angle)) (`0x823a03a8`, sin at `0x822d2870`, cos = sin(a + pi/2)).
- The bob carries a **solid collider** (`0x82372cf8`, flags 0x20000003 = solid type 3, moving) registered in the room of the pivot; box from `0x823a0480` (a square of the table half-size around the bob, read 2026-11-14).
- Riders: message 0x204 (contact, sender id) puts the sender in a queue at +0x124 (`0x82393c08`); each move `0x823a0640` sends the riders the platform's displacement (message via `0x825bed60`), so **players stand on the weight and ride it**.
- Sound: only type 4: `SE_GM_FURIKO_SWING` (0x103) when |angle| enters the +-5 deg zone around the bottom (`0x821d5fbc` = 5 deg), i.e. once per half swing.
- Draw: rod frame at the pivot rotated by the angle (`+0x38`), bob frame at the bob position; depth 5000 - layer.
- No damage code found in the class (no attack collider): it is a platform, not a hazard (INFERRED; V to confirm whether the big type-4 blade hurts).

## Co-op
- Pure function of time since stage load (phase from p4 + rate x t): every peer computes the same swing; no messages. INFERRED.

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e7080`, slot by slot) against `godot/gimmicks/gimmick_pendulum.gd` (test `tests/gimmicks/pendulum_test.gd`):
| slot | routine | Godot | status |
|---|---|---|---|
| +0x08 | load `0x8239fe10` | `build` | FAITHFUL |
| +0x10 | collider setup `0x8239fe60` (0x20000003 solid, room of the pivot) | `StageMover` | FAITHFUL on the shipped data (room scope equivalent, moveFloor.md "Room scope check") |
| +0x14 | move `0x8239ff40` (phase, angle, bob, riders 0x205) | `step` / `update` | FAITHFUL |
| +0x1c | update `0x823a0138` (load; type 4 SE) | `step` | FAITHFUL (SE 0x103 built 2026-11-14) |
| +0x24 | draw `0x823a0208` | rod + bob sprites | FAITHFUL (depths below) |
| +0x40 | message `0x823a0360` (0x204 riders) | `_riding` | FAITHFUL (0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL) |
| +0x48 | init `0x8239fcd8` | `add_to` | FAITHFUL |
| +0x74 | stub (no online slot) | - | FAITHFUL |
- **Bob box (`0x823a0480`, read 2026-11-14)**: a square of the table half-size around the bob ((x - h, y - h) .. (x + h, y + h)): the INFERRED "square" is settled.
- **SE 0x103 (type 4 only)**: played at the bob when |angle| - 5 deg changes sign while shrinking (entering the +-5 deg zone around the bottom), once per half swing.
- **Draw depths**: Init stores `+0xec` = type x a constant; rod depth = 5000 - `+0xec`, bob depth = `+0xec` + `[0x82922ee0]` + 5000 (static init `0x827f2950`), so the bob is always in front of the rod (Godot: rod z -1); default sprite layer. `[0x82922ee0]` = **15000.0** (batch 1 depth emulation, read 2026-11-16): **bob depth = 20000 + `+0xec`, rod depth = 5000 - `+0xec`** (layer by default sprite layer, rod behind players 15000+ and enemies 10000, bob in front of them).
- Not breakable, no damage collider; no effects; nothing saved.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_pendulum.gd`): APPLIED 2026-11-14 (SE tested in `pendulum_test`, render `tests/tools/pendulum_render.gd`)
1. SE 0x103 `SE_GM_FURIKO_SWING` for type 4 when the angle enters +-5 deg (at the bob).
2. Render (`tests/tools/pendulum_render.gd`): each type at -amp / 0 / +amp.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (type table, length, amplitude, period, phase: built)
- [x] 3. State machine (sine swing, bob position: built)
- [x] 4. Collision (solid square bob built; room scope decided 2026-12-04: the global mover list is equivalent on all shipped furiko placements, [moveFloor.md](moveFloor.md) "Room scope check")
- [x] 5. Interaction (riders by 0x204: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL)
- [x] 6. Hit and break (not breakable, no damage)
- [x] 7. Effects (none)
- [x] 8. Draw (rod behind bob built; depths read 2026-11-16: bob 20000 + type term, rod 5000 - type term; set in Godot with the DrawOrder helper, built 2026-11-16)
- [x] 9. Sounds (type-4 SE 0x103 once per half swing at the bob)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`pendulum_test`, `pendulum_render`)
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

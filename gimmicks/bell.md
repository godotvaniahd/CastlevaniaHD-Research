# bell (church bell platform)

Class index 4, create `0x8237f918`, vtable `0x821e5a08` (exe 0.0.2.4). Init `0x8237faa8` (stores x, y only), colliders `0x8237fb28`, update `0x8237fcc8`, draw `0x8237fee8`, message `0x8237ff98`. Graphics `data/gimmick/bell` (frame 0). CONFIRMED unless tagged.

## set.dat
No params. Chapter 1: (384,1200), (544,1168), (480,1296).

## Behaviour
- **Colliders**: 3 solid (type 3) polygons from the table `0x821d7798`, offsets from (x, y): crown (-18,-33) (-32,-19) (30,-19) (17,-33); left lip (-48,30) (-48,38) (-32,38) (-32,14); right lip (48,30) (48,38) (32,38) (32,14). Players can stand on the crown and on the lips. The colliders do not swing.
- **Ring**: contacts arrive as message 0x204 (sender, contact point) in a queue (+0x100). On the first frame with a contact after none (flag +0xfc), the bell starts a swing: direction = +1 or -1 by which side of the bell centre the contact x is (vector compare, sign INFERRED), sound **`SE_GM_CHURCH_CHIME` (0x104)**, state 2. The flag clears when nobody touches it, so each new landing rings it again (only while state 1, i.e. not during a swing).
- **Swing** (state 2): t += 1.25 x dt (0.8 s total); draw angle = sin(pi x t) x dir x 5 deg (`0x828f7538`); at t >= 1 angle 0, state 1. A single half-sine nudge, not a pendulum.
- No damage, no links.

## Co-op
- Local per peer (contacts of each peer's player); INFERRED.

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e5a08`, slot by slot) against `godot/gimmicks/gimmick_bell.gd` (test `tests/gimmicks/gear_bell_test.gd`):
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x8237f9f8` | node free | FAITHFUL |
| +0x08 | load `0x8237fae0` | `build` | FAITHFUL |
| +0x0c | unload `0x8237faf0` | node free | FAITHFUL |
| +0x10 | colliders `0x8237fb28` (3 solid polygons) | `POLYS` | FAITHFUL |
| +0x1c | update `0x8237fcc8`: state 0 load, OPD **layer 3**, depth `[0x82921b18]` = **20000.0** (read 2026-11-16, in front of players 15000+ and enemies 10000); ring on a new contact (SE 0x104 at (x, y)); swing | `update` | FAITHFUL (SE 0x104 built 2026-11-14) |
| +0x24 | draw `0x8237fee8`: frame 0 rotated by the swing angle (`+0x38`) | sprite rotation | FAITHFUL |
| +0x40 | message `0x8237ff98` (0x204 contacts) | contact test | FAITHFUL (0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL) |
| +0x48 | init `0x8237faa8` | `add_to` | FAITHFUL |
| +0x74 | stub (no online slot) | - | FAITHFUL |
- Not breakable, no damage, no effects, nothing saved.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_bell.gd`): APPLIED 2026-11-14 (SE in `gear_bell_test`, render `tests/tools/bell_render.gd`)
1. SE 0x104 `SE_GM_CHURCH_CHIME` at the bell when a swing starts.
2. Render (`tests/tools/bell_render.gd`): rest, swing peak both ways.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (no params: built)
- [~] 3. State machine (open: swing sign, see roadmap M4/09) (idle / 0.8 s half-sine swing of 5 deg: built)
- [x] 4. Collision (3 static solid polygons: built)
- [x] 5. Interaction (bell fixes built (SE 0x104, render)) (ring by 0x204 contacts: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (frame 0 rotated: built; layer 3 depth 20000.0 read 2026-11-16: set via DrawOrder, built 2026-11-16)
- [x] 9. Sounds (SE 0x104 at the bell when a swing starts)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`gear_bell_test`, `bell_render`)

# bell (church bell platform)

Class index 4, create `0x8237f918`, vtable `0x821e5a08` (exe 0.0.2.4). Init `0x8237faa8` (stores x, y only), colliders `0x8237fb28`, update `0x8237fcc8`, draw `0x8237fee8`, message `0x8237ff98`. Graphics `data/gimmick/bell` (frame 0). CONFIRMED unless tagged.

## set.dat
No params. Chapter 1: (384,1200), (544,1168), (480,1296).

## Behaviour
- **Colliders**: 3 solid (type 3) polygons from the table `0x821d7798`, offsets from (x, y): crown (-18,-33) (-32,-19) (30,-19) (17,-33); left lip (-48,30) (-48,38) (-32,38) (-32,14); right lip (48,30) (48,38) (32,38) (32,14). Players can stand on the crown and on the lips. The colliders do not swing.
- **Ring**: contacts arrive as message 0x204 (sender, contact point) in a queue (+0x100). On the first frame with a contact after none (flag +0xfc), the bell starts a swing: direction `+0xf8` = **-1 when the contact x > the bell x `+0xe8`, else +1** (strict compare: a contact exactly on the bell x gives +1; CONFIRMED 2026-12-06, "Reads of 2026-12-06"), sound **`SE_GM_CHURCH_CHIME` (0x104)**, state 2. The flag clears when nobody touches it, so each new landing rings it again (only while state 1, i.e. not during a swing).
- **Swing** (state 2): t += 1.25 x dt (0.8 s total); draw angle = sin(pi x t) x dir x 5 deg (`0x828f7538`); at t >= 1 angle 0, state 1. A single half-sine nudge, not a pendulum.
- No damage, no links.

> **Known bug (V 2026-12-13, play):** landing on the crown makes the player slip off — a solid gimmick platform shouldn't be slippery. The collider polygons match the exe; the slip is a Godot player/gimmick-collision interaction on the crown's sloped faces (top is flat only across x −18..17). Tracked in roadmap M4/09 "bell: slippery top"; checked 2026-12-24, not reproducible any more (`bell_stand_test`); V looks again.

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

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch 2; listing `0x8237fd58..0x8237fe4c` with `vmx128.mjs`, decompile `0x8237ff98`, `0x8237fee8`)
- **Swing sign** (CONFIRMED): the message handler `0x8237ff98` queues 12-byte entries (sender `msg+8`, point `msg+0x14 / +0x18` = the player's (x, feet y + 1), STAGES.md "Room-object contact 0x204"). State 1 takes the first entry (`0x82371960`), splats its x into `r1+0x60` and the bell x `+0xe8` into `r1+0x50`, and runs `vcmpgtfp128. v63, v62(contact), v63(bell)`; `mfocrf r11, 2` + `rlwinm. r11, r11, 25, 31, 31` takes CR6 bit 24 ("all lanes true") = **contact x > bell x**. True -> dir = **-1.0** (`0x821030c8`), false -> **+1.0** (`0x82102fdc`). The draw `0x8237fee8` copies the angle `+0xf4` into sprite `+0x38`, where a positive angle turns counter-clockwise (FACTS "Sprite angle handedness"). So a player landing **right** of the bell centre turns it **clockwise** on screen (Godot rotation +), one landing left (or exactly on the centre x) counter-clockwise.
- Godot (`gimmick_bell.gd`: `dir = 1 if fx >= position.x else -1`, rotation = +sin x dir x 5 deg) matches except the tie: a contact exactly at the bell x turns it clockwise in Godot, counter-clockwise in the exe (fix 3).
- Rule 9 unchanged: not breakable.

### Godot fix list 2 (BUILT 2026-12-06, godot 12e1ca1; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_bell.gd`, test `tests/gimmicks/gear_bell_test.gd`)
3. Swing sign tie: `dir = 1 if on[0].fx > position.x else -1` (strict), header comment: drop "INFERRED", write "contact x > bell x -> exe dir -1 (clockwise on screen) = Godot dir +1; equal -> counter-clockwise". Test: contacts at x + 4, x - 4 and exactly x give rotation signs +, -, - at t = 0.5.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_bell.gd`): APPLIED 2026-11-14 (SE in `gear_bell_test`, render `tests/tools/bell_render.gd`)
1. SE 0x104 `SE_GM_CHURCH_CHIME` at the bell when a swing starts.
2. Render (`tests/tools/bell_render.gd`): rest, swing peak both ways.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (no params: built)
- [x] 3. State machine (swing sign read 2026-12-06, tie fix 3 built in `12e1ca1`) (idle / 0.8 s half-sine swing of 5 deg: built)
- [x] 4. Collision (3 static solid polygons: built)
- [x] 5. Interaction (bell fixes built (SE 0x104, render)) (ring by 0x204 contacts: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (frame 0 rotated: built; layer 3 depth 20000.0 read 2026-11-16: set via DrawOrder, built 2026-11-16)
- [x] 9. Sounds (SE 0x104 at the bell when a swing starts)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`gear_bell_test`, `bell_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Co-op: "local per peer (contacts of each peer's player); INFERRED": shipped each console rings its own bell from its own 0x204 contacts (`gimmick_bell.gd`, no relay). Xenon +0x74 is a stub (no online slot) and the 0x204 senders are standing local players (STAGES.md), which already matches.
    - Swing sign tie (fix 3, CONFIRMED 2026-12-06): shipped `dir = 1 if fx > x else -1`, strict; contact x == bell x turns counter-clockwise.
    - Swing curve: 0.8 s half-sine, 5 deg (`0x828f7538`), t += 1.25 dt: read, shipped as `sin(pi t) x dir x 5 deg`. Depth 20000.0 layer 3 shipped via DrawOrder. No `INFERRED` items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::Bell`** (31 slots; 8 own rows incl. 2 dtors): Initialize (3, `0x0032811c`) -> Xenon +0x08 Load (`initOpdSetting` `0x00326fd4`); Terminate (4, `0x0033c278`) -> +0x0c Unload; PreUpdate (5) -> +0x10 colliders (3 solid polygons); PostUpdate (8, `0x0033c010`, 616 B) -> +0x1c update (state 0 load, ring on a new contact, swing); Draw (10, `0x00336b40`, 308 B) -> +0x24 (frame 0 rotated); ReceiveMessage (17) -> +0x40 (0x204 queue); SetParameter (19, `0x0033404c`, 48 B) -> +0x48 Init (x, y only: the tiny size agrees). **No `NetReceiveMessage` override** = Xenon +0x74 stub, which settles the co-op "local per peer" row structurally.
    - Helpers: `getFootInfo` / `clearFootQue` (`0x0033baac` / `0x0033bb2c`) = the contact queue `+0x100` and its first-entry read; no child / effect classes (Xenon: none).
  - [x] c. More the demo can give for this file: a Ghidra read of `Bell::PostUpdate` (`0x0033c010`) and `clearFootQue` would give a named cross-check of the strict `contact x > bell x` compare and the 1.25 dt swing; none further (no data or shader).
  - [x] d. Settled here: the co-op "local per peer" row is now backed by the PS3 class having no net slot (structure only, INFERRED PS3 naming; Xenon stub CONFIRMED). Left open (with reasons): none that the demo can settle (the swing sign and curve are already CONFIRMED from Xenon, the compare direction is a CPU listing read the demo can only re-confirm).

Read against the original side by side 2026-12-27 (M8/06): Update `0x8237fcc8` and draw `0x8237fee8` in raw code: start only on a new contact, 0.8 s swing of +-5 degrees, sound 0x104 at the bell, no second ring while somebody stays on it: same as ours; layer 3, depth 20000.

# balance (scale with two pans)

Class index 5, create `0x8237d5c8`, ctor `0x8237d620`, vtable `0x821e5968` (exe 0.0.2.4). Init `0x8237d8b0`, load `0x8237d958` (also loads a sound bank `0x821e5918`), colliders `0x8237da18`, move `0x8237dae0`, update `0x8237e058`, draw `0x8237e1b8`, weigh `0x8237ed70`. Graphics `data/gimmick/libra`. CONFIRMED unless tagged.

## set.dat params
- p0 (+0xf4) = gap between the two pans in px (inner pan edges at x - p0/2 and x + p0/2; each pan 48 px wide).
- p1 (+0xf8) = chain length; **max travel = max(p1 - 32, 0)** px (+0xfc). Tile rects derived at +0x110.. (x+7)>>3 etc. (INFERRED: chain cells).
- Chapter 1: one at (3328,2016), p0 = 96, p1 = 136 -> 96 px gap, travel +-104 px.

## Behaviour
- Two pan colliders of the one-way kind (`0x82372cf8`, flags 0x20000001 = kind 1, corrected 2026-11-14, rebuilt from `0x8237f228` each move; r5 = pan 0 left / 1 right, rect written to collider+0x144 as (x0,y0) at +8, (x1,y1) at +0x10). CONFIRMED (VMX lanes read with vmx128.mjs, 2026-10-17): pan centre cx = x - (p0/2 + 24) for the left pan, x + (p0/2 + 24) for the right; top ty = y + p1 + 121 + off (left) / - off (right), off = +0x100 (positive = left side down, screen y down). Box = **[cx-24, ty] .. [cx+24, ty+8]**: 48 x 8 px, inner edges exactly at x -/+ p0/2. Constants `0x821df934` = 121, `0x821cba90` = 24, `0x821c0328` = 8. Chapter 1: left pan x 3232..3280, right 3376..3424, level top y 2273.
- **Weighing** (`0x8237ed70`): every contact queued on a pan (message 0x204) adds its weight field to that side (left minus right); online co-op uses the replicated values (host check `0x82441b00`/`0x82441f48`, net handle `0x8245cce8`). Result: 0 = balanced/empty, else which side is heavier.
- **Move**: heavier side goes down, the other up, at **40 px/s** (`0x821d8f34` / `-40`); when the heavy side changes there is a **0.4 s** delay before moving (`0x821c06c4`). Travel clamped to +-max. When empty it returns to level at 40 px/s. Each step probes walls/floors under the pans (`0x823c37d0` types 0x201/0x101) and stops a pan at a solid cell (`0x823c2d80`), keeping 8 px.
- Sound: while moving, `SE_GM_TENBIN_KASHIGU` (0xf1) every 1.0 s; stopped when it stops.
- Draw: beam rotated by offset x constant, 2 chains, 2 pans (anim 1/2, or 9/10 while moving).

## Co-op
- Two players on the same pan add weight; on opposite pans they cancel. Weights summed on the host (INFERRED from the online branch).
- V: does a single player on one pan always sink to the bottom (yes by code), and do enemies count?

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e5968`, slot by slot) against `godot/stage/stage_balance.gd` (`GimmickBalance`):
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x8237d740` | node free | FAITHFUL |
| +0x08 | load `0x8237d958` (+ sound bank) | - | NOT BUILT (sprites, fix 3) |
| +0x0c | unload `0x8237d9b8` | - | n/a |
| +0x10 | colliders `0x8237da18` (two pan boxes, kind word **0x20000001 = the one-way kind**, as moveFloor p2 / gear0) | pan boxes | INFERRED (check one-way, fix 1) |
| +0x14 | move `0x8237dae0` (40 px/s, 0.4 s delay, probes) | `step` | INFERRED (probes, fix 2) |
| +0x1c | update `0x8237e058` (SE 0xf1 every 1 s while moving) | `se` signal only | NOT BUILT (SE, fix 3) |
| +0x24 | draw `0x8237e1b8` (beam, chains, pans; layer 3 per STAGES.md) | - | NOT BUILT (fix 3) |
| +0x40 | message `0x8237ea78`: 0x204 queues {sender, contact point x / y, **weight word `+0x1c`**} | players weigh 1 | CONFIRMED 2026-11-15 (player 0x204 weight `+0x1c` = 1, STAGES.md "Room-object contact 0x204") |
| +0x48 | init `0x8237d8b0` | `add_to` | FAITHFUL |
| +0x74 | online receive `0x8237eb20` | `net_recv` (kinds 4 / 5) | BUILT 2026-12-03 (fix 5; layout INFERRED) |
- **Weigh `0x8237ed70` (read 2026-11-14)**: offline, every queued contact adds its weight word with a sign by side (contact x vs the balance x, left positive) and is re-queued per pan; online, a host / slot branch (`0x82441b00`, `0x82441f48`) uses replicated values (not read further).
- Not breakable, no damage, no effects, nothing saved.

### Draw read (Opus batch 2, 2026-11-16; projx decompile `0x8237e1b8`, `0x8237f508`, `0x8237f6c8`, `0x8237d8b0`, UV table `0x821d78f8`; CONFIRMED unless tagged)
Fields: `X` = `+0xec` (float x), `Y` = `+0xf0` (float y), `half` = `p0 / 2` (`+0xf4` int, trunc toward 0), `len` = `p1` (`+0xf8`), `off` = (int) `+0x100`, `moving` = `|+0x104| > 1e-5` (the move speed). `+0x110` = ceil(p0 / 8) (top-run link count), `+0x114` = ceil((2 x max_travel + 39) / 8). Eight OPD instances of the libra file (`+0x54` list slots 0..7) + the chain texture object (`+0x1dc`, Load `0x8237d958`; the layer-3 draw item is built every frame).
- **Beam**: instance 0 and 1, **frame 0** (`0x823d2648`), rotation (OPD `+0x38`) = **off x 2 pi x 0.00663146 = off / 24 rad** wrapped to 0..2 pi (same angle for both), at **(X - half, Y + 48)** and **(X + half, Y + 48)**.
- **Hooks** (end ornaments): instance 2 anim **1** (**9** while moving) at **(X - half, Y)**, instance 3 anim **2** (**10** while moving) at **(X + half, Y)** (`0x823d31c8`, loop flag 1).
- **Pans**: instance 4 and 6 at **(X - half - 24, Y + 48 + len + off)**, instance 5 and 7 at **(X + half + 24, Y + 48 + len - off)**; instance 4 / 5 frame **3** (pan), instance 6 / 7 frame **8** (drawn after: a front / rim layer). Frame hot-spots put the pan top at the collider top `Y + len + 121 + off` (frame 3 is 73 px above its origin line, INFERRED from the two constants 48 and 121).
- **Chain** = one textured item (texture 2 x 2 atlas, tile = texW / 2 square: u / v quadrants: top-left (0, 0)..(0.5, 0.5), bottom-left (0, 0.5)..(0.5, 1), top-right (0.5, 0)..(1, 0.5), bottom-right (0.5, 0.5)..(1, 1)), 4 vertices per link, white, layer 3, depth `[0x82921a5c]` = **5065.536** (behind enemies / players), blend `[0x82931b4c]`, `|= 0x5c0`, translation = (X, Y) of the object. Links are `texW / 2` x `texH / 2` quads (8 x 8 for a 16 px texture):
  - **Top run** (`0x8237f508`, link i = 0 .. `+0x110` - 1): x = `x0 + 8 i` .. + texW / 2 with **x0 = -5 - (off rem 16) - half** (off rem 16 = off - 16 x trunc(off / 16)), y (render, up) from -16 to -(16 + texH / 2) = world **Y + 16 .. Y + 16 + texH / 2**; atlas tile **top-left for even i, bottom-left for odd i**. The run slides left by 1 px per px of `off`.
  - **Vertical runs** (`0x8237f6c8`, count ceil((L + 7) / 8)): left chain **x = X - half - 32** (8 wide), L = len + off; right chain **x = X + half + 16**, L = len - off; link i spans world **Y + L + 35 - 8 i .. + texH / 2 above that** (i = 0 at the pan end, up to the beam); tile **top-right for odd i, bottom-right for even i**. Drawn in two passes (odd then even indices) into the same item.
- **Not read**: the layer / depth of the eight OPD instances (set in the first update state, the same family as the other gimmicks: layer 3), the exact frame images (use libra frames 0 / 3 / 8 and anims 1, 2, 9, 10 of the extracted OPD, `godot/assets/gimmicks/libra/`), the quad order (the quad index parameter of the link builders is `i`, INFERRED from the call shape).
### Open (roadmap M4/09)
- (Online weigh and receive read 2026-11-16: section "Weigh online".) Draw read: section above.

### Built 2026-11-14 (Sonnet, from `0x8237dae0` read again; `stage_balance.gd`, `balance_test`)
- Pans are the one-way kind (`solid = false`).
- **Move probe** (decompile `0x8237dae0`): when the integer offset changes by d, the SINKING pan's box (x0 + 4 .. x1 - 4) shifted down by d is probed: the bottom line (y1 + d) with `0x823c37d0` mode **0x201** (the exe's `StageHit.ray_hit` reads 0x200 as "skip tiles" = room boxes only: other platforms), else the top line (y0 + d) with mode **0x101** (tiles only); on a hit the floor probe `0x823c2d80` at the line's left end (a room-box hit: the same point, INFERRED) gives depth = -ofs (minus 8 when > 8) and the step becomes d - depth (depth 0 = unchanged). Consequence in chapter 1: the left pan stops when its **top** reaches the floor tiles at y 2336 (offset 62), not at the +104 limit; the scale's own pans are kept out of the bottom-line probe. V check: does the left pan really stop that early in the original (offset ~62 of the +-104 travel)?
- SE 0xf1 is played at the scale every 1.0 s while it moves.
- NOT built: sprites (draw `0x8237e1b8`: beam, chains, pans; the layout / rotation constants are unread, roadmap M4/09), online receive (weight word read 2026-11-15: 1 per player).

### Godot fix list (Sonnet; `godot/stage/stage_balance.gd`) - items 1, 2 and the SE half of 3 applied 2026-11-14; the draw half of 3 open
1. Pan colliders: the one-way kind (stand from above), unless the shared kind-1 meaning says otherwise.
2. Wall / floor probe under the pans (`0x823c37d0` types 0x201 / 0x101, stop keeping 8 px).
3. Hook SE 0xf1 every 1.0 s while moving; draw the beam, chains and pans (data/gimmick/libra, anims 1 / 2, 9 / 10 while moving).

- **Spot-check (Opus batch 5, 2026-11-16)**: the side rule of `0x8237ed70` re-read (x < centre `+0xec` -> the weight is negated: left negative, right positive) and the 0x20d / 0x20e sends: match.
### Weigh online + receive read (Opus batch 3, 2026-11-16; decompile `0x8237ed70`, `0x8237eb20`; CONFIRMED unless tagged)
- **Contact record** (queue `+0x1a0`, from message 0x204): {+0 sender handle, +4 contact x, +0xc weight}. Side = contact x vs the balance centre `+0xec`: **x < centre = left pan (0), else right pan (1)**; each contact is re-queued on its pan (`0x82393c08` onto the pan list `+0x124 + 0x40 pan`); a **left contact counts -weight, a right contact +weight** (the code negates the left one): the weigh result is **positive = right heavier**, negative = left heavier, 0 = balanced. (The earlier text "left minus right" is the same rule read the other way; Godot must match: left negative.)
- **Offline** (`0x8243f6d0` false): result = the sum of the signed weights of all queued contacts.
- **Online host** (`0x82441b00` and `0x82441f48` both true): sum over the queued contacts of the signed weights, **except that a contact of a remote player (handle's object has flag bit 1 set) counts only when its handle is the local player's** (`0x8245cce8`); remote players' weights come from the received list instead: `+0x1d0` = sum of the signed 16-bit weights of the list `+0x1c4` (entries {weight low 16, slot high 16}); result = local sum + `+0x1d0`. When the result differs from the last sent `+0x19c` the host sends message **0x20d {total}** to the peers (`0x82377978`) and stores it.
- **Online client**: only the local player's contact weight counts (a contact whose handle = the local handle; its signed weight = `v`, else 0); when it differs from the last sent `+0x1d0` the client sends message **0x20e {weight, host flag}** and stores it; the result returned is the host's last total `+0x19c` (so the pans on a client follow the host's number, not the local contacts).
- **Receive `0x8237eb20` (vt+0x74)**: packet kind **4** (from 0x20d): `+0x19c` = the total (packet `+0x10`); kind **5** (from 0x20e): list `+0x1c4` entry = weight (`+0x10`, low 16) | slot (`+0x14`, low 16) << 16, replacing the entry of the same slot or appended (`0x824b96f8`). Nothing else is received.
- **Fix 5 BUILT 2026-12-03** (`GimmickBalance._weigh_online` / `net_recv`, `gimmick_relay_test`; Godot sign: left heavy positive; layout INFERRED, M5/30). Original plan: Godot's balance weighs offline only; for co-op: host sums local + the per-slot list, clients return the host total; messages 0x20d (total on change) and 0x20e (own weight on change). One local player weight 1 per standing player (STAGES.md 0x204).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (gap, chain length, travel: built)
- [x] 3. State machine (move / delay / floor probes built)
- [x] 4. Collision (pan boxes, one-way kind)
- [x] 5. Interaction (weight = 1 per standing player; online weigh read 2026-11-16: host total + per-slot list, client follows the host; online build = fix 5, M5)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (read 2026-11-16 and built: beam, hooks, pans, chain links; INFERRED: beam rotation sign, instance layer, vertical quad direction)
- [x] 9. Sounds (SE 0xf1 every 1 s while moving)
- [x] 10. Save / persistence (nothing saved; online receive `0x8237eb20` read 2026-11-16: kinds 4 / 5, see "Weigh online")
- [x] 11. Docs (this doc + FACTS line; open items in roadmap)
- [x] 12. Render + test (`balance_test` + `tests/tools/balance_render.gd`, sprites drawn 2026-11-16)
4. **(built 2026-11-16, balance_test + render looked at; vertical link quad hangs below its anchor line (INFERRED reading), beam rotation sign + OPD instance depth INFERRED)** (from "Draw read") Draw: beam frame 0 x 2 rotated off / 24 rad at (X -+ half, Y + 48); hooks anims 1 / 2 (9 / 10 while moving) at (X -+ half, Y); pans frame 3 + frame 8 at (X -+ (half + 24), Y + 48 + len +- off); the top run (`+0x110` links, x0 = -5 - (off rem 16) - half, y Y + 16, atlas tiles TL / BL by parity) and two vertical runs (x X - half - 32 / X + half + 16, L = len +- off, tiles TR / BR by parity), links 8 x 8, depth 5065.536 layer 3; the per-frame offset is `off` (int). Test: link counts and positions for chapter 1 (p0 96, p1 136) at off 0 and 40; render looked at. Online receive (`0x8237eb20`) stays M5.

# Treant (`ent`)

Source: patched `default.xex` 0.0.2.4, Ghidra decompile of Think `0x8230aa28` (8.5 KB, keeps its `switch`) and its helpers; 2026-10-30. Movement decisions redone from the regenerated decompile (VMX fix 289b943) and checked against the `ppcd.py` + `vmx128.mjs` listing (lanes audit row 6, 2026-10-30); Init `0x8230a950`, Load `0x8230a6e0`, the whole Think (every state's sub 0 / sub 1), probes `0x8230d220` / `0x8230d420`, effects `0x8230d0b8` / `0x8230ded0`, sound `0x8230e018`, draw `0x8230da48`, destructor read from the listing in the **enemy checklist, 2026-11-02**. Tags as in ENEMY_AI.md. Godot: `godot/enemies/treant/enemy_treant.gd` (`EnemyTreant`), test `tests/enemies/treant_test.gd`, render `tests/tools/treant_render.gd`. Placed by `StageObjects.STATIC_CLASSES` (00_01 has 6, 00_09 too). Sprites: the OPD `p_ent00` has no anims; the 16 frames are joint parts drawn by `JntPlayer` (`docs/JNT2.md`, same as the Gurkha Master [troop.md](troop.md)), so the INDEX flag "blocked (jnt2)" was stale and is gone (`tools/enemy_index.mjs`).

The exe Treant **never turns** and walks back toward a player behind it (CONFIRMED below), so the fan turn and values are not used.

## Class
- Factory `0x8230a690` (size 0x13458), ctor `0x8230a3b0` (base `0x8223fbb0`, name string `0x821e16d0`), vtable `0x821e3ed8`. Slots: +0x00 dtor `0x8230a5f8` (frees the jnt object `0x823cf848` + `0x8228f128` and the box list, base dtor `0x82241df0`), +0x08 load `0x8230a6e0`, +0x10 driver `0x8230a8f0` (base update `0x82240cb0`, then the jnt tick `0x823ceea0` while the jnt object is not ready), +0x24 draw `0x8230da48`, +0x68 Init `0x8230a950`, +0x70 Think `0x8230aa28`, +0x84 `0x8230d818`, +0x88 OnDeath `0x8230d830`, +0x9c hit boxes `0x8230cb90`, +0xb0 `0x8230d8a8`. CONFIRMED
- EnemyParam row 15 (HP 35, o4a 2 = blood colour 2). Sprites: OPD `p_ent00` (16 part frames, no anims, every frame pivot (0, 0)) animated by the joint skeleton `enemy/ent/j_ent.jnt2` (18 joints, 36 poses, 6 anims, 8 pts8; JNT2.md). CONFIRMED
- **Object position = the skeleton ROOT joint** (checklist 2026-11-02, CONFIRMED). Every Think starts by moving the jnt object by (position - jnt point `+0x3c`) (`0x823cef60`) and ends with the skeleton tick and `position (+0x58/+0x5c) = jnt point` (`0x8230cb70`, unconditional: no anchor-switch rule like the Gurkha Master's). The jnt object's solved joint coordinates are relative to this root point, and the foot anchor (`0x823cf748`: joint x / y + anchorY, listing) is the **floor line**: in the idle pose the root sits **56.3 px above the floor line** (joint 3 is 42.3 below the root, anchorY 14 more; 50..56.5 over the anims, the root moves with the planted foot). So every rect and offset the code states "relative to the position" is relative to a point about 56 px above the floor: aggro box, ahead / behind boxes, sensor + body rect (-80..+55 reaches the floor line, not 55 px below it; the old note "rects may reach 55 px below the floor" was the Godot floor-line reference), probe points, dust at y + 52 / + 35 / + 32. Godot keeps `position` = floor line (JntPlayer `anchor_off` lifts the body); `EnemyTreant.ep()` = position + (0, anchor_off.y) = the exe point.
- Fields: state `+0x133dc`, sub `+0x13404`, timer `+0x13420`, dir float `+0x13414` (facing sign: idle side test, effect offsets), jnt facing `+0x28` (+1 right; walk velocity sign and the side argument of `0x8224f0f8`), target point copy `+0x133e0` (= base `+0x60`, the player's body middle, copied at the start of every Think), awake latch `+0x13434` (set by the aggro box and by `0x8230d818`), idle flag `+0x13433`, box list `+0x13438..`, body box handle `+0x1344c`, box parity `+0x13448`, hit latch `+0x13450`, `+0x1341c` (effect scale passed to the death smoke, never written: 0). The velocity word `+0x80` is only set to +-1 or 0: walk forward = +1 if jnt `+0x28` == 1 else -1 (the facing), walk back the opposite, 0 in idle sub 0 and OnDeath; swing states leave it as it was. The base Move adds it to the position (1 px/s, then the next Think moves the jnt by it): Godot sets `vel` the same way.

## Spawn (checklist 2, 2026-11-02)
- No set.dat param (vt+0x4c is the base stub). Load `0x8230a6e0`: base load `0x82240b88`; jnt object `0x823cecc0` (0xe0 B) from `0x821e3eb4` at (int(spawn x), int(spawn y) - 16) (`0x821f8e70` = -16), scale (1, 1) (`+0x20/+0x24`), depth `+0x34` = (id & 63) x 65.536 (`0x828f6a18`), play flags 0x62, `+0x70` = (position y + position x) x 0.1 mod 2; **`+0xe8` = 1.0 (gravity scale), `+0x12c` = 1 (floor probes skip one-way floors), `+0x11d` = 1 (airborne enabled)**; the jnt mirror bit is set later by Init.
- Init `0x8230a950` (listing, **CONFIRMED**: `0x821f8c30` is a splat of -30): dir `+0x13414` = 1.0, or -1.0 when the set.dat facing x `+0x78` < 0; dir > 0 sets jnt `+0x28` = 1 and the mirror bit (`+0x10` |= 1), i.e. **dir +1 = facing right** (the unmirrored art faces left); then **position y (`+0x5c`) += -30**. The first Think moves the jnt object to the position, so the root point is **set.dat y - 30**.
- **No first-frame drop** (the base update `0x82240cb0` drops only when the probe count `+0x1b0` != 0 on the first update; the Treant registers its probes at the end of Think `0x8230d220`, after it, and clears and re-registers them every Think). With the idle pose (root 56.3 above the floor) the floor line is 26.3 px below the set.dat y; the stages place the Treant 24..25 px above the floor (00_01: gaps 24, 24, 25, 25, 25, 25), so it stands within 2 px of the floor after Init and the floor probe lifts it those px. Godot: `_init_state` (was `_snap_floor`, which put the feet on the floor 24 px from the set.dat y in the wrong frame).
- Facing from set.dat; never changes. Sound group: none (SEs by id). The jnt object loads asynchronously (Think only ticks the skeleton while its `+8` != 3, then the state machine starts): Godot has it ready at once.

## Anims (skeleton anim index, play flags)
| state | anim | flags | what |
|---|---|---|---|
| 1 idle | 0 | 0x62 (loop) | sway, poses 13 / 14, 100 ticks per cycle |
| 2 walk | 1 | 0x62 | stride, 150 ticks; root motion moves the art toward -x, i.e. forward for the left-facing art (MEASURED in Godot: about 61 px per cycle, 24 px/s) |
| 3 walk back | 2 | 0x62 | the same stride backwards (about +54 px per cycle unflipped) |
| 4 swing B | 5 | 0x60 (once) | 251 ticks |
| 5 swing A | 3 | 0x60 | 207 ticks |
| 7 death | 4 | 0x60 | 185 ticks, held |

## Think `0x8230aa28`
- **Order per update** (listing `0x8230aa28..0x8230cb90`): jnt not ready -> skeleton tick only. Else: copy the target point `+0x60` -> `+0x133e0`; move the jnt to the position; near latch `0x8230e108`; state switch; skeleton tick `0x823ceea0`; position = jnt point; probes `0x8230d220`. The base Move and the base collision `0x82243ea8` follow in the base update.
- **State entries run one update late** (checklist 2026-11-02, as the Gurkha Master): a transition writes the state and `+0x13404` (sub) = 0; the state's **sub 0** (next update) makes the play request (`+0x6c` anim, `+0x70` start step 0, `+0x74` flags 0x62 / 0x60, bits cleared), timer `+0x13420` = 0, sub = 1 and ends the update; the body (sub 1) runs from the update after, with `timer += dt` first in walks, swing B and death. Godot `_enter` / `_request`.
- **0** -> 1 (sets `+0x13400` = 1).
- Helpers: `rand(0, 2)` = `0x825c08c8` = a + r % (b - a), so **0 or 1** (CONFIRMED). `0x8224eeb8(me +0x58, target +0x33e0, -300, -150, 300, 150)` (listing): x in [me.x - 300, me.x + 300], y in [me.y - 150, me.y + 150] **inclusive** and the room test (`0x823c3150` at both points); `0x8224f0f8(r, y0, y1, me, target, side)` (always with the room test): side 0 = x in [me.x - r, me.x], side 2 = [me.x, me.x + r], y in [me.y + y0, me.y + y1]; Think passes side 2 for "ahead" when jnt `+0x28` > 0 else 0, and the other side for "behind". **me = the position = the root point, target = the player's body middle** (Godot used the target's feet / position and the floor line before 2026-11-02). All boxes below use y -150..150.
- **1 idle**: sub 0 plays anim 0, vel 0, idle flag. Only on a cycle-end frame (jnt `+0x48` bit 2): the player inside `0x8224eeb8(-300, -150, 300, 150)` sets the awake latch `+0x13434` (never cleared); with the latch set, `r = rand(0, 2)`: r 0 and the player 0..100 px ahead -> **5** (no probe); r 1 and 0..150 px ahead -> **4** if the forward probe `0x8230d420(0)` passes, else stay idle; otherwise, the player strictly in front at any distance (dir > 0 and my x < target x, or dir < 0 and target x < my x; vcmpgtfp128 at `0x8230ae9c` / `0x8230aeec`) -> **2** if the forward probe passes, else **3** if the back probe `0x8230d420(1)` passes, else stay. Player behind: stays idle. CONFIRMED
- **2 walk** (anim 1): vel (+1 / -1 by jnt `+0x28`); dust `0x8230d0b8` while the timer is in 0.9..1.0 s and 2.1..2.2 s (below); on a new anim step (bit 3) step 2 -> **SE 0x7e** at joint 6, step 5 -> SE 0x7e at joint 3 (`0x8230e018`: the joint's solved point + the object point). At the cycle end: r 0 + forward probe + 0..100 ahead -> **5**; r 1 + 0..150 ahead -> **4** if the forward probe passes (else skip to the last test); otherwise the player behind or level (target x <= my x facing right, my x < target x facing left; `0x8230b56c` / `0x8230b5bc`): within 300 behind -> **3** (walk back toward it), farther -> keep walking; the player in front -> **1**. Last: forward probe failed while still in 2 -> **3** if the back probe passes, else **1**. CONFIRMED
- **3 walk back** (anim 2): same dust / sounds, velocity sign reversed. At the cycle end: forward probe failed -> **1**; the player in front or level (my x <= target x facing right, target x < my x facing left; `0x8230bb54` / `0x8230bba4`), any distance -> **2**; else keep backing; back probe failed -> **2** (forward probe passes here). CONFIRMED
- So the Treant follows the player on both sides without turning: forward toward a player in front (one walk cycle, then one idle cycle, repeating), backward toward a player who got behind it while it walked or swung (within 300 px), and it keeps backing (no range limit) until the player is in front again. A player behind an idle Treant does not make it move.
- **4 swing B** (anim 5) and **5 swing A** (anim 3): sub 1 of swing B counts the timer; on step 2 **SE 0x12d** (state 4) / **SE 0x82** (state 5) at joint 14; swing B dust at 1.85..1.95 s. When the anim finished (bit 1): forward probe + player 0..300 ahead -> **2**, back probe + player 0..300 behind -> **3**, else **1**. CONFIRMED
- **7 death** (OnDeath `0x8230d830`, once: base OnDeath `0x82247990` then state 7, vel 0, timer 0, sub 0): sub 0 plays anim 4 (flags 0x60) -> sub 1: **SE 0xab** at (int x, int y) of the root point every 10th tick (int(timer x 60) % 10 == 0, `0x82250ad8`); at every 5th tick each of the 18 joints starts a death smoke (below) with chance 1 in 5 (rand(0, 5) == 0); leaves at 1.65..1.75 s; after **2.25 s** (`0x821da874`) the jnt object is flagged (`+0x48` |= 1) -> **8**.
- **8 pieces**: every drawn joint becomes a piece; piece i starts at tick i; per frame `y += vy dt`, `T += dt`, `vy += T x 9.8 + frand(0, 3)` (`0x821c9b20`, `0x821be748`); a piece that touches a tile (`0x823c31d8`) stops and fades by `240 + frand(-50, 50)` per second (`0x82103b5c`, `0x821c4444` / `0x821c4524`) plus a landing puff; after **1.7 s** (`0x821de35c`) -> 9 -> 10 (jnt hidden, `+0x15` = 0, removed through vt+0x44). CONFIRMED (piece x drift not drawn).
- The Treant **never turns**: no facing write in Think or its helpers. CONFIRMED (Init `0x8230a950` sets the facing once from set.dat, listing).

## Probes
- **Path probe `0x8230d420(side)`** (read from the listing 2026-11-02, was INFERRED): side 0 = forward (dir), side 1 = back. (1) A 1 px ray down (`0x8224e7c0`: line probe `0x823c37d0`, tiles only `0x103`; true when it **misses**) at the root point + (dir x 80 forward / -dir x 40 back, **58**) must **hit** (floor ahead: the floor line is 56 below the root). (2) `0x8224e890(A, direction)`: the horizontal ray from A = (x, y + **50**) along dir (forward) / -dir (back), **4096** px (`0x821f91c0`, line probe mode 3), returns the distance to the hit (0 when nothing is hit) and it must be **>= 120** (forward, `0x821c3110`) / **>= 70** (back, `0x821c4510`). So the Treant needs a wall within 4096 px and at least 120 / 70 px of run, and floor under the probe point.
- **Floor probes `0x8230d220`** (end of Think; counts `+0x1a8/+0x1ac/+0x1b0` cleared, `+0x125` = 0 then set by each registration): 3 floor probes at the anchor foot x (`0x823cf748`: joint x + object x, int) + {0, +16, -16} (`0x821bdd38` = 16) and y = anchor floor y - 1, relative to the position (-1 px from the floor line), registered with `0x82243ac0`. **8 wall probes** while |vel.x| > 1e-5 (`0x8210378c`), registered with `0x82243a78`, relative to the root point and mirrored by the velocity sign as (x + 1) x s: (0, 48), (7, 32), (14, 16), (21, 0), (28, -16), (35, -32), (42, -48), (48, -64) (a slanted line from just above the floor up to the head: `0x821d87bc` 7, `0x821da734` 14, `0x821dd938` 28, `0x821d8ecc` 35, `0x821c0324` 48, `0x821bf808` 32, ...). The response `0x82243ea8` (6.6 KB: slope / one-way type lists `0x82245998` / `0x82245a80`, floor_ofs `0x823c2d80`, edge probes `0x823c2720` / `0x823c2468`) is **not ported**: Godot stands while a floor probe has floor (`BodyProbe.on_floor`, lifting a sunk probe up to 16 px) and falls by the base fall step otherwise, and refuses a root-motion step that would put a wall probe point into solid ground (INFERRED response; ENEMY_ROUTINES).

## Boxes `0x8230cb90` (listing `0x8230cb90..0x8230cf24`, 2026-10-30, CONFIRMED)
- Skipped while the jnt object is not ready (`+0x13454`, its `+8` == 3), while dead (`0x82242798`) or removed. All rects are relative to the jnt point `+0x3c` (= the object position = **the root joint**, see Class: bottoms at +55 = the floor line).
- **Sensor rect** x - 90 .. x + 90, y - 100 .. y + 55 (`0x821f9330` = 90, `0x821f8f10` = 100, `0x821f9150` = 55; box at sp+0xf0: (x + 90, y - 100), (x - 90, y + 55)), flags **0x40000000** (a region with no hit / contact bits), handle `+0x1344c`.
- **Latch `+0x13450`** (`0x8230e108`, called from Think): while set it stays set as long as any registered pts8 box touches something with mask 1 (the player body); otherwise it becomes "the sensor rect touches a player body" (`0x823c4e00(handle, 0x40000003)`). So it is a **proximity switch recomputed every frame**, not a one-time "first touched" latch (an earlier note said that).
- Latch clear: one **body rect** x - 40 .. x + 40, y - 80 .. y + 55 (`0x821f8910` = 40, `0x821f9230` = 80, 55), flags **0x40000008** (can be hit, no contact damage), handle `+0x1c4`.
- Latch set: the **pts8 records** of `j_ent.jnt2` from index `+0x13448` in steps of 2 (`0x823cf090` gives each record's box; type byte 1 / 2 / 3 -> flags 0x40000001 / 0x40000008 / 0x40000009, else 0x80000000; all 8 records are type 3 = body + contact), power = ATK `+0xa8`, handles kept in the list `+0x13438`.
- `+0x13448 ^= 1` at the end of every call: the even and odd records alternate per frame (4 live boxes per frame).
- Godot (`_update_near`, `boxes`): as above, sensor and body rect about `ep()` (2026-11-02; they were about the floor line, 56 px too low); the pts8 boxes were already placed by their joints. The player body = the target's `body_rect()` (a node without one: its position). Not built: the room argument of the registration, the touch switch's N-player / attack-region queries (ENEMY_ROUTINES "Touch switch").

## Draw (checklist 4, 2026-11-02)
- vt+0x24 `0x8230da48`: while the jnt object is ready and not dead-removed: move the jnt to the position (`0x823cef60`), solve (`0x823cffc8`), draw the skeleton `0x823d01a0` if shown (`+0x14`). The joint frames are drawn about their joint points; the OPD frame pivots of `p_ent00` are all (0, 0) (object.json `px` / `py`), so `use_pivot` has no effect (unlike the troop). Draw list (`draw`, 15 joints, `draw[0]` on top): 10, 8, 9, 3, 1, 2, 4, 6, 5, 16, 17, 0, 12, 14, 13. Mirror: x and angles negated when facing right (jnt bit 0), the art faces left. Depth `+0x34` = (object id & 63) x 65.536: the per-instance depth between overlapping enemies is NOT replicated (Godot z by `DrawOrder.ENEMY`).
- Death pieces keep the joint sprites (copied at the pose they had), the fade is the colour alpha.

## Effects (checklist 7, 2026-11-02; none seen in play)
All effects are added to the effect list `0x822328e8` (outlive the enemy, free themselves); no box registration.
- **Dust / leaf puff `0x8230d0b8(pos, bias)`** (CONFIRMED; same class as the Glasya Labolas puff, grasha.md): one p_com00 smoke `0x8222dd18` (anim 0x21 `ani_smoke02` looping, depth 65535) from the block {pos, life **frand(0.1, 1.2)**, start scale **frand(bias + 0.1, bias + 0.5)**, end scale **frand(bias + 0.5, bias + 1.0)**, colour **0xffffff80 + rand(-60, 60)** (alpha byte), rise **frand(0, 10)** px/s, type 2}; `bias` = frand(0.1, 0.5) (times 2 / 1.5 in the death leaves). Godot `FxSprite.smoke` (alpha byte argument added) via `_puff`.
- **Walk dust** (every update inside the window, two puffs): forward walk while the timer is in (0.9, 1.0) s and (2.1, 2.2) s: root point + (dir x frand(0, 17.5), 52) and (dir x frand(17.5, 35), 52) (second window: frand(5, 17.5) and frand(17.5, 40)); walk back both windows: dir x frand(-12.5, 5) and dir x frand(-30, -12.5), y + 52 (`0x821f99f0` = 52: 4 px above the floor line).
- **Swing B dust** (timer in (1.85, 1.95) s, two puffs per update): root + (dir x frand(12, 17.5), 35) and (dir x frand(17.5, 47), 35). Swing A: none.
- **Death smoke `0x8230ded0(joint point)`** (per joint, 1 in 5, every 5th tick): burst emitter `0x82228780` at (x, y + 5), radius 30, 0.1 s, 1 - int(`+0x1341c` x -3) = **1** object (`+0x1341c` is never written) with the factory `0x8230dbd0` = flame blob `0x824970a0` (drift (frand(-0.2, 0.2), frand(-1, -0.5)), damping frand(0.85, 0.95) per axis, colour `0x828f6a4c` = 0xffcc7f99, fade after `0x828f6a44` = 1.2 s: the fire-trail blob, `FxBlob.COLOR`), plus a second emitter at (x, y), radius 30, 0.1 s, **6** objects with the factory `0x8230de00` = p_com00 `0x8222d4d0` type 0 (anim 0 `ani_fire00`; velocity (0, -0.5), acceleration (0, frand(-400, -100))). Godot `_death_smoke` (`FxBurst`, `FxBlob`, `FxSprite`), the same blocks as the Une / fire trail.
- **Death leaves** (timer in (1.65, 1.75) s, two puffs per update): root + (dir x frand(-30, 0), 32) with bias x 2 (`0x821d8f38`) and root + (dir x frand(0, 30), 32) with bias x 1.5 (`0x821c67c8`) (`0x821f8ec0` = 32; the second call's y constant is read as the same 32).
- **Piece landing puff** (state 8, the first update a piece touches a tile): one puff with bias x 1.5; its offset (x + frand(-10, 10) at the piece) is INFERRED (the landing block `0x8230c738..0x8230c868` mixes the piece's x drift with the puff position; the piece x drift itself is not built).

## Hit and death (checklist 8, 2026-11-02)
- vt+0x30 hit received and vt+0x58 death request: base (no Treant override). **vt+0x84 `0x8230d818` (damaged, still alive): sets the awake latch `+0x13434` = 1** (a hit wakes it for good; Godot `_on_hit_alive`, was missing). vt+0x88 OnDeath `0x8230d830`: once (state 7 already: nothing), base OnDeath, state 7, vel 0, timer 0, sub 0. Boxes: none while dead; the death anim is held 2.25 s, then the pieces, removal 1.7 s later (above). Drops / score: the base.
- Death effects: SE 0xab every 10 ticks, smoke bursts at the joints, leaves, landing puffs (Effects above).

## Shots
- None. The Treant fires no projectile and owns no breakable object (rule 9): Think spawns only the leaf / dust puff `0x8222dd18` (`0x8230d0b8`) and the death smoke emitters `0x82228780` (`0x8230ded0`), all added to the effect list `0x822328e8` with no box registration (`0x823c4c40` is called only by the box slot `0x8230cb90`). The death pieces are drawn sprites without boxes. **Breakable: no**, nothing to break. CONFIRMED (spawners).

## Sounds (checklist 9)
| trigger | id | cue / where |
|---|---|---|
| walk forward / back, anim step 2 | 0x7e | at joint 6 (`0x8230e018`) |
| walk forward / back, anim step 5 | 0x7e | at joint 3 |
| swing B, anim step 2 | 0x12d | at joint 14 |
| swing A, anim step 2 | 0x82 | at joint 14 |
| death, every 10th tick | 0xab | at the root point (`0x82250ad8`) |
No voice, no sound group, no sound on the pieces landing (the exe's landing block has no sound call), none on the dust.

## Open (named in ENEMY_ROUTINES.md)
- Base collision response `0x82243ea8` not ported (floor / wall probe response, slopes, one-way lists): probe points are CONFIRMED, the response INFERRED.
- Piece x drift and the landing-puff offset (INFERRED), per-instance draw depth, room argument of the box registration, touch switch queries, slot +0xb0 `0x8230d8a8` (point-in-box test of the target against position + (-f1, -f2, +f3, +f4); no caller found) not built.
- Not seen in play; V: does the Treant ever turn round, and does it walk backwards toward you when you get behind it?

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status) (2026-11-02, table below)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02: Load fields (+0xe8 / +0x12c / +0x11d), Init y - 30 CONFIRMED, no first-frame drop, object point = skeleton root, floor line 56 px below; unread: the load delay of the jnt object) (roadmap ENEMY_ROUTINES.md "Treant" [RE])
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-02: sub 0 / sub 1 split (entries one update late), body-middle target + room tests about the root point, vel +-1, path probe `0x8230d420` read, floor + wall probe points; partial: the base collision response `0x82243ea8` INFERRED)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02: frame pivots (0, 0), draw list, mirror; not built: per-instance depth) (roadmap ENEMY_ROUTINES.md "Treant" [RE])
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02: reference point = root joint, sensor and body rect fixed 56 px up; pts8 parity; unread: room argument, touch-switch queries) (roadmap ENEMY_ROUTINES.md "Fire Demon" touch switch [BUILD])
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (2026-11-02: none, nothing breakable)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-02: dust / leaf puff class, walk / swing-B / back dust windows, death smoke emitters, leaves, landing puff (offset INFERRED); all free themselves, test + render)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02: vt+0x84 latches awake (was missing), OnDeath, sub 0, ticks, smoke, leaves, pieces, removal)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02: table above; positions at the joints / root point)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02: FACTS Treant line, ENEMY_ROUTINES tails)
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-02: `treant_render.gd` anims 0..5 three steps each, both facings, walk with dust, walk back, swing A / B, death smoke + pieces, nothing left 5 s after; `treant_test` "effects free themselves"; looked at by the author, not seen in play)
- [x] 12. Tests pass (2026-11-02: `treant_test`, `chapter2_spawn_drop_test`, `enemy_flip_test`, `enemy_first_frame_place_test`, `all_enemy_sprites_test`)

## Routines (coverage, 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe ent` (class `ent`, factory 0x8230a690, ctor 0x8230a3b0, vtable 0x821e3ed8: 45 slots, base 0x821e1500). **FAITHFUL** = read + replicated + tested; **INFERRED** = built, the named part guessed; **NOT BUILT** = why. Godot = `enemy_treant.gd`.

| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x8230a5f8` | destructor: jnt object + box list freed | (node freed) | FAITHFUL |
| +0x08 `0x8230a6e0` | load: jnt object at (x, y - 16), scale 1, depth, flags, gravity 1.0, `+0x12c` = 1 | `setup` | FAITHFUL (depth not built) |
| +0x10 `0x8230a8f0` | driver: base update, jnt tick while not ready | EnemyBase | FAITHFUL (load delay not built) |
| +0x24 `0x8230da48` | draw: move jnt, solve, skeleton draw | JntPlayer | FAITHFUL |
| +0x50 `0x8230a948` | jump to the base `0x82240970` | - | n/a |
| +0x68 `0x8230a950` | Init: dir, mirror, y - 30 | `_init_state` | FAITHFUL |
| +0x70 `0x8230aa28` | Think (states 0..9, subs) | `_think`, `_decide_*`, `_death_think`, `_pieces_think` | FAITHFUL; wall / floor response INFERRED (below) |
| +0x84 `0x8230d818` | damaged: awake latch | `_on_hit_alive` | FAITHFUL |
| +0x88 `0x8230d830` | OnDeath: state 7, vel 0 | `_on_death` | FAITHFUL |
| +0x9c `0x8230cb90` | register boxes (sensor, body rect, pts8 halves) | `boxes`, `_pts_half`, `_update_near` | FAITHFUL (room argument, N-player queries not built) |
| +0xb0 `0x8230d8a8` | target in [x - f1, x + f3] x [y - f2, y + f4] | - | NOT BUILT (no caller found) |
| `0x8230d0b8` | dust / leaf puff (p_com00 smoke block) | `_puff`, `_dust` | FAITHFUL |
| `0x8230d220` | probes: 3 floor + 8 wall | `_floor`, `_wall_probe_hit` | probe points FAITHFUL; response INFERRED (base collision `0x82243ea8` unread) |
| `0x8230d420` | path probe forward / back | `_path_ok`, `_ray_hit`, `_ray_len` | FAITHFUL |
| `0x8230dbd0` | death smoke factory: flame blob | `_death_smoke` | FAITHFUL |
| `0x8230dcc8` | death smoke emitter 1 (y + 5, radius 30, 0.1 s, count) | `_death_smoke` | FAITHFUL |
| `0x8230de00` | death smoke factory: p_com00 spark | `_death_smoke` | FAITHFUL |
| `0x8230ded0` | death smoke: both emitters | `_death_smoke` | FAITHFUL |
| `0x8230e018` | sound at a joint | `_se` | FAITHFUL |
| `0x8230e108` | proximity latch | `_update_near` | FAITHFUL (queries: see Boxes) |
| `0x8224eeb8` / `0x8224f0f8` | box tests (aggro, ahead / behind) | `_in_aggro_box`, `_ahead`, `_behind` | FAITHFUL |
| `0x8224e7c0` / `0x8224e890` | 1 px ray / ray distance | `_ray_hit`, `_ray_len` | FAITHFUL |

Child objects: the dust puff `0x8222dd18` and the death emitters `0x82228780` (flame blob `0x824970a0`, p_com00 `0x8222d4d0`) are shared classes; host region classes `0x821e10ac`, `0x821e10c0` (box shapes of the registration) n/a.

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- = P (CONFIRMED 2026-11-22): the base load `0x82242170` asks for `data/opd/enemy/ent/p_ent.opd` (name "ent", strings `0x821e16d0` / `0x821e1324` / `0x821e1328`), which is not in the package (only `p_ent00.opd`); it still makes the part and adds it to `+0x108` (no load check); the sprite request ends with no data (`0x823d2520` clears the sprite and reports "not loading", so the enemy runs), and vt+0xe4 `0x8225d078` writes nothing because the frame's box count `0x8225b9f0` is 0 with no data: the aim writer's zeroed output stays, aim = P; built AIM-4 (`enemy_aim_box_test`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".

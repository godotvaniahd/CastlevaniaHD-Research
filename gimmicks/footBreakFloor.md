# footBreakFloor (floor that crumbles under a standing player)

Class index 13, create `0x82391970` (object 0x154 B), vtable `0x821e6350`. Init `0x82391ad0`, per-frame update `0x82391d58`, draw `0x82392080`, message handler `0x82392140`, break notify `0x82392168`. Sprite `data/gimmick/bbrock/p_hd_bbrock0<p0>.opd` (name table `0x821d6b74`; 3 sprites, each 32x16, anim `anime0` = frames r0, r1, r2, r4, `break`, 6 ticks each). Godot: `godot/gimmicks/gimmick_foot_break_floor.gd`, test `godot/tests/stage/chapter1_breakables_test.gd`. CONFIRMED unless tagged. Chapter 1: 5 in stage 00_07, all `p0 = 2`.

- **Params**: `x, y` -> `+0xec/+0xf0`; `p0` -> `+0xfc` sprite index, stored only if < 3 (otherwise -1 and no sprite loads). Position: the draw origin is `x + half width, y + half height` (`0x82392190` from the frame bounds), so `x, y` = top-left corner (CONFIRMED 2026-11-15).
- **Collision**: solid box of the frame bounds, registered through `0x82372cf8(rect, 3, room)` (kind 3 = the solid box kind, as attackBreakWall); removed at break.
- **Contact**: message type 0x204 (the same message footSwitch gets from "something stands on it", handler `0x82392140`) does `+0x100 += 1` (the message weight `+0x1c` is ignored); `+0x100` is cleared at the end of every update. **One 0x204 per standing player per frame** (CONFIRMED 2026-12-06, "Reads of 2026-12-06").
- **Crumble** (update states 1/2): while `+0x100 != 0` and not broken: `n = min(+0x100, 4)`, sprite speed scale `+0x20 = n * 0.25` (`0x82103a2c`), advance the anim; each time the shown frame changes **SE 0xfd** (`SE_GM_KUZUREYUKA_START`). The anim only moves while someone stands on it. When it ends (`0x823d3330` false): flag `+0x104`, the pieces effect `0x82378fa0` on the last frame, packet `0x20f` (co-op sync), **SE 0xfe** (`SE_GM_KUZUREYUKA_KUZURERU`), state 3 (wait for the effect) then 4 (dead flag `+0x16`). A received break message (type 6, `0x82392168`) does the same on the other consoles.
- **Godot**: break time = 30 ticks / (0.25 * n): 2 s with one player. The pieces effect (`0x82378fa0`, last anim frame "break" 40x17, 8 cells) is built (2026-11-15) with `RockPieces.burst_parts`, the cells from `object.json` `parts` (`opd2godot.mjs`; the bbrock objects were re-baked with it); one 0x204 per standing player per frame is CONFIRMED (STAGES.md "Room-object contact 0x204", 2026-11-15).

## RE (Opus, 2026-11-15, gimmick checklist)
CONFIRMED from `re/xe_decompiled.c` and the listing (exe 0.0.2.4).

| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x82391a30` | base + piece emitter | node free | FAITHFUL |
| +0x0c | Unload `0x82392698` | shared room-object unload | - | FAITHFUL |
| +0x10 | region slot `0x82391af0` | solid box (kind 3) of the frame bounds in its room; removed at the break (`0x82392248`) | `rect` / `active` | FAITHFUL |
| +0x1c | Update `0x82391d58` | 0: loads `p_hd_bbrock0<p0>.opd` only when `+0xfc` != -1 (p0 < 3), -> 1; 1: loaded -> `0x82392190` (layer 3, depth 5065.536, centre = x + w/2, y + h/2), Init vt+0x60, -> 2; 2: crumble (below); 3: wait for the pieces (`0x823794c8`), free them, -> 4; 4: dead. Contact counter `+0x100` cleared at the end of every update | `update` / `advance` | FAITHFUL (fix 1, 2 done) |
| +0x24 | Draw `0x82392080` | before the break: anim 0 at the centre; after: the piece emitter draw `0x82379828` | `spr` / `_pieces` | FAITHFUL (fix 2, 3 done) |
| +0x40 | message `0x82392140` | 0x204 -> `+0x100` += 1 | `_riding` count | FAITHFUL (standing players only, STAGES.md "Room-object contact 0x204") |
| +0x48 | Init `0x82391ad0` | x, y -> `+0xec / +0xf0`; p0 -> `+0xfc` only when p0 < 3 | `add_to` | FAITHFUL (fix 1 done) |
| net | break notify `0x82392168` | kind 6: break on the other consoles | `net_recv` | FAITHFUL behaviour; layout INFERRED (BUILT 2026-12-03) |
| +0x30 / other | stub | no hit region: attacks do nothing | - | n/a |

- **Crumble** (state 2, CONFIRMED as described above): n = min(`+0x100`, 4), anim speed n x 0.25, SE 0xfd at (centre) on every frame change; anim end -> flag `+0x104`, **pieces**: the shared piece emitter (`+0x108`, ctor `0x82378de0` with the landing callback `0x82392350`) bursts the **last anim frame** ("break", its cells) at the centre with the **zero vector** (`0x82931880`), so the default direction **(0, 1) in y-up = straight up** (`0x825c1030` / `0x821f8ab0`), rotated by frand(-30, 30) deg, speed 80..200 (the emitter defaults; Rock overrides them to 120..400), spin 2 pi..3 pi rad/s, gravity 250, fade from 3.0 s over 0.5 s, removed on a solid tile, 5 s cap (Rock.md "Break pieces"); collider removed, SE 0xfe, state 3.
- **Piece landing smoke** (`0x82392350`, a piece removed by a tile): p_com00 smoke class `0x8222dd18` at the piece, **life 0.5, scale 0.5 -> 1.5** (corrected 2026-11-16, Opus batch 5: block at `r1+0x70` = pos, `+0x78` 0.5 (`0x82103838`), `+0x7c` 0.5, `+0x80` 1.5 (`0x821c67c8`), `+0x84` colour, `+0x88` 4.0, `+0x8c` 0), colour word 0xff8000f0, rise 4.0, tween mode 5 (field order as Rock.md "Piece smoke": life, scale from / to, colour, rise).
- **Placements**: 00_07 5 x p0 2; 00_09 13 x p0 0 and 3 x p0 1. p0 >= 3 (never placed): no sprite, the object never leaves state 0 = invisible and not solid (Godot falls back to sprite 0).

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_foot_break_floor.gd`) — DONE 2026-11-15 (1, 2, 3, 5); 4 stays M5
1. p0 >= 3: no sprite and no collider (exe), not sprite 0.
2. Draw in layer 3 at depth 5065.536 (`DrawOrder.layer_depth`): behind the players.
3. Break pieces: on the anim end burst the last anim frame's cells with the shared piece emitter defaults (speed 80..200, straight up +- 30 deg, spin 2 pi..3 pi, gravity 250, fade 3.0 + 0.5 s, tile kill) + the landing smoke above; reuse `RockPieces` (generalised) or `FxPieces`; the object frees itself when the pieces are gone.
4. **BUILT 2026-12-03** Online: 0x20f on the break (`StageObjects.net_send`; the break waits for the host's broadcast), kind-6 receive (`net_recv`) breaks it; `gimmick_relay_test`. Layout INFERRED (M5/30).
5. Test + render: p0 3 invisible / not solid, pieces spawn and free themselves, depth behind a player.

### Landing smoke resolved (Opus batch 3, 2026-11-16; `0x82392350`, ctor `0x8222dd18`, `0x822338e0`, `0x82233bd8`; CONFIRMED)
- The parameter block {x, y, life `[2]` = **0.5 s**, scale start `[3]` = **0.5**, scale end `[4]` = **1.5** (corrected 2026-11-16, Opus batch 5 spot-check from the listing `0x82392388..0x823923c0`: the stores go to `r1+0x78` = 0.5, `+0x7c` = 0.5, `+0x80` = 1.5; batch 3 took the 1.5 for the life and missed the growth), colour `[5]` = **0xff8000f0**, rise `[6]` = **4.0** (`0x821c070c`), `[7]` = 0 (stored at `+0x8c`)} goes into the p_com00 smoke effect: sprite anim **0x21 `ani_smoke02`** (36 ticks = 0.6 s per cycle) **looped for the whole life** (sprite loop byte `+0x1c` = 1 and the effect byte `+0x68` = 1, unlike the splash class of sluice.md which plays once), velocity (0, **-4**) px/s (rises 4 px/s), scale constant 0.5 (ratio end / start = 1), effect mode mask **5** (`0x822338e0`: bit 0 alpha fades linearly 1 -> 0 over the life, bit 2 the scale ramp, here a no-op): "mode 5" of the old text was the **layer**: `vt+0x38(5)` puts the effect on **layer 5**. **Colour word = effect `+0x54`, read by the draw `0x82233bd8` as `alpha = low byte`** (alpha byte x the fade factor): RGBA with the low byte alpha is CONFIRMED for effect colours: **RGB (255, 128, 0) orange, alpha 0xf0 = 240 fading to 0 over the 0.5 s life** (byte order rechecked 2026-12-05: the draw `0x82233bd8` reads the alpha as the word's low byte (`lbz 0x63(r1)` of the colour stored at `0x60(r1)`), the same R G B A order as ricochet-rock.md "Colour byte order settled"; the old "INFERRED byte order" note in roadmap M4/09 is closed). The effect is added to the effect list (`0x822328e8`), outlives the floor and frees itself at the end of its life. Spawned only when `param_1` = 0 (the piece callback argument), once per removed piece.
- **Sonnet fix 5 (BUILT 2026-11-16: colour, scale, life, rise, fade were already in; layer 5 = DrawOrder.FRONT added; foot_break_floor_test checks all)**: the landing smoke = a looped `ani_smoke02` sprite, scale 0.5, orange (1, 0.5, 0), alpha 240/255 x (1 - t / 1.5), rising 4 px/s, layer 5, life 1.5 s; test the colour and the fade.
- **Sonnet fix 6 (BUILT 2026-11-16; foot_break_floor_test checks life 0.5, grow 2.0/s, fade)** (Opus batch 5 spot-check): landing smoke life **0.5 s** (not 1.5) with the scale growing **0.5 -> 1.5** linearly while the alpha fades 240 -> 0 (tween mode 5 = fade + scale); the anim loop, colour, rise 4 px/s and layer 5 stay; update `foot_break_floor_test`.

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch 2; senders from STAGES.md "Room-object contact 0x204" + listing `0x82445824`, `0x82446240..0x82446608`, `0x82446a80`, decompile `0x82447d40`)
- **One 0x204 per body** (CONFIRMED): the three 0x204 senders are known: (1) each player's move step `0x82457b80` sends one message per frame to the one room object under its feet while standing (or on the landing frame); (2) the Bone Pillar aux sends one per frame to the foreign room object under skull 0 (no placed pillar stands on a footBreakFloor); (3) a PushBox sends only to an owner with the PushBox class hash, never to a footBreakFloor. The handler adds 1 per message whatever the weight. So the count `+0x100` = the number of players standing on it this frame (capped at 4 by the speed rule).
- **Player update gate `+0x911`**: written only by the player ctor (`0x82445824`, 0), the player setup `0x82445d78` at its end (`0x82446608`, r20 = 1 from `0x82446240`) and the teardown `0x82446620` (`0x82446a80`, 0): it is a "set up" flag, **not** a proof of local control (the old STAGES "INFERRED = locally controlled" was a guess). `0x82447d40` calls the move step unconditionally. Whether a remote player's copy is a full player object updated on each console (and so also sends 0x204 there) belongs to the online work (M5/34); Godot counts every player in `StageObjects.players`.
- Rule 9: not an enemy-owned object; the floor is broken only by standing (no hit box).
- No Godot fix (the count rule matches).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-15): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (read 2026-11-15; built, p0 >= 3 = no sprite / no collider, fix 1): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (2026-11-15: crumble speed / steps built): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (2026-11-15: solid 32 x 16 frame box, removed at the break; built): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (one 0x204 per body CONFIRMED 2026-12-06; remote player copies = M5/34) (2026-11-15: standing players' 0x204, min 4; built): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (2026-11-15: no hit region, attacks do nothing): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (read 2026-11-15; pieces + landing smoke built, fix 3; smoke colour and "mode 5" resolved 2026-11-16, see "Landing smoke resolved"; was: the smoke colour word 0xff8000f0 read as RGBA INFERRED, mode 5 not modelled): every emitter / particle / palette effect with the exe values; each frees itself
- [x] 8. Draw (read 2026-11-15; layer 3 depth 5065.536 built, fix 2): parts, pivots, z order, animation ids, both facings
- [x] 9. Sounds (2026-11-15: 0xfd per frame change, 0xfe at the break; built): every SE with its trigger
- [x] 10. Save / persistence (online 0x20f + kind-6 receive built 2026-12-03, fix 4; packet layout INFERRED, M5/30): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (2026-11-15): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (fix 5; `tests/gimmicks/foot_break_floor_test.gd`, `tests/tools/foot_break_floor_render.gd`; the pieces free themselves): a render of every state, a test per rule, effects free themselves when the object is removed
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

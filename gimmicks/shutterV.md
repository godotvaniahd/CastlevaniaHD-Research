# shutterV

Class index 27 (table order), vtable `0x821e74d0` (exe 0.0.2.4, texture string `data/gimmick/shutter/shutter0.dds` just before the class name). Ctor `0x823a50a8` (object 0x1b0 B), init `0x823a5270`, load `0x823a53b8`, destroy `0x823a5418`, collider registration `0x823a5450`, update `0x823a55b0`, draw `0x823a57d8`, message `0x823a5ce0`, finish-notify `0x823a5d10`, collider shape `0x823a5db0`. CONFIRMED unless tagged.

## set.dat (init `0x823a5270(x, y, params)`)
- Chapter 1: one object, `switch` 110 at (2288,1759) (p1 0 = reusable, w 32, h 40) -> `+shutterV` 111 at (2512,1848), params `[1, -96, 1.0, 0]`.
- p0 = type (>= 4 becomes 0) -> +0xec; p1 = signed int dy -> open y +0x100 = y + p1; closed y +0xfc = y; p2 = float seconds +0x108 (<= 0 -> 0.05); height +0x104 from table `0x821d5a54`; p3 (types 3 only) caps the height.
- Table rows `{u0, v0, w, h}` (bytes): type 0 `0,0,16,192`, type 1 `16,0,16,112`, type 2 `32,0,16,96`, type 3 `48,0,16,192`: a 16-wide strip of `shutter0.dds` (64 x 192). Type 3 has no collider (collider code skipped, `0xec == 3`) and a different draw path (decoration). **Used in chapter 2 (00_01):** set.dat objects 22 and 26 are type 3 with p3 = 288 under the two switches 19 / 23 (found 2026-10-31 from V's screenshot; type 3 draw not built, see roadmap M4/01 bugs).

## Behaviour
- Direction byte +0xf8 starts 0 (shutter at its closed y = set.dat y, blocking). Message 0x20a(byte b) from the parent switch (`0x823a5ce0`): if b != +0xf8, request (+0x10c = 1). Other messages go to the base handler.
- Update (state +0xe4, timer +0xe8): 0 wait for the texture; 1 idle: on request -> broadcast 0x20b to the sender, clear request, state 2, **flip +0xf8**, timer 0, sound 0xef; 2: timer += dt, f = timer / p2, at f >= 1 call finish-notify, state 3, f = 1, sound 0xee; y = y_closed + (y_open - y_closed) x (f, or 1 - f when +0xf8 == 0), linear, then collider rebuilt; 3: finish-notify again (0x20c is sent twice), state 1.
- Chapter 1: first throw (switch current 0 -> 1, byte 1) lifts the shutter 96 px up over 1 s into y 1752; the next throw (byte 0) lowers it back to 1848 in 1 s.
- Finish-notify `0x823a5d10`: message 0x20c (sender object from `vt+0x70`, the parent switch).
- Collider (`0x823a5db0`, registered by `0x823a5450` as type 3 solid): corner pairs stored at 0x11c = (x, y+1), 0x124 = (x+15, y+h-33). Two more rectangles at 0x12c (top: x+4..x+12, y-8..y) and 0x144 (bottom: x+4..x+12, y+h-32..y+h-24) are registered every update with `0x823c4c40(0.5 s (`0x828f7e24`), shape, 0x30081, room 0, handle, 0, power 10)`: **neutral hurt boxes, 10 % of a player's max HP (percent), 0.5 s re-hit** at the grating's two ends (corrected 2026-11-13 from the same call in shutterH `0x823bc508` and the hammer spike quad; the earlier "effect anchors" reading was wrong). Re-read 2026-12-05 from `0x823a5db0` (constants `0x821c4528` 15, `0x821df930` 33, `0x821c070c` 4, `0x828f7e18` 12, `0x821bf808` 32, `0x828f7e1c` -8, `0x828f7e20` -24, re-hit `0x828f7e24` 0.5): top (x + 4, y - 8) .. (x + 12, y), bottom (x + 4, y + h - 32) .. (x + 12, y + h - 24), as built. 0x30081 has 0x20000 without bit 31 = strong hit (as rotateNeedle), built as `knock_strong`.
- Draw: quad of the table strip, top at y - 16 (types 0..2, layer FRONT) or from y down (type 3, layer BG): "Checklist audit" below (read 2026-11-14).

## Player view (INFERRED; V to confirm)
A metal grating 16 px wide blocks the passage; using the switch slides it up 96 px in one second, using it again drops it back.

## Built
`godot/gimmicks/gimmick_shutter.gd`, test `godot/tests/gimmicks/shutter_test.gd`, render `godot/tests/tools/shutter_v_render.gd`. Built 2026-11-14 (fix list): FRONT draw from y - 16, type 3 in BG (strip read upward, `_draw`), end hurt boxes (bones), SE 0xef / 0xee at each move. The 0x20b / 0x20c replies are signals only. Read while building (decompile `0x823a5450`, `0x823a5270`): the **top** end box is registered for types 0 and 1 only, the **bottom** box for types 0..2 (none for type 3); the type-3 height is min(p3, 192) (p3 = 0 -> 192), so the 00_01 pair (p3 288) is 192 tall.

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e74d0`, slot by slot) against `godot/gimmicks/gimmick_shutter.gd`:
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x823a51a0` | node free | FAITHFUL |
| +0x08 | Load `0x823a53b8` (texture `shutter0.dds`) | `build` | FAITHFUL |
| +0x0c | destroy `0x823a5418` | node free | FAITHFUL |
| +0x10 | collider registration `0x823a5450` (solid box + the two end hurt boxes every update) | `rect` (solid), `EndBox` in `so.bones` | FAITHFUL (fix 2 built; boxes re-read 2026-12-05) |
| +0x1c | Update `0x823a55b0` (states 0..3, SE 0xef / 0xee, 0x20b / 0x20c) | `step`, signals | FAITHFUL (fix 3 built) except the SE point (fix 5) |
| +0x24 | Draw `0x823a57d8` (below) | `Sprite2D` / `_draw` | FAITHFUL (fix 1 built) |

**SE point** (re-read 2026-12-05, CONFIRMED): both sounds are played at `shape->vt+0xc` of the solid box `+0x114` (vtable `0x821e10c0`, slot `0x823c66d8` = (min + max) x 0.5), i.e. the **centre of the collider** (x + 7.5, y + 1 + (h - 34) / 2) with the y of the last collider rebuild (0xef: the resting y before the move; 0xee: the previous frame's y, the final y is written right after).
| +0x40 | message `0x823a5ce0` (0x20a byte != direction -> request) | `message` | FAITHFUL |
| +0x48 | Init `0x823a5270` | `add_to` | FAITHFUL |
| +0x74 | stub (no online slot; the parent lever's press is relayed) | - | FAITHFUL |

**Draw (`0x823a57d8`, read 2026-11-14)**: one quad of `shutter0.dds`, texture u = the type's strip (u0 .. u0 + w over the texture width, half-texel inset), colour white, depth `[0x82923428]`, blend word `0x82931b4c` `|= 0x1c0`. **Layer 5 (FRONT) for types 0..2, layer 2 (BG) for type 3.**
- Types 0..2: the quad runs from **16 px above the position to h - 16 below it** (render y up: 16 .. 16 - h, `0x821bdd38` = 16), v = v0 .. v0 + h of the strip. So the picture's top is at y - 16, not at y.
- Type 3: the quad runs from the position down by the capped height `+0x104` (p3, e.g. 288), v from 0 to -height / 192: the strip repeats (wrapping) and is read upward from its top row as it goes down.
- The quad x extent (read 2026-11-16 from the listing `0x823a5a48..0x823a5c88`): the four vertices are (0 or w, y0 or y1) with **w = byte 2 of the table row (16)**; the object translation matrix adds the position, so the quad spans **x .. x + 16** (CONFIRMED; the collider is x .. x + 15). Vertex y: types 0..2 16 .. 16 - h (render y up), type 3 0 .. -p3 cap.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_shutter.gd`) - applied 2026-11-14; quad x extent x .. x + 16 and depth comments checked 2026-11-16 (code already drew 16 wide) (fix 2: top box for types 0 / 1 only, from `0x823a5450`)
1. Draw: types 0..2 in FRONT (layer 5) with the picture top at y - 16; type 3 in BG (layer 2) from y down by the capped height, strip u 48..64 wrapping vertically with v going negative (rows read upward from row 0).
2. The two end hurt boxes (top x + 4 .. x + 12, y - 8 .. y; bottom x + 4 .. x + 12, y + h - 32 .. y + h - 24), players only, 10 % of max HP, 0.5 s re-hit, registered every update (as shutterH; header comment "effect anchors" is wrong).
3. SE 0xef at the start of each move, 0xee at the end.
4. Tests: hurt boxes, SE, draw offset; render (`tests/tools/shutter_v_render.gd`): each type closed / open, the 00_01 type-3 pair.

**Godot fix 5 (BUILT 2026-12-05, godot 922f146, shutter_test; Opus INFERRED reads 2026-12-05; Sonnet; `godot/godot/gimmicks/gimmick_shutter.gd` `step`)**:
5. SE 0xef / 0xee are played at `Vector2(sx, y)` (top-left corner). Exe: at the collider centre `rect().get_center()` (taken before this frame's y update, so 0xee uses the last frame's box). Low (pan / distance only). Test: on a request the SE call gets x = sx + 7.5, y = y + 1 + (h - 34) / 2.

### Runtime depth (Opus, 2026-11-16)
`[0x82923428]` = **20393.217** (static-init chain `0x827f57a8`; larger = nearer): in front of the characters in its layer (FRONT / BG per the type, as built). Also the guillotine's slot (20393.216).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (type, dy, time, type-3 cap: built)
- [x] 3. State machine (states 0..3, linear slide, 0x20b / 0x20c to the lever: built)
- [x] 4. Collision (solid box; the end hurt boxes: top for types 0 / 1, bottom for types 0..2, 10 %, 0.5 s)
- [x] 5. Interaction (0x20a from the parent lever: built)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (FRONT from y - 16, type 3 BG strip read upward; depth 20393.216 from batch 1, quad x extent x .. x + 16 CONFIRMED 2026-11-16)
- [x] 9. Sounds (SE at the collider centre, fix 5 built 2026-12-05) (0xef at the start, 0xee at the end of each move)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`shutter_test`, `shutter_v_render.gd`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - "Player view (INFERRED; V to confirm)": a 16 px metal grating blocks the passage, the switch slides it up 96 px in one second, again drops it back; shipped as described (values from the exe, only the wording is player-view).
    - SE point (fix 5, CONFIRMED 2026-12-05): SE 0xef / 0xee played at the collider centre (x + 7.5, y + 1 + (h - 34) / 2); shipped as read.
    - No `INFERRED` / `GAP` item.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: **agrees, no mismatch.** PS3 twin `Gimic::ShutterV` (9 own rows incl. 2 dtors): Initialize (3) = Xenon +0x08 Load (shutter0.dds; `releaseTexture()` = +0x0c destroy `0x823a5418`); Terminate (4); PreUpdate (5) = +0x10 collider registration `0x823a5450` (PS3 `updateHitRect()` = solid box + two end hurt boxes; Godot `rect` / `EndBox` in `so.bones`); PostUpdate (8) = +0x1c Update states 0..3 (SE 0xef / 0xee, 0x20b / 0x20c; Godot `step`); Draw (10) = +0x24 (Godot `Sprite2D` / `_draw`); ReceiveMessage (17) = +0x40 (0x20a byte != direction -> request); SetParameter (19) = +0x48 Init. Xenon +0x74 stub = no NetReceiveMessage row: agrees. `lockSwitchObject()` / `unlockSwitchObject()` = parent lever lock (0x20b / 0x20c). No UpdateSerial row (unlike ShutterH): ShutterV does not carry riders, matches the Godot solid `rect`. Child classes: none.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: more from the demo: names only: `lockSwitchObject`, `unlockSwitchObject`, `updateHitRect`, `releaseTexture`; no values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: the "Player view" wording is V-confirmation (gameplay description, not a value); nothing else INFERRED.

Read against the original side by side 2026-12-27 (M8/06): region slot `0x823a5450`, update `0x823a55b0` in raw code: same as ours (sounds 0xef / 0xee at the box centre).

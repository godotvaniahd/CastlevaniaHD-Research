# switch (RT lever)

Class `switch`, init `0x823a7b80`, vtable `0x821e7658` (exe 0.0.2.4; vtable = init ref `0x821e76a0` - 0x48). Slots: +0x10 `0x823a7d70` (use-box check), +0x1c update `0x823a7e18`, +0x24 draw `0x823a8048`, +0x40 message `0x823a8158`; send to children `0x823a82d0`. Graphics `data/gimmick/switch` (frames `sw00_stage`, `sw00_off`, `sw00_or`, `sw00_on`, `sw01_*`). Godot: `godot/gimmicks/gimmick_lever.gd`. CONFIRMED unless tagged.

## set.dat params
| p | field | meaning |
|---|---|---|
| p0 | +0xe8 | bool: sprite set (draw frame 1 `sw00_off` when set, else 7 `sw01_off`) |
| p1 | +0xe9 | bool: one-shot (after the first throw the use flag `+0x0c` bit 0 is cleared) |
| p2 | +0xea, +0xfc | bool: start position (current = requested) |
| p3, p4 | +0x100.. | both != 0: use box x +-p3, y - p4 .. y (+0xfd = 1); chapter 1: 48, 64 |
Position: x = set.dat x (+0xec), y = snapFloor(x, y, 0x40) (+0xf0).

## Update (state +0xe4)
- 0 setup -> 1; 1 waits for the stage start (vt+0x50, the gimmick base "stage not started" flag: gearobj.md "Stage start flag", 2026-12-05) -> 2 and sets the use flag.
- 2 idle: requested (+0xfc) != current (+0xea) -> (one-shot: clear use flag) sound **0xe6** (`SE_GM_SWITCH_KIRIKAE`), timer 0, state 3.
- 3 throw: t += dt; at t*5 >= 1 (**0.2 s**) current = !current, send **0x20a (byte = current)** to every child, state 4. Lever angle +0xf8 = progress (reversed when it was on) x -pi/2 (`0x829236a8`, static init; draw rotation).
- 4: **0.1 s** (t*10 >= 1) -> state 2.
- Message 0x209: requested = !current; 0x20a: requested = byte != 0; only one request per frame (+0x110 sender, cleared at the end of each update).
- vt+0x10: in state 2 with a use box and a player inside (`0x82372980`), posts message 0x106 with its handle (CONFIRMED 2026-11-10: the player handler `0x82460b38` -> `0x824617a8` builds the RT prompt object with text id 0xc0021 = text cat 12 idx 33 "Move lever" (0xc0023 = idx 35 "Open book" for 0x108 matches the table); the player's RT then sends 0x209). Built: `gimmick_lever.gd` `_update_prompt`, `lever_prompt_test`.
- `0x82372980` (2026-12-04): takes the local player (`0x8245cce8`), his **body centre** (`0x82448730` = position + the middle of the body rect +0x980..+0x98c) and tests that point in the box with `0x825ffa78`, **all four edges inclusive**. So stage 00_00 lever 53 (box y 160..224) sees a player standing with the feet at y 225 (centre about 205); the earlier "feet - 1" test in Godot was wrong (fixed). Its 8 callers (lever, chest, fountain, elevator, warp mirror `0x823ae168`, ceiling `0x8239d138`, iron maiden `0x823942a8`, searchSwitch `0x823a4bd8`) all use this test in Godot (`LeverSwitch.centre_in` for the last four).

## Chapter 1 (stage00_00)
- 50 (1120,1312) p0 1, p1 1 (one-shot) -> sluice; 53 (2448,224) -> elevator; 55 (1488,1152) -> drawBridge; all boxes 48 x 64.

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4); the notes above were checked and stay valid except the draw (corrected here). Godot: `LeverSwitch` (`godot/gimmicks/gimmick_lever.gd`), tests `tests/gimmicks/lever_prompt_test.gd`, `lever_draw_test.gd` (draw frames / rotation / depth / SE 0xe6) (+ the children's tests: sluice, elevator, drawBridge, shutterH, hammer); render `tests/tools/lever_render.gd`. Fix list 1-3 applied 2026-11-14 (Sonnet): base frame 0, lever frame 1 / 7 rotated about the object origin by progress x -pi/2 (Godot rotation +pi/2 on; sign INFERRED), z = layer 3 depth 5000 band, SE 0xe6.

| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x823a7b28` | free | node free | FAITHFUL |
| +0x08 | Load `0x82392660` (shared with footSwitch) | `data/gimmick/switch/p_hd_sw00.opd` loaded **twice** (base and lever instances) | `build` | FAITHFUL |
| +0x10 | use-box check `0x823a7d70` | 0x106 prompt request (above) | `_update_prompt` | FAITHFUL |
| +0x1c | Update `0x823a7e18` | states 0..4 (above); state 0: base depth `[0x82923664]` = **5000** (65.536 x 0 + 5000, static init `0x827f6b30`), lever depth 5000 + 65.536 x 0.5 = **5032.768**, default sprite layer (3); lever angle `+0xf8` = **progress x -pi/2** (`[0x829236a8]` = -pi/2, static init `0x827f6da0`; reversed when it was on); at setup the angle is -pi/2 when on, 0 when off | `_physics_process` | FAITHFUL (angle, SE; sign INFERRED) |
| +0x24 | Draw `0x823a8048` | **base = still frame 0 for both sets**; lever = still frame 1 (p0 != 0) or 7, **rotated by the angle** (OPD `+0x38`); both at (x, y), no flip | frame 0 + rotated frame 1 / 7 | FAITHFUL (rotation sign INFERRED) |
| +0x40 | message handler `0x823a8158` | 0x209 -> requested = !current, 0x20a -> requested = byte; **both relayed online** (`0x82377978`); one request per frame (`+0x110`) | `message` | FAITHFUL |
| +0x48 | Init `0x823a7b80` | params (above) | `add_to` | FAITHFUL |
| +0x64 / +0x68 | base lock `0x82372830` / unlock `0x823728a8` | 0x20b / 0x20c lock count (hammer.md "Lever lock") | `lock` / `unlock` | FAITHFUL |
| +0x74 | online receive `0x823a8250` (listing) | kind 1 and 3: requested = !current; kind 2: requested = word `+0x10` != 0; ignored when a request is already pending this frame | world events ("press") | FAITHFUL (host relay) |

Not breakable; no collision (the use box is only the prompt range); no effects. SE **0xe6** `SE_GM_SWITCH_KIRIKAE` at the start of each throw (state 2 -> 3). Nothing saved; online the press / messages are relayed.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_lever.gd`): APPLIED 2026-11-14
1. Draw: base = frame 0 for both sets (not 6); lever = one still frame (1, or 7 for p0 = 0) rotated by progress x -pi/2 (0 off, -pi/2 on; the renderer is y up, so on screen this is a quarter turn clockwise: INFERRED sign), pivot = the sprite origin; base depth 5000, lever 5032.768 in layer 3 (behind enemies and players).
2. SE 0xe6 at the lever when a throw starts.
3. Render (`tests/tools/lever_render.gd`): off, half, on for both sets.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete)
- [x] 2. Spawn and data (p0..p4, snap: built)
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: state 1 waits for the hook: no prompt or throw before the stage start; a request made before it throws right after) (0.2 s throw, 0.1 s rest, one-shot, 0x20a to children, lock 0x20b / 0x20c: built)
- [x] 4. Collision (none; the use box is the prompt range)
- [x] 5. Interaction (use box, RT prompt "Move lever", 0x209 / 0x20a, one request per frame: built)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (base frame 0, lever frame 1 / 7 rotated about the origin, depth 5000 / 5032.768 in layer 3; looked at in lever_render; rotation direction INFERRED)
- [x] 9. Sounds (SE 0xe6 at each throw start)
- [x] 10. Save / persistence (nothing saved; press relayed online: built as world events)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`lever_prompt_test`, `lever_draw_test`, `lever_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Lever rotation sign: INFERRED. Shipped: angle = progress x -pi/2 (0 off, -pi/2 on), applied in the y-up renderer, so a quarter turn clockwise on screen; pivot = sprite origin; lever frame 1 (p0 != 0) or 7, base frame 0 (read and CONFIRMED).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 `Gimic::Switch` overrides: ~dtor pair, Initialize (3), Terminate (4), PreUpdate (5 = Xenon +0x10 use-box check, message 0x106), PostUpdate (8 = Xenon update +0x1c, states 0..4), Draw (10 = +0x24, base + rotated lever), ReceiveMessage (17 = +0x40), SetParameter (19 = init, p0 set), NetReceiveMessage (30). Extra methods `setActionObject(uint,int)` / `getActionObject` / `clearActionObject` / `notifySwitchValue()` = the child link and the "send to children" routine `0x823a82..`; `initOpdSetting` = the OPD / depth setup in state 0. Godot `LeverSwitch` (`gimmick_lever.gd`: `_update_prompt`, `_physics_process` states, draw) covers each; the children (sluice, elevator, drawBridge, shutterH, hammer) are their own docs.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - none beyond names: the demo gives no rotation convention. The lever angle is a float passed to the sprite draw; the sign depends on the engine's screen convention, which only the Xenon draw routine (`0x823a8048` -> OPD +0x38) and a render comparison can settle.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - open item: the lever rotation sign stays INFERRED. The PS3 Draw() body is PowerPC code using the same engine call (names only), so it adds no value; settling it needs V's Xenia look or a Xenon sprite-rotation read (CAMERA / sprite renderer doc), not the demo.

Read against the original side by side 2026-12-27 (M8/06): update `0x823a7e18` in raw code: same as ours (throw 0.2 s, settle 0.1 s, sound 0xe6).

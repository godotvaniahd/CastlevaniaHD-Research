# footSwitch (level object)

Gimmick class `footSwitch` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x82392490`, name fn `0x82392480`. **Checklist RE run (Opus, 2026-11-14)**: every routine read (below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_00 (2), 00_01 (3), 00_03 (1), 00_04 (26), 00_07 (6), 00_08 (1), 00_09 (3), 00_10 (3), 00_11 (3).
- Hard sets: 00_00 (2), 00_01 (3), 00_03 (1), 00_04 (26), 00_07 (6), 00_08 (1), 00_09 (3), 00_10 (3), 00_11 (3).
- Survival sets: -.
- Totals: 48 normal / 48 Hard / 0 Survival.

## Godot
Built: `FootSwitch` (`godot/gimmicks/gimmick_switch.gd`), spawned by `StageObjects._add_foot_switch`. Fix list 1, 2, 4, 5 applied 2026-11-14 (Sonnet): base frame 4 + plate frame 5 in layer 5 with the -4 / 0 ramps, contact = the player's collision box on the top line (x - 16 .. x + 16, y), `pressed` signal (0x209 mode, p0 = 0: none placed) besides `toggled` (0x20a, p0 != 0). Tests `tests/gimmicks/foot_switch_test.gd`, `boss_door_test.gd`; render `tests/tools/foot_switch_render.gd`. Fix 3 (shared snap helper) stays open.

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` (exe 0.0.2.4) unless tagged. The state machine and child messages were already in [STAGES.md](../STAGES.md) "Boss door and footSwitch" (checked; kept there); new here: graphics, the solid box, layer and the audit.

### Routines (vtable `0x821e63f8`, create `0x82392490`, gimmick base `0x823722d8`)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x82392540` | free | node free | FAITHFUL |
| +0x08 | Load `0x82392660` | loads `data/gimmick/switch/p_hd_sw00.opd` **twice** (base and plate instances) | `build` | FAITHFUL |
| +0x0c | Unload `0x82392698` | base | - | n/a |
| +0x10 | region slot `0x823926a0` | once: a **room object of kind 3 (solid), box (x - 16, y) .. (x + 16, y + 16)** in the room at (x, y); then flag `+0xc` bit 0 off | body-box test in `is_contact` | FAITHFUL as far as the senders are known (0x204 senders open) |
| +0x1c | Update `0x82392850` | states 0..4 (below) | `FootSwitch.step` | FAITHFUL |
| +0x24 | Draw `0x82392b08` | base = still frame 4 at (x, y); plate = still frame 5 at (x, y + offset `+0x100`) | base + plate sprites | FAITHFUL |
| +0x40 | message handler `0x82392bf8` | 0x204 (contact) -> the sender into the contact queue `+0x104` (count `+0x120`); else base | `is_contact` | FAITHFUL (0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL) |
| +0x48 | Init `0x823925f0` | x `+0xf0`, y `+0xf4` = snapFloor(x, y, 64), p0 != 0 -> `+0xe8` = 1 (message mode), p1 != 0 -> `+0xec` latch | `_add_foot_switch` | FAITHFUL (shared snap helper, fix 3 built 2026-11-16) |
| +0x74 | stub | no online slot | - | FAITHFUL |
Helper: child messages `0x82392c40` (p0 = 1: **0x20a {byte `+0xfd`}** to every child on each change; p0 = 0: **0x209** to every child on the press only).
**Lock (read 2026-12-24, CONFIRMED, GIM-2):** a shutterV child answers with 0x20b when it starts to move and 0x20c when it is done; the base handler `0x82372518` turns these into Lock / Unlock (vt+0x64 / +0x68), and the Update skips states 1 and 3 while locked (vt+0x58): stepping on or off during the move is only noticed afterwards. Built 2026-12-24 (`FootSwitch.lock`), together with **GIM-1**: every child with a message handler is wired (`StageObjects._link_children`); before that the 00_04 gate (switch 67 -> shutterV 68 at (2800, 2040), the only shutter on a foot switch) never opened. Shutters on levers lock their lever too. Test `foot_gate_test`.

### State machine (Update `0x82392850`)
- **0**: both OPD instances: **layer 5 (FRONT)**, depth `[0x829224e8]` (base) and + 65.536 (plate, `0x828f78a8`) -> 1.
- **1 (up)**: skipped while vt+0x58 (base lock flag); a contact this frame and not yet latched `+0xfc` -> `+0xfc` = 1, timer 0, **SE 0xe8** at (x, y) -> 2; no contact -> `+0xfc` = 0. Plate offset **-4** (`0x821bde38`).
- **2 (going down)**: t += dt; at t x 10 >= 1: byte `+0xfd` = 1, children told, -> 3; plate offset = (1 - 10 t) x -4 (sinks from -4 to 0 over 0.1 s).
- **3 (down)**: plate offset 0; unless locked: not latching (p1 = 0) and no contact -> timer 0, **SE 0xe8** -> 4.
- **4 (going up)**: t += dt; offset = 10 t x -4; at 0.1 s: byte 0, children told -> 1.
- Every update ends by clearing the contact queue (`0x8238afb8`): contact = a 0x204 received this frame.

### Collision / interaction
- The solid 32 x 16 box sits on the snapped floor line (y .. y + 16, inside the floor tile). Bodies resting on it send it 0x204 (the room collision's contact message; senders read 2026-11-15, STAGES.md "Room-object contact 0x204": standing players, one per frame). Godot tests players' feet within 2 px of y and |dx| <= 16 (same width).
- Not breakable (no hit region, no hit reaction).

### Sounds / effects / persistence
SE 0xe8 `SE_GM_SWITCH_PUSH` on the press and on the release (state 1 -> 2, 3 -> 4). No effects. Nothing saved; no online slot (each console runs its own copy from the contacts it sees).

### Open (roadmap M4/09)
- Whether remote player copies press it online (M5; the local 0x204 sender is read: STAGES.md).
- The snap: exe snapFloor `0x82377178(x, y, 64)` (CONFIRMED in the Init listing, re-checked 2026-12-06) from a point inside a floor returns the floor's top surface (the tile probe returns a negative offset and climbs up to 2 rows); built 2026-11-16 as the shared `StageObjects.snap_floor` (fix 3), 00_07 #113 lands on the same row. Nothing left.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_switch.gd`): 1, 2, 4, 5 APPLIED 2026-11-14; 3 built 2026-11-16 (the shared snap helper)
1. Graphics: `p_hd_sw00` frame 4 (base) at (x, y) and frame 5 (plate) at (x, y + offset), offset -4 up / 0 down with the 0.1 s linear ramps of states 2 / 4; layer 5 (FRONT), plate one depth step in front of the base. Bake the OPD if missing.
2. Contact: a body resting on the box (x - 16 .. x + 16, top y) counts (players only: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL; the solid box adds nothing to the grid, the floor tile is already there).
3. Snap: switch to the shared snap helper once it follows the exe (then drop the 00_07 special case).
4. p0 = 0: send 0x209 on the press only (no placed switch uses it today: check the data in the test).
5. Render (`tests/tools/foot_switch_render.gd`): up, half way, down.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete; NOT BUILT / INFERRED rows = fix list)
- [x] 2. Spawn and data (snap = shared helper, re-checked 2026-12-06) (read 2026-11-14; fix 3 built 2026-11-16: the shared snap helper replaces `snap_floor_top`, 00_07 #113 lands on the same row)
- [x] 3. State machine (states / timings / 0x20a / press-only 0x209 signal built and tested)
- [x] 4. Collision (fix 2 built 2026-11-16) (read: solid 32 x 16 box; Godot tests a footprint, fix 2)
- [x] 5. Interaction (fix list built 2026-11-16) (0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (frames 4 / 5, plate ramps, layer 5 FRONT; looked at in foot_switch_render)
- [x] 9. Sounds (0xe8 on press and release: built)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap M4/09)
- [x] 12. Render + test (`foot_switch_test`, `boss_door_test`, `foot_switch_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Contact test: shipped `FootSwitch.is_contact` tests players' feet within 2 px of y and |dx| <= 16 (the exe uses a 0x204 room-object contact message from the solid box); ~99% gap, not INFERRED but not 1:1.
    - Remote players pressing it online (M5; the local 0x204 sender is read, STAGES.md): shipped counts only the players in `StageObjects`; open.
    - p0 = 0 mode (0x209 on the press only, `pressed` signal): built and tested, but no placed switch uses it, so never seen in play.
    - No `INFERRED` / INFERRED values left in the RE sections. Doc fix (stale): the 'Godot fix list' heading still says '3 open (the shared snap helper)'; fix 3 was built 2026-11-16 (checklist step 2).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 twin (EBOOT): **`Gimic::FootSwitch`** (`_ZTVN5Gimic10FootSwitchE`, 31 slots, base `Gimic::Base`). 9 own slots incl. 2 dtors: Initialize 3 (`0x003280a4`), Terminate 4 (`0x00327bb0`), PreUpdate 5 (`0x0038824c`), PostUpdate 8 (`0x00360c14`), Draw 10 (`0x003324ac`), ReceiveMessage 17 (`0x003a787c`), SetParameter 19 (`0x0035d200`); **no `NetReceiveMessage` override (slot 30 = `Gimic::Base`)** = the doc's 'no online slot' (+0x74 stub). Xenon slot N = PS3 slot N + 1 for N >= 1 (docs/re/ps3_demo_symbols.md step 3): Load `0x82392660` = Initialize, Unload `0x82392698` = Terminate, region slot `0x823926a0` (kind-3 box) = PreUpdate, Update `0x82392850` (states 0..4) = PostUpdate, Draw `0x82392b08` = Draw, message `0x82392bf8` (0x204 queue) = ReceiveMessage, Init `0x823925f0` = SetParameter.
    - Named helpers match: `clearFootQue()` = contact-queue clear `0x8238afb8`, `isFootPlayer()` = the contact test, `notifySwitchValue(bool)` = child messages `0x82392c40` (0x20a {byte} / 0x209), `initOpdSetting()` = the OPD setup (layer 5, depths). INFERRED names; the shipped states / timings / SE 0xe8 came from Xenon. No child / effect classes.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - Names only: `isFootPlayer()` suggests the contact test is a player-only check on the queued senders (consistent with 'players only, weight 1', STAGES.md). A Ghidra read of `FootSwitch::isFootPlayer` / `PreUpdate` would name the queue fields; nothing numeric left unread.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - Left open (demo cannot settle): remote players pressing it online (M5): PS3 `FootSwitch` has no net override either, so it depends on whether the remote player copy sends 0x204 (player-side, M5/34). The 2 px / 16 px contact approximation is a Godot collider choice (exe contact comes from the room-object solid box), not an unread exe value.

Read against the original side by side 2026-12-27 (M8/06): region slot `0x823926a0`, update `0x82392850` (four states, lock), draw `0x82392b08` in raw code: same as ours.

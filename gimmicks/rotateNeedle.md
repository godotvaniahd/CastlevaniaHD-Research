# rotateNeedle (rotating spike arms)

Class index 33, create `0x823a3948`, vtable `0x821e7320` (exe 0.0.2.4). Init `0x823a3af0`, load `0x823a3c88` (`data/gimmick/rotatd/...opd`, path `0x821e72e8`), unload `0x823a3c98`, hit registration `0x823a3cd0`, update `0x823a3db8`, arm geometry `0x823a4050`, draw `0x823a3ed8`. CONFIRMED unless tagged.

## set.dat params
- p0 = start angle in degrees (x pi/180, +0xf4).
- p1 = period in seconds (float); angular speed = 2 pi / p1 (+0xf8); 0 = no rotation.
- p2.. (up to 4 values) = one entry per arm slot: the OPD frame drawn for that slot; **value 3 = slot without a hitbox** (drawn, no damage polygon). Slots are spaced evenly: 2 pi / number of slots.
- Chapter 1: (1904,1688) p0 0, p1 8.0, arms [0,1,2,3] (3 dangerous arms + one slot 3); (2400,1688) p0 0, p1 8.0, arms [1,0] (2 arms opposite each other).

## Behaviour
- Angle += rate x dt (wrapped 2 pi) every frame once active. On screen the arms turn **counter-clockwise** (V-OBSERVED 2026-10-24): the exe's growing angle is y-up maths, so Godot draws and hits at -angle (`screen_angle`).
- For every arm with value != 3, a 4-point polygon (arm shape rotated by the arm angle, `0x823a4050`; corners (16, -4), (16, 4), (60, 4), (60, -4) from `0x821f89f0` / `0x821f8d50` / `0x821f8ae0` / `0x821f89a0`, CONFIRMED 2026-10-24: only the rod 16..60 px from the hub, 8 px thick, hurts; not the hub or the spike tips) is rebuilt each frame and registered as an **attack** (`0x823c4c40`, flags 0x30081, power value 10, float 0.5 = the victim's re-hit time for this attacker, COMBAT.md "Enemy +0x208": the player's re-hit list refuses the arm for 0.5 s, counted only while not invincible; built 2026-11-30 as `player_rehit` after a Discord report of a player hit ~30 times and killed at once on 00_00; `rotate_needle_test`) in its room. So touching an arm hurts the player; the hub has no collider. 0x30081 carries 0x20000 without bit 31 = strong in the resolver `0x8244c6f8`: the hit throws the player back also on the ground (5/6, hop 0x1c; CONFIRMED 2026-12-02, matches the RPCS3 footage of the Discord report; built in `PlayerDamage.resolve_hit_type`).
- Draw: each arm frame at the hub, rotation = arm angle, layer 5 (FRONT), depth + 1.31 per arm ("Checklist audit").
- No sound, no messages, no solid collision.

## Co-op
- No sync: vt+0x74 is a stub and update `0x823a3db8` state 2 adds rate x the local frame dt to the angle `+0xf4` (wrapped with floor(a / 2 pi)), starting when the OPD is loaded and vt+0x50 clears. Each console turns its own copy from its own stage start; they agree only as far as the stage timers agree (CONFIRMED 2026-12-05; Godot does the same).
- V: confirm contact damage (code value 10) and knockback.

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e7320`, slot by slot) against `godot/gimmicks/gimmick_rotate_needle.gd`:
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x823a39f8` | node free | FAITHFUL |
| +0x08 | load `0x823a3c88` | `build` | FAITHFUL |
| +0x0c | unload `0x823a3c98` | node free | FAITHFUL |
| +0x10 | hit registration `0x823a3cd0` (arm polygons, 0x30081, 10 %, 0.5 s) | `hits_rect` / `stage.bones` | FAITHFUL |
| +0x1c | update `0x823a3db8`: state 0 load, OPD **layer 5 (FRONT)**, geometry, region slot on; 1 wait; 2 angle += rate x dt (rate 0: frozen) + geometry | `_physics_process` | FAITHFUL (layer 5 = OPD `+0x78` in state 0, re-read 2026-12-05; fix 1 built) |
| +0x24 | draw `0x823a3ed8`: per slot i the slot's frame at the hub, rotation start + i x 2 pi / n (wrapped), depth `+0x10c` + i x 65.536 x 0.02 (`0x828f7d38` x `0x821c2cb4`) | sprites | FAITHFUL (fix 1 built; base depth below) |

**Base depth `+0x10c`** (Init `0x823a3af0`, CONFIRMED 2026-12-05): `[0x82923244]` + (object id `+4` mod 10) x 65.536 x 0.1 (`0x821037d8`). `[0x82923244]` = **20065.536** (static-init store `0x827f4718` = 65.536 + `[0x829231dc]` 20000; whole chain emulated again from `0x827d0000..0x827f8000`, it reproduces every depth value quoted in the other gimmick docs). So an arm draws at 20065.536 + 6.5536 x (id mod 10) + 1.31072 x slot in layer 5: in FRONT, just in front of a FRONT attackBreakWall (20000). Godot keeps the arms in `DrawOrder.FRONT` with the slots in tree order; the per-object id step only orders two needles against each other (they never overlap in the data). No fix.
| +0x48 | init `0x823a3af0` | `add_to` | FAITHFUL |
| +0x74 | stub (no online slot) | - | FAITHFUL |
- Not breakable; no solid; no SE; no messages; no effects; nothing saved (deterministic from the stage start).

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_rotate_needle.gd`) - applied 2026-11-14 (every arm in FRONT, slot order = tree order; `rotate_needle_test`, `rotate_needle_render.gd`)
1. Draw the arms in FRONT (layer 5), slot i one small depth step (1.31) in front of slot i - 1.
2. Test the rotation step / rate 0 freeze and add a render (`tests/tools/rotate_needle_render.gd`): both chapter 1 placements at 0 / 45 / 90 deg.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (start angle, period, arm frames, slot 3: built)
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: state 1 waits for the hook: the arms turn from the stage start (they hurt from the load)) (load, wait, rotate: built; screen direction V-OBSERVED)
- [x] 4. Collision (no solid; arm rod polygons 0x30081: built)
- [x] 5. Interaction (passive hazard)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (layer 5 FRONT, slot i one 1.31 step in front of slot i - 1)
- [x] 9. Sounds (none)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`rotate_needle_test`: rotation step, rate 0 freeze, slot 3, rod only, draw order; `rotate_needle_render.gd`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Contact damage (code value 10) and knockback: read from the exe (`0x823a3cd0` hit registration, 0x30081, 10 %, 0.5 s) and shipped as such; the doc still has a "V: confirm" line, no in-play check yet.
    - On-screen turn direction: counter-clockwise, V-OBSERVED 2026-10-24 (Godot draws and hits at -angle); not read from a compiled value.
    - No `INFERRED` / `INFERRED` value otherwise (rod polygon, period, slot spacing, depth chain all CONFIRMED).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: **agrees, no mismatch.** PS3 twin `Gimic::RotateNeedle` (8 own rows incl. 2 dtors): Initialize (3) = Xenon +0x08 Load (`build`); Terminate (4) = +0x0c Unload; PreUpdate (5) = +0x10 hit registration `0x823a3cd0` (PS3 helper `updateHitRect()` = the arm polygons, 0x30081; Godot `hits_rect` / `stage.bones`); PostUpdate (8) = +0x1c Update states 0..2 (angle += rate x dt; Godot `_physics_process`); Draw (10) = +0x24 (per-slot frame at the hub; Godot sprites); SetParameter (19) = +0x48 Init (p0 start angle, p1 period, per-arm frames; PS3 `initSetting()`, vector of `NeedleInfo` = the arm slots, value 3 = no hitbox). Xenon +0x74 stub = no PS3 NetReceiveMessage row (slot 30 absent): agrees (no online slot). `isLoadComplete()` / `releaseResource()` = state 0 wait / unload. Child classes: none.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: more from the demo: names only: `NeedleInfo` (per-arm record), `initSetting`, `updateHitRect`, `isLoadComplete`, `releaseResource`; nothing that changes a value.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: the contact damage / knockback check and the CCW direction are V-play items, not demo-settleable (damage is a compiled value already read from the Xenon exe). Nothing else open.

Read against the original side by side 2026-12-27 (M8/06): hit slot `0x823a3cd0`, update `0x823a3db8`, draw `0x823a3ed8` in raw code: same as ours (turns from the stage start, layer 5, each arm 1.31 further in front, re-hit 0.5 s).

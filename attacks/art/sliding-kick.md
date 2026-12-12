# Sliding Kick (martial art 9)

Kind: art. Used by: [Richter](../../characters/richter.md).
Migrated 2026-11-01 from `docs/RICHTER.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Element `o0c` | Re-hit `o26` | `o08` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|---|---|
| 9 | Sliding Kick | 0 | 125 | 2 | 10 f | -200 | **jump during the first 0.5 s of a slide** (down + A, then A) | 0x28 |

| Art | Motion | Invulnerable (vt+0x218) | Ends | SE id |
|---|---|---|---|---|
| Sliding Kick 0x28 | anim 0x19 OPD 32 `DROPKICK` (106 t); posture 2; **vx 300 forward, ax -220, vy -210, gravity 550**; vx stops at 0; during it: RB Spin Kick (once), command arts, an X / Y / B request (-> fall + attack), **a hit while the jump button is still held from the start -> Somersault** (half speed; corrected 2026-11-10) | none (and no hurt at all while there is no room to stand) | landing -> idle 1 (crouch 8 without room to stand), dust event 0xc kind 5; anim end in the air -> fall 0xf | 2 `SE_PL_JUMP_KICK` |

| Art | Frames with box 1 |
|---|---|
| Sliding Kick `DROPKICK` | 137 (ticks 0-1) 11,-13 24x12; 139 (ticks 2-17) -1,-25 33x18; 140 (ticks 18-25) -4,-17 33x18; later frames none (64 at tick 82: -3,-8 21x8) |

## Facts (verbatim)
- **Sliding Kick** `0x833718d0`: controlled, not busy, art 9 owned, **jump pressed** (pressed bit 4) -> 0x28; tried by the slide 0xa update
  (`0x83372420`) while the time in state `obj+0x238 <= 0.5 s`.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllRichter decompile + `_scratch/mx/Richter.pe`. `[~]` = read from the exe, Godot still differs (see "Godot fix list").

**Finding 2026-11-10 (CONFIRMED, code): the Sliding Kick does not turn into a Somersault on a jump press.** Its Update calls vt+0x1d8 = the host **hit** flag (`obj+0x27c`, set by the hit callback `0x8244b258`, see spin-kick.md), gated by a "jump still held" byte: the Enter sets state `+0x18` = 1 (the jump that started it is held) and the first Update with the jump button released (held word bit 4 = 0) clears it for good. So: **the kick connects while the jump button is still held from the start -> Somersault at half speed without invulnerability**; or **a wall in front**: `obj+0x44` is the side contact kind on the facing side (`+0x48` the side behind; 1 = wall, 3 / 4 = slopes), read 2026-11-10 from the shared walk / air-control code (dllSoma walk branch near `0x83092210`: right held + facing 0 and left held + facing 1 both read `+0x44`, kind 1 -> no move, 3 / 4 -> x 0.7), and this test needs **neither the jump byte nor a hit**. CONFIRMED (consumer code); the host writer is the side-contact test `0x82455ad0` (traced 2026-11-16, step 3) (the room-to-stand test `obj+0x254` still gates it, as the hit case). With jump released first, the kick just carries on.

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| state vt `0x833633b0` +0 Enter | `0x83372a00` | anim 0x19; posture 2; v = (300 forward, -210), a = (-220 forward, 550); current action (0x28, art 9, -1, 0, 6); hit flag cleared (vt+0x1d4(0)); jump-held byte `+0x18` = 1; event 1 on; SE 2 | FAITHFUL except event 1 / the jump byte | `_enter` row "dropkick" |
| +4 Update | `0x83372b78` | with room to stand (`obj+0x254`): hurt dispatch; **without room to stand the pending hit is dropped** (`obj+0x2b4` = 0: no hurt under a low ceiling); vx crossing 0 -> vx = ax = 0; falling and touch-down -> `0x83372ea8` (room to stand: idle 1 (arg 0xd), else crouch 8) + event 1 off, then dust event 0xc `{5, 5, 0.04, 0.7, 1}` (kind 5) and landing SE `0x8337ce10(0)`; then (controlled only): no room -> only the jump byte upkeep; Spin Kick try -> posture 2; command art try -> posture 3; attack request -> posture 3, fall 0xf + air attack overlay 0x19; (`+0x18` and hit flag) or `obj+0x44` == 1 -> posture 3, Somersault 0x27; else jump released -> `+0x18` = 0 | FAITHFUL (built 2026-11-10) except the `obj+0x44` Somersault condition (read 2026-11-16, built 2026-11-10: fix 1b) | `_run` "dropkick" |
| +8 anim end | `0x83372e20` | room to stand, in the air, no request -> fall 0xf + event 1 off | FAITHFUL | `_run` |
| start | `0x833718d0` from the slide 0xa Update `0x83372420` while slide time <= 0.5 s | controlled, not busy, art 9 owned (`(0xc, 9)`), jump pressed (pressed bit 4) | FAITHFUL | trigger "slide_jump" |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 0 MP, art 9 owned, jump pressed in the first 0.5 s of a slide. Godot matches.
- [x] 3. Cast state: state 0x28, anim 0x19 OPD 32 `DROPKICK` (106 t); the body rect stays the low rect (vt+0x290 state test, built); motion above; ends on landing (idle, or crouch 8 without room to stand: fix 3), anim end in the air (fall), attack request (fall + air attack), Spin Kick / command arts, and the hit -> Somersault rule (fix 1). No air-jump flag on any exit. The second Somersault condition `obj+0x44 == 1` (a wall on the facing side) built 2026-11-16 (SK-1b, `BelmontArts._wall_ahead`, `richter_attack_fix_test`). **Writer traced 2026-11-16**: the host player update (`0x82447264`) writes DLL `+0x44` through DLL vt+0x1a0 (`0x83375440`) = `0x82455ad0(player, x, y, 1.0, side 0)` and `+0x48` through vt+0x1a4 with side 1 (behind): a column **1 px beyond the body rect's facing edge** (rect left `+0x980` / right `+0x988`, mirrored by the facing vt+0x288), from rect top `+0x984` to bottom `+0x98c` in 16 px steps (posture-dependent floor-probe start, vt+0x28c), tile word `0x823c31d8`: a cell with bit 0x01 and no slope bits returns **1 when it also has bit 0x02 (a wall)**, else 2; slope cells 3 / 4 (by bit 0x04); then the solid-collider query `0x823c37d0` (mask 0x203) returns 1 / 2 by collider type. So `+0x44 == 1` = a full wall cell or a solid collider touching the facing edge. Godot fix 1b: `player._blocked(int(p.position.x) + facing, int(p.position.y))` with the current (low) box, slopes excluded (CONFIRMED rule, replaces the INFERRED stand-in).
- [x] 4. Spawn: none (DLL state).
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: box 1 per frame (137 ticks 0-1 11,-13 24 x 12; 139 ticks 2-17 -1,-25 33 x 18; 140 ticks 18-25 -4,-17 33 x 18; frame 64 at tick 82 -3,-8 21 x 8), flags `| 4 | 0x100000` (art 9), element `o0c` 2 -> 0x40, `o08` -200 -> 0x20000, re-hit 10 f. Rule 9: same attack region as the lash (enemies, candles, walls, switches, breakable shots).
- [x] 7. Damage: `int(125 % x max hand ATK x (1 + 0.01 x Spiked Boots))`.
- [x] 8. Effects and draw: event 1 trail (Tackle fix 2); landing dust kind 5 = a pair of puffs (count 2, interval 0) spreading both ways with x offset +-2..6 px and vx 8..16 (EFFECTS.md) (fix 4). Built 2026-11-10 (M2/22 build session).
- [x] 9. Sounds: SE 2 `SE_PL_JUMP_KICK` at the Enter (built); landing SE by floor kind (fix 5). Built 2026-11-10 (M2/22 build session).
- [x] 10. Edge cases: **no room to stand (under a low ceiling) -> hits are ignored** (fix 2); hurt / death / petrify as Tackle otherwise; no invulnerability window. Built 2026-11-10 (M2/22 build session).
- [x] 11. Docs: FACTS.md lines; `obj+0x44` source in roadmap M2/22.
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `slidingkick, slidingkick_hit` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Sliding Kick (jump held + hit -> Somersault, jump released first -> none even with a hit, dust kind 5, landing SE 8, low ceiling: hit refused and crouch at the landing)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc; all values read from the exe (Xenon-CONFIRMED).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin `RichterAction_SlidingKick` = Richter's state 0x28 / DROPKICK. Plain slides are separate classes (`RichterAction_Sliding` / `JuliusAction_Sliding` / `MariaAction_Sliding`), not this art. Rows from the Richter DLL read from the exe; shipped as documented. Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only (class name and vtable slot layout in `vtables.tsv`); the PS3 symbol index carries no data tables, so no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    No INFERRED item to settle; FACTS.md unchanged.

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Somersault trigger**: replace `row.has("jump_to") and _jump_pressed()` with `jump_hold and hit_flag`: a `jump_hold` bool set true at `_enter` and cleared the first update the jump button is not held (`GameInput.held("jump")`; tests: a script key), `hit_flag` as Spin Kick fix 1. Keep the half speed / no invulnerability handover. **Then also** (fix 1b, Opus 2026-11-10): with room to stand, switch to the Somersault the same way when a wall touches the facing side (`obj+0x44 == 1`), whatever `jump_hold` / the hit flag say. Godot: `player._blocked(int(p.position.x) + sign, int(p.position.y))` with sign = facing and the current body box, counting full wall cells (bit 0x02) and solid colliders, not slopes (host `0x82455ad0`, traced 2026-11-16, step 3).
2. **Low ceiling**: while `not player.can_stand()` refuse hits (`invulnerable()` true for row "dropkick") and skip the Spin Kick / command / attack / Somersault tries (only the jump-held upkeep runs).
3. **Landing state**: touch-down without room to stand ends in the crouch (state 8, `player.crouching = true`) instead of idle.
4. **Landing dust**: `PlayerDust` kind 5 (2 puffs, interval 0 = one per frame, mirrored pair) at the feet.
5. **Landing SE**: SE 8 + floor kind (default `SE_PL_LAND_1`).
6. **Event-1 trail**: Tackle fix 2.

## Also from JONATHAN: Richter (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 9 | Sliding Kick | 0 | 125 | Richter | | |

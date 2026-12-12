# Spin Kick (martial art 2)

Kind: art. Used by: [Richter](../../characters/richter.md).
Migrated 2026-11-01 from `docs/RICHTER.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Element `o0c` | Re-hit `o26` | `o08` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|---|---|
| 2 | Spin Kick | 0 | 125 | 2 | 20 f | -250 | **RB** (start item, RB slot 12 = 2223) | 0x26 |

| Art | Motion | Invulnerable (vt+0x218) | Ends | SE id |
|---|---|---|---|---|
| Spin Kick 0x26 | anim 0xda OPD 15 `KICK` (24 t); posture 2 (airborne); **vx 200 forward, ax -350, vy -80, gravity 550**; **its box hitting something** (host hit flag vt+0x1d8, corrected 2026-11-10: not a jump press) switches to **vx -150 (back), ax +400, vy -80, gravity 600**; touch-down: vx x 1/3 when abs(vx) > 150, dust event 0xc {kind 0, 2 puffs, 0.03 s}; on the floor with no floor below -> fall | none | vx reaches 0 -> idle 1 (ground) / fall 0xf (air); anim end on the floor -> anim 2 (stand pose) and the brake goes on, anim end in the air -> end | 1 `SE_PL_JUMP2` |

| Art | Frames with box 1 |
|---|---|
| Spin Kick `KICK` | frames 56..58 (ticks 2..6): **-10,-40 48x23** |

## Facts (verbatim)
- **Spin Kick** `0x8337c8b0`: RB pressed (pressed word bit 8), controlled, not busy, no hit (`obj+0x2b4 == 0`), room to stand, MP >= `obj+0x2fc`
  -> state 0x26 and pay. Tried by the shared ground states (1..5, 7..9, landings 0x11..0x14), the back-dash 6, the stand / crouch lash and throw, and,
  with the once flag `obj+0x34a == 0`, by the jump / fall states 0xb..0x10 and the Somersault / Sliding Kick updates. The 0x26 Enter sets
  `obj+0x34a`: **one Spin Kick per air time**. No ownership check (the RB slot holds Spin Kick from the start). Jonathan's Guard does not exist
  for Richter (no guard states).
- **Spin Kick recoil on a hit (MEASURED, V's Xenia log 2026-10-28, `tools/ce/richter_log.py`, 4 kicks that hit a zombie):** 3-5 ticks after the start, when the kick box connects, Richter's horizontal speed flips from the forward ~190 px/s to ~140-150 px/s **backwards** and decays at ~375-400 px/s^2 (the same numbers as the jump-press branch: -150, +400), the hop arc continues unchanged. So a landed hit triggers the switch. (Superseded 2026-11-10: `vt+0x1d8` is the host hit flag, not JumpPressed; there is no jump-press switch at all, see the finding below.) Built as `back_on_hit` (belmont_arts.gd), not yet seen in play. **V-OBSERVED in Xenia (2026-10-28): the Spin Kick bounces him back off an enemy, a candle and a destructible wall, not off a normal wall** (= any damage dealt; Godot: `hit_done` + enemy hits). Open: do the other `o08` arts (Uppercut -400, Tackle -300, Sliding Kick -200) recoil too?

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllRichter decompile + `_scratch/mx/Richter.pe`, host hit callback / effects from `re/xe_decompiled.c`. `[~]` = read from the exe, Godot still differs (see "Godot fix list").

**Finding 2026-11-10 (CONFIRMED, code): the backward switch is NOT a jump press.** The Update reads DLL vt+0x1d8 = `lbz obj+0x27c` (`0x83376650`); that byte is written only by vt+0x1d4 (`0x83375648`), which the DLL calls with 0 at this Enter and the host calls with 1 from the player hit callback `0x8244b258` when a box with flag 4 (body attack) touches a target with flags & 0x18 and `player+0x930 == 1` (the same flag that bounces the dive kick, CHARACTER_PHYSICS.md). So the Spin Kick flies back **when it hits something** (V's Xenia observation 2026-10-28: enemy, candle, breakable wall, not a plain wall) and never on a jump press. The old "vt+0x1d8 = JumpPressed" name is wrong for every DLL.

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| state vt `0x833633d8` +0 Enter | `0x83373330` | `+0x14` = 0; anim 0xda; posture 2; v = (200 forward, -80), a = (-350 forward, 550); event 1 on; hit flag cleared (vt+0x1d4(0)); current action (0x26, art 2, -1, 0, 6) (vt+0x168); once flag `obj+0x34a` = 1; SE 1 | FAITHFUL except event 1 | `BelmontArts._enter` row "knee" |
| +4 Update | `0x833734c0` | hurt dispatch; on the floor (posture 0) floor gone -> fall 0xf; phase 0: hit flag set -> phase 1, posture 2, v = (-150 forward, -80), a = (+400 forward, 600) (the old values stay, only the trigger changes); phase 0 vx crossing 0 (<= 0 facing right) or phase 1 vx crossing 0 (>= 0) -> end `0x83373780`; falling (vy > 0) and touch-down (`0x8337cbb0`) -> abs(vx) > 150: vx x 1/3; vy = gravity = 0; dust event 0xc `{0, 2, 0.03, 0.7, 1}`; landing SE `0x8337ce10(0)` | FAITHFUL (built 2026-11-10) | `_run` "knee" |
| end | `0x83373780` | vx = ax = gravity = 0; posture 0 -> idle 1 (vy 0); else air-jump flag `obj+0x256` = (`obj+0x2d4` == 0) and fall 0xf; event 1 off | FAITHFUL (built 2026-11-10) | `_finish` |
| +8 anim end | `0x833736e0` | in the air (`obj+0x3c` == 0) and no request (`obj+0x244` == 0) -> end `0x83373780`; else anim 2 (stand pose), the brake goes on | FAITHFUL | `_run` `anim_end` "kick" |
| start | `0x8337c8b0` via `0x83371788` | RB pressed (pressed word bit 8), controlled, not busy, no hit pending, room to stand, MP >= cost (0); in the air only while `obj+0x34a` == 0 | FAITHFUL | trigger "rb" |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 0 MP, no ownership check (RB slot start item), RB pressed edge; tried by the ground states, back-dash, lash / throw, and with `obj+0x34a` == 0 the jump / fall states and the Somersault / Sliding Kick updates; one per air time. Godot matches.
- [x] 3. Cast state: state 0x26, anim 0xda OPD 15 `KICK` (24 t); motion above; **switch on hit, not on jump** (fix 1); touch-down keeps the kick pose (no anim 2 at touch-down; anim 2 only from the anim end on the floor); floor lost after touch-down -> fall 0xf (fix 3); end at vx 0 -> idle / fall + air-jump flag (fix 4). Built 2026-11-10 (M2/22 build session).
- [x] 4. Spawn: none (DLL state). Host objects: trail (event 1), dust (event 0xc).
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: box 1 of OPD 15 frames 56..58 (ticks 2..6) -10,-40 48 x 23; flags `| 4`, element `o0c` 2 -> 0x40, `o08` -250 -> 0x20000; re-hit 20 f. Rule 9: same player attack region as the lash: hits enemies, candles, breakable walls, switches, breakable shots. Any of those hits also sets the hit flag (target flags & 0x18) -> the backward switch.
- [x] 7. Damage: `int(125 % x max hand ATK x (1 + 0.01 x Spiked Boots))` (art 2 = kick art). Godot `art_damage` (KICK_ARTS).
- [x] 8. Effects and draw: event 1 trail at the Enter / off at the end; touch-down dust kind 0: 2 puffs, one every 0.03 s, alpha 0.7, p_com00 `m_smoke0`, drifting behind him, fading over the last 40 % of 0.583 s, killed when the state changes (EFFECTS.md). Godot: neither built (fixes 2, 5). Built 2026-11-10 (M2/22 build session).
- [x] 9. Sounds: SE 1 `SE_PL_JUMP2` at the Enter (Godot plays it); landing SE at touch-down by floor kind (`SE_PL_LAND_1..6`, default `LAND_1`) built with `SE_PL_LAND_1` fixed (fix 6); the floor-kind source (host `obj+0x2d8`) is now `Player.art_landing_se()` (BA-L1, 2026-11-27); old text: NOT BUILT. No voice. Built 2026-11-10 (M2/22 build session).
- [x] 10. Edge cases: hurt dispatch every frame (no invulnerability window, `vt+0x218` never set); death / petrify as Tackle; the switch happens once (`+0x14`); a hit flag left over from a lash is cleared at the Enter. No co-op branch.
- [x] 11. Docs: FACTS.md (Richter arts and hit-flag lines corrected); roadmap M2/22 holds the open trail gate.
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `spinkick, spinkick_hit` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Spin Kick (jump press does not turn it, hit flag does, dust kind 0 x2 + landing SE 8, air end spends the air jump, floor lost after touch-down -> fall without spending)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc; all values read from the exe (Xenon-CONFIRMED).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin `RichterAction_SpinningKick` = Richter's spin kick state. Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only (class name and vtable slot layout in `vtables.tsv`); the PS3 symbol index carries no data tables, so no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    No INFERRED item to settle; FACTS.md unchanged.

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Backward switch trigger**: drop `_jump_pressed()` from the "knee" branch of `BelmontArts._run`; switch only on the hit flag. Model the flag as the exe does: cleared at `_enter`, set when one of the art's boxes damages / hits a target (enemy hurt box, candle, breakable wall, attack switch, breakable shot: `hit_landed` or `hit_done` non-empty, as now), read on the next update; switch once. Same change for Jonathan's Danger Knee (shared code path, row key `back_on_hit` true for both; remove the jump path entirely).
2. **Event-1 trail**: as Tackle fix 2.
3. **Floor lost after touch-down** (posture 0 and `obj+0x3c` == 0): end the art into the fall at once (`_finish`), no air-jump flag (path `0x8337bb50`).
4. **End into the fall** (vx crossed 0 in the air, or anim end in the air): set `player.air_jump_used = true`.
5. **Touch-down dust**: spawn the shared `PlayerDust` (new, EFFECTS.md "Player DLL effect events" event 0xc) with kind 0, count 2, interval 0.03, alpha 0.7, at the feet, flip = facing left; fade all puffs when the art ends.
6. **Touch-down SE**: push SE 8 + floor kind (Godot has no floor kind: use 8 `SE_PL_LAND_1` until the host `obj+0x2d8` source is traced; roadmap line).

## Also from JONATHAN: Richter (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 2 | Spin Kick | 0 | 125 | Richter | | |

# Danger Knee (martial art 4)

Kind: art. Used by: [Jonathan](../../characters/jonathan.md).
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 4 | Danger Knee | 5 | 150 | Jonathan | 0x25 | back, down, forward, Y |

| Art | Motion | Invulnerable (vt+0x218) | Other |
|---|---|---|---|
| Danger Knee 0x25 | anim 0xda OPD 47 (71 t, knee box 2,-35 24x24); air rising mode 2; **vx 300 forward, ax -450; vy -100, g 550**; **its box hitting something** (once; host hit flag vt+0x1d8, corrected 2026-11-10, not a jump press) switches to **vx -200, ax +400 (back), vy -50, g 600**; ends when vx reaches 0 (ground -> idle, air -> fall); on landing: anim 2, vx x 1/3 when |vx| > 150, dust event 0xc (kind 0, 2 puffs); also ends at its anim end (71 t) | from the start until 0.5 s | SE id 1, voice art 4, event 1 (start/stop) |

## Facts (verbatim)
- **Danger Knee / Uppercut**: box 1 of OPD 47 (knee 2,-35 24 x 24) / OPD 27 (fist 4,-60 25 x 61).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllJonathan `re/dllJonathan_decompiled.c` + `_scratch/mx/Jonathan.pe` (base 0x83120000), host effects / hit flag from `re/xe_decompiled.c`. `[~]` = read from the exe, Godot still differs (see "Godot fix list").

**Finding 2026-11-10 (CONFIRMED, code): the backward knee is not a jump press.** The Update reads vt+0x1d8 = `lbz obj+0x27c` (`0x831362f8`), the host hit flag set by the player hit callback `0x8244b258` (a body-attack box, flag 4, touching a target with flags & 0x18; same flag as the dive-kick bounce and Richter's Spin Kick, see spin-kick.md). The Enter clears it (vt+0x1d4(0)). So the knee **bounces back when it hits something**.

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| state vt `0x831233d0` +0 Enter | `0x83132ac8` | `+0x14` = 0; anim 0xda; posture 2; v = (300 forward, -100), a = (-450 forward, 550); hit flag cleared; event 1 on; invulnerable on; voice = vt+0x45c(10, 4) = **0x24 `VX_JON_WAZA17`**, written always (`0x8313cf90`); SE 1 | FAITHFUL except event 1 and the voice | `BelmontArts._enter` row "knee" |
| +4 Update | `0x83132c48` | hurt dispatch `0x8313bd08`; on the floor (posture 0) floor gone (`0x8313be58`) -> fall 0xf; invulnerability off at state time >= 0.5 s; phase 0: hit flag -> phase 1, v = (-200 forward, -50), a = (+400 forward, 600); phase 0 vx crossing 0 or phase 1 vx crossing 0 back -> end `0x83132ef0`; falling and touch-down (`0x8313ceb8`) -> anim 2, abs(vx) > 150: vx x 1/3, vy = gravity = 0, dust event 0xc `{0, 2, 0.03, 0.7, 1}` (state ctor: `+0x1c` 5, `+0x20` 0.04, `+0x24` 0.7, `+0x28` 1, overwritten to 2 / 0.03), landing SE `0x8313d118(0)` | FAITHFUL (built 2026-11-10) | `_run` "knee" |
| end | `0x83132ef0` | vx = ax = gravity = 0; posture 0 -> idle 1 (vy 0); else air-jump flag `obj+0x256` = (`obj+0x2d4` == 0) + fall 0xf; event 1 off | FAITHFUL (built 2026-11-10) | `_finish` |
| +8 anim end | `0x83132ed8` | no request (`obj+0x244` == 0) -> end `0x83132ef0` (anim 71 t = 1.18 s; vx normally reaches 0 first: 0.67 s, back hop 0.5 s) | FAITHFUL (built 2026-11-10) | none |
| start | `0x8313cce0` from the ground updates | command back, down, forward, Y; 5 MP | FAITHFUL | `BelmontCommands`, `can_start` |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 5 MP, art 4 owned (Jonathan only), ground start (controlled, not busy, room to stand, MP). Godot matches.
- [x] 3. Cast state: state 0x25, anim 0xda OPD 47 (71 t); motion above; **switch on hit** (fix 1); touch-down plays anim 2 (built); floor lost after touch-down -> fall (fix 3); ends at vx 0 (idle / fall + air jump spent: fix 4) or the anim end (fix 5). Built 2026-11-10 (M2/22 build session).
- [x] 4. Spawn: none (DLL state). Host objects: trail (event 1), dust (event 0xc).
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: box 1 of OPD 47 (knee 2,-35 24 x 24); flags `| 4`, element `o0c` 2 -> 0x40, `o08` -250 -> 0x20000, re-hit 30 f. Rule 9: same player attack region as the lash (enemies, candles, walls, switches, breakable shots); each such hit sets the hit flag -> the bounce.
- [x] 7. Damage: `int(150 % x max hand ATK)` (art 4 is not a boots art).
- [x] 8. Effects and draw: event 1 trail on / off (tackle.md fix 2); touch-down dust kind 0 (2 puffs, 0.03 s, alpha 0.7) (fix 6). Built 2026-11-10 (M2/22 build session).
- [x] 9. Sounds: SE 1 `SE_PL_JUMP2` at the Enter (built); voice `VX_JON_WAZA17` at every knee (fix 2); landing SE by floor kind (fix 7). Built 2026-11-10 (M2/22 build session).
- [x] 10. Edge cases: invulnerable 0 .. 0.5 s; hurt / death / petrify through `0x8313bd08` (Guard factor > 0 never happens here); the switch happens once.
- [x] 11. Docs: FACTS.md (art motion line corrected), jonathan.md motion table corrected.
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `dangerknee, dangerknee_hit` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Danger Knee (voice WAZA17, jump press ignored, hit flag turns it, touch-down dust kind 0 + SE, end in the air spends the air jump)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP tag in this doc; every value (state 0x25, anim 0xda, v / a, hit-flag cancel) is Xenon-CONFIRMED.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin: `JonathanAction_Knee` (vtable in `dlljonathan.ppu.sprx`: `Initialize`, `Update`, `onFinishAnime`, `PlayerAction::IsEnableAttack`, `CancelAttack`) = our Jonathan state 0x25 (Enter `0x83132ac8`). The art is a plain player action with the box carried by the action's anim frame; no separate object class. Command / MP / ATK % come from the DLL table (Xenon-CONFIRMED).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the `JonathanAction_Knee` method set. No values or object class (the index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item, FACTS.md unchanged.

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Backward switch trigger**: `JonathanArts` row 4: add `"back_on_hit": true`; `BelmontArts._run` "knee": drop `_jump_pressed()` (shared with Richter's Spin Kick, spin-kick.md fix 1).
2. **Voice**: add `"voice": 0x24` to row 4 (`SePlayer.VOICE_SUFFIX` maps 0x24 -> `WAZA17`).
3. **Floor lost after touch-down**: end into the fall at once, no air-jump flag.
4. **End into the fall** (vx crossed 0 in the air): `player.air_jump_used = true`.
5. **Anim end** (71 t) without a pending request: end the art the same way (idle on the floor / fall + air jump spent in the air). Give the row `"anim_end": "end"`.
6. **Touch-down dust**: `PlayerDust` kind 0, count 2, interval 0.03, alpha 0.7.
7. **Touch-down SE**: SE 8 + floor kind (default `SE_PL_LAND_1`).
8. **Event-1 trail**: tackle.md fix 2.

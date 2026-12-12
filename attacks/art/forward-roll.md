# Forward Roll (martial art 8)

Kind: art. Used by: [Jonathan](../../characters/jonathan.md).
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 8 | Forward Roll | 10 | 0 | Jonathan | 0x27 | forward, down, back, forward, Y |

| Art | Motion | Invulnerable (vt+0x218) | Other |
|---|---|---|---|
| Forward Roll 0x27 | anim 0xd9 OPD 16 (28 t); ground; **vx 400 forward, ax -1000**, stops at 0 (0.4 s, 80 px) | 0.3337 s (20 f) | SE id 5, event 0xc |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllJonathan decompile + `_scratch/mx/Jonathan.pe`. `[~]` = read from the exe, Godot still differs (see "Godot fix list").

**Finding 2026-11-10 (CONFIRMED, code): the roll does not brake to a stop.** At 0.3337 s the Update ends the invulnerability **and sets the brake to 0**, so he coasts at 400 - 1000 x 0.33367 = 66.3 px/s until the anim end (28 t), where slot +8 sends him to idle. Distance about 77.8 + 8.8 = 86.6 px (the old "stops at 0, 0.4 s, 80 px" was the brake alone).

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| state vt `0x83123434` +0 Enter | `0x831330f0` | anim 0xd9; posture 0; v = (400 forward, 0), a = (-1000 forward, 0); `+0x14` = 0; invulnerable on; dust event 0xc with no data, param 1 -> **kind 1: 4 puffs, one every 0.04 s**, alpha 0.7; SE 5. No event 1 (no trail), no voice (vt+0x45c(10, 8) = 0, not even called) | FAITHFUL (built 2026-11-10) | `BelmontArts._enter` row "roll" |
| +4 Update | `0x83133220` | hurt dispatch; floor gone -> fall 0xf (`0x8313be58`); vx crossing 0 -> vx = ax = 0; `+0x14` == 0 and state time >= 0.3337 s (`0x83150ccc`) -> `+0x14` = 1, invulnerable off, **ax = 0** | FAITHFUL (built 2026-11-10) | `_run` "roll" |
| +8 anim end | `0x831332f8` | ChangeState(1) idle | FAITHFUL (built 2026-11-10) | `_run` "roll" |
| start | `0x8313cce0` ground updates | command forward, down, back, forward, Y; 10 MP | FAITHFUL | `BelmontCommands` |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 10 MP, art 8 owned, ground only. Godot matches.
- [x] 3. Cast state: state 0x27, anim 0xd9 OPD 16 (28 t); motion above (fix 1); floor gone -> fall (built: Godot ends a "roll" off the floor). Built 2026-11-10 (M2/22 build session).
- [x] 4. Spawn: none (DLL state). Host object: dust (event 0xc).
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: `o1c` 0 (evasion): no damage, hits nothing (rule 9: no attack).
- [x] 7. Damage: none.
- [x] 8. Effects and draw: dust kind 1 at the Enter (4 puffs at 0.04 s from the feet, drifting behind him, faded when the state ends) (fix 2). No trail. Built 2026-11-10 (M2/22 build session).
- [x] 9. Sounds: SE 5 `SE_PL_SLIDE2` at the Enter (built); no voice (Godot's "voice art 8" comment is wrong, nothing is played: correct the comment).
- [x] 10. Edge cases: invulnerable 0 .. 0.3337 s; hurt / death / petrify through `0x8313bd08`.
- [x] 11. Docs: FACTS.md art motion line corrected; jonathan.md table row to be read with this doc.
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `forwardroll` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Forward Roll (dust kind 1 at the Enter, no trail, brake off at 0.3337 s, ends at the anim end, longer than 80 px)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP tag; all values Xenon-CONFIRMED.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin: `JonathanAction_Rolling` (vtable in `dlljonathan.ppu.sprx`: `Initialize`, `Update`, `onFinishAnime`, `PlayerAction::IsEnableAttack`, `CancelAttack`) = our Jonathan roll state. (`JonathanAction_LandRoll` is the separate landing roll, not this art.) No object class: a plain action.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the `JonathanAction_Rolling` method set. No values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item, FACTS.md unchanged.

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Motion**: row 8 "roll": at t >= 0.3337 (`"phase_time"`) set `decel = 0` (coast); end at the anim end (`t >= anim_s`, 28 t = 0.4667 s) -> idle, not at vx == 0 (vx still stops at 0 if it gets there, but with the brake off it does not).
2. **Dust**: `PlayerDust` kind 1 (count 4, interval 0.04, alpha 0.7) at `_enter`.
3. Comment in `jonathan_arts.gd`: "SE 5, voice art 8" -> "SE 5, no voice".

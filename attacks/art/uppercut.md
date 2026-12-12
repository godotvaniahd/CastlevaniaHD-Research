# Uppercut (martial art 0)

Kind: art. Used by: [Jonathan](../../characters/jonathan.md), [Julius](../../characters/julius.md), [Richter](../../characters/richter.md).
Migrated 2026-11-01 from `docs/RICHTER.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Element `o0c` | Re-hit `o26` | `o08` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|---|---|
| 0 | Uppercut | 5 | 200 | 2 | 30 f | -400 | command down, up, Y | 0x29 |

| Art | Motion | Invulnerable (vt+0x218) | Ends | SE id |
|---|---|---|---|---|
| Uppercut 0x29 | anim 0x21 OPD 35 `COMMAND1` (24 t); vx 0, **vy -300, gravity 580** (77.6 px rise); apex (vy >= 0) or ceiling -> fall 0xf | 0 .. 0.2503 s | fall | 2 `SE_PL_JUMP_KICK` |

| Art | Frames with box 1 |
|---|---|
| Uppercut `COMMAND1` | 152-153 (ticks 3-5) 4,-36 15x25; 154-155 (ticks 6-23) 5,-65 11x56 |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus) over all three users: dllRichter state 0x29, dllJonathan state 0x28, dllJulius state 0x26 (decompiles in `re/`, constants from `_scratch/mx/<Name>.pe`). `[~]` = read from the exe, Godot still differs (see "Godot fix list").

### Routines table (step 1)
| Slot | Richter 0x29 (vt `0x83363428`) | Jonathan 0x28 (vt `0x831234c0`) | Julius 0x26 (vt `0x832d3344`) | What it does | Status | Godot |
|---|---|---|---|---|---|---|
| +0 Enter | `0x83373bd8` | `0x83133820` | `0x832e2a10` | anim 0x21; posture 0; v = (0, -300), a = (0, 580); invulnerable on; event 1 on; SE 2. Jonathan only: voice = vt+0x45c(10, 0) = **0x23 `VX_JON_WAZA16`**, written always (`0x8313cf90`, no roll); Richter / Julius write no voice | FAITHFUL except event 1, Jonathan's voice | `BelmontArts._enter` row "rise" |
| +4 Update | `0x83373ce0` | `0x83133948` | `0x832e2b10` | hurt dispatch; invulnerability off at state time >= 0.25025 s (`0x83390ccc` / `0x83150cd8` / `0x8330115c`); vy >= 0 (apex) or ceiling (`obj+0x38`) -> invulnerable off, fall 0xf, event 1 off, air-jump flag `obj+0x256` = (`obj+0x2d4` == 0) | FAITHFUL except the air-jump flag | `_run` "rise", `_finish` |
| +8 | `0x8337a4e8` | `0x831425d8` (blr) | `0x832ec270` (blr) | nothing (Richter: the shared stub) | FAITHFUL | none |
| start | command matcher, `0x8337c9d8` from the ground updates and (Richter only) the jump / fall updates while `obj+0x349` == 0 | `0x8313cce0` ground updates | shared ground takes | down, up, Y; MP 5 | FAITHFUL | `BelmontCommands`, `can_start` ("air" true only on Richter's row) |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 5 MP (`o22`), art 0 owned (mask `o2a`: Jonathan, Julius 4, Richter 5), controlled, not busy, room to stand; Richter also in the air while no air Tackle was used (`obj+0x349`; the Uppercut itself does not set it). Godot matches.
- [x] 3. Cast state: anim 0x21 (Richter OPD 35 `COMMAND1` 24 t, Jonathan OPD 27 45 t, Julius OPD 11); vx 0, vy -300, gravity 580 (77.6 px rise); apex or ceiling -> fall, **with the air jump spent** (fix 1). Built 2026-11-10 (M2/22 build session).
- [x] 4. Spawn: none (DLL state).
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: box 1 of the body frame (Richter 152-153 ticks 3-5 4,-36 15 x 25, 154-155 ticks 6-23 5,-65 11 x 56; Jonathan OPD 27 4,-60 25 x 61; Julius OPD 11 -5,-67 17 x 43 / -6,-68 18 x 47); flags `| 4`, element `o0c` 2 -> 0x40, `o08` -400 -> 0x20000, re-hit `o26` 30 f. Rule 9: same player attack region as the lash (enemies, candles, walls, switches, breakable shots). The Uppercut does not read the hit flag (no bounce).
- [x] 7. Damage: `int(200 % x max hand ATK)` (`0x82451758`, no boots term).
- [x] 8. Effects and draw: event 1 body trail on at the Enter, off at the end (all three; Tackle fix 2 in tackle.md). No dust. Built 2026-11-10 (M2/22 build session).
- [x] 9. Sounds: SE 2 `SE_PL_JUMP_KICK` at the Enter (built). Jonathan: voice 0x23 `VX_JON_WAZA16` at every Uppercut (fix 2; the old "WAZA<art + 1>" guess was wrong, the variant comes from his own DLL slot vt+0x45c `0x83131740`: category 10 art 0 -> 0x23, art 4 -> 0x24, art 10 -> 0x25, others 0). Richter / Julius: no voice. Built 2026-11-10 (M2/22 build session).
- [x] 10. Edge cases: invulnerable 0 .. 0.25025 s (hit refused by the host); hurt dispatch every frame after it; death / petrify as every art (spin-kick.md / tackle.md). No co-op branch.
- [x] 11. Docs: FACTS.md (art motion / voice lines); open trail gate in roadmap M2/22.
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `uppercut` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Uppercut (Richter invulnerable 0.25025 + air jump spent; Jonathan voice VX_JON_WAZA16; Julius air jump spent)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open as a behaviour value. The one INFERRED mention (line 50) is the stale `se_player.gd` comment "INFERRED cue = <prefix>WAZA<art + 1>" that the voice fix (Jonathan `voice 0x23` -> `VX_JON_WAZA16`) removes; it is an existing fix-list item, not a PS3 question.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin `JonathanAction_Upper` / `JuliusAction_Upper` / `RichterAction_Upper` = the Jonathan / Julius / Richter uppercut states (all three characters named by this doc have the twin). Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only (class name and vtable slot layout in `vtables.tsv`); the PS3 symbol index carries no data tables, so no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    No INFERRED item to settle; FACTS.md unchanged.

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Air jump spent**: the fall at the apex / ceiling sets `player.air_jump_used = true` (exe `obj+0x256`), for all three rows (Richter's `RichterArts` row 0, `JonathanArts` row 0, `JuliusArts` row 1).
2. **Jonathan's voice**: add `"voice": 0x23` to `JonathanArts` row 0 (`SePlayer.VOICE_SUFFIX` already maps 0x23 -> `WAZA16`, so it plays `VX_JON_WAZA16`). Remove the stale comment in `se_player.gd` ("INFERRED cue = <prefix>WAZA<art + 1>") and the "voice art N" notes in `jonathan_arts.gd`.
3. **Event-1 trail**: as tackle.md fix 2.
4. Invulnerability: Richter's row says 0.2503, the exe value is 0.25025 (`0x3e8020ce`) for all three; use 0.25025 everywhere (Jonathan / Richter rows).

## Also from JULIUS: Julius (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Re-hit `o26` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|
| 0 | Uppercut | 5 | 200 | 30 f | command down, up, Y (list `0x832d2b30`) | 0x26 |

| Art | Motion | Invulnerable (vt+0x218) | Ends | Sound |
|---|---|---|---|---|
| Uppercut 0x26 | anim 0x21 OPD 11 (`jump high`, box 1 = fist `-5,-67 17x43` / `-6,-68 18x47`); posture 0, vx 0, **vy -300, gravity 580**; apex (vy >= 0) or ceiling -> fall 0xf | 0 .. 0.25025 s (`0x8330115c`) | fall | SE id 2 `SE_PL_JUMP_KICK` |

## Also from JONATHAN: Jonathan (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 0 | Uppercut | 5 | 200 | Jonathan, Julius (4), Richter (5) | 0x28 | down, up, Y |

| Art | Motion | Invulnerable (vt+0x218) | Other |
|---|---|---|---|
| Uppercut 0x28 | anim 0x21 OPD 27 (45 t, fist box 4,-60 25x61); ground start, vx 0, **vy -300, g 580** (77.6 px rise); at the apex (vy >= 0) or a ceiling -> fall 0xf | until 0.2503 s (15 f) | SE id 2, voice art 0, event 1 |

## Facts (verbatim)
- **Danger Knee / Uppercut**: box 1 of OPD 47 (knee 2,-35 24 x 24) / OPD 27 (fist 4,-60 25 x 61).

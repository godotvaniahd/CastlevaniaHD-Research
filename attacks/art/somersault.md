# Somersault (martial art 6)

Kind: art. Used by: [Richter](../../characters/richter.md).
Migrated 2026-11-01 from `docs/RICHTER.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Element `o0c` | Re-hit `o26` | `o08` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|---|---|
| 6 | Somersault | 0 | 0 | 0 | 10 f | 0 | **LB in the air** | 0x27 |

| Art | Motion | Invulnerable (vt+0x218) | Ends | SE id |
|---|---|---|---|---|
| Somersault 0x27 | anim 0xfe OPD 9 `BAKUTEN` (115 t); posture 3; **vx -200 (back), ax +300, vy -50, gravity 600**; vx stops at 0; an X / Y / B request ends it into the fall with that attack; from the Sliding Kick: vx and ax x 0.5 and no invulnerability | 0 .. 0.2 s (not after a Sliding Kick) | landing -> idle 1; anim end -> fall 0xf | none |

| Art | Frames with box 1 |
|---|---|
| Somersault `BAKUTEN` | none (evasion, `o1c` 0) |

## Facts (verbatim)
- **Somersault** `0x83371810`: controlled, not busy, `obj+0x34b == 0`, art 6 owned (host item callback, category 0xc), **pressed word bit 9 =
  LB** (the back-dash bit, Soma `0x830aba90`) -> 0x27. Tried only by the jump / fall states 0xb..0x10 (not by the dive kick 0x16). One per air time.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllRichter decompile + `_scratch/mx/Richter.pe`. `[~]` = read from the exe, Godot still differs (see "Godot fix list").

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| state vt `0x833633c4` +0 Enter | `0x83372f50` | anim 0xfe; posture 3; v = (-200 forward, -50), a = (+300 forward, 600); previous state (`obj+0x240`) 0x28 (Sliding Kick): vx and ax x 0.5 and no invulnerability (`+0x18` = 0); else invulnerable on (`+0x18` = 1); event 1 on; once flag `obj+0x34b` = 1 | FAITHFUL except event 1 | `BelmontArts._enter` row "flip" |
| +4 Update | `0x833730c0` | hurt dispatch; touch-down (`0x8337cbb0`) -> idle 1 + event 1 off + landing SE `0x8337ce10(0)`; Spin Kick try (once) / command art try -> that state; no attack request (`obj+0x25c` == 6): vx crossing 0 -> vx = ax = 0, invulnerability off at 0.2 s; attack request (X / Y / B, `obj+0x25c` != 6) -> fall 0xf + the air attack overlay (`obj+0xc0` = state 0x19, `obj+0x260` = `obj+0x25c`) | FAITHFUL except the landing SE | `_run` "flip", `_attack_pressed` |
| +8 anim end | `0x833732b0` | vx = ax = 0, fall 0xf, event 1 off | FAITHFUL | `_run` (`t >= anim_s`) |
| start | `0x83371810` | in the air (jump / fall updates 0xb..0x10), controlled, not busy, `obj+0x34b` == 0, art 6 owned (host item callback `(0xc, 6)`), LB pressed (pressed word bit 9); from the Sliding Kick see sliding-kick.md | FAITHFUL | trigger "lb_air" |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 0 MP, art 6 owned, LB pressed, air only, once per air time (`obj+0x34b`, cleared on the ground). Not tried from the dive kick. Godot matches.
- [x] 3. Cast state: state 0x27, anim 0xfe OPD 9 `BAKUTEN` (115 t); motion above; ends on landing (idle), anim end (fall) or an attack request (fall + air attack); Spin Kick / command arts may cut it. **No air-jump flag** is set on any exit (unlike Tackle / Uppercut / Spin Kick). Godot matches (its fall path does not touch `air_jump_used`).
- [x] 4. Spawn: none (the art is a DLL state of the player).
- [x] 5. Object state machine: n/a (no object).
- [x] 6. Boxes: OPD 9 has no box 1 and `o1c` is 0: no damage, hits nothing (rule 9: no attack box, so no shots either).
- [x] 7. Damage: none (`o1c` 0; `BelmontArts._hits` returns on power 0).
- [x] 8. Effects and draw: event 1 body trail on at the Enter, off at the end (not built, Tackle fix 2). No dust on landing (the touch-down path pushes no event 0xc). Built 2026-11-10 (M2/22 build session).
- [x] 9. Sounds: no Enter SE, no voice; landing SE by floor kind at touch-down (not built, fix 1). Built 2026-11-10 (M2/22 build session).
- [x] 10. Edge cases: invulnerable 0 .. 0.2 s only when not started from the Sliding Kick; hurt / death / petrify as Tackle; an attack request mid-flip ends it into the fall with the air lash / throw this frame.
- [x] 11. Docs: FACTS.md Richter arts line; open trail gate in roadmap M2/22.
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `somersault` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Somersault (trail, landing SE 8, air jump not spent by the art)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc; all values read from the exe (Xenon-CONFIRMED).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin `RichterAction_Somersault` = Richter's somersault state. Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only (class name and vtable slot layout in `vtables.tsv`); the PS3 symbol index carries no data tables, so no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    No INFERRED item to settle; FACTS.md unchanged.

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Touch-down SE**: on the landing exit push SE 8 + floor kind (default 8 `SE_PL_LAND_1`), as Spin Kick fix 6.
2. **Event-1 trail**: as Tackle fix 2 (on at `_enter`, off at `_finish`).
3. Nothing else: motion, half speed from the Sliding Kick, the 0.2 s window and the cut rules already match the exe.

## Also from JONATHAN: Richter (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 6 | Somersault | 0 | 0 | Richter | | |

# Omnia Vanitas (martial art 7)

Kind: art. Used by: [Julius](../../characters/julius.md).
Migrated 2026-11-01 from `docs/JULIUS.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Re-hit `o26` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|
| 7 | Omnia Vanitas | 5 | 0 | 10 f | command **forward, back, down, forward, Y** (list `0x832d2b18` = {Y, fwd, down, back, fwd} newest first) | 0x25 |

| Art | Motion | Invulnerable (vt+0x218) | Ends | Sound |
|---|---|---|---|---|
| Omnia Vanitas 0x25 | anim 0x28 OPD 10 (`jump nidan / dush`, 9 t, loops); posture 0, **vx 400 forward, ax -500, vy 0, no gravity**; at **0.2 s he turns round** (facing flips, the motion goes on); at **0.7 s** ax x 1.2 (-600) and the invulnerability ends; vx and ax stop at 0; an X / Y / B request -> the lash / throw state 0x17 | 0 .. 0.7 s | **0.8 s -> idle 1** (~160 px travelled, facing back the way he came: "behind the enemy") | voice variant 0x48 (`obj+0x320`) = `VX_JUL_ETC3` (his cue table vt+0x450, 2026-11-02) |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllJulius `re/dllJulius_decompiled.c` + `_scratch/mx/Julius.pe` (base 0x832d0000). `[~]` = read from the exe, Godot still differs (see "Godot fix list").

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| state 0x25 vt `0x832d3330` +0 Enter | `0x832e2758` | anim 0x28 (OPD 10); posture 0; v = (400 forward, 0), a = (-500 forward, 0); phase `+0x14` = 0; invulnerable on; event 1 on (trail); voice **0x48 `VX_JUL_ETC3`** written always (`0x832ef7a0`). No SE | FAITHFUL except event 1 | `BelmontArts._enter` row "dash" (`JuliusArts` row 0) |
| +4 Update | `0x832e2888` | hurt dispatch `0x832ee650` (-> event 1 off); vx x ax > 0 -> vx = ax = 0; phase 0: state time >= 0.2 s -> phase 1, **facing flipped** (`obj+0x250` 0 <-> 1; v / a keep their sign, so he dashes on facing backward); phase 1: >= 0.7 s -> phase 2, invulnerable off, ax x 1.2; phase 2: >= 0.8 s -> idle 1 + event 1 off; every frame: controlled and an attack request (`obj+0x25c` != 6) -> **stand lash state 0x17** (`obj+0x260` = `obj+0x25c`). **No floor check**: he dashes level over gaps (no gravity) until 0.8 s; the idle state then falls | FAITHFUL | `_run` "dash" (`turn_at`, `end_time`, `fall_after_phase` false, `attack_cut`) |
| +8 | `0x832ec270` | blr (nothing at the anim end) | FAITHFUL | none |
| start | shared command take, list `0x832d2b18` | command forward, back, down, forward, Y; 5 MP; ground updates | FAITHFUL | `BelmontCommands` |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 5 MP (`o22`), art 7 owned (Julius only), ground start. Godot matches.
- [x] 3. Cast state: state 0x25, anim 0x28 OPD 10; level dash 400 braked by 500 (x1.2 after 0.7 s), turns round at 0.2 s, idle at 0.8 s; an X / Y / B request -> the stand lash at once. Godot matches. Note: the request path leaves without an event-1 off push (the trail's end then comes from the next state; not traced).
- [x] 4. Spawn: none (DLL state).
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: `o1c` 0: no damage (power 0), hits nothing; rule 9: no attack.
- [x] 7. Damage: none.
- [x] 8. Effects and draw: event 1 body trail on at the Enter, off at the end / on a hurt (tackle.md fix 2, built). On the attack-request exit the exe pushes no off; **settled 2026-12-13 (CONFIRMED Xenon): the destination lash state re-sets the trail from host `vt+0x424(2)` at its Enter and every frame — the art never clears it** (see "Trail off on attack-exit (settled)" below; was INFERRED). No dust. Both facings = mirror (the facing really flips at 0.2 s). Built 2026-11-10 (M2/22 build session).
- [x] 9. Sounds: voice 0x48 `VX_JUL_ETC3` at every Enter (built, `"voice": 0x48`); no SE.
- [x] 10. Edge cases: invulnerable 0 .. 0.7 s; hurt / death / petrify through `0x832ee650` (event 1 off first); dash over a gap stays level until 0.8 s (built: `fall_after_phase` false).
- [x] 11. Docs: FACTS.md Julius arts line unchanged (values confirmed again).
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `omnia` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Omnia Vanitas (trail on during the dash with ghosts, off at the 0.8 s end, air jump untouched)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    One INFERRED: the event-1 body trail when the attack-request exit ends the state (tackle.md fix 2): the exe pushes no "off" there; we stop the trail when the lash ends. Shipped as such.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin: `JuliusAction_SikisokuZeku` (Shikisoku-zeku = Omnia Vanitas; vtable in `dlljulius.ppu.sprx`: `Initialize`, `Update`, `onFinishAnime`, `JuliusAction_SikisokuZeku::IsEnableAttack` override, `CancelAttack`) = our Julius state 0x25 (Enter `0x832e2758`); the `IsEnableAttack` override matches the doc's X / Y / B request -> stand lash exit. No object class: a plain action with the trail effect on event 1.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `JuliusAction_SikisokuZeku` method set and the real source name (Sikisoku Zeku). No values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    **Settled 2026-12-13 (CONFIRMED Xenon, read from `re/dllJulius_decompiled.c`)** — see "Trail off on attack-exit (settled)" below. The art itself never pushes a trail-off on the cancel path; the destination attack state re-evaluates the trail. One residual stays host-side (the boolean value of host `vt+0x424(2)` for the plain lash), which is an ability/effect-enable query (FACTS.md line "Jonathan ability bits ... host vt+0x424 callers"), not read here; it is cosmetic and does not change the shipped result materially.

### Trail off on attack-exit (settled, CONFIRMED Xenon 2026-12-13)
The body trail is DLL **"event 1"**, a persistent on/off command pushed onto the host effect queue by `Function_832EEAE8(obj, 1, on/off, 0, 0)` (queue at DLL `+0x184/+0x188/+0x18c`). Tracing the Julius DLL:
- Omnia Vanitas Enter `0x832e2758` pushes **event 1 ON** (`Function_832EEAE8(param_1,1,1,0,0)`).
- Its Update `0x832e2888` pushes **event 1 OFF** (`...,1,0,0,0`) at the 0.8 s phase-2 end **and** on a hurt (both reach `0x832e28a8`; the hurt is `Function_832EE650`).
- The **attack-request cancel** branch (`host[0x8b]==1 && host[0x97]!=6` -> `vt+0x158(0x17,0)`, set `+0x260=+0x25c`) does **NOT** push event-1 off. CONFIRMED.
- Instead the destination stand-attack (lash) state **owns** the trail: its generic Enter `0x832e8670` and per-frame Update `0x832e99f0` both set **event 1 = `host->vt+0x424(this, 2) != 0`**, re-evaluating it at the lash Enter and every frame. So the art never needs to clear the trail — the next attack state re-establishes it from the host ability/effect query.

**When/how it turns off:** on the attack cancel, the trail is turned off (or kept) by the lash state's own re-evaluation of `vt+0x424(2)` at its Enter, not by Omnia Vanitas. If that host query is false for the plain lash, the trail stops at the lash's first frame (one frame after the cancel); if true, it continues through the lash. The exact host boolean is host-side and not read (cosmetic). Godot's shipped "stop the trail when the lash ends" is a close visual approximation of this; the only possible difference is the trail lingering to the lash end vs. being re-set at the lash start. See fix PS3-omnia-1 (optional).

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Event-1 trail**: tackle.md fix 2 (on at `_enter`, off at the 0.8 s end and on a hurt; on the attack-request exit keep the exe's behaviour of not pushing an off: stop it when the lash ends).
2. Nothing else: every motion value, the turn, the window and the attack cut match the exe.

### PS3-omnia fix list (2026-12-13, Opus; optional cosmetic)
1. **PS3-omnia-1 (optional, cosmetic)**: the exe hands the body trail (event 1) to the destination attack state on the X/Y/B cancel — the stand-lash state re-sets the trail from the host query `vt+0x424(2)` at its Enter and every frame (`0x832e8670` / `0x832e99f0`), rather than Omnia Vanitas carrying it to the lash end. To match exactly, re-evaluate the trail on the lash's Enter instead of stopping it at the lash end. Hold until the host `vt+0x424(2)` boolean for the plain lash is read (it decides whether the lash itself shows a trail); until then the shipped approximation is kept. Purely visual; no gameplay effect.

## Also from JONATHAN: Julius (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 7 | Omnia Vanitas | 5 | 0 | Julius | | |

# Sonic Strike (martial art 5)

Kind: art. Used by: [Jonathan](../../characters/jonathan.md).
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 5 | Sonic Strike | 15 | 150 | Jonathan | 0x26 | up, back, down, forward, Y |

| Art | Motion | Invulnerable (vt+0x218) | Other |
|---|---|---|---|
| Sonic Strike 0x26 | wind-up anim 0xe0 OPD 62 (30 t) standing still; at its end (state slot 2 = anim-end callback, CONFIRMED: vtable `0x83123484` slot +0x8 = `0x831336c0`): **vx 400 forward**; 0.1335 s later anim 0xe2 OPD 69 and **ax -1500**, afterimage event 0xc; vx stops at 0; **0.5 s** after the dash start -> idle | from the dash start to 0.2669 s | SE id 0x20; damage = a body-sized second box from the dash start for 0.2669 s (`obj+0x27d`, see Art damage) |

## Facts (verbatim)
- **Sonic Strike**: OPD 62 / 69 have no boxes; the end of the wind-up (`0x831336c0`) sets **`obj+0x27d = 1`** with the invulnerability,
  and the dash update clears it at **0.2669 s** (`0x83150cd4`, together with the invulnerability). So the dash hits with a
  body-sized box from the dash start for 0.2669 s ("hits anything between his start and stop points", guide). No other Jonathan
  state sets `+0x27d`. Effect 0xc (pushed at 0.1335 s, and by Forward Roll / Danger Knee) is the host afterimage effect (class
  `0x821e9484`, makes a 0x90-byte `0x8222ee08` trail object, variant 1 for arts): visual only, no hit.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllJonathan decompile + listing (`0x83133420` is not a .pdata function: read with `ppcd.py`). `[~]` = read from the exe, Godot still differs (see "Godot fix list").

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| state vt `0x83123484` +0 Enter | `0x83133420` (listing) | anim 0xe0; posture 0; v = a = 0; `+0x14` (started) = 0, `+0x18` timer = 0, `+0x1c` / `+0x1d` / `+0x1e` once bytes = 0. **No event 1, no SE, no voice** at the Enter (vt+0x45c(10, 5) would be 0 anyway) | SE at the wrong time | `_enter` row "strike" |
| +8 anim end (wind-up, 30 t) | `0x831336c0` | no request and not started: DLL byte `obj+0x2c` = 1 (**body hidden**, see "Body hidden" below), invulnerable on, second body box `obj+0x27d` = 1, vx = 400 forward, started = 1 | FAITHFUL (SS-H1 built 2026-11-27) | `_run` "strike" phase 0 -> 1 |
| +4 Update | `0x831334c8` | hurt dispatch; floor gone -> fall; while started: timer += dt (`obj+0x234`); timer >= 0.1335 s (`0x83150cd0`, once): `obj+0x2c` = 0, anim 0xe2, ax = -1500 forward, dust event 0xc no data, param 2 -> **kind 2: 4 puffs, one every 0.03 s**; timer >= 0.2669 s (once): invulnerable off, `obj+0x27d` = 0; vx crossing 0 -> vx = ax = 0; first started update: **SE 0x20**; timer >= 0.5 s -> idle 1 | FAITHFUL (built 2026-11-10) | `_run` "strike" |
| start | `0x8313cce0` ground updates | command up, back, down, forward, Y; 15 MP | FAITHFUL | `BelmontCommands` |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 15 MP, art 5 owned, ground only. Godot matches.
- [x] 3. Cast state: state 0x26: wind-up anim 0xe0 OPD 62 (30 t) standing; at its end the dash: 400 px/s; 0.1335 s later anim 0xe2 OPD 69 and the 1500 brake (vx 0 after a further 0.2667 s); idle 0.5 s after the dash start. Floor gone at any time -> fall. Godot matches (windup 0.5 s, dash_time, total).
- [x] 4. Spawn: none (DLL state). Host object: dust.
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: OPD 62 / 69 have no box 1; `obj+0x27d` = 1 (dash start .. 0.2669 s) adds a second body box (host `0x8244a450` box index 1; shape = the default body rect, **CONFIRMED 2026-12-13**: `0x8244a450` builds box 0 = the hurt body (flags `0x80000008`) and box 1 = the attack box (flags `| 4`, element bits, `| 0x20000` when knock < 0) from the player body rect — origin `obj+0x8d4` / `+0x8d8` expanded by the four extents `+0x980` / `+0x984` / `+0x988` / `+0x98c`; the count is bumped from 1 to 2 by DLL vt+0x1e4, which reports `obj+0x27d`, so the dash's boxless OPD falls to that default body rect); flags `| 4`, element `o0c` 1 -> 0x20, `o08` -250 -> 0x20000, re-hit 30 f. Rule 9: same player attack region as the lash (enemies, candles, walls, switches, breakable shots). Godot `art_boxes` "strike".
- [x] 7. Damage: `int(150 % x max hand ATK)`.
- [x] 8. Effects and draw: dust kind 2 at 0.1335 s into the dash (fix 2); no trail (no event 1 in this state). Built 2026-11-10 (M2/22 build session). **`obj+0x2c` read 2026-11-27 (CONFIRMED): the body is hidden for the first 0.1335 s of the dash** (section "Body hidden"); the old "INFERRED anim hold on the wind-up's last frame" was wrong. Built 2026-11-27 (SS-H1): `body_hidden` is set at the dash start and cleared at 0.1335 s, in `_abort` and in `_finish`.
- [x] 9. Sounds: SE 0x20 `SE_PL_MARIA_RECALL` at the **dash start**, not at the Enter (fix 1); no voice (correct the "voice art 5" comment). Built 2026-11-10 (M2/22 build session).
- [x] 10. Edge cases: invulnerable from the dash start to 0.2669 s (none during the wind-up); hurt / death / petrify through `0x8313bd08` also in the wind-up; floor gone -> fall.
- [x] 11. Docs: FACTS.md art lines; `obj+0x2c` in roadmap M2/22.
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `sonicstrike` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Sonic Strike (SE 0x20 only at the dash start, dust kind 2 at the anim switch, no trail)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    Both settled 2026-12-13 (M8/05 C.3) by reading Xenon (not from the names-only index): (1) **state slot 2 = the anim-end callback that starts the dash — CONFIRMED**: the sonic-strike state vtable `0x83123484` reads slot 0 (+0x0) = Enter `0x83133420`, slot 1 (+0x4) = Update `0x831334c8`, slot 2 (+0x8) = `0x831336c0` (the dash starter: sets `+0x2c` = 1, invuln vt+0x218(1), `+0x27d` = 1, vx 400, started `+0x14` = 1); shipped: dash starts when anim 0xe0 ends (phase 0 -> 1, vx 400, SE 0x20, body hidden). (2) **The second body box (`+0x27d`) shape = the default body rect — CONFIRMED**: `0x8244a450` box 1 is built from the body rect (origin `+0x8d4` / `+0x8d8` + extents `+0x980`..`+0x98c`); shipped: default body rect. Other tags in the doc (`obj+0x2c`, hidden body) are already CONFIRMED.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin `JonathanAction_SonicAttack` = Jonathan's state 0x26 (wind-up, dash, afterimage / dust, hidden-body window). No shot or effect class: the move spawns none (item 4); `Wp_SonicBlade` in the EBOOT is the unrelated Sonic Blade weapon, not this art. Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only (class name and vtable slot layout in `vtables.tsv`); the PS3 symbol index carries no data tables, so no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    The demo (names only) could not settle either; both were settled instead by reading the Xenon routines 2026-12-13 (M8/05 C.3): state-slot role from the vtable dump of `0x83123484` (slots Enter / Update / anim-end = `0x83133420` / `0x831334c8` / `0x831336c0`), box shape from `0x8244a450` (box 1 = the body rect). Both now CONFIRMED above; FACTS.md line 206 already carried the box geometry as CONFIRMED. No invented fix; behaviour correct as shipped.

### Body hidden in the first 0.1335 s of the dash (read 2026-11-27, Opus; CONFIRMED)
- The wind-up end `0x831336c0` loads the owner (`lwz r11, 4(r3)` = state object `+4` = the player DLL object) and stores 1 to **player `+0x2c`** (`0x831336fc`); the dash update clears it at timer >= 0.1335 s (`0x83133548`, the same block that sets anim 0xe2); the DLL state-change reset `0x831369cc` clears it for every new state except 0x20 (so a hurt, a fall or the 0.5 s end in the window also clears it).
- Jonathan's vt+0x3b4 (`0x831360f8`) = `lbz r3, 0x2c(r3)`, the setter vt+0x3b0 (`0x831360f0`) `stb r4, 0x2c(r3)`: the same pair as Alucard (`0x83018208`) and Soma (`0x830a6198`). The host readers are character-agnostic (they call through the player's DLL vtable): the player draw `0x824476b8` places and draws the body sprite only while vt+0x3b4 is 0 (and `+0x72` is 0); the damage path `0x8244bf10` returns -1 (no damage); `0x82449450` (Puppet Master owner gate etc.), `0x82448a58`, `0x8244ce88`, `0x8244fff8`, `0x82450708`, `0x82452f48` (Cape fade) and the art-trail gate `0x82464e20` return early while it is set (art/weapon-art-alucard.md row 6 "Body hidden" has the list).
- So Jonathan **vanishes** at the dash start and reappears in anim 0xe2 at 0.1335 s, about 53 px further (400 px/s x 0.1335 s), with the dust puffs; the second body box (`+0x27d`) hits through the whole hidden part ("hits anything between his start and stop points", guide). The invulnerability (vt+0x218, to 0.2669 s) already covers the window, so the no-damage half changes nothing here.
- Scan 2026-11-27 (`li rX, 1` + `stb rX, 0x2c(r)` in the Jonathan / Richter / Julius / Simon / Charlotte / Maria / Shanoa / Yoko / Soma / Alucard DLLs): Sonic Strike is the **only** DLL state that sets player `+0x2c`; Alucard's state 0x27 for art row 6 also sets it (weapon-art-alucard.md row 6; not caught by this load pattern) and the Iron Maiden gimmick `0x823944b8` calls the setter vt+0x3b0 (1 / 0, player inside the maiden; not an attack). The other Jonathan `stb 0x2c` hits are the state-object field (`0x831318a0`, base r31 = the state) or zero stores.

### Sonnet fix list (read 2026-11-27)
1. [x] (built 2026-11-27, `belmont_arts_fx_test`) **SS-H1** `BelmontArts` row "strike" (Sonic Strike, Jonathan): set `p.body_hidden = true` when phase 0 -> 1 (the dash start, together with vx / SE 0x20) and `false` when phase 1 -> 2 (0.1335 s, with `_anim(anim2)` and `_dust(2)`); also `false` in `_abort` and `_finish` (the DLL state-change reset clears it on every exit). `Player.body_hidden` already hides the sprite and blocks damage (`player_damage.gd`). Test (extend `belmont_arts_fx_test.gd`): during the wind-up the sprite is visible; one tick after the dash start `body_hidden` is true and the sprite hidden; after 0.1335 s visible again in anim 0xe2; a hurt in the window leaves it visible. Render `belmont_arts_render.gd` `sonicstrike`: the frames inside the window show no body (dust and nothing else).

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **SE time**: row 5: play SE 0x20 when phase 0 -> 1 (the dash start), not in `_enter` (set the row's `"se"` to -1 and add `"dash_se": 0x20`).
2. **Dust**: `PlayerDust` kind 2 (count 4, interval 0.03, alpha 0.7) when the dash switches to anim 0xe2 (phase 1 -> 2).
3. Comment in `jonathan_arts.gd`: "SE 0x20, voice art 5" -> "SE 0x20 at the dash start, no voice".

# Tackle (martial art 1)

Kind: art. Used by: [Richter](../../characters/richter.md).
Migrated 2026-11-01 from `docs/RICHTER.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Element `o0c` | Re-hit `o26` | `o08` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|---|---|
| 1 | Tackle | 15 | 175 | 1 | 20 f | -300 | command up, back, down, forward, Y | 0x25 |

| Art | Motion | Invulnerable (vt+0x218) | Ends | SE id |
|---|---|---|---|---|
| Tackle 0x25 | anim 0xd9 OPD 34 `COMMAND0` (61 t); **vx 300 forward, ax -500**, vy 0, gravity 0 (also in the air: a level dash); after **0.5 s** the brake becomes x1.2 (-600) and the invulnerability ends; vx stops at 0 (no reversal); after 0.5 s with no floor -> fall 0xf | 0 .. 0.5 s | anim end -> idle 1 | 0x18 `SE_SW_BOOMERANG` (+ voice variant 0x1e, `obj+0x320`) |

| Art | Frames with box 1 |
|---|---|
| Tackle `COMMAND0` | frames 146..150 (ticks 3..16, the spin): **-19,-42 44x43** |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllRichter `re/dllRichter_decompiled.c` + `_scratch/mx/Richter.pe` (base 0x83360000), host effects from `re/xe_decompiled.c`. `[~]` = read from the exe, Godot still differs (see "Godot fix list").

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| state vt `0x83363400` +0 Enter | `0x833738a8` | anim 0xd9; crouch posture 1 -> 0 (stands up); in the air (posture 2 / 3) sets the once flag `obj+0x349`; v = (300 forward, 0), a = (-500 forward, 0), gravity 0; phase `+0x14` = 0; invulnerable on (vt+0x218(1)); event 1 on (trail); voice 0x1e written always (`0x8337cc88`, no 30 % roll); SE 0x18 | FAITHFUL (built 2026-11-10) | `BelmontArts._enter` (row "dash") |
| +4 Update | `0x83373a08` | hurt dispatch `0x8337ba00`; vx x ax > 0 -> vx = ax = 0; phase 0: at state time `obj+0x238` >= 0.5 s -> phase 1, invulnerable off, ax x 1.2; phase 1: floor gone (`0x8337bb50`: `obj+0x3c` == 0 -> fall 0xf) -> `obj+0x256` = (`obj+0x2d4` == 0) (air jump spent) + event 1 off | FAITHFUL except the air-jump flag | `BelmontArts._run` "dash" |
| +8 anim end | `0x83373b18` | ChangeState(1) idle + event 1 off | FAITHFUL | `_run` (`t >= anim_s`) |
| shared helpers | `0x8337ba00` hurt dispatch, `0x8337bb50` floor check, `0x8337be98` event push, `0x8337cd90` SE push, `0x8337cc88` voice | see Spin Kick doc | | `PlayerDamage`, `_step` |
| start | `0x8337c9d8` buffered command take (via `0x833716f8` from the jump / fall updates while `obj+0x349` == 0) | command up, back, down, forward, Y; MP 15 paid | FAITHFUL | `BelmontArts.can_start`, `BelmontCommands` |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 15 MP (`o22`, paid by `0x8337c9d8`: controlled `obj+0x22c` == 1, not busy vt+0xa8, room to stand `obj+0x254`, MP >= `obj+0x178`, art owned); from the ground updates and, while `obj+0x349` == 0, from the jump / fall updates; an air Tackle sets `obj+0x349` (cleared each frame on the ground, `0x83371358`). Godot matches (`air_flag` / `sets_flag` "cmd", `flag_air_only`).
- [x] 3. Cast state: state 0x25, anim 0xd9 OPD 34 `COMMAND0` (61 t); level dash 300 px/s braked by 500 px/s^2 (x1.2 = 600 after 0.5 s), no gravity, vx stops at 0; floor gone after 0.5 s -> fall (sets the air-jump-spent flag); anim end -> idle. Godot misses the air-jump flag (fix 1). Built 2026-11-10 (M2/22 build session).
- [x] 4. Spawn: none; the art is a DLL state of the player (Enter / Update spawn no attack object). The only host objects are the event-1 trail (step 8).
- [x] 5. Object state machine: n/a (no object); the state's own phases are step 3.
- [x] 6. Boxes: box 1 of the body frame (OPD 34 frames 146..150, ticks 3..16: -19,-42 44 x 43) through the host player box pass `0x8244a450` (attack box, flags `| 4` body attack, element `o0c` 1 -> 0x20, `o08` -300 -> 0x20000), re-hit `o26` 20 f / 59.94. Rule 9: the art box is the same player attack region as the lash, so it hits enemies, candles, breakable walls, attack switches and breakable enemy shots (flag bit 3) like the whip. Godot: `art_boxes` + `CharacterAttack._apply_boxes` (walks `stage.bones`). A hit also sets the host "hit something" flag `obj+0x27c` (`0x8244b258`: attack flag 4 vs target flags & 0x18), which the Tackle does not read.
- [x] 7. Damage: `int(175 % x max(ATK X hand, ATK Y hand))` (`0x82451758`; no boots term), element / knock-back flags as step 6. Godot `art_damage` / `art_flags`.
- [x] 8. Effects and draw: event 1 = body afterimage trail (life 0.4, interval 0.1, tint 0x0000ff00 = fades toward blue; gate open), on at the Enter, off at the end (EFFECTS.md "Player DLL effect events"). No dust. Both facings = sprite mirror. Godot: trail built (fix 2, `BelmontArts._trail_on` + `AfterimageTrail`). Built 2026-11-10 (M2/22 build session).
- [x] 9. Sounds: SE 0x18 `SE_SW_BOOMERANG` at the Enter; voice variant 0x1e `VX_RIC_WAZA11` written every Tackle (no roll). Godot plays both.
- [x] 10. Edge cases: hurt dispatch `0x8337ba00` every frame: dead flag (`physics+0x134`) -> 0x1f; a pending hit (`obj+0x2b4`) -> 0x1a / 0x1b / 0x1c / 0x1d by type, 0xb / 0xc -> petrify 0x1e; inside 0 .. 0.5 s the host refuses hits (vt+0x218 byte `obj+0x2b8`). No co-op branch in the state (puppets skip the voice write via vt+0xa8). Godot: `PlayerDamage` + `invulnerable()`.
- [x] 11. Docs: values in the tables above and FACTS.md (Richter arts line); open items in roadmap M2/22 (trail gate `+0x4c`).
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `tackle` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (tackle (richter section: air Tackle, trail blue 0.4/0.1 with ghosts, ends into the fall with the air jump spent, trail stopped; owner removal frees trail + dust)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc; all values read from the exe (Xenon-CONFIRMED).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin `RichterAction_Tackle` = Richter's tackle state. Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only (class name and vtable slot layout in `vtables.tsv`); the PS3 symbol index carries no data tables, so no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    No INFERRED item to settle; FACTS.md unchanged.

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Air-jump flag**: when the Tackle ends into the fall (phase 1, no floor), set `player.air_jump_used = true` (exe `obj+0x256 = (obj+0x2d4 == 0)`; `obj+0x2d4` = unlimited air jumps, Godot has none -> always true). `BelmontArts._finish` needs a per-row "spend_air_jump" key (Tackle, Uppercut, Spin Kick, Danger Knee: yes; Somersault, Sliding Kick, Omnia Vanitas: no).
2. **Event-1 afterimage trail** (shared, all arts): at `_enter` start an `AfterimageTrail` on the player body (`start(0.4, 1.0, 0.1)`, tint 0x0000ff00: ghost colour = (r f, g f, b, a f)), record the body frame every update, `stop()` at `_finish` / hurt. Gate (`player+0x2c` sprite `+0x4c == 1.0` blocks it) unread: build it behind a flag `ART_TRAIL` default on and ask V (main session question) whether arts leave a blue afterimage.

## Also from JONATHAN: Richter (migrated 2026-11-01, verbatim)
## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 1 | Tackle | 15 | 175 | Richter | | |

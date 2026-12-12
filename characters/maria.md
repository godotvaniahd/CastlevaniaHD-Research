# Maria Renard (dllMaria, DLC pack 12, char id 9)

> Layout (V 2026-11-01, M2/22): character doc; every attack has its own doc under attacks/. Attack facts were copied to the attack docs; bullets that belong to exactly one attack were moved there and left a pointer, tables and shared sections stay here.

## Playable character checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the character's DLL class and its states, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Section "Routines table"** (2026-11-01: word + constant-set compare of every state slot vs dllYoko, class vtable slot by slot; new exe work: RB wrapper Updates, look-up 3.42, vt+0x25c -21, vt+0x268, vt+0x46c Hymn air gate, voice bank + cue table).
- [x] 2. Stats and growth: base stats, level / EXP curve, HP / MP, equipment slots and rules, starting gear, difficulty and N-player scaling. **Section "Stats and growth"** (`player_maria.def` record + `maria.tres`).
- [x] 3. Ground movement: walk, run, backdash, crouch, slide, stairs / slopes, ledge behaviour, speeds and accelerations, collision box per stance. **Section "Movement"** (shared core + RB-try wrappers; **slide SE 5 bug fixed**; slide slow-phase anim 0x1b and inherited shared gaps named there).
- [x] 4. Air movement: jump (variable height), double jump / glide, fall, kick / dive, landing, air control, one-way floors. **Section "Movement"** (dive kick allowed, vt+0x258 = 1; no glide).
- [x] 5. Defence: guard / shield, invulnerability windows, hurt reaction, knockback, ailments (poison, curse, petrify, freeze, stun), recovery. CLOSED 2026-11-22 (AIL-1..6 built: room-to-stand test 0x82455910, landing roll <=, death / revive reset, Glasya bubble + ghost head flags, Co-op partner frees the stone; `player_ailments_ail_test`; the online ailment sync is M5). Notes: **section "Body ..."** (no guard / shield, RB = Xuan Wu (attack doc), hurt states shared; player ailments built 2026-11-02 ([PLAYER_AILMENTS.md](../PLAYER_AILMENTS.md); status look, apply text, stone dust and anim freeze built 2026-11-15 / 2026-11-22 (AT-P1-4); the rest still listed in M2/23 "Player ailments"; freeze / stun do not exist in the exe); her state 0x1d (Persephone's vacuum) read and built 2026-11-15 (`Player._vacuum_step`)).
- [x] 6. Death and revive: death state, game over, co-op revive, respawn point. **Section "Body ..."** (audit + `maria_char_test`).
- [x] 7. Interactions: doors, chests, switches, fountain / Grimoire, items and pickups, shops, ladders, held objects, grabs by enemies. **Section "Body ..."** (no character code beyond 0x1d; shared host systems).
- [x] 8. Draw: every body anim and its id, pivots, palette variants, both facings, afterimages and status looks. **section "Body ..."** (47 anims, map, render; sprite origin -22 checked; colour variants (`C_2PLAY.COL`, 8 CSR) read 2026-11-15 (CHARACTERS.md "Colour variants"); event 0xc = dust, built 2026-11-15 in `Player`; no body trail (ability mask without bit 2)).
- [x] 9. Sounds and voices: every SE / voice id with its trigger. **Section "Body ..."** (DLL cue table read; **Soma-voice bug fixed**: `VX_MAR_` bank converted from DLC pack 12 and exported; slide SE 5; cast SE / voice ids corrected in section 6).
- [x] 10. Camera and HUD hooks: camera targets and limits, gauges, status icons the character drives. **Section "Body ..."** (audit).
- [x] 11. Co-op and edge cases: N players, simultaneous hits, state interrupts, cancel rules. **Section "Body ..."** (audit; vt+0x268 = warp painting pose, vt+0x244 has no caller: CONFIRMED 2026-11-15, CHARACTERS.md "Host slots").
- [x] 12. Docs, render and test: values tagged and in FACTS.md; a render of every anim; a test for each rule. **Done 2026-11-01:** `godot/tests/tools/maria_render.gd` (all 47 OPD anims, both facings, body boxes; checked by eye: feet on the line, box on the body, mirror lines up), `maria_char_test` (record, boxes, sprite origin, dive kick, double jump / slide + SE 5 / back-dash / look-up PROVOC 3.42 s / death / petrify anims, voices), FACTS lines.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - OPD pivot / foot offset (INFERRED to match Richter): shipped at 31 px body.
    - Beast and Hymn host objects: factory case 7 by count (INFERRED): shipped.
    - Bai Hu ground follow and wall probe (INFERRED): shipped; descent probe open (M2/17).
    - Cast point = host position + (0, 5.5) (INFERRED, 2026-10-31): shipped.
    - Qing Long and Bai Hu use the same cast point (INFERRED): shipped.
    - Copies held = beast level (INFERRED): shipped; `o08 / o0a / o0c / o26` meaning open.
    - Doves re-hit second byte and anchor point (INFERRED): shipped as built; open.
    - Hymn off-screen cull and enemy hit (INFERRED): shipped; open.
    - Bai Hu ribbon and Zhu Que trail not built: gap (M2/17).
    - Doves damage ignores the weapon-skill growth: gap (M2/17).
    - Slope slide anim 0x1b at pi/8 (INFERRED): shipped (`Player.slope_slide`).
    - INFERRED `PlayerController_Maria` copy of the Richter-like controller: nothing taken.
    - Shared core gaps (M2/23): not Maria's own.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    - agrees (class overrides): PS3 `DllMaria` (`_ZTV8DllMaria`, 23 own slots incl. dtors; the rest `PlayerDll_DllBase::`) against the Xenon class vtable table ("Routines table"). Slot rule: PS3 slot = Xenon vt/4 + 2 up to vt+0x464; from vt+0x46c the anchors sit at +1 (vt+0x470 anim table = 285, vt+0x47c = 288 `GetKickVoiceID`; Xenon vt+0x468 has no PS3 twin). Names only, INFERRED until the Xenon routine agrees. Anchors: GetID / GetCharacter (145 / 146) = vt+0x23c / 0x240 char id 9; GetName (147) = vt+0x244 (no caller); IsFemale (148) = vt+0x248 / 0x24c (slide SE 5, vacuum gate: `slide_se2`); IsDLC (149); GetDllInfo (153) = vt+0x25c spawn offset -21 (`sprite_origin` (0, -22)); GetOpdFileName (154) = vt+0x260; GetOpdAnimeTable (155 / 285) = vt+0x264 / 0x470; GetOpdPatternNo (156) = vt+0x268 warp pose 0x14 / 0x25; GetDefaultCollision (166) = vt+0x290 body rect -4,-10,4,21 (low -4,7,4,21); IsUseEquipWeaponData (265) = vt+0x41c (weapon sound `rec+2e` gate: Maria never plays the host weapon sound, PLAYER_SYSTEMS.md); GetSoundLoadPath / Label / VoiceStrLabel (276..278) = vt+0x448 / 0x44c / 0x450 `VX_MARIA` + cue table; CheckAttackPosition (284) = vt+0x46c = Hymn refused in the air (`MariaSpells`); GetCleanerDamageVoiceID (287) = vt+0x478 = 0x46 (the doc's row calls it a weapon-sprite draw parameter: stale label; Godot plays it: `Player.VACUUM_VOICE` Maria 0x46). No IsEnableKick override (dive kick allowed, shared `PlayerActionBase_Kick`).
    - agrees (action vtables): all 28 `MariaAction_*` classes map onto the Xenon state table: Stand / Walk(Start, End) / TurnAround / Sit(Start, End) = 1..9, 0x15; BackDash = 6; Sliding = 0xa; Jump* = 0xb..0xe; Fall / FallSmall = 0xf / 0x10; Land* = 0x11..0x14; AttackStand / Sit / Air = 0x17..0x19 (Doves / beasts / Hymn casts); GenbuStand / GenbuAir = RB Xuan Wu 0x25 / 0x27 (xuan-wu.md already settled that PS3 has no sit twin vs Xenon 0x26); GuardianKnuckle = the art state that no DLL path can start (guardian-knuckle.md); Pose = host-driven poses (INFERRED by name). No Hymn / beast action class: those are host objects (attack docs). 0x1d (vacuum) is the shared `PlayerActionBase_DamageCleaner`.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    - names for the class and the 28 states (Genbu = Xuan Wu, Guardian Knuckle state exists in source), plus the real names of the voice / gate getters. No values: the demo index has no data tables, so the beast / Doves / Hymn numbers stay with their attack docs.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    - OPD pivot / foot offset (INFERRED to match Richter): stays INFERRED; the PS3 `GetDefaultCollision` and the DllInfo spawn offset are the same data the Xenon DLL already gives (CONFIRMED -22 from record +0x10 / vt+0x25c), nothing new.
    - Beast / Hymn host objects, Bai Hu probes, cast point, copies = beast level, Doves re-hit / anchor, Hymn cull, slope slide anim: stay INFERRED; they are cast-object and move values owned by the attack docs (misc-doves, bound / beast docs), with no `DllMaria` override carrying them.
    - Missing Bai Hu ribbon / Zhu Que trail and Doves growth: gaps, not INFERRED values; unchanged (M2/17).
    - INFERRED controller copy and shared-core gaps (M2/23): nothing to settle here.

## Attacks
- [Doves (weapon type 20, Misc): Maria's X cast](../attacks/weapon-type/misc-doves.md) (weapon-type)
- [Qing Long (Maria beast 0)](../attacks/spell/qing-long.md) (spell)
- [Zhu Que (Maria beast 1)](../attacks/spell/zhu-que.md) (spell)
- [Bai Hu (Maria beast 2)](../attacks/spell/bai-hu.md) (spell)
- [Xuan Wu (Maria RB, states 0x25 / 0x26 / 0x27)](../attacks/spell/xuan-wu.md) (spell)
- [Guardian Knuckle (martial art 3)](../attacks/art/guardian-knuckle.md) (art; owner Maria per the arts table, no Maria-specific section yet)
- [Hymn (Maria beast row 4)](../attacks/spell/hymn.md) (spell)

RE inventory of what the game does for Maria: her DLL (states, the Doves cast, the beast casts, the RB state), the data rows (Doves, the five beast records)
and the host objects (traced 2026-10-29, sections 2, 3 and 3b). RE inventory plus the Godot kit (section 9; build plan: roadmap M2/17). Source: `dllMaria.dll` (package 12,
`_scratch/rebuild/dlcpk/07/data/player`, unpatched DLC DLL, base 0x83480000), decompiled 2026-10-28 with `tools/ghidra/decomp_player_dll.bat Maria
_scratch\rebuild\dlcpk\07\data\player\dllMaria.dll 83484000 c78 834a0440 834a0490` to `re/dllMaria_decompiled.c` (520 functions); constants read from the PE
image (`tools/xex_extract.mjs`, `tools/ghidra/ppcd.py`, address = base + file offset). Host side: `re/xe_decompiled.c` (patched exe). Data: `player_maria.def`
(DLC_CHARACTERS.md), `weaponset` row 77, `beast4set.dat`, `godot/assets/players/2p_0` (OPD), `animmap.json` key `Maria`, `fx/weapon/wp/wpa5`. Anim ids are DLL ids;
`OPD n` = anim n of `p_2p_0.opd` through the anim map (table `0x83482180`). Facing: `obj+0x250 == 0` = right. Values px/s, "t" = ticks of 1/60 s. Tags per METHOD.md.

## 1. Object, movement, state table (CONFIRMED)
- Object 0x348 bytes (factory `0x83490000`, as Soma / Charlotte / Shanoa); the state list `0x834900f8` creates states **1..0x27 and 0x35**
  (Charlotte's set: 0x25 / 0x26 / 0x27 exist, **no 0x28+**). Character id **9** (vt+0x240 `0x83491218` = `li r3, 9`).
- **Movement = the shared core.** Of 520 functions only 33 differ from every other player DLL (by normalized decompile text): the state list, the six
  attack Enters / Updates (0x17 / 0x18 / 0x19), the RB states (0x26 and neighbours), the body rect and a handful of one-line state stubs. A float-pool
  comparison over all shared functions (Charlotte, Jonathan, Soma, Richter as references) finds **one** differing value: state 0x21 Enter (`0x83492490`,
  the up-held look state, CHARACTER_PHYSICS.md 5) stores **3.42** in the helper field `+0x14` where Charlotte stores 5.65 (the delay before the PROVOC voice 0xe, CONFIRMED 2026-11-01, routines table). The
  back-dash Enter `0x8349bae8` is unique only by its sound / effect pushes; its numbers are the core's (-3 x 90 x (1 + 0.01 B), 9 x 90 brake, 0.4 s;
  `0x834820a8 / ac / b8` = -3 / 9 / 0.4). So walk, jump, double jump, slide, back-dash, landings = CHARACTER_PHYSICS.md. No commands, no martial arts, no
  guard, no held whip: the base ctor (`0x834927a8`) leaves `obj+0x210` (ability bits) and the command table `+0x14c..` at 0; the Create adds only the vtable.
  (Her base record has no RB martial art; RB holds Xuan Wu, section 4.)
- **Body rect** (vt+0x290 `0x83491378`, x1, y1, x2, y2): standing **-4, -10, 4, 21**, low posture (`obj+0x134 == 1`, crouch / slide) **-4, 7, 4, 21**. As Richter and
  Alucard the host position is **above the feet** (here **22 px**, y2 = 21), so from the feet: standing `Rect2(-4, -32, 8, 31)`, crouch `Rect2(-4, -15, 8, 14)`.
  She is the shortest player (31 px; Soma 39, Richter 43). The OPD pivot / foot offset was not measured (INFERRED to match, as for Richter, richter.md 2).
- vt+0x3ac `0x834950b8` returns 1 (one weapon OPD set per weapon, CONFIRMED); vt+0x414 (stroke pick) `0x83495500` returns 0.

| State | What | Enter / Update / end |
|---|---|---|
| 1..0x16, 0x1a..0x24, 0x35 | shared core | |
| 0x17 / 0x18 / 0x19 | **Doves cast** stand / crouch / air; beast and Hymn casts (kinds 2..5) | `0x834914d8`/`0x834915d0`/`0x83491678`; `0x83491690`/`0x834917d8`/`0x834917f0`; `0x834917f8`/`0x834918e0`/`0x834918f8` |
| 0x25 / 0x26 / 0x27 | **RB (Xuan Wu)** stand / crouch / air | `0x83492060`/`0x83492110`/`0x83492188`; `0x83491c40`/`0x83491d28`; `0x83491e78`/`0x83491f50` |

## 2. The Doves cast (X button; states 0x17 / 0x18 / 0x19) - CONFIRMED code
(Moved verbatim to [attacks/weapon-type/misc-doves.md](../attacks/weapon-type/misc-doves.md).)
## 3. Beast and Hymn casts (B slots; kinds 2..5) - CONFIRMED code, host objects INFERRED
- Cast gate and MP: as Charlotte (charlotte.md 3): the host request `0x82450c88` builds `(kind, local row, item category, ...)`, checks MP >= the record's `o24` and calls the
  DLL gate `vt+0x1c0`, then pays. Slots 8..11 = B, Up+B, Side+B, Down+B. `obj+0x138` = the beast row **0 Qing Long, 1 Zhu Que, 2 Bai Hu, 3 Xuan Wu, 4 Hymn**.
- **Beasts (row != 4)**: stand Enter `0x834914d8` (kinds 2..5) plays **0xef -> OPD 19 `SHOT`** (same frames as the Doves cast, 19 t), air `0x834917f8` **0xf0 -> 19**; pushes
  `(row, type 8, 0, 0)` at the Enter and queues sound cue **0x20** (`0x8349b638`, the cast whoosh / call, a cue of her own bank). Crouch: stand-up rewrite as above.
- **Hymn (row 4)**: stand Enter plays **0xde -> OPD 37 `SING`** (frames ... moved verbatim to [attacks/spell/hymn.md](../attacks/spell/hymn.md).
- **No charge, no held cast** in the DLL: nothing tests B being held. The cast comes out at the Enter (like Charlotte's and Alucard's spells).
- **Host objects** (queue type 8 -> object factory `Function_82487EF8` case 7 = `Function_82488560(id, ...)`, INFERRED by count and by the shared damage function; the DLL type -> factory case map was not found,
  but these five classes are the only ones that register damage category 7 with ids 0, 2, 4): id 0 -> ctor `0x8253b7e0` (**Qing Long**, 0x194 bytes, vtable `0x821efb18`, update `0x8253bc48`), id 1 -> `0x8254a390` (**Zhu Que**, 0x18c,
  vtable `0x821f03d0`), id 2 -> `0x82517698` (**Bai Hu**, 0x180, vtable `0x821ee580`), **id 3 -> returns 0 (no object: Xuan Wu has none, it is the RB state)**, id 4 -> `0x82529510` (**Hymn**, 0x1a4, vtable `0x821ef030`). Decompiled
  2026-10-29 with a Ghidra script on a private copy of `tools_ext/projx` (the class-specific vtable slots have no .pdata entry, the script creates the function first; the next class's table starts 0x98 after a vtable). The damage base ctor
  `0x82534a18(this, sprite, owner, category, id, X, type)` gets (7, 0, 10), (7, 2, 10), (7, 4, 3) for Qing Long / Bai Hu / Hymn and **(1, 1, 10) for Zhu Que's birds = category 1 id 1 = the Axe sub-weapon record** (section 5).
  Slot meanings are the shot base's (jonathan.md 4): +0x14 pre-step (lifetime timer), +0x68 update, +0x6c tile contact, +0x90 solid-object contact, +0x94 enemy hit (empty in Qing Long, Zhu Que and Bai Hu: **they pierce enemies**; the Hymn
  notes override it).
- **Sprites (CONFIRMED strings + refs)**: Qing Long = `p_mws00.opd` anim 0 `RYU` (10 steps, 18 t, box 40 x 48 at (16, 16..24)); Bai Hu = anim 1 `RUN` (4 steps, 20 t, box 24 x 16 from the object point); Zhu Que's bird = anim 3 (frames 17 / 18, 16 t,
  box 16 x 16 centred); Hymn notes = `p_es00.opd` **frames** 7 / 8 / 9 (the static-frame loader `0x82483918`; boxes 8 x 13 / 8 x 13 / 11 x 13). Baked sets exist for all of them.
- **Qing Long (CONFIRMED code, `0x8253b7e0`, `0x8253ba88`, `0x8253bc08`,... moved verbatim to [attacks/spell/qing-long.md](../attacks/spell/qing-long.md).
- **Zhu Que (CONFIRMED structure and thresholds 20 / 100 px (`0x820f8cdc... moved verbatim to [attacks/spell/zhu-que.md](../attacks/spell/zhu-que.md).
- **Bai Hu (CONFIRMED code, ground follow INFERRED; `0x82517698`, `0x825... moved verbatim to [attacks/spell/bai-hu.md](../attacks/spell/bai-hu.md).
- **Hymn (CONFIRMED code; `0x82529510`, `0x82529718`, `0x82529978`, `0x8... moved verbatim to [attacks/spell/hymn.md](../attacks/spell/hymn.md).

## 3b. The Doves object (CONFIRMED code; class `0x82588A88`, vtable `0x821f3510`, Start `0x82588d70`, update `0x82588f40`)
(Moved verbatim to [attacks/weapon-type/misc-doves.md](../attacks/weapon-type/misc-doves.md).)
## 3c. MEASURED from V's Xenia logs (2026-10-29: `maria_zhu2` 5 birds, `maria_hymn3` 7 notes / 2343 lines, `maria_bai3` 2 Bai Hu; `tools/ce/spell_log.py`, `_scratch/maria/`, git-ignored)
Format as yoko.md 3b: one line per object per tick, big-endian floats; x +0x2c, y +0x30, vx +0x44, vy +0x48 (checked: x advances by vx / 60 per tick on every object), life timer +0x170 (s), fade timer +0x174. Player x / y = csv px / py (the feet, y down).
All three logs started 1.0 .. 2.6 s into the objects' lives (scan lag), so the first part of every Zhu Que bird and Bai Hu is not in them.
- **Cast point = HOST position + (0, 5.5) = feet + (0, 5.5 - 22)** (INFERRED 2026-10-31: the logged player y is the host position, which is 22 px above her feet; Godot had fed it as the feet and the beasts spawned inside the floor) (two sources): the Zhu Que cast height field +0x190 is 2335.5 with the player's y 2330 in both casts, x = the player's x (+0x18c); the Hymn notes spawn at y 2319.4 = feet - 10.6 (x = the player's), i.e. the cast point minus the 16 px of the decompile.
  Godot used the body centre (feet - 20.5) for all beasts before; Qing Long and Bai Hu now use the same point (INFERRED: the same host call; Bai Hu's start x = player + 16 matches the first logged tiger to 0.1 px: 948.6 + 120 x 2.473 = 1245.4; the second tiger is 7 px short, 3c).
- **Zhu Que bird (5 birds, 3 casts, both flags)**: state 0 (angle pi -> ... moved verbatim to [attacks/spell/zhu-que.md](../attacks/spell/zhu-que.md).
- **Hymn notes (7 notes)**: **angle = pi x life and speed = 30 + 5 x lif... moved verbatim to [attacks/spell/hymn.md](../attacks/spell/hymn.md).
- **Bai Hu (2 casts, both ended by the 3.0 s timeout)**: speed 120.0 (ty... moved verbatim to [attacks/spell/bai-hu.md](../attacks/spell/bai-hu.md).

## 4. RB: Xuan Wu (states 0x25 / 0x26 / 0x27) - CONFIRMED code, meaning INFERRED
(Moved verbatim to [attacks/spell/xuan-wu.md](../attacks/spell/xuan-wu.md).)

## 5. Data and damage
`beast4set.dat` (BST4, 5 rows x 62 B, header 20 B; fields from `assets/json/beast4set_named.json`), row = `obj+0x138`:

| Row | Beast (global id) | MP o24 | ATK L1 o1c | Max o1e | Re-hit o28 (f) | o08 | o0a | o0c | o26 | Item id |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Qing Long (138) | 10 | 10 | 80 | 30 | -150 | 1 | 17 | 2 | 2211 |
| 1 | Zhu Que (139) | 10 | 11 | 88 | 24 | -150 | 9 | 9 | 2 | 2212 |
| 2 | Bai Hu (140) | 10 | 9 | 72 | 20 | 100 | 1 | 33 | 2 | 2213 |
| 3 | Xuan Wu (141) | 0 | 0 | 0 | 10 | 0 | 1 | 0 | 2 | 2214 (RB) |
| 4 | Hymn (143) | 10 | 8 | 64 | 1 | 50 | 20 | 66 | 5 | 2215 |
- **Damage (CONFIRMED, `0x82533878` categories 6 / 7 + `0x82533608`)**: `d = o1c + (o1e - o1c) x 0.125 x type` (`0x821dc450`), **no weapon-mastery factor** (that applies to categories 0, 2, 8 only),
  then `d + (d / 64 + 0.25) x INT` (`0x821df710` = 1/64, `0x82103a2c` = 0.25; `INT` = `Function_824526D0`, Maria's 6). `type` = level byte 0..8; the level comes from the
  host (INFERRED: copies held, as the dark magic / learning spells, charlotte.md 3; the ctor's last argument is that byte). Re-hit = record `o28` (`0x82533c60`, category 7 reads `+0x28`), in frames
  / 59.94 (INFERRED unit as charlotte.md). The meaning of o08 / o0a / o0c / o26 is open (o0c looks like an element mask: 17 = bits 0 + 4, 9 = 0 + 3, 33 = 0 + 5, 66 = 1 + 6).
- **Zhu Que's damage is the Axe's** (category 1, id 1 in both of its cto... moved verbatim to [attacks/spell/zhu-que.md](../attacks/spell/zhu-que.md).
- Item model: kind 11 ids 2211..2220; Maria's id list (record +0x8c) is 2211, 2212, 2213, 2215 (Hymn) - **no Xuan Wu in the list** though her RB slot holds it (DLC_CHARACTERS.md); start: slots 8..11 = Hymn, Zhu Que,
  Qing Long, Bai Hu, RB Xuan Wu, weapon Doves, Casual Clothes. HP 300, MP 100, STR 5, INT 6, CON 2, MND 6, LCK 8.
  objects (three beasts: no Xuan Wu, no Hymn) whose damage is `INT x (1.0 .. 2.65 by level) x subweapon damage`. That is a **different** damage model (the game's is `o1c..o1e` growth + the INT term),
  so it behaves only loosely alike (three of the five beasts exist; nothing usable). Nothing taken.

## 6. Sounds
Corrected 2026-11-01 (checklist step 9): the DLL has two sound paths (AUDIO.md): `0x8349b638(obj, id)` pushes an **SE id** into the host list `+0x328`, `0x8349b530(obj, v)` writes the **voice variant** `+0x320` (cue name from her table, section "Body ..." step 9). So the beast cast pushes **SE 0x20 `SE_PL_MARIA_RECALL`** (not a voice), the Hymn Enter writes **voice 0x1e `VX_MAR_WAZA11`**; RB enter / land **SE 0x1e5 `SE_PL_GENBU01` / 0x1e7 `SE_PL_GENBU03`**, back-dash **SE 3 `SE_PL_B_DASH`**, slide **SE 5 `SE_PL_SLIDE2`**; Qing Long's object plays host SE **0x1eb `SE_PL_SEIRYU02`**, Bai Hu's 0x1ea `SE_PL_BYAKO01` (id names from the exe id table, `se.json`). The shared hurt / death voices and the state 0x24 table `{0x12..0x19, 0x1b}` index her bank `VX_MARIA` / `VXJ_MARIA` (5 subtitle strings `VX_MAR_SUBTITLE1..5`).

## 7. Open / INFERRED
(Closed 2026-11-15, attack docs: Doves re-hit 20 f and anchor = body-rect bottom (feet - 1); Bai Hu ground probe / slopes / walls read and it has no ribbon; Hymn has no cull; Xuan Wu = 0.5 s invulnerability + half-damage guard holds; Zhu Que trail = afterimages on the flag-1 bird; element / knock fields of every row read. Still open: the DLL type -> factory case map, the beast level source.) Old text: 1. Doves: the re-hit second byte (0xff) and the exact anchor point `0x82448998` (feet vs body centre; Godot uses feet + (0, -24)); the DLL type 1 -> host class map (the object was found through the weapon-id preload, not the queue path). Zhu Que
   path (MEASURED, 3c; the state 1 -> 2 distance is the code's 20), Bai Hu ground probe `0x823c2d80` semantics (slope / step height / wall vanish not captured), the Hymn off-screen cull and enemy hit (neither seen in `maria_hymn3`), the Bai Hu ribbon object.
2. Zhu Que damage source (Axe record vs `beast4set` row 1): the code says Axe; confirm in play.
3. Xuan Wu effect (section 4). 4. Level source of a beast (copies held) and where the host writes `obj+0x2fc` for RB. 5. DLL type 8 -> factory case 7 map. 6. Foot offset of the OPD.

## 8. Build plan (roadmap M2/17)
1. `characters/maria/`: `CharacterDef` from `player_maria.def`; `MariaKit` = `CharacterAttack` (Doves cast: anims 0x49 / 0x4a / 0x4b, push at frame 0, no recovery) + `CharacterSpells` (B slots; beast
   row -> anim 0xef / 0xf0, Hymn 0xde 90 t and air refusal, MP at the press, damage by the formula) + RB skill (0x25 / 0x26 / 0x27: hold pose, release ends, cost `0`, 0.5 s flag window) + body rect with the 22 px offset.
2. Placeholder shots first (like `CharlotteShot`): Doves = a short straight bird (wpa5 sprite), Qing Long = the arc, Zhu Que up, Bai Hu along the floor, Hymn = an area pulse with `es00` sparkles; real damage / cost / timing from the rows. Test `maria_test.gd`.
3. Opus RE (section 7.1 / 7.2) to replace the placeholders, then V checks in play.

## 9. Godot build (2026-10-28, `godot/characters/maria/`, test `maria_test`)
- `MariaKit` = `MariaAttack` (X: hands the press to the cast host, Y disabled, weapon Doves id 128 row 77) + `MariaSpells` (CharacterSpells: Doves kind 0 and the B slots from the `beast4set` rows, ids 2211..2215, row = id - 2211) + `MariaXuanWu` (RB, input action `guardian`). Registry id 9, START_EQUIPMENT `Maria` (hand Doves 128, clothes 747, slots 8..11 Hymn / Zhu Que / Qing Long / Bai Hu, RB 2214), solo-lobby row, HUD face from `face_id` (g_face08). `beast4set_named` is now copied by `rebuild_assets.mjs`.
- Real data: anim map poses (Doves 0x49 / 0x4a / 0x4b, beasts 0xef / 0xf0, Hymn 0xde, RB 0xd9 / 0xea / 0xeb), body rect (22 px offset), stats, cost / damage / re-hit from `beast4set`, Hymn refused in the air (no MP paid), cast pushed at the Enter.
- **Shots (2026-10-29, real objects of sections 3 / 3b)**: `MariaShot` is now the base (BelmontShot); `MariaDoves`, `MariaQingLong`, `MariaZhuQue` (two birds per cast), `MariaBaiHu`, `MariaHymn` + `MariaHymnNote` implement the traced paths, lifetimes, boxes (OPD frame
  boxes), pierce / vanish rules, sounds 0x1eb / 0x1ea and the sprites (wpa5 / mws00 / es00). Zhu Que uses the Axe record for damage and re-hit; the Hymn cast state lasts 4.727 s and a jump press cancels it.
- **Still INFERRED / gaps (roadmap M2/17):** Doves re-hit second byte and anchor point; Bai Hu ground follow / wall (a descent is in the log, the probe is INFERRED); Hymn off-screen cull and enemy hit; Bai Hu's ribbon and Zhu Que's trail visuals not built; Doves damage ignores the weapon-skill growth; a crouch cast of a beast
  does not rewrite into the stand state; Xuan Wu's 0.5 s window is treated as protection (the DLL only sets a flag), the stand state plays its 44 t anim to the end, crouch / air hold until RB is released; beast levels = copies held (as Yoko); the SING anim plays once (the game loops it for the 4.7 s);
  cast sounds SE 0x20 `SE_PL_MARIA_RECALL` (beasts) / voice 0x1e `VX_MAR_WAZA11` (Hymn) are not played (section 6; attack checklist, roadmap M2/22).
- Hymn notes: V-OBSERVED in Xenia (2026-10-29): the notes disappear on hitting a wall; **MEASURED in `maria_hymn3` (3c)**: stop in the tick the probe enters the wall tile, then a 0.5 s fade (alpha -2 / s, scale +0.5 / s).
- Bai Hu: V-OBSERVED in Xenia (2026-10-29): it disappears when it hits a wall (3 casts on a slope, 1 into a wall); `maria_bai3` only caught 2 tigers (the end of their run, by the timeout), the wall hit is still unmeasured (roadmap Questions for V).

## Sonnet fix list (attacks, 2026-11-21)
From the closing pass 2026-11-21 (Opus; exe addresses in [bai-hu.md](../attacks/spell/bai-hu.md) and [qing-long.md](../attacks/spell/qing-long.md)).
1. [x] **M-P1 (built 2026-11-21: `BelmontShot.use_pivot`, on in every `MariaShot` subclass `_init`; other sets untouched; `maria_fix_test`)** OPD frame pivot** `godot/characters/belmont/attacks/belmont_shot.gd` `set_frame` (or a `MariaShot` override): subtract the frame's `px` / `py` from the sprite position and the box (mirrored: box x = px - bx - bw, sprite likewise), as the exe draw `0x823d5008` and box getter `0x823d34e0` (shot box walk `0x824844b8`). Affects Bai Hu (P_CAT pivot (13, 16)) and Qing Long (RYU (33, 42)); Zhu Que / Hymn / Doves have (0, 0). A zero pivot is a no-op, but check the Belmont subweapon OPDs for non-zero pivots before changing the shared base. Test: Bai Hu box = point + (-13, -16, 24, 16) right / (-11, -16, 24, 16) left; Qing Long box = point + (-17, -26, 40, 48) / (-23, -26, 40, 48).
2. [x] **BH-T2** (built 2026-11-21, `maria_fix_test`) `godot/characters/maria/attacks/maria_bai_hu.gd` `_on_tile`: wall test only when `(t & 1) == 0 and (t & 0x20) == 0` (exe `0x82517d50`); solid 0x03 and every other tile -> state 1, vy 4, vx full speed. Answers the 2026-11-16 QUESTION in bai-hu.md.
3. [x] **BH-G2** (built 2026-11-21, `maria_fix_test`; the 1 px wobble on flat floor seen in the render) same file, with M-P1: ground probe `floor_ofs` at the object point (no +12 dir / +16), tile probe `probe = Vector2(12 * dir, 0)`, remove the state-0 `_feet_solid` landing snap and `BOX_H` (landing = `_on_tile`). Test on flat / slope / 16 px step / wall: the run ends at a 16 px step or a wall, climbs < 16 px, wobbles on flat floor.

## Sonnet fix list (attacks, 2026-11-22)
From the Opus pass 2026-11-22 (docs only; [xuan-wu.md](../attacks/spell/xuan-wu.md) "Press cost = 0", host path in [bound-spells.md](../attacks/spell/bound-spells.md) "Host caller of vt+0x22c"; CONFIRMED).
1. [x] (built 2026-11-22, `ch_ma_p1_test`) **MA-P1-1 Xuan Wu cost comment** (`godot/characters/maria/attacks/maria_xuan_wu.gd` header line 2, `var cost`): the press cost is **0, CONFIRMED** (dllMaria never calls vt+0x22c; the host init `0x82445d78` writes `0x823ca298(0, 0)` = 0); the record o24 is not read for it. Value unchanged (`personal_skill_cost` default 0 in `maria.tres`); comment only. While there, the header's "what it does is not known (OPEN, V question)" for vt+0x218 is stale (closed 2026-11-15: invulnerability, xuan-wu.md): reword.

## Routines table (checklist step 1, 2026-11-01)
Method: unpatched DLC `dllMaria.dll` (`_scratch/mx/Maria.pe`, base 0x83480000) against **dllYoko** (`_scratch/mx/Yoko.pe`, base 0x833f0000: same DLC compiler, finished in yoko.md) with the Yoko session scripts (word compare after following 4-word stubs; per state slot the set of float / double constants and `li` immediates reached through `bl` calls, depth 12). State list from the init `0x834900f8` (`p[0x17 + state]`; 0x24 / 0x35 read by hand: objects `0x83483930` / `0x83483944`), class vtable **`0x83482ca8`**, object 0x348 bytes (factory `0x83490000`). Result: **no state slot reaches a float that Yoko's lacks** except state 0x21's **3.42** (the "Maria-only" -3 / 0.4 / 9 / 0.01 are the function-end heuristic running past her voice-push helper `0x8349b6b8`, as yoko.md found). Differences in text are register allocation, plus one Maria-only wrapper: **every ground and jump Update (states 1..9, 0xb..0xf, 0x11..0x15 and the back-dash) is a short Maria function that calls the shared Update and then the RB start `0x8349b148(0x26 / 0x27)`** (Xuan Wu, [xuan-wu.md](../attacks/spell/xuan-wu.md): the `li 38 / 39` the value compare shows).

| State | Enter / Update / slot 2 | What | Status | Godot |
|---|---|---|---|---|
| 1, 5, 8 | `8349e198/834925e8/8349e4b8`, `8349e578/83492648/8349e770`, `8349dda0/83492538/8349e008` | idle, turn, walk family (Update = shared + RB try 0x26) | FAITHFUL (shared) | `Player._physics_process` ground branch |
| 2, 3, 4, 7, 9, 0x15 | `8349e948/83492750`, `8349ebc8/834926a0`, `8349ed78/834926f8`, `8349db98/834924e0`, `8349e0c8/83492590`, `8349eb18/83492750` | stand / crouch transitions, crouch walk | FAITHFUL (shared) | `Player` crouch / posture |
| 6 | `8349bae8/83491900/8349be68` | back-dash (anim 0x2a, SE 3; core values -3 x 90 x (1 + 0.01 B), brake 9 x 90, 0.4 s) | FAITHFUL (shared) | `Player` dash |
| 0xa | `83491958/83491a10/8349c168` | slide: Enter inlines anim 0x18 and calls the helper `0x8349beb8` (SE **5** if vt+0x248, dust event 0xc); Update 0x18, or **0x1b** while `obj+0x50` is past -+`0x83482c88` (0.125) x `obj+0x2c8` toward the facing (floor angle, corrected 2026-11-02) | FAITHFUL except the 0x1b slope anim (fixed 2026-11-01: SE 5) | `Player` slide, `CharacterDef.slide_se2` |
| 0xb..0xe | `8349ca58/83492200`, `8349ce68/834922b8`, `8349c7c0/83492250`, `8349d070/83492308` (slot 2 `8349d1a0`) | jump, double jump, damped rise, cut (Update = RB try 0x27, else shared) | FAITHFUL (shared) | `Player._air` |
| 0xf | `8349c470/83491b90/8349c708` | fall (+ RB try 0x27) | FAITHFUL (shared) | `Air.FALL` |
| 0x11..0x14 | `8349d320`, `8349d3e8`, `8349d550`, `8349d808` (Updates `83492388`, `83492388`, `834923e0`, `83492438`) | landings | FAITHFUL (shared) | `Player._land` |
| 0x16 | `83497498/834976a0` | dive kick (vt+0x258 = 1: allowed) | FAITHFUL (shared) | `CharacterDef.dive_kick` (default true) |
| 0x17 / 0x18 / 0x19 | `834914d8/834915d0/83491678`, `83491690/83499f98/8349a098`, `834917f8/834998c0/83499980` | **Maria's own**: Doves / beast / Hymn casts | attack docs | `MariaAttack`, `MariaSpells` |
| 0x1a, 0x1b, 0x1c | `83497988/83497ae8`, `83497b50/83497c58`, `83497cc0/83497d88` | hurt flinch, types 3/4, knockback hop | FAITHFUL (shared) | `PlayerDamage`, `Player.knockback` |
| **0x1d** | `83497e18/83497ee8` | caught by Persephone's vacuum (vt+0x248 = 1), anim 0xfd; same code as Yoko's / Charlotte's | FAITHFUL (2026-11-15: `Player._vacuum_step`, enemies/pros.md "Suction", `vacuum_catch_test`) | none |
| 0x1e | `83497f88/83498100` | petrify (shared code, anims 0x41 / 0x40) | FAITHFUL (one look) | `PlayerAilments`, `Player.stone` |
| 0x1f | `83498498/83498750/834987f0` | death (anim 0x46) | FAITHFUL (shared) | `Player.die`, `_dead_step` |
| 0x20 | `83498838/83498940` | held by an enemy (anim 0xfc) | FAITHFUL (shared) | `Player.held_by` |
| 0x21 | `83492490/8349dad8` | **look up** (anim 6): the Enter calls the shared helper and overwrites +0x14 with **3.42** (`[0x83482140]`); the Update writes voice 0xe `VX_MAR_PROVOC` once the state time reaches it | FAITHFUL (fixed 2026-11-01: 3.42, was 1.5) | `Player.look_up`, `CharacterDef.look_up_voice_time` |
| 0x22, 0x23 | `83498b30/83498c70`, `83498d88/83498db0` | host-driven states | as the shared core | shared `Player` |
| 0x24 | `83498e50/83499018/83499350` | co-op combo pose (Update voices `{0x12..0x19, 0x1b}`) | NOT BUILT (co-op, shared) | none |
| 0x35 | `83499540/83499628/834997a8` | shared host request state | as the shared core | shared |
| 0x25 / 0x26 / 0x27 | `83492060/83492110/83492188`, `83491c40/83491d28`, `83491e78/83491f50` | **RB Xuan Wu** stand / crouch / air | attack doc | `MariaXuanWu` |

Class vtable `0x83482ca8`, the slots that differ from Yoko's `0x833f2cb0` (every other slot reaches the same code; the stat getters vt+0x2e4..0x308 differ only in their data addresses):

| Slot | Maria | Yoko / Soma | Meaning | Godot |
|---|---|---|---|---|
| vt+0x23c / 0x240 | `li r3, 9` | 8 / 1 | character id | `char_id = 9`, `weapon_char_id = 9` |
| vt+0x244 | `li r3, 8` | 7 / 0 | **no caller** (CONFIRMED 2026-11-15: no `lwz 0x244` -> `mtctr` in the whole exe .text except an enemy net-sync class, none in the DLLs; not the skill kind, which comes from the character record +0x314): dead getter | none needed |
| vt+0x248 / 0x24c | `li r3, 1` | Yoko 1 / Soma 0 | slide SE 5 **and** Persephone's vacuum may catch her (state 0x1d) | `slide_se2 = true` (fixed); vacuum built 2026-11-15 (`Player._vacuum_step`) |
| vt+0x250 / 0x254 | `li r3, 0` | same | | |
| vt+0x258 | `li r3, 1` | Yoko 0 / Soma 1 | dive kick allowed | default `dive_kick` |
| vt+0x25c | writes **-21.0** (`[0x83482c80]`) | Yoko / Soma 1.0, Alucard -24 | spawn offset (host `+0xb20`, alucard.md): the position is **22 px above the feet** (rect y2 = 21) | `sprite_origin = (0, -22)` |
| vt+0x264 / 0x470 | anim table `0x83482180` | own | DLL anim id -> OPD (`animmap.json` "Maria") | `CharacterDef.opd_of` |
| vt+0x268 (idx) | idx 0 -> **0x14**, 1 -> **0x25** | Yoko 0x52 / 0x62 | **warp painting pose** (CONFIRMED 2026-11-15, CHARACTERS.md "Host slots"): two OPD frames of the body sprite; host `0x8244a1c0` (skeleton form: 0x1e / 0x15) -> warpFrame sequence `0x823abb58` state 4 picks idx 1 at rand(0, 100) < 21, the swallowed copy shows that frame after the swirl passes pi/2, state 5 plays voice 0x51 (idx 1) / 0x50 (idx 0) | `CharacterDef.warp_frames` |
| vt+0x290 | `0x83491378` | own | body rect -4,-10,4,21; low -4,7,4,21 (section 1) | `body_box`, `low_box` |
| vt+0x3ac | `li r3, 1` | same | weapon OPD count | doves doc |
| vt+0x448 / 0x450 | `\data\sound\VX_MARIA` / `VXJ_MARIA` (`0x8348202c`) / cue-name table `0x83482a08` (0x72 entries) | own | voice bank, variant -> cue (step 9) | `SePlayer.VOICE_PREFIX["Maria"]` |
| vt+0x45c | `li r3, 0` | Yoko: asks the host for a cast voice | no per-cast host voice (her casts push their own, section 6) | none |
| vt+0x46c | `0x834913f0`: kinds 2..5 with posture (vt+0x28c) not 0 / 1 return **0 for row 4** | Yoko `li r3, 1` | cast gate: **Hymn refused in the air** (CONFIRMED) | `MariaSpells` air refusal |
| vt+0x478 | `li r3, 0x46` | Yoko 0x4a | PS3 `GetCleanerDamageVoiceID` = 0x46, the voice when Persephone's vacuum catches her (built, `Player.VACUUM_VOICE` Maria 0x46); not a draw parameter | doves doc |
| vt+0x480..0x498 | own | own | cast states | attack docs |

## Stats and growth (checklist step 2, 2026-11-01)
- Base record `player_maria.def` (one `player_default.def` record behind `u32 count = 1`, DLC_CHARACTERS.md; CONFIRMED by layout): char id 9, **+0x10 = -22** (the origin height above the feet; her DLL vt+0x25c writes -21, routines table), +0x14..0x1a = 0, 38, **123** (portrait frame), 1, HP 300, MP 100, STR 5, INT 6, CON 2, MND 6, LCK 8, slot bits **0x4ffc**, start gear Doves 128 (slot 0), Casual Clothes 747 (3), beasts Hymn 2215 / Zhu Que 2212 / Qing Long 2211 / Bai Hu 2213 (slots 8..11), **RB Xuan Wu 2214 (slot 12)**; name `Maria`, model `maria/p_2p_0`, kind 2, 4 skill ids 2211 / 2212 / 2213 / 2215 (no Xuan Wu). Godot: `maria.tres`, `ItemCatalog.START_EQUIPMENT["Maria"]`; checked by `maria_test` and `maria_char_test`.
- No EXP / level (GAME_REFERENCE.md "Loot and leveling"); the DLL writes no stat (getters vt+0x2e4..0x308 = the shared code, data addresses only). Growth = beast levels (copies held, INFERRED as yoko.md 3c: same host level read for categories 6..8), Doves weapon mastery (misc-doves.md) and equipment.
- Difficulty and N players: no DLL read; enemy-side scaling only (COMBAT.md `0x82240538`). CONFIRMED (code absence in the DLL).

## Movement (checklist steps 3 and 4, 2026-11-01)
- All movement states reach the shared core's values (routines table): every ground and air value is the Soma audit (PLAYER_PHYSICS.md: jump -290, cut 630, damp 12, double jump -203, landings 200 / 400, fall 480; CHARACTER_PHYSICS.md: back-dash 270 px/s 0.4 s (`0x834820a8 / ac / b8` = -3 / 9 / 0.4), slide 270 / -540 0.6 s; PLAYER_AUDIT.md rows). Godot runs Maria through the same `Player` code. Her only movement-side addition: ground / jump / fall Updates try the RB start (Xuan Wu, attack doc).
- Boxes: standing -4,-10,4,21 and low posture -4,7,4,21 from the DLL origin 22 px above the feet (vt+0x290) = feet-relative `Rect2(-4, -32, 8, 31)` / `Rect2(-4, -15, 8, 14)` (`maria.tres`; the shortest player). Slide box: shared, not read.
- Anims (`animmap.json` "Maria", table `0x83482180`): double jump 0x20, back-dash 0x2a, slide 0x18 (slope anim 0x1b), landings 0x23 / 0x25 / 0x26 / 0x27, look up 6; OPD numbers in `maria_char_test` / the render.
- **Slide SE (bug fixed 2026-11-01):** the slide helper `0x8349beb8` pushes `5 if vt+0x248() else 4`; vt+0x248 = 1 for Maria, so **SE 5 `SE_PL_SLIDE2`**. Godot pushed SE 4; now `maria.tres` `slide_se2 = true`.
- **Slide slope anim (BUILT 2026-11-22, AT-P1-5, `Player.slope_slide`):** the slide Update `0x83491a10` switches the anim to 0x1b while the host float `obj+0x50` is past -+0.125 x `obj+0x2c8` in the facing direction (a floor angle steeper than pi/8 going down, INFERRED; corrected 2026-11-02 from a "|vx| <" reading, characters/soma.md); Godot now switches it too.
- **Dive kick allowed** (vt+0x258 = 1, state 0x16 = the shared code): Godot default `dive_kick = true`. No glide.
- Gaps inherited from the shared core (roadmap M2/23 "Shared"): slide hurt box, half-rate integrator drift, `obj+0x254`, PLAYER_AUDIT.md INFERRED-UNVERIFIED rows.

## Body, death, interactions, draw, sound, HUD, co-op (checklist steps 5..11, 2026-11-01)
- **Defence (5)**: no Guard, no shield; RB is Xuan Wu (states 0x25..0x27, attack doc: a held pose, its 0.5 s flag `obj+0x2bc`). Hurt check and states 0x1a..0x1c reach the shared values (routines table): PLAYER_PHYSICS.md "Hurt reaction dispatch", FACTS "Post-hit invincibility". Godot: `PlayerDamage.take_hit`, `Player.knockback`. **Not built (shared): player ailments** (poison, curse, petrify; petrify 0x1e is the shared code, anim 0x41 / 0x40 = OPD 43 / 42 `STONE0001` / `STONE0000`). **State 0x1d built 2026-11-15** (Persephone's vacuum catches her because vt+0x248 = 1; anim 0xfd = OPD 23; enemies/pros.md, roadmap M4/01).
- **Death (6)**: state 0x1f reaches the shared constants and ids: anim 0x46 = **OPD 25 `DEAD`**, hop -64 with 78.4 gravity, death voice variants 0xb / 0xc = `VX_MAR_OUT1/2` (cue table, CONFIRMED). Godot `Player.die` / `_dead_step`, `SePlayer.death_cue`; `maria_char_test`. Game over / revive / respawn are host-side, the same for everyone (PLAYER_DEATH.md 3, COOP.md).
- **Interactions (7)**: dllMaria has no interaction code of its own beyond state 0x1d; doors, chests, switches, fountain / Grimoire, pickups, shops and grabs are host systems driving the shared states 0x20..0x24 / 0x35 (held by an enemy = 0x20, anim 0xfc = OPD 23, `Player.held_by`). Chest loot uses her character id 9 for the item permission (COOP.md "Chests"); beasts are equipped on the B slots and Xuan Wu on RB slot 12 (EQUIP_RULES.md). Nothing else per character to build.
- **Draw (8)**: 47 OPD anims in `p_2p_0` (`godot/assets/players/2p_0/object.json`); DLL ids reach them through the table `0x83482180` (`animmap.json` "Maria"); both facings = the shared sprite mirror. **Sprite origin CONFIRMED**: record +0x10 = -22 and the DLL rect ends at y2 = 21, so the position is 22 px above the feet (vt+0x25c writes -21 for the spawn placement, alucard.md); Godot `sprite_origin` (0, -22) puts her idle frame's lowest row at feet - 1 = the box bottom (`maria_char_test`), as Soma / Alucard. Render `maria_render.gd` (step 12). Status looks: look up OPD 18 `ITEM_C`, vacuum / held OPD 23 `DAMAGE` (0x1d not built), petrify OPD 42 / 43 (not built), co-op combo OPD 44..46 `gattai_*` (ids 0xec..0xee, state 0x24, not built). **Palette variants (read 2026-11-15, CHARACTERS.md "Colour variants")**: 8 colours = rows 0..7 of the `.col`, picked in the character select / lobby, row 0 during the stone anims 0x40..0x45; `Player.set_variant`. **Event 0xc** (the old "afterimage event") is the dust puff emitter: the shared slide / back-dash / landing dust is built in `Player` (2026-11-15, EFFECTS.md "Player DLL effect events").
- **Sounds and voices (9)**: bank `\data\sound\VX_MARIA` (vt+0x448 `0x83491480`; `VXJ_MARIA` for Japanese, string `0x8348202c`), variant -> cue from the DLL's own table (vt+0x450 `0x83482a08`, 0x72 entries, CONFIRMED): attack 1..4 `VX_MAR_ATK1..4` (5 / 6 empty), hurt 7..10 `VX_MAR_DAM1..4`, death 0xb / 0xc `OUT1/2`, 0xd RECOVER, 0xe PROVOC (look up, 3.42 s), 0xf CONDITION, 0x10 / 0x11 FINISH1/2, WAZA01..10 (0x12..0x1b), START / ANSWER_WAZA 0x1c / 0x1d, **WAZA11 0x1e (Hymn)**, 0x1f..0x45 empty, ETC1/2 (0x46 / 0x47), WARP1/2 (0x50 / 0x51), partner names 0x52..0x5c (SOMA, ALCD, JONA, JULI, RICH, SHAN, CHAR, YOKO, no 0x5a, CIMO, HAMR), REVIV_FROM / TO, TEMP_01/02, SELECT, CHAT_01..09, TITLE, SUBTITLE1..5. **Bug fixed 2026-11-01:** Godot had no `VOICE_PREFIX` entry for her and played **Soma's** voices; now `VX_MAR_*`. The bank ships in DLC pack 12 (package dir 07): `rebuild_assets.mjs` 5f converts `VX_MARIA` with `convert_audio.mjs` to `assets/audio_dlc/07/` and `se2godot.mjs` copies its cues (65 waves; the death cues map to waves `VX_MAR5_OUT1/2`). SE: jump, back-dash (3), slide (**5**, fixed), landing = the shared core's pushes; cast SEs section 6.
- **Camera and HUD (10)**: no camera call in the DLL beyond the shared core. HUD face `g_face08`, portrait frame **123** (record +0x18, HUD.md); HP / MP gauges shared. She drives no gauge of her own (beasts cost MP, Xuan Wu costs `obj+0x2fc` = 0; attack docs; no status icon).
- **Co-op and edge cases (11)**: skeleton / grave / revive path host-side and shared (COOP.md). The combo pose is state 0x24 (shared, voices `{0x12..0x19, 0x1b}` = her WAZA cues), not built. Interrupts and cancels are the shared core plus her own: the RB start is tried from every ground / jump / fall Update (`0x8349b148`: not busy, hit type 0, ground flag, MP >= cost, RB pressed; xuan-wu.md), the Hymn is refused in the air (vt+0x46c), a jump press ends the Hymn cast (hymn.md), the crouch beast cast stands her up. **Read 2026-11-15:** vt+0x268's two ids (0x14 = `VX_MAR_WAZA03`, 0x25 = no cue) are the warp painting pose frames (`CharacterDef.warp_frames`, CHARACTERS.md "Host slots"); vt+0x244 has no caller and vt+0x24c is the DLC file flag (same section).

## Sonnet fix list (attacks, 2026-11-15)
From the Opus RE pass 2026-11-15 (values and exe addresses in each attack doc's fix list).
1. [x] **M-F1 hit flags** for every Maria shot (`hit_flags` meta): Doves 0x80000022, Qing Long 0x80020222, Zhu Que birds 0x80020022, Bai Hu 0x80000422, Hymn notes 0x80000842 (shared builder rule in FACTS).
2. [x] **Doves DV-A1 / DV-F1**: anchor feet - 1 - 24; flip toggles at the phase change. [misc-doves.md](../attacks/weapon-type/misc-doves.md)
3. [x] **Zhu Que ZQ-T1 / ZQ-S1**: afterimage trail (0.3, 1.0, 0.03) on the flag-1 bird only; state-2 spin 2 rad/s, flip at the top of the turn, anim 4 at the clamp. [zhu-que.md](../attacks/spell/zhu-que.md)
4. [x] **Bai Hu BH-G1 / BH-T1 / BH-V1**: ground probe snap (< 16 px) or stop, slope speed x 0.7, one-way floors ignored, wall by the contact normal (needs `BelmontShot.contact_normal` or a shared copy), vanish anim 2; drop the ribbon note. [bai-hu.md](../attacks/spell/bai-hu.md)
5. [x] **Hymn HY-C1**: remove the 1000 px cull. [hymn.md](../attacks/spell/hymn.md)
6. [x] **Xuan Wu XW-G1**: holds = guard factor 0.5 and no flinch except hit types 0xb / 0xc. [xuan-wu.md](../attacks/spell/xuan-wu.md)
7. [x] Breakable shots (rule 9) for every Maria shot through the shared `stage.bones` walk (Hymn notes stop on them; the others pierce and break them); guard regions stop Qing Long, Zhu Que, Bai Hu and notes (`_on_solid`).
8. **Render + test**: `godot/tests/tools/maria_render.gd` (doves both facings and crouched, the four beasts on flat / slope / step / wall, Hymn notes, Xuan Wu poses) and a test that every Maria object frees itself when Maria is removed. **DONE 2026-11-19 (Sonnet): `maria_yoko_attacks_render.gd` + `maria_yoko_attacks_free_test.gd` (every attack, both facings, free on caster removal); flat only, slope / step / wall / ledge probes of Bai Hu stay in `maria_test`.**

## Sonnet fix list (candle contact, 2026-11-23)
Opus RE 2026-11-23 (docs only): a candle's query sends the shot that breaks it message 2 with a flag-8 region that has no owner entity, the same route an enemy body uses ([shared/subweapon-shot.md](../attacks/shared/subweapon-shot.md) 3 "Candle contact, every player shot": table, addresses, CONFIRMED). Build **CC-G1** (shared doc, Godot fix summary 7: `CharacterSpells.candle_contact`) first; then each item: build, own test, note it here. No use-counter points from a candle anywhere.
1. [x] (built 2026-11-27, `candle_contact_maria_test`) **CC-MA-1 Hymn note ends on the candle it breaks** (note `0x821ef0c8` `+0x94` = `0x82529df0` -> `vt+0x6c(0)` `0x82529db8`, the end: hit off, speed 0, fade): `godot/characters/maria/attacks/maria_hymn_note.gd` `_on_enemy` -> `begin_fade()` is that reaction, but CC-G1 calls `_on_enemy` only for `BelmontShot`: add `func on_candle(c) -> void: _on_enemy(c)`. Qing Long, Zhu Que, Bai Hu, Doves and the Hymn main object do nothing (`+0x94` blr; Xuan Wu has no object). Test new `godot/tests/characters/candle_contact_maria_test.gd`: a note breaking a candle starts its fade with the box off; a Bai Hu / Doves shot breaking one keeps going.

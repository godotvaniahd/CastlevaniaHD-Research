# Richter Belmont (dllRichter, DLC pack 13)

> Layout (V 2026-11-01, M2/22): character doc; every attack has its own doc under attacks/. Attack facts were copied to the attack docs; bullets that belong to exactly one attack were moved there and left a pointer, tables and shared sections stay here.

## Playable character checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the character's DLL class and its states, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Section "Routines table"** (2026-11-01: word + constant-set compare of every state slot vs patched dllJonathan and dllSoma, class vtable `0x83362da8` slot by slot; new exe work: the state list by hand for 0x17 / 0x18 / 0x19 / 0x24 / 0x26 / 0x28 / 0x35, no state 0x1d, vt+0x244 / 0x248 / 0x24c / 0x25c / 0x268 / 0x290 / 0x3e0 / 0x448 / 0x450 / 0x45c / 0x474, the art voice writer `0x8337cc88`).
- [x] 2. Stats and growth: base stats, level / EXP curve, HP / MP, equipment slots and rules, starting gear, difficulty and N-player scaling. **Section "Stats and growth"** (`player_richter.def` + `richter.tres`, audit).
- [x] 3. Ground movement: walk, run, backdash, crouch, slide, stairs / slopes, ledge behaviour, speeds and accelerations, collision box per stance. **Section "Movement"** (shared core = Jonathan's; slide SE 4, anim 0x18 = OPD 31 throughout; **bug fixed: the Sliding Kick has the low body rect**; inherited shared gaps named there).
- [x] 4. Air movement: jump (variable height), double jump / glide, fall, kick / dive, landing, air control, one-way floors. **Section "Movement"** (dive kick allowed, vt+0x258 = 1; no air Guard; no glide; the air art tries are in the arts section).
- [x] 5. Defence: guard / shield, invulnerability windows, hurt reaction, knockback, ailments (poison, curse, petrify, freeze, stun), recovery. CLOSED 2026-11-22 (AIL-1..6 built: room-to-stand test 0x82455910, landing roll <=, death / revive reset, Glasya bubble + ghost head flags, Co-op partner frees the stone; `player_ailments_ail_test`; the online ailment sync is M5). Notes: **section "Body ..."** (no Guard, no shield; hurt states shared; art invulnerability windows in section 3; player ailments built 2026-11-02 ([PLAYER_AILMENTS.md](../PLAYER_AILMENTS.md); status look built 2026-11-15; the apply text pop-up, stone dust (event 6) and stone anim freeze read and built 2026-11-22 (AT-P1-4, `StoneDust`, `GuardText` types, `player_ailments_test`); step 5 closed by AIL-1..6; freeze / stun do not exist in the exe); no state 0x1d in his DLL).
- [x] 6. Death and revive: death state, game over, co-op revive, respawn point. **Section "Body ..."** (audit; death anim OPD 42, death voices OUT1 / OUT2).
- [x] 7. Interactions: doors, chests, switches, fountain / Grimoire, items and pickups, shops, ladders, held objects, grabs by enemies. **Section "Body ..."** (no own interaction code; host systems).
- [x] 8. Draw: every body anim and its id, pivots, palette variants, both facings, afterimages and status looks. **section "Body ..."** (62 OPD anims, map, render; sprite origin -24 checked against the sprite; colour variants (`c_0s_ric.col`) read 2026-11-15 (CHARACTERS.md "Colour variants"); event 0xc = dust, built 2026-11-15 in `Player`; no body trail (ability mask without bit 2)).
- [x] 9. Sounds and voices: every SE / voice id with its trigger. **Section "Body ..."** (DLL cue table and voice writers read; **Soma-voice bug fixed**: bank `VX_RICHTER` converted from DLC pack 13, cues `VX_RIC_*`; the Tackle's own voice 0x1e = `VX_RIC_WAZA11` added).
- [x] 10. Camera and HUD hooks: camera targets and limits, gauges, status icons the character drives. **Section "Body ..."** (audit).
- [x] 11. Co-op and edge cases: N players, simultaneous hits, state interrupts, cancel rules. **Section "Body ..."** (audit; vt+0x268 = warp painting pose, vt+0x24c = DLC file flag, vt+0x244 has no caller: CONFIRMED 2026-11-15, CHARACTERS.md "Host slots").
- [x] 12. Docs, render and test: values tagged and in FACTS.md; a render of every anim; a test for each rule. **Done 2026-11-01:** `godot/tests/tools/richter_render.gd` (all 62 OPD anims, both facings, body boxes), `richter_char_test` (record, boxes, Sliding Kick low box, sprite origin, dive kick, double jump / slide + SE 4 / back-dash / look up PROVOC / death / petrify / held anims, voices incl. the Tackle voice), FACTS lines.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (CLOSED 2026-12-12; vt+0x474 = `GetLandAttackAnime`, traced from Xenon `0x83376470`; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Diff of the constants: INFERRED that no other constant is inlined (line 54): shipped as the diff result.
    - Line 150 tag: INFERRED, CONFIRMED by the decoded file (cut in the grep): shipped as CONFIRMED.
    - Shared core gaps (slide hurt box, dive-kick scaling, integrator drift, `obj+0x254`): M2/23, not Richter's own.
    - Belmont-family whip / subweapon fix-list tags (2026-11-23): fix-list, not shipped values.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    - agrees (class overrides, names only, INFERRED until the Xenon routine agrees): PS3 `DllRichter` (`_ZTV11DllRichter`, 21 own overrides, the rest `PlayerDll_DllBase::` shared slots) against the Xenon class vtable table above, anchors at PS3 slot = Xenon vt/4 + 2: GetID / GetCharacter (145 / 146) = vt+0x23c / 0x240 `char_id` 5; GetName (147) = vt+0x244 (no caller, dead getter, as the doc says); IsFemale (148) = vt+0x248 slide SE 4 / no vacuum; IsDLC (149) = vt+0x24c DLC file flag; GetDllInfo (153) = vt+0x25c spawn offset -23.0; GetOpdFileName (154) = vt+0x260 body OPD path; GetOpdAnimeTable (155 / 285) = vt+0x264 / 0x470 anim table `0x83362240` (from slot 285 on the Xenon vtable carries one extra slot: Xenon 0x470 = PS3 285, Xenon 0x478 = PS3 287 GetCleanerDamageVoiceID, Xenon 0x47c = PS3 288 GetKickVoiceID, proved by Yoko 0x478 = 0x4a and Soma 0x47c = 3); GetOpdPatternNo (156) = vt+0x268 warp frames 0x21 / 0x22; GetDefaultCollision (166) = vt+0x290 body rect (-4,-20,4,23; low also in state 0x28); IsSpecialAction (268) = vt+0x428 held-whip query (state 0x2a); GetSoundLoadPath (276) / GetVoiceStrLabel (278) = vt+0x448 / 0x450 voice bank + cue table. GetSoundLoadLabel (277) = vt+0x44c `li r3, 0` is audio plumbing (no behaviour). IsEnableKick (152, vt+0x258 = 1) and IsGlyphAbsorb (151, vt+0x254 = 0) are base slots here, as the doc's defaults.
    - agrees (action vtables): the 30 `RichterAction_*` classes map onto the doc's state table: AttackStand / AttackSit / AttackAir = 0x17..0x19 (whip lash, subweapon throw); Chain = 0x2a held whip (INFERRED by name); Tackle 0x25; SpinningKick 0x26; Somersault 0x27; SlidingKick 0x28; Upper 0x29; Stand / Walk (Start, End) / TurnAround / Sit (Start, End) / BackDash / Sliding / JumpStart / JumpSmall / Jump2nd / JumpEnd / Fall / FallSmall / Land (Normal, Soft, Hard, Roll, Walk) = the shared-core states 1..0x15 (his Updates only add the art tries, as the routines table says). No `RichterAction_Kick` / Damage / Pose: dive kick 0x16, hurt 0x1a..0x1c and look-up 0x21 are the shared base states, matching "no own code beyond the arts". Per-move behaviour: whip-richter.md and the five art docs (audited), not re-checked here.
    - RESOLVED 2026-12-12 (one trace for all Belmont / Soma DLLs; Xenon bodies read with `ppcd.py`): Xenon vt+0x474 = **`GetLandAttackAnime(OPDANIME)`** — maps the current air attack anim to the stand attack anim on landing (Richter `0x83376470` + byte table `0x83362ca8` over 0x4b..0xc4, 0 = no map). The caller is the **shared landing helper `0x830abc10`** (read in `re/dllSoma_decompiled.c`, same code in every DLL): `land = GetLandAttackAnime(curAnim)`; if `land != 0` and its OPD entry is valid, force state 0x17 (rooted stand swing) with anim `land`, else normal landing (gated by weapon rec+8 bit 0x4000 clear, FACTS "bit 0x4000"). It is the base `PlayerDll_DllBase::GetLandAttackAnime` compiled into each DLL (not exe-only), so the PS3 name is CONFIRMED. The "weapon-row gate" label was wrong (corrected in the class table). **Richter / Simon CLEAN**: both use only the horizontal lash (stand 0xbb / crouch 0xbc / air 0xbd), so the only landing map that fires is 0xbd -> 0xbb, which the generic `CharacterAttack._land_as_stand_swing` already produces (it lands on `body_ids[0]` = `stand_anim` 0xbb). No fix. (The directional-lash subtlety only affects Julius, whose override maps air up / up-forward to the stand up variants and returns 0 for the down lashes — see julius.md Q1 / fix PS3-julius-1.)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    - names for the whole class and its 30 states (above), plus one open lead: the PS3 `GetLandAttackAnime` body (Ghidra structural cross-check, M8/03) could name Xenon vt+0x474; no new values for the shared layer, the body rect / anim table / voice cue numbers are already CONFIRMED from the Xenon DLL.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    - Settled 2026-12-12: vt+0x474 `GetLandAttackAnime` is now CONFIRMED from the Xenon routine (class table above); Richter's shipped landing is CLEAN, no change. The INFERRED "no other constant is inlined" (diff of the constants) stays INFERRED (the demo has no per-function constant list without a Ghidra pass); the `Chain` = held-whip name match is by name only.
    - Line 150 tag stays as shipped (already CONFIRMED by the decoded file). Shared-core gaps and the fix-list tags are move / M2/23 questions, not settled by `DllRichter`.

## Attacks
- [Whip (weapon type 17): Richter's lash and held whip](../attacks/weapon-type/whip-richter.md) (weapon-type)
- [Uppercut (martial art 0)](../attacks/art/uppercut.md) (art)
- [Tackle (martial art 1)](../attacks/art/tackle.md) (art)
- [Spin Kick (martial art 2)](../attacks/art/spin-kick.md) (art)
- [Somersault (martial art 6)](../attacks/art/somersault.md) (art)
- [Sliding Kick (martial art 9)](../attacks/art/sliding-kick.md) (art)
- Subweapon throw: section 2 of this doc (objects: the subweapon docs, the twelve subweapon docs are listed in [Jonathan](jonathan.md) Attacks).

Everything needed to build Richter: what he shares with Jonathan's Belmont kit, his own states (five martial arts, held whip), how each art starts,
motion, hit boxes, damage, and the per-character numbers. Source: `dllRichter.dll` (package 13, `_scratch/rebuild/dlcpk/08/data/player`, DLC DLLs
are unpatched; base 0x83360000), decompiled 2026-10-28 with the current Xenon VMX128 rules by `tools/ghidra/decomp_player_dll.bat Richter ...
83364000 d08 83381a10 83381a60` to `re/dllRichter_decompiled.c` (byte-identical to the 2026-10-25 run kept in `_scratch/dlc/`); constants and small
vtable slots read from the PE image (`tools/xex_extract.mjs`, `tools/ghidra/ppcd.py`). Data: `assets/json/dlc_characters.json` (base record),
`martialartsset`, `godot/assets/players/0s_ric` (OPD), `fx/weapon/wp/wp74` (whip). Facing: `obj+0x250 == 0` = facing right; "forward" = the facing
direction; values are px/s and px/s^2. Tags per METHOD.md. Anim ids are DLL ids, `OPD n` = anim n of `P_0S_RIC.OPD` through the anim map
(`animmap.json` key `Richter`, table `0x83362240`). Shared Belmont parts: jonathan.md (sections cited as J2 .. J8).

## 1. Object, flags, state table (CONFIRMED)
- Object 0x34c bytes (factory `0x83370008`), class vtable `0x83362da8`, ctor tail `0x83370100`: state objects at `obj+0x5c + 4N`, **ability bits
  `obj+0x210 |= 0x41`** (command history + held-whip effect 10, as Jonathan), command tables at `obj+0x14c..0x15c` (below).
- Character id 5 (vt+0x240 = `li r3, 5`): weapon OPD list `rec+0x4c + 4 x 5` = `rec+0x60`; for the Vampire Killer (row 123) that byte is **0x74 =
  `wp/p_wp74.opd`** (baked to `godot/assets/fx/weapon/wp/wp74`). CONFIRMED (code + data).
- **Shared movement core is Jonathan's**: states 1..0x24 and 0x35 have the same layout, and the DLL's float constant pool (`0x83362000..0x83362300`)
  holds the same values as dllJonathan's except Richter's art numbers (-500, -350, -220, -210, -150, -80) and the body rect / hand numbers (-20, 23, 26);
  Jonathan's own art numbers (-1500, -1000, -450, -100) and his rect / hand values are absent. So walk, jump, double jump, slide, back-dash, dive kick and
  landings are the shared core (CHARACTER_PHYSICS.md) with no Richter-specific value. CONFIRMED (pool comparison; the core functions themselves were not
  diffed line by line, INFERRED that no other constant is inlined).
- **Body rect** (vt+0x290 `0x83371590`, x1, y1, x2, y2 from the host position): standing **-4, -20, 4, 23**, low posture (crouch, slide) **-4, 9, 4, 23**.
  Like Alucard, the host position is above the feet: here **24 px** (`y2 = 23`), so from the feet: standing `Rect2(-4, -44, 8, 43)`, low
  `Rect2(-4, -15, 8, 14)`. The OPD frames are canvas-origin (pivot 64, 88); the idle frame's lowest pixel is 24 px below the pivot, which agrees.
  CONFIRMED (code + sprite). **The low rect is also returned while the state is 0x28 (Sliding Kick)** (the function asks vt+0x3c0 for the current
  state: 0x28 -> low, else posture `obj+0x134` == 1 -> low, else standing; its last argument non-zero forces the standing rect): the whole Sliding Kick
  hops with the 14 px box. **Bug fixed 2026-11-01** (`CharacterSkill.low_posture()`, `BelmontArts.low_posture()`, `Player._posture_box`; `richter_char_test`).
  vt+0x25c writes -23.0 (= the rect's y2, not the sprite origin: the origin is the record's +0x10 = -24 = y2 + 1, see "Body ...").
- Per-frame reset (`0x83371358`): while the posture (vt+0x28c = `obj+0x134`) is 0 or 1 (on the ground) the three "once per air" flags
  `obj+0x349` (air command art), `obj+0x34a` (Spin Kick), `obj+0x34b` (Somersault) are cleared. CONFIRMED.

| State | What | Enter / Update / end (vtable) | Art |
|---|---|---|---|
| 1..0x24, 0x35 | shared core (Richter overrides only add the art checks to their updates, section 3) | | |
| 0x17 / 0x18 / 0x19 | whip lash stand / crouch / air; subweapon throw | `0x83371988` / `0x83371a48` / `0x83371ad8`; `0x83371b40` / `0x83371ca0` / `0x83371d28`; `0x83371d90` / `0x83371e58` / `0x83371ec8` | |
| 0x25 | **Tackle** | `0x833738a8` / `0x83373a08` / `0x83373b18` (vt `0x83363400`) | 1 |
| 0x26 | **Spin Kick** (RB) | `0x83373330` / `0x833734c0` / `0x833736e0` (vt `0x833633d8`) | 2 |
| 0x27 | **Somersault** (LB in the air) | `0x83372f50` / `0x833730c0` / `0x833732b0` (vt `0x833633c4`) | 6 |
| 0x28 | **Sliding Kick** (jump during the slide) | `0x83372a00` / `0x83372b78` / `0x83372e20` (vt `0x833633b0`) | 9 |
| 0x29 | **Uppercut** | `0x83373bd8` / `0x83373ce0` (vt `0x83363428`) | 0 |
| 0x2a | **held whip** (X kept down after a lash) | `0x83371f50` / `0x833720d0` (vt `0x83363270`) | |

Art = martialartsset index. The non-command arts set the current action themselves (vt+0x168 `0x83376978` stores `obj+0x168..0x17c`: Spin Kick
`(0x26, art 2, -1, 0, 6)`, Sliding Kick `(0x28, art 9, -1, 0, 6)`), so the host art power path (J5 "Art damage", `0x82451758`, art id `obj+0x16c`)
applies to them as to the command arts. jonathan.md 8 listed 0x25..0x29 by anim only; this table replaces that reading (0x29 = Uppercut was right).

## 2. Whip lash, subweapons, held whip
### Lash (CONFIRMED code)
(Moved verbatim to [attacks/weapon-type/whip-richter.md](../attacks/weapon-type/whip-richter.md).)
### Subweapon throw (CONFIRMED code)
- Stand 0x17 and air 0x19 with request kinds 2..5: anim **0xef OPD 13 `ITEM` (33 t)** / **0xf0 OPD 14 `J_ITEM` (33 t)** and the push
  `0x8337bf40(this, row, category 2, 0, 0)` (Jonathan's `0x8313c248`, J4). The last argument is always 0 and there is no held pose 0xde path:
  Richter's six subweapons have no held type (no Wrecking Ball).
- **Crouch 0x18 with a subweapon request stands Richter up**: the Enter rewrites the state to 0x17 and runs the 0x17 Enter (as Soma's B, SOULS.md).
  CONFIRMED. Godot's ground cast already stands every character up (the stand cast roots the input), so nothing Richter-specific was built.
- Objects, damage, levels: J4 unchanged (same host factory). Equip masks `o20` allow rows 0..5 for char id 5 (mask 0x1c / 0x21c, bit 4).
### Held whip 0x2a (CONFIRMED code)
(Moved verbatim to [attacks/weapon-type/whip-richter.md](../attacks/weapon-type/whip-richter.md).)
### Sonnet fix list (attacks, 2026-11-16)
**BUILT 2026-11-16 (Sonnet batch 2): RH-H1 / RH-H2 (`BelmontHeldWhip.air_down_pose` / `landing_down_exits`, set false in `RichterKit`), SK-1b (`BelmontArts._wall_ahead`), RI-R1 (render `richter_attack_render.gd`, test `richter_attack_fix_test`; crouch / air lash cells open). BA-T1 partly: the trail records nothing while dead; the Cape of Invisibility fade (+0x6c) is not built, so the trail otherwise stays on (`trail_enabled` stays a debug flag). **Completed 2026-11-27: `Player.invis_fade` (+0x6c) built, the arts trail gate reads it (`richter_attack_fix_test`).** Not seen in play.**
Richter's attack docs: [whip-richter.md](../attacks/weapon-type/whip-richter.md) (10/12 + 1 partial), arts [tackle](../attacks/art/tackle.md), [spin-kick](../attacks/art/spin-kick.md), [somersault](../attacks/art/somersault.md), [uppercut](../attacks/art/uppercut.md) (12/12), [sliding-kick](../attacks/art/sliding-kick.md) (11/12 + 1 partial: fix 1b now fully read); subweapon objects = Jonathan's docs.
1. **RH-H1** `BelmontHeldWhip`: a per-character switch `air_down_pose` (Jonathan true, Richter false; Julius: see julius.md): when false an air hold never takes `Pose.AIR_DOWN` (no pi/4 start angle, no `hand_air_down`, anim 0xbd) (Richter Enter `0x83371f50`, params angle 0).
2. **RH-H2** `BelmontHeldWhip`: a per-character switch `landing_down_exits` (Jonathan true, Richter false): when false a landing in the air hold always continues as the stand hold (anim 0xbb, rope kept) whatever the stick (Richter Update `0x833720d0`).
3. **SK-1b** Sliding Kick -> Somersault on a wall in front: `player._blocked(int(x) + facing, int(y))` with the low box, wall cells (bit 0x02) and solid colliders, not slopes (host `0x82455ad0`; sliding-kick.md fix 1b).
4. **BA-T1** `BelmontArts`: the event-1 trail stays on except while the Cape of Invisibility fade (player `+0x6c`, `0x82452f48`) is 1.0 or the player is dead / a skeleton (when the Cape fade is built); today `trail_enabled` is a flag.
5. **RI-R1** a Richter lash / held-whip render (wp74 frames, stand / crouch / air, both facings, the 16-link rope) and a test for RH-H1 / RH-H2.
## 3. Martial arts
### Rows (martialartsset, CONFIRMED data; owner mask `o2a` bit 4 = char id 5)
| Idx | Art | MP `o22` | ATK % `o1c` | Element `o0c` | Re-hit `o26` | `o08` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|---|---|
| 0 | Uppercut | 5 | 200 | 2 | 30 f | -400 | command down, up, Y | 0x29 |
| 1 | Tackle | 15 | 175 | 1 | 20 f | -300 | command up, back, down, forward, Y | 0x25 |
| 2 | Spin Kick | 0 | 125 | 2 | 20 f | -250 | **RB** (start item, RB slot 12 = 2223) | 0x26 |
| 6 | Somersault | 0 | 0 | 0 | 10 f | 0 | **LB in the air** | 0x27 |
| 9 | Sliding Kick | 0 | 125 | 2 | 10 f | -200 | **jump during the first 0.5 s of a slide** (down + A, then A) | 0x28 |
Community FAQ (Bkstunt_31, PS3 buttons, [web]): Uppercut DOWN + UP + TRIANGLE, Spin Kick R1 (start skill), Somersault "X + L1" (= A then LB), Sliding Kick
"DOWN + X + X" (= down + A, A): all four match the code. Tackle is not in that list.
### How each art starts (CONFIRMED code)
- **Command arts** (Tackle, Uppercut): the shared matcher (J5, Richter's copy `0x833769b0` is identical) over **two** commands
  (`obj+0x154` count 2): lists `0x83362ac8` -> `0x83362aa0` {Y, forward, down, back, up} (newest first) and `0x83362ab8` {Y, up, down}, states
  `0x83362ad0` {0x25, 0x29}, art ids `0x83362ad8` {1, 0}. The buffered take `0x8337c9d8` (= Jonathan's `0x8313cce0`: controlled, not busy, room
  to stand, MP >= cost, pays the MP) runs from the shared ground updates **and** from the jump / fall updates (`0x833716f8`), the latter only while
  `obj+0x349 == 0`: **Richter can start a command art in the air**; an air **Tackle** sets `obj+0x349` (Enter, posture 2 / 3), which blocks further
  command arts until he lands. The Uppercut does not set it.
- **Spin Kick** `0x8337c8b0`: RB pressed (pressed word bit 8), controlle... moved verbatim to [attacks/art/spin-kick.md](../attacks/art/spin-kick.md).
- **Spin Kick recoil on a hit (MEASURED, V's Xenia log 2026-10-28, `tool... moved verbatim to [attacks/art/spin-kick.md](../attacks/art/spin-kick.md).
- **Somersault** `0x83371810`: controlled, not busy, `obj+0x34b == 0`, a... moved verbatim to [attacks/art/somersault.md](../attacks/art/somersault.md).
- **Sliding Kick** `0x833718d0`: controlled, not busy, art 9 owned, **ju... moved verbatim to [attacks/art/sliding-kick.md](../attacks/art/sliding-kick.md).
### Motion per art (CONFIRMED values; facing left mirrors x)
| Art | Motion | Invulnerable (vt+0x218) | Ends | SE id |
|---|---|---|---|---|
| Tackle 0x25 | anim 0xd9 OPD 34 `COMMAND0` (61 t); **vx 300 forward, ax -500**, vy 0, gravity 0 (also in the air: a level dash); after **0.5 s** the brake becomes x1.2 (-600) and the invulnerability ends; vx stops at 0 (no reversal); after 0.5 s with no floor -> fall 0xf | 0 .. 0.5 s | anim end -> idle 1 | 0x18 `SE_SW_BOOMERANG` (+ voice variant 0x1e, `obj+0x320`) |
| Spin Kick 0x26 | anim 0xda OPD 15 `KICK` (24 t); posture 2 (airborne); **vx 200 forward, ax -350, vy -80, gravity 550**; **its box hitting something** (host hit flag vt+0x1d8, corrected 2026-11-10: not a jump press) switches to **vx -150 (back), ax +400, vy -80, gravity 600**; touch-down: vx x 1/3 when abs(vx) > 150, dust event 0xc {kind 0, 2 puffs, 0.03 s}; on the floor with no floor below -> fall | none | vx reaches 0 -> idle 1 (ground) / fall 0xf (air); anim end on the floor -> anim 2 (stand pose) and the brake goes on, anim end in the air -> end | 1 `SE_PL_JUMP2` |
| Somersault 0x27 | anim 0xfe OPD 9 `BAKUTEN` (115 t); posture 3; **vx -200 (back), ax +300, vy -50, gravity 600**; vx stops at 0; an X / Y / B request ends it into the fall with that attack; from the Sliding Kick: vx and ax x 0.5 and no invulnerability | 0 .. 0.2 s (not after a Sliding Kick) | landing -> idle 1; anim end -> fall 0xf | none |
| Sliding Kick 0x28 | anim 0x19 OPD 32 `DROPKICK` (106 t); posture 2; **vx 300 forward, ax -220, vy -210, gravity 550**; vx stops at 0; during it: RB Spin Kick (once), command arts, an X / Y / B request (-> fall + attack), **a hit while the jump button is still held from the start -> Somersault** (half speed; corrected 2026-11-10) | none (and no hurt at all while there is no room to stand) | landing -> idle 1 (crouch 8 without room to stand), dust event 0xc kind 5; anim end in the air -> fall 0xf | 2 `SE_PL_JUMP_KICK` |
| Uppercut 0x29 | anim 0x21 OPD 35 `COMMAND1` (24 t); vx 0, **vy -300, gravity 580** (77.6 px rise); apex (vy >= 0) or ceiling -> fall 0xf | 0 .. 0.2503 s | fall | 2 `SE_PL_JUMP_KICK` |
- Each art pushes event 1 at the Enter and its stop at the end (J5). SE ids through the exe id table (AUDIO.md); whether 0x18 fits a tackle is for V's ear.
- `obj+0x44 == 1` (= a wall on the facing side, side contact kind; 2026-11-10, attacks/art/sliding-kick.md) also turns the Sliding Kick into the Somersault; the Tackle's voice variant 0x1e is
  his cue-table entry `VX_RIC_WAZA11` (CONFIRMED 2026-11-01, played from the art row, "Body ..." step 9).
### Hit boxes (box 1 of the body frame, from the feet, facing right; J5 "Which box")
| Art | Frames with box 1 |
|---|---|
| Tackle `COMMAND0` | frames 146..150 (ticks 3..16, the spin): **-19,-42 44x43** |
| Spin Kick `KICK` | frames 56..58 (ticks 2..6): **-10,-40 48x23** |
| Sliding Kick `DROPKICK` | 137 (ticks 0-1) 11,-13 24x12; 139 (ticks 2-17) -1,-25 33x18; 140 (ticks 18-25) -4,-17 33x18; later frames none (64 at tick 82: -3,-8 21x8) |
| Uppercut `COMMAND1` | 152-153 (ticks 3-5) 4,-36 15x25; 154-155 (ticks 6-23) 5,-65 11x56 |
| Somersault `BAKUTEN` | none (evasion, `o1c` 0) |
Richter's DLL never sets the second body box flag `obj+0x27d` (only clears it), so no art uses the Sonic Strike body box. CONFIRMED.
### Damage (CONFIRMED, J5 formula)
`power = int(o1c x max(ATK X hand, ATK Y hand) x 0.01)`, x (1 + 0.01 x Spiked Boots) for Spin Kick (2) and Sliding Kick (9); element / knock-back
flags from `o0c` / `o08`, art 9 adds 0x100000, re-hit `o26 / 59.94 s`. With a level-1 kit (Vampire Killer w = 3, STR 8): ATK = 3 + (3/64 + 0.25) x 8 =
5.375 -> Tackle 9, Spin Kick 6, Sliding Kick 6, Uppercut 10.

## 4. Base record and Godot
- `player_richter.def` (DLC_CHARACTERS.md): HP 300, MP 100, STR 8, INT 5, CON 5, MND 5, LCK 4, slot mask 0x4ffc, start gear Vampire Killer (174),
  Cloth Tunic (712), Knife (1551), RB slot 2223 = Spin Kick; skill kind 2, ids 1551..1556. `+0x10` = -24 (open; equals the origin-above-feet height,
  INFERRED). CONFIRMED (decoded file).
- **Built 2026-10-28** (`godot/characters/richter/`, roadmap M2/16): `RichterKit` = `RichterAttack` (BelmontWhip with the table of section 2),
  `BelmontSubweapons` (anims 0xef / 0xf0, crouch throw stands), `BelmontHeldWhip` (16 links, hand 26 / -30), `BelmontArts` with `RichterArts.table()`
  (the five rows above; new art kinds "dash", "flip", "dropkick" and triggers "rb", "lb_air", "slide_jump"). Test `richter_test.gd`. Not seen in play.

## Routines table (checklist step 1, 2026-11-01)
Method: unpatched DLC `dllRichter.dll` (`_scratch/mx/Richter.pe` from `tools/xex_extract.mjs`, base 0x83360000) against patched dllJonathan (`_scratch/mx/Jonathan.pe`) and patched dllSoma (`_scratch/somatu/soma.pe`) with the Simon / Shanoa session scripts (word compare after following 4-word stubs; per state slot the set of float / double constants and `li` immediates reached through `bl` calls, depth 12). State list from the init `0x83370100` (`p[0x17 + state]`; the parser missed 0x17 / 0x18 / 0x19 / 0x24 / 0x26 / 0x28 / 0x35, read by hand from the state vtables `0x83363228` / `240` / `258` / `83363a58` / `833633d8` / `833633b0` / `83363a6c`), class vtable **`0x83362da8`**, object 0x34c bytes (factory `0x83370008`). Result: **no Richter state reaches a float constant that Jonathan's does not, except his art numbers** (-500, -350, -220, -210, -150, -80 and the body rect), so every movement, hurt, death and host-request state is the shared core (Enters 1..0x16 and 0x1a..0x23 reach the same values; states 0x24 / 0x35 differ from Soma's only in data addresses). The differences: (a) his Updates are Jonathan-style short wrappers (e.g. slide `0x83372420` = the shared slide Update `0x8337d768` + the Sliding Kick try `0x833718d0` while no state is queued (`obj+0x244 == 0`), the player is local (`obj+0x22c == 1`) and the slide time `obj+0x238 <= 0.5`) that, where Jonathan tries the Guard (li 41 / 42 = states 0x29 / 0x2a, air Guard 24 / 32), try his art starts: **li 38 / 39 = RB Spin Kick 0x26 / LB Somersault 0x27** with the constants -3, 0.4, 9, 0.01 (the pressed-word checks Soma's soul tries use) and li 40 = Sliding Kick 0x28 from the slide; (b) own states 0x17..0x19 (lash / subweapon throw), 0x25..0x29 (arts), 0x2a (held whip); (c) **no state 0x1d** (vacuum hold) and no Guard: his 0x29 is the Uppercut; (d) the li 129..138 / 76 sets are the same depth-12 call-chain artefact the Simon / Shanoa runs saw.

| State | Enter / Update / slot 2 | What | Status | Godot |
|---|---|---|---|---|
| 1, 5, 8 | `8337f798/83373848/8337fab8`, `8337fb78/83373b78/8337fd70`, `8337f370/833729a0/8337f5d8` | idle, turn, walk family (Update = shared values + lash / subweapon / art starts) | FAITHFUL (shared) | `Player._physics_process` ground branch |
| 2, 3, 4, 7, 9, 0x15 | `8337ff48/83373eb0`, `833801c8/83373df0`, `83380378/83373e50`, `8337f168/83372940`, `8337f698/83373848`, `83380118/83373eb0` | stand / crouch transitions, crouch walk | FAITHFUL (shared) | `Player` crouch / posture |
| 6 | `8337d240/833723a8/8337d5c0` | back-dash (anim 0x2a = OPD 7 `BACKDUSH`) | FAITHFUL (shared) | `Player` dash |
| 0xa | `8337d610/83372420/8337a4e8` | slide: shared Enter (vx 270, brake -540, 0.6 s; anim **0x18 = OPD 31 `SLIDING`** throughout, no slow-phase anim switch in his Update), **SE 4**, Sliding Kick try | FAITHFUL | `Player` slide, `BelmontArts` row 9 |
| 0xb..0xe | `8337e198/833725c0`, `8337e5a8/833726f0`, `83372640/83372658`, `8337e7b0/83372770` (slot 2 `8337e8e0`) | jump, double jump (0x20 = OPD 8 `ZENTEN`), damped rise, cut; air art tries (li 38 / 39) | FAITHFUL (shared + arts) | `Player._air`, `BelmontArts` |
| 0xf | `8337dbc8/833724a8/8337de60` | fall (no air Guard; air Spin Kick / Somersault / command arts) | FAITHFUL (shared + arts) | `Air.FALL`, `BelmontArts` |
| 0x11..0x14 | `8337ea60`, `8337eb28`, `8337ec90`, `8337ef48` (Updates `83372820`, `83372820`, `83372880`, `833728e0`) | landings (480 / 960) | FAITHFUL (shared) | `Player._land` |
| 0x16 | `83378bf8/83378e00/8337a4e8` | dive kick (vt+0x258 = 1; anims 0x2d / 0x2e = OPD 59 / 60 `shita kick` / `neneme kick`) | FAITHFUL (shared) | `Air.KICK` |
| 0x17 / 0x18 / 0x19 | `83371988/83371a48/83371ad8`, `83371b40/83371ca0/83371d28`, `83371d90/83371e58/83371ec8` | **his own**: lash stand / crouch / air, subweapon throw | attack docs | `RichterAttack`, `BelmontSubweapons` |
| 0x1a, 0x1b, 0x1c | `833790e8/83379248`, `833792b0/833793b8`, `83379420/833794e8` | hurt flinch, types 3 / 4, knockback hop | FAITHFUL (shared) | `PlayerDamage`, `Player.knockback` |
| **0x1d** | none | **not in his table** (no vacuum hold; same as Jonathan and Soma) | n/a | none |
| 0x1e | `83379578/833796f0/8337a4e8` | petrify (voice 0xf + SE 0xb8; button presses SE 0xb9, break SE 0xba; anims 0x41 / 0x40 = OPD 55 / 54 `STONE0001` / `STONE0000`) | FAITHFUL (one look) | `PlayerAilments`, `Player.stone` |
| 0x1f | `83379a88/83379d40/83379de0` | death (anim 0x46 = OPD 42 `D_THUND`; voice 0xb / 0xc) | FAITHFUL (shared) | `Player.die`, `_dead_step` |
| 0x20 | `83379e28/83379f30` | held by an enemy (anim 0xfc = OPD 42) | FAITHFUL (shared) | `Player.held_by` |
| 0x21 | `8337a120/8337a1d0` | look up (Enter writes anim 6 = OPD 1 `YASUMI`, timer 1.5 s; voice 0xe = `VX_RIC_PROVOC` at 1.5 s) | FAITHFUL (shared) | `Player.look_up` |
| 0x22, 0x23 | `8337a290/8337a3d0`, `8337a4f0/8337a518` | host-driven states | as the shared core | shared `Player` |
| 0x24 | `8337a5b8/8337a780/8337aab8` | co-op combo pose (anims 0xec..0xee = OPD 56..58 `gattai *`; voices 0x12..0x19 / 0x1b by the combo index `obj+0x29c`, START / ANSWER_WAZA 0x1c / 0x1d, partner names 0x52+, SE 0x186) | NOT BUILT (co-op, shared) | none |
| 0x25..0x29 | see section 1 | Tackle, Spin Kick, Somersault, Sliding Kick, Uppercut | attack docs | `RichterArts` |
| 0x2a | `83371f50/833720d0/8337a4e8` | held whip | attack doc | `BelmontHeldWhip` |
| 0x35 | `8337aca8/8337ad90/8337af10` | shared host request state | as the shared core | shared |

Class vtable `0x83362da8`, the slots that differ from Jonathan's `0x83122e18` / Soma's `0x83092e50` (every other slot reaches the same code; stat getters vt+0x274..0x308 differ only in their data addresses):

| Slot | Richter | Jonathan | Meaning | Godot |
|---|---|---|---|---|
| vt+0x23c / 0x240 | `li r3, 5` | 3 | character id | `char_id = 5`, `weapon_char_id = 5` |
| vt+0x244 | `li r3, 5` | 2 | **no caller** (CONFIRMED 2026-11-15: no `lwz 0x244` -> `mtctr` in the whole exe .text except an enemy net-sync class, none in the DLLs; not the skill kind, which comes from the character record +0x314): dead getter | none needed |
| vt+0x248 | `li r3, 0` | 0 | slide SE 5 switch and the vacuum gate: **SE 4**, never caught (no state 0x1d anyway) | defaults |
| vt+0x24c | `li r3, 1` | 0 | **DLC file flag** (CONFIRMED 2026-11-15): 1 = the body OPD path (host `0x82448330`) and the voice bank path (`0x824537b8`) get the character's DLC package mount (`0x8291d9d4` list, entry obj+0x928) + `:` as prefix; 0 = base-game files (`game:` for the bank) | none needed (assets pre-extracted) |
| vt+0x254 | `li r3, 0` | 0 | glyph absorb | `Player.absorbs_glyphs()` false |
| vt+0x258 | `li r3, 1` | 1 | dive kick allowed | default `dive_kick` |
| vt+0x25c | writes **-23.0** (`[0x83362d64]`) | own | spawn offset slot: equals the body rect's y2 (23), not the sprite origin (see "Body ...") | `sprite_origin` (0, -24) from the record |
| vt+0x260 | `0x83371428`: `data/opd/player/ric/p_0s_ric.opd` | body + weapon paths | body OPD | `sprite_dir` 0s_ric |
| vt+0x264 / 0x470 | anim table `0x83362240` | own | DLL anim id -> OPD (`animmap.json` "Richter") | `CharacterDef.opd_of` |
| vt+0x268 (idx) | idx 0 -> **0x21**, 1 -> **0x22** | other ids | **warp painting pose** (CONFIRMED 2026-11-15, CHARACTERS.md "Host slots"): two OPD frames of the body sprite; host `0x8244a1c0` (skeleton form: 0x1e / 0x15) -> warpFrame sequence `0x823abb58` state 4 picks idx 1 at rand(0, 100) < 21, the swallowed copy shows that frame after the swirl passes pi/2, state 5 plays voice 0x51 (idx 1) / 0x50 (idx 0) | `CharacterDef.warp_frames` |
| vt+0x290 | `0x83371590` | own | body rect -4,-20,4,23; low -4,9,4,23, **low also in state 0x28** | `body_box` (-4,-44,8,43), `low_box` (-4,-15,8,14), `CharacterSkill.low_posture()` |
| vt+0x3e0 | `0x833765c8` | own | reads `obj+0x270`; when 0 writes +1 (-1 when vt+0x288 == 1); same constants as Jonathan's | shared |
| vt+0x3ac | `li r3, 1` | 1 | weapon OPD count (one whip sprite set, `wp74`) | attack side |
| vt+0x414 / 0x44c / 0x45c / 0x478 / 0x47c | `li r3, 0` (`0x83376e38`) | own | no diagonal stroke, no art / cast voice (the arts write their voice themselves: Tackle 0x1e), hit-type 0xd voice none | attack side |
| vt+0x428 | `0x833716b0` | own | held-ability query: bit 0x40 of the mask -> is vt+0x3c0 (state) == 0x2a | `BelmontHeldWhip` |
| vt+0x448 / 0x450 | `\data\sound\VX_RICHTER` / `VXJ_RICHTER` (`0x83362064` / `0x8336207c`), cue table `0x83362ae0` (0x72 entries) | own | voice bank, variant -> cue (step 9) | `SePlayer.VOICE_PREFIX["Richter"]` (fixed) |
| vt+0x474 | `0x83376470` | own (base copy) | **`GetLandAttackAnime`** (CONFIRMED 2026-12-12, PS3 slot 286 + Xenon): maps the current **air** attack anim (0x4b..0xc4, via byte table `0x83362ca8`) to the **stand** attack anim on landing, 0 = no conversion (caller = shared landing helper `0x830abc10`, see soma.md Q1). The Belmont lashes come in groups of 6; within each group the two air variants map to the group's stand anim (e.g. 0xbd -> 0xbb, 0xc3 -> 0xc1). The old "weapon-row gate" label was wrong. Richter only ever uses the horizontal lash (0xbb stand / 0xbc crouch / 0xbd air), so in play only 0xbd -> 0xbb fires | attack side |

## Stats and growth (checklist step 2, 2026-11-01)
- Base record `player_richter.def` (DLC pack 13, layout DATA_TABLES.md 4, decoded in DLC_CHARACTERS.md; CONFIRMED): char id 5, **+0x10 = -24**, +0x14..0x1a = 0, 38, **243 (portrait frame)**, 30, HP 300, MP 100, STR 8, INT 5, CON 5, MND 5, LCK 4, slot bits **0x4ffc**, start gear Vampire Killer 174 (= weapon row 123), Cloth Tunic 712, Knife 1551 (slot 8), RB slot 12 = **2223 = martial art 2 Spin Kick**; name `Richter`, model `ric/p_0s_ric`, kind 2, 6 skill ids 1551..1556. Godot: `richter.tres`, `ItemCatalog.START_EQUIPMENT["Richter"]`; checked by `richter_char_test`.
- No EXP / level (GAME_REFERENCE.md "Loot and leveling"); the DLL writes no stat (getters = Soma's code with other data addresses). Growth = the whip level from the six subweapon use counters (whip-richter.md), subweapon levels and equipment.
- Difficulty and N players: no DLL read; enemy-side scaling only (COMBAT.md `0x82240538`). CONFIRMED (code absence in the DLL).

## Movement (checklist steps 3 and 4, 2026-11-01)
- All movement states reach Jonathan's / Soma's values (routines table): every ground and air value is the Soma audit (PLAYER_PHYSICS.md: walk 90, gravity 580, jump -290, cut 630, damp 12, double jump -203, landings 200 / 400, fall 480; CHARACTER_PHYSICS.md: back-dash 270 px/s 0.4 s, slide 270 / -540 0.6 s, dive kick 260 / 450; PLAYER_AUDIT.md rows). Godot runs Richter through the same `Player` code. His own movement rules are the arts (section 3): command arts also from the jump / fall Updates, air Spin Kick / Somersault once per air.
- Boxes: standing -4,-20,4,23 and low -4,9,4,23 from the host position (24 px above the feet) = `Rect2(-4, -44, 8, 43)` / `Rect2(-4, -15, 8, 14)` from the feet; **the Sliding Kick (0x28) uses the low rect** (routines table). Slide box: Godot uses the low rect (the shared slide posture was not read; the slide hurt box is a shared gap).
- Anims (`animmap.json` "Richter", table `0x83362240`): walk 0xb / 0xc / 0x28 / 0x4d = OPD 30 `RUN`, turn 0x11 = 49 `FURIMUKI`, crouch 0x14 / 0x15 / 0x16 = 3 `SYAGAMI` / 47 `SYAGAMI_S` / 48 `STANDUP`, jump 0x1c / 0x1f = 4 `U_JUMP` / 5 `N_JUMP`, double jump 0x20 = 8 `ZENTEN`, fall 0x22 = 6 `RATTKA`, landings 0x23 / 0x25 / 0x26 = 50 / 51 / 52 `TYAKUTI_1..3`, back-dash 0x2a = 7 `BACKDUSH`, slide 0x18 = 31 `SLIDING` (no 0x17 entry; his slide Update has no slow-phase anim switch, so Godot's single slide anim is faithful here), dive kick 0x2d / 0x2e = 59 / 60, look up 6 = 1 `YASUMI`, stairs 0xcd..0xd5 = 18 / 19 `KAIDAN_U` / `KAIDAN_D` (stairs are not built, M1).
- **Slide SE 4** (vt+0x248 = 0): Godot pushes SE 4 by default. **Dive kick allowed** (vt+0x258 = 1). No Guard (ground or air), no glide; the lash locks the facing in the air.
- Gaps inherited from the shared core (roadmap M2/23 "Shared"): slide hurt box, analog dive-kick scaling, half-rate integrator drift, `obj+0x254`, PLAYER_AUDIT.md INFERRED-UNVERIFIED rows.

## Body, death, interactions, draw, sound, HUD, co-op (checklist steps 5..11, 2026-11-01)
- **Defence (5)**: **no Guard**, no shield (his 0x29 is the Uppercut; the RB slot holds Spin Kick, not a guard). Hurt states 0x1a..0x1c reach the shared values; hurt voices 7..10 as Soma's rule (PLAYER_PHYSICS.md "Hurt reaction dispatch", FACTS "Post-hit invincibility"). Art invulnerability windows: Tackle 0 .. 0.5 s, Uppercut 0 .. 0.2503 s, Somersault 0 .. 0.2 s (not after a Sliding Kick), Spin Kick and Sliding Kick none (section 3). Godot: `PlayerDamage.take_hit`, `Player.knockback`, `BelmontArts.invulnerable`. **Not built (shared): player ailments** (poison, curse, petrify; petrify 0x1e = the shared code with voice 0xf, SE 0xb8 / 0xb9 / 0xba, anims OPD 55 / 54). He has no state 0x1d: a vacuum hit (hit type 0xd) is refused by vt+0x248 = 0 for everyone.
- **Death (6)**: state 0x1f reaches the shared constants: anim 0x46 = **OPD 42** (`D_THUND`), hop -64 with 78.4 gravity, death voice 0xb / 0xc picked by a random bit (`obj+0x338` callback): `VX_RIC_OUT1` / `OUT2`. Godot `Player.die` / `_dead_step`, `SePlayer.death_cue`; `richter_char_test`. Game over / revive / respawn are host-side, the same for everyone (PLAYER_DEATH.md 3, COOP.md).
- **Interactions (7)**: dllRichter has no interaction code of its own (no class slot beyond the routines table differs); doors, chests, switches, fountain / Grimoire, pickups, shops and grabs are host systems driving the shared states 0x20..0x24 / 0x35 (held by an enemy = 0x20, anim 0xfc = OPD 42). Chest loot uses his character id 5 for the item permission (COOP.md "Chests"; equip masks with bit 4, section 2). Nothing per character to build.
- **Draw (8)**: 62 OPD anims in `P_0S_RIC` (`godot/assets/players/0s_ric/object.json`; OPD 39 has no frames, 61 `COMMAND4@` is a copy; anim names above and as labels in `richter_render.gd`), DLL ids reach them through the table `0x83362240` (`animmap.json` "Richter"); both facings = the shared sprite mirror. **Sprite origin CONFIRMED**: the exe draws the body sprite at the player position and the body box is that position + the DLL rect (`0x82448dc8`, alucard.md Draw); his rect y2 = 23, so the feet are 24 px below the position = record +0x10 = -24 = `sprite_origin` (0, -24); the idle frame's lowest opaque row sits at feet - 1 = the box bottom (`richter_char_test`). vt+0x25c writes -23.0 (= y2, not the origin). Render `richter_render.gd` (step 12): every anim stands on the feet line inside its box. Status looks: look up OPD 1, held / death OPD 42, petrify OPD 54 / 55 (not built), co-op combo OPD 56..58 `gattai *` (state 0x24, not built), art anims in the attack docs. **Palette variants (read 2026-11-15, CHARACTERS.md "Colour variants")**: 8 colours = rows 0..7 of the `.col`, picked in the character select / lobby, row 0 during the stone anims 0x40..0x45; `Player.set_variant`. **Event 0xc** (the old "afterimage event") is the dust puff emitter: the shared slide / back-dash / landing dust is built in `Player` (2026-11-15, EFFECTS.md "Player DLL effect events").
- **Sounds and voices (9)**: bank `\data\sound\VX_RICHTER` (vt+0x448 `0x83371660`; `VXJ_` for Japanese), DLC pack 13 (`data/sound/VX_RICHTER.xwb`, 60 waves; the colour sets are `VX_RIC1..4_*` cues over the same waves). The DLL's cue-name table (vt+0x450 `0x83362ae0`, 0x72 entries, CONFIRMED) names `VX_RIC_ATK1..4` (variants 1..4; **5 / 6 empty**), `DAM1..4` (7..0xa), `OUT1/2` (0xb / 0xc), `RECOVER` (0xd), `PROVOC` (0xe), `CONDITION` (0xf), `FINISH1/2` (0x10 / 0x11), `WAZA01..10` (0x12..0x1b), `START_WAZA` / `ANSWER_WAZA` (0x1c / 0x1d), `WAZA11..14` (0x1e..0x21), `ETC1/2` (0x46 / 0x47), `WARP1/2` (0x50 / 0x51), partner names (0x52..0x5c), revive, temp, select, chat 1..9, title, subtitles (host / menu voices). Writers (CONFIRMED; `0x8337cc88` = the setter, unconditional when local; `0x8337cce0` = the 30 % roll the lash Enter uses): lash roll 1..4 at 30 % (attack docs), hurt 7..10, death 0xb / 0xc (random bit), look up 0xe (1.5 s), petrify 0xf, **the Tackle Enter writes 0x1e = `VX_RIC_WAZA11`** (no other art writes a voice; vt+0x45c = 0), co-op combo voices (state 0x24: 0x12..0x19 / 0x1b by `obj+0x29c`, 0x1c / 0x1d, partner names). **Bug fixed 2026-11-01:** Godot had no voice entry for him and played **Soma's** voices (lash, hurt, death, look-up PROVOC); now `SePlayer.VOICE_PREFIX["Richter"] = "VX_RIC_"`; the bank is converted by rebuild step 5f (`VX_RICHTER`) and copied by `se2godot.mjs` (`DLC_BANKS`); the Tackle voice is played from the art row (`"voice": 0x1e`, `VOICE_SUFFIX[0x1e] = "WAZA11"`). SE: jump, back-dash, slide (SE 4), dive kick, landing = the shared core's pushes; art SEs in section 3 (Tackle 0x18, Spin Kick 1, Sliding Kick 2, Uppercut 2, Somersault none); petrify SE 0xb8 / 0xb9 / 0xba and the combo pose SE 0x186 are not built. **Open:** the combo voice rows (state 0x24) are not played (co-op not built).
- **Camera and HUD (10)**: no camera call in the DLL beyond the shared core. HUD face `g_face04` (char id - 1; `godot/assets/ui/menu/g_face04.png` from pack 13), portrait frame **243** of `p_0s_ric` (record +0x18, HUD.md "Portrait"); HP / MP gauges shared. He drives no gauge of his own (Tackle 15 MP and Uppercut 5 MP are paid by the art matcher: section 3; no status icon).
- **Co-op and edge cases (11)**: skeleton / grave / revive path host-side and shared (COOP.md). The combo pose is state 0x24 (shared), not built. Interrupts and cancels are the shared core plus his own: the art tries (command matcher from the ground, jump and fall Updates; RB from the idle / walk / jump / fall Updates; LB only in the air; Sliding Kick only in the first 0.5 s of a slide), once-per-air flags `obj+0x349 / 0x34a / 0x34b` cleared on the ground (section 1), no Guard tries, the held whip 0x2a. Local only: the Update start checks need `obj+0x22c == 1` like every character. **Read 2026-11-15:** vt+0x268's two ids (0x21, 0x22) are the warp painting pose frames (`CharacterDef.warp_frames`, CHARACTERS.md "Host slots"); vt+0x244 has no caller and vt+0x24c is the DLC file flag (same section).

## Sonnet fix list (attacks, 2026-11-23 INFERRED sweep)
Opus sweep 2026-11-23 (Belmont-family INFERRED tags; jonathan.md has the full list). The Richter whip tag was fixed in place (release-anim timing CONFIRMED from the anim player; the links 14..15 impulse waits on a V log). Nothing to build that is Richter's own: the retro subweapons he throws get the candle reaction of jonathan.md BS-I-1 (R. Dagger ends on a candle; R. Axe / R. Boomerang / Javelin fly on), tested there.

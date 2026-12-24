# Yoko Belnades (dllYoko, DLC pack 14, char id 8)

> Layout (V 2026-11-01, M2/22): character doc; every attack has its own doc under attacks/. Attack facts were copied to the attack docs; bullets that belong to exactly one attack were moved there and left a pointer, tables and shared sections stay here.

## Playable character checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the character's DLL class and its states, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Section "Routines table"** (2026-11-01: word + constant-set compare of every state slot vs dllMaria (same DLC compiler) and dllSoma, class vtable slot by slot; new exe work: slide Enter / Update corrected, state 0x1d (vacuum), look-up delay 1.5 s, vt+0x244 / 0x248 / 0x268 / 0x448 / 0x450, 0x24 / 0x35).
- [x] 2. Stats and growth: base stats, level / EXP curve, HP / MP, equipment slots and rules, starting gear, difficulty and N-player scaling. **Section "Stats and growth"** (`player_yoko.def` record + `yoko.tres`).
- [x] 3. Ground movement: walk, run, backdash, crouch, slide, stairs / slopes, ledge behaviour, speeds and accelerations, collision box per stance. **Section "Movement"** (shared core; **slide SE 5 bug fixed**; slide slow-phase anim 0x1b and inherited shared gaps named there).
- [x] 4. Air movement: jump (variable height), double jump / glide, fall, kick / dive, landing, air control, one-way floors. **Section "Movement"** (no dive kick, vt+0x258 = 0).
- [x] 5. Defence: guard / shield, invulnerability windows, hurt reaction, knockback, ailments (poison, curse, petrify, freeze, stun), recovery. CLOSED 2026-11-22 (AIL-1..6 built: room-to-stand test 0x82455910, landing roll <=, death / revive reset, Glasya bubble + ghost head flags, Co-op partner frees the stone; `player_ailments_ail_test`; the online ailment sync is M5). Notes: **section "Body ..."** (no guard / shield, hurt states shared; player ailments built 2026-11-02 ([PLAYER_AILMENTS.md](../PLAYER_AILMENTS.md); status look built 2026-11-15; the apply text pop-up, stone dust (event 6) and stone anim freeze read and built 2026-11-22 (AT-P1-4, `StoneDust`, `GuardText` types, `player_ailments_test`); step 5 closed by AIL-1..6; freeze / stun do not exist in the exe); her state 0x1d (Persephone's vacuum) read and built 2026-11-15 (`Player._vacuum_step`)).
- [x] 6. Death and revive: death state, game over, co-op revive, respawn point. **Section "Body ..."** (audit + `yoko_char_test`).
- [x] 7. Interactions: doors, chests, switches, fountain / Grimoire, items and pickups, shops, ladders, held objects, grabs by enemies. **Section "Body ..."** (no character code beyond 0x1d; shared host systems).
- [x] 8. Draw: every body anim and its id, pivots, palette variants, both facings, afterimages and status looks. **section "Body ..."** (40 anims, map, render; sprite origin checked; colour variants (`c_yoko.col`, 12 CSR) read 2026-11-15 (CHARACTERS.md "Colour variants"); event 0xc = dust, built 2026-11-15 in `Player`; no body trail (ability mask without bit 2)).
- [x] 9. Sounds and voices: every SE / voice id with its trigger. **Section "Body ..."** (DLL cue table read; **Soma-voice bug fixed**: `VX_YOK_` bank converted from DLC pack 14 and exported; slide SE 5).
- [x] 10. Camera and HUD hooks: camera targets and limits, gauges, status icons the character drives. **Section "Body ..."** (audit).
- [x] 11. Co-op and edge cases: N players, simultaneous hits, state interrupts, cancel rules. **Section "Body ..."** (audit; vt+0x268 = warp painting pose, vt+0x244 has no caller: CONFIRMED 2026-11-15, CHARACTERS.md "Host slots").
- [x] 12. Docs, render and test: values tagged and in FACTS.md; a render of every anim; a test for each rule. **Done 2026-11-01:** `godot/tests/tools/yoko_render.gd` (all 40 OPD anims, both facings, body boxes; checked by eye: feet on the line, box on the body, mirror lines up), `yoko_char_test` (record, boxes, sprite origin, no dive kick, double jump / slide + SE 5 / back-dash / look-up PROVOC 1.5 s / death / petrify anims, voices), FACTS lines.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Holy Flames / Holy Lightning / Blue Splash host objects: link by count and category (INFERRED, as maria.md 3): shipped.
    - Level byte `type` = copies held - 1 (INFERRED): shipped; sets the object count.
    - Caster cast point = body centre `0x82448730`; vertical offsets (INFERRED from a garbled decompile): shipped.
    - Re-hit = `o28` frames / 59.94 (unit INFERRED): shipped.
    - Per-object re-hit keys (each blade / bolt a separate source, INFERRED): shipped as built.
    - DLL entry type 7 -> factory case 6 map: never found (INFERRED); open.
    - Cast voice per spirit (`vt+0x45c(7, row)` `0x83401280`): listed as shipped by mistake; the values are CONFIRMED (2026-12-13) built 2026-12-13 (`54e857e`).
    - Shared core gaps (M2/23): not Yoko's own.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    - agrees (class overrides, names only, INFERRED until the Xenon routine agrees): PS3 `DllYoko` (`_ZTV7DllYoko`, 24 own overrides) against the Xenon class vtable table above, anchors at PS3 slot = Xenon vt/4 + 2: GetID / GetCharacter (145 / 146) = vt+0x23c / 0x240 `char_id` 8; GetName (147) = vt+0x244 dead getter; IsFemale / IsDLC (148 / 149) = vt+0x248 / 0x24c `li 1` (slide SE 5, vacuum catch, DLC files); **IsEnableKick (152) = vt+0x258 = 0 = dive kick refused** (`dive_kick = false`; the name confirms the doc's "dive kick refused"); GetDllInfo (153) = vt+0x25c spawn offset 1.0; GetOpdFileName (154) = vt+0x260; GetOpdAnimeTable (155 / 285) = vt+0x264 / 0x470 anim table `0x833f21b0` (one extra Xenon slot from 285 on); GetOpdPatternNo (156) = vt+0x268 warp frames 0x52 / 0x62; GetDefaultCollision (166) = vt+0x290 body rect -4,-40,4,-1; IsUseEquipWeaponData (265) = vt+0x41c (Yoko: weapon sound never, FACTS "Weapon sound rec+0x2e"); GetSoundLoadPath / GetVoiceStrLabel (276 / 278) = vt+0x448 / 0x450 voice bank + cue table; GetSkillVoiceID (281) = vt+0x45c(7, row) cast voice per spirit (CONFIRMED per spirit, section 5); **GetCleanerDamageVoiceID (287) = Xenon vt+0x478 `li 0x4a`** = the voice when Persephone's vacuum catches her (`VACUUM_VOICE["Yoko"] = 0x4a`, `player.gd`, built). The routines table cell "vt+0x44c / 0x478 ... weapon-sprite draw parameters" mislabels 0x478: it is this cleaner-damage voice, not a draw parameter (doc text fix only, the behaviour is already built; 0x44c = PS3 GetSoundLoadLabel is audio plumbing).
    - agrees (action vtables): the 4 `YokoAction_*` classes = AttackStand / AttackSit / AttackAir = 0x17..0x19 (staff swing, spirit casts: YokoAttack / YokoSpells, audited in the attack docs) and **Sliding = state 0xa** (his own Update picks anim 0x18 or 0x1b by the floor angle `obj+0x50`, the doc's slide row `0x834016e0`). Every other state is the shared core, matching the doc's "1..0x16, 0x1a..0x24, 0x35 shared core"; the vacuum state 0x1d has no own class (shared `PlayerActionBase`-style, built as `Player._vacuum_step`). No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    - names for the class and its 4 states plus the real name of vt+0x478 (`GetCleanerDamageVoiceID`) and vt+0x258 (`IsEnableKick`); no new values. The spirit cast voice table (vt+0x45c) would need a Ghidra read of the PS3 body, not available from names.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    - Cast voice per spirit (`vt+0x45c(7, row)`): CONFIRMED 2026-12-13 from the Xenon body `0x83401280` (section 5); PS3 name `GetSkillVoiceID(PLAYER::WEAPON::TYPE, unsigned int)` matches the two arguments.
    - Holy Flames / Lightning / Blue Splash host objects, level byte, cast point, re-hit unit, per-object re-hit keys, entry type 7 -> case 6 map: stay INFERRED / open; they belong to the spirit shot / cast objects (attack docs), no `DllYoko` method carries them. The INFERRED note is unchanged. Shared-core gaps: M2/23.

## Attacks
- [Staff (weapon type 15): Yoko's staff swing](../attacks/weapon-type/staff.md) (weapon-type)
- [Holy Flames (Yoko B-slot spell 0)](../attacks/spell/holy-flames.md) (spell)
- [Blue Splash (Yoko B-slot spell 1)](../attacks/spell/blue-splash.md) (spell)
- [Holy Lightning (Yoko B-slot spell 2)](../attacks/spell/holy-lightning.md) (spell)

RE inventory of what the game does for Yoko: her DLL (states, the staff swing, the three spirit casts), the data rows (Belnades Staff, the three spirit records) and where
the host objects live. **Inventory only, no Godot kit yet** (build plan: roadmap M2/18). Source: `dllYoko.dll` (package 14, `_scratch/rebuild/dlcpk/10/data/player`, unpatched
DLC DLL, base 0x833f0000), decompiled 2026-10-28 with `tools/ghidra/decomp_player_dll.bat Yoko _scratch\rebuild\dlcpk\10\data\player\dllYoko.dll 833f3e00 ba0 8340f470
8340f4c0` to `re/dllYoko_decompiled.c` (492 functions); constants read from the PE image (`tools/xex_extract.mjs`, `tools/ghidra/ppcd.py`). Host side: `re/xe_decompiled.c`.
Data: `player_yoko.def` (DLC_CHARACTERS.md), `weaponset` row 113, `spiritset.dat`, `godot/assets/players/yoko` (OPD), `animmap.json` key `Yoko` (table `0x833f21b0`).
Anim ids are DLL ids; `OPD n` = anim n of `p_yoko.opd` through the anim map. Facing: `obj+0x250 == 0` = right. "t" = ticks of 1/60 s. Tags per METHOD.md. Sibling doc: maria.md (same
DLL layout, same host queue; read it for the shared parts).

## 1. Object, movement, state table (CONFIRMED)
- Object 0x348 bytes (factory `0x83400000`); the state list `0x83400090` creates states **1..0x24 and 0x35** (**no 0x25+**: no RB state; her RB slot is empty). Character id **8**
  (vt+0x240 `0x83401058` = `li r3, 8`).
- **Movement = the shared core, no Yoko value.** Only 8 of 492 functions differ from every other player DLL by normalized decompile text: the state list, the staff / cast states 0x17 and
  0x18 and 0x19 (`0x834012c8`, `0x834013d0`, `0x83401518`), the slide (state 0xa) Update (`0x834016e0`), the slide Enter helper (`0x83408af8`), the fall Update (`0x83407c18`) and the state 0x24
  Update (`0x8340b5e8`). **Corrected 2026-11-01 (checklist step 1):** `0x83408af8` is the **slide** Enter helper (state 0xa Enter `0x83401628` calls it; anim 0x18, SE **5** `SE_PL_SLIDE2` because vt+0x248 = 1, else 4), not the back-dash Enter; the back-dash Enter `0x83408720` pushes SE 3 as everyone's. The slide Update picks anim 0x18, or **0x1b** while the floor angle `obj+0x50` is past -+0.125 x `obj+0x2c8` in the facing direction (the old "|vx| <" reading is wrong, see the slope bullet below) (Soma's picks 0x17 / 0x18 the same way); the other differences are register allocation and state-object field offsets (routines table below). A float-pool comparison over the
  shared functions finds only a swapped neutral slot, no gameplay value. Back-dash numbers are the core's. So walk, jump, double jump, slide, back-dash, landings = CHARACTER_PHYSICS.md.
  No commands, no martial arts, no guard, no held staff (ability bits and command table 0, as Maria). The 0x21 look state sets no Yoko-specific value.
- **Body rect** (vt+0x290 `0x834011b8`): standing **-4, -40, 4, -1**, low posture **-4, -16, 4, -1** = **Soma's rect** (`Rect2(-4, -40, 8, 39)` / `Rect2(-4, -16, 8, 15)` from the feet, the host position is the feet).
- **No dive kick** (2026-10-31): the shared kick request asks vt+0x258 ("kick allowed"), which is `0x8340cc28` = `li r3, 0` for Yoko (Soma, Jonathan, Maria, Richter: `li r3, 1`; PLAYER_SYSTEMS.md 5c); Godot `yoko.tres` `dive_kick = false`.
- vt+0x3ac `0x8340b0f8` = 1 weapon OPD set; vt+0x414 stroke pick `0x8340cc28` returns 0 (no weapon-id dependent stroke).
- State 0x24 Update (`0x8340b5e8`, the revival / down sequence shared by all DLLs) picks its voice cue from the per-character table `{0x12, 0x13, 0x14, 0x15, 0x16, 0x17, 0x18, 0x19, 0x1b}` by `obj+0x29c`: cue ids
  in Yoko's own bank (`VX_YOKO`), not gameplay.

| State | What | Enter / Update / end |
|---|---|---|
| 1..0x16, 0x1a..0x24, 0x35 | shared core | |
| 0x17 / 0x18 / 0x19 | **staff swing** stand / crouch / air; **spirit casts** (kinds 2..5) | `0x834012c8`/`0x834013b0`/`0x834013c8`; `0x834013d0`/-/-; `0x83401518`/-/- (vt `0x833f3130`, `0x833f3148`, `0x833f3160`) |

## 2. The staff (X button; kind `obj+0x260 == 0`) - CONFIRMED code, hit rule CONFIRMED (3c)
(Moved verbatim to [attacks/weapon-type/staff.md](../attacks/weapon-type/staff.md).)

## 3. Spirit casts (B slots; kinds 2..5) - CONFIRMED code, host objects INFERRED
- Gate and MP as maria.md 3 / charlotte.md 3 (host `0x82450c88`; slots 8..11 = B, Up+B, Side+B, Down+B). `obj+0x138` = the spirit row **0 Holy Flames, 1 Blue Splash, 2 Holy Lightning**.
- Stand Enter `0x834012c8` / air Enter `0x83401518` (crouch `0x834013d0` rewrites to the stand state 0x17, she stands up): the anim by row, stand and air alike:
  | Row | Spirit | Anim (DLL id -> OPD) |
  |---|---|---|
  | 0 | Holy Flames | **0xef -> OPD 23** (16 steps, **49 t**) |
  | 1 | Blue Splash | **0xde -> OPD 24** (19 steps, **66 t**) |
  | 2 | Holy Lightning | **0xdf -> OPD 25** (15 steps, **50 t**) |
  | other | - | 0xef |
  (the air Enter uses the same ids; Maria's air Hymn refusal has no counterpart: **all three spirits can be cast in the air**.)
- The Enter pushes `(row, type 7, 0, 0)` into the host queue (`0x8340cdb8`, 0x2c-byte entries at `obj+0x1a8`) **at once**, then asks the host `vt+0x45c(7, row)` for the voice cue and stores it in the voice slot
  `obj+0x320` (`0x8340d9d8`, only when not busy). No charge, no held cast: nothing tests B being held. The state ends with the anim (no recovery).
- **Host objects** (INFERRED link, same method as maria.md 3): queue type 7 -> object factory `0x82487ef8` **case 6** = three ids: id 0 -> `0x82542440` (**Holy Flames**, 0x188 bytes, vtable `0x821eff10`, loader `0x82542558`),
  id 1 -> `0x825405d8` (**Blue Splash**, vtable `0x821efe30`), id 2 -> `0x82543880` / ctor `0x82543960` (**Holy Lightning**, vtable `0x821efff8`). Each ctor calls the common base `0x82534a18(this, name, owner, **6**, id, 8, level)` =
  category 6, which the damage function `0x82533878` maps to the **spirit record**; three ids match the three `spiritset` rows. **Sprites (CONFIRMED loader arguments)**: Holy Flames `data/opd/skill/ub/p_ub11.opd`, Blue Splash and
  Holy Lightning `skill/ub/p_ub12.opd`. The objects are traced in section 3a.

## 3a. The three spirit objects (traced 2026-10-29: ctors, vtable slots, state machines; tags per line)
Common (CONFIRMED): base update `0x824822b8` calls vt+0x64 (owner tracking) and `0x824823a0` calls vt+0x68 (the state function) and integrates the velocity `obj+0x44`. Damage regions are built every tick: Holy Flames
by `0x82542b80` and Holy Lightning by `0x824844b8` from the **frame boxes of the child sprites** (OPD boxes, current frame), Blue Splash by its own `0x82541648`. The level byte (`type` = copies held - 1, INFERRED link) is the
ctor argument and sets the object count. The caster's body centre is `0x82448730` (the cast point; the lane arithmetic of the owner offsets is garbled in the decompile, the vertical offsets below are INFERRED from it).
- **Holy Flames** (one object; update `0x82542878`, boxes `0x82542b80`, ... moved verbatim to [attacks/spell/holy-flames.md](../attacks/spell/holy-flames.md).
- **Blue Splash** (**n = 4 / 5 / 6 / 7 blades** for type < 2 / < 4 / < 6... moved verbatim to [attacks/spell/blue-splash.md](../attacks/spell/blue-splash.md).
- **Holy Lightning** (**n = 2 / 3 / 4 / 5 bolts** for type < 2 / 2 / 3 /... moved verbatim to [attacks/spell/holy-lightning.md](../attacks/spell/holy-lightning.md).
- Gaps (3c settled the homing, target pick, left rank, bounce, level source and the wind-up box from code): ~~the blade box direction~~ (toward the tip, blue-splash.md, BS-B1), ~~the Holy Lightning pick miss~~ (holy-lightning.md, HL-T1), Blue Splash blade counts above 4 and the 1 s flight limit (constants from the code, never seen in a log),  the cosmetic particle objects (Flames sparks, ice puffs, lightning chain / sparks), the blend modes, the second Holy Lightning resource (`0x821e0b7c` / 0xd6: a particle id, not a strike) and any `ub12` palette variant per spirit.

## 3b. Live measurements (Xenia Canary, 2026-10-29, `tools/ce/spell_log.py`, logs `_scratch/yoko/yoko_blue|bolt|flames`; MEASURED)
Object layout (blade and bolt alike): world position floats at **+0x2c / +0x30**, velocity **+0x44 / +0x48**, Blue Splash state **+0x170**, state timer (s) **+0x184**, speed **+0x18c**, blade index / count **+0x198 / +0x194**,
facing flag **+0x17c = 0 facing right, 1 facing left** (corrected 2026-10-29 with `yoko_blue2`: every cast of the first log `yoko_blue` came after a turn to the left, state 5 at tick 140). Frames are 1/60 s ticks. The logger's full-memory scan needs seconds per pass, so the hover phases of most casts and everything of the 0.8 s Holy Flames were missed
(one cast, `yoko_blue` ticks 846..921, shows a whole blade; the others start in flight). Body centre = (player x, player y - 20.5) (player y = feet), matching the rect -40..-1.
- **Blue Splash (4 blades per cast in all casts logged, level not varied... moved verbatim to [attacks/spell/blue-splash.md](../attacks/spell/blue-splash.md).
- **Holy Lightning (2 bolts per cast, facing right at +30 and -30 deg)**... moved verbatim to [attacks/spell/holy-lightning.md](../attacks/spell/holy-lightning.md).
- **`yoko_blue2` (2026-10-29, 2 casts: left at tick 112 after a turn, ri... moved verbatim to [attacks/spell/blue-splash.md](../attacks/spell/blue-splash.md).
- **`yoko_bolt2` (2026-10-29, 3 casts, 2 bolts each = level 1 or 2; MEAS... moved verbatim to [attacks/spell/holy-lightning.md](../attacks/spell/holy-lightning.md).
- **Holy Flames (MEASURED, `yoko_flames2`, 6 casts: 3 on the ground, 3 i... moved verbatim to [attacks/spell/holy-flames.md](../attacks/spell/holy-flames.md).

## 3c. Code-settled questions (2026-10-29, host `0x82544108`, `0x82534650`, `0x82540e14`, `0x82541ab0`, `0x823ca6d8`; no recording needed)
- **Holy Lightning target pick (CONFIRMED)**: at state 2 after 0.2 s (`D... moved verbatim to [attacks/spell/holy-lightning.md](../attacks/spell/holy-lightning.md).
- **Homing unit (CONFIRMED)**: state 3 calls `0x82534650(k, out, bolt po... moved verbatim to [attacks/spell/holy-lightning.md](../attacks/spell/holy-lightning.md).
- **Blue Splash facing (left and right cast)**: the angle of blade i doe... moved verbatim to [attacks/spell/blue-splash.md](../attacks/spell/blue-splash.md).
- **Blue Splash first hit / wall (CONFIRMED)**: after-hit `0x82541ab0` a... moved verbatim to [attacks/spell/blue-splash.md](../attacks/spell/blue-splash.md).
- **Level source (CONFIRMED for the rule)**: `0x823ca6d8(char, category, id)` (called by the host cast request `0x8244ce88`, CHARACTERS.md) returns the **high nibble of the item's save byte = copies held, capped 9** for categories 6, 7 and 8 alike (the other categories use the experience table);
  the factory gets `max(level - 1, 0)`. Spirits go through category 6 (ctor `0x82534a18` argument), so level = copies held is the rule. Not re-checked: that the cast request passes category 6 (not 7) for Yoko's queue type 7; both read the same nibble, so the level is the same.
- **Staff wind-up box**: the host box pass `0x8244a450` is generic. The ... moved verbatim to [attacks/weapon-type/staff.md](../attacks/weapon-type/staff.md).
- **Casting in the air**: nothing to read: the Enter `0x83401518` (air) pushes the same request with no floor test and the objects test no floor (blades / bolts / flames, 3a / 3b); logged air casts of Holy Flames ran to the end (3b). CONFIRMED.

## 4. Data and damage
`spiritset.dat` (SPRT, 3 rows x 62 B; `assets/json/spiritset_named.json`), row = `obj+0x138`:

| Row | Spirit (global id) | MP o24 | ATK L1 o1c | Max o1e | Re-hit o28 (f) | o08 | o0a | o0c | o26 | Item id |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Holy Flames (111) | 8 | 10 | 80 | 10 | 150 | 1 | 72 | 2 | 2161 |
| 1 | Blue Splash (112) | 12 | 9 | 72 | 1 | -200 | 9 | 20 | 2 | 2162 |
| 2 | Holy Lightning (113) | 15 | 8 | 64 | 14 | 100 | 1 | 96 | 3 | 2163 |
Texts: Holy Flames "Blast enemies with fire.", Blue Splash "Generate blades of ice.", Holy Lightning has a text too (`assets/json/spiritset_named.json`). The element-mask reading of o0c (72 = bits 3 + 6, 20 = 2 + 4, 96 = 5 + 6) is not confirmed.
- **Damage (CONFIRMED, `0x82533878` category 6 + `0x82533608`)**: `d = o1c + (o1e - o1c) x 0.125 x type`, no weapon-mastery factor, then `d + (d / 64 + 0.25) x INT` (Yoko's INT is **8**, the highest of the
  roster); `type` = level byte 0..8 (copies held, INFERRED as maria.md 5). Re-hit = `o28` frames / 59.94 (`0x82533c60` category 6 reads `+0x28`, unit INFERRED). Cost = `o24` at the press (host).
- Item model: kind 10 ids 2161..2170; her id list (record +0x8c) = 2161..2163; start slots 8..11 = Holy Flames, Holy Lightning, Holy Flames, Blue Splash; weapon Belnades Staff; Casual Clothes; no RB item. HP 300, MP 100,
  STR 4, INT 8, CON 4, MND 6, LCK 5.
  status fields `playerFIRE / playerICE / playerTHUN`); there is **no spirit object, no staff and no cast logic**. Nothing to compare (the elements exist as resist stats only). Nothing taken.

## 5. Sounds
Cue numbers are indices into Yoko's banks (`VX_YOKO` / `VXJ_YOKO`, subtitles `VX_YOK_SUBTITLE1..5`): the cast voice comes from `vt+0x45c(7, row)` = `0x83401280` (CONFIRMED 2026-12-13, listing): type 7 only, row 0 / 1 / 2 -> cue id 0x1e / 0x1f / 0x20 (`VX_YOK_WAZA11 / 12 / 13`), anything else 0; the revival voices `{0x12..0x19, 0x1b}`; Holy Lightning's object loads effect 0xd6. Variant -> cue name: the DLL table (section "Body ..." step 9, 2026-11-01). (The old "back-dash voice 4 / 5" was the slide SE 4 / 5, corrected in section 1.)

## 6. Open / INFERRED
1. Section 3a gaps: closed (blade boxes BS-B1, particles HF-S1 / TR-3 / HL-C1 / HL-S1, target pick HL-T1 2026-12-24). The left-cast anchor and rank are MEASURED (`yoko_blue2`). 2. The wind-up box is settled by the shared host path (3c); V to see it in play.
3. DLL entry type 7 -> factory case 6 map (never found; by id count and category numbering). 4. (settled, 3c: level = copies held.) 5. (settled, 3c: air casts need no floor.) 6. Per-object re-hit keys (each blade / bolt is a separate damage source here, INFERRED).

## 7. Build status (2026-10-29, `godot/characters/yoko/`, test `tests/characters/yoko_test.gd`, not seen in play)
Built: `yoko.tres` (stats HP 300 / MP 100 / STR 4 / INT 8 / CON 4 / MND 6 / LCK 5, Soma's body rect, slot mask 0x4ffc), `YokoKit`, `YokoAttack` (staff on X only, anims 0x49 / 0x4a / 0x4b + recovery 0x4d / 0x4e, weapon row 113 = global id 164,
no weapon sprite; **hit box = OPD box 1 of every swing frame that has one, wind-up included**, section 2), `YokoSpells` (rows 0..2 of `spiritset`, anim 0xef / 0xde / 0xdf, cost o24, damage formula of section 4 with level = copies held, re-hit o28, air
allowed, pushed at the Enter; **n shots per cast: 1 flame, 4..7 blades, 2..5 bolts**), `YokoShot` (**the traced objects of section 3a**: Holy Flames ub11 anim 0 following the caster with the frame boxes, Blue Splash ring + launch + three-square blades,
Holy Lightning homing bolts), registry line (id 8), `START_EQUIPMENT["Yoko"]` (164, Casual Clothes 747, slots 8..11 = 2161 / 2163 / 2161 / 2162), solo-lobby row (placeholder: last row, always enabled), HUD face via `Player.face_id` (g_face07).
`spiritset_named.json` is copied to `godot/assets/json` by rebuild step 2c. No RB skill, no commands. Not built: the cosmetic particles (section 3a gaps).

## 7a. Original build plan (roadmap M2/18)
1. `characters/yoko/`: `CharacterDef` from `player_yoko.def` (body rect = Soma's); `YokoKit` = `CharacterAttack` (staff: anims 0x49 / 0x4a / 0x4b with recovery 0x4d / 0x4e, frame-box hits) + `CharacterSpells`
   (rows 0..2 -> 0xef / 0xde / 0xdf, push at the Enter, MP at the press, damage by the formula, air allowed) ; no RB, no commands. Reuse the Charlotte spell scaffolding.
2. Placeholder shots first: Holy Flames a flame burst in front (ub11), Blue Splash ice blades (ub12), Holy Lightning a strike (ub12) with real cost / damage / cast timing. Test `yoko_test.gd`.
3. Opus RE (section 6.1) for the real objects, then V checks in play.

## Routines table (checklist step 1, 2026-11-01)
Method: unpatched DLC `dllYoko.dll` (`_scratch/mx/Yoko.pe`, base 0x833f0000) against **dllMaria** (`_scratch/mx/Maria.pe`, base 0x83480000: same DLC compiler, so most slots are word-identical up to register allocation) and patched dllSoma (`_scratch/somatu/soma.pe`) with the Charlotte session scripts (word compare after following 4-word stubs; per state slot **the set of float / double constants and `li` immediates reached through `bl` calls**, depth 12). State list from the init `0x83400090` (pointers `p[0x17 + state]`; 0x24 / 0x35 read by hand: objects `0x833f3910` / `0x833f3924`), class vtable **`0x833f2cb0`** (vt+0x23c / 0x240 at `0x833f2eec`), object 0x348 bytes (factory `0x83400000`). Result: **no state slot reaches a float that Maria's or Soma's lacks** (the "Maria-only" -3 / 0.4 / 9 / 0.01 come from the function-end heuristic running past Maria's voice-push helper `0x8349b6b8`, whose text is identical to Yoko's `0x8340db60`). Where texts differ, the decompiles were diffed by hand: landing Enter `0x83407fe8`, held Update `0x8340ad98` and the slide Update `0x834016e0` are Maria's code with the same constants (registers swapped, slide-object flag at +0x24 instead of +0x20).

| State | Enter / Update / slot 2 | What | Status | Godot |
|---|---|---|---|---|
| 1, 5, 8 | `83406598/834066e0/834068a0`, `83406960/83406a30/83406b58`, `83407530/83407688/834077b0` | idle, turn, walk family | FAITHFUL (shared) | `Player._physics_process` ground branch |
| 2, 3, 4, 7, 9, 0x15 | `83406d30/83406dc0`, `83406fb8/83407048`, `83407168/83407210`, `83407328/834073b8`, `83407870/834066e0`, `83406f00/83406dc0` | stand / crouch transitions, crouch walk | FAITHFUL (shared) | `Player` crouch / posture |
| 6 | `83408720/83408858/83408aa8` | back-dash (anim 0x2a = OPD 19, SE 3) | FAITHFUL (shared) | `Player` dash |
| 0xa | `83401628/834016e0/83408da8` | slide: Enter -> `0x83408af8` (anim 0x18, SE 5 by vt+0x248); Update 0x18 / 0x1b by the floor angle `obj+0x50` (corrected 2026-11-02) | FAITHFUL (SE 5 fixed 2026-11-01, slope anim built 2026-11-22) | `Player` slide, `soma_remap` 0x17 -> OPD 20, `CharacterDef.slide_se2` |
| 0xb..0xe | `83409168/834092c0`, `83409578/83409658`, `83408ed0/83409418`, `83409780/834097c8` (slot 2 `834098b0`) | jump, double jump (anim 0x20 = OPD 10), damped rise, cut | FAITHFUL (shared) | `Player._air` |
| 0xf | `83407bc0/83407c18/83407e60` | fall | FAITHFUL (shared) | `Air.FALL` |
| 0x11..0x14 | `83407fe8`, `83408180`, `83408248`, `83408500` (Updates `834080b0`, `83408360`, `83408618`) | landings | FAITHFUL (shared) | `Player._land` |
| 0x16 | `834098d8/83409ae8` | dive kick: code present, never entered (vt+0x258 = 0) | FAITHFUL (`dive_kick = false`) | `CharacterDef.dive_kick` |
| 0x17 / 0x18 / 0x19 | `834012c8/8340c210/8340c340`, `834013d0/8340c568/8340c668`, `83401518/8340bea0/8340bf60` | **Yoko's own**: staff stand / crouch / air, spirit casts | attack docs | `YokoAttack`, `YokoSpells` |
| 0x1a, 0x1b, 0x1c | `83409dd0/83409f38`, `83409fa0/8340a0a8`, `8340a110/8340a1d8` | hurt flinch, types 3/4, knockback hop | FAITHFUL (shared) | `PlayerDamage`, `Player.knockback` |
| **0x1d** | `8340a268/8340a338` | **caught by Persephone's vacuum** (host hit type 0xd, allowed because vt+0x248 = 1): posture 0, velocities 0, anim 0xfd = OPD 32; Update back to idle once the host clears `obj+0x2b4` (same code as Charlotte's) | FAITHFUL (2026-11-15: `Player._vacuum_step`, enemies/pros.md "Suction", `vacuum_catch_test`) | none |
| 0x1e | `8340a3d8/8340a550` | petrify (shared code; anim 0x41 / 0x40 = OPD 38 / 37) | FAITHFUL (one look) | `PlayerAilments`, `Player.stone` |
| 0x1f | `8340a8f0/8340aba8/8340ac48` | death (anim 0x46 = OPD 28) | FAITHFUL (shared) | `Player.die`, `_dead_step` |
| 0x20 | `8340ac90/8340ad98` | held by an enemy (anim 0xfc = OPD 26) | FAITHFUL (shared) | `Player.held_by` |
| 0x21 | `8340af88/8340b038` | **look up** (anim 6 = OPD 22): the Enter stores **1.5** (`[0x833f20dc]`) to +0x14 (no override, unlike Charlotte 5.65 / Maria 3.42); the Update writes voice 0xe `VX_YOK_PROVOC` once when the state time reaches it | FAITHFUL | `Player.look_up`, `CharacterDef.look_up_voice_time` (default 1.5) |
| 0x22, 0x23 | `8340b100/8340b240`, `8340b358/8340b380` | host-driven states | as the shared core | shared `Player` |
| 0x24 | `8340b420/8340b5e8/8340b920` | co-op combo pose (anim 0xed = OPD 35, SE 0x186; Update voices `{0x12..0x19, 0x1b}`) | NOT BUILT (co-op, shared) | none |
| 0x35 | `8340bb20/8340bc08/8340bd88` | shared host request state | as the shared core | shared |
| 0x25+ | none | no RB state (RB slot empty) | FAITHFUL (absent) | none |

Class vtable `0x833f2cb0`, the slots that differ from Maria's `0x83482ca8` (every other slot reaches the same code; the stat getters vt+0x2e4..0x308 differ only in their data addresses):

| Slot | Yoko | Maria / Soma | Meaning | Godot |
|---|---|---|---|---|
| vt+0x23c / 0x240 | `li r3, 8` | 9 / 1 | character id | `char_id = 8`, `weapon_char_id = 8` |
| vt+0x244 | `li r3, 7` | 8 / 0 | **no caller** (CONFIRMED 2026-11-15: no `lwz 0x244` -> `mtctr` in the whole exe .text except an enemy net-sync class, none in the DLLs; not the skill kind, which comes from the character record +0x314): dead getter | none needed |
| vt+0x248 / 0x24c | `li r3, 1` | Maria 1 / Soma 0 | slide SE 5 **and** Persephone's vacuum may catch her (state 0x1d) | `CharacterDef.slide_se2 = true`; vacuum built 2026-11-15 (`Player._vacuum_step`) |
| vt+0x250 / 0x254 / 0x258 | `li r3, 0` | Maria 1 at 0x258 | 0x258 = dive kick refused | `dive_kick = false` |
| vt+0x25c | writes 1.0 (`[0x833f2c84]`) | Maria another value / Soma 1.0 | spawn offset (record +0x10 = 1): position at the feet | `sprite_origin` 0 |
| vt+0x264 / 0x470 | anim table `0x833f21b0` | own | DLL anim id -> OPD (`animmap.json` "Yoko") | `CharacterDef.opd_of` |
| vt+0x268 (idx) | idx 0 -> **0x52**, 1 -> **0x62** | own ids | **warp painting pose** (CONFIRMED 2026-11-15, CHARACTERS.md "Host slots"): two OPD frames of the body sprite; host `0x8244a1c0` (skeleton form: 0x1e / 0x15) -> warpFrame sequence `0x823abb58` state 4 picks idx 1 at rand(0, 100) < 21, the swallowed copy shows that frame after the swirl passes pi/2, state 5 plays voice 0x51 (idx 1) / 0x50 (idx 0) | `CharacterDef.warp_frames` |
| vt+0x290 | `0x834011b8` | own | body rect -4,-40,4,-1; low -4,-16,4,-1 (section 1) | `body_box`, `low_box` |
| vt+0x3ac | `li r3, 1` | own | weapon OPD count (no weapon sprite, the staff is in her frames) | staff.md |
| vt+0x448 / 0x450 | `\data\sound\VX_YOKO` (`VXJ_YOKO` by language) / cue-name table `0x833f2a10` (0x72 entries) | own | voice bank, variant -> cue (step 9) | `SePlayer.VOICE_PREFIX["Yoko"]` |
| vt+0x44c / 0x478 | `li r3, 0` / `li r3, 0x4a` | own | PS3 names: vt+0x44c = `GetSoundLoadLabel` (audio plumbing); vt+0x478 = `GetCleanerDamageVoiceID` = 0x4a, the voice when Persephone's vacuum catches her (built, `VACUUM_VOICE["Yoko"] = 0x4a`) | attack side (staff.md) |
| vt+0x45c, 0x46c, 0x480..0x49c | own | own | cast voice ask (type 7), staff / cast states | attack docs |

## Stats and growth (checklist step 2, 2026-11-01)
- Base record `player_yoko.def` (one `player_default.def` record behind `u32 count = 1`, DLC_CHARACTERS.md; CONFIRMED by layout): char id 8, +0x10 = 1, +0x14..0x1a = 0, 22, **156** (portrait frame), 1, HP 300, MP 100, STR 4, INT 8, CON 4, MND 6, LCK 5, slot bits **0x4ffc**, start gear Belnades Staff 164 (slot 0), Casual Clothes 747 (3), spirits 2161 / 2163 / 2161 / 2162 (slots 8..11), no RB item; name `Yoko`, model `yoko/p_yoko`, kind 2, 3 ids 2161..2163. Godot: `yoko.tres`, `ItemCatalog.START_EQUIPMENT["Yoko"]`; checked by `yoko_char_test`.
- No EXP / level (GAME_REFERENCE.md "Loot and leveling"); the DLL writes no stat (getters = the shared code). Growth = spirit levels (copies held, section 3c), staff mastery (shared host code, staff.md) and equipment.
- Difficulty and N players: no DLL read; enemy-side scaling only (COMBAT.md `0x82240538`). CONFIRMED (code absence in the DLL).

## Movement (checklist steps 3 and 4, 2026-11-01)
- All movement states reach the shared core's values (routines table): every ground and air value is the Soma audit (PLAYER_PHYSICS.md: jump -290, cut 630, damp 12, double jump -203, landings 200 / 400, fall 480; CHARACTER_PHYSICS.md: back-dash 270 px/s 0.4 s, slide 270 / -540 0.6 s; PLAYER_AUDIT.md rows). Godot runs Yoko through the same `Player` code.
- Boxes: standing -4,-40,4,-1 and low posture -4,-16,4,-1 from the feet (vt+0x290) = `Rect2(-4, -40, 8, 39)` / `Rect2(-4, -16, 8, 15)`. Slide box: shared, not read.
- Anims: double jump 0x20 = OPD 10, back-dash 0x2a = OPD 19, slide 0x18 = OPD 20 (slope anim 0x1b = OPD 21), landings 0x23 / 0x25 / 0x26 / 0x27 = OPD 12 / 12 / 13 / 13, look up 6 = OPD 22 (`animmap.json` "Yoko").
- **Slide SE (bug fixed 2026-11-01):** the slide Enter helper `0x83408af8` pushes `5 if vt+0x248() else 4`; vt+0x248 = 1 for Yoko, so **SE 5 `SE_PL_SLIDE2`**. Godot pushed SE 4; now `yoko.tres` `slide_se2 = true`.
- **Slide slope anim (BUILT 2026-11-22, AT-P1-5, `Player.slope_slide`):** the slide Update switches the anim to 0x1b (OPD 21) while the host float `obj+0x50` is past -+0.125 x `obj+0x2c8` in the facing direction (a floor angle steeper than pi/8 going down, CONFIRMED 2026-11-22: characters/soma.md "Slope slide"; corrected 2026-11-02, it is not a speed test: Soma's `0x830a2518` and Maria's `0x83491a10` read, characters/soma.md); Godot: `Player.slope_slide`, `slope_slide_anim_test`.
- **No dive kick** (vt+0x258 = 0). No glide, no RB move.
- Gaps inherited from the shared core (roadmap M2/23 "Shared"): slide hurt box, half-rate integrator drift, `obj+0x254`, PLAYER_AUDIT.md INFERRED-UNVERIFIED rows.

## Body, death, interactions, draw, sound, HUD, co-op (checklist steps 5..11, 2026-11-01)
- **Defence (5)**: no Guard, no shield, no RB (no state 0x25+). Hurt check and states 0x1a..0x1c reach the shared values (routines table): PLAYER_PHYSICS.md "Hurt reaction dispatch", FACTS "Post-hit invincibility". Godot: `PlayerDamage.take_hit`, `Player.knockback`. **Not built (shared): player ailments** (poison, curse, petrify; petrify 0x1e is the shared code, anim 0x41 / 0x40 = OPD 38 / 37). **State 0x1d built 2026-11-15** (Persephone's vacuum catches her because vt+0x248 = 1; anim 0xfd = OPD 32; the vacuum's player side is open in enemies/pros.md and roadmap M4/01).
- **Death (6)**: state 0x1f reaches the shared constants and ids: anim 0x46 = **OPD 28**, hop -64 with 78.4 gravity (the 90-tick anim ends before the hop lands, so the original stops the hop in the air at 1.49 s; Godot gap PD-3, PLAYER_DEATH.md 5 / 6), death voice variants 0xb / 0xc = `VX_YOK_OUT1/2` (cue table, CONFIRMED). Godot `Player.die` / `_dead_step`, `SePlayer.death_cue`; `yoko_char_test`, `player_death_test`. Game over / revive / respawn are host-side, the same for everyone (PLAYER_DEATH.md 3, COOP.md).
- **Interactions (7)**: dllYoko has no interaction code of its own beyond state 0x1d; doors, chests, switches, fountain / Grimoire, pickups, shops and grabs are host systems driving the shared states 0x20..0x24 / 0x35 (held by an enemy = 0x20, `Player.held_by`). Chest loot uses her character id 8 for the item permission (COOP.md "Chests"); spirits are equipped on the B slots (EQUIP_RULES.md). Nothing else per character to build.
- **Draw (8)**: 40 OPD anims in `p_yoko` (`godot/assets/players/yoko/object.json`); DLL ids reach them through the table `0x833f21b0` (`animmap.json` "Yoko", 268 entries); both facings = the shared sprite mirror. **Sprite origin CONFIRMED**: rect ends at -1 and vt+0x25c writes 1.0 as Soma's, so the position is at the feet; her idle frame's lowest row sits at feet - 1 (`yoko_char_test`). Render `yoko_render.gd` checked by eye. Status looks: look up OPD 22, vacuum OPD 32 (0x1d not built), petrify OPD 37 / 38 (not built), held OPD 26, co-op combo OPD 34..36 (ids 0xec..0xee, state 0x24, not built). **Palette variants (read 2026-11-15, CHARACTERS.md "Colour variants")**: 8 colours = rows 0..7 of the `.col`, picked in the character select / lobby, row 0 during the stone anims 0x40..0x45; `Player.set_variant`. **Event 0xc** (the old "afterimage event") is the dust puff emitter: the shared slide / back-dash / landing dust is built in `Player` (2026-11-15, EFFECTS.md "Player DLL effect events").
- **Sounds and voices (9)**: bank `\data\sound\VX_YOKO` (vt+0x448; `VXJ_YOKO` for Japanese), variant -> cue from the DLL's own table (vt+0x450 `0x833f2a10`, 0x72 entries, CONFIRMED): attack 1..4 `VX_YOK_ATK1..4` (5 / 6 empty), hurt 7..10 `VX_YOK_DAM1..4`, death 0xb / 0xc `OUT1/2`, 0xd RECOVER, 0xe PROVOC (look up), 0xf CONDITION, 0x10 / 0x11 FINISH1/2, WAZA01..13 (0x12..0x20 with START / ANSWER_WAZA at 0x1c / 0x1d), ETC1..6 (0x46..0x4b), WARP1/2, partner names 0x52..0x5c (no own slot 0x59), REVIV_FROM / TO, TEMP, SELECT, CHAT_01..09, TITLE, SUBTITLE1..5. **Bug fixed 2026-11-01:** Godot had no `VOICE_PREFIX` entry for her and played **Soma's** voices; now `VX_YOK_*`. The bank ships in DLC pack 14, not in the base sound folder: `rebuild_assets.mjs` 5f converts `VX_YOKO` with `convert_audio.mjs` to `assets/audio_dlc/<pack>/` and `se2godot.mjs` copies its cues (64 waves). SE: jump, back-dash (3), slide (**5**, fixed), landing = the shared core's pushes.
- **Camera and HUD (10)**: no camera call in the DLL beyond the shared core. HUD face `g_face07`, portrait frame **156** (record +0x18, HUD.md); HP / MP gauges shared. She drives no gauge of her own (spirits cost MP, attack docs; no status icon).
- **Co-op and edge cases (11)**: skeleton / grave / revive path host-side and shared (COOP.md). The combo pose is state 0x24 (anim 0xed, SE 0x186), not built. Interrupts and cancels are the shared core plus her own: all three spirits may be cast in the air, the crouch cast stands her up (section 3), no dive kick, no RB. **Read 2026-11-15:** vt+0x268's two ids (0x52 / 0x62) are the warp painting pose frames (`CharacterDef.warp_frames`, CHARACTERS.md "Host slots"); vt+0x244 has no caller and vt+0x24c is the DLC file flag (same section).

## Sonnet fix list (attacks, 2026-11-15)
From the Opus RE pass 2026-11-15 (values and addresses in each attack doc).
1. [x] **Y-F1 hit flags** on every Yoko spell object: Holy Flames 0x80000902, Blue Splash 0x80020282, Holy Lightning 0x80000c02.
2. [x] **HF-S1** Holy Flames sparks (0..2 per tick, ticks 18..27, p_com00 at the flame + (20 f, -35)). [holy-flames.md](../attacks/spell/holy-flames.md)
3. [x] **BS-P1** Blue Splash ice puff every 6 ticks (p_com00 frame 5..10 at the blade + (-10, 0)). [blue-splash.md](../attacks/spell/blue-splash.md)
4. [x] Breakable shots (rule 9): Blue Splash bounces on a breakable shot. Holy Lightning and Holy Flames pierce it; via the shared `stage.bones` walk.
5. **Render + test**: `godot/tests/tools/yoko_render.gd` (staff stances, the three spirits both facings, levels 1 / 9) and a free-on-owner-removed test. **DONE 2026-11-19 (Sonnet): `maria_yoko_attacks_render.gd -- yoko` + `maria_yoko_attacks_free_test.gd`.**
6. [x] **HL-C1 / HL-S1** (built 2026-11-17, `yoko_lightning_fx_test`;  every value read) Holy Lightning electric chain (once at the launch) and 20 flicker sparks: holy-lightning.md fix list 1 / 2.
7. [x] **BS-B1** (built 2026-11-17, same test) Blue Splash box centres (15 i - 10) px along the axis, unscaled: blue-splash.md fix list 3.

## Fix list HF-P1 (attacks, 2026-11-22, Opus pass 5)
From the Opus RE pass 2026-11-22 (docs only; values and addresses in [holy-flames.md](../attacks/spell/holy-flames.md) step 8 "Palette row and depths", CONFIRMED). The palette row of Holy Flames is row 0 with normal blend in the exe, as Godot draws it: no palette fix.
1. [x] (built 2026-11-22, `yoko_fix_test`) **HF-P1-1 Holy Flames child depths** (`0x825425b8`, `0x82542878`; depths 15065.536 / 14934.464 on layer 3): `godot/characters/yoko/attacks/yoko_shot.gd` `_ready`, row 0 (the loop that builds the two flame sprites): sprite k = 0 (alpha 204) `z_as_relative = false`, `z_index = DrawOrder.layer_depth(3, 15065.536)` (= `WEAPON + 1`, in front of the players); sprite k = 1 (alpha 136, 5 px ahead) `z_as_relative = false`, `z_index = DrawOrder.layer_depth(3, 14934.464)` (= `ENEMY_FIRE`, behind the players, in front of the enemies). The object's own `z_index = DrawOrder.WEAPON` stays for the other spirits and the sparks. Test (`yoko_fix_test`): after a Holy Flames cast, `DrawOrder.effective_z` of flame 0 > the player's and of flame 1 < the player's. Render `maria_yoko_attacks_render.gd -- yoko` looked at.

## Sonnet fix list (candle contact, 2026-11-23)
Opus RE 2026-11-23 (docs only): a candle's query sends the shot that breaks it message 2 with a flag-8 region that has no owner entity, the same route an enemy body uses ([shared/subweapon-shot.md](../attacks/shared/subweapon-shot.md) 3 "Candle contact, every player shot": table, addresses, CONFIRMED). Build **CC-G1** (shared doc, Godot fix summary 7: `CharacterSpells.candle_contact`) first; then each item: build, own test, note it here. No use-counter points from a candle anywhere.
1. [x] (built 2026-11-27, `candle_contact_yoko_test`) **CC-YO-1 Blue Splash bounces off the candle it breaks** (`0x821efe30`: `+0x30` `0x824de398`, filter p4 0 -> `vt+0x84` `0x82541ab0`, state 5): `YokoShot.on_hit` row 1 -> `_ice_hit()` already does it (state 4 only); verify after CC-G1. Holy Flames does nothing (`+0x94` blr). Test new `godot/tests/characters/candle_contact_yoko_test.gd`.
2. [x] **CC-YO-2 Holy Lightning** (Godot `c941529`, 2026-12-14). The filter `0x824fe3b8` passes p4 1 and p5 0 to `0x8224fdd0` (listing `0x824fe3d4..0x824fe3e0`). Only a guard (0x10) reaches `0x825456f8`. `candle_contact_yoko_test` covers candles and both flight states against bodies, breakable shots and guards.

## Sonnet fix list (INFERRED triage reads, 2026-11-27)
Opus RE 2026-11-27 (docs only; roadmap M2/22 "INFERRED triage 2026-11-27" items 1 / 2). Values and addresses: [blue-splash.md](../attacks/spell/blue-splash.md) "Draw (exe read 2026-11-27)" and [holy-flames.md](../attacks/spell/holy-flames.md) "Spark start (exe read 2026-11-27)", all CONFIRMED. Build each item with its test, tick it here, then re-tick step 8 in the attack doc.
1. [x] (built 2026-11-27, `c5612283`, `yoko_fix_test`) **TR-1 Blue Splash blade turns / grows about the object point - (10, 0)** (state 0 of `0x82540a90`: part vt+0xa0(10, 0) = sprite draw offset; matrix `0x823d69e0`: vertex = (P - off) + R S (off + u)). `godot/characters/yoko/attacks/yoko_shot.gd` `_ready`, row 1 (the `blade` / `Axis` holder): `holder.position = Vector2(-10.0, 0.0)` (the turn / scale centre, not mirrored, not turned) and `blade.position = Vector2(2.0, -12.0)` (= image (-8, -12) + offset (10, 0)); `holder.rotation = -theta` and the scale animation stay as they are (the holder is the only node `_ice_step` turns / scales). At angle 0 and scale 1 the image stays at P + (-8..40, -12..12); at 180 deg it spans P + (-60..-12) in x; at scale 0 it is a point at P - (10, 0). Boxes (`_ice_boxes` / BS-B1) do not change. Test (`yoko_fix_test`): a blade with theta = PI and scale 1: `blade.get_global_transform()` maps (0, 0) -> P + (-12, +12) and (48, 24) -> P + (-60, -12) (within 0.01); theta = 0: (0, 0) -> P + (-8, -12); scale 0: the holder's global origin = P + (-10, 0). Render `maria_yoko_attacks_render.gd -- yoko` looked at (the fan sits 10 px further back on the left blades).
2. [x] (built 2026-11-27, `c5612283`, `yoko_fix_test`) **TR-2 Holy Flames sparks move, turn, grow, fade and blend additively** (spark start vt+0x40 `0x82543188`, update `0x82543660`). `godot/characters/yoko/attacks/yoko_shot.gd` `_flame_step`: replace `_fx(n, position + Vector2(20.0 * dir, -35.0))` by a new `_flame_spark(n, at)` that, per spark: f = `dir` (+1 / -1); `t = (0.0 if f > 0 else PI) + 0.1 * randi_range(-31, 30)`; `d = Vector2(cos(t) + 0.5 * f, sin(t))` (not normalised); `u = d.normalized()`; spawn point `at + Vector2((30.0 if u.x * f >= 0.0 else 0.0) * u.x, 20.0 * u.y)`; `FxSprite.spawn_from(get_parent(), FxSprite._sf, <p_com00 material made once with OpdLoader.make_material(FxSprite.DIR, OpdLoader.BLEND_ADD)>, n, point)` (anim n = the drawn count 1 or 2, as now; load `FxSprite._sf` as `_fx` does); then `vel = d * randf_range(20.0, 60.0)`, `scale = Vector2.ONE * (0.5 + 0.1 * randi_range(-2, 1))`, `rotation = -atan2(d.y, d.x)` (exe angle atan2(d) with the y-up handedness, FACTS "Sprite angle handedness"), `life = 255.0 / randf_range(600.0, 1000.0)`, `fade_out = true`, `alpha = 1.0` (FxSprite's linear fade = the exe's 255 - rate t; the anim end still frees it first if shorter), `z_as_relative = false`, `z_index = DrawOrder.layer_depth(3, 14868.928)`. The Blue Splash ice puff keeps `_fx` (its class is not read in full). Test (`yoko_fix_test`): run a Holy Flames cast to tick 28 with a fixed seed; every spark spawned is an `FxSprite` with the additive shader (`palette_sprite_add.gdshader`), scale in {0.3, 0.4, 0.5, 0.6}, `vel.length()` in [10, 90], `life` in [0.255, 0.425], z = `DrawOrder.layer_depth(3, 14868.928)`, and its spawn offset from flame + (20 f, -35) has |y| <= 20 and x in [-30, 30]; one spark is gone after 0.43 s.
3. [x] (built 2026-11-27, `39792686`, `yoko_fix_test`) **TR-3 Blue Splash ice puffs: static frames that drift left, droop, spin and fade (additive, palette row 0xf9)** (Opus 2026-11-27; puff class `0x821efec8`: spawner `0x82541c60`, start vt+0x40 `0x82541e70`, update `0x82542190`, draw `0x822337d8` = static frame; every value with its address: [blue-splash.md](../attacks/spell/blue-splash.md) "Ice puff (exe read 2026-11-27)"). `godot/characters/yoko/attacks/yoko_shot.gd` `_ice_step` state 4: replace `_fx(randi_range(5, 10), position + Vector2(-10.0, 0.0))` by `_ice_puff(position + Vector2(-10.0, 0.0))`, and add an inner `class IcePuff extends Node2D` (spawned into `get_parent()`, freed by itself): at the spawn, `var spr := AlucardCastObject.com00_sprite(randi_range(5, 10), 1, 0xf9, true)` (p_com00 **static frame** 5..10, not the anims 5..10 = `ani_fire05..0A` that `_fx` plays now; palette row 0xf9; additive) and `(spr.material as ShaderMaterial).set_shader_parameter("shift_all", true)` (the row wraps modulo 256); return without a node when the sprite is null (no assets); `speed = randf_range(40.0, 80.0)`; `rate = randf_range(200.0, 500.0)`; `var h := PI + randf_range(-0.8, 0.8)`; `dir = Vector2(cos(h), sin(h))` (unit, y down: always leftward, whatever the blade's direction); `position = at + Vector2(0.1 * randi_range(-30, 29), 0.1 * randi_range(-30, 29))`; `rotation = -randf_range(0.0, TAU)`; `spin = 0.1 * randi_range(-3, 2)` (rad per 60 Hz update); `z_as_relative = false`; `z_index = DrawOrder.layer_depth(5, 25131.072)`. `_physics_process(delta)`: `var dt := minf(delta, Player.DT_MAX)`; return when `dt == 0.0`; `t += dt`; `dir.y += 0.098 * dt * 60.0` (per update in the exe, applied **before** the move); `position += dir * speed * dt`; `rotation -= spin * dt * 60.0` (exe angle += spin; Godot rotation = -angle, FACTS "Sprite angle handedness"); `var a := 255.0 - rate * t`; `a <= 0.0` -> `queue_free()`, else `modulate.a = a / 255.0` (life 0.51 .. 1.275 s; no anim end). Note for the render: row 249 of `c_com00.col` is black, so the additive puffs draw nothing visible; that is the exe's data (V question via main, blue-splash.md); build it faithfully anyway. Test (`yoko_fix_test`, replaces the BS-P1 `_fx_count` check): with a fixed seed, 12 ticks of state 4 make 2 `YokoShot.IcePuff` children in the shot's parent (none an `FxSprite`); each: sprite texture `frames/005.png`..`frames/010.png`, material params `palette_offset` 0xf9 and `shift_all` true, additive material (`OpdLoader.BLEND_ADD`), `speed` in [40, 80], `dir` unit with `absf(wrapf(atan2(dir.y, dir.x) - PI, -PI, PI)) <= 0.8`, spawn point within 3 px of the blade + (-10, 0) on each axis, z = `DrawOrder.layer_depth(5, 25131.072)`; after 10 more ticks `dir.y` has grown by 10 x 0.098 (+-1e-4); every puff is freed within 1.28 s; none is freed before 0.51 s.

## Fix list PS3-characters (M8/05 C.4, 2026-12-13)

1. [x] **PS3-characters-1 Spirit cast voices** (built `54e857e`; the busy-slot test is not replicated, casts use `SePlayer.voice` like the others). At each accepted spirit cast (state Enter, no chance roll in `vt+0x45c`), play `VX_YOK_WAZA11 / 12 / 13` for spirit row 0 / 1 / 2 (cue ids 0x1e / 0x1f / 0x20, `0x83401280`) through the character voice slot. The exe stores the cue with `0x8340d9d8` only when the slot is not busy. `godot/godot/characters/yoko/` has no voice call today. Test: a cast of each row asks for the matching cue.

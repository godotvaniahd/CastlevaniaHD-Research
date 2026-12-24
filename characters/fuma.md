# Getsu Fuma (dllFuma, DLC pack 16)

> Layout (V 2026-11-01, M2/22): character doc; every attack has its own doc under attacks/. Attack facts were copied to the attack docs; bullets that belong to exactly one attack were moved there and left a pointer, tables and shared sections stay here.

## Playable character checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the character's DLL class and its states, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Section 6** (2026-11-01: every state routine and class vtable slot compared value by value with dllSimon, leaf routines included; audit + new exe work).
- [x] 2. Stats and growth: base stats, level / EXP curve, HP / MP, equipment slots and rules, starting gear, difficulty and N-player scaling. **Section 7** (audit: decoded record + test).
- [x] 3. Ground movement: walk, run, backdash, crouch, slide, stairs / slopes, ledge behaviour, speeds and accelerations, collision box per stance. **Section 8** (shared core, values checked against the exe; inherited shared gaps named there).
- [x] 4. Air movement: jump (variable height), double jump / glide, fall, kick / dive, landing, air control, one-way floors. **Section 8.**
- [x] 5. Defence: guard / shield, invulnerability windows, hurt reaction, knockback, ailments (poison, curse, petrify, freeze, stun), recovery. CLOSED 2026-11-22 (AIL-1..6 built: room-to-stand test 0x82455910, landing roll <=, death / revive reset, Glasya bubble + ghost head flags, Co-op partner frees the stone; `player_ailments_ail_test`; the online ailment sync is M5). Notes: **section 9** (DLL part audited: no Guard, shared hurt / knockback; player ailments built 2026-11-02 ([PLAYER_AILMENTS.md](../PLAYER_AILMENTS.md); status look built 2026-11-15; the apply text pop-up, stone dust (event 6) and stone anim freeze read and built 2026-11-22 (AT-P1-4, `StoneDust`, `GuardText` types, `player_ailments_test`); step 5 closed by AIL-1..6; freeze / stun do not exist in the exe)).
- [x] 6. Death and revive: death state, game over, co-op revive, respawn point. **Section 9** (audit + test).
- [x] 7. Interactions: doors, chests, switches, fountain / Grimoire, items and pickups, shops, ladders, held objects, grabs by enemies. **Section 9** (no character code; shared host systems).
- [x] 8. Draw: every body anim and its id, pivots, palette variants, both facings, afterimages and status looks. **section 9** (35 anims, map, render; colour variants read 2026-11-15: CHARACTERS.md "Colour variants", `Player.set_variant`).
- [x] 9. Sounds and voices: every SE / voice id with its trigger. **Section 9** (new exe work: no voice bank; Soma-voice fallback bug fixed).
- [x] 10. Camera and HUD hooks: camera targets and limits, gauges, status icons the character drives. **Section 9** (audit).
- [x] 11. Co-op and edge cases: N players, simultaneous hits, state interrupts, cancel rules. **Section 9** (audit; vt+0x268 = warp painting pose, vt+0x24c = DLC file flag, vt+0x244 has no caller: CONFIRMED 2026-11-15, CHARACTERS.md "Host slots").
- [x] 12. Docs, render and test: values tagged and in FACTS.md; a render of every anim; a test for each rule. **Done 2026-11-01:** `godot/tests/tools/fuma_render.gd` (all 35 OPD anims, both facings, body boxes; checked by eye: pivots and mirror line up with the box), `fuma_test` (voice silence, death anim, stats, boxes), FACTS lines.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Shot DLL per row (INFERRED by name): shipped by name in the table (section 4).
    - Push position: **stale tag** (2026-12-13 recheck): CONFIRMED 2026-11-16 (section 4 "Spawn point"): the host spawner `0x8246fb18` passes the owner's body-rect middle (`0x82448730`) to the factory `0x82487ef8`; the DLL copies it from `+0x5c / +0x60`. Shipped as `CharacterSpells.cast_origin()` = the same point.
    - Slash-arc and gattai pose states (host-driven, INFERRED by name): shipped as host-driven poses.
    - Shared core gaps (slide hurt box, dive-kick scaling, integrator drift, `obj+0x254`, PLAYER_AUDIT rows): M2/23, not Fuma's own.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    - agrees (class overrides): PS3 `DllFuma` (`_ZTV7DllFuma`, 23 own slots incl. dtors; the rest `PlayerDll_DllBase::`) against the Xenon class vtable table (section 6). Slot rule: PS3 slot = Xenon vt/4 + 2 up to vt+0x464; from vt+0x46c the anchors sit at +1 (vt+0x470 anim table = 285, vt+0x47c = 288 `GetKickVoiceID`; Xenon vt+0x468 has no PS3 twin). Names only, INFERRED until the Xenon routine agrees. Anchors: GetID / GetCharacter (145 / 146) = vt+0x23c / 0x240 char id 11; GetName (147) = vt+0x244 (no caller); IsFemale / IsDLC (148 / 149) = vt+0x248 / 0x24c (DLC file flag); GetDllInfo (153) = vt+0x25c; GetOpdFileName (154) = vt+0x260 OPD paths; GetOpdAnimeTable (155 / 285) = vt+0x264 / 0x470; GetOpdPatternNo (156) = vt+0x268 warp pose idx 0 -> 0x1a, 1 -> 0x44; GetDefaultCollision (166) = vt+0x290 body rect -4,-30,4,-1 (crouch -4,-16); GetWeaponGradeNum (237) = vt+0x3ac = 3; GetAnimeAtkParam (251) = vt+0x3e4 attack-info filter (the double-jump spin hurts, section 1; `Player.spin_power`); GetEquipWeaponAnimeID (263) = vt+0x414 stroke pick for weapon 0x90 (`FumaAttack.stroke_for`); GetSoundLoadPath / Label / VoiceStrLabel (276..278) = vt+0x448 / 0x44c / 0x450, all returning 0 / empty = the doc's finding that Fuma has no voice bank (`SePlayer.NO_VOICE`). He overrides no IsEnableKick (dive kick = the shared `PlayerActionBase_Kick`, anims 0x2d / 0x2e) and no IsSpecialAction / voice-id getter, matching the doc (no art, no RB, no per-cast voice).
    - agrees (action vtables): only `FumaAction_AttackStand` / `AttackSit` / `AttackAir` exist (Initialize / Update / onFinishAnime) = Xenon states 0x17 / 0x18 / 0x19 (sword stroke and the throw, `FumaAttack`); every other state is the shared `PlayerActionBase_*` set, as the doc's routines table (compared with dllSimon: same core). No slash-arc / gattai action class exists on the PS3 side; both remain host-driven poses.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    - names for the class and the three attack states; confirms the voice-less setup by name. No values: the demo index has no data tables, so the Pulse Blade pulse, subweapon tables and shot DLL rows stay with their (already audited) attack docs.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    - Shot DLL per row (INFERRED by name): stays INFERRED; the PS3 shot DLLs (`DllShotFC*`, `Hadouken`, `MDaiko`, `GShuriken`, `CurseExpl`) confirm the class names but are audited in their attack docs, not through `DllFuma`.
    - Push position (host cast point): settled from Xenon before this audit (section 4 "Spawn point", 2026-11-16); the a-list tag was stale. Pulse re-hit: the child takes the request struct's 1/59.94 s (spec `+0x2c` -> host shot `+0x114` in the shot base ctor `0x8248db90`, rechecked 2026-12-13), not the parent's 15 f; built as FU-R1 (M8/05 C.4).
    - Slash-arc and gattai pose states (host-driven, INFERRED by name): stay INFERRED; the PS3 has no Fuma action class for them (see b).

## Attacks
- [Sword (Pulse Blade) swing](../attacks/weapon-type/sword-fuma.md) (weapon-type)
- [hadouken: the Pulse Blade pulse](../attacks/cast-object/hadouken.md) (cast-object)
- [War Drum (Fuma, `mdaiko`)](../attacks/subweapon/war-drum.md) (subweapon)
- [Throwing Star (Fuma, `gshuriken`)](../attacks/subweapon/throwing-star.md) (subweapon)
- [Hexplosives (Fuma, `curseexpl`)](../attacks/subweapon/hexplosives.md) (subweapon)
- Subweapon throw gate: section 2 of this doc.


Everything needed to build Fuma: what he shares with the Belmont core, his sword (Pulse Blade) and its pulse shots, the three subweapons and their four
shot DLLs. Source: `dllFuma.dll` (package 16, `_scratch/rebuild/dlcpk/05/data/player`, DLC DLLs are unpatched; base 0x83630000), decompiled 2026-10-28
with the current Xenon VMX128 rules by `tools/ghidra/decomp_player_dll.bat Fuma ... 83633a00 bb0 8364f340 8364f390` to `re/dllFuma_decompiled.c`; the four
shot DLLs (`data/dll/shot/dllshotFC*.dll`) as `FcMdaiko` (base 0x84880000, `84882e00 808 84898c60 84898cb0`), `FcGshuriken` (0x84980000, `84982e00 808
84998e20 84998e70`), `FcCurseexpl` (0x84900000, `84902e00 818 84919160 849191b0`), `FcHadouken` (0x84a00000, `84a02e00 808 84a18dd0 84a18e20`) to
`re/dllFc<Name>_decompiled.c`. Constants and vtables read from the PE images (`tools/xex_extract.mjs`: the .pe is a memory image, address = base +
file offset; `tools/ghidra/ppcd.py`). Data: `player_fuma.def` (DLC_CHARACTERS.md), `weaponset_dlc16` row 144, `subweaponset_dlc16` rows 17..19,
`godot/assets/players/fuma` (OPD), `fx/weapon/wp/wpad`. Anim ids are DLL ids; `OPD n` = anim n of `p_fuma.opd` through the anim map (`animmap.json` key
`Fuma`, table `0x83631d90`). Facing: right = +x. Values px/s, px/s^2; "t" = ticks of 1/60 s. Tags per METHOD.md. Shared Belmont parts: jonathan.md
(J2 swing, J4 subweapons), simon.md (the closest sibling: same lash states, same whip-level rule).

## 1. Object, movement, state table (CONFIRMED)
- Object 0x350 bytes (factory `0x83640000`, Simon 0x34c): the state list `0x83640090` creates states 1..0x24, 0x35 (**no 0x25 and up**, as Simon). The
  extra 4 bytes are Fuma's own: `obj+0x348` float (sword timer) and `obj+0x34c` byte (pulse already pushed).
- Character id **11** (vt+0x240 `0x83641068` = `li r3, 11`). Weapon OPD count vt+0x3ac = 3.
- **Movement = the shared core, no Fuma value.** 366 of 374 `.pdata` functions have the same instruction-shape signature (primary opcode + first
  register field per instruction, the CHARACTER_PHYSICS.md "Method" 2 comparison) in dllSimon or dllRichter; the 8 that differ are the state list and the
  six sword/throw Enter/Update functions (section 2) and the vt+0x3e4 filter (below). The float pool (`0x83631c60..0x83631e00`) holds no value that
  Simon's or Richter's lacks. So walk, jump, double jump, slide, back-dash, dive kick and landings are Jonathan's core (CHARACTER_PHYSICS.md), as for
  Simon; the small look is only the sprite set (32 x 32 frames).
- **Body rect** (vt+0x290 `0x836411c0`): standing **-4, -30, 4, -1**; posture 1 (crouch) **-4, -16, 4, -1** (identical to Simon) -> `Rect2(-4, -30, 8,
  29)` / `Rect2(-4, -16, 8, 15)` from the feet.
- **No commands, no arts, no weapon skill, no held whip, no Guard**: the constructor tail sets no ability bit (`obj+0x210` stays 0; Jonathan / Richter
  set 0x01 / 0x40) and writes no command table (`obj+0x14c..0x15c`). So Fuma has no Martial Arts page entries and no RB skill (the base record's RB slot is
  empty, DLC_CHARACTERS.md). CONFIRMED (code absence).
- vt+0x3e4 `0x83641238` (outside skeleton form, the spin and both kicks use slash and blow 50 ([contact matrix](../attacks/PLAYER_CONTACTS.md)). The animation filter writes `param[1] = 1` for states 6, 0x17, 0x18, 0x20, 0x2d, 0x2e and for 0x20 also `param[0] = x + 1`,
  `param[2] = 0.1668`): the per-anim attack-info filter (param_2 = DLL anim id; the ids are anims, not states: 0x20 = OPD 7 `jump 2`, 0x2d / 0x2e = the dive kick OPD 12 / 13 via animmap). **Found for V's "his jump does damage" (2026-10-28):** anim 0x20, the double-jump spin (frames 60..63, box 1 = 32x32 like the kick), hurts: power = `(int) f1 + 1`, re-hit 0.1668 s. **f1 = the host's STR** (CONFIRMED 2026-10-29): the host attack-info loop (`0x8244a450`, else-branch) calls `Function_82452658(player)` (= vt+0x30c + vt+0x2c4, `STR`, COMBAT.md 1) and then `vt+0x3e4(player, anim)` with f1 still holding it; the DLL's base filter `0x836440b0` computes the usual power and the 0x20 case overwrites it with `(int)f1 + 1`. So the spin power is `int(STR) + 1` (8 at STR 7), not the kick power. Godot: `CharacterDef.spin_jump_attack`, `Player.spin_power()` run through `_kick_touches(true)` during that anim (no bounce, no re-jump change; the first jump has no box 1).
- Host special case for char id 11 (`0x823784c8`): **corrected 2026-11-16**: this is the co-op **grave** object, not a hit effect: look 2 every 13th
  grave or always for character id 0xb (COOP.md "Grave object", FACTS). Not an attack effect.

| State | What | Enter / Update / end (vtable) |
|---|---|---|
| 1..0x24, 0x35 | shared core | |
| 0x17 / 0x18 / 0x19 | **sword** stand / crouch / air; subweapon throw | `0x83641358`/`0x83641438`/`0x83641510` (vt `0x83632d10`); `0x83641518`/`0x83641668`/`0x83641730` (`0x83632d28`); `0x83641738`/`0x83641810`/`0x836418d8` (`0x83632d40`) |

## Sonnet fix list (attacks, 2026-11-16)
**BUILT 2026-11-16 (Sonnet batch 2): items 1..5 and 7..13 (`FumaPulse` / `FumaStar` / `FumaDrum` / `FumaHexplosive`, `BelmontSubweapons.flags_of`, `FumaAttack`), test `fuma_shots_test`, render `fuma_shots_render`; the breakable walk (13) was already shared (`CharacterSpells.hit_bones`) and is asserted for all four shots. Item 6 partly: shots render + end-rule test done, the `wpad` sprite in `fuma_render.gd` not built (placement through the weapon host unread). Not seen in play.**
1. **FU-P1** `FumaPulse`: end the pulse (hide, free next frame) when it hits an enemy, touches a solid tile at its point, or touches a guard region (flag 0x10); keep the 0.46 s life. Today it pierces.
2. **FU-S1** `FumaStar`: also end on a solid tile at its point and on a guard region (it already ends on an enemy, V-observed and now CONFIRMED).
3. **FU-D1** `FumaDrum`: keep piercing and passing walls; end on a guard region; draw scale 2.0 at level 9 (`vt+0x264`).
4. **FU-H1** `FumaHexplosive`: the bomb bursts on an enemy (built) and on a guard region; the sparks pierce enemies, end on a guard region; no tile slot (the probes stay).
5. **FU-R1** pulse re-hit 1/59.94 s (rehit_time of the pulse shot), cosmetic since it ends on the first hit.
6. A Fuma shots render (pulse / drum / star / bomb, both facings, wall and enemy cases, drum at level 1 and 9) and a test for the end rules; add the `wpad` weapon sprite to `fuma_render.gd` (sword step 12).
6b. [x] (built 2026-11-17: `fuma_render.gd ... -- out.png sword` drives a real X swing in stand / crouch / air, both facings; checked by eye, the weapon sits at the feet with the shared placement) (Opus) **FU-W1** `wpad` in `godot/tests/tools/fuma_render.gd`: weapon offset is 0 in stand / crouch / air (Enters write state `+0x28` = 0.0, `0x83631c94`), so drive a real X swing through `FumaAttack` / `CharacterAttack` (weapon sprite at the feet, facing mirror, the shared placement) for the stand / crouch / air cells instead of placing the sprite by hand; no new values needed.

## Sonnet fix list (attacks, 2026-11-16, closing pass)
Adds to the list above (read in the attack docs: [sword-fuma](../attacks/weapon-type/sword-fuma.md), [hadouken](../attacks/cast-object/hadouken.md), [war-drum](../attacks/subweapon/war-drum.md), [throwing-star](../attacks/subweapon/throwing-star.md), [hexplosives](../attacks/subweapon/hexplosives.md)).
7. **FU-F1** `FumaAttack.fire_pulses`: the pulse flags are the category-10 shot flags, `flags & ~0x20000` (= 0x80000922 for row 144; only a negative knock ORs 0x20000), not the sword's `flags`.
8. **FU-D1 (extends 3)** `FumaDrum`: at level 9 (`level == 9`) draw at scale 2.0 **and scale the hit box by 2 about the shot point** (-14, -14, 28, 28) (host `+0x15a` set through DLL `vt+0x178(1)`); end on a guard region (hide, free next frame).
9. **FU-S1 (extends 2)** `FumaStar`: end on a solid tile at its point (`StageHit.type_at`, non-water, non-half cell, as `BelmontShot` tile tests) and on a guard region.
10. **FU-H1 (extends 4)** `FumaHexplosive`: a guard region bursts the bomb and ends a spark; the sparks keep piercing bodies and breakable shots.
11. **FU-H2** `FumaHexplosive` probes = the shell probes: floor `StageHit.floor_ofs(x, y + 8) != 0` (one-way floors count), ceiling `ceil_ofs(x, y - 8) != 0`, walls `edge_l(x - 8, y) != 0` / `edge_r(x + 8, y) != 0` at integer points; drop the `lift` loop (no push-out in the exe). Burst on the life end in the same frame, on a probe in the next frame (state 1).
12. **FU-H3** `BelmontSubweapons.flags_of`: element bits 8..12 use the builder table (bit 8 none, 9 -> 0x2000, 10 -> 0x4000, 11 -> 0x8000, 12 -> 0x800000), not `0x20 << i` (Hexplosives o06 bit 9 = 0x2000, today 0x4000). Shared Belmont file: coordinate with the Jonathan builds.
13. **FU-B1** route the Fuma shots through the breakable-shot walk (`stage.bones`, shared C2): pulse / star end, bomb bursts, drum / sparks fly on.

## 2. Sword (Pulse Blade) and subweapon throw
### Swing (CONFIRMED code + data)
(Moved verbatim to [attacks/weapon-type/sword-fuma.md](../attacks/weapon-type/sword-fuma.md).)
### Subweapon throw (CONFIRMED code)
- Stand 0x17 / air 0x19, request kinds 2..5: anim **0xde (stand) / 0xdf (air) when the subweapon row is 0x11 = War Drum**, else **0xef / 0xf0**; push
  `0x8364cca0(this, row, 2, 0, 0)` as Simon / Richter. OPD: 0xde 25 `sub weapon`, 0xdf 26 `subweapon  jump`, 0xef 23, 0xf0 24 (3 steps x 5 t = 15 t).
  Crouch 0x18 with a throw request rewrites the state to 0x17 (stands up), as Simon. No held type.
- Skill list (base record, kind 2): **1568 War Drum, 1569 Hexplosives, 1570 Throwing Star**; equip mask `o20` = 1024 (bit 10 = char id 11). Start: B War
  Drum, Up+B Throwing Star, Side+B War Drum, Down+B Hexplosives (the decoded slots 8..11 = 1568, 1570, 1568, 1569).
- Rows (subweaponset_dlc16, local 17, 18, 19; CONFIRMED data), jonathan.md 4 damage rule `d = o0a + (o0c - o0a) x 0.125 x (level - 1)`, MP `o10`:

| Row | Item | MP o10 | Dmg L1 o0a | Dmg L9 o0c | Re-hit o14 | Element o06 | Knock o08 | Shot DLL (INFERRED by name) |
|---|---|---|---|---|---|---|---|---|
| 17 | War Drum 1568 | 10 | 11 | 88 | 24 f | 66 (bits 1, 6) | 150 | `mdaiko` |
| 18 | Hexplosives 1569 | 10 | 12 | 72 | 12 f | 520 (bits 3, 9) | -300 | `curseexpl` |
| 19 | Throwing Star 1570 | 10 | 8 | 32 | 1 f | 5 (bits 0, 2) | 50 | `gshuriken` |

## 3. Shots (CONFIRMED code unless noted)
All four draw from `p_fuma.opd` (OPD anim index in the shot's own init, not through the anim map). Common to all: spawn argument position = the owner's
position as given by the host (the DLL copies `+0x5c / +0x60`; the host passes the body-rect middle, CONFIRMED, section 4 "Spawn point"), the facing flag
`obj+0x21c` (nonzero = left) gives dir = -1 / +1, unit 1 px/tick = 59.94 px/s. None of the four classes has an enemy-hit or tile-contact handler of its
own **(corrected 2026-11-16: wrong; see section 4 "DLL vtables and hit slots")**.
- **`hadouken` = the Pulse Blade pulse** (no item row; weapon row 144). ... moved verbatim to [attacks/cast-object/hadouken.md](../attacks/cast-object/hadouken.md).
- **`mdaiko` = War Drum** (`0x84891aa8`): one shot; spawn `x + dir x 6, ... moved verbatim to [attacks/subweapon/war-drum.md](../attacks/subweapon/war-drum.md).
- **`gshuriken` = Throwing Star** (`0x84991aa0`): the parent (param 0) s... moved verbatim to [attacks/subweapon/throwing-star.md](../attacks/subweapon/throwing-star.md).
- **`curseexpl` = Hexplosives** (`0x84911aa8`, `0x84911ce8`): the parent... moved verbatim to [attacks/subweapon/hexplosives.md](../attacks/subweapon/hexplosives.md).

## 4. Open / INFERRED
- **Demon Top** ("Spin and bash into enemies.") has a text entry only. The DLL has no state above 0x24 (no spin state), no command table, no skill; the
  item table has three Fuma rows (17..19) and only four shot DLLs exist (the fourth, `hadouken`, is the pulse). CONFIRMED absence in code and data:
  **Demon Top is a cut / unfinished text entry and is not built.** V 2026-10-28: Fuma has three subweapons (Hexplosives, Throwing Star, War Drum; MP 10, ATK +12 / +8 / +11, all from the start, wiki [web] in COMMUNITY_RESEARCH.md): the question is closed.
- Pulse damage (traced 2026-10-28, `hadouken` parent init `0x84a11aa0`): the parent (a shot object the host creates from the request item 0x90 / kind 1; request struct category 10, id 0x90, flags `0x80000042` = player | 2 | element bit 0x40) pushes each child with **power = parent power (vt+0x1cc, obj+0x1fc) x 0.3333 (`0x84a01cf4`)**, flags = the parent's (vt+0x1c4), a field `0x8c` = 1/59.94 s (1 frame; CONFIRMED value, meaning unresolved: a re-hit time like the Knife's 1 f, or something else) and a float `0x94` = (u16 at obj+0x29a x 0.001) x 2.0 + vt+0x1d4 (obj+0x210; meaning unknown). CONFIRMED: **each pulse carries 1/3 of its parent's power**, so a swing with 3 pulses totals one hit. **Parent power (CONFIRMED by code 2026-10-29, host not run):** the host builds the parent through the shot base ctor (`0x8248e1c8`, request category 10, id 0x90); with no per-item power override (`rec+8` bit 2 clear) `0x82533878` category 10 returns `Function_824519C8(player)` = the weapon ATK `w + (w/64 + 0.25) x STR + bonus` (COMBAT.md 1), the same call the sword swing uses (ATTACK_AND_CANDLES.md 96, `0x8246fb18`). So **parent = the full sword hit; each child = ATK x 1/3** (what Godot does: `PULSE_SHARE`). **Re-hit: two sources, consumer of the second not traced.** (a) the parent / base path gives `0x82533c60` category 10 -> `0x8246c910` = `rec+0x28` byte 0 / 59.94 = 15 f (0.2502 s; the sword's, the 2nd byte only if the DLL's vt+0x200 != 0). (b) The child request struct carries a re-hit float: `0x84a310a8` = **0x3c88ab86 = 1/59.94 s (1 frame)**, read from the DLL image; in `gshuriken` the same struct slot gets the parent's own re-hit getter vt+0x1d0 (row o14), so the slot is a re-hit passed to the child, next to the power it overrides. **Settled 2026-11-16 (line "Pulse re-hit" below), rechecked 2026-12-13:** the shot base ctor `0x8248db90` copies the struct's `+0x2c` into the child's `+0x114` (`param_1[0x45]`, also handed to DLL vt+0x16c), the re-hit its hit records use: the child applies (b) 1 frame. (Older note, superseded: since FU-P1 the pulse ends on its first hit and FU-R1 gives it 1 frame, so the following concern is moot.) Godot kept (a) 15 f: with (b) a piercing pulse (9 px wide, 4 px / tick) would hit about 5 times per enemy at 1/3 power, 5 x the sword per pulse, against the FAQ [web] (waves do damage, the katana more). Open: roadmap "Questions for V" (Fuma, pulse re-hit measurement).
- Subweapons vs the wiki [web] (COMMUNITY_RESEARCH.md): data rows 17..19 give MP 10 for all and L1 power 11 (War Drum) / 12 (Hexplosives) / 8 (Throwing Star) = wiki ATK +11 / +12 / +8; start slots War Drum, Throwing Star, War Drum, Hexplosives in the decoded def; Godot reads the rows (fuma_test passes). No mismatch.
- **Spawn point (CONFIRMED 2026-11-16)**: the host request spawner `0x8246fb18` places every cast / subweapon object of a player at the owner's **body-rect middle** (`0x82448730`: position + rect centre), + (0, 8) only for Axe Armor (DLL vt+0x240 char id 0x10, `0x821f8980`), and passes it to the factory `0x82487ef8` (`0x824881c8`). Godot `CharacterSpells.cast_origin()` = `Player.target_point()` = the same point.
- **DLL vtables and hit slots (Opus 2026-11-16, from the DLL images)**: vtables hadouken `0x84a01d48`, gshuriken `0x84981d40`, mdaiko `0x84881d38`, curseexpl `0x84901d58`. Shell slots (DLC_ENEMIES.md "Shot hit slots": vt+0x38 tile, +0x40 guard region (flag 0x10), +0x44 the shot's attack hit a body, +0x48 the shot was hit): **pulse (hadouken `0x84a11e38`) and star (gshuriken `0x84991e80`) end on all four** (hit off via vt+0x19c(0), removed next update): they stop at the first enemy they hit and at solid tiles, they do NOT pierce or pass walls; **War Drum (mdaiko)**: only +0x40 (`0x84891cc8`) ends it, tile / contact / hit are `blr`: it pierces and passes walls; **Hexplosives (curseexpl)**: tile `blr` (the bomb uses its own probes), +0x40 -> burst `0x84911fd0`, +0x44 / +0x48 -> burst only for the bomb (`+0x328` = 1 for the parent, 0 for the sparks, `0x84911af8`): the bomb bursts on the first enemy, the sparks pierce.
- Pulse re-hit (closed 2026-11-16): the spec word +0x2c = 1/59.94 s goes to the host shot `+0x114` = the re-hit time it gives its hit records (`0x8248db90`), so 1 frame; moot in practice because the pulse ends on its first hit.
- War Drum level 9 (closed 2026-11-16): vt+0x264(2.0) = part 0 scale x / y = drawn at scale 2.0, and `vt+0x178(1)` sets the "box follows the sprite scale" flag (host `+0x15a`): the box doubles too (war-drum.md).
- (Closed 2026-11-16: the "hit-effect variant" of char 11 is the grave look, section 1; the `vt+0x264` factor is the drum scale. vt+0x3e4 filter resolved 2026-10-29: section 1.)
- Hexplosives sparks: pierce bodies and breakable shots (hit slots `0x84912038` return for a spark), end on a guard region. Bomb probes are point probes without push-out (hexplosives.md, FU-H2).
  nothing to compare or take over.

## 5. Base record and Godot
- `player_fuma.def` (DLC_CHARACTERS.md): HP 300, MP 100, STR 7, INT 7, CON 4, MND 5, LCK 4, slot mask 0x4ffc, start gear Pulse Blade (195 = row 144),
  Samurai Plate (728), War Drum / Throwing Star / War Drum / Hexplosives in slots 8..11, no RB item. CONFIRMED (decoded file).
- **Built 2026-10-28** (`godot/characters/fuma/`, roadmap M2/20): `FumaKit` = `FumaAttack` (BelmontWhip with Fuma's anims 0x49 / 0x4a / 0x4b, the
  stroke pick, the pulses 0.1 s into a Pulse Blade swing) + `FumaSubweapons` (BelmontSubweapons: the three rows, War Drum pose 0xde / 0xdf) + the shot
  classes `FumaPulse`, `FumaDrum`, `FumaStar`, `FumaHexplosive`. No skill, no arts. Test `fuma_test.gd`. Not seen in play.
- Throwing Star: V-OBSERVED in Xenia (2026-10-28): the star disappears on hitting an enemy (Godot `FumaStar._on_enemy` removes it); the DLL's enemy-hit slot was not read for this.

## 6. Routines table (checklist step 1, 2026-11-01)
Method: `tools/xex_extract.mjs` of `dllFuma.dll`, then every routine compared with dllSimon (`_scratch/dlc/simon/dllSimon.pe`): instruction words must match, branch displacements are ignored, and each `lis`-based data load is replaced by **the value it loads**, so a different float or int constant shows up but a different address does not. This also covers the leaf routines that have no `.pdata` entry (jump states 0xb..0xe, states 3, 4, 7, 9, 0x21, 0x23). The 2026-10-28 shape signature (366 of 374 `.pdata` functions) missed those. Result: **every shared state routine loads the same values as Simon's**, and Simon's = Jonathan's = Soma's core (CHARACTER_PHYSICS.md). The real differences are listed below. Two apparent ones are compiler noise: in the Update of states 0x24 / 0x35, Simon sets an unused 6th argument `r8 = 6` before `0x8364cca0(this, 0x17, 3, 0, 0)`, which takes 5. Init `0x83640090`: walk speed `P+0x13c` = **90** (`0x83631d6c`) and gravity vt+0x28(**580**) (`0x83631d70`), as every character. CONFIRMED.

| State | Enter / Update / slot 2 | What | Status | Godot |
|---|---|---|---|---|
| 1, 5, 8 | `83646620/83646768/83646928`, `836469e0/83646aa8/83646bd0`, `83647580/836476b0/836477d8` | idle, turn (anim 0x11), walk family | FAITHFUL (shared) | `Player._physics_process` ground branch, `A_TURN` |
| 2, 3, 4, 7, 9 | `83646da8/83646e30`, `83647020/836470a8`, `836471c8/83647268`, `83647380/83647408`, `83647890/83647958` | stand / crouch transitions, crouch walk | FAITHFUL (shared) | `Player` crouch / posture (`_posture_box`) |
| 6 | `83648718/83648850/83648a98` | back-dash (anim 0x2a) | FAITHFUL (shared) | `Player` dash (`DASH_*`) |
| 0xa | `83648ae8/83648c40/83648d98` | slide | FAITHFUL (shared) | `Player` slide (`SLIDE_*`) |
| 0xb, 0xc, 0xd, 0xe | `83649138/83649288`, `83649580/83649658`, `836493e0/836493f8`, `83649780/836497c8` | jump, double jump (anim 0x20 = the spin), damped rise, cut | FAITHFUL (shared) | `Player._air(Air.RISE / DOUBLE / DAMP / CUT)` |
| 0xf, 0x10 | `83647bd0/83647c28/83647d88`, `83647db8/83647e08` | fall, fall after a cut | FAITHFUL (shared) | `Air.FALL`, `Air.CUT_FALL` |
| 0x11..0x14 | `83647ff0`, `836480b0`, `83648240`, `83648470` (Updates `83648170`, `83648358`, `83648588`) | landings by vy | FAITHFUL (shared) | `Player._land`, `_set_land` |
| 0x15 | `83646f70/83647018` | shared (Update = tail call of state 2's) | FAITHFUL (shared) | as state 2 |
| 0x16 | `836498b0/83649ac8` | dive kick | FAITHFUL (shared) | `Air.KICK`, `kick_hit` |
| 0x17, 0x18, 0x19 | `83641358/83641438/83641510`, `83641518/83641668/83641730`, `83641738/83641810/836418d8` | **Fuma's own**: sword stand / crouch / air + subweapon throw | FAITHFUL (attack docs) | `FumaAttack`, `FumaSubweapons` |
| 0x1a..0x1e | `83649db0`, `83649f48`, `8364a0d0`, `8364a220`, `8364a388` | hurt reactions (flinch, types 3/4, knockback hop, 0xd, 0xb/0xc) | FAITHFUL (shared) | `PlayerDamage`, `Player.knockback` |
| 0x1f | `8364a890/8364ab48/8364abe8` | death (anim 0x46 = OPD 19) | FAITHFUL (shared) | `Player.die`, `_dead_step` |
| 0x20..0x23 | `8364ac30`, `8364af18`, `8364b080`, `8364b2d0` | shared host-driven states | as the shared core | shared `Player` |
| 0x24, 0x35 | `8364b398/8364b558/8364b890`, `8364ba78/8364bb58/8364bcd8` | shared request states (push request 0x17 kind 3) | as the shared core | shared |
| no 0x25+ | | no arts, no held whip, no Guard (Simon has 0x25) | CONFIRMED absence | none |

Class vtable `0x83632890`: the slots that differ from Simon's (every other slot has the same code and values):

| Slot | Fuma | Simon | Meaning | Godot |
|---|---|---|---|---|
| vt+0x4 / 0xc | `0x83640090` / `0x83641010` | | init (state list, walk 90, gravity 580, obj+0x348 / 0x34c) | `FumaKit`, `fuma.tres` |
| vt+0x23c / 0x240 | `li r3, 11` | 10 | character id | `char_id = 11` |
| vt+0x268 (idx) | idx 0 -> **0x1a**, 1 -> **0x44** | 0xf / 7 | **warp painting pose** (CONFIRMED 2026-11-15, CHARACTERS.md "Host slots"): two OPD frames of the body sprite; host `0x8244a1c0` (skeleton form: 0x1e / 0x15) -> warpFrame sequence `0x823abb58` state 4 picks idx 1 at rand(0, 100) < 21, the swallowed copy shows that frame after the swirl passes pi/2, state 5 plays voice 0x51 (idx 1) / 0x50 (idx 0) | `CharacterDef.warp_frames` |
| vt+0x17c (anim) | returns 0 | `anim == 0x19` | per-anim flag query; host consumer not traced (the `+0x17c` calls near `0x8244` are another class) | none (0 for Fuma) |
| vt+0x3e4 | `0x83641238` | base filter | attack-info filter: the double-jump spin hurts (section 1) | `Player.spin_power` |
| vt+0x414 | `0x836412f0` | | weapon stroke pick for weapon 0x90 by posture (sword-fuma.md) | `FumaAttack.stroke_for` |
| vt+0x448 | `0x83649da8` = **0** | `\data\sound\VX_CIMON` / `VXJ_CIMON` | **voice bank path: Fuma has none** | `SePlayer.NO_VOICE` |
| vt+0x450 (variant) | table `0x836325f0`, 0x72 entries, **all 0** | cue-name table | voice cue names: none | `SePlayer.NO_VOICE` |

## 7. Stats and growth (checklist step 2, 2026-11-01)
- Base record (section 5, CONFIRMED from the decoded `player_fuma.def`): HP 300, MP 100, STR 7, INT 7, CON 4, MND 5, LCK 4, slot mask 0x4ffc, start gear Pulse Blade 195, Samurai Plate 728, subweapons 1568 / 1570 / 1568 / 1569 in B slots 8..11. Godot: `fuma.tres` (`hp`, `mp`, stats, `slot_bits = 20476` = 0x4ffc) and `ItemCatalog.START_EQUIPMENT["Fuma"]`; `fuma_test` checks them.
- **No EXP / level**: the game has no character level (GAME_REFERENCE.md "Loot and leveling"), and the DLL has no stat writer of its own (stat getters vt+0x274..0x308 are Simon's code). Growth = equipment + subweapon levels (the whip-level rule: attacks/weapon-type/sword-fuma.md and the subweapon docs).
- Difficulty and N players: the DLL reads neither (same code as Simon). The exe scales **enemies** only, in online co-op (COMBAT.md `0x82240538`, FACTS line 170). No player-side scaling. CONFIRMED (code absence in the DLL; host scaling read).

## 8. Movement (checklist steps 3 and 4, 2026-11-01)
- All movement states (1..0x16) are the shared core with the **same values** (section 6), and init sets walk 90 / gravity 580. So every ground and air value is the one from the Soma audit: PLAYER_PHYSICS.md (integrator; jump -290, cut 630, damp 12, double jump -203; landings at 200 / 400; fall 480), CHARACTER_PHYSICS.md (back-dash 270 px/s for 0.4 s, slide 270 px/s for 0.6 s, dive kick 260 / 450 with bounce -300) and PLAYER_AUDIT.md (row verdicts). Godot runs Fuma through the same `Player` code, so nothing per character is needed.
- Collision boxes per stance: standing -4,-30,4,-1 and crouch -4,-16,4,-1 (vt+0x290, section 1) = `body_box` / `low_box`. Slide box: shared and not read (CHARACTER_PHYSICS.md "Hitbox while sliding: not read").
- Double jump = anim 0x20 = OPD 7 `jump 2`, the spin that hurts (section 1).
- **Double-jump / fall look (fixed 2026-11-15, `fuma_double_jump_test`).** Anim table modes (CONFIRMED, `animmap.json` "Fuma"): 0x20 (OPD 7, 4 frames x 2 ticks) = mode 2, loops; 0x22 fall (OPD 6 `rakka`: frame 12 for 20 ticks, then frame 11 for 9) = mode 0, plays once and holds frame 11; 0x1f jump (OPD 5) and 0x23 landing (OPD 8) mode 0. `Player._play` used a hard-coded Soma list: the fall looped (12 -> 11 -> 12 ..., the small sitting-like frame 12 kept coming back) and the spin did not loop. Now both follow the character's own `mode_of` (non-Soma characters; Soma's table is the identity). So Fuma's spin loops and the fall holds the jump pose. **How long the spin runs (CONFIRMED 2026-11-15, PLAYER_PHYSICS.md "Jump anims"):** the 0xc Enter `0x83649580` writes anim 0x20; the 0xc Update `0x83649658` always leaves to 0xd (vy >= -8, ceiling or release), the 0xd Enter `0x836493e0` (0x18 bytes: entered flag only) and its Update write no anim, so the spin runs through 0xc and 0xd until 0xf (vy >= 0) writes 0x22. The 4 frames of OPD 7 are one full turn (90 degrees each; render checked), and the host loop is 7 ticks (2, 2, 2, 1, the last step one tick short) at 1/59.94 s: **a tapped double jump spins about 10 ticks = 1.4 turns, one with A held about 24 ticks = 3.4 turns**. Godot (60 ticks/s, full last step): 1.25 / 3.0 turns (`fuma_double_jump_test`). Godot's only flow change: 0xc went to 0xf at vy >= -8 (one tick early), now 0xd. V reported two flips where the original shows one: the exe gives more than one turn even when tapped, so the count depends on how long A is held (question for V in roadmap M2/20). Other characters: modes of 0x20 / 0x22 are 0 in every table, so their spin plays once (unchanged) and their fall now holds its last frame instead of looping (Soma unchanged: identity remap).
- Gaps inherited from the shared core (not Fuma's own; tracked with the shared player work in roadmap M2/23 "Shared"): the slide hurt box, analog-stick scaling of the dive kick, the half-rate integrator drift terms, `obj+0x254`, and the PLAYER_AUDIT.md rows still marked INFERRED-UNVERIFIED.

## 9. Body, death, interactions, draw, sound, HUD, co-op (checklist steps 5..11, 2026-11-01)
- **Defence (5)**: no Guard and no shield state (no 0x25+, no ability bit; section 1). The hurt check, dispatch 0x1a..0x1e and knockback (types 5, 6: (128, -128); 7..10: (96, -64)) are the shared routines with the same values (section 6): PLAYER_PHYSICS.md "Hurt reaction dispatch", FACTS "Post-hit invincibility" (no timer: it lasts while in hurt states 0x1a..0x1c). Godot: `PlayerDamage.take_hit`, `Player.knockback`. **Not built (shared, not Fuma's): player ailments** (poison, curse, petrify; host-side, FACTS lines 184 / 270 / 504, the ailment-bit meaning is still open). Fuma's OPD has the looks for them (17 `stone`, 18 `stone yure`). Roadmap M2/23 Shared.
- **Death (6)**: state 0x1f is the shared routine (section 6): anim 0x46 = OPD 19 `die`, 24 px/s side speed by hit type, hop -64 with 78.4 gravity, down on landing (PLAYER_DEATH.md). Godot `Player.die` / `_dead_step` through `soma_remap` (`fuma_test`: `a019` plays). Game over / revive / respawn are host-side and the same for everyone (PLAYER_DEATH.md 3, COOP.md). The death voice is silent (below).
- **Interactions (7)**: dllFuma has no interaction code of its own. Doors, chests, switches, the fountain / Grimoire, pickups, shops and grabs are host systems, and the DLL states they drive (0x20..0x24, 0x35) are the shared ones (section 6). Status per system: PLAYER_SYSTEMS.md, COOP.md, the gimmick docs. Nothing per character to build.
- **Draw (8)**: 35 OPD anims in `p_fuma.opd` (`godot/assets/players/fuma/object.json`): 0 `ue b`, 1 `wait`, 2 `walk`, 3 `syagami`, 4 `tatiagari`, 5 `jump`, 6 `rakka`, 7 `jump 2` (spin), 8 `tyakuti`, 9 `tyakuti dai`, 10 `sly`, 11 `back dash`, 12 `kick`, 13 `kick naname`, 14 `damege`, 15 `damage down`, 16 `damage futtobi`, 17 `stone`, 18 `stone yure`, 19 `die`, 20 `attack`, 21 `attack jump`, 22 `attack down`, 23 / 25 `sub weapon`, 24 / 26 `subweapon jump`, 27..29 `gattai taiki / start / loop` (sword-drawn poses with a slash arc; no dllFuma state names their DLL ids, INFERRED: the shared host-driven pose states 0x20..0x23 / co-op), 30..34 unnamed = **shot sprites, not body anims** (render: drum wave, star, bomb, spark, pulse flame; the shot DLLs load `p_fuma.opd`, section 3). DLL anim ids reach them through the anim table `0x83631d90` (`animmap.json` "Fuma", DLC_CHARACTERS.md); both facings = the shared sprite mirror. No afterimage (the DLL queues no effect of its own; the effect queue routines are Simon's). Render: `godot/tests/tools/fuma_render.gd`. **Palette variants (read 2026-11-15, CHARACTERS.md "Colour variants")**: 8 colours = rows 0..7 of the `.col`, picked in the character select / lobby, row 0 during the stone anims 0x40..0x45; `Player.set_variant` (`c_fuma.col` rows 0..7; rows 22 / 23 are his shot sprites).
- **Sounds and voices (9)**: **no voice at all**. vt+0x448 (voice bank path) returns 0, vt+0x450's cue-name table (0x72 entries at `0x836325f0`) is all 0, and package 16 ships no `VX_*` bank (Simon's DLL names `VX_CIMON` / `VXJ_CIMON`). CONFIRMED (code + data). **Bug fixed 2026-11-01:** Godot fell back to Soma's voice bank for any character not in `SePlayer.VOICE_PREFIX`, so Fuma shouted Soma's attack / hurt / death lines. Now `SePlayer.NO_VOICE` keeps him silent (`fuma_test`). SE (jump, dash, slide, kick, landing): the shared core pushes the same SE ids as Simon (same code), played by the shared hooks in `player.gd` (AUDIO.md). Sword / subweapon SE: the attack docs.
- **Camera and HUD (10)**: no camera call in the DLL beyond the shared core. The HUD portrait / face is `g_face10` / `ui_face10` (id - 1 = 10, DLC_CHARACTERS.md; `fuma_test`). HP / MP gauges are shared. Fuma drives no gauge or status icon of his own (no skill, no arts, no RB).
- **Co-op and edge cases (11)**: the skeleton / grave / revive path is host-side and shared (COOP.md; vt+0xa8 skeleton getter = Simon's code). Interrupts and cancels are the shared core (a hurt state replaces any state, landings cancel per PLAYER_PHYSICS.md). Fuma's own rules: crouch throw stands up (0x18 -> 0x17), and the air sword blocks the double jump / kick through the shared `_air_swing` gate (sword-fuma.md). **Read 2026-11-15:** vt+0x268's two ids (0x1a / 0x44, section 6) are the warp painting pose frames (`CharacterDef.warp_frames`, CHARACTERS.md "Host slots"); the voice of that sequence (0x50 / 0x51) is silent for Fuma (no voice bank). vt+0x244 has no caller and vt+0x24c is the DLC file flag (same section).

## Sonnet fix list (attacks, 2026-11-23 INFERRED sweep)
Opus sweep 2026-11-23 (Belmont-family INFERRED tags; jonathan.md has the full list). The War Drum / Throwing Star / Hexplosives tags were stale (read 2026-11-16) and are fixed in their docs.
1. [x] (built 2026-11-23, fuma_shots_test) **BS-I-1 (Fuma part)**: the shared `break_candles` change of jonathan.md BS-I-1 reaches Fuma's DLC shots (candle message 2 -> shell vt+0x80 -> DLL vt+0x44): **Throwing Star** (`0x84991e80`) and **pulse** (`0x84a11e38`) end on the first candle they break; the **Hexplosive bomb** bursts there (`0x84912038` -> burst, sparks n = 3 / 4 / 5 by level); the **sparks** and the **War Drum** (vt+0x44 `blr`) break candles and fly on. Test (`fuma_shots_test`, new case): star and pulse stop at the first of two candles 40 px apart; the bomb bursts at the first candle (3 sparks at L1); the drum breaks both.

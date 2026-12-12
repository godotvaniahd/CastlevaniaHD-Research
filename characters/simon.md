# Simon Belmont, 8-bit (dllSimon, DLC pack 15)

> Layout (V 2026-11-01, M2/22): character doc; every attack has its own doc under attacks/. Attack facts were copied to the attack docs; bullets that belong to exactly one attack were moved there and left a pointer, tables and shared sections stay here.

## Playable character checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the character's DLL class and its states, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Section "Routines table"** (2026-11-01: word + constant-set compare of every state slot vs patched dllSoma and dllJonathan, class vtable slot by slot; new exe work: states 0x1d / 0x24 / 0x25 / 0x35 from the init by hand, the inlined Updates, vt+0x244 / 0x248 / 0x24c / 0x254 / 0x25c / 0x260 / 0x268 / 0x448 / 0x450 / 0x45c, the voice writers).
- [x] 2. Stats and growth: base stats, level / EXP curve, HP / MP, equipment slots and rules, starting gear, difficulty and N-player scaling. **Section "Stats and growth"** (`player_simon.def` + `simon.tres`, audit).
- [x] 3. Ground movement: walk, run, backdash, crouch, slide, stairs / slopes, ledge behaviour, speeds and accelerations, collision box per stance. **Section "Movement"** (shared core = Jonathan's; slide SE 4, anim 0x18 = OPD 7 throughout; inherited shared gaps named there).
- [x] 4. Air movement: jump (variable height), double jump / glide, fall, kick / dive, landing, air control, one-way floors. **Section "Movement"** (dive kick allowed, vt+0x258 = 1; no air Guard; no glide).
- [x] 5. Defence: guard / shield, invulnerability windows, hurt reaction, knockback, ailments (poison, curse, petrify, freeze, stun), recovery. CLOSED 2026-11-22 (AIL-1..6 built: room-to-stand test 0x82455910, landing roll <=, death / revive reset, Glasya bubble + ghost head flags, Co-op partner frees the stone; `player_ailments_ail_test`; the online ailment sync is M5). Notes: **section "Body ..."** (no Guard, no shield, no RB item; hurt states shared; player ailments built 2026-11-02 ([PLAYER_AILMENTS.md](../PLAYER_AILMENTS.md); status look built 2026-11-15; the apply text pop-up, stone dust (event 6) and stone anim freeze read and built 2026-11-22 (AT-P1-4, `StoneDust`, `GuardText` types, `player_ailments_test`); step 5 closed by AIL-1..6; freeze / stun do not exist in the exe); state 0x1d is in his DLL but unreachable (vt+0x248 = 0)).
- [x] 6. Death and revive: death state, game over, co-op revive, respawn point. **Section "Body ..."** (audit; death anim OPD 15, death voice 0xb only).
- [x] 7. Interactions: doors, chests, switches, fountain / Grimoire, items and pickups, shops, ladders, held objects, grabs by enemies. **Section "Body ..."** (no own interaction code; host systems).
- [x] 8. Draw: every body anim and its id, pivots, palette variants, both facings, afterimages and status looks. **section "Body ..."** (28 anims, map, render; sprite origin at the feet checked; colour variants (`c_simon.col`) read 2026-11-15 (CHARACTERS.md "Colour variants"); event 0xc = dust, built 2026-11-15 in `Player`; no body trail (ability mask without bit 2)).
- [x] 9. Sounds and voices: every SE / voice id with its trigger. **Section "Body ..."** (DLL cue table and voice writers read; **Soma-voice bug fixed**: bank `VX_CIMON` converted from DLC pack 15, only `VX_CIM_DAM` is named (hurt + first death voice); lash roll 1..4, RECOVER / PROVOC / CONDITION silent for him).
- [x] 10. Camera and HUD hooks: camera targets and limits, gauges, status icons the character drives. **Section "Body ..."** (audit).
- [x] 11. Co-op and edge cases: N players, simultaneous hits, state interrupts, cancel rules. **Section "Body ..."** (audit; vt+0x268 = warp painting pose, vt+0x24c = DLC file flag: CONFIRMED 2026-11-15, CHARACTERS.md "Host slots").
- [x] 12. Docs, render and test: values tagged and in FACTS.md; a render of every anim; a test for each rule. **Done 2026-11-01:** `godot/tests/tools/simon_render.gd` (all 28 OPD anims, both facings, body boxes), `simon_char_test` (record, boxes, sprite origin, state 0x1d unmapped, dive kick, double jump / slide + SE 4 / back-dash / look up silent / death / petrify / held anims, voices), FACTS lines.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (CLOSED 2026-12-12; vt+0x474 = `GetLandAttackAnime`, Xenon `0x835b3ea0` read; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Shared core gaps (slide hurt box, analog dive-kick scaling, integrator drift, `obj+0x254`, PLAYER_AUDIT rows): M2/23, not Simon's own.
    - Belmont-family INFERRED tags (2026-11-23 sweep): fix-list text, no shipped INFERRED value found in this doc.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    - agrees (class overrides, names only, INFERRED until the Xenon routine agrees): PS3 `DllSimon` (`_ZTV9DllSimon`, 23 own overrides) against the Xenon class vtable table above, anchors at PS3 slot = Xenon vt/4 + 2: IsEnableWeaponSkill (97) = vt+0x17c weapon-skill kind gate; GetID / GetCharacter (145 / 146) = vt+0x23c / 0x240 `char_id` 10; GetName (147) = vt+0x244 dead getter; IsFemale (148) = vt+0x248 slide SE 4 / never vacuumed; IsDLC (149) = vt+0x24c DLC file flag; GetDllInfo (153) = vt+0x25c spawn offset 1.0; GetOpdFileName (154) = vt+0x260 `p_simon.opd` only; GetOpdAnimeTable (155 / 285) = vt+0x264 / 0x470 anim table `0x835a1dd0` (the Xenon vtable has one extra slot from 285 on: PS3 285 = Xenon 0x470); GetOpdPatternNo (156) = vt+0x268 warp frames 7 / 0xf; GetDefaultCollision (166) = vt+0x290 body rect -4,-30,4,-1; GetWeaponGradeNum (237) = vt+0x3ac `li r3, 3` = the three whip levels (the name now confirms the doc's "three whip levels, not three strokes" reading); GetEquipWeaponAnimeID (263) = vt+0x414 stroke pick; GetSoundLoadPath / GetVoiceStrLabel (276 / 278) = vt+0x448 / 0x450 voice bank + cue table. GetSoundLoadLabel (277) is audio plumbing. No override of IsGlyphAbsorb / IsEnableKick: base values (0 / 1) match the doc's vt+0x254 / 0x258.
    - agrees (action vtables): the 4 `SimonAction_*` classes = AttackStand / AttackSit / AttackAir = states 0x17..0x19 (lash, subweapon throw) and WeaponSkill = state 0x25 (Vampire Killer shot). Everything else (walk, jump, slide, landings, hurt, death, look-up) is the shared core, matching the doc's "1..0x24, 0x35 shared core (= Jonathan)"; his state 0x1d (vacuum) is unreachable, consistent with no vacuum action class. Per-move behaviour: whip-simon / weapon-skill attack docs (audited), not re-checked here.
    - RESOLVED 2026-12-12 (one trace for all Belmont / Soma DLLs; see richter.md / soma.md Q1): Xenon vt+0x474 = **`GetLandAttackAnime(OPDANIME)`**, read from Simon's own copy `0x835b3ea0` (identical base-copy jump table over anims 0x4b..0xc4 via byte table `0x835a2818`). It maps the current air attack anim to the stand attack anim on landing (0 = no conversion); caller = the shared landing helper `0x830abc10` (`land != 0` -> state 0x17 stand swing, gated by weapon rec+8 bit 0x4000 clear). The "rows >= 0x79 gate" label was wrong (corrected above). **Simon CLEAN**: he uses only the horizontal lash (stand 0xbb / crouch 0xbc / air 0xbd), so the only map that fires is 0xbd -> 0xbb, which the generic `CharacterAttack._land_as_stand_swing` already produces (lands on `body_ids[0]` = 0xbb). No fix.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    - names for the class and its 4 states (above), no new values for the shared layer; the whip / weapon-skill numbers are in the audited attack docs. One open lead (the PS3 `GetLandAttackAnime` body) is the shared question above.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    - Settled 2026-12-12: vt+0x474 `GetLandAttackAnime` is CONFIRMED from Simon's own Xenon copy (class table above); shipped landing is CLEAN, no change. The doc has no other shipped INFERRED value of its own (a lists only shared-core gaps and the Belmont-family fix-list tags, M2/23 and move docs).

## Attacks
- [Whip (weapon type 17): Simon's lash and whip level](../attacks/weapon-type/whip-simon.md) (weapon-type)
- [Weapon skill (QCF + X) and the Vampire Killer shot](../attacks/art/weapon-skill-vampire-killer.md) (art)
- Subweapon throw: section 2 of this doc (objects: the subweapon docs listed in [Jonathan](jonathan.md) Attacks).

Everything needed to build Simon: what he shares with Jonathan's Belmont kit, his whip (three whip levels, not three strokes), the weapon skill and
its shot (`dllshotFCvkshot.dll`), and the per-character numbers. Source: `dllSimon.dll` (package 15, `_scratch/rebuild/dlcpk/09/data/player`, DLC
DLLs are unpatched; base 0x835a0000), decompiled 2026-10-28 with the current Xenon VMX128 rules by `tools/ghidra/decomp_player_dll.bat Simon ...
835a3c00 ba0 835bf350 835bf3a0` to `re/dllSimon_decompiled.c`; the shot DLL (base 0x83c80000) by `decomp_player_dll.bat Vkshot ... 83c82e00 800
83c98dd0 83c98e20` to `re/dllVkshot_decompiled.c`. Small vtable slots and constants read from the PE images (`tools/xex_extract.mjs`,
`tools/ghidra/ppcd.py`); host code from `re/xe_decompiled.c`. Data: `player_simon.def` (DLC_CHARACTERS.md), `weaponset_dlc15` row 143,
`weaponskillset_dlc15` row 25, `godot/assets/players/simon` (OPD), `fx/weapon/wp/wpaa`, `wpab`, `wpac`. Anim ids are DLL ids; `OPD n` = anim n of
`p_simon.opd` through the anim map (`animmap.json` key `Simon`, table `0x835a1dd0`). Facing: right = +x. Values px/s, px/s^2. Tags per METHOD.md.

## 1. Object, movement, state table (CONFIRMED)
- Object 0x34c bytes (factory `0x835b0000`), class vtable `0x835a28e8`, init `0x835b00f8`: state objects at `obj+0x5c + 4N` for **N = 1..0x24,
  0x25 and 0x35**. There is **no state 0x2a / 0x2b (held whip)** and no art or Guard state; ability bits `obj+0x210 |= 1` only (command history;
  Jonathan / Richter also set 0x40 = the host's held-whip effect 10). **Simon has no held / rope whip.**
- Character id **10** (vt+0x240 `0x835b1150` = `li r3, 10`). Weapon OPD count vt+0x3ac = `li r3, 3`.
- **Movement = Jonathan's core** (2026-11-01 routines table: the Enters match; his Updates are compiled inline but reach the same values minus the Guard / art tries): the Enter / Update of every movement state 1..0x16 (walk, jump, double jump, fall, slide 0xa,
  back-dash 6, dive kick 0x16, landings 0x11..0x14, crouch) matches dllJonathan's by primary opcode and first register field per instruction (the
  CHARACTER_PHYSICS.md "Method" 2 comparison; 2026-10-28, 325 of 372 functions also equal Richter's), and the float pool holds no value that Richter's lacks except the body rect (-30, -16). So the 8-bit Simon walks
  and jumps like the other Belmonts; no 8-bit movement values (no fixed jump arc). The look is only the sprite set (32 x 32 frames).
- **Body rect** (vt+0x290 `0x835b12a8`): standing **-4, -30, 4, -1**; posture 1 (crouch) with the second argument 0: **-4, -16, 4, -1**. The host
  position is at the feet (the 32 px frames end at 0) -> `Rect2(-4, -30, 8, 29)` / `Rect2(-4, -16, 8, 15)`.
- Command table (`obj+0x14c..0x15c`): **one** command, list `0x835a2630` = {0x60, 2, 0xa, 8} newest first = **down, down + forward, forward, then X
  or Y** (0x60 = X | Y: the matcher `0x835b43d8` accepts either button and reports hand 5 for X, 6 for Y), state {0x25}, matcher kind `obj+0x158` =
  **9** (weapon skill; kind 10 = martial art adds the owned / MP check in the DLL, kind 9 does not), art id list none (-1).

| State | What | Enter / Update / Exit |
|---|---|---|
| 1..0x24, 0x35 | shared core (= Jonathan) | |
| 0x17 / 0x18 / 0x19 | whip lash stand / crouch / air; subweapon throw | `0x835b13a8` / `0x835b1490` / `0x835b15f0` (vtables `0x835a2d68` / `d80` / `d98`) |
| 0x25 | **weapon skill** (Vampire Killer shot) | `0x835b16c8` / `0x835b17a8` / `0x835b18b8` (vt `0x835a2db0`) |

## 2. Whip lash and subweapons
### Lash (CONFIRMED code)
(Moved verbatim to [attacks/weapon-type/whip-simon.md](../attacks/weapon-type/whip-simon.md).)
### Whip level (CONFIRMED code + data)
(Moved verbatim to [attacks/weapon-type/whip-simon.md](../attacks/weapon-type/whip-simon.md).)
### Subweapon throw (CONFIRMED code)
- Stand 0x17 and air 0x19 with request kinds 2..5: anim **0xef / 0xf0 = OPD 18 `sub weapon` (2 + 3 + 14 = 19 t)** and the push `0x835bcca0(this,
  row, category 2, 0, 0, 6)` (= Richter's). No held type (no Wrecking Ball). Crouch 0x18 with a subweapon request rewrites the state to 0x17 (stands
  up), as Richter.
- Skill list (base record, kind 2): **1551 Knife, 1552 Axe, 1553 Holy Water, 1554 Cross, 1556 Bible**; equip masks `o20` = 0x21c include bit 9 =
  char id 10 for those five, Ricochet Rock's 0x1c does not. Retro subweapons: the DLC Javelin and R. Dagger / Axe / Boomerang / Fire Bomb (o20 = 0x21c, bit 9) are usable by Simon too; objects ported 2026-10-28, see RETRO_SUBWEAPONS.md (they are not in his five-id skill list, so they do not feed the whip level sum). Start: B Bible, Up+B Axe, Side+B Cross, Down+B Holy Water (no Knife). **V-OBSERVED in Xenia 2026-10-28 (Offensive Gear page: X Vampire Killer, Y and RB empty, B Bible, Up+B Axe, Side+B Cross, Down+B Holy Water): the decoded loadout is right.**
- Knife spawn (host `0x8252b158`): for char id 10 the first knife's offset is moved by **x -8, y +6** (from (14, -10) to (6, -4); all levels, the
  first knife only). CONFIRMED code. Godot shifts the cast point of the knife throw (the extra knives follow the first, BelmontKnife).

### Sonnet fix list (attacks, 2026-11-16)
**BUILT 2026-11-16 (Sonnet batch 2): SI-F1 / S1 / D1 (`SimonFireball`: ends on enemy / breakable shot / tile / guard like the timeout, SE 0x70 / 0x37, mirror by the exe flip, fire end random), test `simon_fireball_test`; SI-R1: render `simon_attack_render.gd` (ground lash with the three sets, fireball), crouch / air lash cells open. Not seen in play.**
Simon's attack docs: [whip-simon.md](../attacks/weapon-type/whip-simon.md) (11/12), [weapon-skill-vampire-killer.md](../attacks/art/weapon-skill-vampire-killer.md) (11/12); the subweapon objects are Jonathan's (their fix lists in jonathan.md).
1. **SI-F1** `SimonFireball`: stop and burn out (SE 0x37, anim 27, free at its end) on the first enemy / breakable shot, solid tile at its point and guard region; keep the 1.0 s timeout (weapon-skill doc fix 1).
2. **SI-S1** `SimonFireball`: SE 0x70 at the spawn, SE 0x37 at the end.
3. **SI-D1** `SimonFireball`: mirrored when flying right (exe flip 2 for vx > 0, the art faces left), `fire end` mirrored at random 50 %.
4. **SI-R1** a Simon attack render: lash with each weapon set (wpaa / wpab / wpac, stand / crouch / air, both facings) and the fireball (fly, fire end, enemy / wall end); a test for the fireball end rules and that it outlives Simon.

## 3. Weapon skill (QCF + X) and the Vampire Killer shot
(Moved verbatim to [attacks/art/weapon-skill-vampire-killer.md](../attacks/art/weapon-skill-vampire-killer.md).)
## 4. Base record and Godot
- `player_simon.def` (DLC_CHARACTERS.md): HP 300, MP 100, STR 7, INT 7, CON 5, MND 4, LCK 4, slot mask 0x4ffc, start gear Vampire Killer (194 =
  row 143), Leather Plate (714), Bible / Axe / Cross / Holy Water in slots 8..11, no RB item. CONFIRMED (decoded file).
- **Built 2026-10-28** (`godot/characters/simon/`, roadmap M2/19): `SimonKit` = `SimonAttack` (BelmontWhip: anims 0xbb / 0xbc / 0xbd, crouch stroke
  1, whip level -> wpaa / wpab / wpac), `BelmontSubweapons` (knife shift (-8, +6)), `SimonSkill` (BelmontArts row: command, 5 MP, rooted, shot at
  0.1835 s) and `SimonFireball` (BelmontShot with `base_dir` = the player sets). Test `simon_test.gd`. Not seen in play.

## Routines table (checklist step 1, 2026-11-01)
Method: unpatched DLC `dllSimon.dll` (`_scratch/mx/Simon.pe` from `tools/xex_extract.mjs`, base 0x835a0000) against patched dllSoma (`_scratch/somatu/soma.pe`) and patched dllJonathan (`_scratch/mx/Jonathan.pe`) with the Charlotte / Maria session scripts (word compare after following 4-word stubs; per state slot the set of float / double constants and `li` immediates reached through `bl` calls, depth 12). State list from the init `0x835b00f8` (`p[0x17 + state]`; 0x1d, 0x24, 0x25 and 0x35 read by hand: vtables `0x835a34d0`, `0x835a355c`, `0x835a2db0`, `0x835a3570`), class vtable **`0x835a28e8`**, object 0x34c bytes (factory `0x835b0000`). Result: **no Simon state reaches a float constant that Soma's or Jonathan's does not**; Enters 1..0x16 and 0x1a..0x23 reach the same values. The differences: (a) **his Updates are compiled inline** (one long function per state instead of Jonathan's short wrapper; e.g. idle `0x835b6760`: the hurt check, the queued-state checks, then the request kind `obj+0x25c` -> state 0x17, the jump / move checks and the command matcher) and reach the same values minus Soma's soul tries (li 38 / 39, constants -3, 0.4, 9) and minus Jonathan's Guard / art tries (li 41 / 42 = states 0x29 / 0x2a, and the air-Guard 24 / 32 of the fall Update); (b) his own states 0x17..0x19 (lash / subweapon throw) and 0x25 (weapon skill); (c) a state **0x1d** that Jonathan lacks (below); (d) the li 129..138 / 76 sets are the same depth-12 call-chain artefact the Shanoa / Maria runs saw.

| State | Enter / Update / slot 2 | What | Status | Godot |
|---|---|---|---|---|
| 1, 5, 8 | `835b6618/835b6760/835b6920`, `835b69d8/835b6aa0/835b6bc8`, `835b7578/835b76a8/835b77d0` | idle, turn, walk family (Update = shared values + lash / subweapon / skill start) | FAITHFUL (shared) | `Player._physics_process` ground branch |
| 2, 3, 4, 7, 9, 0x15 | `835b6da0/835b6e28`, `835b7018/835b70a0`, `835b71c0/835b7260`, `835b7378/835b7400`, `835b7888/835b6760`, `835b6f38/835b6e28` | stand / crouch transitions, crouch walk | FAITHFUL (shared) | `Player` crouch / posture |
| 6 | `835b8710/835b8848/835b8a90` | back-dash (anim 0x2a = OPD 24 `back dash`) | FAITHFUL (shared) | `Player` dash |
| 0xa | `835b8ae0/835b8c38/835b8d90` | slide: the shared slide Enter (vx 270, brake -540, 0.6 s), **SE 4** (vt+0x248 = 0), dust event 0xc, anim **0x18** (OPD 7 `sly`) throughout (no 0x17 in his table) | FAITHFUL | `Player` slide, `soma_remap` |
| 0xb..0xe | `835b9130/835b9280`, `835b9550/835b9628`, `835b93d8/835b93f0`, `835b9778/835b97c0` (slot 2 `835b9750`) | jump, double jump (0x20 = OPD 4 `jump`), damped rise, cut | FAITHFUL (shared) | `Player._air` |
| 0xf | `835b7bf8/835b7c50/835b7e90` | fall (no air Guard try, unlike Jonathan) | FAITHFUL (shared) | `Air.FALL` |
| 0x11..0x14 | `835b8018`, `835b8178`, `835b8238`, `835b84f0` (Updates `835b80d8`, `835b80d8`, `835b8350`, `835b8608`) | landings (480 / 960) | FAITHFUL (shared) | `Player._land` |
| 0x16 | `835b98a8/835b9ac0` | dive kick (vt+0x258 = 1; anims 0x2d / 0x2e = OPD 8 / 9 `kick` / `kick naname`) | FAITHFUL (shared) | `Air.KICK` |
| 0x17 / 0x18 / 0x19 | `835b13a8/835b1468/835bc278`, `835b1490/835bc488/835bc588`, `835b15f0/835bbdf0/835bbeb0` | **Simon's own**: lash stand / crouch / air, subweapon throw | attack docs | `SimonAttack`, `BelmontSubweapons` |
| 0x1a, 0x1b, 0x1c | `835b9da8/835b9ed8`, `835b9f40/835ba060`, `835ba0c8/835ba188` | hurt flinch, types 3/4, knockback hop (hurt voice helper `0x835b9ca0` = Soma's rule) | FAITHFUL (shared) | `PlayerDamage`, `Player.knockback` |
| **0x1d** | `835ba218/835ba2e0` | vacuum hold (Enter: anim **0xfd**, velocities 0, posture 0; Update: back to idle when the hit type `obj+0x2b4` clears). **Unreachable**: the host sets hit type 0xd only when vt+0x248 allows it (enemies/pros.md), and his vt+0x248 = 0; 0xfd has no entry in his anim table | not needed (dead code) | none |
| 0x1e | `835ba380/835ba4f0` | petrify (shared code; voice 0xf; anims 0x41 / 0x40 = OPD 14 / 13 `stone yure` / `stone`) | FAITHFUL (one look) | `PlayerAilments`, `Player.stone` |
| 0x1f | `835ba888/835bab40/835babe0` | death (anim 0x46 = OPD 15 `die`; voice 0xb / 0xc) | FAITHFUL (shared) | `Player.die`, `_dead_step` |
| 0x20 | `835bac28/835bad28` | held by an enemy (anim 0xfc = OPD 10 `damege`) | FAITHFUL (shared) | `Player.held_by` |
| 0x21 | `835baf10/835bafb8` | look up (anim 6 = OPD 25 `ue b`; voice 0xe at the shared 1.5 s, empty in his table) | FAITHFUL (shared) | `Player.look_up` |
| 0x22, 0x23 | `835bb078/835bb1b0`, `835bb2c8/835bb2f0` | host-driven states | as the shared core | shared `Player` |
| 0x24 | `835bb390/835bb550/835bb890` | co-op combo pose (anims 0xec..0xee = OPD 20..22 `gattai *`) | NOT BUILT (co-op, shared) | none |
| 0x25 | `835b16c8/835b17a8/835b18b8` | weapon skill (Vampire Killer shot) | attack doc ([weapon-skill-vampire-killer.md](../attacks/art/weapon-skill-vampire-killer.md)) | `SimonSkill` |
| 0x35 | `835bba78/835bbb58/835bbcd8` | shared host request state | as the shared core | shared |

Class vtable `0x835a28e8`, the slots that differ from Soma's `0x83092e50` / Jonathan's `0x83122e18` (every other slot reaches the same code; stat getters vt+0x274..0x308 differ only in their data addresses):

| Slot | Simon | Soma / Jonathan | Meaning | Godot |
|---|---|---|---|---|
| vt+0x23c / 0x240 | `li r3, 10` | 1 / 3 | character id | `char_id = 10`, `weapon_char_id = 10` |
| vt+0x244 | `li r3, 0` | 0 / 2 | **no caller** (CONFIRMED 2026-11-15: no `lwz 0x244` -> `mtctr` in the whole exe .text except an enemy net-sync class, none in the DLLs; not the skill kind, which comes from the character record +0x314): dead getter | none needed |
| vt+0x248 | `li r3, 0` | 0 / 0 | slide SE 5 switch and the vacuum gate: **SE 4**, never caught (state 0x1d dead) | defaults |
| vt+0x24c | `li r3, 1` | 0 / 0 | **DLC file flag** (CONFIRMED 2026-11-15): 1 = the body OPD path (host `0x82448330`) and the voice bank path (`0x824537b8`) get the character's DLC package mount (`0x8291d9d4` list, entry obj+0x928) + `:` as prefix; 0 = base-game files (`game:` for the bank) | none needed (assets pre-extracted) |
| vt+0x254 | `li r3, 0` | 0 / 0 | glyph absorb | `Player.absorbs_glyphs()` false |
| vt+0x258 | `li r3, 1` | 1 / 1 | dive kick allowed | default `dive_kick` |
| vt+0x25c | writes 1.0 (`[0x835a1dcc]`) | 1.0 | spawn offset (record +0x10 = 1): position at the feet | `sprite_origin` 0 |
| vt+0x260 | `0x835b1160`: `data/opd/player/simon/p_simon.opd` only | body + weapon paths | body OPD (the whip sprites come from the weapon sets wpaa / wpab / wpac) | `sprite_dir` simon |
| vt+0x264 / 0x470 | anim table `0x835a1dd0` | own | DLL anim id -> OPD (`animmap.json` "Simon") | `CharacterDef.opd_of` |
| vt+0x268 (idx) | idx 0 -> **7**, 1 -> **0xf** | other ids | **warp painting pose** (CONFIRMED 2026-11-15, CHARACTERS.md "Host slots"): two OPD frames of the body sprite; host `0x8244a1c0` (skeleton form: 0x1e / 0x15) -> warpFrame sequence `0x823abb58` state 4 picks idx 1 at rand(0, 100) < 21, the swallowed copy shows that frame after the swirl passes pi/2, state 5 plays voice 0x51 (idx 1) / 0x50 (idx 0) | `CharacterDef.warp_frames` |
| vt+0x290 | `0x835b12a8` | own | body rect -4,-30,4,-1; low -4,-16,4,-1 | `body_box` (-4,-30,8,29), `low_box` (-4,-16,8,15) |
| vt+0x3ac | `li r3, 3` | 1 | weapon OPD count (three whip levels) | attack side |
| vt+0x448 / 0x450 | `\data\sound\VX_CIMON` / `VXJ_CIMON` (`0x835a1c74` / `0x835a1c8c`) / cue-name table `0x835a2650` (0x72 entries) | own | voice bank, variant -> cue (step 9) | `SePlayer.VOICE_TABLE["Simon"]` (fixed) |
| vt+0x45c | `li r3, 0` | own | art / cast voice: none | none |
| vt+0x17c, 0x3a8, 0x414, 0x41c, 0x428, 0x44c, 0x460, 0x464, 0x46c, 0x474, 0x478, 0x47c | stubs or small own (0x414: rows == 0x11; **0x474 `0x835b3ea0` = `GetLandAttackAnime`**, CONFIRMED 2026-12-12 = the base-copy jump table over anims 0x4b..0xc4 via byte table `0x835a2818`, air anim -> stand anim on landing, 0 = none; same as Richter / Soma) | own | weapon-skill kind gate, weapon draw, stroke pick, held-ability query (0: no held whip), air spell gate, cast gate, hurt voice for hit type 0xd (0) | attack side |

## Stats and growth (checklist step 2, 2026-11-01)
- Base record `player_simon.def` (DLC pack 15, layout DATA_TABLES.md 4, decoded in DLC_CHARACTERS.md; CONFIRMED): char id 10, +0x10 = 1, +0x14..0x1a = 0, 0, **31** (portrait frame), 1, HP 300, MP 100, STR 7, INT 7, CON 5, MND 4, LCK 4, slot bits **0x4ffc** (slots 0 / 1 bits off as Jonathan; no RB item), start gear Vampire Killer 194 (= weapon row 143, slot 0), Leather Plate 714 (3), Bible 1556 (8), Axe 1552 (9), Cross 1554 (10), Holy Water 1553 (11); name `Simon`, model `simon/p_simon`, kind 2, 5 skill ids 1551..1554, 1556. Godot: `simon.tres`, `ItemCatalog.START_EQUIPMENT["Simon"]`; checked by `simon_char_test` (V-OBSERVED loadout, section 2 of this doc).
- No EXP / level (GAME_REFERENCE.md "Loot and leveling"); the DLL writes no stat (getters = Soma's code with other data addresses). Growth = the whip level from the five subweapon use counters (whip-simon.md), subweapon levels and equipment.
- Difficulty and N players: no DLL read; enemy-side scaling only (COMBAT.md `0x82240538`). CONFIRMED (code absence in the DLL).

## Movement (checklist steps 3 and 4, 2026-11-01)
- All movement states reach Soma's / Jonathan's values (routines table): every ground and air value is the Soma audit (PLAYER_PHYSICS.md: walk 90, gravity 580, jump -290, cut 630, damp 12, double jump -203, landings 200 / 400, fall 480; CHARACTER_PHYSICS.md: back-dash 270 px/s 0.4 s, slide 270 / -540 0.6 s, dive kick 260 / 450; PLAYER_AUDIT.md rows). No 8-bit movement (no fixed jump arc, no stiff jumps): the 8-bit look is only the sprite set. Godot runs Simon through the same `Player` code.
- Boxes: standing -4,-30,4,-1 and low posture -4,-16,4,-1 from the feet (vt+0x290) = `Rect2(-4, -30, 8, 29)` / `Rect2(-4, -16, 8, 15)`. Slide box: shared, not read.
- Anims (`animmap.json` "Simon", table `0x835a1dd0`): double jump 0x20 = OPD 4, back-dash 0x2a = OPD 24, slide 0x18 = OPD 7 throughout, landings 0x23 / 0x25 / 0x26 / 0x27 = OPD 0 / 0 / 23 / 23, dive kick 0x2d / 0x2e = OPD 8 / 9, look up 6 = OPD 25.
- **Slide SE 4** (vt+0x248 = 0): Godot pushes SE 4 by default. **Dive kick allowed** (vt+0x258 = 1). No Guard (ground or air), no art, no held whip, no glide; his only own movement rules are attacks (swings lock the facing (PLAYER_PHYSICS.md); the weapon skill roots him: attack docs).
- Gaps inherited from the shared core (roadmap M2/23 "Shared"): slide hurt box, analog dive-kick scaling, half-rate integrator drift, `obj+0x254`, PLAYER_AUDIT.md INFERRED-UNVERIFIED rows.

## Body, death, interactions, draw, sound, HUD, co-op (checklist steps 5..11, 2026-11-01)
- **Defence (5)**: no Guard, no shield, RB slot empty (slot bits, start gear). Hurt states 0x1a..0x1c reach the shared values; hurt voice helper `0x835b9ca0` = Soma's rule (hit types 1..4 -> 7 / 8 / 9 random, 5..10 -> 10, 0xd -> vt+0x478 = 0): PLAYER_PHYSICS.md "Hurt reaction dispatch", FACTS "Post-hit invincibility". Godot: `PlayerDamage.take_hit`, `Player.knockback`. **Not built (shared): player ailments** (poison, curse, petrify; petrify 0x1e = the shared code, anims OPD 14 / 13). **State 0x1d** (vacuum hold, anim 0xfd) is compiled into his DLL but unreachable: vt+0x248 = 0 keeps Persephone's vacuum from catching him, and 0xfd is not in his anim table; nothing to build.
- **Death (6)**: state 0x1f reaches the shared constants: anim 0x46 = **OPD 15** (`die`), hop -64 with 78.4 gravity, death voice variant 0xb / 0xc: 0xb = `VX_CIM_DAM`, 0xc empty (so half his deaths are silent; cue table, CONFIRMED). Godot `Player.die` / `_dead_step`, `SePlayer.death_cue`; `simon_char_test`. Game over / revive / respawn are host-side, the same for everyone (PLAYER_DEATH.md 3, COOP.md).
- **Interactions (7)**: dllSimon has no interaction code of its own (no class slot beyond the routines table differs); doors, chests, switches, fountain / Grimoire, pickups, shops and grabs are host systems driving the shared states 0x20..0x24 / 0x35 (held by an enemy = 0x20, anim 0xfc = OPD 10). Chest loot uses his character id 10 for the item permission (COOP.md "Chests"; equip masks with bit 9, section 2). Nothing per character to build.
- **Draw (8)**: 28 OPD anims in `p_simon` (`godot/assets/players/simon/object.json`, 32 x 32 frames); DLL ids reach them through the table `0x835a1dd0` (`animmap.json` "Simon"); both facings = the shared sprite mirror. **Sprite origin CONFIRMED**: record +0x10 = 1, vt+0x25c writes 1.0, rect y2 = -1: the position is the feet; his idle frame's lowest row sits at feet - 1 = the box bottom (`simon_char_test`). Render `simon_render.gd` (step 12): every anim stands on the feet line inside its box; `damege` (10), `stone` (13) and `stone yure` (14) are drawn grey by their own OPD frames. Status looks: look up OPD 25, held / hurt OPD 10, petrify OPD 13 / 14 (not built), co-op combo OPD 20..22 `gattai *` (state 0x24, not built), `fireball` / `fire end` OPD 26 / 27 (the weapon-skill shot, attack doc). **Palette variants (read 2026-11-15, CHARACTERS.md "Colour variants")**: 8 colours = rows 0..7 of the `.col`, picked in the character select / lobby, row 0 during the stone anims 0x40..0x45; `Player.set_variant`. **Event 0xc** (the old "afterimage event") is the dust puff emitter: the shared slide / back-dash / landing dust is built in `Player` (2026-11-15, EFFECTS.md "Player DLL effect events").
- **Sounds and voices (9)**: bank `\data\sound\VX_CIMON` (vt+0x448 `0x835b1358`; `VXJ_CIMON` for Japanese), DLC pack 15 (`data/sound/VX_CIMON.xwb`, two waves: `VX_CIM_DAM`, `VX_CIM_ATK`, each named for the default and six colour sets `VX_CIM1..6_`). The DLL's cue-name table (vt+0x450 `0x835a2650`, 0x72 entries, CONFIRMED) names **only variants 6..0xb, all `VX_CIM_DAM`**; every other variant is empty, and `VX_CIM_ATK` is named nowhere in the DLL. Writers (the voice setter `0x835bd8c0`, CONFIRMED): the lash Enter rolls 1..4 at 30 % (`0x835bbd28` -> `0x835bd918`; all empty -> silent), hurt 7..10 (`0x835b9ca0`) -> `VX_CIM_DAM`, death 0xb / 0xc -> `VX_CIM_DAM` / silent, look up 0xe, petrify 0xf (silent), co-op combo voices (state 0x24 `0x835bb550`: {0x12..0x19, 0x1b}, empty -> silent); nothing writes variant 6. **Bug fixed 2026-11-01:** Godot had no voice entry for him and played **Soma's** voices (attack, hurt, death, look-up PROVOC); now `SePlayer.VOICE_TABLE["Simon"]` maps 6..0xb to `VX_CIM_DAM` and silences the rest; the bank is converted by rebuild step 5f (`VX_CIMON`) and copied by `se2godot.mjs` (`DLC_BANKS`). SE: jump, back-dash, slide (SE 4), dive kick, landing = the shared core's pushes; weapon / subweapon / shot sounds: attack docs.
- **Camera and HUD (10)**: no camera call in the DLL beyond the shared core. HUD face `g_face09` (char id - 1; `godot/assets/ui/menu/g_face09.png` from pack 15), portrait frame **31** of `p_simon` (record +0x18, HUD.md "Portrait"); HP / MP gauges shared. He drives no gauge of his own (the weapon skill pays 5 MP: attack doc; no status icon).
- **Co-op and edge cases (11)**: skeleton / grave / revive path host-side and shared (COOP.md). The combo pose is state 0x24 (shared), not built. Interrupts and cancels are the shared core plus his own: the lash / subweapon / weapon-skill start from the Updates (request kind `obj+0x25c` -> 0x17, the command matcher kind 9), no Guard or art tries, no held whip (vt+0x428 = 0). Local only: the Update start checks need `obj+0x22c == 1` like every character. **Read 2026-11-15:** vt+0x268's two ids (7, 0xf) are the warp painting pose frames (`CharacterDef.warp_frames`, CHARACTERS.md "Host slots"); vt+0x244 has no caller and vt+0x24c is the DLC file flag (same section).

## Sonnet fix list (attacks, 2026-11-23 INFERRED sweep)
Opus sweep 2026-11-23 (Belmont-family INFERRED tags; jonathan.md has the full list).
1. [x] (built 2026-11-23, simon_fireball_test) **BS-I-1 (Simon part)**: the shared `break_candles` change of jonathan.md BS-I-1 also reaches `SimonFireball` (DLC shot: candle message 2 -> shell vt+0x80 -> DLL vt+0x44 `0x83c91e50`): the fireball burns out (stop, SE 0x37, anim 27, freed at its end) on the first candle it breaks. Test (`simon_fireball_test`, new case): a fireball meeting a candle breaks it, then plays `fire end` with v = 0 and does not break a second candle 30 px further. Retro subweapons Simon throws: jonathan.md BS-I-1 test.

# Jonathan Morris (dllJonathan)

> Layout (V 2026-11-01, M2/22): character doc; every attack has its own doc under attacks/. Attack facts were copied to the attack docs; bullets that belong to exactly one attack were moved there and left a pointer, tables and shared sections stay here.

## Playable character checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the character's DLL class and its states, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Section "Routines table"** (2026-11-01: word + constant-set compare of every state slot vs dllSoma, class vtable slot by slot; new exe work: slide anim, vt+0x244 / 0x260 / 0x268 / 0x448 / 0x450).
- [x] 2. Stats and growth: base stats, level / EXP curve, HP / MP, equipment slots and rules, starting gear, difficulty and N-player scaling. **Section "Stats and growth"** (raw record 0x1f8 + `jonathan.tres`).
- [x] 3. Ground movement: walk, run, backdash, crouch, slide, stairs / slopes, ledge behaviour, speeds and accelerations, collision box per stance. **Section "Movement"** (shared core, values checked against the exe; slide anim traced; inherited shared gaps named there).
- [x] 4. Air movement: jump (variable height), double jump / glide, fall, kick / dive, landing, air control, one-way floors. **Section "Movement".**
- [x] 5. Defence: guard / shield, invulnerability windows, hurt reaction, knockback, ailments (poison, curse, petrify, freeze, stun), recovery. CLOSED 2026-11-22 (AIL-1..6 built: room-to-stand test 0x82455910, landing roll <=, death / revive reset, Glasya bubble + ghost head flags, Co-op partner frees the stone; `player_ailments_ail_test`; the online ailment sync is M5). Notes: **section "Body ..."** (DLL part audited, Guard in its attack doc; player ailments built 2026-11-02 ([PLAYER_AILMENTS.md](../PLAYER_AILMENTS.md); status look built 2026-11-15; the apply text pop-up, stone dust (event 6) and stone anim freeze read and built 2026-11-22 (AT-P1-4, `StoneDust`, `GuardText` types, `player_ailments_test`); step 5 closed by AIL-1..6; freeze / stun do not exist in the exe)).
- [x] 6. Death and revive: death state, game over, co-op revive, respawn point. **Section "Body ..."** (audit + `jonathan_test`).
- [x] 7. Interactions: doors, chests, switches, fountain / Grimoire, items and pickups, shops, ladders, held objects, grabs by enemies. **Section "Body ..."** (no character code; shared host systems).
- [x] 8. Draw: every body anim and its id, pivots, palette variants, both facings, afterimages and status looks. **section "Body ..."** (83 anims, map, render; sprite origin checked; colour variants read 2026-11-15 (CHARACTERS.md "Colour variants"); event 0xc = dust, built 2026-11-15 in `Player`; no body trail (ability mask without bit 2)).
- [x] 9. Sounds and voices: every SE / voice id with its trigger. **Section "Body ..."** (DLL cue table read; hurt-voice cue bug fixed).
- [x] 10. Camera and HUD hooks: camera targets and limits, gauges, status icons the character drives. **Section "Body ..."** (audit).
- [x] 11. Co-op and edge cases: N players, simultaneous hits, state interrupts, cancel rules. **Section "Body ..."** (audit; vt+0x268 = warp painting pose, vt+0x24c = DLC file flag, vt+0x244 has no caller: CONFIRMED 2026-11-15, CHARACTERS.md "Host slots").
- [x] 12. Docs, render and test: values tagged and in FACTS.md; a render of every anim; a test for each rule. **Done 2026-11-01:** `godot/tests/tools/jonathan_render.gd` (all 83 OPD anims, both facings, body boxes; checked by eye: feet on the line, box on the body, mirror lines up), `jonathan_test` (record, boxes, sprite origin, double jump / slide / back-dash / death anims, slide SE, voices), `jonathan_sounds_test` (cue table), FACTS lines.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - Sonic Strike: anim-end callback (INFERRED); shipped as the 400 forward vx and the 0.2669 s box. **CONFIRMED 2026-12-13** (sonic-strike.md).
    - Sonic Strike second box geometry (INFERRED: same rect as hurt box): shipped that way. **CONFIRMED 2026-12-13** (`0x8244a450`, sonic-strike.md).
    - Sonic Strike / Uppercut knock class `+0x18` = 0 (INFERRED): shipped.
    - Names Sonic Strike 1 strike / slash (INFERRED): shipped as the names.
    - Axe contact direction (INFERRED): shipped as the knock vector from the axe contact; direction comment still open.
    - Flag bit 0x40 other hittable (INFERRED), shot base category calls: shipped as read in the table.
    - Co-op combo poses ids 0xec..0xee (host-driven, INFERRED by name): shipped as host poses.
    - Voices: cue map: **CONFIRMED** from the DLL's own cue-name table `0x83122b68` (AUDIO.md "Jonathan sounds"); shipped as the cue table.
    - Shared core gaps (M2/23): not Jonathan's own.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    - agrees (class overrides): PS3 `DllJonathan` (`_ZTV12DllJonathan`, 26 own slots incl. dtors; the rest `PlayerDll_DllBase::`) against the Xenon class vtable table ("Routines table"). Slot rule: PS3 slot = Xenon vt/4 + 2 up to vt+0x464; from vt+0x46c the anchors sit at +1 (vt+0x470 anim table = 285, vt+0x47c = 288 `GetKickVoiceID`; Xenon vt+0x468 has no PS3 twin). Names only, INFERRED until the Xenon routine agrees. Anchors: GetID / GetCharacter (145 / 146) = vt+0x23c / 0x240 char id 3; GetName (147) = vt+0x244 (no caller); IsFemale / IsDLC (148 / 149) = vt+0x248 / 0x24c; GetDllInfo / GetOpdFileName (153 / 154) = vt+0x25c / 0x260 OPD paths; GetOpdAnimeTable (155 / 285) = vt+0x264 / 0x470; GetOpdPatternNo (156) = vt+0x268 warp pose 0x17e / 0xf6; GetDefaultCollision (166) = vt+0x290 body rect -4,-43,4,-1; GetAttackDirResult (250) = vt+0x3e0 (stick pair, the host's attack-direction read: the doc's row labels it "weapon draw parameters", stale; Julius's doc reads the same body as the stick pair); GetEquipWeaponAnimeID (263) = vt+0x414 stroke pick (diagonal air-down lash, whip-jonathan.md); IsSpecialAction (268) = vt+0x428 held-whip query (bit 0x40 -> state 0x2b); GetSoundLoadPath / Label / VoiceStrLabel (276..278) = vt+0x448 / 0x44c / 0x450 `VX_JONATHAN` + cue table; GetSkillVoiceID (281) = vt+0x45c art voice (`vt+0x45c(10, art)`); CheckAttackPosition (284) = vt+0x46c air spell gate / lash states; GetKickVoiceID (288) = vt+0x47c dive-kick voice 3 (`CharacterDef.dive_kick_voice`). Every override is a data getter or gate already listed; none points at behaviour we lack.
    - agrees (action vtables): all 32 `JonathanAction_*` classes map onto the Xenon state table: Stand / Walk(Start, End) / TurnAround / Sit(Start, End) = 1..9, 0x15; BackDash = 6; Sliding = 0xa; Jump* = 0xb..0xe; Fall / FallSmall = 0xf / 0x10; Land* = 0x11..0x14; Kick = 0x16 dive kick; AttackStand / Sit / Air = 0x17..0x19 (lash / throw); Knee = 0x25 Danger Knee; SonicAttack = 0x26 Sonic Strike; Rolling = 0x27 Forward Roll; Upper = 0x28 Uppercut; GuardStand / GuardAir = 0x29 / 0x2a Guard; Chain = 0x2b held whip (`PLAYER::EFFECT::Chain`, whip-jonathan.md). Each art twin is already named in its attack doc (danger-knee, sonic-strike, forward-roll, uppercut, guard). No Pose / Learning / Fog class: Jonathan has none, matching the doc.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    - names for the class and all 32 states (the art states are already tied to their attack docs). The one open structural read is `PLAYER::EFFECT::Chain` `SetUp / SetRight / SetDown / CalcDownPos` (names confirm separate directional paths), which is listed as open in whip-jonathan.md, not here. No data tables in the demo index.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    - Sonic Strike anim-end callback, second box, knock class, names; Axe contact direction; flag bit 0x40; shot base calls; co-op combo poses 0xec..0xee; voice cue map: stay INFERRED; they are move / shot values owned by the audited attack docs (sonic-strike, axe, whip-jonathan), and `DllJonathan` has no override that carries them.
    - Voices cue map: CONFIRMED on Xenon (cue-name table `0x83122b68`), not by the demo; the PS3 `GetVoiceStrLabel` / `GetSkillVoiceID` / `GetKickVoiceID` names agree with the shipped cue table but carry no cue strings in the index.
    - Co-op combo poses: stay INFERRED by name; no Jonathan combo action class exists on the PS3 side.
    - Shared-core gaps (M2/23): not Jonathan's own.

## Attacks
- [Whip (weapon type 17): Jonathan's Vampire Killer lash and held whip](../attacks/weapon-type/whip-jonathan.md) (weapon-type)
- [Knife (subweapon row 0)](../attacks/subweapon/knife.md) (subweapon)
- [Axe (subweapon row 1)](../attacks/subweapon/axe.md) (subweapon)
- [Holy Water (subweapon row 2)](../attacks/subweapon/holy-water.md) (subweapon)
- [Cross (subweapon row 3)](../attacks/subweapon/cross.md) (subweapon)
- [Ricochet Rock (subweapon row 4)](../attacks/subweapon/ricochet-rock.md) (subweapon)
- [Bible (subweapon row 5)](../attacks/subweapon/bible.md) (subweapon)
- [Boomerang (subweapon row 6)](../attacks/subweapon/boomerang.md) (subweapon)
- [Shuriken (subweapon row 7)](../attacks/subweapon/shuriken.md) (subweapon)
- [Kunai (subweapon row 8)](../attacks/subweapon/kunai.md) (subweapon)
- [Paper Airplane (subweapon row 9)](../attacks/subweapon/paper-airplane.md) (subweapon)
- [Wrecking Ball (subweapon row 10, held type 1)](../attacks/subweapon/wrecking-ball.md) (subweapon)
- [Grenade (subweapon row 11)](../attacks/subweapon/grenade.md) (subweapon)
- [Uppercut (martial art 0)](../attacks/art/uppercut.md) (art)
- [Danger Knee (martial art 4)](../attacks/art/danger-knee.md) (art)
- [Sonic Strike (martial art 5)](../attacks/art/sonic-strike.md) (art)
- [Forward Roll (martial art 8)](../attacks/art/forward-roll.md) (art)
- [Guard (martial art 10, RB)](../attacks/art/guard.md) (art)

Everything needed to build Jonathan without more tracing: whip, held whip, subweapons, martial arts, Guard, his own states, and how the
DLC Belmonts (Richter, Julius) share his code. Source: title-update `dllJonathan.dll` (base 0x83120000), decompiled to
`re/dllJonathan_decompiled.c` by `tools/ghidra/decomp_player_dll.bat` (GHIDRA.md); exe = patched default.xex (`re/xe_decompiled.c`);
data = `assets/json/*` and `godot/assets/players/{tpm,wp75}`. Facing: `obj+0x250 == 0` = facing right (CHARACTER_PHYSICS.md).
"Forward" below = the facing direction. Tags per METHOD.md. Anim ids are DLL ids; `OPD n` = anim n of `P_TPM.OPD` through the
anim map (CHARACTERS.md "Anim id map"), ticks at 60/s.

## 1. Object, flags, state table (CONFIRMED)
- Object 0x34c bytes (factory `0x83130000`), class vtable `0x83122e18`; ctor tail `0x83130090` builds the state objects
  (`obj+0x5c+4N`) and sets **ability bits `obj+0x210 |= 0x41`** (vt+0x424(bit) tests them): bit 0x1 = the host keeps an input
  history for command moves (martial arts, section 5), bit 0x40 = the host creates the held-whip effect (type 10, section 3).
  Soma/Alucard do not have them; Julius has 0x241 (section 8).
- State table (Enter / Update / anim-end per state vtable slots 0/1/2; slot 3 = accepts an attack request):

| State | What | Enter / Update / end | Accepts X/Y/B |
|---|---|---|---|
| 1..0x24, 0x35 | shared core (same layout as Soma, CHARACTER_PHYSICS.md) | | as Soma |
| 0x17 / 0x18 / 0x19 | whip lash stand / crouch / air overlay; subweapon throw | 0x83131828 / 0x83131940 / 0x83131a38; 0x83131aa8 / 0x83131c08 / 0x83131c68; 0x83131cd0 / 0x83131e10 / 0x83131e70 | yes |
| 0x25 | **Danger Knee** (art 4) | 0x83132ac8 / 0x83132c48 / 0x83132ed8 | no |
| 0x26 | **Sonic Strike** (art 5) | 0x83133420 / 0x831334c8 / 0x831336c0 | no |
| 0x27 | **Forward Roll** (art 8) | 0x831330f0 / 0x83133220 / 0x831332f8 | no |
| 0x28 | **Uppercut** (art 0) | 0x83133820 / 0x83133948 | no |
| 0x29 | **Guard**, ground (art 10, RB) | 0x831324f0 / 0x831325f8 | no |
| 0x2a | **Guard**, air | 0x83132748 / 0x83132848 | no |
| 0x2b | **held whip** (X kept down after a lash) | 0x83131ef8 / 0x831320c8 | no |

The art number = martialartsset record index (`o3a`); each art Enter asks the host voice for category 10 with that number
(`vt+0x45c(10, art)`: Danger Knee 4, Uppercut 0, Guard 10), which is how the states were identified. This closes the old "0x25..0x28 by
sprite frames, 0x26 open" reading (CHARACTER_PHYSICS.md 3): 0x26 is Sonic Strike, Guard is 0x29/0x2a. CONFIRMED (code + data).

## 2. Whip (Vampire Killer) lash
(Moved verbatim to [attacks/weapon-type/whip-jonathan.md](../attacks/weapon-type/whip-jonathan.md).)
## 3. Held whip (state 0x2b) and the "whip swing" question
(Moved verbatim to [attacks/weapon-type/whip-jonathan.md](../attacks/weapon-type/whip-jonathan.md).)
## 4. Subweapons
### Throw (CONFIRMED code)
- B is the host "soul attack" path (ATTACK_AND_CANDLES.md 1b): direction picks one of the B / Up+B / Side+B / Down+B slots, MP from the
  subweapon record **`o10` (TU values 6,12,15,15,12,15,10,10,10,5,12,12)**, RequestAttack kind 2..5.
- Stand 0x17 / crouch 0x18 Enter with kind 2..5: body anim **0xef OPD 17 (33 t)**, or **0xde OPD 58 (24 t, loop)** when the request's item
  type `obj+0x140` == 1; then the push `0x8313c248(this, row, category 2, 0, type == 1)` -> host factory 1 (category 2 -> 1, table
  `0x821df3a0`), and the throw voice `vt+0x45c(2, kind)` (always set, `0x8313cf90`).
- Item type 1 is a **held throw**: the stand update keeps the pose until B (bit 7) is released **and** at least 0.7 s passed
  (`0x83122144`). In the air (0x19 overlay Enter `0x83131cd0`, anim **0xf0 OPD 18 'ueb' 18 t**) a type 1 request leaves the overlay at
  once with no push. **V (Xenia 2026-10-26): the Wrecking Ball cannot be thrown in the air and costs nothing there; on the ground the MP is paid once at the cast and the spin is free while B is held. CONFIRMED (observation).**
- **Item type** = `0x823ca4e0(global id)`: for subweapons (kind 5) the **u32 at record +0** (`o00:o02`). Only **Wrecking Ball** (row 10,
  `o02` = 1) is type 1; the other eleven are 0. CONFIRMED (code + data). So every subweapon uses the same poses (0xef stand / crouch,
  0xf0 air) except the Wrecking Ball (0xde, held, ground only). The old "o06 = type" guess was wrong: `o06` is the element mask.
### Row names (corrected 2026-10-26, CONFIRMED)
The name of a subweapon record is text cat 13 index **`o24`** (as for the DLC tables), not the record index: text 4 "Stopwatch" has no
record and records 4..11 are text 5..12. Rows: 0 Knife, 1 Axe, 2 Holy Water, 3 Cross, **4 Ricochet Rock, 5 Bible, 6 Boomerang,
7 Shuriken, 8 Kunai, 9 Paper Airplane, 10 Wrecking Ball, 11 Grenade**. Checks: MP `o10` and the user masks `o20` match the community
FAQ (Ricochet Rock 12 MP, Jonathan / Richter / Julius = mask 0x1c; Bible 15; Paper Airplane 5; Grenade 12), the element bits match the
item texts (Grenade fire, Wrecking Ball strike), and each factory id's object matches its name (row 4 ricochets with `SE_SW_JEWEL`, row 8
uses the `kunai` frame, row 9 the `paperp` frame). `tools/join_text.mjs` now joins on `o24`. Equip mask `o20`: rows 0-3, 5 = 0x21c,
row 4 = 0x1c, rows 6-11 = 4: **all twelve can be equipped by Jonathan** (char id 3 = bit 2).
### Projectiles (host factory 1 = `0x82488250`, jump table `0x821df198`, factory id = record row; CONFIRMED)
Each factory call builds one object `ctor(this, owner, cast point, facing-left flag, level byte = level - 1, ...)`; objects that come
in several copies spawn the extra copies themselves. All except the Axe are shot-base objects (`0x82534a18`, category 1, their row id,
damage as in "Damage" below). The object update `0x824823a0` moves `pos += v dt` without blocking, then tests one probe point
(pos + `+0x34/+0x38`) against the tiles and calls slot **+0x6c (tile contact, argument = tile type byte)**; an object without its
own +0x6c passes through walls. Slot +0x90 = touched an enemy guard / shield region (flag 0x10, corrected 2026-11-10, attacks/shared/subweapon-shot.md), +0x94 = touched an enemy or a breakable shot (flag 8); the base slots are
empty, so **an object without its own +0x94 pierces** (re-hit by the per-target list, key = slot kind). Sprites: `+0x82483918(part,
n)` = static frame n, `0x82483720(part, n)` = anim n (the Kunai's frame 1 is named `kunai`, the Paper Airplane's frame 8 `paperp`).
Sounds `0x82599310(id)`; ids from the 0x821091c0 table (AUDIO.md). cos = `0x82755460`, sin = `0x82755380` (cos adds pi/2).
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 0 | Knife | `0x8252b0d8` -> `0x8252b158` (`0x821ef2f8`) | uy00 frame 15 | gone on enemy |
| 1 | Axe | `0x8248b820` -> axe class `0x82498ea8` (`0x821ea310`) | ub01 frame 8/9/10 | pierces |
| 2 | Holy Water | `0x82529f28` (`0x821ef188`); flame `0x8252a900` (`0x821ef220`) | uy01 frame 0; flame uy01 anim 0 | flames pierce |
| 3 | Cross | `0x8251bfb0` (`0x821ee8e8`) | uy00 frame 0 (L9 frame 2) | pierces |
| 4 | Ricochet Rock | `0x82538fc0` (`0x821ef9b0`) | uy00 anim 0 | pierces |
| 5 | Bible | `0x8250e3b0` (`0x821ee1e0`) | uy00 frame 13 (L9 14) | pierces |
| 6 | Boomerang | `0x82515e30` (`0x821ee400`) | uy02 frame 0 (L9 1) | pierces |
| 7 | Shuriken | `0x8253c3d0` (`0x821efbb0`) | uy02 frame 6 (L9 7) | sticks + fades |
| 8 | Kunai | `0x8252bdf0` (`0x821ef3b8`) | uy04 frame 1 | gone on enemy |
| 9 | Paper Airplane | `0x8252dac8` (`0x821ef4f0`) | uy04 frame 8; L5-8 anim 1 or 2 (rand), L9 anim 3 | drops + fades |
| 10 | Wrecking Ball | `0x825764a0` (`0x821f2838`) | uy02 frame 4 (L9 5), chain frame 20 | pierces |
| 11 | Grenade | `0x82527100` (`0x821eee78`) | uy02 frame 17 (L9 18) | explodes |
- subweaponset `o2e:o30` = the 4-character sprite name (`UY00`, `UY01`, `UY02`, `UY04`; Knife ctor passes `uy00`). CONFIRMED.
- **Knife** (CONFIRMED): spawned at hand + (forward 14, y -10); flies st... moved verbatim to [attacks/subweapon/knife.md](../attacks/subweapon/knife.md).
### Knife object (RE 2026-10-26, CONFIRMED unless tagged)
(Moved verbatim to [attacks/subweapon/knife.md](../attacks/subweapon/knife.md).)
### The other eleven objects (RE 2026-10-26, CONFIRMED unless tagged)
"Forward" = facing; y down; L = level 1..9, b = level byte L - 1; t in s. "Probe" = the tile probe offset (+0x34/+0x38).
- **Axe** (row 1): the factory calls `0x8248b820` with type byte -1, so ... moved verbatim to [attacks/subweapon/axe.md](../attacks/subweapon/axe.md).
- **Holy Water** (row 2): spawn + (forward 10, -8); velocity (forward 80... moved verbatim to [attacks/subweapon/holy-water.md](../attacks/subweapon/holy-water.md).
- **Cross** (row 3): spawn + (forward 12, -12); straight at **300 px/s**... moved verbatim to [attacks/subweapon/cross.md](../attacks/subweapon/cross.md).
- **Ricochet Rock** (row 4): spawn + (forward 16, -16); velocity **400 p... moved verbatim to [attacks/subweapon/ricochet-rock.md](../attacks/subweapon/ricochet-rock.md).
- **Bible** (row 5): spawn + (forward 15, -20); speed s = 100, heading a... moved verbatim to [attacks/subweapon/bible.md](../attacks/subweapon/bible.md).
- **Boomerang** (row 6): spawn + (forward 12, -12); speed s = 400; angle... moved verbatim to [attacks/subweapon/boomerang.md](../attacks/subweapon/boomerang.md).
- **Shuriken** (row 7): spawned at the cast point; the first one spawns ... moved verbatim to [attacks/subweapon/shuriken.md](../attacks/subweapon/shuriken.md).
- **Kunai** (row 8): spawn at the cast point + 0; the first spawns **2 /... moved verbatim to [attacks/subweapon/kunai.md](../attacks/subweapon/kunai.md).
- **Paper Airplane** (row 9): spawn + (forward 25, -10); vx = cos(a) x 3... moved verbatim to [attacks/subweapon/paper-airplane.md](../attacks/subweapon/paper-airplane.md).
- **Wrecking Ball** (row 10, **type 1 held**): pivot = cast point + (-4 ... moved verbatim to [attacks/subweapon/wrecking-ball.md](../attacks/subweapon/wrecking-ball.md).
- **Grenade** (row 11): spawn + (forward 10, -8), velocity (forward 150,... moved verbatim to [attacks/subweapon/grenade.md](../attacks/subweapon/grenade.md).
  the same shapes (cross out and back, kunai break, plane drop-and-fade, grenade bounce, holy water burning on the floor), its own
  Solid object (`0x82527f10`, only while exploding, when the hit region is live): removed.
### Damage of the subweapon shots (CONFIRMED, shot damage `0x82533878`, category 1 = subweapon)
The shot base ctor `0x82534a18(this, sprite, owner, category 1, id, 9, type)` stores `0x82533878(1, id, owner, type)` as power and
`subweaponset o14 x 1/59.94 s` (`0x82533c60`, constant `0x821d4848`) as re-hit time, with **type = level - 1**:
- `d = o0a + (o0c - o0a) x 0.125 x type` (o0a = level 1 value, o0c = level 9 value; **no mastery factor**, unlike souls).
- `d x= 1 + 0.01 x GetStat(0x21)` (**Brilliant Mail** 5 -> x1.05); for id 3 (Cross) also `x (1 + 0.01 x GetStat(0x1a))` (**Staurolite**).
- `d = d + (d/64 + 0.25) x INT` (INT = `0x824526d0`, vt+0x2c8 + vt+0x310, the same INT term as bullet souls). Then the enemy's
  `Damage()` (COMBAT.md) applies DEF and resistances.
- Flags (`0x82533088`): `0x40000000` (player owner) | 2 | element bits from **`o06`** mapped `bit i -> 0x20 << i` (bits 0..7); **only o08 < 0 ->
  0x20000** and |o08| goes to the shot's `+0x18` (corrected 2026-11-10, `0x82533088` re-read: Axe, Boomerang, Wrecking Ball, Grenade only; enemy-side meaning unread). See [shared/subweapon-shot.md](../attacks/shared/subweapon-shot.md) 4.
| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Knife | 4 | 24 | 1 f | 4 (element 2) | 50 |
| Axe | 8 | 64 | 25 f | 1 | -300 |
| Holy Water | 10 | 60 | 16 f | 0x40 (element 6) | 150 |
| Cross | 10 | 60 | 20 f | 0x41 | 200 |
| Ricochet Rock | 6 | 48 | 12 f | 4 | 150 |
| Bible | 8 | 48 | 40 f | 0x40 | 150 |
| Boomerang | 6 | 48 | 20 f | 1 | -200 |
| Shuriken | 5 | 30 | 1 f | 1 | 100 |
| Kunai | 5 | 30 | 1 f | 4 | 100 |
| Paper Airplane | 4 | 32 | 1 f | 4 | 50 |
| Wrecking Ball | 9 | 72 | 12 f | 2 | -400 |
| Grenade | 10 | 60 | 20 f | 8 | -400 |
Rows by `o24` name (section "Row names"; before 2026-10-26 rows 4..11 were listed one name early). Element names (0 slash, 1 strike,
2 pierce, 3 fire, 6 holy) are the COMBAT.md order, now matched by the item texts (Grenade fire, Wrecking Ball strike, Bible holy).
Knife level 1, INT 5: 4 + (0.0625 + 0.25) x 5 = 5.56. All ten shot-base ctors pass category 1 and their own row (CONFIRMED, each
ctor read 2026-10-26); the Axe goes through the axe class (INFERRED same row, see "The other eleven objects").
### Levels and level gain (CONFIRMED, 2026-10-26)
- **Owned** = item byte high nibble (save `0x1400 + global id`, ids 1551..1562) non-zero. The nibble is **not** the level.
- **Level** = `0x823ca6d8(char id, kind 5, local id)`: for kinds 5 (subweapons), 9, 10, 11 it reads a **use counter** and returns
  `1 + number of thresholds <= counter` over **16, 64, 256, 1024, 4096, 16384, 32768, 99999** (table `0x821d48c0`), so level 2 at 16,
  ... level 9 at 99999 (0 if not owned). The throw request (`0x8244ce88`, request category 2 -> kind 5) passes this level, the
  knife count and the damage use type = level - 1, the menu shows it (`0x823e4c8c`) and the whip ATK sums it (section 2).
- **Counter** = u32 at save block `B + 0x2638 + 4 x ((char id - 1) x 50 + local id)` (save object `+0x1018 + 4 x (0x98e + ...)`; SAVE.md
  row 0x2638), **per character**, capped 99999. Jonathan = char id 3, Knife counter at `B + 0x2800`.
- **Gain**: on every shot touch event (kind 2) where the shot's owner is a player and the touched object is an enemy (object flag bit
  0x4) or flag bit 0x40 (INFERRED other hittable), the shot base (`0x82534b38`) calls `0x8245d008(owner, category, id)`: categories
  1 / 3 / 6 / 7 -> kinds 5 / 9 / 10 / 11; **points = max(1, int(F0 x int(1 + GetStat(0x0c))))**, F0 = the stage set.dat
  float 0 (`0x825928d0(0)`; normal 1, 1.25, 1.5, 1.75, 2, 2 by chapter, hard 4..4.5, survival 1 / 10, STAGES.md), GetStat(0x0c) =
  **number of Master Rings** worn (effect 0x0c adds 1 each). So one hit = one point on chapter 1 normal, two with a Master Ring. Hits
  count, kills do not; each knife hit counts once (the knife ends on its hit).
- The level is never written back into the item byte: it is computed from the counter whenever it is needed.
  ring2` (PlayerStatus.cs): the same "per hit x (1 + rings)" shape, but the fan scales by enemy level, the original by the stage
  float. Fan Knife damage = INT x a per-subweapon value x 1.0..1.4 by level, flight 12 u/s for 5 s: the same INT basis, other numbers.

## 5. Martial arts
### Arts list (martialartsset, CONFIRMED data; owner by equip mask `o2a` bit (char id - 1))
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 0 | Uppercut | 5 | 200 | Jonathan, Julius (4), Richter (5) | 0x28 | down, up, Y |
| 1 | Tackle | 15 | 175 | Richter | | |
| 2 | Spin Kick | 0 | 125 | Richter | | |
| 3 | Guardian Knuckle | 10 | 175 | Maria (9) | | |
| 4 | Danger Knee | 5 | 150 | Jonathan | 0x25 | back, down, forward, Y |
| 5 | Sonic Strike | 15 | 150 | Jonathan | 0x26 | up, back, down, forward, Y |
| 6 | Somersault | 0 | 0 | Richter | | |
| 7 | Omnia Vanitas | 5 | 0 | Julius | | |
| 8 | Forward Roll | 10 | 0 | Jonathan | 0x27 | forward, down, back, forward, Y |
| 9 | Sliding Kick | 0 | 125 | Richter | | |
| 10 | Guard | 0 | 0 | Jonathan | 0x29 / 0x2a | RB |
Char ids 4 = Julius, 5 = Richter follow from the masks (Uppercut 28 = ids 3, 4, 5; Omnia Vanitas 8; Richter's four 16). The commands
match the guide's list exactly. `o1c` = percent of the weapon attack (CONFIRMED, "Art damage" below; 0 for the evasions). Global item id = 2221 + idx (Guard 2231 = start item).
### How an art starts (CONFIRMED code)
1. **Host input history** (`0x824495e8`, only with ability bit 0x1): every frame, if the held word `& 0x7f` (bits 0-3 left, right, up,
   down; 0x10, 0x20 X, 0x40 Y) is non-zero and differs from the last entry, it is appended to the list at player `+0x96c` (max 20, the
   oldest dropped); if it does not change for **0.5 s** (`0x82103838`) the list is cleared.
2. Every frame the host calls `0x82449a40`, which hands the list to **DLL vt+0x42c** (`0x83136660`). Command tables: list pointers
   `0x83122b38`, states `0x83122b48` = {0x25, 0x26, 0x27, 0x28}, art ids `0x83122b58` = {4, 5, 8, 0}; each command is stored newest
   first, entries 1 = back, 2 = forward, 4 = up, 8 = down (left/right swapped by facing), 0x40 = Y. Matching walks the history from
   the newest entry: an entry that equals the next command step advances, other entries are skipped, **the opposite direction of a step
   aborts it**; a button step needs that button in the entry. The art must be owned (host callback, category 0xc) and MP >= its cost;
   the **longest** matching command wins.
3. The host gets {kind 10, art id} from vt+0x430, the cost from the item record `+0x22` (= `o22`), clears the history and calls
   RequestAction (vt+0x164: one buffered action, state, cost).
4. The DLL takes the buffer in `0x8313cce0`, called from the updates of idle, walk, crouch, landings, back-dash and the lash: if
   controlled, not skeleton, room to stand and MP >= cost: ChangeState(art state) and **pay the MP** (vt+0x94).
Note: the Y press that ends the command is also Jonathan's Y-hand press; with no Y weapon (slots 0/1 bits off for Jonathan) only the
art comes out (INFERRED).
### Learning
Arts are items (kind martial art, ids 2221..2231) found in chests (guide: Danger Knee ch 2, Forward Roll ch 3, Uppercut ch 4/7, Sonic
Strike ch 6 Hard); owning one is all the matcher needs. Guard is a start item.
### Per-art motion (CONFIRMED values; px/s, px/s^2, "forward" by facing)
| Art | Motion | Invulnerable (vt+0x218) | Other |
|---|---|---|---|
| Danger Knee 0x25 | anim 0xda OPD 47 (71 t, knee box 2,-35 24x24); air rising mode 2; **vx 300 forward, ax -450; vy -100, g 550**; **its box hitting something** (once; host hit flag vt+0x1d8, corrected 2026-11-10, not a jump press) switches to **vx -200, ax +400 (back), vy -50, g 600**; ends when vx reaches 0 (ground -> idle, air -> fall); on landing: anim 2, vx x 1/3 when |vx| > 150, dust event 0xc (kind 0, 2 puffs); also ends at its anim end (71 t) | from the start until 0.5 s | SE id 1, voice art 4, event 1 (start/stop) |
| Sonic Strike 0x26 | wind-up anim 0xe0 OPD 62 (30 t) standing still; at its end (state slot 2 = anim-end callback, INFERRED): **vx 400 forward**; 0.1335 s later anim 0xe2 OPD 69 and **ax -1500**, dust event 0xc; vx stops at 0; **0.5 s** after the dash start -> idle | from the dash start to 0.2669 s | SE id 0x20; damage = a body-sized second box from the dash start for 0.2669 s (`obj+0x27d`, see Art damage) |
| Forward Roll 0x27 | anim 0xd9 OPD 16 (28 t); ground; **vx 400 forward, ax -1000**, stops at 0 (0.4 s, 80 px) | 0.3337 s (20 f) | SE id 5, event 0xc |
| Uppercut 0x28 | anim 0x21 OPD 27 (45 t, fist box 4,-60 25x61); ground start, vx 0, **vy -300, g 580** (77.6 px rise); at the apex (vy >= 0) or a ceiling -> fall 0xf | until 0.2503 s (15 f) | SE id 2, voice art 0, event 1 |
SE ids are the DLL's sound-list ids (`0x8313d098` -> host vector `+0x328`, AUDIO.md); cues via the exe id table: 1 `SE_PL_JUMP2`, 2 `SE_PL_JUMP_KICK`, 5 `SE_PL_SLIDE2`, 0x20 `SE_PL_MARIA_RECALL` (CONFIRMED id table; whether the sounds fit the arts is for V's ear).
### Art damage (RE 2026-10-26, CONFIRMED unless tagged)
- **Which box**: the host player box pass `0x8244a450` registers, per body frame, box 0 as the hurt box and **box 1 as an attack box**
  (when no request is pending, DLL vt+0x3c4 == 0). Box count = the frame's OPD boxes, at least 1; **DLL vt+0x1e4 (`obj+0x27d`) adds a
  second box** to a frame that has only one, built from the default body box (geometry INFERRED: the same rect as the hurt box).
- **Danger Knee / Uppercut**: box 1 of OPD 47 (knee 2,-35 24 x 24) / OPD 27 (fist 4,-60 25 x 61).
- **Sonic Strike**: OPD 62 / 69 have no boxes; the end of the wind-up (`... moved verbatim to [attacks/art/sonic-strike.md](../attacks/art/sonic-strike.md).
- **Power** (`0x82451758`, used when the DLL's current action `obj+0x23c` = its buffered action kind `obj+0x168`, i.e. an art; art id =
  `obj+0x16c`): `power = int(o1c x max(ATK(X hand), ATK(Y hand)) x 0.01 x (1 + 0.01 x GetStat(3) for art 2 / 9 only))`, with
  ATK(hand) = `0x82451908` = the full weapon attack power `0x824519c8` (`w + (w/64 + 0.25) x STR + gold bonus`) of the weapon in that
  equip slot, 0 if the slot holds no weapon. **So `o1c` is a percent of the weapon attack: Uppercut 200 %, Danger Knee 150 %, Sonic
  Strike 150 %**. GetStat(3) = Spiked Boots (kick arts Spin Kick 2 / Sliding Kick 9 only).
- **The subweapon levels scale the arts** (V's question): through the whip's ATK (section 2), not directly. With every subweapon at
  level 9 the Vampire Killer's w is 60, so an Uppercut hits for 2 x the lash power.
- Other hit fields (martialartsset): element flags **`o0c`** through table `0x821ca1e4` (Uppercut / Danger Knee 2 = element 1 0x40,
  Sonic Strike 1 = element 0 0x20; names INFERRED strike / slash), **re-hit `o26` x 1/59.94 s** (Uppercut, Danger Knee, Sonic Strike 30 =
  0.5 s per target), **`o08`** non-zero -> flag 0x20000 (Uppercut -400, Danger Knee / Sonic Strike -250; negative keeps player
  `+0x18` = 0; meaning INFERRED knock-back class), flags `| 4` (body attack), art 9 adds 0x100000. Facing = DLL vt+0x288.
- Then the enemy's `Damage()` (COMBAT.md, DEF and resistances). Arts give no subweapon level points (only shot categories 1/3/6/7 count).
- The DLL's own attack info vt+0x3e4 (`0x83136330`, `(1 + 0.01 x (stat3 + stat4 x k)) x (1 + 0.25 x STR)`) is used only when no art is
  active (other body boxes; states 0x17..0x1b / 0x2d / 0x2e take the boots terms), so not for Jonathan's arts.
  not the same multiplier.

## 6. Guard (RB, art 10)
(Moved verbatim to [attacks/art/guard.md](../attacks/art/guard.md).)
## 7. Other movement and gaps
- **Forward dash 400 / 1000** = Forward Roll (0x27 above); it is not a free move, it needs the art and 10 MP. The shared back-dash
  (state 6, 270 px/s) is unchanged.
- **0x2b** is the held whip (old guess "air attacks 0x2b" is wrong). The air lash is the shared 0x19 overlay.
- Jonathan's own anim ids used: 0xbb..0xc1 whip, 0xde / 0xef / 0xf0 throw, 0xda, 0xe0, 0xe2, 0xd9, 0x21 arts, 0xea / 0xeb guard.
  Unused by his states: 0xdb..0xdd (OPD 16 copies), 0xe1 (OPD 61), 0xe3 (OPD 70 `mutikou` 31 t), 0xec..0xee (`gattai_*` 80..82 = the
  co-op union pose, INFERRED), 0xff / 0x100 / 0x101.
- Voices: lash / throw variants by the shared roll; art Enters set the host voice from `vt+0x45c(10, art)`. Cue map CONFIRMED (table `0x83122b68`, AUDIO.md "Jonathan sounds"); the throw voices `vt+0x45c(2, row)` are built: "Fix list 2026-12-24".
- **Built 2026-10-26 (J5, J7, J8):** `BelmontCommands` (history + matcher), `BelmontArts` (art states over the Guard, art damage and hits), `JonathanArts` (rows). See CHARACTERS.md "Belmont parts". Not seen in play.

## 8. DLC Belmonts: what Richter and Julius share (CONFIRMED, decompiled with the same script from the DLC packages 13 / 11; output kept
in `_scratch/dlc/`, not in `re/` because DLC is deferred)
| | Jonathan | Richter (`dllRichter`, base 0x83360000) | Julius (`dllJulius`, base 0x832d0000) |
|---|---|---|---|
| Object size, shared states 1..0x24, 0x35 | 0x34c, same layout | same | same |
| Ability bits | 0x41 | 0x41 | **0x241** (+ magnet Swing Whip) |
| Whip lash 0x17/0x18/0x19 | anims 0xbb / 0xbc / 0xbd, 0xc1 | 0xbb / 0xbc / 0xbd | 0xbb..0xc4 + 0x4b / 0x4c (more directions) |
| Held whip (effect 10, same push and params) | 0x2b | **0x2a** | **0x27** (with the extra anims) |
| Own states | 0x25 DK, 0x26 SS, 0x27 FR, 0x28 Uppercut, 0x29/0x2a Guard | 0x25 (anim 0xd9), 0x26 (0xda), 0x27 (0xfe), 0x28 (0x19), 0x29 (0x21 = Uppercut) | 0x25 Omnia Vanitas, 0x26 Uppercut, 0x28 magnet swing, 0x29 launch flight ([julius.md](julius.md)) |
| Arts (martialartsset masks) | Uppercut, DK, SS, FR, Guard | Uppercut, Tackle, Spin Kick, Somersault, Sliding Kick | Uppercut, Omnia Vanitas |
So the **lash, the held whip (host effect 10), the command matcher (same vt+0x42c design, kind 10) and the subweapon throw** are one
shared Belmont kit; each DLC Belmont adds his own arts states and anim ids. Build Jonathan's whip, held whip, subweapon throw and
command matcher as reusable parts (`characters/common/` or a `belmont/` folder) with per-character tables. **Richter: traced 2026-10-28,
see [richter.md](richter.md)** (0x25 Tackle, 0x26 Spin Kick, 0x27 Somersault, 0x28 Sliding Kick, 0x29 Uppercut; no Guard). **Julius: traced
2026-10-28, see [julius.md](julius.md)** (nine-direction lash, RB lash + magnet swing, Omnia Vanitas, Uppercut).

## Routines table (checklist step 1, 2026-11-01)
Method: patched `dllJonathan.dll` (`_scratch/mx/Jonathan.pe`, base 0x83120000) against patched dllSoma (`_scratch/somatu/soma.pe`, base 0x83090000), with the Alucard session's scripts (word compare after following 4-word stubs, and per state slot **the set of float / double constants reached through `bl` calls**, depth 12). Unlike Alucard, Jonathan is compiled like Soma (most slots word-identical apart from branch offsets). State list from the init `0x83130090` (pointers `p[0x17 + state]`), class vtable `0x83122e18`, object 0x34c bytes. Result: **every movement, hurt, death and host-request state reaches Soma's values**; the only differences are where Soma calls his soul checks (constants -3, 0.4, 9, 0.01; li 38 / 39 = request states 0x26 / 0x27) Jonathan calls his lash start `0x8313c630` -> `0x8313c730` (action 0x17 + the attack voice pick `0x8313d118`), his Guard try `0x8313cba8` (li 41 / 42 = states 0x29 / 0x2a) and the art buffer `0x8313cce0`, plus the slide below. CONFIRMED.

| State | Enter / Update / slot 2 | What | Status | Godot |
|---|---|---|---|---|
| 1, 5, 8 | `8313f2d8/83133768/8313f5e0`, `8313f698/831337c8/8313f888`, `8313ef00/83133370/8313f158` | idle, turn, walk family | FAITHFUL (shared) | `Player._physics_process` ground branch |
| 2, 3, 4, 7, 9, 0x15 | `8313fa60/83133a58`, `8313fcd0/83133ab0`, `8313fe78/83133b08`, `8313ed00/83133318`, `8313f210/831333c8`, `8313fc28/83133a58` | stand / crouch transitions, crouch walk | FAITHFUL (shared) | `Player` crouch / posture |
| 6 | `83138ca0/831323a0/83139020` | back-dash (anim 0x2a = OPD 14) | FAITHFUL (shared) | `Player` dash |
| 0xa | `83139070/831391c8/83139320` | slide: see "Slide" below | FAITHFUL | `Player` slide, `CharacterDef.soma_remap` -> OPD 15 |
| 0xb..0xe | `8313dd78/83132970`, `8313e180/83132a28`, `8313dac8/831329c0`, `8313e380/83132a78` (slot 2 `8313dbc0`) | jump, double jump (anim 0x20 = OPD 10), damped rise, cut | FAITHFUL (shared) | `Player._air` |
| 0xf | `8313d7a8/83132410/83132468` | fall (the Update also tries the air Guard) | FAITHFUL (shared) | `Air.FALL` |
| 0x11..0x14 | `8313e608`, `8313e6c8`, `8313e828`, `8313eae0` (Updates `83132fe8`, `83133040`, `83133098`) | landings (decel 480 / 960: the same constants at other addresses) | FAITHFUL (shared) | `Player._land` |
| 0x16 | `831388a8/83138ac0` | dive kick (260 / 450, -0.2 / 0.2 / 0.5 thresholds: Soma's values) | FAITHFUL (shared) | `Air.KICK` |
| 0x17 / 0x18 / 0x19 | `83131828/83131940/83131a38`, `83131aa8/83131c08/83131c68`, `83131cd0/83131e10/83131e70` | **Jonathan's own**: whip lash stand / crouch / air, subweapon throw | attack docs | `JonathanAttack`, `BelmontSubweapons` |
| 0x1a, 0x1b, 0x1c | `831394c0/831395f0`, `83139658/83139778`, `831397e0/831398a0` | hurt flinch, types 3/4, knockback hop | FAITHFUL (shared, word-identical) | `PlayerDamage`, `Player.knockback` |
| 0x1e | `83139930/83139aa0` | petrify (word-identical to Soma's: no own look pick; anim 0x41 / 0x40 = OPD 68 / 67) | FAITHFUL (one look) | `PlayerAilments`, `Player.stone` |
| 0x1f | `83139e38/8313a0f0/8313a190` | death (anim 0x46 = OPD 25) | FAITHFUL (shared) | `Player.die`, `_dead_step` |
| 0x20..0x23 | `8313a1d8/8313a2d8`, `8313a4c0/8313a568`, `8313a628/8313a760`, `8313a878/8313a8a0` | host-driven states (0x20: anim 0x32 = OPD 20, then 0xfc = OPD 59) | as the shared core | shared `Player` |
| 0x24, 0x35 | `8313a940/8313ab00/8313ae38`, `8313b020/8313b100/8313b280` | host request states (the Update routes to the lash start as above) | as the shared core | shared |
| 0x25..0x28 | `83132ac8..`, `83133420..`, `831330f0..`, `83133820..` | Danger Knee, Sonic Strike, Forward Roll, Uppercut | attack docs (art/) | `BelmontArts`, `JonathanArts` |
| 0x29 / 0x2a | `831324f0/831325f8`, `83132748/83132848` | Guard ground / air | attack doc (guard.md) | `BelmontGuard` |
| 0x2b | `83131ef8/831320c8` | held whip | attack doc (whip-jonathan.md) | `BelmontHeldWhip` |
| no 0x1d | | (Soma has none either; Soma's soul states 0x25 / 0x26 are Jonathan's arts) | | |

- **Slide (CONFIRMED code + data):** Jonathan's slide Enter `0x83139070` is Soma's shared slide Enter `0x830acd18` inlined (vx 3 x 90 x (1 + 0.01 x Slick Boots), brake -6 x 90, 0.6 s, SE 4 or 5 by vt+0x248, which is `li r3, 0` for Jonathan -> always SE 4 `SE_PL_SLIDE1`; event 0xc) and sets **anim 0x18**. Soma's wrapper `0x830a2468` then sets 0x17; Jonathan's does not, and his Update `0x831391c8` never changes it. His table maps 0x17 to nothing and **0x18 to OPD 15**, so the whole slide plays OPD 15. Godot: `soma_remap` maps Soma's slide anim to OPD 15 when the table has no 0x17 (`character_def.gd`), `Player` pushes SE 4: faithful.

Class vtable `0x83122e18`, the slots that differ from Soma's `0x83092e50` (every other slot reaches the same code; stat getters vt+0x274..0x308 differ only in their data addresses):

| Slot | Jonathan | Soma | Meaning | Godot |
|---|---|---|---|---|
| vt+0x23c / 0x240 | `li r3, 3` | 1 | character id | `char_id = 3`, `weapon_char_id = 3` |
| vt+0x244 | `li r3, 2` | 0 | **no caller** (CONFIRMED 2026-11-15: no `lwz 0x244` -> `mtctr` in the whole exe .text except an enemy net-sync class, none in the DLLs; not the skill kind, which comes from the character record +0x314): dead getter | none needed |
| vt+0x260 (which) | `data/opd/player/tpm/p_tpm.opd` / `data/opd/weapon/wp/p_wp75.opd` | Soma's | body and weapon OPD paths | `sprite_dir` tpm, whip wp75 |
| vt+0x290 | `0x83131488` | `0x830a1398` | body rect -4,-43,4,-1 / low -4,-16,4,-1 (origin at the feet) | `body_box` (-4,-43,8,42), default `low_box` |
| vt+0x25c, 0x248, 0x258 | as Soma (writes 1.0; `li r3, 0`; `li r3, 1`) | | spawn offset; slide SE 5 switch; dive kick allowed | defaults |
| vt+0x268 (idx) | idx 0 -> **0x17e**, 1 -> **0xf6** | other ids | **warp painting pose** (CONFIRMED 2026-11-15, CHARACTERS.md "Host slots"): two OPD frames of the body sprite; host `0x8244a1c0` (skeleton form: 0x1e / 0x15) -> warpFrame sequence `0x823abb58` state 4 picks idx 1 at rand(0, 100) < 21, the swallowed copy shows that frame after the swirl passes pi/2, state 5 plays voice 0x51 (idx 1) / 0x50 (idx 0) | `CharacterDef.warp_frames` |
| vt+0x448 / 0x450 | `\data\sound\VX_JONATHAN` (`VXJ_` by language) / cue-name table `0x83122b68` (0x72 entries) | Soma's | voice bank, variant -> cue name (step 9) | `SePlayer.VOICE_PREFIX` |
| vt+0x17c, 0x3a8, 0x41c, 0x460 | stubs (`li r3, 0` / 1) | own | weapon-skill kind gate, weapon draw, air spell gate | attack side |
| vt+0x3e0, 0x414, 0x428, 0x45c, 0x46c, 0x480..0x49c | own | own | vt+0x3e0 = `GetAttackDirResult` (the stick pair / attack-direction read, same body Julius reads), stroke pick, held-whip query (bit 0x40 -> state 0x2b), art voice, lash / throw states | attack docs |

## Stats and growth (checklist step 2, 2026-11-01)
- Base record `player_default.def` at **0x1f8** (read from the extracted file, layout DATA_TABLES.md 4; CONFIRMED): char id 3, HP 300, MP 100, STR 5, INT 3, CON 7, MND 4, LCK 6, slot bits **0x4ffc** (hand slots 0 / 1 off), start gear Vampire Killer 174 (slot 0), Cloth Tunic 712 (3), Knife 1551 (8), Guard 2231 (12). Skill list (kind 2) = the twelve subweapon ids 1551..1562 (`player_default.json`). Godot: `jonathan.tres`, `ItemCatalog.START_EQUIPMENT["Jonathan"]`; checked by `jonathan_kit_test`.
- No EXP / level (GAME_REFERENCE.md "Loot and leveling"); the DLL writes no stat (getters = Soma's code). Growth = the subweapon use-counter levels (whip ATK from their sum, subweapon damage by level: attack docs) and equipment.
- Difficulty and N players: no DLL read; enemy-side scaling only (COMBAT.md `0x82240538`). CONFIRMED (code absence in the DLL).

## Movement (checklist steps 3 and 4, 2026-11-01)
- All movement states (1..0x16) reach Soma's values (routines table; the init sets walk 90 / gravity 580): every ground and air value is the Soma audit (PLAYER_PHYSICS.md: jump -290, cut 630, damp 12, double jump -203, landings 200 / 400, fall 480; CHARACTER_PHYSICS.md: back-dash 270 px/s 0.4 s, slide 270 / -540 0.6 s, dive kick 260 / 450, bounce -300; PLAYER_AUDIT.md rows). Godot runs Jonathan through the same `Player` code.
- Boxes: standing -4,-43,4,-1 and low posture -4,-16,4,-1 from the feet (vt+0x290) = `Rect2(-4, -43, 8, 42)` / `Rect2(-4, -16, 8, 15)`. Slide box: shared, not read.
- Anims: double jump 0x20 = OPD 10, back-dash 0x2a = OPD 14, slide 0x18 = OPD 15 throughout, landings 0x23 / 0x25 / 0x26 / 0x27 = OPD 31 / 12 / 13 / 26, dive kick 0x2d / 0x2e = OPD 30 / 29 (animmap.json "Jonathan").
- Jonathan's own movement rules are attacks: the air lash locks the facing (facing lock, PLAYER_PHYSICS.md), the Guard roots him (guard.md), the arts move him (art/ docs); the Forward Roll is his only forward dash and needs the art.
- Gaps inherited from the shared core (roadmap M2/23 "Shared"): slide hurt box, analog dive-kick scaling, half-rate integrator drift, `obj+0x254`, PLAYER_AUDIT.md INFERRED-UNVERIFIED rows.

## Body, death, interactions, draw, sound, HUD, co-op (checklist steps 5..11, 2026-11-01)
- **Defence (5)**: RB = Guard (states 0x29 / 0x2a, damage x 0.5, no flinch except hit types 0xb / 0xc; [attacks/art/guard.md](../attacks/art/guard.md)). The hurt check and states 0x1a..0x1c are word-identical to Soma's (routines table): PLAYER_PHYSICS.md "Hurt reaction dispatch", FACTS "Post-hit invincibility". Art invulnerability windows: art docs. Godot: `PlayerDamage.take_hit`, `Player.knockback`, `BelmontGuard`. **Not built (shared): player ailments** (poison, curse, petrify; FACTS lines 184 / 270 / 504). Petrify state 0x1e is Soma's code (no own look pick, unlike Alucard): anim 0x41 / 0x40 = OPD 68 / 67 `stone0001` / `stone0000`.
- **Death (6)**: state 0x1f reaches Soma's constants and ids (routines table): anim 0x46 = **OPD 25** (`dame`), hop -64 with 78.4 gravity (the 73-tick anim ends before the hop lands, so the original stops the hop in the air at 1.20 s; Godot gap PD-3, PLAYER_DEATH.md 5 / 6), death voice variants 0xb / 0xc = `VX_JON_OUT1/2` (cue table, CONFIRMED). Godot `Player.die` / `_dead_step` through `soma_remap`, `SePlayer.death_cue`; `jonathan_test`, `player_death_test`. Game over / revive / respawn are host-side, the same for everyone (PLAYER_DEATH.md 3, COOP.md).
- **Interactions (7)**: dllJonathan has no interaction code of its own (no class slot beyond the routines table differs); doors, chests, switches, fountain / Grimoire, pickups, shops and grabs are host systems driving the shared states 0x20..0x24 / 0x35 (same values as Soma's). Chest loot uses his character id 3 for the item permission (COOP.md "Chests"); his Grimoire page is Martial Arts (MENU_REFERENCE.md). Nothing per character to build.
- **Draw (8)**: 83 OPD anims in `P_TPM` (`godot/assets/players/tpm/object.json`); DLL ids reach them through the table `0x83122298` (`animmap.json` "Jonathan", 79 entries); both facings = the shared sprite mirror. **Sprite origin CONFIRMED**: his DLL rect ends at -1 and vt+0x25c writes 1.0 as Soma's, so the position is at the feet; his idle frame's lowest row sits at feet - 1 = the box bottom (`jonathan_test`). Godot draws the frames by their OPD pivots with `sprite_origin` 0: faithful. Unused by his states: `gattai_*` (OPD 80..82 = ids 0xec..0xee, the co-op combo poses, host-driven, INFERRED by name), `mutikou` OPD 70 (id 0xe3), `test` OPD 78. **Palette variants (read 2026-11-15, CHARACTERS.md "Colour variants")**: 8 colours = rows 0..7 of the `.col`, picked in the character select / lobby, row 0 during the stone anims 0x40..0x45; `Player.set_variant`. **Event 0xc** (the old "afterimage event") is the dust puff emitter: the shared slide / back-dash / landing dust is built in `Player` (2026-11-15, EFFECTS.md "Player DLL effect events"). Render: `godot/tests/tools/jonathan_render.gd` (all 83 anims, both facings, body boxes).
- **Sounds and voices (9)**: bank `\data\sound\VX_JONATHAN` (vt+0x448; `VXJ_` for Japanese), variant -> cue from the DLL's own table (vt+0x450 `0x83122b68`, CONFIRMED): attack 1..4 `VX_JON_ATK1..4` (5 / 6 empty: two-handed / default-class swings are silent for him), hurt 7..10 `VX_JON_DAM1..4`, death 0xb / 0xc `OUT1/2`, then RECOVER, PROVOC, CONDITION, FINISH, WAZA01..18, START / ANSWER_WAZA, partner names, chat and title lines (AUDIO.md "Jonathan sounds"). The lash attack voice is picked by `0x8313d118` from `obj+0x2d8` (variants 8..0xe: attack side, whip-jonathan.md). SE: jump, back-dash, slide (SE 4), dive kick, landing = the shared core's pushes. **Bug fixed 2026-11-01:** Godot played hurt voices from `VX_JON2_` (a colour set, by the wrong note "the bank has no `VX_JON_DAM*`"); now `VX_JON_DAM1..4` as the table says (the same wave file, so nothing audible changed). Art voices built 2026-11-10 (`vt+0x45c` = his own slot `0x83131740`); throw voices built 2026-12-24 (TV-1).
- **Camera and HUD (10)**: no camera call in the DLL beyond the shared core. HUD face `g_face02`, portrait frame 445 (`bust up`, HUD.md); HP / MP gauges shared. He drives no gauge of his own (Guard costs 0 MP; arts pay MP at the start; no status icon).
- **Co-op and edge cases (11)**: skeleton / grave / revive path host-side and shared (COOP.md). Co-op combo by character ids (table `0x821c9fb8`, COOP.md: Jonathan row Bloody X / Holy X / Thunder X / Thousand Blades / Aura). Interrupts and cancels are the shared core plus his own: Guard from the ground states and the air (not the dive kick), arts from idle / walk / crouch / landings / back-dash / the lash through the art buffer, the held whip from a lash with X still down (attack docs). **Read 2026-11-15:** vt+0x268's two ids (0x17e / 0xf6) are the warp painting pose frames (`CharacterDef.warp_frames`, CHARACTERS.md "Host slots"); vt+0x244 has no caller and vt+0x24c is the DLC file flag (same section).

## Sonnet fix list (attacks, 2026-11-15)
From the Opus RE pass 2026-11-15 (exe addresses and exact values are in each attack doc's fix list; build in this order, run only the touched tests, then one render).
1. [x] **Whip W1** (`BelmontWhip._on_swing_start`): air lash body anim 0xc1 only with down held, else 0xbd (dllJonathan `0x83131cd0`); per-character flag so Richter / Julius keep their own rules. [whip-jonathan.md](../attacks/weapon-type/whip-jonathan.md)
2. [x] **Held whip W2** (`BelmontHeldWhip._lay_rope`): air-down hold starts at angle pi/4: link i at i x 4 x (cos pi/4, sin pi/4) (exe `0x824655a0`).
3. [x] **Held whip W3** (`_end_hold`): a ground release plays the recovery anim (stand / air-started 0xbf, crouch 0xc0).
4. [x] **Held whip W4** (`_air_start`): keep the jump's vy; vy *= (1 - 12 dt) while vy < -32 (from a jump); set 0 when it reaches >= 0.
5. [x] **Shared S-N1 contact normal** (`BelmontShot.contact_normal()`, exe `0x82483d08`, [shared/subweapon-shot.md](../attacks/shared/subweapon-shot.md) 7): needed by 6, 13.
6. [x] **Holy Water HW-N1** wall rule from the normal (|n.x| > 0.9, n.y < 0.1, tile not a slope or with bit 2); **HW-P1** splash particles (5..7, p_com00 frame 5..10, scale 0.3, upward fan frand(10, 14) x pi/8, v 100, g 588, alpha 255 - 850 t, 0.3 s); **HW-T1** splash one frame after the contact. [holy-water.md](../attacks/subweapon/holy-water.md)
7. [x] **Cross CR-G1 / CR-K1** ghosts every 0.04 s (frame 1 / 3, 0.5 s, alpha 255 - 510 t) with 2..4 sparkles (p_uy00 anim 0, scale 0.4, v 18, life frand(0.2, 0.8)); **CR-C1** catch = centre segment vs body box; **CR-S1** spin reverses after a bounce. [cross.md](../attacks/subweapon/cross.md)
8. [x] **Ricochet RR-B1..B3** slope steepness normals (1:1 / 1:2 / 1:4 by (t >> 6) & 3), ignore non-slope tiles with bits 8 / 4 / 0x20 / 0x10, one bounce per 16 px cell. [ricochet-rock.md](../attacks/subweapon/ricochet-rock.md)
9. [x] **Boomerang BO-T1** EdgeRibbon trail (0x4488cc88 -> 0x2266aa00, hold 0.1, fade 0.3, edges +-10 / 15 px); **BO-I1** first velocity (200 dir, 98.97; corrected 2026-12-28); **BO-S1** start rotation pi/4, spin reverses after a bounce. [boomerang.md](../attacks/subweapon/boomerang.md)
10. [x] **Paper Airplane PA-R1** anim 2 when `randi_range(-10, 9) >= 1`. [paper-airplane.md](../attacks/subweapon/paper-airplane.md)
11. [x] **Wrecking Ball WB-M1 / P1 / D1 / L1 / R2**: ellipse + 25 px offset path, pivot follows x and y, depth swing in front / behind with scale 1 + b/16 + 0.4 tri, links from the ball, motion-blur EdgeRibbon (0.05 / 0.2). [wrecking-ball.md](../attacks/subweapon/wrecking-ball.md)
12. [x] **Bible BI-A1 / BI-L1 / M-B1 / BI-P1 built 2026-11-16** (pages: `BiblePages`). [bible.md](../attacks/subweapon/bible.md)
13. [x] **Grenade GR-B1** slope bounce sign rule, **GR-B2** flat bounce from the normal, **GR-E2** explosion jitter (frand(-3, 3), -frand(0, 6)). [grenade.md](../attacks/subweapon/grenade.md)
14. [x] **Axe A-S1 built 2026-11-16, A-T1 built; A-G1 checked 2026-11-16; A-K1 built 2026-11-17 (`EnemyAxe.hit_knock` / `hit_from` from `HitCheck.mark_attack`, velocity = knock x unit(axe - attacker box centre), contact direction INFERRED; `subweapon_free_test`)** vertical push-out after the bounce (floor / ceiling probe, < 16 px), plus A-T1 / A-K1 / A-G1 (2026-11-10). [axe.md](../attacks/subweapon/axe.md)
15. [~] **Kunai KU-S1** spawn test ignoring one-way tiles (built); **Shuriken S-R1** built; **S-V1** (in-flight visibility) waits for V, current behaviour kept. [kunai.md](../attacks/subweapon/kunai.md), [shuriken.md](../attacks/subweapon/shuriken.md)
16. [x] **Shared fix 2 remainder** (built 2026-11-16, `subweapon_bones_test`): every subweapon box walks `stage.bones` (breakable shots, rule 9): Knife / Kunai / Shuriken / Paper Airplane end (`_on_enemy`), the others fly on; **G-S1**, **G-C1** (shared doc).
17. [x] (built 2026-11-17: `subweapon_render.gd`, `subweapon_free_test`; fixes: held Wrecking Ball and child shots of a removed thrower end, Bible edge-on page skipped) **C6 render + free test**: `godot/tests/tools/subweapon_render.gd` (every subweapon, both facings, levels 1 / 5 / 9, spawn -> end -> 5 s, slopes for Ricochet / Grenade) and a test that shots, trails, ribbons, ghosts, pages and particles free themselves when the thrower is removed.
18. [x] (built 2026-11-17, `bible_pages_test`) **BI-P2** (2026-11-17, Opus leftovers pass) Bible pages: spin pi rad/s from the Bible heading, quad corners (+-3.5, +-4.5) (x 2 at level 9) tumbling by the 3D rotation (a, a / 2, a) instead of the texture-size sprite. [bible.md](../attacks/subweapon/bible.md) fix 6b
19. [x] **Retro subweapons + Javelin (built 2026-11-17, `retro_subweapons_test`: shared `BelmontShot.end_shot()`; RD-E1 done; Opus RE shared Belmont files, Jonathan / Julius / Richter / Simon)**: RA-T1 R. Axe ends on a solid tile / guard region (today it ignores tiles); RB-T1 R. Boomerang ends on tile / guard; RF-G1 R. Fire Bomb: a guard region puts it out without a pillar; RJ-G1 / RJ-S1 Javelin ends on a guard region, box on while stuck 0.5 s and off at the fade; RD-E1 R. Dagger end anim (low). Values and file targets: [r-axe.md](../attacks/subweapon/r-axe.md), [r-boomerang.md](../attacks/subweapon/r-boomerang.md), [r-fire-bomb.md](../attacks/subweapon/r-fire-bomb.md), [javelin.md](../attacks/subweapon/javelin.md), [r-dagger.md](../attacks/subweapon/r-dagger.md).

## Sonnet fix list (attacks, 2026-11-23 INFERRED sweep)
Opus sweep of every INFERRED tag in the Belmont-family attack docs (subweapons, whips, weapon skill, shared shot doc), docs only. Nearly all tags were stale text of values read in later passes (fixed in place); the items below are the real gaps found. Values and addresses: the linked docs (CONFIRMED). Each item: build, own test, render looked at where it draws, then note it here.
1. [x] (built 2026-11-23, subweapon_candle_contact_test) **BS-I-1 Candles tell the shot** ([shared/subweapon-shot.md](../attacks/shared/subweapon-shot.md) 3 "Candle contact"; FACTS "Every player-owned shot registers its hit region"): the candle's hit query `0x823c5098` sends the shot message 2 with the candle region (flags 8), so the shot's flag-8 slot runs as on an enemy. `godot/characters/common/character_spells.gd` `break_candles`: right after a candle breaks from shot `s` (the existing `hit_candle` / `take_hit` call), `if s is BelmontShot: s._on_enemy(c)` (the same hook `hit_bones` uses; covers the Jonathan subweapons, the retro shots + Javelin, Fuma's shots and Simon's fireball, which all extend `BelmontShot`). No use-counter points (do not call `_on_shot_hit`). Other characters' shots are not touched by this item (question for main). New test `godot/tests/characters/subweapon_candle_contact_test.gd`: a candle in the path, then a second candle 40 px further: **Knife, Kunai, R. Dagger** end at the first candle (second candle unbroken); **Paper Airplane** drops (state 3, vel 0, hit off); **Shuriken** takes its enemy reaction; **Cross, Wrecking Ball, Grenade blast, Holy Water flame, R. Axe, R. Boomerang, Javelin** break both candles and fly on; the subweapon use counter is unchanged after the breaks. (Fuma / Simon expectations: fuma.md / simon.md BS-I lists.)
2. [x] (built 2026-11-23, axe_struck_test) **BS-I-2 Axe knock direction = the attacking region's vector** ([subweapon/axe.md](../attacks/subweapon/axe.md) A-K1 / "Reaction"; `0x8249a140`, region record `+0x20` from `0x823c4c40`, shots pass velocity `+0x44` in `0x82484180`; FACTS "Hit region knock vector", Axe Knight axe row): `godot/enemies/axe_knight/enemy_axe.gd` (shared by the Axe Knight axe, Jonathan's Axe and Soma's Axe Knight soul): add `var hit_vec := Vector2.ZERO` (filled by `HitCheck.mark_attack`, which already passes `knock_vec` from every walk); in `take_player_hit`: `var v := hit_vec.normalized() * hit_knock`; `vel = v` when `v.length_squared() > 1e-10`, else `vel = -vel`; then clear `hit_knock` and `hit_vec`. Drop the `position - hit_from` direction and its INFERRED comment. Test `godot/tests/characters/axe_struck_test.gd` (add cases): enemy axe moving (-70, -200) hit with knock 50, vec (600, 0), attacker centre (0, -20) above it -> vel (50, 0) (the old code gave (0, 50)); knock 150 with vec (0, 0) -> vel (70, 200); knock 0 with vec (1, 0) -> vel (70, 200); `on_guarded` still reverses.
3. [x] (built 2026-11-23, jonathan_subweapons_all_test; subweapon_render 1554 looked at, both facings) **BS-I-3 Cross sparkle anim speed 0.3** ([subweapon/cross.md](../attacks/subweapon/cross.md) "Sparkle"; part vt+0xec `0x8225d170` = anim speed, FACTS "Sprite part slot vt+0xec"): `godot/characters/belmont/attacks/belmont_cross_ghost.gd` sparkle `step()`: run p_uy00 anim 0 (frames 8..11, 2 ticks each) on the exe clock: `clock += 0.3 * dt`, wrap `clock -= L` when `clock >= L` with L = (8 - 1) / 59.94 s (FACTS "Art parts": loop length = total ticks - 1), frame = 8 + min(int(clock * 59.94 / 2), 3). Test (`jonathan_subweapons_all_test`, sparkle case): frame 8 at 0.10 s, frame 9 at 0.12 s, back to frame 8 at 0.40 s (wrap at 0.3893 s). Render `subweapon_render.gd` 1554 (Cross) looked at.
Waiting on V (unchanged, not swept): Shuriken S-V1 (sprite hidden in flight?); held-whip rope presses (whip-jonathan.md "Not measured", roadmap M2/07 J2: press while moving, facing left, air, two directions, Down on a moving rope; the Richter links 14..15 impulse extension in whip-richter.md needs the same log).

## Fix list 2026-12-24 (roadmap M2/07, built)
1. [x] **TV-1 Throw voices** (built 2026-12-24, `BelmontSubweapons.throw_voice`, `jonathan_throw_voice_test`)**.** Evidence (CONFIRMED, listing of `0x83131740` in the patched dllJonathan): `vt+0x45c(2, row)` = **row 6 Boomerang 0x1f `VX_JON_WAZA12`; 7 Shuriken and 8 Kunai 0x20 `WAZA13`; 9 Paper Airplane 0x22 `WAZA15`; 10 Wrecking Ball 0x21 `WAZA14`; every other row 0 = silent** (Knife, Axe, Holy Water, Cross, Ricochet Rock, Bible, Grenade, and the DLC rows). Both callers, the stand / crouch throw Enter and the air Enter, write it right after the push with `0x8313cf90`: always, no 30 % roll, not while he is a skeleton. A silent row also means no ATK1..4 voice: the attack roll runs only for request kinds 0 and 1. Richter, Julius and Simon never call `vt+0x45c` (0 uses in their decompiles), so they throw silently.
   Godot today: `BelmontSubweapons` plays no voice for anyone. Fix: a table on Jonathan's side only (`JonathanKit` / a `throw_voice` dictionary read by `BelmontSubweapons`), played with `SePlayer.voice(variant, position, player)` when the throw is accepted, ground and air; `SePlayer.VOICE_SUFFIX` already maps 0x1f..0x22 and the cues are in the bank.
   Test (`jonathan_sounds_test`): each of the 12 rows gives the cue above or nothing; a refused throw (no MP, Wrecking Ball in the air) plays nothing; Julius with a Boomerang stays silent.

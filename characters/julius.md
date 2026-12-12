# Julius Belmont (dllJulius, DLC pack 11)

> Layout (V 2026-11-01, M2/22): character doc; every attack has its own doc under attacks/. Attack facts were copied to the attack docs; bullets that belong to exactly one attack were moved there and left a pointer, tables and shared sections stay here.

## Playable character checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the character's DLL class and its states, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. **Section "Routines table"** (2026-11-02: word + constant-set compare of every state slot vs patched dllJonathan, class vtable `0x832d2e40` slot by slot; new exe work: the state list incl. 0x24 / 0x35 by hand, no state 0x1d, no Guard, vt+0x244 / 0x248 / 0x24c / 0x25c / 0x268 / 0x290 / 0x3e0 / 0x448 / 0x450 / 0x47c, the voice writer `0x832ef7a0`).
- [x] 2. Stats and growth: base stats, level / EXP curve, HP / MP, equipment slots and rules, starting gear, difficulty and N-player scaling. **Section "Stats and growth"** (`player_julius.def` + `julius.tres`, audit).
- [x] 3. Ground movement: walk, run, backdash, crouch, slide, stairs / slopes, ledge behaviour, speeds and accelerations, collision box per stance. **Section "Movement"** (shared core = Jonathan's; slide SE 4, anim 0x18 = OPD 21 (0x1b = OPD 29 on a steep down slope, built 2026-11-22 AT-P1-5); body rect re-read from the PE (no state exception); inherited shared gaps named there).
- [x] 4. Air movement: jump (variable height), double jump / glide, fall, kick / dive, landing, air control, one-way floors. **Section "Movement"** (dive kick allowed, vt+0x258 = 1, **its Enter writes voice 4 (vt+0x47c): added**; no air Guard; no glide; the swing / flight 0x28 / 0x29 are attack docs).
- [x] 5. Defence: guard / shield, invulnerability windows, hurt reaction, knockback, ailments (poison, curse, petrify, freeze, stun), recovery. CLOSED 2026-11-22 (AIL-1..6 built: room-to-stand test 0x82455910, landing roll <=, death / revive reset, Glasya bubble + ghost head flags, Co-op partner frees the stone; `player_ailments_ail_test`; the online ailment sync is M5). Notes: **section "Body ..."** (no Guard, no shield; hurt states shared; art invulnerability windows in the art docs; player ailments built 2026-11-02 ([PLAYER_AILMENTS.md](../PLAYER_AILMENTS.md); status look built 2026-11-15; the apply text pop-up, stone dust (event 6) and stone anim freeze read and built 2026-11-22 (AT-P1-4, `StoneDust`, `GuardText` types, `player_ailments_test`); step 5 closed by AIL-1..6; freeze / stun do not exist in the exe); no state 0x1d in his DLL).
- [x] 6. Death and revive: death state, game over, co-op revive, respawn point. **Section "Body ..."** (audit; death anim 0x46 = OPD 28 `yarare futtobi`, death voices OUT1 / OUT2).
- [x] 7. Interactions: doors, chests, switches, fountain / Grimoire, items and pickups, shops, ladders, held objects, grabs by enemies. **Section "Body ..."** (no own interaction code besides the magnet grab, which is the swing attack doc; host systems).
- [x] 8. Draw: every body anim and its id, pivots, palette variants, both facings, afterimages and status looks. **section "Body ..."** (49 OPD anims, map, render; origin = feet checked against the sprite; colour variants (`c_juli.col`, 34 CSR) read 2026-11-15 (CHARACTERS.md "Colour variants"); event 0xc = dust, built 2026-11-15 in `Player`; no body trail (ability mask without bit 2)).
- [x] 9. Sounds and voices: every SE / voice id with its trigger. **Section "Body ..."** (DLL cue table and voice writers read; **Soma-voice bug fixed**: bank `VX_JULIUS` converted from DLC pack 11 (dlcpk/06), cues `VX_JUL_*`; Omnia Vanitas voice 0x48 = `VX_JUL_ETC3` and the dive-kick voice 4 added).
- [x] 10. Camera and HUD hooks: camera targets and limits, gauges, status icons the character drives. **Section "Body ..."** (audit).
- [x] 11. Co-op and edge cases: N players, simultaneous hits, state interrupts, cancel rules. **Section "Body ..."** (audit; vt+0x268 = warp painting pose, vt+0x24c = DLC file flag, vt+0x244 has no caller: CONFIRMED 2026-11-15, CHARACTERS.md "Host slots").
- [x] 12. Docs, render and test: values tagged and in FACTS.md; a render of every anim; a test for each rule. **Done 2026-11-02:** `godot/tests/tools/julius_render.gd` (all 49 OPD anims, both facings, body boxes), `julius_char_test` (36 checks: record, boxes, sprite origin, dive kick + its voice, double jump / slide + SE 4 / back-dash / look up PROVOC / death / petrify / held anims, voices incl. ETC3), FACTS lines.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (CLOSED 2026-12-12; `GetLandAttackAnime` override traced from Xenon `0x832e1650`, one fix PS3-julius-1)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - `obj+0x2c8` read as pi (INFERRED: every use is a fraction of it as an angle): shipped as pi.
    - Walk / jump / dive / landings: no Julius value; INFERRED that the core inlines no other constant: shipped from the shared core.
    - Ground-only rule (INFERRED from the shared core, as Jonathan): shipped ground only.
    - Held whip: swing sprite pivot and sign not traced (INFERRED, M2/15): shipped as a Godot gap.
    - Magnet / rope math into the landing Enters not traced (INFERRED): shipped as a gap.
    - Shared core gaps (M2/23): not Julius's own.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    - agrees (class overrides, except the one item below): PS3 `DllJulius` (`_ZTV9DllJulius`, 25 own slots incl. dtors) against the Xenon class vtable table. Slot rule: PS3 slot = Xenon vt/4 + 2 up to vt+0x464; from vt+0x46c the anchors sit at +1 (vt+0x470 anim table = 285, vt+0x47c = 288 `GetKickVoiceID`; Xenon vt+0x468 has no PS3 twin). Names only, INFERRED until the Xenon routine agrees. Anchors: GetID / GetCharacter (145 / 146) = vt+0x23c / 0x240 char id 4; GetName (147) = vt+0x244 (no caller); IsFemale / IsDLC (148 / 149) = vt+0x248 / 0x24c (slide SE 4; DLC flag); GetDllInfo / GetOpdFileName (153 / 154) = vt+0x25c / 0x260; GetOpdAnimeTable (155 / 285) = vt+0x264 / 0x470; GetOpdPatternNo (156) = vt+0x268 warp pose 0x66 / 0xad; GetDefaultCollision (166) = vt+0x290 body rect -4,-40,4,-1; GetAttackDirResult (250) = vt+0x3e0 (stick pair, nine-direction lash, whip-julius.md); GetEquipWeaponAnimeID (263) = vt+0x414 stroke pick (rows == 0x11); IsSpecialAction (268) = vt+0x428 held-ability query (bit 0x40 -> state 0x27); GetSoundLoadPath / Label / VoiceStrLabel (276..278) = vt+0x448 / 0x44c / 0x450 `VX_JULIUS` + cue table; GetKickVoiceID (288) = vt+0x47c = 4 (dive-kick voice, `CharacterDef.dive_kick_voice`). He has no GetSkillVoiceID override (vt+0x45c `li 0`, "arts write their own voice") and no IsEnableKick override (dive kick allowed, shared `PlayerActionBase_Kick`), matching the doc.
    - agrees (action vtables): `JuliusAction_AttackStand` / `AttackSit` / `AttackAir` = 0x17..0x19 (nine-direction lash); `Chain` = 0x27 held whip; `Upper` = Uppercut; `SikisokuZeku` = Omnia Vanitas (omnia-vanitas.md); `Wire` / `WireFly` = swing 0x28 / launch flight 0x29 (magnet-swing.md); `Sliding` = slide (Julius has his own Sliding class; Xenon state 0xa, anim 0x18). Everything else is the shared `PlayerActionBase_*` set (no Guard class, no vacuum 0x1d class: the doc's "no Guard, no state 0x1d"). He has no Learning / Pose / Kick class of his own.
    - RESOLVED 2026-12-12 (Xenon `0x832e1650` read with `ppcd.py`; base Richter/Soma copies read too; caller = shared landing helper `0x830abc10`, see soma.md Q1 / FACTS "bit 0x4000"): `DllJulius::GetLandAttackAnime(OPDANIME)` is a 3-entry map: **air forward 0xbd -> stand 0xbb, air up 0xc3 -> stand up 0xc1, air up-forward 0xc4 -> stand up-forward 0xc2, every other anim (incl. the down lashes 0x4b / 0x4c) -> 0**. 0 means the helper does **not** convert to a stand swing (normal landing). Godot `JuliusAttack._land_as_stand_swing` maps `{5: 0xc1, 6: 0xc2}.get(stroke, 0xbb)` over the air strokes 2 (0xbd) / 5 (0xc3) / 6 (0xc4) / 7 (0x4b) / 8 (0x4c): strokes 2 / 5 / 6 match, but **strokes 7 (air down-forward 0x4b) and 8 (air down 0x4c) wrongly become the stand forward lash 0xbb — the Xenon returns 0, so a landing down lash should not turn into a stand swing**. Mismatch -> fix **PS3-julius-1**. (The old "weapon-row gate" label was inherited from the Soma/Richter base copy and was wrong; the vtable row above is corrected. The source for the Godot map is now cited.)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    - names for the class and the nine Julius actions (the arts and the swing are already tied to attack docs). The useful extra is the `GetLandAttackAnime` override (b): a PS3 body read of `DllJulius` +0x9d0 gives the landing anim map directly and settles the Godot landing table. Nothing else numeric: the demo index has no data tables.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    - Settled 2026-12-12: vt+0x474 `GetLandAttackAnime` is now **CONFIRMED** from the Xenon routine (vtable row above); it exposed one Godot mismatch (the down-lash landing) -> fix PS3-julius-1. The INFERRED items in a (pi for `obj+0x2c8`, the "no other inlined constant" core reads, the ground-only rule, the held-whip pivot/sign, the magnet/rope landing math) are shared-core or whip-object gaps that no `DllJulius` vtable method carries; they stay open to whip-julius.md / M2/15 / M2/23.

## Attacks
- [Whip (weapon type 17): Julius's stroke pick, RB lash and held whip](../attacks/weapon-type/whip-julius.md) (weapon-type)
- [Magnet swing ("Swing Whip"): grab, swing 0x28, launch flight 0x29](../attacks/art/magnet-swing.md) (art)
- [Uppercut (martial art 0)](../attacks/art/uppercut.md) (art)
- [Omnia Vanitas (martial art 7)](../attacks/art/omnia-vanitas.md) (art)
- Subweapon throw: section 2 of this doc (objects: the subweapon docs listed in [Jonathan](jonathan.md) Attacks).

Everything needed to build Julius: what he shares with Jonathan's Belmont kit, his nine-direction lash, the held whip, the magnet swing ("Swing Whip"),
the two martial arts and the per-character numbers. Source: `dllJulius.dll` (package 11, `_scratch/rebuild/dlcpk/06/data/player`, DLC DLLs are
unpatched; base 0x832d0000), decompiled 2026-10-28 with the current Xenon VMX128 rules by `tools/ghidra/decomp_player_dll.bat Julius
_scratch\rebuild\dlcpk\06\data\player\dllJulius.dll 832d4000 c58 832f1520 832f1570` to `re/dllJulius_decompiled.c`; constants and small vtable slots
read from the PE image (`tools/xex_extract.mjs` -> `_scratch/dlc/simon/dllJulius.pe`, `tools/ghidra/ppcd.py`); host side from `re/xe_decompiled.c`
(ranges only). Data: `assets/json/dlc_characters.json` (base record), `martialartsset`, `godot/assets/players/juli` (OPD, origin-relative frames),
`fx/weapon/wp/wpa9` (whip). Facing: `obj+0x250 == 0` = facing right; "forward" = the facing direction; px/s and px/s^2. Tags per METHOD.md. Anim ids are
DLL ids, `OPD n` = anim n of `P_JULI.OPD` through the anim map (`animmap.json` key `Julius`, table `0x832d22b8`). Shared Belmont parts: jonathan.md
(J2 .. J8), richter.md. `obj+0x2c8` is read as **pi** (INFERRED: every use is a fraction of it as an angle, and the slide uses 0.125 x it as a slope limit).

## 1. Object, flags, state table (CONFIRMED)
- Object 0x34c bytes (factory `0x832e0000`), class vtable `0x832d2e40`, ctor tail: state objects at `obj+0x5c + 4N`, **ability bits `obj+0x210 |= 0x241`**
  (0x1 command history, 0x40 held-whip effect 10, **0x200 magnet grab + RB weapon button**), command tables `obj+0x14c` = `0x832d2b40` (lists),
  `+0x150` = `0x832d2b48` (states {0x25, 0x26}), `+0x15c` = `0x832d2b50` (art ids {7, 0}), count 2, kind 10.
- Character id 4 (vt+0x240 = `li r3, 4`): weapon OPD byte `rec+0x4c + 4 x 4` = `rec+0x5c`; Vampire Killer row 123 -> **0xa9 = `wp/p_wpa9.opd`** (9 anims
  `muchi ...`, baked to `godot/assets/fx/weapon/wp/wpa9`). CONFIRMED (code + data).
- **Body rect** vt+0x290 (`0x832e13f8`, x1, y1, x2, y2 from the host position = the feet, as Jonathan): standing **-4, -40, 4, -1**, crouch (posture 1, low flag 0)
  **-4, -16, 4, -1** -> `Rect2(-4, -40, 8, 39)` / `Rect2(-4, -16, 8, 15)`. The OPD frames are origin-relative (pivot 0): no sprite origin shift.
- Shared movement core = Jonathan's (states 1..0x24 and 0x35 not overridden except the slide 0xa and the lash 0x17..0x19; same object layout, jonathan.md 8).
  Walk, jump, double jump, back-dash, dive kick and landings: CHARACTER_PHYSICS.md, no Julius value. INFERRED that the core functions inline no other constant
  (not diffed line by line).
- Slide 0xa (`0x832e2538` / `0x832e25e8`): anim 0x18 (OPD 21 `sly`), or **0x1b (OPD 29 `sly naname`) on a floor slope steeper than pi/8 going down the
  facing way** (`obj+0x50` against 0.125 x pi). Not built in Godot (cosmetic; the port has no slope angle on the player yet).

| State | What | Enter / Update / End | Accepts attacks (slot 3) |
|---|---|---|---|
| 0xa | slide (slope anim) | `0x832e2538` / `0x832e25e8` / `0x832e2750` | |
| 0x17 / 0x18 / 0x19 | lash stand / crouch / air; subweapon throw | `0x832e17d8` / `0x832e18d8` / `0x832e19a0`; `0x832e1a08` / `0x832e1b58` / `0x832e1c20`; `0x832e1c88` / `0x832e1d98` / `0x832e1e60` | yes |
| 0x25 | **Omnia Vanitas** (art 7) | `0x832e2758` / `0x832e2888` (vt `0x832d3330`) | yes |
| 0x26 | **Uppercut** (art 0) | `0x832e2a10` / `0x832e2b10` (vt `0x832d3344`) | no |
| 0x27 | **held whip** | `0x832e1ee8` / `0x832e21f0` (vt `0x832d3308`) | no |
| 0x28 | **magnet swing** | `0x832e2c20` / `0x832e2e28` (vt `0x832d3358`) | no |
| 0x29 | **launch flight** from the swing | `0x832e33c0` / `0x832e33f0` / `0x832eb7b0` (vt `0x832d336c`) | yes |

jonathan.md 8 read 0x25 (anim 0x28), 0x26 (0x21), 0x28 (0x102), 0x29 (0x20 / 0x22) by anim only; this table replaces it.

## 2. Whip lash, held whip, subweapons
### Stroke pick vt+0x414 (`0x832e1470`, item type 0x11; CONFIRMED code)
(Moved verbatim to [attacks/weapon-type/whip-julius.md](../attacks/weapon-type/whip-julius.md).)
### RB is a lash button (CONFIRMED, host `0x82450860`)
(Moved verbatim to [attacks/weapon-type/whip-julius.md](../attacks/weapon-type/whip-julius.md).)
### Held whip 0x27 (CONFIRMED code)
(Moved verbatim to [attacks/weapon-type/whip-julius.md](../attacks/weapon-type/whip-julius.md).)
### Subweapon throw (CONFIRMED code)
- Stand 0x17 / air 0x19 with request kinds 2..5: anim **0xef / 0xf0 (both OPD 22 `throw`)**, push `0x832eeb90(this, row, 2, 0, 0)`: no held type (as Richter).
  Crouch 0x18 with a subweapon request rewrites itself to 0x17 (stands up). Six subweapons 1551..1556 (Knife, Axe, Holy Water, Cross, Ricochet Rock, Bible),
  objects / damage / levels J4; equip masks `o20` allow rows 0..5 for char id 4 (bit 3 of 0x1c / 0x21c).

## 3. Magnet swing ("Swing Whip")
(Moved verbatim to [attacks/art/magnet-swing.md](../attacks/art/magnet-swing.md).)
### Sonnet fix list (attacks, 2026-11-16)
Julius's attack docs: [whip-julius.md](../attacks/weapon-type/whip-julius.md) (10/12 + 1 partial), [magnet-swing.md](../attacks/art/magnet-swing.md) (9/12 + 2 partial), [omnia-vanitas.md](../attacks/art/omnia-vanitas.md) and [uppercut.md](../attacks/art/uppercut.md) (12/12); subweapon objects = Jonathan's docs.
**Built 2026-11-16 (Sonnet batch 3; `julius_attack_fix_test`, 20 checks; items 1-4 and 6 done, the attack render of item 5 not run).**
1. [x] **JS-R1** `JuliusSwing` rope: 10 links magnet -> hand, straight while |angle| < 3/4 pi, bowed past it (magnet-swing.md formula), link depth player + 1 + 0.001 i.
2. [x] **JS-P1** `JuliusSwing`: no landing on one-way floors during the swing and the first 0.1 s of the flight (the shared drop-through bit 2 of `obj+0x4c`).
3. [x] **JS-H1** `JuliusHeldWhip`: a down / down-forward air hold (strokes 7 / 8) that lands goes to idle 1 **without** the 0xbf recovery (Update `0x832e21f0`: ChangeState(1, 0)).
4. [x] **JS-H2** `JuliusHeldWhip` (and `BelmontHeldWhip._rising` for Jonathan / Richter): damp the rise (vy x (1 - 12 dt) while vy < -32) only when the state before the hold was the jump rise 0xb / 0xc (`+0x240`), not after the damped rise 0xd, a fall or the swing flight 0x29.
5. [x] **JU-R1** (built 2026-11-19: `belmont_whips_render.gd` modes lash / strokes / held / swing + `belmont_whips_test`, renders looked at; the tick of the magnet-swing doc's step 12 is for the Opus session that owns `docs/attacks/art/`) a Julius attack render: each lash stroke with wpa9 (both facings), the held rope per start angle, the swing rope straight / bowed; tests for JS-H1 / H2, JS-P1.
6. [x] Drop the INFERRED tags in `JuliusHeldWhip._lay_rope` (start-angle rotation is CONFIRMED: effect 10 Start) and `JuliusSwing.ROPE_LINKS` (10 CONFIRMED).
## 4. Martial arts
### Rows (martialartsset, CONFIRMED data; owner mask `o2a` bit 3 = char id 4)
| Idx | Art | MP `o22` | ATK % `o1c` | Re-hit `o26` | Input (CONFIRMED code) | State |
|---|---|---|---|---|---|---|
| 0 | Uppercut | 5 | 200 | 30 f | command down, up, Y (list `0x832d2b30`) | 0x26 |
| 7 | Omnia Vanitas | 5 | 0 | 10 f | command **forward, back, down, forward, Y** (list `0x832d2b18` = {Y, fwd, down, back, fwd} newest first) | 0x25 |
Guide [web] (Bkstunt_31): Omnia Vanitas "RIGHT + LEFT + DOWN + LEFT + TRIANGLE", Uppercut "DOWN + UP + TRIANGLE". The DLL list ends with **forward**, not back:
with the shared matcher a final back press would abort the command (opposite direction), so the guide's last LEFT is taken as a typo; the DLL wins.
Both are found in chests (guide: Omnia Vanitas chapter 5 Hard). Takes: the shared buffered take of the ground states (Julius overrides no jump / fall state):
**ground only** (INFERRED from the shared core, as Jonathan).
### Motion (CONFIRMED values; facing left mirrors x)
| Art | Motion | Invulnerable (vt+0x218) | Ends | Sound |
|---|---|---|---|---|
| Omnia Vanitas 0x25 | anim 0x28 OPD 10 (`jump nidan / dush`, 9 t, loops); posture 0, **vx 400 forward, ax -500, vy 0, no gravity**; at **0.2 s he turns round** (facing flips, the motion goes on); at **0.7 s** ax x 1.2 (-600) and the invulnerability ends; vx and ax stop at 0; an X / Y / B request -> the lash / throw state 0x17 | 0 .. 0.7 s | **0.8 s -> idle 1** (~160 px travelled, facing back the way he came: "behind the enemy") | voice variant 0x48 (`obj+0x320`) = `VX_JUL_ETC3` (his cue table vt+0x450, 2026-11-02) |
| Uppercut 0x26 | anim 0x21 OPD 11 (`jump high`, box 1 = fist `-5,-67 17x43` / `-6,-68 18x47`); posture 0, vx 0, **vy -300, gravity 580**; apex (vy >= 0) or ceiling -> fall 0xf | 0 .. 0.25025 s (`0x8330115c`) | fall | SE id 2 `SE_PL_JUMP_KICK` |
Each pushes event 1 at the Enter and its stop at the end (J5). Uppercut damage J5: `int(200 % x max hand ATK)`; with the level-1 kit (Vampire Killer 3, STR 7):
ATK = 3 + (3/64 + 0.25) x 7 = 5.08 -> **10**.

## 5. Base record and Godot
- `player_julius.def` (DLC_CHARACTERS.md): HP 300, MP 100, STR 7, INT 7, CON 4, MND 4, LCK 5, slot mask 0x4ffc, start gear Vampire Killer (174), Cloth Tunic
  (712), Knife (1551), RB slot **8323 = personal skill 2**; skill kind 2, ids 1551..1556; `+0x10` = 1 (as Jonathan: origin at the feet). CONFIRMED (decoded file).
- **Built 2026-10-28** (`godot/characters/julius/`, roadmap M2/15): `JuliusKit` = `JuliusAttack` (BelmontWhip with the stroke table, RB lash, magnet test over the
  `magnet_hooks` group), `BelmontSubweapons`, `JuliusSwing` (0x28 pendulum + 0x29 flight, owns the frame; rope = 10 wpa9 link sprites), `JuliusHeldWhip`
  (BelmontHeldWhip with the per-direction table), `BelmontArts` with `JuliusArts.table()` (dash kind with "turn_at" / "end_time" / "attack_cut"). Test
  `julius_test.gd`. Not seen in play.
- Godot gaps (INFERRED, roadmap M2/15): the swing sprite rotates about the hand point with the head toward the magnet (pivot and sign not traced); the magnet
  search takes the nearest point over the whole stage (the original: the room of the box centre); the flight's double jump shows anim 0x22 after its first
  frame (as the DLL writes 0x22 every frame); the slope slide anim; effect 13's look; the `obj+0x4c` bit 2 for 0.1 s after the launch.

## Routines table (checklist step 1, 2026-11-02)
Method: unpatched DLC `dllJulius.dll` (`_scratch/mx/Julius.pe` from `_scratch/dlc/simon/dllJulius.pe`, base 0x832d0000) against patched dllJonathan (`_scratch/mx/Jonathan.pe`) with the Richter / Simon session scripts (word compare after following 4-word stubs; per state slot the set of float / double constants and `li` immediates reached through `bl` calls, depth 12). State list from the init `0x832e00f8` (the parser read every state except 0x24 / 0x35, taken by hand from `0x832d3af4` / `0x832d3b08`), class vtable **`0x832d2e40`**, object 0x34c, factory `0x832e0000`. Julius's Updates are **inline** (the word compare gives LEN differences on every Update; the constant-set compare is the useful one). Result: every shared state reaches **exactly Jonathan's float constants** (no Julius-specific movement value); the only differences are the ones listed below.

| State | Enter / Update / End | What | Status | Godot |
|---|---|---|---|---|
| 1 | `832e8670/832e87b8/832e8978` | idle (Enter pushes event 1 through `0x832eeae8`) | FAITHFUL (shared) | `Player` ground branch |
| 2, 3, 4, 5, 7, 8, 9, 0x15 | `832e8df8/832e8e80`, `832e9070/832e90f8`, `832e9218/832e92b8`, `832e8a30/832e8af8`, `832e9400/832e9488`, `832e9600/832e9730`, `832e9910/832e87b8`, `832e8fc0/832e8e80` | stand / crouch transitions, turn, walk family | FAITHFUL (shared) | `Player` posture / walk |
| 6 | `832ea768/832ea8a0/832eaae8` | back-dash (anim 0x2a = OPD 20 `dush back`) | FAITHFUL (shared) | `Player` dash |
| 0xa | `832e2538/832e25e8/832eadf0` | **slide**: Enter = the shared slide Enter (270 / -540, 0.6 s, SE 4); Update writes anim **0x18** (OPD 21 `sly`) or **0x1b** (OPD 29 `sly naname`) when `obj+0x50` passes +-0.125 x `obj+0x2c8` in the facing direction (floor slope steeper than pi/8 going down; CONFIRMED 2026-11-22: `obj+0x50` = host floor angle `0x824553f0`, `obj+0x2c8` = pi, characters/soma.md "Slope slide"), and flips the body flag `+8` after the first update | FAITHFUL for the flat slide; slope anim NOT BUILT | `Player` slide (one anim) |
| 0xb..0xe | `832eb1a8/832eb2f8`, `832eb5b0/832eb688`, `832eaf20/832eb450`, `832eb7d8/832eb820` (End `832eb7b0`) | jump, double jump (0x20 = OPD 10 `jump nidan / dush`), damped rise, cut | FAITHFUL (shared) | `Player._air` |
| 0xf | `832e9c50/832e9ca8/832e9ee8` | fall (anim 0x22 = OPD 9 `rakka`) | FAITHFUL (shared) | `Air.FALL` |
| 0x11..0x14 | `832ea070/832ea130`, `832ea1d0/832ea130`, `832ea290/832ea3a8`, `832ea4c0/832ea5d8` | landings (480 / 960) | FAITHFUL (shared) | `Player._land` |
| 0x16 | `832eb908/832ebb20/832ec270` | dive kick (vt+0x258 = 1; anims 0x2d / 0x2e = OPD 32 / 31 `kick jump` / `kick jump naname`); **Enter writes voice vt+0x47c = 4** | FAITHFUL (voice added 2026-11-02) | `Air.KICK`, `CharacterDef.dive_kick_voice` |
| 0x17 / 0x18 / 0x19 | `832e17d8/832e18d8/832e19a0`, `832e1a08/832e1b58/832e1c20`, `832e1c88/832e1d98/832e1e60` | **his own**: lash stand / crouch / air, subweapon throw (the Updates also try the held whip 0x27 / swing 0x28: `li 39 / 40`) | attack docs | `JuliusAttack`, `BelmontSubweapons` |
| 0x1a, 0x1b, 0x1c | `832ebe00/832ebf30`, `832ebf98/832ec0b8`, `832ec120/832ec1e0` | hurt flinch, types 3 / 4, knockback hop | FAITHFUL (shared) | `PlayerDamage`, `Player.knockback` |
| **0x1d** | none | **not in his table** (no vacuum hold; same as Jonathan, Richter, Simon) | n/a | none |
| 0x1e | `832ec278/832ec3e8/832ec270` | petrify (voice 0xf; anims 0x41 / 0x40 = OPD 42 / 41 `stone anime` / `stone`) | FAITHFUL (one look) | `PlayerAilments`, `Player.stone` |
| 0x1f | `832ec780/832eca38/832ecad8` | death (anim 0x46 = OPD 28 `yarare futtobi`; voice 0xb / 0xc) | FAITHFUL (shared) | `Player.die`, `_dead_step` |
| 0x20 | `832ecb20/832ecc20` | held by an enemy (anim 0xfc = OPD 26 `yarare front/back big`) | FAITHFUL (shared) | `Player.held_by` |
| 0x21 | `832ece08/832ecf08` | look up (anim 6 = OPD 30 `tyouhatsu`, timer 1.5 s; voice 0xe = `VX_JUL_PROVOC` at 1.5 s) | FAITHFUL (shared) | `Player.look_up` |
| 0x22, 0x23 | `832ecf70/832ed0a8`, `832ed1c0/832ed1e8` | host-driven states | as the shared core | shared `Player` |
| 0x24 | `832ed288/832ed448/832ed780` | co-op combo pose (anims 0xec..0xee = OPD 46..48 `gattai *`); same words as Richter's `0x8337a5b8` (within 2 words) | NOT BUILT (co-op, shared) | none |
| 0x25 / 0x26 | see section 1 | Omnia Vanitas / Uppercut | attack docs | `JuliusArts` |
| 0x27 / 0x28 / 0x29 | see section 1 | held whip, magnet swing, launch flight | attack docs | `JuliusHeldWhip`, `JuliusSwing` |
| 0x35 | `832ed968/832eda48/832edbc8` | shared host request state (words = Richter's `0x8337aca8`) | as the shared core | shared |

Differences to Jonathan's constant sets (CONFIRMED by the compare): (a) **no Guard**: Jonathan's idle / walk / jump Updates try states 0x29 / 0x2a (`li 41 / 42`), Julius's do not (his 0x29 is the launch flight); (b) he adds the held-whip / swing tries (`li 39 / 40` in the lash Updates); (c) the slide Update's slope test (0.125 x pi, anim 0x18 / 0x1b); (d) the Uppercut / Omnia Vanitas / swing / flight numbers (attack docs); (e) extra `li` / trig constants in several Enters and End routines (`li 76, 129..138` = the vector-insert helper of the event push, double constants of the magnet / rope math reached through the state End): **the call that pulls the rope math into the landing Enters was not traced** (INFERRED: the End routines clear the held-whip / swing effects; a compile difference, no gameplay value).

Class vtable `0x832d2e40`, the slots that differ from Jonathan's `0x83122e18` (every other slot reaches the same code; stat getters vt+0x274..0x308 differ only in their data addresses):

| Slot | Julius | Jonathan | Meaning | Godot |
|---|---|---|---|---|
| vt+0x23c / 0x240 / 0x47c | `li r3, 4` (`0x832e16d8`) | 3 | character id; **vt+0x47c is also the dive-kick voice variant (4 = ATK4)** | `char_id = 4`, `weapon_char_id = 4`, `dive_kick_voice = 4` |
| vt+0x244 | `li r3, 6` | 2 | **no caller** (CONFIRMED 2026-11-15: no `lwz 0x244` -> `mtctr` in the whole exe .text except an enemy net-sync class, none in the DLLs; not the skill kind, which comes from the character record +0x314): dead getter | none needed |
| vt+0x248 | `li r3, 0` | 0 | slide SE 5 switch and vacuum gate: **SE 4**, never caught (no state 0x1d anyway) | defaults |
| vt+0x24c / 0x258 | `li r3, 1` | 0 / 1 | 0x24c: DLC file flag (OPD / voice bank paths under the DLC mount, CHARACTERS.md "Host slots"); 0x258: dive kick allowed | default `dive_kick` |
| vt+0x254 | `li r3, 0` | 0 | glyph absorb | `Player.absorbs_glyphs()` false |
| vt+0x25c | writes **1.0** (`[0x832d22b0]`) | own | spawn offset slot (Richter -23 = his rect y2; here the feet) | `sprite_origin` (0, 0) |
| vt+0x260 | `0x832e1298`: body OPD path `0x832d2100`, weapon path `0x832d20b0` | own | OPD paths (+ the vt+0x24c flag) | `sprite_dir` juli |
| vt+0x264 / 0x470 | anim table `0x832d22b8` | own | DLL anim id -> OPD (`animmap.json` "Julius") | `CharacterDef.opd_of` |
| vt+0x268 (idx) | idx 0 -> **0x66**, 1 -> **0xad** | other ids | **warp painting pose** (CONFIRMED 2026-11-15, CHARACTERS.md "Host slots"): two OPD frames of the body sprite; host `0x8244a1c0` (skeleton form: 0x1e / 0x15) -> warpFrame sequence `0x823abb58` state 4 picks idx 1 at rand(0, 100) < 21, the swallowed copy shows that frame after the swirl passes pi/2, state 5 plays voice 0x51 (idx 1) / 0x50 (idx 0) | `CharacterDef.warp_frames` |
| vt+0x290 | `0x832e13f8` | own | body rect -4,-40,4,-1; low (posture `obj+0x134` == 1 and last arg 0) -4,-16,4,-1; **no state exception** | `body_box`, `low_box` |
| vt+0x3e0 | `0x832e1570` | own | reads `obj+0x270` / the stick pair, same constants as Jonathan's | shared |
| vt+0x414 / 0x428 / 0x474 | `0x832e1470`, `0x832e16e0`, `0x832e1650` | own | stroke pick (rows == 0x11), held-ability query (bit 0x40 -> state 0x27), **`GetLandAttackAnime`** (CONFIRMED 2026-12-12, PS3 slot 286 + Xenon `0x832e1650`): Julius is the only player DLL to override it, with a 3-entry map {air forward 0xbd -> stand 0xbb, air up 0xc3 -> 0xc1, air up-forward 0xc4 -> 0xc2, else 0}. The air down-forward (0x4b) and air down (0x4c) lashes return 0 = **no** landing conversion. The old "weapon-row gate" label (inherited from Soma/Richter's base copy) was wrong | attack side (landing map, fix PS3-julius-1) |
| vt+0x44c / 0x45c / 0x46c / 0x478 | `li r3, 0` / `0` / `1` / `0` | own | no art / cast voice (the arts write theirs: Omnia Vanitas 0x48), weapon draw gates | attack side |
| vt+0x448 / 0x450 | `\data\sound\VX_JULIUS` (`0x832d20d0`) / `VXJ_JULIUS` (`0x832d20e8`), cue table `0x832d2b58` (0x72 entries) | own | voice bank, variant -> cue (step 9) | `SePlayer.VOICE_PREFIX["Julius"]` (fixed) |

## Stats and growth (checklist step 2, 2026-11-02)
- Base record `player_julius.def` (DLC pack 11, layout DATA_TABLES.md 4, decoded in DLC_CHARACTERS.md; CONFIRMED): char id 4, **+0x10 = 1**, +0x14..0x1a = 0, 25, **242 (portrait frame)**, 33, HP 300, MP 100, STR 7, INT 7, CON 4, MND 4, LCK 5, slot bits **0x4ffc**, start gear Vampire Killer 174 (= weapon row 123), Cloth Tunic 712, Knife 1551 (slot 8), RB slot 12 = **8323 = personal skill 2 (Swing Whip)**; name `Julius`, model `julius/p_juli`, kind 2, 6 skill ids 1551..1556. Godot: `julius.tres`, `ItemCatalog.START_EQUIPMENT["Julius"]`; checked by `julius_char_test`.
- No EXP / level (GAME_REFERENCE.md "Loot and leveling"); the DLL writes no stat (getters = the shared code with other data addresses). Growth = the whip level from the six subweapon use counters (whip-julius.md), subweapon levels and equipment.
- Difficulty and N players: no DLL read; enemy-side scaling only (COMBAT.md `0x82240538`). CONFIRMED (code absence in the DLL).

## Movement (checklist steps 3 and 4, 2026-11-02)
- All movement states reach Jonathan's / Soma's values (routines table): every ground and air value is the Soma audit (PLAYER_PHYSICS.md: walk 90, gravity 580, jump -290, cut 630, damp 12, double jump -203, landings 200 / 400, fall 480; CHARACTER_PHYSICS.md: back-dash 270 px/s 0.4 s, slide 270 / -540 0.6 s, dive kick 260 / 450; PLAYER_AUDIT.md rows). Godot runs Julius through the same `Player` code. His own movement rules are the swing / flight (0x28 / 0x29, magnet-swing.md) and the two arts (section 4).
- Boxes: standing -4,-40,4,-1 and low -4,-16,4,-1 from the host position **= the feet** (his vt+0x25c writes 1.0; the record's +0x10 = 1 is not an offset to apply: the OPD frames are origin-relative, the idle frame's lowest opaque row sits at -1 = the box bottom, `julius_char_test`). **No state exception** (Richter's Sliding Kick has one; Julius's arts keep the standing rect). Slide box: Godot uses the low rect (the shared slide posture was not read; shared gap).
- Anims (`animmap.json` "Julius", table `0x832d22b8`): idle 0 / 2 / 0xf9 = OPD 0 `stay`, walk 0xb / 0xc = 33 `walk`, walk start 9 = 2, stop 0xd = 4, turn 0x11 = 3, crouch 0x14 / 0x15 / 0x16 = 6 / 5 / 7 `sit start` / `sit` / `sit end`, jump 0x1c / 0x1f = 8, double jump 0x20 / 0x28 / 0x29 = 10, fall 0x22 = 9 `rakka`, landings 0x23 / 0x25 = 12 and 0x26 / 0x27 = 13 `tyakuchi small / big`, back-dash 0x2a = 20 `dush back`, slide 0x18 = 21 `sly` (0x1b = 29 `sly naname` on a steep down slope), dive kick 0x2d / 0x2e = 32 / 31, look up 6 = 30 `tyouhatsu`. OPD 1 `wark` and 19 are not mapped by the DLL table.
- **Slide SE 4** (vt+0x248 = 0). **Dive kick allowed** (vt+0x258 = 1) and its Enter writes voice 4 (`VX_JUL_ATK4`; **added 2026-11-02**: Godot played no dive-kick voice for anyone, now `CharacterDef.dive_kick_voice`: Julius 4, Soma `0x830a15d0` and Jonathan `0x831317d8` 3, Richter 0; the other characters' vt+0x47c is not read yet, roadmap M2/23 "Shared"). No Guard, no glide; swings lock the facing (PLAYER_PHYSICS.md).
- Gaps inherited from the shared core (roadmap M2/23 "Shared"): slide hurt box, analog dive-kick scaling, half-rate integrator drift, `obj+0x254`, PLAYER_AUDIT.md INFERRED-UNVERIFIED rows; his own: none left (the slope slide anim 0x1b was built 2026-11-22, AT-P1-5).

## Body, death, interactions, draw, sound, HUD, co-op (checklist steps 5..11, 2026-11-02)
- **Defence (5)**: **no Guard**, no shield (Jonathan's states 0x29 / 0x2a are absent; his 0x29 is the launch flight; RB is the Swing Whip / lash button, `obj+0x210` bit 0x200). Hurt states 0x1a..0x1c reach the shared values; hurt voices 7..10 as Soma's rule (PLAYER_PHYSICS.md "Hurt reaction dispatch", FACTS "Post-hit invincibility"). Art invulnerability windows: Omnia Vanitas 0 .. 0.7 s, Uppercut 0 .. 0.25025 s (section 4); the swing / flight in magnet-swing.md. Godot: `PlayerDamage.take_hit`, `Player.knockback`, `BelmontArts.invulnerable`. **Not built (shared): player ailments** (poison, curse, petrify; petrify 0x1e = the shared code with voice 0xf, anims OPD 42 / 41). He has no state 0x1d: a vacuum hit (hit type 0xd) is refused by vt+0x248 = 0 for everyone.
- **Death (6)**: state 0x1f reaches the shared constants: anim 0x46 = **OPD 28** (`yarare futtobi`, one frame), hop -64 with 78.4 gravity, death voice 0xb / 0xc picked by a random bit: `VX_JUL_OUT1` / `OUT2`. Godot `Player.die` / `_dead_step`, `SePlayer.death_cue`; `julius_char_test`. Game over / revive / respawn are host-side, the same for everyone (PLAYER_DEATH.md 3, COOP.md).
- **Interactions (7)**: dllJulius has no interaction code except the magnet grab (host `0x824527f0`, gated by ability bit 0x200: attack doc); doors, chests, switches, fountain / Grimoire, pickups, shops and grabs are host systems driving the shared states 0x20..0x24 / 0x35 (held by an enemy = 0x20, anim 0xfc = OPD 26). Chest loot uses his character id 4 for the item permission (COOP.md "Chests"; equip masks with bit 3, section 2). Nothing per character to build.
- **Draw (8)**: 49 OPD anims in `P_JULI` (`godot/assets/players/juli/object.json`; OPD 1 and 19 unmapped; 14..18 / 34..39 are the lash poses, 43..45 `muchi burasagari` the hanging poses of the swing (hand-anchored, positioned by `JuliusSwing`, not feet-anchored), 46..48 the co-op combo `gattai *`); DLL ids reach them through the table `0x832d22b8`; both facings = the shared sprite mirror. **Sprite origin CONFIRMED**: feet (the exe draws the body at the player position, his rect ends at -1 and vt+0x25c writes 1.0); the idle frame's lowest opaque row sits at feet - 1. Render `julius_render.gd` (step 12): every anim stands on the feet line inside its box (the hanging poses 43..45 hang from the hand by design). Status looks: look up OPD 30, held OPD 26, death OPD 28, petrify OPD 41 / 42 (not built), co-op combo OPD 46..48 (state 0x24, not built), art anims in the attack docs. **Palette variants (read 2026-11-15, CHARACTERS.md "Colour variants")**: 8 colours = rows 0..7 of the `.col`, picked in the character select / lobby, row 0 during the stone anims 0x40..0x45; `Player.set_variant`. **Effect events** (2026-11-15, EFFECTS.md "Player DLL effect events"): the slide pushes event 0xc = dust (built in `Player`); the dash / arts push event 1 = the afterimage trail (attack side, `BelmontArts`); no body trail in normal play (ability mask 0x241 has no bit 2).
- **Sounds and voices (9)**: bank `\data\sound\VX_JULIUS` (vt+0x448 `0x832e1688`; `VXJ_` for Japanese), DLC pack 11 (`dlcpk/06/data/sound/VX_JULIUS.xwb`, 62 waves). The DLL's cue-name table (vt+0x450 `0x832d2b58`, 0x72 entries, CONFIRMED) names `VX_JUL_ATK1..4` (variants 1..4; **5 / 6 empty**), `DAM1..4` (7..0xa), `OUT1/2` (0xb / 0xc), `RECOVER` (0xd), `PROVOC` (0xe), `CONDITION` (0xf), `FINISH1/2` (0x10 / 0x11), `WAZA01..10` (0x12..0x1b), `START_WAZA` / `ANSWER_WAZA` (0x1c / 0x1d), `WAZA11..15` (0x1e..0x22), **`ETC1..3` (0x46..0x48)**, `WARP1/2` (0x50 / 0x51), partner names (0x52..0x5c), revive, temp, select, chat 1..9, title, subtitles (host / menu voices). Writers (CONFIRMED; `0x832ef7a0` = the setter, only when local; `0x832ef7f8` = the 30 % roll the lash Enter `0x832edc18` uses with variants 1..4): lash roll 1..4 at 30 % (attack docs), hurt 7..10 (`0x832ebd00`), death 0xb / 0xc (random bit), look up 0xe (1.5 s), petrify 0xf, **the dive-kick Enter writes vt+0x47c = 4 = `VX_JUL_ATK4`**, **the Omnia Vanitas Enter `0x832e2758` writes 0x48 = `VX_JUL_ETC3`** (no other art writes a voice; the Uppercut writes none; vt+0x45c = 0), co-op combo voices (state 0x24: by `obj+0x29c`, START / ANSWER_WAZA, partner names). **Bugs fixed 2026-11-02:** Godot had no voice entry for Julius, so he played **Soma's voices** (now `SePlayer.VOICE_PREFIX["Julius"] = "VX_JUL_"`); bank `VX_JULIUS` converted by rebuild step 5f (`rebuild_assets.mjs`, `se2godot.mjs` DLC_BANKS); the Omnia Vanitas voice (was "not mapped") and the dive-kick voice are played. SE: slide SE 4, dive kick SE 2, uppercut SE 2 (attack doc), jump / landing = the shared core's pushes.
- **Camera and HUD (10)**: no camera call in the DLL beyond the shared core (the swing's camera follow is the host's, magnet-swing.md). HUD face `g_face03` (char id - 1; `godot/assets/ui/menu/g_face03.png` from pack 11), portrait frame **242** of `p_juli` (record +0x18, HUD.md "Portrait"); HP / MP gauges shared. He drives no gauge of his own (Omnia Vanitas and Uppercut 5 MP are paid by the art matcher: section 4; no status icon).
- **Co-op and edge cases (11)**: skeleton / grave / revive path host-side and shared (COOP.md). The combo pose is state 0x24 (shared), not built. Interrupts and cancels are the shared core plus his own: the art tries (command matcher from the ground Updates only: **ground take**; RB = the lash / swing button from the idle / walk / jump / fall Updates), the held whip 0x27 and swing 0x28 tries from the lash Updates, the Omnia Vanitas ended by an X / Y / B request into the lash state 0x17, the launch flight 0x29 accepting attacks. Local only: the Update start checks need `obj+0x22c == 1` like every character. **Read 2026-11-15:** vt+0x268's two ids (0x66, 0xad) are the warp painting pose frames (`CharacterDef.warp_frames`, CHARACTERS.md "Host slots"); vt+0x244 has no caller and vt+0x24c is the DLC file flag (same section).

## Sonnet fix list (attacks, 2026-11-23 INFERRED sweep)
Opus sweep 2026-11-23 (Belmont-family INFERRED tags; jonathan.md has the full list). The Julius whip tags were fixed in place (two stale "replaces the INFERRED note" lines). Nothing to build that is Julius's own: the retro subweapons he throws get the candle reaction of jonathan.md BS-I-1 (R. Dagger ends on a candle; R. Axe / R. Boomerang / Javelin fly on), tested there.

## Sonnet fix list (PS3 audit, 2026-12-12)
From the step 13 b trace (Xenon `GetLandAttackAnime` `0x832e1650`). Run only the named test; no full suite unless V asks.

1. [x] (built 2026-12-12, godot `e8f6ba3`, `ps3_audit_fix_test`: strokes 7 / 8 cut like a normal landing via `_landing_cuts_swing`, 2 / 5 / 6 convert to 0xbb / 0xc1 / 0xc2) **PS3-julius-1 Air down lash should not become a stand swing on landing (`GetLandAttackAnime`, Xenon `0x832e1650`).** `godot/godot/characters/julius/julius_attack.gd` `_land_as_stand_swing()` currently does `body_ids[0] = _opd({5: 0xc1, 6: 0xc2}.get(stroke, 0xbb))`, i.e. the air down-forward (stroke 7, anim 0x4b) and air down (stroke 8, anim 0x4c) lashes are turned into the stand forward lash 0xbb. The exe map returns 0 for 0x4b / 0x4c, so the shared landing helper (`0x830abc10`) does **not** convert them to a stand swing — a landing air-down lash just does the normal landing (the air lash is not re-posed as a stand swing). Fix: only convert the three mapped air lashes — air forward 0xbd (stroke 2) -> 0xbb, air up 0xc3 (stroke 5) -> 0xc1, air up-forward 0xc4 (stroke 6) -> 0xc2 — and for strokes 7 / 8 do the normal landing (do not force a stand swing; i.e. `GetLandAttackAnime` returned 0). Keep the generic `super._land_as_stand_swing()` body-clock behaviour for the three mapped cases. Test: an air down / down-forward lash that lands does not play the stand forward lash body anim; the forward / up / up-forward air lashes still convert to 0xbb / 0xc1 / 0xc2.

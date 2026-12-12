# Whip (weapon type 17): Simon's lash and whip level

Kind: weapon-type. Used by: [Simon](../../characters/simon.md).
Migrated 2026-11-01 from `docs/SIMON.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
| Stance | State | Body anim | Weapon anim |
|---|---|---|---|
| stand | 0x17 | 0xbb OPD 16 `attack` (5 + 7 + 9 = 21 t) | 0 `attack` |
| crouch | 0x18 | 0xbc OPD 17 `attack down` (21 t) | 1 `attack down` |
| air | 0x19 | 0xbd OPD 16 (the stand pose; rising and falling alike) | 0 |
- **Stroke pick** vt+0x414 `0x835b1330`: item type 0x11 (whip) -> `posture == 1` (crouch) ? 1 : 0. So the "down" anims of wpaa / wpab / wpac are the
  **crouch** lash, not a diagonal. No recovery anims (0xbf / 0xc0 unmapped).
- The weapon frames are drawn from the host position (= the feet), no pivot. Steps 5 / 7 / 9 ticks = the body anim. Boxes from the feet, facing
  right (every weapon box is an attack box, the J2 rule):

| Set | Wind-up (ticks 5-11) | Crack, held to the end (ticks 12-20) | Crouch crack |
|---|---|---|---|
| `wpaa` leather | -24,-23 16x16 | **10,-28 49x14** (sprite 56 px) | 10,-21 49x14 |
| `wpab` short chain | -24,-29 16x24 | **10,-25 57x12** (64 px) | 9,-19 57x12 |
| `wpac` long chain (palette-flash steps of 1 tick) | -24,-29 16x24 (ticks 4-11) | **10,-25 74x12** (80 px, ticks 12-20) | 10,-19 74x12 |

## Section copy (verbatim)
- **wpaa / wpab / wpac are three whip levels, not a stroke chain.** Weapon row 143 lists at `rec+0x74` (char id 10) the bytes aa, ab, ac (low byte
  first); the host loads all three (`0x8246e108`) and the swing start (`0x824702f0` from `0x8246fc70`'s caller) picks the slot from `0x8244d4e8`:
  for char ids 10 / 11 with vt+0x3ac > 1 it reads `0x8245d320` = **sum of the skill levels** (each capped 9) and max = 9 x count (Simon 5 ids ->
  45); sum < 20 -> 0, sum >= 20 -> 5, sum = max -> 9; `0x823cace0(v, 3)`: 0 -> slot 0, 5 -> 2 - 1 = slot 1, 9 -> 3 - 1 = slot 2. So: **leather
  until the five subweapon levels add up to 20, the short chain from 20, the long flashing chain only with all five at level 9.** The level 0 / 1 /
  2 is also written to the DLL (vt+0x220 -> `obj+0x2f0`) and goes to the weapon-skill shot. (A non-local player, `+0x930 != 1`, takes a synced
  value `+0xa60`, not needed solo.)
- Community FAQ [web]: "small ... doesn't have the range of other whip users, but he is powerful ... power up by using your sub-weapons" agrees.
- **ATK**: row 143 o1c / o1e = **10 / 60** (base Vampire Killer 3 / 60); growth over Simon's 5-id list as J2: **ATK = 10 + 50 x sum / 45**
  (host code shared with Jonathan, CONFIRMED by the record; per-character formula not re-traced).

## Routines table (checklist step 1, Opus 2026-11-16)
Read from `re/dllSimon_decompiled.c` and `_scratch/dlc/simon/dllSimon.pe` (base 0x835a0000, `tools/ghidra/ppcd.py`). The common helpers are the shared Belmont attack-state code (Simon's routines table: same values as Jonathan's; the same code as Fuma's, see [sword-fuma.md](sword-fuma.md) for the helper-by-helper reading).
| Routine | Address | What it does | Status | Godot |
|---|---|---|---|---|
| 0x17 Enter | `0x835b13a8` | common stand Enter `0x835bbfa0` (voice roll 1..4, silent: empty cue entries; vx, vy, ax, ay = 0 unless from the back-dash 6); kind 0 -> anim **0xbb** (OPD 16, 5 + 7 + 9 = 21 t); kinds 2..5 -> pose 0xef + push `0x835bcca0(row, 2, 0, 0, 6)`; kind 6 -> idle | FAITHFUL | `SimonAttack` (`BelmontWhip`) |
| 0x17 Update | `0x835b1468` | `+0x28` = 0, tail call of the common stand Update `0x835bc148` (velocity toward the facing zeroed, floor gone -> fall, back-dash cancel unless from a back-dash, skill command matcher (QCF + X -> 0x25), queued request restarts, anim end -> end handler with the hurt check) | FAITHFUL | `BelmontWhip`, `CharacterAttack` |
| 0x17 slot 2 | `0x835bc278` | shared end: anim done -> idle 1 | FAITHFUL | `CharacterAttack._end` |
| 0x18 Enter / Update / slot 2 | `0x835b1490` / `0x835bc488` / `0x835bc588` | common crouch Enter `0x835bc2f0` (always stops, posture 1); kind 0 -> anim **0xbc** (OPD 17, 21 t); kinds 2..5 -> rewritten to 0x17 (crouch throw stands up); Update / end shared (end -> crouch 8) | FAITHFUL | same |
| 0x19 Enter / Update / slot 2 | `0x835b15f0` / `0x835bbdf0` / `0x835bbeb0` | common air Enter `0x835bc600` (no velocity change); kind 0 -> anim **0xbd** = OPD 16 (the stand pose) rising and falling; Update = end handler (hurt check, weapon phase / offset), landing ends it | FAITHFUL | `BelmontWhip` air |
| Stroke pick vt+0x414 | `0x835b1330` | item type 0x11 -> posture 1 (crouch) ? 1 : 0 | FAITHFUL | `SimonAttack.stroke_for` |
| Weapon sound gate vt+0x41c | `0x835b8f98` | `li r3, 1`: weapon sound rec+0x2e = **27 `SE_PL_ATK_WIP`** at every lash | FAITHFUL | `CharacterAttack.weapon_se` |
| Weapon-skill id gate vt+0x17c | `0x835b1320` | id == 25 | FAITHFUL | `SimonSkill` |
| Host weapon object / set pick | exe `0x8246f5c0`, `0x82450fa8`, `0x824519c8`; set slot `0x824702f0` <- `0x8244d4e8` / `0x8245d320` / `0x823cace0` | weapon sprite of the picked set (wpaa / wpab / wpac) at the feet, frame boxes, flags, re-hit rec+0x28 byte 0 | FAITHFUL | `SimonAttack._weapon_dir`, `CharacterAttack` |

## Findings (Opus 2026-11-16)
- **Row 143 (decoded `weaponset_dlc_named.json`)**: o06 17, rec+8 = **6** (element bits 1, 2), rec+0x0c = **150**, o1c / o1e = 10 / 60, **o24 = 0 (no MP)**, o28 = 0x15ff (re-hit byte 0 = **21 f** = 0.3504 s), o2a = 26 (weapon skill index 25), o2e = **27**, o36 = 512 (char id 10).
- **Flags** (host weapon builder `0x82450fa8`): 0x80000002 | 0x40 | 0x80 | 0x20000 (rec+0x0c != 0) = **0x800200c2**, power = the weapon formula (COMBAT.md 1) with ATK = 10 + 50 x (sum of the 5 subweapon levels) / 45 (generic mastery `0x82451ba8` over the 5-id list, CONFIRMED).
- **Cast rules** = the shared Belmont lash (sword-fuma.md "Cast rules"): stand stops him unless from a back-dash, crouch always stops, air keeps the arc; cancels: back-dash, queued request, the weapon-skill command, floor lost, hurt; no recovery anims, no held whip (no state 0x2a / 0x2b, vt+0x428 = 0).
- **Whip level** changes only the sprite set and its boxes (table above); the level also goes to the weapon-skill shot (spawn offset {50, 60, 78}).
- **Breakable shots**: the host weapon object hits any bit-8 region (breakable enemy shots break; `CharacterAttack._apply_boxes` walks `stage.bones`).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-16).
- [x] 2. Costs and gates: no MP; X hand; whip level 0 / 1 / 2 from the 5 subweapon levels (sum < 20, 20..44, 45). Built (`SimonAttack.level_for`, `_weapon_dir`), tested (`simon_test`).
- [x] 3. Cast state: 0xbb / 0xbc / 0xbd (21 t), stop / keep rules, cancels, no recovery. Built.
- [x] 4. Spawn: host weapon object at the feet, no pivot, crouch offset 0 (the crouch stroke is its own weapon anim 1). Built (`weapon_pivot = false`).
- [x] 5. Object state machine: frames follow the body anim (5 / 7 / 9 t); re-hit 21 f; the set is reloaded when the level changes at a swing start (`SimonAttack._on_swing_start`).
- [x] 6. Boxes: per-set frame boxes (table above), flags 0x800200c2; hits breakable shots.
- [x] 7. Damage: ATK 10 + 50 x sum / 45, player ATK formula (STR), elements bits 1 / 2.
- [x] 8. Effects and draw: weapon sprite in front of the body, mirrored with the facing; wpac's palette flash is its own OPD frames (1-tick steps); no effect object.
- [x] 9. Sounds: SE 27 `SE_PL_ATK_WIP` at every lash (vt+0x41c = 1); lash voice roll 1..4 at the Enter (`0x835bbd28` -> `0x835bd918`) is silent (empty cue entries, simon.md 9).
- [x] 10. Edge cases: hurt / death end the lash; landing ends the air lash; the weapon-skill command cuts a lash (matcher in the Update); per-player state in co-op.
- [x] 11. Docs: FACTS row 2026-11-16 (Simon whip flags / SE / re-hit).
- [x] 12. Render + test (**2026-11-19 (Opus)**: the earlier render showed levels 0 and 1 alike: a harness bug, not the game: `belmont_whips_render.gd` gave level 1 a counter of 12 per subweapon = subweapon level 1 each, sum 5 < 20 -> wpaa; now 256 = level 4 each, sum 20 -> wpab; re-rendered: leather / short chain / long chain each draw their own set. Ticked 2026-11-19: `godot/tests/tools/belmont_whips_render.gd -- out.png simon lash` + `godot/tests/characters/belmont_whips_test.gd`: the lash in stand / crouch / air with levels 0 / 1 / 2 (wpaa / wpab / wpac), both facings, looked at; the test: the lash starts and ends by itself in each stance, the weapon hides, every node frees with the player). Older text: `simon_test` (lash anims, stroke, whip level) and `simon_render.gd` (body anims) exist; `simon_attack_render.gd` (2026-11-16) shows the ground lash mid-swing with wpaa / wpab / wpac, both facings; open: the crouch and air lashes are not rendered (poses need the input path / a real jump).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP tag in this doc. The ATK growth formula is CONFIRMED by the record + shared host code ("per-character formula not re-traced" is a note, not an INFERRED value). Shipped: `SimonAttack` (levels 0 / 1 / 2 from the 5-id sum, `level_for`, `_weapon_dir`), `BelmontWhip`.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: the lash (0x17 / 0x18 / 0x19, crouch = its own weapon anim, no diagonal) = `SimonAction_AttackStand` / `AttackSit` / `AttackAir` started by `Player::ReqMainWeaponAtk`, hit object `WeaponNormal` (see weapon-type/sword.md b); the doc's "no held whip (no state 0x2a / 0x2b, vt+0x428 = 0)" agrees with PS3 having **no `SimonAction_Chain`** (Jonathan, Julius and Richter each have a `*Action_Chain`; Simon has only the three attack actions and `SimonAction_WeaponSkill`, the weapon-skill shot, out of scope M2/22). The whip-level set pick (wpaa / wpab / wpac) is data / host code (no Simon-specific name in the index). PS3 has no per-type class: the weapon type is the enum `PLAYER::WEAPON::TYPE` plus data accessors (`PLAYER::Manager::GetNormalWeaponAttack` / `GetNormalWeaponAttackParam`, `Player::GetWeaponAnimeLimit` / `GetWeaponStiffType` / `GetWeaponOffset`). Covered by [simon.md](../../characters/simon.md). Row 143 values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `SimonAction_*` set (confirms no Chain action) and the accessors above; no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.

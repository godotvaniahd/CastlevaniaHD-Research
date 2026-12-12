# Whip (weapon type 17): Julius's stroke pick, RB lash and held whip

Kind: weapon-type. Used by: [Julius](../../characters/julius.md).
Migrated 2026-11-01 from `docs/JULIUS.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
The direction is the held stick (vt+0x3dc: x -1 / 0 / +1, y - = up), posture `obj+0x134`. The value is the **wpa9 anim index** (names confirm it):
| Posture | Held | Value / wpa9 anim | Body anim |
|---|---|---|---|
| 0 stand | nothing or a side | 0 `muchi tachi` | 0xbb OPD 14 (31 t) -> recovery 0xbf OPD 15 (8 t) |
| 0 stand | up | 3 `tachi ue` | 0xc1 OPD 34 (31 t) -> 0xbf |
| 0 stand | up + a side | 4 `tachi naname` | 0xc2 OPD 35 (31 t) -> 0xbf |
| 1 crouch | any | 1 `syagami` | 0xbc OPD 16 (30 t) -> recovery 0xc0 OPD 17 (8 t) |
| 2 / 3 air | nothing or a side | 2 `jump` | 0xbd OPD 18 (30 t), no recovery |
| 2 / 3 air | up | 5 `jump ue` | 0xc3 OPD 36 (30 t) |
| 2 / 3 air | up + a side | 6 `jump naname ue` | 0xc4 OPD 37 (31 t) |
| 2 / 3 air | down + a side | 7 `jump naname sita` | 0x4b OPD 38 (30 t) |
| 2 / 3 air | down | 8 `jump sita` | 0x4c OPD 39 (30 t) |
So **seven lash directions** (forward, up, up-forward on the ground and in the air, down-forward and straight down in the air) plus the crouch lash; the
bio's "all directions" is the held whip (below). No back stroke (a side is always the facing side). Rising and falling air lashes are the same.
- Weapon offset: 0 in every stance (CONFIRMED 2026-11-16, see "Findings"; wpa9 has its own crouch anim drawn 15 px lower).
- Hit boxes (wpa9, from the feet, facing right; every frame box is an attack box, J2): crack frames, e.g. forward tick 17.. `35,-37 66x10`; up tick 17..
  `-4,-122 10x65`; up-forward `27,-71 20x20` + `51,-91 16x16`; down-forward `10,-12 20x20` + `33,11 16x16`; down `-4,-11 10x65`; the wind-up frames
  (ticks 3..14) have boxes over the head and behind as in Jonathan's set. Full list: `node -e` over `wpa9/object.json` (frames carry their boxes).
- ATK growth: as Richter, over the 6 subweapons 1551..1556 (record kind 2): **Vampire Killer ATK = 3 + 57 x (sum of the 6 levels) / 54**. CONFIRMED.
- The lash updates (0x17 / 0x18 / 0x19) clear `obj+0x348` when X (held bit 5) is up and, every frame, test the magnet grab (section 3).

## Section copy (verbatim)
The host weapon press reads the buttons {X bit 5 -> kind 0 / hand 0, Y bit 6 -> kind 1 / hand 1} and, **only with ability 0x200, RB bit 8 -> kind 0 / hand 0**;
the last pressed one wins. RequestAttack (Julius vt+0x1c0 `0x832e4f40`) stores the button in `obj+0x148`. So RB swings the Vampire Killer exactly like X;
the difference is only the magnet test, which needs `obj+0x148 == 8`. No item or MP check for RB (the start RB item 8323 = personal skill 2 is the menu
entry "Swing Whip"; personalskillset row 2 `o08 = 0`). An RB lash with X not held ends without the held whip (the hold needs X).

## Section copy (verbatim)
- Entered from the lash end when X stayed down (`obj+0x348`), as Jonathan's 0x2b. Enter `0x832e1ee8` pushes effect 10 with params from `0x832d226c` =
  {weapon row, **16 links**, angle 0, hand 0, 0, link length 4}, then asks vt+0x414 again with the **current** stick and sets per value:
| Value | Anim | Hand from the feet (facing right) | Start angle |
|---|---|---|---|
| 0 stand | 0xbb | (37, -32) | 0 |
| 3 stand up | 0xc1 | (0, -59) | -pi/2 |
| 4 stand up-forward | 0xc2 | (27, -52) | -pi/4 |
| 1 crouch | 0xbc | (37, -16) | 0 |
| 2 air | 0xbd | (37, -32) | 0 |
| 5 air up | 0xc3 | (0, -59) | -pi/2 |
| 6 air up-forward | 0xc4 | (27, -52) | -pi/4 |
| 7 air down-forward | 0x4b | (11, -15) | +pi/4 |
| 8 air down | 0x4c | (1, -10) | +pi/2 |
  (constants `0x832d2e10..2e30`, `0x832d2dc4`, `0x832d2230`; angle = `obj+0x2c8` x {-0.5, -0.25, 0.25, 0.5}). The recovery anim kept for the release:
  0xbf (stand kinds) / 0xc0 (crouch).
- Update `0x832e21f0`: while X is held the newly pressed directions go to the host (vt+0x3fc), as Jonathan (J3: the rope maths is the measured effect 10).
  **Air**: a hold started from a rise (previous state 0xb / 0xc) keeps rising, slowed by `vy = vy x (1 - 12 dt)` while vy < -32, then 0; the air step
  `0x832ee890` runs (air steering). **Landing**: 0xbd -> 0xbb, 0xc3 -> 0xc1, 0xc4 -> 0xc2 and the hold goes on standing; 0x4b / 0x4c -> idle 1 (hold over).
  **Losing the floor**: 0xbb -> 0xbd, 0xc1 -> 0xc3, 0xc2 -> 0xc4 (posture 3, the hold goes on); others -> fall 0xf. **Releasing X**: crouch -> crouched 8,
  stand -> idle 1 (with the recovery anim), air -> fall 0xf. Jonathan's "landing with down held -> idle" rule does not exist here.
- Godot: the start angle rotates the straight start rope (Jonathan's start lies straight forward, MEASURED); effect 10's Start `0x824655a0` lays link i at i x len x (cos a, sin a), so the angle param does exactly this (CONFIRMED 2026-11-16).

## Routines table (checklist step 1, Opus 2026-11-16)
Read from `re/dllJulius_decompiled.c` and `_scratch/dlc/simon/dllJulius.pe` (base 0x832d0000). Same frame as Jonathan's / Richter's lash ([whip-richter.md](whip-richter.md)); Julius's held whip is **state 0x27** (not 0x2b / 0x2a).
| Routine | Address | What it does | Status | Godot |
|---|---|---|---|---|
| 0x17 Enter | `0x832e17d8` | common stand Enter `0x832ede90`; kind 0: stroke pick vt+0x414 with the held stick -> anim **0xc1** (value 3, up) / **0xc2** (4, up-forward) / **0xbb**, recovery **0xbf**, latch `obj+0x348` = 1; kinds 2..5 -> pose 0xef + push `0x832eeb90(row, 2, 0, 0)`; weapon offset state `+0x28` = 0 (`0x832d2134`) | FAITHFUL | `JuliusAttack` (`BelmontWhip`) |
| 0x17 Update | `0x832e18d8` | common stand Update `0x832ee038`; while no state change is pending (`+0x244 == 0`) and local: the magnet test `0x832e1748` (RB lash + magnet found -> latch 0, exit, **0x28**), else X up -> latch 0 | FAITHFUL | `JuliusAttack`, `JuliusSwing` |
| 0x17 AnimEnd | `0x832e19a0` | shared end `0x832ee168`; latch and next state idle 1 -> **0x27** | FAITHFUL | `JuliusHeldWhip.begin` |
| 0x18 Enter / Update / AnimEnd | `0x832e1a08` / `0x832e1b58` / `0x832e1c20` | anim **0xbc**, recovery **0xc0**, latch; crouch throw rewritten to 0x17; same magnet test; next state crouch 8 + latch -> 0x27 | FAITHFUL | same |
| 0x19 Enter | `0x832e1c88` | common air Enter `0x832ee4f0`; stroke pick: 5 -> **0xc3**, 6 -> **0xc4**, 7 -> **0x4b**, 8 -> **0x4c**, else **0xbd**; no recovery; latch | FAITHFUL | `JuliusAttack` |
| 0x19 Update / AnimEnd | `0x832e1d98` / `0x832e1e60` | shared air Update `0x832edce0` + the magnet test; AnimEnd: landing 0x13 / 0x14 clears the latch, latch + next state 0 -> 0x27 | FAITHFUL | same |
| Stroke pick vt+0x414 | `0x832e1470` | item type 0x11: 9 values by posture and stick (table above) | FAITHFUL | `JuliusAttack.stroke_for` |
| Weapon sound gate vt+0x41c | `0x832eab38` | `li r3, 1`: weapon sound rec+0x2e = **27 `SE_PL_ATK_WIP`** at every lash (X or RB) | FAITHFUL | `CharacterAttack.weapon_se` |
| Held-ability query vt+0x428 | `0x832e16e0` | bit 0x40 -> state == 0x27; bit 0x200 -> state == 0x28 (the swing; used by the host sprite pivot and the rope effect 13) | FAITHFUL | `JuliusHeldWhip`, `JuliusSwing` |
| 0x27 Enter / Update | `0x832e1ee8` / `0x832e21f0` | section above (params `0x832d226c` = {row, 16 links, angle 0, hand 0, 0, link 4}, per-stroke hand / angle / anim) | FAITHFUL except JS-H1 / JS-H2 | `JuliusHeldWhip` |
| Host weapon object / effect 10 | exe `0x8246f5c0`, `0x82450fa8`; effect 10 | wpa9 frame boxes; rope link i at i x len x (cos a, sin a) from the start angle (effect 10 Start `0x824655a0`, whip-jonathan.md: **the angle param rotates the straight start rope, CONFIRMED**; the older guess was dropped) | FAITHFUL | `CharacterAttack`, `JuliusHeldWhip._lay_rope` |

## Findings (Opus 2026-11-16)
- **Weapon offset 0 in every stance (CONFIRMED)**: the Enters write the state's `+0x28` (the weapon offset y the end handler passes to the host `+0x26c`) = 0 for stand and air; the crouch Enter writes none, and the common Enter (`0x8364bd28`-style reset) leaves it 0. wpa9's crouch anim carries its own lower frames (the older guess was dropped).
- **Base Vampire Killer row** (whip-richter.md findings): flags 0x800200c2, re-hit 28 f, SE 27, no MP; ATK 3 + 57 x sum / 54 (6 subweapon ids).
- **Held whip 0x27 vs Godot** (`JuliusHeldWhip`, built from this doc): JS-H1 a down / down-forward hold that lands goes to idle 1 with **no** recovery (ChangeState(1, 0)); Godot's `_end_hold` gives it the 0xbf recovery because the landing frame is on the ground. JS-H2 the rise damping runs only when the state before the hold was a jump rise **0xb / 0xc** (`+0x240`); a hold started from the damped rise 0xd, a fall or the swing flight 0x29 is not damped; Godot damps any vy < 0. (The same `+0x240` gate is in Richter's `0x833720d0` and Jonathan's update: shared note for `BelmontHeldWhip._rising`.)
- **Breakable shots**: host weapon path (`CharacterAttack._apply_boxes`), the rope links hit like Jonathan's.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-16).
- [x] 2. Costs and gates: no MP; X or RB (ability 0x200) both swing the X-hand weapon; the RB lash tests magnets; the held whip needs X held from the lash start. Built (`JuliusAttack`).
- [x] 3. Cast state: 9 strokes / anims (table), recovery 0xbf / 0xc0 on the ground, the shared stop / keep rules and cancels (sword-fuma.md "Cast rules"). Built.
- [x] 4. Spawn: weapon object at the feet, offset 0, wpa9 origin-relative (`weapon_pivot = false`); held params per stroke (hand, angle). Built.
- [x] 5. Object state machine: lash frames follow the body anim, re-hit 28 f; held rope = effect 10 (MEASURED on Jonathan); JS-H1 / JS-H2 built 2026-11-16.
- [x] 6. Boxes: wpa9 frame boxes per stroke, flags 0x800200c2, power = weapon power; rope 4 x 4 per link, power / 6; hits breakable shots.
- [x] 7. Damage: ATK 3 + 57 x sum / 54, player ATK formula.
- [x] 8. Effects and draw: weapon in front of the body; rope frames of wpa9; no trail of the lash.
- [x] 9. Sounds: SE 27 at every lash (vt+0x41c = 1), rope press SE 0x1c; voices: Julius cue table (julius.md 9).
- [x] 10. Edge cases: hurt / death end the lash and the hold (`0x832ee650` interrupt check); landing cut; floor lost / landing pose swaps (section above); magnet grab from any lash state including the flight overlay; per-player state.
- [x] 11. Docs: FACTS row 2026-11-16; JS-H1 / JS-H2 in julius.md.
- [x] 12. Render + test (ticked 2026-11-19: `belmont_whips_render.gd -- out.png julius lash|strokes|held|swing` + `belmont_whips_test`: the nine strokes 0..8 of the lash and of the held rope (stand / crouch / air / up / up-forward / down-forward / down), both facings, looked at; the held rope settles by the shared rope sim as built, there is no exe frame to compare; the lash ends by itself, rope and swing nodes free with the player). Older text: `julius_render.gd` (body anims) and the Julius tests exist; `julius_attack_fix_test` covers JS-H1 / JS-H2 (2026-11-16). Open: a lash render per stroke with wpa9 and the held rope per start angle.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED tag. The two "older guess was dropped" notes (start angle, weapon offset) are already replaced by CONFIRMED reads (effect 10 Start `0x824655a0`, state `+0x28` = 0). Shipped: `JuliusAttack`, `JuliusHeldWhip` (JS-H1 / JS-H2 built), `JuliusSwing`, `CharacterAttack` wpa9 boxes.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: the nine-stroke lash (0x17 / 0x18 / 0x19) = `JuliusAction_AttackStand` / `AttackSit` / `AttackAir` started by `Player::ReqMainWeaponAtk`, hit object `WeaponNormal` (see weapon-type/sword.md b); the held whip (0x27) = `JuliusAction_Chain`; the magnet swing (0x28) and its flight overlay = `JuliusAction_Wire` / `JuliusAction_WireFly` with `PLAYER::EFFECT::Magnet` / `MagnetRange` (the "magnet grab" path, section 3 of the doc); rope = the host effect `PLAYER::EFFECT::Chain` (`Chain(unsigned int)`, `InitChain`, `Initialize`, `Active(bool)`, `PreUpdate`, `Update` / `UpdateChain`, `SetFirst`, `SetUp` / `SetDown` / `SetLeft` / `SetRight` = the press directions, `CalcNormalPos` / `CalcDownPos`, `SetCollision` = the 4 x 4 link boxes, `PlaySE`, `Draw`) = our effect 10 (name match; the Xenon routines `0x82465518..0x82465f20` are the ones read); Julius's `Upper`, `Sliding`, `SikisokuZeku` are arts, out of scope (M2/22). Covered by [julius.md](../../characters/julius.md). Rows / values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the `JuliusAction_*` set (confirms the Chain and Wire / WireFly states exist in the source, matching our 0x27 / 0x28 split) and the `PLAYER::EFFECT::Chain` / `Magnet` / `MagnetRange` method names; no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.

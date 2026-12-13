# Whip (weapon type 17): Richter's lash and held whip

Kind: weapon-type. Used by: [Richter](../../characters/richter.md).
Migrated 2026-11-01 from `docs/RICHTER.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
| Stance | State | Body anim | Weapon offset (from the host position / from the feet) |
|---|---|---|---|
| stand | 0x17 | 0xbb OPD 10 `MUCHI` (28 t) | +24 / 0 |
| crouch | 0x18 | 0xbc OPD 11 `S_MUCHI` (29 t) | +40 / +16 |
| air | 0x19 | 0xbd OPD 12 `J_MUCHI` (29 t), rising and falling alike | +24 / 0 |
- No recovery anims (0xbf / 0xc0 have no entry in Richter's anim map) and no air-falling variant (0xc1 unmapped; the 0x19 Enter plays 0xbd always).
- **Stroke pick** vt+0x414 = `0x83376e38` = `return 0`: every lash plays wp74 anim 0; no diagonal stroke (Jonathan's jump + down variant does not
  exist). vt+0x418 = 0 (weapon drawn in front, as Jonathan). CONFIRMED.
- Weapon `p_wp74.opd`: one anim, 15 steps / **30 ticks**; frames 3..12 canvas-origin (pivot 64, 88, placed at the feet); one box per frame
  (all attack boxes, the J2 rule). From the feet, facing right: frame 3 -21,-36 32x24; 4 -20,-46 16x38; 5 -27,-51 38x24; 6 -32,-46 64x16 (wind-up
  over the head and behind); **7 -2,-40 77x12 (crack, ticks 10-11)**; 8 24,-34 64x6; 9..12 24,-33 66x6 (held out to tick 30). Frames 0 / 1 = 8x8 chain
  link / tip (held whip), 2 = blank first step. Body anim 28 t, weapon 30 t: the lash ends with the body anim (host rule).
- Spin Kick may cut a stand or crouch lash (the 0x17 / 0x18 updates call the RB check, section 3); the air lash does not. CONFIRMED.
- ATK growth: as Jonathan (J2) over Richter's skill list = **6 subweapons 1551..1556** (Knife, Axe, Holy Water, Cross, Ricochet Rock, Bible; record
  kind 2): **Vampire Killer ATK = 3 + 57 x (sum of the 6 levels) / 54**. CONFIRMED (record + shared host code).

## Section copy (verbatim)
- Entered from the lash end when X is still held (`obj+0x348`, as Jonathan's 0x2b). Enter `0x83371f50` pushes effect 10 with params from
  `0x833621f4` = {weapon row, **16 links**, angle 0, **hand x 26, hand y -6**, link length 4} -> from the feet **hand (26, -30)**, crouch y + 16 ->
  **(26, -14)**. Air holds (posture 2 / 3) keep vy, posture 3, anim 0xbd; there is **no** "air with down" variant (Jonathan's 0xc1 / hand (18, -25)).
  Anims 0xbb stand, 0xbc crouch, 0xbd air. Update `0x833720d0`: same as Jonathan's 0x2b (J3).
- The rope itself is host effect 10 (J3, MEASURED on Jonathan). With 16 links the chain has 15 simulated links: the press impulse table measured for
  13 links is extended with its last value for links 14..15 (INFERRED, the impulse is flat there: 27.9 / -15.8).

## Routines table (checklist step 1, Opus 2026-11-16)
Read from `re/dllRichter_decompiled.c` and `_scratch/dlc/simon/dllRichter.pe` (base 0x83360000). Same structure as Jonathan's lash / held whip ([whip-jonathan.md](whip-jonathan.md) routines table, read 2026-11-15); the differences are marked.
| Routine | Address | What it does | Status | Godot |
|---|---|---|---|---|
| 0x17 Enter | `0x83371988` | common stand Enter `0x8337b1e0`; kind 0 -> anim **0xbb** (OPD 10), X-kept latch `obj+0x348` = 1; kinds 2..5 -> pose 0xef + push `0x8337bf40(row, 2, 0, 0)`, latch 0; other kinds latch 0. **No recovery id is stored** (Jonathan stores 0xbf) | FAITHFUL | `RichterAttack` / `BelmontWhip._on_swing_start` |
| 0x17 Update | `0x83371a48` | common stand Update `0x8337b3b8`; every frame while no state change is pending (`+0x244 == 0`), for the local player: the **Spin Kick check** `0x83371788` (RB) may cut it; X released (held bit 5 clear) -> latch 0 | FAITHFUL | `BelmontWhip`, `RichterArts` |
| 0x17 AnimEnd | `0x83371ad8` | shared end `0x8337b4e8`; latch set and next state idle 1 -> **0x2a** (held whip) | FAITHFUL | `BelmontWhip._end` -> `BelmontHeldWhip.begin` |
| 0x18 Enter / Update / AnimEnd | `0x83371b40` / `0x83371ca0` / `0x83371d28` | anim **0xbc** (OPD 11), state `+0x28` = crouch weapon offset (`0x83362d68`), latch; crouch throw rewritten to 0x17; Update with the Spin Kick check; next state crouch 8 + latch -> 0x2a | FAITHFUL | same |
| 0x19 Enter | `0x83371d90` | common air Enter `0x8337b878`; kind 0 -> **0xbd always** (no down-held 0xc1 variant: Jonathan's W1 does not apply), latch 1; kinds 2..5 -> 0xf0 + push | FAITHFUL | `BelmontWhip` air (`diagonal = false`) |
| 0x19 Update / AnimEnd | `0x83371e58` / `0x83371ec8` | shared air Update `0x8337b028` (no Spin Kick check: the air lash cannot be cut by RB), X released -> latch 0; AnimEnd: next state landing 0x13 / 0x14 clears the latch; latch and next state 0 -> 0x2a | FAITHFUL | `CharacterAttack` |
| 0x2a Enter | `0x83371f50` | posture 2 / 3 (air): keep vy, posture 3; else stop; params from `0x833621f4` = {row, **16 links**, **angle 0**, hand (26, -6), link 4}; anim 0xbb / 0xbc (+16 y offset, `0x83362d8c`) / **0xbd for any air hold** (no air-down pose, angle always 0); release anim `piVar[5]` = 0xbf stand / air, 0xc0 crouch (both **unmapped** in Richter's anim table: entries 0xff); push effect 10 `0x8337be98(10, 1, params)` | FAITHFUL except RH-H1 | `BelmontHeldWhip.begin` |
| 0x2a Update | `0x833720d0` | hurt check; air hold: rise damping when the previous state was a jump 0xb / 0xc (vy < -32 (`0x8336211c`): vy = vy x (1 - 12 dt) (`0x833620fc` = 12, dt = `+0x234`); vy >= 0 -> 0; as Jonathan's W4), **landing (`0x8337cbb0`) -> posture 0, anim 0xbb, seek end, the hold goes on on the floor whatever the stick** (Jonathan leaves to idle 1 when down is held: Richter has no such exit); ground hold losing the floor: stand -> air hold 0xbd, crouch -> fall 0xf; X down: direction bits to the host (vt+0x3fc); X up: ground -> idle 1 / crouch 8 with `piVar[5]`, air -> fall 0xf; effect 10 kept alive every frame | FAITHFUL except RH-H2 | `BelmontHeldWhip._skill_update` / `_end_hold` |
| Stroke pick vt+0x414 / draw vt+0x418 | `0x83376e38` | `li r3, 0`: wp74 anim 0 only; weapon drawn in front | FAITHFUL | `RichterAttack` (`diagonal = false`) |
| Weapon sound gate vt+0x41c | `0x83370000` | `li r3, 1`: weapon sound rec+0x2e = **27 `SE_PL_ATK_WIP`** at every lash | FAITHFUL | `CharacterAttack.weapon_se` |
| Held-ability query vt+0x428 | `0x833716b0` | ability bit 0x40 and current state == 0x2a | FAITHFUL | `BelmontHeldWhip` |
| Host weapon object / effect 10 | exe `0x8246f5c0`, `0x82450fa8`; effect 10 `0x82465518` .. `0x82465f20` | wp74 frame boxes; rope 16 links of 4 px, 4 x 4 box per link, power / 6, re-hit 0.4004 s, press SE 0x1c (whip-jonathan.md) | FAITHFUL (rope MEASURED on Jonathan) | `CharacterAttack`, `BelmontHeldWhip` |

## Findings (Opus 2026-11-16)
- **Base Vampire Killer row** (decoded `weaponset_named.json`): rec+8 = 6 (element bits 1, 2), rec+0x0c = 150, o1c / o1e = 3 / 60, o24 = 0 (no MP), o28 = 0x1cff (re-hit byte 0 = **28 f**), o2e = **27**, o36 = 28 (char ids 3, 4, 5). Flags 0x80000002 | 0x40 | 0x80 | 0x20000 = **0x800200c2**.
- **Release anim**: the held Enter stores 0xbf / 0xc0 like Jonathan's, but Richter's anim table has 0xff for both; the host anim player `0x82449c30` ignores an id that maps to 0xff (it keeps the current OPD anim and the old id), so the release shows the frozen hold pose until the idle / crouch state writes its own anim (CONFIRMED 2026-11-23: with the 0xff mapping the anim player `0x82449c30` skips the anim change, so the end time stays the hold's -1.0 and it writes the DLL's current speed into sprite `+0x20` every update; the idle / crouch Enter sets speed 1, the frozen lash clock sits at its end (restart `0x823d1f10` with `+0x6c` = the length), so the play-once anim reports its end at once and the state's shared anim-end path writes its own anim on the next update). Godot plays no recovery (`stand_recovery = -1`): the same on screen within a frame.
- **Differences from Jonathan's held whip that Godot does not make** (BelmontHeldWhip uses Jonathan's rules for every user): RH-H1 an air hold with down held starts the rope at pi/4 and uses `hand_air_down` (Richter: angle 0, hand (26, -30), anim 0xbd); RH-H2 a landing with down held ends the hold (Richter: the hold goes on, anim 0xbb). Fix list in richter.md.
- **Damage**: ATK = 3 + 57 x (sum of the 6 subweapon levels) / 54 (generic mastery over Richter's 6-id list), player ATK formula; rope links power / 6.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-16).
- [x] 2. Costs and gates: no MP; X hand; the held whip needs X held from the lash start and a lash that ran out (not a landing cut, not a hurt); Spin Kick (RB) may cut a stand / crouch lash at any frame. Built (`BelmontWhip`, `RichterArts`).
- [x] 3. Cast state: 0xbb / 0xbc / 0xbd (28 / 29 / 29 t), the shared stop / keep rules (sword-fuma.md "Cast rules"), no recovery after a lash (none stored). Built.
- [x] 4. Spawn: weapon object at the host position (24 px above the feet; crouch +16), canvas-origin wp74 (`weapon_pivot = true`); effect 10 params {16 links, angle 0, hand (26, -6) from the host = (26, -30) from the feet, crouch (26, -14)}. Built (`RichterKit`).
- [x] 5. Object state machine: lash frames follow the body anim, re-hit 28 f; rope = effect 10 (MEASURED on Jonathan, 16 links); RH-H1 / RH-H2 built 2026-11-16 (per-character switches on `BelmontHeldWhip`).
- [x] 6. Boxes: wp74 frame boxes (section copy), flags 0x800200c2, power = weapon power; rope 4 x 4 per link, power / 6; hits breakable shots (host weapon path, `CharacterAttack._apply_boxes`).
- [x] 7. Damage: ATK 3 + 57 x sum / 54, player ATK formula.
- [x] 8. Effects and draw: weapon in front of the body (vt+0x418 = 0), rope link / tip frames 0 / 1 of wp74, held pose frozen on the last lash step; no trail.
- [x] 9. Sounds: SE 27 `SE_PL_ATK_WIP` at every lash (vt+0x41c = 1), rope press SE 0x1c; lash voices: Richter's cue table (richter.md 9).
- [x] 10. Edge cases: hurt / death end the lash and the hold; landing cut ends the air lash without the hold; floor lost in the stand hold -> air hold, crouch hold -> fall; release on an unmapped recovery id (findings); per-player state in co-op.
- [x] 11. Docs: FACTS row 2026-11-16; RH-H1 / RH-H2 in richter.md.
- [x] 12. Render + test (ticked 2026-11-19, the doc's other named partial (release ids unmapped) is a step-5 gap, not render: `belmont_whips_render.gd -- out.png richter lash|held` + `belmont_whips_test`: the lash and the held rope in stand / crouch / air, both facings, looked at; the lash ends by itself, the rope frees with the player). Older text: `richter_render.gd` (body anims), `richter_char_test`, `richter_attack_fix_test` (RH-H1 / RH-H2) and `richter_attack_render.gd` (ground lash with wp74, held whip with the 16-link rope, ground and air, both facings; 2026-11-16). Open: crouch and air lash cells are not rendered (the poses need the input path).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (names 2026-12-12 Sonnet; the links-14/15 item then **cross-checked against the Xenon** 2026-12-12 Opus, M8/04; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    One: the rope press-impulse table measured for 13 links is extended with its last value for links 14..15 of Richter's 16-link rope (INFERRED, flat: 27.9 / -15.8); shipped: `BelmontHeldWhip` extends the table that way. Everything else is CONFIRMED (stroke pick `0x83376e38` = 0, flags 0x800200c2, RH-H1 / RH-H2 built; the release anim ids 0xbf / 0xc0 unmapped).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN.** Names: the lash (0x17 / 0x18 / 0x19, one stroke, no recovery) = `RichterAction_AttackStand` / `AttackSit` / `AttackAir` started by `Player::ReqMainWeaponAtk`, hit object `WeaponNormal` (see weapon-type/sword.md b); the held whip (0x2a) = `RichterAction_Chain`; rope = the host effect `PLAYER::EFFECT::Chain` (`SetUp` / `SetDown` / `SetLeft` / `SetRight` = the four press routines `0x82465cb0` / `bd8` / `e50` / `d80`; `UpdateChain` = step `0x82465880`; `CalcNormalPos` / `CalcDownPos` = lay `0x824655a0`; `SetCollision` = `0x82465f20`) = our effect 10 — one rope class for all three Belmonts, the link count is a ctor parameter. **Xenon cross-check (links 14/15):** the press routines loop over **all `+0x44` links** (16 for Richter) applying the same per-link ramp `base ± step·i` + the 4 px constraint that Jonathan's rope uses (whip-jonathan.md "Rope press routines"); so Richter's rope is the identical count-driven physics, only the link count differs. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `RichterAction_*` (Chain present) and the shared `PLAYER::EFFECT::Chain`; no new values (no data tables in the symbol index). The Xenon press routines (shared with Jonathan) were the ones that settled the links-14/15 question — no PS3-ELF Ghidra read needed.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Links 14/15: the Xenon confirms the generating physics is the **shared, count-driven** press ramp + constraint (not a 13-entry hard table), and the constraint saturates the far links (already seen at links 12/13 in the measured table), so the shipped flat extension (27.9 / -15.8) is a **faithful approximation** of the post-constraint far-link positions. It stays INFERRED on the exact px only because Richter's 16-link rope was never captured live (the shared routine is MEASURED on Jonathan's 13 links). No fix, FACTS.md unchanged. Live-gated (C.3): exact px of the 16-link rope impulse needs a live Xenia / Cheat Engine capture of Richter's rope -> M4/11 (live Xenia capture).

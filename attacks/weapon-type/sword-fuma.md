# Sword (Pulse Blade) swing

Kind: weapon-type. Used by: [Fuma](../../characters/fuma.md).
Migrated 2026-11-01 from `docs/FUMA.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
| Stance | State | Body anim | Weapon anim (wpad) |
|---|---|---|---|
| stand | 0x17 | **0x49 = OPD 20 `attack`** (5 x 3 = 15 t) | 0 `attack` |
| crouch | 0x18 | **0x4a = OPD 22 `attack down`** (15 t) | 2 `attack  down` |
| air | 0x19 | **0x4b = OPD 21 `attack jump`** (15 t), rising and falling alike | 1 `attack  jump` |
- **Stroke pick** vt+0x414 `0x836412f0`: weapon id (`r4`) == **0x90 = 144 = Pulse Blade** -> posture 1 (crouch) 2, postures 2..3 (air) 1, else 0; any
  other weapon id returns 0. No recovery anims (0xbf / 0xc0 unmapped), no held whip.
- Weapon `p_wpad.opd` (all three whip-level slots of the row name it: the list at `rec+0x78` = bytes AD AD AD FF): 15 frames, 3 anims of 5 steps x 3 t. Every
  box is an attack box (J2 rule). From the feet, facing right, stand: f0 -18,-41 20x13 (raised behind, t 0-2); f1 4,-48 17x23 (overhead front, t 3-5);
  **f2 4,-27 25x13 (front, t 6-8)**; f3 4,-18 14x20 (front low, t 9-11); f4 -18,-17 13x19 (behind low, t 12-14). The air anim repeats its first frame
  (6, 6, 7, 8, 9: boxes -18,-42 21x13 / 5,-48 16x23 / 5,-27 24x14 / 5,-20 12x22 / -18,-20 14x22); the crouch anim is frames 10..14 (-18,-34 20x13 /
  4,-40 17x21 / 4,-19 24x13 / 4,-10 14x20 / -18,-11 15x21). The sword range is short (FAQ [web]: "limited range of his katana").
- **Weapon row 144 Pulse Blade** (CONFIRMED data): type o06 = 17 (0x11, a "whip" item, FAQ: "listed under whips"), o0a 73 (flag bits 0, 3, 6), o0c 150
  (knock-back), **ATK o1c / o1e = 8 / 44**, o28 0x0fff (re-hit byte 15 f), o2e 29 (sound id, sword), o36 1024 (owner mask bit 10 = char id 11), list at
  `rec+0x78`. ATK growth over Fuma's 3 skill ids (1568..1570): as Simon (J2): **ATK = 8 + 36 x sum / 27** (CONFIRMED 2026-11-16: the mastery
  `0x82451ba8` is generic over the character's skill list, see "Findings").
- **Pulse (CONFIRMED code)**: the Update (`0x83641438`) of a kind 0 swing (`obj+0x260 == 0`, local player `+0x22c == 1`, `+0x244 == 0`) with weapon id
  `obj+0x138 == 0x90` accumulates `obj+0x348 += dt`; at the first update where the accumulator was already **>= 0.1 s** (`0x83631cb0`) it pushes **once**
  `(0x90, kind 1, whip level obj+0x2f0, 0)` into the host request list (`0x8364cca0`, 0x2c bytes per entry) and sets `obj+0x34c`. The host turns that into
  the `hadouken` shot object (section 3). Any other weapon in the X hand swings without pulses.
- **Whip level** (as Simon, characters/simon.md 2): for char ids 10 / 11 with vt+0x3ac > 1 the host (`0x8244d4e8`, `0x8245d320`, `0x823cace0`) sums Fuma's skill-id
  levels (each capped 9; 3 ids -> max 27): **sum < 20 -> level 0, 20 <= sum < 27 -> 1, sum 27 -> 2**; the level goes to the DLL (`obj+0x2f0`) and **is the
  number of extra pulses** (pulse count = level + 1). All three weapon sets are `wpad`, so the level changes only the pulses.

## Routines table (checklist step 1, Opus 2026-11-16)
Read from `re/dllFuma_decompiled.c` and the DLL image (`tools/xex_extract.mjs` of `dllFuma.dll`, base 0x83630000). The state objects are 0x17 stand (vtable `0x83632d10`), 0x18 crouch (`0x83632d28`), 0x19 air (`0x83632d40`); the common helpers are the shared Belmont attack-state code (same code and values as Simon's / Jonathan's, fuma.md 6), so the cast rules are the ones read for Jonathan in [shared/subweapon-shot.md](../shared/subweapon-shot.md) 1 and [whip-jonathan.md](whip-jonathan.md).
| Routine | Address | What it does | Status | Godot |
|---|---|---|---|---|
| 0x17 Enter | `0x83641358` | common Enter `0x8364bfa0` (below); request kind (`+0x260`) 0 -> body anim **0x49** (OPD 20), sword timer `obj+0x348` = 0, pulse flag `obj+0x34c` = 0; kinds 2..5 -> subweapon throw (fuma.md 2); kind 6 -> idle | FAITHFUL | `FumaAttack._on_swing_start`, `BelmontWhip` |
| common stand Enter | `0x8364bfa0` | voice roll (`0x8364bd28`: index rand >> 3 & 3 -> variant 1..4, `+0x28d` = 1; silent: no voice bank); **vx, vy, ax, ay = 0 unless the previous state was the back-dash 6**; weapon swing id `+0x248` = 0x49 (kind 0) | FAITHFUL | `CharacterAttack` (ground swing stops) |
| 0x17 Update | `0x83641438` | common stand Update `0x8364c148`: velocity toward the facing zeroed (`0x8364c928`), floor gone -> fall 0xf (`0x8364c8b0`), back-dash input -> 6 unless the swing came out of a back-dash (`0x8364d008`), skill command (`0x8364d600`, Fuma has none), a queued request (`+0x25c != 6`) restarts 0x17, anim end (`+0x244 == 0`) -> the end handler `0x8364bdf0` (hurt check `0x8364c760` first). Then the **pulse**: kind 0, local player (`+0x22c == 1`), weapon `obj+0x138 == 0x90`, `obj+0x34c` clear: `obj+0x348 += dt`; at the first update where it was already >= **0.1 s** (`0x83631cb0`) push `(0x90, 1, level obj+0x2f0, 0)` and set `obj+0x34c` | FAITHFUL | `FumaAttack._physics_process` / `fire_pulses` |
| 0x17 exit | `0x83641510` | (vtable slot 2) | FAITHFUL (shared) | - |
| 0x18 Enter | `0x83641518` | common crouch Enter `0x8364c2f0` (always vx, vy, ax, ay = 0, posture 1); kind 0 -> anim **0x4a** (OPD 22), timer / flag reset; kinds 2..5 -> state rewritten to 0x17 and 0x17's Enter run (crouch throw stands up) | FAITHFUL | `BelmontWhip` crouch, `FumaSubweapons._request` |
| 0x18 Update | `0x83641668` | common crouch Update `0x8364c488` (floor gone -> fall, queued request restarts 0x18, anim end -> end handler) + the same pulse block | FAITHFUL | same |
| 0x19 Enter | `0x83641738` | common air Enter `0x8364c600` (no velocity change: jump physics and air control go on); kind 0 -> anim **0x4b** (OPD 21) rising and falling alike | FAITHFUL | `BelmontWhip` air (`air_rise_anim = air_fall_anim = 0x4b`) |
| 0x19 Update | `0x83641810` | end handler `0x8364bdf0` (hurt check, weapon phase `+0x264` 1 -> 2, weapon offset `+0x268 / +0x26c` mirrored by the facing) + the pulse block | FAITHFUL | `CharacterAttack` air swing |
| Stroke pick vt+0x414 | `0x836412f0` | weapon 0x90 only: crouch 2, air 1, else 0 | FAITHFUL | `FumaAttack.stroke_for` |
| Weapon sound gate vt+0x41c | `0x83648fa0` | `li r3, 1`: the weapon sound rec+0x2e (**29 = `SE_PL_ATK_SWORD`**) plays at every swing | FAITHFUL | `CharacterAttack.weapon_se` |
| Art / cast voice vt+0x45c | `0x83649da8` | `li r3, 0` | FAITHFUL | none |
| Host weapon object | exe `0x8246f5c0`, `0x82450fa8`, power `0x824519c8` | weapon sprite `wpad` at the feet, frame boxes, flags from rec+8 / rec+0x0c, re-hit rec+0x28 byte 0 | FAITHFUL (shared) | `CharacterAttack` |
| Pulse shot | `hadouken` | [cast-object/hadouken.md](../cast-object/hadouken.md) | see there | `FumaPulse` |

## Findings (Opus 2026-11-16)
- **Row 144 (decoded `weaponset_dlc_named.json`)**: o06 17, rec+8 = **73** (element bits 0, 3, 6), rec+0x0c = **150**, o1c / o1e = 8 / 44, **o24 = 0 (no MP)**, o28 = 0x0fff (re-hit byte 0 = **15 f** = 0.2502 s), o2e = **29**, o36 = 1024.
- **Sword hit flags** (host weapon builder `0x82450fa8`, table `0x821ca1e4`; FACTS "Weapon rec+8 bits"): 0x80000002 | 0x20 | 0x100 | 0x800 | **0x20000** (rec+0x0c != 0) = 0x80020922. The pulse is a category-10 shot built by `0x82533088`, where only a **negative** knock ORs 0x20000: the pulse (and its children, which copy the parent's flags) carries **0x80000922 without 0x20000** (Godot gives the pulses the sword's `flags`: fix FU-F1 in fuma.md).
- **Damage**: weapon ATK = o1c + (o1e - o1c) x mastery, mastery `0x82451ba8` = sum of min(level, 9) over the character's skill list / (count x 9) (generic host code over the record's list, FACTS "Shot damage function"): Fuma's 3 subweapon ids -> **ATK = 8 + 36 x sum / 27** (CONFIRMED; was INFERRED), then the player ATK formula `w + (w/64 + 0.25) x STR` (COMBAT.md 1).
- **Cast rules**: stand swing stops him (velocities 0) unless it came out of a back-dash (the back-dash slide keeps running, the velocity toward the facing is zeroed every frame); crouch swing always stops; air swing keeps the jump arc and air control. Cancels: back-dash (not when the swing came from one), a queued new request (X again or B), floor lost -> fall, hurt (hurt check `0x8364c760` in the end handler). No recovery anim (0xbf / 0xc0 unmapped), no held state. 15 t per swing (5 steps x 3 t).
- **Breakable shots (rule 9 side, player attack)**: the sword is the host weapon object: its boxes hit any bit-8 region, so it breaks breakable enemy shots like every weapon (`CharacterAttack._apply_boxes` walks `stage.bones`).
- **fuma.md "hit-effect variant" corrected**: host `0x823784c8` is the co-op **grave** object (look 2 every 13th grave or for character id 0xb, COOP.md "Grave object"), not a hit effect; the Fuma sword has no effect object of its own.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-16).
- [x] 2. Costs and gates: no MP (o24 0); X hand weapon row 144 only for the pulses and the strokes; swing from stand / crouch / air; whip level from the 3 subweapon levels (sum < 20 -> 0, 20..26 -> 1, 27 -> 2) = extra pulses. Built (`FumaAttack.level_for`), tested (`fuma_test`).
- [x] 3. Cast state: anims 0x49 / 0x4a / 0x4b (15 t), stop / keep rules, cancels (findings). Built (`BelmontWhip` with Fuma's anims, no recovery).
- [x] 4. Spawn: the host weapon object at the feet (no pivot, no offset: `weapon_pivot = false`, crouch offset 0); pulse parent at the body-rect middle (hadouken.md).
- [x] 5. Object state machine: the weapon frames follow the body anim (5 steps x 3 t); re-hit 15 f (rec+0x28 byte 0); pulse push once at >= 0.1 s.
- [x] 6. Boxes: `wpad` frame boxes per step (section copy), flags 0x80020922, power = weapon power; hits breakable shots (host weapon path). Pulse flags without 0x20000 = fix FU-F1 (hadouken.md).
- [x] 7. Damage: ATK 8 + 36 x sum / 27 (CONFIRMED generic mastery), player ATK formula; pulses 1/3 each.
- [x] 8. Effects and draw: weapon sprite `wpad` (all three level slots name `wpad`) in front of the body, mirrored with the facing; no trail, no effect object (DLL queues none; `0x823784c8` is the grave, not a hit effect).
- [x] 9. Sounds: SE 29 `SE_PL_ATK_SWORD` at every swing (vt+0x41c = 1, built `weapon_se`); attack voice roll 1..4 is silent (no voice bank).
- [x] 10. Edge cases: hurt / death end the swing (hurt check in the end handler); a landing ends the air swing (shared overlay exit); the pulse is pushed only by the local player (`+0x22c == 1`; remote copies get the shot from the net); co-op per-player state.
- [x] 11. Docs: FACTS rows 2026-11-16 (Fuma sword flags / SE / ATK); no INFERRED value left in this doc.
- [x] 12. Render + test (ticked 2026-11-19: `fuma_render.gd -- out.png sword` renders a real X swing in stand / crouch / air, both facings, looked at: `wpad` sits at the feet in every stance, mirrored by the facing, FU-W1; the "without wpad" gap named below is closed). Older text: `fuma_test` covers the stroke pick, anim map, pulse timing / count / damage; pulses and their end rules: `fuma_shots_test` / `fuma_shots_render` (2026-11-16); open: `fuma_render.gd` still shows the body anims without the `wpad` weapon sprite. **Placement read 2026-11-17**: the stand / crouch / air Enters (`0x83641358` / `0x83641518` / `0x83641738`) write the state's weapon offset `+0x28` (passed to the host `+0x26c`) = `0x83631c94` = **0.0 in every stance** (as Julius, whip-julius.md "Weapon offset 0"), so the host weapon object draws `wpad` at the player feet with no offset, mirrored by the facing, frame by frame with the body (shared host weapon object `0x8246f5c0`, FAITHFUL in `CharacterAttack`): build the render through the real swing (fix 6b).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag ("no INFERRED value left in this doc"). The "without wpad" render gap is named in the doc as a render limitation, not an inferred value.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Fuma's swing = `FumaAction_AttackStand` / `AttackSit` / `AttackAir` via `Player::ReqMainWeaponAtk` -> `WeaponNormal` (shared swing, [shared/weapon-swing.md](../shared/weapon-swing.md)). The Pulse Blade shot = `Shot_Dll_FChadouken` (its own cast-object doc, [cast-object/hadouken.md](../cast-object/hadouken.md)), a DLL shot. Rows Xenon-CONFIRMED (flags 0x80020922, ATK 8..44, re-hit 15 f). No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `Shot_Dll_FChadouken` names the pulse (our `hadouken`); no PS3 data tables.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item; FACTS.md unchanged.

# Staff (weapon type 15): Yoko's staff swing

Kind: weapon-type. Used by: [Yoko](../../characters/yoko.md). The generic moving weapon class `0x824c85c0` that weapon type 15 builds is also the object of Charlotte's [Nightmare](../spell/nightmare.md).
Migrated 2026-11-01 from `docs/YOKO.md`: facts copied verbatim, tags kept.

## Facts (verbatim)
- **Staff wind-up box**: the host box pass `0x8244a450` is generic. The same path already makes weaponless body-frame box 1 hurt for Fuma's spin, Jonathan's Danger Knee and Uppercut (FACTS) with no per-frame or per-anim gate, and Yoko's attack-info function is the shared one. So the rule "box 1 of every swing
  frame hurts, wind-up included" is CONFIRMED by identity of the path; only the look in play (V) is left.

## Section copy (verbatim)
| Stance | State | Swing anim (DLL id -> OPD) | Recovery |
|---|---|---|---|
| stand | 0x17 | **0x49 -> OPD 14** (14 steps, **31 t**) | **0x4d -> OPD 15** (9 steps, 44 t) |
| crouch | 0x18 | **0x4a -> OPD 16** (6 steps, 26 t) | **0x4e -> OPD 17** (5 steps, 49 t) |
| air | 0x19 | **0x4b -> OPD 18** (14 steps, 31 t) | none |
- Unlike Maria, **kind 0 pushes no host object**: the Enter only sets the anim (and, for stand / crouch, the recovery id, so the Exit goes to idle / crouch idle with that anim first, ATTACK_AND_CANDLES.md 1d).
  The swing is a plain melee with the hit boxes carried by her own OPD frames.
- **Hit boxes (CONFIRMED rule, traced 2026-10-29)**: the host player box pass `0x8244a450` reads **only boxes 0 and 1** of a player frame; box 0 = body, **box 1 = the attack box**, registered with
  the DLL's attack info (PLAYER_PHYSICS.md "Hitboxes"; the DLL's vt+0x3e4 `0x83404030` is the shared attack-info function, Yoko's copy is identical to the other DLLs: it adds nothing for her anims and has
  no anim-id filter like Fuma's 0x20). Her swing frames have exactly one extra box, so it is box 1 and it is live on **every frame that has one, the wind-up included** (the same rule as Julius / Richter / Fuma,
  J2). From the feet, facing right, stand OPD 14: t 2-10 (frames 52-55, the staff raised behind / over the head) **-12, -60, 20x20**; t 11-14 (frame 75, the strike) **12, -62, 36x44**; t 15 (frame 76) none;
  t 16-28 (frames 77-79, the follow-through) **24, -26, 12x12**. Air OPD 18: the same until t 10, strike (frame 56) 12, -62 36x44, then **22..24, -28..-26, 16..18 squares**. Crouch OPD 16: t 0-3 body only,
  t 4-7 (frame 63) **8, -33, 20x33**, t 8-20 (frame 64) **8, -34, 21x21**. The registration of box 1 for a frame without a weapon object is the generic host path (settled by identity with Fuma / Danger Knee / Uppercut, 3c), so the wind-up box is live.
- **Staff host class `0x824c85c0` (traced 2026-10-29): not part of the swing.** Weapon type 15 builds a generic *moving* weapon object (loads resource `0x2c`, a two-state mover: a 1 s ramp then a fixed
  velocity, sound `0x94`), not a melee arc; the DLL pushes nothing for kind 0 (above), so the staff swing never creates it. The Belnades Staff is melee through her own frame box 1; ATK from the row.
- **Weapon row 113 Belnades Staff** (weaponset, global id 164; CONFIRMED data): item type **o06 = 15** (host weapon-class switch `0x82488ae8` case 0xf -> `Function_824c85c0`, 0x19c bytes, vtable `0x821ebc18`,
  update `0x824c8768`: a generic skill-attack-style object built from a (category 0, id 0xf) pair; not traced), flags o0a 2, o0c 100, **ATK o1c / o1e = 1 / 60**, o28 = 0x1cff (first byte **28 f** re-hit, as the Vampire Killer),
  o2c 117, sound o2e 29 (the sword sound, as Fuma's), **o36 = 128 = owner mask bit 7 = char id 8**. The weapon-sprite list for char 8 is empty (all FF): **no weapon sprite**, the staff is part of her body frames.
  ATK growth: the shared host mastery code (COMBAT.md).

## Routines table (checklist step 1, Opus 2026-11-15)
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| DLL 0x17 / 0x18 / 0x19 Enter, kind 0 | dllYoko stand / crouch / air Enters (characters/yoko.md 2) | anims 0x49 / 0x4a / 0x4b with recoveries 0x4d / 0x4e; **pushes no host object** | FAITHFUL | `YokoKit` attack |
| host player box pass | exe `0x8244a450` | boxes 0 and 1 of the current body frame; box 1 = attack box with the DLL attack info vt+0x3e4 (`0x83404030`, the shared one) on every frame that has it (wind-up included) | FAITHFUL | `CharacterAttack` body boxes |
| weapon class `0x824c85c0` (type 15) | exe | a moving weapon object; never created by the staff swing (no push) | N/A | - |
| weapon sound gate vt+0x41c | dllYoko | Yoko never plays the weapon sound (FACTS "Weapon sound rec+0x2e") | FAITHFUL | - |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: MP 0; X; stand / crouch / air; shared cancels; built.
- [x] 3. Cast state: anims and recoveries above, 31 / 26 / 31 t; built.
- [x] 4. Spawn: none (body frame boxes).
- [x] 5. Object state machine: none.
- [x] 6. Boxes: box 1 of every swing frame (table in "Section copy"), re-hit o28 byte 0 = 28 f; breakable shots through `CharacterAttack._apply_boxes` (walks `stage.bones`); built.
- [x] 7. Damage: weapon ATK 1 / 60 with the shared mastery (COMBAT.md); built.
- [x] 8. Effects and draw: no weapon sprite (staff drawn in her body frames); no effects.
- [x] 9. Sounds: no weapon sound (vt+0x41c false for Yoko); attack voice = shared roll; built.
- [x] 10. Edge cases: shared swing cancels (hurt, back-dash, landing).
- [x] 11. Docs: FACTS staff lines present.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- yoko` (staff swing, Holy Flames, Blue Splash, Holy Lightning: level 5, both facings, hit dummy, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at; the dummy was hit by every attack) + `maria_yoko_attacks_free_test.gd -- yoko` (level 1 / 9 / air, caster removed mid-flight: nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open as a tag: no INFERRED / INFERRED / GAP tag in this doc. Shipped: the staff swing is a plain melee with the hit boxes in Yoko's own body frames (box 1, CONFIRMED by identity with the shared host box pass `0x8244a450`; only the look in play is left to V). The host class `0x824c85c0` (weapon type 15, moving weapon object) is marked "not traced" but is never created by the swing (N/A, nothing shipped for it).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `YokoAction_AttackStand` / `AttackSit` / `AttackAir` started by `Player::ReqMainWeaponAtk` (see weapon-type/sword.md b); no `WeaponNormal` push for kind 0 matches the doc ("kind 0 pushes no host object": the box is Yoko's own frame box 1). PS3 has no per-type class: the weapon type is the enum `PLAYER::WEAPON::TYPE` plus data accessors (`PLAYER::Manager::GetNormalWeaponAttack` / `GetNormalWeaponAttackParam`, `Player::GetWeaponAnimeLimit` / `GetWeaponStiffType` / `GetWeaponOffset`). Yoko has only those three attack actions plus `YokoAction_Sliding` in PS3 (no staff-specific class). The type-15 moving weapon object (exe `0x824c85c0`, also Charlotte's Nightmare) has no `Nightmare` / staff name in the PS3 index; the nearest names are the equip-weapon factory `ShotCreate::CreateEquipWeapon` / `ShotPreload::PreloadEquipWeapon` (name match only, INFERRED, not needed for the swing). Data row (113 Belnades Staff) Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `YokoAction_*`, the accessors above, `ShotCreate::CreateEquipWeapon` (candidate twin of the exe weapon-class switch `0x82488ae8`); no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED value here. The untraced type-15 object `0x824c85c0` stays unread (never created by the swing; a Ghidra read of `ShotCreate::CreateEquipWeapon` in the PS3 ELF could name its states, not needed for the staff swing); FACTS.md unchanged.

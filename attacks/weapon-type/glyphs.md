# Glyphs (weapon type 19): weapon states 0x17 / 0x18 / 0x19

Kind: weapon-type. Used by: [Shanoa](../../characters/shanoa.md).
Migrated 2026-11-01 from `docs/SHANOA.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
These are the shared attack states for every request kind, not glyph-only. Request kind `obj+0x260`: 0 = X hand, 1 = Y hand, 2..5 = the B slots (glyphs). `obj+0x138` = weapon row.
| Kind | Group | Stand / crouch / air anim (OPD) | Recovery stand / crouch | Weapon sprite offset (x, y) |
|---|---|---|---|---|
| 0 | rows 0xf (Confodere), 0x79 | 0x6d / 0x6e / 0x6f (92 / 94 / 96, 25 t) | 0x71 / 0x72 (93 / 95, 12 / 16 t) | stand, air (0, 0); crouch (0, 16) |
| 1 | rows 0xf, 0x79 | 0x73 / 0x74 / 0x75 (97 / 99 / 101, 25 t) | 0x77 / 0x78 (98 / 100) | stand, air (-11, 2); crouch (-11, 18) |
| 0 / 1 | row 0x86 (Pneuma) | 0x55 / 0x56 / 0x57 and 0x5b / 0x5c / 0x5d (41 t) | none | (0, 0), crouch (0, 16) |
| 0 / 1 | other rows (Lapiste 0x85) | 0x49 / 0x4a / 0x4b and 0x4f / 0x50 / 0x51 (38 t) | none | (0, 0), crouch (0, 16) |
| 2..5 | glyph cast | 0x49 stand (OPD 38, 38 t), 0x4b air (OPD 42, 36 t); the crouch Enter rewrites itself to the stand state | none | - |
- Rows 0x85 / 0x86 / 0x89 / 0x8a also push a host cast `Function_8325AC90(weapon, 1, a, 0)` (queue type 1 -> factory case 10 = `Function_8248A0E0(row, ...)`, CONFIRMED by the type table, section 3a): **0x85 Lapiste -> object
  `0x8253a900`, 0x86 Pneuma -> `0x825373d8`** (section 3b, built); **0x89 and 0x8a (Dextro / Sinestro Custos) have no case in `0x8248a0e0` (it returns 0), so `0x82487ef8` builds them from the DLC shot DLL registry**: [glyph/custos.md](../glyph/custos.md) (corrected 2026-12-24; the old "no host object, Shanoa cannot equip them" was wrong: `o36` = 32 is Shanoa). Built 2026-12-24 (`ShanoaCustos`) (CU-B1).
- The offset: `obj+0x268 = +-overlay+0x24` (sign by facing), `obj+0x26c = overlay+0x28` (ATTACK_AND_CANDLES.md 1d); the Enters write +0x28 = 16 (crouch), 18 (Y-hand rapier crouch), +0x24 = -11 and +0x28 = 2
  (Y-hand rapier stand / air). **(+0x24, +0x28) = (x, y), CONFIRMED (Opus pass 5, 2026-11-22)**: the host weapon spawn `0x82450fa8` reads DLL vt+0x3d4 (`0x830a62e0`: r4 <- `+0x268`, r5 <- `+0x26c`) into `sp+0x54 / 0x58` and the player position `+0x8d4 / +0x8d8`, builds the lane pairs (px, py) at `sp+0x68` and (`+0x268`, `+0x26c`) at `sp+0x70` (projx decompile: `sp+0x70` = the r4 value, `sp+0x74` = the r5 value) and stores them as 8-byte pairs into the weapon object: `+0x48` = (px, py), `+0x50` = (`+0x268`, `+0x26c`) (listing `0x82451400..0x8245140c`); so `+0x268` (= +-`+0x24` by facing) sits in the x lane beside the player x and `+0x26c` (`+0x28`) in the y lane. A Y-hand rapier is drawn 11 px behind and 2 px down (as built; no fix needed).
- The lash updates also test Magnes (section 1) every frame: pressing RB with a hook in reach turns a swing into the pull.
- Weapon OPD: `weaponset` rec+0x4c + 4 x 6 = `o64:o66`; Confodere -> byte 0x0b -> `wp/rap0b` (one anim `Sattack`, 17 t, one box 56 x 8). Lapiste / Pneuma / Bare Knuckles list none.
- Equippable by Shanoa (`o36` bit 5): Confodere (15, ATK 2..40), Bare Knuckles (121), Lapiste (133, 6..55), Pneuma (134, 3..23), and from DLC pack 04 Dextro / Sinestro Custos (137 / 138, 9..54).
- Weapon ATK growth: skill kind 2 with the 4 glyph ids 2061..2064 (`player_default.def`): `ATK = min + (max - min) x (sum of the four glyph levels) / 36` (COMBAT.md; the level is
  the use-counter level, section 4), then `w + (w / 64 + 0.25) x STR`.

## Routines table (checklist step 1, Opus 2026-11-15)
dllShanoa states 0x17 / 0x18 / 0x19 (characters/shanoa.md "Routines table"): one table row per request kind above; the push `Function_8325AC90` at the Enter for rows 0x85 / 0x86 (case 10) and the glyph casts (type 6, case 3). Status FAITHFUL (built `ShanoaAttack` / `ShanoaGlyphs`); the Magnes latch is tried from these Updates (magnes.md).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: weapon MP 0, glyph MP o24; slot mask 0x4fff; built.
- [x] 3. Cast state: anims / recoveries / offsets in the table; built.
- [x] 4. Spawn: Confodere = the rap0b weapon sprite (one box 56 x 8), Lapiste / Pneuma = objects (their docs).
- [x] 5. Object state machine: none for the rapier.
- [x] 6. Boxes: rapier frame box through `CharacterAttack` (breakable shots via `stage.bones`); built.
- [x] 7. Damage: weapon ATK with the glyph mastery `/ 36`; built.
- [x] 8. Effects and draw: weapon sprite offsets per hand; built.
- [x] 9. Sounds: weapon sound o2e 29 (vt+0x41c false for rows 0x79 / 0x85 / 0x86 / 0x89 / 0x8a, FACTS); built.
- [x] 10. Edge cases: shared swing cancels; Magnes from the lash updates.
- [x] 11. Docs: present.
- [x] 12. Render + test (Sonnet 2026-11-19): `maria_yoko_attacks_render.gd -- shanoa` (the X-hand Confodere swing stand / crouch / air, both facings, dummy 40 px ahead hit in stand and crouch, none in the air from a floor dummy 40 px below; leftover nodes after 8 s = 0, looked at) + `maria_yoko_attacks_free_test.gd -- shanoa` (accepted, caster removed: nothing left). Glyph spell objects have their own tests (`shanoa_fx_test`, `shanoa_test`).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag. Rows 0x89 / 0x8a: corrected 2026-12-24, DLL objects that Shanoa can use, not built ([glyph/custos.md](../glyph/custos.md) CU-B1).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN for the shared cast.** Shanoa's weapon states are `ShanoaAction_AttackStand` / `AttackSit` / `AttackAir` (our 0x17 / 0x18 / 0x19) via `Player::ReqMainWeaponAtk`. The Confodere hit object matches `Shot_WpRapier` (`Initialize`, `UpdateSerial` / `UpdateParallel`, `PostUpdate`, `SetAttackCollision`, `Draw`) by name (INFERRED until the Xenon `wp/rap0b` routine is read against it, Xenon box 56 x 8 CONFIRMED). See the glyph audits for the DLL glyphs `Shot_Dll_Glyph{Globus,Acerbatus,Luminatio,DextroCustos,SinestroCustos}` and `PLAYER::GlyphSet`. The two host weapon shots are [Lapiste](../glyph/lapiste.md) (`ShotRockPunch`) and [Pneuma](../glyph/pneuma.md) (`ShotRepuken`). The latter's merge discrepancy is tracked under PS3-pneuma-1.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    The EBOOT constructors at `0x006a7924 / 0x006a8194` call `CShot_PlayerShot` with category 10 and weapon ids `0x85 / 0x86`, matching Xenon `0x8253a900 / 0x825373d8` and the slot maps in the two shot audits.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    The two host shot names are CONFIRMED in FACTS.md. `Shot_WpRapier` remains an INFERRED name. No value depends on it. Name-only pairing, no value depends; INFERRED name retained, closed for C.3 (M8/05).

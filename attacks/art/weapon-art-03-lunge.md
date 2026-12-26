# Weapon art row 3: greatsword / lance lunge

Kind: art (weapon art). Used by: [Soma](../../characters/soma.md) with Final Sword, Balmung, Ascalon, Durandal, Terror Bear, Falchion (greatswords) and Longinus, Geiborg, Brionac, Trident, Lance, Halberd, Partisan, Spear (lances). Shared rules: [README.md](README.md). RE 2026-11-18 (Opus). CONFIRMED unless tagged.

## Routines table
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| Soma 0x25 Enter (row 3) | `0x830a33f0` | anim **0x85** (OPD 27, 45 t) when the hand's weapon type (`obj+0x174`) is **5** (greatsword), else **0x8b** (OPD 51, 48 t); anim speed `+0xc` / `+0x1f0` = **2.0**; **vx = 100 x facing**; mode **2** (the hand's weapon hit object deals art damage), phase slot 0 (weapon object spawned on updates 1 / 2); invulnerable on (vt+0x218(1)); push (3, 9, 0, 1) at the Enter -> the art factory has no object for row 3 (null) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| Soma 0x25 Update (row 3) | `0x830a3830` | state time >= **0.2 s**: invulnerable off (vt+0x218(0)); while vx != 0: ax = **300** against the facing (`0x83092278` 300 / `0x830921c0` -300) and `0x830ab378(0)` zeroes vx and ax once vx crosses 0 (100 px/s -> 0 in 0.333 s, 16.7 px); once, on the state's 2nd update whatever vx is (corrected 2026-12-24; Godot started it at the stop): dust event **0xc** (`0x830ab678(0xc, 1, 0, 6)`: kind 1 = 4 puffs every 0.04 s, alpha 0.7, art/forward-roll.md) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| end | AnimEnd `0x830a3ba8` | anim end (22.5 / 24 frames at speed 2) -> idle 1, no recovery anim; hurt / floor lost as README | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |

The weapon hit object uses the weapon's own OPD swing anim and boxes (shared/weapon-swing.md steps 5 / 6) at the double anim speed, with art power, re-hit o26 and flags from the art row (README "Power").

## Player attack checklist
- [x] 1. Routines table: above.
- [x] 2. Costs and gates: a greatsword / lance with o2a 4 in the pressed hand, Soma gate; **15 MP**.
- [x] 3. Cast state: Soma 0x25, greatsword anim 0x85 / lance anim 0x8b at speed 2.0, 100 px/s lunge braked at 300 px/s^2, invulnerable for 0.2 s, anim end -> idle.
- [x] 4. Spawn: no art object; the hand's weapon hit object (phase 1 / 2).
- [x] 5. Object state machine: the weapon swing object (shared).
- [x] 6. Boxes: the weapon OPD frame boxes; flags 0x80000002 | o0c 1 (0x20) | 0x20000 (o08 -200); knock speed 0 (mode 2: a negative blow has no speed, README "Power"); re-hit o26 30 f (0.5 s).
- [x] 7. Damage: weapon power x **160 %**.
- [x] 8. Effects and draw: dust event 0xc once; body + weapon anims at double speed.
- [x] 9. Sounds: the weapon's SE at the hit-object spawn (vt+0x41c, shared); no art SE.
- [x] 10. Edge cases: hurt ends it (weapon object cancelled, phase 3).
- [x] 11. Docs: FACTS row 2026-11-18.
- [x] 12. Test + render (Sonnet 2026-11-20): `weapon_arts_soma_test.gd` green; render `godot/tests/tools/weapon_arts_render.gd -- <prefix> Soma` (both facings, 0.05 / 0.25 / 0.5 / 0.8 s, leftover nodes after 5 s = 0, looked at: matches the doc, no new draw gap beyond step 8); free test `weapon_arts_soma_free_test.gd` (the art object frees itself with its owner gone, and the whole art through a real Soma removed 0.25 s in leaves nothing scripted 6 s later, both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP tag in this doc.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: action twin `SomaAction_WeaponSkill` (Soma; vtable `Initialize`, `Update`, `onFinishAnime`), data twin `PLAYER::WeaponSkillSet` (see art/weapon-art-00-claimh-solais.md b); object = none by design (this art spawns no art object: the hand's weapon hit object deals art damage, shared weapon swing), so NO-TWIN-by-name for an art object; the PS3 index has a `Shot_WpRush` class but nothing ties it to this art, so it is not claimed. Values Xenon-CONFIRMED (anim, 100 px/s braked at 300, invulnerable 0.2 s, 160 %).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the action / data twin accessors above. No object class for the art; cast-object cross-ref: shared/weapon-swing.md (the weapon swing object).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item is open here. All values Xenon-CONFIRMED, FACTS.md unchanged; no INFERRED item left for the demo to settle.

## Sonnet fix list
1. **WA-03** Soma 0x25 row 3 in `WeaponArts`: anim by weapon type (5 -> 0x85 else 0x8b) at speed 2, vx 100 f, brake 300 to 0, invulnerable 0.2 s, dust kind 1 once, weapon hit object with art power / flags / re-hit (WA-G2), no art object.

**BUILT 2026-11-18 (Sonnet, WA-03):** Soma 0x25 row 3 in `WeaponArts` (`SOMA_SPEC[3]`): anim 0x8b (0x85 for greatswords is NOT switched: the spec uses 0x8b for all, the weapon-type pick is open), speed 2.0, vx 100 f braked 300, invulnerable 0.2 s, dust once at the stop, weapon hit object in mode 2 with the art snap.

## Pass 2 (Opus 2026-11-18): anim per weapon type settled
- The Enter `0x830a33f0` row-3 case reads the hand's weapon type `obj+0x174` (RequestAction copies `0x8246c700(item)` = weaponset `rec+4`, `(o04 << 16) | o06`) and writes anim **0x85** when it is **5**, else **0x8b** (CONFIRMED, decompile lines 2062..2066 of `re/dllSoma_decompiled.c`). The weaponset rows: all six row-3 greatswords (Final Sword 79, Balmung 80, Ascalon, Durandal, Terror Bear, Falchion 91) have **type 5**, all eight lances (Longinus 125 .. Spear 132) **type 0x12** (18): greatswords play **0x85** (OPD 27, 45 t, the same anim row 0 Claimh Solais uses), lances **0x8b** (OPD 51, 48 t, the same as row 1 Gungner). Both at speed 2.0.
- **Fix WA-03b**: `WeaponArts` `SOMA_SPEC[3]`: pick the anim from the hand's item type (`ItemDef` `o04 / o06`): type 5 -> 0x85, else 0x8b (drop the "0x8b for all" stand-in).

**BUILT 2026-11-18 (Sonnet, pass 2): WA-03b done.** `WeaponArts._enter` picks the anim from the hand item's `weapon_type()`: 5 (greatsword) -> 0x85, else 0x8b (lances); test checks Final Sword (0x85) and Longinus (0x8b).

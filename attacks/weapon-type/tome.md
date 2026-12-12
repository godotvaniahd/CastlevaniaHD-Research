# Tome (weapon type 16): Charlotte's book swing

Kind: weapon-type. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| attack | exe routines | Godot | status |
|---|---|---|---|
| Book swing (X) | DLL Enters `0x831c16a0` / `0x831c17c8` / `0x831c1920` (kind 0), voice pick `0x831c15f8`; host weapon object `0x82450fa8` | `CharlotteAttack` | F; book OPD set rule I (Simon's 3-set rule), voice N |

## Section copy (verbatim)
Same shared attack states as Shanoa (characters/shanoa.md 2): request kind `obj+0x260` 0 = X hand, 2..5 = spells.
- Kind 0, Enters `0x831c16a0` (stand 0x17): anim **0x49 -> OPD 29** (13 steps, 36 t) with recovery **0x4d -> 30**; `0x831c17c8` (crouch 0x18): **0x4a -> 31** (31 t), recovery **0x4e -> 32**;
  `0x831c1920` (air 0x19): **0x4b -> 33**, no recovery. Kind 1 (Y) is not handled (her slot 1 is disabled, slot mask 0x4ffc, EQUIP_RULES.md 6). Kind 6 is skipped.
- The 0x18 Enter stores **20.0** in the state field `+0x28` (stand and air store 0.0): the crouch weapon / box y offset (Shanoa writes 16, Jonathan 16). **Unit CONFIRMED 2026-11-27: pixels**: the host weapon update `0x82450fa8` stores the player position (`+0x8d4 / +0x8d8`) at the weapon object's `+0x48 / +0x4c` and DLL vt+0x3d4 (`+0x268`, `+0x26c` = this `+0x28`) at `+0x50 / +0x54` (listing `0x82451400..0x8245140c`, two `std`, no vector add), and the equip-slot update `0x8245a1e8` calls `0x8246c288`, which sets each child part object's position `+0x2c / +0x30` = (`+0x48` + `+0x50`, `+0x4c` + `+0x54`) with scalar float adds: the book and its frame boxes sit **20 px lower** while crouching. Godot `CharlotteAttack.weapon_offset_y()` = 20 in state 0x18: as the exe.
  This is the "20" of CHARACTER_PHYSICS.md 5 - not a spell charge. Kinds 2..5 in the crouch Enter rewrite themselves to the stand state 0x17 (as Shanoa).
- `Function_831C15F8` returns 0x49 or 0x4a by a coin flip (`rand % 100 < 50`), used for the attack voice / cue pick (not built). **Corrected 2026-11-18:** it is DLL vt+0x464, which the exe calls only from the Bound Spells absorb (`0x8244b838` -> `0x82453960` = play voice variant through the cue table): variants 0x49 / 0x4a = **`VX_CHA_ETC4` / `VX_CHA_ETC5`** (cue table `0x831b2bf0`), the absorb voice, not a book voice (bound-spells.md, BS-V1). The book swing itself picks no voice in the DLL.
- **Book weapon** = weaponset row 122 `Book of Binding` (global id 173): ATK `o1c` 3 / `o1e` 60, `o36` = 64 (Charlotte only), `o0a` 16385 has bit 14 set: an air swing is cut at landing (shared rule). Weapon sprite
  list at `rec+0x4c + 4 x 7` = bytes **0x79, 0x76, 0xa0** = three sets `wp79 / wp76 / wpa0` (identical structure: one 10-step anim, frames 0..7). The set index follows the host rule for a 3-set weapon
  (Simon's whip: sum of skill levels < 20 -> set 0, all at 9 -> set 2, else 1, characters/simon.md 2; **CONFIRMED for the book 2026-11-18**: the host pick `0x8244d4e8` applies the sum rule to every character with vt+0x3ac > 1 (Charlotte 3); only the extra vt+0x220 level write is limited to char ids 10 / 11; for Charlotte the sum runs over her 22 skill ids (`0x8245d320`, each capped 9, max 198): sum < 20 -> wp79, 20..197 -> wp76, 198 -> wpa0; built as `CharlotteAttack.CHAIN_FROM`, retag only). ATK growth: weapon skill kind 1 (COMBAT.md): `ATK = o1c + (o1e - o1c) x
  sum(min(copies, 9)) / (9 x 22)` over the 22 learning ids of the character record (1861..1883 without 1878 Delta Spark), then `w + (w / 64 + 0.25) x STR 4`.
- Godot: `CharlotteAttack` (`CharacterAttack`): body anims, crouch offset 20, book set, mastery; Y press refused.

## Tick-box notes (source copy)
- Book swing: [x] 1 [x] 2 (no MP) [x] 3 [x] 4 (weapon object) [x] 5 [x] 6 (OPD frame boxes, crouch y 20) [x] 7 (weapon skill kind 1) [~] 8 (book set rule I) [~] 9 (voice pick not built) [x] 10 (landing cut, bit 14) [x] 11 [x] 12 (render + free test, step 12 below).

## Exe read 2026-11-19 (Opus): the book swing voice (CONFIRMED code; CORRECTS "no book voice in the DLL")
- The swing Enters call the shared request start: stand `0x831c16a0` -> `0x831ca230`, crouch `0x831c17c8` -> `0x831ca590`, air `0x831c1920` -> `0x831ca8b8`; on the normal path each calls `0x831c9fb0`, which, when the host request kind `+0x260` < 2 (0 = the book swing), picks **voice 1..4** from {1, 2, 3, 4} by (rand >> 3) & 3 and writes it through `0x831cbd10`: clear the variant, then write it only when rand % 100 < **30** (and the DLL is not busy, vt+0xa8). Variants 1..4 = **`VX_CHA_ATK1..4`** (cue table vt+0x450 `0x831b2bf0`). Same rule as Soma's attack voice (AUDIO.md). So a book swing says ATK1..4 at random 30 % of the time; spells (kind >= 2) skip it and use their own cast voice (charlotte.md "Cast voices").
- `0x831c15f8` (vt+0x464) stays the Bound Spells absorb voice ETC4 / ETC5 (2026-11-18).

Fix item **TO-V1** (`godot/characters/charlotte/charlotte_attack.gd`): on every accepted book swing (stand / crouch / air) play `VX_CHA_ATK` 1..4 (uniform) with a 30 % chance, through the character voice slot (a later voice replaces it).
## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (book set rule CONFIRMED 2026-11-18 (0x8244d4e8 sum rule for vt+0x3ac > 1))
- [x] 9. Sounds: every SE / voice with its trigger. (2026-11-19: book voice = ATK1..4 at 30 % via 0x831c9fb0, read; TO-V1 checked 2026-11-19: `CharacterAttack._attack_voice` already plays ATK1..4 at 30 %, tested in `charlotte_test`; 0x831c15f8 is the absorb voice)
- [x] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- charlotte` (book swing stand / crouch / air, both facings, hit dummy 30 px ahead hit in all six, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at) + `maria_yoko_attacks_free_test.gd -- charlotte` (swing accepted in all stances, caster removed: nothing left). The book set rule and swing boxes are covered by `charlotte_test`.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    Tag scan: no INFERRED / INFERRED / GAP / by-eye tag. Two partial lines (`[~]` in the book-swing summary): 8 (book set rule I, effects) and 9 (the attack voice pick `Function_831C15F8` is vt+0x464, called only from the Bound Spells absorb, corrected 2026-11-18, so not part of the swing; not built). Neither is an inferred value.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. PS3 has no tome / book weapon class (the only "Book" symbols are `BookMenu::*` UI): the book is a plain melee type on the shared path `CharlotteAction_AttackStand` / `AttackSit` / `AttackAir` -> `Player::ReqMainWeaponAtk(bool)` -> `WeaponNormal` / `PlayerWeapon` ([shared/weapon-swing.md](../shared/weapon-swing.md)), with the skill-sum set pick in the data accessors (`Player::GetNormalWeaponAttack`, `GetWeaponAnimeID` family). Crouch weapon y 20, sum rule and rows are Xenon-CONFIRMED. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `CharlotteAction_Attack*` (and the `C` / `D` / `EEvN` clones) name the three states we read in dllCharlotte (`0x831c16a0` / `0x831c17c8` / `0x831c1920`). No tome-specific data on PS3.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item; FACTS.md unchanged.

# Enchant souls (Minotaur, Bone Pillar, Zombie, Peeping Eye ...)

Kind: soul. Used by: [Soma](../../characters/soma.md).
Migrated 2026-11-01 from `docs/roadmap/M1/13-Soma-Souls.md` "Player attack checklist": facts copied verbatim, tags kept.
Shared soul-system facts (hits of soul shots, re-hit, B cast in the DLL, Guardian RB driver, fan cross-check) stay in [SOULS.md](../../SOULS.md); the original task checklist and findings in M1/13.

## Table rows (from the character doc)
| soul | exe routines | Godot | status |
|---|---|---|---|
| enchants | class switch `0x8245ede8` (3, 4, 6; 11 = reveal walls `0x8237ba10`) | `SomaSouls.enchant_stats`, `reveals_walls` | F; Zombie poison + Ectoplasm curse resist, Succubus, Mimic, The Creature, Treant built 2026-11-21 (SO-P1..P5) |

## Tick-box notes (source copy)
- Enchants (Minotaur, Bone Pillar, Zombie, Peeping Eye ...): [x] 1 [x] 2 [x] 7 stat ids [x] 10 [x] 12 (stale summary corrected 2026-11-22: every step is ticked in the checklist below; per-soul values tested by `soma_enchant_stats_test`, SO-G13); Zombie poison resist built (SO-P2).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules. n/a (gap pass 2, 2026-11-21, CONFIRMED: an enchant soul starts no object and has no cast; the B / RB dispatcher never runs for classes 3 / 4 / 6 / 11; its whole effect is the stat add in `0x8245ede8`).
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params. n/a (gap pass 2, 2026-11-21, CONFIRMED: an enchant soul starts no object and has no cast; the B / RB dispatcher never runs for classes 3 / 4 / 6 / 11; its whole effect is the stat add in `0x8245ede8`).
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing. n/a (gap pass 2, 2026-11-21, CONFIRMED: an enchant soul starts no object and has no cast; the B / RB dispatcher never runs for classes 3 / 4 / 6 / 11; its whole effect is the stat add in `0x8245ede8`).
- [x] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects. n/a (gap pass 2, 2026-11-21, CONFIRMED: an enchant soul starts no object and has no cast; the B / RB dispatcher never runs for classes 3 / 4 / 6 / 11; its whole effect is the stat add in `0x8245ede8`).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. n/a (gap pass 2, 2026-11-21, CONFIRMED: an enchant soul starts no object and has no cast; the B / RB dispatcher never runs for classes 3 / 4 / 6 / 11; its whole effect is the stat add in `0x8245ede8`).
- [x] 9. Sounds: every SE / voice with its trigger. n/a (gap pass 2, 2026-11-21, CONFIRMED: an enchant soul starts no object and has no cast; the B / RB dispatcher never runs for classes 3 / 4 / 6 / 11; its whole effect is the stat add in `0x8245ede8`).
- [x] 10. (no object, stat only; SO-G13 covers the per-soul values) Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line. Class 3 table re-read 2026-11-21 (gap pass 2): o0e **0x24 -> S+0x1c, 0x25 -> +0x20 (INT), 0x26 -> +0x24, 0x27 -> +0x28 (MND), 0x28 -> +0x2c (LCK), 0x29 -> +0x08, 0x2a -> +0x0c**; the value v = o22 + (o24 - o22) x (L - 1) / (cap - 1) is computed and added as a **float** (L = level capped by `0x823cace0`; cap 0 or L 0 -> 0, cap 1 -> o22); class 4 o0e 0x2b -> +0x60, 0x2c -> +0x64 ...
- [x] 12. (SO-G13 built 2026-11-21: `soma_enchant_stats_test`, every class 3 / 4 / 6 row) Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed. Stat-only enchant, no object to render; the per-soul test is `soma_enchant_stats_test` (the 2026-11-21 "left unticked" note was before SO-G13). Persephone's heal writer is read and built (SO-G12, persephone.md "Heal").
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (NO-TWIN, 2026-12-12: shared passive enchant doc (classes 3 / 4 / 6 / 11), no PS3 shot class; values Xenon-CONFIRMED)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. Class 3 / 4 / 6 stat tables and values (Minotaur, Bone Pillar, Zombie, Ectoplasm, Succubus, Mimic, The Creature, Treant ...): shipped `SomaSouls.enchant_stats` + `GrimoireStats.compute`, all read from `0x8245ede8` (CONFIRMED, tests `soma_enchant_stats_test`).
    2. Peeping Eye (class 11): shipped `SomaSouls.reveals_walls`, breakable-wall reveal flag `+0x1b0` read from `0x8237ba10` (CONFIRMED; gimmick side in docs/gimmicks/attackBreakWall.md).
    3. No INFERRED / INFERRED item left in this doc; the old guesses (Zombie slot, Ectoplasm slot meaning) are corrected and CONFIRMED in the text.
  - [x] b. **NO-TWIN**: no PS3 shot class; passive enchant, applied in the Xenon enchant switch `0x8245ede8` (item kind 6); PS3 has only data accessors (`PLAYER::SoulSet::Get*`, `PlayerStatus::SetBase*` / `SetRevise*`), no behavioural class; values Xenon-CONFIRMED. Class 11 (Peeping Eye) is a flag read by the breakable-wall gimmick, a gimmick class not a shot. Nothing behavioural to cross-check.
  - [x] c. none of its own: only the data-getter names (`PLAYER::SoulSet`, `PlayerStatus` setters); the wall gimmick belongs to its own doc.
  - [x] d. nothing the demo settles: every value is a compiled soul-table read already Xenon-CONFIRMED.

## Also from `docs/SOULS.md`: Soma (migrated 2026-11-01, verbatim)
## Facts (verbatim)
- **Peeping Eye** (50, class 11, enchant, no stat): breakable walls (`attackBreakWall`, `0x8237ba10`) set their reveal flag `+0x1b0` while the local player has a class 0x0b soul in equip word 13, 12, 6 or 7 (table `0x821d7a30`); they then draw pulsing markers (docs/gimmicks/attackBreakWall.md). Godot: `SomaSouls.reveals_walls`, `GimmickBreakWall.reveal_check`.
- **Zombie** (42, class 6, stat 0x37): the class 6 switch in `0x8245ede8` maps stat id - 0x2f = k to the resist array S+0x30.. with **k 8 -> +0x54 and k 9 -> +0x50** (corrected 2026-10-24; was guessed as 0x30 + 4k). Zombie = +0x54, 5..45 by level. **Ailment (corrected 2026-11-21)**: +0x54 = **poison** resist, not petrify: the chain was read 2026-11-21: host `0x8245ad10` hands S+0x50 / +0x54 / +0x58 to dllSoma vt+0x12c / 0x130 / 0x134 (`0x830a5060..0x830a5090`: P+0xcc / +0xd0 / +0xd4), read back by the ailment resist getters vt+0x344 / 0x348 / 0x34c (`0x830a5e10..0x830a5ec0`: P+0xcc / +0xd0 / +0xd4 plus a bonus copy); the same struct slots take the armour columns o24 / o26 / o28 = curse / poison / stone (Blessed Ring o24 25, Immunity Ring o26 25, Mirror Cuirass o28 30), so S+0x50 = curse, S+0x54 = poison, S+0x58 = stone (build item SO-P2 in characters/soma.md). The player-side ailments are built (`player_ailments.gd`).
- **Stats in play** (fix 2026-10-24): the saved equipment (weapon, armour, souls) is pushed into Soma at every stage start (`DebugInventory.create`, before only with `--debug`) and after the book fountain; STR, CON, MND, LCK and INT now come from the Grimoire totals (base + equipment + enchant soul, `GrimoireStats.compute`), so Minotaur (STR) and Bone Pillar (CON) and armour stat bonuses reach weapon damage, DEF and drops (test `equip_sync_test.gd`).


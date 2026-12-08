# Demonic Megiddo (unionset row 146)

Kind: union. Stub created by `tools/attack_stubs.mjs`: nothing read from the exe yet, nothing built unless noted below. Data row: `assets/json/unionset_named.json`, id 146, game text: "Bring down ruin with a torrent
of magical force.".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [ ] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. (COOP.md "Dual Crush", built `stage/dual_crush.gd`) MP o14 = 60 from EACH player (both >= 60, each pays on own console), 0.05 s contact in |dx| <= 24 / |dy| <= 8, idle states 1 / 4, not in Survival. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. (COOP.md, built) DLL 0x22 standby anim 0xec -> 0x23 -> 0x24 anim 0xed: joiner glide 0.3 s, wait 0.5 s, push, then o1a / 59.94 s = 3.00 s; early ends floor loss / host abort. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [ ] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [ ] 5. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. (COOP.md / FACTS, built `UnionTable.power`) d = o0e 130 (TU), x 2 on Hard, d + (d/64 + 0.25) x INT, INT averaged with the partner's when +0xa70 resolves; re-hit o18 / 59.94 = 0.834 s per object; flags 0x80021102; knock |o08| 500. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 9. Sounds: every SE / voice with its trigger.
- [ ] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss.
- [ ] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] (`tests/coop/dual_crush_test.gd`, `tests/tools/dual_crush_render.gd`, the same object, reused) 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.

## Godot (M5/14, 2026-12-07)
- Built: `characters/common/union/union_megiddo.gd` = DRA3's dome `DraculaMegiddo` (enemies/DRA3.md) with the ctor radius **96** (`+0x170` = 0x60; DRA3 sets 192), so the three region circles are 72 sin u; rise 1 s, hold to 3.0 s, collapse 2 s; SE_WAZA_MEGIDO3. Power / re-hit / flags from the union core (`UnionObject`), player owner: d = o0e, not DRA3's ATK.
- INFERRED (M5/14 "Left open"): the push's point (the owner's feet; the ctor puts the object at (x, y + 16) and DRA3 snaps it to the floor itself), the rise height `+0x208` (58 kept from DRA3; ctor default unread), what the joiner's param 1 changes (nothing here).

## Shots (rule 9)
- Breakable by player attacks: **no** (DRA3.md: flags without bit 3, no hurt box; the hammer object 0x40000402 / player 0x80000402 has no bit 3 either). Union objects never hurt players.

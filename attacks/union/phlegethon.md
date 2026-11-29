# Phlegethon (unionset row 151)

Kind: union. Stub created by `tools/attack_stubs.mjs`: nothing read from the exe yet, nothing built unless noted below. Data row: `assets/json/unionset_named.json`, id 151, game text: "Turn your surroundings into a
field of scorching flames.".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [ ] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [ ] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [ ] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [ ] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [ ] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [ ] 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [ ] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [ ] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself.
- [ ] 9. Sounds: every SE / voice with its trigger.
- [ ] 10. Edge cases: hit or death mid-cast, petrify, co-op / N players, target loss.
- [ ] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [ ] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.

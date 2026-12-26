# Demonic Megiddo (unionset row 146)

Kind: union. Stub created by `tools/attack_stubs.mjs`: nothing read from the exe yet, nothing built unless noted below. Data row: `assets/json/unionset_named.json`, id 146, game text: "Bring down ruin with a torrent
of magical force.".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. **Routines (vtable `0x821eead0`; slots not named are the skill base's):**

  | Slot | Routine | Ours | Verdict |
  |---|---|---|---|
  | ctor | `0x8251ddb8` | `UnionMegiddo.setup` (radius 96, rise 16) | FAITHFUL |
  | 2 Load | `0x8251e288` | `DraculaMegiddo._ready` (sp02_00 / sp02_01, dchd_dm) | FAITHFUL |
  | 4 pre-step | `0x82534b18` (`+0x16c` -> removed) | not needed: nothing sets the flag (step 10) | - |
  | 5 Tick | `0x8251ed98` | clock > 3.0 s -> `ended` | FAITHFUL |
  | 9 Draw | `0x8251f8b0` (`0x8251ffb8`, `0x8251f900`, `0x82520510`) | ring, back particles, dome, front particles, all tilted 20 degrees | FAITHFUL |
  | 18 busy | `0x82521220` | not needed (nothing asks) | - |
  | 24 Init | `0x8251e490` | `_init_tables`, SE_WAZA_MEGIDO3 | FAITHFUL |
  | 26 Update | `0x8251ede0`, `0x8251f2f8` (1 in 4 particles in front), `0x8251f458`, `0x8251f5d8` | `_physics_process`, `_spawn_particles`, `update_fronts` | FAITHFUL |
  | 30 Region | `0x8251e978` | `circles` | FAITHFUL |
- [x] 2. (COOP.md "Dual Crush", built `stage/dual_crush.gd`) MP o14 = 60 from EACH player (both >= 60, each pays on own console), 0.05 s contact in |dx| <= 24 / |dy| <= 8, idle states 1 / 4, not in Survival. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. (COOP.md, built) DLL 0x22 standby anim 0xec -> 0x23 -> 0x24 anim 0xed: joiner glide 0.3 s, wait 0.5 s, push, then o1a / 59.94 s = 3.00 s; early ends floor loss / host abort. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn (CONFIRMED 2026-12-11, built `0313541`): union object `0x8251ddb8` (vt `0x821eead0`, row 2) at the owner's **body centre** (`0x82448730` = `target_point()`, NOT feet); dome base y `+0x210` = `spawn.y + 16` (`_UNK_821f89f0`, no floor snap), rise height `+0x208` = **16.0** (`0x821bdd38`; DRA3 overrides both radius and rise to 192 / 58), radius `+0x170` = 96, rise speed `+0x20c` = 1.0, facing `+0x9e` = ctor dir, key `+0x9f` = 0x20. Joiner param 1 (`param_4 != 0`) -> byte `+0x204` (never read; step 5).
- [x] 5. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04; 2026-12-11): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Push spawn point (was "owner's feet / unread"): shipped owner body centre + `(0, +16)` dome base (`union_megiddo.gd:19-29`; settled and built in `0313541`).
    - Ctor rise height `+0x208` (was 58 kept from DRA3, ctor default unread): shipped **16.0** (`CTOR_RISE`, `union_megiddo.gd:12,27`; built in `0313541`).
    - Joiner param 1 (was "what it changes: nothing here", INFERRED): shipped as a no-op (`union_megiddo.gd:7`); now CONFIRMED below.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees on shipped gameplay after `0313541`; joiner param 1 confirmed a write-only no-op.**
    - PS3 twin (EBOOT): **`CShot_DemonicMegiddo`** (`_ZTV20CShot_DemonicMegiddo`, 8 own slots; Xenon slot N = PS3 slot N + 1 for N >= 1): PS3 3 `Initialize` (`0x0060ca0c`) -> Xenon 2 Load `0x8251e288` (sp02_00 / sp02_01 textures + dchd_dm / dchd_default / dchd_notex shaders + 3 packets); PS3 6 `UpdateSerial` (`0x00590a7c`) -> Xenon 5 Tick `0x8251ed98` (3.0 s clock `+0x200` -> `+0x16d`); PS3 10 `Draw` (`0x005e26b4`) -> Xenon 9 `0x8251f8b0` (floor ring, back particles, dome, front particles); PS3 19 `IsBusy` (`0x0057cf68`) -> Xenon 18 `0x82521220`; PS3 25 `PostInitLoading` (`0x006e8bac`) -> Xenon 24 Init `0x8251e490` (ring/segment tables, 3 colour passes, 5 particles, SE `0x207`); PS3 27 `UpdateParallel` (`0x00681628`) -> Xenon 26 Update `0x8251ede0` (UV scrolls, rise 1 s -> hold -> `-0.5×` speed collapse on `+0x16d`, `y = floor - rise·sin u`, 5 particles / 0.1 s while `< 80`); PS3 31 `SetAttackCollision` (`0x0062723c`) -> Xenon 30 Region `0x8251e978` (three circles `0.75 R sin u` in states 0/1); non-virtual `UpdatePartsParam` (`0x005adbac`) = Xenon `0x8251f458`.
    - **Joiner param 1 (`+0x204`) settled (CONFIRMED no-op):** Xenon ctor `0x8251ddb8` writes `+0x204` as a **byte** = `(param_4 != 0)` (`0x8251decc: stb r11,0x204(r31)`). A full instruction scan of the Xenon class (`0x8251ddb8..0x82521610`, including Init `0x8251e490`, Update `0x8251ede0`, Region `0x8251e978`, Draw `0x8251f8b0`, and particle / colour helpers `0x8251f178` / `0x8251f458` / `0x8251f5d8`) finds **zero reads** of `+0x204`. PS3 agrees: `CShot_DemonicMegiddo::PositionOffset` (`0x00627694`) writes `+0x20c` (PS3's rise height = Xenon `+0x208`; PS3 has one extra 4-byte field before it), and neither `UpdatePartsParam` (`0x005adbac`) nor `UpdateParallel` (`0x00681628`) reads a joiner field. Param 1 causes no mirroring and no particle/ring change in either build.
  - [x] c. More the demo can give for this file: named PS3 methods (`PositionOffset`, `UpdatePartsParam`, `PartsCreate`, `CreatePartsParam`, `UpdateColorParam`) confirming the Xenon helper roles and the 4-byte struct-layout shift; no extra child / effect classes and no unread shader data needed here.
  - [x] d. Settled: ctor spawn at body centre with base y `+16` (`_UNK_821f89f0`), ctor rise height **16.0** (`0x821bdd38`, not DRA3's 58), and joiner param 1 = write-only byte `+0x204` with no gameplay effect (all CONFIRMED from Xenon `0x8251ddb8` / `0x8251ede0` + full-class scan; built in `0313541`). (The 2D approximation left open here is replaced: DRA3.md pass 5 / 8.)
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 6. Boxes: attack boxes per frame, flags, power source, hit type and knockback; whether it hits shots / breakable objects.
- [x] 7. (COOP.md / FACTS, built `UnionTable.power`) d = o0e 130 (TU), x 2 on Hard, d + (d/64 + 0.25) x INT, INT averaged with the partner's when +0xa70 resolves; re-hit o18 / 59.94 = 0.834 s per object; flags 0x80221102; knock |o08| 500. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself.
- [x] (DRA3.md "RE pass 4 / 5 / 8", the same object, reused) 9. Sounds: every SE / voice with its trigger.
- [x] 10. **Edge cases (read 2026-12-26, CONFIRMED):** state 0x24 pushes the object with slot argument 0 (`0x830ab720(index, 0xb, param, 0, 0, 0, 6)`), and the host ends only the slots 1..4 of a hurt, dead or skeleton player (`0x8244ce88`, vt+0x58 = `0x8249c270` sets `+0x16c`). Nothing else sets `+0x16c` on it, so a hit, a petrify or the death of the caster never ends it: it runs by its own clock. Hits are held during 0x24 anyway (`dual_crush_test` "hit rule"). N players: one object per console. No target is kept, so none can be lost. Test: `dual_crush_test` "ends by its own clock after the owner is gone".
- [x] 11. Docs: values tagged; no INFERRED value left.
- [x] (`tests/coop/dual_crush_test.gd`, `tests/tools/dual_crush_render.gd`, the same object, reused) 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed.

## Godot (M5/14, 2026-12-07)
- Built: `characters/common/union/union_megiddo.gd` = DRA3's dome `DraculaMegiddo` (enemies/DRA3.md) with the ctor radius **96** (`+0x170` = 0x60; DRA3 sets 192), so the three region circles are 72 sin u; rise 1 s, hold to 3.0 s, collapse 2 s; SE_WAZA_MEGIDO3. Power / re-hit / flags from the union core (`UnionObject`), player owner: d = o0e, not DRA3's ATK.
- Settled 2026-12-11 (`0313541`): the push's point is the owner's **body centre** (`0x82448730`), the dome's base y is `spawn.y + 16` (no floor snap), the ctor rise height is **16 px** (`+0x208 = 0x821bdd38`), and joiner param 1 (`+0x204`) is a write-only no-op byte.
- The "2D approximation" noted here until 2026-12-26 was out of date: the draw routines were read in DRA3.md pass 5 / 8 and are built with their projection and strips.

## Shots (rule 9)
- Breakable by player attacks: **no** (DRA3.md: flags without bit 3, no hurt box; the hammer object 0x40000402 / player 0x80000402 has no bit 3 either). Union objects never hurt players.

## PS3 audit fix list
- [x] `PS3-demonic-megiddo-1` (**built** in `godot` commit `0313541`; tests: `dual_crush_test` 165 PASS / 0 FAIL, `dracula_form3_shots_test` 76 PASS / 0 FAIL): spawn at the owner's body centre (`0x82448730`) with dome base y = `spawn.y + 16` (`_UNK_821f89f0`, no floor snap) and rise height **16 px** (`+0x208 = 0x821bdd38`, `DraculaMegiddo.rise_px`, replacing DRA3's 58); joiner param 1 documented as a write-only no-op byte (`+0x204`, set in `0x8251ddb8` at `0x8251decc`, zero reads across `0x8251ddb8..0x82521610` and in PS3 `CShot_DemonicMegiddo`).

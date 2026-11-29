# Weapon art row 4: axe spin hop

Kind: art (weapon art). Used by: [Soma](../../characters/soma.md) with Golden Axe, Great Axe, Bhuj, Battle Axe, Axe (weaponset 1..5). Shared rules: [README.md](README.md). RE 2026-11-18 (Opus). CONFIRMED unless tagged.

## Routines table
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| Soma 0x25 Enter (row 4) | `0x830a33f0` | anim **0x1c** (OPD 11, the jump anim, 34 t); invulnerable on (vt+0x218(1)); velocity, acceleration and gravity 0 (`+0x150..+0x15c`); **draw offset on** (`obj+0x2d` = 1, offset `+0x30` / `+0x34` = 0: pass 2, see below); phase `+0x264` = 0 (slot stays 2); minimum time `+0x20` = **0.6 s**; **no push** (no art object) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| Soma 0x25 Update (row 4) | `0x830a3830` | t <= **0.6**: draw offset x 0, **y = -70 sin(pi x 1.6667 t)** (`0x830b06f0` = sin, `obj+0x2c8` = pi; `0x83092e18` = 1.6667, `0x83092e1c` = -70): the **sprite** rises to **70 px** above the feet at 0.3 s and is back at 0.6 s (a drawn hop; the body does not move); at **t >= 0.3** once: anim **0x93** (OPD 56, 18 t) looped (`+7` = 0, `+8` = 1) at speed **1.5**, mode **2**, phase `+0x264` = 1 (the axe's weapon hit object spins with art power); body alpha `+0x31c` (vt+0x194: the host body colour alpha `0x82453b48`, and the ailment look hides below 1.0) = 1 - 6.667 t below 0.3 s (invisible from 0.15 s), (t - 0.45) x 6.667 from 0.3 s (back to 1 at 0.6 s), clamped >= 0. **t > 0.6**: draw offset off (`+0x2d` = 0, offset 0), alpha 1, anim **0x91** (OPD 54, 18 t) once, **SE 0x100** once (`0x830ac488`) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| end | AnimEnd `0x830a3ba8` | ignored until t > 0.6; then the next anim end (0x91) -> idle; floor lost counts only after 0.6 s; hurt any time | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |

Invulnerability: turned on at the Enter, never turned off inside state 0x25; **every state change clears it** (CONFIRMED pass 8 2026-11-23: Soma vt+0x218 = `0x830a5450` `stb r4, 0x2b8(r3)`, and Soma's ChangeState `0x830a69d0` writes `+0x2b8` = 0 together with the new state `+0x23c`, the draw offset flag `+0x2d` = 0 and the body alpha `+0x31c` = 1.0). So the hop is invulnerable from the Enter until the state is left (idle after the 0x91 anim end, a hurt, the fall). As built.

## Player attack checklist
- [x] 1. Routines table: above.
- [x] 2. Costs and gates: an axe with o2a 5 in the pressed hand, Soma gate; **15 MP**.
- [x] 3. Cast state: above (hop 0.6 s, spin from 0.3 s, fade-out / fade-in of the body).
- [x] 4. Spawn: none; the weapon hit object from 0.3 s.
- [x] 5. Object state machine: the axe's weapon swing object looping anim 0x93 timing.
- [x] 6. Boxes: the axe OPD frame boxes (looped); flags 0x80000002 | o0c 4 (0x80) | 0x20000 (o08 -250); knock 250; re-hit o26 30 f.
- [x] 7. Damage: weapon power x **160 %**.
- [x] 8. Effects and draw: body alpha ramp (above); anims 0x1c, 0x93, 0x91.
- [x] 9. Sounds: SE 0x100 at 0.6 s (from the DLL list) + the weapon SE at the hit-object spawn.
- [x] 10. Edge cases: hurt ends it at once (alpha reset by the state change, `+0x31c` = 1.0 at state changes, `0x830a1088`).
- [x] 11. Docs: FACTS row 2026-11-18.
- [x] 12. Test + render (Sonnet 2026-11-20): `weapon_arts_soma_test.gd` green; render `godot/tests/tools/weapon_arts_render.gd -- <prefix> Soma` (both facings, 0.05 / 0.25 / 0.5 / 0.8 s, leftover nodes after 5 s = 0, looked at: matches the doc, no new draw gap beyond step 8); free test `weapon_arts_soma_free_test.gd` (the art object frees itself with its owner gone, and the whole art through a real Soma removed 0.25 s in leaves nothing scripted 6 s later, both facings).

## Sonnet fix list
1. **WA-04** Soma 0x25 row 4: no gravity, vy = -70 sin(pi t / 0.6) for 0.6 s, anim 0x1c -> 0x93 (speed 1.5, loop) at 0.3 s with the axe hit object in art mode -> 0x91 at 0.6 s + SE 0x100; body alpha ramp; invulnerable for the state.

**BUILT 2026-11-18 (Sonnet, WA-04):** Soma 0x25 row 4 in `WeaponArts._run_hop`: vy = -70 sin(pi x 1.6667 t) for 0.6 s (net rise ~27 px, the doc text says ~13 px: formula used as written), anim 0x93 at 0.3 s (speed 1.5, loop, axe object mode 2), alpha ramp, anim 0x91 + SE 0x100 after 0.6 s; invulnerable for the state.

## Pass 2 (Opus 2026-11-18): the hop is a draw offset, not a velocity
- `obj+0x2d` / `+0x30` / `+0x34` are read by the host through DLL vt+0x3b8 (`lbz r3, 0x2d(r3)`) and vt+0x3bc (copies `+0x30`, `+0x34` out), Soma `0x830a61a0` / `0x830a61a8`. The users add (`+0x30`, `+0x34`) **as a position offset** while `+0x2d` is set: the body anim player `0x82449c30` adds it to the body sprite point `+0x40 / +0x44` that the player draw `0x824476b8` hands to `0x823d31c8`; the body-rect middle `0x82448730` (the spawn point of every cast / art object) and the feet point `0x824486b8` add it; `0x82464978` adds it for attached objects (used by `0x82468c80`). No physics code reads it. So the formula is a **drawn offset**: peak **-70 px at t = 0.3 s** (exactly when the spin anim 0x93 and the art-mode axe hit object start), back to 0 at 0.6 s; collision, the feet and the hurt box stay on the floor. The Enter zeroes velocity, acceleration and gravity, so the body is rooted.
- The old "~13 px" (doc) and the build's "~27 px" (integrating it as a velocity: 70 x 0.6 x 2 / pi = 26.7 px) are both wrong: the build moves the body.
- **The weapon hit object follows the offset (CONFIRMED, pass 3 2026-11-19)**: the player update `0x824474d8` calls `0x8245a1e8` every update, which for each weapon holder writes its base point `+0x48` = the owner's **feet point** `0x824486b8` (position `+0x8d4 / +0x8d8` plus the DLL draw offset while vt+0x3b8 is set, via `0x8244d648`) and `+0x50` = the DLL hand offset (vt+0x3d4), then `0x8246c288` places every weapon object at base + offset. So the axe swing object (sprite and boxes) rises with the hop. (Pass 2 followed `0x8246feb0` -> `0x824527f0`: that call is Julius's magnet grab, magnet-swing.md, not the placement.)
- **Fix WA-04b** `WeaponArts._run_hop`: do not move the player; keep velocity / gravity 0 for 0.6 s and draw the body sprite (and the axe swing object, INFERRED) at a y offset of -70 sin(pi t / 0.6) px; the cast / body-centre point used by other objects gets the same offset while it is on; offset 0 after 0.6 s.

**BUILT 2026-11-18 (Sonnet, pass 2): WA-04b done.** The hop is a draw offset: new `Player.draw_offset` (added to the body sprite point in `_place_sprite`, to `target_point()` and to the hand weapon object's sprite and boxes via `CharacterAttack._draw_off()`, CONFIRMED pass 3); `WeaponArts._run_hop` sets it to (0, -70 sin(pi x 1.6667 t)) and never moves the body (position, feet, on_ground, hurt box stay on the floor); reset at 0.6 s and on finish / abort. The weapon object following the offset: CONFIRMED pass 3 (above). Tests: floor stays, peak < -66 at 0.3 s, offset 0 after.

# Holy Cross (unionset row 144)

Kind: union, index 0, ctor `0x82523f48`, vtable `0x821eecc0`. Data row: `assets/json/unionset_named.json`, id 144, game text: "Focus your fighting spirit into a blast of holy power.". Exe RE 2026-12-07 (built as `union_holy_cross.gd`, 2D approximation of the 3D-projected blast).

**Mapping correction (2026-12-07, CONFIRMED):** this file and aura-blast.md had the two ctors swapped; see aura-blast.md for the evidence. The ray fan formerly described here (`0x82509f30`) is Aura Blast. Holy Cross is the orb-gather-then-beam-blast object traced below.

**What it is (one line):** a ~4 s charge — 8 holy orbs gather at the owner's body centre, pulsing — then a holy blast: 6 beams fan out from the point, white, fading over ~1.67 s.

## Player attack checklist
- [x] 1. Routines table (vt `0x821eecc0`): slot2 Load `0x825241b0` (loads a `0x1ac`-byte effect handle into `+0x2f8`), slot5 tick `0x824822b8` (base), slot9 Draw `0x825258b8` -> `0x82525900` (billboards the 6 beam quad records, 0x1b0-byte draw objs `0x826151c0`), slot24 Init `0x82524208` (orb spawner, phase 2 only), slot26 Update `0x82524380` (5-phase), slot30 Region `0x824844b8` (shared base: walks the owner's candle/enemy lists against the object's own hit rects). CONFIRMED, read.
- [ ] 2. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
- [x] 2/3. (COOP.md, built) shared; player held o1a/59.94 = 4.00 s = the whole charge (matches `0x821c070c` = 4.0, below).
- [x] 4. **Spawn (CONFIRMED):** ctor `0x82523f48` -> skill base `0x82534A18(…,index 0,…)`; builds 6 internal beam slots (`+0x170`, 0x30 B each, to `+0x284`), 8 orb handle slots (`+0x2d4`..`+0x2f0`, cleared), phase `+0x290`=0, param-1 = `+0x294` (ctor param_4), hit key `+0x9f` = **0x20** (shared by the beams; and copied into every orb). Spawn point = owner **body centre** `0x82448730` (host `+0xa4`), not feet. Phase-0 nudge: `+0x30 += 60.0` (`_UNK_821f89a0`), `+0x2c += 0` (`_UNK_821f8ad0`>>0x20 = 0) — one-time, the emit point lifts (sign INFERRED up). Init `0x82524208` (phase 2 only) spawns up to **8 orbs** (child `0x82526520`, from pool `0x1ac` B) at the point and counts the ones whose `+0x199` ("ready") is set; at 8 -> `+0x2b0`=1 (the gate phase 2 waits on).
- [x] 5. **State machine (CONFIRMED), update `0x82524380`, phase `+0x290`:**
  - **0**: lift the point (`+0x30 += 60`), `+0x2a8 = 4.0`, SE **0x183** (charge) at (`+0x2c`,`+0x30`) -> 1.
  - **1**: charge grow — `+0x2a4` (spread) grows to 1.0 (`0x82102fdc`), `+0x2a0` (beam reach) grows clamped 0.2 (`0x82103d38`); builds the 6 beam quads each frame (`0x82525018`). At `+0x2a4 >= 1.0`: `+0x298`=0, `+0x29c`=0.5, `+0x2a8`=3.0 (`0x821be748`) -> 2.
  - **2**: only while `+0x2b0` set (8 orbs ready). Keep growing `+0x2a0`/the quads; release the orbs one at a time — while `+0x29c > 0.5` (`0x82103838`) and `+0x298 < 3.0`, mark orb `+0x2ac`'s `+0x19a`=1 and `+0x2ac`++; a pulse (`0x82525D88`, a `0x9c`-byte flash object) every 5 frames (`(int)(+0x298*60) % 5 == 0`). `+0x298` grows ~real-time; at **`+0x298 > 4.0`** (`0x821c070c`) **or hit flag `+0x16d`** set -> SE **0xbe** (blast) at the point, `+0x298`=0 -> 3.
  - **3**: the blast — `+0x298 += dt`; beam reach `+0x2a0 = +0x298² · 0.3 (0x821c1240) + +0x2a0 + 0.05 (0x821bfa40)` (t² accel); rebuild the 6 beam quads (3 one side `+len`, 3 the other `-len`, fanned by `+0x2a4`·{75,225,300}); colour alpha = `(1 − 0.6·+0x298)·255` ramps the beams out. At `0.6·+0x298 > 1.0` (i.e. `+0x298 > 1.667 s`) -> 4.
  - **4**: `+0x17`=1 (removal request); the object frees.
- [x] 6. **Boxes:** region = base `0x824844b8` = the object's own hit rects = the **6 beam quads** (`+0x170`..`+0x284`, each with an "active" byte at `+0x18`). Active from phase 1 (short, reach <=~1·32 units during the charge) and exploding in phase 3. No hurt box. Orbs (child) carry the same key `0x20` but were not seen to register an attack rect (treated as visual; see Shots).
- [x] 7. (built `UnionTable.power`) d = o0e 45 (TU) *per the shared table*; flags **0x80020802**; knock |o08|; re-hit o18/59.94. (Shared skill base, same as the other unions.)
- [x] 8. Draw `0x825258b8`: 6 beam quad records billboarded (`0x82525900`); the orbs and the pulse/flash objects draw themselves. White, additive, alpha ramp to 0 over the blast. 3D-projected in the exe -> **clean 2D fan** here.
- [x] 9. **Sounds:** phase 0 SE **0x183** (charge start); phase 2->3 SE **0xbe** (blast); each orb SE **0x1f** every 50 frames while active (`0x82526760`). All at the point.
- [x] 10. Edge cases: hit flag `+0x16d` forces the blast early (phase 2). Co-op: two objects (one per console). Not on the floor / owner gone -> the base frees it.
- [x] 11/12. Docs + FACTS; render / test extended (`tests/coop/dual_crush_test.gd` `_holy`, `tests/tools/dual_crush_render.gd`).

## Godot (M5/14) — `union_holy_cross.gd`
Built as a 2D approximation of the 3D-projected blast. **Faithful:** body-centre spawn; 8 orbs gather over the ~4 s charge and are absorbed; pulse cadence; SE 0x183 / 0x1f / 0xbe; the 6-beam blast; own-clock lifetime (charge 4 s + blast ~1.67 s), not the player o1a lock; hit flag forces the blast; region = the beams; key 0x20 shared (one re-hit entry per target); frees with the owner. **INFERRED / approximated (roadmap M5/14 line):**
- The beam **geometry** is 3D-projected in the exe (the `+0x2a0`/`+0x2a4` reach/spread values are in a projected space, ~27 units at full reach — not px); here the 6 beams fan upward from the point (±3 sides) and grow to ~350 px over the blast. Exact on-screen length / angles unread.
- The phase-0 **lift** sign (+60 up) and the per-orb spawn offset (`_UNK_821f96e0` = -90, a reinterpret-cast in the decompile) are approximated (orbs placed in a ring that converges).
- The orbs' own **attack rect**, if any, was not separately read (treated as visual; the beams carry the damage).

## Shots (rule 9)
- Breakable: **no** (CONFIRMED by structure): flags 0x80020802 carry no bit 3 / 8, and neither the parent nor the orb registers a hurt box (vtable has no hurt-rect slot populated; same family as the other unions in `union_object.gd`).

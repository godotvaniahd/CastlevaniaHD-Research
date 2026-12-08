# Phlegethon (unionset row 151)

Kind: union, index 7, ctor `0x8252e370`, vtable `0x821ef5c8`. Data row id 151, text: "Turn your surroundings into a field of scorching flames." Exe RE 2026-12-07 (structure); completed + Godot built 2026-12-08.

**One line:** both casters drop a lingering field of scorching flames laid along the ground on **both sides** of the cast point; it hits for ~5 s (re-hit 0.5 s), far outliving the 1.0 s player lock.

## PS3 demo pass (CLAUDE.md rule 3) — DONE
The EBOOT symbol index names the whole object **`Shot_Phlegethon`** and its sub-object **`Shot_PhlegethonProminence`** (37 methods). This is the Rosetta stone for the stripped Xenon routines; PS3 names are INFERRED until the Xenon routine agrees (it does — see below).
- Ctor `Shot_Phlegethon(unsigned int id, me::math::normal::Point2 pos, PLAYER::DIR dir, int, unsigned int, unsigned int)` <-> Xenon `0x8252e370` (stores pos at `+0x2c`, dir sign at `+0x174`).
- Flames live in **`dc::list<Shot_Phlegethon::_tagFlameInfo*, Allocator<...,11>>`** — two lists (the front/back providers `+0x62`/`+0x65`). Methods: `AddFlame(list&, Point2, float, Vector2, bool)`, `UpdateFlame(list&, float)`, `DrawFlame(list&)`, `GetNextFlameInfo(list&, Point2&, Vector2&, bool&)`, `InitFlameAnim(_tagFlameInfo*, float)`, `KillFlame/DeadFlame/ReleaseFlame/ClearFlame`.
- **`SetAttackCollisionFromPoint(Point2, float, Vector2)`** and **`SetAttackCollisionFromTwoPoints(Point2, Point2, float, Vector2, Vector2)`** + `EntryFlameCollision(list&)` <-> the attack region = a band swept between consecutive flame points along the ground.
- Ground-follow: `GetSlopeNormal(uchar)`, `GetNormal(Point2, Vector2, Vector2)`, `GetAdjust(int,int,Vector2)`, `IsGround(float,float,bool&)`, `RotVector(Vector2,float)` — flames are placed along the floor surface following the slope normal.
- `ShotProminence(list&, uint)` spawns `Shot_PhlegethonProminence` (ctor takes 5 floats) — a rising flame **pillar** with its OWN `SetAttackCollision()` + `OnHitObject(uchar)` + `IsGround(Point2)`. Serial/Parallel updates each.
- Slots (vt `0x821ef5c8`): slot5 parallel = spawner `0x8252e620`, slot9 Draw `0x8252f1e8`, slot18/30 Region = `0x8252f2d0`, slot26 serial Update `0x8252e750`, dtor `0x8252e528`.

## Xenon RE — constants read from the exe (`re/xe_decompiled.c`, PE `_scratch/rebuild/default.pe`)
All floats below CONFIRMED (read from the PE at the named `DAT_` address):

| what | addr | value |
|---|---|---|
| spawn interval (phase 2) | `0x821c448c` | **0.15 s** |
| window upper / phase-2 clock | `0x821ca2ac` | **3.5 s** |
| flame-count cap per list | `0x82900f64` | **30** |
| phase-0/1 lay cadence | `0x821c2cb4` | **0.02 s** |
| window lower = 30 * 0.02 | — | **0.6 s** |
| phase-1 -> 2 threshold = (30+2)*0.02 | `+0x821d8f38`=2 | **0.64 s** |
| flames-killed clock (phase 2) | `0x821d8700` | **5.0 s** |
| hard life cap (`+0x178` clock) | `0x821c3000` | **60 s** |
| clock init | `0x821030c4` | 0.0 |
| direction `+0x174`: param==0 -> +1, else -1 | `0x82102fdc`/`0x821030c8` | +1.0 / -1.0 |
| field reach (3D projection) | `_UNK_821f8f10` | 100 px |
| point x const (shared w/ Cocytus/Aura) | `_UNK_821f8a00` | 12 |

### State machine (slot26 update `0x8252e750`, phase word `+0x1a4`)
- **phase 0** (once): projects the 3D flame field from the cast point using dir `+0x174`; registers the two shape providers `+0x62` (+dir) and `+0x65` (-dir) via `0x8252fd18` -> **flames spread BOTH ways from the caster**. Sets clock `+0x170`=0, phase=1.
- **phase 1**: lays flames into both providers every `0.02 s` while each list count `< 30`; after the clock `+0x170` reaches `0.64 s`, clock=0, phase=2. (`0x82530c10` picks the next ground point, `0x8252fd18` registers it.)
- **phase 2**: slot5 spawner `0x8252e620` runs (gated on phase==2): every `0.15 s` while clock `+0x170` in `(0.6, 3.5)` it re-adds a flame into the list toggled by `+0x17c` (front/back), at a random slot; flames burn and are re-fed. At clock `>= 5.0` -> `0x82530ba8` kills the flames. A hit flag `+0x16d` also forces the kill (`0x8252e750` tail).
- **phase 3** / drain: when both lists empty (`+0x190`==0 && `+0x19c`==0) set the remove flag `+0x17`=1. Absolute safety: `+0x178` clock > `60 s` -> remove.
- Net active (region present): ~`0.64 + 5.0` ≈ **5.6 s**, then residual flames (~0.15 s) clear. The 1.0 s player lock (o1a=60) ends long before.

### Values (skill base `0x82534a18`, category 9, index 7; unionset row 7)
- o0e 40 -> **power d = 40** (TU; + INT term, x2 Hard; shared formula).
- o0c 8 -> element bit 3 = **FIRE 0x100**; flags `0x82533088` = `0x80000002 | 0x100` = **`0x80000102`** (o08 200 >= 0 -> no `0x20000`). *(the pre-2026-12-08 note "0x80020008" was wrong.)*
- o18 30 -> **re-hit 0.500 s** (`30 / 59.94`); o1a 60 -> player lock **1.001 s**; o14 60 cost; knock |o08| **200**; shared hit key `+0x9f = 0x20`.

## Player attack checklist
- [x] 1. Routines table (vt `0x821ef5c8`): slot5 spawner `0x8252e620`, slot9 Draw `0x8252f1e8`, slot18/30 Region `0x8252f2d0`, slot26 Update `0x8252e750`, dtor `0x8252e528`. Read + built.
- [x] 2. **PS3 demo pass: DONE** — `Shot_Phlegethon` / `Shot_PhlegethonProminence` named the whole object; Xenon `0x8252e370`/`0x8252e750`/`0x8252e620`/`0x8252f2d0`/`0x8252f000` read and agree (see above).
- [x] 2/3. (COOP.md, built) shared; player held o1a/59.94 = **1.001 s** (o1a=60).
- [x] 4. **Spawn (CONFIRMED):** single object at the caster BODY CENTRE (`0x82448730`, host `0x8246fb18`), `+0x5f`=1 (active); two shape providers `+0x62` (+dir) / `+0x65` (-dir) = the two halves of the ground flame field. param-1 (ctor param_4) -> dir `+0x174` = +1 (param 0) / -1 (param 1).
- [x] 5. **State machine (CONFIRMED):** 4 phases, constants above. Field laid both ways, re-fed every 0.15 s in (0.6, 3.5 s), killed at 5 s. Outlives the 1.0 s lock.
- [x] 6. **Boxes (CONFIRMED source):** OWN region `0x8252f2d0` registers the two providers (`0x8252f328`) = the swept flame band along the ground (`SetAttackCollisionFromTwoPoints`). re-hit o18/59.94 = 0.500 s, key 0x20.
- [x] 7. power d = o0e 40 (TU); flags **`0x80000102`** (FIRE); knock |o08| 200.
- [~] 8. Draw (read `0x8252f1e8`/`0x8252f238` = DrawFlame per provider; the 3D flame ring + rising prominence pillars). **2D rebuild** = a ground flame band both sides + flame tongues + rising prominences (roadmap M5/14).
- [~] 9. Sounds: a looping SE handle is set up in the ctor (`0x825c0558` / `0x825c07c8`), cue number **unread**; no per-flame SE in the spawner/AddFlame. Left: SE unread (roadmap line), no SE played (faithful — not invented).
- [x] 10. Edge cases: both providers `+0x62`/`+0x65` freed with the owner (base dtor `0x8252e528` -> `0x8252e580`). Built: frees with owner.
- [x] 11/12. Docs + FACTS; render/test done.

## Godot (M5/14) — BUILT
`characters/common/union/union_phlegethon.gd` (`UnionPhlegethon`), pushed by `dual_crush.gd` index 7.
- Body-centre spawn (`target_point()`), direction by param (0 -> +x, 1 -> -x), field laid on **both** sides.
- Own clock: BUILD 0.64 + HOLD 3.5 + FADE 1.5 = **5.64 s** (exe `0.64 + 5.0`), re-hit 0.500 s, FIRE flags, key 0x20. Region = a ground flame band spanning `[-reach, +reach]` round the point, growing over BUILD, full during HOLD, shrinking over FADE.
- 2D approximation (roadmap M5/14): the exe's 3D-projected flame field + the per-flame swept collision + the rising `Shot_PhlegethonProminence` pillars collapse to one ground flame band (the hit region) drawn as flame tongues with occasional rising prominences. Exact field geometry / slope-follow and the prominence's own hit are the OPD/3D data, approximated. SE cue unread.

## Shots (rule 9)
- Breakable: **no.** flags `0x80000102` carry no bit 3 / 8; the object registers attack collisions (hit boxes) only, no hurt box. The `Shot_PhlegethonProminence` has `OnHitObject` (it striking enemies), not a hurt box.

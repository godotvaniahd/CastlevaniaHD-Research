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
- Slots (vt `0x821ef5c8`): slot5 parallel = spawner `0x8252e620`, slot9 Draw `0x8252f1e8`, slot30 Region = `0x8252f2d0` (PS3 slot 18 is inherited `agcs::GameObject::OnSetVisible`), slot26 serial Update `0x8252e750`, dtor `0x8252e528`.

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

## Geometry (read whole 2026-12-25, CONFIRMED; replaces every "3D-projected" note: the object works in plain pixels with sprites of `data/opd/skill/sp/p_sp07.opd`)
- **Start** (`0x8252e750` state 0): a line from the body centre 100 px down (mode 3); on a hit the point is lifted out of the floor (`0x823c2d80`), else the point itself. Normal n = (0, -1). First flame of list `+0x188`: side = d, at 15 px **behind** the point (x - 15 d); of list `+0x194`: side = -d, at x + 15 d. So the sides cross in the middle.
- **Tangent** (`0x825313c0`): side >= 0: (-n.y, n.x), else (n.y, -n.x).
- **Next flame** (`0x82530c10`), from the newest one: p = pos + 4 n + 15 t. Ground there: move out along -t (`0x82531630`), new normal looked up along t (walls, rising slopes). Else p - 8 n: ground there = the ground goes on, new point pos + 15 t. Else p - 8 n - 15 t: ground = outer corner, move out along t, normal looked up along -t. Else the side ends. Every 0.02 s one per side, at most 30: 435 px each way on flat ground.
- **Ground test** (`0x82531490`): slope cells count as a whole, full tiles; not jump-through floors, not half cells; else a room object solid from below (flag 2). **Normal** (`0x82531a60`): zero without a direction or in water; slope cell = its table normal (`0x82532148`); one-axis direction = its opposite; else the free side, both free = the one nearer to the way out.
- **Flame** (`0x8252fd18`, `0x82530838`, `0x82530138`): additive, layer 5, offset rand(-3, 3) both axes, angle = the normal + rand(-45, 45) degrees, mirrored at random; one in five has a second part playing anim 0. Anim 1 for 0.07 s, anim 2 looped, burning out = anim 3, hidden after 0.23 s. Scale min((count - i) x 0.1, 1) x 0.7 + 0.3 (the first one 1): the ends taper. A flame laid on an object burns out, and all after it, when the object moves.
- **End** (`0x82530ba8`): 5 s after the field is full, or at the host's release `+0x16d`: burn-out from the middle, 0.02 s apart.
- **Boxes** (`0x8252f328`): flames in a row with the same straight normal = one rect, 15 px thick each way and 15 px past both ends; on slopes a 30 x 30 box at every second flame and at the last one.
- **Prominence** (`0x8252e620` -> `0x8252f000` -> `0x82532528`): 0.6 to 3.5 s after the field is full, every 0.15 s, lists in turn, a random flame of all but the ten newest; from pos + 16 n along the normal a chain of up to 30 links, each 8 px on and turned by the same rand(8, 15) degrees (sign random per chain); the next link after rand(0.01, 0.02) s, from the sixth on one update more each time up to 0.1 s; stops at ground 4 px ahead. A link = anim 0 once, additive, scale t x 2.222 (full at 0.45 s), gone at 0.65 s, **drawn pointing back along the chain** (angle pi/2 - a), mirrored on even links; every third link has a box of 16 px x scale each way until 0.55 s. Same hit key 0x20, so one re-hit list with the field.
- Test `coop/phlegethon_test` (flat, wall, ledge, slopes, no floor, burn-out, release); render `_scratch/tools/union_real.gd`.

### State machine (slot26 update `0x8252e750`, phase word `+0x1a4`)
- **phase 0** (once): projects the 3D flame field from the cast point using dir `+0x174`; registers the two shape providers `+0x62` (+dir) and `+0x65` (-dir) via `0x8252fd18` -> **flames spread BOTH ways from the caster**. Sets clock `+0x170`=0, phase=1.
- **phase 1**: lays flames into both providers every `0.02 s` while each list count `< 30`; after the clock `+0x170` reaches `0.64 s`, clock=0, phase=2. (`0x82530c10` picks the next ground point, `0x8252fd18` registers it.)
- **phase 2**: slot5 spawner `0x8252e620` runs (gated on phase==2): every `0.15 s` while clock `+0x170` in `(0.6, 3.5)` it re-adds a flame into the list toggled by `+0x17c` (front/back), at a random slot; flames burn and are re-fed. At clock `>= 5.0` -> `0x82530ba8` kills the flames. `+0x16d` also forces the kill (`0x8252e750` tail); `+0x16d` is the host slot-0 release (`0x82487e28` -> `vt+0x5c` `0x8249c260`), not an enemy hit.
- **phase 3** / drain: when both lists empty (`+0x190`==0 && `+0x19c`==0) set the remove flag `+0x17`=1. Absolute safety: `+0x178` clock > `60 s` -> remove.
- Net active (region present): ~`0.64 + 5.0` ≈ **5.6 s**, then residual flames (~0.15 s) clear. The 1.0 s player lock (o1a=60) ends long before.

### Values (skill base `0x82534a18`, category 9, index 7; unionset row 7)
- o0e 40 -> **power d = 40** (TU; + INT term, x2 Hard; shared formula).
- o0c 8 -> element bit 3 = **FIRE 0x100**; flags `0x82533088` = `0x80200002 | 0x100` = **`0x80200102`** (o08 200 >= 0 -> no `0x20000`). *(the pre-2026-12-08 note "0x80020008" was wrong.)*
- o18 30 -> **re-hit 0.500 s** (`30 / 59.94`); o1a 60 -> player lock **1.001 s**; o14 60 cost; knock |o08| **200**; shared hit key `+0x9f = 0x20`.

## Player attack checklist
- [x] 1. Routines table (vt `0x821ef5c8`): slot5 spawner `0x8252e620`, slot9 Draw `0x8252f1e8`, slot30 Region `0x8252f2d0`, slot26 Update `0x8252e750`, dtor `0x8252e528`. Read + built.
- [x] 2. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04; recheck 2026-12-11 of the 2026-12-08 pass with vtables.tsv + slot N -> Xenon N-1): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - 3D-projected ground field / slope-follow + per-flame swept collision (step 8, roadmap M5/14): shipped one ground flame band `[-reach, +reach]` (`REACH = 100` px each side, `FIELD_TOP = -12`, `FIELD_H = 44`), growing over 0.64 s, full 3.5 s, shrinking 1.5 s (`union_phlegethon.gd:20-27,52-65`).
    - `Shot_PhlegethonProminence` rising pillars (step 8 / PS3 pass, roadmap M5/14): shipped 5 visual-only flame columns inside the band (`union_phlegethon.gd:29,108-118`); their own `SetAttackCollision` hit is collapsed into the single band rect.
    - Looping SE handle / unread cue (step 9 `[~]`, `phlegethon.md:55`, `union_phlegethon.gd:14`): shipped no SE. Recheck settled this: `0x825c0558` / `0x825c07c8` in the ctor are **not** an SE handle (see b).
    - `+0x16d` kill flag (`phlegethon.md:37`, `union_phlegethon.gd:9`): shipped as running the full 0.64 + 3.5 + 1.5 = 5.64 s clock; recheck settled `+0x16d` as host slot-0 release, not a hit flag (see b).
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees on all shipped gameplay: parent + prominence overrides (slot N -> Xenon N-1), two-sided ground field, 4-phase clock (0.02 s lay / 0.64 s build / 0.15 s re-feed in 0.6..3.5 s / 5.0 s kill / 60 s cap), FIRE flags 0x80200102, re-hit 0.500 s, key 0x20, no SE; no gameplay bug.** Two doc/comment corrections + one slot typo (comment-only fix-list `PS3-phlegethon-1`):
    - PS3 twins (EBOOT): **`Shot_Phlegethon`** (`_ZTV15Shot_Phlegethon`, `vtables.tsv:197156`, 39 slots, **6 own slots**, 2 of them 4 B stubs) and **`Shot_PhlegethonProminence`** (`_ZTV25Shot_PhlegethonProminence`, `vtables.tsv:197115`, 39 slots, **6 own slots**, 1 stub). Both inherit `CShot_PlayerShot` (`Wp_Valmanway` / `Wp_SilverGunShell` in `vtables_hierarchy.tsv` are 37-slot inherited-run artifacts).
    - Parent: PS3 3 `Initialize` (`0x0057190c`, 4 B) / 25 `PostInitLoading` (`0x00571910`, 4 B) = stubs -> Xenon 2 / 24 stubs; PS3 6 `UpdateSerial` (`0x00704c38`, 312 B) -> Xenon 5 spawner `0x8252e620` (304 B, `re/xe_decompiled.c:477579`: phase==2, clock in (0.6, 3.5) s, every 0.15 s `0x821c448c` calls `0x8252f000` on the `+0x17c`-toggled list); PS3 10 `Draw` (`0x005a9884`) -> Xenon 9 `0x8252f1e8` (`DrawFlame` `0x8252f238` on both providers); PS3 27 `UpdateParallel` (`0x0070632c`, 2680 B) -> Xenon 26 Update `0x8252e750` (`re/xe_decompiled.c:477636`: phase 0 projects ±dir providers `+0x62`/`+0x65`, phase 1 lays ≤30/list every 0.02 s up to (30+2)*0.02 = 0.64 s, phase 2 kills at ≥5.0 s `0x821d8700` -> phase 3 drains -> `+0x17=1`, 60 s cap `0x821c3000` = `union_phlegethon.gd:39-72`); PS3 31 `SetAttackCollision` (`0x00708cc8`, 152 B) -> Xenon 30 `0x8252f2d0` (88 B, `EntryFlameCollision` `0x8252f328` per provider = swept band). (Doc line 14's "slot18/30" is a typo: PS3 slot 18 is inherited `agcs::GameObject::OnSetVisible`, `vtables.tsv:197175`.)
    - Prominence (`Shot_PhlegethonProminence` = Xenon allocator `0x82532478`, 0x194 B, ctor `0x82532528`, vt `0x821ef660`, `re/xe_decompiled.c:479865`): spawned in Xenon by `0x8252f000:477990` on each 0.15 s re-feed (agrees with `ShotProminence` `0x00704800`). PS3 overrides 3 `Initialize` (`0x006ef970`), 6 `UpdateSerial` (`0x00704584`), 25 `PostInitLoading` (`0x0058b2c4`), 27 `UpdateParallel` (`0x005a1448`), 28 `OnHitObject` (`0x00571aa8`, 4 B stub), 31 `SetAttackCollision` (`0x0064af08`). Own hit collapsed into the band (documented 2D approximation).
    - Correction 1 (SE; `phlegethon.md:55`, `union_phlegethon.gd:14`): ctor `0x8252e370:477534-477535` calls `0x825c0558(id)` (registers the object id in `0x8291da08`, `re/xe_decompiled.c:567191`) and `0x825c07c8(&id, seed)` (seeds the per-object RNG, `:567316`, beside `0x825c08c8`/`0x825c0958`) — the same pair every union ctor runs. No SE play call in the read parent ctor / spawner / Update / Draw / Region / AddFlame (`0x8252fd18`) or prominence Load (`0x82532818`) / Init (`0x82532860`): "no SE" is settled structure, not an unread cue.
    - Correction 2 (`+0x16d`; `phlegethon.md:37`): Xenon `0x8252e750:477905-477907` kills the flames on `+0x16d`, the host slot-0 release (`0x82487e28` -> `vt+0x5c` `0x8249c260`, `re/xe_decompiled.c:381662`), not an enemy hit (slot 0 is not polled by `0x8244ce88`, `:342401-342453`), so the field outlives the 1.0 s lock in both builds.
  - [x] c. More the demo can give for this file: Ghidra reads of `Shot_PhlegethonProminence::UpdateSerial` (`0x00704584`) / `SetAttackCollision` (`0x0064af08`) beside the unread Xenon prominence ctor `0x82532528` / vtable `0x821ef660` can supply the pillar's own hit box / lifetime if roadmap M5/14 later splits pillars out of the band, and `Shot_Phlegethon::AddFlame` (`0x00660f1c`) / `GetNextFlameInfo` (`0x005e7bc4`) can cross-check the slope-follow geometry.
  - [x] d. Settled here: all 6 parent + 6 prominence PS3 overrides mapped to Xenon (incl. proving parent slots 3/25 and prominence slot 28 `OnHitObject` are stubs, and correcting the "slot18" typo); ctor `0x825c0558`/`0x825c07c8` confirmed as RNG/ID init so **no SE** is settled (closes the step-9 unread-cue item; no value change, FACTS.md line 670 stands); `+0x16d` confirmed as host slot-0 release. Left open: exact 3D field / slope-follow geometry and the prominence's own hit box (documented M5/14 2D approximation; needs Xenon `0x82532528` / OPD reads in c, PS3 != Xenon, no values taken from PS3).
- [x] 2/3. (COOP.md, built) shared; player held o1a/59.94 = **1.001 s** (o1a=60).
- [x] 4. **Spawn (CONFIRMED):** single object at the caster BODY CENTRE (`0x82448730`, host `0x8246fb18`), `+0x5f`=1 (active); two shape providers `+0x62` (+dir) / `+0x65` (-dir) = the two halves of the ground flame field. param-1 (ctor param_4) -> dir `+0x174` = +1 (param 0) / -1 (param 1).
- [x] 5. **State machine (CONFIRMED):** 4 phases, constants above. Field laid both ways, re-fed every 0.15 s in (0.6, 3.5 s), killed at 5 s. Outlives the 1.0 s lock.
- [x] 6. **Boxes (CONFIRMED source):** OWN region `0x8252f2d0` registers the two providers (`0x8252f328`) = the swept flame band along the ground (`SetAttackCollisionFromTwoPoints`). re-hit o18/59.94 = 0.500 s, key 0x20.
- [x] 7. power d = o0e 40 (TU); flags **`0x80200102`** (FIRE); knock |o08| 200.
- [x] 8. Draw: real p_sp07 sprites (Geometry above). Before 2026-12-25 (read `0x8252f1e8`/`0x8252f238` = DrawFlame per provider; the 3D flame ring + rising prominence pillars). **2D rebuild** = a ground flame band both sides + flame tongues + rising prominences (roadmap M5/14).
- [x] 9. **Sounds (CONFIRMED — no SE):** ctor `0x825c0558` / `0x825c07c8` are per-object ID registration + RNG seed init (`re/xe_decompiled.c:567191,567316`), NOT an SE handle; no SE play call exists in the parent or prominence routines, so "no SE" is settled structure (no SE played, faithful).
- [x] 10. Edge cases: both providers `+0x62`/`+0x65` freed with the owner (base dtor `0x8252e528` -> `0x8252e580`). Built: frees with owner.
- [x] 11/12. Docs + FACTS; render/test done.

## Godot (M5/14) — BUILT (rebuilt on the real geometry 2026-12-25)
`characters/common/union/union_phlegethon.gd` (`UnionPhlegethon`), pushed by `dual_crush.gd` index 7: everything of "Geometry" above. Flames and links are parts of one object with one re-hit list (they share the hit key). Before: one 200 px band and drawn tongues.

## Shots (rule 9)
- Breakable: **no.** flags `0x80200102` carry no bit 3 / 8; the object registers attack collisions (hit boxes) only, no hurt box. The `Shot_PhlegethonProminence` has `OnHitObject` (it striking enemies), not a hurt box.

## PS3 audit fix list
- [x] `PS3-phlegethon-1` (comment/doc only; godot commit `1fab3c2`; `dual_crush_test` 0 FAIL): (1) `slot18/30 Region` typo fixed to `slot30 Region` (PS3 slot 18 is inherited `OnSetVisible`); (2) `+0x16d` documented as the host slot-0 release (`0x82487e28` -> `0x8249c260`), not an enemy hit; (3) step 9 ticked `[x]` — ctor `0x825c0558` / `0x825c07c8` are per-object ID registration + RNG seed init (`re/xe_decompiled.c:567191,567316`), not an SE handle, so "no SE" is settled structure. No behaviour change.

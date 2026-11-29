# Menace (`last`)

**RESUME HERE (2026-11-14, Opus): 12/12 [x].** Step 4 closed: the palette rows of the glow parts are read from the renderer ("Palette rows" under "Draw overlays (step 4)") and land on the authored ramps of `c_last.col`; step 6 closed: Last Bomb built and 12/12 (LastBomb.md). Not built on purpose: the back-hand part (never shown by the exe). Open outside the checklist: hammer gimmick, arena lock / boss music (roadmap ENEMY_ROUTINES "### Menace"). The older bullets below are history (most closed on 2026-11-03).
- **8 hit / death**: unread = the death dissolve (draw `0x822a0268`, 39 joint timers `+0xf5d4`, set while `+0xf4fe`) and the boss reward call (`0x82247990` / `0x82453960`); read the draw part of state 0x16 first.
- **7 effects**: unread = the debris / spark particle class (`0x8222dd18` ctor of vtable `0x821e08c8`, spec struct from `0x822a8068`: life frand(0.2, 1.2), frand(0.1, 1.5), frand(2, 4), y-velocity rand(-208, -128), frand(15, 25), 2) and the shake call `0x82598c40` vector (10, 3, ...); shared with other bosses (Dust stand-ins everywhere).
- **5 boxes**: weak quad sizes (`0x823c4c40` args in `0x822a81b8`, listing with `ppcd.py`) and the attack-window gating of the pts8 records (what the last argument of `0x823c4c40` does).
- **4 draw**: closed 2026-11-12 (RE): `0x822a0268` = skeleton draw + dissolve + base part draw; overlay state from `0x822a1360` / `0x8229eba8`, section "Draw overlays (step 4)".
- **3 state machine**: picker `0x822a67d0` zone tree: VMX lanes lost in the decompile, needs the `ppcd.py` + `vmx128.mjs` listing (Opus recommended).
- **6 children**: LastBomb is its own enemy (vtable `0x821e31d8`, docs/enemies/LastBomb.md): a full checklist of its own.

**Boss class built 2026-11-03 (Sonnet): `godot/enemies/menace/enemy_menace.gd`, test `menace_exe_test.gd`, render `tests/tools/menace_render.gd`; real boss on 00_02.** Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (grep `last`). Class vtable `0x821e2748` (ENEMY_AI / sf_une.md name shift fixed 2026-10-30). Behaviour notes are not written yet: they go into this doc as the checklist steps are read (one topic per file, CLAUDE.md rule 4).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table: every slot row has a status and every private function row a citation (state table / Godot function / named UNREAD where it is online-only or draw), 2026-11-03
- [x] 2. Spawn (2026-11-03): set.dat param unused, Init 0x8229e148 (no drop, facing -1, weak parts at half HP), Load 0x8229df28 fully read: skeleton scale 2.0, `0x82242600(n)` = OPD anim part n (anims 4 / 1 / 0 / 0xf, glow overlays), `0x82242c88(f)` = OPD frame part f (frames 0 / 3 / 4 / 5 = the head joints 24 / 21 / 25 / 27, drawn at the depth of joint 10 + 0.001 k, i.e. the skeleton draw-list slot), no sound groups; hook built
- [x] 3. State machine: all 24 states built; **picker 0x822a67d0 fully translated 2026-11-03 (Opus, listing + vmx128.mjs, CONFIRMED)**: zone from body points A.x / B.x (700 / 1050 / 1400 low, 3000 / 2650 / 2350 high); zone 4: hammer flag + rect (-550, -1250, 350, -900) -> 0xb; zone 2: x > 1875 ? band x 2 : band x 2 + 1; zone 1: target on the 1875 side of him (tx >= px and px < 1875, or tx <= px and px > 1875) ? (tx >= px ? 2b + 1 : 2b) : (px > 1875 ? (rand%100 > 50 ? 10 : 0) : px > 1170 ? 10 : near block); zone 3: not toward 1875 -> 10, tx >= px: tx < 2350 and coin -> 2b + 3 else 2b + 1, tx < px: tx > 1400 and coin -> 2b + 2 else 2b; zone 0: rects (-300, -300, 50, 0) / (-400, 100, 300, 400) / (-500, 0, 0, 400): rand(0,100) <= 30 -> combo by side, else kick if rand > 20 x swipe counter (+0xf77c) else swipe, else slam / kick 2; no rect: by side against 1875 with coin flips. Near block: see 0x822a6f40 (5 / 7 / 3 / kicks / slam). **Target selection 0x822ab0c0 read 2026-11-03:** offline (mode F off = solo or one player online) it only returns the target player's body middle (0x8224f358); the switch / hammer rects, the rand(0,10000)%100 rolls on +0xf75d / e / f (20 x +0xf778 + 50, 70 x +0xf774 + 30) and the fixed aim points (1540, 415) / (430, 2410) are the online 2+ player branch (not built, online = M9), so zone 4 never happens solo. +0xf763 = rect 550..900 x 1250..1800 on the raw point (aux), x clamped to 1050..2650, +0xf762 = rect 570..2930 x 1800..2000 on the clamped point. During the opening script the early return of 0x822ab0c0 hands back a stack residue that the aux clamps to 1050..2650; built as the picker's own aim (1050, 1360) / (1020, 1360) written by the script steps (the residue itself is not reproducible).
- [x] 4. Draw (closed 2026-11-14): skeleton at scale 2.0 via JntPlayer (draw list from the file), dissolve built (step 8); overlays M1..M7 built 2026-11-12 / 13 ("Draw overlays (step 4)": weak-part glow parts with palette pulse, flinch, burn fade; head frame parts with the tilt, capped at pi / 8; the hand part is never shown by the exe, so it is not drawn); **palette rows read 2026-11-14 (Opus)**: the renderer adds 16 x row to every pixel's palette entry (`0x823d7170`, CONFIRMED), the glow cells use palettes 19 / 2 / 8 and the pulse lands on the authored ramps 19..22 / 16..18 / 23..25 (`menace_overlay_test` checks the mapping, render looked at)
- [x] 5. Boxes (2026-11-03): 16 pts8 records x scale 2.0 (0x823cf090: dist, width and height x +0x20 / +0x24), all flags 3 (hurt + contact 0x40020009), power = ATK (0x823c4c40 last arg; 0 while dying, so **no attack-window gating**), records 0 / 3 / 8 skipped until he has stood up (+0xf75c); 3 weak squares 0x40020008 (chest joint 8 reach -96 angle -0.48 60x60, face joint 22 reach -37 angle -0.98 60x60, knee joint 15 reach -247 angle -1.55 90x90, none for a broken part); asleep (state 0xc, once on the floor +0xf75a): two fixed boxes about the ROOT point (x - 230 .. x + 70, y - 60 .. y + 140) and (x - 290 .. x - 210, y + 30 .. y + 100) (listing 0x822a8238..0x822a84bc decoded with vmx128.mjs: x offset 0 / -250, y offset 0 / 90, x0 = cx - 230 / 40, x1 = cx + 70 / 40, y0 = cy - 60 (0x821f89a0), y1 = cy + 140 / 10), not mirrored. **Root vs ground (0x823d0e48):** the exe object point +0x58 is the skeleton root (+0x3c), the ground point is +0x18 / +0x1c (= set.dat point) with the anchor joint pinned on it in x and y; Godot: node position = ground point, `_root()` = root, JntPlayer.pin_x
- [x] 6. Children (closed 2026-11-14): the only child is LastBomb (own enemy, **RE complete 2026-11-12**: creation `0x8229ddb0` (5 objects at (-100, -100), max HP 1 / 20, no EnemyParam record), launch `0x8229fdb0` (point = joint + L (cos, sin)(joint angle + A), CONFIRMED from the listing), death flag `+0xf3fc` from his OnDeath `0x822a2878`; build = LastBomb.md "Godot fix list" items 1, 2, 7, 9). **Rule 9: Last Bomb breakable YES** (its box flags 0x40020009 carry bit 3, the base hit handler applies DEF 0 to HP 1 / 20; LastBomb.md "Boxes"). Menace has no projectile of his own. Debris pieces are Dust stand-ins. Built 2026-11-12 (LastBomb 12/12, its doc; `last_bomb_test`, Menace wiring in `menace_exe_test`, both green 2026-11-14)
- [x] 7. Effects (2026-11-03): camera shake (PlayerCamera.shake 1.02 s, amp (10, 3), wake (3, 10), N 4..9); debris = 15 p_com00 smoke objects 0x8222dd18 per call (FxSprite.smoke: life frand(0.2, 1.2), scale frand(0.1, 1.5) -> frand(2, 4), rise frand(15, 25), alpha byte 0x30..0x7f, at joint + (rand(-150, 100) / (-100, 150) by facing, 58)); broken-part burn (timer 255 at 153 / s, SE 0xab on every 4th step, a burst emitter per update at joint + reach along the part angle: FxBurst radius 50, frand(0.1, 0.3) s, 2 objects = p_com00 anim 0x3b, scale frand(0.4, 0.8), rotation a + frand(-10, 10) deg with one a = frand(-pi, pi) per emitter, velocity (0, -80) turned by it, acceleration (0, -100), vertical flip on rand(0,100) < 50 (flip byte +0x5a = 2)); all free themselves (test). The rumble calls 0x82444f20 are controller vibration (off by default, not in the project)
- [x] 8. Hit and death (2026-11-03): vt+0x30 0x822a98a8 (weak parts / forced 1 / hammer), vt+0x84 0x822aa640 (wake flag), vt+0x88 0x822a2878 (dying flag, LastBomb slots told to go, base OnDeath 0x82247990 = the shared boss-kill reward path, state 0x16), state 0x16 0x822a6320: anim 0x18 / 0x19 by the anchored foot, SE 0x213, sound manager +0x24 = 1 (boss music stops: music update 0x82599468 state 5 sends stop message 0xd; BgmPlayer.stop_music, fade 1 s INFERRED as the slot switch), the local player says FINISH1 / 2 (0x82453960 with cue 0x10 | rand bit; SePlayer.voice), step 3 SE 0x15e + shake, at the anim end +0x1d3 (boss chest) and +0xf4fe: **the corpse dissolves** (draw 0x822a0268, MenaceDissolve): 25 pieces (table 0x821dc9e8 joint / frame), piece i starts at i <= 0.3 t, each loses its top rows (rows += 1 per update while rows < 3 max(2.5 T - rows / w, 0)) and every removed row falls apart as one particle per source pixel (table 0x821dcba0 (dx, dy, L, A, D): alpha 1 - d / 150 L, offset (dx, dy) x (50 A c + 5) c, c = max(0.1 (R - u) - D, 0), d = 40 (R - u), drawn while d < 150); about 96 s in all. The pixel -> table entry pick hashes screen-space vertex values (camera dependent), replicated as a fixed hash
- [x] 9. Sounds (2026-11-03): every SE call of the class read, ids named from the cue table, all wired and tested (table below); 0x15d has no caller; no voices
- [x] 10. Docs: values tagged here and in FACTS.md; every INFERRED part has a line in ENEMY_ROUTINES "### Menace"
- [x] 11. Render looked at 2026-11-03 (again after the root / ground fix and the dissolve: corpse collapses, then the head piece starts to fall apart as pixels, the rest follows every 3.3 s; `menace_render.gd`, both facings: sleep, wake, ready, combo, jump crouch / rise / air / landing, swipe, kick, knock-back, lying, get-up; death collapses then he is removed; art faces left, mirrored right correctly); no effects of his own to free (debris are Dust stand-ins, hook-spawned bombs only)
- [x] 12. Tests pass (menace_exe_test, stage_00_02_load_test)

## Read from the exe (2026-11-03, Sonnet, stages A + B; Godot class in `godot/enemies/menace/`)
All from the patched exe decompile (`re/xe_decompiled.c`, 0x8229d490..0x822abbb0) and `ppcd.py` listings, CONFIRMED unless tagged. Field offsets from the object base. Constants read from the PE with a float dump (values quoted). Facing: `+0xf4c4` = -1.0 at ctor (faces left, set.dat flip unused); the skeleton art faces left.

**Layout.** Class `last` = **Menace**, boss of 00_02 (set.dat enemy `last` at (2400, 1880), flip 0, param 0 unused), object size 0xf88c, boss flag `+0xec` = 1 (ctor `0x8229d914`), HP 2000 (EnemyParam rec 47; `+0x98` HP, `+0x9c` max HP). Art: `data/opd/boss/last/p_last.opd` (46 frames, 16 OPD anims) + `Last.jnt2` skeleton (39 joints, 123 poses, 30 anims, 16 pts8 records), drawn like Gergoth by the JNT2 player. The skeleton animator object is `+0xf3f8` (ctor `0x823cecc0`): `+0x6c` anim id, `+0x70` start step, `+0x74` play flags (0x62 loop, 0x60 once), `+0x60` speed, `+0x48` bit 1 anim finished, bit 2 loop wrapped, bit 3 step advanced with `+0x58` = the step index just entered (0 -> `+0x88` = step count; so "event n" = step n begins), `+0x3c / +0x40` its position; at the end of every Think the object position `+0x58 / +0x5c` is copied from it (the skeleton root point is the object point). Four sprite-part objects at `+0x108` (glow overlays, OPD anims 4 / 1 / 0 / 0xf). Three weak-part HP floats `+0xf4ac / +0xf4b0 / +0xf4b4` (max `+0xf4b8..`), broken flags `+0xf508 / 9 / a`.

**Load (`0x8229df28`).** `+0xf378` = 1, `+0xf4ec` = 5, `+0x117` = 1, state `+0xf3a4` = 0xc (asleep), sprite path `data/opd/boss/last/p_last.opd`, sound / sprite groups `0x82242600(4, 1, 0, 0xf)`, `0x82242c88(0, 3, 4, 5)` (group meaning not read). **Init (`0x8229e148`).** Facing `+0xf4c4` = -1, `+0xe8` = 3.0, spawner flag `+0xf4f4` = 1; part objects set to anims 4 / 1 / 0 / 0xf; each weak part HP = `+0x9c` x 0.5. No floor drop: the set.dat point is the root point. Driver `0x8229e828`: base driver, then (awake, `+0x1d2`, not `+0xf4fe`) the box registration vt+0x9c.

**State machine (`+0xf3a4`, 24 states; sub-step `+0xf3a8`; Think `0x8229f598`).** State change `0x8229e548(this, state, force)`: offline `state = new` (if < 0x18 and different), sub = 0; while dying (`+0xf3ac`) every request becomes state 0x16. The tick (`0x8229e898`) forces state 0x16 when dying outside states 10 / 0x12 / 0x13 / 0x15 / 0x16.

| state | fn | what it does |
|---|---|---|
| 0 | inline | ready: anim 0 (breath, 2 poses x 130 ticks) looping; when the loop wraps (bit 2) the picker `0x822a67d0` runs |
| 1 | `0x822a2d68` | online wait (timer `+0xf3b0`, target `+0xf4e0`); never entered offline |
| 2 / 4 / 6 / 8 and 3 / 5 / 7 / 9 | `0x822a2f00(n)` / `0x822a32c0(n)` | **punch combos** n = 1..4 (state 2n: anim 1, 2n+1: anim 2; both loop, flags 0x62). Events (step entered): state 2n: step 2 -> 15 debris from joint 0x1f + SE `0x15b` at joint 0x1f, step 6 -> 15 debris from joint 0x23 + SE `0x15b` at joint 0x23; steps 4 and 8 each count one hit (`+0xf768`); state 2n+1 swaps the 2 / 6 roles. When the count reaches n: anim 0xe (n even) or 0xd (odd) once, then the picker at its end |
| 10 | `0x822a3680` | **jump smash**: anim 3 crouch (once, speed 1.0); at its end SE `0x15c` (joint 0x1f), v = (clamp(x - target.x, -400, 400) x 0.625 x `+0xf4c4`, -1000), anim 4 (rise); gravity 1250 (the frame vy first passes -55.6: x 0.5, apex y recorded); anim 5 fall once vy > 0 (gravity 0.5 x 1250 until back under the apex y, then 1250); landing = a ray from joint 35 down 70 px hits ground with vy >= 0: anim 6 once, v = 0, object put on the hit point, 15 + 15 debris (joints 0x1f / 0x23, vx rand(-150, 100) or (-100, 150) by facing), SE `0x15e`, camera shake 1.02 s, rumble 1.0; at the anim end the picker |
| 0xb | `0x822a4070` | **slow jump smash**: same body, anim 3 at speed 0.7 until step 2 then 1.0, clamp +-600, vy -1400 |
| 0xc | `0x822a29f0` | **asleep**: anim 7 loop; wakes when HP < max HP or `+0xf75b` (set by vt+0x84) -> 0xd |
| 0xd | `0x822a2ab0` | **wake**: anim 8 once (step 5: SE 0x15e, shake, rumble, `+0xf75c` = 1), anim 9 once (step 1: SE `0x213` roar), then state 0 and `+0xf764` = 1 (awake) |
| 0xe | `0x822a4ac0` | **swipe**: anim 10 (start step 1 when the anchored foot is 0x1f, 0 when 0x23), once; window `+0xf78c` = 0xd step 4 (SE 0x15f at joint 0xd) .. closed at step 5; picker at the end |
| 0xf | `0x822a4cd8` | **kick**: anim 0xb (start step 2 / 1 by foot) once; window 0x23 step 3 (SE 0x15f at joint 0x23) .. step 4 |
| 0x10 | `0x822a4f48` | **kick 2**: anim 0xc (start step 3), window 0x23 step 4 (SE 0x15a) .. 5 |
| 0x11 | `0x822a51b8` | **slam**: anim 0x1d; window 0x1f step 2 .. 3, step 3: 15 debris + SE 0x15b |
| 0x12 / 0x13 | `0x822a53d8` / `0x822a5af8` | **knocked back** by the hammer (head / body): anim 0xf (0x17), v = (-150 x `+0xf4c4`, -500) / (-500 x `+0xf4c4`, 0), gravity 625; x > 2650 slows vx x 0.9; a ray from the root down finds the ground: anim 0x11, SE `0x15e`, shake, vx x 0.985; at the anim end state 0x14 |
| 0x14 | `0x822a6188` | **down**: anim 0x12 loop, 20 s (`0x820f8cdc`), then state 0x15 |
| 0x15 | `0x822a6258` | **get up**: anim 0x16 once, then state 0 |
| 0x16 | `0x822a6320` | **death** (below) |

**Picker `0x822a67d0`** (offline; VMX lanes damaged, read by hand): `dx = |target.x - x|`, band = clamp(int(dx x 0.00303), 1, 4). **Opening script** (`+0xf760` = 0, counter `+0xf770`): 0: rand(0, 2) != 0 -> state 10 (counter 3), else state 2 (counter 1); 1: state 10 (2); 2: state 2 x band (4); 3: state 2 x band (4); 4: state 10 (5); 5: state 3, script done. **After the script** the zone (`+0xf4e8`): 2 if dx < 700 or x > 3000, 1 if dx < 1050 or x > 2650, 3 if dx < 1400 or x > 2350, else 0 (**CONFIRMED 2026-11-03 with the vmx128 overlay: both operands are Menace's own points, A.x (object + joint 5 + facing x 150, vs the low limits 700 / 1050 / 1400) and B.x (object + joint 0 + facing x -50, vs 3000 / 2650 / 2350), not the player distance**); zone 4 (state 0xb) when the hammer-area flag `+0xf75e / f` is set. Zones then choose among the punch combos (2..9 by band and side), swipe 0xe, kicks 0xf / 0x10, slam 0x11 with rolls rand(0, 100) against 0x33 / 0x32 / 0x1f and the repeat counters `+0xf77c / +0xf778`; the exact tree of zones 0..3 is **INFERRED** from the branch skeleton (roadmap line).

**Target (`0x822ab0c0`).** `+0xf414 / +0xf418` = a player's point, x clamped to 1050..2650 (`0x822a1360` area); flags `+0xf762` (point in 570..2930 x 1800..2000, the arena floor), `+0xf763` (550..900 x 1250..1800, the left platform), `+0xf75e / f` (2189..2625 x 270..450, near the hammer switch). Before the opening script ends the target is the fixed point x 1050.

**Weak parts** (the guide: knee, face, chest). Three hit regions on joints 8 (chest head, idx 0, flag `+0xf508`), 22 (head = face, idx 1, `+0xf509`), 15 (leg upper = knee, idx 2, `+0xf50a`), flags `0x40020008` (hurt), rebuilt every update by `0x822a81b8`; each has HP = max HP x 0.5. A hit on one (vt+0x30 `0x822a98a8` -> `0x822aa030` -> `0x822a9e10`): damage = the normal player damage with **DEF = 0 once awake**, x3 chest / x2 face / x2 knee (x2 / x1.5 / x1.5 in Hard); it lowers the part HP **and the boss HP**; the part breaks when its HP is <= 0 (flag, glow object bursts, `0x822a1360`); a hit on a broken part or anywhere else is the generic path `0x82246df0` with forced damage 1 (the guide: "1 dmg"). Kill = boss HP <= 0. Hammer hits (gimmick `hammer`, attacker type -0x7ffcffbc, `0x822aa278`): head box -> state 0x12, body -> 0x13, damage = part max x (0.5 face / knee, 1.0 chest) + 1; the gimmick is not built (hook `hammer_hit`).

**Pts8 boxes.** 16 records, all flags 3 (body + attack, 0x40020009) in `0x822a81b8` per update; an attack record is live only while it matches the window `+0xf78c` (0xd: record 2; 0x1f: records 0xd, 0xb; 0x23: records 0xe, 10) or `+0xf75c` (standing) holds; records 0, 3, 8 are skipped while not standing. Asleep (state 0xc) two fixed 0x40020009 boxes. Power = ATK `+0x208`. INFERRED: which records are skipped follows the lane-damaged code; the quad sizes of the weak regions (`0x823c4c40` args) are unread (frame size used).

**Children.** The 5 `LastBomb` slots (`+0xf4ec` = 5, handles `+0xf3d0`) are enemy objects (class `LastBomb`, own doc, **not built**) spawned by `0x8229fdb0(slot, kind)` from the aux update (`0x8229eba8`) with probability 1 / 1000 per update (not in states 0xc / 0xd / 0x16): kind 0 at joint 0xb, 1 at joint 0xf, 2 at joint 0x11 (corrected 2026-11-10), point = joint + (len, angle) from a table (rand(0, 4) row), SE `0x160`, then the bomb gets `+0xf3f0` = Menace `+0xa8` x 0.75 and `+0xf3f4` = Menace `+0x208` (its `+0x9c` = max HP 1 / 20 is set at creation by `0x8229ddb0`). **2026-11-12 (Opus):** the launch point is Menace point + joint (x, y) + L x (cos(theta + A), sin(theta + A)) with theta = the joint record angle (s16 x pi / 32768); the `+0xf3f0` value is the bomb's **attack power** (int) and `+0xf3f4` its re-hit time (not a scale / power pair); on his death (`0x822a2878`) every launched live bomb gets `+0xf3fc` = 1 (fade) and the slots are cleared. Full spec and build list: LastBomb.md.

## Draw overlays (step 4, RE complete 2026-11-12, Opus; built 2026-11-12, Sonnet)
Read from the decompile of `0x822a1360` (aux parts, called every update from the aux update `0x8229eba8` while the skeleton exists, `+0xf424`), `0x8229eba8`, Init `0x8229e148`, Load `0x8229df28`, the hit slot `0x822a98a8` and the draw `0x822a0268`; the part positions and the loop over the frame parts were checked in the `ppcd.py` listing (`0x822a1534..0x822a1740`, `0x822a18c0..0x822a197c`; the older note "positions lane-lost" is obsolete: they are plain). CONFIRMED unless tagged.

**What the draw slot does.** `0x822a0268`: (1) when `+0xf424`: places the skeleton at the object point minus its root and solves / draws it (`0x823cef60`, `0x823cffc8`); (2) when `+0xf4fe`: the corpse dissolve (built, step 8); (3) the **base draw `0x82241ba0`** = the two part lists below, each part drawn with the state the aux update gave it; (4) the debug skeleton draw `0x823d01a0` only when the skeleton's debug byte `+0x14` is set (never in play). So every overlay is a normal sprite part; nothing else is drawn by the class.

**Part setters** (sprite part vtables `0x821e1330` frame part / `0x821e1408` OPD-anim part, same slots, read 2026-11-12): vt+0x20 shown, vt+0x38 position = offset from the object point (`+0x10/+0x14`), vt+0x50 uniform scale, vt+0x64 rotation (renderer `+0x38`, rad), vt+0x6c palette row (renderer `+0x54`), vt+0x70 flip, vt+0x78 depth, vt+0x8c colour (RGBA word), vt+0xb0 layer; part `+0x4c` = anim speed (0 = frozen). The skeleton's own joint draw (`0x823d01a0`) uses the same renderer fields: position = joint record (`+4`, `+8`) + object point, rotation = **-angle(record `+0xc`)**, palette = joint byte 3 + skeleton palette base, depth = draw-list depth. A part given "joint j's position and -angle" therefore lands exactly where the skeleton would draw joint j's sprite (Godot: JntPlayer's sprite transform of joint j, `s.position` / `s.rotation`, at body scale 2).

**Init (all parts of both lists).** Scale **2.0**, flip 2 only when the facing `+0xf4c4` > 0 (it stays -1: flip 0), **hidden**, **layer 3**. +0x108 part anims at Init: part 0 anim 4, part 1 anim 1, part 2 anim 0, part 3 anim 0xf (loop flag 1, time 0).

**List +0x108 (OPD-anim parts, created by Load `0x82242600(4 / 1 / 0 / 0xf)`):**
- **Part 0 = the back hand** (anim 4 `hand:b close`, frames 29 / 33 / 34): placed every update at joint 38's position, rotation -angle(joint 38) (`0x8229eba8`); the swipe (state 0xe sub 1, `0x822a4ac0`) sets its speed 1 and restarts anim 4. **It is never shown** (no show call on part 0 anywhere in the class 0x8229d490..0x822abbb0; Init hides it): nothing is drawn. Not to build.
- **Part 1 = chest glow** (joint 8, anim 1 `chest head :hirumi` = frame 12 x 13 ticks, frame 32 x 55), **part 2 = face glow** (joint 22, anim 0 `head:hirumi` = frame 1 x 13, frame 2 x 55), **part 3 = knee face** (joint 15, anim 0xf `leg face hirumi` = frame 44 x 13, frame 45 x 55). For each part k (k = 1 / 2 / 3, weak index i = k - 1, broken flag `+0xf508 + i`, flinch flag `+0xf4f9 + i`, flinch timer `+0xf50c + 4i`, burn timer `+0xf530 + 4i`, pulse `+0xf518 + 4i`, pulse direction `+0xf524 + 4i`), every update, **only while not broken or still shown**:
  - position = joint j's position, rotation = -angle(joint j), shown; depth: chest = joint 8's depth, face = joint 22's depth (the overlay **replaces** the skeleton sprite: joints 8 and 22 get the skeleton hide bit 2 every update), knee = joint 15's depth + 0.001 (joint 15 is **not** hidden: the knee face is drawn over the leg sprite, frame 19).
  - **palette pulse**: if pulse <= 0: direction = +1; else if pulse >= 3: direction = -1; pulse += direction x dt x 6 (a triangle wave 0 -> 3 -> 0 in 1 s, starting at 0 going up); palette row = chest **int(pulse)** (0..3), face **int(pulse) == 0 ? 0 : int(pulse + 13)** (0, 14..16), knee **int(pulse) == 0 ? 0 : int(pulse + 14)** (0, 15..17) (`0x821be748` = 3, `0x821bd5bc` = 6, `0x821df7ac` = 13, `0x821da734` = 14). This is the weak-point glow.
  - **anim speed 0** (frozen on its current frame, frame 12 / 1 / 44 from Init) while the flinch flag is 0 and the part is whole.
  - **flinch** (flag 1 and whole): when the flinch timer <= 0: part k speed = 1 (and the exe restarts anim 1 / 2 / 3 on **part 0**, the hidden hand: a slip with no visible effect; part k's own anim is not restarted); timer += dt; when part k's advance byte `+0x4a` is 0 (its loop point) **and** the timer > 0.5 s: speed 0, timer 0, flag 0. Seen: the hurt frame (32 / 2 / 45) from tick 13 to the loop point at tick 68 (1.13 s), then back to the first frame, frozen. The weak hit (`0x822a98a8` -> `0x822aa030`, a hit on a whole part) sets the flag and the timer to 0 (a hit during a flinch extends it to the next loop point after 0.5 s). The hammer path (`0x822aa278`) sets them the same way.
  - **burn** (broken): colour = (255, 255, 255, int(burn timer)), timer -= 153 dt (`0x821dfe90`) from 255: fades out in 1.67 s, then the part is hidden (face: also `+0xf4f8` = 0, below); the sparks and SE 0xab every 4th step are built (`_burn`). Once hidden the block is skipped: no hide bit any more, so the skeleton's own frame (12 / 1, joint palette) shows again at joints 8 / 22: breaking a part turns its glowing overlay into the plain body sprite.

**List +0xf8 (frame parts, created by Load `0x82242c88(0 / 3 / 4 / 5)`):**
- **Part 0 = frame 0 (`head`, 80 x 80)** at joint 24's position, rotation **-angle(joint 24) - tilt**; depth = joint 10's depth + 0.004.
- **Parts 1 / 2 / 3 = frames 3 / 4 / 5** all at **joint 21's** position (listing `0x822a1574..0x822a16c0`: the joint record is loaded once before the loop), rotation **tilt - angle(joint 21)**; depth = joint 10's depth + 0.003 / 0.002 / 0.001. (In the skeleton file frames 4 / 5 hang on joints 25 / 27: with the parts they are drawn on joint 21's pivot instead, CONFIRMED.)
- While alive (`+0x1d2` == 0): all four shown every update, and the skeleton hide bit 2 is set on joints **24, 21, 25, 27** (their skeleton sprites are replaced). No palette, colour or anim is set on them.
- **Tilt** `+0xf500` (turns the head pieces against each other: frame 0 by -tilt, frames 3..5 by +tilt), updated every update except in states 0xc / 0xd (asleep, waking: unchanged, 0): with T = `+0xf4f8`: if T and tilt < pi / 8: tilt += pi / 8 x (1/30) x 60 dt = **pi / 4 per s**; if not T and tilt > 0: tilt -= pi / 8 x 0.1 x 60 dt = **3 pi / 4 per s**, clamped at 0 (the 2026-11-03 note "0.6 pi / 8 per s" was a misreading); the face-burn block also raises it at pi / 4 per s while the face burns. Then, while the face is whole: T == 0 -> `+0xf504` += 60 dt and T = 1 once it passes **200 ticks** (3.33 s); T == 1 -> `+0xf504` = 0. T goes back to 0 only when the face burn ends. So: about 3.3 s after he wakes the head opens to pi / 8 and stays open while the face is whole; when the face has burned out it closes and stays closed (the counter only runs with a whole face).

**Tilt cap (read 2026-11-13, Opus; listing `0x822a212c..0x822a2158` face-burn block, `0x822a22b4..0x822a2344` normal block):** both raises are capped at **pi / 8**: face burn: tilt < pi/8 -> tilt += pi/8 x (1/30) x 60 dt (one update may overshoot), tilt > pi/8 -> tilt = pi/8; normal (T set): tilt < pi/8 -> the same raise, tilt >= pi/8 -> tilt = pi/8; T clear: tilt -= 3 pi/4 per s, clamped at 0. **Fix list M7 (Sonnet; BUILT 2026-11-13):** `enemy_menace.gd` `_tilt_step`: after each raise, `elif tilt > TILT_OPEN: tilt = TILT_OPEN` (normal block when `tilt_open`, face-burn block); drop the "unclamped as read" comment; test: a 5 s face burn with T set keeps tilt <= pi/8 + one step and ends at pi/8.

**Palette rows (read 2026-11-14, Opus, CONFIRMED).** The part setter vt+0x6c `0x8225c248` stores the row as u16 at part `+0x2c` and renderer `+0x54`; the renderer reads only its low byte `+0x55` in `0x823d7170` (called from the draw setup `0x823d1938`): u offset = byte x 16 (`0x821bdd38`) x 1 / 4096 (`0x821df924`) into the object's 4096-entry `.col` texture, i.e. every pixel's palette entry + 16 x row (Godot `shift_all` + `palette_offset`). The glow frames' cells use `c_last.col` palettes 19 (chest frames 12 / 32), 2 (face 1 / 2) and 8 (knee 44 / 45); the pulse rows give 19..22 (red ramp), 2 / 16..18 (brightening reds) and 8 / 23..25 (pink-purple ramp, row 26 is empty), all authored ramps; no wrap is reached (the wrap rule, modulo 256, is V-OBSERVED since 2026-11-22: FACTS "Sprite palette row"). Test `menace_overlay_test` ("part 0..2: cells on palette ...").

**Menace fix list (BUILT 2026-11-12: M1..M6 in `enemy_menace.gd` `_build_overlays` / `_overlays` / `_tilt_step`, `MenaceOverlay`, `JntPlayer.skel_hidden` + `place_overlay`; test `menace_overlay_test.gd`, render `menace_render.gd`; notes: the face-burn tilt raise is unclamped as read, depth = one z step per 0.001 above the joint, on a facing flip the tilt sign follows the joint rotation):**
- M1. Weak overlays: three Sprite2D parts (chest / face / knee) using frames from OPD anims 1 / 0 / 0xf at scale 2, placed each frame on JntPlayer's transform of joints 8 / 22 / 15 (position, rotation), z at the joint sprite's slot for chest / face and just above it for the knee; hide joints 8 / 22 in JntPlayer while their overlay is processed (`detached` or a hide set; a small JntPlayer hook).
- M2. Palette pulse per part (triangle 0..3 at 6 / s, rows chest int(v), face 0 / int(v) + 13, knee 0 / int(v) + 14) through the indexed palette rows of `c_last.col`.
- M3. Flinch: frozen first frame; on a weak hit (whole part) play its anim at speed 1 until its loop point after >= 0.5 s, then freeze; hits extend it.
- M4. Burn fade: alpha = burn timer / 255 while broken, then hide the overlay and give joints 8 / 22 back to the skeleton (their own frames show).
- M5. Head frame parts: frames 0 / 3 / 4 / 5 on joints 24 / 21 / 21 / 21 with the tilt rotations and depths above; hide joints 24 / 21 / 25 / 27 in the skeleton while alive.
- M6. Tilt state (`+0xf4f8`, `+0xf504`, `+0xf500`) as above, frozen in states 0xc / 0xd; the face burn end clears T. Test: tilt reaches pi / 8 about 3.33 s after waking, returns to 0 after the face burns out.
- The hand part (part 0) is not built (never shown in the exe).

## Sounds (names from the exe cue table, `tools/soundids.mjs`; every call read in 0x8229e548..0x822aafc8)
| id | cue | trigger |
|---|---|---|
| 0x15a | SE_BS_MENAS_CHOP | kick 2 (state 0x10), window on, at joint 0x23 |
| 0x15b | SE_BS_MENAS_FOOT | combo steps 2 / 6 at the foot joint (0x1f / 0x23), slam step 3 |
| 0x15c | SE_BS_MENAS_FUMITSUKE | jump smash launch (joint 0x1f) |
| 0x15d | SE_BS_MENAS_OUT_CHIRI | **not referenced by the class** (no caller found in 0x8229d490..0x822abbb0) |
| 0x15e | SE_BS_MENAS_OUT_HIZA | landing of the jump smash / knock-back, wake step 5, death step 3 (the cue name does not match its use; the code is CONFIRMED) |
| 0x15f | SE_BS_MENAS_PUNCH | swipe window (joint 0xd), kick window (joint 0x23) |
| 0x160 | SE_BS_MENAS_TOOTH | a LastBomb is launched |
| 0xab | SE_EN_FIRE_OUT | a broken part burns (every 4th timer step, at joints 8 / 22 / 15) |
| 0x213 | SE_BS_GEGOS_CRYOUT | wake step 1 and the start of the death (position of the boss) |
No voice bank and no cue strings are used by the class (only the sprite / path strings 0x821e2708 / 0x821e2728). Hit sounds are the generic player-hit cue.

**Draw / dissolve findings (0x822a0268, 2026-11-03, not built):** after the death anim (`+0xf4fe`) the 39 joints dissolve one by one: joint i starts when i <= timer x 0.3 (`+0xf4d0`, 0x822a6320), the joint / frame pairs come from the table at 0x821dc9ec (4 entries are the head frame parts 0x18 / 0x15 / 0x19 / 0x1b), each frame (size x 2) is drawn cell by cell by 0x823d46c8 with per-cell timers (< 50) and alpha 255 (0x821ddf30); the cell maths is VMX-lane code (Opus).

## Godot build (2026-11-03)
`godot/enemies/menace/enemy_menace.gd` (EnemyMenace) draws the JNT2 skeleton at **body_scale 2.0** (new `JntPlayer.body_scale`: joint lengths, sprites, anchorY and the pts8 boxes x2; CONFIRMED from `0x823cffc8` / `0x823cf090`, the anchorY factor is INFERRED). Hook: `StageObjects` STATIC_CLASSES / BOSS_NAMES / REAL_BOSS_STAGES (00_02). Test `menace_exe_test.gd` (asleep, weak parts, DEF 0 and x3 / x2 / x2, forced 1, jump smash, combo, hammer knock-back -> down -> get-up, bomb request, death) and `stage_00_02_load_test`. Render `tests/tools/menace_render.gd` (looked at: curled asleep, standing, kick, knock-back and lying down; faces left). **Anim durations are long** (combo anim 1210 ticks = 20 s, jump crouch 315 ticks): the file's step times at speed 1.0, left as they are. Open items: ENEMY_ROUTINES "### Menace".

## Routines (statuses 2026-11-03)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe last ` (2026-10-31). Every row is still **not checked**: set each to FAITHFUL (read + replicated + tested) / INFERRED (built, name the guessed part) / NOT BUILT (why), add the Godot function, and record what was tried in ENEMY_ROUTINES.md.

Generated by `tools/enemy_routines.mjs last`: class `last`, factory 0x8229dd60, ctor 0x8229d490, vtable 0x821e2748 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x8229dad0 | 0x54 |  | FAITHFUL (Godot free) |
| +0x8 | Load (sprites, sound groups) | 0x8229df28 | 0x1c4 |  | INFERRED: sprite / sound group ids unread; skeleton + scale 2.0 FAITHFUL (setup) |
| +0xc | Free | 0x8229e0f0 | 0x54 |  | FAITHFUL (queue_free) |
| +0x10 | Driver (first frame: stats + Init; boxes) | 0x8229e828 | 0x6c |  | FAITHFUL (EnemyBase _physics_process) |
| +0x1c | Tick (ailments, Think, gravity) | 0x8229e898 | 0x30c |  | INFERRED: ailment / online parts unbuilt; weak-part break flags FAITHFUL (_weak_flags) |
| +0x24 | Draw | 0x822a0268 | 0x10f8 |  | FAITHFUL: skeleton (JntPlayer), dissolve (MenaceDissolve), base part draw = overlays M1..M7 (`_overlays`, MenaceOverlay; palette rows 2026-11-14) |
| +0x30 | Hit received | 0x822a98a8 | 0x568 |  | FAITHFUL for weak parts / body / damage rules (receive_hit); hammer messages via hammer_hit (gimmick unbuilt) |
| +0x48 | Set target | 0x822abbb0 | 0x50 |  | FAITHFUL (target var) |
| +0x4c | Set.dat param | 0x8229ddb0 | 0x178 |  | FAITHFUL (param unused; LastBomb slots as hook) |
| +0x54 | slot 54 | 0x8229e4e8 | ~0x5c |  | NOT BUILT (vt+0x54 unread) |
| +0x68 | Init | 0x8229e148 | 0x3a0 |  | FAITHFUL (_init_state) |
| +0x6c | Aux update (shots, parts) | 0x8229eba8 | 0x9f0 |  | FAITHFUL offline: bomb roll (_bombs), part placement (_overlays); online message poll skipped (M9) |
| +0x70 | Think | 0x8229f598 | 0x818 |  | FAITHFUL states, picker tree INFERRED (_think, _pick_normal) |
| +0x84 | Damaged but alive | 0x822aa640 | 0xa0 |  | FAITHFUL (_on_hit_alive) |
| +0x88 | OnDeath | 0x822a2878 | 0x174 |  | FAITHFUL (_on_death) |
| +0x9c | Register boxes | 0x822a81b8 | 0x15b8 |  | INFERRED: pts8 boxes FAITHFUL, weak quad sizes unread (boxes, weak_boxes) |

Class-private functions reached from the slots (56; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x8229dad0 | 0x54 | +0x0 | 0x8229db28 | dtor, free (queue_free) |
| 0x8229db28 | 0x238 | +0x0 |  | dtor body, frees handles / parts (Godot free) |
| 0x8229ddb0 | 0x178 | +0x4c |  | set.dat param: LastBomb slots, hook on_bomb |
| 0x8229df28 | 0x1c4 | +0x8 |  | Load, setup() |
| 0x8229e0f0 | 0x54 | +0xc |  | Free |
| 0x8229e148 | 0x3a0 | +0x68 |  | Init, _init_state |
| 0x8229e4e8 | ~0x5c | +0x54 |  | vt+0x54 UNREAD (wake clock, not needed) |
| 0x8229e548 | 0x2e0 | +0x1c |  | state change, _to() |
| 0x8229e828 | 0x6c | +0x10 |  | driver |
| 0x8229e898 | 0x30c | +0x1c | 0x8229e548 | tick, _weak_flags / online parts skipped |
| 0x8229eba8 | 0x9f0 | +0x6c | 0x822aaa68 0x822aa6e0 0x822a1360 0x8229fdb0 0x822ab0c0 | aux update, _bombs / _refresh_target |
| 0x8229f598 | 0x818 | +0x70 | 0x822aac60 0x822a7700 0x822a29f0 0x822a2ab0 0x822a67d0 0x822a2d68 ... | Think, _think |
| 0x8229fdb0 | 0x4b8 | +0x6c | 0x822aa6e0 0x822aafc8 0x822d7eb0 | LastBomb spawn point, _bombs (hook) |
| 0x822a0268 | 0x10f8 | +0x24 |  | Draw: skeleton + dissolve (built) + base part draw; read 2026-11-12 |
| 0x822a1360 | 0x1514 | +0x6c | 0x822aa6e0 0x822a7848 0x822aafc8 | aux parts: burn (_burn), overlays + head tilt (_overlays, _tilt_step) |
| 0x822a2878 | 0x174 | +0x88 | 0x8229e548 | OnDeath, _on_death |
| 0x822a29f0 | ~0xbc | +0x70 |  | state 0xc, _sleep_step |
| 0x822a2ab0 | 0x2b8 | +0x70 | 0x8229e548 0x822aafc8 | state 0xd, _wake_step |
| 0x822a2d68 | 0x194 | +0x70 | 0x822a67d0 0x822aa770 | state 1 (online only) |
| 0x822a2f00 | 0x3bc | +0x70 | 0x822a67d0 0x822a7f40 0x822aafc8 | states 2/4/6/8, _combo_step |
| 0x822a32c0 | 0x3bc | +0x70 | 0x822a67d0 0x822a7f40 0x822aafc8 | states 3/5/7/9, _combo_step |
| 0x822a3680 | 0x9f0 | +0x70 | 0x822a67d0 0x822a7700 0x822a7f40 0x822aafc8 | state 10, _jump_step |
| 0x822a4070 | 0xa4c | +0x70 | 0x822a67d0 0x822a7700 0x822a7f40 0x822aafc8 | state 0xb, _jump_step |
| 0x822a4ac0 | 0x218 | +0x70 | 0x822aafc8 0x822a67d0 | state 0xe, _swipe_step |
| 0x822a4cd8 | 0x270 | +0x70 | 0x822aafc8 0x822a67d0 | state 0xf, _kick_step |
| 0x822a4f48 | 0x270 | +0x70 | 0x822aafc8 0x822a67d0 | state 0x10, _kick_step |
| 0x822a51b8 | 0x21c | +0x70 | 0x822aafc8 0x822a7f40 0x822a67d0 | state 0x11, _slam_step |
| 0x822a53d8 | 0x71c | +0x70 | 0x822aafc8 0x822a7700 | state 0x12, _back_step |
| 0x822a5af8 | 0x68c | +0x70 | 0x822aafc8 0x822a7700 | state 0x13, _back_step |
| 0x822a6188 | 0xd0 | +0x70 |  | state 0x14, _down_step |
| 0x822a6258 | 0xc8 | +0x70 | 0x8229e548 | state 0x15, _getup_step |
| 0x822a6320 | 0x368 | +0x70 | 0x822a7700 0x822aafc8 | state 0x16, _death_step (dissolve UNREAD) |
| 0x822a6688 | 0x148 | +0x70 |  | contact-region reset, not needed |
| 0x822a67d0 | 0xf2c | +0x70 | 0x8229e548 | picker, _pick (zone tree INFERRED, lanes) |
| 0x822a7700 | 0x148 | +0x70 |  | ground clamp of the object y (read, not built: INFERRED not needed with the ground anchor) |
| 0x822a7848 | 0x70 | +0x6c | 0x822a78b8 | spark spawn, Dust stand-in |
| 0x822a78b8 | 0x134 | +0x6c | 0x822a79f0 | spark object 0x821e2840, Dust stand-in |
| 0x822a79f0 | 0xfc | +0x6c |  | spark object ctor 0x821e27f8, Dust stand-in |
| 0x822a7f40 | 0x128 | +0x70 | 0x822a8068 | debris at joint, _debris |
| 0x822a8068 | 0x14c | +0x70 |  | debris particle (0x90 object), Dust stand-in |
| 0x822a81b8 | 0x15b8 | +0x9c | 0x822aa6e0 | boxes, boxes / weak_boxes (quad sizes UNREAD) |
| 0x822a9770 | 0x138 | +0x30 |  | hit gate (player in boss room), not needed offline |
| 0x822a98a8 | 0x568 | +0x30 | 0x822a9770 0x8229e548 0x822aa278 0x822aa030 | hit received, receive_hit / hammer_hit |
| 0x822a9e10 | 0x21c | +0x30 | 0x822aa4d8 | weak damage, receive_hit |
| 0x822aa030 | 0x244 | +0x30 | 0x822a9e10 | weak hit, receive_hit |
| 0x822aa278 | 0x25c | +0x30 | 0x822a9e10 | hammer hit, hammer_hit |
| 0x822aa4d8 | 0x168 | +0x30 |  | part HP chip, receive_hit |
| 0x822aa640 | 0xa0 | +0x84 |  | vt+0x84, _on_hit_alive |
| 0x822aa6e0 | ~0x8c | +0x6c |  | u16 angle -> rad helper |
| 0x822aa770 | 0x2f4 | +0x70 |  | online wait message UNREAD (not needed) |
| 0x822aaa68 | 0x1f8 | +0x6c | 0x8229fdb0 | online message poll, skipped |
| 0x822aac60 | 0x118 | +0x70 | 0x8229e548 | online hammer message (state 0x12 / 0x13), skipped |
| 0x822aafc8 | 0xf8 | +0x6c |  | SE at joint, _sound |
| 0x822ab0c0 | 0xaec | +0x6c |  | target gather, _refresh_target (rect flags INFERRED) |
| 0x822abbb0 | 0x50 | +0x48 |  | set target, target var |
| 0x822d7eb0 | 0x164 | +0x6c |  | LastBomb launch (child), hook |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10ac | ref | 0x82250650 0x82382ed8 0x823c6648 | +4 0x823c65b0, +c 0x82239208 | 0x822a81b8 | ;  | |
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x822a81b8 | ;  | |
| 0x821e27f8 | ctor | 0x822a79f0 | +40 0x822a7af0 | 0x822a79f0 | ;  | |
| 0x821e2840 | ctor | 0x822a78b8 0x82309540 0x823096a0 | +3c 0x822a7ef0 | 0x822a78b8 | ;  | |

Shared helpers called (not walked; most-used first):

0x8243f6d0(12) 0x82441b00(11) 0x82441f48(11) 0x825c08c8(10) 0x824d3cb8(10) 0x82440f20(8) 0x823cef60(7) 0x82441518(7) 0x82242798(6) 0x82598c40(6) 0x82444f20(6) 0x823cf6f8(5) 0x823cecc0(4) 0x82755380(4) 0x82755460(4) 0x823c37d0(4) 0x825c0958(4) 0x822abc00(3) 0x8224e700(3) 0x8225cec0(3) 0x8245cd58(3) 0x823c3150(3) 0x825c09a8(3) 0x82227b70(3) 0x825fc588(2) 0x823cf848(2) 0x8228f128(2) 0x82223348(2) 0x8245cce8(2) 0x82448730(2) 0x82523e48(2) 0x82340028(2) 0x823c70a8(2) 0x825a8088(2) 0x82228d38(2) 0x82872dfc(2) 0x82872dec(2) 0x82440ec0(2) 0x82599310(2) 0x822b9c70(2)

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1, Load `0x8229df28`), written by the aux update `0x8229eba8` while the skeleton exists (`+0xf3f8`, `+0xf424`): the first intact weak part, knee (`+0xf50a`, joint 15, A = pi / 2, L = 260) -> face (`+0xf509`, joint 22, A = 2.2689, L = 40) -> chest (`+0xf508`, joint 8, A = 2.618, L = 100): P + joint (x, y) + L x (cos(theta + A), sin(theta + A)), theta = the joint angle (as the LastBomb launch point); all three broken -> P (CONFIRMED; constants `0x821df71c` / `0x821c9024`, `0x821e018c` / `0x821d8f34`, `0x821e0190` / `0x821c4464`); built AIM-2 (`enemy_aim_box_test`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".

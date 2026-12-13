# Whip (weapon type 17): Jonathan's Vampire Killer lash and held whip

Kind: weapon-type. Used by: [Jonathan](../../characters/jonathan.md).
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
### Data (CONFIRMED)
- Weapon row 123 Vampire Killer: item type `o06` = **0x11** (whip), flags `rec+8` = 6 (element bits 1 and 2 -> hit flags
  0x40 | 0x80 through table `0x821ca1e4`; element names not mapped), `rec+0x0c` = 150 (Axe 200, the >= 200 strong-hit input),
  MP cost 0, **re-hit time `rec+0x28` byte 0 = 0x1c = 28 frames = 0.467 s** per target (Axe 45, ATTACK_AND_CANDLES.md 1c),
  ATK min/max `rec+0x1c/0x1e` = **3 / 60**.
- **ATK grows with subweapon levels**: weapon ATK `0x8245d178` = min + (max - min) x sum(mastery) / (9 n) over the character's skill
  ids (COMBAT.md). Jonathan's list (`player_default.def`) = the 12 subweapons, global ids 1551..1562, so
  **Vampire Killer ATK = 3 + 57 x (sum of the 12 subweapon levels) / 108**, 60 with every subweapon at level 9. This is the guide's
  "subweapons level up and raise base stats". CONFIRMED (code + data).
  Corrected 2026-10-26: Jonathan's character record has skill kind **2** (`player_default` `+0x314`; Soma / Alucard 0, Charlotte 1,
  Shanoa 2), and for kind 2 the sum (`0x8245d320`) does **not** read the item nibble: each level is `0x823ca6d8(char, 5, id)` = the
  **use-counter level** of section 4 "Levels" (0 while the subweapon is not owned). CONFIRMED.
- Weapon OPD: `rec + 0x4c + 4*charId` with charId 3 = `rec+0x58` -> byte 0x75 -> **`wp/p_wp75.opd`** (folder `tpm/`), 2 anims, both
  named `mutikou`, 35 ticks each.

### States and anims (CONFIRMED)
| Stance | State | Body anim (swing -> after) | Weapon offset (x, y) |
|---|---|---|---|
| stand | 0x17 | 0xbb OPD 34 (35 t) -> 0xbf OPD 35 (112 t, recovery back to idle frames) | (0, 0) |
| crouch | 0x18 | 0xbc OPD 36 (37 t) -> 0xc0 OPD 37 (69 t) | (0, +16) |
| air, no down held | 0x19 overlay | 0xbd OPD 38 (35 t), no recovery, rising or falling (corrected 2026-11-15: the Enter `0x83131cd0` tests only the held y `obj+0x274`, never vy) | (0, 0) |
| air, down held (diagonal stroke) | 0x19 overlay | 0xc1 OPD 66 (35 t), no recovery (CONFIRMED 2026-11-15, the old pairing guess replaced; V 2026-10-30 render: its hand is where wp75 anim 1 starts) | (0, 0) |

The swing, cancels, landing and re-press rules are the shared ones (ATTACK_AND_CANDLES.md 1b; `CharacterAttack`): request
RequestAttack kind 0 (X), stand / crouch / air overlay, back-dash cancel from 0x17, hurt cancel. Jonathan's DLL returns 0 for
vt+0x418 (no host hold path, weapon drawn **in front** of the body at depth +0.1) and 0 for vt+0x3a4 (rec+0x40 unused) and vt+0x200
(only byte 0 of rec+0x28 is used).

### Stroke pick: horizontal or diagonal (CONFIRMED code + V-OBSERVED)
DLL vt+0x414 (`0x83131590`, asked by the host weapon fire with the item type): for item type 0x11 it returns **1 when the posture
obj+0x134 is 2 or 3 (rising / falling in the air) and the held direction y > threshold (down)**, else 0. The weapon object plays
`wp75` anim 0 + that value: anim 0 = horizontal lash, anim 1 = same wind-up, then a **diagonal-down** whip (frames 22..26).
So **every ground lash (stand, crouch) is horizontal; jump + down + attack is the diagonal one** (V-OBSERVED 2026-10-26, Xenia
captures; the first reading of this section had the posture test inverted).

### Hit boxes per tick (`p_wp75.opd`, x, y w x h from the feet, facing right; mirror `x' = -(x+w)`)
All boxes of a weapon frame are attack boxes (CONFIRMED 2026-11-23: the frame-box walk `0x824844b8` asks the part for every box index; the anim part's getter vt+0xe4 `0x8225d078` refuses only an index >= the frame's box count (`0x8225b9f0`); the 8-byte box record has no class field; same for Soma's weapons, ATTACK_AND_CANDLES.md 1c).
| Ticks | Anim 0 (horizontal) | Anim 1 (diagonal) |
|---|---|---|
| 0-1 | -17,-28 32x12 | same |
| 2-3 | -15,-44 32x24 + -21,-29 16x12 | same |
| 4-5 | -9,-44 28x24 + -16,-29 12x8 | same |
| 6-7 | -12,-43 32x24 | same |
| 8-9 | -16,-48 12x20 + -8,-28 20x12 | same |
| 10-11 | -19,-49 12x20 + 3,-26 16x16 | same |
| 12 | -22,-50 16x24 + 5,-26 16x12 | same |
| 13-14 | -22,-49 16x24 + 5,-27 16x12 | same |
| 15-16 | -12,-51 32x20 | same |
| 17-18 | -9,-57 36x24 + -18,-53 16x28 | same |
| 19 | **-3,-48 76x16** + 2,-55 32x12 (full crack) | 42,-1 16x16 + 24,-29 20x20 |
| 20-34 | **19,-41 64x8** (extended, held to the end) | 42,-1 16x16 + 24,-29 20x20 (24: 17,-28 + 41,-2; 29-34: 21,-25 / 42,-4 ...) |
So the lash winds up over the head for 19 ticks (small boxes above / behind), cracks at tick 19 (reach x 73), and stays out at
x 19..83, y -41..-33 until tick 34. Body and whip anims are both 35 ticks. Power: the weapon object power `0x824519c8` (COMBAT.md).

## Section copy (verbatim)
### Held whip (CONFIRMED code)
- During a lash the DLL sets `obj+0x348 = 1`; the 0x17/0x18 updates clear it when X (held word bit 5) is released. If X is still
  held when the lash ends (anim-end slot with the next state idle 1 / crouch 8 / air 0), the DLL changes to **state 0x2b**.
- 0x2b Enter `0x83131ef8`: anim 0xbb (stand) / 0xbc + 0xc0 (crouch) / 0xbd, or 0xc1 + offset when falling; pushes **effect 10**
  start (`0x8313c1a0(this, 10, 1, &params, 0)`) with params copied from `0x83122238` = {weapon row, **14 links**, start angle,
  **hand x 25, hand y -37**, **link length 4**} (crouch: y -21; air falling: x 18, y -25, angle = obj+0x2c8 x 0.25).
- 0x2b Update `0x831320c8`: while X is held, the newly pressed direction bits go to the host (vt+0x3fc, read back by vt+0x400).
  Releasing X ends it (ground -> idle 1 or crouch 8, air -> fall 0xf) and pushes effect 10 stop. Landing with down held -> idle.
  The state has no walk / jump / attack branch: **Jonathan stands still while holding** (V-OBSERVED in Xenia 2026-10-26, CONFIRMED; air
  holds keep falling with the jump-cut rule).
- **Built 2026-10-26, rope rebuilt 2026-10-26 from V's live Xenia recording** (roadmap M2/07 J2): `BelmontHeldWhip` (`characters/belmont/`, a `CharacterSkill` wrapping the Guard;
  `JonathanAttack._end` starts it when the lash ran out with X down the whole time), tests `jonathan_held_whip_test` + `jonathan_held_whip_replay_test`, render `tests/tools/jonathan_held_whip_render.gd`.
  Gaps (2026-11-23: the held pose and the air start angle were read 2026-11-15, "Held whip details": the body is frozen on the lash's last step, air-down start pi/4); pushes while the rope is moving and with the character facing left are not measured (see "Rope object" below); the host `+0x28` flag is the plain facing;
  no knock-back direction; sound 0x1c = SE `SE_PL_ATK_WIP_SWING` (CONFIRMED 2026-11-15).
- **Host effect 10** (class vtable `0x821e9408`, created by `0x82464070` only when ability bit 0x40 is set; Start `0x82465518`,
  update `0x82465190`, hit `0x82465f20`, draw `0x824652c0`): a chain of 14 links, 4 px apart, anchored at the hand.
  - Start lays the links along the start angle: link i at i x 4 x (cos a, sin a), angle 0 = straight out forward; facing left negates x (corrected 2026-11-15, see "Held whip details").
  - Each new direction press pushes every link (`0x82465cb0` / `bd8` / `e50` / `d80`), resets the swing timer and fires player event 0x1c
    (`0x82453918` -> `0x82250ad8` -> SE play: SE 0x1c, CONFIRMED 2026-11-15). The per-link constants read from the code (up/down 56 + 1.75 i, left/right 64 + 2 i px/s) do NOT describe the real motion; the
    MEASURED impulse is in "Rope object" below.
  - For **1.87 s** after the last press the links move as a rope (`0x82465880`); after that they are re-laid straight from the hand (limp whip). Rope step: MEASURED below.
  - **Damage**: every frame each link registers a **4 x 4 box** (link +-2) on the hit manager with **power = weapon power x 1/6**
    (`0x821ca38c` = 0.1667), the weapon's element flags, re-hit time = global `0x828fe208` (0.4004 s at load). CONFIRMED.
  - **Draw** (`0x824652c0`, RE 2026-10-26, CONFIRMED code): per link the host sprite object (`0x82464fe8`: the sprite of weapon slot 1 = the equipped whip's
    OPD) gets the frame id stored in the link (`+0x14`, set by Start `0x824655a0`: **0 for links 0..12, 1 for the last link = the tip**), placed at
    anchor + link offset, scale 1, drawn once per link. In `p_wp75.opd` frame 0 = 8 x 8 chain link, frame 1 = 16 x 16 tip (centred, ox/oy -4 / -8).
  - **Enter details** (`0x83131ef8`, CONFIRMED): on the ground the velocity is zeroed; in the air only vy (`0x15c`) is set from obj+0x2c4 and the posture is 3.
    Air with down held (`obj+0x274 > 0`) plays 0xc1 with the start angle `obj+0x2c8 x 0.25` (value not traced, the rope is laid straight down in Godot).
  - **Update details** (`0x831320c8`, CONFIRMED): X down -> new direction bits to the host; X up -> ground stand idle 1, crouch 8, air fall 0xf; **floor lost**
    in the stand hold -> air hold (posture 3, anim 0xbd), in the crouch hold -> fall 0xf; **landing** in the air hold with down held -> idle 1, without it the hold
    goes on on the floor (anim 0xbb, velocity zeroed). Hurt states leave it through the normal hit path.
  - **Rope link hit regions `0x82465f20` (read 2026-11-22, Opus AT-P3, CONFIRMED from the decompile)**: one region per link record (`+0x5c`, 0x14 B each, count `+0x44`) at the player's cast point (`0x824486b8`) + the rope offset `+0x4c / +0x50` (x negated when `+0x28` = 2) + the link offset; registered by `0x823c4c40` with re-hit `[0x828fe208]`, power = int(weapon power `0x824519c8(player, weapon id +0x40)` x **1/6** (`0x821ca38c`)), owner = the player, and flags = **side part | element bits**: the side part is **0x80000001** (player-side list, channel bit 0), or 0x40000000 / 0x40000001 only for a possessed player (`+0x93c` set, `+0x93d` clear; without bit 0 when `+0x930` = 1); the element bits = the weapon record `rec+8` (`0x8246c768(weapon id)`, weaponset row) through the exe table `0x821ca1e4` (bits 0..11: 0x20 << i for 0..7, bit 8 none, 0x2000 / 0x4000 / 0x8000; 12 entries, no 0x800000). **No 0x20000** (the lash's negative-knock bit from `rec+0x0c`) and **channel bit 0, not bit 1**. The old "facing bit" reading of 0x40000000 / 0x80000000 was wrong: they are the side bits (COMBAT.md). Godot passes the lash's `attack.flags` to the links (`BelmontHeldWhip`): fix AT-P3-4 (M2/22).
- **Rope object (MEASURED, V's live Xenia log `whip1`, 2026-10-26, tools/ce/whip_log.py; object vtable 0x821e9408, 0x800 bytes per frame, 2053 frames: standing hold, crouching hold,
  Left / Right / Up / Down tapped once each per hold, facing right):**
  - Layout (bytes from the object): `0x3c` f32 swing timer (counts real frame time, +1/60 per frame, **keeps counting past the limp limit**, reset to 0 by a press, 0 at the start);
    `0x4c` / `0x50` hand offset from the feet (25 / -37 stand, 25 / -21 crouch), `0x54` link length 4; `0x64` / `0x68` x / y accumulators of the presses (Left -56, Right +56 into `0x64`;
    Up -64, Down +64 into `0x68`; they only mirror the presses); **13 simulated links from `0x70`, stride 0x14 = f32 [x, y, vx, vy, 0]**, x / y relative to the hand (link 0 at y 4 ... link 12 at y 52
    when hanging, so the 14th "link" of the start params is the anchor itself at the hand), `vx / vy` = this frame's displacement (`pos - previous pos`, exact); at rest ("limp") `vx = 0, vy = 1` is a
    marker; `0x210` / `0x214` copy of link 12 (the tip); `0x218` / `0x21c` anchor in world space = player + hand offset; `0x3a0` / `0x3a4` player position.
  - **Start of a hold:** all links lie in a line straight out **forward** from the hand (x = 4 (i+1), y 0, v 0) and fall like a pendulum (crouch hold: row 1241; the stand hold of the log
    starts mid-swing, same shape). Not "straight down".
  - **Rope step** (once per 1/60 s frame; fit to 499 single-frame transitions, mean error **0.022 px per link per frame**, tip up to 0.5 px at 30 px/frame): `p += v x 0.8412 + (0.0243, 0.5179)`
    for every link, then in order each link is pulled onto the circle of radius 4 around its already corrected parent (link 0 around the hand), `v = p - p_old`. The x part of the gravity is the
    resting lean of 2.7 deg (a settled rope hangs along (0.047, 1)), not noise. Equivalent form: `(v + (0.0288, 0.6157)) x 0.8412`. Alternatives tried (relative-to-parent damping, two-way
    constraint, frame-time scaling) were not better.
  - **Limp:** at the start of an update, if the timer (before adding the frame) is >= 1.87 the links are re-laid straight down (0, 4 (i+1)), v = 0 (marker 0, 1); the last moving frame in the log has
    timer 1.8705..1.8737, the first limp one 1.887..1.905.
  - **Press (from a limp rope, 4 distinct presses x 2 holds, identical shapes):** in the press frame the normal step runs first, then an impulse is added to the link positions and the chain is
    re-constrained; the timer restarts. **Up:** dy = -min(8 (i+1), 48) px per link (the rope flips up, the tip half folds back down, v = -8 (i+1) .. -48); **Right:** dx = 3.97, 7.87, 11.63, 15.18, 18.42,
    21.26, 23.62, 25.45, 26.77, 27.61, 28.04, 28.12, 27.91, dy = -3.52, -6.62, -9.27, -11.42, -13.08, -14.26, -15.03, -15.47, -15.70, -15.79, -15.81, -15.81, -15.82 (post constraint; the rope
    is flung up and forward; the formula behind the table is not found); **Left** = Right mirrored in x (checked at frame 2); **Down** on a hanging rope changes nothing (the Godot Down = mirror of Up, INFERRED; the Xenon press routines below agree it is the sign-mirror of Up, only a live Xenia capture of Down on a rope would close it fully -> M4/11 (live Xenia capture)).
  - **Residual of the rebuild** (`jonathan_held_whip_replay_test`, max error over links 4 / 7 / 13 vs the log, px): hold start 0.0 (n=2), 0.1 (5), 1.0 (10), 2.8 (15), 5.8 (20), 7.1 (30), 8.6 (60); right press
    0.4 (2), 4.0 (5), 3.2 (10), 0.9 (15), 10.9 (30), 5.9 (45), 1.5 (90); up 3.5 (15), 7.1 (20), 25 (30, fold), 4.0 (60), 1.4 (110). The fling is chaotic (small frame-time jitter), so the free tip
    can differ by ~10 px for a few frames; the settled rope matches to ~1-3 px, the limp frame to the step.
  - **Not measured (open, roadmap J2):** a press while the rope is still moving (assumed: the same impulse is added to the current positions); facing left (assumed: Left / Right = screen side, whole
    rope mirrored); air hold (rope start, hand (18, -25) variant, anim 0xc1, press while falling); two directions at once (assumed: impulses add).

### Rope press routines (Xenon read 2026-12-12, Opus, M8/04; settles the J2 press-formula / Down-path / air-down questions)
The host-held-direction word (DLL vt+0x400) drives four press routines through the dispatcher `0x824656d8`: **bit 1 -> `0x82465cb0`, bit 2 -> `0x82465bd8` (up/down pair, step `0x821ca378` = 1.75), bit 4 -> `0x82465e50`, bit 8 -> `0x82465d80` (left/right pair, step `0x821d8f38` = 2.0)**. Each routine loops over all `+0x44` links and adds, via `0x82367e00` (`pos.x += v.x; pos.y += v.y`, a plain 2D add, read), a **linear per-link impulse ramp** `base ± step * i` (the 56 + 1.75 i / 64 + 2 i constants the MEASURED section read from the code), then resets the swing timer `+0x3c` = 0 and fires player event 0x1c (SE `SE_PL_ATK_WIP_SWING`). After the add, the normal rope step `0x82465880` re-constrains every link onto the 4 px circle of its parent (`0x824d3cb8`) — so the on-screen (and MEASURED) positions are the **post-constraint** output, which saturates (the raw ramp does not). Conclusions:
- **Down is not its own physics.** The two directions of each axis are the **same routine with the opposite-sign step** (`0x82465cb0` + / `0x82465bd8` -; `0x82465e50` + / `0x82465d80` -). So Down (`0x82465bd8`) is the sign-mirror of Up (`0x82465cb0`) — the PS3 split `SetUp`/`SetDown` + `CalcNormalPos`/`CalcDownPos` is just the per-direction setters feeding the shared constraint, not a distinct Down formula. The shipped "Godot Down = mirror of Up" **agrees** with the Xenon; "Down changes nothing on a hanging rope" is the constraint absorbing a downward push on an already-hanging chain.
- **Press-impulse formula** = linear per-link ramp (added to positions) + the existing 4 px constraint. The MEASURED table is exactly that output, captured from live Xenon, so the shipped table **is** the Xenon's own result. No divergence (the earlier "formula behind the table not found" is now explained: the table is the post-constraint image of the linear impulse).
- **Air-down start angle** = the lay routine `0x824655a0` places link i at `(i·cos(angle)·len, i·sin(angle)·len)` using the passed angle directly (`0x821df71c` = pi/2 feeds cos; `+0x48` = angle, `+0x54` = len; x negated when `+0x28` = 2 facing left): angle 0 -> straight forward, **pi/4 -> down-forward**. Jonathan's air-down Enter passes `obj+0x2c8 · 0.25` = pi/4 (obj+0x2c8 = pi). Shipped W2 lays pi/4 -> **agrees**.
- CLEAN: no numbered fix. (Open still only the live-capture extras: press while moving, facing-left, two-at-once, air presses — roadmap J2; these need a V log, not the demo.)

### Can Jonathan swing from his whip at hook points? **No** (CONFIRMED by code)
- The magnet grab ("Swing Whip", guide: Julius only, "allows you to grab metallic orbs in the background") is host code
  `0x824527f0`: while the whip is out it tests the weapon frame boxes against magnet points (`0x823c3440`) and on a hit calls DLL
  vt+0x224 to attach. It runs only when the DLL has **ability bit 0x200** (also gates the extra RB weapon button in `0x82450860`
  and a 0x58-byte effect in `0x82464070`).
- Jonathan sets 0x41, Richter 0x41, **Julius 0x241**. Jonathan's own states (0x25..0x2b) are all identified above and none is an
  anchor swing (Shanoa's Magnes is a separate DLL state with an 80 px break / 384 px radius, absent here: no such constants in
  dllJonathan). The guide lists Jonathan's special as Guard and Julius's as Swing Whip.
- What Jonathan does have is the **held, steerable whip** above (likely what V remembers).
  states for stand, jump and crouch, Guard, a Sonic Strike ready + attack pair, and no magnet code for Jonathan (nor Julius). Roughly
  the same shape as the original; its values were not compared (none are needed as placeholders).

## Routines table (checklist step 1, Opus 2026-11-15)
States from the init `0x83130090` (`p[0x17 + state]`, characters/jonathan.md "Routines table"); host side from ATTACK_AND_CANDLES.md 1b-1c.
| Routine | Address | What it does (read 2026-11-15) | Status | Godot |
|---|---|---|---|---|
| 0x17 stand Enter | dllJonathan `0x83131828` | request kind 0 (X): anim 0xbb, recovery 0xbf, `obj+0x348 = 1` (X-kept latch), weapon offset 0; kinds 2..5 = subweapon throw (subweapon docs) | FAITHFUL | `JonathanAttack` / `BelmontWhip._on_swing_start` |
| 0x17 Update | `0x83131940` | shared ground attack update `0x8313b6f0`; X released (held word bit 5 clear) -> `obj+0x348 = 0` | FAITHFUL | `BelmontWhip._physics_process` (`x_kept`) |
| 0x17 AnimEnd | `0x83131a38` | shared `0x8313b820` (next request 0 -> idle 1 with the recovery anim); latch still set and next state idle 1 -> **0x2b** | FAITHFUL | `BelmontWhip._end` -> `BelmontHeldWhip.begin` |
| 0x18 crouch Enter / Update / AnimEnd | `0x83131aa8` / `0x83131c08` / `0x83131c68` | anim 0xbc, recovery 0xc0, weapon offset y +16 (`0x83122de8`); same latch; AnimEnd: next state crouch 8 -> 0x2b | FAITHFUL | same |
| 0x19 air Enter | `0x83131cd0` | **anim 0xbd, or 0xc1 when the held direction y `obj+0x274` > 0 (down held)**; vy is not looked at; latch set | **Godot differs** (picks 0xc1 also when falling without down) | `BelmontWhip._on_swing_start` (fix W1) |
| 0x19 Update | `0x83131e10` | shared air update `0x8313b398`; latch cleared on X release | FAITHFUL | `CharacterAttack` |
| 0x19 AnimEnd | `0x83131e70` | next request 0x13 / 0x14 (landing) clears the latch (no held whip from a landing cut); latch and next state air 0 -> 0x2b | FAITHFUL | `CharacterAttack` landing cut (`_end` without `ran_out`) |
| Stroke pick vt+0x414 | `0x83131590` | item type 0x11, posture 2 / 3 and held y > 0 -> wp75 anim 1 (diagonal), else 0 | FAITHFUL | `BelmontWhip.stroke_for` |
| Weapon sound gate vt+0x41c | `0x831364c8` | `li r3, 1`: the weapon sound rec+0x2e (Vampire Killer **27 = `SE_PL_ATK_WIP`**) plays at every lash | FAITHFUL | `CharacterAttack.weapon_se` |
| 0x2b held Enter | `0x83131ef8` | see "Held whip" and "Held whip details (2026-11-15)" | FAITHFUL except W2 / W4 | `BelmontHeldWhip.begin` |
| 0x2b held Update | `0x831320c8` | X down: new direction bits to the host (vt+0x3fc); X up: ground -> idle 1 / crouch 8 **with the recovery anim** (Enter's `piVar[5]`: 0xbf stand and air, 0xc0 crouch), air -> fall 0xf; floor lost / landing branches; air rise damping | FAITHFUL except W3 / W4 | `BelmontHeldWhip._skill_update` / `_end_hold` |
| Host weapon fire / hit object | exe `0x8246f5c0`, `0x82450fa8`, power `0x824519c8` | weapon object at the player, wp75 frame boxes, flags, re-hit `rec+0x28` byte 0 | FAITHFUL (shared) | `CharacterAttack` |
| Effect 10 Start | exe `0x82465518` -> `0x824655a0` | lays the links: **link i at i x len x (cos a, sin a), x negated when the sprite is mirrored** (`0x82449f80` -> `+0x28 = 2`); sin = `0x822d2870`, cos = sin(a + pi/2) (`0x821df71c`) | FAITHFUL on the ground (a = 0); air-down a = pi/4 built (W2, `jonathan_whip_fix_test`) | `BelmontHeldWhip._lay_rope` |
| Effect 10 Update | exe `0x82465190` (rope step `0x82465880`) | rope step, limp after 1.87 s | MEASURED (rope fit) | `BelmontHeldWhip._step` |
| Effect 10 press | exe `0x82465cb0` / `bd8` / `e50` / `d80` | per-link push, timer reset, **SE id 0x1c = `SE_PL_ATK_WIP_SWING`** at the player (`0x82453918` -> `0x82250ad8` -> SE play `0x82599310`) | MEASURED (impulse) + CONFIRMED (SE) | `BelmontHeldWhip._press` / `_step` |
| Effect 10 hit | exe `0x82465f20` | 4 x 4 box per link, power / 6 (`0x821ca38c` = 0.16667), re-hit 0.4004 s | FAITHFUL | `BelmontHeldWhip._hits` |
| Effect 10 draw | exe `0x824652c0` | link frame 0, tip frame 1 of the whip OPD | FAITHFUL | `BelmontHeldWhip._place_rope` |

### Held whip details (read 2026-11-15, CONFIRMED code unless tagged)
- **Air start angle (closes roadmap J2 item 3 in part):** the air hold Enter with down held writes angle = `obj+0x2c8 x 0.25` (`0x83122dd8`) with `obj+0x2c8` = pi (PLAYER_PHYSICS.md field list) -> **pi/4**, hand x 25 - 7 = **18** (`0x83122e04`), y -37 + 12 = **-25** (`0x8312219c`). With the Start formula that lays the rope **45 deg down-forward** (link i at (2.83 i, 2.83 i) px from the hand, facing right). Every other hold starts at angle 0 (straight out forward, matches the measured log). Same shape as Julius's air down-forward (+pi/4, FACTS).
- **Facing:** Start negates the link x when the player sprite is mirrored (facing left), not y (the old line "facing left mirrors y" was wrong). Godot keeps the rope in the facing-right frame and mirrors x at use: same result.
- **Held pose:** every hold Enter and the landing switch write the anim with the restart flag `obj+7 = 1`, speed `obj+0xc = 0.0` and end time `obj+0x10 = -1.0` (host `0x82449c30`: speed vt+0x388 -> sprite `+0x20`; restart `0x824476b8`: vt+0x38c < 0 -> the anim's own length into sprite `+0x6c`). The lash anims are mode 0 (animmap: 0xbb / 0xbc / 0xbd / 0xc1 all mode 0 = play once). With speed 0 the body **does not animate during the hold**; the frame shown is the lash's last step (frame 178, the extended-arm pose that matches the hand anchor 25, -37). Sprite `+0x6c` is a one-shot start time (CONFIRMED 2026-11-23, anim restart `0x823d1f10`: when `+0x6c` > 0 the clock `+0x68` starts there and `+0x6c` is cleared, else the clock starts at 0, or at the end for a reverse anim), so the restart with `+0x6c` = the anim length starts the lash at its end; Godot holds the last frame: FAITHFUL. Closes J2 item 4.
- **Release recovery:** Enter stores the recovery anim in the state (`piVar[5]`: stand 0xbf, crouch 0xc0, air 0xbf) and the X-up exit passes it to ChangeState (idle 1 / crouch 8, as the lash AnimEnd `0x8313b820` does): **a ground release plays the recovery anim 0xbf / 0xc0**; a landing with down held exits to idle 1 with none; the air release goes to fall 0xf with none. Godot plays no recovery after the hold (fix W3).
- **Air hold vertical speed:** Enter keeps vy and sets the mover accel `+0x15c` = gravity `obj+0x2c4` (no clamp). Update: while the previous state `obj+0x240` is a jump state 0xb / 0xc and vy < 0: if vy < -32 then vy = vy x (1 - 12 dt) (`0x8312214c` = -32, `0x8312219c` = 12, dt `obj+0x234`); once vy >= 0 it is set to 0 (then gravity). Godot zeroes an upward vy at the hold start (fix W4). Whether `obj+0x240` still holds the jump state here depends on the 0x19 overlay leaving `obj+0x23c` alone (not traced; Julius's doc reads the same damping as active).
- Landing in the air hold: landing SE through `0x8313d118(0)` (floor kind `obj+0x2d8`: SE 8..0xd `SE_PL_LAND_1..6`; Godot's normal landing plays LAND_1, shared gap).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: section "Routines table" (2026-11-15).
- [x] 2. Costs and gates: MP / hearts 0 (`rec+0x24` 0); lash from stand / crouch / air through request kind 0; back-dash cancel and art buffer are the shared core; the held whip needs X held from the lash start (`obj+0x348`) and a lash that ran out (not a landing cut, not a hurt). Godot: same.
- [x] 3. Cast state: lash states read and built; W1 air anim pick, W3 release recovery, W4 air hold vy built 2026-11-16 (`jonathan_whip_fix_test`).
- [x] 4. Spawn: weapon object at the player (shared), effect 10 params `0x83122238` = {row, 14, 0, 25, -37, 4} (CONFIRMED values), crouch y -21, air-down (18, -25) angle pi/4; W2 air-down start angle pi/4 built 2026-11-16.
- [~] 5. Object state machine: rope step / limp / press from rest MEASURED and built; re-hit 28 frames (lash), 0.4004 s (links). Open (roadmap M2/07 J2, needs a V log): press while the rope moves, facing left presses, two directions at once, air presses. The code's per-link push constants (56 + 1.75 i / 64 + 2 i) are the **raw** per-link impulse (added to positions by `0x82367e00`); they do not reproduce the measured impulse directly because the 4 px constraint then re-solves the chain (read 2026-12-12, "Rope press routines"), so the measured post-constraint table stays the faithful build.
- [x] 6. Boxes (rope link flags 0x80000001 | element bits built AT-P3-4, `jonathan_held_whip_test`): wp75 frame boxes per tick (table above), diagonal anim 1 boxes, rope 4 x 4 per link; flags 0x40 | 0x80 (rec+8 = 6) | 0x20000 (rec+0x0c 150); power = weapon power, links / 6. Hits breakable shots through `CharacterAttack._apply_boxes` (walks `stage.bones`, rule 9). ~~Open: the facing bit 0x40000000 / 0x80000000 of the hit flags~~ (read 2026-11-22 AT-P3: those are the side bits, no facing bit exists; the lash flags come from the weapon builder; the **rope links** use their own flags 0x80000001 | element bits, no 0x20000: "Rope link hit regions" above, build AT-P3-4; tick this step when built).
- [x] 7. Damage: ATK = 3 + 57 x (sum of the 12 subweapon levels) / 108 (built `BelmontWhip.mastery`), player ATK formula (COMBAT.md), element bits 1 and 2; links power / 6.
- [x] 8. Effects and draw: weapon sprite in front of the body (+0.1), wp75 anim 0 / 1, rope link / tip frames, held pose frozen on the last lash step (read 2026-11-15). Rope sprites are children of the player (freed with it).
- [x] 9. Sounds: lash SE 27 `SE_PL_ATK_WIP` (rec+0x2e, vt+0x41c = 1) at the swing start; attack voice ATK1..4 (shared 30 % roll); held press SE 0x1c `SE_PL_ATK_WIP_SWING` (CONFIRMED 2026-11-15: `0x82453918` -> `0x82250ad8` -> `0x82599310` is the SE play); hold landing SE LAND_1..6 by floor kind (shared gap: floor kind writer, art docs).
- [x] 10. Edge cases: hurt / death end the lash and the hold (normal hit path); a landing cut ends the air lash without the hold (`0x83131e70`); floor lost in the stand hold -> air hold (anim 0xbd), in the crouch hold -> fall; landing with down -> idle; co-op: per-player state and effect object.
- [x] 11. Docs: FACTS lines (whip lash, held whip) updated 2026-11-15; open items in roadmap M2/07 J2 and M2/22 (S2).
- [x] 12. Render + test: `godot/tests/tools/jonathan_render.gd`, `jonathan_held_whip_render.gd`; tests `jonathan_whip_test`, `jonathan_held_whip_test`, `jonathan_held_whip_replay_test`. W1..W4: `jonathan_whip_fix_test` (2026-11-16).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (names 2026-12-12 Sonnet; the open press / Down / air-down items then **settled from the Xenon** 2026-12-12 Opus, M8/04; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    (1) rope press **Down** on a hanging rope = mirror of Up — **settled** (Xenon `0x82465bd8` = `0x82465cb0` with the opposite-sign step; "Rope press routines" above). (2) Air hold down-held start angle `obj+0x2c8 x 0.25` = pi/4 — **settled** (lay routine `0x824655a0` uses the angle directly; shipped W2 lays pi/4, not straight down). (3) The press-impulse formula behind the measured table — **settled** (linear per-link ramp + the 4 px constraint; the MEASURED table is its post-constraint output). (5) Shared gaps still open: landing SE by floor kind, the `obj+0x240` gate in the W4 rise damping (not traced; not demo-settleable). Live-capture extras (press while moving, facing-left, two-at-once, air presses) stay in roadmap J2 (need a V log, not the demo).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN.** Names: the lash (0x17 / 0x18 / 0x19 incl. the air down-held 0xc1 variant) = `JonathanAction_AttackStand` / `AttackSit` / `AttackAir` started by `Player::ReqMainWeaponAtk`, hit object `WeaponNormal` (see weapon-type/sword.md b); the held whip (0x2b) = `JonathanAction_Chain` (+ `Initialize` / `Update` / `onFinishAnime`, our Enter / Update / AnimEnd triple); rope = the host effect `PLAYER::EFFECT::Chain` (`SetUp` / `SetDown` / `SetLeft` / `SetRight` = the four press routines `0x82465cb0` / `bd8` / `e50` / `d80`; `CalcNormalPos` / `CalcDownPos` = lay `0x824655a0` + the constraint; `SetCollision` = the 4 x 4 link boxes `0x82465f20`; `UpdateChain` = step `0x82465880`; `PlaySE` = event 0x1c; `Draw` = `0x824652c0`) = our effect 10 — **and the Xenon bodies were read (above) and agree**: Down = sign-mirror of Up, air-down = pi/4, impulse = linear ramp + constraint. Jonathan's other actions (`Upper`, `Knee`, `Kick`, `SonicAttack`, `GuardStand` / `GuardAir`) are character arts, out of scope (M2/22). No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names gave the `PLAYER::EFFECT::Chain` method split (`SetUp/Down/Left/Right`, `CalcNormalPos/CalcDownPos`) that pinned which Xenon routine is which direction; reading those Xenon routines then settled the open items. No new values (the PS3 symbol index carries no data tables). A PS3-ELF Ghidra read is no longer needed — the Xenon agrees with the shipped build.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Settled from the Xenon (routines above): Down = opposite-sign twin of Up, air-down start pi/4, press = linear ramp + 4 px constraint = the MEASURED table. These were already shipped correctly, so no finding flips a tag and **FACTS.md is unchanged**; the rope positions remain MEASURED (the faithful representation; the Xenon only confirms the generating formula). Left open (not demo-settleable): the live-capture J2 extras and the two shared SE / damping gaps.

## Sonnet fix list (whip, 2026-11-15)
1. [x] **W1** `BelmontWhip._on_swing_start`: air body anim = `air_fall_anim` (0xc1) **only when down is held** at the lash start (`aim().y > 0`), else `air_rise_anim` (0xbd), whatever vy (dllJonathan `0x83131cd0`: `0xbd + 4 if obj+0x274 > 0`). Drop the `falling()` term for Jonathan. Richter / Julius have their own Enters: make it a per-character flag and keep their rules unless their docs say the same. Test: a falling air lash without down plays the OPD of 0xbd.
2. [x] **W2** `BelmontHeldWhip._lay_rope(true)` for `Pose.AIR_DOWN`: links at `i x 4 x (cos(PI/4), sin(PI/4))` (facing-right frame), hand (18, -25) as now (exe `0x824655a0`, Enter `0x83131ef8`). Other poses angle 0. Test: air-down hold link 13 at (36.8, 36.8) from the hand before the first step.
3. [x] **W3** `BelmontHeldWhip._end_hold` on the ground (X released; not the landing-with-down exit): start the recovery anim as a lash that ran out does: stand and air-started holds 0xbf, crouch hold 0xc0 (`attack.recovery`, `recovery_crouch`, `recovery_left` as in `CharacterAttack._end`). Test: release in the stand hold -> `attack.recovery` = OPD of 0xbf.
4. [x] **W4** `BelmontHeldWhip._air_start` at the hold Enter: do not clamp vy; keep the jump's vy and gravity; each 1/60 s while vy < -32 (hold entered from a jump): vy *= (1 - 12 dt); when vy >= 0 in that branch set 0. The stand-hold "floor lost" case starts from the current vy. Test: a hold entered at vy -200 keeps rising for a few frames.

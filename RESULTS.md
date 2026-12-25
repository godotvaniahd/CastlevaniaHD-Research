# Stage end and Results scores

Exe 0.0.2.4, read with `tools/ghidra/ppcd.py` / Q.py on `tools_ext/projv` (2026-10-17). Godot: `godot/stage/stage_session.gd`, `godot/ui/screens/results_screen.gd`, test `godot/tests/stage/session_test.gd`. Player view: FACTS.md (V, roadmap 02), refs `docs/ref/results/`.

## Counters (save object `0x82223348()`)
| field | meaning | adder / getter | CONFIRMED |
|---|---|---|---|
| +0x4b58 | Kill Score | add `0x82223e70`, get `0x82223f00` | yes |
| +0x4b7c | Gold Score | add `0x82223f68`, get `0x82223ff8` | yes |
| +0x4ba0 | Item Score | add `0x82224060`, get `0x822240f0` | yes |
| +0x4bc4 | No Damage Bonus | `0x8247b520` | yes |
| +0x4bc8 | Time Bonus | `0x8247b538` | yes |
| +0x4bcc | no-damage flag (byte) | set at stage start `0x824794dc`, cleared on a hit of the local player `0x8244e318` (+0x930 == 1) and at `0x8245b9dc` | yes |
All six are reset at stage start (`0x824794d0`). Each console counts its own (online too); a replay copies them back from the film (`0x82476a40`, below). V 2026-11-08: online scores are PER PLAYER (own kills / gold / items, own No Damage bonus, own Total), which is also what the exe does (corrected 2026-12-06, M5/30); Godot keeps one counter set per console (COOP.md "Stage clock and scores").

## Co-op score ownership and copy timing (M5/25 2026-12-06; flag reading CORRECTED 2026-12-06 by M5/30)
The open piece of M5/25 (caller / timing of the copy `0x82476a40`, kill credit, what the Results screen reads for other players) is read from the exe. **Correction (M5/30, [NETCODE.md](NETCODE.md) 4 / 6):** the first reading took save `+0xfc8` for "client" and `[0x8291d9c0]` for an online sync object; both are wrong. `+0xfc8` = **replay playback** and `[0x8291d9c0]` = the **film (replay) object**, so the "publish / copy" is film record / playback, not host -> client.

- **Flags** (save object): `+0xfc8` = this stage is a **replay** (set by the solo session task `0x8247f938` at exe line ~376231: book page `0x22` = stage start -> 0, page `0x23` = replay start -> 1; menus/loading.md, CONFIRMED; the 0x22 / 0x23 are book page ids, not session roles). `+0xfc6` = solo / offline play (the stats session `0x82442f00` is created only with it; online code paths test `+0xfc6 == 0`, e.g. the stage loop's session checks, menus/results.md "online (`+0xfc6` == 0)"). `0x82223dd0` = `+0xfc6 != 0 && +0xfc8 == 0` = **recording a film** (solo, not a replay). CONFIRMED (`Function_82223dd0`, `0x8247f938`).
- **Timing — only at the end, once.** The film write / read run in the game-flow state machine `0x82479be0` **state 18** ("bonuses and records"; RESULTS.md flow line 31), once per stage after the result splash and the 0.5 s fade-to-black, **before** the Results page. CONFIRMED (only callers of `Function_82476960` / `Function_82476A30` are at that one state).
- **Not a replay (`+0xfc8 == 0`, solo and online alike)**: on a clear (`param[0x25] > 0`) outside Survival it adds No Damage Bonus (+10000 into `+0x4bc4` if `+0x4bcc` still set) and Time Bonus (into `+0x4bc8`), computes Total = kill + gold + item + nodamage + time, writes the per-chapter **best time** (min-kept) and **best Total** (max-kept) into the save records region (`+0x1018 + chapter_index*4`, chapter from stage state `[0x8291d9c8]+0x10`); while recording a film (`0x82223dd0`) it also stores the five counters + Total in the film (`Function_82476960`: `0x8291d9c0 + 0x24` fields +0x68 kill, +0x6c gold, +0x70 item, +0x74 nodamage, +0x78 time, +0x34 = Total). CONFIRMED.
- **Replay (`+0xfc8 != 0`)**: computes nothing; **copies** the counters back out of the film (`Function_82476A30` @ `0x82476a40`: +0x68/+0x6c/+0x70/+0x74/+0x78 -> save +0x4b58/+0x4b7c/+0x4ba0/+0x4bc4/+0x4bc8) and skips the record save, so a replay never changes the records (SAVE.md "not in a replay" agrees). CONFIRMED.
- **Online co-op therefore**: every console computes its own counters and Total and saves its own records; nothing copies the host's counters. CONFIRMED.
- **Kill credit (CONFIRMED, upgrades the INFERRED tag).** The Kill Score adder is called from the enemy-death scorer only when **solo** (`0x8243f6d0` == 0) **or online and the enemy's killer is the locally-controlled player** (`0x8224e700(enemyHandle)` resolves the enemy's attacker reference to a player object and returns true only if that player has `+0x930 == 1`). So each console tallies only its own player's kills (point value = EnemyParam rec+0x18, the EXP column); solo counts every kill. This is exactly our `EnemyBase.own_hit` model — the kill-credit placeholder is confirmed by the exe. CONFIRMED (`0x8224e700`, enemy-death scorer ~`0x822478a0`).
- **Other players' Totals on the wire (corrected 2026-12-06, M5/30).** Each player's Total travels in every player main message (PAMA, NETCODE.md 3) into the table save `+0x4bd0` (read only in Survival), and on channel 8 every 500 ms on the stage-end page 0x25 (menus/online-results-extras.md). On the co-op Results screen each console shows its **own** counter set; a per-player list of the others' Totals was not found in the Results code (not re-read in M5/30).
- **V's per-player decision now matches the exe** (each console its own counters, V-OBSERVED 2026-11-08); the earlier "exe is host-owned" conflict came from the misread flags above.

## Sources of points
- **Kill**: enemy death `0x822478a0` adds the EnemyParam word at rec+0x18 (decoded key `exp`, Fleaman 100, Sniper 200, Minotaur 300). At `0x8224788c..0x822478ac` r3 loads `[enemy+0xc0]+0x18`, contributes to the global `+0x2b0` sum and remains the argument to `0x82223e70`. The adder and getter `0x82223f00` share `+0x4b58`, read by Results `0x8241ef18`. PS3 EBOOT corroborates the path with `GameWork::AddKillScore` / `GetKillScore` (`0x00778e44 / 0x00777f80`, both `+0x3d20`) and the first getter call at `0x0040b78c` in `NSGameMenuResult::getScore`. A second path (`0x82247700`) adds the damage number of every hit only when save +0xfb8 == 2 (Survival, CONFIRMED 2026-11-08; all Survival score sources: SURVIVAL.md "Scoring").
- **Gold**: per gold pickup `0x8246113c`: v = gold value (`0x823c9c98`), score = v / 10, at least 10. Bulk path `0x824590cc`: count x max(10, v / 10). (title update 0.0.2.4 only.)
- **Gold, launch 0.0.1.4** (CONFIRMED, 2026-10-18): the same two callers of the launch adder `0x82213e28` add the **raw gold value**: per pickup `0x82448368..74` (v = `0x823b56a0(id)`), bulk `0x82440c5c..6c` (count x v); the TU added the /10, min 10 rule. Only these two callers exist in either build (bl scan; the only other writers of +0x4b7c are the reset `0x822234d8`/`0x824794e8` and the online copy `0x82476ad0`), and every TU increment is a multiple of 10, so V's 162 (e.g. 100+50+10+1+1) means his console ran the launch rule: INFERRED no title update installed. Godot `StageSession.GOLD_SCORE_TU` (default false = launch).
- **Item**: chest open `0x823a9634` adds {200, 500, 300, 500, 1000, 800, 200}[type]; item gained `0x82459050`: category 1 = money (gold path), 13 -> 0, 14 -> 5000 x count, else 100 x count; `0x8245b100` has the same 13/14 split (13 in mode 2: item value x 10).
- **No Damage Bonus**: on a clear (result > 0) outside mode 2: +10000 if the flag is still set (`0x8247b4f0`, 0x2710).
- **Time Bonus**: on a clear outside mode 2: `min(int(remaining / limit x 30000), 99999)` (`0x8247b4f4`, constant `0x821e0224` = 30000, clamp 0x1869f). remaining = `0x82592938(1)` = limit - used - min(limit, penalty), clamped at 0; limit = stage float [+0x64] or 5999 when <= 0 (`0x821df6c8`).
- **Total** = kill + gold + item + no-damage + time (`0x8241fcf8`).

## Flow (Godot, INFERRED timings)
Solo death -> result -2, time up -> -1, boss chest -> 1 (COOP.md codes). Death/time-up: "Failed" (text 2212, red), clear: "Success" (2211, gold), then Results. Results "Next" restarts the stage until the lobby exists.

## Flow in the exe (CONFIRMED, game flow `0x82479998`)
- The splash object `0x825a2a60(kind)` starts as soon as the stage result is set (`0x8247c050`, no delay). Results 1 and −4 select Success (0), −1 and −2 Failed (1), 2 You Win (2), 3 Draw (4), and 4 You Lose (3). All other codes skip the splash.
- Success / You Win / Draw (`0x825a2d38`): 1.8 s wait (Success only: the ctor starts You Win / Draw in the appear state; the loot bubble shows), 0.7 s appear (10 ghost copies zooming 5x -> 1x), 2.0 s hold, 0.2 s out (zoom to 4x, fade). Failed / You Lose (`0x825a2e30`): 1.5 s fade-in, 2.0 s hold, 2.0 s melt (columns slide down and drip). Success / Failed also wait for the result jingle (BGM_005 / BGM_008..012) to end. Details: [menus/game-over.md](menus/game-over.md).
- Then a 0.5 s fade to black, bonuses and records (state 18; Exit Game skips them), 1.0 s wait, then Results (or, for -3, the title screen).
- Results: A = Next and save; **X** = save film (pad 0xf; corrected 2026-11-22, was Y), only when a film was recorded; a 30 s auto-advance only online (timer runs while the solo flag save `+0xfc6` is 0). Solo Next goes to menu page 0x28 (lobby), or 0x3e after a clear of chapter 6 (the staff roll, CONFIRMED 2026-12-03: menus/ending.md); details [menus/results.md](menus/results.md).
- Godot `stage_session.gd` still uses 1 s / 2 s stand-ins: Sonnet fix list MN-game-over-1..5 (menus/game-over.md, roadmap M3/14).

## Notes
- V's console has only the launch build; the project targets the title update, so `GOLD_SCORE_TU` = true; launch rule kept for side-by-side checks against V's console (2026-10-18).
- The splash art is the texture `data/opd/surface/gameover/gameover_<lang>.dds` (five rows: Success, Failed, You Win, You Lose, Draw; menus/game-over.md), not a font.

Open work (splash timings/art, loot speech bubble): roadmap M1/31.

## Item Score of items that do not come from a chest (CONFIRMED and built 2026-12-25, REW-1 / 2)
Every gained item arrives as message 0x104 (`0x82460f40`): byte `+0x18` = 0 -> `0x82459050` -> Item Score `0x82224060` (+100; category 13 nothing, 14 +5000); touched hearts, food and treasures (byte 1) -> `0x8245b100` (treasure +5000, food nothing outside Survival, hearts nothing). So dropped equipment, absorbed souls, spells learned with Bound Spells and glyphs from the maze spell each add 100, a hidden treasure 5000. Money only adds to the Gold Score. In Survival only while the stage timer runs. Godot: `StageSession._item_gained` from `_on_pickup` and `_on_soul_absorbed`; before, only chests counted, and a chest with money or a heart gave 100 too many. Test `stage/session_test.gd`.

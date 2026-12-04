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
All six are reset at stage start (`0x824794d0`). Online clients copy them from the host (`0x82476a40`). V 2026-11-08: online scores are PER PLAYER (own kills / gold / items, own No Damage bonus, own Total), overriding this copy reading; Godot keeps one counter set per console (COOP.md "Stage clock and scores").

## Sources of points
- **Kill**: enemy death `0x822478a0` adds the EnemyParam s32 at rec+0x18 (the EXP column: Fleaman 100, Sniper 200, Minotaur 300). A second path (`0x82247700`) adds the damage number of every hit only when save +0xfb8 == 2 (Survival, CONFIRMED 2026-11-08; all Survival score sources: SURVIVAL.md "Scoring").
- **Gold**: per gold pickup `0x8246113c`: v = gold value (`0x823c9c98`), score = v / 10, at least 10. Bulk path `0x824590cc`: count x max(10, v / 10). (title update 0.0.2.4 only.)
- **Gold, launch 0.0.1.4** (CONFIRMED, 2026-10-18): the same two callers of the launch adder `0x82213e28` add the **raw gold value**: per pickup `0x82448368..74` (v = `0x823b56a0(id)`), bulk `0x82440c5c..6c` (count x v); the TU added the /10, min 10 rule. Only these two callers exist in either build (bl scan; the only other writers of +0x4b7c are the reset `0x822234d8`/`0x824794e8` and the online copy `0x82476ad0`), and every TU increment is a multiple of 10, so V's 162 (e.g. 100+50+10+1+1) means his console ran the launch rule: INFERRED no title update installed. Godot `StageSession.GOLD_SCORE_TU` (default false = launch).
- **Item**: chest open `0x823a9634` adds {200, 500, 300, 500, 1000, 800, 200}[type]; item gained `0x82459050`: category 1 = money (gold path), 13 -> 0, 14 -> 5000 x count, else 100 x count; `0x8245b100` has the same 13/14 split (13 in mode 2: item value x 10).
- **No Damage Bonus**: on a clear (result > 0) outside mode 2: +10000 if the flag is still set (`0x8247b4f0`, 0x2710).
- **Time Bonus**: on a clear outside mode 2: `min(int(remaining / limit x 30000), 99999)` (`0x8247b4f4`, constant `0x821e0224` = 30000, clamp 0x1869f). remaining = `0x82592938(1)` = limit - used - min(limit, penalty), clamped at 0; limit = stage float [+0x64] or 5999 when <= 0 (`0x821df6c8`).
- **Total** = kill + gold + item + no-damage + time (`0x8241fcf8`).

## Flow (Godot, INFERRED timings)
Solo death -> result -2, time up -> -1, boss chest -> 1 (COOP.md codes). Death/time-up: "Failed" (text 2212, red), clear: "Success" (2211, gold), then Results. Results "Next" restarts the stage until the lobby exists.

## Flow in the exe (CONFIRMED, game flow `0x82479998`)
- The splash object `0x825a2a60(kind)` starts as soon as the stage result is set (`0x8247c050`, no delay). Kind by result: 1 -> 0 Success, -1/-2 -> 1 Failed, 2 -> 2 You Win, 3 -> 4 Draw, other -> 3 You Lose; -3 (Exit Game) -> none.
- Success / You Win / Draw (`0x825a2d38`): 1.8 s wait (Success only: the ctor starts You Win / Draw in the appear state; the loot bubble shows), 0.7 s appear (10 ghost copies zooming 5x -> 1x), 2.0 s hold, 0.2 s out (zoom to 4x, fade). Failed / You Lose (`0x825a2e30`): 1.5 s fade-in, 2.0 s hold, 2.0 s melt (columns slide down and drip). Success / Failed also wait for the result jingle (BGM_005 / BGM_008..012) to end. Details: [menus/game-over.md](menus/game-over.md).
- Then a 0.5 s fade to black, bonuses and records (state 18; Exit Game skips them), 1.0 s wait, then Results (or, for -3, the title screen).
- Results: A = Next and save; **X** = save film (pad 0xf; corrected 2026-11-22, was Y), only when a film was recorded; a 30 s auto-advance only online (timer runs while the solo flag save `+0xfc6` is 0). Solo Next goes to menu page 0x28 (lobby), or 0x3e after a clear of chapter 6 (the staff roll, CONFIRMED 2026-12-03: menus/ending.md); details [menus/results.md](menus/results.md).
- Godot `stage_session.gd` still uses 1 s / 2 s stand-ins: Sonnet fix list MN-game-over-1..5 (menus/game-over.md, roadmap M3/14).

## Notes
- V's console has only the launch build; the project targets the title update, so `GOLD_SCORE_TU` = true; launch rule kept for side-by-side checks against V's console (2026-10-18).
- The splash art is the texture `data/opd/surface/gameover/gameover_<lang>.dds` (five rows: Success, Failed, You Win, You Lose, Draw; menus/game-over.md), not a font.

Open work (splash timings/art, loot speech bubble): roadmap M1/31.

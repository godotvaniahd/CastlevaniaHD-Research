# Original game observations (Xenia Canary)

Observed live in Xenia Canary (build dac2794ca, Oct 16 2026, Direct3D 12, XAudio2), title `[58410A7A v0.0.1.4] Castlevania HD`, window maximized.
Method: computer-use screenshots/zooms. Each screenshot round trip takes seconds, so **no frame-level timing was possible**; everything below is approximate or unobserved.
Emulator frame rate was not read from the emulator (no FPS overlay was shown); the game is believed to run at 60 fps.

## Observed

### HUD (top left, in stage)
- Soma portrait (white-haired face) in an ornate gold frame at the top-left corner, about 8% of screen width from the left edge.
- Two numbers right of the portrait, stacked: `303` (red bar, HP) above `100` (green bar, MP). The numbers are white with a dark outline, and the bars sit directly right of them.
- The bars run to the right inside the gold frame and were full at the time of observation (303 and 100).
- Bar behaviour when hit: NOT observed.

### Timer (top right)
- Gold digits in a dark blue rounded plate with a small gold ornament at its right edge, format `MM:SS.cc` (minutes, seconds, hundredths).
- It counts DOWN. Readings: 29:56.79, 29:51.33, 29:45.82, 29:39.62, 29:35.36 across roughly 20 s of wall time (about 5.5 s per reading step). So the stage limit is 30:00.

### Scene
- The stage was seen with a zoomed-out camera showing a large part of the castle (stained-glass halls, green library, pipe/chain rooms). Several small Soma-sized figures were visible, so this may be a co-op or demo/free camera state rather than a fresh stage00 start. The exact stage was not confirmed.

## How to drive Xenia (works from PowerShell, no computer-use tools)
- Setup done on V's machine (Xenia Canary at `%USERPROFILE%\Tools\xenia`, content root `...\xenia\content`):
  - Title update: Xenia File > Install Content with `game/update/TU_1C422JQ_000010G000000.00000000000G4` (file dialog; copy the file to a short path first, typing the long name failed). Copying into the content folder by hand does NOT work (needs the `Headers/` entry). After a restart the title reads `[58410A7A v0.0.2.4]`.
  - `xenia-canary.config.toml`: `keyboard_mode = 1` (default 0 = keyboard ignored) and `license_mask = 1` (otherwise the game is the trial: "Not available in the trial", no character change). Restart Xenia after editing.
  - Sign-in dialog appears at Start: mouse-click `Create Profile`, gamertag, then pick it in the dropdown and OK. Answer "Create save data now?" Yes.
- Default keyboard bindings (`[HID.WinKey]`): A `;`, B `'`, X `L`, Y `P`, Start `X`, Back `Z`, LB `1`, RB `3`, LT `Q`/`I`, RT `E`/`O`, left stick W/A/S/D, d-pad Shift+W/A/S/D(`^`), right stick arrow keys, L3 `F`, R3 `K`.
- Input must be real key events to the focused Xenia window (keybd_event with scan codes works; SendKeys also). RT (`E`) opens the comrade quick-chat wheel (B closes it). Right-stick arrows did not zoom the camera.
- Capture: `CopyFromScreen` of a cropped window region in a loop (about 100 ms per frame including a 2x resize, i.e. about 6 game frames at 60 fps; frame times were logged with a Stopwatch). Full-window capture takes about 260 ms. Tapping a key while capturing needs a second process (bursts run in one, key script in the other).
- Menu path: Start > profile > Single Player > A > Change Characters > Soma Cruz > A > colour A > Start the Game (Normal, Chapter 1 "Caught in the Cradle of Decay" is pre-selected).
- Reference images are JPEG (about 40 KB each) in `docs/ref/`; PNG of the same crops was about 300 KB.

## Captured with the title update (v0.0.2.4), stage00, Soma
Default camera is the zoomed-out view (Soma about 20 px tall in a 1296 px window); no zoom control was found.
- `ref/hud/hud_ingame_stage00_01.jpg`: HUD at stage start, HP 303 / MP 100, timer 29:40.89 style `MM:SS.cc`.
- `ref/stages/stages_intro_01..07.jpg` (burst, about 265 ms apart, taken from a 250 ms interval; sample frames at 0, 4, 9, 14, 16, 17, 20): the stage starts with the camera showing the whole castle map zoomed out, with a white label box near the top and an X marker; the camera snaps/pans to a close-up (library area, around frame 4, about 1 s) and pans through the level at the top, then returns to the full map (frames 14-16), and at about frame 17-18 (about 4.5 s after the first frame) cuts to the normal in-game view at Soma's start with the timer running from 30:00 (29:59 on the first gameplay frames). The first burst frame was already after the loading screen, so the intro start is not captured.
- `ref/combat/combat_soma_attack_x1_01..08.jpg` (300x130 crop at 2x, 100 ms apart): X tapped for 2 frames every 8 frames (about 0.8 s, 5 taps). Each tap gives a swing: wind-up, a slash with a bright flash and a fan-shaped trail, and a low follow-through pose (attack lasts about 4-6 frames of 100 ms, 0.4-0.6 s). The pose between swings differs (upright pose with the blade held back vs low pose with the blade near the floor), which suggests alternating strokes, but this was not confirmed at frame level. A zombie approaching from the right was killed in the third-fourth swing. A gold pickup text "50G" appeared (the goblet/pickup left of Soma).
- `ref/combat/combat_soma_crouch_attack_01..08.jpg`: Down held then X tap. Soma crouches (low sprite, about 2 frames), slashes low, a pale ghost-slash trail appears at floor level in front of him.
- `ref/combat/combat_soma_jump_attack_01..12.jpg`: A tap, then X 150 ms later. Soma leaves the ground with a blue afterimage and swings in mid-air, landing within about 0.8 s; a sword trail arc is visible during the descent.
- Zombies: green, shamble toward Soma along the floor, they went down (disappeared with red blood/remains left) after 2-3 hits; walls/slopes were not reached.

## Still not captured
Slopes/walls zombie behaviour, candle break and drop, Soma taking a hit (knockback/flicker), Soma death, exact stroke alternation, HUD bar behaviour under damage. These need Soma to walk to other places (left stick W/A/S/D works) and more bursts.
## Not observed (earlier session) (needs a recording or a controlled session)
Soma basic attack stroke alternation, swing timing, air/crouch attacks, hold behaviour; zombie behaviour on slopes/walls and death animation; candle drops and pickup visuals; hurt, knockback, invincibility flicker, death sequence; stage intro camera.
Reason: no known keyboard mapping and screenshots cannot resolve frame timing. Suggested: V records clips (Game Bar Win+Alt+R) and extracts frames with ffmpeg.
## Captured in session 3 (patched v0.0.2.4, Soma, stage00)
Camera: the default view at start is the zoomed-out one; **R3 (key `K`, tap) toggles to the normal close zoom** (Soma about 60 px tall in the 1296 px window). Right stick (arrows) only pans the camera while held; it returns when released. Tapping R3 again returns to the zoomed-out view. Window full-screen crops: `ref/hud/hud_default_zoom_full_01.jpg` (0.5 scale).
- HUD (normal zoom, `ref/hud/hud_default_zoom_crop_02.jpg`, `hud_default_zoom_timer_03.jpg`): top left, a gold bat-wing and skull frame around Soma's round portrait (grey-white hair); to its right two thin horizontal bars on one gold ornamental rail: red HP on top, green MP below, each with the white number to the left of the bar (303 / 100), bars end in a pointed gold tip. The bars show current/max as a fill; the unfilled part is dark grey (HP 243/303 shows the right fifth dark, `hud_after_hit_01.jpg`). Top right: timer on a dark-blue plate with a gold border and a small gold clock icon at the upper right corner, format `MM:SS` large with `.cc` (centiseconds) smaller to the right, e.g. 23:29.65. The earlier unpatched layout (screenshot of V) is not available here; V says it differs: this patched one has the clock frame, bat-wing portrait frame and thin bars described above.
- HUD change on damage: zombie hit takes 6 HP (303 down to 243 after ten hits). Number changes at once; the red bar shrinks from the right. No delayed trailing bar was seen at 100 ms sampling.
- MP use: `B` uses the equipped soul: MP 100 to 88 (cost 12) at once (`hud_after_mp_use_02.jpg`); MP regenerates slowly (+1 about every 1-2 s, 88 to 89 within 1.2 s, `hud_mp_regen_03.jpg`). The visible bar change for 12 MP is small. `Y` did nothing here (no soul on Y).
- Zombies (`ref/enemies/enemies_zombie_death_01..10.jpg`, 100 ms apart, crop around the floor): a zombie rises/walks along the floor leaving a red blood trail under its feet; Soma was standing still and did not attack; the zombie sank/collapsed into a red blood pile within about 0.4 s (frames 5-8) with no burst, and the pile is left on the floor for 1 s+. This happens by itself near the room's spawn area, not only when hit. Zombies walk on the stairs/slopes at floor speed (about 4 px per frame), following the slope surface (`enemies_zombies_slope_01..06.jpg`, 0.5 scale, zombies left of Soma on the floor before the stair at right; also `enemies_stairs_zombies_01.jpg`). No zombie was seen reaching a wall. Several zombies (2-3) are on screen at once.
- Soma hit (`ref/combat/combat_soma_hit_01..08.jpg`, 100 ms): when a zombie touches him a red damage number (6) appears above his head and floats there about 0.8 s (later V: digits stay about 1-2 s); Soma is nudged back (small knockback, a few px, about 2 frames, not a big bounce; later V 2026-10-18: enemy contact has no knock-back, see COMBAT.md) and keeps his run/stand animation; blue ghost afterimages trail him (these also appear while running, so a hit flicker was not separable from the run trail at this sampling). He can be hit again by the next zombie after about 0.5 s (6 shown again; later V: about 1-2 s pause after a contact hit, COMBAT.md). No stun.
- Soma death: not captured (needs 40+ zombie hits at 6 HP).
- Candle (`ref/combat/combat_candle_break_01..10.jpg`, 100 ms): wall candles (double flame) break on the first swing as the blade reaches them (frame about 5); an orange spark burst and a small blue item appear at the candle base and drop to the floor within 2 frames, then rest there (item lies on the floor from frame 7 on). Pickup by walking over: `combat_pickup_walk_01..10.jpg`; the item had already disappeared when Soma passed (picked up without visible text at this size).
- Sword strokes (`ref/combat/combat_soma_stroke_x6_01..14.jpg`, X tapped every ~0.7 s, 6 taps over about 4.8 s): the weapon is a large halberd-like axe. One stroke = stand, back swing with blade behind (about 2 frames), overhead swing with a grey arc (1 frame), low follow-through crouch with a violet afterimage (about 5 frames), stand: about 1.2-1.3 s total. Taps at 0.7 s intervals produced a stroke every other tap (period about 12-13 frames, about 1.3 s), i.e. the second tap during recovery is ignored. All six strokes looked identical: **no two-stroke alternation with this weapon**.
- Menus (main, single player, chapter select, shop, equipment): not captured; would require leaving the running stage.
## Multiplayer offline in Xenia: not reachable (checked)
This Xenia Canary build has no Live/network config section. In Canary source (`xam/user_profile.h`) `signin_state()` always returns `SignedInLocally` (1); `SignedInToLive` (2) is never returned, so the game's "You must sign in to Xbox LIVE" check cannot pass. The old `user_N_state=2` wiki keys do not exist in this build (only `logged_profile_slot_N_xuid`). Only the Xenia Canary Netplay fork provides a Live state, and it needs the Xenia network server (online), which is out of scope. Multiplayer, Leaderboards and Download Content screens stay uncaptured.

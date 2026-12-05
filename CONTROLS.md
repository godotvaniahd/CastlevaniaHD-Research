# Controls (Xbox 360 pad) and Godot input map

Source: Controller Settings screen (`docs/ref/menus/menus_controller_01.jpg`, MENU_REFERENCE.md) = original **defaults**; keyboard emulation keys in ORIGINAL_OBSERVATIONS.md.

## Original default layout (CONFIRMED from the screen)
| Button | Function |
|---|---|
| Left stick / D-pad | move, crouch (down) |
| X | Attack 1 (weapon slot 1) |
| Y | Attack 2 (weapon slot 2) |
| RB | Personal Skill (character skill) |
| B | Hunter Skills (soul; Up/Right/Down + B = variants, offgear screens) |
| A | Jump |
| LT | Use item (Godot: pad LT, key R; `UseItem`, M3/05) |
| LB | Back-dash (Godot: `backdash`, keyboard Shift; C is camera zoom) |
| RT | Confirm action |
| Back | Display phrases (wheel) |
| R3 | camera zoom step (CAMERA.md) |
| Right stick | camera look (CAMERA.md) |
| Vibration | Off by default |
Remappable in the menu (not built).

## Godot (`godot/input/input_map.gd`, `GameInput.setup()` called from main.gd)
| Action | Keyboard (unchanged) | Pad |
|---|---|---|
| left/right | Left/Right, A/D | left stick X (dead zone 7849/32767, XInput), D-pad |
| down | Down, S | left stick down, D-pad down |
| jump | Up, Z, Space | A |
| attack | X, J, Ctrl | X |
| attack2 | P, K | Y (second weapon slot; bit 6 of the pressed word, ATTACK_AND_CANDLES.md 1b) |
| guardian (RB) | Q | RB |
R3 zoom and right-stick look stay in `main.gd`/`player_camera.gd` (read joypad directly, device 0).
Keyboard Up stays jump (dev convenience); on the pad Up does not jump (original: A). Stick up/D-pad up unused so far (Up+B soul variant later).

## Not implemented yet
B (soul + variants), LT (use item), RT (confirm, menus), Back (phrases), remap/vibration menu, multi-pad (device per player; only device 0 right-stick is read), menu navigation by pad.
Left stick (CONFIRMED, godot PR #16, 2026-12-05): the pad reader removes a 7849 raw-unit dead zone and rescales each axis; gameplay directions need a processed value strictly beyond +-0.5 (`0x82103838` / `0x821d89e8`), so raw 20308 is neutral and 20309 active (~62 % of travel). Menu and trigger thresholds unchanged.

## Dev keys
F3 = debug overlay (collision boxes, panel), `--debug` starts it on: docs/DEBUG_MODE.md. F4 = debug inventory menu (`--debug` only): docs/DEBUG_INVENTORY.md.

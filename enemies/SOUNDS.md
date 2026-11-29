# Chapter 1 enemy sounds (cue per action)

Roadmap M1/21. Source: patched `default.xex` 0.0.2.4. Method (CONFIRMED): every `bl` to the three sound entry points was listed with the id loaded into r3 just before it (scratch tool, same idea as `tools/soundids.mjs`):
- `0x82250ad8(id, x, y)` = play sound id at an integer position;
- `0x82599310(id, pos)` = the inner call (also used directly by some classes);
- `0x825993b0(cueName, pos)` = play by cue name string.
Id -> cue name = the 128-byte slot table at `0x821091c0` (`node tools/soundids.mjs <pe>`). File = `assets/audio/<bank>/<cue>.ogg`, bank `SE_Enemy_Preset` for SE_EN_*, `VX_Enemy_Preset` for VX_* enemy voices, `SE_Player_Preset` for SE_PL_* (`assets/audio/manifest.json` lists the bank folder per cue). The caller function decides the owner; "owner" below = class whose slot or helper contains the call (ENEMY_AI.md / enemies/*.md).
Tags: CONFIRMED = call site read; INFERRED = action name deduced from the state code.

| enemy | action | id | cue | call site |
|---|---|---|---|---|
| Zombie `zombi` | rises | - | SE_EN_ZOMBI_COME | Think 0x8236f400 (by name) |
| Zombie | rises, 50 % voice | - | VX_ZONBIE_COME | 0x8236f42c |
| Zombie | death | - | SE_EN_ZOMBI_OUT + VX_ZONBIE_OUT | OnDeath 0x8236ff10 / 0x8236ff70 |
| Bat `armc02` | flap (each fly loop) | 0x9e | SE_EN_BAT_WING | Think 0x822c8b84 |
| Bat | death | 0x9f | SE_EN_BAT_OUT | Think 0x822c86c0 |
| Skeleton `ya_skl` | death (skull burst) | - | SE_EN_ZAKO_OUT_SMALL | Think 0x8236d654 (name string 0x821e54c8) |
| Skeleton | body breaks | - | SE_EN_SKEL_SMALL_OUT | OnDeath 0x8236e12c |
| Skeleton | bone/skull bounce | - | SE_EN_SOCCERBOY_BOUND | +0xa4 0x8236da30, bone bounce 0x8249e474 |
| Skeleton bone | thrown | - | SE_EN_SKELTON_NAGE | bone class 0x8249e214 |
| Ghost `sf_bor` | appears | 0x3d | SE_EN_GHOST_SHUTSUGEN | Think 0x82353fe4 |
| Ghost | death | 0x38 | SE_EN_ZAKO_OUT_SMALL | Think 0x82352be8 |
| Axe Knight `axe_am` | death (burn, armour falls) | 0xab, 0x55 | SE_EN_FIRE_OUT (x2), SE_EN_YOROI_SMALL_OUT | Think 0x822f495c / 0x822f4a80 / 0x822f4b88 |
| Axe Knight | shield blocks a hit | 0x56 | SE_EN_A_ARMER_TATE | vt+0x8c 0x822f5e58, vt+0xb4 0x822f5890 |
| Axe Knight | guard effect | 0x31 | SE_HIT_M_AVOID | 0x822f6000 |
| Axe (thrown) | spinning | 0x53 | SE_EN_A_ARMER_ONO_KAITEN | axe class 0x82499300 |
| Axe (thrown) | hit | 0x1f | SE_PL_ATK_AXE | axe class 0x82499c18 |
| Peeping Eye `eye` | tail segment burst / death | 0x38 | SE_EN_ZAKO_OUT_SMALL | vt+0xc0 0x822cf01c |
| Amalaric Sniper `amala` | appears | 0x59 | SE_EN_AMALA_SHUTUGEN | Think 0x822ee8c8 |
| Amalaric Sniper | wing flap (each anim loop) | 0x58 | SE_EN_AMALA_WING | Think 0x822f0fa0 |
| Amalaric Sniper | bow draw | 0x5a | SE_EN_AMALA_BOW | Think 0x822f0634 |
| Amalaric arrow | fired / hits | 0x57 | SE_EN_AMALA_ARROW | arrow 0x824986c0 / 0x824988b0 |
| Amalaric Sniper | death burn (every 7 frames) | 0xab | SE_EN_FIRE_OUT | Think 0x822f0a0c |
| Fleaman `nirus` | each chase hop | 0x9a | SE_EN_NOMI_JUMP | Think 0x8233ed80 / 0x8233f0b8 |
| Fleaman | death | 0xab | SE_EN_FIRE_OUT | Think 0x8233f51c |
| Merman `fm68` | splash in/out of water | 0x10 | SE_PL_WATER_2 | 0x822e1ea0 |
| Merman | spit shot | 0x9b | SE_EN_HANGYOJIN_SHOT | com00 shot class 0x824f69a4 |
| Merman | death | 0x38 | SE_EN_ZAKO_OUT_SMALL | 0x822e0ebc |
| Spittle Bone `boosk` | death | - | SE_EN_SKEL_SMALL_OUT | OnDeath 0x822f9c04 |
| Spittle Bone | spit | none found | - | - |
| Bone Pillar `honeb` (skull) | fireball | - | SE_EN_HONEBASHIRA_KAENDAN (0x70) | fireball class 0x824da860 |
| Bone Pillar (skull) | destroyed | - | SE_EN_SKEL_SMALL_OUT | skull OnDeath 0x82327cec |
| Minotaur `minoHD` | axe swing | 0x79 | SE_EN_MINO_ONOFURI | Think 0x82338a2c |
| Minotaur | leap | 0x78 | SE_EN_MINO_JUMP | 0x82338be4 |
| Minotaur | landing slam | 0x76 | SE_EN_MINO_CHAKUTI | 0x823384c4 |
| Minotaur | axe thrust | 0x7a | SE_EN_MINO_ONOTSUKI | 0x82338d5c |
| Minotaur | fire breath (state 5; was "roar") | 0x77 | SE_EN_MINO_HORU | 0x82339140 |
| Minotaur | death start / end | 0xab / 0x74 | SE_EN_FIRE_OUT / SE_EN_MINO_OUT | 0x82339428 / 0x82339554 |

Gergoth (`fafni`, boss) cues found in the boss code range 0x822913f0..0x82297ddc (owner per function INFERRED; see roadmap 28): SE_BS_GEGOS_FOOT (0x147), _CHAKUTI (0x145), _BITE (0x144), _VACUUM (0x152), _HEAD (0x149), _JUMP (0x14a), _FUMITSUKE (0x148), _OUT_TAORERU (0x14f), _OUT_BLOOD (0x14d), _CRYOUT (0x213), _SLIUDE (0x212). No caller found for _DEATHBEAM, _NORMALBEAM, _POISON_BREATH, _STONE_BREATH, _OUT, _OUT_SAND (probably beam/breath shot classes or sprite events; open).

## Notes
- Godot wiring done 2026-10-24 (AUDIO.md "Enemy wiring done"); open: Spittle Bone spit, axe hit 0x1f, Mino breath, Gergoth beam/breath callers.
- Cues with no code caller among chapter 1: `SE_EN_MINO_BREATH` (0x75). Possibly sprite-frame sound events or unused (open).
- Hit sounds (SE_HIT_*) are played by the player/attack side, not by the enemy classes (COMBAT.md).
- `0x82242c88(this, n)` at sprite load is **not** a sound group: it adds a frame part showing OPD frame n to the list `+0xf8` (CONFIRMED 2026-10-31: base `0x82242c88` builds a 0x48 B part `0x8223f810` from the enemy's own OPD; minoHD 92 = the axe dropped at death, fm68 13 = the burnt death pose, frdm 30 = the husk; amala 57/64/56, zombie 0x10 the same kind of part).

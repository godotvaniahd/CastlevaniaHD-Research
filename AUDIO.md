# Audio (XACT wave banks / sound banks)

Source: `data/sound/` of the STFS package (107 files). Result: 1481 waves -> OGG, with names from the sound banks.
Tools: `tools/xwb.mjs` (XWB parser), `tools/xsb.mjs` (XSB parser), `tools/convert_audio.mjs` (batch converter).
Output: `assets/audio/<bank>/<cue name>.ogg` + `assets/audio/manifest.json` (~79 MB, Vorbis q6).

## Re-run
```
node tools/stfs_extract.mjs <pkg> <outdir>            # see EXTRACTION.md
node tools/convert_audio.mjs <outdir>/data/sound assets/audio [bankNameFilter]
```
Needs `vgmstream-cli` (PATH or env `VGMSTREAM`; github.com/vgmstream/vgmstream releases) and `ffmpeg` with libvorbis.
Env `OGG_QUALITY` (default 6). Existing .ogg files are skipped, delete them to re-encode.
Env `AUDIO_META_ONLY=1`: no decoding (no vgmstream / ffmpeg needed); re-reads the XSBs and merges the cue fields `rpc`, `instanceLimit`, `fadeInMs`, `fadeOutMs`, `instanceFlags` into the existing `manifest.json` (used 2026-11-30 to add them without a re-encode; then run `tools/se2godot.mjs`).

Why vgmstream: ffmpeg's xma2 decoder (tried 4.4 and 6.1 on hand-built RIFF/XMA2 wrapper, see `xwb.mjs` `xma2Riff`)
fails on ~4% of streams with 4.x and silently drops the last ~768 samples with 6.x. vgmstream output is exact.
vgmstream stream index = XWB entry index + 1. Use `-i` (ignore loops) so the whole play region is written once.
The OGGs carry 2048 extra silent samples at the end (ffmpeg's libvorbis wrapper loses ~256 tail samples); the
`samples` field in the manifest is the true length.

## Files
| File(s) | Content |
|---|---|
| `BGM_*.xwb/.xsb` (29) | One music track each (1 wave, 1 cue named like the bank). Stereo 48 kHz XMA2, 40 have loop points in total |
| `SE_Presets.xsb` + `SE_{Player,System,Enemy,Gimmik}_Preset.xwb` + `VX_Enemy_Preset.xwb` | All sound effects: one XSB (538 cues) over 5 wave banks |
| `VX_<CHAR>.xsb/.xwb`, `VXJ_<CHAR>.xsb/.xwb` | Character voices, English (VX) and Japanese (VXJ). Alucard, Ash, Bronel, Charlotte, Death, Dra(cula), Jonathan, Pappet, Shanoa, Soma. VX_TRIAL_Voice = trial-mode voice. `VX_PAPPET` (the Puppet Master's VX_PAPET_* cues) is exported by se2godot since 2026-11-03 |
| `DHD_Sound.xgs` | XACT global settings (categories, variables, RPC curves). Decoded, see below |

## XWB (wave bank), Xbox 360 = big-endian
File magic bytes `DNBW` (= 'WBND' byte-swapped). Version 46, header version 44 for all files.
```
0x00 u32 magic   0x04 u32 version(46)  0x08 u32 headerVersion(44)
0x0C 5 x {u32 offset, u32 length}: BANKDATA, ENTRYMETADATA, SEEKTABLE, ENTRYNAMES(len 0 = none), WAVEDATA
BANKDATA: u32 flags, u32 entryCount, char bankName[64], u32 metaSize(0x18), u32 nameSize, u32 alignment(0x800),
          u32 compactFormat, u64 buildTime
ENTRY (24 bytes): u32 flagsAndDuration (low 4 bits flags, >>4 = duration in samples),
          u32 format, u32 playOffset (rel. WAVEDATA), u32 playLength (bytes), u32 loopStart, u32 loopLength (samples)
format bits: [1:0] codec (0 PCM, 1 XMA, 2 ADPCM, 3 WMA) [4:2] channels [22:5] sample rate [30:23] blockAlign [31] 16-bit
```
- All 1481 entries are codec 1 (XMA2). Rates are NOT always standard (47999, 22107, 19985, 20000, 32013...). vgmstream uses
  them as-is; so do we (OGG header and manifest `rate`).
- SEEKTABLE: u32 count, then cumulative sample counts at each 64 KB XMA block (BGM_001: 26 entries). Not needed for conversion.
- Entry names are not stored; names come from the XSB.
- Wave data is raw XMA2 2048-byte packets, block size 0x10000.
- `loopStart/loopLength` are in samples; loop end = loopStart + loopLength (BGM_001: 181632 + 2872960 < 3062784 total).
  Use these for Godot loop points (`AudioStreamOggVorbis.loop_offset` in seconds = loopStart / rate).

## XSB (sound bank), Xbox 360 = big-endian, format version 43
Magic bytes `KBDS`. Offsets (absolute, all u32 BE):
```
0x04 u16 toolVersion(0x2e) 0x06 u16 formatVersion(0x2b) 0x08 u16 crc 0x0A u64 lastModified 0x12 u8 platform(3)
0x1C u16 soundCount
0x20 u16 cueNameTableLength
0x22 u32 simpleCuesOffset (0xFFFFFFFF = none)
0x26 u32 complexCuesOffset (0xFFFFFFFF = none)
0x2A u32 cueNamesOffset
0x32 u32 variationTablesOffset   (only SE_Presets has one: 0x9961)
0x3A u32 waveBankNameTableOffset (64-byte names)
0x3E u32 cueNameHashTableOffset  0x42 u32 cueNameHashValuesOffset
0x46 u32 soundsOffset            0x4A char bankName[64]
```
- The count fields in the header (0x13..0x1B) are NOT reliable. Derive: names = split of the name table by NUL;
  `nSimple = (complexOff - simpleOff) / 5` (when simpleOff set), `nComplex = names.length - nSimple`.
- Cue i is named `names[i]`, simple cues first, then complex cues.
- Simple cue = 5 bytes: `u8 flags(4), u32 soundOffset`.
- Complex cue = 15 bytes: `u8 flags (5 = sound, 1 = variation/other), u32 soundOffset, 10 bytes (unknown)`.
- Sound entry: `u8 flags (bit0 = complex), u16 category, u8 volume, s16 pitch, u8 priority, u16 totalLength (incl. header)`.
  - Simple sound (flags 0x02 in voice banks): `u16 waveIndex, u8 waveBankIndex` right after, remaining bytes are
    RPC/DSP references (identical `17 05 00 00 02 1f ...` blob).
  - Complex sound (flags 0x01/0x03, used by BGM and ~300 SFX): `u8 clipCount` then clip/event data. Layout not fully decoded;
    every PlayWave event contains the signature `ff 0c`, then `u16 waveIndex, u8 waveBankIndex`
    (validated: every extracted index is inside its bank, 0 errors over 5763 cues). Only the first-found wave is a real
    mapping when a sound has several events (random variations in `SE_EN_ARIORU_FIRE`-style sounds carry extra bytes, see manifest `waves`).
- Wave bank index refers to the XSB's wave bank name table; SE_Presets: 0 Player, 1 System, 2 Enemy, 3 Gimmik, 4 VX_Enemy.
- In voice banks wave indices are alphabetical by cue name (waveIndex order == sorted cue names), many cues share a wave
  (VX_ALUCARD: 455 cues over 65 waves).

## Manifest (`assets/audio/manifest.json`)
- `banks[<xwb name>][]`: `{index, file, cues[], channels, rate, samples, loopStart, loopLength}`. File name = first cue that
  uses the wave; unreferenced waves (13) are `<bank>_<idx>.ogg`.
- `cues[]`: `{sb, name, volume, pitch, priority, category, waves:[{bank, wave, file}]}` for each XSB cue (5763 incl. both
  VX and VXJ). `volume` is the raw XACT byte, `pitch` raw s16 (cents/?, not yet converted), `priority` raw.

## XSB cues, sounds, variations (decoded)
- Complex cue (15 bytes): `u8 flags, u32 soundOffset | variationTableOffset, u32 transitionTable(ffffffff), u8 instanceLimit, u16 fadeInMs, u16 fadeOutMs, u8 instanceFlags`.
  flags bit2 (4) = single sound, else variation table. Cue header at 0x32 is the variation-table area (used only in SE_Presets).
- Variation table at the cue's offset: `u16 flags, u16 count, u32 (ffffffff)`, then `count` x `{u32 soundOffset, u8 weightMin, u8 weightMax}` (flags>>3&7 = 1,
  the only type present). Random pick by weight. **This is why the 8 "wave-less" cues were empty**: SE_WAZA_TCROSS2/KO3/BURN2/THUMMER3 are variation
  cues (3 sounds each); SE_SW_BIBLE, SE_GM_HIBASIRA_FIRE, SE_GM_WATER_NAGARE, SE_WAZA_KO2 have wave events whose flag byte is `ff 0d` (meaning open; all four loop, see "Which cues loop") instead of `ff 0c`,
  which the old scan missed. All 5763 cues now resolve to waves (manifest `variations[]` lists per-variation weights/clips).
- Sound entry: `u8 flags (bit0 complex), u16 category (index into XGS categories), u8 volume, s16 pitch, u8 priority, u16 length`, simple: `u16 wave, u8 bank`.
  Complex: `u8 nClips`, RPC/DSP blob (`17 05 ...`), then per clip 9 bytes `{u8 volume, u32 absolute clipOffset, u16 5dc0, u16 03e8}`.
  At clipOffset: `u8 eventCount`, events `{u32 info (low 5 bits = type, >>5 = timestamp), u16 randomOffset, payload}`:
  - type 1 PlayWave payload (10 bytes): `ff, u8 flags (0c; 0d seen on 3 SFX), u16 wave, u8 bank, u8 loop count (ff = until stopped, 00 = once), u32 0`.
  - type 4 PlayWave with variation: same 10 bytes + 22 bytes: `s16 pitchMin, s16 pitchMax` (observed -100/+100) and then volume/filter ranges
    (`447a0000 447a0000 41f00000 41f00000` = 1000.0, 1000.0, 30.0, 30.0 floats) kept raw in manifest (`rest`). Types in the whole game: only 1 (34x) and 4 (309x); every event's wave/bank matches the signature scan (0 mismatches).
  Only one clip and one event per sound occurs (nClips = 1 everywhere).
- Volume byte -> dB: MonoGame's fit of the XACT table (0xb4 = 0 dB, 0xff = +6, 0x5a = -12, 0 = -96) in `xsb.mjs xactDb`; manifest has `volumeDb` per cue and per clip.
  Pitch: raw s16 (MonoGame reads /1000 octaves; all SFX pitch fields are 0, the only non-zero pitch data is the type-4 random range above, unit unverified, assumed cents).
  Cue `instanceLimit`, `fadeInMs`, `fadeOutMs` are in the manifest.

## DHD_Sound.xgs (decoded, `tools/xgs.mjs`, output `assets/audio/DHD_Sound.xgs.json` and `manifest.categories/rpc/variables`)
Big-endian, magic `FSGX`, format 42. Header: `u16 nCats@0x13, nVars@0x15, nRpc@0x1b, nDspPresets@0x1d (0), nDspParams@0x1f (0)`; u32 offsets
`cats@0x21, vars@0x25, catNames@0x39, varNames@0x3d, rpc@0x41`. No DSP/reverb presets.
- 31 categories x 10 bytes `{u8 instanceLimit, u16 fadeInMs, u16 fadeOutMs, u8 instanceFlags, u16 parent (ffff = none), u8 volume, u8 visibility}`. XGS JSON preserves the packed byte as `instanceFlags` and reports `instanceBehavior = instanceFlags >> 3`. Older manifests stored the packed byte in `instanceBehavior` only.
  Tree: Global > Default, Music (limit 1, fade-out 59 ms; Stage_BGM -3.0 dB, System_BGM -2.5, FullVolume_BGM -2.0 limit 1), SoundEffect
  (SE_Enemy_Boss +2.5, SE_Enemy_Normal +3.8, SE_Player +5.9, SE_Stage_BackGround +2.3, SE_Stage_Gimick +4.0 with 5 gimmick sub-categories limit 1 + fades,
  SE_System +3.0 > SE_Cursol limit 2), Voice (Enemy_Voice +5.9 > Boss/Normal, Player_Voice +4.3 > Player1..6, Solo Player, limit 1 each, fades 29 ms).
  Category volume bytes use the same table (180 = 0 dB); final gain = sound volume + category + parent chain (sum of dB).
- **Sound Settings IDs and XGS indices (2026-12-20).** CONFIRMED on both platforms. Menu IDs 1, 5 and 17 resolve by name to Music, SoundEffect and Voice. The Xbox XGS indices are 2, 6 and 19 respectively. See [category lookup](menus/sound-settings.md#category-lookup).
- 12 variables: NumCueInstances, AttackTime, ReleaseTime, OrientationAngle, DopplerPitchScalar, SpeedOfSound, Distance (the XACT built-ins) and
  CameraMode_01_Small .. CmaeraMode_05_All (0..5000, game-set, global).
- 5 RPC curves, one per CameraMode variable, parameter 0 = Volume (y in 1/100 dB): Small 220->-0.13 dB, 400->-6, 900->-96; Normal 360->0, 650->-6, 1600->-96;
  Big 1000->0, 1650->-7.1, 2500->-96; Huge 2100->0, 3600->-4, 4500->-96; All 0->-4, 2000->-5, 3000->-8. Distance attenuation of 3D-placed SFX per camera zoom mode (point type byte 0/2/3 = linear/other easing, treated as linear by MonoGame).
  Variables 7..11 have flags 5 = public + **cue-instance** (not global): each cue instance carries its own value. How the game drives them: "Distance curves" below.

## Distance curves (3D sound, CONFIRMED code 2026-11-30, M6/01)
- **Which sounds:** sound flags `& 0x0e` = the sound has an RPC list (MonoGame `XactSound`); every such list in the game is the same 23-byte blob `00 17 05` + the 5 curve offsets (0x21f, 0x23f, 0x25f, 0x27f, 0x29f) = all 5 CameraMode curves. 3011 of the 4910 cues in se.json (most SFX and voices); manifest / se.json field `rpc`.
- **Camera mode** `[0x8291cb80]` = the XACT variable index, set by `0x82598bb8(zoom)` from every SetMode (target zoom): zoom >= 3 (`0x821be748`) -> 7 CameraMode_01_Small, >= 2 (`0x821d8f38`) -> 8 Normal, >= 1 -> 9 Big, < 1 -> 10 Huge, or 11 All when options +0x1037 is set (= save B+0x1f **Play All SFX**; options = B + 0x1018, the camera slots +0x1039..0x103b are B+0x21..0x23). The sound init (`0x825910d4`) stores 9 before the first SetMode. Default slots: Actual Size (zoom 1) = Big, 3x = Small, Full Screen = Huge / All (or Big on a stage small enough that the fit zoom is >= 1).
- **Per positional play** (`0x82591d70(cue, pos)`, called by the positional plays `0x825993a0` / `0x82599458` and by three owners of a held sound once a second (read 2026-12-27: Medusa Head `0x822d87b8`, boss chest `0x823a9918`, Soma's vacuum `0x8252cd08`; ours `SePlayer.move_loop`)): listener = `[0x82930b14]` = the camera view centre (`0x82596e30`, written at `0x825998e8`); d = sqrt(dx^2 + dy^2 + z^2) with a depth z per mode = 100 / 500 / 1000 / 2000 / 2000 (stack table built at `0x82591df0..0x82591e38`: `0x821c4464` 100, `0x821cbb08` 500, `0x820f4e74` 1000, `0x82103664` 2000 x 2), capped at 100000 (`0x82104568`). The loop over the 5 variable names (`0x82104ab0`, 0x80 apart) sets the **current mode's variable to d and the other four to 0** (`0x821030c4`) on that cue instance (`0x825cc7d0(value, name, cue)`).
- **Gain:** XACT sums every RPC curve's value in dB (y / 100), each curve flat outside its end points; the variables are clamped to their max 5000. So at the view centre: Small mode -0.13 (Small at 100) - 4 (All at 0) = **-4.13 dB**; Normal -0.13 - 2.9 (Normal at 500) - 4 = -7.03; Big / Huge -4.13; All -0.13 - 5 = -5.13 and never below -8.13 far away. **Defaults (CONFIRMED, 2026-12-19).** Both decoded Xbox exports (DHD_Sound.xgs.json and manifest.json) give variables 7 through 11 an initial value of zero. With endpoint clamping, the five volume contributions sum to (-13.114754 + 0 + 0 + 0 - 400) / 100 = **-4.131148 dB**. The isolated se_test.gd check for `rpc_db(null)` agrees to three decimals. Whether an unpositioned Xbox cue actually retains all five initial values remains INFERRED. The PS3 build cannot establish Xbox XACT runtime state. Point types 0 / 2 / 3: the non-zero types sit only on the last point of a curve, which starts no segment, so every segment is linear (INFERRED: XACT's type applies to the segment after the point).
- **Pan:** the same routine sends message 0x80000007 with a value in [-1, 1] = the direction's sideways part (angle via `0x82454930` normalize, acos / sin), scaled by d / 250 / 1250 / 2000 (`0x821c4440`, `0x821dc910`, 2000; 0 = no scaling for Huge / All) when d is below that. INFERRED as pan; not modelled: Godot pans by screen position.
- **Godot** (`SePlayer`, 2026-11-30): `cam_mode` / `listener` (set by `PlayerCamera` at every SetMode and each `_apply` of the current camera), `rpc_db(pos)`, `level_db(cue, pos)` = XACT gain + Sound Settings + curves; 2D players have Godot's falloff off (`attenuation` 0, `max_distance` 100000). The level is computed once at play (the exe also sets it at play; the 3 other call sites that may refresh it for moving / looping sounds are not read). The three loops that build their own players (Medusa Head, Persephone vacuum, Aliorumnas spell) use `level_db` too. Test `tests/audio/se_test.gd`.

## Instance limits (CONFIRMED data 2026-11-30, M6/01)
- **Flag audit (2026-12-19).** CONFIRMED from `assets/audio/manifest.json`. Of 5,763 cues, 2,775 have byte 0x00, 269 have 0x20 and 2,719 lack the field. Of 31 categories, 15 have 0x00 and 16 have 0x20. Restricting categories to limits below 255 leaves 1 and 14 respectively.
- **Reader cross-check [web].** [FAudio's parser](https://github.com/FNA-XNA/FAudio/blob/fc207d37223bc93d8e00e0db6f679b289d08e8e3/src/FACT_internal.c) shifts both XSB complex cue and XGS category bytes right by three. Its [behavior enum](https://github.com/FNA-XNA/FAudio/blob/fc207d37223bc93d8e00e0db6f679b289d08e8e3/src/FACT_internal.h) maps 0 to failure and 4 to lowest-priority replacement. This independently supports the decoder. Xbox victim selection, tie breaking and fade behavior remain INFERRED. The PS3 build cannot verify Xbox XACT runtime policy.
- **Cue limit:** complex cues carry `instanceLimit`, fade-in / fade-out ms and `instanceFlags`; behaviour = instanceFlags >> 3 (MonoGame and FAudio reader agreement, see above): 0 = fail to play, 4 = replace the lowest-priority instance (the only two values in the game; categories use the same byte). Examples: SE_HIT_NL 6 / replace / fade-out 59 ms; every voice cue 1 / fail. Simple cues have no cue limit.
- **Category limit** (XGS): Music 1 replace (fade-out 59), FullVolume_BGM 1 fail, the gimmick sub-categories MovingRoom / Shutter / LondonBridge / Large_Ballance 1 replace (fade-out 70 / 19 / 70 / 200), SE_Cursol 2 replace (fade 29 in / 70 out), Enemy_Boss_Voice 1 replace (70 out), Player1..6 and Solo Player 1 replace (29 / 29). The rest 255. So a second ATK voice of a cue fails while it plays, a different voice of the same player replaces it.
- Replace rule (INFERRED from XACT): the victim is the live instance with the lowest priority (sound priority byte, 0 = highest), ties = the oldest; when every live instance outranks the new one the play fails. The replaced one fades out over the fade-out time, the new one fades in over the fade-in time.
- **Godot:** `SePlayer._admit` (cue limit, then category limit; se.json `lim`, `beh`, `fi`, `fo`, `cat`, `pri` and `cats`), for one-shots and loops; the global 16-voice cap (INFERRED) stays. Music keeps its own single `BgmPlayer`.

## Headroom (2026-11-30, M6/01)
- XACT master: the Global category volume byte is 180 = 0 dB; no DSP / limiter presets in the XGS (nDspPresets 0). So the game itself has no headroom setting.
- Loudest single cue at its loudest (view centre, best mode, sliders at 100) after the distance curves: **-0.27 dB** (SE_EN_FINALGUARD_FURIAGE; next VXJ_PROS_WELCOME -3.1, VX_ALC_SELECT -3.6 (no RPC)); music -10 dB and lower. The +5.9 dB of SE_Player / Enemy_Voice is a category term, not a sum; the old Godot mix lacked the -4.13 dB every RPC sound gets, which is what put cues above 0 dB. So **no constant shift** is needed.
- Several sounds at once can still sum over full scale, which in Godot would clip hard at the output. Master bus: `AudioEffectHardLimiter` (ceiling -0.3 dB, `godot/godot/default_bus_layout.tres`): it does nothing below the ceiling, so the balance is unchanged (ours, DECISIONS.md). On the web build, one-shot SFX use the browser's sample playback, which applies bus volumes but not bus effects: the limiter covers the stream players there (music, loops) only.

## Loop points (verified)
- XWB header `loopStart/loopLength` are on the raw XMA2 timeline. The OGG (vgmstream-decoded) is **384 samples earlier** for loop points (the XMA start skip)
  and 718 samples shorter in total (BGM_001: header 3062784 / vgmstream 3062066; same -384 for all 4 banks checked, BGM_001/002/1_2/3_B1).
  `convert_audio.mjs` now reads vgmstream's `-m` loop values and writes `oggLoopStart`, `oggLoopEnd`, `oggSamples` to the manifest (header values stay as `loopStart/loopLength`).
- Looped waves (40: 21 BGM, 19 SFX) are encoded **cut at oggLoopEnd** (+2048 pad), because Godot's `AudioStreamOggVorbis` has `loop_offset` but no loop end; XACT never plays past the loop end. The pad itself was looped too (43 ms of silence at each music loop, 93 ms in the effects) until 2026-12-27: `SePlayer.set_loop` sets `beat_count` 1 and `bpm` 60 / (length - pad), which ends the loop at the exact sample.
  So in Godot: `ogg.loop = true; ogg.loop_offset = oggLoopStart / rate` (no more code). `godot/main/main.gd` previously used the header value 181632 (8 ms too late) and played the tail: fixed to 181248.
- Not verified by ear/waveform: a continuity score test of the sample junction was inconclusive; trust vgmstream (widely used) for the 384 shift. libvorbis priming (~0 with ffmpeg 9, decoded length = samples + pad) is not checked in-engine.

## Which cues loop (2026-12-27, CONFIRMED data)
The PlayWave event carries a loop count (payload byte 5). `SE_Presets.xsb` has only two values: 00 (plays once, also with a loop region in its wave: `SE_SW_CROSS`) and ff (until its handle is stopped), 21 cues: `SE_EN_PUROS_CLEANER`, `SE_BG_CROCKTOWER`, `SE_BG_THUNDER1`, `SE_BG_WATER`, `SE_BG_WIND`, `SE_SYS_BOSS_TRESURE`, `SE_SW_BIBLE`, `SE_EN_EVIL_MAHO_LOOP`, `SE_GM_TORROKO_RUN`, `SE_GM_K_HAGURUMA_TOWER_LOOP`, `SE_GM_IWA_KOROGARU`, `SE_GM_HIBASIRA_FIRE`, `SE_BS_GEGOS_DEATHBEAM`, `SE_BS_GEGOS_NORMALBEAM`, `SE_PL_GRIFF_LEARN`, `SE_GM_WATER_NAGARE`, `SE_WAZA_TCROSS1`, `SE_WAZA_KO2`, `SE_PL_AGONI`, `SE_WAZA_BURN1`, `SE_WAZA_THUMMER1`. TORROKO_RUN, HAGURUMA_TOWER_LOOP and IWA_KOROGARU have no loop region: the whole wave repeats. Music: ff for every stage / menu cue, 00 for BGM_005..012 (result jingles, staff roll). Voices never loop.
- **Looping cues nobody starts (2026-12-27, CONFIRMED by a full search)**: `SE_BG_CROCKTOWER` 0x16f, `SE_BG_WATER` 0x172, `SE_BG_WIND` 0x173, `SE_GM_TORROKO_RUN` 0xe3, `SE_PL_AGONI` 0x1f5 and `SE_WAZA_BURN1` 0x200 are leftovers. No `li` of these ids comes before a play call and no data word holds them in `default.xex`, none of the enemy DLLs or player DLLs uses them, no `set.dat` parameter has the value, and the named PS3 demo has no play call with them either (its `Gimic::*::playLoopSE` are FirePillar, Hammer, DrawBridge, GearCircle, Balance, `Medusa`, `Shot_MagicVacuum`). So the original is silent there and so are we. `SE_EN_PUROS_CLEANER` 0x49 (also on the old list) does have its owner: Persephone's vacuum (`Shot_MagicVacuum::playLoopSE`), built.
- `tools/se2godot.mjs` writes `se.json` `loops` from this byte (before: from the wave's loop region, wrong for four cues). A looping cue must be played with `SePlayer.play_loop*` / `loop_stream` and stopped by its owner; every raw stop is a `bl 0x82591ab8` (51 routines, checked 2026-12-27). Test `audio/loop_seam_test`.

## Web playback (2026-11-29, V: stage music restarts in the web build)
- Godot's web default is "Sample" playback (`audio/general/default_playback_type.web` = 1) and `AudioStreamOggVorbis` qualifies. The 4.7.2 web sample player stores `loopBegin` / `loopEnd` but never sets them on the audio source: its `ended` handler calls `restart()`, which starts the buffer again at the start offset (0). So every loop replayed the intro (read in the exported `index.js`).
- Players whose stream loops with a loop point therefore set `playback_type = PLAYBACK_TYPE_STREAM` (`BgmPlayer.create`, `SePlayer.play_loop_cue`); desktop already plays as a stream. One-shot sounds stay on the web default. Any new looping player with a `loop_offset` must do the same.
- Threaded web build from 2026-11-30 (M6/01): audio is mixed on its own thread (AudioWorklet + SharedArrayBuffer), so slow game frames no longer starve the audio buffer (the reported crackle of the single-thread build). Needs the COOP / COEP headers on the server (tools/nginx_hd.vhascometo.online.conf).

## Open / gaps
- Type-4 event volume/filter range fields, event flag 0x0d meaning and XGS point types are not confirmed. The pan of 3D sounds is not read ("Distance curves").
- Q6 Vorbis is lossy-on-lossy (XMA2 already lossy); pure waveform SNR is poor on noise-like SFX but perceptually fine.

## Enemy cues per action
Chapter 1 enemy action -> cue table (call sites in the exe): `docs/enemies/SOUNDS.md` (roadmap M1/21).

## Boss BGM switch (2026-10-18, task M1/72, CONFIRMED code)
- Stage load: `0x825934xx` resolves the three cue strings of the stage record (`bgm`, `bossBgm`, third string at +0x78) to cue ids and calls `0x82599e00`, which stores them in the sound manager (`0x8291d9d0`) slots `+0x28` stage, `+0x2c` boss, `+0x30` extra (= boss when empty) and starts the stage cue.
- `0x82599f08(sel)` switches music to slot `sel` (-1 stage, 0 boss, 1 extra) while music runs (manager state 2/5): same cue as now = keep playing; else the current cue gets stop message 0xd (duration 1, cut within one 16 ms audio tick). State 3 waits for the old cue to end before starting the new cue (update `0x825994d0`).
- **Music stop byte `[0x8291d9d0]+0x24`** (CONFIRMED 2026-11-10, enemies/DRA3.md "RE pass 4"): in manager state 5 (music running) the update `0x825994d0` waits for this byte; once set it sends stop message 0xd (duration 1, cut within one 16 ms audio tick) to the current cue and goes to state 6 (cue gone -> 0xf). Set by the boss deaths of DRA3 (1 s into the death), the Puppet Master, Death, Gergoth (state 11 sub 0, `0x82294a98`, 2026-11-13), Astarte (death entry `0x82265008`, 2026-11-15; her intro `0x822625d0` calls `0x82599f08(0)` for the boss cue) and by DLL_PsBeel: **the boss music fades out at the boss's death** (not a switch to the stage track).
- **Stage music stops with duration 1 cut within one tick (Opus batch 2, 2026-11-16, CONFIRMED from `0x825994d0` / `0x82599f08` senders, the queue consumer `0x825cd368` case 0xd (line ~150 of its decompile), the per-tick volume update `0x825cd368` +0x1b4, and the init `0x825cc430`)**: the sender builds a 400-byte queue record `{type 0xd, cue handle, +0xa8 byte 0, +0xac duration word = 1, +0xb0 start volume 1.0, +0xb4 target 0.0}` (`0x825ccde0` enqueues it). The consumer sets the voice's ramp: `+0x1ac` = the byte (0 = release when the target is reached), `+0x1b0` = duration, `+0x1b4` = start (volume := 1.0 at once), `+0x1b8` = target, **`+0x1bc` = (target - start) / (float)(duration / `[0x8291ccdc]`)** with integer division and `[0x8291ccdc]` = **16** (`0x825cc430`: `0x8291ccc8 = 0x10`, passed to `0x825cd220`). With duration 1: 1 / 16 = **0** -> the rate is -1 / 0.0 = -inf, so on the next audio tick the volume (`+0x1b4`, clamped to 0..1 at the end of the tick, `0x825cd368`) is 0, the voice equals its target with flag 0 and is **released** (`0x825ccbb8`). So both the stop (boss death, stop byte `[0x8291d9d0]+0x24`) and the cue switch (`0x82599f08`) **cut the old cue within one 16 ms audio tick**; the switch then waits until the old cue is gone (manager state 3, `0x82591bf0`) and starts the new cue. The earlier "INFERRED 1 s fade" in this section and in the boss docs is wrong. The same message also supports longer ramps. [Sound Settings](menus/sound-settings.md#preview-stop-durations) requests 1000 ms for menu music and 500 ms for preview stops. Not read: any release tail inside the XACT cue itself (the wave bank / cue definition), which the queue does not control.
- Callers are the boss classes themselves (12 call sites: `0x8229ce08` Gergoth, `0x822625d0`, `0x8226b0b0`, `0x822c5ac8`, `0x822759c0` x2 and 6 outside known functions). Gergoth's `0x8229ce08` is a once-only fight start (flag `+0x101c8`): boss BGM (sel 0), `0x82224210(5,0)`, event `0x82441518(10, ...)`; it is called from vt+0x84 `0x82290ee0` (hit while asleep), `0x8229c854` and `0x82295d68`. So the boss music starts when the boss wakes / its fight starts, not on room entry.
- Godot: `godot/audio/bgm_player.gd` (`BgmPlayer`): `play_stage()`, `boss_start()` (same-cue rule), `watch(nodes)` connects any node's `boss_fight_started` signal. `main.gd` uses it for all stage enemies. The Gergoth class must emit `boss_fight_started` from its 0x8229ce08 equivalent (Gergoth task, not this one). Test: `stage_bgm_test.gd`. Slot 1 (sel 1) is wired 2026-11-10: `StageBgm.cue_slot(stage, 1)` = the stage record's third string (`extra`, +0x78; only 00_08 sets it: `BGM_3_B3`, played by Dracula form 2's morph via the `boss_music_extra` signal -> `BgmPlayer.extra_start()`), else the boss cue. Gaps: fade-out on the switch, music after the boss dies.
## Sound effects in Godot (2026-10-18, task M1/72)
- Rebuild step 6b: `tools/se2godot.mjs <default.pe> assets/audio godot/assets/audio` copies every wave of `SE_{Player,System,Enemy,Gimmik}_Preset` + `VX_Enemy_Preset` (538 cues, ~500 OGGs) to `godot/assets/audio/se/` and writes `se.json` `{ids: {"<id dec>": cue}, cues: {cue: {files, db}}}`. Sound id -> cue = the exe name slots (`soundids.mjs` table, CONFIRMED); all 538 cues have an id.
- Player: `godot/audio/se_player.gd` (`SePlayer`, static): `play(id, pos)`, `play_cue(name, pos)`; a cue with several waves picks one at random (XSB variation); volume = cue `volumeDb` + its category chain (`tools/audio_gain.mjs`, 2026-11-17: SFX +2.5..+5.9 dB, Enemy_Voice +5.9); with a position it uses `AudioStreamPlayer2D`; level and limits: "Distance curves", "Instance limits" (2026-11-30); max 16 voices (INFERRED). Missing assets = silent.
- Hooked: every damaging hit on an enemy (`EnemyBase.receive_hit`) and on Soma (`PlayerDamage.take_hit`) plays `SePlayer.hit_cue(flags)` = element table `0x821de560` (dark, light, elect, ice, flame, slash, spear, blunt; none -> `SE_HIT_NL` 0x2a); the player side calls the same effect function `0x82228d38` from `0x8244bf10` (CONFIRMED; guard mode 2 -> `SE_HIT_M_AVOID` 0x31 not built). Enemy cues: merman shot 0x9b, sniper/arrow ids, minotaur ids, zombie rise (`SE_EN_ZOMBI_COME` + 50 % `VX_ZONBIE_COME`) and death (`SE_EN_ZOMBI_OUT` + `VX_ZONBIE_OUT`), bat death 0x9f, skeleton death `SE_EN_SKEL_SMALL_OUT`. Test `godot/tests/audio/se_test.gd`.
- Enemy wiring done (2026-10-24, roadmap M1/21, test `enemy_sounds_test`): zombie, bat, skeleton (+ thrown bone `SE_EN_SKELTON_NAGE` at launch, `SE_EN_SOCCERBOY_BOUND` per bounce), Ghost (appear 0x3d, death 0x38), Axe Knight (death 0x55/0xab, shield block 0x56 + 0x31 per blocked hit, thrown axe 0x54/0x53), Peeping Eye (death 0x38), Sniper, Fleaman, Merman, Spittle Bone (death `SE_EN_SKEL_SMALL_OUT`), Bone Pillar (skull fireball, skull death), Minotaur, Gergoth. Gaps: Spittle Bone spit has no cue in the exe (none found), axe hit 0x1f, `SE_EN_MINO_BREATH` placement and Gergoth beam/breath cues have no caller (XACT 3D attenuation built 2026-11-30: "Distance curves").

- **DLC enemy voice banks** (2026-11-15): `VX_ENEMY_ANFAUGLIR` / `VX_ENEMY_BEELZEBUB` (pack 1, Lord of Flies) and `VX_ENEMY_FC_DRACULA` (pack 2, Origins) each hold one wave, cues `VX_EN_ANFAUGLIR`, `VX_EN_BEELZEBUB`, `VX_EN_FC_DRACULA_LAND` (Japanese `VXJ_*` twins unused); the DLL sound records play them by name. `rebuild_assets.mjs` step 5f converts each into its own folder `assets/audio_dlc/<pack>_<bank>` (convert_audio.mjs rewrites its folder's manifest.json per call), `se2godot.mjs` copies them into se.json.

## Soma sounds (2026-10-24, roadmap M1/21)
- Voice bank: `tools/se2godot.mjs` now also exports `VX_SOMA` (English; 74 waves, 504 `VX_SOM_*` cues) into `godot/assets/audio/se` / `se.json`; ids 0x45a..0x4a1 are the VX_SOM_* cues (name slot table, CONFIRMED). Japanese bank `VXJ_SOMA` is not used (exe picks by language `0x8291cb84`).
- How the DLL asks for sound (CONFIRMED from `re/dllSoma_decompiled.c`): (a) **SE id list**: `Function_830AC488(obj, id)` pushes an id into the host vector at `+0x328`; (b) **voice variant**: `Function_830AC380(obj, v)` writes `host+0x320 = v` (0 = none, only if `vt+0xa8()` is false), `Function_830AC3D8(obj, v)` clears it and sets `v` only when `rand % 100 < 30`; (c) **effect list** `Function_830AB678(obj, type, flag, ...)` at host `+0x180` (dust effects; landing type 1, slide/dash/kick type 0xc). Host consumers (found 2026-12-25): `0x82447430..0x8244747c` plays the voice variant (vt+0x454 -> `0x82453960`, cue name table vt+0x450) and pops the SE list (vt+0x458 -> `0x82453918`) every update.
- Ids pushed by the DLL (CONFIRMED): back-dash 3 `SE_PL_B_DASH` (0x830ac938), slide 4 / 5 `SE_PL_SLIDE1/2` (0x830acd18; 5 when `vt+0x248()` returns 1: Charlotte, `CharacterDef.slide_se2`, characters/charlotte.md routines table), dive kick 2 `SE_PL_JUMP_KICK` (0x830adf90), 0x186 `SE_PL_WAZA_ATK` (0x830a9eb8 = the co-op combo Enter, state 0x24; **not the soul cast**: corrected 2026-11-02, the cast Enters push no SE and write the soul voice vt+0x45c(3, soul), characters/soma.md 9), stone states 0xb8/0xb9/0xba (petrify, not built), 0x100 (0x830a3830, open).
- Voice variants (CONFIRMED numbers; cues CONFIRMED 2026-11-01 by the DLL cue-name table vt+0x450 `0x83092b48`: 1..6 ATK1..6, 7..10 DAM1..4, 0xb / 0xc OUT1/2, 0xd RECOVER, 0xe PROVOC, 0xf CONDITION): attack 1..4 (random, every accepted attack request 0x830a19f8), 6 (default/knuckle class swing Enter), 5 (two-handed, `rec+8` bit 0x2000), each with the 30 % roll and "last call wins" (every AC3D8 clears first) -> `VX_SOM_ATK1..6`; hurt state Enters call 0x830a8938: hit type 1..4 random 7/8/9, 5..10 -> 10, always -> `VX_SOM_DAM1..4`. Death -> variant 0xb / 0xc (state 0x1f Enter, bit 3 of the host random, CONFIRMED; PLAYER_DEATH.md) -> `VX_SOM_OUT1/2`. Soul-cast voices (variants 0x1c.., 0x51..) and the `VX_SOM_WAZA*` mapping are open.
- Weapon swing sound: weaponset `rec+0x2e` (JSON `o2e`) is the weapon's sound id (Axe 31 `SE_PL_ATK_AXE`, swords 29, knuckles 172, throwing weapons 411; CONFIRMED field for cast objects, 0x8246c9c0); the exe plays it when the weapon hit object spawns (swing phase 1 / 2) and only if DLL vt+0x41c(row) is true (cast rows excluded; Yoko / Maria never), PLAYER_SYSTEMS.md 5a (CONFIRMED 2026-10-31); Godot still plays it at every swing start (M9/02).
- Jump 0 `SE_PL_JUMP1` (ground jump), 1 `SE_PL_JUMP2` (double jump), landing: CONFIRMED 2026-12-25. The DLL pushes them itself: 0 at the end of the 0xb Enter (`0x830ad99c`, also after a dive-kick bounce), 1 in the 0xc Enter (`0x830add2c`), the landing through `0x830ac508(this, heavy)`: light landings 8, hard landings 0x13 / 0x14 0xe, in water 0xb. Water splash 0xf / 0x10 is the host (`0x8244d6e8`). Godot still plays 0xe for every landing (LAND-SE, roadmap M1/64). **Update 2026-11-10:** the art touch-downs push a per-floor landing SE themselves (DLL `0x8337ce10` / `0x8313d118`: floor kind `obj+0x2d8` 1..5 -> 9..0xd `SE_PL_LAND_2..6`, else 8 `SE_PL_LAND_1`, heavy -> 0xe `SE_PL_LANDING`; EFFECTS.md "Player DLL effect events"); the floor-kind writer is still open.
- Hits: weapon connecting = enemy-side `SE_HIT_*` by element flags (already built); Soma hurt = `SE_HIT_*` + hurt voice. Guard / avoid sounds `SE_HIT_*_AVOID` not built.
- Code: `SePlayer.voice(variant, pos)`, `VOICE_SOMA`, `hurt_variant`; `SomaAttack._attack_voice`, `weapon_se`; hooks in `player.gd` (dash, slide, jump, double jump, kick, landing), `player_damage.gd` (hurt, death), `soma_soul_attack.gd` (cast). Test `soma_sounds_test` (recording stub = `SePlayer.played`).
## Alucard sounds (2026-10-25, roadmap M2/06)
- Bank `VX_ALUCARD` is exported like Soma's (`tools/se2godot.mjs`; default costume cues `VX_ALC_*`, the six colour banks `VX_ALC1_..6_*` are also exported, unused). dllAlucard runs the same routines as Soma's DLL: voice setters `0x8301d9e8` / `0x8301da40` (= AC380 / AC3D8, 30 % roll), SE push `0x8301dac8` (= AC488), hurt `0x8301df78` (= 0x830a8938: 7/8/9 for types 1..4, 10 for 5..10, CONFIRMED), attack variants 1..4 random, 5 two-handed, 6 default class (CONFIRMED numbers). Variant -> `VX_ALC_ATK1..6` / `DAM1..4` and death `VX_ALC_OUT1/2` are INFERRED by cue name like Soma's.
- SE ids pushed by dllAlucard (CONFIRMED): back-dash 3, slide 4/5, dive kick 2, **Mist (fog state 0x102 Enter `0x83013160`) id 7 `SE_PL_CHANGE`**, 0x186 (co-op combo state 0x24, as Soma's), weapon swing 0x1d (29) in the sword group; jump / landing as Soma (shared player core, INFERRED). Spells' own sounds are in CHARACTERS.md "Alucard spells".
- Code: `SePlayer.voice(variant, pos, player)` picks the prefix from `player.def.key` (`VOICE_PREFIX`); hurt/death in `PlayerDamage`, attack voice in `SomaAttack._attack_voice`. Test `soma_sounds_test`.
- **Spell-cast voices (read 2026-11-22, Opus, CONFIRMED)**: `vt+0x45c` is Alucard's own DLL slot `0x830114b8` (not a host call; as Jonathan's): category 4 only, spell id 0 (Dark Metamorphosis) -> **0x1e `VX_ALC_WAZA11`**, 1 (Summon Spirit) and 3 (Tetra Spirit) -> **0x1f `WAZA12`**, 4 (Soul Steal) -> **0x20 `WAZA13`**, 2 (Hellfire) -> **0x21 `WAZA14`**, anything else 0 (silent); cue names from the DLL's own table vt+0x450 `0x83002ac8` (0x72 entries; this also confirms ATK1 = 1, DAM1 = 7, PROVOC = 0xe). The stand Enter `0x83011ab8` (Dark Metamorphosis, Summon, Tetra, Soul Steal) and the air Enter `0x83012740` (Summon / Tetra only) push the cast, then write the variant to the voice field with `0x8301d9e8` (no 30 % roll; skipped only while vt+0xa8 = skeleton). Hellfire's Enter has no voice: at its 1/3 s push the variant rides in the push record (`0x8301cc38` argument 8, record `+0x24`) and the host plays it when it serves the request (`0x8244ca98` -> `0x82453960(player, variant)`): tap **WAZA14**, hold = Dark Inferno **0x22 `WAZA15`** (hard-coded). Build AL-P4-4 (characters/alucard.md). Left out: variants 0xf, 0x51.. (0xe PROVOC is built: look-up state 0x21 after 1.5 s, Charlotte 5.65 s, `Player.look_up_t`) (0xb / 0xc = death voice in state 0x1f, PLAYER_DEATH.md; Alucard's 0x1f Enter / Update / hook reach the same constants and ids as Soma's, 2026-11-01 characters/alucard.md routines table, so the same death voice; Godot `SePlayer.death_cue` -> `VX_ALC_OUT1/2`). Mist start plays SE 7 (`AlucardMist._skill_update`); no `_attack_voice` override remains.

## Jonathan sounds (2026-10-26, roadmap M2/07 J7)
- Bank `VX_JONATHAN` is exported like the others (`tools/se2godot.mjs` BANKS; 449 `VX_JON*` cues). Same DLL voice routines as Soma's (attack variants 1..4 random, hurt 7..10, death), so `VOICE_PREFIX["Jonathan"] = "VX_JON_"`. **Variant -> cue is CONFIRMED for Jonathan** by the DLL's own cue-name table (vt+0x450, `0x83122b68`, 0x72 entries, characters/jonathan.md routines table): 1..4 `VX_JON_ATK1..4`, 5 / 6 empty (silent), 7..10 `VX_JON_DAM1..4`, 0xb / 0xc `VX_JON_OUT1/2`, 0xd `RECOVER`, 0xe `PROVOC`, 0xf `CONDITION`, 0x10 / 0x11 `FINISH1/2`, 0x12..0x1b `WAZA01..10`, 0x1c `START_WAZA`, 0x1d `ANSWER_WAZA`, 0x1e..0x25 `WAZA11..18`, 0x46 / 0x47 `ETC1/2`, 0x50 / 0x51 `WARP1/2`, 0x52..0x5c the partner names (`SOMA`, `ALCD`, `JULI`, `RICH`, `SHAN`, `CHAR`, `YOKO`, `MARI`, `CIMO`, `HAMR`), 0x5d / 0x61 `REVIV_FROM / TO`, 0x60 `SELECT`, 0x62..0x6b `CHAT_*`, 0x6c..0x71 title lines; the rest 0. Bank `\data\sound\VX_JONATHAN` (`VXJ_JONATHAN` by language, vt+0x448). Corrected 2026-11-01: the old note said the bank had no `VX_JON_DAM*` and Godot played `VX_JON2_DAM1..4` (a colour-variant set); the cue `VX_JON_DAM1` exists and plays the same wave file (`VX_JON2_DAM1.ogg`), so nothing audible changed, the special case is gone. `VX_JON1_..6_` = six colour sets (54 cues each), unused.
- Art SE ids (CONFIRMED pushes, characters/jonathan.md 5) through the exe id table: Danger Knee 1 `SE_PL_JUMP2`, Uppercut 2 `SE_PL_JUMP_KICK`, Forward Roll 5 `SE_PL_SLIDE2`, Sonic Strike 0x20 `SE_PL_MARIA_RECALL` (the held-whip event 0x1c = `SE_PL_ATK_WIP_SWING` fits the series; not in scope). Played at the art Enter by `BelmontArts`.
- Art voice (CONFIRMED 2026-11-10): `vt+0x45c` is Jonathan's own DLL slot `0x83131740`, not a host call: category 10 (art) 0 -> **0x23 `VX_JON_WAZA16`** (Uppercut), 4 -> **0x24 `WAZA17`** (Danger Knee), 10 -> **0x25 `WAZA18`** (Guard), other arts 0 (Sonic Strike / Forward Roll never ask); category 2 (subweapon) 6 -> 0x1f, 7 / 8 -> 0x20, 9 -> 0x22, 10 -> 0x21. The art Enters write the variant to the host voice field `obj+0x320` always (`0x8313cf90`), the Guard with the 30 % roll (`0x8313cfe8`). The old placeholder `WAZA<art + 1>` was wrong (V 2026-10-26). Not yet played by Godot: attacks/art/uppercut.md / danger-knee.md / guard.md fix lists.
- Throw voices built 2026-12-24 (TV-1 in characters/jonathan.md). Not wired: jump / landing voices (host side, INFERRED shared SE as Soma), the afterimage / start-stop effects of the arts.
- Test `jonathan_sounds_test`.

## Stage BGM (CONFIRMED, exe data)
- **Music Settings override (2026-11-29, menus/sound-settings.md MN-sound-settings-7):** at stage start `0x82593438` uses the save jukebox slots (B+0x34d0 + chapter x 12 + slot x 4, FNV-1 hash of a cue name) for stage / boss / extra when non-zero, else the stage record strings. Built 2026-11-29: `StageBgm.cue_slot` (hash -> cue through `MusicList`).
- Which cue a stage plays is NOT hard-coded in the stage files; it is in the stage table of `default.xex` (patched, `.rdata` from 0x821040f8, 0x98-byte records): `stageNN_MM[16]`, `mapNN_MM[16]`, 6 x u32, `bgm[32]` (stage cue), `bossBgm[32]` (boss-fight cue). Dumped by `tools/stagebgm.mjs` to `godot/assets/stage_bgm.json` (rebuild step 6); loop points of the used cues go to `godot/assets/audio/bgm.json`.
- stage00_00 BGM_1_1 (boss BGM_1_B1), 00_01 BGM_1_2 (BGM_1_B1), 00_02 BGM_1_3 (BGM_1_B2), 00_05 BGM_2_3 (BGM_2_B2), 00_07 BGM_3_2 (BGM_3_B1), 00_08 BGM_3_3 (BGM_3_B2). Banks `BGM_001`..`BGM_012` are not in the base stage table (menus/lobby/other modes; use not traced).
- Earlier builds played `BGM_001` for stage 00 (a guess, wrong). Godot: `godot/audio/stage_bgm.gd` (`StageBgm.cue/stream`), test `godot/tests/audio/stage_bgm_test.gd`.
- Boss-fight switch (cue change when a boss door/boss starts) is not built yet; the boss cue names are known.
- DLC stages/music packs use their own `bgmNN_def.dat` (not decoded, DLC.md).

## Music level (2026-11-17, V: music too loud, boss voice too quiet)
Music was played at 0 dB while SFX/voices used only the cue volume. Both now use the XACT final gain = cue volume + category chain (`tools/audio_gain.mjs`; `bgm.json` `db`, `se.json` `db`): e.g. BGM_1_1 -15.0 dB, VX_PAPET_ETC1 about -6 dB. DLC music and the title cue BGM_001 had no entry and played at -3 dB until 2026-12-27; they now get their own cue volume + the same chain (-13.9 .. -17.1 dB), and the DLC character voices the +4.38 dB category chain of the base voices. CONFIRMED data, level sum INFERRED from XACT's rule.

## Sound Settings volumes (2026-11-29)
- `SoundVolume` (godot/godot/audio/sound_volume.gd): Music (every BGM cue), SFX and Voices (se.json cues; `voice: true` when the cue's XGS category chain reaches "Voice", written by tools/se2godot.mjs; the DLC banks are all voices) get 20 log10(v / 100) dB from the save bytes B+0x1c..0x1e, -80 dB at 0. The exe sets XACT category volumes (v x 0.01 x 2.0, `0x823df8a0`); at the default 100 our levels stay the authored ones (docs/menus/sound-settings.md).

## Are all sounds heard? (2026-12-28, order 37 item 4)
- Method: 28 random runs over all stages (`chaos_run.gd` with `ZCUE=1`) and 25 groups in which every enemy class is fought alone (bosses 150 s through their HP phases), then the cues named in every class that was in the tree against the cues started. 496 cues heard; no class has a sound that its code cannot reach.
- Never heard and right so: the demons' appearance cues (0xd3, 0xd5, 0xd7) need a hidden placement, and no stage places one; Aliorumnas's charge cue 0x3c needs all three spells taken by Charlotte. Landing on chandeliers, bell and piano keys: `gimmicks/gimmick_sounds_play_test` (real player, real stage).
- **OPEN (question for V):** Dracula form 3, refused hit: the exe asks for `VX_DRA_NO_DAMAGE` (`0x82285038`, string `0x821e23f8`), but the English bank `VX_DRA.xsb` holds only `VX_DRA_NODAMAGE`; the Japanese bank does hold `VXJ_DRA_NO_DAMAGE`. So the English original is probably silent there (INFERRED: the lookup of an unknown name was not read); ours plays the line. `VX_BRN_KIZU` is in no bank either (ours: not played).

# Engine and debug fragment programs

M8/05 B.2, 2026-12-12. The 17 non-`dchd_` PS3 demo fragment programs have 17 same-name Xbox containers. Xbox also has `transparent_primitive`. All 24 Xbox pixel blobs across those 18 containers were read. See [RSX format](rsx_fragment_programs.md) for the game-specific programs.

Read `USRDIR/data/shader/<name>.fpo` with `tools/rsx_fp_dis.py`. Split each `shader.arc` entry `data/shader/<name>.gsp` with `tools/gsp_split.mjs`, then run `tools/xenos_ps_dis.py <name>_N.ps.ucode <const_bytes>`. For this set use 0 for 36/60/72-byte blobs, 64 for 100/148/172/184/208/232/244-byte blobs. The resulting CF schedules end in an export. Xbox slot numbers below use that listing, with N = 1 unless specified. PS3 offsets are hex bytes from the start of microcode.

**CONFIRMED [PS3]** from compiled code. C is interpolated colour, T the unit-0 sample at TEXCOORD0, F the TEXCOORD1 varying. Products and maxima are componentwise. The Xbox comparison checks operations and constants. Runtime bindings, selection of variants and precision differences are outside this read.

| Program | PS3 result and evidence | Xbox comparison |
|---|---|---|
| `debugprimitive`, `font`, `primitive` | 000 MOV C directly | Slot 1 copies the input. For primitive this is N=2. N=3 remaps RGB like gs_packet_default, N=4 outputs input x as grey with alpha 1. |
| `transparent_primitive` | No separate PS3 fragment file | N=2/3/4 match primitive byte for byte (SHA-256 prefixes 7F40CA80, 2DE84DD6, 827ECB02 respectively). |
| `debugfont` | 000–050 C × (1,1,1,T.r) | Slots 2–3 fetch x and one, then multiply. |
| `gs_primitive_default` | 000–010 T × C | Slots 2–3 agree. |
| `gs_model_default`, `gs_model_skinning_default` | 000–010 T × C, no discard | **Xbox adds a discard.** Slots 2–6 sample tf15.y at fract(abs(r2.xy)/32), subtract it from c2.y and kill if negative. Slots 7–8 still return T × C. The source of c2 and tf15 must be established before attributing this to any gameplay effect. |
| `gs_packet_default` | 000–030 RGB = C.rgb × 0.5 + 0.5, alpha 1 | Slot 1 MAD with c255.x = 0.5 and constant alpha. |
| `gs_screencommand_default` | 000–030 max(T,F) × C | Slots 2–4 agree. |
| `gs_screencommand_font`, `gs_screencommand_font_sd` | 000–060 max((1,1,1,T.r),F) × C. SD adds 070–0a0 alpha = min(1,1.25 × alpha). | Regular slots 2–5 agree. SD slots 2–7 have the same maxima, 1.25 factor and cap. The scalar operand feeding muls_prev is implicit in the Xbox listing. |
| `gs_screencommand_movie` | 000–1d0 samples Y,U,V from units 0,1,2 red. With L = 1.164 × (Y − 0.0625), u = U − 0.5, v = V − 0.5, returns C × (L + 1.596v, L − 0.391u − 0.813v, L + 2.018u, 1). | Slots 2–10 fetch all three planes. c253–255 fold offsets into the coefficients, including −0.87075 for red and −1.08175 for blue. |
| `sys_copy`, `sys_filltexture_color` | 000–010 T | Slots 2–3 copy the sample. |
| `sys_filltexture_depth` | 000–030 (T.r,T.r,T.r,1) | Slots 2–3 replicate x with constant alpha. |
| `sys_copy_stretch` | 000–0a0 RGB = (4 × T.rgb + four neighbours)/8, alpha = T.a. Neighbour UV pairs come from TEXCOORD1 and 2, xy and zw. | N=2 slots 2–13 agree. N=3 copies T. N=4 weights centre by 8 and divides by 12, also preserving centre alpha. |
| `dbg_fill_average_luminance` | 010–190 samples centre at (0.5,0.5). For x < 0.5 display red channel as grey, else green channel. Outside [0.1,0.9] on either axis show a red border when centre red < 0.135, otherwise grey 0.135 (half precision). Alpha 1. | Slots 2–12 compare against c254 = (0.5,0.1,0.135,0.9), select the channel and border colour, export alpha 1. |

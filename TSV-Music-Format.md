# TSV Music Format (`.tsv`)

The `.tsv` (tab-separated values) format is the native music format of the PAKET engine for the AY-3-8910 / AY-3-8912 PSG sound chip (MSX and Amstrad CPC).

It is designed around two goals:
1. **Compact and fast**: the PAKET compiler analyzes all songs in your game and compiles *only* the replayer features actually used. Simple songs compile down to a tiny, fast player; advanced songs unlock arpeggios, vibrato, pitch glides, hardware-envelope synthesis, looping volume tremolo, and 4-channel inline drums automatically.
2. **Easy to author**: a `.tsv` file is plain text with tab-separated columns. You can edit it in any text editor or spreadsheet software (Google Sheets, LibreOffice Calc, Excel). Each of the **3 columns** in the `song:` section corresponds to one of the 3 PSG channels (Channel A, B, and C), and each row is one time step (like a tracker).

### Platform Handling (MSX & Amstrad CPC)
Unlike WYZTracker songs, **you write a `.tsv` song once** and PAKET automatically adapts it to each target platform:
- **PSG clock frequency**: note periods, fine pitch offsets, and noise periods are automatically scaled for the MSX (`1.7897725 MHz`) and Amstrad CPC (`1.0 MHz`).
- **50 Hz / 60 Hz speed**: songs run at a 50 Hz tick rate. On 60 Hz MSX machines, the replayer automatically skips 1 out of every 6 interrupts so music plays at the same tempo everywhere.

---

## Table of Contents
1. [File Structure](#file-structure)
2. [Defining Instruments](#defining-instruments)
   - [Legacy Sections (`instruments:` and `instruments-with-speed:`)](#legacy-sections)
   - [Extended Section (`instruments-ext:`)](#extended-section)
   - [Mixer Envelope Steps (`mixer=`)](#mixer-envelope-steps)
   - [Hardware Envelopes (`hw_env=` and `hw_env_offset=`)](#hardware-envelopes)
   - [Sharing Instruments Across Songs](#sharing-instruments-across-songs)
3. [Defining Sound Effects & Inline Drums (`sfx:`)](#defining-sound-effects)
   - [External SFX Files](#external-sfx-files)
   - [Inline PSG Register Scripts](#inline-psg-register-scripts)
4. [Writing the Song (`song:`)](#writing-the-song)
5. [Practical Instrument & Drum Recipes](#practical-instrument--drum-recipes)
6. [Mixing, Channel Layout & Optimization Tips](#mixing-channel-layout--optimization-tips)
7. [Complete Example Song](#complete-example-song)

---

## <a name="file-structure"></a>1. File Structure

A `.tsv` file is divided into optional header sections followed by the `song:` section. Any text at the top of the file before the first section header is ignored (useful for title, author, tempo notes, etc.).

```tsv
My Awesome Song (tempo 6)
Composer Name, 2026

instruments-ext:
...

sfx:
...

song:
...
```

Valid section headers (case-insensitive, in column 1):
- `instruments:` — simple volume-envelope instruments (legacy syntax)
- `instruments-with-speed:` — volume-envelope instruments with per-instrument tick speed (legacy syntax)
- `instruments-ext:` — full key-value instrument definitions (recommended for new songs)
- `sfx:` — external or inline sound effects / drums (optional)
- `song:` — the 3-channel tracker data (required; everything after this row is parsed as song rows)

You can mix multiple instrument sections in the same file if needed (e.g., `instruments:` followed by `instruments-ext:`). Blank rows inside `instruments*:` and `sfx:` are ignored.

---

## <a name="defining-instruments"></a>2. Defining Instruments

Every channel starts with the built-in default instrument `square_wave` (constant volume `12`, pure tone). All instrument names are case-insensitive.

### <a name="legacy-sections"></a>Legacy Sections (`instruments:` and `instruments-with-speed:`)

In `instruments:`, each row has **2 tab-separated columns**: the instrument name and a comma-separated list of volume values (`0`–`15`) stepped once per 50 Hz tick:

```tsv
instruments:
piano	13,13,12,11,10,10,9,9,8,8,7,7,6
pad	2,6,8,12,12,12,12,12,11,10,9,8,7,6,5,4,3
```

In `instruments-with-speed:`, each row has **3 tab-separated columns**: name, speed (`0` = 1 tick per step, `1` = 2 ticks per step, `2` = 3 ticks per step, etc.), and the volume list:

```tsv
instruments-with-speed:
tremolo_pad	2	10,11,10,11,10,12,10,8,9,10,8,6,7,8,6,-4
slow_swell	4	1,2,3,4,5,6,7,8,9,10,11,12,12,11,10,9,8,7,6,5,4,3,2,1
```

**Holding vs. looping**:
- By default, once the envelope reaches its last value, it **holds** that final value (put `0` at the end if the instrument should decay to silence).
- If the last number in the volume list is **negative** (e.g. `-4`), it loops the last `N` values indefinitely (e.g. `-4` jumps back 4 entries).

---

### <a name="extended-section"></a>Extended Section (`instruments-ext:`)

In `instruments-ext:`, column 1 is the instrument name and each subsequent tab-separated column is a `key=value` attribute (in any order). Only `vol=` is required.

```tsv
instruments-ext:
rhodes-lead	vol=13,12,11,10,7,8,9,11,12,12,11,9,8,7,-10	arp=12,0	arp_repeat=-1
pan-flute	vol=5,8,11,12,12,11,11,10,10,9,9,8	pitch=3,1,0,0,0,0,0,1,1,0,-1,-1,0	pitch_repeat=-6	mixer=tn:1,tn:1,t	portamento=4
```

#### Attribute Reference

| Attribute | Required | Format / Range | Default Repeat | Description |
|---|---|---|---|---|
| `vol=` | **Yes** | `v0,v1,...[, -N]` (`0..15`) | Hold (`-1`) | Per-tick volume envelope. End with `0` to fade to silence, or a negative `-N` to loop the last `N` entries (tremolo, sidechain pump, gated synth). |
| `vol_speed=` | No | integer `>= 0` | — | Extra ticks to hold each `vol=` step (`0` = 50 Hz, `1` = 25 Hz, `2` = 16.7 Hz, ...). |
| `arp=` | No | `s0,s1,...` (`0..126`) | **Loop (`-len`)** | Semitone offsets added to the base note (must be non-negative). Great for chords (`0,3,7,10`) or 1-frame harmonic strikes (`12,0` with `arp_repeat=-1`). |
| `arp_speed=` | No | integer `>= 0` | — | Extra ticks to hold each `arp=` step (`0` = 50 Hz, `1` = 25 Hz, `2` = 16.7 Hz). |
| `arp_repeat=` | No | `-1` or `-N` (`1..len`) | `-len` | `-1` holds the last semitone offset; `-N` loops the last `N` entries. **Important**: unlike all other tracks, `arp=` loops by default—set `arp_repeat=-1` for one-shot chime/tine attacks like `arp=12,0`! |
| `pitch=` | No | `p0,p1,...` (`-128..+125`) | Hold (`-1`) | Fine PSG period offset added each tick. **Negative = higher pitch, positive = lower pitch** (because PSG registers store wave period, not frequency). Used for vibrato, pitch-bend attacks, slap bass, brass falls, and detuning. |
| `pitch_repeat=` | No | `-1` or `-N` (`1..len`) | Hold (`-1`) | `-1` holds the final offset; `-N` loops the last `N` entries (e.g., `pitch_repeat=-6` for delayed vibrato). |
| `mixer=` | No | `step0,step1,...` | Hold (`-1`) | Per-tick PSG tone/noise/hardware-envelope routing. See [Mixer Envelope Steps](#mixer-envelope-steps). |
| `mixer_repeat=` | No | `-1` or `-N` (`1..len`) | Hold (`-1`) | `-1` holds the final mixer step; `-N` loops the last `N` entries. |
| `hw_env=` | No | `<shape>:<divisor>` | — | Enables AY-3-8910 hardware envelope synthesis. `<shape>` is `saw_down`, `tri_down`, `saw_up`, or `tri_up`; `<divisor>` is `1..128` (typically `16` or `32`). See [Hardware Envelopes](#hardware-envelopes). |
| `hw_env_offset=` | No | `o0,o1,...` (`-128..+125`) | Hold (`-1`) | Per-tick signed offset added to the computed hardware envelope period (`R11`/`R12`). Creates phasing, chorus, and Reese/acid-style bass modulation. Requires `hw_env=`. |
| `hw_env_offset_repeat=` | No | `-1` or `-N` (`1..len`) | Hold (`-1`) | `-1` holds the final offset; `-N` loops the last `N` entries. |
| `glide=` | No | integer `2..128` | `0` (off) | Automatic exponential pitch glide between consecutive notes (`current += (target - current) / divisor` each tick; power-of-2 divisors like `2, 4, 8` are fastest on Z80). |
| `portamento=` | No | integer `1..127` | `0` (off) | Automatic linear pitch slide over `N` ticks whenever a new note plays on the channel. |
| `aliases=` | No | `name1,name2,...` | — | Alternative names accepted in `song:` cells for this instrument. |

> **Note on `repeat` values**: Any `*_repeat` value must be negative (`-1` to hold the last entry, or `-N` where `1 <= N <= track length` to loop the last `N` entries). `0` is invalid.

---

### <a name="mixer-envelope-steps"></a>Mixer Envelope Steps (`mixer=`)

The `mixer=` track controls per-tick tone enable, noise enable (with noise frequency `1..31` on PSG register 6), and hardware envelope mode on the channel:

| Token (short / long) | Tone | Noise | HW Env | Typical Use |
|---|---|---|---|---|
| `t` / `tone` | On | Off | Off | Standard PSG square wave |
| `s` / `silent` | Off | Off | Off | Clean silence (essential after `e`/`te`, since HW env ignores `vol=0`) |
| `n:<1-31>` / `noise:<1-31>` | Off | On | Off | Pure noise percussion or breath (`1` = highest/brightest hiss, `31` = deepest rumble) |
| `tn:<1-31>` / `tone_noise:<1-31>` | On | On | Off | Breathy flute/ocarina attack (`tn:1`) or metallic bell strike (`tn:2`) |
| `e` / `env` | Off | Off | On | Pure hardware-envelope waveform (triangle/sawtooth sub-bass) |
| `te` / `tone_env` | On | Off | On | Ring-modulated tone + hardware envelope (FM metallic bells, phased synth bass) |
| `ne:<1-31>` / `noise_env:<1-31>` | Off | On | On | Hardware-envelope modulated noise |

---

### <a name="hardware-envelopes"></a>Hardware Envelopes (`hw_env=` and `hw_env_offset=`)

The AY-3-8910 has a single global hardware envelope generator (`R11`–`R13`) that can be driven at audio rates to produce non-square waveforms (sawtooth, triangle, and metallic/phased timbres).

- **Shapes**:
  - `saw_down` (`#08`): descending sawtooth (`\\\\\\`)
  - `tri_down` (`#0a`): triangle wave (`\/\/\/`)
  - `saw_up` (`#0c`): ascending sawtooth (`//////`)
  - `tri_up` (`#0e`): inverted triangle wave (`/\/\/\`)
- **Divisor (`:<divisor>`)**: the replayer computes `env_period = note_period / divisor` (power-of-2 divisors `16` and `32` use fast bit-shifts on Z80):
  - `saw_down:16` / `saw_up:16`: 16-step sawtooth at the **exact same pitch** as the tone channel.
  - `tri_down:32` / `tri_up:32`: 32-step triangle at the **exact same pitch** (smooth, warm sub-bass when used with `mixer=e`, or warm octave-sub chorus with `mixer=te`).
  - Non-power-of-2 divisors like `tri_down:22`: intentionally inharmonic ratio with the tone channel—produces glassy **DX7-style FM metallic bells** when paired with `mixer=t,te,te,t`!
- **`hw_env_offset=`**: adds a small signed period offset (e.g., `1`) to `env_period`, detuning the hardware envelope slightly against the square wave (`mixer=te`) to create slow analog phasing/chorus.

**Two hardware caveats to keep in mind**:
1. **Shared generator**: the AY-3-8910 has only *one* hardware envelope generator. Avoid playing two different `hw_env` instruments on different channels at the same time.
2. **Volume 15 override**: whenever a mixer step has HW env enabled (`e`, `te`, `ne`), the PSG hardware ignores the channel's 4-bit volume register and outputs at full amplitude (`15`). To silence an `e`/`te` instrument cleanly, end its `mixer=` track with `s` (or transition to `t` with a lower `vol=` envelope).

---

### <a name="sharing-instruments-across-songs"></a>Sharing Instruments Across Songs

PAKET compiles all TSV songs in a game into a single shared instrument table (up to 256 instruments total).
- You **can** reuse the same instrument name across multiple songs as long as its definition is **identical** in every song.
- If two songs define the same instrument name with *different* parameters, the compiler reports an error. Give song-specific variants a unique prefix (e.g. `cp-rhodes-lead`, `fe-phase-bass`).

---

## <a name="defining-sound-effects"></a>3. Defining Sound Effects & Inline Drums (`sfx:`)

If your song uses `sfx(...)` or `drum(...)`, declare them under the `sfx:` header (2 tab-separated columns: name and definition). Names should be valid assembler identifier characters (letters, digits, underscores).

### <a name="external-sfx-files"></a>External SFX Files

Point column 2 to a file path (quotes optional), resolved relative to the `.tsv` file:

```tsv
sfx:
open_hihat	"sfx_open_hihat.asm"
kick	"kick.bin"
laser	"laser.afx"
```

Supported file types:
- `.asm` — raw PAKET assembler register script
- `.bin` — raw PAKET binary register script
- `.afx` / `.ayfx` — AYFXEdit files *(note: AYFX files can be used with `sfx(...)`, but **not** with `drum(...)`)*

### <a name="inline-psg-register-scripts"></a>Inline PSG Register Scripts

Whenever column 2 contains an `=` sign, PAKET parses it directly as an **inline PSG register script**—no external files needed!

```tsv
sfx:
sfx_inline_kick	7=#b8,10=#0f,4=#40,5=#02,skip,10=#0e,4=#20,5=#05,skip,10=#0b,4=#40,5=#08,skip,10=#00
sfx_inline_hat	7=#1c,6=#01,10=#08,skip,10=#00,7=#38
sfx_inline_snare	7=#98,10=#0e,6=#05,4=#a0,5=#01,skip,7=#1c,10=#0c,6=#04,skip,10=#07,6=#03,skip,10=#00,7=#38
```

#### Inline Script Tokens (comma-separated)
- `<reg>=<val>` — write `<val>` (`0..255`) to PSG register `<reg>` (`0..15`). Numbers can be decimal, `#hex`, or `0xhex`.
- `skip` — end the current 50 Hz frame and wait 1 frame before executing the next tokens.
- `skip:<N>` — wait `<N>` frames (shorthand for repeating `skip` `N` times).
- `end` — stop the script early (optional; an end marker is always appended automatically).

#### AY-3-8910 Register Quick Reference (for writing inline drums)
Always write inline drum scripts targeting **Channel C (Channel 3)** registers—if you trigger `drum(...)` on Channel A or B, the replayer automatically remaps registers `4`, `5`, `10`, and the Channel C bits of `7` to the channel where `drum(...)` was placed!

| Register | Purpose (Channel C) | Common Drum Values |
|---|---|---|
| `4` | Channel C tone period (low 8 bits) | Pitch sweep for kicks/toms (`#40`, `#20`, ...) |
| `5` | Channel C tone period (high 4 bits, `0..15`) | Low `#01`–`#02` (high punch) → `#05`–`#08` (deep boom) |
| `6` | Global noise period (`#01`..`#1f`) | `#01` crisp hi-hat, `#04`–`#06` snare/clap, `#08`–`#0c` low crunch |
| `7` | Mixer (active-low bits: `0..2` = tone A/B/C, `3..5` = noise A/B/C) | `#b8` = tone C on, noise C off; `#1c` = noise C on, tone C off; `#98` = both tone C & noise C on; `#38` = tone C on (safe reset) |
| `10` | Channel C volume (`#00`..`#0f`) | Decay to `#00` on the final frame |

---

## <a name="writing-the-song"></a>4. Writing the Song (`song:`)

After the `song:` header, each row is one time step (whose duration is set by the tempo argument in `play-tsv-song("file.tsv", tempo)`), and the 3 tab-separated columns are PSG Channels 1, 2, and 3 (A, B, and C).

Each cell can be empty (sustaining whatever is currently playing on that channel) or contain a **comma-separated list of commands**:

### Commands Reference

- **Notes**: `<note>[#|b]<octave>` (case-insensitive).
  - Both Solfège (`Do, Re, Mi, Fa, Sol, La, Si`) and English (`C, D, E, F, G, A, B`) names are supported, with `#` (sharp) or `b` (flat), e.g., `Do3`, `C3`, `Re#4`, `Mib4`, `Bb2`, `Fa#5`.
  - Notes are written in the octave scale expected by PAKET's period table (`Do1` / `C1` up to `Si7` / `B7`).
- **Note cut (`-`)**: silences the channel immediately.
- **Instrument selection (`<instrument-name>`)**: switches the channel's active instrument (or alias) for the note in the same cell and all following notes on that channel until changed again.
  - Example: `volume(14),pan-flute,Re4`
- **Channel volume (`volume(<0..15>)`)**: sets the channel's attenuation level (`15` = full instrument volume, `14` = `-1` from every step of the instrument's `vol=` envelope, `13` = `-2`, ..., `0` = silent). Does not affect hardware-envelope steps (`e`/`te`).
- **Legato pitch slide (`slide(<ticks>)`)**: placed *before* a note in the same cell (e.g., `slide(4),Sol2`). Slides smoothly in a straight line from the channel's current pitch to the target note over `<ticks>` 50 Hz frames (`1..127`) **without retriggering** the volume/arpeggio envelopes.
- **Inline drum (`drum(<sfx-name>)`)**: triggers a short drum/percussion script *temporarily* on this channel, creating a **4-channel (or more) illusion** on a 3-channel PSG!
  - While the drum plays, the underlying music note/chord continues advancing silently in the background. The moment the drum finishes, the replayer automatically restores the channel's tone, volume, and mixer state.
  - Can appear alone in a cell (`drum(sfx_inline_hat)`) or together with a music note/chord (`drum(sfx_inline_kick),rhodes-maj7,Bb3`).
  - Only supports inline register-script SFX or raw PAK `.asm`/`.bin` SFX (not `.afx`/`.ayfx`).
- **Sound effect (`sfx(<sfx-name>)`)**: triggers an SFX on the dedicated SFX player (usually Channel 3). Unlike `drum(...)`, `sfx(...)` takes over the SFX channel until it ends and does not restore a chord bed underneath—ideal for long risers, downlifters, sweeps, and full-length drum tracks on a dedicated percussion channel.
- **Looping (`Repeat(<n>)` and `EndRepeat`)**: repeats a block of rows `<n>` times on that channel (nestable up to 3 levels deep). Place `Repeat(n)` in the first row of the block and `EndRepeat` in the last row of the block.
- **Song chaining (`PlaySong(<song-name>:<speed>)`)**: jumps to another song (passing `0` as `<speed>` keeps the current song's speed). If PAKET sees a manual `PlaySong` command, it skips automatic song-splitting optimization for that song.

Once a song reaches its last row, it loops automatically back to the beginning.

---

## <a name="practical-instrument--drum-recipes"></a>5. Practical Instrument & Drum Recipes

All of these recipes are tested on both MSX and Amstrad CPC and can be copied directly into `instruments-ext:` and `sfx:`.

### Vintage Suitcase Rhodes (`VOL_LOOP` Tremolo)
Uses a negative loop offset (`-10`) at the end of `vol=` for smooth 5 Hz tremolo, plus a 1-frame `+12` octave tine attack (`arp_repeat=-1`!) on the lead:
```tsv
rhodes-maj7	vol=11,10,9,8,6,7,8,9,10,10,9,8,7,6,-10	arp=0,4,7,11	arp_speed=1
rhodes-min7	vol=11,10,9,8,6,7,8,9,10,10,9,8,7,6,-10	arp=0,3,7,10	arp_speed=1
rhodes-lead	vol=13,12,11,10,7,8,9,11,12,12,11,9,8,7,-10	arp=12,0	arp_repeat=-1
```

### FM Metallic Bell, Carillon & Crystal Chime
Inharmonic `hw_env=tri_down:22` on just 2–3 attack frames gives a glassy DX7 bell ping before decaying cleanly on pure tone; `+19` (octave + 5th) creates music-box sparkle:
```tsv
celesta-bell	vol=14,12,11,10,9,8,7,6,5,4,3,2,1,0	vol_speed=1	arp=12,0	arp_repeat=-1	mixer=t,te,te,t	hw_env=tri_down:22
carillon-bell	vol=14,13,12,11,10,9,8,7,6,5,4,3,2,1,0	vol_speed=2	arp=12,0	arp_repeat=-1	pitch=0,0,0,0,1,0,0,0,0,-1	pitch_repeat=-10	mixer=t,te,te,te,t	hw_env=tri_down:22
crystal-chime	vol=11,10,9,8,7,6,5,4,3,2,1,0	vol_speed=1	arp=19,0	arp_repeat=-1
```

### Breathy Pan-Flute & Ocarina
Short bright noise transient (`tn:1`) on the first 1–2 frames simulates breath, followed by gentle pitch scoop, automatic portamento, and delayed vibrato:
```tsv
pan-flute	vol=5,8,11,12,12,11,11,10,10,9,9,8	pitch=3,1,0,0,0,0,0,1,1,0,-1,-1,0	pitch_repeat=-6	mixer=tn:1,tn:1,t	portamento=4
ocarina	vol=5,10,12,12,12,11,11,10,10,9,9,8	pitch=2,0,0,0,0,0,0,1,1,1,0,-1,-1,-1,0	pitch_repeat=-8	mixer=tn:1,t	portamento=3
```

### Pure Triangle Sub-Bass & Phased Electro Bass (`hw_env` + `hw_env_offset`)
Pure `mixer=e` with `tri_down:32` gives a clean, round sub-bass (always end with `s` to cut cleanly!). Adding `hw_env_offset=1` on a 4-frame `te` attack creates a warm, analog phased electro bass that doesn't overpower the melody:
```tsv
minimal-sub-bass	vol=15,15,15,15,15,0	mixer=e,e,e,e,e,s	hw_env=tri_down:32
electro-phase-bass	vol=15,15,15,15,11,10,8,5,0	mixer=te,te,te,te,t,t,t,t,s	hw_env=tri_down:32	hw_env_offset=1
```

### Built-In Dub-Echo Chord & Raindrop Delay
You can fake rhythmic delay/echo on a single channel by placing zeros between decaying bursts in `vol=`:
```tsv
dub-chord-min7	vol=13,11,8,5,3,0,0,0,0,0,0,0,0,0,0,0,0,0,8,6,4,3,1,0,0,0,0,0,0,0,0,0,0,0,0,0,5,4,3,2,1,0	arp=0,3,7,10
rain-chime	vol=12,10,8,6,4,2,0,0,0,0,0,0,7,5,3,2,1,0	arp=19,0	arp_repeat=-1
```

### C64 SID-Style PWM Lead (Two Detuned Channels)
Play the same melody simultaneously on Channel 1 (`sid-pwm-a`) and Channel 2 (`sid-pwm-b` or `sid-pwm-wide-b`). The `+1` / `+2` period offset produces authentic sweeping pulse-width phasing:
```tsv
sid-pwm-a	vol=7,11,13,13,12,12,11,11,10,10,9,9	pitch=0,0,0,0,0,0,0,0,1,1,0,-1,-1,0	pitch_repeat=-6
sid-pwm-b	vol=7,11,13,13,12,12,11,11,10,10,9,9	pitch=1,1,1,1,1,1,1,1,2,2,1,0,0,1	pitch_repeat=-6
```

### Funk Slap/Pop Bass & Synth-Brass
Negative starting pitch offsets drop downward quickly into the note for a punchy slap attack; positive starting offsets scoop upward for brass:
```tsv
slap-thumb	vol=14,13,11,10,8,6,4,2,1,0	pitch=-36,-11,-2,0
slap-pop	vol=14,12,9,6,3,1,0	pitch=-30,-8,-1,0
brass-lead	vol=7,11,13,13,12,12,11,11,10,10,9,8,7,6,5,4,2,0	pitch=5,1,0,0,0,0,0,1,1,0,-1,-1,0	pitch_repeat=-6
```

### Compact 4-Channel Inline Drum Kit (`sfx:`)
Short (2–7 frames) so underlying chords/pads restore immediately with almost no audible gap:
```tsv
sfx:
sfx_inline_kick	7=#b8,10=#0f,4=#40,5=#02,skip,10=#0e,4=#20,5=#05,skip,10=#0b,4=#40,5=#08,skip,10=#00
sfx_inline_snare	7=#98,10=#0e,6=#05,4=#a0,5=#01,skip,7=#1c,10=#0c,6=#04,skip,10=#07,6=#03,skip,10=#00,7=#38
sfx_inline_clap	7=#1c,6=#06,10=#0d,skip,6=#04,10=#0b,skip,6=#03,10=#07,skip,10=#00,7=#38
sfx_inline_hat	7=#1c,6=#01,10=#08,skip,10=#00,7=#38
sfx_inline_open_hat	7=#1c,6=#01,10=#09,skip,10=#07,skip,6=#02,10=#04,skip,10=#00,7=#38
sfx_techno_kick_clap	7=#98,10=#0f,6=#07,4=#d0,5=#01,skip,7=#b8,10=#0f,4=#00,5=#04,skip,7=#1c,6=#06,10=#0e,skip,7=#98,6=#05,10=#0d,4=#c0,5=#06,skip,7=#1c,6=#05,10=#09,skip,6=#04,10=#05,skip,10=#00,7=#b8
```

---

## <a name="mixing-channel-layout--optimization-tips"></a>6. Mixing, Channel Layout & Optimization Tips

### 1. Keep Bass Uninterrupted (Especially on Amstrad CPC!)
- **Best 4-channel layout**:
  - **Channel 1 (Left on CPC)**: Lead melody
  - **Channel 2 (Center on CPC)**: Bass — **no inline drums!**
  - **Channel 3 (Right on CPC)**: Chord pads / stabs + **all `drum(...)` hits** (also shares naturally with in-game SFX on Channel 3).
- **Why**: If you place a 4-frame `drum(sfx_inline_kick)` or `drum(sfx_inline_open_hat)` on the same channel as a short 5-frame staccato bass note, the drum steals 4 of its 5 frames, making rapid basslines sound choppy and inconsistent. Putting drums on a sustaining pad/chord channel (or on a sparse channel) keeps the bass rock-solid in both MSX mono and CPC ABC stereo.

### 2. Balancing Hardware-Envelope (`e` / `te`) Instruments
- Because `mixer=e` and `mixer=te` always play at volume `15`, holding a `saw_down:16` bass for a long time can easily overpower melody and chords.
- For punchy yet balanced bass or bells, use `te` only on the first **2–6 frames** (attack shimmer/growl), then switch to `t` with a controlled `vol=` envelope (`11 → 8 → 5 → 0`), or use the smoother `tri_down:32` shape instead of `saw_down:16`.

### 3. Don't Forget `arp_repeat=-1` for One-Shot Pitch Strikes
- `arp=12,0` **loops** by default (`12, 0, 12, 0, ...`), which sounds like a fast octave trill.
- For bells, harpsichords, and Rhodes tine attacks where you only want a 1-frame harmonic strike on tick 0, always add `arp_repeat=-1`.

### 4. ROM, RAM & CPU Cost (Automatic Feature-Gating)
PAKET only compiles Z80 code and RAM fields for features actually used by your game's songs:
- **Keep `drum(...)` on Channel 3 only** if you want the smallest/fastest replayer: using `drum(...)` exclusively in column 3 compiles single-channel inline drums (**Layout A**); placing `drum(...)` in column 1 or 2 enables any-channel register remapping (**Layout B**, ~190 extra ROM bytes + 16 extra RAM bytes).
- **Use power-of-2 values** for `glide=` (`2, 4, 8`) and `hw_env=` divisors (`16, 32`) whenever possible—they compile to fast Z80 bit-shifts instead of division loops.
- **Identical envelopes are deduplicated automatically**: if multiple chord instruments (`rhodes-maj7`, `rhodes-min7`, `rhodes-dom9`) share the exact same `vol=` envelope, PAKET stores that byte stream only once in ROM.
- **Note table trimming**: PAKET only emits PSG periods for notes actually used (or the contiguous span of notes if `arp=` or `slide()`/`portamento=` is used).

---

## <a name="complete-example-song"></a>7. Complete Example Song

A compact 16-row (1-bar) 4-channel synth-funk loop showing `instruments-ext:`, inline `sfx:`, `volume()`, `drum()`, and `slide()`:

```tsv
Mini Synth-Funk Loop (tempo 6)

instruments-ext:
lead-vib	vol=13,13,12,11,10,9,8,7,6,5,4,3,2,1,0	pitch=-6,-2,0,0,0,0,1,1,0,-1,-1,0	pitch_repeat=-6
phase-bass	vol=15,15,15,15,11,10,8,5,0	mixer=te,te,te,te,t,t,t,t,s	hw_env=tri_down:32	hw_env_offset=1
rhodes-min7	vol=11,10,9,8,6,7,8,9,10,10,9,8,7,6,-10	arp=0,3,7,10	arp_speed=1

sfx:
sfx_kick	7=#b8,10=#0f,4=#40,5=#02,skip,10=#0e,4=#20,5=#05,skip,10=#0b,4=#40,5=#08,skip,10=#00
sfx_snare	7=#98,10=#0e,6=#05,4=#a0,5=#01,skip,7=#1c,10=#0c,6=#04,skip,10=#07,6=#03,skip,10=#00,7=#38
sfx_hat	7=#1c,6=#01,10=#08,skip,10=#00,7=#38

song:
volume(14),lead-vib,mi5	volume(15),phase-bass,mi2	volume(13),drum(sfx_kick),rhodes-min7,mi3
		
	mi2	drum(sfx_hat)
sol5	mi3	
		drum(sfx_snare)
		
fa#5	mi2	drum(sfx_hat)
		
	mi2	drum(sfx_kick)
		
mi5	sol2	drum(sfx_hat)
		
re5	la2	drum(sfx_snare)
		
si4	slide(4),si2	drum(sfx_hat)
		
```

---

## <a name="replayer-rom--ram-cost-by-feature"></a>8. Replayer ROM & RAM Cost by Feature

PAKET automatically compiles only the replayer features used by at least one song in your game. The tables below show the exact Z80 replayer code (ROM) and state variables (RAM, excluding `music_buffer` and song/instrument/note data tables):

| Feature / TSV Syntax | Incremental ROM | Incremental RAM | Notes |
|---|---:|---:|---|
| **Minimal Base** (3ch notes + `instruments:`) | **737 B** | **54 B** | Core player, PSG flush, basic volume envelopes |
| `volume()` | +36 B | +3 B | Per-channel attenuation |
| `Repeat()` / `EndRepeat` | +66 B | +14 B | Up to 3 nested repeat levels |
| `PlaySong()` | +26 B | +0 B | Song chaining / sub-songs |
| `sfx()` | +27 B | +0 B | Triggering external/inline SFX on SFX channel |
| `vol_speed=` (`instruments-with-speed:`) | +41 B | +6 B | Per-instrument volume tick divider |
| `vol=` loop (`-N`) | +12 B | +0 B | Tremolo, sidechain pump, gated synths |
| `arp=` | +84 B | +9 B | Chord arpeggios & harmonic strikes |
| `arp_speed=` *(over `arp=`)* | +29 B | +6 B | Per-instrument arpeggio tick divider |
| `pitch=` | +116 B | +12 B | Vibrato, pitch scoops, detune, slap bass |
| `glide=` | +135 B | +15 B | Exponential auto-glide |
| `portamento=` / `slide()` | +334 B | +30 B | Linear pitch slides (heaviest single feature) |
| `mixer=` | +131 B | +6 B | Tone/noise/envelope switching per tick |
| `hw_env=` | +110 B | +10 B | Hardware saw/triangle waveforms (`R11`–`R13`) |
| `hw_env_offset=` *(over `hw_env=`)* | +95 B | +9 B | Phased/detuned hardware-envelope timbre |
| `drum()` on Channel 3 only *(Layout A)* | +184 B | +5 B | Fast single-channel 4ch inline drums |
| `drum()` on Channel 1 or 2 *(Layout B, over A)* | +218 B | +10 B | Adds any-channel register remapping |

> **Shared helpers**: Several features share internal Z80 routines (envelope looping, 16-bit division, signed period math, base-period tracking), which are only included once—so enabling multiple features together costs **less** than the sum of their individual rows.

### Typical Full Configurations

| Configuration | Total ROM | Total RAM |
|---|---:|---:|
| **Minimal** (notes + basic `instruments:`) | 737 B | 54 B |
| **Classic PAKET** (`volume`, `vol_speed`, `vol` loop, `Repeat`, `sfx`) | 919 B | 77 B |
| **Typical 4-Ch Modern** (`volume`, `vol` loop, `arp` + `arp_speed`, `pitch`, `drum` Ch 3) | 1,197 B | 92 B |
| **All Features (Layout A — `drum()` on Ch 3 only)** | 2,022 B | 173 B |
| **All Features (Layout B — `drum()` on any channel)** | 2,222 B | 183 B |

*(Exact ROM size varies slightly depending on song compression, multipage switching, and AYFX settings in your `.pak` project.)*

Back [home](https://github.com/santiontanon/paket/wiki)

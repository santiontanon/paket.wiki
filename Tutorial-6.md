# PAKET Engine Tutorial 6: TSV Music Format


This sixth tutorial will teach you how to compose music in the PAKET Engine's native `.tsv` music format. The TSV music format has been greatly expanded in PAKET v1.3.0—adding arpeggios, pitch vibrato & glides, mixer & hardware-envelope synthesis, looping volume tremolo, and 4-channel inline drums—which this tutorial focuses on.

Unlike previous tutorials, we will not build a new game from scratch here; instead, we have prepared a small "music jukebox" project with **12 buttons**, each playing a different demo song that showcases these PSG techniques. You can find the full project in the repository at [`examples/tutorials/tutorial6-music`](https://github.com/santiontanon/paket/tree/main/examples/tutorials/tutorial6-music), and the complete format reference in the [TSV Music Format documentation](https://github.com/santiontanon/paket/wiki).


<img width="695" height="497" alt="tutorial6-music jukebox running on CPC with a song selected and its description shown in the text area" src="https://github.com/user-attachments/assets/36a47cfa-2300-4610-ab39-d32fdaebcf69" />



Step 1: Exploring the Example Project & Choosing an Editor.
===========================================================

Before writing your first song, try compiling and running the example project so you can hear what the PSG replayer is capable of. Navigate to `examples/tutorials/tutorial6-music` and run:

- For MSX: `./build-msx.sh` (runs `java -jar ../../../target/PAKET.jar msx/game.pak msx en msx/built -no-song-opt`)
- For Amstrad CPC: `./build-cpc.sh` (runs `java -jar ../../../target/PAKET.jar cpc/game.pak cpc en cpc/built -no-song-opt`)

Launch the generated `.rom` (MSX) or `.cdt`/`.dsk` (CPC) in an emulator and click the 12 buttons to hear the demo tracks (ranging from C64-style PWM and Andean pan-flute to French electro, City-Pop tremolo Rhodes, and a 3/4 clocktower waltz). Notice that the **exact same `.tsv` files** work on both MSX and Amstrad CPC—PAKET automatically adjusts note frequencies, pitch offsets, noise periods, and 50/60 Hz timing for each platform!

### Choosing an Editor for `.tsv` Files

A `.tsv` file is simply a **Tab-Separated Values** text file:
- **Spreadsheet editor (recommended for beginners)**: Google Sheets, LibreOffice Calc, or Excel. Putting the 3 PSG channels into columns `A`, `B`, and `C` gives you a clean, tracker-like grid where it is easy to align beats across channels. When you are done, just export or download the sheet as **Tab-separated values (`.tsv`)**.
- **Plain text editor**: VS Code, Notepad++, Sublime Text, or Vim also work great—just make sure your editor inserts real **Tab** characters (`\t`) between columns rather than spaces.

<img width="568" height="729" alt="A .tsv song open in Google Sheets" src="https://github.com/user-attachments/assets/0a8008a0-7b77-4f5b-bc3c-155d7a56db47" />


Step 2: Creating Your First `.tsv` Song.
========================================

Let us start as simple as possible: one piano instrument and a 4-note melody on Channel 1.

Create a new file called `my-song.tsv` inside `examples/tutorials/tutorial6-music/msx/` (and/or `cpc/` if you are testing on CPC), and enter the following (using a single **Tab** between columns):

```tsv
My First PAKET Song

instruments:
my_piano	13,12,11,10,9,8,7,6,5,4,3,2,1,0

song:
my_piano,Do4		
		
		
		
Mi4		
		
		
		
Sol4		
		
		
		
Do5		
		
		
-		
```

Let us see what each part does:

*   **Top header (`My First PAKET Song`)**: Anything above the first section tag (`instruments:`, `instruments-ext:`, `sfx:`, or `song:`) is ignored, so you can put comments, titles, or tempo notes there.
*   **`instruments:`**: Defines simple volume-envelope instruments. Column 1 is the instrument name (`my_piano`), and Column 2 is a comma-separated list of PSG volumes (`0`–`15`) played once per 50 Hz tick. Ending in `0` makes each note fade smoothly to silence.
*   **`song:`**: Everything after this row is tracker data with **3 tab-separated columns** (PSG Channels 1, 2, and 3).
    *   In row 1, `my_piano,Do4` selects the `my_piano` instrument on Channel 1 and plays `Do4`. Subsequent notes on Channel 1 (`Mi4`, `Sol4`, `Do5`) automatically keep using `my_piano` until you switch instruments.
    *   Both Solfège (`Do, Re, Mi, Fa, Sol, La, Si`) and English (`C, D, E, F, G, A, B`) note names work, with optional `#` or `b` accidentals (e.g., `Re#4`, `Bb2`, `Fa#5`), and are case-insensitive.
    *   Empty rows advance time while holding the current notes.
    *   `-` cuts (silences) the channel immediately.
    *   When the song reaches the last row, it automatically loops back to the beginning.

### Adding Your Song to the Example Game

Now let us hook `my-song.tsv` up to **Button 1** in `msx/game.pak` (or `cpc/game.pak`). Open `game.pak` and find the rule for `use-object(1)` (around line 151):

```pak
    repeating-rule use-object(1):
        message("Playing electro1_cyberpunk_club_pkt.tsv: ...")
        play-tsv-song("electro1_cyberpunk_club_pkt.tsv", 5)
        set-variable(song, 1)
        call-script("reset-buttons")
        change-object-state(1, "open")
```

Change the `message` and `play-tsv-song` lines to point to your new file:

```pak
    repeating-rule use-object(1):
        message("Playing my-song.tsv!")
        play-tsv-song("my-song.tsv", 6)
        set-variable(song, 1)
        call-script("reset-buttons")
        change-object-state(1, "open")
```

The second parameter of `play-tsv-song` (`6`) is the **tempo** (how many 50 Hz ticks each row lasts—smaller numbers play faster, larger numbers play slower).

Save `game.pak`, run `./build-msx.sh` (or `./build-cpc.sh`), launch the game, and click **Song 1**. You should hear your 4-note piano arpeggio looping!


Step 3: Upgrading to `instruments-ext:` (Lead, Bass & Chords).
==============================================================

Plain volume envelopes are great for simple tunes, but PAKET v1.3.0 introduces `instruments-ext:`, where each instrument can combine multiple tab-separated `key=value` attributes: arpeggios (`arp=`), pitch vibrato/scoops (`pitch=`), glides (`glide=` / `portamento=`), noise/envelope mixing (`mixer=`), hardware waveforms (`hw_env=`), and looping volume envelopes (`vol=...,-N`).

Let us replace `instruments:` in `my-song.tsv` with **4 expressive instruments** (we prefix them with `tut_` so their names never collide with any instrument defined in the other 11 songs of `tutorial6-music`):

```tsv
instruments-ext:
tut_lead	vol=13,13,12,11,10,9,8,7,6,5,4,3,2,1,0	pitch=-5,-1,0,0,0,0,1,1,0,-1,-1,0	pitch_repeat=-6
tut_bass	vol=15,15,15,11,10,8,5,2,0	mixer=te,te,te,t,t,t,t,t,s	hw_env=tri_down:32
tut_chord_min	vol=11,10,9,8,6,7,8,9,10,9,8,7,-8	arp=0,3,7	arp_speed=1
tut_chord_maj	vol=11,10,9,8,6,7,8,9,10,9,8,7,-8	arp=0,4,7	arp_speed=1
```

Let us look at what makes each one sound richer than a raw square wave:

*   **`tut_lead` (Synth lead with pitch scoop & vibrato)**: `pitch=-5,-1,0,...` adds a tiny downward pitch-bend attack on tick 0–1 (negative period offset = higher pitch), waits 4 ticks, and then `pitch_repeat=-6` loops the last 6 offsets (`1,1,0,-1,-1,0`) for smooth delayed vibrato.
*   **`tut_bass` (Warm hardware-envelope bass)**: Uses the AY-3-8910's triangle hardware envelope (`hw_env=tri_down:32`) mixed with tone (`te`) for just the first 3 attack ticks to give a fat, warm punch, then drops to pure tone (`t`) so it blends smoothly without overpowering the melody, ending with `s` (silent).
*   **`tut_chord_min` & `tut_chord_maj` (Tremolo arpeggio chords)**: `arp=0,3,7` (minor triad) and `arp=0,4,7` (major triad) rapidly cycle semitone offsets (`arp_speed=1` holds each note 2 ticks = 25 Hz) to play a full 3-note chord on a single PSG channel! Meanwhile, the `-8` at the end of `vol=` loops the last 8 volume steps (`6,7,8,9,10,9,8,7`) for a lush Fender Rhodes-style tremolo.

> **Tip**: You only pay ROM/CPU cost for the features you actually use. PAKET inspects all songs in your game and automatically strips out unused replayer features!

Try putting these 3 voices together into a 1-bar (16-row) groove in `song:` (notice `volume(14)`, `volume(15)`, `volume(13)` in row 1 to balance the 3 channels cleanly):

```tsv
song:
volume(14),tut_lead,mi5	volume(15),tut_bass,la2	volume(13),tut_chord_min,la3
		
	la2	
do6	la3	
si5		
		
la5	la2	
sol5		
fa5	fa2	tut_chord_maj,fa3
		
	fa2	
la5	fa3	
sol5		
		
fa5	fa2	
mi5		
```

Recompile and click **Song 1**—already it sounds like a full 3-voice chiptune arrangement!


Step 4: Adding Sound Effects & Inline Drums (`sfx:`).
=====================================================

Now let us add percussion! PAKET supports **two ways** to include drums and sound effects inside a `.tsv` song, both declared under an `sfx:` section placed right before `song:`:

### Option A: External SFX Files (e.g., AYFXEdit)

If you want to design classic chiptune percussion, laser zaps, or sweeps visually, you can use Shiru's [AYFXEdit](https://shiru.untergrund.net/software.shtml) to create `.afx` / `.ayfx` files (or write raw PAKET `.asm`/`.bin` SFX files), declare them under `sfx:`, and trigger them in your song with `sfx(name)`:

```tsv
sfx:
snare	"snare.afx"
hihat	"hihat.afx"
```

<!-- SCREENSHOT 3: AYFXEdit showing a simple snare or hi-hat sound effect being edited -->

When triggered with `sfx(snare)`, the effect plays on PAKET's dedicated SFX channel (Channel 3) until it finishes. This is ideal for long sound effects like noise-sweep risers, downlifters, or a dedicated percussion channel (see `sfx2_progressive_drop_pkt.tsv` and `dreamwave2_sunset_pkt.tsv` in `tutorial6-music` for examples).

### Option B: Inline PSG Register Scripts & 4-Channel `drum(...)`

If you already have **all 3 PSG channels busy** (lead on Channel 1, bass on Channel 2, chords on Channel 3), how do you add drums without losing your chords?

With **`drum(name)`**! Instead of taking over a whole channel permanently, `drum(name)` plays a super-short (2–4 frame) inline PSG register script on that channel and **automatically restores the underlying chord the instant the drum ends**—creating a convincing **4-channel illusion** on a 3-channel chip!

Even better, you do not need any external files: if column 2 under `sfx:` contains `=`, PAKET parses it directly as an inline PSG register script (`reg=val`, with `skip` advancing 1 frame at 50 Hz):

```tsv
sfx:
tut_kick	7=#b8,10=#0f,4=#40,5=#02,skip,10=#0e,4=#20,5=#05,skip,10=#0b,4=#40,5=#08,skip,10=#00
tut_snare	7=#98,10=#0e,6=#05,4=#a0,5=#01,skip,7=#1c,10=#0c,6=#04,skip,10=#07,6=#03,skip,10=#00,7=#38
tut_hat	7=#1c,6=#01,10=#08,skip,10=#00,7=#38
```

Here is what those 3 short scripts do on Channel 3 (registers `4`/`5` = tone period, `6` = noise frequency, `7` = mixer, `10` = volume):
*   **`tut_kick`** (4 frames): pure tone sweeping rapidly downward in pitch (`5=#02` → `#05` → `#08`) for a punchy synth kick.
*   **`tut_snare`** (4 frames): starts with tone + noise (`7=#98`) for body, then decays through bright crisp noise (`7=#1c`, `6=#04` → `#03`).
*   **`tut_hat`** (2 frames): a crisp 1-frame burst of high-frequency noise (`6=#01`) followed by silence.

> **Mixing tip**: Always put `drum(...)` on your **sustaining chord/pad channel** (Channel 3) rather than your bass channel! That way your bass stays 100% uninterrupted on both MSX mono and Amstrad CPC ABC stereo, and keeping `drum(...)` on Channel 3 also lets PAKET compile its smallest, fastest inline-drum replayer.


Step 5: Putting It All Together — A Complete 2-Bar 4-Channel Song!
==================================================================

Let us combine everything—our vibrato lead (plus a smooth `slide(4)` pitch glide in bar 2!), warm hardware-envelope bass, tremolo arpeggio chords, and 3-piece inline drum kit—into a complete, seamless **2-bar (32-row) synth-pop loop** (`Am → F → C → G`).

Replace the contents of `my-song.tsv` with the following:

```tsv
My First PAKET Song (tempo 6)

instruments-ext:
tut_lead	vol=13,13,12,11,10,9,8,7,6,5,4,3,2,1,0	pitch=-5,-1,0,0,0,0,1,1,0,-1,-1,0	pitch_repeat=-6
tut_bass	vol=15,15,15,11,10,8,5,2,0	mixer=te,te,te,t,t,t,t,t,s	hw_env=tri_down:32
tut_chord_min	vol=11,10,9,8,6,7,8,9,10,9,8,7,-8	arp=0,3,7	arp_speed=1
tut_chord_maj	vol=11,10,9,8,6,7,8,9,10,9,8,7,-8	arp=0,4,7	arp_speed=1

sfx:
tut_kick	7=#b8,10=#0f,4=#40,5=#02,skip,10=#0e,4=#20,5=#05,skip,10=#0b,4=#40,5=#08,skip,10=#00
tut_snare	7=#98,10=#0e,6=#05,4=#a0,5=#01,skip,7=#1c,10=#0c,6=#04,skip,10=#07,6=#03,skip,10=#00,7=#38
tut_hat	7=#1c,6=#01,10=#08,skip,10=#00,7=#38

song:
volume(14),tut_lead,mi5	volume(15),tut_bass,la2	volume(13),drum(tut_kick),tut_chord_min,la3
		
	la2	drum(tut_hat)
do6	la3	
si5		drum(tut_snare)
		
la5	la2	drum(tut_hat)
sol5		
fa5	fa2	drum(tut_kick),tut_chord_maj,fa3
		
	fa2	drum(tut_hat)
la5	fa3	
sol5		drum(tut_snare)
		
fa5	fa2	drum(tut_hat)
mi5		
sol5	do3	drum(tut_kick),tut_chord_maj,do4
		
	do3	drum(tut_hat)
do6	do4	
re6		drum(tut_snare)
		
do6	do3	drum(tut_hat)
si5		
re6	sol2	drum(tut_kick),tut_chord_maj,sol3
		
	sol2	drum(tut_hat)
si5	sol3	
slide(4),la5		drum(tut_snare)
		
sol5	sol2	drum(tut_hat)
mi5	si2	
```

Notice two neat details in the finished song:
- In row 1 (and every chord change on rows 9, 17, 25), Channel 3 triggers **both** a drum and a new chord in the same cell (`drum(tut_kick),tut_chord_min,la3`): the kick hits immediately for 4 frames, and as soon as it finishes, the shimmering chord appears seamlessly underneath!
- Near the end of bar 2 (`slide(4),la5`), Channel 1 glides smoothly from `si5` down to `la5` over 4 frames without retriggering the envelope.

Recompile with `./build-msx.sh` or `./build-cpc.sh`, fire up your emulator, and click **Song 1** to hear your finished 4-channel track!

### Where to Go Next

*   **Inspect the other 11 demo songs** in `examples/tutorials/tutorial6-music/msx/` to see real-world examples of FM metallic bells (`bell_waltz_clocktower_pkt.tsv`), breathy pan-flute & ocarina (`wind3_andes_panflute_pkt.tsv`), dual-channel C64 PWM (`pwm1_c64_demoscene_pkt.tsv`), `hw_env_offset` phased electro bass (`electro1_cyberpunk_club_pkt.tsv`), and built-in dub-echo chords (`inline5_dub_minimal_4ch_v2_pkt.tsv`).
*   **Read the full [TSV Music Format Reference](https://github.com/santiontanon/paket/wiki)** for every supported attribute, mixer mode, hardware envelope shape, and copy-pasteable instrument recipes.

Back [home](https://github.com/santiontanon/paket/wiki)

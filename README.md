# NOVE 16 for the Sonicware ELZ_1

By **rosen**. An unofficial synthesizer firmware for the **original ELZ_1**: 24 engines, 8 voices, 6 reverbs, 32 sequences of up
to 128 steps, a chord mode, and 100 user sounds per engine. Manuale in italiano: `LEGGIMI.txt`.

![The 24 engines](screens.png)

**Contents:** [Before you start](#before-you-start) · [1. Hako](#1-from-a-stock-elz_1-to-hako-once) ·
[2. Try it](#2-try-nove-from-ram) · [3. Install it](#3-install-nove) · [Going back](#going-back) ·
[If something goes wrong](#if-something-goes-wrong) · [**Manual**](#manual) · [Build it](#build-it) · [Credits](#credits)

## Before you start

| In this archive | |
|---|---|
| `install-hako.sh`, `hako/` | step 1: Hako 0.2.0, for a unit that still runs Sonicware's firmware |
| `web/` | step 2: a page that runs NOVE from RAM, or installs it, on any computer with Chrome |
| `install.sh` | step 3: the installer for the Mac |
| `source/` | the complete source, and the tests |
| `LICENSE`, `LICENSES/`, `CREDITS.md` | licences, and who made what |

- NOVE is an app for **[Hako](https://hako.chalkwalkmusic.com)**, ChalkWalk's open platform for the ELZ_1. If your unit already
  starts Hako 0.2.0, skip step 1.
- **Get Sonicware's firmware file (`ELZ_1.bin`, v7.0) from their website and keep it safe: it is the way back.** It is not in
  this archive.
- For the original ELZ_1 only, **not** the ELZ_1 play.
- You need a USB **data** cable, and stable power while the unit updates.
- NOVE was developed on one unit. Once Hako is on, try NOVE from RAM first: that writes nothing, unless you press SAVE.
- Turn the volume down for the first start. You do all this at your own risk.

## 1. From a stock ELZ_1 to Hako (once)

This replaces the unit's system program, using the unit's own SYSTEM UPDATE. The boot menu (the one you get with OSCILLATOR) is
never written, so you can go back. **Never choose STORAGE FORMAT.**

1. Switch the unit on holding **OSCILLATOR**, and choose **USB MSC**. Its small disk (8 MB) appears on the computer.
2. Put Hako on that disk:
   - **Mac:** in the Terminal, type `bash ` (with the space), drag `install-hako.sh` into the window, press Enter. It copies
     the whole disk to your Desktop, checks the copy, keeps Sonicware's `ELZ_1.bin` in `STOCK/`, and puts Hako on.
     It needs python3; if the Mac offers to install the command line tools, accept and run it again.
   - **Any computer, by hand:** copy the whole disk to a safe place. If there is an `ELZ_1.bin` in its root, move it into a
     folder `STOCK` on the same disk. Then copy `hako/ELZ_1.BIN`, and everything inside `hako/disk/`, to the root of the disk.
3. Eject the disk.
4. On the unit choose **SYSTEM UPDATE**. Don't switch it off while it writes.
5. It restarts into Hako's menu.

## 2. Try NOVE from RAM

1. Unit in Hako's menu, connected by USB.
2. Open `web/index.html` in **Chrome** (or Edge), from the unzipped folder: right click, Open with. Safari and Firefox won't do.
3. Allow MIDI when it asks, choose the port **ELZ_1**, press **Try from RAM**.

If Chrome doesn't offer MIDI on a page opened this way: in a terminal opened in this folder,
`python3 -m http.server 8765 --bind 127.0.0.1 --directory web`, leave it open, and go to <http://127.0.0.1:8765/>.

Switch the unit off and NOVE is gone. Only SAVE writes to the disk, even when NOVE runs from RAM.

## 3. Install NOVE

- **Mac:** unit in Hako's menu, its disk visible in the Finder. In the Terminal type `bash `, drag `install.sh` into the window,
  press Enter. It copies the whole disk to your Desktop, checks the copy, writes `NOVE.APP`, and makes it start at power-on. It
  asks before removing anything.
- **Any computer:** press **Install to disk** on the page of step 2, then choose NOVE in Hako's menu with OK. From then on it
  starts at power-on.

NOVE needs about 874 KB on the unit's disk, plus up to 1.3 MB if you fill all 2400 user slots.

**Never delete `APP.BIN` from the unit's disk: it is Hako's launcher.**

Updating from an older NOVE: do step 3 again. Your sounds and sequences stay.

## Going back

- **To Hako's menu:** three quick clicks on POWER, or hold MENU while switching on.
- **Remove NOVE:** in Hako's menu, delete `NOVE.APP` from the unit's disk, and `NOVE.SAV` and `PRE_nn.NOV` (your sounds) if you
  don't want them.
- **To Sonicware's firmware:** switch on holding OSCILLATOR, choose USB MSC, copy their `ELZ_1.bin` (from `STOCK/`, your copy or
  their website) to the root of the disk in place of Hako's, eject, choose SYSTEM UPDATE.

## If something goes wrong

| | |
|---|---|
| The unit doesn't start, or shows only text | Switch on holding OSCILLATOR. If its menu comes up, USB MSC gives you the disk: check that `APP.BIN` is there, or go back to Sonicware's firmware as above |
| `install-hako.sh` says `ELZ_1.bin` "is neither Sonicware's nor Hako's" | It doesn't recognise that file, and changes nothing. The copy is on your Desktop: remove `ELZ_1.bin` from the root of the unit's disk and run the script again |
| `install-hako.sh` finds 0 disks, but the disk is in the Finder | The disk may be empty. Give its name: `bash install-hako.sh "/Volumes/NAME"` |
| The disk doesn't appear on the computer | While NOVE plays it is hidden on purpose: go to Hako's menu. Otherwise try another cable: many only charge |
| The page doesn't find the ELZ_1 | Use Chrome, with the unit in Hako's menu; reload the page and allow MIDI |
| "found 0 ELZ_1 disks" | Wait for the disk to appear in the Finder and run the script again |
| Not enough space | Run `install.sh` again and let it remove `STOCK` (it stays in the copy on the Desktop) |
| TYPE turns the wrong way | MENU three times, knob 1, "type dir", then SAVE |
| Clicks, and "late" goes up | Fewer notes or a lighter engine. The word next to "late" says what took the time |

# Manual

## Controls

| | |
|---|---|
| TYPE | engine |
| − / + | sound (hold to repeat) |
| knobs 1–4 | the four values at the bottom of the screen: same order, same colours |
| OSC, ENV, FILTER, EFFECTS, ARP/SEQ | the page; again: the next one |
| OCT− / OCT+ | octave. Both, briefly: octave 0 and notes off. Both for 1.5 s: chord mode |
| OK | play / stop |
| TAP | record |
| SAVE | save (below) |
| MENU | the system pages |
| MENU + TYPE | tempo |
| MENU + knobs 1–4 | fine steps |
| MENU + − / + | previous / next sequence |
| MENU + TAP | clear the sequence; again: bring it back |
| MENU + OK | all notes off (not while recording) |
| POWER, three clicks | Hako's menu |

"dsp" at the top is the peak load of the processor.

## Saving

Nothing is kept at power-off unless you press SAVE. The sound stops for a moment while it writes.

- **A sound:** sequencer stopped, SAVE. Choose one of 100 slots with − / + or a knob, SAVE again. TAP twice empties a slot; OK
  goes back. A sound keeps everything: engine, envelopes, filter, LFO, pan, level, reverb with its algorithm, delay, chorus,
  drive. The master section is one for the whole instrument. Sequences and settings are saved along with it.
- **Only sequences and settings:** SAVE from the ARP/SEQ or system pages.

On the disk, `PRE_nn.NOV` are your sounds, one file per engine (52 KB at most), and `NOVE.SAV` holds sequences, chords and
settings. Copy them to a computer from Hako's menu to keep them safe.

## Engines

All have 8 voices. The first two OSC pages are the engine's own. On most engines the last one is *voice*: glide, voice, unison, pan.

| Engine | What it is | OSC page 1 | OSC page 2 |
|---|---|---|---|
| **fm6** | six-operator FM, 32 algorithms, 64 sounds | algo, feedb, mod, mod env | operator: op, level, coarse, fine. Page 3: op, detune, velo, spread |
| **prophet** | two-oscillator analogue poly, 64 sounds | mixer: osc a, osc b, noise, low b | osc a: freq, saw, pulse, width. Pages 3–4: osc b. Page 5: poly mod |
| **grain** | granular, two sources | size, density, pos, spread | morph, spray, scan, gain. Pages 3–4: type, tone, motion, seed of each source |
| **cloud** | clouds of wavetable grains, stereo | wave, size, density, spread | detune, chirp, stack, tone. Page 3: bank, scan, rate, depth. Page 4: freeze, width, glide, voice |
| **rhodes** | electric piano, 8 models | model, tone, bell, drive | decay, hammer, tremolo, rate |
| **june** | Juno-style, a filter per voice | saw, pulse, width, pwm | sub, noise, hpf, drift |
| **tape** | tape-replay keyboard | sound, wow, flutter, wear | drive, hiss, attack, tone |
| **swallow** | each note modulates its neighbour: one note is almost a sine, a chord is something else | hunger, order, ratio, feedb | digest, limit, tone, spread |
| **dna** | each note inherits the last one's timbre, and mutates | mutate, memory, select, seed | wave, age, sub, ancestor (back to the origin) |
| **halo** | harmonics that orbit the note | halo, rotate, height, lock (to the harmonics of the chord) | open, bright, air, sub |
| **tide** | voices that rise and fall in waves | tide, period, lag, undertow | foam, depth, tone, sub |
| **choir of one** | a singer, or six | singers, vowel, human, width | breath, age, tone, sub |
| **weave** | the notes of the chord swap harmonics | weave, thread, swap, speed | knots, spread, tone, sub |
| **ember** | tuned breath; with high heat it sings by itself | breath, heat, tune, sparks | ash, body, tone, sub |
| **copy** | a copy of a copy: every turn loses some highs and a few pieces | wave, loop, loss, holes | drift, grit, tone, sub |
| **bellows** | one bellows for all the notes: the more you hold, the emptier it gets | wave, lung, hunger, breath | reeds, sag, tone, sub |
| **melt** | the chord melts and recovers | wave, heat, melt, drift | speed, bubbles, tone, sub |
| **carousel** | every note rides a horse: near, far, left, right | wave, spin, radius, doppler | pipes, wear, tone, sub |
| **siero** | two wavetables, 256 tables, 9 warps | table, position, warp, amount | table, position, pitch, a / b. Page 3: unison, detune, sub, noise |
| **prepared** | prepared piano: two strings per note, with something resting on them | object, where, hammer, ring | decay, stiff, detune, tone |
| **rain** | drops that fall on the notes you hold | drops, size, pool, spread | height, splash, pulse, glass |
| **firefly** | saws that listen to each other, scattered, then locked into one | flies, spread, sync, path | speed, wave, width, sub |
| **origami** | a sine folded many times behind a low-pass gate | folds, gate, bend, sym | fm, ratio, open, sub |
| **jawari** | a string that grazes a curved bridge, sitar-like | bridge, buzz, pluck, sympa | decay, bend, drone, tone |

More about some of them:

- **copy, bellows, melt, carousel**: *wave* goes smoothly through sine, tri, flute, organ, soft, saw, reed, square, hollow, pulse,
  strings, choir, brass, epiano, bell, broken.
- **tape**: *sound* is flute, strings, choir, brass, cello or vibes, all synthesized: there are no samples.
- **swallow**: *order* is chain, hunt, circle or king.
- **cloud**: with *freeze* the notes you release stay until you play others.
- **melt**: *melt* is how far the whole chord sinks (about half a semitone at most), *drift* how far the notes come apart.
- **siero**: 16 families of 16 tables (basic, pulse, reso, vowel, throat, organ, comb, sync, fm, fold, phase, glass, bits, dust,
  ring, grain), 32 shapes each. MENU + knob 1 jumps to the next family. Warps: sync, bend +, bend −, pwm, mirror, fold, steps,
  fm b, ring b. Unison goes up to 7; past two notes its copies go down by themselves, and b has half as many as a.
- **prepared**: *object* is open, bolt, rubber or paper. *where* is the object's place on the string, and where you listen from.
  *ring* is four strings nobody touches, that resonate with the chord.
- **rain**: the key itself is a drop. *height* spreads over octaves, *pulse* makes the drops wait for the next sixteenth, *glass*
  goes from water to glass.
- **firefly**: 1 to 7 *flies* per note. *path* says when they lock: late, early, pulse or hold; *speed* says how fast.
- **origami**: *gate* is how long the gate stays open after the key, *open* how open it stays while you hold (0: plucked).
- **jawari**: *pluck* is where the string is plucked and listened to, *bend* brings the note in from below, *drone* adds a string
  an octave down.

## Envelope, filter, LFO

- **ENV**: attack, decay, sustain, release; then *env to*: pitch, shape, glide, voice (shape also moves the LFO's second
  destination). fm6, prophet and grain have envelopes of their own.
- **FILTER**: cutoff, reso, type (lp 24, lp 12, band, high), env. prophet has its own filter envelope; grain has drive.
- **LFO** (inside FILTER): rate, wave (sine, triangle, saw, square, sample & hold), filter, pitch (0–100 cents). Past its
  maximum *rate* follows the tempo: 8, 4, 2, 1 bars, 1/2. 1/2 1/4. 1/2T 1/4 1/8. 1/4T 1/8 1/16. 1/8T 1/16 1/16T 1/32.
- **lfo to**: level, plus three destinations that belong to the engine:

| | | | | | |
|---|---|---|---|---|---|
| fm6 | mod, drive, pan | swallow | hunger, feedb, digest | bellows | wave, reeds, sag |
| prophet | osc b, width, mix | dna | age, detune, sub | melt | wave, heat, bubbles |
| grain | position, morph, size | halo | height, halo, open | carousel | wave, radius, pipes |
| cloud | density, wave, size | tide | octave, foam, detune | siero | pos a, amount, pos b, a / b, detune, sub, noise |
| rhodes | bell, tone, drive | choir of one | vowel, age, breath | prepared | where, tone, ring |
| june | width, mix, sub | weave | weave, tone, swap | rain | drops, height, pool |
| tape | blend, drive, flutter | ember | breath, heat, body | firefly | sync, wave, spread |
| origami | folds, fm, sym | copy | wave, holes, grit | jawari | bridge, pluck, sympa |

## Effects

1. **effects**: amounts of reverb, delay, chorus and drive. Drive goes from warm and lo-fi, through fuzz, to very distorted, at the
   same volume.
2. **reverb** and 3. **space**: *algo* chooses, and each algorithm keeps its own values. Amount at 100 is reverb alone.

   | algo | page 2 | page 3 |
   |---|---|---|
   | galactic | amount, decay (at the maximum it holds the tail), algo, width | size, drift, bright, pre |
   | verbity | amount, sustain, algo, width | size, mulch, pre, low cut |
   | cosmos | amount, regen, algo, width | derez, filter, early, pre |
   | cathedral | amount, regen, algo, width | derez, filter, early, position |
   | matrix | amount, size, algo, flavor | filter, damping, speed, vibrato |
   | midiverb | amount, regen, algo, width | depth, bright, output, pre |

   They come from Airwindows plugins, adapted to the ELZ_1's processor, so they are not identical to them.
4. **delay**: amount, time, feedb, colour.
5. **chorus**: Juno style, stereo: amount, mode (I, II, I+II), depth, tone.
6. **master**: glue (compressor), warm, air, volume. At 0 each is off. The red bar shows how much it is compressing.

## Chord mode

Hold OCT− and OCT+ together for 1.5 s; on its page, again to switch it off. It stays on in every page ("chord" at the top).

- **mode**: *one* is one shape, moved by the key; *bank* is twelve chords, one for each key of the octave.
- **shape / bank**: 16 of each (also − / +). **invert**: inversions. **strum**: 0–200 ms.
- In a bank the middle octave plays the chords as you made them; the other octaves change the voicing, not the chord. A key
  without a chord plays its single note.
- **To make your own:** TAP. In a bank, the first key is the one to map; then play the notes (again: remove it), and OK for the next
  key. Knob 3 is the octave, OCT− + OCT+ briefly empties it, TAP ends. SAVE, choose a slot, SAVE again.
- 16 shapes, bank 1 (C major) and bank 2 (C minor) are ready; the other banks are empty.

## Piano roll and sequences

**ARP/SEQ** opens the piano roll. Without REC you look and play: nothing is changed. TAP switches REC on (red line).

- REC, stopped: the keys write into the step under the cursor, which stays there. REC, playing: you record live, in time.
- Knobs: step, note, length of the whole step (from "-" it creates a note), velocity.
- − / + choose one note of the step (top right: voice 2/4); then knob 2 moves that note, and knob 4 its velocity.
- OCT− + OCT+ empty the step. MENU + knob 1 jumps 16 steps, MENU + knob 2 an octave. MENU + OK + TYPE: length of the step's notes.
- With chord mode on, one key writes the whole chord.

**ARP/SEQ again**, the 32 sequences: *seq* (while playing it changes at the end of the turn), *next* (what follows: loop, or
another sequence), *steps* (8, 16, 32, 64, 128), *swing*.

## System and MIDI

MENU: tempo, volume, velocity, click / clock, midi out, tune, level / type dir.

- *clock* int or midi: with midi, NOVE follows an incoming MIDI clock, start and stop.
- *midi out* is the channel it sends on. It plays the notes of every incoming channel, with pitch bend and sustain pedal.
- *late* counts the audio blocks that came late: it should stay at 0. If it goes up, the word next to it says why.
- While NOVE plays, the computer doesn't see the unit's disk (it would interrupt the sound). It is back in Hako's menu.

# Build it

On Linux, with the compiler that `source/hako/toolchain/build-gcc-tic6x.sh` builds:

    cd source/hako
    make APP_BUILD=x work/apps/nove/APP.BIN
    python3 tools/bin/hako check work/apps/nove/app.out
    python3 tools/bin/hako pack --lz4 work/apps/nove/app.out NOVE.APP

`work/apps/nove/APP.BIN` is then identical to `web/NOVE.APP`, and the packed one to `web/NOVE.LZ4`. NOVE itself is in
`source/hako/examples/21-nove`.

Tests that need only gcc: `bash source/tests/run.sh sv16` (saving and loading), `nf 1 6000` (random playing),
`cal 0 x` (levels), `gal` (a picture of every engine, in `source/tests/out/n`).

# Credits

**NOVE is by rosen.** It stands on the work of:

- **ChalkWalk**: [Hako](https://hako.chalkwalkmusic.com), without which there would be no apps on the ELZ_1 (MIT)
- **Leo Kuroshita (@kurogedelic), Hügelton Instruments**: [Felucca](https://github.com/hugelton/Felucca), the platform
  the engines come from, and the Fukiai icons (GPL-3.0, MIT)
- the **[ChoralRoot FM-1](https://github.com/Quixotic7/ChoralRootFM1)** contributors (GPL-3.0)
- **Kerem Kilic, Ellic Studio**: [Melodee](https://github.com/keremimo/melodee), the fm6 and prophet engines (GPL-3.0)
- **Chris Johnson**: [Airwindows](https://github.com/airwindows/airwindows), the reverbs (MIT)
- **Google (MSFA)** and **Pascal Gauthier ([Dexed](https://github.com/asb2m10/dexed))**: the synthesis fm6 restates
- **The Inter Project Authors**: the typeface (OFL)

Details and licences: [CREDITS.md](CREDITS.md). NOVE is **GPL-3.0-only**: if you pass it on, changed or not, pass on its source too.
No warranty.

NOVE is unofficial: not made, approved or supported by Sonicware or by the authors above.

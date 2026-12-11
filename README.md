# Banco · S-3340 + P-8

*Two semi-modular synths in your browser, patchable with cables like on a real desk: a Crave-style synth and an Edge-style drum synth, with a Eurorack case, effects, mixer, MIDI and recording. Free, works offline.*

*English · [Italiano](README.it.md)*

> **Preview.** The Bench is in development: this version already includes both complete instruments (also in two copies), cables between them, the Eurorack case with the CLOCK, the mixer with sends and returns, the keyboard, scenes, undo/redo and nine effects (FILTER, DELAY, REVERB, OVERDRIVE, COMPRESSOR, EQ, CHORUS, FLANGER, PHASER), MIDI and recording.

**Banco** (Italian for *bench*, as in a workbench) is a virtual modular synth setup that runs in a web browser, with nothing to install. It is for people who own a Crave or an Edge and want to try patches before touching the real cables, for people deciding whether to buy one, and for anyone who wants to learn modular synthesis by doing: a built-in guide with **Try** buttons sets each example up on the bench.

The Bench puts the two simulators **S-3340** (layout inspired by the Behringer Crave) and **P-8** (layout inspired by the Behringer Edge) on the same table and plays them together, in time, with cables running from one instrument to the other as on a real desk. The panels are the same as in the standalone apps, with all their functions.

> Unofficial project with no connection to Behringer / Music Tribe. "Behringer", "Crave" and "Edge" are trademarks of their respective owners and are mentioned only to describe the instruments the layouts are inspired by. Graphics, code and sounds are original.

## What it includes

- **Complete S-3340 and P-8**: oscillators, filters, envelopes, sequencers, arpeggiator, Poly Chain, presets and patterns, as in the standalone apps.
- **Modules**: with **+ MODULE** you add an instrument (up to two copies of each, each with its own sounds and patterns) or a module for the case. Every module has in its header the ⠿ handle to move it, **?** for help and **×** to remove it (with confirmation; its cables are unplugged). Instruments can be collapsed with **▴** to a strip with all their jacks, still patchable.
- **Eurorack case (84 HP)**: small modules sit in a case, side by side, with the free space shown; reorder them by dragging ⠿.
- **CLOCK**: an 8 HP module with TEMPO and SWING that keeps the instruments in time without cables, and six patchable outputs (RUN, RESET, 1/4, 1/8, 1/16, 24 PPQN). It can be removed: the instruments then run on their internal tempo and sync only through cables.
- **Cables between instruments**: any output into any input, also from one instrument to the other. Audio passes too: for example the S-3340 oscillator can feed the P-8 EXT AUDIO. Cables are coloured by signal type: red-orange audio, teal CV, yellow gate/trigger, violet clock.
- **Effects in the case**: **FILTER** (12 dB multimode with LP, BP and HP outputs at once, resonance up to self-oscillation, 1 V/octave CV with ± CV AMT, DRIVE), **DELAY** (free from 10 ms to 2 s or in tempo with divisions 1/16 … 1/2, follows the CLOCK or a cable in CLOCK, FEEDBACK, TONE, MIX, MONO or PING-PONG, TIME CV) and **REVERB** (stereo, SIZE, DAMP, PRE-DELAY, MIX, FREEZE by button or gate). Patch them inline, for example instrument → FILTER → mixer, or on a send. When you add a DELAY or a REVERB the bench asks whether to connect it to send A or B: if you choose a send it places the three cables, sets MIX to 100 % and, if no channel was using it, raises that send to 30 % on the channels with an instrument. The number of copies is set by the free space in the case.
- **More effects**: **OVERDRIVE** (6 HP: DRIVE up to +40 dB with CV, SOFT or HARD clip, TONE, LEVEL), **COMPRESSOR** (stereo: THRESH, RATIO, ATTACK, RELEASE, MAKEUP, parallel MIX, GR meter, **SIDECHAIN** input for kick-driven pumping and GR OUT as CV), **EQ** (three bands ±15 dB, mid bell from 200 Hz to 8 kHz with FREQ CV at 1 V/octave), **CHORUS**, **FLANGER** (with positive or negative FEEDBACK and MANUAL CV) and **PHASER** (4 or 8 stages). All stereo except OVERDRIVE; an empty IN R takes IN L. The case is 84 HP: all nine effects together do not fit, so as in a real case you choose.
- **Side column** (collapse it with «Collapse ▸»; on narrow screens it opens as a drawer with «◂ PANEL»):
  - **Selected cable**: tap a cable in the middle to see where it goes, what signal it carries and what it does, with a button to unplug it.
  - **Quick connections**: ready-made recipes to connect with one tap (and unplug with another). Between instruments: the S-3340 plays the P-8, the P-8 envelope on the S-3340 filter, the S-3340 VCO into the P-8, the P-8 in eighths, the same melody on both instruments. With effects: reverb on send A, delay on send B, kick-driven pumping, filter following the keyboard. If a needed effect is missing, they add it to the case.
  - **Signal types**: the legend of the cable colours.
- **MIXER**: four channels with level, pan, two sends (SEND A and SEND B, post-level), mute (M) and solo (S); SEND A/B outputs and stereo RETURN A/B inputs (L and R, with a return level), and a master with limiter. Instruments arrive already connected to the first free channels; a cable in the input replaces them. M and S are also in each instrument's header.
- **KEYBOARD**: a module like the others, on screen and on the computer keys. It plays the instrument you choose and has **CV** (1 V/octave), **GATE** and **VEL** outputs to patch with cables. With 📌 it stays pinned at the top while you scroll; without it, it is a row you move wherever you like. If you remove it, the computer keys keep playing.

## Quick start

On first launch a short seven-step tour shows the areas of the bench (you can skip it). The **?** button in the bar opens the guide in chapters: each has a **Try** button that sets the example up on the bench, and ↶ takes you back.


1. Open the page and tap **⏻ AUDIO** (or anywhere on the bench): browsers enable audio only after a tap.
2. Press **▶ PLAY** in the top bar: S-3340 and P-8 start together, in time with the CLOCK.
3. Change the tempo with **TEMPO** (− / +, or drag the number up or down).
4. To connect a cable tap an **output** and then an **input**, also on another instrument, or drag from one jack to the other (the page scrolls by itself near the edges). Tapping a connected input unplugs the cable.

- While you choose an output, the inputs of the same signal type light up.
- **CABLES: Visible / Faded / Hidden** helps you reach the knobs under the cables; **UNPLUG ALL** removes every cable.
- To turn a knob, hold the button (or your finger) on it and drag up/down or left/right; let go to release it. On a computer: **Shift** for fine steps, the mouse wheel, double-click for the default value. Case and mixer knobs show their value next to them while you turn them; on touch, holding your finger still for half a second before moving makes the adjustment fine; after touching one, the computer's arrow keys adjust it.
- The meter next to UNPLUG ALL shows the output level; long messages scroll slowly so they can be read in full.

## Tempo and sync

Each instrument has a **CLOCK** choice in its header:

| Choice | Where it takes the tempo from |
|---|---|
| Bench | From the bench CLOCK, without cables: PLAY starts them together |
| Internal | From its own TEMPO knob (the only choice when there is no CLOCK) |

- **The cable wins by itself**: a cable in the instrument's clock input (TEMPO on the S-3340, ADV/CLK on the P-8) makes it follow that cable; unplugging it goes back to the previous choice. The header shows «cable · automatic».
- On the P-8 the panel **CLOCK** switch changes the same choice (MIDI = Bench, INT/EXT = Internal). On the S-3340, settings page 3, **CLOCK TYPE**, does it (1 or 4 = Internal, 5 = Bench).
- The P-8 **SCALE** knob divides the bench clock as on the Edge with MIDI clock; with a cable in ADV/CLK each pulse is one step, as on the real instrument.
- **Example**: S-3340 on Internal, ASSIGN output set to clock (settings, page 2, value 2), cable **ASSIGN → P-8 ADV/CLK**: the P-8 follows the S-3340 tempo and swing. Values 3 and 4 make it run at half or a quarter speed.
- PLAY and STOP in the bar drive all instruments. While the bench is running, each instrument's PLAY/STOP is independent: it stops at once and comes back in at the start of the next bar; while it waits, its PLAY blinks.

## Keyboard and computer keys

The keyboard sits at the top, under the bar, pinned with **📌**: tapping it makes the keyboard a bench row you move with ⠿, for example right above the instrument you play. **PLAYS** chooses the instrument (with two copies: #1 and #2), **All** or **Jacks only**: then the notes come out only from the CV, GATE and VEL jacks. Example: CV → OSC CV and GATE → ENV GATE of the S-3340, or CV → OSC1 CV and GATE → TRIGGER of the P-8 (0 V = middle C, C4; with several keys held the last one wins). Notes enter the panel as from its own keyboard, so step programming, recording and the arpeggiator work too. **▴** reduces it to a single row when you need space. **×** removes it (the computer keys keep playing the chosen instrument); add it back with + MODULE.

| Keys | Function |
|---|---|
| A W S E D F T G Y H U J K … | Notes |
| Z / X | Octave down / up (in the S-3340 settings: previous / next page) |
| Shift | S-3340 SHIFT, while held |
| Q | S-3340 HOLD/REST, while held |
| Shift or Q + A … K | S-3340 pads 1–8 (W E T Y U: the dark pads). Example: Shift + Q + K = SHIFT + HOLD/REST + pad 8, opens and closes the settings |
| Space | PLAY / STOP of the whole bench |

In the S-3340 settings and in pattern and bank selection, keys A … K press the pads even without Shift, as on the instrument. The **SETTINGS** button next to SAVE on the S-3340 panel enters and leaves them with one tap.

## Scenes, instrument states, undo

- **SCENES** (in the bar) opens two tabs.
  - **Whole bench**: saves a *scene*, a snapshot of the whole bench (modules and their order, cables, CLOCK, mixer, keyboard and the full state of each instrument: sound, 64 patterns, settings). Scenes have a name and can be recalled, overwritten, renamed, deleted, exported to a file and imported.
  - **Instruments**: saves the state of **one** instrument (choose what: sound, patterns, settings) and loads it on that one or on another copy of the same type. The **💾** button in each instrument's header opens this tab directly.
- Instrument files use the same format as *Export session* in the S-3340 and P-8 apps: a file exported from the standalone app imports on the bench instrument, and vice versa.
- **↶ ↷** (or Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z or Ctrl+Y) undo and redo the last 50 changes: panel knobs and switches, patterns, cables, modules, mixer, clock, recalled scenes and states. Notes and PLAY/STOP do not count as changes. The list starts over when the page is reloaded.
- Scenes and saved states stay in the browser; to be safe, or to move them to another computer, export them to a file.
- User presets (PRESET menu) stay separate for each copy, like two distinct instruments.

## MIDI

Press **MIDI** in the bar (Chrome or Edge; the button flashes when messages arrive).

- **Ports**: the input (one or all) and the output for clock.
- **Channels**: each instrument listens to its own channel. New copies take the first free channel by themselves (1, 2, 3…). You can also put the **bench keyboard** on a channel: it plays like the on-screen keys (CV/GATE/VEL outputs and the instruments chosen in PLAYS).
- **Clock**: the bench CLOCK can follow incoming MIDI clock (the tempo is measured, START and STOP come from the external sequencer) and can send clock, START and STOP to the output.
- **MIDI LEARN**: touch a knob on a panel, on the mixer, on an effect, on the CLOCK, or PLAY, then move a control on your controller. Each CC controls one thing only: if you map it again, it leaves the old one. **Remove mapping** frees the touched control, **Done** or Esc closes. CC labels appear on mapped controls while in LEARN.
- Channels and mappings are saved in scenes and follow undo/redo; with **Export…/Import…** you take them to another bench. Ports stay tied to the computer.
- Inside claude.ai the browser may block MIDI: use the offline version in Chrome or Edge.

## Recording

**● REC** starts and stops recording; **▾** opens the options.

- **32-bit float WAV** files: peaks above 0 dB are not clipped, you fix the level afterwards.
- On request, together with the output, the **4 mixer tracks** (one per channel, mono, after the fader and before pan and MASTER), sample-aligned: import them into your recording software one under the other. Silent tracks are not saved.
- On a computer (Chrome or Edge) you can choose a **folder**: with tracks, the files go into a subfolder named with date and time. Otherwise they go to Downloads.
- Inside claude.ai only the output is recorded, as WebM.

## Saving

The Bench remembers modules and their order, collapsed instruments, cables, tempo, swing, mixer, clock and keyboard choices by itself. Sounds, patterns and presets of the two panels are saved separately from those of the standalone apps: opening the Bench does not change the S-3340 and P-8 apps. Only the language (IT/EN) is shared.

## Using it on a computer, online and offline

- **On a computer, without installing anything**: open the `index.html` file with a double-click, preferably in Chrome or Edge. It also works without a connection. If another browser does not start the panels, use the online page.
- **As an installed app**: from the online page, iPhone/iPad (Safari) Share → **Add to Home Screen**; Android (Chrome) menu ⋮ → **Install app**; computer (Chrome or Edge) install icon in the address bar. After the first opening it also works offline; a new version is downloaded by itself the next time you open the app with a connection.

## Not yet in this preview

- A layout dedicated to iPad and phone: it works, but it is still the computer layout.

## Compatibility

- Audio: recent Chrome, Edge, Firefox, Safari (AudioWorklet, with automatic fallback if unavailable).
- A wide screen is recommended: the two complete panels are stacked and you scroll vertically.

## Related projects

The two instruments are also available as standalone apps, each in its own repository:

- **[S-3340](https://github.com/mrtuttle/S3340)**: semi-modular synth (Crave-style layout).
- **[P-8](https://github.com/mrtuttle/P8)**: semi-modular percussion synth (Edge-style layout).

Sounds and sessions exported from the standalone apps load into the Bench, and the other way round.

## Credits

Developed with the assistance of AI. Design choices, testing and final review by the author.

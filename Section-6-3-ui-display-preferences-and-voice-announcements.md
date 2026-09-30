# 6.3 UI: display preferences and voice announcements

![The UI tab: frame rate, scroll/spectrum speed, palette, spectrum background, and the Simple UI / Start in SWL mode switches](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-ui.jpg)

The **UI** tab holds display preferences, stored in `config.toml` under `[ui]`, and the
spoken announcements below them under `[speech]`:

- **SWL mode** — *Short Wave Listener* mode. Tick **hide all transmit controls** and
  every transmit control in the interface disappears — the PTT, **CALL CQ**, the
  TX level, **SEND**, **BEACON**, all of it (stored as `swl` under `[ui]`). What
  remains is a clean receive-only UI, which is what an operator with a listening
  dongle — an RTL-SDR, a SpyServer, a KiwiSDR — actually needs. The radio can
  still transmit if the hardware supports it; this only hides the buttons, so a
  ham who also listens leaves it off. It is the companion to the broadcast bands
  on the selector ([§2.4](Section-2-4-bands-and-modes#24-bands-and-modes)) for a licence-free station.
  It also swaps the strip's ham chips for the listener's — the **SPOTS** and
  **AWARDS** give way to **SCHEDULE** and **SWL LOG** — and **Start in SWL mode**
  below makes every session open this way, as `--swl` does for one run.
- **Simple UI** — tick **hide advanced chips** and the top strip drops the
  controls a CB operator or a short-wave listener never opens: the **☀ 3D** view,
  the **WIDE** strip, the **CTR** centre-lock, the **SKIM**mers, and the
  **AWARDS**, **SAT**, **ISM** and **MAIL** chips (stored as `simple_ui` under
  `[ui]`). What stays is what the hobby actually uses — tuning, mode, volume,
  squelch, bandwidth, the waterfall and its level slider, memories and scanning.
  Nothing is turned off, only hidden: clear the tick to bring the chips back.
  The radio keeps working exactly as before, so it is safe to leave on and
  switch off for a moment when you want the extras.
- **Start in SWL mode** — tick **start with SWL mode on** and every session
  comes up with SWL mode already on (stored as `start_swl` under `[ui]`). Off
  unless asked for; the **SWL mode** switch above still turns it off for a
  session, and the next start honours this setting again. `--swl` does the same
  for a single run without touching it.
- **SWL mode** — tick **hide all transmit controls** to turn the listener's
  screen on for the radio on screen *now*, without restarting. It is the same
  per-radio switch as Settings → Radio → Transmit controls (stored as
  `hide_tx` with the radio, not with the screen), so one listening radio can sit
  in this mode while a transceiver beside it keeps its transmitter. The box does
  not appear on a remote or browser client that has not received the radio's
  configuration yet.
- **Layout** — which control strip the window wears. **Auto** picks one from the
  window size and is what you want; **Desktop**, **Tablet**, **Small screen**
  and **Phone** force it, to see how the compact strips look without a phone to
  hand, or to keep the menus in a small desktop window rather than a strip
  wrapped over three rows. See [9.5](Section-9-5-phones-and-tablets#95-phones-and-tablets) for what each one
  shows.

  **Small screen** is Tablet with everything pulled in — the single-row strip
  and its compact readout, and the operating panels' buttons and row spacing
  tightened. It is for a screen like **1366×768**, which is wide enough for the
  roomy layout and short enough that a decode list and a waterfall are fighting
  over about six hundred points.
  **Auto** already tightens the panels on any window under about 820 points
  tall, so a small laptop gets most of this without being told; the setting is
  for the rest of it, and for anyone who wants the tighter panels in a window
  on a large screen.

  **Whatever the layout, no control is ever off the bottom of an operating
  panel.** The panel keeps a floor under its own height — taken from the
  waterfall above it, which is the thing that can shrink — sized to the rows
  that layout actually draws, so a touched layout's taller chips get the extra
  points they need. Where a panel still holds more than it can show at once
  (the WSPR beacon's controls, the SSTV compositor), it scrolls rather than
  running off the edge. The divider between the waterfall and the panel is
  draggable in every mode: put the pointer on the `— — —` handle between them
  and drag to give either one more of the window.
- **Theme** — the colour scheme for the whole UI: **Default** (the navy, cyan
  and hot pink every screenshot in this manual shows), **Light** (white panels
  and near-black text, for a bright shack or a screen read in daylight),
  **High contrast** (white on black, at the widest separation the screen can
  give), **Green phosphor** and **Amber phosphor** (monochrome CRT looks),
  **Teal / orange**, **Rainbow** (the accents spread across the spectrum), or
  one of ten schemes after the editor palettes of the same names: **Nord**,
  **Nord dark**, **Gruvbox**, **Everforest**, **Solarized dark**, **Dracula** and
  **Catppuccin mocha** on dark grounds, and **Solarized**, **Catppuccin latte**
  and **Modern minimalist** on bright ones. Where a palette's own accent would be
  too faint to read on its panel it is lightened (or, on a bright ground,
  darkened) just far enough to be, so a scheme can differ a shade from the
  editor theme it is named after. The meters, scopes and maps take their
  colours from the same scheme.
  Applied the moment it is picked, no restart. Every theme keeps transmit, SWR
  and error indications red on purpose — whether RF is leaving the antenna is
  never left to a shade of green. Content colours (the waterfall palette below,
  the band plan) are their own and do not change with the theme.

- **Button style** / **Window style** — the shape the buttons and the floating
  windows wear, chosen separately: **Angled** (the classic cut-corner look,
  with a lit chamfer bracket at each cut), **Rectangular**, **Rounded**,
  **Gradient** (a vertical shaded fill), **3D bevel** (a raised lit edge) or
  **Terminal** (drawn as if the screen were a character display — buttons read
  `[ LABEL ]` and invert when they are on, tick boxes read `[X]`, a slider is
  an `=====#=====` gauge, a dropdown ends in a `v`, tabs are folder edges made
  of `+`, `-` and `|` standing open at the bottom, a multi-line text box is
  framed the same way, and it is all set in the monospace face). Also applied immediately. The button style reaches past the
  buttons: text boxes, tick boxes, sliders and dropdowns all wear it too, with
  the controls you type into or drag along sunk into the panel and the ones
  you press standing proud of it — so Gradient and 3D bevel read as depth
  rather than as decoration. Picked as the **Window style**, Terminal frames
  every panel, window and popup the way a character display frames one: a `+`
  at each corner, a run of `-` along the top and bottom and a column of `|`
  down each side, laid on the edge itself.
- **Screen update rate** — the GUI/spectrum frame rate (5, 10, 15, 30, 60 or 90
  fps). Higher looks smoother and costs more CPU/GPU. The rates below 30 are
  there for machines that cannot keep up — a single-board computer, a big screen
  on modest graphics: the radio itself is unaffected (the engine still processes
  every sample and audio never stutters), you simply see fewer spectrum frames,
  and the waterfall repeats rows to keep its scroll speed.
- **Panadapter detail**, the spectrum's **reaction** and the waterfall's
  **scroll** speed are not here: they moved to the **SPEC** popup in the Display
  module, beside the picture they change — see
  [§2.8](Section-2-8-the-display-and-fft-controls#28-the-display-and-fft-controls).
- **Waterfall palette** — the waterfall colour scheme (see
  [2.8](Section-2-8-the-display-and-fft-controls#28-the-display-and-fft-controls) and the [appendix](Section-16-appendix#waterfall-colour-schemes)).
- **Tuning buttons** — the **−** / step / **+** row under the control strip on a
  phone or tablet ([9.5](Section-9-5-phones-and-tablets#95-phones-and-tablets)), with the step it is currently
  set to shown beside the box. Never drawn on a desktop.
- **Waterfall smoothing** — on by default. Every screen pixel is blended with
  the bins and rows around it, which is what makes a signal look continuous
  where the display is wider than the transform. Untick **Interpolate** for a
  rectangular waterfall — one block per bin, one per row — which is what reading
  a signal's *signature* off the picture needs: an interpolated signal cannot be
  told apart from a genuinely wider one, and the smoothing is why a waterfall
  can look lower-resolution than the transform behind it really is. A bigger FFT
  (the **VIEW** chip, [2.8](Section-2-8-the-display-and-fft-controls#28-the-display-and-fft-controls)) is the other half
  of that, and the two are worth setting together.
- **Spectrum background** — a vertical gradient behind the spectrum line, filled
  from the **top** colour down to the **bottom** colour (default dark red →
  black). Untick **Gradient** for a plain background.
- **Spot label colours** — the tint each spot source wears, everywhere it is
  drawn at once: the boxes along the bottom of the waterfall, the badges in the
  SPOTS list and the dots on the world map. Click a swatch to pick a colour;
  the source's name beside it is written in what you picked, so the row is its
  own preview, and **Reset** puts all six back to their defaults. The colours
  are this screen's preference, like the theme — a remote client picks its own,
  and the station is not touched.
- **Band plan colours** — the shade each class of allocation is painted in on
  the band-plan strip along the bottom of the waterfall: **Ham**, **CW**,
  **Digital**, **Voice**, **Beacon**, **Broadcast**, **AM / LW / MW** and
  **CB**. Same picker and same **Reset** as the spot colours above, and the same
  standing — the plan itself comes from the station's `bandplan.json`, but what
  colour a block is drawn in is whatever the operator looking at it can read.
  Bear in mind that the blocks are drawn semi-transparent over the waterfall, so
  a colour lands a good deal darker there than in the swatch: the stock burnt
  orange for broadcast reads as brown over a near-black band, which is what this
  setting exists to fix.
- **Skimmer font size** — how large the spot and decode boxes the skimmer paints
  on the waterfall are: **Small**, **Medium** or **Large**. Larger boxes are
  easier to read across the shack and cover more of the band while they sit
  there.
- **Waterfall / spectrum font size** — the labels painted onto the panadapter:
  the frequency scale, the band plan, the marker and measurement readouts.
- **Interface font size** — everything else: the menus, the dialogs, the
  floating windows, the radio tabs, the top bar and every button and readout on
  it. It is the whole interface's scale, not the text alone, so the padding
  around a label grows with it and nothing outgrows the box it sits in. Applied
  the moment it is picked, no restart. The two sizes above are *relative* to it,
  so a Large interface with a Small waterfall font still has larger frequency
  labels than a Medium one. Bear in mind that **Large** leaves the window fewer
  points to lay out in, so a small window may drop to the tablet control strip
  ([9.5](Section-9-5-phones-and-tablets#95-phones-and-tablets)) — force **Layout: Desktop** above if you would
  rather keep the full strip.
- **Cities on maps** — draw the world's cities on the flat maps: FT8/WSPR
  ([3.2](Section-3-2-ft8-ft4-and-ft2#32-ft8-ft4-and-ft2)), APRS, ADS-B and AIS. A dot per place, sized by
  population, with its name beside it where there is room.

  On by default, because on a map of the whole world the cities are most of what
  says *where* a dot is — a coastline alone leaves you counting inlets. They are
  also the busiest thing on that map, and the panel maps are small: an operator
  watching where their contacts are coming from is reading a handful of coloured
  dots against a field of grey ones with names attached. Turn this off and the
  land, the rivers, the borders and your stations stay; the cities and their
  names go. The 3D globe is unaffected — its cities are night-side lights rather
  than markers, and nothing there is written across a contact.

Under **3D view**:

- **Cloud rendering** — how the `CLOUDS` layer of the solar-system window
  ([7](Section-7-solar-system-3d-view#7-solar-system-3d-view)) draws the weather. **Layered** stacks
  slices through the troposphere and is the cheap option. **Volumetric** walks a
  ray through it instead, so the Sun casts the cloud tops onto the deck below and
  lightning glows out *through* the storm making it rather than only brightening
  its outside — at several times the cost per pixel. Both draw the same weather;
  this only chooses how much the GPU spends on the light in it.

#### Voice announcements

The last section of the UI tab reads the radio out loud, so it can be operated
without seeing it. Tick **Speak changes to the radio** to switch it on; it is
off until you ask for it.

The voice is a neural one that ships with sdroxide and runs on your own machine.
Nothing is sent anywhere, no speech service has to be installed, and it works
with no network at all.

- **Voice** — **Shipped voice**, or any other Piper voice you have dropped into
  `speech_voices/` in the config directory (an `.onnx` and its `.onnx.json`,
  side by side). Changing it restarts the voice, which takes a moment.
- **Speed** — 0.5× to 2×. The voice stretches or compresses its own phrasing
  rather than being played faster, so the pitch does not change. Past about 2×
  it stops getting shorter — that is a limit of the voice, not of the slider.
- **Volume** — independent of the AF gain.
- **Output** — which sound device announcements come out of. Because speech has
  its own output stream it can be a *different* device from the receiver:
  announcements in the room, the band in the headphones.
- **Detail** — **Terse** says only what changed; **Normal** adds the numbers
  that go with it; **Full** adds units, band segments, and the settings that
  normally stay quiet.
- **Duck receiver** — dip the receiver while an announcement plays, and by how
  much. This never reaches a recording, but anyone listening to your station
  remotely does hear the dip.
- **Test** speaks a sample line. Beside it is the voice that loaded, or why one
  did not.

**What to announce**, the collapsing section below, is a switch per category.
The defaults are what most operators want: frequency, mode and band, VFO and
split, AGC, the drive/tune/mic levels, transmit and receive, RIT and XIT,
memories and scanning, band-edge warnings, and the engine's own messages.
Filters, squelch and noise reduction are off, because they move constantly while
chasing a signal.

Some behaviour worth knowing, because it is deliberate:

- **The frequency waits for the dial to stop.** Scrolling says nothing until you
  let go, then reads the frequency once. Spin two kilohertz up and back and it
  stays quiet, because you settled where you already were.
- **One button press is one phrase.** A band change moves band, frequency and
  mode together and is read as "forty meters, seven point one zero zero, L S B",
  not as three separate announcements.
- **Leaving an amateur band warns once**, on the way out, and keying up outside
  one warns immediately rather than waiting for the dial to settle.
- **SWR is read out while TUNE is held** — every two seconds by default, with
  the best match reached announced when you let go. A match that goes above 3:1
  interrupts with a warning, and clears again below 2.5:1. On a rig with no SWR
  bridge you are told so once and then left in peace.
- **Speech stops while you transmit**, since it goes to your speakers and
  therefore into your microphone. High-SWR warnings still get through.
- **Decoded messages**: FT8 calls addressed to you, JS8 and FSQ messages
  addressed to you. Ordinary CQs are not read — a busy evening on twenty metres
  is a hundred a minute — but you can switch them on.
- **Reading CW and RTTY aloud** is off by default. A decoder produces text
  faster than speech reads it, so anything that falls too far behind the live
  audio is dropped rather than queued: you hear what is being sent now, not what
  was sent a minute ago. CW is only read while the decoder reports lock.

Callsigns are read in phonetics — "kilo one alpha bravo charlie" — because a
callsign is the one thing that must not be misheard. Frequencies are read the
way an operator reads a dial, digit by digit after the decimal point, and always
"zero", never "oh". Both can be changed under **How things are read**.

Keys for **Speak status**, **Repeat last announcement**, **Stop speaking** and
**Announcements on/off** are on the Controls tab
([6.4](Section-6-4-controls-keyboard-mouse-and-midi#64-controls-keyboard-mouse-and-midi)) under **Speech**. They have no
defaults; bind the ones you want.

sdroxide also exposes its whole window to the platform screen reader — NVDA on
Windows, Orca on Linux, VoiceOver on macOS — so the controls can be navigated
and read as well as heard.

#### Audible alerts

The **Alerts** tab is the other half of the same idea, aimed the other way: the
announcements read out what *changed*, the alerts ring when a *decode matters*.
They listen to the FT8, FT4, FT2 and JS8 decodes, and they ring whether or not
sdroxide's window is in front — reaching you while you are looking at something
else is what they are for. Tick **Sound an alarm when a decode matters** to switch
them on; they are off until you do, and they need your callsign
([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)) to know which calls are for
you.

- **Volume** — independent of the AF gain.
- **Output** — the sound device the alarm plays on. It has its own output stream,
  so it can be a different device from the receiver: the band in the
  headphones, the alarm in the room.
- **Test** plays the sound set for a station calling you. Beside it is the
  device in use, or why it could not be opened.

**What to sound** has a switch, a sound — **Ding**, **Two-tone**, **Triplet**,
**Warble** or **Digital**, all generated on the spot — and a reply for each of
five events:

| Event | On by default | Rings for |
| --- | --- | --- |
| **A station is calling me** | yes | A decode addressed to your callsign, including a Fox's RR73 to you in Hound mode |
| **A CQ I could answer** | no | A plain CQ, an activity CQ (`CQ POTA`, `CQ TEST` …), `CQ DX` from another entity, or a CQ aimed at your continent or your country — the same test the decode list uses. Off because a busy band is a hundred of these a minute |
| **New DXCC entity** | yes | A station from an entity your logbook has never had, on any band |
| **New entity on this band** | yes | An entity in the log, but not from this band |
| **New grid square** | yes | A grid square the log has never had |

A decode that is several of these at once rings for the first in that list, in
the order calling you, new entity, new on the band, new grid, CQ. One batch of
decodes rings **once**, for the most important match in it wherever it sits in
the list — a slot full of new stations says no more as sixteen alarms than as
one. After it rings, that station stays quiet for that event for a while — a
minute for a call, 45 seconds for a CQ, two minutes for a grid and five for an
entity — so a new entity calling CQ all evening does not ring all evening.

**Tone, voice or both.** Each event's reply is **Tone** (the alarm sound above,
and the default), **Voice**, or **Tone + voice**. **Voice** reads the alert
through the spoken-announcement voice (Settings → UI → Voice announcements) —
"Juliett Alfa One, calling you", "Juliett Alfa One, new DXCC, Japan",
"Juliett Alfa One, new one on 20 metres", "Juliett Alfa One, new grid". The
callsign leads every phrase, so the one thing you act on is never the part that
is clipped, and the spoken alert fires from the alarm path, so it too is heard
whether or not sdroxide's window is in front. With the voice switched off a
**Voice** reply is silent — there is no tone to fall back on — so pick **Tone +
voice** if you would rather hear something either way; the sound is greyed on a
voice-only row because it is not used. A phrase is not spoken while you
transmit, because it would go out through the microphone. And so you are
choosing on more than a label: any event that speaks also shows the words it
will say beneath it, and its **SAY** button reads them out through the
announcement voice — so you can hear what you are switching on without waiting
for the band to produce one. The button is greyed until the reply speaks *and*
the voice is on, and it then says which of the two is missing.

The settings are stored in `config.toml` under `[alerts]` and belong to the
screen in front of you, like the announcements. On a station with several radios
there is one alarm for all of them: every radio tab shares the same settings and
the same output. A browser client keeps the settings but has no sound for them
yet.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

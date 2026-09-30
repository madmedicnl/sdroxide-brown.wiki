# 2.8 The display and FFT controls

**Display module:**

- **☀ 3D** — open the [solar system 3D view](Section-7-solar-system-3d-view#7-solar-system-3d-view): a second
  window in the native app, a second browser tab in the web client.
- **SPEC** — opens the **panadapter popup**, which holds everything the
  panadapter is drawn by, in two boxes: one for the **spectrum** line across
  the top, one for the **waterfall** under it. The button is lit while both
  layers are shown.

  In the **Spectrum** box:

  - **SHOW SPECTRUM** — draw the spectrum line, or leave the height to the
    waterfall.
  - **PEAK HOLD** — trace the highest level each column has reached over the
    live line, decaying back down.
  - **3D** — draw the spectrum as a receding surface instead of a flat line,
    with the newest spectrum across the front. See
    [The 3D spectrum](Section-2-8-the-display-and-fft-controls#the-3d-spectrum) below.
  - **surface** — how that surface is drawn: **LINES** or **SOLID**. Greyed
    until 3D is switched on.
  - **flow** — how fast it flows away from you, and so how much time the
    surface holds. Greyed until 3D is switched on.
  - **reaction** — how quickly the line follows the band: **Slow**, **Medium**
    or **Fast**. Slower averages more frames into each other, which steadies
    the line and holds a weak carrier still long enough to read. The waterfall
    is not touched by it — those rows get every frame either way. It steadies
    the 3D surface by the same amount, which is built from the same numbers.
  - **detail** — how many columns the panadapter *and its waterfall* are drawn
    with; the width in force is named beside the button. See
    [Panadapter detail](Section-2-8-the-display-and-fft-controls#panadapter-detail) below.

  In the **Waterfall** box:

  - **SHOW WATERFALL** — draw the scrolling waterfall, or leave the height to
    the spectrum line.
  - **scroll** — how fast it scrolls. See
    [Waterfall scroll speed](Section-2-8-the-display-and-fft-controls#waterfall-scroll-speed) below.
  - **DECODE LABELS** — mark every decoded station on the waterfall with its
    callsign, at the frequency it was heard on, in FT8, FT4 and the other
    slotted modes. On by default. A good opening puts thirty boxes across the
    span twice a minute, over the very traces you are reading; switching them
    off leaves the waterfall as the band alone, and the decode list beside it
    still has every callsign. The CW skimmer's own boxes are separate — they
    are switched under **SKIM**.

  The two SHOW switches are independent, so all four displays are available —
  spectrum only, waterfall only, both, or neither.

  - With one of them off the other takes the full height, with the frequency
    scale still along its edge; dragging that scale brings the hidden layer
    back at the split you drag to. Skimmer and spot boxes move onto the
    spectrum while the waterfall is off.
  - With **both** off there is no panadapter at all. In a mode with an
    operating panel under it — the digital modes, and CW — the panel takes the
    whole height; in the other modes the area is simply left empty. The SPEC
    button is the way back.

  Detail and the two speeds are this screen's own preference rather than the
  radio's: a remote client picks its own, and neither the station nor another
  client is touched. They are remembered between sessions.

  ![The SPEC popup](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/spec-popup.png)
- **WIDE** — show or hide the **full-band strip**: a shallow second waterfall
  above the panadapter covering everything the receiver can see at once, with a
  blue outline around the slice the panadapter is receiving and an amber line on
  the tuned frequency. A scale along its top labels round frequencies across the
  band and both of its **limits** — the lowest and highest frequency the strip
  covers, named in MHz at the two ends, so it is always clear what the strip is
  showing. Click anywhere on it to tune there. Hovering it shows a
  crosshair and the frequency under the cursor, and **shift+drag** measures a
  span across it, both exactly as on the main waterfall. The button appears
  only on receivers that produce a full-band view — a direct-sampling front end
  such as the RX-888, a KiwiSDR, a SpyServer; on an RTL-SDR, HPSDR or TCI radio
  the panadapter span is all the hardware delivers — and the setting is
  remembered between sessions.

  On such a receiver the **main panadapter can be zoomed out into the strip's
  window too**, past the I/Q the front end is streaming: keep zooming and it
  goes on widening until it covers everything the strip does, drawing those
  spans from the same full-band bins. That matters most where the I/Q is a
  narrow window onto a wide band — a KiwiSDR sends about 12 kHz of I/Q and a
  picture of the whole 0–30 MHz, and without this the panadapter could only ever
  show the 12 kHz. The picture coarsens at the moment it crosses over, because
  the full-band bins are all there is out there; zoom back in and the I/Q's own
  resolution returns. A window too narrow for those bins to resolve is never
  drawn from them — a KiwiSDR's are 29 kHz apiece, and a few kilohertz pooled
  out of one of them would be a flat line — so the I/Q keeps the picture
  wherever it has anything to say.

  Zooming back in **somewhere else** brings the receiver with you. On these
  front ends the panadapter is the receiver — there is no looking without
  listening — so a zoom onto a signal you spotted while zoomed out is read as a
  request to hear it, exactly as clicking the strip would be. Without that the
  panadapter would go on drawing from the coarse full-band bins however far in
  you zoomed, because out there those really are the only bins covering what you
  are looking at. Panning about while still zoomed out never retunes anything.
  The strip is not shown in the digital modes, whose layout gives the height to
  the operating panel instead.
- **FIT** — keep the waterfall floor and ceiling set for the best contrast.
  Lit, the levels are refitted by themselves: when you change band, once a pan
  or zoom has settled, and whenever what the band is doing has drifted far
  enough that the waterfall has gone flat or blown out. An automatic refit is
  eased in over about five seconds, aimed at a rolling average of the levels, so
  a station coming up for a moment doesn't move the contrast — and no more than
  one refit is started every five seconds. Switching FIT **on** fits at once,
  which is also how to ask for a one-off fit: click it off and on again.
  Switching it off leaves the levels wherever you set them (the floor and
  ceiling in the VIEW popup are yours to keep only while FIT is off, and so is
  the level slider beside the waterfall — see
  [Waterfall level](Section-2-8-the-display-and-fft-controls#waterfall-level)).
- **CTR** — keep the tuned frequency in the **middle** of the panadapter. Lit,
  the window slides under the dial every time you tune **and every time you
  zoom**, so the marker stays put and the band scrolls past it. It is **off**
  for a new station, and a radio keeps whichever way you leave it. With it off
  the window holds still and the marker travels across it until the dial leaves
  the span, at which point the picture jumps a whole window at once.

  Zoomed in this costs nothing: the window is a viewport onto a wider captured
  span, and the receiver is never disturbed. Zoomed all the way out there is
  nowhere left to slide, so the receiver's own centre follows the dial instead —
  the same thing a drag that reaches the edge of the picture already does. A
  radio whose centre *is* its dial (a transceiver on a sound card, an Icom
  sending its 12 kHz I.F.) is centred to begin with and has nothing to do.

  Switching CTR **on** centres at once, which is also how to ask for a one-off
  "put me back in the middle": click it on, and off again if you would rather
  pan and zoom where you like. A **pan** is still left where you put it — only
  tuning and zooming bring the marker home.
- **SKIM** — opens the skimmer popup (per-skimmer on/off and squelch); lit while
  any skimmer runs. See [Skimmers](Section-4-skimmers#4-skimmers).
- **SCAN** — opens the scanner window; lit while a scan is running, green while
  it has stopped on a signal. See [Scanning](Section-2-13-scanning#213-scanning).

**VIEW module:**

- **floor** / **ceil** — the waterfall's dB range, one slider each. Bring the
  floor up until the noise just darkens and the ceiling down until the strongest
  signal you care about reaches full colour; **FIT** above does both at once
  from what is on screen, which is the quicker answer when a band change has
  moved the whole picture. The same two numbers are on the
  [level slider](Section-2-8-the-display-and-fft-controls#waterfall-level) beside the waterfall, for a quick drag
  without opening this popup.
- **FLIP** — scroll the waterfall upwards, newest row at the bottom, instead of
  the default top-to-bottom. The **V** key does the same.
- **FFT** size — `2048`, `4096`, `8192`, `16384`, `32768`, `65536` or `131072`.
  This is the FFT over the *whole* of what the radio streams, and the panadapter
  grows it with the zoom until it runs out.

  A word on what the larger sizes buy. The transform is pooled down to the
  panadapter's own columns — 2048 of them by default, more on a screen that can
  show more ([Panadapter detail](Section-2-8-the-display-and-fft-controls#panadapter-detail), on the SPEC popup) — so up to that
  width a bigger FFT is more columns, and past it, it is *sharper* ones: each
  column becomes the strongest of more bins, so a weak carrier stands further
  out of the noise instead of being averaged into it. That is why the largest
  sizes are worth having on a wide front end and do nothing at all on a narrow
  one, where the size is capped by the rate regardless (a transform may not
  cover more than a tenth of a second of signal, which on an Icom's 24 kHz I.F.
  is 2048 whatever is lit). Past that, zooming in gets a window of its own:
  the visible span is mixed down and decimated to its own width before it is
  analysed, so the detail you see follows the window you are looking at rather
  than how wide the front end happens to be. It matters most on a receiver that
  streams a lot — an RX-888 asked for 8.1 MHz has 247 Hz to a bin even at
  `32768`, which used to draw a 60 kHz window out of 240 numbers and step
  visibly. Nothing to switch on, and nothing is given up: the rest of the band
  is still there when you zoom back out.

  Two side effects worth knowing. Narrower bins hold less noise, so the noise
  floor drops as you zoom in — FIT keeps up with it, and with FIT off you may
  want to re-set the floor. And a fine window takes longer to fill (resolving a
  hertz needs a second of signal, on any receiver ever built), so a very deep
  zoom scrolls more slowly than a wide one.

  That second one used to be paid twice over. Asking for a finer picture also
  asked for a *longer* one, because the transform that drew a point under every
  column had to cover however many seconds of band that resolution needed — and
  on the narrow windows the digital modes are watched in, that was several. Each
  row of the waterfall was an average of the last few seconds, so an FT8
  transmission drew as one unbroken bar with no beginning and no end, and
  turning the FFT size up made it worse. The two are separate now: how much
  signal a transform looks at is chosen from the window on screen — about a
  third of a second on the FT8 sub-band, which is what WSJT-X's own waterfall
  uses — and the size you pick decides how many points that answer is drawn on.
  A deep zoom still gets every bit of the resolution it asks for; what it no
  longer gets is the smear that came with it.
- **FLIP** — scroll the waterfall *upwards* (keyboard shortcut **V**). The
  newest line is drawn at the bottom and history flows up off the top, the way
  several other SDR programs draw it. The minute gridlines, the skimmer / FT8
  boxes, the cluster-spot boxes and the band-plan strip all follow the flip, so
  the fresh decodes stay next to the fresh signals and nothing covers the newest
  lines. The setting is remembered between sessions.

The **waterfall colour scheme** and the **spectrum background gradient** are set
on the **UI** tab of the Settings window (see
[§6.3](Section-6-3-ui-display-preferences-and-voice-announcements#63-ui-display-preferences-and-voice-announcements)). The colour scheme is one of
`Classic`, `Viridis`, `Gray`, `Icom`, `Neon`, `Synthwave`, `Matrix`, `Tron`,
`Amber`, or `Rainbow`;
the gradient fills the spectrum area from a top colour down to a bottom colour
(default dark red → black) and can be turned off. The same tab also themes the
UI itself — colour theme, button shape and window shape — independently of the
waterfall's palette; the screenshots in this manual show the **Default** theme.

The **frequency-scale strip** between the spectrum line and the waterfall is
both a divider and an axis, and a drag on it picks one the moment it has a
direction: **up and down** resizes the split between the two layers, **sideways**
slides the band along under the picture. The sideways drag moves the *window*
and never the dial — it is how to look somewhere else without leaving the
frequency you are listening to — and once the view is the whole span it takes
the receiver's own centre with it, so it keeps going rather than stopping at the
edge. Either layer can also be hidden altogether from the **SPEC** popup in the
Display module.

The scale carries a labelled frequency every hundred points or so with
unlabelled ticks between them, so a wide panadapter gets more markers to read
against than a narrow one rather than the same handful stretched across it.

![Waterfall colour schemes](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/05-colormaps.png)

#### Waterfall level

A thin vertical slider sits on the right edge of the panadapter, beside the
waterfall: the SDR-style level control, without opening a popup.

- **Drag** it, or **scroll** over it, and the floor and ceiling move together —
  the picture brightens or darkens and the contrast is left alone.
- **Shift-drag** or **shift-scroll** moves the two ends apart or together,
  which sets the contrast.
- Moving it turns **FIT** off: a hand on the level is a manual override, and an
  automatic fit would otherwise walk it back. Click **FIT** to hand it back.
- Hover it to read the floor and ceiling in dB.

It writes the same `db_floor` and `db_ceil` as the VIEW popup's sliders and the
keyboard bindings, so all of them agree. On a window too small to spare the
column — a phone, or a very narrow pane — it is not shown, and the popup
sliders are still there.

#### Panadapter detail

How many columns the panadapter and its waterfall are drawn with, on the
**detail** row of the SPEC popup. **AUTO** is the default and is what nearly
everyone should leave it on: it reads this machine's graphics — the largest
texture it will hold, whether it is drawing on a real GPU or in software, which
renderer is in use, whether the radio is across a network — together with how
wide the panadapter actually is *in pixels*, and picks the most the machine can
carry. The number it settled on is shown beside the buttons.

The steps are **2048**, **4096** and **8192** columns. 2048 is what every
sdroxide before this one drew, and about what a 1080p panadapter can show; 4096
is one column per pixel of a 4K panel, which is the point of the setting; 8192
is two per pixel, which keeps a carrier sharp while the view is panned off the
pixel grid. A step this machine cannot hold is shown greyed, with the reason on
hover — a Raspberry Pi, an older graphics chip, a browser without WebGPU and a
machine drawing without a GPU at all are all held to 2048, because a wider
waterfall there costs the frame rate and buys a picture the renderer cannot draw
anyway.

AUTO stops at 4096 even on a very large screen; 8192 is there to be chosen.
AUTO also stays at 2048 when the radio is on the other end of a network,
because every column is a byte in every frame — 4096 columns at 60 fps is
about a quarter of a megabyte a second — and there is no way to measure the
link from this end. On a LAN, set it by hand.

Detail costs memory on the graphics card: 8 MB per radio tab at 2048, 16 at
4096, 32 at 8192. Changing it restarts the waterfall's history from black,
once.

#### The 3D spectrum

The **3D** button in the SPEC popup swaps the flat spectrum line for a receding
surface: the newest spectrum lies across the front at full width, and the ones
before it flow away from you, narrowing towards a vanishing point. The last few
seconds of the band are on screen at once as a landscape — how many is the
**flow** row below — so a carrier that comes and goes reads as a ridge with a
length to it rather than as a line that twitches, and a signal a couple of dB
out of the noise is a bump you can follow backwards in time. The waterfall says the same thing in colour;
this says it in shape.

![The 3D spectrum: the solid surface above, the line rendering below](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/spectrum-3d.png)

The **surface** row picks between the two renderings:

- **SOLID** fills the surface and colours it by the same palette the waterfall
  uses, so the level is in the colour as well as in the height and the two
  halves of the panadapter agree about what a strong signal looks like. Change
  the palette in Settings › Display.
- **LINES** draws one trace per remembered spectrum in the flat line's own
  colour: the shape without the levels. It strokes a line over the same surface
  SOLID fills, so a column costs it more — and because both renderings are held
  to the same drawing budget, it is given fewer of them. That makes it the
  coarser of the two across the band, and the cheaper of the two to draw.

The **flow** row sets how fast the surface travels: **Slow** (6 rows a second),
**Medium** (12), **Fast** (24) or **Faster** (48). The surface is a fixed 48
rows deep, so this is also how much band it holds — eight seconds at Slow, one
at Faster — and the two ends of the row are two different instruments. Slow is
a memory: a signal that came up once in the last few seconds is still on screen
to be looked at. Faster is a motion display: the surface moves visibly, which is
what makes a fade or a keying pattern something you watch rather than something
you infer. The rate is in rows a *second* and not rows a frame, so the picture
is the same on a browser client at 30 fps as on a desktop at 60; past the frame
rate the extra rows are copies, which is why the buttons stop where they do. The
waterfall keeps its own **scroll** rate, and neither touches the other.

Both hide what is behind them, which is what makes the picture read as depth: a
strong signal in front stands over the band it is covering, and a flat stretch
in front lets the rows behind it show over the top. The dB scale down the left
edge belongs to the front row — the newest spectrum — and so does everything
else drawn *on* the spectrum: the passband wash, the filter edge grips and the
tuning lines are kept to the front of the surface rather than cut through rows
the filter was never set on. The flat grid and the **PEAK HOLD** trace both
describe a single line and are not drawn at all while the surface is; the
surface brings its own floor and its own amplitude axis instead.


This is drawn on the client — the browser client has it too, on the same buttons
— and it is off by default. It is not free, and it is the one display here that
can double the client's own processor load: measured against the flat line on
the same band, at 60 frames a second and a 1696-point-wide panadapter, 35% of a
core for the flat line, 70% for the solid surface and 52% for the line one.
Nothing reaches the radio, though — no extra work is asked of the engine, and
nothing more goes over the link to a remote station, so a client that is
struggling cannot slow the station down.

#### Waterfall scroll speed

How fast the waterfall scrolls, in lines a second, on the **scroll** row of the
SPEC popup: **Slow** (5), **Medium** (28), **Fast** (56), **Faster** (112) or
**Fastest** (224). Faster trades screen time for vertical resolution, which is
what you want when a CW or FT8 trace is smearing into the line above it; Slow
keeps several minutes of band on screen at once.

The two fastest settings are past the rate any screen redraws at, and that is
deliberate: the radio clocks the waterfall's lines itself rather than one per
redraw, so 224 a second is 224 *different* lines rather than 56 of them drawn
four times. Each line is also the **strongest** thing its slice of time
contained rather than a snapshot at the end of it, so a CW dot or the edge of
a burst that is shorter than the gap between two lines still gets drawn
instead of falling between them.

What limits it is the receiver, not the screen. A line can never show more
than one transform of the FFT, and a front end produces `sample rate ÷ half
the FFT size` of those a second — an RX-888 at 8 MHz through a 32768-point
window makes about 500, so it can feed any of these settings, while a 24 kHz
I.F. through the same window makes under one and repeats lines at every
setting. Two costs worth knowing: the waterfall keeps a fixed number of
lines, so history shortens as the rate rises (73 seconds at Medium, 9 at
Fastest), and to a *remote* client every line is a byte per column on the
link.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

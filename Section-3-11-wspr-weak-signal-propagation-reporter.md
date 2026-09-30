# 3.11 WSPR (Weak Signal Propagation Reporter)

Choose **WSPR** from the DIGITAL row. This is the one mode here that is not
trying to make a contact. A WSPR transmission is 110.6 seconds of four-tone FSK
six hertz wide, carrying a callsign, a four-character grid and a power level and
nothing else, sent in a two-minute slot. It decodes about ten decibels below
FT8 — well under the noise — and what comes out of it is a measurement of a
path, not a message anybody sent you.

Selecting the mode puts the dial on the band's WSPR frequency (14.095 600 MHz on
20 m, and so on — [3.1](Section-3-1-general-considerations#31-general-considerations)); every transmission in the
world sits in the 200 Hz window 1400–1600 Hz above it.
The receiver's passband is narrowed to that window on purpose: with signals this
weak, letting the QRSS beacons just below it work the AGC would cost you
decodes.

The panel has three panes. On a wide screen the receptions run full height down
the left and the **map** takes the top right, with the beacon's status under it;
narrower, the tab row picks one.

#### Receiving

The **SPOTS** pane lists receptions, newest first:

| Column | What it is |
| --- | --- |
| `←` / `→` | `←` a beacon this station decoded; `→` a station that decoded *this* one |
| Callsign, grid | The far end of the path |
| km | Great-circle distance from your locator |
| dB | Signal-to-noise in a 2500 Hz bandwidth, as WSPR reports it |
| power | What the beacon declared it was radiating |

The report colours are WSPR's own scale, not FT8's: green above −10 dB, cyan to
−20, yellow to −26, and pink below that — because −25 dB here is a perfectly
good path rather than a marginal one.

The list holds five thousand receptions — a night of a busy band, which is the
span this mode is usually left running over — and the count beside the heading
is what it is holding.

A slot takes seconds of work to decode, so the status pane says **decoding…**
rather than leaving you to wonder whether the band is shut. The **slot bar**
below the status header shows where in the two-minute cycle the beacon is, with
the time left beside it: dim cyan listening, yellow decoding, pink on the air —
where the mark shows where the 110.6-second burst stops. Every slotted mode has
this bar; only WSPR's turn is long enough to want a countdown with it.

#### The map, and the propagation heat on it

The **MAP** pane shows every station heard, fading over ten minutes — a WSPR
beacon is heard every few minutes at best, so the FT8 map's two-minute fade
would leave this one blank almost always.

Each dot wears the colour of the band it was heard on, in the same palette the
propagation heat uses for `ALL BANDS`, with a key under the map naming them.
This is the one mode whose map routinely mixes bands: a beacon that hops puts
40 m, 20 m and 10 m stations on one picture, and one colour for all of them
cannot say which path opened. The key appears only when there is more than one
band up.

Above the map is the **PROP** button. It shades the map by where signals are
actually getting through; pressing it reveals the rest of the controls —
`ALL BANDS` or `ONE BAND`, which band, and the absolute path count the brightest
cell stands for. [§7.8](Section-7-8-the-propagation-heat-map#78-the-propagation-heat-map) explains what the
shading means. The same picture, with more control over it, is on the 3D globe.

Beside PROP is **HEARD ME**, which rings every station that reported *hearing
this station* on the current band, from PSK Reporter, at the reporter's own
grid. It is the inverse of the coloured PSK spots: those are stations this radio
is hearing, while these heard us. The query behind it is refetched **hourly**
and covers the last hour, so it needs the PSK feed switched on under
**Settings → Spots** and a callsign set on the General tab; the chip only
decides whether the rings are drawn. Hover a ring for the reporter's callsign,
frequency, mode and the SNR they gave. Deliberately its own control rather than
another spot colour: a dot at the *receiver* is a marker at the wrong end of a
report, so these never appear in the SPOTS list or on the panadapter.

Beside it is **NIGHT**, which shades the night side of the map and the twilight
either side of it — the grey line, the terminator where the low bands go long and
the high bands close. The shading is drawn over the propagation heat when PROP
is on, so a band that is dead because the Sun is down reads that way, and under
the coastlines so the geography stays legible. Like PROP it is off by default: it
is scenery rather than something to leave switched on over a decode list, and it
is drawn whether or not PROP is. The Sun's position is the same one the band
conditions are read from, so the shade and the "day"/"night" a verdict calls a
band cannot disagree.

**NIGHT is on every flat map**, and the one switch turns it on for all of them:
the operating panel's FT8/FT4/FT2, WSPR and JS8 maps, and the ADS-B, AIS, APRS
and HFDL maps — the last four carry their own **NIGHT** chip above the chart.
Where a map has no chip row of its own (the four decoder maps), the chip sits
just above it. Switching it on anywhere lights the same terminator everywhere.

Drag the strip under the map to resize it against the status pane.

#### Transmitting

Off until you ask for it: selecting a mode is not consent to put a carrier on
the air.

Everything is in the `STATUS` pane; WSPR has no separate setup dialog.

- **TRANSMIT** is the switch and the setting at once: `OFF` is receive-only, and
  `10% / 20% / 33% / 50%` is the fraction of two-minute slots this station
  beacons in. **20%** is the convention — enough to be heard, sparse enough that
  a hundred beacons can share two hundred hertz. The slots are drawn from your
  callsign, so two stations running sdroxide do not pick the same ones.
- **POWER** is what you actually radiate, in watts. Only the nineteen levels
  WSPR's fifty-bit message can name are offered — 1 mW through 1 kW in 1-2-5
  steps — because the figure goes out on the air and everyone who hears you
  judges the path by it. An optimistic number here makes *their* measurements
  wrong as well as yours.
- **ROAM** picks a different offset inside the 200 Hz window for every
  transmission. On by default: two hundred hertz shared by everyone only works
  if nobody parks in the middle of it.

Your **callsign and grid come from the General tab of Settings** — the same
identity the rest of the program reports under. The panel says which it is
transmitting as, and says so in yellow if either is still blank.

WSPR's message carries a plain callsign and a **4-character** locator and has
room for nothing else. A longer locator is simply shortened — `JN47cb` goes out
as `JN47`, which is what the extra precision means anyway — and the panel shows
which form it is transmitting as. A **compound callsign** (`PJ4/K1ABC`) genuinely
cannot be sent: it needs a message layout this station cannot encode, and the
panel says so rather than transmitting something that is not you. Receiving is
unaffected either way — all three message types decode.

One receive limitation worth knowing: a **Type-3** message spends its callsign
field on a 15-bit hash so it can carry a six-character grid instead of four.
That hash is not invertible, and sdroxide cannot currently compute it either, so
such a station is listed as `<#0a3f7>` rather than by name. Its **grid arrives
in the clear**, so the path is real, the map places it and the propagation heat
map counts it — only the name is missing. Those spots are deliberately *not*
uploaded to WSPRnet: posting a placeholder would put a station that does not
exist into a database everybody reads.

#### Band hopping

**BAND HOP** moves the dial from band to band between slots, so one receiver
samples the whole spectrum instead of one slice of it. A row of band buttons
appears under it when it is on, for choosing which bands the cycle visits.
Turning the VFO yourself pauses it and says so —
a beacon and its operator fighting over the dial is the one thing this must not
do — and applying the setup again resumes it. It never moves under a
transmission, and a band the radio cannot reach is skipped silently.

#### WSPRnet

- **UPLOAD** sends what you decode to <https://wsprnet.org>. On by default: it
  puts nothing on the air, and reporting what you hear is what makes a WSPR
  receiver part of the network rather than a private curiosity. A slot that
  decoded nothing is reported too, which is how the network tells a shut band
  from a receiver that was switched off.
- **WHO HEARD ME** polls wsprnet.org for reports of your own callsign. WSPR has
  no acknowledgement of any kind, so this is the only way a beacon learns
  anything about its own reach. Those reports appear in the list with a `→` and
  place the *reporter* on the map — the far end of the path, which is the end
  worth drawing.

Both are on the **Spots** tab of the Settings dialog as well as the panel, and
both use the callsign and grid from the General tab.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

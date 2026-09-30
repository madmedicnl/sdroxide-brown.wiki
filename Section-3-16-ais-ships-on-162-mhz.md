# 3.16 AIS (ships on 162 MHz)

Choose **AIS** from the end of the **DIGITAL** row. The Automatic Identification
System is what every ship of any size transmits about itself — its identity,
position, course, speed, name, dimensions, draught and where it is going — on
two 25 kHz channels either side of 162.000 MHz. The panel is a vessel list on
the left and a marine chart on the right.

**Receive only, and it will stay that way.** AIS is a safety-of-life service.
Putting false vessel traffic on it is not something an amateur licence covers,
so there is no transmit half of this panel and no callsign to set.

**The frequency is chosen for you.** Selecting the mode tunes to 162.000 MHz —
*between* the two channels, because nothing transmits there and a zero-IF
receiver's DC spike therefore lands on neither of them. The decoder places its
own 150 kHz window from there and listens to both channels at once. The
**162.000** button in the panel header puts the dial back if you wander off.

#### What you need

**An antenna for marine VHF, outdoors and with a view of the water.** This
matters more than anything else on this page. AIS is line-of-sight: a ship's
Class A transmitter is 12.5 watts at deck height, so from a window you might
reach fifteen kilometres and from a mast on a hill sixty. A quarter wave at
162 MHz is 46 cm. An indoor wire will hear the FM broadcast band perfectly well
and nothing at all up here — the two facts are not related, and the first is not
evidence for the second.

Turn any input attenuation **off**, and be careful with gain for the same reason
the VDL2 page gives: the FM broadcast band below is enormous by comparison, and
a tuner wound up to its limit is overloaded by it rather than made more
sensitive.

**A stream of at least about 100 kHz at 162 MHz.**

| Stream | What happens |
| --- | --- |
| below 48 kHz | Refused. There is not room for one channel. |
| 48 – 100 kHz | Runs on whichever channel the window is over, and says which one it is missing. |
| 100 kHz and up | Both channels. |

Almost any receiver clears the last row. What matters far more is the aerial.

**And the front end's own filters.** An SDRplay RSP1's **DAB notch**, meant for
Band III, reaches down far enough to take the AIS band with it: a receiver that
looks deaf at 162 MHz can simply be filtered, with nothing on screen to say so.
Turn the DAB notch off before blaming the aerial (issue #408).

**Both channels, or half the shipping.** A vessel alternates between AIS 1 and
AIS 2 slot by slot, so a receiver reaching only one hears every ship at half its
reporting rate. That does not look like half a signal — it looks like vessels
that jump — which is why the two chips in the panel header, **AIS A** and
**AIS B**, are lit only when a demodulator is actually running on each, and why
the header says so out loud when one is out of reach.

#### The vessel list

One row per MMSI — the nine-digit identity every AIS station carries. Click a
row to open its card and put the vessel on the chart.

| Column | What it is |
| --- | --- |
| NAME | What it calls itself, once a static report has arrived. Until then, the MMSI: a ship reports its position every few seconds and its *name* only every six minutes, so a target with no name is normal rather than broken. |
| MMSI | The identity, where the name is not already it. |
| TYPE | `A` and `B` are Class A (ships over 300 tons, and every passenger vessel) and Class B (small craft). `BASE` is a shore station, `ATON` an aid to navigation — a buoy, a beacon, a lighthouse — `SAR` a search-and-rescue aircraft, and `SART` a distress beacon. |
| KT | Speed over ground, knots. |
| COG | Course over ground, degrees true. |
| SIG | The last message's level in dBFS. |
| KM | Range from your grid, once **My grid** is filled in ([3.2.1](Section-3-2-ft8-ft4-and-ft2#321-one-time-setup-your-callsign-and-grid)). |
| AGE | How long since anything at all was heard from it. |

A row greys when its *position* has aged out — five minutes by default — while
staying on the list, because "heard, named, position not fresh" is real
information and a vessel at anchor reports only every three minutes.

The card below the list carries everything the station has said across every
message type: name, call sign, IMO number, ship type and whether it is carrying
dangerous goods, navigational status, length and beam, draught, destination and
ETA, and the position with its accuracy.

**The last line of the card is the message as an `!AIVDM` sentence.** That is
the form every other AIS program in the world reads, and it is there on purpose:
this decoder was written from ITU-R M.1371 rather than from a recording, so if
you want to know whether sdroxide is reading a message correctly, copy that line
into any other AIS decoder and compare. (Up to 1.6.6 every received byte was
read the wrong way round, which put ships all over the world map or left it
empty; the decoder is now checked against a published sentence decoded by
gpsd — issues #345 and #408.)

#### The chart

The chart frames your station and every vessel with a fresh position, and keeps
reframing as they move. Zoom with the wheel, a trackpad or a pinch — about the
point under the pointer — and drag to pan; either one holds the view where you
left it. The **−**, **+** and **FIT** chips in the top-right corner do the same
without a wheel, zooming about the middle of the chart, and **FIT** (or a
double-click) hands the view back to the automatic framing. The note in the
bottom-left corner says how much the view spans, in degrees of longitude and
roughly in kilometres, so a chart that looks fully zoomed in but is still half
an ocean wide says so (issue #459).

Each vessel's name — and its speed, where it has one — sits up and to the right
of its symbol, or at another corner where the edge of the chart or a neighbour
is in the way. On a busy chart a name with no room anywhere is left off rather
than drawn over another name or symbol: marks (buoys, base stations) give way
first, then everything that is not a SOLAS ship, while the selected vessel, the
one under the pointer and any in distress always keep theirs. Zoom in and the
names come back as the room does (issue #408).

#### Data fields

- **slots** — how many transmissions the gate opened on. A high slot count with
  no messages is a channel busy with something that is not AIS, which is worth
  knowing before you go looking for a decoder bug.
- **AIS A / AIS B** — whether each channel has a demodulator on it. Hovering
  gives its slot and message counts and its learned noise floor.
- **how far off frequency the ships are.** A frequency discriminator turns a receiver's
  clock error into a measurable offset, so every decoded message reports one for
  free — and every ship being three kilohertz off in the same direction is not
  three thousand bad oscillators, it is your receiver. Past about five
  kilohertz — thirty parts per million at 162 MHz, which an uncalibrated dongle
  can easily be — transmissions stop decoding altogether, and the panel says so
  rather than leaving you to conclude the sea is empty. The fix is the front
  end's frequency correction in the device settings.

#### Setup

**SETUP** in the panel header opens the decoder's own window.

| Setting | Default | What it does |
| --- | --- | --- |
| Channels | both | Which of AIS 1 and AIS 2 to listen on. Switching one off halves how often every vessel is heard. |
| Drop from chart after | 300 s | Seconds without a position report before a vessel leaves the chart and its row greys. Five minutes, not ADS-B's ten seconds: a vessel at anchor reports every three. |
| Drop from list after | 1800 s | Seconds with nothing heard at all before it leaves the list. Half an hour, so a ship is not dropped just before it says what it is called. |
| Trail length | 10 min | How much history to draw behind each target — **in minutes, not in points**, because AIS reporting rates span two orders of magnitude and a fixed count would be eighty seconds of a ferry and two hours of an anchored tanker, drawn identically. Zero switches trails off. |
| Speed vector | 6 min | How far ahead the vector reaches. Zero switches vectors off. |
| Slot threshold | 8 dB | How far above the channel's learned noise floor a slot has to be before it is demodulated. |
| Track at most | 500 | The ceiling on the vessel table. The stations heard longest ago go first. |

Everything here is saved to `ais.json` and restored at startup.

#### What this decoder has and has not been proved against

Every layer of it — the GMSK demodulator, the bit timing, the HDLC framing, the
check sequence and the message field offsets — is tested against a transmitter
built independently from the same standard, including on a receiver four
kilohertz off frequency and with two ships in adjacent slots. What that cannot
prove is that the standard was read correctly: a field offset wrong in the same
way at both ends agrees with itself.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

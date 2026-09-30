# 3.13 ADS-B (aircraft on 1090 MHz)

Choose **ADS-B** from the end of the **DIGITAL** row. It sits apart from the
rest of that row all the same: there is no QSO to work and no transmitter, only
a signal to point the radio at. Every civil aircraft in the sky transmits its identity,
altitude, velocity and position on 1090 MHz, twice a second, in clear and with a
checksum. The panel is a target list on the left and a radar picture on the
right.

**The frequency is chosen for you.** There is exactly one ADS-B channel,
worldwide. Selecting the mode tunes to 1090.000 MHz unless the receiver is
already looking at it, and the **1090.000** button in the panel header puts it
back if you wander off.

#### What you need

**An antenna for 1090 MHz, on the right socket.** This matters more than
anything else on this page. A quarter wave at 1090 MHz is 69 mm long, and an HF
wire or a discone is tens of decibels deaf up there. On a receiver with separate
inputs — the RX-888's HF and VHF sockets, for instance — 1090 MHz arrives only
through the VHF one, and an antenna on the other socket produces exactly the
symptom you would expect from a broken decoder: an empty list, or one or two
aircraft that come and go. Sixty-nine millimetres of wire in an SMA plug,
against a window, is usually good for a hundred kilometres.

Turn any input attenuation **off**, and switch the bias tee on if your antenna
or preamplifier wants it. Attenuation that is right on a crowded HF band is
simply loss here.

**A stream of at least 2.4 Msps at 1090 MHz.** Mode S is a megabit a second and
every bit is two half-microsecond chips, so this is about how many samples land
inside a chip:

| Stream | What happens |
| --- | --- |
| below 2 Msps | Refused. There is not one sample per chip; there is nothing to slice. |
| 2.0 – 2.4 Msps | Runs, and says it is degraded. A chip and a sample are the same width, so a burst arriving out of step with the sample clock has chips split equally across two samples that then read the same. Strong aircraft decode; the rest are lost. |
| 2.4 Msps and up | Full performance. Every arrival phase decodes. |

An RTL-SDR at its default 2.4 Msps is the classic receiver for this and sits
exactly on the line. So do an Airspy, a HackRF, an SDRplay, a Pluto and a
LimeSDR. On a receiver whose window width you choose — the RX-888's **panadapter
width** setting, for example — pick 4 MHz or more; SDRoxide keeps whatever it is
given, up to 9 MHz, because more samples per chip is strictly better here and
nothing is gained by throwing them away.

What will never work is a transceiver handing over demodulated audio, or a front
end decimated below 2 Msps. In each case the panel says so in a sentence rather
than showing an empty list you would have to guess at.

#### The aircraft list

One row per aircraft, keyed on its ICAO address — the 24-bit number assigned
when it was registered, unique worldwide and unchanging.

| Column | What it is |
| --- | --- |
| CALL | The flight identification it is broadcasting. Empty for the first few seconds: an aircraft sends its position twice a second and its callsign every five, so the address arrives first. The row shows the address until the callsign does. |
| ICAO | The address, in hex, once there is a callsign to distinguish it from. |
| ALT | Altitude. Flight level above 18 000 feet (`F350`), hundreds of feet below it (`045`), and `GND` on the ground. |
| GS | Ground speed in knots. |
| TRK | Track over ground, degrees true. |
| V/S | Rate of climb or descent, feet per minute. |
| SQK | The squawk — the four-digit code the crew set for air traffic control. Only some frames carry it; see below. |
| KM | Range from your station. Shown once **My grid** is filled in ([§3.1](Section-3-1-general-considerations#31-general-considerations)). |
| AGE | How long since anything at all was heard from it. |

The buttons above the list sort it; clicking the one already selected reverses the
order. Clicking a row opens the full card below it — everything the table has no
room for, including geometric altitude, turn rate, signal level and the last
frame as hex — and selects the aircraft on the map. **CENTER** in the card puts
it in the middle of the picture.

A **greyed row** is an aircraft that is still being heard but has not reported a
position for ten seconds. It stays on the list and comes off the map; see below.

#### The radar picture

![The ADS-B panel: the aircraft list and the radar picture](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/adsb-panel.jpg)

Standard surveillance-display symbology, and each part of it is telling you
something:

- **A white square** is an aircraft. Everything up there is an aeroplane, so a
  symbol that said which kind would be saying nothing; the square stays the same
  size at every zoom, so a glance across a busy sector reads as one class of
  thing. A dot inside it means the aircraft is on the ground.
- **History dots** behind it are where it has been. Their spacing is its speed
  and their curve is its turn, which is how a controller reads both before
  reading any number on the screen.
- **A leader line** ahead of it is where it will be in a minute. The *length* is
  the speed: two aircraft with equal leaders are going equally fast, at any zoom.
  It bends when the aircraft is turning.
- **The data block** beside it is the callsign, the altitude and the speed — the
  order every radar display in the world puts them in. It sits up and to the
  right, or at another corner where the edge of the map or a neighbour is in
  the way. On a crowded picture a block with no room anywhere is left off rather
  than drawn over another block or target — aircraft on the ground give way
  first — while the selected target, the one under the pointer and any squawking
  an emergency always keep theirs.

Drag to pan, scroll to zoom, double-click to reframe. Your own position is
marked once **My grid** is set.

**A target with a stale position is not drawn at all.** Past the timeout it
comes off the map — square, dots and block together — while staying on the list,
greyed. It is deliberately not faded instead: a dim square at a half-minute-old
position is still a claim about where an aeroplane is, made in the same ink as
the true ones, and the map is the one place with no room for a hedge.

#### Setup

**SETUP** in the panel header opens the decoder's own settings.

| Setting | Default | What it does |
| --- | --- | --- |
| Drop from map after | 10 s | Without a position report, the target leaves the map and its row greys. |
| Drop from list after | 60 s | With nothing heard at all, the aircraft is forgotten. |
| Trail length | 40 points | How many past positions are kept and drawn. |
| Speed vector | 1 min | How far ahead the leader line reaches. Zero switches leaders off. |
| Track at most | 300 aircraft | A ceiling, so a busy sector cannot grow without bound. The longest-silent go first. |

#### What is decoded, and what is believed

Two kinds of transmission arrive on this channel, and SDRoxide treats them very
differently.

**Extended squitters** (downlink formats 17 and 18) are what an aircraft
broadcasts on its own: identity, category, barometric and geometric altitude,
position, velocity, and its emergency state. They carry a plain 24-bit check
sequence, so a frame either checks out or it does not. These prove themselves.

**Surveillance replies** (formats 0, 4, 5, 16, 20 and 21) are answers to a
ground radar's interrogation, and they carry an altitude or the squawk. Their
check sequence has the aircraft's address *mixed into* it, because the
interrogator already knew who it had asked — which means that to a receiver
listening passively there is nothing in the frame to check it against. Taken
alone, any 56 bits of noise "decode" to some address.

So SDRoxide accepts one only when the address it yields already belongs to an
aircraft heard from a verified squitter, recently. That is what buys you the
squawk column and the faster altitude updates without inventing aeroplanes. It
is also why a squawk appears for some aircraft and not others: it depends on
whether a radar is interrogating them where you can hear the answer.

**No error correction.** Other decoders will flip a bit, or two, looking for a
frame that checks out; it recovers some weak transmissions and it also invents
aircraft, and an invented aircraft on a map looks exactly like a real one.

Two encodings are deliberately not decoded, and an aircraft using either shows no
altitude rather than a wrong one: the 100-foot Gillham encoding, used above
50 175 feet and by a few older transponders, and the metric encoding, which the
standard provides for and nothing transmits.

#### Trying it without an aerial

There is a signal generator in the source tree that synthesises a sky:

```
cargo run --release -p sdroxide-adsb --example adsb_iq -- /tmp/sky.iq
sdroxide --file /tmp/sky.iq --rate 2400000 --freq 1090000000 --mode ADS-B
```

Six aircraft at descending signal levels, flying. It proves the whole chain
works; it does not prove the decoder works on air, because the transmitter and
the receiver were written by the same hand.

For that there is a second test, against real off-air recordings made by
somebody else with somebody else's hardware, checked against what *their*
decoder finds in them. Point it at a checkout of
[rsadsb/dump1090_rs](https://github.com/rsadsb/dump1090_rs):

```
SDROXIDE_ADSB_IQ=/path/to/dump1090_rs/test_iq \
  cargo test -p sdroxide-adsb --test reference_corpus -- --nocapture
```

SDRoxide finds all fourteen messages in those three captures, and nothing the
reference does not also find.

#### If nothing is decoding

Record a few seconds and look at what the receiver actually heard:

```
sdroxide --server --freq 1090000000 --mode ADS-B --record-iq /tmp/air.iq
cargo run --release -p sdroxide-adsb --example adsb_replay -- /tmp/air.iq <rate>
```

The summary line at the end distinguishes the two failures. **Preambles but no
frames** means the correlator is triggering on noise and nothing is checking
out — there is no signal, and the antenna is the place to look. **No preambles
either** means the receiver is not even seeing bursts. A working setup shows
strong aircraft 30 dB or more above the noise floor; if the loudest thing in the
capture is 10 dB above it, no decoder will find anything in it.

---

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

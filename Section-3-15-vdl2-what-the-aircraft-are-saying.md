# 3.15 VDL2 (what the aircraft are saying)

Choose **VDL2** from the end of the **DIGITAL** row. VHF Data Link Mode 2 is the
datalink airliners and ground stations exchange ACARS over — company messages,
position reports, weather requests, fuel and arrival figures, and the link
management that carries them — on fourteen 25 kHz channels between 136.650 and
136.975 MHz.

**Receive only.** These are commercial aeronautical channels. There is no
transmit half of this panel and no callsign to set.

**The frequency is chosen for you.** Selecting the mode tunes to 136.8125 MHz,
the middle of the group, and the decoder places its own window from there to
take in as many of the fourteen channels as your receiver can reach. The
**136.8125** button in the panel header puts it back if you wander off.

![SDRoxide in VDL2: the whole datalink group on the waterfall, the message log and the stations sending it](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/vdl2-panel.jpg)

The waterfall above the panel is the whole group at once, so the transmissions
are visible as short bright dashes on whichever channel carried them — which is
worth a glance before reading a single counter, because a band with no dashes in
it has nothing for any decoder to find.

#### What you need

**An antenna for the air band, outdoors and with a view.** This matters more
than anything else on this page. VDL2 is line-of-sight VHF: an aircraft at
cruise is receivable a couple of hundred kilometres away, and a ground station
only as far as the horizon. An indoor wire will hear the FM broadcast band
perfectly well and nothing at all up here — the two facts are not related, and
the first is not evidence for the second. A quarter wave at 136.8 MHz is 55 cm.

Turn any input attenuation **off**, and be careful with gain: the FM broadcast
band 40 MHz below is enormous by comparison, and a tuner wound up to its limit
will be overloaded by it rather than made more sensitive. If the whole air band
rises together as you add gain, that is what has happened.

**A stream of at least about 470 kHz.** The plan is 350 kHz wide, and a
receiver's outer edges are where its own filter is rolling off, so a window has
to be about a third wider than the plan to hold all of it:

| Stream | What happens |
| --- | --- |
| below 34 kHz | Refused. There is not room for one channel. |
| 34 – 467 kHz | Runs, and says which channels it cannot reach, and between which two frequencies the ones it does reach lie. The window slides to take in as many as it can. |
| 467 kHz and up | All fourteen channels. |

Almost any receiver clears the last row: an RTL-SDR at its default 2.4 Msps, an
Airspy, a HackRF, an RX-888, a Pluto, an SDRplay. What matters far more is the
aerial.

#### The channels

Every 25 kHz slot from 136.650 to 136.975 MHz, all listened to at once:

| Channel | Assigned to |
| --- | --- |
| 136.650 | An airport's ground station — the North American assignment. |
| 136.675 | An airspace ground station, alongside the European twelve until 2027. |
| 136.700, 136.725, 136.750, 136.775, 136.800 | Airspace ground stations. |
| 136.825 | An airport's ground station. |
| 136.850 | An airspace ground station. |
| 136.875 | An airport's ground station. |
| 136.900 | An airspace ground station. |
| 136.925 | An airport's ground station. |
| 136.950 | An airspace ground station. |
| 136.975 | The Common Signalling Channel — the one frequency in use worldwide, where every link starts. The one to keep if you keep only one. |

"Airport" and "airspace" say which kind of *ground station* the slot is assigned
to: one serving the aeroplanes on and around an aerodrome, or one serving an
area from a remote site. Both carry aircraft as well, so neither label is a
direction of travel — the published tables mark these GND and AIR, which reads
backwards the first time you hear an airport's ground station on an "AIR"
channel.

Which of them are busy is a local matter, and not one this list can answer for
you: a plate that is silent in one country is the only busy one in another.
Leave them all on unless you have a reason not to.

#### The message log

One line per frame decoded, newest at the bottom, the way a conversation is
read.

| Column | What it is |
| --- | --- |
| Time | When the frame was decoded, UTC. |
| MHz | Which of the fourteen channels it arrived on. |
| From → To | The two 24-bit addresses. For an aircraft this is its ICAO address — the same number its ADS-B squitters carry, so an aeroplane heard on both bands is recognisably one aeroplane. |
| Type | The link control field: `I` for information (with its sequence numbers), `RR`/`REJ` and friends for flow control, `UI` for a broadcast, `XID` for link management. |
| Message | The ACARS label and text, the kind of XID exchange, or — for a payload SDRoxide does not read — what it appears to be and how long. |

Click a line to open the full card below it: every field, the signal figures,
and the frame as hex. The filter box searches an address, a registration, a
flight identification, an ACARS label or the message text, and it filters the
station list beside it at the same time.

**HOLD** stops the log where it is. Near a busy airport the next transmission
arrives before you have finished reading the last one, and this is the answer to
that: the list stops moving and stays where you scrolled it, while the decoder,
the counters and the channel strip carry on behind it. The chip counts what has
arrived meanwhile — **HELD +23** — and letting go shows all of it.

**Colour says what kind of traffic it is.** Yellow is ACARS — the messages with
words in them. Cyan is XID, which is aircraft and ground stations arranging
links. Grey is a frame this pass does not read, or a supervisory frame with no
payload at all.

#### The station list

One row per address heard, which is who is out there — a scrolling log makes
that surprisingly hard to see on a busy channel.

| Column | What it is |
| --- | --- |
| NAME | The flight identification, or the registration, or the address. The first two arrive only when the station sends an ACARS block, so a row showing an address is normal rather than broken. |
| ADDR | The 24-bit address in hex. |
| TYPE | `AIR` for an aircraft, `GND` for a ground station, `ALL` for a broadcast address. |
| MSGS | Frames from this station this session. |
| SIG | Signal-to-noise of the last one, dB. |
| AGE | How long since anything was heard from it. |

Clicking a row filters the log to that station.

#### The channel strip and the counters

The row under the header is the fourteen channels. Green means frames have come
out of it, yellow means transmissions have been detected and none has decoded,
and grey means it is not being listened to — hovering says which of the two
reasons that is, and what the channel is assigned to.

A channel that shows nothing at all is the ordinary case, not a fault. Which of
the fourteen carry traffic depends entirely on where you are: in most of Europe
it is a handful of them, in North America usually 136.975 and one or two others,
and the rest of the raster is somebody else's local plan. Each channel is
measured in its own bandwidth, so a strong station 25 kHz away is not counted
as a burst here — a channel with a count on it really did hear something on
*that* frequency. The counters beside them are arranged in the order the decoder fails
in, and the first one that stops counting names the problem:

| Reading | What it means |
| --- | --- |
| no **bursts** | Nothing is rising above the noise. The aerial, or a receiver that is not looking here. |
| bursts but no **sync** | Something is on these channels and it is not VDL2. |
| sync but no frames, with **HDLC bad** climbing | The transmission header is being read and the frame inside it is not. That is SDRoxide's fault rather than the band's, and worth reporting. |
| sync but no frames, with both low | Real VDL2 arriving too damaged to decode — a weak signal or the wrong aerial. |
| **bad FCS** climbing with frames | Frames arriving damaged. A few among many is ordinary at the edge of coverage. |

One thing not to read too much into: SDRoxide's Reed-Solomon parameters do not
match what is actually on the air, so the error correction repairs nothing and
every frame you see arrived intact and passed its own check sequence. That is
why there is no "blocks repaired" counter to watch. It costs the marginal
frames a stronger receiver would have rescued; it costs nothing in wrong ones,
because the check sequence is what admits a frame either way. If you have a
recording of a band SDRoxide decodes poorly, that is the thing most likely to
fix it.

#### Setup

**SETUP** in the panel header opens the decoder's own settings.

| Setting | Default | What it does |
| --- | --- | --- |
| Channels | all fourteen | One downconverter each. Switching one off saves a little processor time; it does not make the others more sensitive. |
| Burst threshold | 9 dB | How far above each channel's own learned noise floor a transmission has to rise before the decoder looks at it. Lower catches weaker signals and costs time spent on noise. |
| Keep in the log | 500 messages | The oldest go first. |
| Track at most | 300 stations | Likewise, longest-silent first. |
| Forget a station after | 30 min | Aircraft can be quiet for a long cruise, so this is deliberately generous. |
| Show unread payloads | on | See below. |

#### What is decoded, and what is not

**The link layer, in full.** Every AVLC frame that arrives is checked against
its own frame check sequence and shown with its addresses and type.

**ACARS, in full.** The registration, flight identification, label, block,
sequence number and text. This is where nearly all the readable content is.

**XID, in summary.** What kind of exchange it is — a ground station's beacon, a
link establishment, a handoff — and the parameters SDRoxide knows: connection
management, sequencing, modulation support, alternate ground stations, aircraft
and ground-station positions, and the frequency lists a station advertises.
Parameters it does not know are shown with their identifier and their bytes and
counted, so you can see how much of an exchange is going unread rather than
being told a comfortable half-truth.

**Not decoded: X.25, CLNP, and the applications above them** — including CPDLC
(controller-pilot datalink) and ADS-C. Those are ISO network layers carrying
ASN.1 message sets, and reading them is a larger job than everything else on
this page put together. Frames carrying them are listed with their addresses,
named as far as their first bytes allow (`CLNP, 84 octets`), and shown as hex.
That is the honest picture: turning them off would hide how much of the traffic
they are.

#### Trying it without an aerial

There is a signal generator in the source tree that synthesises a band:

```
cargo run --release -p sdroxide-vdl2 --example vdl2_iq -- /tmp/vdl2.iq
sdroxide --file /tmp/vdl2.iq --rate 2400000 --freq 136825000 --mode VDL2
```

Ground stations beaconing, aircraft exchanging ACARS on four channels at
descending signal levels, a link being established, two stations colliding, and
one message long enough to need more than one block of error correction. Each
station is given a carrier offset, a symbol clock error and a fractional arrival
time of its own, because a transmitter that is exactly right is the one case
that proves nothing.

It proves the whole chain works. It does not prove the decoder works on the
air, because the transmitter and the receiver were written by the same hand —
and for most of 2026 they were wrong together, agreeing about the bit order
inside a symbol and about the frame's HDLC wrapper while decoding nothing real
at all (issue #265). What settled it was a listener's recording, and two of the
transmissions from it now sit in the test suite. If you have an aerial that
hears VDL2 well, a minute of `--record-iq` is the single most useful thing you
can contribute.

#### If nothing is decoding

Record a minute and look at what the receiver actually heard:

```
sdroxide --server --freq 136825000 --mode VDL2 --record-iq /var/tmp/air.iq
cargo run --release -p sdroxide-vdl2 --example vdl2_replay -- /var/tmp/air.iq <rate> 136825000
```

The replay prints the counters per channel and one sentence saying what to do
next. **The channel to watch is 136.975**, the Common Signalling Channel: every
ground station beacons on it and every link starts there, so if that one is
silent while the others show bursts, what the others are showing is not VDL2.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

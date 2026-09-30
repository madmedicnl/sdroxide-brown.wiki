# 3.20 PI4 (Next Generation Beacon)

Choose **PI4** from the DIGITAL row. Like WSPR this is not a QSO mode — a PI4
transmission carries a callsign (occasionally a status string instead) and
nothing else — but unlike WSPR it is **receive only** here: this is a decoder
for the "Next Generation Beacon" propagation-beacon network
([rudius.net/oz2m/ngnb](https://rudius.net/oz2m/ngnb/pi4_.htm)), not a beacon
implementation.

A PI4 transmission is 146 symbols of four-tone FSK, 24.333 seconds long, sent
once a minute as the first act of the IARU Region 1 VHF Committee's
one-minute mixed-mode beacon cycle — PI4, then a CW identification, then an
unmodulated carrier. The error correction is the same rate-1/2, constraint-32
convolutional code WSPR and JT9 use, just with a shorter, eight-character
message.

The panel has two panes: **SPOTS**, the reception list, and **STATUS**, the
beacon's one-minute cycle. There is no **MAP** — a PI4 message carries no
grid square, so there is nowhere to place one.

#### Tuning

Tune so the beacon's CW identification and the unmodulated carrier that
follows it sit at **800 Hz audio** — the beacon network's own listening
convention. The lowest two PI4 tones straddle that point, half a tone-spacing
either side of it, and the other two climb above it — for the standard
variant, tones at roughly 683, 917, 1152 and 1386 Hz. The decoder's frequency
search is centred on exactly where the convention puts them. A beacon on a
wider channel (PI4-80, PI4-96, PI4-120 — 2 or 3 kHz spacing rather than the
standard 1 kHz) needs a wider receive passband to keep its top tone inside
it; the panel's default covers the standard variant with room to spare.

#### Receiving

The **SPOTS** pane lists receptions, newest first:

| Column | What it is |
| --- | --- |
| Message | Up to eight characters — ordinarily the beacon's callsign |
| Variant | Which beacon-spacing variant matched: PI4, PI4-80, PI4-96, PI4-120 |
| dB | A per-6-Hz-bin signal estimate — not the 2500 Hz-referenced figure WSPR reports, because there is no equivalent convention for this mode to be consistent with |
| fit | How much of the received tone energy the decoded message accounts for |

**Fit is the important column.** PI4's error correction carries no checksum,
so a sequential decode that converges is not automatically a real one — at
the noise floor it can converge on a well-formed codeword built out of
nothing but noise. Fit is what tells the two apart: it re-encodes the
message and asks whether the tones it predicts are the tones that actually
arrived. Every row shown here already cleared the decoder's floor for it, so
the colour says how much margin it cleared by, not whether it did.

Once a minute, the decoder searches a window of audio spanning a few seconds
either side of the nominal boundary — for a beacon's clock, or this
station's, running a little fast or slow — across all four beacon-spacing
variants and a band of frequencies either side of the listening convention
above. The **STATUS** pane's slot bar shows where in the one-minute cycle the
beacon is, turning yellow while that search is running.

#### What you need

Nothing beyond an SSB receiver and a station tuned to a real "Next
Generation Beacon" transmission — there are beacons on 6 m through 23 cm and
higher. Receive only: there is no transmit half of this panel, and there
never will be — this decoder exists to listen to the network, not to join
it.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 2.19 DRM (Digital Radio Mondiale)

**DRM** is digital shortwave broadcasting: a few hundred OFDM carriers filling
9 or 10 kHz, carrying AAC-coded audio together with the station's name, a
scrolling text message and the broadcaster's clock. Where a shortwave AM signal
fades into mush, DRM either arrives as clean audio or does not arrive at all.

It is a **broadcast** mode, so it works like WFM rather than like the digital
modes in section 3: there is nothing to transmit, no QSO to sequence and no
transcript. Select `DRM` on the **MODE** button and listen.

**Tuning.** Put the dial on the **channel centre**, not on one edge and not on a
sideband. DRM's carriers sit symmetrically around the frequency the broadcaster
publishes, so the published figure is the number to dial. The passband shading
shows the default 10 kHz channel; the filter presets offer the six widths the
standard allows (4.5, 5, 9, 10, 18 and 20 kHz), which affect what the display
shades and what the S-meter reads — the decoder reads the real width out of the
transmission itself and does not need to be told.

**It is not instant.** DRM spreads each frame over 400 ms or two full seconds
before transmitting it, and the receiver has to collect all of that before it
can decode any of it. Expect a few seconds between landing on a signal and
hearing anything, and a second or two of standing delay after that. Nothing here
reacts the way an AM signal does, and that is the transmission rather than the
radio.

**The DRM window** (the **DRM** button, [2.7](Section-2-7-receiver-controls#27-receiver-controls)) is what to
read while tuning one in. Across the top is a row of indicators for the stages
of the decode, in the order they lock:

| Stage | What it means |
| --- | --- |
| **IO** | Samples are reaching the decoder. |
| **TIME** | Symbol timing has been recovered. |
| **FRAME** | Transmission frames have been found. |
| **FAC** | The Fast Access Channel decoded — the transmission has said what it is. |
| **SDC** | The Service Description Channel decoded — it has said what its services are. |
| **AUDIO** | Audio frames are decoding. |

They fill in left to right, and **where they stop is the diagnosis**. Nothing lit
at all means no signal on this frequency. `TIME` and `FRAME` lit with `FAC` dark
usually means the signal is there but too weak or too distorted to read — DRM
needs a genuinely clean channel, and about 15 dB SNR for a reliable 10 kHz
decode. Everything lit except `AUDIO` means the multiplex is being read but its
audio is not decoding, which usually means a signal too intermittent to carry
audio through even though the control channels are getting through. If instead
the DRM window says the codec is **not decodable**, that is a different problem
with a fix — see **Codecs** below.

Below the indicators, once the signal is locked:

- **SNR** and **MER** — how good the channel is. MER is the honest one for a
  digital signal: it measures how tightly the received constellation sits on
  its ideal points.
- **MODE** — the robustness mode (A to D) and the channel width. A is for a
  ground-wave path and carries the most data; D is for a badly scattered
  sky-wave one and carries the least. Most international broadcasts are B.
- **INTERLEAVE** — 400 ms or 2 s, the trade the broadcaster made between riding
  out deep fades and being quick to acquire.
- **PROTECTION** — the error-protection levels of the multiplex's two parts.
- **OFFSET** — residual sample-clock error against the transmitter. A large,
  steady figure means your receiver's reference is off rather than anything
  being wrong with the broadcast.
- **DOPPLER / DELAY** — how fast the path is moving and how far apart its echoes
  arrive, when the channel estimator has enough to say. High Doppler on a
  long-haul path is what robustness modes C and D exist for.

Then the service itself: the station's name, its country and language codes, the
codec, the bit rate — typically 8 to 25 kbit/s, which is why DRM sounds like
speech radio rather than like FM — and whether it is mono or stereo. Underneath
is the **text message** the audio stream carries, which broadcasters use for the
programme name, a website or a contact address, and the broadcaster's own clock
where the multiplex carries one.

**More than one service.** A few multiplexes carry two programmes, or a
programme alongside a data service. When they do, a row of numbered buttons
appears; click one to decode that service instead. Most broadcasts carry one and
the row does not appear.

**QUALITY** plots SNR and MER over the last minute. Two traces on one scale,
because the *gap between them* is the reading: SNR is what the receiver measures
of the channel, MER what the demodulator actually achieved on it. On a clean
path they track each other. MER falling away from SNR means something the noise
figure does not describe — multipath, a drifting transmitter, an overloaded
front end — is costing the decoder margin, and that is a different problem from
a weak signal. The trace restarts rather than joining across a dropout, so a
gap in it is a real loss of sync and not a slow patch.

**CONSTELLATION** is the picture of *how well* the signal is being decoded, as
opposed to whether it is. It plots the equalised symbols of one of the three
logical channels — **FAC**, **SDC** or **MSC**, chosen with the buttons — against
faint rings marking where an ideal symbol would land. The MSC is the one to
watch: it carries the programme, and it uses the densest constellation, so it
runs out of margin first.

Read it by shape:

- **Tight clusters on the rings** — margin in hand. Points are drawn green when
  they sit comfortably inside their own decision region, amber as they approach
  the boundary, and red past it, where a symbol would have been read as its
  neighbour had the error correction not caught it. A signal that decodes
  cleanly is mostly green with a scattering of amber.
- **Clouds grown until neighbours touch** — the decoder is at its limit. This is
  what a rising error rate looks like *before* the audio starts breaking up, so
  it is the earliest warning you get that a station is about to go.
- **A ring, or a cloud rotated off the rings** — not a weak signal but an
  equaliser that has not resolved the channel's phase. Check the tuning: a
  carrier well off the channel centre does this.
- **A tight cloud in the middle only** — nothing decoded yet.

The number of clusters is the constellation's order, which the transmission
chooses: 4-QAM is four, 16-QAM sixteen, 64-QAM the sixty-four you will usually
see on the MSC. The FAC is always 4-QAM, because it has to be readable before
anything has said what the rest of the multiplex uses.

The MSC carries a couple of thousand cells per frame; the plot shows 512 of
them, taken evenly across the whole frame rather than from the front, so fading
spread across the frame shows up rather than being cropped out. The decoder is
only asked for them while the window is open — on a remote link that is a few
hundred numbers several times a second, worth carrying while you are watching
and pure waste when you are not.

**Audio.** The decoder's output goes to the speaker in place of the demodulated
signal, and the AGC is bypassed — what you hear is the level the broadcaster
mixed, not a level the receiver invented. If a station is stereo, it is played
in stereo.

**Codecs.** **AAC** is built in and needs nothing. **xHE-AAC**, which most of
the surviving DRM30 broadcasters have moved to, is decoded through
**libfdk-aac** if that library is on the system — it cannot be built in,
because its licence and this program's are incompatible, so it is looked up when
the radio starts and used if it is there. Install it and restart:

| | |
| --- | --- |
| Debian / Ubuntu | `sudo apt install libfdk-aac2` |
| Arch | `sudo pacman -S libfdk-aac` |
| macOS | `brew install fdk-aac` |
| Windows | put `libfdk-aac-2.dll` beside `sdroxide.exe` |

**Opus** is not part of the DRM standard — it is an extension a few
experimental transmissions use — and decodes if **libopus** is installed, the
same way.

When a station's codec cannot be decoded, the DRM window says so in place of
guesswork: the codec is named, followed by *not decodable*, and the panel tells
you which library is missing. The **DRM** button in the top bar stays dark in that
state, because nothing is being heard.

**What is not here.** Transmit: DRM is a broadcast system and there is no
amateur DRM to send. Journaline, MOT slideshows and the electronic programme
guide are carried by the standard but not shown. The CELP and HVXC speech
codecs of the original standard were withdrawn from it and nothing transmits
them.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

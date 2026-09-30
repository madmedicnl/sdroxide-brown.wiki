# 2.20 HD Radio (NRSC-5)

**HD Radio** is the digital sidecar of an FM broadcast: a set of OFDM carriers
placed in the spectrum on either side of the ordinary analog FM carrier, about
20 dB below it in power. They carry HDC-coded audio together with the station's
own name, a slogan and a short message. Most digital FM stations in the United
States and Mexico transmit it, and a hybrid station sounds better on the digital
side than on the analog one — provided it can be heard at all, because the
sidebands are far weaker than the carrier they share.

Select **HD RADIO** on the **MODE** button and listen. It is a **broadcast** mode,
like WFM and DRM: there is nothing to transmit and no transcript. The panel is
receive-only.

**It needs nrsc5 installed.** The decoder is **libnrsc5**, from the
[nrsc5](https://github.com/theori-io/nrsc5) project, and sdroxide does not
include it: HD Radio's audio codec is proprietary, so the library is looked for
on the computer the radio runs on when sdroxide starts, and used if it is there.
Without it **HD RADIO** stays on the **MODE** button but greyed out — hover it
for the reason — and the keyboard's next/previous-mode keys step past it. On
Arch it is the `nrsc5-git` AUR package; elsewhere it is usually built from the
nrsc5 source, whose `sudo make install` puts it in `/usr/local/lib`, where
sdroxide looks. On Windows, put `libnrsc5.dll` and the DLLs it needs beside
`sdroxide.exe`; anywhere, `libnrsc5` beside the executable is found, and the
`SDROXIDE_NRSC5_LIB` environment variable names a library in any other place.
**Restart sdroxide after installing it** — the library is looked for once, at
startup. With a remote client it is the *station's* computer that needs it, not
the one the client runs on.

An nrsc5 built without its audio decoder (`-DUSE_FAAD2=OFF`, which a
distribution unwilling to ship the patched codec might do) can find a station
and read its name but never play it. sdroxide notices after a couple of seconds
of locked signal with no audio at all, stops decoding, and the HD Radio window
says so.

**Tuning.** Put the dial on the **analog carrier's centre**, the same number you
would use for plain WFM. Unlike DRM, the digital carriers are not centred on
that frequency but spread out around it — roughly 129 to 198 kHz either side —
so the front end has to capture a span of at least about ±200 kHz to see them at
all. **A complex sample rate of 1 Msps or more is ample.** Below 400 kHz the
decoder is not started at all — both sidebands cannot fit, so it could never
lock — and the window says so, naming the rate this receiver delivers; that is
also what a CAT rig handing over demodulated audio gets. The default passband is ±200 kHz, which is the channel the sidebands
occupy, and there are no filter presets — the decoder reads the real channel out
of the transmission.

**It is not instant.** The decoder needs a few seconds on a clean signal to find
the OFDM frame and get the audio stream running, and it holds a fraction of a
second of delay after that. A station that is perfectly listenable in analog WFM
can still be too noisy for the digital side: front-end overload and strong
neighbours on the FM band are the usual reasons. A band-notch filter is another
— a wideband receiver with its **FM broadcast notch** engaged is deaf across
88–108 MHz, so a bad CBER can be a front-end setting rather than the decoder.

**The HD Radio window** (the **HD** button, [2.7](Section-2-7-receiver-controls#27-receiver-controls)) is what
to read while tuning one in. Across the top are two indicators for the stages of
the decode, in the order they lock:

| Stage | What it means |
| --- | --- |
| **SYNC** | The OFDM frame is being read. |
| **AUDIO** | The selected programme's audio is decoding — not the silence the decoder fills a lost or failed packet with. |

Sync without audio is a real state — the frame is locked but the programme's
audio is not coming through, often because the signal is marginal — so the HD
chip in the top bar lights only when audio is actually decoding.

Below the indicators, once the signal is locked:

- **MER L / MER U** — the modulation error ratio of the lower and upper digital
  sidebands separately. These are the honest read on the signal: they fall well
  before the audio does. The two being far apart means one side of the channel
  is being lost — a selective fade, a tilted antenna, or a strong neighbour near
  one edge — rather than the signal simply being weak.
- **CBER** — the channel bit-error ratio after the inner code. Below about
  `1e-3` the outer code can correct it; above that the audio starts to break up.
- **OFFSET** — residual carrier frequency error. A large, steady figure means
  your receiver's reference is off rather than anything being wrong with the
  broadcast.
- **PSMI** — which of the FM hybrid service modes the station is transmitting.

Then the station's own text: its name, its slogan, and a message it is currently
airing. If the multiplex carries more than one programme — HD-1 and an HD-2
subchannel, say — a row of **HD-n** chips lets you pick which to hear. Tuning to
another station puts it back on HD-1.

The audio is **stereo** (HDC carries two channels) and plays as two; a mono
transmission simply has equal channels, so it sounds the same.

The decoding itself runs on a thread of its own, so it does not hold up the
panadapter or any other decoder on the same receiver; a machine too slow to keep
up with it loses samples and re-acquires rather than stalling the radio.

**What is not here.** Transmit: HD Radio is a broadcast system. **HD on the AM
band** (medium wave) is not wired up yet; this build decodes the FM hybrid only.
The album art and programme-service data (track titles) the multiplex can carry
are not shown, and the receiver does not blend back to analog when the digital
side drops — the mode decodes the digital side or is silent.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

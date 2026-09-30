# 15.19 LimeSDR + LimeRFE

All in [§6.2.17](Section-6-2-radio-choosing-and-configuring-the-rig#6217-limesdr-family--limerfe-limesuite):

- Leave **Analog filter** at `0`: a filter narrower than a quarter of the
  span silently puts LO leakage back on the dial, and below 30 MHz the filter
  opens wide on purpose (the LMS7002M's synthesisers stop at 30 MHz).
- Transmit has **no filtering of its own**: low-pass filter, a LimeRFE
  channel, or a dummy load.
- **Keying produces no power at all** is four things, in the order they are
  worth checking. Every one of them is silent — the radio keys, nothing errors,
  and the meter reads zero — so the log is what tells them apart: every over
  prints one line naming the frequency, the socket, the drive and the filter it
  went out through, and the LimeRFE prints the channel, both connectors and the
  relay position it agreed to.
  - **Transmit gain** is `0 dB` until you raise it, which is the bottom of a
    0–73 dB range and a few microwatts out of the board. That default is
    deliberate — arming the transmitter must not by itself put anything on the
    air — but left there it looks exactly like a transmitter that does not
    work. The panel says so under the slider, and the log warns at every
    key-down.
  - **Which LimeRFE connector transmit leaves by.** Receive comes in on J3 and
    transmit goes out of **J4** unless you say otherwise, which is right for a
    station with a receive aerial and a transmit aerial and wrong for everyone
    else: with one antenna in J3, everything you transmit goes into an open
    connector. Set **Transmit connector** to the one the antenna is in.
  - **Transmit is armed** — the *Enabled* box under Transmit. With it off the
    interface publishes no transmit channel at all, and the refusal appears
    wherever you keyed from rather than on the meter.
  - **The transmit port on the board itself**, `BAND1` or `BAND2` — the SMA the
    LimeRFE's transmit input is cabled to. These are **two different matching
    networks, not two jacks onto the same one**: `BAND1` (`TX1_1`) carries
    30 MHz to 1.9 GHz and `BAND2` (`TX1_2`) is the 13 cm port. Transmitting an
    amateur band below 23 cm out of `BAND2` puts the over into a microwave
    filter that passes almost none of it — every setting reads correct, the
    drive is whatever you set, and the meter stays at zero. *Automatic* follows
    the dial and is what you want.
- **A LimeRFE that answers but passes nothing** has two usual causes, and the
  log line the board's every accepted command produces tells them apart — it
  names the channel, both connectors and the relay state the board agreed to.
  - The **Receive port**: the front end feeds one of the LimeSDR's receive
    sockets, and the radio has to be listening on that one. Cabled to `RX1_W`,
    which is the usual place, *Automatic* is right; cabled anywhere else, name
    the socket. The quick test is to move the aerial straight to the socket the
    radio is on — if signals appear, the front end was never in the path.
  - The **Relays** setting pinned to *Always both*. The amateur channels have
    one filter with a transmit/receive switch either side of it, so a board
    asked for both directions at once puts that switch on the transmitter and
    hears nothing. *Automatic* is the answer; the panel warns in yellow.
- **LimeRFE:** prefer its own USB cable if you change band often — the
  through-the-LimeSDR link costs the better part of a second per transaction,
  and an over waits for the relay either way. On HF, **J5 is the only path to
  the amplifier and is one jack for both directions**; leave the connector
  setting on `Automatic`. Turn the fan on for sustained transmitting. Nothing
  sdroxide does keys an external amplifier.
- **A carrier parked in the middle of the span, or a mirror image of every
  signal**, is the chip's own DC-offset and image calibration. Those numbers are
  measured at one LO frequency and are wrong elsewhere, so leave **Calibrate
  automatically** ticked: it runs at open and again once the dial has settled on
  a new band or a different socket, which costs about a second each time and is
  never run while you are dragging the panadapter. **Calibrate now** does it on
  demand. If the calibration would not run at all the radio says so when it
  opens — an uncorrected zero-IF front end is exactly what a centre carrier and
  a band full of images look like.
- **PureSignal that never locks** is the coupler, the cabling, or the second
  chain's gain — the log says how well the feedback matched every ten seconds
  while you transmit. Turn that gain right down first: a feedback chain in
  compression cannot measure anything. Nothing is at risk either way, because
  the correction stays at unity until it locks.
- **A noise canceller that does nothing** is nearly always the second
  aerial rather than the settings: watch the null depth in the log, and if it
  reads a fraction of a decibel, the second aerial is not hearing the noise.
  Move it, or turn the second chain's gain up until both show the same noise
  floor. If it *is* nulling but takes the wanted station with it, the two
  aerials are hearing the same thing — that is what *Combine* is for.
- **Rescan is not free** — LimeSuite opens each candidate board, which can
  disturb one another program is using.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

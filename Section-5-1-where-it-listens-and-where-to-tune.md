# 5.1 Where it listens, and where to tune

The ISM channels are at fixed frequencies, so the decoder parks a receiver on
each of them rather than searching the band:

| Channel | What is on it |
|---|---|
| 868.300 MHz | Weather and soil sensors, wireless M-Bus mode S, KNX-RF, EnOcean, Homematic |
| 868.420 MHz | Z-Wave (EU) |
| 868.950 MHz | Wireless M-Bus modes T and C — most modern meters |
| 869.525 MHz | Wireless M-Bus mode N, Homematic long range |

Those four span about 1.4 MHz, and the decoder can only reach the ones inside the
IQ your receiver is actually delivering. The window lists every channel with a
lamp: green for one being listened to, and a reason beside any that is not —
`outside the receiver's window` if you are tuned elsewhere, `not decoded yet` if
nothing in this build reads it.

Press **868 MHz EU** in the band row to get there — it tunes the radio for you,
and on a receiver handing over ~2 MHz the window then reaches the channels that
matter. Those buttons are the only tuning control in this window; there is one
per band, and they serve both sets of decoders at once.

There is one window and both sets of decoders share it, so on a receiver with
room to spare — a PlutoSDR at 3.84 Msps, say — it is made wide enough to hold
the channels above *and* rtl_433's band at the same time. Where there is not
room for both, the window goes where the most decoding gets done, which is why a
channel with no decoder behind it never costs you one that has: switching
rtl_433's 868 MHz band on can push 869.525 MHz out of view, and that channel
reads nothing either way.

Do not tune the dial to a channel to try to reach it. The window follows the
receiver's own centre frequency, not the dial, and on a zero-IF radio those are
not the same place — a PlutoSDR parks its local oscillator 960 kHz above the
dial, so putting the dial on 868.950 MHz moves the *stream* to 869.910 and takes
the 868 MHz channels out of reach. The band buttons put both where they belong.

> **Note:** like the skimmers, this is a wideband feature. It needs a true IQ
> source and is unavailable when a CAT radio is feeding demodulated audio.

On an **RX-888**, 868 MHz is reached through its VHF tuner, and its wideband
downconverter delivers 2.025 Msps at the default panadapter width — enough for
the whole channel plan, but only just, which is why the centre frequency
matters there. A wider panadapter width ([15.20](Section-15-20-rx-888-mk1-rx-888-mk2#1520-rx-888-mk1--rx-888-mk2))
covers it with room to spare.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

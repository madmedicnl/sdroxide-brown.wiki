# 15.22 USB audio radio (sound card)

A radio with **no control port at all** — a handheld, a walkie, a toy, a USB
dongle rig. It reaches sdroxide through the computer's ordinary sound cards,
so it is the one radio that needs a cable to the PC even though nothing on it
says why: receive comes into a sound card's **line or mic input** (the
radio's headphone socket), transmit leaves through another into the **radio's
mic socket**, and the radio keys itself **off VOX** — the moment audio arrives
at its mic line it broadcasts it. There is no CAT, no TCI, no serial anywhere,
which is exactly the point.

![The Radio tab with the USB audio radio interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-usbaudio.jpg)

In Settings → Radio, interface **USB audio radio (sound card)**, pick the two
devices:

- **Receive (radio → PC)** — the sound card the radio's own audio comes in on.
  Everything on the panadapter and in the decoders arrives here.
- **Transmit (PC → radio mic)** — the sound card that carries the audio the
  radio must broadcast. Because the radio keys itself by VOX the moment audio
  arrives, this device is silent unless the radio is being transmitted
  through.

That is the whole tab. Every other radio control is absent because the hardware
has none: the **dial becomes a label** rather than a command (the radio tunes
itself with its own knobs), and there is **no PTT to command** — transmit is
audio into the radio's microphone, keyed by VOX. **Apply / reconnect** reopens
the radio with the chosen cards without a restart.

Two things follow from the way it works. **The band plan and transmit lockout
still apply** — sdroxide knows where the dial *is* because you tuned it here,
even though nothing told the radio — so the usual ham-band / 11 m / broadcast
rules hold ([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)). And because
the only "measurements" come from the audio stream itself, an audio radio has
**no SWR bridge, no forward-power telemetry and no rig-reported S-meter** —
the level figures that still work are audio levels, which describe the radio's
own audio rather than what its antenna hears, and the radio's front panel is
where signal strength really lives. It is otherwise a perfectly ordinary radio:
every mode, the logbook, the panadapter (a demodulated-audio spectrum), spots
and awards all work as they do on any other backend.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

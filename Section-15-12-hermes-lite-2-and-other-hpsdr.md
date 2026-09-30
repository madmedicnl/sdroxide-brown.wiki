# 15.12 Hermes Lite 2 (and other HPSDR)

All in [§6.2.3](Section-6-2-radio-choosing-and-configuring-the-rig#623-hpsdr-network-radios):

- **LNA gain** is the HL2's only analogue gain: start around **+20 dB**; too
  high clips the ADC, too low goes deaf.
- **Power amplifier** is on by default. Off, the radio still keys — relay,
  PTT, accessory bus — but the antenna jack makes no power. Turn it off only
  when driving an external amplifier from RF1.
- **Invert spectrum is on by default because a Hermes Lite 2 needs it.**
- **Filter board:** leave at `None` unless something really is connected — the
  open-collector pins are general-purpose outputs that operators also wire to
  amp PTT and antenna relays, and driving them from band data would operate
  whatever is there. `N2ADR` is one relay per band; `Alex / Hermes band code` is
  the four-bit band number on outputs 1–4 that an ANAN, a Zeus SDR, a HiQSDR or
  Quisk expects; `Custom` opens a per-band table of your own words, with a
  separate one for receive and transmit. **They work on Protocol 2 boards too**
  as of 1.6.5 — before that nothing was sent on a P2 radio however this was set.
- Over WiFi or a VPN raise **Transmit buffer** to 100–200 ms.
- Protocol 1 boards (the HL2 among them) top out at 384 kHz and have DDC1
  only; a Protocol 2 board gives a second band to a second radio tab on
  DDC2.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

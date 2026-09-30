# 15.8 Elecraft (K3, K3S, KX2, KX3, K4)

All in [§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio) and
[§14](Section-14-troubleshooting#14-troubleshooting):

- **CAT family** `Elecraft`, not `Kenwood` — driven as a Kenwood it tunes and
  keys correctly and then goes out **on the wrong sideband in every digital
  mode**, because DATA is a mode here, not a flag.
- **Baud:** a K3, K3S, KX3 or KX2 goes no faster than **38400**
  (`CONFIG:RS232` at the radio); a faster pick leaves the link mute both
  ways. Only a K4 runs above that.
- `MENU:RX SHFT` at `8.0` moves the I.F. 8 kHz off the dial: set **I/Q centre
  offset** to `8000` to match (`-8000` if signals land at twice the offset).
  Never put it in the Converter field — that retunes the radio.
- Only **DATA A** is the sound-card path; sdroxide pins it with `DT0;` when it
  commands DATA, and follows the rig into DATA only when the rig reports
  DATA A. A rig stuck in AFSK A / FSK D / PSK D decodes nothing.
- The Drive slider spans what `OM;` finds: 110 W with a KPA3/KXPA100
  detected, 12 W without — a slider stuck at QRP means the amplifier module
  was not seen.
- **CW** keys directly (`KY`, no break-in setup), clamped to the keyer's
  8–50 WPM. A rig sitting in BSET or VFO REV answers `?;` and does nothing.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

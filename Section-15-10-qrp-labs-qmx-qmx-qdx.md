# 15.10 QRP Labs QMX / QMX+ / QDX

All in [§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio):

- **CAT family** `QRP Labs`, not `Kenwood`. The command set is a subset of the
  TS-480's with a good deal added, and two of the differences bite: `PC` is the
  power **meter** here rather than the power control, so a Kenwood-driven QMX has
  its meter read written to as if it were a setting; and `MD8`, a mode on a
  Kenwood, is **SWR Tune** — a carrier into the radio's own bridge.
- **Baud does not apply.** The radio serves its own virtual COM ports over USB.
  It offers up to three of them and only one is the CAT port; if nothing answers,
  try the next.
- ⚠️ **Never open a terminal program on the CAT port.** A QMX takes a carriage
  return as an instruction to leave CAT and become a terminal for the rest of the
  session. sdroxide never sends one; a terminal emulator sends one on the first
  Enter.
- **I/Q output:** set **Sound format** to `IQ` and sdroxide switches the radio's
  own I/Q mode on for you (`Q9`) and fills in the two numbers that go with it —
  **I/Q centre offset** `-12000` and **I/Q sample rate** 48 kHz. The offset is
  the radio's 12 kHz I.F.: its synthesiser sits 12 kHz *below* the dial, so the
  band arrives 12 kHz above the middle of the span. In CW the radio adds a
  further ~700 Hz, which one figure cannot follow — add it by hand if you run the
  panadapter with the radio in CW. Switch the format back to `Demod audio` and
  the radio's I/Q mode is switched off again, so the audio path is not left
  carrying quadrature.
- **The transmit power is set at the radio** — there is no CAT command for it.
  The **Drive** slider only reaches the audio level, and in Digi that changes
  nothing at all, because the radio measures the *frequency* of what you send it
  and synthesises the carrier itself. Transmit audio is asserted to come from the
  host's sound card (`SS0`) when the port opens, so a radio left on its
  microphone or its internal two-tone generator is put back.
- **Meters:** the S-meter is the radio's own, in dB above its S0 (−127 dBm); the
  SWR and the **forward power in real watts** are read while transmitting, so the
  SWR guard has a measured wattage to vet its readings against.
- **CW** keys directly (`KY`, no break-in setup), 24 characters at a time. Do not
  ask for 0 WPM: on a QMX that is Straight Key mode, so the panel's bottom end is
  held at 5.
- **SWR protection** (firmware 1.04.004 and later) is read (`SR`). Once it has
  tripped the radio will not transmit until it is reset at the radio — sdroxide
  says so in the log and does not reset it for you.
- The receive filter is the radio's: it reports the width its mode implies
  (3.2 kHz in Digi, 300 Hz in CW) and offers nothing to change it with.
- Written from QRP Labs' published CAT and operating manuals and exercised
  end-to-end against a simulator written from the same documents. **Not yet
  verified against a radio.**

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

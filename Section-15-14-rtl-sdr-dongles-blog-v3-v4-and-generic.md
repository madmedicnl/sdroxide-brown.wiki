# 15.14 RTL-SDR dongles (Blog V3 / V4 and generic)

[§6.2.5](Section-6-2-radio-choosing-and-configuring-the-rig#625-rtl-sdr-usb-dongles) and, remotely,
[§6.2.11](Section-6-2-radio-choosing-and-configuring-the-rig#6211-rtl-sdr-over-rtl_tcp-network-dongles):

- **HF:** a Blog V4 upconverts in hardware — HF just works, no offset
  anywhere (and don't put one in Converter: below 28.8 MHz the dongle would
  shift it a second time). Any other dongle reaches HF by direct-sampling
  the Q branch — a V3's HF port — with `Automatic` switching at the tuner's
  24 MHz floor. 17 m and 15 m come in on the ADC's second Nyquist zone, so
  they work, with `28.8 MHz - dial` folded on top of them.
- **You do not have to guess ppm:** `RUST_LOG=sdroxide_rtlsdr=debug` prints a
  measured figure after ~20 s. Over `rtl_tcp` that measurement is
  meaningless — calibrate on USB once and carry the number across.
- Dongles ship with serial `00000001`; program distinct serials with
  `rtl_eeprom` before running more than one.
- Over `rtl_tcp` the server cannot say what the tuner sits on, so a plain
  R828D that hears nothing on HF needs `Direct sampling (Q branch)` picked
  explicitly — and a V4 needs `Automatic` left alone.
- **Bias tee:** ~4.5 V DC onto the feedline — never with a transceiver, a
  DC-grounded antenna, or a preamp powered from the far end.
- **"S9 with no antenna" is the scale, not the dongle.** The S-meter starts
  uncalibrated (`cal_offset_db = 0` in `config.toml`), so it shows dBFS with a
  dBm label — and an 8-bit converter behind a tuner at 30 dB gain has a noise
  floor high on that scale. See [§2.9](Section-2-9-the-s-meter#29-the-s-meter) for what to set it to.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

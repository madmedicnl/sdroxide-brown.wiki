# 15.7 Yaesu (FT-891, FT-991A, FT-710, FTDX10, FTDX101, FTDX1200/3000/5000)

All in [§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio):

- Use the **Enhanced** USB serial port for CAT, and **PTT method** `CAT` —
  the Standard port carries the RTS/DTR key lines and sdroxide does not use
  it.
- **CW memory 1 is scratch space:** sending CW from the panel overwrites
  whatever was stored in it (Yaesu has no streaming keying command). The
  FT-710's inverted playback command is handled automatically via `ID;`.
- On an FTDX3000 or FTDX5000 with the tuner in line, the rig only answers the
  SWR read when its **own front-panel meter is already set to SWR** — set it
  there or the meter sits at the bottom of the scale.
- Transmit power is watts with no way to ask the maximum, so the Drive slider
  is scaled against 100 W — low, never high, on bigger rigs.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

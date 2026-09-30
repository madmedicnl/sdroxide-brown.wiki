# 15.11 SunSDR / ExpertSDR3 / Thetis (TCI)

All in [§6.2.4](Section-6-2-radio-choosing-and-configuring-the-rig#624-tci-network-expertsdr3-and-thetis):

- Enable **TCI** in the SDR software first; the default `127.0.0.1:50001` is
  ExpertSDR3's listener.
- A SunSDR2DX serves two radio tabs from one connection: a second radio at
  the same address on **RX2**. The transmitter belongs to the RX1 radio, and
  the I/Q rate to whichever radio connects first.
- A Drive level set in ExpertSDR3 or at the radio is adopted at connect, not
  overwritten.
- Running sdroxide's own [TCI server](Section-6-9-servers-letting-other-programs-drive-the-radio#682-built-in-tci-server) on the same
  machine: port 50001 is likely already taken by ExpertSDR3 or Thetis — pick
  another (50002).

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

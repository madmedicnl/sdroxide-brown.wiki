# 15.18 PlutoSDR (ADALM-Pluto, Pluto+, LibreSDR)

All in [§6.2.7](Section-6-2-radio-choosing-and-configuring-the-rig#627-plutosdr-adalm-pluto):

- **A Pluto is a network device even on USB** — the radio takes
  `192.168.2.1`, your computer `192.168.2.10`; the tab wants an address, not
  a serial. **Test connection** reports model, firmware, and the tuning range
  this particular board has (stock AD9363: 325 MHz–3.8 GHz; the well-known
  AD9364 firmware change: 70 MHz–6 GHz; F5OEO's
  [tezuka](https://github.com/F5OEO/tezuka_fw) firmware: 47.5 MHz–6 GHz, which
  brings 6 m and 4 m into range). The limits are read off the board, so none of
  this is a setting.
- A stock Pluto cannot go below about **2.084 Msps**; leave the analog filter
  on `auto`; the RX gain slider only works in **Manual** AGC (the AD9361 owns
  the register otherwise). TX gain is attenuation — 0 dB is full output — and
  multiplies with the Drive slider.
- **Full duplex** (the QO-100 arrangement) only works on real Ethernet — a
  LibreSDR or a Pluto behind a gigabit adapter; an over then costs twice the
  sample rate in bandwidth. A stock 1R1T Pluto also refuses RX2.
- First transmission: TX gain to minimum, into a dummy load, verify the
  signal is where the dial says. A steady carrier where modulation should be
  means the AD9361's own tone generators won — report it.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

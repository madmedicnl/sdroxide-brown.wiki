# 5.2 Reading the device list

One row per device, not per transmission: these things repeat themselves for
months, and the question is what is around you and what it is reading. Each row
shows how long ago the device was last heard, the frequency measured **from the
signal** (not the channel it was found on, so two sensors 40 kHz apart read as
two frequencies), the protocol, the device's own identity, the signal strength,
how many frames have been accepted from it, and the readings.

- The **×N** count is worth attention. A device heard once is a checksum that
  happened to pass; one heard fifty times is really there.
- **Click a row** to tune the receiver to that device, so you can watch it on the
  waterfall.
- Devices are also labelled directly on the waterfall, in green, at the frequency
  they were heard on. Those labels do not fade: a sensor that has gone quiet for
  a minute is still where it was, and the window's age column is where "how long
  ago" is answered.
- The **bursts / decoded** line under the channel list is the honest measure of
  what is happening. Many bursts and no decodes means the band is busy with
  devices SDRoxide cannot read yet — which around 868 MHz it usually is.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

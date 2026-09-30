# 6.12 Profiles: saved station setups

A profile is a named snapshot you take on purpose — *contest*, *DX*, *nets*, a
band plan — of how the station is set up, and **Apply** puts all of it back in
one click. Type a name on the **Profiles** tab and press **Save**; the list below
has **Apply** and **✕** (delete) for each saved one. Saving under a name that
already exists replaces it (names are matched without regard to case).

What a profile holds:

- **The dials** — both VFOs, which one is in use, and the mode on each. A
  profile saved on VFO B comes back on VFO B, and a radio with a pair of VFOs of
  its own is told which one before it is retuned.
- **The receiver and transmitter levels** — AF volume and mute, RF gain, AGC,
  squelch, noise reduction, binaural, drive, tune drive, mic gain, CESSB and the
  transmit EQ, and the repeater settings.
- **The antennas and gain stages**, including the antenna kept per band — applied
  the same way a restart restores them, so a port or a stage the radio does not
  have is skipped rather than refused.
- **The digital identity and messages** — callsign, grid, the message templates
  and CW message buttons, and the rest of the digital-mode settings. Three things
  stay as the station has them, because they follow the band and the mode rather
  than a way of working: the transmit audio offset per band, the transmit level
  per mode, and the contest serial number.
- **The band stacks** — the frequency, mode and filter each band button brings
  back ([2.4](Section-2-4-bands-and-modes#24-bands-and-modes)), replaced wholesale, so the bands
  recall this setup's own frequencies.

What it deliberately leaves out is the hardware: the interface, the sound devices
and the converters are properties of a radio, not of a way of working it, so a
profile follows you across the rig you always sit at rather than dragging
yesterday's sound card behind it. Applying one retunes rather than reopens
anything.

**Apply** is refused while the station is on the air — by any route, including a
rig keyed at its own microphone — since it moves the dial and the transmit setup
under the over. The callsign, messages and band stacks are station-wide, so on a
station with several radios applying a profile on one changes them for all of
them, as editing them does.

Profiles are kept in `profiles.json` on the machine the radio engine runs on
([§13](Section-13-configuration-files#13-configuration-files)), shared by every radio of the station, and a
remote or browser client sees, saves and applies the same list.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

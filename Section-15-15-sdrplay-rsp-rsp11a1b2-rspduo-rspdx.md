# 15.15 SDRplay RSP (RSP1/1A/1B/2, RSPduo, RSPdx)

All in [§6.2.8](Section-6-2-radio-choosing-and-configuring-the-rig#628-sdrplay-rsp-usb):

- Needs the **vendor API v3.x** and its background service
  (`sudo systemctl enable --now sdrplay` on Linux); `sdroxide --probe` names
  the missing piece.
- The controls are the RSP's own units: **IF gain reduction** runs backwards
  (20 dB is maximum gain, 59 minimum — or 0 with **Extended IF range** on,
  which opens the last 20 dB the hardware has) and **LNA state 0 is maximum**
  — the default of 4 exists because full front-end gain on a real antenna
  overloads the ADC. How many LNA states there are belongs to the *band*, so
  the slider's range moves with the dial.
- **The S-meter is referred to the antenna.** Alone among the front ends here,
  an RSP reports what its own gain currently is, and sdroxide takes that off
  the measurement — so the reading is a fact about the aerial rather than
  about the gain, and it holds still while the hardware AGC (on by default)
  moves the gain underneath it. Two consequences: the numbers are tens of dB
  lower than an RSP showed before, being the level at the socket rather than
  at the converter; and `cal_offset_db` set for an RSP before this wants
  setting again ([2.9](Section-2-9-the-s-meter#29-the-s-meter)).
- An **RSPduo** runs one tuner at a time, chosen at open — or **both**, either
  combined (diversity and QRM suppression, whose controls are the **DIV** box
  on the main strip) or as two radios on their own frequencies, HF in one tab
  and VHF in another. Both arrangements fix the ADC clock and cap the span at
  2 Msps, and neither is yet verified against the hardware. Two radios on one
  board both need **Run both tuners** set, because whichever opens it first is
  what puts it in that mode. Master/slave mode, sharing the receiver with
  another application, is not supported.
- **HDR mode**, the RSPdx / RSPdx R2's path below 2 MHz, **does not work yet** —
  switching it on silences the receiver on the one RSPdx it has been tried
  against. The controls are there, and the mode's fixed centres and filter are
  described in [6.2.8](Section-6-2-radio-choosing-and-configuring-the-rig#628-sdrplay-rsp-usb); the fault is not.
- Above 6.048 Msps the ADC trades bit depth for speed — worth knowing before
  picking 10 Msps for weak-signal work.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

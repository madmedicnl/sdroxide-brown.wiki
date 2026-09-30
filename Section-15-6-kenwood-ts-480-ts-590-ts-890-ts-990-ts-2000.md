# 15.6 Kenwood (TS-480, TS-590, TS-890, TS-990, TS-2000)

All in [§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio) and
[§14](Section-14-troubleshooting#14-troubleshooting):

- Get the **CAT family** right: a Kenwood driven as a Yaesu rejects every
  retune and **keys up without unkeying** (`TX0;` is a transmit command here).
- **Send command** must match the generation: `TS-590 style (TX1;)` for a
  TS-590S/SG, TS-890 or TS-990 — wrongly left on TS-2000 style they key and
  transmit *silence* — and `TS-2000 style (TX;)` for a TS-480, TS-570, TS-870
  or TS-2000, which transmits on the **sub-band** under `TX1;`.
- Take the rig off VFO B and out of memory mode: sdroxide selects and tunes
  **VFO A**, and a rig parked elsewhere answers every read and ignores every
  retune.
- S-meter and SWR scales are carried for the TS-480, TS-590S/SG, TS-890S,
  TS-990S and TS-2000. On any other model the S-meter reads on a generic line
  and the SWR stays blank — the log line `Kenwood CAT: rig reports model ID …`
  is what to report to get yours added.
- **CW:** break-in (`VX`) is only asserted once the rig reports CW, because
  the same command is the VOX switch in every other mode — keying CW with
  **Mode control** `Radio controlled` means turning break-in on at the radio
  yourself. Text keying streams `KY` and leaves your stored keyer messages
  alone.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

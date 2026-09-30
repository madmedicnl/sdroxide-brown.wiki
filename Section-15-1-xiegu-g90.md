# 15.1 Xiegu G90

- Configured under [CAT radios](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio):
  **CAT family** `Xiegu`, **Radio ID** the rig's CI-V address, **Sound format**
  `Demod audio` for the audio arriving through a DE-19 or any USB audio
  interface.
- **Digital modes:** set **Digimode mode** to `Radio controlled` and park the
  rig in its **U-D** position yourself. U-D cannot be selected over CI-V, and
  the G90's other modes take transmit audio from the microphone rather than
  the interface — commanded into plain USB it keys up and transmits the room,
  or nothing.
- **Transmit meter:** SWR and ALC only. The G90 answers the power-output meter
  read with a number that is not on Icom's scale — full power at 10 % drive —
  so sdroxide does not ask for it (issue #430).
- **CW:** set **CW keying** to `Sound card (MCW)`. The `Rig keyer (CAT)` route
  keys the G90 with **no power out** — sdroxide cannot drive its keyer. With
  MCW, sdroxide keeps the rig on the Digimode-mode sideband (with the recipe
  above: leaves it in U-D), the keyed tone goes out at dial + pitch, and a
  clicked station is answered on its own frequency.
- **Listening with no control cable:** the G90's I/Q output works on its own —
  pick **Sound format** `IQ (stereo)` and leave the CAT settings alone. With
  nothing answering on the control port sdroxide tunes inside the span the
  rig is sending rather than trying to move its dial; set the band on the
  radio and type its dial frequency in once to line the labels up. See
  [6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio).
- An over keyed at the rig's own mic is noticed — the family answers the Icom
  `1C 00` PTT read.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 15.3 Icom over USB (IC-7300 and family)

All in [§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio):

- Pick your **Radio model**. It fills in the transceiver's CI-V address (every
  model ships with a different one, and a frame to the wrong address is
  silently ignored) and enables the DATA-mode command — without which a
  digital over goes out through the **microphone input**, speech processor and
  SSB transmit filter included. `Other` for an unlisted radio; the IC-7000 is
  listed but selects its data input at the radio.
- **PTT method** `CAT`. `DTR`/`RTS` only key if the radio's **USB SEND**
  setting is assigned to that line, and an IC-7300 ships with it off.
- **CI-V Transceive** on in the radio's menu is welcome: sdroxide notices the
  broadcasts and stands its dial poll down on its own.
- A panadapter no wider than one station is the rig's demodulated audio, which
  is all **Demod audio** can ever show. Turn on **Show the radio's spectrum
  scope** to draw the radio's own sweep instead — it needs **CI-V USB Baud
  Rate** `115200` and **CI-V USB Port** `Unlink from [REMOTE]` on the radio,
  and the matching baud in sdroxide. See
  [§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio).
- Received audio breaking up is usually the **Poll rate**, not the DSP: a
  modern Icom is a USB hub with the CI-V bridge and the audio codec behind it,
  and every control frame steals bus time. Turn the poll down. The scope
  stream above is the same trade several times over — if the audio breaks up
  with it on, the scope is the first thing to try switching off.
- **CW:** an Icom sends a message given to it by a computer only while
  `[TRANSMIT]` is on, an external TX switch is closed, or **break-in** is on.
  sdroxide turns semi break-in on (`16 47`) with every message, since the first
  two are things you cannot reach from another room — but it never turns a full
  break-in *down*: the setting is read once when the link opens, so a rig you
  run in QSK stays in QSK. The radio is left in break-in when the message is
  done, the same way it is on Yaesu and Kenwood.
- Two Icoms are two of the same USB codec under one name — the device list
  tags the second (`[#a3f1]`-style) so they can be told apart.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

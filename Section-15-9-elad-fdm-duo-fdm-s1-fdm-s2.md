# 15.9 ELAD FDM-DUO / FDM-S1 / FDM-S2

All in [§6.2.16](Section-6-2-radio-choosing-and-configuring-the-rig#6216-elad-fdm-duo--fdm-s-usb):

- A DUO's rear panel is **three USB devices** — RX (wideband I/Q), CAT
  (FTDI serial) and USB Audio (transmit in) — and the one ELAD interface
  drives all three. With only the CAT cable connected, the CAT-family route in
  [§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio) works instead, without
  the wideband panadapter.
- **An FDM-S1 or FDM-S2 that opens perfectly and shows nothing** has an
  unloaded FPGA. Everything reports "ok" because the USB bridge runs from an
  EEPROM; the down-converter behind it does not exist until an image is loaded.
  Put ELAD's `elad-firmware` in `/usr/local/bin` and sdroxide loads it at every
  open — which is also how the sample rate is chosen on those two models,
  because each rate is a different image.
- **On an FDM-DUO the sample rate cannot be commanded.** The radio sits at
  whatever it powered up in (192 kHz on a fresh one) or whatever FDM-SW2 last
  left it in; set sdroxide to match, and let its measured-throughput notice name
  the rate if unsure. 6144 kHz halves the sample width — a wrong guess there is
  noise.
- **Baud** matches menu 70 `CAT BAUD` (ships at 38400); **Transmit input**
  asserts menu 32 `TX IN` — `USB audio` is what makes transmit work, and a
  radio left on Microphone transmits the room with nothing on screen to say
  so.
- **CW:** there is no text keyer — use the radio's own key or paddle, or
  menu 37 `CW IN` = `Key+DTR` with the CAT cable's DTR line as a straight
  key, or `Sound card (MCW)`.
- Linux needs the packaged udev rule; Windows needs the receive interface on
  WinUSB via Zadig (which hides it from FDM-SW2 until the driver is put
  back).

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

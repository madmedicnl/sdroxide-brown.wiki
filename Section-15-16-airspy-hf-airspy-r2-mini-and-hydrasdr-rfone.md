# 15.16 Airspy HF+, Airspy R2 / Mini and HydraSDR RFOne

Two different receivers, plus a fork of the second: different silicon, USB ids,
protocols, and udev rules — [§6.2.9](Section-6-2-radio-choosing-and-configuring-the-rig#629-airspy-hf-usb),
[§6.2.13](Section-6-2-radio-choosing-and-configuring-the-rig#6213-airspy-r2--mini-usb) and
[§6.2.18](Section-6-2-radio-choosing-and-configuring-the-rig#6218-hydrasdr-rfone-usb) respectively; no interface here
substitutes for another.

- **HF+ (Dual/Discovery/Ranger):** calibration is in parts per *billion*, and
  nothing is ever written to the receiver's flash. The synthesiser tunes in
  whole kHz with a fine-tuning oscillator doing the rest — below 180 kHz
  (zero-IF) the oscillator does *all* the tuning, which is how it reaches
  VLF. Leave **Host DSP** on.
- **R2 / Mini:** a real-ADC receiver, so the DC offset lands at the *edge* of
  the span, not the centre. Gain is a step (0–21) along the Linearity or
  Sensitivity curve, not a dB figure. An R2 offers 10 and 2.5 Msps, a Mini 6
  and 3 — the same USB id otherwise.
- **HydraSDR RFOne:** the same real-ADC arrangement and the same two gain
  curves — it is a fork of the R2's firmware — but **not interchangeable with
  it**: the RFOne takes an eight-byte tuning command where the Airspy takes
  four. Pick the wrong interface and sdroxide names the right one rather than
  tuning somewhere you did not ask for. Three RF sockets (**ANT**, with the bias
  tee, plus **CABLE1** and **CABLE2** without), and seven sample rates of which
  the receiver only reports three — the other four are in its firmware's
  alternate table, marked as such in the menu, and fall back to a listed rate if
  a build turns out not to carry them. Production boards are `38af:0001`;
  prototypes share the Airspy's `1d50:60a1`.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 15.4 Icom over LAN (IC-705, IC-7300MK2, IC-7610, IC-7760, IC-7851, IC-9700, IC-905)

All in [§6.2.10](Section-6-2-radio-choosing-and-configuring-the-rig#6210-icom-lan-network-radios):

- Three radio-side settings under **MENU » SET** first: **Network Control**
  = ON, a **Network User1/User2** name and password (the same pair goes in
  sdroxide), and **Connectors > MOD Input**: `DATA OFF MOD` and `DATA MOD` =
  `LAN` (`WLAN` on an IC-705). sdroxide writes the third one for you on every
  transceiver named above; on a model whose menu numbering it does not know it
  says so and leaves the menu alone. What it writes there it puts back when the
  session ends, so a rig used standalone afterwards still hears its own
  microphone (issue #252).
- No discovery — read the IP off the radio's **Network** screen. Port 50001
  unless changed there.
- **No Icom outputs I/Q over the network.** The full-band view is the radio's
  own scope; the panadapter on AF is the demodulated audio, on the 12 kHz IF
  (which needs the **48000 Hz** audio rate) about ±12 kHz around the dial.
- **CW keying** `Sound card (MCW)` keeps the radio in plain USB, the same
  mode the digital modes ride here. `Rig keyer (CAT)` hands the text to the
  radio's own keyer, and turns semi break-in on first for the same reason as
  over USB above: without it the radio takes the message and transmits nothing,
  and there is no `[TRANSMIT]` key to press over a network (issue #282).

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

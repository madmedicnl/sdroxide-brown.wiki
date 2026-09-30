# 3.3 PSK31 and RTTY

Choose **PSK** or **RTTY** from the DIGITAL row of the Band/Mode popup. As with
FT8/FT4/FT2 the panadapter switches to a zoomed sub-band waterfall, but the lower
panel is a live **messaging area** instead of a QSO sequencer.

![The PSK/RTTY messaging panel](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/rtty.jpg)

**Receiving:**

- Decoded text streams into the receive window as signals are copied.
- Tune exactly onto a signal with the **−/+** buttons (±10 Hz) — or click its
  skimmer label (see [Skimmers](Section-4-skimmers#4-skimmers)). In RTTY, two amber
  lines on the waterfall mark the expected mark/space tones to tune between.
- **In PSK the cursor moves to the signal; in RTTY the signal moves to the
  cursor.** Click the waterfall in PSK (or Olivia, THOR, FSQ, Hell) and the tone
  offset follows your pointer, which is how you work several stations inside one
  passband. RTTY does not work that way: its tones are standardised at 2125 and
  2295 Hz, that is where everyone else's receiver expects them and where a
  transmit filter passes them cleanly, so a click **tunes the dial** until the
  signal lands on the pair instead of dragging the pair onto the signal — just
  as CW does ([2.14](Section-2-14-cw-decoding-and-keyboard-sending#214-cw-decoding-and-keyboard-sending)). The **−/+**
  buttons still move the tones if you want them somewhere else.
- **The MHz figure beside the offset is the frequency you are working**, and the
  one to log and to give on the air. The big readout at the top of the window is
  the *dial*, which in RTTY sits a whole tone pair — about 2.2 kHz — below the
  signal.
- The **SQL** slider in the panel header is a decode squelch: raise it until the
  window stops filling with garbage when no signal is present, lower it (to the
  left) to copy weaker signals. It applies to every keyboard mode
  (PSK/RTTY/Olivia/THOR/FSQ).
- **CLEAR RX** in the panel header empties the receive window. Nothing that is
  on the air stops and the decoder keeps copying — it only tears off the page,
  which is what you want before answering a CQ on a frequency you have been
  monitoring for an hour. Every mode that copies text has this button, and it is
  never the same one as the **CLEAR** below the transmit box (that one stops
  what you are *sending*).

**Transmitting (type-ahead):**

- Type your reply in the transmit box and press **TX** to key up. Text is sent as
  you type; characters that have already gone out turn **green**, so you can
  watch the transmission catch up when you pause.
- **CALL CQ** loads a CQ macro and starts sending it; **CLEAR** empties the
  buffer and stops; pressing **TX** again unkeys.
- **MSG** opens the message editor: up to ten buttons of your own text — working
  conditions, the weather, a standard reply — each sending its whole line in one
  press, with **F1–F9** for the first nine. It is the same control the CW panel
  carries, on a list of its own, and it is saved with the station's
  configuration ([2.14](Section-2-14-cw-decoding-and-keyboard-sending#214-cw-decoding-and-keyboard-sending)).
- **SEND ON RETURN** changes that to a line at a time: nothing leaves the box
  until you press **Return**, and then the whole line goes out and the over
  starts on its own. Type at your own pace, read it back, correct it, and commit
  it when it says what you meant — nothing half-typed is ever on the air.
  Shift+Return breaks a line without sending it, and **TX** commits the box the
  same way Return does. **The over ends with the line**: transmit releases once
  the text has gone out, instead of holding the carrier up with idle reversals
  while you compose the next one. Pressing **TX** over an empty box still holds
  the channel, if that is what you want. The setting is shared with Olivia,
  THOR, Hellschreiber and CW ([2.14](Section-2-14-cw-decoding-and-keyboard-sending#214-cw-decoding-and-keyboard-sending)),
  where it earns its keep for a second reason.

**Settings (PSK/RTTY setup dialog):**

- **PSK** is BPSK31 — differential BPSK with the standard varicode alphabet.
- **RTTY** defaults to 45.45 baud, 170 Hz shift, Baudot (ITA2), on the standard
  2125/2295 Hz tone pair. **Shift** (170 / 425 / 850 Hz) and **Baud**
  (45 / 50 / 75) are selectable; a wider shift keeps the same centre and spreads
  about it.
- Your callsign and grid (shared with the FT8/FT4/FT2 setup) fill the CQ macro.

**Skimmers:** the PSK and RTTY skimmers (see [Skimmers](Section-4-skimmers#4-skimmers)) label
signals across each band's PSK/RTTY calling sub-bands. Clicking a label from any
mode switches to PSK or RTTY, tunes onto the signal, and opens this panel — onto
the standard tone pair in RTTY, so the offset you land on is the one you will
transmit. A label already in that mode leaves your own offset alone.

**On VHF and UHF, use RTTY-FM instead.** Some national societies still send
their weekly bulletin as RTTY on a 2 m FM channel, and that is not the same
signal as RTTY on a sideband — the tone pair modulates an FM carrier rather than
riding on one edge of a passband. **RTTY-FM** is on the DIGITAL row beside RTTY.

Everything about the modem is the same: the same Baudot alphabet, the same
2125/2295 Hz tone pair, the same shift, baud and **Reverse** controls and the
same panel. What differs is the radio and the frequency:

- A CAT-controlled rig is put in **FM data** (PKTFM / FM-D) rather than in USB.
- The **dial is the channel**, not the foot of a passband, so nothing is offset
  from it — a contact is logged on the frequency you tuned, where an HF RTTY
  contact is logged 2.2 kHz above it.
- The passband is an FM channel's, ±8 kHz, selectable 8k / 16k.
- The transmit level is **deviation** and comes from the FM half of the digital
  transmit level ([2.10](Section-2-10-transmit#210-transmit)), which is the same rail VHF
  packet and APRS use.

Its band buttons are the FM **calling** channels — 50.150, 145.500 and 433.500 —
because RTTY on FM has no worldwide convention at all: where it is still used the
frequency comes from the society running the bulletin. Tune the real one and
store it in a memory.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

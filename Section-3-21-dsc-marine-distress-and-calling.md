# 3.21 DSC (marine distress and calling)

Choose **DSC** from the DIGITAL row. Digital Selective Calling is the marine
system behind every GMDSS distress alert: a short digital burst that carries
an identity and, on a distress call, what is wrong and where. It is the one
marine emergency channel a listener can decode, and the reason this mode is
here at all.

**Receive only, and deliberately.** DSC is distress and safety traffic. An
amateur putting a false alert on the channel is not making a mode choice but
a hoax, so the panel has no transmit half and no callsign to set.

**The channels.** The signal is 1200-baud FFSK — mark 1300 Hz, space
2100 Hz — on marine VHF **channel 70** (156.525 MHz) and the MF/HF distress
channels **2187.5**, **4207.5**, **6312**, **8414.5**, **12577** and
**16804.5 kHz**. The chips in the panel tune to each. As with NAVTEX the
quoted frequency is the *centre* of the two tones, so the dial sits 1.7 kHz
below it and the readout still says where the signal is.

The MF/HF channels are the ones a shortwave listener reaches; in Europe
**2187.5 kHz** is the busiest overnight. DSC is sporadic — a burst is a
second or two and the channel is silent between them — so leave it on a
channel and wait.

**What you see.** Two panes, as NAVTEX has:

- **MESSAGES** — one entry per sequence, newest first: the time received, the
  format (DISTRESS, ALL SHIPS, INDIVIDUAL, …), the calling MMSI and, on a
  distress alert, the nature. A row with a yellow heading is a **marginal**
  decode: a character failed its BCH check, so the fields shown may be wrong.
  It is listed rather than dropped, which is the only honest thing to do with
  a distress alert that arrived imperfectly.
- **READING** — the sequence selected, or the newest. Every field the parser
  recovered: format, category, MMSI, the distress nature, position and time,
  and the raw seven-bit symbol run, which is what to look at when a decode is
  marginal.

**An MMSI** is the vessel or coast station's nine-digit identity, the same
number that appears on a marine radio's display. A distress alert carries no
target — the address *is* the sender's own ID — so the reading pane shows
**Caller MMSI** and leaves the target out.

**The position and time** on a distress alert are the sender's claim, not the
receiver's: a station that did not know where it was sends the all-nines
"unknown" sentinel and the pane says *not stated*. The time the pane shows at
the top of the reading is when *sdroxide* decoded it, which is the figure to
compare the sender's against.

**Nothing to set.** There is no tone reversal control, unlike NAVTEX: the
detector reads both tone senses and the framer locks to whichever it sees.
The tones and the baud are fixed by ITU-R M.493.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

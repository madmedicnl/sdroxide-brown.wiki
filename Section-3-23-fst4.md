# 3.23 FST4

Choose **FST4** from the DIGITAL row. FST4 is the slow weak-signal mode of the
same WSJT family, built for the paths where JT65 and FT8 run out: EME
(moonbounce), troposcatter, and LF/MF propagation experiments. It is even
slower than JT65 and digs correspondingly deeper.

**The period is the setting.** FST4 runs on a T/R period of **15, 30, 60, 120
or 300 seconds**, chosen by the chip row at the top of the panel. The period
is the whole trade: a short one is a fast terrestrial signal, a long one is
tens of dB under the noise for a moonbounce path that takes a quarter of an
hour to exchange a callsign. **60 seconds is the band convention** and the
default. Both ends of a contact have to agree on it, so check what the other
station is running before choosing.

**What you see.** The same **DECODES** list as JT65/JT9 — time, SNR, audio
offset, and the decoded `<to> <from> <grid|report>`. FST4 carries the same
77-bit message as FT8 and JT65, so a decode reads the same way.

**One slot at a time, and a long one.** The decoder holds the whole slot and
decodes it on a worker thread — an FST4-300 scan is tens of seconds of work
over a five-minute slot — so on the longer periods expect the list to fill in
well after the period ends, and a slot to be skipped rather than queued if
the machine cannot keep up.

**Receive only.** As with JT65/JT9, transmit is not wired in this build: an
FST4 contact is a precisely-timed, minutes-long handshake and the panel
decodes rather than sequences.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

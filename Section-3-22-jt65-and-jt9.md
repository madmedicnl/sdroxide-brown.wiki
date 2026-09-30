# 3.22 JT65 and JT9

Choose **JT65** or **JT9** from the DIGITAL row. These are the two classic
weak-signal modes from the WSJT family: JT65 is the EME (moonbounce) mode,
and JT9 is its narrower, slower sibling for the weakest signals on HF. Both
carry a short message — a callsign, another callsign, and a locator or a
report — in a **60-second slot**, and both are decoded here rather than
sequenced, so this build is **receive only** for them.

**Where they are.** JT65 and JT9 are HF and low-VHF modes. JT65 is used on
6 m and up for moonbounce and on HF for weak-signal work; JT9 is HF. Tune the
dial to the band and leave the audio cursor where the signals are — a JT
signal is tiny, 16 Hz wide for JT9 and about 180 Hz for JT65, and the panel's
decoder searches the whole audio passband for it.

**What you see.** One pane, the **DECODES** list, newest first, exactly the
list FT8 and FT4 use: the time, the SNR, the audio offset, and the decoded
`<to> <from> <grid|report>`. There is no QSO pane and no transmit half — see
below.

**One slot at a time.** Both modes keep the clock the other slotted modes do:
the slot begins on the minute, and a decode arrives a few seconds after the
slot ends. The decoder runs on its own thread, because a JT65 scan over a
minute of audio is seconds of work — so the list fills in shortly after each
minute rather than instantly, and a slot is skipped rather than queued if the
machine cannot keep up.

**No checksum, so a decode is a claim.** Unlike FT8 and FT4, the 72-bit JT
message carries no CRC — the error correction is a Reed–Solomon code (JT65)
or a convolutional one (JT9), and either can converge on a well-formed
message that was never sent when the band is empty or the signal is deep in
the noise. The decoder orders what it finds by the strength of the sync and
keeps the strongest few. On a real signal the true message is the strong one;
on a dead band, do not read a lone weak row as a station.

**Receive only.** Transmit is not wired in this build. A JT65 exchange is a
minutes-long, precisely-timed handshake, and getting the sequencing wrong on
the air is worse than not offering it — so the panel decodes and the operator
copies. The modes will gain a sequencer when it can be done properly.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

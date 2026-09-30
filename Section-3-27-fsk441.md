# 3.27 FSK441

Choose **FSK441** from the DIGITAL row. FSK441 is the **original meteor-scatter
mode** — MSK144's older sibling — and it works the same way: the signal bounces
off the brief ionised trail a meteor leaves about 100 km up, which lasts from a
few milliseconds to a few hundred. It is the classic way to work 6 m and 2 m
"meteor scatter", and it carries plain text rather than the 77-bit message the
newer modes use.

**Where it is.** 6 m and 2 m, on the meteor-scatter calling frequencies — for
example **50.260 MHz** on 6 m and **144.200 MHz** on 2 m. The four tones sit
882–2205 Hz above the dial; leave the audio cursor alone, because the decoder
searches the whole passband.

**What you see.** The same **DECODES** list as MSK144 and the JT modes. The
**DT** is not an offset from a frame start — FSK441 has no fixed frame position
— but **how far into the period** the meteor burst was found, so a row at 6.4 s
is a ping that arrived 6.4 seconds after the period began. The message is free
text: a callsign pair and a report or grid (`W1ABC W9XYZ FN42`), or one of the
**single-tone shorthand** messages `R26`, `R27`, `RRR` and `73`, which are sent
as a pure carrier and are far easier to catch than text.

**The period is the setting.** FSK441 runs on a T/R period of **15 or 30
seconds** — 30 is the band convention — and the chip row picks it. An operator
transmits the message over and over through the whole period, so whenever a
meteor trail appears it catches part of one. The decoder scans the whole period
for those captures; there is no slot-aligned decode the way FT8 has, and a
whole period may pass with nothing.

**Transmitting.** FSK441 is worked by sending the message over and over: you
hold transmit and the message repeats for the length of the over, so a meteor's
brief trail catches whatever part of it is passing. The **TX** row under the
decode list is a single line — type the message (`W1ABC W9XYZ FN42`, or one of
the shorthand words `R26`/`R27`/`RRR`/`73`) and press **TX**; **CALL CQ** fills
the box with a CQ and starts it. A shorthand word on its own is sent as its
single tone rather than spelled out, which is how the mode works those replies.
The message loops until you unkey, with a space sent between repeats so one
pass' last word does not run into the next one's first, and unkeying ends the
over — the loop does not run on. A key with an empty box is refused and says so
rather than arming a transmitter that would sit on an empty carrier. There is
no automatic sequencing and no station being called: a meteor-scatter contact is
arranged by ear and by the shorthand, which is what the mode has always been.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 3.24 MSK144

Choose **MSK144** from the DIGITAL row. MSK144 is the **meteor-scatter** mode:
it works by bouncing a signal off the brief, random ionised trail a meteor
leaves in the upper atmosphere, which exists for a fraction of a second to a
few seconds at a time. It is the standard way to work 6 m and 2 m "meteor
scatter" contacts, and it is fast for a weak-signal mode — a complete exchange
can be done in a minute when the meteors cooperate, which is why it carries
the same short 77-bit message as FT8.

**Where it is.** 6 m and 2 m, on the meteor-scatter calling frequencies — for
example **50.260 MHz** on 6 m and **144.200 MHz** on 2 m. Tune the dial there
and leave the audio cursor alone: the decoder searches the whole audio
passband.

**What you see.** The same **DECODES** list as JT65/JT9 and FST4. One column
reads differently from those modes: the **DT** is not an offset from a frame
start — MSK144 has no fixed frame position — but **how far into the 15-second
period** the meteor burst was found, so a row at 6.4 s is a ping that arrived
6.4 seconds after the period began.

**How the period works.** MSK144 runs on a **15-second T/R period**, and an
operator transmits *continuously* through it: the 72 ms frame repeats back to
back, so whenever a meteor trail appears it catches part of one. The decoder
scans the whole period for those captures — there is no slot-aligned decode
the way FT8 has, and a whole period may pass with nothing.

**Receive only.** Transmit is not wired in this build, as for JT65/JT9 and
FST4. What the panel does is copy the pings that arrive.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

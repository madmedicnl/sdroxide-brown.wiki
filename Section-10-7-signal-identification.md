# 10.7 Signal identification

**SIG ID**, beside **JOBS** in the SWL LOG window, opens a guide to what is on the
dial. It reads the dial frequency, the mode and the receiver's passband, ranks a
built-in catalogue against them, and lists the candidates — what the signal is,
what it is modulated with, how wide it is, and a one-line description. The
**sigidwiki** link on a row opens the matching
[sigidwiki](https://www.sigidwiki.com/) page for a waterfall and a recording.

The ranking puts an exact mode match first, then the frequencies and bands the
signal is known on, then how close the passband is to the signal's own width. So
tuning to 14.074 in FT8 names FT8, tuning to 27.185 in AM names the channel, and
tuning to 518 kHz in NAVTEX names NAVTEX. It is a guide rather than a verdict,
and the entries under the top name are the ones it weighed against the dial.

The **Find** box searches the whole catalogue instead of the dial — "weather",
"aircraft", "meteor" — which is the way to reach a signal with no frequency to
type, and reads as a map of what is out there rather than a description of what
is playing.

The catalogue is built into SDRoxide and describes signals, not stations: around
sixty entries covering the amateur, broadcast, marine, aviation, utility, time
and satellite services the receiver knows. It carries no waterfall images or
audio samples and nothing copied from another identification database — the
**sigidwiki** link opens that content in your browser rather than redistributing
it here.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

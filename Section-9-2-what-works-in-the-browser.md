# 9.2 What works in the browser

The web client mirrors the native UI: tuning, mode and band changes, the
panadapter and waterfall, receive audio, FT8/FT4/FT2, the logbook, memories, and
meters. Microphone transmit is supported where the browser grants microphone
access — see [audio needs a secure context](Section-9-3-audio-needs-a-secure-context#93-audio-needs-a-secure-context)
below. **Settings → Radio** shows the server device's own settings panel — its
gains, its antenna ports, and everything else its interface has, read from and
written back to the `radio.json` on the machine the radio is attached to
([8.4](Section-8-4-what-to-know#84-what-to-know)) — so you can swap feedline, wind an LNA back or take
a dongle's AGC off from a phone. Which interface the server opens is reachable
from here too: the Rescan and Discover buttons enumerate the *server's* buses
and network, so you can pick another radio out of that list and press **Apply /
reconnect**. So is *how many* radios it has: the roster across the top of
Settings → Radio has the same **+** as the desktop client — which here can only
mean the station, so it names it and asks before making one — and the **×** on a
radio's button offers **Close it on** *station* to take one out again. A radio
added this way opens as another browser tab of the same page within a second,
exactly as the station's other radios do.
The [solar system 3D view](Section-7-solar-system-3d-view#7-solar-system-3d-view) works too: **☀ 3D**
opens it in a new tab, which connects to a separate read-only endpoint and so
does not consume the single control connection — though it is challenged for the
same sign-in, since it is shown your QTH and everything the station is decoding.
The same single-client and sign-in notes as
[remote operation](Section-8-remote-operation#8-remote-operation) apply, and nothing here is encrypted —
put the server behind HTTPS if it is reachable from an untrusted network.

**Files** go through the browser: every export is a download, and the logbook's
**IMPORT** and the memory channels' **CHIRP IMPORT** open the browser's own file
picker, reading a file in any encoding the native application reads. A channel
import goes to the station, which keeps the memory list. An ADIF import goes
into *this browser's* logbook, which lives in the page's local storage — not in
the station's log — and browsers cap that storage at around 5 MB per site: a
logbook of a few thousand contacts, depending on how much each one carries.
Past that the import still reports what it added, but the browser declines to
keep it, and after a reload the log is back to what it was. Keep a large log in
the native application. Exporting and importing the settings is native only.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

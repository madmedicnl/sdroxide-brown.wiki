# 2.17 Running more than one radio

SDR Oxide can run several radios at once — an HF transceiver and a VHF dongle,
a network rig at the station and an RTL-SDR on the desk, or two receivers
inside the same box. Each radio is complete and independent: its own interface,
its own tuning, mode and band, its own panadapter and waterfall, its own
receive audio, its own sub-receiver, digital modes and scanner. They appear as
**tabs**, and with a single radio configured — the way every installation
starts — the tab strip stays out of the way entirely and the window looks
exactly as it always has.

**Adding a radio.** Open **Settings → Radio**. Across the top of the tab is a
row of buttons, one per radio, ending in **+**. Press **+** and a new radio is
created and focused, with the dialog already open on its (empty) Radio tab. A
new radio deliberately starts with **no interface** — silent, rather than
grabbing the first device it finds, which is usually the device another radio
is already using. Pick its interface, configure it, press **Apply /
reconnect**, and it is on the air. From then on the same strip appears across
the top of the main window as well.

While a station somewhere else is also open in a tab
([8.2](Section-8-2-connect-a-native-remote-client#82-connect-a-native-remote-client)), the same **+** asks *where* first:
**On this computer**, or **On** that station. The two are as different as
plugging a dongle in here and plugging one in at the remote site — one radio
appears in this machine's roster, the other in that station's, where its engine
runs and where its settings are saved. A radio added on a station comes back as
a tab of its own within a second or so, with the Radio page already open on it,
exactly as a local one does. The **+** on the main window's tab strip always
means this computer; the choice lives in Settings → Radio, which is where the
two rosters are side by side.

The **+** only acts on the press when the radio is going on the computer you
are sitting at. Where it would go on a station instead — which is always the
case in the browser client ([8](Section-8-remote-operation#8-remote-operation)), since a browser has
no hardware of its own — it names the station and asks first. Creating a radio
is not something to do to somebody else's machine by accident: it opens a
configuration there and starts an engine, and everyone else connected to that
station gets a tab for it.

**Rearranging the strip.** The buttons in Settings → Radio can be **dragged**
into any order you like: pick one up, and a cyan caret shows where it will land.
The main window's tab strip follows the same order, and it is remembered between
sessions. A short drag that never really moves is still a click, so switching
radios costs exactly what it did before.

What the order does *not* change is which radio is the station's first. That one
holds the shared network services, takes the command line's settings and the
configuration paths every earlier version used, and is the one radio that cannot
be closed — wherever on the strip you put it. Connections to other stations can
be dragged about too, but they are in no roster here, so they come back at the
end of the strip next time.

**Adding somebody else's station.** A radio in a tab does not have to be
attached to this machine. **Settings → General** takes the address of an sdroxide
server and gives it a tab of its own, exactly like a local radio
([8.2](Section-8-2-connect-a-native-remote-client#82-connect-a-native-remote-client)) — the engine stays where the antenna
is, and what crosses the network is the spectrum, the audio and the commands.
Such a tab is closed from the roster like any other, which hangs up and changes
nothing on the server.

**Closing a radio that lives on a station.** Hanging up and closing a radio are
different things, so the **×** on a connection's button asks which you meant:

- **Close this tab** — hang up. The radio stays exactly where it is, and comes
  back the next time you connect to that station. This is what **×** on one of
  *this* computer's radios does straight away, without a menu.
- **Close it on** *station* — take the radio out of that station's roster. The
  same menu says what that means and you have to press again, because it
  reaches across the network.

Closing a radio on a station does what closing a local radio does here: the
roster entry goes, its configuration stays on that machine, its engine stops and
its device is released, and every client on that station — not just this one —
sees the radio leave. A station's *first* radio is never offered: it runs the
station-wide services and answers at the plain `/ws` that every client arrives
at. A station that does not allow this at all — one whose sdroxide was not
started as a server, or an older one — offers only "Close this tab".

> Radios you did not mean to create live on the **station**, not on the screen
> that made them, so closing their tabs is not enough — they are announced again
> on the next connection. **Close it on** *station* is what removes them. If you
> want to know when they appeared, the server logs each one:
> `journalctl -u sdroxide | grep "radio added to the roster"`.

**The tab strip.** Each radio gets a tab of its own, and the open one is joined
to the page below it. Click anywhere on a tab — not just its name — to switch
to that radio; the small buttons a tab carries keep their own clicks.
Everything else keeps running behind the radio you are looking at — audio keeps
playing, digital modes keep decoding, skimmers keep skimming, the scanner keeps
scanning. Besides its name, each tab carries:

- **● TX** — this radio is transmitting. Visible from every tab on purpose:
  it is the one thing worth knowing about a radio you are not looking at.
- **⚠** — this radio has a problem (typically: its device is unreachable and
  it is retrying in the background).
- **🔊 / 🔇** — mute this radio's speaker audio. Muting is *only* the speaker:
  decoding, skimming, recording and everything else continue, so a muted
  background radio still fills its FT8 list and still spots.
- **⊞** — open this radio in a split view of its own, or close the one it
  has (see below).
- **LINK** — open or close sdroxide's link to this radio (see below). The chip
  is lit while the link is open, like every other chip in the program.

Closing a radio is deliberately *not* on the strip — that lives in
**Settings → Radio**, behind a dialog rather than one stray click away.

**Putting a radio down.** A station does not always have every radio it is set
up for plugged in. Each tab carries a **LINK** switch — lit while sdroxide's
link to that radio is open, dark when it is not — and pressing it changes that.
With the link closed, the radio's interface is closed with it: no device
claimed, no CAT port held, no network rig dialled, and no reconnecting in the
background. Everything it is configured as stays exactly where it is. The tab
stays too, with its name greyed, and its whole Settings → Radio page is still
there to be read and edited. Press the switch again and the radio opens where
it left off.

It says **LINK** rather than on and off because it is *sdroxide's* switch rather
than the radio's, and the difference matters on a station with more than one rig
on it. On/off in sdroxide means one thing and one control: **PWR**, which throws
the set's own switch over the control link
([2.7](Section-2-7-receiver-controls#27-receiver-controls)). What it lets go of is this end of
the connection — the USB device, the serial CAT port, the LAN session — so
sdroxide is demonstrably no longer holding that radio: the dongle can be
unplugged, the port is free for another program, and the rig's network session
is hung up. A transceiver with a power switch of its own is not touched by it
and stays on, receiving into its own speaker; sdroxide has no way to press that
switch and, having pressed it, no way to press it back. What is guaranteed is
the transmit side: a radio that is off has no transmitter as far as sdroxide is
concerned, so nothing — not PTT, not TUNE, not a digital-mode sequence, not a
program on its built-in server — can key it until it is switched back on. That
is on top of the station-wide interlock below, which applies to every radio
that *is* switched on.

The same switch is in the roster at the top of **Settings → Radio**, which is
where the choice is easiest to see across all the radios at once — and on the
main window itself, as the **⛓ link button** above the A/B selector in the
Frequency module (at the top of the **VFO** menu on a tablet- or phone-width
layout), which switches whichever radio the pane it sits on is showing. All
three are one switch: press any of them and the others follow. There are three
because a single-radio station has neither a tab strip nor a roster switch —
the button in the Frequency module is the only one it gets — while a station
with several wants it on the strip, next to the radio it belongs to. It is
remembered: a radio switched off is still switched off after a restart, and
sdroxide never touches its device at start-up. That is what makes it the right
place to leave the rig that is boxed for the summer, or the dongle somebody has
borrowed — rather than deleting the radio and setting it up again later.

A radio that is switched off has no mute button (there is nothing coming out of
it) and shows no **⚠**: it is not reaching for a device and failing, it has been
told not to reach. Its spectrum and waterfall hold the last picture they drew
and stop scrolling — the waterfall's vertical axis is time, and rows repeated
while nothing is being received would be time that never happened. The first radio is not treated specially here — the station's
own radio can be switched off like any other, and its shared services keep
running. One tab has no switch: a receiver lent out as another radio's
panadapter, whose front end is the borrower's to hold. With a single radio the
strip stays out of the way entirely and the Settings roster offers no switch —
the Frequency module's power button is then the one place the radio is switched
off and back on.

**A radio at a station.** The switch works the same way over a connection,
from a native remote client and from the browser client alike: pressing it asks
the station to switch that radio, and what comes back is the station's answer —
so the button shows where the switch really stands, not what this screen asked
for a moment ago. Everyone connected sees it move, including whoever is sitting
at the station. This is how a headless station's radio is put down at all: with
no screen of its own, the browser is the only place its switch exists. A station
running an older sdroxide than this screen offers no switch, and none is drawn
rather than one that would be quietly ignored.

**Split view.** The **⊞** toggle gives a radio a pane of its own: toggle it
on a second radio and the main area splits into two equal columns, side by
side; a third radio makes three. Every pane carries its own copy of the
radio strip, so any pane can be switched to any radio that is not already on
screen — a radio is never shown twice, and its name is greyed out in the
other panes' strips while it is up. Keyboard shortcuts and MIDI go to one
pane at a time: the one whose open tab carries the accent outline, and clicking
anywhere in a pane moves them there. Close the split views (or their radios)
and the last pane left takes the whole window back.

**Naming.** A tab names itself after its radio's interface — *PlutoSDR*,
*TCI*, *HPSDR* — so a strip full of different hardware needs no housekeeping
to be readable. To name one yourself, use the **Name** box under the button row
in Settings → Radio; clear the box and the tab goes back to naming itself.

**The first radio is the station.** The first tab is where the shared,
station-level things live: the spot feeds (DX cluster, POTA, SOTA, PSK
Reporter, FreeDV Reporter), WSPRnet, TLE refresh and the antenna rotator all
run on it, because a station has one of each of those no matter how many
radios it has. Its configuration also lives where a single-radio installation
keeps it, so adding and removing other radios never touches it. It is the one
tab that cannot be closed. The spots it collects are shown on **every** radio's
waterfall and SPOTS list, not only its own (issue #410).

**One transmitter on the air at a time.** The radios share a station-wide
transmit interlock. Keying any radio — PTT, TUNE, a digital-mode sequence,
the voice keyer, or a program connected to one radio's built-in server —
claims it; while it is held, a key-up on any other radio is refused with a
notice naming the radio that is on the air, and nothing on the refused radio
changes state. The interlock releases on unkey.

**What is shared and what is per-radio.** Memory channels, memory folders,
band stacks, the digital-mode operator settings (callsign, grid, templates),
the saved profiles ([6.12](Section-6-12-profiles-saved-station-setups#612-profiles-saved-station-setups)), the logbook,
spots and awards belong to the operator, and are shared: save a
memory on one radio and it appears on the others. The dial, mode, filter,
session restore, scanner setup and the built-in servers (TCI, rigctld,
WSJT-X) belong to each radio. Each radio's servers have their own
configuration precisely so two radios can serve two copies of WSJT-X on two
ports — which also means an additional radio's TCI server starts *disabled*,
because the default port would collide with the first radio's; enable it and
pick a free port in [§6.8.2](Section-6-9-servers-letting-other-programs-drive-the-radio#682-built-in-tci-server).

**Background tabs.** A hidden radio's waterfall freezes — the pixels are only
drawn for the tab you are watching — and resumes with a clean gap when you
switch back; the spectrum data underneath it never stops. Keyboard shortcuts
and MIDI controls go to the focused tab only.

**Closing a radio.** The **×** beside the radio's name in **Settings →
Radio** shuts the radio down and removes it from the strip. Its configuration
directory is kept
on disk — a closed tab is not a request to destroy the configuration behind
it — but a radio added later starts fresh rather than inheriting it.

**Several receivers from one box.** Some hardware carries more than one
receiver on a single connection, and each of those receivers can be a radio
tab of its own. Configure two radios with the same address and they *share*
the connection rather than fighting over it — closing either tab leaves the
other streaming, and the transmitter belongs to the first receiver's radio:

- **TCI** — a rig with two receivers (a SunSDR2DX) serves one radio on RX1
  and another on RX2, independently tunable, from one WebSocket. See
  [§6.2.4](Section-6-2-radio-choosing-and-configuring-the-rig#624-tci-network-expertsdr3-and-thetis).
- **HPSDR Protocol 2** — the board's DDCs are independently tunable
  receivers; run one radio per DDC on different bands from one Ethernet
  connection. (Protocol 1 boards have a single receiver.) See
  [§6.2.3](Section-6-2-radio-choosing-and-configuring-the-rig#623-hpsdr-network-radios).
- **PlutoSDR** — a 2R2T-capable board (a Pluto+, or a rev. C unlocked to two
  channels) serves a second radio from its second receive chain. The AD9361's
  chains **share one local oscillator**, so this is a second *antenna* on the
  same spectrum — retune either radio and both move. See
  [§6.2.7](Section-6-2-radio-choosing-and-configuring-the-rig#627-plutosdr-adalm-pluto).

**One radio can receive for another.** A transceiver with no wideband output —
a CAT rig on a sound card — can borrow another radio's receiver and use it as
its panadapter, on the same antenna or fed from the rig's I.F. socket. The two
then behave as one radio: the spectrum, the waterfall and the sub receiver come
from the receiver, the dial, the mode and the transmitter stay with the
transceiver, and you can listen to whichever of the two you prefer. A radio that
has been lent out this way leaves the tab strip — its front end belongs to the
radio that borrowed it — and stays in the roster in Settings → Radio, marked
🔗, which is where it is configured and where the pairing is undone. See
[§6.2.15](Section-6-2-radio-choosing-and-configuring-the-rig#6215-panadapter-borrowing-another-radios-receiver).

**A server serves every radio in the roster**, each on an address of its own —
`--server` brings up the same radios the GUI would ([8.1](Section-8-1-start-the-server#81-start-the-server)).
A native client that dials such a station gets **all of its radios as tabs**,
the same as if they were plugged into this machine
([8.2](Section-8-2-connect-a-native-remote-client#82-connect-a-native-remote-client)) — one connection per radio,
made for you. That is the same mechanism that lets one screen hold this
machine's radios and somebody else's at the same time. A browser tab holds one
radio at a time and picks it with `?radio=<id>` ([9.1](Section-9-1-serve-the-web-client#91-serve-the-web-client)).

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

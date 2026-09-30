# 11. Winlink radio email

**MAIL** in the system button area opens the mailbox. Winlink is the amateur
store-and-forward email network: messages are held by a Common Message Server
(CMS) and collected when you connect, either over the internet or — eventually,
see below — over the air.

sdroxide speaks the Winlink client protocol natively: B2F/FBB forwarding, LZHUF
compression, and the secure-login challenge. There is no external program to
install and nothing to configure beyond the account.

### Setting up

An account is created the first time a callsign connects to the CMS, and its
password arrives as a service message; Winlink validates amateur licences
automatically for many countries.

Everything sdroxide needs is on **Settings → Winlink**, field by field in
[§6.8](Section-6-8-winlink-radio-email-account#68-winlink-radio-email-account): the account callsign and password, the
route (internet or radio), the gateway to call over the air, and the timer. Two
of them catch people out — the password is **case-sensitive**, and the tab has
its own **APPLY** button that has to be pressed before the account reaches the
mailbox.

> **A connection refused before it starts.** Winlink's production servers accept
> only client names registered with them. sdroxide is not registered yet, so the
> **Client name** field on that tab is what gets an operator in for now; see
> [§6.8](Section-6-8-winlink-radio-email-account#68-winlink-radio-email-account).

### Using it

The window has a folder row — **INBOX**, **OUTBOX**, **SENT**, **ARCHIVE** —
with the message count beside each, and three buttons:

- **CONNECT** runs one forwarding session: everything in the outbox goes out,
  and anything waiting comes back. It runs on its own thread, so the radio
  keeps working.
- **COMPOSE** writes a message. It is filed in the outbox and sent on the next
  session, not immediately — which is the point of a store-and-forward network.
- **LOG** shows the protocol transcript of the last session. Worth looking at
  when a session fails: it is usually the only thing that explains why.

Addresses are callsigns, or `SMTP:someone@example.org` to reach ordinary
internet email. Separate several with commas.

The mailbox lives on the machine with the radio, under
`~/.config/sdroxide-brown/winlink/`, one file per message. A remote or browser client
reads it a page at a time over the wire rather than holding a copy, so a
mailbox with attachments in it does not have to cross a phone link on connect.

### Over the air

Two routes now: the CMS over the internet, and **AX.25 packet** on the radio,
reaching the RMS Packet gateways. Pick one under **Settings → Winlink → How to
connect**. ARDOP on HF is still to come; VARA deliberately is not, being a
closed Windows binary whose licence forbids reverse engineering and for which
no open implementation of the waveform exists.

To forward over the air:

1. Put the radio in **PACKET** (VHF/UHF, FM) or **PACKET-HF** (HF, sideband).
2. Set your **station call** in the packet setup dialog — with an SSID, e.g.
   `OE3JJS-10`. Nothing transmits until this is set: an unidentified
   transmission is illegal everywhere.
3. Set the route to **Radio (packet)** and name the gateway, along with the
   speed and frequency it runs. Both are properties of that gateway rather than
   of the band, so they live with its callsign and are applied when the session
   starts. Leave the frequency at zero to keep the dial where it is and tune
   manually.
4. Press **CONNECT** in the MAIL window as usual.

While a session is running, CONNECT becomes **ABORT**. Stopping is cooperative
rather than a hard kill: the link is torn down properly and whatever mail
already arrived is still filed, so aborting a session that was halfway through
does not lose what it had. A call to a gateway that is not answering takes two
minutes to give up on its own, and ABORT takes effect in well under a second.

### Choosing a gateway

Winlink publishes its gateway list through `api.winlink.org`, which refuses
every request that does not carry an access key. sdroxide does not have one, so
**you keep your own list** — which is what a packet operator does anyway: the
two or three gateways reachable from one location are learned by trying, and
they rarely change.

Under **Settings → Winlink**, with the route set to Radio, type a gateway
callsign and press **+ ADD GATEWAY** to remember it. Each saved entry carries a
digipeater path, a frequency and a speed, and **USE** loads all of them, making
that gateway the one the next connect calls. Nothing is hidden behind the
missing API key: a typed callsign works exactly as well as a fetched one, and if
a key ever arrives the fetched entries land in the same list.

Digipeaters go in **Via**, in order, separated by spaces — usually empty, since
a gateway you can hear directly is one you should call directly.

Keeping the speed with the gateway is what makes a mixed list work. There is no
rule that derives speed from frequency — a 2 m RMS may be 1200 or 9600 — so the
only reliable source is what the gateway's owner publishes. Get it wrong in the
1200 direction and you hear the gateway answer a call it cannot understand; get
it wrong in the 9600 direction and you hear nothing at all, which is why the
session transcript records the speed each call went out at.

### Packet length and window

**Packet length** is the most a single frame carries, and **window** is how many
frames go out before waiting for an acknowledgement. Shorter frames survive a
marginal path — only the frame that was hit has to be sent again — and cost more
overhead per byte; a bigger window fills a good path and is more to resend on a
bad one. 128 and 4 are reasonable everywhere; 64 on an HF path that is fading,
256 where the path is solid.

Both apply to Winlink over the radio as well as to the terminal: they are the
link's settings, not the panel's.

### Speeds

| | Where | Notes |
|---|---|---|
| 300 baud | HF, sideband | 200 Hz shift AFSK. `PACKET-HF` runs at this speed and no other. |
| 1200 baud | VHF/UHF, FM | Bell 202. The workhorse, and what most RMS Packet gateways answer on. |
| 9600 baud | VHF/UHF, FM | G3RUH. **Needs the radio's data port** — a microphone and speaker path destroys it at both ends. That is the radio, not sdroxide. |

The modem is validated against Direwolf at all three speeds, in both
directions: sdroxide decodes audio `gen_packets` produced, and `atest` decodes
what sdroxide transmits.

### The packet panel

**MONITOR** lists every frame heard on the channel — sender, destination,
digipeater path, frame type and any text — with your own transmissions in a
different colour. `BUSY` means another station is transmitting and the modem
will not key over them. A rising **bad** count against a steady frame count is
what a marginal path looks like: frames are arriving and failing their check
sequence.
**CLEAR RX** empties the monitor and resets the bad-frame count with it — the
count is that page's own tally, and one left over from a cleared page describes
traffic that is no longer on it. A connected station stays connected.

Clicking the callsigns on a monitor line puts that station in the terminal's
connect bar, path and all. That is how you find out who is reachable: by
watching the channel, not by typing callsigns from memory.

**SETUP** opens the packet settings — the station callsign above all, plus the
speed, the TX delay, the packet length and window, the default digipeater path,
the connect text, the beacon and the KISS server. It is the only route to them,
and until a station callsign is set there **CONNECT** stays greyed out and
nothing transmits: an unidentified signal is illegal everywhere.

**TERMINAL** is the connected session — see below.

### Connecting to a node or a BBS

Type a callsign in the terminal's connect bar and press **CONNECT**. What comes
back appears in the pane above the input line; what you type goes out a line at
a time. A node or a BBS answers with its own command prompt, and from there you
are talking to its software, not to sdroxide — `H` for help and `B` to leave are
a good guess almost everywhere.

**Via** is the digipeater path, nearest hop first, separated by commas:
`OE3XLR-1,OE3XMS-1`. Leave it empty for a station you can hear directly. Most
BBSes are a hop or two away through a node, so this is usually the difference
between a call that works and one that never gets an answer — and a call through
the wrong path fails exactly like a station that is not there. Setting a
**Default via** in the packet settings fills the box in for you, because the
path to your local node is the same every time and retyping it is how a hop gets
left off.

The status row is the session in five numbers. **CALLING** means the connect is
out and unanswered; **CONNECTED** means the link is up. `n unacked` is frames
sent that the far end has not confirmed, and `retry n` is how many times we have
asked again — a retry count climbing while the unacknowledged count stays put is
what a fading path looks like from this side, and it is the warning before the
link gives up. When it does give up, the transcript says so in those words,
which is deliberately different from what it says when the far end hangs up:
"the link gave up" and "disconnected" send you looking in completely different
places.

**Up** and **Down** on the input line walk back through what you have already
sent. At 300 baud, retyping is where the typos come from.

Lines end with a carriage return, which is what every BBS and node command line
expects. Text that is not Unicode is read as Windows-1252 and sent as it — most
of this network predates UTF-8, and a two-byte sequence arrives at a BBS as two
characters of nonsense where one byte would have been the right letter.

**Extended (mod-128)** asks for a window bigger than seven frames. It is off,
and worth leaving off unless you know the far end wants it: many nodes refuse
the request with a DM, which looks exactly like a station that would not talk to
you.

### Answering calls

Switch on **Answer calls** and a station that connects to you arrives in the
same terminal pane; **Connect text** is what they are greeted with. You are then
in a conversation with whoever called — there is no mailbox here, so say so in
the connect text if nobody is watching the screen.

A station whose link is already busy refuses calls with a DM rather than
accepting them, which tells the caller to try later. That is the same rule as
everything else in this section: there is one radio, one channel and one link.

### One link at a time

The MAIL window and this pane are two ways to use one radio. Whichever asks
first gets it, and the other is told so — a Winlink session started while you
are connected is refused with the reason, and a CONNECT pressed during a Winlink
session gets a line in the transcript saying the MAIL window has the link.

**Disconnect before changing mode.** A mode change ends the session
immediately, and the DISC cannot get out: the modem needs seconds of audio that
the mode change takes away. The far end is left waiting out its own timers.

### When a call is not answered

At 300 baud a full frame takes seconds to reach the other end, so the link's
timers are worked out from the speed, the packet length and the number of hops
rather than being fixed. If a call to a station you can plainly hear is never
answered, the usual causes are, in order: the wrong digipeater path; the station
not answering calls at all; a **Packet length** the far end will not accept —
drop it to 128, or 64 on a marginal path; and **Extended** switched on against
a node that refuses it.

### Serving the modem to other software

Switch on **KISS server** in the packet setup dialog and sdroxide offers its
modem as a KISS TNC on a socket (8001 by default), the same way it already
serves TCI and rigctld. Pat, an APRS client, or the Linux AX.25 stack can then
use the radio without knowing sdroxide exists.

The KISS server and the terminal are two hosts on one radio and neither knows
about the other: a KISS client can put frames on the air under your callsign
while you are in a session, and nothing will stop it. Use one at a time.

A host's TXDELAY and persistence commands are logged and ignored — those are
your settings, and a client overriding them invisibly would be a mystery to
debug. The server runs only while the radio is in a packet mode: offering this
modem while the radio is on FT8 would be a socket that accepts frames and never
sends them.

---

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 3.17 AtCHAT NET

Choose **ATCHAT** from the DIGITAL row. AtCHAT NET is a multi-station keyboard
and file mode built out of nostalgia for the old packet-radio net: several
stations share one channel, chat both openly and directly, and pass files and
pictures around, all while the net itself works out who is in charge without
anyone touching a setting. Underneath is a 2.7 kHz COFDM waveform (BPSK/QPSK),
the same width as a DIGU/DIGL window; there is no tone offset to set — the
carriers are fixed by the waveform — and like PSK31, RTTY and the other
keyboard modes it leaves the dial exactly where you put it rather than jumping
to a convention ([3.1](Section-3-1-general-considerations#31-general-considerations)). Selecting the mode puts
the station on the air using the callsign on the General tab
([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)), the same one every other
mode reports with.

#### The net: master election and the roster

There is no separate "server" station — whichever station has been on the net
longest becomes **MASTER**, the others fall in as backups, and if the master
disappears one of them takes over without an operator doing anything. The
panel header shows your own role (**MASTER** in green, **BACKUP** in yellow)
and, once known, who the current master is. The **ROSTER** strip lists every
station heard, green while active and grey once it has aged out of the net;
clicking a callsign there opens a direct-message tab to it, the same tab row
the panel carries below.

Before a station transmits it listens: **● CARRIER** lights in the header
whenever something else is already on the channel, and a send waits behind it
rather than colliding. On the real radio that test is not a fixed threshold —
a receiver's own AGC settles well above any fixed level once it is on the air,
so the gate instead tracks the ambient noise floor and calls a hop a carrier
only when it rises well clear of it, learned in about half a second after the
station joins.

#### Joining, leaving, and the virtual channel

The join badge in the header doubles as the leave/rejoin control: **ON NET**
(green) while joined, **REJOIN** once off. Clicking it drops the link — the
roster and conversation are kept — or rejoins if you have dropped it or the
station could not start. **● TX** lights while your own frame is actually
going out.

**VIRTUAL CHANNEL**, below the header, swaps the radio for a
`channel_server`-compatible TCP loopback — useful for trying the net, or
developing against it, without keying a transmitter. Off (the default) puts
the station on the air; on, it dials the address beside the toggle
(`127.0.0.1:6000` unless changed) instead. Because nothing keys a transmitter
over the loopback, **SEND** and **SEND FILE** are available there even on a
station with no TX-capable radio configured.

#### The panel

**⚙ SETUP** opens the callsign and virtual-channel-address fields just
described. Below the header, the panel splits into a CHAT side and a FILES
side (stacked instead of side by side on a narrow window).

CHAT carries a tab row above the transcript: a permanent **CHAT** tab for the
common channel (messages to everyone), a closable tab per station you have
opened a direct message with — from the roster or by replying to one — and a
permanent **LOG** tab last, which is read-only and shows the station's own
on-air activity: master election, roster ageing, ARQ retries. An unread direct
message marks its tab with a dot. Typing in the box at the bottom and pressing
Enter (or **SEND**) sends to wherever the active tab points — everyone from
CHAT, that one station from a direct-message tab.

#### Files and images

FILES lists transfers in progress — an arrow for direction, the filename, the
peer, and a progress bar — followed by an **IMAGES** viewer with ◀ ▶ between
the pictures that have arrived, each labelled with who sent it and when.
**SEND FILE** opens a native file picker (there is no filesystem to pick from
in the browser client) and sends to whichever chat tab is active, the same way
a typed line does. Every transfer is block-CRC-ARQ: missing blocks are
requested back and resent until the file checks out, so a transfer that
survives fades and drop-outs rather than one that has to be started over.

A received file is written under a `received/` folder — created next to
wherever sdroxide was started from — named `<transfer-id>_<filename>`, so two
stations sending a file with the same name never collide.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

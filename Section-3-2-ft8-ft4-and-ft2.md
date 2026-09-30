# 3.2 FT8, FT4 and FT2

**FT8**, **FT4** and **FT2** are the automatic modes: timeslot-based, with QSO
sequencing, a world map, a transcript, and automatic logging. Choose one from
the DIGITAL row ([3.1](Section-3-1-general-considerations#31-general-considerations)) and the operating panel
appears in the lower part of the window.

Choosing one also puts the **dial** on that band's agreed frequency — 14.074,
14.080 and 14.084 on 20 m — because these are worked on one spot per band and a
receiver anywhere else decodes nothing. When it does that and when it leaves
your dial alone is in [3.1](Section-3-1-general-considerations#31-general-considerations).

The three are the same protocol at three speeds — same message format, same
error-correcting code, same panel, same logbook. Only the clock and the
bandwidth differ:

| | FT8 | FT4 | FT2 |
|---|---|---|---|
| Slot | 15 s | 7.5 s | 3.75 s |
| Transmission | 12.6 s | 5.0 s | 2.5 s |
| Tones | 8 | 4 | 4 |
| Bandwidth | 50 Hz | 83 Hz | 167 Hz |
| Decodes down to | about −21 dB | about −17 dB | about −14 dB |

**FT2** is the newest and the fastest — a complete contact takes about six
seconds, and sixteen slots go by every minute. It buys that speed with
sensitivity and with spectrum: each signal is twice as wide as an FT4 one and
needs roughly 3 dB more of it, so it is a strong-signal mode for open bands and
contests rather than a replacement for FT8. It also asks more of your clock:
with 24 ms symbols, timing that would pass unnoticed on FT8 will cost you
decodes ([3.2.3](Section-3-2-ft8-ft4-and-ft2#323-working-stations)).

![The FT8 operating panel](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/07-ft8-panel.png)

#### 3.2.1 One-time setup: your callsign and grid

Click **SETUP** in the QSO area to open the **FT8 / FT4 / FT2 Setup** window:

- **My callsign** — your call (entered in upper case).
- **My grid** — your Maidenhead grid locator (for example `FN42`).
- **TX period** — whether you call CQ in the **Even** or **Odd** time slots.
  It sets the period you *call* in. Answering somebody instead takes the slot
  opposite the one they were last heard transmitting in, whichever that is; the
  readout beside your transmit offset says which period is actually in use.
- **Auto-sequence** — advance the QSO automatically (recommended on).
- **TX watchdog / Give up after** — how long unattended transmitting may
  continue with no progress, and how many unanswered calls to one station are
  worth making. Both 0 to disable.
- **Contest** — the special operating activity, if any: **None** or
  **EU VHF Contest** (see [Contest operation](Section-3-2-ft8-ft4-and-ft2#325-contest-operation-eu-vhf)).
  **Serial** is the number the next exchange will carry.
- **DXpedition** — which side of an FT8 or FT2 pile-up you are on: **Normal**,
  **Hound**, or **Fox** (see [DXpedition mode](Section-3-2-ft8-ft4-and-ft2#324-dxpedition-mode-hound-and-fox)).
  **Fox signals** sets how many stations a Fox works at once. FT4 has no
  DXpedition layout, so the setting is ignored there.
- **Message templates** — the CQ / Grid / Report / R+Report / RR73 / 73 lines,
  using the placeholders `{MYCALL}`, `{MYGRID}`, `{DX}`, and `{REPORT}`. The
  defaults follow standard FT8 practice; you rarely need to change them.

![The FT8 / FT4 setup window](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/08-ft8-setup.png)

These settings are saved to `digi.json` (see [configuration files](Section-13-configuration-files#13-configuration-files)).

#### 3.2.2 The operating panel

Across the top is the **slot bar** — how far through the current turn the clock
is. Dim cyan while receiving, pink while you are transmitting, with a mark where
your burst stops and the turnaround begins. It fills once per slot: 15 s on FT8,
7.5 s on FT4, 3.75 s on FT2. When it reaches the end the decoder speaks and the
next transmission may start, which is why it is worth a glance on a quiet band —
an empty decode list under a bar that is still filling is a slot that has not
finished yet. WSPR and JS8 have the same bar.

The panel has two halves:

- **DECODES** (left) — a live list of decoded stations. Each row shows the SNR
  (colour-coded by strength), the audio frequency, the callsign, the country's
  flag, its continent, the grid, the distance, and the full message, with a
  **REPLY** button on the right. Where the pane is wide enough the country is
  named in full beside its flag; where it is not, hovering the row says it, and
  a narrow pane moves it to the dim tail of the message line. The country comes
  from the callsign rather than the grid, so it is there even for the decodes
  that carry no locator, and the flags are built into the program — nothing is
  fetched from the internet to draw them. CQ calls are highlighted. Decoded
  stations are also marked as boxes on the waterfall.
  The **Sort** buttons order the stations within each turn: **SNR** (strongest
  first), **Dist** (farthest first) or **Country** (A to Z by DXCC entity, which
  puts every station from the same country together). Pressing the active button
  again reverses it — the arrow on the button says which way it is running — and
  **None** returns to the order the decoder found them in. Turns stay in their
  own blocks whichever sort is chosen; only the rows inside a turn move.
  **Single list** dissolves the turn blocks: every decode goes into one list,
  newest turn first, and the Sort buttons then order the whole list at once — the
  band's strongest signals or farthest DX in one sweep, whichever turn carried
  them. The odd/even headers go with the blocks, so each row carries its slot
  time instead, coloured by the slot's parity (cyan for even, gold for odd) —
  worth a glance before replying, since a sorted list puts decodes from several
  turns ago next to fresh ones.
  A **CQ DX** call only counts as a CQ for you when you actually are DX for the
  caller — a different DXCC entity, or (when the prefix can't be resolved)
  3000 km or more away. Otherwise the row stays plain and the **CQ only** filter
  skips it, so the list isn't full of DX calls you shouldn't answer. You can
  still **REPLY** to such a station if you want to.
  A badge after the callsign says what the station would be worth against your
  log: **DXCC** (an entity you have never worked), **BAND** (worked before, but
  not on this band), **GRID** (a new grid square), **NEW** (a callsign you have
  never worked) or **DUPE** (already in the log for this band — the row fades
  back). The **New only** filter keeps just the rows that would put something new
  in the log.
  Neither filter ever hides a message addressed to your own station: a station
  calling you is not calling CQ, and may well be a dupe, but it is the one row
  in the list you owe an answer to.
  The **−** button at the right of a row mutes that station for the rest of the
  session. It is the button for the station you have had enough of — a CB
  frequency full of one machine, a pile-up calling the same station over and
  over, the net you are not working — and it is drawn for any decode that names
  a station, whether or not there is a sequencer behind the row, so a listener
  watching a busy band can use it too. Once muted, that station's **new decodes
  stop appearing anywhere**: not as rows in the list, not as dots on the map,
  not as paths on the propagation charts. It does not sound the audible alerts,
  is not read out, and is never offered to **AUTO** as one to answer. Two things
  it deliberately does *not* do: it sends nothing on the station's behalf, and
  it does not touch spotting or the online logbooks, so a station you have muted
  is still uploaded if you work it by hand.
  The list is memory only — there is no file and no saved copy, so **closing
  sdroxide brings every station back** and nothing stays hidden because of
  something pressed by accident one evening. That is also the fastest way out of
  it. Within the session there are two more: press **−** again on the same
  station's row to unmute it, or press the **N ignored · clear** chip in the
  DECODES header to unmute everyone at once. The chip only appears while
  something is muted, and hovering it lists who. Rows already on screen when
  you press **−** are dimmed and badged **MUTED** rather than vanishing —
  enough to see that the press took, and the way to change your mind. They are
  the only thing left of that station, and nothing new arrives to replace them,
  so they fade out of the list by themselves. You can still tune to a dimmed
  row and still **REPLY** to it: muting is about what interrupts you, not about
  refusing to answer.
  **Changing band empties the list**, along with the callsign boxes on the
  waterfall, the dots on the world map and any stations you had marked to work.
  A decode records the audio tone it arrived on and nothing about the dial, so
  once you have moved there is no way to tell a row heard here from one heard on
  the band you left — and those rows are not just text: clicking one sets your
  transmit frequency from it and marking one queues a call at that offset. The
  test is the band, not how far you tuned, so moving between the FT8 and FT4
  slots, or into a DXpedition window, keeps the list. A QSY made on the radio's
  own dial counts exactly as one made here. WSPR is the exception — it surveys
  several bands on purpose and its spots each carry the frequency they were
  heard on, so its list keeps building across a hop.
  **CLEAR RX** empties the list by hand, for when the band has gone quiet and
  what is on screen is a list of stations that *were* there. Nothing on the air
  stops, and the next slot starts filling it again.
  **CSV** and **ADIF** in the DECODES header save the list as it stands — the
  last 200 decodes — for a listener who has heard stations but worked none, so
  the logbook's own exports have nothing to write (issue #433). The frequency
  of each row is the dial it was heard on plus its audio tone, so a row keeps
  its frequency after a move within the band. **CSV** is one row per decode, for
  a spreadsheet. **ADIF** is one record per station heard, marked `SWL` so a
  logger — sdroxide's own **IMPORT** included — takes it as a received report
  rather than a contact, with no report sent or received; a decode that names
  no sender (free text, a hashed call not yet resolved) has no call to log and
  is left out.
  **Saving decoded text.** Every text mode's panel carries a **SAVE** chip
  beside its **CLEAR RX** (issue #533): CW and the keyboard modes write the
  receive text as it stands, and the message modes — ACARS, DSC, NAVTEX, VDL2,
  HFDL, FSQ, UVPacket, packet, JS8 and APRS — write their log, one line per
  message with the UTC time. WSPR, PI4 and the skimmer write their spot lists. The
  suggested name carries the mode, and the dialog is the same one the logbook
  and the ADIF export use, so the file lands wherever you choose. A mode with
  nothing decoded yet greys the chip rather than opening an empty file.
- **QSO** (right) — a **⇵** frequency button listing every band's agreed FT8/FT4
  frequency ([3.1](Section-3-1-general-considerations#31-general-considerations)), a world map
  (your location, the station you are working, and
  a transmit indicator — see [the world map](Section-3-2-ft8-ft4-and-ft2#the-world-map) below), a station card showing the current step
  (`Idle`, `Wait CQ`, `Calling CQ`, `Tx Grid`, `Tx Report`, `Tx R+Report`,
  `Tx RR73`, `Tx 73`, `Confirming`, `Done`), and a transcript of the exchange
  (outgoing lines in gold, incoming in green, plus the queued next message).

Beyond the everyday exchange, the decode list understands the other FT8 message
layouts: **compound and non-standard callsigns** (`DL/W1AW`, `W1AW/P`), **hashed
callsigns** (shown as `<W1AW>` once that station has been heard, and as `<...>`
until then), **free text** (13 characters, listed as `TEXT` since it names no
sender), **contest exchanges** (EU VHF, ARRL RTTY Roundup, Field Day) and
**DXpedition** messages. Transmitting works the same way round: a message that the standard
layout can't carry is sent in the layout that can, and the transcript records
what actually went on the air — addressing a compound call sends your own
callsign hashed (`DL/W1AW <AB1CD> RR73`), which drops the signal report, and
free text is cut to 13 characters.

#### The world map

The map in the QSO pane — and the one on the WSPR and APRS panels, which is the
same map — is drawn as a dot matrix over the same coastline data the 3D globe
is textured with, so a grid square lands on the same shoreline in both views.
On the ground it draws:

- **coastlines**, from a 1/23° land map — about five kilometres. The shore is
  placed *inside* a cell rather than snapped to the grid, so it stays a clean
  curve rather than a staircase however far you zoom in;
- **international borders**, which is usually the fastest way to read where a
  station is — a prefix and a country outline answer the same question;
- **rivers**, drawn brighter the bigger Natural Earth ranks each one, so the
  Amazon and the Danube read as rivers while a creek in Siberia stays a
  hairline — and only the big ones survive a whole-world view;
- **cities**, biggest first, as many as the map has room for, with their names
  where a name fits. Zooming in shrinks the view faster than it runs out of
  cities, so smaller places arrive on their own as you go in.

The borders and rivers are drawn from the **geometry** they were surveyed as,
not from a picture of it, so they are one dot wide at every zoom — a frontier
stays a hairline in the right place whether the map is showing a hemisphere or
a valley, instead of swelling into a band as you go in.

**NIGHT**, beside **PROP** above the map, shades the side of the Earth where the
Sun is down, with the twilight between as a graded band, so the grey line shows
on the map. Low bands go long and high bands close on the night side, and the
terminator itself is where DX often turns up. It follows the clock, not the
decodes, so it works with nothing heard yet; it is off by default and is the
same switch on the FT8/FT4/FT2 and WSPR maps. The shade darkens land and sea
alike, while the cities and the station marks stay on top of it at full
strength. On a light theme it is lighter, because there the station marks are
dark and would vanish into a dark night.

Drag (or one finger) to pan, wheel or pinch to zoom about the pointer, and
double-click to hand the view back to the auto-fit.

#### 3.2.3 Working stations

- **Answer a call:** click **REPLY** on a decode. sdroxide adopts that station,
  takes the time slot opposite theirs, and runs the exchange automatically. The
  slot is chosen from when that station was actually last heard transmitting —
  not from the period the clock happens to be in when you press the button — so
  answering a row from several turns ago still lands clear of them, and a
  station that keeps an unusual sequence is answered in their gap rather than on
  top of them. If they have been calling *you*, the reply opens where their
  exchange actually stands rather than at the top: somebody repeating
  `<you> <them> -19` gets your R+report back, not your grid, and the report they
  sent is already in the log entry. So a station who calls again after you
  pressed **STOP QSO** — or who called while you were busy with someone else —
  is answered with one press.
- **Losing a pile-up:** if the station you called comes back to someone else
  instead, sdroxide stops calling and holds at `Wait CQ` rather than doubling
  into their QSO. The transcript shows a pink line — *"W9XYZ is working K1ABC"* —
  so it's clear they aren't talking to you, and calling resumes automatically
  when they call CQ again (or come back to you). The hold gives up after five
  minutes. A 73 / RR73 you already owe still goes out, so a finished contact is
  never dropped unlogged.
- **Call CQ:** click **CALL CQ**. When several stations come back in the same
  slot, sdroxide picks which to work first rather than taking whichever decoded
  first: a station already worked this session goes last, among signals of
  similar strength a new DXCC entity wins, and otherwise the strongest does —
  it is the one most likely to complete. The others are listed in the transcript
  ("also calling: …") so you can work them next. An answer that isn't a grid is
  still an answer: a station that comes back with a signal report (many do, and
  one that already knows your grid always will) puts you on the answering side
  of the exchange — R+report next — instead of leaving you calling CQ over the
  top of them. A late 73 from the contact you just finished is not a caller and
  is not adopted as one.
- **Set your transmit tone:** click a decode row (or click a station box on the
  waterfall) to set your transmit audio frequency to that station's frequency.
  The audio frequency is clamped to 200–3500 Hz.
- **Pick the message yourself:** the row under the transcript holds the five
  exchange messages — **GRID**, **RPT**, **R+RPT**, **RR73**, **73**. Clicking
  one jumps the exchange to that message and the sequencer carries on from
  there, the way WSJT-X's Tx1–Tx6 buttons do. The current step is highlighted,
  and the buttons are inactive until you are working someone.
- **Send free text:** type into the field beside those buttons and press
  **SEND** (or Enter). It goes out verbatim in the next transmit slot and then
  the exchange picks up exactly where it left off — a queued line never
  completes or logs a contact in place of your 73. FT8 carries 13 characters of
  free text, so that is what the field accepts.
- **Stop:** **STOP QSO** ends the current QSO gracefully; **STOP TX** aborts the
  current transmission immediately and un-keys.
- **The list says where the band is open.** Each decode carries its continent
  in its own colour, resolved from the callsign — so which way the band is
  running is legible down the column without reading a single callsign. Hover a
  row for the rest: DXCC entity, CQ and ITU zone, grid, distance and beam
  heading from your own grid, whether the station is new or already in your log
  and on which band, who a directed CQ is aimed at, and the raw signal report,
  frequency and DT.
- **Auto TX FRQ picks where you transmit.** On by default (the button above the
  decode list, or the setup window). Answering on the frequency of the station
  you are calling looks right and isn't: they transmit in the period opposite
  yours, so their frequency says nothing about who is transmitting there when
  *you* key — and whoever is will not hear you. Instead sdroxide picks the
  quietest spot in your own transmit period, from the stations it has decoded
  there, and moves no further than it has to. While it is on, clicking a decode
  or a station label on the waterfall no longer drags your transmit frequency
  onto that station; the click just selects. It has no effect in DXpedition
  mode, where both roles have their frequencies decided for them.

  **Turning it off does not hold the frequency.** It chooses the other mover:
  with Auto off, answering a station jumps your transmit tone onto theirs. To
  pin the tone, use Hold TX below.
- **Hold TX frequency pins the transmit tone.** Off by default (the setup
  window). With it on nothing moves the tone by itself: not answering a station,
  not the call queue walking on, not calling CQ, not a click on a decode or on
  the waterfall. It overrides Auto TX FRQ, and unlike WSJT-X's Hold Tx Freq
  there is deliberately no modifier-key escape.

  It is for where **your licence is narrower than the band plan**. UK 60 m is
  the case: on a 5357 kHz dial the allocation ends at 5358.0, so the tone has to
  stay under 1000 Hz, and either automatic mover will walk out of the band
  between one over and the next.

  Two things still move it. A Hound follows the Fox that answered it — that
  frequency is the DXpedition's to give. And changing band brings back the
  offset you last set on the *new* band, because holding through a band change
  is what carries a licence-edge figure onto a band that does not want it.
- **Set the transmit offset by hand.** FT8 and FT4 have a transmit-offset
  readout above the decode list: a box to type an exact figure into, between a
  **−** / **+** pair that steps to the next round 10 Hz either side of it. The
  offset is remembered **per band**, not per station and
  not per mode, because the constraint that makes one worth remembering belongs
  to the band — and it is saved to `digi.json` as you set it. Only your own
  moves are recorded; an automatic hop is the engine's choice for one over, not
  a preference. A band with nothing stored starts at the usual 1500 Hz.
- **Queue a run of stations.** The **+** button on each decode marks that
  station to be worked; mark as many as you like in one pass over a busy slot.
  They appear in a `QUEUE` strip above the transcript, next one in green, and
  the sequencer starts each in turn as soon as it is free — after a contact
  completes, after it gives up on a station that never answers, or in place of
  a CQ nobody is answering. Click a queued call to drop it, or **CLEAR** to
  empty the queue. The transmit watchdog still stops the run: it exists to stop
  an unattended station transmitting, and the queue does not override it.
- **Directed CQs are read as directed.** `CQ DX`, `CQ EU`, `CQ JA`, `CQ POTA`,
  `CQ TEST` — sdroxide works out whether the call names you. One that does gets
  a thicker accent bar than a plain CQ; one aimed at somebody else is neither
  coloured as a CQ nor listed under **CQ only**. Continents (`EU`, `NA`, `AS`…)
  are matched against your own entity's continent, country prefixes (`JA`,
  `DL`…) against your entity, and activity calls (`POTA`, `SOTA`, `TEST`,
  `QRP`, `FD`, `WW`, `RU`…) are open to everyone. Anything it can't judge is
  shown rather than hidden. You can send one too: put it in the CQ template on
  the setup window, e.g. `CQ EU {MYCALL} {MYGRID}`.
- **The decoder knows who you are waiting for.** Once you are working someone,
  both callsigns in their next message are already known — 58 of its 77 bits.
  sdroxide hands them to the decoder as *a-priori* bits, which recovers replies
  a few dB weaker than a blind decode manages. It runs only where an ordinary
  decode has already failed and the result still has to pass its checksum, so it
  can add decodes but never invent one. Nothing to switch on.
- **Watch your clock.** The station card shows `DT` — how far your slot timing
  sits from the stations you are hearing, taken from the decodes themselves. It
  stays grey while you are inside half a second, turns amber past that and pink
  past 1.5 s. All three modes need both ends to agree where a slot begins, and a
  clock far enough out that nobody can decode you looks exactly like a dead band
  from your side, so this is the first thing to check when nobody answers. FT2
  is the strict one: its whole search window is about half a second wide, so
  half a second of clock error that FT8 would shrug off loses you the band
  entirely.
  Positive means you transmit early. The figure covers the whole receive path,
  so a slow audio or network chain counts the same as a wrong clock.
- **Unattended transmitting stops itself.** Two limits, both on the FT8 setup
  window: the **TX watchdog** (6 minutes by default) stops the sequencer when
  nothing has come back and you haven't touched anything, and **Give up after**
  (10 calls) abandons a station that never answers. `WATCHDOG` appears on the
  station card when the first one fires; calling CQ or picking a message clears
  it and starts the clock again. Repeating a CQ doesn't count as an unanswered
  call — that is what the watchdog is for. Set either to 0 to disable it.

Transmission happens automatically in your chosen time slot (15 s on FT8, 7.5 s
on FT4, 3.75 s on FT2) and goes through the normal transmit path, so the
ham-band lockout and transmit safety still apply.

#### 3.2.4 DXpedition mode (Hound and Fox)

FT8's answer to a rare-entity pile-up. One station — the **Fox** — transmits up
to five signals at once in the low part of the passband and works a queue of
callers; everyone calling it — the **Hounds** — calls from above 1000 Hz. That
split is what keeps the pile-up off the one station everybody wants. Set your
role in the FT8 setup window. It applies to FT8 only.

While either role is selected the panadapter shades the two halves of the
passband, `FOX` below 1000 Hz and `HOUNDS` above it, with the half you transmit
in tinted more strongly.

**As a Hound**, click **REPLY** on the DXpedition's decode and call from
wherever in the calling zone you have set your transmit frequency — sdroxide
refuses to move it down into the Fox's half, and does not follow the Fox down
when you answer it. Three things then differ from ordinary operation:

- You keep calling while the Fox works other stations, instead of standing down
  the way you would for a station that took someone else's call.
- When the Fox comes back to you, your transmit frequency moves *onto the Fox*
  automatically for the rest of the contact — that is what the Fox is listening
  for at that point.
- The Fox's `RR73` completes and logs the contact and you send nothing further.
  It usually arrives inside a message addressed to the next Hound
  (`YOURCALL RR73; W9XYZ <DX1FOX> +03`), which sdroxide reads for you.

**As a Fox**, **CALL CQ** starts the pile-up and **STOP QSO** stands it down.
Callers appear in a `PILE-UP` strip above the transcript — green for the
stations being worked, grey for those waiting — and are taken strongest and
rarest first, with anyone already in your log going last. Each transmission
carries as many signals as **Fox signals** allows, spaced 60 Hz apart and
sharing the transmitter's power, so more signals means each one is weaker.
Contacts are logged as their `RR73` goes out; where a caller is waiting, that
`RR73` shares its signal with the report opening the next contact.

#### 3.2.5 Contest operation (EU VHF)

European VHF contests do not exchange a grid and a signal report — they exchange
a **signal report, a serial number and a six-character locator**. That does not
fit the everyday FT8 message, so the mode has one of its own, and both ends have
to be in it for the exchange to be read at all.

Set **Contest** to **EU VHF Contest** in the FT8 setup window and put a
six-character locator in **My grid** (`JN88DD`, not `JN88`). Without one there
is no honest message to send, so sdroxide sends the ordinary exchange instead
and the setup window says so beside the serial number. The activity applies to
FT8, FT4 and FT2; every other mode ignores it.

The exchange then runs:

```
CQ TEST G4ABC/P IO91
                             G4ABC/P PA9XYZ JO22
<PA9XYZ> <G4ABC/P> 590003 IO91NP
                             <G4ABC/P> <PA9XYZ> R 570007 JO22DB
PA9XYZ G4ABC/P RR73
```

The first two messages and the last are ordinary ones, carrying both callsigns
in full. The two in the middle are the contest layout: the callsigns travel as
**hashes** — which is what buys the room for the locator and the serial — and are
shown in angle brackets. A station whose callsign you have not yet heard spelled
out appears as `<...>`; that is the layout's own bargain and not a fault. It is
also why the exchange is preceded by the two ordinary messages.

The number in the middle is the exchange itself: `59` is the signal report, as
the two digits of an RS, and `0003` is the serial number. sdroxide derives the
report from the measured signal exactly as WSJT-X does, so it is a real report
and not a formality.

**The serial number** advances by itself as each contact is logged, and is
remembered between sessions — a contest runs over a weekend and across restarts.
Set it by hand only to start a contest, or to pick up where a paper log got to.
A contact keeps whatever serial it first sent, so a number that advances while
an exchange is still in progress cannot change halfway through. It wraps back to
1 past 2047, which is as far as the layout's field reaches.

**In the log**, a contest contact keeps what was actually exchanged: the reports
are the two RS values that went over the air rather than the signal-to-noise
ratios behind them, the serial numbers land in ADIF's `STX` and `SRX`, and the
exchanges whole in `STX_STRING` and `SRX_STRING`. The six-character locator
becomes the station's grid, so the map and the distance get the better answer.

> **The FT8 exchange takes a second decoding pass, so it only runs with the
> contest selected.** The 77-bit layout the exchange rides in is one the FT8
> decoder underneath sdroxide does not know how to write out, and it discards
> what it cannot write — so the exchange used to decode correctly and then be
> thrown away before anything could see it, in FT8 and only in FT8 (FT4 and FT2
> take a different path and were never affected). sdroxide now runs a second
> pass over each slot that keeps exactly that layout and nothing else. It costs
> about what the ordinary decode costs, which is why it runs only while
> **Contest** is set to **EU VHF Contest**: switch the contest on to *hear*
> contest exchanges, not only to send them. A four-character grid is no
> obstacle to hearing them — it only stops you sending the exchange.

> Only EU VHF is implemented. WSJT-X offers five other special operating
> activities — ARRL Field Day, the RTTY Roundup, NA VHF, WW Digi and ARRL Digi —
> each with its own message layout and its own exchange. sdroxide *decodes* the
> Field Day and RTTY Roundup layouts when it hears them; it does not transmit
> them.

#### 3.2.6 Reporting what you hear

Enable **Upload my FT8/FT4/FT2/JS8 decodes** on the Network settings tab to report
every station you decode to [pskreporter.info](https://pskreporter.info), where
your station then shows up as a receiver and your reports feed everyone else's
propagation maps. JS8 is reported too (issue #357), and it is reported a little
differently: a JS8 decode is a single frame that names nobody, so the report
goes out once per *message*, when the frames have been reassembled and there is
a callsign to send — a station's twelve-frame message is one reception, not
twelve. Reports are batched and uploaded every five minutes (the
interval the collector asks for), keeping the strongest report per station per
band. The callsign and grid come from the General tab — both are required, since
a report with no location can't be placed on the map. The optional **Antenna**
line is shown on your station's page. The **Collector** host and port are there
for testing: port 14739 is the project's test collector, which accepts reports
without publishing them.

#### 3.2.7 Logging and the logbook

Completed FT8/FT4/FT2 QSOs are logged automatically. Open the full logbook with the
**LOG** button (System module).

![The logbook](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/09-logbook.png)

The logbook lists QSOs grouped by day (newest first) and covers both digital and
manual entries. You can:

- **+ NEW ENTRY** — add a manual QSO, seeded with the frequency you are actually
  working rather than the dial: in CW that is the dial plus your sidetone pitch,
  in RTTY and the other keyboard modes the dial plus the tone offset, and in
  phone the dial itself. Besides the basics (Call, Grid, Freq MHz,
  Mode, RST sent/received, Date/Time UTC with a **NOW** button, comment) the form
  carries **Name, QTH, State, Country**, transmit **Pwr**, and **Contest** fields
  (contest id and sent/received serial numbers). If you've already worked that
  call on the band, a **⚠ WORKED BEFORE** badge appears. Press **LOOKUP** to
  fill name/QTH/grid from your callsign-lookup provider (see
  [§10.2](Section-10-2-callsign-lookup#102-callsign-lookup)).
- **EDIT** / **DEL** — edit or delete an entry. Editing preserves fields the form
  doesn't show (resolved DXCC/zones, QSL status).
- **IMPORT** — load QSOs from an ADIF (`.adi`) file. Imported records are
  de-duplicated against the log (same call + band within two minutes are skipped).
  Field lengths are read as the byte counts ADIF specifies, but exporters that
  count characters instead (QRZ's logbook among them) are handled too, so
  accented names and QTHs survive the import intact. Records marked `SWL` are
  received reports, not contacts — the DECODES panel's ADIF export writes them
  — and are left out; the network log line at the end of the import says how
  many.

  A file need not be Unicode. Plenty of Windows loggers write their national
  code page instead, and a Cyrillic or accented name in one used to stop the
  whole file — every callsign in it — from importing. Such a file is now read
  anyway: a byte-order mark or valid UTF-8 is taken at its word, and anything
  else is read as Windows-1251 or Windows-1252 depending on which the text looks
  like. That last step is a guess, and the network log line at the end of the
  import names the code page it went with, so a name that comes out as nonsense
  tells you which one to say when you report it. Everything the log is really
  keyed on — callsign, date, band, mode, frequency — is plain ASCII in all of
  them and imports correctly either way. Exports are always UTF-8.
- **ADIF** — export the whole log to `sdroxide-log.adi` (also the file you sign
  with TQSL for LoTW).
- **TXT** — export the whole log to `sdroxide-log.txt`.

A small status column on each row shows QSL state: a green **✓** once a QSO is
confirmed (LoTW, eQSL or card), a dim **↑** once it has been uploaded but not yet
confirmed. Hover it for the per-service detail.

Records also hold the fields used by lookup, upload and awards — DXCC entity,
CQ/ITU zones, IOTA and POTA/SOTA references, and per-service QSL status. See
[§9. Spotting, awards, and QSL upload](Section-10-spotting-awards-and-qsl-upload#10-spotting-awards-and-qsl-upload) for the
one-click upload buttons and award tracking.

The log is stored in `qso_log.json`.

#### 3.2.8 11 m and the citizens' band (WSJT-CB)

On **11 m** the whole exchange follows the conventions of the community's
[WSJT-CB](https://github.com/vash909/WSJT-CB) client rather than the amateur
FT8 ones — because that is who is on the band to work. Press **11M** in the
band row and the mode's band buttons land on the citizens' band's own channels
as usual ([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access) lists them), but
everything the sequencer puts on the air changes:

- **No Maidenhead grid.** CB stations do not carry locators, so the identity,
  the report and the sign-off all leave the grid word out — in a slot that
  would carry `JN78ve` the band carries nothing instead (issue #396). Your own
  grid is still used for the map and the great-circle paths, just not
  transmitted.
- **The calls are WSJT-CB's.** A lone call — `26AT715` — is free text on the
  wire, and that is how a CB station answers a CQ: no report, no pair, just
  the call. An addressed identity is **hashed** the way WSJT-CB hashes it and
  sent as a **Type 4** message, `<DX> MYCALL` — the far station's call as the
  hash *first*, your own call spelled out in the clear — which is the exact
  form the WSJT-CB client itself transmits, not a pair of hashes. The CQ
  itself goes out in the usual CQ form, grid-less.
- **The sequence is WSJT-CB's.** A CQ answered by a bare call gets a report;
  the report, the R-report and the sign-off all travel *one call at a time* as
  free text — `26AT715 -07`, `26AT715 R+05`, `26AT715 RR73`, `26AT715 73` —
  each exactly as WSJT-CB writes it, so a contact with their client completes
  cleanly in the other direction too.
- **Every 11 m decode shows its country flag.** A CB-shaped callsign is read by
  shape, and its leading digits resolve as the **CB country number** — `26AT715`
  is 026, England — using WSJT-CB's own country numbering, so the flag, the
  entity and the sort-by-country the amateur decodes have are exactly what a
  CB operator is used to seeing (the reference's own historical names —
  "East Germany", "Czechoslovakia", "Alaska" — come with it).
- **Logging and permission.** A completed contact logs with an **empty ADIF
  band** — ADIF's enumeration runs 12 m, 10 m, 8 m with nothing in between —
  and because the citizens' band is a separate service rather than an amateur
  allocation the generic amateur-band lockout refuses to key up there until the
  station opts in: **Allow transmit on 11 m (CB)** on the General tab, confirmed
  once. CB is a two-way band — it is meant to transmit — so this is a one-time
  opt-in and not a restriction; it opens 11 m and nothing else, and the
  broadcast bands stay receive-only. Sending the digital modes needs a
  transceiver, keyed by VOX or CAT. Both are the band's bullet in
  [6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access).

**Modifier suffixes are plain WSJT-CB, and they just work.** A station may put
the usual portable-style suffix on its 11 m call — `19DC373/P`, `/MM`, `/QRP`,
or an event marker like `/F1` — and this build accepts it, because WSJT-CB does.
It *widens* the standard callsign rules rather than replacing them, so those
suffixes ride on a CB identifier unchanged. Nothing has to be switched on, and
the country and flag on the decode row still resolve from the base call.

> ### ⚠ An 11 m callsign may not exceed 11 characters — including any `/zzz`
>
> This is a hard limit of the FT8 callsign field, not a setting and not a
> limitation of this build: a CB call travels **in clear** as a 58-bit base-38
> number, and `38^11` is just under `2^58`, so **eleven characters is the
> ceiling for the whole identifier**. Any implementation refuses a longer one.
>
> **The suffix is counted.** `19DC3733/P` is 10 characters and fits.
> `19TST1001/QRP` is **13** and cannot be sent by anyone — a station announcing
> it is announcing something that will not go out.
>
> **Plan the activation call to this budget before you announce it.** The
> slash counts too: `/P` costs 2 of the 11, `/F1` costs 3, `/QRP` costs 4, and
> the grammar allows up to 5 (`/XXXX`). However the call is written, **base
> plus suffix must come to 11 characters or fewer**:
>
> | Activation callsign | Length | Sendable |
> | --- | --- | --- |
> | `19DC373` | 8 | yes |
> | `19DC373/P` | 10 | yes |
> | `19DC3733/P` | 10 | yes |
> | `19DC373/QRP` | 11 | yes — exactly at the limit |
> | `19TST1001/QRP` | 13 | **no** |
> | `19DCG3733/P` | 11 | yes (needs the wide grammar, below) |
>
> The same rule is checked live in **Settings → General**: type a too-long 11 m
> call there and it is flagged as it is typed, before the first transmission
> rather than after it.
>
> This applies to the **citizens' band only**. An amateur callsign is not held
> to this and is not flagged.

**The experimental wider CB callsign grammar.** WSJT-CB's identifier shape is
`N{1,3}L{1,2}N{1,3}` — a country prefix, one or two letters, a unit number — and
that is what runs by default. The 11 m community has grown past it, and some
stations now use **three-letter groups** or **four-digit unit numbers**
(`26ABC715`, `26ABC1000`), which that grammar refuses. **Settings → General →
11 m / WSJT-CB callsign grammar → WIDE CB CALLSIGNS — EXPERIMENTAL** accepts the
wider shape `N{1,3}L{1,3}N{1,4}` — and the matching slash form
`N{1,3}L{1,3}/L{2}` — *on top of* the default one, so everything the strict
grammar takes is still taken. It is **experimental and off by default**: WSJT-CB
itself does not accept the wider shape, so switching it on widens what this
station *hears* and lets it pack a wider call pair, but a call that needs it may
not be understood by a station running WSJT-CB. The toggle is **not** what makes
modifiers work — those are accepted either way, since they are WSJT-CB's own
behaviour. Nor does it buy any extra **length**: it changes the *shape* a call
may have, and the 11-character ceiling above applies exactly as it does with the
toggle off, so `19DCG3733/P` (11) is sendable and `19TST1001/QRP` (13) is not.

A note on what a CB call looks like on the wire, because it is not a hash and the
older wording here said it was. A non-standard call is carried **in clear**, as a
58-bit base-38 number, which is why it is at most 11 characters and why two
different calls can never be confused for one another. The 22-bit hash belongs to
only one case — the grid-less layout used when *both* stations are CB, where one
call is abbreviated — and it is a property of the FT8 family, not of this
setting.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

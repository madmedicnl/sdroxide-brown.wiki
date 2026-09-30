# 15.21 Public SDRs on the internet (KiwiSDR / Web-888, SpyServer)

About eleven hundred receivers are published for anyone to listen on, and
sdroxide can open one as an ordinary radio — same panadapter, same
demodulators, same digital modes, same logbook. Two networks are covered, and
a third is listed but not yet reachable.

**KiwiSDR and Web-888** (the board its own listing calls "KiwiSDR 2") are the
0–30 MHz receivers, about 870 of them online. **SpyServer** is Airspy's own
server and the several that speak its protocol, about 230 online, mostly
VHF/UHF dongles.

**sdr-list.xyz** is the directory of the newer RX-888-class web receivers —
PhantomSDR-Plus, UberSDR, NovaSDR, VertexSDR — about seventy of them. They are
listed here so you can see what is on the air and where, but **none of them can
be opened yet**, and every row says why in its own words. PhantomSDR-Plus comes
closest: recent builds answer the KiwiSDR protocol alongside their own, they do
retune, and what they send back is *demodulated audio* rather than the I/Q that
sdroxide's KiwiSDR interface decodes — so the interface that looks like it
should fit does not. The others each speak a protocol of their own. Turn the
**sdr-list.xyz** button off at the top of the list if you would rather not see
them.

Everything here is **receive only**, and not because of a missing feature.
These are other people's antennas.

Two networks you may be looking for are deliberately absent, which is why the
chip says **PUBLIC SDR** rather than "WebSDR". PA3FWM's WebSDR — the receivers
listed at `websdr.org` — sends audio in a proprietary codec whose author asks
third-party clients to stay away, and **OpenWebRX** delivers demodulated audio
only, over a protocol that has diverged between its forks and has no
machine-readable directory to read in the first place. Neither is a
"not yet"; use their web pages.

#### Browsing

**PUBLIC SDR** in the System box opens the list. The buttons across the top filter
it by network, by whether a receiver can actually be used right now, and by
whether it covers the frequency you are on; the search box matches on the
name, the place, the antenna and the band, so `40m denmark` or `7000` both
work. Hovering a row shows its address, its hardware and its antenna.

Each row offers two things. **USE** points the radio you are on at that
receiver, keeping everything else about it — converter offset, audio devices,
the lot. **+ TAB** opens it as another radio in a tab of its own, leaving the
one you were on alone.

**USE** replaces a radio, so on a tab that already has an interface it asks
first, across the top of the list: which radio is about to become which
receiver, and **REPLACE** / **+ TAB INSTEAD** / **CANCEL**. Going ahead also
**renames the tab** after the receiver — a tab still calling itself "IC-9700"
while it is really a dongle in another country, refusing your 2 m calling
frequency as out of range, is a puzzle nobody should have to solve.

Nothing is lost by taking a receiver in a tab you had set up. Every interface
keeps its own settings, and the tuning ranges you stated go with the interface
they were stated for ([6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig)),
so switching **Radio interface** back in Settings → Radio brings the transceiver
back as it was — its address, its sound cards and its ranges. What it does not
bring back is the tab's name; type it again in the **Name** box on that page.

The lists are fetched by the machine the radio is attached to, not by the
screen you are sitting at — so this works the same in the browser client, and
a receiver is judged reachable from where it will actually be connected to.
They are cached for a quarter of an hour; **⟳ REFRESH** goes to the network.

#### Being a guest

Every one of these receivers has a hard limit on how many people can listen at
once, and somebody pays for its antenna, its power and its uplink.

- A receiver that is **full** is shown greyed with the reason rather than
  hidden, so you can see there is one where you wanted one and come back.
- A KiwiSDR whose operator has **not opened any channels to non-browser apps**
  is greyed too. sdroxide is a non-browser app, so such a receiver will refuse
  it however many channels are free — this is the one refusal you cannot see
  coming from the outside, which is why it is called out.
- sdroxide **identifies itself**, as the network expects: your station
  callsign, or plain `sdroxide` where none is set. Settings → Radio can
  override it.
- When a receiver ends the session itself — its inactivity timeout, its
  24-hour per-address limit, a wrong password, or its operator pressing the
  kick button — sdroxide reports what it said and **stops**. It does not
  reconnect. A dropped network link still reconnects normally.
- Closing the radio frees the channel at once rather than at the receiver's
  own timeout.

#### What a KiwiSDR actually gives you

A KiwiSDR has no wideband I/Q and never has. It has eight (or four) *user
channels*, each about 12 kHz wide, which it normally demodulates for you — and
one of its modes hands the channel over as complex baseband instead. That is
what sdroxide opens.

So the panadapter is about 12 kHz, and honest about it. Alongside it, on a
second connection, the receiver sends the waterfall its own web page draws:
1024 finished bins across the whole 0–30 MHz, in the strip above the
panadapter. Tuning across that strip retunes the receiver. It is the same
shape as the SpyServer VFO+FFT interface, and for the same reason — it is what
a receiver at the far end of a network link can actually deliver.

That is enough for everything sdroxide decodes: SSB, AM and the synchronous
detectors, CW, RTTY, NAVTEX, WSPR, FT8 and FT4, and the rest. It is not enough
for anything wider than the window, and there is no way to ask for more.

The link costs about 64 kB/s: 44 for the I/Q and 20 for the waterfall. Turn
the band view off, or slow it down, in Settings → Radio if that matters.

The main panadapter is not stuck at those 12 kHz, though: keep zooming out and
it widens past them and goes on to cover the whole 0–30 MHz, drawn from the same
waterfall bins the strip uses ([§2.8](Section-2-8-the-display-and-fft-controls#28-the-display-and-fft-controls)). It
coarsens where it crosses over — those bins are all there is out there — and
zooming back in returns the I/Q's own resolution.

#### Gain and the S-meter

Unusually for a receiver here, the **AGC is left on at the far end** by
default. It sits ahead of the I/Q, so it acts before anything sdroxide does —
but the alternative measured worse: on a live receiver the manual gain was not
monotonic across its range and its top end clipped the I/Q at full scale,
while the AGC held about −24 dBFS with 7 dB of headroom.

The consequence is that the sample amplitude is not a signal level, so the
S-meter is read from the figure the receiver puts in every audio frame
instead. That reading is already in dBm on its own operator's calibration —
which is worth rather more than sdroxide's own uncalibrated scale, and comes
with one caveat: it is for the receiver's ±6 kHz channel, not for whatever
filter you have in front of the demodulator. A narrow CW filter here still
reads the wideband level.

#### SpyServer, and which shape to take

A SpyServer will send either a wideband stream — an ordinary SDR, as much of
the band as its ladder offers — or a narrow window that follows the dial plus
its own band view. The browse window's **LOW BW** button picks the second, which
is the one for a link that cannot carry megabits. It makes no difference to a
KiwiSDR, which has only the one shape.

A server whose receiver another client already owns still works; tuning is
then limited to the slice that client is receiving, and the gain is theirs. That
is the usual reason a SpyServer's band view looks stuck on a stretch of
spectrum you did not choose — the notice at the top of the window names the
range you are held to. Nothing this end can do will move it until that client
does; pick another server, or come back later.

Its **width** is your choice, though: the band view is one stage of the server's
own decimation ladder, and **I/Q bandwidth**'s neighbour in Settings → Radio
picks which. Stage 0 is the widest the server offers, and is the default. As
with a KiwiSDR, the main panadapter can be zoomed out to cover the whole of it
([§2.8](Section-2-8-the-display-and-fft-controls#28-the-display-and-fft-controls)).

#### Where your reports come from

Everything you hear through one of these receivers was heard **at its antenna,
not at yours**. So taking one also moves the locator sdroxide reports from:
PSK Reporter, WSPRnet and FreeDV Reporter are all told the *receiver's* square,
and the ADS-B lane places aircraft against it too. Without that, an online
receiver in Australia opened from a European shack turns every local 2 m signal
it hears into an intercontinental opening in somebody else's database.

The directories publish a position for most receivers — a KiwiSDR states a
locator outright, a SpyServer states latitude and longitude — and sdroxide takes
it from there when you pick one. The confirmation says which square it will
report from.

Some publish none. Then nothing that receiver hears is reported at all, which
is the only honest answer available; the note under Settings → Radio says so.
Fill the locator in there if you know where the receiver is.

**Settings → Radio → Antenna is** is where all this lives, per radio: *At the
station* (the default — your own locator describes your own antenna) or
*Somewhere else* with a locator beside it. It is not only for public receivers:
set it for your own receiver on a hilltop, or any radio whose antenna is not
where you are. Switching the **Radio interface** puts it back to *At the
station*, because where the antenna was belonged to the receiver you just left.

#### Adding one by hand

A receiver that is not listed — your own, or one behind a name you were given
— goes in under Settings → Radio, interface **KiwiSDR / Web-888 (network)** or
**SpyServer (network)**, as an address. **Test connection** reads the
receiver's status page without taking one of its channels and says what it is,
what it covers, how many channels are free and whether non-browser apps are
allowed at all.

One trap worth knowing: nearly half the public KiwiSDRs are reached through
the project's own reverse proxy, at a `something.proxy.kiwisdr.com` address,
and those answer on **port 80** rather than on a Kiwi's usual 8073. Give the
port explicitly. Picking a receiver from the browse window always gets this
right.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 2.15 Band conditions

![Band Conditions](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/bandconditions.jpg)

The [propagation heat map](Section-7-8-the-propagation-heat-map#78-the-propagation-heat-map) answers "what has got
through". The **BANDS** window (the `BANDS` button in the System box) puts that
next to a second, different answer: the **calculated band conditions** published
by N0NBH at [hamqsl.com](https://www.hamqsl.com/), which are a forecast from the
solar indices rather than a measurement of anything.

| Column | What it is |
| --- | --- |
| `CONDX` | The published verdict — Good, Fair or Poor — for this band, for whichever half of the day it is at your QTH |
| `WSPR` | Global WSPR activity on the band over the last 15 minutes, from [wspr.live](https://wspr.live): how many reception reports the world's WSPR network produced. A measurement that needs nobody at *your* receiver. Shown brighter the busier the band is; hover for the report, transmitter and receiver counts |
| `PSK` | The same figure for the activity modes, from [PSK Reporter](https://pskreporter.info): FT8, FT4 and the CW/RTTY reporting that WSPR's beacons do not cover, including the freeband reporters on 11 m. Same shape, same brightening, same hover |
| `PATHS` | Decayed count of receptions in this band's field: *how much* got through |
| `REACH` | Share of the world with evidence on it: *how widely* it got through |
| `BEST` | Best decode margin anywhere in the band, dB above the mode's own floor |

`PATHS` and `REACH` are both there because either alone misleads: a contest
pile-up is a great many paths through one small piece of sky, and a band quietly
open everywhere is the reverse.

`WSPR`, `PSK`, `PATHS` and `REACH` are all measurements, but of different things:
`WSPR` is the whole world's WSPR network, `PSK` is the activity modes from
PSK Reporter, and `PATHS`/`REACH` are what this station (and the Reverse Beacon
Network, when it is on) actually heard. `WSPR` and `PSK` are never blank merely
because your own antenna is deaf to the band.

The same verdicts colour the band buttons in the **band/mode menu**, so choosing a
band shows its forecast where you are already looking. Green is Good, yellow
Fair, pink Poor. Hovering gives the verdict in words along with its source.

**Three things this deliberately does not do.**

- **Bands with no published verdict stay blank.** The feed covers four groups —
  80/40 m, 30/20 m, 17/15 m and 12/10 m — and nothing else. 160 m, 60 m and
  every band above 10 m have no `CONDX` and no button colour, and never will:
  filling them in from a neighbouring group would be inventing data. 60 m sits
  *inside* the published frequency range and is still not covered, and what opens
  the microwave bands — rain scatter, aircraft, the troposphere — is not
  something a solar-flux verdict knows anything about.
- **A band with no paths is not called closed.** An empty row means nothing was
  decoded, which may mean the band was shut or only that nobody was on it. Those
  two look identical from here.
- **The forecast is global, not yours.** It is computed from the solar indices
  for the whole planet and says nothing about your antenna, your noise floor or
  any particular path. Where it and the measured columns disagree, the
  measurement is right.

Day or night is worked out from the Sun's elevation at your own locator, so the
correct half of the published table is read wherever you are.

**Where the numbers come from.** [hamqsl.com](https://www.hamqsl.com/), fetched
in the background once an hour for as long as the program is running. This is
the one exception to the rule that sdroxide's space-weather requests happen only
while the [3D view](Section-7-solar-system-3d-view#7-solar-system-3d-view) is open: the band menu is always
there, so these have to be too. It stays one request an hour — the two share a
cache, so with the 3D view open the second one comes back "not modified" —
and hourly is the interval the publisher asks for.

The **WSPR** column is a second request, to the public
[wspr.live](https://wspr.live) database, fetched every ten minutes for as long as
the program is running. It asks for one thing — the reception-report count per
band over the last fifteen minutes — and is cached on disk like the rest.

The **PSK** column is PSK Reporter's receive-side: the reports in the same
fifteen-minute window for 160 m through 10 m — and the 11 m citizens' band,
which wears the same code, so freeband FT8 is counted where the operator is
actually working — one request every ten minutes, cached and interpreted
exactly like the WSPR one. PSK Reporter asks its clients to query no more
than once every few minutes, so ten is comfortably inside it.

The document is cached on disk, so the last verdicts are on screen immediately
at startup and survive being offline. Everywhere they appear they are labelled
with their age.

#### Meteor showers

At the foot of the BANDS window is the one propagation forecast that has nothing
to do with the ionosphere: the annual meteor showers currently active, from the
International Meteor Organization's working list. A shower's window and its
radiant are fixed, so nothing here is fetched — it is a table and a clock.

Each active shower shows its name and IMO code, its peak **ZHR** (the meteors an
observer would see with the radiant overhead under a perfect sky — a brightness,
not a count to expect), a green **PEAK** on the peak date, and whether the
radiant is **above your horizon right now**, with its altitude and compass
bearing from your locator. Hover a row for the parent body and the geocentric
velocity.

The radiant's altitude is the part that changes: a shower is worth listening for
when its radiant is up, because a radiant below the horizon sends its trails up
through the Earth. A fast shower (above about 40 km/s) leaves longer-lived
ionised trails, which is what makes meteor scatter work on 6 m and 2 m and what
gives the brief 10 m and 11 m openings their seconds-long returns.

The dates are the shower's published activity window, not a fitted rate curve:
inside the window the rate is the peak figure, outside it there is nothing.

#### IBP beacons

Below the showers is the **NCDXF/IARU International Beacon Project** — eighteen
beacons on five bands, on a schedule that is entirely deterministic: a
three-minute cycle of eighteen ten-second slots, aligned to UTC midnight, in
which exactly one beacon is transmitting on each band at any instant. Nothing is
fetched here either.

Each band's row shows the metre band, the frequency, the callsign now
transmitting, its location, and the compass bearing and distance from your own
locator. The header counts down to the next beacon, and the whole list refreshes
every second, so it stays live while the window is open. A beacon you can hear
is a path that is open, measured rather than forecast — and the **10 m beacon at
28.200 MHz** is the closest amateur-band proxy there is for 11 m conditions,
which is why it is worth watching from a CB or SWL station.

Every beacon, whatever its proper name, works every band once per cycle: at the
start of a cycle the 20 m beacon is the first in the list and the higher bands
are showing beacons that started three, six, nine and twelve seconds earlier.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

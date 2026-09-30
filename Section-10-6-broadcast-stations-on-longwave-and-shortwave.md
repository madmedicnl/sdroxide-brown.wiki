# 10.6 Broadcast stations on longwave and shortwave

SDRoxide labels longwave and shortwave broadcast stations on the waterfall in
orange, alongside the network spots — so a carrier on 225 kHz comes up as
*Polskie Radio Program 1, Solec Kujawski* rather than as an unexplained signal.
Click one to tune it in AM; unlike a cluster spot it opens no log entry and looks
up no callsign.

Only stations **on the air now** are labelled, which is what makes a schedule of
this size usable: it holds around 4,600 transmissions, of which roughly 350–550
are on the air at any moment. Each carries a UTC window and, where the broadcast
does not run daily, a day mask; the list is re-filtered against the clock every
minute. Entries with no window — the longwave transmitters, the standard-time
stations, the round-the-clock private shortwave stations — are always shown. Turn
the whole category off with the **BC** button in the SPOTS window.

A band is still busy at prime time (the 31 m band carries 50–95 transmissions at
midday UTC), so zoom in or use **IN VIEW** when the labels crowd each other —
only five rows of labels are drawn, and the rest are dropped.

Because every entry names a real transmitter site with its coordinates, the
stations also appear as dots on the FT8 world map, and **tuning one draws its path
on the 3D globe**: a great-circle arc from your grid square to the transmitter,
labelled with the station and site, exactly as a QSO or a weather-fax chart is.
That turns "a signal on 15400" into "this came 8,000 km from Ascension Island".
It needs your grid set on the **General** tab, and the **QSO** layer on.

#### The schedule downloads itself

Shortwave schedules are reissued twice a year, so SDRoxide keeps its own copy
current instead of shipping a snapshot that goes stale:

- **On first run** it downloads the current season's schedule from
  [EiBi](https://www.eibispace.de/) in the background and caches it under
  `broadcast/` in the config directory ([§13](Section-13-configuration-files#13-configuration-files)).
- **At each season change** — the last Sunday in March and the last Sunday in
  October — the cache no longer matches the season SDRoxide is in, so the new
  file is fetched. The check happens at startup and once a day thereafter, and
  the previous season's file is deleted once the new one lands.
- **Until then, or if there is no network**, the copy compiled into the binary is
  used. A failed download changes nothing except how fresh the schedule is; it is
  reported on the **Spots** settings tab and retried on the next start.

The download runs on a worker thread, so it never delays startup, and it is only
written to the cache after it parses into a plausible schedule — a captive
portal's login page cannot replace your station list. The **Spots** tab shows
which season is in use and whether it came from the network, with **Download
schedule now** to fetch it again immediately.

The schedule is fetched over plain HTTP because eibispace.de's certificate is
expired. Nothing is trusted on the strength of the transport: the file is parsed
into typed rows and rejected unless it looks like a season's worth of
transmissions.

#### Your own stations

`broadcast_stations.json` in the config directory is yours alone. SDRoxide never
writes it, and merges it over the downloaded schedule each time it loads:

- an entry with the **same name and frequency** as a scheduled one **replaces**
  it — that is how you correct a wrong site or time;
- anything else is **added** — a local station, a pirate, a relay the schedule
  does not carry.

The file does not exist until you create it, and holds only your entries rather
than a copy of everything, so it stays small and never goes stale. **Reload** on
the **Spots** tab re-reads it after an edit. (Upgrading from an earlier SDRoxide
that seeded a full copy here: that copy is moved aside to
`broadcast_stations.json.bak` on first start, because laying a stale season back
over a fresh one would duplicate hundreds of transmissions. Nothing you wrote
yourself is touched.)

Each entry needs only a name and a frequency in kHz:

```json
{ "name": "BBC", "freq_khz": 15400, "site": "Ascension Island",
  "country": "Ascension Island", "lat": -7.9, "lon": -14.3833,
  "lang": "English", "target": "West Africa",
  "start_utc": 1800, "end_utc": 1900, "days": "12345" }
```

| Field | Meaning |
| --- | --- |
| `name`, `freq_khz` | Required. Frequency in kHz, as broadcast schedules print it. |
| `site`, `country` | Transmitter site — the country is where the transmitter stands, not where the broadcaster is from. |
| `lat`, `lon` | Transmitter position in degrees. Both or neither; without them there is no map dot and no globe arc. |
| `power_kw`, `lang`, `target` | Shown in the spot row. |
| `mode` | Only if it is not plain `AM` — `SAM`, `USB`, … |
| `start_utc`, `end_utc` | UTC `HHMM`. Leave both out for a round-the-clock station. `end_utc` below `start_utc` wraps past midnight, so `2200`–`0200` works. |
| `days` | Digits `1` (Monday) to `7` (Sunday), e.g. `"12345"` for weekdays. Empty means daily. |
| `season` | `"A"` (last Sunday in March to last Sunday in October) or `"B"`. Absent means both. |

#### The SCHEDULE window

In SWL mode the strip's ham chips give way to **SCHEDULE** and **SWL LOG**
([§6.3](Section-6-3-ui-display-preferences-and-voice-announcements#63-ui-display-preferences-and-voice-announcements)), and the SCHEDULE
window is where the listener browses the table: it turns the same EiBi schedule
the waterfall labels into the list a listener works from.

At the top are the filters — a UTC time (or **now**), free text over name, site,
country, language and target, language, target, and a metre band — plus **★
FAVS**, which shows only the stations you have starred. A row can be **TUNE**d
(the same tune as clicking its label on the waterfall) or **LOG**ged straight
into the reception log with the station, language and site already filled in.

**SOLAR TIME** puts each row's local time at the *transmitter* beside its site,
from the coordinates EiBi carries. It is **mean solar time** — the Sun's clock,
four minutes a degree from the site's longitude — and deliberately not a civil
time zone, because that would need a country-polygon dataset a fork should not
carry for this. It is labelled solar rather than local for that reason: it knows
nothing of daylight saving or of a country's zone borders. Hover the column for
the site and longitude it was read from. A listener planning in the
broadcaster's evening is the thing it is for.

#### Where the data comes from

The shortwave entries are EiBi's seasonal schedule, parsed by SDRoxide itself —
the same code path for a downloaded file and for the compiled-in one, so they
cannot behave differently. Transmitter coordinates and the language, country and
target-area names come from EiBi's README, which changes very rarely and is
therefore compiled in rather than fetched; `tools/gen_broadcast_codes.py`
refreshes those tables and the offline fallback schedule:

```sh
tools/gen_broadcast_codes.py --season b26
```

Longwave and the HF standard-time stations are not in EiBi's file — it starts at
2300 kHz and skips time signals — and are maintained by hand in
`crates/sdroxide-types/src/broadcast_seed.json`.

#### The SWL LOG window

Where the SCHEDULE window is the table a listener works *from*, the SWL LOG
window is the record of what was heard: a **reception log**, and the tools to
work it — the antenna in use, the reception report, and the log's CSV and ADIF
exports. It is the listener's counterpart to the LOGBOOK.

**+ NEW** logs the station the receiver is on right now, with the frequency, the
mode and the S-meter reading taken from the live radio, and — when the dial sits
on a station the schedule knows — its name, language, transmitter site and report
contact, the same prefill **LOG** on a SCHEDULE row gives, so a catch is a
judgement and a send. Where the schedule has nothing on the frequency, a station
name you have logged on it before is offered instead.
The entry form holds the rest of a reception: the station name, the frequency and
mode, a language, the **SINPO** or **SIO** figures, and your own notes.

Each row in the log carries an **rcl** button: it tunes back to that reception's
frequency and mode in one click, so a listener can check whether the station has
returned on the same channel at the same time another evening. It sets the mode
through the listener's route, so a recalled catch always comes back as it was
logged rather than being refused by the band rule that governs what may be
*transmitted*.

The form and the row keep the **receiving station's locator** — where the
reception was made — pre-filled from your own grid on the **General** tab and
editable per entry. It is the comparison that matters when the same station is
heard from two places, or from two aerials. On the row it takes the place the
notes used to occupy; the notes are a hover over the station name, so a long one
no longer pushes the row about.

The **transmitter site** is deliberately not a field: a listener almost never
knows it, and the one source that does is the schedule, which fills it in when a
row is **LOG**ged or when **+ NEW** lands on a scheduled frequency. It rides on
the saved entry and shows on the row's hover when it is there, beside the notes.

The entry form carries a **Pirate** tick for an unlicensed — "pirate" —
broadcast, the kind of catch shortwave listeners go looking for. It is the
listener's judgement and nothing infers it. A reception so marked wears a small
**Jolly Roger** in the log list, and the tick survives editing the entry later.

The **Antenna** box at the top of the window is the aerial in use, in your own
words — "Longwire 20 m", "MLA-30 loop", a mini-whip. It is session state, set
once when you start listening, because an aerial is swapped far more often than a
settings page is opened; and it is not a property of the radio, so it stays on
this screen rather than in Settings. Each reception captures it when it is
logged. **REPORT** writes that reception out as a text report to save and send —
the numbers, the **received-at** locator and the aerial, signed with your report
identity — and names the program there as **sdroxide_SWL**, so a broadcaster can
tell it apart from the amateur build.

A reception is not finished when it is heard: an SWL's loop is *hear → report →
await QSL*, and the log records the whole of it. **report sent** stamps the day
the report went out — **REPORT** sets it too, since writing the report is that
step — and **QSL received** stamps the reply or card when it arrives. Each is a
date rather than a plain tick, so the log keeps *when* as well as *whether*;
unticking one clears it. The row carries a small **sent** or **QSL** mark after
the locator, so the catches still owed a report, or still awaiting a card, are
the ones with no mark. The two steps ride on the saved entry with everything
else, so they survive a restart and travel with the log.

The row of controls above the log is how you read a log that has grown past a
few dozen catches. **Show** is a find box over station, language, transmitter
site and notes; beside it a **band** and a **day** menu — each listing only the
bands and days the log actually holds — and a **Pirates only** switch for the
unlicensed catches. **CLEAR** drops every filter at once, and while any is on the
header says how many of the log are showing. The filters are how you are reading
the log *now*: they never change or hide what was recorded, and they are not
saved. The window's own header counts the **whole** log at a glance — how many
heard, and how many of those reported, QSL'd and pirates — so the filters above
it never change what those totals say.

**CSV** and **ADIF** at the end of that row save the **whole** log in one file,
filtered or not — CSV for a spreadsheet, one row per reception, and ADIF as
reception records (`SWL=Y`, the station in `CALL`, and the report-sent and
QSL-received dates in the fields ADIF keeps for them). The single-entry
**REPORT** is the one to send to a broadcaster; these are the log's own backup
and export.

The window's other controls are the listening tools in their own right: **JOBS**
for scheduled recordings, **REPLAY** for the last two minutes of audio, **SIG
ID** (see [§10.7](Section-10-7-signal-identification#107-signal-identification)) for what is on the dial, and the
**Tone** row for bass, mid and treble shelves on the demodulated audio.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

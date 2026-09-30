# 10.1 Spot feeds (DX cluster, POTA, SOTA, PSK Reporter)

> FreeDV Reporter is configured separately, on its own Settings tab — see
> [§10.5](Section-10-5-freedv-reporter-qsofreedvorg#105-freedv-reporter-qsofreedvorg).

![Live spots as clickable markers on the panadapter, and the SPOTS window](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/14-spots-panel.jpg)

Enable the feeds you want — DX cluster, POTA, SOTA, PSK Reporter — on the
**Spots** tab of Settings ([§6.5](Section-6-5-spots-spot-feeds#65-spots-spot-feeds)) and press **APPLY**.
Spots then appear two ways:

- **On the panadapter** — colour-coded, clickable boxes along the bottom of the
  waterfall (DX = cyan, POTA = green, SOTA = amber, PSK = violet, FREEDV = pink,
  BC = yellow-green — any of which you can retint under **Spot label colours**
  on the UI tab, [§6.3](Section-6-3-ui-display-preferences-and-voice-announcements#63-ui-display-preferences-and-voice-announcements)),
  each with a leader line down to the spotted frequency. Located spots (POTA
  parks, PSK reporters, FreeDV stations, broadcast transmitters) also appear as
  dots on the FT8 world map.
- **In the SPOTS window** — a filterable list (toggle **DX / POTA / SOTA / PSK /
  FREEDV / BC**, or **IN VIEW** to show only spots inside the current panadapter
  span). Each row
  shows the source, callsign, frequency, mode, age and reference/comment, and a
  green **NEW** flag when it is a DXCC entity you haven't worked yet.

Switching a category off hides it everywhere at once — the list, the panadapter
labels and the world-map dots — and the six category buttons are remembered
between sessions, so a category you have no use for stays off. (**IN VIEW** is
not: it is a way to read a crowded band for a moment, not a standing
preference.)

**Search** — the **⌕** box below the buttons does a fuzzy search over everything in
the list: callsigns, station and transmitter names, comments, park and summit
references, and the frequency written either way, so `9420`, `9.420` and `avlis`
all find the same station. Letters need only appear in order, so `bbcws` finds
"BBC World Service"; several words are all required, so `bbc asc` narrows to the
BBC transmissions from Ascension. Matching rows are ranked best-first while you
type, and a counter under the box says how many of the total matched. The search
narrows the list only — the panadapter labels stay where the frequencies are.

**Click a spot** — on the panadapter or in the SPOTS list — to tune your VFO onto
it, switch to its mode, and open a **pre-filled New Entry** in the logbook (call,
frequency, mode, and any grid/reference from the spot). If auto-lookup is on
(below), the name/QTH/grid are filled in too. CW spots are tuned a sidetone pitch
low so the signal lands in the CW passband. Broadcast stations only tune — they
have no callsign to log or look up.

#### Band openings

The **OPENINGS** chip at the top of the SPOTS window opens a live detector that
answers a different question from the spot list: not "who is being heard" but
"which paths have just come alive". It watches the spot feeds the window already
has — and, on 11 m, this station's own WSJT-CB decodes — and flags a band and
continent-pair whose recent activity has surged past its own baseline over the
last three hours. A path that was quiet and suddenly carries a burst of new
stations is an opening; a band that is simply busy is not.

Each detection names the band, the direction (which continent-pair), how far past
its baseline it is running, and how long ago it opened; a path that goes quiet
again is retired on its own. The section has its own draggable divider, so a
listener watching a big surge can give the detections more room and the spot rows
less. It is a surge detector over the spot traffic, not a propagation forecast:
it says what the feeds are showing now.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

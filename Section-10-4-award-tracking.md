# 10.4 Award tracking

![The AWARDS window: DXCC / WAS / WAZ / grids, worked vs confirmed](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/18-awards.jpg)

The **AWARDS** button opens a live tally computed from your log:

- **DXCC** (entities), **WAZ** (CQ zones), **WAS** (US states) and **grid
  squares**, each shown as *worked* and *confirmed* counts, with a per-band
  filter across the top.
- The WAS and WAZ grids colour each slot **grey** (not worked), **amber**
  (worked) or **green** (confirmed); the DXCC list marks confirmed entities.

DXCC entity and CQ/ITU zone are resolved from the callsign using a bundled
country file (`cty.dat`), so awards work even for QSOs you never looked up —
though a lookup adds exact zones and state. A QSO counts as *confirmed* once any
of LoTW, eQSL or a paper card is received for it. The same entity resolution
flags **new** DXCC entities in the SPOTS list, so you can spot an all-time-new
one at a glance.

**Nothing here is ever reset**, and there is no control to reset it: the tally is
recomputed from the logbook every time it is shown, so it is only ever a
statement about the log as it stands. Delete a QSO and the entity it brought in
goes with it; import an ADIF and its entities appear. There is no per-year or
per-season rollover either — DXCC, WAS, WAZ and grids are all-time awards. The
band filter is the only thing that narrows what is counted, and it is a view, not
a state.

**On the globe** — the 3D view's `AWARDS` layer
([§7](Section-7-solar-system-3d-view#7-solar-system-3d-view)) paints the same tally on the Earth as a "what am
I still missing" heat map: every DXCC entity in the country file gets a marker at
its nominal centre, orange and breathing where you have never worked it, amber
where you have but it is unconfirmed, and a dim green dot once a QSL has come
back. A key in the bottom-right corner gives the counts. It follows the same band
filter as this window, so switching to `20m` here repaints the globe as "what is
missing on twenty".

**The grid tracker** — the **GRID** button (System box) opens the log's worked squares on
their own map: each 4-character Maidenhead square is filled on the flat world map, **amber**
where worked and **green** where a QSL has come back, with your own locator marked on top.
Drag to pan and wheel to zoom; the square under the pointer is named. The **HEARD** layer
shades, in cyan, the squares on the live decode list rather than the log — what is on the air
right now — which is what makes the window useful to a shortwave listener with no log of their
own. A square that is both heard and worked reads as worked.

An 11 m exchange carries no locator, so a CB log has no squares to draw. The tracker has a
**COUNTRY** mode for that: each worked DXCC entity is marked at its nominal centre instead,
resolved from the callsign exactly as the awards tally does (the leading digits of a CB call
are its country). **GRID** and **COUNTRY** toggle between the two, and the window opens on
whichever the log actually holds — a CB log opens on countries rather than on an empty grid
map. The heard layer follows the mode.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

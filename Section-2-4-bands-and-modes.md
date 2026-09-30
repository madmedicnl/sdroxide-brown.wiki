# 2.4 Bands and modes

Click the **Band / Mode** button (which reads, for example, `20M · USB`) to open
the band/mode popup. One list of every band and mode had grown past a screenful,
so it is split into two halves, chosen by the **LISTEN** and **OPERATE** tabs at
its top:

- **LISTEN** — the broadcast and utility bands, the metre bands, and every
  receive and digital mode. Nothing here is greyed for the band: a listener may
  want to try a decoder where the table would not put it, so the LISTEN tab
  offers every mode on every band.
- **OPERATE** — the amateur allocations, the CB plan, and the primary, analog and
  digital modes, with the band/mode rule enforced.

The band row of both tabs leads with **HF · VHF · UHF · ALL**. HF, VHF and UHF
narrow which band buttons are shown — HF is everything below 30 MHz (longwave
and medium wave included), VHF 30–300 MHz, UHF above that — and the lit chip
toggles itself back to all. **ALL** is general coverage: it clears the band so
the dial can go anywhere. The filter only hides buttons and never moves the
dial.

On a desktop layout the popup's **DOCK** chip keeps the selector open as a
resizable column beside the waterfall rather than a popup that closes on the
next click — handy while working a band plan or a set of channels. In the
column, **UNDOCK** returns it to the popup and **×** hides it until the top-bar
band chip brings it back; while docked, that chip toggles the column. Docking is
offered on the desktop layouts alone: a window narrow enough to be a phone
undocks and keeps the popup.

In the **OPERATE** tab a pair that cannot work is not offered: **a mode that
does not apply on the current band is greyed**, with the reason on hover. FM
broadcast is WFM alone, both airbands are AM, and 11 m is AM, NFM, SSB, CW and
the WSJT-CB digital exchange — so `AM` is dead on the FM broadcast band and
`WFM` is dead on 11 m. The engine refuses the same pair if a remote client
sends it directly. The amateur allocations and general coverage take any mode;
there, a band plan's own segments are the only thing narrowing the choice.
Selecting a *band* is never blocked this way — it is how you leave a service
mode — and the band you pick adopts a mode that fits it, as the FM broadcast
band has always come up WFM. The **LISTEN** tab is deliberately exempt from the
rule: it offers every mode on every band, and the mode change goes through a
command that skips the band check, because exploring is what that screen is
for. Transmit legality is untouched — the band lockout and the TX rails still
decide what may be keyed, and a mode that cannot transmit simply does not.

The **OPERATE** tab's rows:

- **BAND:** `LW MW 160M 80M 60M 40M 30M 20M 17M 15M 12M 10M 11M 6M 4M FM 2M 1.25M 70CM
  33CM 23CM 13CM 9CM 6CM SW`. (**ALL**, the general-coverage entry, is not in this
  run — it rides with the HF/VHF/UHF chips above.) Each
  band remembers your last frequency, mode, and filter. A band your region's
  band plan does not have gets no button at all — `4M` (70 MHz) is an amateur
  allocation in IARU Region 1 only, so it is absent in Regions 2 and 3, and
  `1.25M` (220 MHz) and `33CM` (902 MHz) are Region 2's alone, so they are absent
  in the other two. `6CM` reads `5CM` outside Region 1, which is what the band
  plans there call it.

  **`11M` is the citizens' band** — a two-way band, used to the full here, with
  its own service rules rather than an amateur allocation. The generic ham
  lockout holds until the station opts in once with **Allow transmit on 11 m
  (CB)** ([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)).
  **`LW`, `MW`, `SW` and `FM` are the broadcast services** a short-wave
  listener tunes: longwave 148.5–283.5 kHz, medium wave 526.5–1606.5 kHz (530–
  1700 in the Americas), the whole shortwave broadcast span 2.3–26.1 MHz, and
  VHF FM broadcast 87.5–108 MHz. None is an amateur allocation, so the same
  lockout applies, and each stays an ordinary band button: the dial jumps there
  (198 kHz AM, 1 MHz AM, 6.175 MHz AM, 100 MHz WFM), band stepping walks
  through them, and the   band stack remembers what you last listened to. Picking a band always comes up
  in a mode that fits it: the broadcast **FM** band is **WFM** whatever the stack
  last held — an FM broadcast channel is nothing to listen to in AM — and any
  band whose stored mode no longer applies falls back to its own default the
  same way. `SW`
  deliberately overlies the amateur HF bands, and the amateur band always wins
  the name — a frequency in a shared span reports as the amateur band, `SW`
  owns only the broadcast-only slice ([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access));
  the labels that make these bands usable are in
  [§10.6](Section-10-6-broadcast-stations-on-longwave-and-shortwave#106-broadcast-stations-on-longwave-and-shortwave). Tick **SWL mode**
  on the UI tab ([6.3](Section-6-3-ui-display-preferences-and-voice-announcements#63-ui-display-preferences-and-voice-announcements)) and
  every transmit control disappears, for a clean receive-only radio. Once
  band conditions have
  been fetched the button are tinted by the published forecast — green Good,
  yellow Fair, pink Poor — and hovering one gives it in words. Bands the
  forecast does not cover (the broadcast bands among them) are left uncoloured;
  see
  [§2.15](Section-2-15-band-conditions#215-band-conditions). In a digital mode, the bands where that mode
  has a standard calling frequency carry a cyan underline; see
  [§3.1](Section-3-1-general-considerations#31-general-considerations).
- **CB PLAN (11 M):** `WORLD EU DE UK US AU` — which country's channels the
  11 m dial reads in. 11 m is not one band: the world shares the 40-channel
  CEPT/FCC table (`EU`), Germany adds a high band for 80 (`DE`), the UK's 27/81
  channels sit at their own frequencies (`UK`), and the US and Australia work
  the shared 40 in AM and SSB. `WORLD` is the permissive default — the 40 shared
  channels plus the high band, any mode. The plan decides the channels, the
  channel the band opens on, and the `CH nn` readout on the panadapter; it does
  **not** move the band's edges, so switching never changes what receives or
  transmits. The same choice is on the General tab ([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)).
- **PRIMARY MODES:** `AM NFM USB LSB` — the four a CB or short-wave operator
  reaches for, on their own row above the full list so they are one click rather
  than a hunt through the digital modes. `FM` here is **NFM** (narrow); the
  broadcast band's own button comes up **WFM** (see below).
- **MODE:** `LSB USB CW AM SAM C-QUAM NFM WFM DRM HD DIGU DIGL DSB ISB SPEC`.
- **DIGITAL:** `FT8 FT4 FT2 JT65 JT9 FST4 MSK144 FSK441 Q65 UVPACKET JTTY JS8 WSPR PSK RTTY RTTY-FM OLIVIA THOR FSQ ATCHAT HELL SSTV SSTV-FM NAVTEX DSC RIFP RFPAINT RADE PACKET PACKET-HF APRS ADS-B VDL2 AIS HFDL` (see
  [Digital modes](Section-3-digital-modes#3-digital-modes)).

On a desktop or tablet layout the popup carries a **DOCK** chip. It moves the
selector into a resizable column beside the waterfall so it stays open while you
tune, instead of closing after every choice. **UNDOCK** in the column's header
returns it to the popup, and **×** hides the column — the Band / Mode button then
shows and hides it. The column is 180 to 320 points wide and always leaves the
waterfall at least 600, so docking needs a window of about 780 points or more,
and never happens on a phone layout. In a narrower window the column is hidden
and the Band / Mode button opens the popup again; widen the window and the
column comes back.

![The band and mode selector popup](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/04-band-mode-popup.jpg)

See the [appendix](Section-16-appendix#16-appendix) for what each mode is.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

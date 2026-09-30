# 2.22 QO-100 beacon plugin

The QO-100 (Es'hail-2) narrowband transponder carries a beacon on its lower
edge, at **10489.750 MHz**, transmitted as 400 baud Manchester BPSK. Every
ground station receives it through an LNB whose local oscillator is only roughly
on frequency and drifts with temperature — so the dial and the signal disagree
by a few kHz, and by different amounts on a cold morning and a warm afternoon.
The **QO-100** tab of the **SAT** window
([2.16](Section-2-16-satellite-operation-sat#216-satellite-operation-sat)) measures exactly where the beacon really
is, corrects the converter/LNB offset so the dial and the signal agree, and then
keeps correcting it as the LNB drifts. It lives in the SAT window because
QO-100 is a satellite — a geostationary one, which is why it needs no Doppler
correction and why keeping its LNB calibrated is the whole of working it.

Everything runs off the raw IQ the hardware is already delivering, so **the main
dial is never moved** and the plugin keeps working with the receiver parked
anywhere the beacon is still inside the captured span.

> **Note:** like the skimmers and the ISM decoder, this is a wideband feature.
> It needs a true IQ source and is unavailable when a CAT radio is feeding
> demodulated audio.

For a task-oriented walkthrough of getting a Pluto + LNB station onto QO-100
from scratch, see the [QO-100 quick-start guide](qo100-quickstart.en.md)
([Türkçe](qo100-quickstart.tr.md)); this section is the reference detail behind
its beacon-sync step.

#### How it works: ON and AUTO

- **ON** starts the *spectral tracker*. Once a second it looks in the shaded
  **park** lane of the strip for the beacon's give-away shape — two symmetric
  lobes with a null between them — and works out where the carrier sits and how
  far that is from 10489.750 MHz. It reads the beacon's *shape*, never its bits,
  so it keeps a measurement even where the telemetry will not decode. Nothing is
  changed yet: ON only measures.
- **AUTO** closes the loop. With it lit, every clean, steady measurement the
  tracker makes is applied — a slow, deadbanded, rate-limited nudge to the
  converter/LNB offset that pulls the beacon back onto 10489.750 MHz and holds
  it there as the LNB warms up and drifts. A single noisy reading never yanks
  the receiver; it takes a run of agreeing measurements to move the offset,
  and no correction is ever made **while you are transmitting** — each one
  reopens the receiver, and on a station whose transmitter and receiver are
  the same box that would cut you off mid-over. A correction held back for an
  over goes out as soon as it ends.

  AUTO also watches its own work, and **switches itself off** if the offset it
  writes does not move the beacon, or if it has moved the offset further than
  any LNB could plausibly be out by. You get a notice saying which. The usual
  cause of the first is a **transverter row** covering 10489.750 MHz on a
  station that also has one: the row's offset is the one the dial uses, so
  that is the one AUTO and APPLY correct — if you have edited the single
  converter offset by hand and nothing changed, that is why.
- **TELEMETRY** (optional) additionally runs the AO-40 frame decoders, with a
  `carrier → sync → CRC` readout of how far each pass got. It is an independent
  check and shows the beacon's own status text when it locks; it is not needed
  for calibration.

  The beacon alternates two frame formats and sdroxide reads both. The
  **uncoded** frame is 514 bytes behind a sync word and a CRC, and it either
  checks out or it does not — which on a station with a phase-noisy LNB
  usually means it does not, because a CRC over 514 bytes wants a nearly
  perfect bit stream. The **coded** frame carries 256 bytes behind Reed-Solomon
  and convolutional coding, interleaving and a distributed sync vector, and
  still decodes with roughly one channel symbol in twelve arriving wrong. If
  telemetry appears on your station at all, that is usually the one bringing
  it.

  Behind both is a tracking receiver — a frequency-locked loop on the carrier,
  a matched filter on the chips, and a timing loop on the chip clock — so a
  drifting LNB is *followed* rather than searched for. It locks frequency and
  not phase deliberately: the beacon is differentially encoded, so absolute
  phase carries nothing, and a phase-locked loop would spend its life fighting
  LNB phase noise for a quantity nothing needs.

#### Recommended procedure

1. **Get the beacon roughly onto frequency first.** In **Settings ▸ Radio**,
   set the converter/LNB offset for your own LNB and get it as close as you can,
   so the beacon lands somewhere near **10489.750 MHz** on the dial. The plugin
   corrects a residual error of a few kHz to tens of kHz — not a wild guess.
2. Open the **SAT** window and switch to the **QO-100** tab.
3. Press **ON**. For a fast first approach, step the **width** value at the top
   (`−` / `+`, in ±5 kHz clicks up to ±50 kHz) until you can clearly see the
   beacon's two lobes in the strip. Widen only as far as you need to find it.
4. **Double-click the middle of the beacon** in the strip. That plants a "the
   beacon is here" mark — the two lobes with the null between them, centred on
   the null. Then press **APPLY CORRECTION** at the bottom. The receiver reopens
   on the corrected offset and the beacon jumps toward the centre.
5. **Narrow the width back down** (toward **±5 kHz**), double-click the middle of
   the beacon once more to centre it precisely, and **APPLY CORRECTION** again.
   Two passes — a coarse one wide, a fine one narrow — get it within a few
   hundred Hz.
6. Press **AUTO**. From now on the offset is corrected continuously as the LNB
   drifts. You can shrink the window to the corner and leave it running in the
   background — the correction keeps going with the window closed, and the
   **SAT** chip stays lit and the QO-100 tab keeps its dot while it does.

#### The panel

```
┌─ SAT ─────────────────────────────────────────────────────────┐
│  [ SATELLITES • ]  [ QO-100 • ]                               │
│                                                               │
│  [ ON ]  [ TELEMETRY ]  [ AUTO ]     width [−] ±25 kHz [+]     │
│  park [lo −][lo +] +5 … +20 kHz [hi −][hi +]                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  mini waterfall — shaded = park lane,                    │  │
│  │  dashed line = 10489.750 MHz target,                     │  │
│  │  double-click the beacon's centre to mark it             │  │
│  └─────────────────────────────────────────────────────────┘  │
│  searching / locked — N blocks tried, M locked                │
│                                                               │
│  TRACKER   +1.2 kHz   (null 12 dB  sym 0.94  snr 15 dB)       │
│  DRIFT     -6 Hz/s  -0.4 Hz/s²                                 │
│  AUTO      -3.19 kHz over 4 corrections   last +80 Hz (7s)     │
│  RECEIVER  10489.750000 MHz                                    │
│  TARGET    10489.750000 MHz                                    │
│  MEASURED  10489.751200 MHz  (tracker)                        │
│  DRIFT     +1.2 kHz                                            │
│  CONVERTER OFFSET  -9749920000 Hz                             │
│  DECODE    ● carrier  ○ sync  ○ CRC    sync 4/32 err ×0       │
│  TELEMETRY <beacon status text, when the decoder locks>       │
│                                                               │
│                 [  APPLY CORRECTION  ]                         │
└───────────────────────────────────────────────────────────────┘
```

- **ON / OFF** — start or stop the spectral tracker (see above). Greyed out only
  when the receiver's configuration says 10489.750 MHz is unreachable — usually
  because no converter/LNB offset has been set up yet
  (**Settings ▸ Radio ▸ Converter**). If the current capture simply does not
  reach the beacon, a **Tune to 10489.750 MHz** button appears.
- **width `−` / `+`** — how far either side of 10489.750 MHz the AO-40 decoder
  searches, ±5 kHz to ±50 kHz in 5 kHz steps. Wider costs a wider capture and a
  slower sweep, so open it only as far as needed to find the beacon, then bring
  it back to ±5 kHz. At the widest setting, with TELEMETRY on and no decode,
  the decoder is the most expensive thing in the program — still comfortably
  inside the window it is searching, but a noticeable fraction of one core.
  It does not affect the spectral tracker, which uses the **park** window
  instead and costs almost nothing at any setting.
- **park `lo` / `hi`** — the lane, in +kHz above the dial, that the spectral
  tracker scans for the twin-lobe shape (shaded on the strip). Park the beacon
  inside it, clear of the DC spike, before switching ON. With AUTO armed the
  tracker also reaches down toward the centre so it can follow the beacon there
  after the loop has corrected it.
- **mini waterfall** — the slice of spectrum around the beacon, with the target
  line and, once the decoder locks, the measured frequency marked. Purely a
  picture: if the receiver is on another band the strip is blank but the plugin
  keeps working. **Double-click** it to hand-mark the beacon for APPLY.
- **TRACKER / SHAPE** — where the tracker puts the carrier, and how convincing
  the shape was (`null` depth, lobe `sym`metry, `snr`).
- **DRIFT** — the LNB's measured drift rate, and its curvature as it warms.
- **AUTO** — a running total of what the closed loop has corrected, and when it
  last acted.
- **RECEIVER / TARGET / MEASURED / DRIFT** — the dial now, the 10489.750 MHz
  target, where the beacon was actually found (from a decoder lock or your
  hand-mark), and the difference. DRIFT is green within ±200 Hz, amber to ±3 kHz.
- **CONVERTER OFFSET** — the converter/LNB offset currently in force *at the
  beacon*, and the number APPLY and AUTO write to. On a station with a
  transverter row covering 10489.750 MHz that is the row's own offset, not the
  single converter offset behind it — the same precedence the dial follows.
- **DECODE** — the AO-40 decoder's progress: `carrier → sync → CRC`, plus
  `sync N/32 err ×M` (fewest sync-word bit errors, and how many candidate frame
  alignments were seen — `×0` near the error budget means no real frame, just a
  chance hit).
- **TELEMETRY** — the beacon's own decoded status text. A valid CRC with garbled
  text is a warning no number above would catch.
- The status line under the strip is the honest "attempted vs. succeeded" count,
  like the ISM decoder's bursts/decoded line.

#### APPLY CORRECTION

**APPLY CORRECTION** writes the corrected converter offset and reopens the
receiver — the same brief interruption **Settings ▸ Radio ▸ Apply** makes. It
uses whichever measurement is current: a decoder lock if the telemetry decoded,
otherwise the beacon mark you double-clicked on the strip. From a decoder lock
it stays disabled until there have been **two** locks and the latest carried
telemetry text — a 32-bit sync within three bit errors plus a 16-bit CRC pass
by pure chance roughly once every couple of hours, and one lock is not enough to
change a setting on. After it acts, the window shows what changed and when.

Once AUTO is armed you rarely touch APPLY again — it is the manual path for the
first coarse/fine passes, and for stations where the telemetry never decodes and
the twin-lobe shape is all you have.

#### Remote and browser clients

The plugin runs on the machine the radio is on. Its readout is not sent to
remote or browser clients yet, so on those the window opens, the strip draws
from the shared spectrum, and the status line says the readout is local to the
receiving station.

---

---

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

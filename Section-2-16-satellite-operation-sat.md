# 2.16 Satellite operation (SAT)

![Satellite mode window](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/satellite.jpg)

The **SAT** button in the System box opens the satellite window: pick a bird,
lock on, and every voice and digital mode works through it with Doppler
corrected continuously. The button glows green while a lock is running, because
the correction keeps being applied whether or not the window is open.

The window has two tabs. **SATELLITES** is the picker and the live lock
described below. **QO-100** is the beacon calibration
([2.22](Section-2-22-qo-100-beacon-plugin#222-qo-100-beacon-plugin)) — a geostationary bird needs no
Doppler, but it does need its LNB offset measured, and that is the whole of
working it. Either tab carries a dot while its own work is running, and the
**SAT** button glows for both.

**The picker** lists every satellite the station tracks — the amateur group
subscription, anything you pasted into the TLE tab
([6.10](Section-6-10-tle-satellites-and-their-frequencies#610-tle-satellites-and-their-frequencies)), and the curated set — with
a search box and, once your grid locator is set, live elevation and the next
pass for each. Pick one and its published links appear: transponders,
repeaters, beacons, each with its passbands and mode, inverting transponders
marked `inv`. **TUNE** just sets the dial and mode to the link, nothing more.
**LOCK ON** is the mode itself.

**What a lock does.** The engine — not the screen — propagates the orbit with
SGP4 a few times a second and:

- **Corrects receive Doppler in the DSP.** The dial and the waterfall stay on
  the published frequency; the receiver quietly follows the moving signal. A
  NOAA APT pass, which sweeps several kilohertz, holds still on the waterfall
  while the correction readout sweeps instead — through zero exactly at
  closest approach.
- **Derives your uplink from the transponder.** Tune anywhere in the downlink
  passband and the transmit frequency follows the published mapping —
  reversed across an inverting transponder, with the sideband flipped for
  SSB, fixed for an FM bird. Split and VFO B are ignored while locked; XIT
  still works as a manual trim on the mapped uplink.
- **Pre-corrects transmit Doppler**, and keeps correcting *during* the over —
  the shift rides the transmitted IQ, so a long SSB over or an FT8 burst
  stays on frequency at the satellite from key-down to key-up.
- **Steers the antenna**, if a rotator is configured
  ([2.16.1](Section-2-16-satellite-operation-sat#2161-rotator-control)): tracks above your horizon, swings onto
  the rise azimuth in the last minute before AOS, parks after LOS.

The window shows it all live: azimuth and elevation with a compass point,
range and range rate, both corrections in hertz, the nominal downlink and the
computed uplink, and the pass in progress or the next one. Locks survive stale
elements gracefully — corrections are suspended (never frozen) and resume by
themselves when a TLE refresh brings a fresher set.

The [3D view](Section-7-6-satellites#76-satellites) joins in: the locked bird is highlighted with a
line drawn from your QTH to it — the sightline your antenna points along —
and with **AUTO** the camera flies to frame you and the satellite together and
holds the shot through the pass. The pass window there gets a **LOCK ON**
button of its own, so a satellite found by searching the globe is one click
from being operated.

**QO-100 and anything else behind a converter.** The dial is the *published*
frequency throughout, so a station hearing the 10 GHz downlink through an LNB
sets that LNB as its **Converter** offset and locks on exactly as it would on a
low-orbit bird — the transponder mapping then derives the 2.4 GHz uplink from
wherever the dial sits. What it also needs is the **Transmit** row beside that
offset ([6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig)) set to what is in the transmit line, or
transmit stays switched off: for the usual QO-100 station that is *its own
offset*, of nought.

Locking needs your **grid locator** (Settings ▸ General) and current element
sets (Settings ▸ TLE). On a CAT rig the lock still tracks, predicts and
steers the rotator, but Doppler stays uncorrected — riding a serial dial a few
times a second is not something most rigs enjoy; an IQ front end does it for
free in the DDC. And if satellite software is steering the dial through the
built-in rigctld server at the same time, the window warns you: two Doppler
corrections is one too many.

#### 2.16.1 Rotator control

![Rotator setup](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/rotator.jpg)

sdroxide points motorized antennas as a **Hamlib rotctld client** — configure
it in Settings ▸ Servers. Run a daemon next to the hardware, for example:

```bash
rotctld -m 603 -r /dev/ttyUSB0    # a Yaesu GS-232B interface
rotctld -m 202 -r /dev/ttyUSB0    # an EasyComm II controller (SatNOGS-style)
rotctld -m 1                      # Hamlib's dummy rotator, for trying it out
```

One protocol reaches everything Hamlib drives — GS-232, EasyComm, SPID,
AlfaSpid and the rest — without sdroxide needing a serial driver per
controller. The settings are the daemon's address, a minimum elevation below
which the rotator parks (set it to your local roofline), an azimuth offset for
a rotator whose north is off, the smallest movement worth commanding (motors
last longer not chasing tenths of a degree), and an optional park position.
The status line shows where the hardware actually reports itself pointing.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

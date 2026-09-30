# 2.9 The S-meter

The **S-meter** reads S0 (−127 dBm) through S9 (−73 dBm) and beyond, turning red
past S9. It shows the S-unit (for example `S9+20`) and the level in dBm.

Where the dBm normally sits you may instead see **`OVL`** in red. That is the
converter clipping: the signal reaching it is bigger than it can represent, and
everything downstream is reading a distorted version of it. The dBm is taken
away rather than shown beside the warning because it is no longer a
measurement — a clipped carrier reads *lower* than it really is, so the number
would be arguing with the warning next to it. Turn the RF gain down, or switch
in an attenuator, until it goes.

It is worth taking seriously even when nothing sounds wrong, because on FM
almost nothing will: the audio stays clean well past the point where the data
riding above it has already gone. See the RDS diagnostics tab
([2.7](Section-2-7-receiver-controls#27-receiver-controls)) for the same warning where its effects show
first.

`OVL` answers to two different measurements, and either one lights it. The
first is what sdroxide measures here, from the samples the radio sends: how many
of them sat at full scale over the last meter window. The second is the **radio's
own overflow flag**, on the few front ends that report one — a Hermes Lite 2
does. That second one matters on a direct-sampling radio, where the converter
takes a whole band at once and then hands over a narrow slice of it: a
broadcaster three bands away can be driving the ADC into its rails while every
sample that reaches sdroxide sits at a tenth of full scale, so only the board
can tell you. A Hermes Lite 2 can also be left to fix it by itself — see
**Overload protection** in [6.2.3](Section-6-2-radio-choosing-and-configuring-the-rig#623-hpsdr-network-radios).

**Board temperature.** A radio with a temperature sensor of its own has the
reading in the meter's bottom-left corner, in degrees Celsius — a Hermes-Lite 2
is the one this driver meets that reports one, on every face and in receive as
well as transmit. It is grey in normal use, amber past 55 °C and red past 70 °C.
Those are attention thresholds and not limits the radio enforces: it is the
board's own sensor beside the output stage, so it lags a key-down by some
seconds and reads below the transistors themselves. What it is good for is the
slow half — an HL2 running FT8 all afternoon heats up and stays hot, and this is
where that shows. A radio with no sensor shows nothing here.

Clicking the meter cycles three faces:

- **Needle** (the default) — an analog moving-coil instrument. The needle has a
  little inertia, so it swings into a reading and settles the way a real
  movement does.
- **Bar** — a horizontal gradient bar with a graduated scale beneath it and a
  peak-hold marker that falls back after a moment.
- **Trace** — the last fifteen seconds plotted as a scrolling graph, which is
  the one to watch for fading and QSB.

The face you pick is remembered. It belongs to the screen rather than to one
radio — it is written to `smeter_style` in the `[ui]` table of `config.toml` the
moment you click, so it survives a restart however the last session ended, and
every radio comes back up wearing it.

On transmit all three switch to a transmit meter, stacked in two rows. The top
row is **ALC**. On a rig that reports its own ALC over CAT — Icom CI-V rigs do —
that is the rig's figure, which is the one that answers "am I overdriving it";
on anything else it is sdroxide's own drive level, which is how hard the audio
being sent is driving the modulator. The two are different measurements, and on
a CAT rig driving an external radio only the rig's says anything about whether
the audio is too hot for it.

The lower row is whichever meter the rig actually gives us. Where the rig
reports a **power-output** meter it goes there, as a percentage of the rig's own
full scale rather than in watts — Icom calibrate that meter's face in percent,
with no calibrated wattage behind it, and the relation to watts moves with band,
mode, supply voltage and drive, so a wattage would look measured without being
so. It answers what the drive slider cannot: the slider is what the rig was
*asked* for, and this is what it is *delivering*. The two part company whenever
the rig folds back — heat, a high SWR, or an ATU still hunting. The ramp carries
no red, because a rig at full output is doing what it was asked; what you are
watching for is the needle falling while drive stays put.

Where there is no power meter but there is an **SWR** bridge, the lower row is
SWR instead, on a logarithmic scale with 1:1 at the left stop, 3:1 at mid-scale
and everything past 3:1 in red. Either way the SWR keeps its place as a number
in the header button. Rigs with neither show the drive row alone, grown to fill
the space.

**Hover the meter and it says what it is showing.** The face is dense — a chip,
a figure, one or two bars and a scale — and a needle sitting at 50 during an
over does not say by itself whether that is half the power, half the modulation
or something else. The tooltip names each quantity and its units, and on
transmit it says outright when the radio measures nothing: an SDR that sdroxide
modulates itself — a HackRF, a Pluto, a LimeSDR, an RTL-SDR-class transmitter —
has **no SWR bridge and no power sensor at all**, so those rows are absent
because there is nothing to put in them rather than because a reading has gone
missing. SWR and forward power appear when the radio measures them: a rig over
CAT, TCI or a LAN link, or an HPSDR board.

Where the reading comes from depends on the interface. An SDR delivers IQ and
the receiver measures the signal in its own passband, calibrated to dBm by
`cal_offset_db` in `config.toml`.

> `cal_offset_db` starts at **0**, which means an SDR's meter starts out reading
> dBFS — how loud the signal is against the converter's full scale — with a dBm
> label on it. On a receiver with plenty of gain ahead of an 8-bit converter, an
> RTL-SDR among them, its own noise sits high enough on that scale to read S9
> with nothing plugged into the antenna socket. Nothing is wrong with the
> receiver; the scale has not been told where zero is. Set `cal_offset_db` to
> the difference between what the meter shows and a level you know — a signal
> generator, or a band-noise reading you trust — and it will read in dBm from
> then on. It is one number for the station, so where two radios differ, set it
> for the one you judge signals on. Changing the front end's gain moves the
> reading with it, exactly as an attenuator ahead of a real receiver would.
>
> **Except on an SDRplay RSP**, which is the one front end here that reports
> what its own gain currently is. That figure is taken off before the reading
> is shown, so the meter is referred back to the antenna socket: it stays put
> when the gain moves, and it stays put while the RSP's own AGC — on by
> default — moves it for you. What that costs is that the numbers are tens of
> dB lower than the same RSP showed before, because they no longer have the
> front end's 20 to 60 dB of gain in them. They are the more honest number, and
> `cal_offset_db` set for an RSP before this has to be set again. See
> [15.15](Section-15-15-sdrplay-rsp-rsp11a1b2-rspduo-rspdx#1515-sdrplay-rsp-rsp11a1b2-rspduo-rspdx).
>
> The same applies with a knob more in the way when the I/Q arrives over a
> virtual audio cable from another program (PowerSDR, HDSDR): what the meter
> measures is the level that program is writing into the cable, which it has
> already put through its own gain and AGC. A reading tens of dB above the S
> meter in the program feeding it is that offset and not a fault — set
> `cal_offset_db` to the difference and the two agree.

A **CAT rig on a sound card** sends audio it
has already demodulated and levelled, so there is nothing left on this side to
measure: Icom rigs are asked for their own S-meter over CI-V instead, which is
the reading on the radio's front panel, and rigs whose CAT dialect has no meter
read fall back to the level of the audio itself — that one follows the signal
but is not calibrated in dBm, being whatever the rig's AGC left.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

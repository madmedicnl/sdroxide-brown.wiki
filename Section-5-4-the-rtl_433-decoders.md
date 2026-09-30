# 5.4 The rtl_433 decoders

Under **RTL_433 DECODERS** is a second set of decoders, from the rtl_433
project, built into SDRoxide. It adds several hundred device protocols and,
unlike the decoders above, reads **OOK** as well as FSK — which is most of what
is on the air below 868 MHz.

There is no switch: if your build has them, they decode whenever the ISM decoder
is running. All you choose is which band to listen on.

#### Bands

The band buttons pick where to listen. Pressing one selects that band **and
tunes the radio to it**, because the decoder listens inside whatever IQ the
receiver is delivering. Only one band runs at a time: they are hundreds of
megahertz apart and no receiver covers two at once.

| Band | Where it is used | What is on it |
|---|---|---|
| **433.92 MHz** | Europe, and worldwide for remotes | Weather stations, thermometers, soil and pool sensors, doorbells, garage and gate remotes, alarm contacts, PIR sensors, tyre-pressure sensors, energy monitors, remote switches |
| **868 MHz EU** | Europe | The same weather families as the decoders above, plus Fine Offset and Bresser variants they do not cover, and assorted home-automation devices |
| **915 MHz US** | North America, Australia | Acurite, LaCrosse and Oregon Scientific weather stations, tyre-pressure sensors, utility meters (ERT/SCM), Honeywell alarm sensors |
| **315 MHz US** | North America | Tyre-pressure sensors, garage and gate remotes, alarm contacts |
| **345 MHz US** | North America | Honeywell/Ademco, 2GIG and Vivint alarm sensors — door and window contacts, glass-break detectors, motion sensors |

433.92 MHz is the one worth trying first if you have never looked: it is busy
almost everywhere, and none of SDRoxide's own decoders reach it.

#### Bandwidth

**bw** is how wide a window rtl_433 gets around the band centre.

**AUTO** gives each band the width it normally needs: a quarter of a megahertz
on 315, 345 and 433 MHz, where everything is slow OOK crowded around one
frequency, and a full megahertz on 868 and 915 MHz, where the FSK devices are
faster and spread over several channels. That is what rtl_433 itself uses, and
it is the right answer nearly always.

Choose a width by hand for the two cases it is not:

- **Your receiver cannot deliver the band's own width.** A window is usable only
  across the middle three quarters of what the front end hands over, so 868 MHz
  at AUTO needs about 1.4 MHz of IQ. On a receiver giving less, the band row
  reads `too wide for the receiver's window` and nothing decodes — pick **250k**
  or **500k** and it will.
- **The device you want is further off centre than AUTO reaches.** Widening to
  **1024k** or **2048k** covers more of the band at once, at the cost of more
  work per second and a slightly higher noise floor per device.

Narrowing has the opposite catch: **250k** on 868 MHz watches 868.525 to 868.775
MHz and so hears neither of the two busy European sub-bands. The band row and
the frequency beside `rtl_433` say what is actually being watched.

The figure shown there is not always the one you picked. The window is a
whole-number division of the receiver's stream, so a request for 250 kHz out of
1.4 Msps settles on 350, and 1024 kHz out of the RX-888's 2.025 Msps takes the
whole 2025 because half of it would be too little. It is never *narrower* than
what you asked for — a lane given less than the band it was chosen for would be
deaf at the band's edges, and rtl_433's own wireless M-Bus decoder wants at
least 1.2 Msps whatever the band asks for.

#### What it adds

Broadly: **weather** (Acurite, Ambient Weather, Bresser, Ecowitt, Fine Offset,
LaCrosse, Oregon Scientific, Nexus, Rubicson, TFA and many rebadges),
**tyre-pressure sensors** from most car makers, **utility and sub-metering**
(ERT/SCM gas, water and electricity meters, Efergy and Owl energy monitors),
**security and access** (door and window contacts, PIR sensors, smoke alarms,
gate and garage remotes, key fobs), **environment** (soil moisture, pool and
fridge thermometers, air quality, lightning detectors) and a long tail of
remotes, doorbells and thermostats.

Devices appear in the same list as everything else, with `rtl_433` in the
protocol column and the device's model name beside it.

#### Where it takes over

Where both sets of decoders can read a device, rtl_433 reads it, because it
knows far more variants — fifteen LaCrosse decoders to SDRoxide's one, nineteen
Fine Offset to seven, eight Bresser to four. The channel list says
`handled by rtl_433` for those, and the panel lists them under **handled by
rtl_433**. This is why a sensor you know as `Bresser` may appear as `rtl_433`
with a model of `Bresser-6in1` — same device, better decoder. Select a band
somewhere else and SDRoxide's own decoders take 868 MHz back.

**Z-Wave and Homematic are never handed over** — rtl_433 has no decoder for
either, so those two stay with SDRoxide's own regardless of what band is
selected.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

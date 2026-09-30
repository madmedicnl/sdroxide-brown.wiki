# 5.3 What is decoded so far

**LaCrosse IT+** — the TX29-IT, TX35, TX35DTH-IT and the Conrad and TFA units
that are the same radio in a different case. Temperature, humidity where the
sensor has an element for it, and the battery state. Frames are accepted only
when the length field, the CRC-8, the BCD temperature digits and the temperature
range all agree, so a row in the list is a real reading rather than a lucky
checksum.

**Fine Offset** — the Fine Offset Electronics sensors, which are also sold as
Ecowitt, Froggit, Ambient Weather, SwitchDoc and Misol. Every frame in this
family carries *two* independent checks, a CRC-8 and a byte sum, and both must
pass — which is what makes it safe to decode on a band this busy.

- **WH51 / WN31 soil moisture** (and the SwitchDoc SM23): moisture percentage
  and cell voltage.
- **WH24 / WH65 / WS69 / HP1000 outdoor arrays**: temperature, humidity, wind
  direction and rainfall. Wind *speed* and gust are deliberately left out — the
  published reference capture contradicts itself on those two fields (it quotes a
  gust below the average, which no anemometer reports), and rather than publish a
  number derived from an inconsistency they are omitted until there is a capture
  to settle it.
- **WS80 outdoor array**: temperature, humidity, wind average, gust and
  direction, UV, light and battery voltage — the full set, and this one's
  reference capture is internally consistent.
- **WS90 "Wittboy"**: the same measurements plus the supercapacitor voltage.
- **WS85**: wind average, gust and direction, battery and supercapacitor.
- **WN34 / WN38 soil and water probes** (Froggit DP150 / DP35, Ecowitt WN34S,
  WN34L, WN34D): temperature and cell voltage.
- **WH57 lightning detector** (Froggit DP60, Ambient Weather WH31L): distance to
  the last strike, the running strike count, and what the sensor is reporting —
  a strike, interference, noise, or that it has just powered up.
- **Any other Fine Offset sensor** whose two checks pass is still listed, with its
  model or family code and its serial but no readings — a WH45 air-quality unit
  will appear as "payload not decoded". That is not a guess: a CRC and an
  independent sum both agreeing means it really is one of these sensors, and
  knowing it is there is more use than silence.

> **Rainfall on the WS85 and WS90 is not decoded**, and the row says so rather
> than reading zero. The layouts set aside five bytes for rain and name two of
> them as the total, but the only published capture of each was taken in the dry —
> so nothing there distinguishes a right guess from a wrong one, and on the WS90
> a neighbouring byte would read as a plausible 18.6 mm. A rain total read out of
> the wrong bytes is worse than no rain total. If you have one of these and it
> rains, a recording made with `--record-iq` would settle it.

**Bresser** — the Weather Center 5-in-1, 6-in-1 and 7-in-1 outdoor sensors, the
water-leakage sensor, and the units rebadged from them (Froggit among others).

- **6-in-1 family**: temperature, humidity and battery. Verified on air — the
  readings matched the actual conditions exactly. Byte 6 says which member sent
  the frame, so a **thermo-hygro** unit, a **pool thermometer** and a **soil
  probe** are each named; the soil probe reports moisture on its own sixteen-step
  scale rather than a humidity percentage.
- **7-in-1 / 3-in-1 / 8-in-1**: temperature, humidity, wind average, gust and
  direction, rainfall, light and UV. The frame is whitened and every field is
  BCD; a sensor without an anemometer or a light cell sends `0xf` digits and
  those readings are simply absent rather than reported as zero. The
  **air-quality** members of the same family (CO₂, HCHO/VOC) are named as present
  but not read — those are not weather measurements.
- **5-in-1**: temperature, humidity, wind average, gust and direction. Rainfall is
  left out: it is two BCD bytes whose digit order no published capture states a
  value for, and a rain total with its digits reversed is worse than none.
- **Water-leakage sensor**: wet or dry, the channel, and the battery state. It
  measures nothing, so it has no readings — only a state.
- A Bresser **rain gauge** shares the framing with a payload meaning something
  else; it is listed as present without a reading.

> **The 7-in-1 is the weakest frame in the band that SDRoxide accepts**, and worth
> knowing as such. A 5-in-1 carries about a hundred bits of redundancy and a
> leakage sensor a 16-bit CRC plus five checkable flag bits; a 7-in-1 has a
> 16-bit digest and nothing else, so one random burst in 65 536 passes it before
> any other check. Everything the format offers on top is taken — the sensor-type
> nibble must be a documented one, every BCD field must be wholly decimal or
> wholly `0xf`, and a value outside the range its sensor can produce fails the
> whole frame rather than being dropped on its own — which together gets it to
> around one in 200 000. This is what the **heard count** in the device list is
> for: a device seen once may be a lucky digest, one seen fifty times is really
> there.

These sensors run at **8.2 kbaud** — less than half the Fine Offset rate — behind
the same channel, preamble and sync word. That mattered more than it sounds: see
the note below.

**Z-Wave** — the European 868.42 MHz channel at the 9.6 kbit/s rate, which is
Manchester-coded and so needs a decoder that slices at 19 200 chips a second
rather than at the data rate. Each report names the **home identifier**, the
**source and destination nodes** and the frame type, because Z-Wave encrypts at
the application layer and not the link layer: the mesh has to be able to route a
frame without opening it, so the routing header is in clear even on a secured
network. The command class is named where it is a familiar one. A frame carrying
a secured command class is marked `payload encrypted` — SDRoxide holds no keys.

This one was not transcribed from a write-up: the frame layout was derived from a
capture taken off the air with `ism_forensics`, and confirmed by its own checksum
reproducing.

**Homematic BidCoS** — 868.3 MHz, recognised and **reported as present, not
read**. The recognition is solid: a 32-bit sync word at the right rate and
deviation. The contents are obfuscated by the protocol, and rather than derive a
de-obfuscation from prose and apply it to a single unverifiable capture — which
would produce device addresses that look authoritative and might be nonsense —
the frame is listed with its bytes and no interpretation.

**Unidentified bursts** — the `UNKNOWN` button. Off by default. With it on, every
burst that gates but matches no decoder is listed anyway, **classified** and
described by what could be measured about it:

| Class | Decided by |
|---|---|
| `2-FSK` | two tones, constant envelope |
| `OOK` | the envelope is keyed down to the channel's own noise floor |
| `chirp` | the frequency sweeps instead of settling on tones |
| `carrier` | too little frequency spread to be two tones |

None of that needs a symbol rate to have been recovered, which matters because a
chirp has none to recover. The row also carries the deviation, the rate, and —
where the burst is framed — the two bytes immediately after its preamble. Those
two bytes are the sync word for every protocol in this band, so they identify the
**protocol** even when nothing can read it, and they are used as the device
identity so repeats collapse into one row with a count. A chirp or a carrier has
no preamble to derive one from, so those are listed by rounded frequency instead.

> **On-off keying is measured differently.** The symbol-rate
> estimator used everywhere else counts how often the *frequency* crosses the
> carrier — the right measurement for a constant-envelope signal that moves its
> frequency, and the wrong one for a signal that does the opposite. Over the
> silent half of a keyed burst the discriminator is reading noise. So a burst
> classified `OOK` has its rate taken from the envelope instead, as the shortest
> keying element or as the interval between rising edges, whichever verifies
> itself better — the second being what pulse-width coding needs, which is what
> nearly every cheap remote and sensor on these bands actually uses.

That is how the 868 MHz band around this author's bench turned out to hold a
`2c4c` emitter at 10 kbaud that heartbeats every 60 seconds and a `d391` one —
`0xd391` being the factory default sync word of the TI CC1101, which a great many
cheap 868 MHz devices never change. Neither is decoded. Knowing they are there,
how often they speak and what to search for is most of the way to finding out
what they are.

Wireless M-Bus and LoRa recognition are not implemented yet.

> **Why a sensor can be plainly visible and still not decode.** Each protocol
> declares a symbol rate, and the bit slicer used to search only ±20 % around it.
> A Bresser sensor at 8.2 kbaud therefore stayed invisible on the very channel it
> shares with the 17.24 kbaud Fine Offset family — its sync word sitting in the
> trace with nothing ever slicing at a rate that could see it. The slicer now also
> tries the rate **measured from the burst itself**, which is what a sync word and
> a CRC are for. If you are writing a new protocol module, this is why the
> `sym` column in `ism_replay --survey` matters more than the nominal rate in any
> datasheet.

> **On encrypted meters:** when wireless M-Bus support arrives, most modern
> German and Austrian meters will still only report their manufacturer, serial
> and device type — their readings are AES-encrypted and SDRoxide holds no keys.
> That is a useful meter inventory, but it is not a meter reading.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

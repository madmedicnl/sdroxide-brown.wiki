# 6.2 Radio: choosing and configuring the rig

In the native application the very top of the tab carries the **radio
roster** — one button per radio, with the same TX / warning / mute markers as
the main window's tab strip, the **ON**/**OFF** switch that opens or closes each
radio's interface without disturbing anything on this page, an **×** on every
radio but the first, and **+** to add one
([§2.17](Section-2-17-running-more-than-one-radio#217-running-more-than-one-radio)). Everything below the
roster configures the **highlighted** radio; click another button and the whole
application switches to that radio, this dialog included. The **Name** box
under the buttons renames the highlighted radio's tab — left empty, the tab
names itself after the interface selected below.

**Radio interface**, under the roster, selects how sdroxide talks to your
radio. Everything below the selector changes to match the choice:

- **SoapySDR** — a SoapySDR device (wideband IQ). The default, and listed only
  when SoapySDR support is compiled in. See [6.2.1](Section-6-2-radio-choosing-and-configuring-the-rig#621-soapysdr-devices).
- **HPSDR (network)** — an OpenHPSDR (Hermes/Metis) Ethernet SDR on the LAN. See
  [6.2.3](Section-6-2-radio-choosing-and-configuring-the-rig#623-hpsdr-network-radios).
- **CAT / Audio** — a CAT-controlled radio with audio over a USB sound card. See
  [6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio).
- **TCI (network)** — a TCI server such as ExpertSDR3 or Thetis. See
  [6.2.4](Section-6-2-radio-choosing-and-configuring-the-rig#624-tci-network-expertsdr3-and-thetis).
- **SmartSDR / FlexRadio (network)** — a FLEX-6000 or FLEX-8000 on the LAN. See
  [6.2.6](Section-6-2-radio-choosing-and-configuring-the-rig#626-smartsdr-flexradio-network-radios).
- **Icom LAN (network)** — an Icom on its own Ethernet or WiFi port: IC-7300MK2,
  IC-705, IC-7610, IC-7760, IC-7851, IC-9700, IC-905, IC-R8600. Control, audio and the radio's
  spectrum scope over one network connection, with no serial cable and no sound
  card. See [6.2.10](Section-6-2-radio-choosing-and-configuring-the-rig#6210-icom-lan-network-radios).
- **RTL-SDR (USB)** — an RTL2832U dongle, driven by sdroxide's own USB driver
  with no SoapySDR involved. See [6.2.5](Section-6-2-radio-choosing-and-configuring-the-rig#625-rtl-sdr-usb-dongles).
- **RTL-SDR over rtl_tcp (network)** — the same dongle plugged into another
  machine — a Raspberry Pi at the antenna, say — and published with `rtl_tcp`.
  See [6.2.11](Section-6-2-radio-choosing-and-configuring-the-rig#6211-rtl-sdr-over-rtl_tcp-network-dongles).
- **SpyServer (network)** — a receiver published with Airspy's `spyserver` or
  one of the servers that speak the same protocol: an Airspy, an Airspy HF+ or
  an RTL-SDR behind it. Wideband I/Q, receive only. See
  [6.2.14](Section-6-2-radio-choosing-and-configuring-the-rig#6214-spyserver-network-receivers).
- **SpyServer VFO+FFT, low bandwidth (network)** — the same servers in the mode
  that fits down a WiFi or cellular link: a narrow I/Q stream that follows the
  dial, plus the server's own FFT of the whole band for the full-band strip.
  See [6.2.14](Section-6-2-radio-choosing-and-configuring-the-rig#6214-spyserver-network-receivers).
- **KiwiSDR / Web-888 (network)** — one of the ~870 receivers published on
  `rx.kiwisdr.com`, or a private one on the same firmware. A ~12 kHz I/Q window
  that follows the dial, plus the receiver's own 0–30 MHz waterfall for the
  full-band strip. Receive only. Browse the public ones with **PUBLIC SDR** and
  open one as a radio: see
  [15.21](Section-15-21-public-sdrs-on-the-internet-kiwisdr-web-888-spyserver#1521-public-sdrs-on-the-internet-kiwisdr--web-888-spyserver).
- **RX-888 (USB)** — an RX-888 Mk1 / Mk2 direct-sampling receiver, likewise
  driven directly over USB, with its firmware bundled and uploaded for it. On a
  Mk2 the built-in R828D tuner is driven too, so the receiver covers VHF and UHF
  as well as HF and switches between its two antenna ports on its own. Both the
  ADC clock and how much of the digitised band the panadapter shows at once are
  selectable — up to all of it. See [15.20](Section-15-20-rx-888-mk1-rx-888-mk2#1520-rx-888-mk1--rx-888-mk2).
- **Airspy HF+ (USB)** — an Airspy HF+ Dual, Discovery or Ranger, driven by
  sdroxide's own USB driver with no SoapySDR and no libairspyhf involved. See
  [6.2.9](Section-6-2-radio-choosing-and-configuring-the-rig#629-airspy-hf-usb).
- **Airspy R2 / Mini (USB)** — an Airspy R2 or Mini, driven by sdroxide's own
  USB driver. A different receiver from the Airspy HF+ above, with its own
  interface. See [6.2.13](Section-6-2-radio-choosing-and-configuring-the-rig#6213-airspy-r2--mini-usb).
- **HydraSDR RFOne (USB)** — a HydraSDR RFOne, driven by sdroxide's own USB
  driver with no SoapySDR and no libhydrasdr involved. A fork of the Airspy R2
  above rather than a relative of it, and its own interface for that reason:
  the two cannot drive each other's hardware. Three RF sockets and seven sample
  rates. See [6.2.18](Section-6-2-radio-choosing-and-configuring-the-rig#6218-hydrasdr-rfone-usb).
- **HackRF One / Pro (USB)** — a HackRF One, HackRF Pro, Jawbreaker or rad1o,
  driven by sdroxide's own USB driver with no SoapySDR and no libhackrf
  involved. The one USB interface here that transmits, and half duplex. See
  [6.2.12](Section-6-2-radio-choosing-and-configuring-the-rig#6212-hackrf-one--pro-usb).
- **SDRplay RSP (USB)** — any RSP, through the vendor's API service. See
  [6.2.8](Section-6-2-radio-choosing-and-configuring-the-rig#628-sdrplay-rsp-usb).
- **PlutoSDR (network)** — an ADALM-Pluto, driven by sdroxide's own IIOD client
  with no SoapySDR and no libiio involved. See
  [6.2.7](Section-6-2-radio-choosing-and-configuring-the-rig#627-plutosdr-adalm-pluto).
- **ELAD FDM-DUO / FDM-S (USB)** — an ELAD FDM-DUO, FDM-DUOr, FDM-S2 or FDM-S1,
  driven by sdroxide's own USB driver. On an FDM-DUO this one interface covers
  the whole radio: the wideband receiver, the CAT control link and the transmit
  sound card. See [6.2.16](Section-6-2-radio-choosing-and-configuring-the-rig#6216-elad-fdm-duo--fdm-s-usb).
- **LimeSDR + LimeRFE (LimeSuite)** — the LimeSDR family through LimeSuite,
  full duplex both ways, and the LimeRFE front end that no other path can reach:
  its band filters, LNA, amplifier and transmit/receive relay follow the dial.
  On a two-chain board the second receiver can carry a second aerial, nulling a
  local noise source or filling in fades.
  See [6.2.17](Section-6-2-radio-choosing-and-configuring-the-rig#6217-limesdr-family--limerfe-limesuite).
- **RigExpert Fobos SDR (USB)** — a Fobos SDR, through RigExpert's own libfobos.
  Three inputs that behave as different radios: an RF port through the tuner,
  and two HF ports that direct-sample with no local oscillator at all and are
  tuned entirely in software. Both HF ports at once are combined by the same
  adaptive filter the RSPduo and LimeSDR use.
  See [6.2.20](Section-6-2-radio-choosing-and-configuring-the-rig#6220-rigexpert-fobos-sdr-usb).
- **USB audio radio (sound card)** — a radio with no control port: a handheld,
  a walkie, a USB dongle rig. Its audio comes in on one sound card, transmit
  audio goes out on another, and the radio keys itself on VOX. See
  [6.2.21](Section-6-2-radio-choosing-and-configuring-the-rig#6221-usb-audio-radio-sound-card-only).

There is no auto-detect: you pick the interface, and an interface that cannot be
opened falls back to a silent source rather than guessing at another one.

> After changing the radio interface, serial port, sound format, or
> radio-audio device, press **Apply / reconnect** at the bottom of the Radio
> tab (or under the CAT radio-audio settings on the General tab). sdroxide
> rebuilds the radio live — no restart. If the new interface can't be opened,
> the previous one keeps running and an error is shown; your tuning resets to
> the new radio's default frequency, as it would on a fresh start.

**Apply / reconnect is for *changing* the radio, not for attaching it.** If the
radio you already configured isn't there when sdroxide starts — a network rig
still booting, ExpertSDR3 launched a moment later, a USB cable plugged in
afterwards — sdroxide keeps trying it in the background and attaches by itself,
retrying at first every second and then more slowly. The same happens if the
link drops mid-session: it reconnects when the radio comes back.

**Converter** and **Offset**, under the interface selector, are for an external
frequency converter in the antenna line — an HF upconverter such as the Ham It
Up or SpyVerter, a transverter, or a satellite LNB. Pick a converter from the
list and the offset fills itself in; pick nothing and type one, which the list
then shows as **Manual**. That entry is a label rather than a choice — it says
what the box reads when the offset is not one of the presets, and cannot be
picked; the **Offset** field below is always editable, which is where any other
converter goes in.

The offset is **in hertz**, and it is the same number, with the same sign, that
the converter's own documentation and every other SDR program (SDR++, SDR#,
GQRX) states: how far the converter moves the signal on its way to the receiver.
A Ham It Up is `125000000`. Positive means an upconverter — you type 10.1008 MHz
and sdroxide quietly sends the receiver to 135.1008 MHz. Negative means a
down-converter: a universal Ku-band LNB is `-9750000000`, so a 10.489 GHz
downlink is received at 739 MHz while the dial reads 10.489 GHz. A transverter
follows the same rule — one working 2 m into a 28 MHz I.F. is `-116000000`,
because the radio ends up on dial + offset and 144 − 116 = 28. Dragging the
box trims a hertz at a time, which is what a converter whose oscillator is a
little off wants. The offset takes effect when you press **Apply / reconnect**,
not as you type it.

Applying it does not move the receiver. At the moment you set it up you are
listening to the converter's *output* — 739.494 MHz through a 9750 MHz LNB — and
saying what is in front of the radio re-labels that signal as what it really is:
the dial jumps to 10489.494 MHz, the front end stays exactly where it was, and
you carry on hearing what you were hearing. (What it must not do, and used to:
ask the radio for 739.494 minus 9750 MHz, which is not a frequency. The radio
clamped to the bottom of its range, the dial was left outside the converted
receive range, and every tune after that was refused as "outside this radio's
receive range".)

Everything downstream follows the dial, not the hardware: band buttons, the band
plan, memories, the logbook, cluster and PSK Reporter spots, what gets uploaded
after a digital contact, and the tuning range quoted if you ask for a frequency
the radio cannot reach. Nothing needs a second correction anywhere.

**Transmit**, the row under the offset, is where you say what is in the
*transmit* line — because a converter is a receive accessory and sdroxide cannot
see what the other half of your station looks like. Three answers:

- **Off while converting** (the default). Nothing is transmitted while an offset
  is set. Right for a receive-only accessory: a dongle behind a Ham It Up has no
  transmitter, and a transceiver behind one would key up 125 MHz away from the
  frequency on the dial — legal on 30 m, an aeronautical band up there.
- **Through the same converter.** One box converts both ways: a transverter.
  Transmit takes the same offset as receive and follows it when you trim it, so
  a 23 cm transverter with a 144 MHz I.F. works 1152 MHz below the dial in both
  directions.
- **Its own offset**, with a hertz box beside it, when the transmit line is
  different from the receive one. **Nought is the common case**, and it is the
  QO-100 station: the 10 GHz downlink comes through an LNB (`-9750000000` on
  receive) while the 2.4 GHz uplink leaves the radio directly, so transmit is not
  converted at all and the radio keys on the frequency shown. A transmit
  converter that takes an I.F. *up* is a negative number, on the same sign rule
  as the receive offset: the radio works below the dial.

The amateur-band check still applies on top, on the frequency you are actually
transmitting on, and so does the radio's own transmit range — quoted in dial
numbers, with the transmit offset taken off.

**Working QO-100** (or any other split-band satellite) needs one more thing: the
transmit frequency, which is nowhere near the dial. Two ways to get it there —
switch **Split** on and put the uplink on VFO B (2400.050 MHz for a downlink of
10489.550), or lock onto the satellite ([2.16](Section-2-16-satellite-operation-sat#216-satellite-operation-sat)) and let
the transponder mapping derive the uplink from wherever you tune the downlink,
which is what you want for anything that moves. Receive is torn down for the
length of an over on a half-duplex front end, so you will not hear your own
downlink while transmitting — unless the radio is a Pluto or LibreSDR on real
Ethernet, where **Full duplex**
([6.2.7](Section-6-2-radio-choosing-and-configuring-the-rig#627-plutosdr-adalm-pluto)) keeps the receiver running through it.

A few things to know:

- **Taking the converter back off is not symmetrical.** The dial is on the sky
  frequency by then, and the bare radio usually cannot reach it — a Pluto tops
  out at 6 GHz. sdroxide moves the dial to the nearest frequency the radio does
  cover and says so in a notice, rather than leaving you with a dial that
  refuses every tune; type where you actually want to be.
- **Frequencies you saved before setting the offset are now wrong.** If you have
  been doing this arithmetic by hand, your memories, band stacks and last-used
  frequency all hold the receiver's numbers (135.1008 MHz). Once the offset is
  set those are read as dial frequencies and everything jumps 125 MHz. Re-enter
  them once and they stay right.
- **RTL-SDR Blog V4 owners:** the V4 has an upconverter of its own that switches
  in below 28.8 MHz. A positive offset is fine — the converter's output lands
  well above that — but a *negative* offset that drops the hardware frequency
  below 28.8 MHz would be shifted a second time by the dongle.
- **This is not the field for a rig with a shifted I.F.** A radio whose own menu
  has moved its receive I.F. off zero — an Elecraft with `RX SHFT` at `8.0` —
  still displays and transmits the real frequency; only the samples on the sound
  card have moved. Putting that 8 kHz here retunes the radio instead, and the
  display comes out 8 kHz *wrong* rather than corrected. Use **I/Q centre
  offset** on the CAT tab
  ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)) for that.
- **Nor for a second radio watching this one's I.F. output.** That offset
  describes where a *different* receiver is listening, and belongs in the
  **Panadapter** section below
  ([6.2.15](Section-6-2-radio-choosing-and-configuring-the-rig#6215-panadapter-borrowing-another-radios-receiver)).

This has been tested against sdroxide's own simulated front ends, not against a
physical converter. If you have one, reports are welcome.

**Transverters**, below the transmit row, are the other half of the same idea
and the one a multi-band station wants. **Offset** above is one answer for the
whole dial — an upconverter or an LNB is in front of *everything* — while a
transverter is in front of one band and the radio is on its own below it. The
table holds up to ten rows, and each has:

- a tick, which takes that box out of the line without losing the row;
- a **name**, which is what the log line says when the dial selects it;
- the **band** it works, low and high, **in megahertz and on the dial**:
  `144` to `148` for 2 m;
- its **offset**, on the same sign rule as everything else here — the radio ends
  up on dial + offset, so a transverter that brings a band down to an I.F. is
  negative. 2 m into a 28 MHz I.F. is `-116`, because 144 − 116 = 28. Drag it to
  trim an oscillator that is a little off;
- what is in the **transmit** line: *Off while converting* for a receive
  converter, *Through the same converter* for a transverter that works both
  ways;
- a **max drive**, as a percentage of full. This is the row's most important
  field: a transverter's I.F. input takes milliwatts, and the drive that is
  right for the radio's own bands will destroy it. Your Drive setting is held
  *under* this rather than moved, so the number you use on HF is still there
  when the dial leaves the transverter's band.

Rows are tried in the order they are listed, and a dial no row covers falls
through to the single **Offset** above and then to the bare radio — which is
what keeps HF working on a station whose only converter is a 2 m transverter.
Everything downstream follows the dial as it always has: the band buttons, the
band-plan strip, the logbook, spots, the transmit gate, and on an HPSDR board
with anything on its open-collector outputs, the control word the accessory
switches its filters, relays and transverters with — that follows the frequency
on the air, not the intermediate frequency the radio is sitting on, on both
protocols.

Two things the table does not do, on purpose. It does not switch the radio's own
PA off or hold its T/R relay in receive — on a Hermes-Lite that is the **PA
enable** switch on the HPSDR page ([6.2.3](Section-6-2-radio-choosing-and-configuring-the-rig#623-hpsdr-network-radios)),
which turns the onboard amplifier off and leaves transmit at the low-power RF1
output, which is how an external amplifier or a transverter is driven. And it
does not choose the receive port: that is remembered **per band** already, so
selecting the transverter's antenna once on the band leaves it there
([6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig)). On a Hermes-Lite 2 with an
HL2IOBoard that means its **IO board RX input** — offered on the ANT control
once the setting is moved off *Radio's own input* ([6.2.3](Section-6-2-radio-choosing-and-configuring-the-rig#623-hpsdr-network-radios)).

**RX range** and **TX range**, below the offset, are where you tell sdroxide
which frequencies this radio actually covers. They are **in megahertz**, written
low-high and separated by commas — `144-146, 430-440`, which is
144000000-146000000 Hz and 430000000-440000000 Hz. (The offset above them is the
one field on this tab in hertz.) Edges may be as fine as a hertz: `10.1-10.15`
and `144.0-144.035` are both fine. An entry that doesn't parse is named in red
under the box, and the ranges take effect on **Apply / reconnect** like the
offset.

A band that falls entirely outside the receive range in force gets a greyed-out
button in the band/mode menu; hover it and it names the range and says whether
that range came from this box or from the device, which is the difference
between something you can widen and something you cannot. A band the radio
reaches only *part* of keeps its button — a receiver that covers 50.1–51 MHz has
6 m, whatever its edges say.

Leave both empty — the default — and sdroxide uses whatever the device says
about itself. There are two reasons to fill them in:

- **The device says nothing.** Publishing a tuning range is optional in
  SoapySDR, and a good many drivers never implement it; `sdroxide --probe` shows
  `not published by this driver` for those. An unpublished range is treated as
  *unknown*, not as *nothing* — the driver is taken at its word, every band
  button stays live and transmit is allowed — so a transceiver whose driver is
  silent, such as the SXceiver, works without touching these boxes at all. Fill
  them in when you would rather have a limit than none.
- **What it says is the button, not the radio.** A transceiver whose filters, PA
  and antenna port cover one band often reports whatever its synthesiser can
  reach. Stating the real range holds the dial and the transmit gate to the
  hardware you actually have.

Two things a stated TX range is not. It is not a licence: transmitting outside
the amateur bands is refused whatever you write here, unless you have set
`tx_ham_only = false` in `config.toml`. And it does not give a receive-only
device a transmitter — a device with no TX channel stays receive-only.

Ranges are **dial frequencies** — the numbers you read on screen, on your side
of any converter offset. State the band you tune: a 2 m transverter on a 28 MHz
I.F. gets `144-148`, not `28-32`, whatever the offset says. Only the device's
own published ranges are in the hardware's domain, and those are moved onto the
dial before yours replace them. (Before 1.6.3 a stated range was read as a
hardware one and the offset was applied to it too, which put the limit an offset
away from the band it named.)

They also belong to the **interface** they were typed for, not to the tab. Change
**Radio interface** and the two boxes reload with whatever you had stated for the
one you have just moved to — empty, on an interface you have never stated
anything for. What you typed for the interface you left is kept and comes back
with it. That matters most when a tab is pointed at a public receiver
([15.21](Section-15-21-public-sdrs-on-the-internet-kiwisdr-web-888-spyserver#1521-public-sdrs-on-the-internet-kiwisdr--web-888-spyserver)), which
brings a range of its own: the transceiver that was in the tab gets its own
ranges back when you switch the interface back to it.

**Antenna is**, the last row of the block, says where this radio actually
listens from. *At the station* — the default — means the antenna is yours, so
your own locator (**My grid**,
[3.2.1](Section-3-2-ft8-ft4-and-ft2#321-one-time-setup-your-callsign-and-grid)) describes it. *Somewhere else*
takes a Maidenhead locator beside it, and everything this radio hears is then
reported from **that** square: PSK Reporter, WSPRnet and FreeDV Reporter, and
the position the ADS-B and AIS charts measure ranges from.

Set it for an online receiver, or for your own set up on a hilltop — anything
whose antenna is not where you are. Picking a receiver under **PUBLIC SDR**
fills it in for you from the directory
([15.21](Section-15-21-public-sdrs-on-the-internet-kiwisdr-web-888-spyserver#1521-public-sdrs-on-the-internet-kiwisdr--web-888-spyserver)).

Left *Somewhere else* with the locator empty — which is what a directory entry
that publishes no position gives you — **nothing this radio hears is reported at
all**. That is deliberate: a report has to say where it was heard, and reporting
somebody else's antenna from your own square is worse than not reporting it.

Like the ranges above, it belongs to the interface it was typed for: changing
**Radio interface** puts it back to *At the station*, because where the antenna
was belonged to the receiver you have just left.

**Transmit drive by band** is a calibration table, one trim per band, that makes
one **Drive** setting mean one output power everywhere. Every amplifier has a
different gain on every band — 10 m typically wants several decibels more drive
than 40 m for the same watts out — so without it a constant output across bands
means remembering a different Drive number for each and setting it by hand on
every band change.

To calibrate: put Drive where you want it on the band that needs the *most*
drive (usually the highest one you work), and measure the output there. Then go
to each other band, measure again, and type in how much that band is *over* —
`-3.0` on a band making twice the power, `-6.0` on one making four times.
Nothing but the bands you touch is affected: zero, the default everywhere, is
no trim at all.

The numbers are decibels of **output power** — what a wattmeter reads — not
"drive units", so the same table means the same thing whether the drive control
scales sdroxide's own modulator (an HPSDR board, a Pluto, a SoapySDR device) or
commands the rig's power setting over CAT, TCI or a LAN. The range is −20 to
+6 dB, and the trim applies to voice, digital modes and **TUNE** alike.

It follows the band you would **transmit** on, split and repeater shift
included, and it is the band on the **dial**: behind a transverter that is the
converted band, because that is the amplifier being calibrated. What the
transverter's own I.F. input can take is a separate and harder limit — the
row's **max drive** in the table above — and that still wins over anything set
here. **CLEAR ALL** puts the whole table back to no calibration. Changes apply
immediately; no reconnect.

#### 6.2.1 SoapySDR devices

![The Radio tab with the SoapySDR interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-soapysdr.jpg)

With the **SoapySDR** interface the tab shows the controls the device itself
exposes, and nothing it does not:

- **RX gains** — one slider per gain element (dB, with the device's own limits).
  A rig with no software-adjustable gains says so instead, as in the screenshot
  above.
- **TX gains** — transmit gain sliders, if the device has them.
- **Antennas** — an **RX** drop-down when the device has more than one receive
  port, and a **TX** one when it has more than one transmit port. A LimeSDR
  receives on `LNAH`/`LNAL`/`LNAW` and transmits on `BAND1`/`BAND2`; a HackRF
  has a single `TX/RX` port and gets no drop-down at all.

> **The antenna is remembered per band, everywhere it can be chosen.** Whichever
> front end you are on — an Icom's ANT1/ANT2, an RSPdx's A/B/Hi-Z, a LimeSDR's
> LNA ports — the socket you pick is remembered against the band you picked it
> on, and put back the next time the dial crosses into that band. It survives a
> restart, and a memory channel stored while the radio is on a socket carries
> that socket with it and selects it again on recall — and **EDT** on the
> channel is where you change your mind about which one that should be
> ([2.12](Section-2-12-memory-channels#212-memory-channels)). A band you have never chosen a socket on is
> left exactly where the radio already is, so nothing moves a relay for you
> until you have said what belongs on that band. **Each VFO remembers its socket
> too**, which is what lets you keep A and B on different sockets at the same
> end of one band; a change of band hands the choice back to the band
> ([2.5](Section-2-5-vfos-split-and-the-sub-receiver#25-vfos-split-and-the-sub-receiver)).
- **Stream** — **Sample rate** and **Baseband filter**, listing the values this
  device says it accepts. Both default to leaving things as they were: the rate
  falls back to the app-wide `sample_rate`, and the filter to whatever the
  driver picks for itself (usually derived from the rate, and usually right).
  Changing either reopens the radio.
- **<driver> settings** — every setting the driver publishes, drawn from what it
  says about itself: a HackRF's `bias_tx`, an RTL-SDR's `direct_samp`, an RSP's
  `rfnotch_ctrl`. sdroxide does not know what any of them mean, which is the
  point — a radio it has never heard of still gets the controls its driver
  author wrote. Switches appear as tick boxes, settings with a fixed set of
  values as drop-downs, and everything else as a text box; hover a name for the
  driver's own description. These take effect on the running radio as soon as
  you touch them, and are remembered for the next start.

> A driver is free to refuse a setting — a key that moved between versions, a
> hardware revision that lacks it, a value it will not take. It says so in a
> notice rather than failing quietly, and the rest are still applied.

Whichever ports and gains you pick are remembered in `session.json` and set
again the next time you start, and re-applied if the radio drops out and the
engine reconnects it — a freshly opened device is on whatever port and gains its
driver defaults to, which need not be the feedline you were listening on or the
levels you had settled on against your own noise floor. A gain stage your
current front end does not have is kept rather than discarded, so switching back
to the radio it belongs to brings it back; one outside this device's range is
clamped to what it can do. To pin the ports at start instead — on a headless
server, where nobody is at the machine to pick — use `--antenna` and
`--tx-antenna`; `--probe` lists the names a device offers.

A **remote client** gets this tab too, filled in from the server's own
`radio.json` rather than from any file beside the screen: the gains, the
antennas and every setting the interface has, applied to the running device and
saved where the radio is ([8.4](Section-8-4-what-to-know#84-what-to-know)). What stays behind is the
choice of interface and the buttons that scan a bus or test an address — those
ask about a machine, and from a remote client it would be the wrong one.

The cyan heading above the gains names the device that is *open right now*, not
the one selected — which is why the screenshot still reads
`TCI 127.0.0.1:50001 (192 kHz IQ)`: the interface has been switched to SoapySDR
but **Apply / reconnect** has not been pressed yet.

Which device to open comes from `config.toml` (`device_args`) — for example
`device_args = "driver=hackrf"`; an empty value uses the first device found. You
can also override it on the command line with `--device`. The sample rate is on
this tab, but `--rate` still wins over it, and an untouched **Stream** section
leaves the app-wide `sample_rate` in charge exactly as before.

**Why your VFO does not sit in the middle of the waterfall.** On a SoapySDR
device with a wide enough span, sdroxide parks the hardware LO a quarter of the
span *above* the dial and tunes down to the signal in software, so your VFO
marker sits a quarter of the way in from the left rather than dead centre. That
is deliberate. Most SoapySDR hardware mixes straight to baseband, which piles
its own LO leakage, converter offset and flicker noise up at the centre of the
span — precisely where the dial would otherwise be. A narrow mode never notices,
because that junk falls outside the demodulator's passband, but an FM
discriminator has no passband to hide behind: on a HackRF One tuned straight
onto a strong FM broadcast station, the offset measures about the same amplitude
as the station itself, and what comes out of the speaker is static. Moving the
LO clear of the dial is worth about 14 dB of recovered signal over simply
subtracting the offset, so sdroxide does both. Narrow streams (under 1 Msps) and
devices whose analogue filter is too narrow to reach the offset keep the LO on
the dial and rely on the offset subtraction alone.

The whole span is still yours — three quarters of it now sits above the dial,
which is where band activity usually is — and the LO moves only when the dial
would otherwise leave the usable span or come too close to the centre. Other
interfaces (RTL-SDR, HPSDR, TCI, CAT) are unaffected: none of them puts the dial
on a dirty LO.

#### 6.2.2 CAT radios (serial control + USB audio)

![The Radio tab with the CAT / Audio interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-cat.jpg)

A CAT radio is controlled over a serial port while its audio arrives over a USB
sound card — chosen at the foot of this tab under **Radio audio (sound card)**,
separately from your computer's own speakers and microphone
([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)).

**Radio audio (sound card)** — below the control settings, and only for this
interface: every other backend carries its audio in the same stream as its I/Q
and needs no card at all.

- **From radio (RX)** — the capture device carrying the radio's receive audio.
- **To radio (TX)** — the playback device carrying your transmit audio to the
  radio.
- **Apply / reconnect** — reopens the rig with the chosen cards, without a
  restart.
- **Receive audio gain** — a fixed trim, in decibels, on everything this radio
  sends to the speakers, on top of the volume control. Leave it at 0 dB unless
  the radio is quiet at full volume: the volume rail's top is the audio *as it
  arrives*, so it can turn a radio down but never up, and some transceivers' USB
  sound output sits well below full scale — a Yaesu on CAT is the usual case. Go
  up 6 dB at a time. Too much clips: the audio is limited at full scale rather
  than allowed to wrap round, so overdoing it sounds harsh rather than loud.
  Recordings are taken ahead of it and are not affected, which is the same rule
  the volume control follows. It takes effect as you type — no **Apply**.

All four belong to *this radio*, which is why they are here rather than on the
General tab where they used to be (issue #474): a station running two rigs at
once is running two sound cards at once, and one pair of pickers on a shared
page could only ever describe one of them. In `radio.json` they are
`radio_audio_in`, `radio_audio_out` and `rx_audio_gain_db`, and they always
were — only the page they were edited on was wrong.

Device names include the manufacturer, model, ALSA card id, and USB id — for
example `C-Media Electronics Inc. USB Audio Device, USB Audio [Device · 0d8c:0012]`
— so two identical adapters can be told apart. Where the operating system itself
hands out the same name twice (Windows and macOS do, and two Icoms are two of
the same USB codec) the second one carries a short tag of its own, as in
`USB Audio CODEC [#a3f1]`. The tag comes from the device rather than from the
order it was found in, so it stays the same across restarts and a radio keeps
the sound card it was given.

> **IQ needs a stereo device.** IQ format requires a two-channel capture
> interface (I and Q). A mono USB audio adapter cannot carry IQ; if you pick one
> for IQ, sdroxide refuses it and shows a warning banner. Use a stereo line-input
> interface for IQ, or choose **Demod audio**.

On a PipeWire system, the desktop audio server can hold a USB radio codec's
capture device open, which intermittently blocks sdroxide from opening it (the
symptom is silent receive and a "waiting for spectrum" panadapter). For a
sound card dedicated to the radio, the reliable fix is to tell WirePlumber to
stop managing that card, leaving it for sdroxide. Create a drop-in such as
`~/.config/wireplumber/wireplumber.conf.d/51-radio.conf` that disables the
card, then restart WirePlumber. See [troubleshooting](Section-14-troubleshooting#14-troubleshooting).

**Sound format** — how the radio's audio is interpreted:

- **Demod audio** — the radio sends already-demodulated (mono) audio. The
  panadapter shows a narrow slice of the audio band mapped to RF, whose width is
  set by **Panadapter BW**. This is the common case for rigs like the Xiegu
  X6100.
- **IQ (stereo)** — the radio sends a stereo IQ signal (I on the left channel, Q
  on the right). This gives a full panadapter but requires a **stereo** capture
  device (see the note above).

  The radio's dial is the centre of that panadapter, and every way of tuning
  the active VFO moves the radio, with the display recentring on it: a click on
  the spectrum or a spot box, the frequency readout, the keypad, a memory or
  band recall, wheel- and drag-tuning on the panadapter, and anything arriving
  from WSJT-X or another program over the rigctld or TCI server — down to a
  single-hertz step, so the radio's readout and sdroxide's never disagree.
  That agreement is not cosmetic: CW keyed from the panel goes out through the
  radio's own keyer, and a microphone keyed at the radio transmits wherever
  its dial is, so a dial left behind by a click would put those overs on the
  air at a frequency the panel no longer shows. Turning the radio's own VFO
  knob is the same contract from the other end: its synthesiser moves, and
  with it everything the radio is sending us, so the whole display follows.
  Only tuning that has no dial of its own stays inside the span the radio is
  sending: **shift-click** placing the sub receiver, or parking the inactive
  VFO.

  On any other kind of receiver — an SDR, or a transceiver paired with one
  under **Panadapter** — none of this applies: the window is the receiver's
  own, so every kind of tuning moves sdroxide's receiver inside it and the
  hardware is only retuned when the frequency would leave the span.

  **With no control cable**, all of the above is off. A radio that never
  answers on its control port has a dial only its own knob can turn, so
  sdroxide stops trying to command it and tunes inside the I/Q the radio is
  already sending instead — a click, the wheel or a drag moves the receiver
  within that span, exactly as on an SDR, and the window stays where the radio
  put it. Set the band on the radio itself, then type its dial frequency into
  the readout here once to line the panadapter's labels up with it; from then
  on everything inside the span is yours. sdroxide says so on screen when it
  starts, so if you *do* have a cable, that notice is the sign to check the
  port, the baud rate and the **CAT family**. Plug the cable in or switch the
  radio on later and the dial is picked up as soon as the radio answers,
  without restarting.

**Transmit is the same on both.** The sound format describes what the radio
*sends*; what it takes back is always audio into its playback device, which the
radio modulates itself. So the drive level, the mode and the sideband that goes
on the air are the radio's own settings, commanded over CAT, on a quadrature rig
exactly as on a demod-audio one.

The **mode** travels in both directions on either sound format, subject to the
**Mode control** setting below: change it on the radio and sdroxide follows on
the next poll, change it in sdroxide and the radio follows. On a quadrature rig
sdroxide is the one demodulating, so the mode is not what shapes what you hear —
but it is what the radio's own display shows, and it is the sideband the radio
will transmit on, so the two readouts are not allowed to disagree. What sdroxide
does *not* send a quadrature rig is the filter width: on that path the passband
is sdroxide's own, and narrowing the radio's I.F. against it would cut into the
span it is sending. A **demod audio** rig gets both, because there the radio's
filter is the only one in the path.

Neither the dial nor the mode is imposed when the port opens — sdroxide adopts
whatever the radio is already sitting on rather than retuning it out of a saved
session.

**I/Q sample rate** (IQ format only) — how fast the radio's I/Q sound card is
run, and so how wide the panadapter is. A quadrature stream spans its whole
sample rate, centred on the dial, so 48 kHz shows ±24 kHz either side of the
frequency you are tuned to, 96 kHz shows ±48, and 192 kHz shows ±96. Nothing
else changes: the audio, the demodulators and the decoders all work exactly as
before, on a receiver that now has more band to pick from.

The sound card decides what it will do. A card that cannot run at the rate you
pick is opened at the nearest rate it does have, which leaves the panadapter
narrower than you asked for — a startup log line says so when that happens,
because a card quietly refusing looks identical to a setting you mis-clicked.
Most USB codecs sold for radio work do 96 kHz; 192 kHz is common but not
universal, and 384 kHz is rare.

A faster card is also more work for the computer, and the margin is not
generous: at 192 kHz there is a quarter as much time to empty the card between
callbacks as there is at 48 kHz. A machine that cannot keep up drops captured
samples, and the two things reading the stream disagree completely about how
much that matters — the panadapter is unaffected (every block it transforms is
still real signal, so the waterfall looks perfect) while the demodulated audio,
which has to be continuous, breaks up into clicks and stutters. **Audio
breaking up while the waterfall still looks right is that symptom and not a
DSP fault**; sdroxide logs a warning naming the count when it happens. If you
see it, come back down a rate.

That warning counts only what is dropped while you are **receiving**. A rig that
transmits through its sound card is not being listened to for the length of the
over, so its capture buffer overflows every time you key — those frames say
nothing about your computer and are not counted. A warning that arrives once per
transmission, and only then, is not this. The same warning on a **demod audio**
rig names no rate to come down to, because that path is always opened at 48 kHz:
there it means something else on the machine is taking the CPU away.

Changing this takes effect on **Apply**, without restarting.

**Invert spectrum (Swap I/Q)** (IQ format only) — mirrors the panadapter about
the tuned frequency, for a radio that carries I and Q the other way round on its
sound card. Which channel a quadrature rig calls I is a wiring convention, and
one that disagrees with sdroxide's (I left, Q right) looks perfectly healthy
until you read the waterfall: it fills with convincing signals that are all on
the wrong side of the dial, and SSB comes out on the opposite sideband.
Swapping the two cables at the sound card fixes it just as well — this is the
same fix without the soldering iron. Leave it off unless you see that symptom.

It applies to receive only. Transmit hands the radio one real audio signal for
it to modulate, and a real signal has no sideband to invert.

> **Every signal drawn twice, once either side of the dial?** That is not a
> setting either of the two above can fix — it means the card is not carrying
> I/Q at all. A radio sending *demodulated* audio down a stereo cable puts the
> same signal on both channels, and two identical channels make a real signal,
> whose spectrum is symmetric about the dial by definition: there is no second
> sideband to recover, so **Invert spectrum** has nothing to swap and **I/Q
> correction** has no imbalance to trim. sdroxide notices it within a second of
> the stream starting and says so in the log window. Either put **Sound format**
> on `Demod audio`, which is what the card is actually carrying, or switch the
> radio to its raw I/Q output — in PowerSDR that is the **Direct I/Q** box in
> the VAC setup.

**I/Q centre offset** (IQ format only) — how far above the radio's own dial its
I/Q output is centred, for a rig whose receive I.F. has been moved off zero.
Leave it at 0 unless you have turned such a setting on in the radio.

A quadrature rig normally puts its local oscillator on the dial, which piles the
mixer's DC offset, the LO's own leakage and the sound card's zero-hertz junk on
exactly the signal you are listening to — the permanent spike in the middle of
the waterfall. Rigs that offer a way out move the I.F. instead: on an Elecraft
K3/KX3, `MENU:RX SHFT` set to `8.0` rather than `NOR` puts the oscillator 8 kHz
from the dial, which takes the dial off the spike (and, per Elecraft, stops a
strong nearby SSB or AM station being detected in the receiver). Set this field
to `8000` to match, and the panadapter and everything reading from it stay on
frequency.

The radio goes on displaying and transmitting the real frequency, so this is
**not** a converter offset — the field under **Radio → Converter** retunes the
radio itself, which is the one thing a shifted I.F. does not do, and using it
here moves the whole display off by the offset instead of correcting it. Nothing
typed here is ever sent to the radio: it only says where the samples arriving on
the sound card sit, and the stream is shifted back onto the dial as it arrives.
The rig's DC spike lands the offset away from the dial, where it can be seen and
ignored.

If signals end up at *twice* the offset from where they belong, the sign is the
other way round for your radio — enter `-8000` instead. Receive only, as above.

A **QMX** is the other kind of case, and sdroxide fills this field in for you:
its receiver is a superhet with a 12 kHz I.F., so its synthesiser sits 12 kHz
*below* the dial and everything on the sound card is 12 kHz *above* the middle
of the span. Picking the `QRP Labs` family with the sound format on `IQ` sets
this to `-12000` and the sample rate to 48 kHz, which is the only rate that
card runs at. One thing the single figure cannot follow: in CW the radio moves
that I.F. by a further ~700 Hz so that zero-beat stays zero-beat, so if you run
the panadapter with the radio in CW, add it by hand. In Digi — where a radio
used as an I/Q front end normally sits — there is nothing to add.

The offset can be set up to half the **I/Q sample rate** either way, which is as
far as the digitised window reaches: past that the dial is outside what the card
is recording at all. Raising the rate raises that ceiling with it.

**IQ correction (Cancel mirror images)** (IQ format only) — cancels the copy of
every signal that appears on the *other* side of the tuned frequency, and the
permanent spike in the middle of the waterfall. On by default; leave it on.

A radio's I/Q output is two analogue paths — the receiver's quadrature mixer,
then two channels of a sound card — and they are never quite equal in gain, nor
exactly 90° apart. What that leaves is a mirror: a signal 8 kHz above the dial
appears again 8 kHz below it, typically 30 to 40 dB down. That is weak enough to
overlook on a quiet band and strong enough to be a problem on a busy one — it
looks like a station, it decodes like one on FT8, and it moves when you tune,
which is exactly what a real signal does. Radios with a pair of front-panel
balance trimmers are adjusting this by hand; radios without them are why
sdroxide does it in software.

Nothing needs setting. The correction measures the imbalance off whatever the
receiver is hearing — noise will do — and converges in a second or two, then
tracks it. It cannot measure one case, and does not try: a band that is a mirror
image of itself, which is two equally strong carriers either side of the dial or
an AM/DSB signal centred exactly on it, looks identical to an imbalance. Blocks
like that are discarded rather than learned from, so the correction goes quiet
instead of going wrong.

Turn it off when you are listening to **AM tuned dead on the carrier**: that
carrier *is* DC, so it goes with the spike and the envelope detector distorts
without it. Tuning a kilohertz off is the other answer, and the better one. It
is also worth switching off for a moment to settle an argument about a weak
signal — one that disappears with the correction on was the mirror of something
else.

**DC notch** (IQ format only) — how much of the middle of the span to high-pass
away, in hertz. 0 by default, which is not "no DC blocking": the correction
above already removes the offset with a corner a few tens of hertz wide, and
that is enough for almost everyone.

Raise it for a radio whose centre spike is *broader* than the offset underneath
it — some sound cards put mains hum and converter noise in the first couple of
hundred hertz, and no amount of DC removal touches that. What this does is
widen the corner: a first-order high-pass, 3 dB down at the figure set and
falling further in below it, up to 500 Hz.

It costs signal, and it is worth knowing where. The notch is centred where the
radio's I/Q is centred, which is the dial itself unless **I/Q centre offset**
has moved it — so whatever you are tuned to goes into the hole with the spike.
A CW note at 600 Hz is inside a 600 Hz setting. If the middle of the span is
unusable rather than merely untidy, the real fix is the offset above: shifting
the radio's I.F. moves the signal away from the spike instead of digging a
crater around it.

Both settings take effect on **Apply**, without restarting, and both are receive
only.

**Serial (CAT) settings**, in the order they appear:

- **Serial port** — the radio's CAT serial port. On Linux, USB-style ports
  (`/dev/ttyACM*`, `/dev/ttyUSB*`) are listed first.
- **CAT family** — `Xiegu`, `Icom`, `Yaesu`, `Kenwood`, `Elecraft`, `ELAD`,
  `QRP Labs`, `RS-HFIQ`, `Hamlib rigctld (network)`, or `flrig (network)`. The
  eight native profiles drive one manufacturer's rigs each; the last two talk to
  an already-running daemon — Hamlib's `rigctld`, or flrig — and cover
  everything else (see **rigctld address** and **flrig address** below).

  Five of the native ones speak ASCII commands ending in `;` and look
  interchangeable, but they are not. A Kenwood driven as a Yaesu rejects every
  retune and *keys up without unkeying*, because `TX0;` — Yaesu's unkey — is a transmit command on
  a Kenwood. An Elecraft driven as a Kenwood tunes and keys correctly and then
  goes out on the wrong sideband in every digital mode, because DATA is a
  *mode* there (`MD6`/`MD9`) rather than a flag beside one. An ELAD driven as a
  Kenwood tunes and keys and then reads every meter wrong, because its S-meter,
  its SWR and its power control are all ELAD's own commands on ELAD's own
  scales. A QMX driven as a Kenwood has its power *meter* written to as though
  it were the power control, and `MD8` — a mode on a Kenwood — puts it into SWR
  Tune. Pick the right one.
- **rigctld address** (Hamlib rigctld only) — `host:port` of a running Hamlib
  `rigctld`. `127.0.0.1:4532` is the daemon's own default, on this machine.
  Start one with, for example, `rigctld -m 2028 -r /dev/ttyUSB0 -s 38400`, where
  `-m` is the Hamlib model number for your radio (`rigctl -l` lists them).

  This is the catch-all, for a radio none of the native families covers. It
  reaches the frequency, mode, PTT, transmit power, S-meter and SWR — and
  nothing else: no keying from the rig's own text buffer, no receive filter, no
  per-model meter scales. Where one of the families above fits your radio it
  does more, so prefer it. The serial settings disappear when this is selected,
  because the link is a socket; `PTT method` `DTR` and `RTS` key nothing over
  one, so use `CAT` or `VOX`.
- **flrig address** (flrig only) — `host:port` of a running
  [flrig](http://www.w1hkj.com/). `127.0.0.1:12345` is flrig's own default, on
  this machine; the port is under flrig's **Config → Setup → Server**, and its
  XML-RPC interface is on whenever flrig is running.

  The other catch-all, and the one to pick where flrig already drives your
  radio well: like the Hamlib option it talks to a daemon rather than the
  radio, but through flrig's own per-model driver, and on a number of rigs
  flrig's handling of the transmit power and the filter is the more faithful
  of the two. It reaches the frequency, mode (by the rig's own mode names,
  learned from flrig at connect), PTT both ways, transmit power — in whole
  watts, scaled so the **Drive** slider spans the rig's own range: 100 % is
  everything the radio has, whatever that is (a KX3 with a KXPA100 behind it
  goes to its full 110 W, not to 100), and 0 % is the least it will do — the
  receive bandwidth (flrig snaps a dragged filter to the nearest one the rig
  has), the S-meter, and the SWR and power-out meters while transmitting. It
  also shares the rig: flrig's own panel and every other program pointed at
  flrig stay live alongside sdroxide.

  What it does not reach: flrig's interface has no RIT/XIT clear (only split),
  so unlike the native profiles a rig left with RIT on offsets the dial
  unseen — check the radio's own display. Power is whole watts, so levels
  under 1 W cannot be asked for. CW under `Rig keyer (CAT)` goes through
  flrig's **cwio** keyer — a DTR/RTS line on a serial port configured inside
  flrig itself (its **CW keying** dialog), not the rig's internal keyer — and
  keys nothing until that port is set up there. The serial settings disappear
  here too, and `PTT method` `DTR`/`RTS` key nothing over a socket: use `CAT`
  or `VOX`.
- **Radio** (Elecraft only) — not a setting, just a reminder of what the profile
  covers: the K3 command set, which the K3S, KX3, KX2 and K4 all answer. How
  many watts the **Drive** slider spans is read from the rig itself when the
  port opens, so there is nothing to choose.
- **Radio** (QRP Labs only) — likewise: QMX, QMX+ and the QDX-series radios that
  share their command set all answer the one profile, and the radio names itself
  and its firmware version when the port opens. Two notes sit under it: the
  **Baud** setting below is ignored (a QMX serves its own virtual COM ports over
  USB, so the rate means nothing at either end), and with **Sound format** on
  `IQ` a third says that I/Q mode is switched on at the radio for you.
- **Radio** (RS-HFIQ only) — HobbyPCB's RS-HFIQ, the 5 W HF transceiver, and
  the shortest profile here because it is the whole of the radio's command set
  (issue #383). See the note below.
- **Baud**, **Data bits**, **Parity**, **Stop bits** — the serial line settings
  (for example 19200 8N1 for a Xiegu X6100).
- **Force RTS** / **Force DTR** — hold a control line high or low (some
  interfaces need this).
- **PTT method** — `CAT`, `DTR`, `RTS`, or `VOX` (how transmit is keyed).
- **Mode control** — `CAT` (sdroxide sets the radio's mode to match) or
  `Radio controlled` (you set the mode on the radio and sdroxide follows).
- **Digimode mode** — what to switch the rig to for a mode sdroxide modulates
  through its sound card: `USB` (the plain sideband), `DIGI` (the rig's DATA /
  PKT position, so the over is taken from the data input with the microphone
  path's speech processing out of it), or `Radio controlled` (leave the rig's
  mode alone). It covers every digital mode, SSTV included, and CW sent as
  `Sound card (MCW)`; it overrides **Mode control** for those, because the
  sideband a digital mode needs is not a matter of taste.

  SSTV and **RADE** are the two modes whose sideband follows the band — both are
  phone emissions and keep phone practice, LSB on 160, 80 and 40 m and USB on
  60 m, 30 m and above — so there `DIGI` means the rig's DATA position on *that*
  sideband (LSB-D / DATA-LSB on the low bands, USB-D above them). **SSTV-FM** is
  not part of this: it modulates an FM carrier, so the rig is put in FM (with the
  data input selected where the family has one) whatever this is set to.
- **CW keying** — where CW you send comes from, `Rig keyer (CAT)` or
  `Sound card (MCW)`. See below.
- **Poll rate** — how often (Hz) sdroxide reads the rig's frequency, mode and
  meters. This is the half of the control link that runs *from* the radio: turn
  the rig's own VFO knob, or change its mode on the front panel, and the
  readout, the band and the panadapter follow within one poll. It applies to
  every CAT family.

  It is also the whole of the control traffic sdroxide generates, and on a
  fair number of radios that traffic is not free. A modern Icom is a USB hub
  with the CI-V port and the sound card behind it — an IC-7300 enumerates a
  4-port hub carrying a CP2102 serial bridge and a PCM2901 audio codec, both at
  full speed — so every frame asked for on the control port is bus time the
  audio inside the radio does not get, no matter how good the cable outside it
  is. The symptom is dropouts in the received audio that look exactly like a DSP
  fault and are not one.

  The default of 2 Hz is half a second behind the knob and quiet enough to stay
  out of the audio's way. Raise it where the control port is its own device — a
  separate USB-serial adapter, a network `rigctld` — and it competes with
  nothing. Lower it if the radio's audio breaks up: the setting covers the
  meters as well as the dial, so turning it down really does turn all of the
  traffic down.

  The rate is the *dial's*. The mode rides along with only every fourth poll —
  no faster than once a second and no slower than once every five — because it
  is a setting somebody changes a few times in an evening, and asking for it at
  the speed a VFO knob turns spends a frame every time on the same answer.
  Changing the mode on the radio's front panel therefore shows up a beat behind
  the dial would, which at the default is within two seconds.

  **Icom only:** if **CI-V Transceive** is switched on in the radio's own menu
  (SET → Connectors → CI-V), the rig broadcasts its dial and its mode the
  instant either moves. sdroxide watches for those broadcasts, and the first
  time it sees one it stands the dial poll down to a three-second safety net —
  the knob is then followed *faster* than any poll rate could manage, for none
  of the traffic. Nothing needs setting at this end; with transceive off,
  polling carries on as before.

  It arms on the radio volunteering a broadcast, which is whenever the radio
  gets round to it, so the log says when it happens: *"the radio reports its own
  dial and mode (CI-V transceive is on); standing the dial poll down to a safety
  net"*. If you are measuring control traffic against audio dropouts, that line
  is what tells you which of the two rates you were measuring.

  It gives the claim up again on evidence, not on a stopwatch. Switch Transceive
  off mid-session and the next thing to move the radio — the VFO knob, a memory
  recall, a band button — turns up on the safety-net poll as a change nothing
  announced, and the full poll rate comes straight back with a matching line in
  the log: *"the radio moved without reporting it (CI-V transceive is off);
  polling the dial at the configured rate again"*. A timeout would have been
  wrong here: at idle nothing changes, so no broadcasts arrive to keep the claim
  alive, and every rig that simply had nothing to report would be put back on a
  full poll — which is exactly the case the stand-down exists for.

  What it will not do is give the claim up because a read and a broadcast
  crossed on the wire. Turning the VFO knob broadcasts every step, so a poll
  issued in the middle of one comes back describing a dial that has already
  moved on; an answer that disagrees within a second of a broadcast is put down
  to that rather than to a silent radio.
- **Send command** (Kenwood only) — which transceiver *generation* keys the rig
  when **PTT method** is `CAT`. The two disagree about what the `TX` parameter
  means, nothing on the wire tells them apart, and there is no value that is
  right on both — so it is a setting rather than a guess:
  - `TS-2000 style (TX;)` — TS-480, TS-570, TS-870, TS-2000, and any Kenwood
    with no separate data input. The ordinary send, on the main band.
  - `TS-590 style (TX1;)` — TS-590S/SG, TS-890, TS-990. DATA SEND, which keys
    with the ACC2/USB audio input live. On these rigs the plain send selects the
    *microphone* instead and mutes the audio sdroxide transmits — the classic
    "it keys but nothing goes out" fault.

  The default is `TS-2000 style`, because the two mistakes are not equally bad:
  a TS-590 set wrong transmits silence, while a TS-2000 set wrong transmits on
  the **sub-band** — another band entirely.
- **Radio model** (Icom only) — which Icom, for the two things CI-V does *not*
  do the same way on all of them:
  - The **transceiver address**, which is filled in from the model. Every one
    ships with a different one, and a frame sent to the wrong address is simply
    ignored — a radio that answers nothing at all, with no error anywhere to say
    why. It is only overwritten when you change the model, so a rig you have
    deliberately re-addressed stays as you set it.
  - **DATA mode.** On CI-V, USB and USB-DATA are the *same* mode byte; a second
    command tells them apart, and not every model has it. Without it a
    digital-mode over goes out through the microphone input, with the rig's
    speech processing and SSB transmit filter in the path — wide, compressed,
    and short of the passband the decoder at the other end wants.

  `Other` leaves the address to you and sends no DATA-mode command at all, which
  is the only safe answer for a radio this list has never been told about. The
  IC-7000 is listed but has no such command either: its data input is selected
  at the radio.
- **Antenna** (Icom only) — `ANT1` / `ANT2`, the radio's own antenna selector:
  the same setting as the **ANT** button on its front panel. The row only
  appears on a radio that *has* a selector, because that is not something CI-V
  states: every Icom speaks one dialect, an IC-7610 answers the antenna read and
  an IC-705 refuses it, so sdroxide asks when the port opens and draws the row
  only if an answer comes back. The socket it is on is read back at the same
  time, so the control opens showing the truth rather than a remembered guess,
  and the choice is remembered per band like every other antenna in sdroxide.
  A radio with four sockets (the IC-785x line) is offered the first two; select
  ANT3 or ANT4 at the radio, and sdroxide shows no socket rather than claiming
  the wrong one.

  One thing CI-V cannot be asked is *how many* sockets a radio has, and one
  model turns out to answer the read without having a selector at all: an
  IC-7300MK2's antenna command switches its receiving antenna and nothing else,
  so it gets the **Receive antenna** row below and no socket row. That fact
  comes from the model you picked above rather than from the radio.

  The same control is on the main window's **RIG** box, as **ANT** — see
  [2.7](Section-2-7-receiver-controls#27-receiver-controls). You do not have to come here to change socket.
- **Receive antenna** (Icom only) — the radio's separate receiving antenna,
  switched into the receive path or out of it: an IC-7300MK2's RX ANT IN/OUT,
  an IC-7610's RX ANT. The main aerial stays on transmit either way, which is
  what makes it a different thing from the socket above rather than a third
  socket.

  The row appears only where the radio has the connector, and it says so by the
  shape of its own answer: the antenna reply carries that setting behind the
  socket where there is one to carry, and the socket alone where there is not.

  It is deliberately not remembered here, and not carried in a memory channel.
  The radio recalls it per band itself, so sdroxide reads it back after every
  band change — including one you made at the radio — and shows what the radio
  says. Ticking the box is the only thing that moves it, which is the point: a
  receive-only input switched out behind your back is an aerial gone quiet with
  nothing on screen to say why.

  Also on the main window's **RIG** box, as **RX ANT** — see
  [2.7](Section-2-7-receiver-controls#27-receiver-controls).
- **Radio power** (Icom only) — **On** and **Off** switch *the radio* over the
  CI-V link, the way RS-BA1 and wfview do. This is not sdroxide's own **LINK**
  switch in the tab strip, which closes sdroxide's end and leaves the radio
  running: this one leaves the interface open and switches the radio off, which
  is the way round that matters, because the link has to survive for the switch
  back on to reach anything. Over the network that is what **Network Control** keeps
  awake; over a serial cable it is the radio's CI-V port, which stays powered
  on a set switched off at the front rather than unplugged. Powering on sends
  the run of wake-up bytes Icom's own documentation asks for, sized to the port's
  baud rate, because a sleeping radio's control receiver loses the first bytes
  of anything sent to it.

  Two buttons rather than a switch, deliberately: a radio that is off answers
  nothing, so there is no position to read back, and a toggle could only ever
  show you your own last click. This is sdroxide's only on/off control; the
  **LINK** switch is sdroxide's own end of the connection.

  These two are on the main window's **RIG** box as well, as **PWR ON** / **OFF**
  — see [2.7](Section-2-7-receiver-controls#27-receiver-controls).
- **Radio ID (hex)** — the CI-V address, for Icom and Xiegu radios.
- **Show the radio's spectrum scope** (Icom only) — stream the radio's own
  scope sweep over the CI-V link and draw it as the panadapter, the same way
  the [Icom LAN interface](Section-6-2-radio-choosing-and-configuring-the-rig#6210-icom-lan-network-radios) does. On **Demod
  audio** this is the only picture of the *band* the rig can give: the audio it
  sends has already been through its filter, so the audio-band panadapter is
  never wider than that filter however far you zoom out — which is exactly the
  "the spectrum barely covers one broadcast station" complaint. With the scope
  on, the main panadapter becomes the radio's sweep, centred on the dial and as
  wide as **Scope span**, and the full-band strip (the **WIDE** button) carries
  it too. The digital modes switch back to the audio band, which is where FT8
  and the keyboard modes place their signals.

  It needs the radio set up for it, both under **MENU » SET > Connectors >
  CI-V**: **CI-V USB Baud Rate** = `115200`, and **CI-V USB Port** = `Unlink
  from [REMOTE]`. Then set the **Baud** above to 115200 to match. Below that
  rate the sweeps physically do not fit down the link, so sdroxide declines to
  ask for them and says so in the status line rather than burying every poll
  and PTT under sweep fragments.

  **Off by default**, unlike the LAN interface, and deliberately: over USB the
  sweeps ride the same bus inside the radio as its sound card (see **Poll
  rate** above), and a sweep stream is far more traffic than the polls. If the
  received audio starts breaking up with the scope on, this box is the first
  thing to try clearing. Everything the LAN chapter says about the scope
  applies here too: it is the radio's *picture* — click it to tune, but nothing
  can be demodulated or skimmed inside it — its levels are auto-ranged because
  Icom publishes no dB scale, a stopped scope restarts itself after a few
  seconds, and **Scope span** also puts it into centre mode (changing the
  radio's own screen, which is the price of the wider view).

Scroll down for **Apply / reconnect**, which reopens the rig with the new
settings.

##### When you key the radio itself

Pressing the microphone button on the transceiver — or its foot switch, or
letting its VOX or its own keyer key it — is an over sdroxide never asked for,
and it is treated as one. sdroxide notices it within about a fifth of a second
and follows it: the meter goes to transmit and reads the SWR of *that* over, and
comes back to receive when you let go. It does not join in. No audio from the
computer goes anywhere near it, and a PTT arriving in sdroxide meanwhile —
the on-screen button, a key binding, a program on the rigctld or TCI server — is
refused with a notice rather than queued, so an over cannot start the instant you
release the microphone.

That refusal is only ever for as long as your hand is on the button. It is also
fail-safe in the direction that matters: if the control port goes quiet while the
radio is keyed, sdroxide gives up on it after two seconds, says so in the log,
and goes back to receive rather than sitting there refusing to transmit.

Which radios can report it, and how:

| Family | Read | Notes |
| --- | --- | --- |
| Icom / Xiegu | `1C 00` | The read form of the command that keys the rig. |
| Yaesu | `TX;` | |
| Elecraft | `TQ;` | |
| Kenwood | `IF;` | One character of the status reply, taken by position. A rig whose status string is a different length reports nothing rather than a guess. |
| Hamlib `rigctld` | `t` | Whatever the daemon's own backend supports. |
| flrig | `rig.get_ptt` | Whatever flrig's own driver for the rig supports. |
| ELAD | — | No such read; an over keyed at the radio goes unnoticed. |
| QRP Labs | `TQ;` | A command of its own, like Elecraft's. |

**These reads need to be verified against real radios.** Each is taken
from the manufacturer's published command reference, and the end-to-end
behaviour was proven against a simulator written from the same documents — which
demonstrates that sdroxide does the right thing with the answer, not that the
question is the right one to ask. The Icom read is the one to trust furthest: it
is the read form of the command sdroxide already keys Icoms with. The Kenwood
read is the one to trust least, because it alone depends on a field *position*
rather than a command of its own.

A family that answers nothing at all simply leaves this feature switched off, and
nothing else about the radio changes — which is also what a wrong guess degrades
to, thanks to the length check on the Kenwood reply.

The one thing this does *not* do is hold the station transmit interlock across
radios: with two radios configured, keying one at its own microphone does not
lock the other out. Only overs sdroxide keys take that interlock.

**CW keying.** A transceiver told to be in CW keys its own transmitter: it does
not modulate what arrives at its sound card, so a keyer's sidetone sent there
reaches nothing at all. `Rig keyer (CAT)` — the default — therefore hands the CW
panel's text to the radio and lets the radio's own keyer send it, which is the
only route that puts CW on the air from a rig that is *in* CW. There is no PTT
around it: the rig switches to transmit for the length of the message itself.

What that needs on the radio:

- **Break-in on.** sdroxide asserts it on Yaesu (`BI1`) with every message,
  because with break-in off the keyer runs into the sidetone and never keys the
  transmitter. On Kenwood the same switch is `VX`, which is the *VOX* switch in
  every mode except CW — so sdroxide sends it only once the rig has reported
  that it is in CW, rather than risk turning VOX on under a live sound card. On
  Icom it is `16 47`, sent with every message for the same reason: an Icom sends
  a message given to it by a computer only while `[TRANSMIT]` is on, an external
  TX switch is closed, or break-in is on, and the first two are front-panel
  things an operator working the radio over a network cannot reach — which is
  what left CW on a remote IC-9700 doing nothing at all (issue #282). It is set
  to **semi** break-in, and never *down* from full: the setting is read once
  when the link opens, so a rig you run in QSK is left in QSK. Either way the
  radio is left in break-in afterwards, as it is on the other two families. If
  you key CW with **Mode control** set to `Radio controlled`, turn break-in on
  at the radio yourself. Elecraft and QRP Labs need none of this: a `KY` message
  keys the transmitter itself there, the way a recorded message does.
- **The panel's WPM is sent to the rig's keyer** (Yaesu, Kenwood, Elecraft and
  QRP Labs `KS`, Icom keyer speed),
  so the speed button in the CW panel is the speed on the air. Farnsworth spacing
  is the sidetone keyer's and has no equivalent in a rig's keyer, so it does not
  apply on this route. Elecraft's keyer stops at 8 and 50 WPM, so the panel's
  ends are clamped to those. A QMX's bottom end is held at 5 WPM for a different
  reason: on that radio *zero* words per minute is not a slow keyer, it is
  Straight Key mode.
- **A longer break-in delay, and consider SEND ON RETURN.** The rig takes the
  text a message at a time and switches to transmit for each one, so how often
  it drops back to receive is set by two things sdroxide does not control: your
  **break-in (QSK) delay**, and how much text arrives at once. Typed live, that
  is a message per word. **SEND ON RETURN** in the CW panel
  ([2.14](Section-2-14-cw-decoding-and-keyboard-sending#214-cw-decoding-and-keyboard-sending)) holds the line until you press
  Return and then sends it whole, which is one switch of the relay for the
  sentence.
- **Yaesu only: keyer memory 1 is used as scratch.** Yaesu has no streaming
  keying command — text can only be stored and played back — so sending CW
  overwrites whatever you had stored in CW memory 1. Kenwood, Elecraft and QRP
  Labs stream the text straight to the keyer (`KY`), 24 characters at a time, and
  leave your stored messages alone.

  A Yaesu keyer holds two kinds of memory on the same five channels: the ones
  recorded from the paddle, and the ones written as text. Which playback command
  reaches the text differs by model — the FT-710 is the one radio of the family
  that inverts it — so sdroxide asks the rig what it is (`ID;`) at connect and
  keys accordingly. Getting this wrong is silent: the rig transmits whatever was
  recorded on that channel, or nothing at all, while the CW panel colours your
  text as sent.
- **The Drive slider is the power CW goes out at.** Nothing sdroxide sends
  reaches the air here — the rig keys its own transmitter — so the level of the
  audio going into its sound card means nothing in CW, and the transmit level is
  the rig's own power control, commanded over the same serial link before each
  message ([2.10](Section-2-10-transmit#210-transmit)).

`Sound card (MCW)` is the other route: the keyed sidetone goes out as audio, a
tone on the sideband sitting at dial + pitch — which is exactly where the
panadapter draws the stations, so a clicked station is answered on its own
frequency. Because a rig *in* CW would ignore that audio entirely, selecting CW
with this route follows the **Digimode mode** setting instead of switching the
rig to CW: `USB` or `DIGI` command that sideband, `Radio controlled` leaves the
rig on whatever mode you parked it in. It is here for radios whose keyer
sdroxide cannot drive — on a Xiegu G90, set **CW keying** to `Sound card (MCW)`
and **Digimode mode** to `Radio controlled`, and park the rig in its U-D
position, exactly as for FT8: the G90's U-D cannot be selected over CI-V, and
its other modes take audio from the microphone rather than the interface. What
you give up against a rig in CW is its CW filtering; the sideband filter is
what does the selecting.

> **Note (Kenwood):** at connect sdroxide turns the rig's auto-information off
> (`AI0`), clears RIT and XIT, and selects **VFO A** for receive, which is also
> how this family turns split off. sdroxide carries RIT, XIT and split on the
> dial itself, and it tunes VFO A — so a rig left on VFO B or in memory mode
> would answer every frequency read and ignore every retune.

> **Note (Kenwood meters):** the S-meter and the transmit SWR come from the
> radio's own meters, and both are read against the *model*, which sdroxide asks
> for at connect (`ID;`). It has to: `SM` and `RM` answer with a count of lit
> bars, and full deflection is 20 bars on a TS-2000, 30 on a TS-590 and 70 on a
> TS-890 — so the same reading of 12 is a 3:1 fault on one rig and very nearly
> flat on another. Scales are carried for the TS-480, TS-590S/SG, TS-890S,
> TS-990S and TS-2000.
>
> On a model sdroxide has no scales for, the S-meter still reads — on a generic
> straight line, so approximately — and the **SWR meter stays blank** rather
> than showing a number with no meaning behind it. The log line
> `Kenwood CAT: rig reports model ID …` carries the number, which is what would
> let the model be added.

> **Note (Elecraft):** at connect sdroxide does the same — auto-information off,
> clarifier cleared, RIT, XIT and split off — and two things besides. It puts
> the rig into `K20;K31;`, because a K3 left in K2 command mode 1 or 3 by
> whatever ran before reports DATA and DATA-REV *as LSB and USB*, so it would
> look like a radio that never leaves SSB. And it asks the rig what it is
> (`OM;`), which is where the **Drive** slider's scale comes from: 110 W with a
> KPA3 or a KXPA100 fitted, 12 W without one. Until that answer arrives the
> slider is the QRP scale, so the first moments after connect can only ask for
> *less* power than the radio has, never more.
>
> A K3 whose `CONFIG:CW WGHT` is set to `VFO OFS` shifts its own dial by the CW
> pitch whenever the mode crosses into or out of CW, so that zero-beat stays
> zero-beat. That is useful at the radio and invisible over CAT, so sdroxide
> re-asserts the frequency behind every mode command it sends an Elecraft —
> otherwise an operator who asked for 14.050 would find themselves transmitting
> six hundred hertz away with nothing on screen to say so. Nothing on the wire
> reports how that menu entry is set, so the re-assert is unconditional; on a
> rig already on the right frequency it costs one frame and changes nothing.
>
> Setting the mode sends `DT0;` after the mode itself, which pins DATA to
> **DATA A** — the sound-card path. It has to: `MD6;` on its own restores
> whichever of the four sub-modes that band was last left in, and on a rig used
> for RTTY that is the K3's own FSK keyer, which has nothing to send. For the
> same reason sdroxide follows the rig into DATA only when it reports DATA A;
> left in AFSK A, FSK D or PSK D it reports no mode at all rather than one the
> two would then argue about.

> **Note (the filter width on a CAT rig):** the width control in the receive
> panel is sent to the *radio*. It has to be: there is no demodulator on this
> side of a CAT rig — the audio arrives already filtered, and already levelled
> by an AGC that has ridden the interference down — so narrowing it here would
> only cut what the radio had let through, long after the damage was done.
>
> What each family can express differs, and where sdroxide cannot say a
> passband exactly it leaves the radio's filter alone rather than guess:
>
> - **Elecraft** — `BW`, a real bandwidth in 10 Hz steps, every mode. The rig
>   quantises it to what the mode allows.
> - **Icom** — the filter-width index, which follows a formula rather than a
>   per-model table: 50–500 Hz in fifties then 600–3600 Hz in hundreds on a
>   sideband, and 200 Hz–10 kHz in two-hundreds in AM. FM picks its filter with
>   the mode, so nothing is sent there.
> - **Kenwood** — `FW` in Hz in CW; on a sideband the rig has no width at all
>   but a pair of *cuts* (`SL`/`SH`), which is exactly what the panel's two
>   filter edges are, so they map across directly. Index tables are carried for
>   the TS-480, TS-590S/SG and TS-2000; on any other model, and in AM and FM,
>   the rig's filter is left alone.
> - **QRP Labs** — nothing. A QMX reports the width its mode implies (`FW;` —
>   3.2 kHz in Digi, 300 Hz in CW) and has no command to change it, so the
>   panel's filter edges shape the display only.
> - **Yaesu** — `SH`, an index into a table the *model* holds, so the rig is
>   asked what it is (`ID;`) at connect. Tables are carried for the FT-891,
>   FT-991/991A, FTDX10, FTDX101D/MP and FT-710. On any other model, and in AM
>   and FM, the rig's filter is left alone. The NARROW switch is set first where
>   the generation has one, because otherwise the rig quantises the request into
>   the other half of its table.
>
> Where a width is not an exact entry in the rig's table it is rounded **up**,
> so the radio's filter is never quietly narrower than the one on screen — a
> filter that is too narrow presents as a signal that simply is not there.

> **Note (Yaesu):** the S-meter and the transmit SWR come from the radio's own
> meters (`SM0` and `RM6`), because on a CAT rig there is nothing else to
> measure — the audio arriving at the sound card has already been through the
> radio's filter and AGC. Both are read against the FT-991 calibration Hamlib
> uses for the whole current generation, so an FT-891, FT-991/991A, FTDX10,
> FTDX101D/MP, FTDX1200/3000/5000 all read alike.
>
> On an FTDX3000 or FTDX5000 with the tuner in line the rig only answers the SWR
> read when its own meter is already set to SWR; there set the front-panel meter
> to SWR, or the reading stays at the bottom of the scale.

> **Note:** on a Yaesu USB interface the *Enhanced* port is the CAT port
> configured above. The *Standard* port is the one whose RTS/DTR lines are wired
> to PTT and KEY; sdroxide does not use it, and `PTT method` `DTR`/`RTS` set on
> the Enhanced port will not key anything. Use `CAT` there.

> **Note (Icom over USB):** if the dial and the waterfall follow the radio but
> **PTT** and **TUNE** do nothing, the link is fine and the keying is not. Check
> **PTT method** first: `CAT` keys with a CI-V command and always works on a rig
> that is answering, while `DTR` and `RTS` only key if the radio's own
> *USB SEND* setting has been assigned to that line (an IC-7300 leaves it off,
> so those two do nothing at all out of the box), and `VOX` keys nothing until
> VOX is on at the radio. The **Radio ID (hex)** must also be the rig's CI-V
> address — 94h on an IC-7300, B6h on an IC-7300MK2, 70h on a Xiegu X6100 — though a wrong one stops
> the frequency working too, so it is rarely the answer here. When the radio
> answers the key-down with a refusal, sdroxide says so in the log: *the radio
> refused the transmit command*.

> **Note (ELAD):** this family is the FDM-DUO and FDM-DUOr. Set **Baud** to
> match menu 70 `CAT BAUD` on the radio, which ships at 38400 — the radio has
> only 9600, 38400, 57600 and 115200, and at any other rate the link is silent
> both ways rather than merely unreliable. The rig's own
> S-meter and SWR are read (`SM` and `WR`) and its transmit power appears on the
> Drive slider as the nine fixed steps the radio has — 0.3, 0.5, 1, 1.2, 1.5, 2,
> 3, 4 and 5 W — rather than as a continuous control. **Transmit input** beside
> the family selects where the radio takes transmit audio from: leave it on
> `USB audio` unless you talk into the radio's own microphone.
>
> **Antenna** picks which of the radio's two rear sockets the receiver listens
> on — its `AN` command, menu 31 `ANTENNAS`, the `ANT 1 2` indicator on its
> display. `RTX` is one antenna doing both jobs; `RX only` moves receive to the
> second socket and leaves transmit on RTX, which is the arrangement for a
> receiving antenna with the beam still on the transmitter. It applies
> immediately and is remembered, and until you have picked one it shows the rig's
> own setting, read when the port opens.
>
> There is no DATA mode on an FDM-DUO, so digital modes go out as plain USB or
> LSB and which input the radio transmits is the **Transmit input** setting
> rather than anything the mode says. There is no text keyer either — `SW` plays
> one of the ten messages stored in the radio — so the CW panel cannot key it
> over CAT; use the radio's own key or paddle, or menu 37 `CW IN` set to
> `Key+DTR`.
>
> If your FDM-DUO's *receive* USB cable is also plugged in, the **ELAD FDM-DUO /
> FDM-S (USB)** interface ([6.2.16](Section-6-2-radio-choosing-and-configuring-the-rig#6216-elad-fdm-duo--fdm-s-usb)) drives the
> whole radio at once — a real wideband panadapter instead of an audio-band
> slice — and covers this CAT link itself. This family is for a DUO reached by
> its CAT cable alone. Neither has been verified against a radio.

> **Note (QRP Labs):** this family is the QMX, the QMX+ and the QDX-series
> radios that share their command set. The **Baud** setting does not apply — the
> radio serves its own virtual COM ports over USB, so the rate means nothing at
> either end — but *which* port does: a QMX offers up to three, and only one of
> them is the CAT port you want. If nothing answers, try the next one.
>
> ⚠️ **Never open a terminal program on the same port.** A QMX takes a carriage
> return as an instruction to leave CAT and become a terminal, for the rest of
> the session. sdroxide never sends one; a terminal emulator will, on the first
> Enter you press.
>
> **The transmit power is set at the radio.** There is no CAT command for it, so
> the **Drive** slider only reaches the level of the audio going into the sound
> card, and in Digi that does not change the power at all — the radio measures
> the *frequency* of what you send it and synthesises the carrier itself. What
> the radio *does* report while transmitting is the SWR and the forward power it
> has measured, in real watts, and both appear on the meter.
>
> **Modes.** The radio's DIGI-U and DIGI-L are what sdroxide's digital modes go
> out on (`MD6` and `MD9`); CW and CW-R are both CW; LSB, USB and AM are
> themselves. `MD8` is not a mode — it is SWR Tune, a carrier into the radio's
> own bridge — so sdroxide never asks for it, and a radio sitting in it is
> reported as being in no mode rather than in some sideband it is not on. A QMX
> has no FM position at all.
>
> **CW** goes to the radio's own keyer (`KY`), 24 characters at a time, at the
> speed the CW panel is set to (`KS`). Do not set that speed to zero: on a QMX
> zero words per minute is not a slow keyer, it is Straight Key mode, and
> sdroxide holds the bottom of the range at 5 for exactly that reason.
>
> **SWR protection.** On firmware 1.04.004 and later sdroxide reads the radio's
> protection latch (`SR`). If it has tripped, the radio will not transmit until
> it is reset *at the radio* — sdroxide says so in the log and deliberately does
> not reset it for you, because clearing a protection trip is a decision about an
> antenna.
>
> **What the profile leaves alone:** the receive filter (the radio reports the
> width its mode implies — 3.2 kHz in Digi, 300 Hz in CW — and offers nothing to
> change it with), and the RF and audio gains, which live in the radio's own
> menus. Written from QRP Labs' published CAT and operating manuals; not yet
> verified against a radio.

> **Note (RS-HFIQ):** HobbyPCB's RS-HFIQ is an **I/Q transceiver**, and that is
> what makes this the shortest profile here (issue #383). A quadrature detector
> and a quadrature modulator sit either side of a synthesiser running at four
> times the dial, so what the sound card carries is complex baseband centred on
> the operating frequency, in both directions. Everything a CAT command does on
> another radio — the mode, the filter, the modulation, the demodulation — is
> sdroxide's here, and the serial link is left with the two things that really
> are the radio's: where to put the oscillator, and whether to transmit.
>
> Selecting the family fills in three things that are facts rather than
> preferences, so leave them: **Sound format** goes to `IQ (stereo)`, **PTT
> method** to `CAT`, and the port to **57600 8N1** — the firmware's one rate,
> with no menu to change it, so sdroxide pins it when the port opens. The
> **centre offset** is set to zero, because the oscillator is on the dial. Set
> **IQ rate** to whatever your sound card is actually running at; that is what
> makes the panadapter as wide as it is.
>
> **The frequency command covers 3–30 MHz** and nothing outside it. Ask for
> more and the radio answers `Frq out of range.` and stays where it is — the
> dial springs back within a poll, and the log says why.
>
> **What there is nothing to reach.** No mode, power, filter, squelch, meter or
> keyer command exists, because the radio has none of them: transmit power is
> set at the radio, the S-meter is sdroxide's own measurement of the I/Q, and
> CW goes out as a keyed tone through the transmit chain like any other audio.
> (The firmware has an internal CW generator on `*X2`; its own documentation
> says do not use it, and sdroxide never does.)
>
> Written from HobbyPCB's published *Interface Commands* page. **Not verified
> against a radio**, and one thing in particular is a guess: the page says what
> each query reports but not how the reply is framed, so sdroxide accepts a bare
> number, one with the command echoed in front of it, and either line ending. If
> the dial readout does not follow the radio, that is the thing to report.

> **Note:** RIT, XIT and split are driven over the same serial link, by moving
> the radio's dial — see [2.6](Section-2-6-rit-and-xit#26-rit-and-xit). Set them in sdroxide rather than
> on the radio: sdroxide clears the rig's own copies on connect so the two can't
> stack up.

**Which bands are offered.** CAT carries no band table, so sdroxide cannot tell
an HF-only FT-891 from an FT-991A on 70 cm or an IC-9700 on 23 cm. Rather than
guess, it leaves every band live and lets the rig answer: ask a radio for a band
it does not have and it simply declines over CAT, which sdroxide reports in the
log. The real limits on transmit are your licence — the amateur-band gate, which
follows your region ([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)) — and
the rig itself. If you would rather sdroxide held the dial to the radio you
actually own, state an **RX range** and **TX range** at the top of this tab.

#### 6.2.3 HPSDR (network radios)

![The Radio tab with the HPSDR (network) interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-hpsdr.jpg)

With the **HPSDR (network)** interface, sdroxide reaches an OpenHPSDR
(Hermes/Metis-family) Ethernet SDR over the LAN — no sound card or serial port
involved:

- **Devices / Discover** — scan the local network for HPSDR devices and pick one
  from the list. Both protocols are driven: Protocol 1 (the Metis framing used
  by the Hermes Lite 2 and the older Metis/Hermes boards) and Protocol 2. Which
  one a board speaks is detected when the connection opens. A board is listed
  by the gateware's own name with the commercial one beside it — `Angelia
  (ANAN-100D)`, `Orion (ANAN-200D)`, `Saturn (ANAN-G2)` — because those are the
  same radio under two names and only one of them is on the front panel.

  A board found here that then **never starts** — the connection opens, the
  waterfall stays empty, the link is dropped after five seconds and the whole
  thing repeats — is almost always a board that is still streaming to somebody
  else: another program on the network, or a session of this one that ended
  without being able to stop it. The gateware sends to whichever host started
  it and ignores a start command from anywhere else while it is running, and it
  reports itself as **in use** in the discovery listing and the log while that
  lasts. sdroxide sends a stop before every start for exactly this reason, and
  repeats the start command each second while nothing arrives, so a board in
  that state is normally reclaimed within a second or two (issue #365). If it
  is not, close whatever else is holding it — and check that UDP port 1024 is
  not blocked by a firewall.
- **Manual IP** — connect directly to a known address (for example
  `192.168.1.50`), skipping discovery. A manual IP overrides whatever discovery
  found.
- **Sample rate** — the DDC receive rate: 48, 96, 192, 384, 768, or 1536 kHz.
  Protocol 1 boards top out at 384 kHz. Wider rates give a wider panadapter span
  at more CPU/network cost.
- **Receiver (DDC)** — which of the board's receivers this radio runs. A
  Protocol 2 board carries several independently tunable DDCs on one
  connection, so a second radio tab configured with the **same address** and
  **DDC2** gives you a second band from the same board
  ([§2.17](Section-2-17-running-more-than-one-radio#217-running-more-than-one-radio)) — the two radios share the
  Ethernet connection, and closing either leaves the other streaming. The
  transmitter belongs to the DDC1 radio. Sample rate, LNA gain and the filter
  board belong to the *connection*: whichever radio opens it first sets them,
  and later ones adopt them. A Protocol 1 board has DDC1 only and refuses
  anything else with a message saying so.
- **LNA gain** — the front-end gain of a Hermes Lite 2, −12 to +48 dB. It takes
  effect immediately, with no reconnect, and is remembered as the level the
  radio starts at. It is the only analogue gain the board has: too high and the
  ADC clips, which smears spurious signals across the whole band; too low and
  the receiver goes deaf. Start around +20 dB and work from there. The same
  control also appears as **Gain** next to the volume slider in the main window,
  and on the **Device** tab.
- **Power amplifier** — switches on the Hermes Lite 2's onboard PA. **On by
  default**, and what you want unless an external amplifier is driven from the
  board's low-power RF1 output. With it off the radio still keys — the T/R relay
  throws, the PTT line closes and any accessory board follows — but the antenna
  jack makes no power at all, and the relay is deliberately held in receive so
  the antenna connector stays on the receiver. Ignored on boards other than a
  Hermes Lite.
- **Invert spectrum (Swap I/Q)** — mirrors the board's spectrum about the tuned
  frequency, on transmit as well as receive. **On by default**, because a
  Hermes Lite 2 needs it. Turn it *off* only if signals appear on the wrong side
  of the dial and nothing decodes: the giveaway is a waterfall full of
  convincing-looking traces while SSB comes out on the wrong sideband and FT8
  returns no decodes at all (or a handful of CQs from callsigns that don't match
  their grid).
- **Overload protection** — wind the LNA gain back by itself while the board
  reports its ADC overflowing, and let it back up once it stops. **Off by
  default**, because it moves a control you set.

  A Hermes Lite 2 samples the whole of 0–38 MHz onto one 12-bit converter with
  no mixer and no preselector in front of it. A broadcast station a band away
  can therefore drive it into overflow while the band you are looking at shows
  nothing wrong at all: the noise floor climbs, everything intermodulates, the
  decoders stop, and none of it is visible as a signal that is obviously too
  big. The board knows — the overflow flag is in the status bytes it sends with
  every frame — and this is what acts on it. The **OVL** light on the S-meter
  ([2.9](Section-2-9-the-s-meter#29-the-s-meter)) follows that same flag whether or not the loop is
  switched on, so you can run manual gain and still see it happening.

  Switching it on opens three settings:

  - **Step** — how far the gain moves each time, 0.5 to 12 dB. One decibel is
    the step the board's own gain register has.
  - **Attack / decay** — how often the gain may come *down* while the converter
    is overflowing, and how often it may go back *up* once it has stopped. The
    two are deliberately a hundred times apart, and that asymmetry is the whole
    design rather than a tuning choice. Retreat immediately: every millisecond
    of overflow is a receiver full of intermodulation. Return slowly: whatever
    caused it — a neighbour keying, a broadcaster coming up at dusk — has
    usually not gone away, and a loop that recovered as fast as it retreated
    would spend the evening oscillating across the threshold. 100 ms and 10 s
    per decibel are the defaults, which is what PowerSDR's *Auto S-Att* and
    N1GP's HermesIntf have both used.
  - **Range** — the lowest and highest gain the loop may use. The ceiling is
    what stops it deciding how sensitive your receiver should be; the floor is
    where you say that below some point the overload is somebody else's problem
    and the answer is a filter, not another twenty decibels.

  **Nothing happens while you are transmitting.** A board's own transmitter
  leaks into its own receiver, and reading that as a receive overload would wind
  the gain down through every over and hand you a deaf receiver on unkey. The
  main window's **Gain** rail reads the gain the board is actually running, so it
  follows the loop and you can watch what it does — the **LNA gain** slider on
  this page is the level the radio *starts* at, and the loop does not rewrite it.
  Every move it makes is logged with the running count of overflow reports — which is worth having on its own when you are trying to work out
  whether a preamplifier or an antenna is marginal (issue #362).

  Only a Hermes Lite 2 has a front-end gain sdroxide can command, so this is a
  Hermes Lite feature today; the loop itself knows nothing about the board and
  will follow any front end that grows one.
- **Filter board** — how the board's seven open-collector outputs are driven.
  On a Hermes Lite 2 these are the J16 header; every other openHPSDR board has
  them too, **Protocol 2 boards included** (Odyssey 2, ANAN-G2, Saturn — before
  1.6.5 nothing was sent on those at all, whatever this was set to). Leave this
  at **None** unless something really is connected. Those pins are
  general-purpose outputs, and operators also use them for amplifier PTT,
  antenna relays and transverter switching; driving them from band data would
  start operating whatever is wired there. (If what you want is an antenna relay
  that follows *transmit* rather than the band, that is the **T/R switch** tab —
  see [6.11](Section-6-11-tr-switch-protecting-the-receiver-on-transmit#611-tr-switch-protecting-the-receiver-on-transmit) — which drives
  one over USB and sequences an amplifier with it.) There are three ways to
  drive them:

  - **N2ADR filter board** — the low-pass filter follows the band you are on
    (the transmit band while keyed) and the board's 3 MHz receive high-pass is
    switched in above 3 MHz.
  - **Alex / Hermes band code** — the band goes out as a four-bit number on
    outputs 1–4 (160 m = 1, 80 m = 2, 60 m = 0, 40 m = 3, 30 m = 4, 20 m = 5,
    17 m = 6, 15 m = 7, 12 m = 8, 10 m = 9, 6 m = 10), which is what an ANAN's
    Alex board, a Zeus SDR, a HiQSDR and Quisk all expect. Outputs 5–7 stay off
    — they carry no part of the band code, and on those boards they are the
    spare pins operators wire to a preamplifier, an attenuator or a
    transverter.
  - **Custom** — you state the words yourself in the table that appears below,
    described next.

  Both presets follow the transmit frequency while keyed and the receive
  frequency otherwise, and this takes effect on **Apply / reconnect**.

  These seven pins are *external* switching. A Protocol 2 board that has an
  **internal** Alex filter chain (an ANAN-100/200, an ANAN-7000/8000, an
  ANAN-G2) has that switched for it as well, and there is nothing to set: the
  transmit/receive relay, the band filters and the ANT1 jack follow the radio's
  own frequency automatically. Note *the radio's own* — with a transverter in
  front, the internal filters are set for the I.F. the board actually works on,
  while the open-collector outputs above follow your dial, which is the band on
  the air. Before 1.6.9 none of this was sent, so an internal Alex chain sat
  with every relay released.
- **Open-collector outputs by band** — the table **Custom** opens: one control
  word per band, written in hexadecimal the way your hardware's documentation
  states it, with **bit 0 = output 1** and **bit 6 = output 7**. It is there for
  everything the two presets do not fit — an antenna switch, an amplifier's band
  decoder, a transverter sequencer, a filter board with its own wiring.

  Each band has **two** words. **RX** is asserted while you are receiving on
  that band and **TX** while the transmitter is keyed. Make them the same for a
  filter, which has to be in circuit both ways, and different for anything that
  belongs on one side of the changeover only — an amplifier's key line, a
  receive preamplifier's bypass. The outputs each word asserts are listed beside
  it, so there is no need to convert in your head. A band left at `0x00` asserts
  nothing. The last row, **Other**, is everywhere outside the amateur bands —
  short-wave listening, and anything a transverter's dial lands on that no band
  covers; without it a custom table would leave those frequencies unfiltered
  where a preset gives them the nearest filter it has.

  **FILL FROM N2ADR** and **FILL FROM ALEX BAND CODE** replace the table with
  what that preset would send on every band, which is how you configure a board
  that is *nearly* one of them: pour the preset in, then change the pins that
  differ. **CLEAR** puts every band back to nothing. The table is kept even
  while a preset is selected, so switching to one to compare and back again does
  not lose it.

  What is driven is the seven open collectors, and only those. sdroxide does not
  send a genuine Alex board's own 32-bit filter word on either protocol — the
  **Alex / Hermes band code** preset is that band code on the open collectors,
  which is what the boards listed above read. The Protocol 2 byte carrying these
  outputs is taken from the published field layout and has **not** been verified
  against a Protocol 2 board here; reports are welcome.
- **Transmit buffer** — how far ahead of real time transmit audio is fed toward
  the board, 10 to 500 ms, before sdroxide slows down to feed it at exactly the
  rate the board consumes it. That head start is the only thing covering a
  hiccup between one block and the next: a stall shorter than it is inaudible,
  a longer one empties the buffer and goes out as chopped audio. The **30 ms**
  default is right for a wired LAN, where the link contributes almost no jitter
  of its own. Over **WiFi or a VPN**, where it does, raise this until the
  stutter stops — 100 to 200 ms is usually plenty. The cost is transmit
  latency: the same delay is added between speaking and transmitting, and
  between releasing PTT and the transmitter dropping. Unlike the Icom LAN
  setting of the same name, this is not a buffer inside the radio — OpenHPSDR
  has no such thing — so it only widens sdroxide's own margin on this side of
  the network. Takes effect on **APPLY**, which reconnects to the board.
- **PureSignal** — adaptive predistortion: linearise the transmitter from a
  sample of what it actually emitted. Every amplifier compresses near its
  ceiling, and compression on a multi-tone signal — which is what SSB and every
  digital mode are — is intermodulation, landing either side of your
  transmission on other people's contacts. Backing off is the traditional
  answer and costs most of the amplifier. Predistortion instead sends a
  deliberately *wrong* signal, bent by the inverse of the amplifier's own
  curve, so what comes out is right; twenty-odd decibels of IMD improvement is
  the usual figure, and the amplifier keeps its power. See below for what it
  needs.

Receive is wideband IQ, so the full panadapter and the skimmers work.

**PureSignal needs the transmit sample to reach the receiver.** The board is
commanded in duplex, so its receiver keeps running through an over — that is the
feedback path, and there is no second receiver involved. What is needed is a
**directional coupler** on the amplifier's output and an **attenuator** after
it, feeding an input the T/R switch does not take away on transmit. On a Hermes
Lite 2 that means the **IO board's PureSignal jack (J10)**, with **IO board RX
input** set to *"IO board J9, PureSignal on transmit"* so the board switches it
in for the length of every over. A coupler into the radio's own antenna jack
will not do: the T/R relay disconnects the receiver there for exactly the period
being measured.

Set the attenuation so the feedback is strong but well clear of clipping — a
Stockton bridge is about 36 dB down across HF, and the reference feedback unit
adds another 25 dB. Two things hold whatever it is fed:

- the correction table starts at **unity**, so a coupler that is not connected,
  a receiver that is deaf, or an alignment that never locks all leave the
  transmitter exactly as it would have been;
- and it **cannot make the transmitter louder** — the table is normalised at the
  top, so a compressing amplifier is linearised by taking small-signal gain away
  rather than by asking for more than full scale.

**The S-meter says which it is.** With PureSignal switched on, the meter face
carries a small **PS** readout in its bottom-right corner, opposite the
temperature: `PS 4dB` while the loop is locked and correcting (a `*` after it
means **Hold** is on), and an amber `PS --` while it is switched on but has not
found the transmission in the feedback — which is the ordinary failure, and one
that is otherwise invisible, since an unlocked loop transmits exactly as it
would have with the feature off. Hover the meter for the match score behind it.
Nothing is shown at all on a radio that is not running a loop. The reading is
from the last over and stays put between them, which is when you want to read
it.

The log says the same thing at more length: while transmitting you get either
*"PureSignal is correcting N dB of compression"* or *"PureSignal has not found
the transmission in the receiver's stream"*, every few seconds. **Table steps** is how finely the
curve is modelled (32 is a sensible start) and **Adaptation** how fast it
follows the coupler; slow is right, because it is averaging a curve that does
not move out of a path that has noise in it. **Hold** stops it adapting and
keeps what it has learned.

> ⚠️ **Not verified against hardware.** No amplifier has been on the end of this
> on a Hermes Lite 2. The processor itself is exercised against a simulated
> compressing amplifier and converges; that says the arithmetic is right, not
> that a real feedback path is what it expects. The safe failure — nothing
> coupled in, so nothing learned and the transmitter left alone — is the one it
> is built around, but treat the first over as an experiment and watch the log.

The radio's own **PTT input** keys sdroxide too: a foot switch or mic button on
the board's PTT connector (a Hermes Lite 2's CN4 jack) transmits exactly as the
on-screen PTT button does, safety rails and all. It belongs to the DDC1 radio —
the one that owns the transmitter — so a second radio tab on another DDC never
keys on it. Currently Protocol 1 only.

An **N2ADR HL2IOBoard** on the accessory bus is found and driven automatically:
there is nothing to switch on. sdroxide asks the bus whether one is there when it
connects, clears its registers (they are static, and survive whatever program
drove the board last), and from then on keeps it told of both frequencies:

- the **transmit frequency**, which is what an external amplifier, a transverter
  or a loop antenna switches bands on. It goes out **as you tune**, not at
  key-down, so the amplifier is already on the band before any RF appears.
- the **receive frequency**, sent as the board's own one-byte band code, which
  its firmware can use to pick a receive antenna and preselector.

Updates are limited to one every half second, as the board's documentation asks,
so a spun dial cannot flood its I2C bus — and the receive code covers a whole
band at a time, so ordinary tuning puts nothing on the bus at all. What the
board's outputs then *do* is decided by the firmware **you** program into its
Pico: by design, sdroxide sends the frequencies and nothing else. Run with
`RUST_LOG=sdroxide_hpsdr=debug` to watch the board being found and each update
going out.

- **IO board RX input** — the board's `REG_RF_INPUTS`, and the one thing about it
  sdroxide cannot work out for itself. Leave it at **Radio's own input** unless
  you have wired the IO board's own SMA jacks: J9 can replace the radio's receive
  input, and J10 is a PureSignal (transmit sample) input. Selecting **IO board
  J9** with nothing connected to it leaves the receiver deaf. Takes effect on
  *Apply / reconnect*. Once it is set to one of the J9 choices, the three inputs
  also appear on the receiver's **ANT** control and are remembered **per band**
  like any other receiving antenna — so a transverter band can listen on J9
  while HF stays on the radio's own jack. Left at *Radio's own input*, no ANT
  control is shown, because an HL2 that has never used J9 has nothing there.

> **Help wanted — the HPSDR backend is not fully tested yet.** 
> If you own an HPSDR board, you can help by running with diagnostic logging 
> and reporting what you see:
>
> ```sh
> RUST_LOG=sdroxide_hpsdr=debug sdroxide
> ```
>
> Use `sdroxide_hpsdr=trace` for per-packet detail. The log shows discovery
> replies (board, protocol, MAC, raw bytes), the protocol and sample rate chosen,
> the first RX datagram's structure, and a periodic *RX throughput* line
> (datagrams/samples/ksps). A plausible ksps close to the selected sample rate
> means the receive decode is working; `no … I/Q datagrams after 3 s` or an
> implausible rate points at a firewall or a wrong offset. On transmit, a
> Hermes Lite also reports why nothing is going out: the log states whether the
> onboard PA was switched on at connect, and warns if the board says its
> transmitter is inhibited or its transmit FIFO under- or overran. Please attach
> that output to a bug report.

#### 6.2.4 TCI (network): ExpertSDR3 and Thetis

![The Radio tab with the TCI (network) interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-tci.jpg)

With the **TCI (network)** interface, sdroxide connects to a TCI server — such as
Expert Electronics **ExpertSDR3** or **Thetis** — over a WebSocket, receiving a
wideband IQ stream and transmitting audio back:

- **Server address** — the TCI `host:port`. The default `127.0.0.1:50001` is
  ExpertSDR3's TCI listener on the same machine; enable *TCI* in the SDR software
  first.
- **IQ sample rate** — the receive IQ stream rate: 48, 96, or 192 kHz.
- **Receiver** — which of the rig's receivers this radio runs. A rig with two
  (a SunSDR2DX) can serve two radio tabs from one connection: one radio on
  **RX1** and a second radio, same server address, on **RX2**, each
  independently tunable — sdroxide's dials and the SDR software's dials track
  each other per receiver ([§2.17](Section-2-17-running-more-than-one-radio#217-running-more-than-one-radio)). The two
  radios share the WebSocket, so closing either tab leaves the other
  streaming. The transmitter belongs to the RX1 radio, and the IQ rate belongs
  to the connection: whichever radio connects first sets it. Asking for a
  receiver the rig does not have is refused with the count it reported.
- **Test connection** — verify sdroxide can reach the server and report what it
  found, without leaving the dialog.

Receive is wideband IQ (full panadapter and skimmers); transmit sends audio to
the TCI server, which modulates it. Receive reaches 160 MHz and transmit covers
HF, 6 m and 2 m, so a rig with a VHF section (a SunSDR2 PRO or DX, an MB1) keys
up on 2 m without a stated TX range; the amateur-band gate keeps you inside your
region's allocation, and the rig declines anything it cannot do.

> **The SDR software has to be running.** TCI is served by ExpertSDR3 or Thetis,
> not by the radio's own firmware, so sdroxide connects to that program rather
> than to the transceiver. On a **standalone set — an MB1, a Colibri, any SunSDR
> with a computer inside it — that program runs on the computer inside the
> radio**, and it has to be started there with *TCI* switched on before anything
> can attach. This is not a limitation of sdroxide and no other TCI client avoids
> it: the same is true of the TS-480 CAT emulation those radios offer, which
> ExpertSDR3 also provides. A refused connection says as much in the message.

> This is sdroxide acting as a TCI *client*. For the other direction — sdroxide
> acting as the rig so WSJT-X and friends can drive it — see
> [§ 5.8.2 Built-in TCI server](Section-6-9-servers-letting-other-programs-drive-the-radio#682-built-in-tci-server).

#### 6.2.5 RTL-SDR (USB dongles)

![The Radio tab with the RTL-SDR interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-rtlsdr.jpg)

The **RTL-SDR (USB)** interface drives an RTL2832U dongle directly, using
sdroxide's own USB driver. There is no SoapySDR and no libusb involved, so this
works in every build — including the standard Windows `.msi` and macOS `.dmg` —
with nothing extra to install beyond access to the device itself (see the
README's *RTL-SDR permissions*).

Supported tuners are the **R820T**, **R820T2** and **R828D**, which between them
cover essentially every dongle still sold, including the RTL-SDR Blog V3 and V4.
Older E4000 and FC001x sticks are not supported; sdroxide names the button it
found and suggests the SoapySDR backend instead.

Receive only — there is no transmit path in this hardware.

- **Dongle** — which stick to open, by USB serial. **Rescan** re-lists the bus;
  it opens nothing, so it is safe to press while receiving. Dongles ship with the
  serial `00000001` from the factory, so if you run more than one, program
  distinct serials (with `rtl_eeprom`) before you can pin them individually.
  Leaving this at *first one found* is fine with a single dongle.
- **Sample rate** — the resampler reaches 225–300 kHz and 900 kHz–3.2 MHz, with
  nothing in between; the list offers only rates the hardware produces exactly.
  2.4 Msps is the default and the highest that runs reliably on most hosts.
  3.2 Msps is offered but drops samples on many machines.
- **AGC** — the tuner and the demodulator have independent automatic gain loops.
  *Manual* (no AGC) is the right setting for measurement and for weak-signal
  digital modes, where a gain loop pumping on a strong neighbour costs you the
  signal you were decoding.
- **Tuner gain** — applies immediately, no reconnect. The tuner has 29 discrete
  steps, so the value snaps to the nearest one it can actually produce.
- **Frequency correction** — the dongle's crystal error in parts per million.
  You do not have to guess it: run

  ```sh
  RUST_LOG=sdroxide_rtlsdr=debug sdroxide
  ```

  and after about twenty seconds the log prints a line like
  `clock: 2400017 sps, +7.0 ppm — set this as the ppm correction`. That is the
  number to type in. It is measured from the dongle's own sample clock, which is
  the same oscillator the tuner runs from, so correcting it corrects your
  frequency readout too.
- **HF reception** — the tuner itself starts at 24 MHz. Below that:
  - an **RTL-SDR Blog V4** upconverts in hardware, so HF simply works and the
    dial reads correctly with no offset to apply anywhere. On that path the
    tuner's own tracking filter is switched out of circuit: what reaches it is
    the upconverter's output, already filtered on the way in, so the
    preselector could only add insertion loss — and loss ahead of the LNA is
    noise figure, which is heard as a raised noise floor across HF;
  - other dongles reach HF only by **direct sampling** the ADC's Q branch, which
    is what a V3's HF port is wired to. *Automatic* switches at the tuner's own
    24 MHz floor (with hysteresis above it, so a dial parked near the boundary
    does not flap); *Direct sampling (Q branch)* forces it; *Off* disables HF
    entirely.

  Direct sampling reaches every HF band, including **17 m and 15 m** — the two
  that sit above the ADC's 14.4 MHz Nyquist limit and below the tuner's floor,
  with nowhere else to go. They arrive in the ADC's second Nyquist zone, the
  right way up, and you tune them at their real frequency like anything else.
  What you should expect is that whatever is at `28.8 MHz - dial` comes with
  them: there is no filter in front of the ADC, so 17 m carries 10.7 MHz and
  15 m carries 7.726 MHz folded on top. Both are quiet enough that FT8 decodes;
  an HF preselector in front of the dongle removes them entirely. 12 m and 10 m
  are above 24 MHz, so *Automatic* gives them to the tuner and the question does
  not arise.

  Switching between the tuner and direct sampling re-initialises the tuner and
  briefly interrupts the stream.
- **IQ correction** — clears the two artefacts every dongle puts in its own
  spectrum: the **DC spike** parked permanently on the centre of the span (the
  tuner's local oscillator leaking back into its own mixer, plus the converter's
  offset), and the **mirror image** each signal leaves reflected about that
  centre, because the I and Q paths never match exactly in gain and phase. Both
  are the receiver talking to itself; nothing on the antenna produces them. The
  R820T has no offset-tuning mode to move the oscillator out of the passband, so
  correcting the samples is the only way to get a clean centre.

  sdroxide measures the imbalance from the samples themselves and needs no
  calibration: it converges in around a third of a second at 2.4 Msps and then
  tracks slowly, so it settles on the dongle rather than chasing a fading
  signal. Typical dongles gain 25–40 dB of image rejection from it.

  On by default, and it applies the moment you tick it — no reconnect. Turn it
  off when you want to see the front end as it really is, or when measuring the
  receiver itself.

  Two things are worth knowing. A spectrum that genuinely is symmetric about the
  centre — two equally strong carriers the same distance either side of the dial
  — looks exactly like an imbalance; sdroxide recognises a measurement no
  receiver could produce and holds its estimate instead of chasing it, so the
  worst such a signal does is stop the correction improving while it is there.
  And an **AM station tuned dead on the dial has its carrier at DC as well**, so
  the correction takes that carrier out along with the spike and the audio
  distorts: tune a kilohertz off it — the demodulator does not care — or switch
  the correction off.
- **Bias tee** — feeds roughly 4.5 V DC up the antenna coax for a mast-head
  preamplifier.

> **The bias tee puts DC on the feedline.** Never enable it with a transceiver,
> a DC-grounded antenna, or a preamplifier powered from somewhere else on the
> other end of the cable. sdroxide turns it off again on a clean shutdown, and
> shows a standing warning while it is on, because the setting is remembered
> across restarts and there is otherwise nothing to tell you.

If the dongle is unplugged, sdroxide notices within a few seconds and reconnects
by itself when you plug it back in — no need to press Apply. A dongle left
streaming by a program that was killed rather than closed is reset automatically
on the next open, so it does not need physically replugging either.

#### 6.2.6 SmartSDR (FlexRadio network radios)

![The Radio tab with the SmartSDR interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-smartsdr.jpg)

With the **SmartSDR / FlexRadio (network)** interface, sdroxide drives a
FLEX-6000 or FLEX-8000 over the LAN. It connects as a GUI client on TCP 4992,
creates a panadapter and a **DAX IQ** stream, and receives raw complex baseband
from it — so the panadapter, the waterfall, the skimmers and every digital mode
are sdroxide's own, working from the radio's samples rather than from a picture
the radio already drew. Transmit sends audio over a DAX TX stream, which the
radio modulates.

- **Radios / Discover** — a FlexRadio announces itself on the local network
  about once a second, so **Discover** listens for a couple of seconds rather
  than probing. A radio already claimed by another GUI client is listed but
  greyed out unless multiFLEX is enabled on it.
- **Address** — overrides the selection above. Radios reached through a router
  or a VPN never broadcast to you, so those have to be entered by hand.
- **IQ sample rate** — 24, 48, 96 or 192 kHz. **192 kHz is the radio's maximum
  for a DAX IQ stream**, and therefore the widest span this interface can show;
  it is not a limit sdroxide imposes. Nor is there a setting that gets round it:
  binding a DAX IQ channel to a panadapter makes the radio set that panadapter's
  span *to the DAX IQ rate*, so the two are one number. A wider view of the band
  has to come from the radio's own panadapter picture, which is what SmartSDR
  draws — run it alongside if you want one; the two clients coexist (see **Two
  clients, one identity** below).
- **DAX IQ channel** — the radio has four. Change this only if something else on
  the network already holds channel 1; the radio refuses the same channel twice.
- **Station name** — shown against this session in the radio's client list. The
  radio also remembers a client by it and restores that client's slices, so
  renaming makes the radio treat sdroxide as a new one.
- **GUI client ID** — the identity the radio files those restored slices under.
  Leave it empty and sdroxide derives one from the station name, which is stable
  across restarts but *not* unique: every sdroxide that kept the default station
  name derives the same one. See **Two clients, one identity** below.
- **Invert spectrum (Swap I/Q)** — mirrors the radio's I/Q about the centre of
  the panadapter. **Off by default**, which is how a FLEX-6600 was verified.
  Try it if receive audio is unintelligible on USB *and* on LSB and nothing
  decodes, while the waterfall looks entirely convincing: that is what a
  mirrored stream looks like, and it is the one fault with no other symptom
  (issue #368, reported on a FLEX-8400M). Applies on **Apply / reconnect**.
- **Network MTU** — the largest datagram the radio may put on the wire, 1450 by
  default, which is what SmartSDR itself asks for. Lower it if the radio reaches
  you through a VPN or a tunnel with a smaller MTU: the spectrum rides UDP, and
  a path that drops IP fragments delivers *nothing* rather than delivering less.
- **Test connection** — checks the radio answers *without* registering as a GUI
  client, so it will not disturb a SmartSDR session already running. It also
  does not exercise the streaming path, which is a separate thing that can fail
  — see **No spectrum** below.
- **Copy diagnostic report** — see below.

Tuning moves the radio's own slice, so its front panel and any second client
follow your dial rather than the other way round. TX power and TUNE power
command the radio's `rfpower`/`tunepower`, and SWR and forward power come back
from the radio's meters while you transmit.

**Two clients, one identity.** A FlexRadio identifies a GUI client by a UUID,
and settles two clients arriving with the same one by disconnecting whoever had
it first — reporting `duplicate_client_id` and handing the newcomer their
slices. Because the default identity is derived from the station name, and the
station name defaults to `sdroxide`, two sdroxide installations on one radio
arrive holding the same UUID, as do two windows of one installation. Left alone
that is not an eviction but a tug-of-war, each side reconnecting and throwing
the other off every few seconds.

sdroxide asks the radio who is already connected before it registers, and takes
a one-session identity instead of evicting anyone it finds holding its UUID. If
the radio evicts *it* anyway, it remembers that and reconnects transiently
rather than fighting back. The cost either way is the radio's session restore —
a transient identity is one the radio has never seen, so it has no slices filed
under it. Set a **GUI client ID** of your own (any UUID will do) to keep the
restore and still be distinct from every other sdroxide.

**Panadapters are a fixed resource.** A DAX I/Q stream is centred on a
panadapter, so sdroxide needs one — and the radio has only so many: two on a
FLEX-6400, four on a 6600 and up, shared with whatever SmartSDR has open. A
radio also *restores* a GUI client's panadapters when that client comes back
under an id it has used before, so the one from your last sdroxide session is
usually still waiting.

sdroxide takes that one up again rather than asking for another, and removes it
on the way out. When every panadapter on the radio is in use anyway — SmartSDR
with two open on a 6400, say — it borrows one instead of refusing to receive:
that panadapter's span and centre follow this receiver while sdroxide is
connected, and it is left alone at shutdown because it belongs to somebody else.
The log and the diagnostic report say when that has happened. Close a panadapter
in SmartSDR if you would rather sdroxide had one of its own.

**No spectrum.** The control link is TCP and the spectrum is UDP, so a radio can
answer everything you ask it and still send you nothing. If the panadapter stays
empty while the frequency readout tracks the radio, suspect the UDP path. On a
computer that has never run SmartSDR, **its own firewall is the usual answer**:
SmartSDR's installer adds a rule for itself and sdroxide arrives without one. A
VPN comes next, then an MTU smaller than the **Network MTU** setting.

**Unintelligible audio.** Two faults sound the same and nothing on screen tells
them apart: a receive chain running at the wrong sample rate, and a mirrored
spectrum. The diagnostic report's `--- streams ---` section settles the first —
each DAX I/Q stream carries a line stating the rate it is *measured* to be
delivering against the rate its packets claim, and flags them when they
disagree. If those two agree, try **Invert spectrum** above for the second.

sdroxide says so on connect when nothing arrives, and the diagnostic report's
`--- streams ---` section is where to confirm it. It opens with a count of the
datagrams that reached the machine at all, which separates the two silences: zero
means the radio's UDP never got here and the fault is outside sdroxide, while a
non-zero count with no streams listed means it did arrive and sdroxide could not
read it — a bug worth reporting.

One case sdroxide repairs by itself: some firmware ignores the UDP port a client
asks for and streams to 4991, FlexLib's own. When the radio refuses that request
sdroxide listens on 4991 too and says so in the report. It takes that port *only*
in that case, so SmartSDR can still be started alongside on the same machine.

Receive covers 30 kHz to 54 MHz, and to 165 MHz on the models with a VHF
receiver (the 6600, the 6700 and the 8000 family). On those, transmit is offered
on 2 m as well as HF and 6 m — a FLEX's own PA stops at 6 m, but a transverter
on the XVTR port transmits at the band the slice is showing, and sdroxide cannot
see SmartSDR's transverter table to tell the two apart. Without a transverter
the radio simply declines the key-down.

> **Help wanted — this backend has not been verified against real hardware.**
> It was written from the published wire format and tested against a simulator,
> which proves the bytes are self-consistent but not that a FLEX agrees with
> them.
>
> Every session records a **protocol trace** — each control line in both
> directions, the first packet of each VITA-49 stream, and per-stream packet and
> loss counters. It is always recording, so there is no log level to set in
> advance and nothing to reproduce twice: press **Copy diagnostic report** and
> paste it into an issue. That report is what makes a fault diagnosable by
> somebody who does not own the radio.
>
> If you do not have a FLEX either, you can still exercise the backend: a
> wire-level radio simulator ships in the source tree. Run
> `cargo run -p sdroxide-smartsdr --example sim`, then point this tab at
> `127.0.0.1:4992`.

#### 6.2.7 PlutoSDR (ADALM-Pluto)

![The Radio tab with the PlutoSDR interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-plutosdr.jpg)

An **ADALM-Pluto** — the AD9361/AD9363 learning radio — driven directly over
**IIOD**, the protocol its on-board daemon speaks on TCP port 30431. sdroxide
implements that protocol itself, so **there is nothing to install**: no
SoapySDR, no libiio, no driver package. It is in every build, including the
standard Windows and macOS packages.

Wideband IQ receive *and* transmit.

**A Pluto is a network device, even on a USB cable.** This surprises people, so
it is worth stating plainly: plugging the Pluto in does not create a serial port
— it creates a **network adapter**. The radio takes `192.168.2.1` on that link
and your computer takes `192.168.2.10`. That is why this tab asks for an address
rather than for a serial number, and why a Pluto on your Ethernet LAN is
configured in exactly the same way as one on your desk.

- **Radios** and **Discover** — asks the network for IIO devices (`_iio._tcp`,
  which is what the Pluto's own daemon advertises) *and* tries `192.168.2.1`
  directly. The direct try matters: multicast across a USB gadget link is
  exactly the sort of traffic a host firewall drops without saying so, and the
  address works even when the announcement never arrives. Each answer is opened
  and identified, so nothing is listed on the strength of an announcement alone.
- **Address** — overrides the selection. `192.168.2.1` is the default; a
  hostname (`pluto.local`) or a `host:port` works too. If you have used libiio
  before: `ip:192.168.2.1` is accepted, and a `usb:` URI is refused with an
  explanation, because this backend reaches the radio over the network the USB
  cable already provides.
- **Receiver** — which of the AD9361's receive chains this radio runs. A
  2R2T-capable board — a Pluto+, or a rev. C Pluto unlocked to two channels —
  can serve two radio tabs from one box: one radio on **RX1** and a second,
  same address, on **RX2**, each with its own antenna
  ([§2.17](Section-2-17-running-more-than-one-radio#217-running-more-than-one-radio)). Unlike a TCI rig or an HPSDR
  board, the chains are **not independently tunable**: one local oscillator
  serves both, so retuning either radio moves both, and both panadapters
  follow. What RX2 buys is a second *antenna* on the same spectrum — receive
  diversity, comparing polarisations, or A/B-ing two antennas live — not a
  second band. The radio's title says *shared LO* as a reminder. The
  transmitter belongs to the RX1 radio, and a stock 1R1T Pluto refuses RX2
  when it connects, with a message naming what it found.
- **Test connection** — opens the radio, reads what it says about itself, and
  reports the model, the firmware version, and **the tuning range this
  particular board has**. Worth pressing once (see AD9363 vs AD9364 below). It
  does not start a stream.
- **Sample rate** — the AD9361 reaches 61.44 Msps; the USB network link does
  not. 2 Msps of 16-bit I/Q is already 64 Mbit/s before framing, which is most
  of a USB 2.0 link, so the list stops where it does. Anything above 3.84 Msps
  is marked, and is realistic only over Ethernet. Takes effect on **Apply /
  reconnect**.

  **A stock Pluto cannot go below about 2.084 Msps.** With the AD9361's
  internal FIR decimator bypassed — which is how the radio arrives, and how
  sdroxide leaves it — the lowest rate the button's clock tree can produce is
  25 MHz ÷ 12. The rates under that are still offered, because a board someone
  has loaded a filter into can honour them, but on an ordinary Pluto they are
  rounded up and the connection message says so. They are marked in the list.
- **Analog filter** — the AD9361's baseband filter, or `auto`, which opens it to
  nine tenths of the sample rate. Wide on purpose: the receiver parks its
  oscillator a quarter of a span off your dial to keep signals clear of the DC
  spike a zero-IF radio has, and a filter narrower than that offset would cut
  off exactly the part it moved them to. If you narrow this by hand and the
  radio seems to get *worse* around the dial frequency, that is why.
- **AGC** — four modes, because the AD9361 has four and they behave differently
  on the air. **Slow attack** is the default and suits SSB and CW, where a fast
  loop pumps on every syllable. **Fast attack** suits signals that appear
  suddenly and at very different strengths. **Manual** is the setting for
  measurement and weak-signal digital modes. **Hybrid** is a digital loop with
  an analog fast-attack safety net. (SoapySDR can only say "AGC on" or "AGC
  off"; this is one of the reasons the native backend exists.)
- **RX gain** — 0–71 dB, applied as you move it. It only reaches the radio when
  the AGC is in manual: in the other modes the AD9361 owns that register and
  refuses the write outright, which is why the slider greys out. A value you set
  in manual is remembered and reapplied the next time you switch back, so
  changing AGC mode does not lose it.

  Both of those are **per chain** on a two-channel board: the AD9361 keeps a
  gain register and a gain-control mode for each, so RX2 has its own of both and
  its AGC mode is set alongside RX1's when the radio opens. If a chain is ever
  found somewhere else — another program moved it, or a firmware boots one in an
  attack mode — the gain write is not simply lost: the mode is put back where
  you asked for it and the gain sent again.
- **TX gain** — negative, because the AD9361 states transmit level as
  *attenuation*: `0 dB` is full output and `−89.75 dB` is as close to off as the
  part gets. Applied as you move it. On connect the transmitter is set to its
  quietest *first* and your value applied second, so nothing the previous
  program left in the attenuator is ever live. This is the **hardware**
  level, and it is not the Drive slider on the Transmit module: Drive scales
  the samples sdroxide sends, TX gain sets how loudly the radio plays them, and
  the two multiply ([2.10](Section-2-10-transmit#210-transmit)).
- **Frequency correction** — reference error in parts per million, applied by
  sdroxide to every frequency it asks for. It is deliberately **not** written to
  the radio's own `xo_correction`, which is persistent and would outlive the
  session and surprise the next program to open the radio. Run with
  `RUST_LOG=sdroxide_pluto=debug` and the log prints the measured clock error
  after about twenty seconds — that is the number to enter.
- **Duplex** — whether the AD9361 runs both directions at once (**FDD**, how a
  Pluto boots and what sdroxide has always left it in) or one at a time
  (**TDD**). Leave it on FDD unless you want the **PTT pins** below: TDD is what
  those key from, and it rules out *Full duplex*. Takes effect on Apply.
- **PTT pins** — which pair of the Pluto's four GPO test points follows the
  radio, for keying an external amplifier, LNA or transmit-receive switch with
  no host software in the loop. **Off**, **GPO0 = RX, GPO1 = TX**, or **GPO2 =
  RX, GPO3 = TX**. Picking a pair puts the radio in TDD whatever *Duplex* says.
  See *Keying an external amplifier*, below. Takes effect on Apply.
- **Buffer size** — how much the radio holds before each transfer, in complex
  samples, with the airtime and byte count it works out to shown beside it. The
  default of 32768 is about 16 ms at 2 Msps: long enough that the per-transfer
  round trip is not the bottleneck, short enough that a retune is not visibly
  late. **Halve it if the log reports the receive socket being replaced** (see
  *When the receive stream stalls*, below) — a smaller transfer is both less
  likely to be caught by a hiccup part-way through and quicker to make good
  afterwards. Raise it to trade retune latency for fewer round trips. Takes
  effect on Apply.
- **RX / TX port** — the AD9361's `rf_port_select`. A stock Pluto wires one of
  each (`A_BALANCED` and `A`), so leave these empty unless you have a board that
  does not. The **ANT** control only offers the ports the board will actually
  switch to: each is tried once as the radio connects, and a Pluto whose device
  tree locks the port — every stock one — offers just the port it is on. The
  transmit-monitor loopbacks are never offered (issue #314). While the AGC is in
  one of its attack modes the main window's **Gain** slider is greyed out, since
  the AD9361 ignores a gain written then; set the AGC to *Manual* to use it
  (issue #417).

**AD9363 or AD9364.** A stock Pluto is an AD9363 and covers **325 MHz–3.8 GHz**;
a great many have had the well-known firmware change applied, which turns them
into an AD9364 covering **70 MHz–6 GHz** with a 56 MHz filter. sdroxide does not
ask you which you have and does not guess — it reads the limits off the device
every time it connects, so the band buttons and the transmit gate follow the
radio you actually own. Press **Test connection** to see which it reported. (If
a firmware publishes no limits at all, sdroxide says so rather than quoting the
fallback figures as fact.)

**70 MHz is not the floor any more.** The two figures above are the ones
Analog Devices' own firmware publishes. The community firmware that most of the
current AD936x work happens in — [**tezuka**](https://github.com/F5OEO/tezuka_fw),
by F5OEO — takes the same silicon down to **47.5 MHz**, which is what puts
**6 m and 4 m** inside a Pluto's range instead of just outside it. It also adds
an 8-bit complex sample mode (about 14 MHz of span over USB, 45 MHz over
gigabit Ethernet), RX1/RX2 and TX1/TX2 switching, and — the part worth having
on its own — **SD-card boot**, so a firmware that does not suit you is undone
by taking the card out rather than by unbricking a board. It builds for about
ten boards: the original Pluto, PlutoPlus, ANTSDR E200/E310, Fishball/PlutoSky,
SignalSDR Pro, LibreSDR/ZynqSDR, Pluto Nano and the PCIe and Mini
OpenSDRLab boards.

Nothing has to be configured in sdroxide to use it. The tuning range, the
sample rate and the on-the-wire sample format are all read off the device as it
connects rather than assumed, so a board running tezuka reports its own limits
and its own format and sdroxide follows them. What that means in practice is
that the band buttons open up as far as the firmware says and no further. This
is read from what the firmware publishes rather than measured here — no
tezuka board has been on this bench — so treat the 47.5 MHz figure as the
firmware's claim, and press **Test connection** to see what your own board
actually answers.

**The Fishball/PlutoSky build carries a DATV stack you are probably not using.**
That variant of tezuka ships, on top of the bare IIOD/AD9361 essentials, a whole
amateur-television transmit stack: an MQTT broker (`mosquitto`) and several
subscribers, a web server (`maia-httpd`), an NFS server, `gpsd`, and a handful of
shell watchers that re-run themselves (`api_controller.sh`, `bitrate_strategy.sh`,
`mqtt_obs_ctrl.sh`, `watchconsoletx.sh`, `watchdatveasy.sh`, `watchconsolefreq.sh`,
`pluto_mqtt_ctrl`, `pluto_stream`). On the Zynq 7020's two Cortex-A9 cores and
743 MB of RAM that costs real capacity even when no DATV transmission is running,
and one station using the board purely as a wideband receiver for sdroxide
reported it climbing to a load average above 12, a kernel RCU stall, and then an
IIOD link that collapsed into a tight `os error 11` / `os error 32` loop until
the board was unreachable. After shutting the stack down, the same board held
about 607 MB free and a load of 1.1–1.3 through more than two hours of continuous
streaming.

**Its root filesystem lives in RAM, so editing `/etc/init.d` achieves nothing.**
This is the part that wastes people's evenings: `/` on this firmware is a rootfs
regenerated from the firmware image at every boot. Scripts you edit there —
`S95bgcript`, `S96plutostream` — are correct when you check them and back to
their original contents after a reboot. Only `/mnt/jffs2` is real flash, and the
stock `S98autostart` runs `/mnt/jffs2/autorun.sh` if it exists. That file is the
one place a change survives:

```sh
cat > /mnt/jffs2/autorun.sh << 'EOF'
#!/bin/sh
sleep 5
# The DATV stack — nothing to do with receiving.
pkill -f watchconsoletx.sh
pkill -f watchdatveasy.sh
pkill -f watchconsolefreq.sh
pkill -f api_controller.sh
pkill -f mqtt_obs_ctrl.sh
pkill -f bitrate_strategy.sh
pkill -f pluto_mqtt_ctrl
pkill -f pluto_stream
pkill -f "inotifywait.*ensm_mode"
pkill -f "inotifywait.*RX_LO_frequency"
# MQTT, web, GPS and NFS — likewise.
pkill -f mosquitto_sub
pkill mosquitto
pkill -f maia-httpd
pkill gpsd
rpc.nfsd 0 2>/dev/null
pkill rpc.mountd
pkill rpc.statd
EOF
chmod +x /mnt/jffs2/autorun.sh
reboot
```

It leaves everything the board needs to stay reachable and to stream: `iiod`,
`dropbear` for SSH, `chronyd`, `avahi-daemon`, the loggers, the watchdog, the
network daemons and `update.sh` for firmware updates over USB. Do this only if
you are certain you will not want the DATV side — the `inotifywait` watchers it
kills are also what some tezuka builds use to follow the tuned frequency — and
remember that it is your board. None of this has been run here: it is the
recommendation of the operator who reported it (issue #379), on a Fishball
board running `tezuka-v0.3.21`.

**Full duplex** — the checkbox above the port boxes, off by default. With it
off, receive stops for the length of an over and the whole link goes to
transmit, exactly as the HPSDR backend does. The reason is the link, not the
part: the AD9361 genuinely does both at once (it has a synthesiser per
direction), but a USB 2.0 Ethernet gadget will not carry a megasample-per-second
stream in both directions and trying produces a transmission full of holes.

Turn it on for a board on **real Ethernet** — a LibreSDR, or a Pluto behind a
gigabit adapter — and you keep hearing the receiver through your own
transmission. That is what a QO-100 station wants: the downlink comes back
through the transponder about a quarter of a second later, and listening to it
while you talk is how you check your own audio, your drive and your frequency.
It works for anything else split across two bands too — a crossband repeater
watch, or simply hearing the frequency you are about to unkey onto.

Three things to know before you switch it on:

- **An over asks the link for twice the sample rate.** 2.5 Msps is 10 MB/s each
  way, so 20 MB/s while you are keyed. Gigabit has room; 100BASE-TX and the USB
  gadget do not. If the log starts saying the link is not carrying the full
  sample rate, it now adds that full duplex is on — lower the rate or turn it
  back off.
- **The panadapter still shows your transmission during an over**, not the
  receiver: the wideband display is fed the modulated I/Q as it goes out, which
  is the transmit monitor. It is the *audio* that keeps coming.
- **A board in TDD cannot do it at all.** sdroxide asks the AD9361 which duplex
  it is configured for when you enable this and says so on connect if it is TDD; a
  stock Pluto boots in FDD, so this is only a concern on a board somebody has
  deliberately reconfigured — or on one you have put there yourself with the
  **PTT pins** setting below, which turns this checkbox off and says so.

**Keying an external amplifier, LNA or T/R switch (the GPO pins).** A bare Pluto
puts out a few milliwatts, so most of them end up in front of an amplifier —
and an amplifier needs to know when you are transmitting. You can wire a serial
PTT line for that, but the Pluto already has four output pins on the board
(**GPO0–GPO3**, on test points; the Analog Devices note *Controlling external
devices* has the locations), and the AD9361 can drive them from its own
transmit and receive state with nothing in between. That is what the **PTT
pins** setting does:

- Pick **GPO0 = RX, GPO1 = TX** or **GPO2 = RX, GPO3 = TX**. One pin is high the
  whole time you are receiving, the other the whole time you are transmitting —
  a complementary pair, which is exactly what a T/R relay and a PA key line
  want. Analog Devices' own note uses GPO0/GPO1 to switch an external LNA, so
  **use GPO2/GPO3 if your board is already wired that way** (choosing GPO0/GPO1
  stands the eLNA control down, because one pin cannot do both jobs).
- **This puts the radio in TDD**, whatever *Duplex* is set to, and sdroxide says
  so on connect. The pins follow the AD9361's enable lines, and in FDD both of
  those are asserted the entire session — a pin slaved to transmit would go high
  when the radio opened and stay there. So *Full duplex* is turned off with it:
  the part is doing one direction at a time now, and no link is going to change
  that. **If you work satellites and need to hear your own downlink, leave both
  of these alone.**
- **The pins are about 1.3 V at a few milliamps.** Drive a transistor, a MOSFET
  or an opto-isolator with them — never a relay coil, and never an amplifier's
  key line directly unless its datasheet says that level is enough.
- Nothing else changes: PTT, VOX, the digital modes and the tune button all key
  the radio the way they always did, and the pins follow. sdroxide moves the
  state machine to transmit a few milliseconds *before* the signal starts and
  back to receive *after* the last sample has gone out, so the amplifier is
  switched in ahead of the RF and out behind it rather than hot-switched.
- **The pins switch within milliseconds of the key, not seconds.** The one thing
  that used to sit in front of them was the transmit oscillator: writing it makes
  the AD9361 force its state machine to ALERT, retune and calibrate, which is the
  better part of a second, and it was being paid on every over even when the dial
  had not moved. sdroxide now reads where the synthesiser actually is and only
  writes it when this over needs it somewhere else, so an over on the same
  frequency as the last one throws the relay straight away. The first over after
  a band change still pays for the retune once.
- On the way out sdroxide puts the state machine back to receive, so closing it
  does not leave your amplifier keyed. If the radio is pulled off the network
  mid-over that cannot be delivered — the pin stays high until the Pluto is
  reset. Anything that can transmit for hours wants a hardware timeout of its
  own regardless.

The settings are written as the AD9361 driver's device-tree properties
(`adi,frequency-division-duplex-mode-enable`, `adi,gpo…-slave-rx-enable` and
`adi,gpo…-slave-tx-enable`) and committed with `initialize`, which is the same
sequence the Analog Devices note gives for `iio_attr`. They **persist in the
radio** until it is rebooted or something writes them again, so sdroxide both
writes and unwrites them: it rewrites the whole set every time it connects with
a pair selected — including on **Apply / reconnect**, which really does redial
the board now rather than re-attaching to the connection that was already open,
so a changed pair (or sample rate, or duplex) takes effect without restarting
sdroxide — and setting **PTT pins** back to *Off* puts the radio back into
FDD and un-slaves all four pins on the next connect. A radio that has never had
these settings touched is left exactly as it booted, and so is one you have put
in TDD yourself with no pin slaved to it — sdroxide undoes its own arrangement,
not somebody else's.

**If the radio connects but hears nothing at all.** The same state machine
decides whether the receiver is on, and it can be left off with every other
setting intact: the AD9361 driver parks it in *alert* while it calibrates, and
does not always put it back. A Pluto in that state still streams, but what it
streams is one value repeated — no signal and no noise, however the gain is
set. sdroxide checks the state machine as the last step of every connect. On a
board in FDD — every stock Pluto — it switches the receiver back on and logs
that it did. It does not touch a board in TDD that you have not asked it to
drive, or one whose state machine follows its enable pins, because both are
somebody else's arrangement; it says on connect that the radio is not receiving
and why instead. Choosing **TDD** under *Duplex* has sdroxide drive a TDD board
itself.

**The sample rate is a transmit setting too.** Every I/Q sample is four bytes in
each direction, so 2.5 Msps is 10 MB/s the link has to carry — and on transmit
it has to carry it *on time*, because the AD9361 plays out whatever is in its
buffer and then stops. If the link cannot keep up, the result on the air is not
a quiet signal but a chopped one: the envelope switches on and off at the buffer
rate, which is buzzy and thin in SSB and completely unreadable in NFM, where
every restart is a click in the receiver's discriminator. Nothing on screen
shows this — sdroxide's own monitor sees the samples it sent, not the gaps
between them — so run with `RUST_LOG=sdroxide_pluto=debug` if you suspect it and
watch for the line that says the link is not carrying the full sample rate.
The cure is to ask for less: **2.083 Msps**, the lowest a stock Pluto accepts,
is plenty for voice and leaves the most headroom. Reaching the radio over real
Ethernet rather than the USB gadget helps too, and so does taking it off a USB
hub.

**When the receive stream stalls.** Now and then the receive connection to a
Pluto goes quiet part-way through a transfer while the board itself is fine — a
fresh connection is answered in milliseconds. It has been reported over the USB
gadget and over a dedicated gigabit link alike, on stock and Tezuka firmware;
the bytes stop reaching this computer, and why is not yet understood. Once the
receive connection has been silent for half a second, sdroxide asks the board,
on a connection of its own, whether it is still answering. If it is, the stuck
connection is replaced and the buffer reopened straight away — well under a
second of audio — and the log says

```
PlutoSDR: the receive socket failed (… nothing on this socket for 0.5s while the board answered a fresh connection in 3 ms — the socket is stuck, not the radio) — replacing it
```

If the board does not answer either, it has paused — usually its own processor
too busy to feed the network — and sdroxide waits for it, a few seconds at
most, rather than redialling around it. Neither touches your dial, your gains or
a transmission in progress: the control connection is a separate socket.

If it happens **once in a while**, ignore it. If the log keeps saying that **the
board stops answering**, lighten its load: a lower sample rate, and on a Tezuka
build the services described above. Halving **Buffer size** helps either way,
because a smaller transfer is less likely to be caught part-way. Should the
receive connection fail to come back at all, the radio is reported as
disconnected and reconnected from scratch in the usual way. **Copy diagnostic
report** records every stall and which of the two it was — that is the evidence
that will find the cause, so it is worth attaching to a report.

**Transmit, the first time.** Set TX gain to its minimum, key into a **dummy
load**, and check the signal is where the dial says before you raise it. The
transmit path of an AD9361 can be fed either by a DMA buffer or by four on-chip
tone generators, and the tone generators win by default; sdroxide silences them
on every key-up, but a steady carrier where your modulation should be is the
symptom to report if that ever fails.

> **Help wanted — this backend has not been verified against real hardware.**
> The protocol is implemented from libiio's own client and daemon sources, and
> tested against an in-process fake `iiod`, which proves the client is
> self-consistent but not that a Pluto agrees with it.
>
> Every session records a **protocol trace** — each IIOD command and its reply,
> the device's context description with the sample layouts the decoders were
> built from, and the first bytes of the sample stream verbatim. It is always
> recording, so there is no log level to set in advance and nothing to reproduce
> twice: press **Copy diagnostic report** and paste it into an issue.
>
> The first-bytes line is the one that matters most. The way `iiod` frames a
> buffer — a length, then the channel mask, then the data — is the part of this
> that cannot be checked without a device on the other end, and that one line
> settles it.
>
> From the source tree you can get the same information plus a live signal
> check:
>
> ```
> RUST_LOG=sdroxide_pluto=debug cargo run -p sdroxide-pluto --example probe -- 192.168.2.1
> ```
>
> It prints the limits the radio published, streams for two seconds, and reports
> the measured rate and signal level. A plausible rate with a level of zero
> means the link works and the sample layout does not; an implausible rate means
> the framing is wrong — unless every sample is the same value, which the probe
> points out, and which means the receiver was not running at all (see *If the
> radio connects but hears nothing*, above). The stream ends because the probe
> closes the radio after its two seconds, so a trace that stops there is
> expected, not a crash.


#### 6.2.8 SDRplay RSP (USB)

![The Radio tab with the SDRplay RSP interface selected](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-radio-sdrplay.jpg)

The **SDRplay RSP (USB)** interface drives any RSP — RSP1, RSP1A, RSP1B, RSP2,
RSPduo, RSPdx, RSPdx R2 — natively, with no SoapySDR in the path. Receive
only, 1 kHz–2 GHz, up to 10 Msps of complex IQ.

**This SDR needs a vendor package.** The **SDRplay API** is required. This is a
userland library plus a background service that owns the hardware. Install it
from [sdrplay.com/api](https://www.sdrplay.com/api/) (v3.x) and make sure the
service is running — on Linux `sudo systemctl enable --now sdrplay`; the
Windows and macOS installers start automatically. SDR Oxide finds the library
at runtime, so every build has this backend, and `sdroxide --probe` tells you
which piece is missing when the device list stays empty: the library, the
service, or the device.

**On Linux, an RSP1 needs one more thing.** The original RSP1 is a Mirics
MSi2500 and enumerates as USB `1df7:2500`, which is exactly what the kernel's
own in-tree `msi2500` driver binds to — so on a stock Ubuntu (or Mint, or
Debian) the kernel claims the receiver before the SDRplay service ever sees it,
and the service reports no device however plainly the RSP is plugged in. The
RSPs after it use other product ids and are not affected, which is why this is
an RSP1 story, and why the same receiver works on a Mac and not here. SDR Oxide
looks for this and names it in the error, and the fix is to keep those drivers
out of the way — put

```
blacklist sdr_msi3101
blacklist msi001
blacklist msi2500
```

in `/etc/modprobe.d/blacklist.conf`, run `sudo rmmod msi001 msi2500`, then
unplug the receiver and plug it back in.

- **Receiver** — which RSP to open, by the serial the API reports. **Rescan**
  asks the service for its device list; nothing is opened, so it is safe while
  receiving.
- **Sample rate** — the effective complex rate. Below 2 Msps the ADC still
  runs at 2 Msps and the service decimates, which is the normal way to run a
  narrow span. Above 6.048 Msps the ADC trades resolution for speed (12 bits
  up to 6.048 Msps, 10 to 8.064, 8 beyond) — worth knowing before picking
  10 Msps for weak-signal work. Takes effect on **Apply / reconnect**. With
  both RSPduo tuners running the list is shorter, and not by choice: see below.
- **IF bandwidth** — the tuner's analog filter. *Auto* picks the widest one
  that fits the sample rate, which is what you want unless a strong
  off-channel neighbour argues otherwise.
- **AGC** — the RSP's own hardware IF-gain loop, run by the service at 5, 50
  or 100 Hz, with an adjustable **set point** in dBFS. *Off* hands the IF gain
  slider back to you — the setting for measurement and weak-signal digital
  modes. While a loop runs, the IF slider greys out and the gain readout
  follows what the loop actually did, not what the slider last said. How low
  the set point may go depends on the sample rate, because the converter has
  less headroom to give as it goes faster: −72 dBFS below 8.064 Msps, −60
  below 9.216 and −48 above — which over the rates offered here means the full
  range up to 8 Msps and a −48 floor at 10. The slider follows the rate you
  have picked, so there is nothing to work out.
- **IF gain reduction** — the RSP's native gain unit, and deliberately kept
  that way so numbers translate directly from SDRuno/SDR++ practice: **20 dB
  is maximum gain**, 59 dB minimum.
- **Extended IF range** — lets that reduction go below 20 dB, down to 0: the
  last 20 dB of gain the receiver has, which the API keeps behind a switch of
  its own and sdroxide leaves off by default. Off is the right setting for
  ordinary listening, the bottom of the range being where an RSP is easiest to
  overload; on is for weak signals with the LNA already at state 0. It also
  lets the AGC set point go up to 0 dBFS.
- **LNA state** — the front-end attenuation ladder: state 0 is maximum gain,
  each step switches more attenuation in. How many states exist depends on the
  model *and the band* (an RSP1B has ten on VHF but seven on HF), and the
  slider ends where the band the radio is on ends rather than at the model's
  widest. A higher state chosen on another band is kept and still shown beside
  the rail: the driver clamps to what this band has, keeps your choice, and
  restores it when you tune somewhere it fits. The default is state 4, not 0:
  full front-end gain on a real antenna drives the ADC straight into overload,
  which no amount of IF gain reduction can undo. This is also the control
  behind the main window's **Gain** slider — the IF gain belongs to the
  hardware AGC whenever a loop is running, the LNA is always yours.
- **Frequency correction** — reference error in parts per million, applied by
  the device itself.
- **FM broadcast / DAB notch** — hardware notch filters over 88–108 MHz and
  165–230 MHz, for when a local broadcaster overloads everything else. Models
  that lack one simply do not show the row.
- **Antenna** — on the RSP2 (A / B / Hi-Z), RSPdx and RSPdx R2 (A / B / C),
  and the RSPduo's tuner 1 (50 Ω / Hi-Z). Applied live; the Hi-Z inputs have
  a shorter LNA ladder, which the clamping above absorbs.
- **Tuner** (RSPduo) — which of the two tuners to run, chosen when the device
  opens. With **Run both tuners** on (below) this names the tuner *this radio*
  listens on: the other one carries the second aerial, or belongs to the second
  radio. Master/slave operation — sharing the receiver with another
  application — is not supported.
- **HDR mode** (RSPdx / RSPdx R2) — the high-dynamic-range path below 2 MHz,
  with an **HDR filter** beside it (200 kHz / 500 kHz / 1.2 MHz / 1.7 MHz) once
  it is on. It is not a mode that follows the dial: the path's filter is built
  only at a fixed handful of centres — 135, 175, 220, 250, 340 and 475 kHz for
  the two narrow settings, 516, 875, 1125 and 1900 kHz for the two wide ones —
  and tuned anywhere else it could do nothing.

  > **HDR does not work yet.** On the one RSPdx it has been tried against,
  > switching the path on silences the receiver: at every one of those centres,
  > every filter, both antenna ports, LNA states 0–8, levels from −80 to
  > −40 dBm, before `Init` and at runtime, at 2.0/1.0/0.5 Msps, zero IF and
  > 450 kHz IF, and every LO setting. The parameter blocks match SDRplay's own
  > header and SoapySDRPlay3 drives the mode the same way, so whatever it needs
  > is not on the documented API surface. Leave the switch off unless you are
  > the one looking for it; sdroxide says so on screen while it is on.
- **Bias tee** — about 4.7 V DC up the coax for an active antenna (every model
  except the original RSP1).

> **The bias tee puts DC on the feedline.** The same standing warning as the
> RTL-SDR applies: never enable it with a transceiver, a DC-grounded antenna,
> or a preamplifier powered from somewhere else on the other end of the cable.

If the service reports the ADC **overloaded**, sdroxide shows it on screen and
in the log: raise the LNA state, lower the IF gain, or turn the AGC on. If the
RSP is unplugged — or the service restarted under sdroxide — it notices within
a few seconds and reconnects by itself when the device returns.

##### The RSPduo's second tuner

> **Help wanted — this has not been verified against an RSPduo.** Dual-tuner
> operation here is written from SDRplay's API rather than measured on the
> hardware. If it misbehaves, the log is the place to look: it says which tuner
> is which, whether the two streams are being paired by the service's sample
> numbers or by arrival order, and how deep a null the filter is reaching.

An RSPduo is two complete tuners on one board, clocked from one reference. Run
both — **Run both tuners** on the Radio tab — and there are two things worth
doing with the other one. **Used for** picks:

- **A second aerial (diversity / QRM suppression)** — the two are *combined*.
  Because they are clocked together they hear their spans at the same instant,
  with a relative phase set by the aerials and the feedlines rather than by
  chance, and that is what makes combining them possible. Same arrangement, and
  the same adaptive filter, as the LimeSDR's second receive chain in
  [§6.2.17](Section-6-2-radio-choosing-and-configuring-the-rig#6217-limesdr-family--limerfe-limesuite).
- **A second radio, on its own frequency** — the two are left *apart*. The
  tuners tune separately, so one RSPduo can be an HF radio in one tab and a VHF
  radio in another; see *Both tuners as two radios* below.

Either takes effect on **Apply**: which mode the board runs in is chosen when
it is opened.

##### Diversity and QRM suppression

**What to do with it** picks between the two jobs:

- **Cancel — null a noise source.** The DSP form of a noise-cancelling phaser.
  What the second aerial hears is subtracted from what the first one hears, in
  the gain, phase and delay that make the two versions of the noise line up,
  and what is left is the band without it. The second aerial wants to hear
  **the noise and as little of the band as possible** — a short whip next to
  the offending switched-mode supply, a loop pointed at it, or simply the
  noisier of two aerials.
- **Combine — diversity reception.** Two aerials on the same signal, added in
  the phase that makes them reinforce and weighted so the one hearing it better
  counts for more. On HF the two fade independently, so this fills in the
  fades: 3 dB on two equal aerials, and much more when one is momentarily in a
  null.

The rest of the controls:

- **Its LNA state** and **Its IF gain reduction** — the second tuner's own
  gains, because the two aerials are rarely the same aerial. Set them so
  **both show about the same noise floor**: this is the adjustment everything
  else rests on. Combining weights the two branches by their noise, and a
  second front end driven into overload hands the filter a distorted copy of
  the interference, which cannot be subtracted from an undistorted one. A
  steady gain is also what the filter wants, so switching the **AGC** off is
  worth it for a null you mean to keep — the loop owns the IF gain while it
  runs, on both tuners.
- **Filter length** — one tap is a gain and a phase, which is a null at one
  frequency that gets worse either side of it (all an analogue phaser can do).
  Each further tap buys one sample period of the path difference between the
  two aerials that the filter can equalise, which is what turns that notch into
  a band quiet all the way across. The panel says what a given length costs on
  the sample path.
- **Adaptation**, **Hold** and **Restart** — how fast the filter chases,
  whether it chases at all, and starting it again. The workflow is: adaptation
  well to the right, watch the waterfall until the noise drops away, then
  **Hold**. A filter left adapting will re-aim itself at whatever becomes
  loudest, which on a quiet band is the station you are listening to.

Everything except **Run both tuners** and **Used for** applies as you change it
— finding a null is done by adjusting and listening. Those two reopen the
device, because the API fixes the mode when the RSPduo is selected.

**The three you use while listening are on the main window.** With a filter
running, the strip grows a **DIV** box (a **DIV** menu on a narrow window):
the mode — **CANCEL** or **COMBINE**, click to swap — **HOLD**, **RESTART**,
and the adaptation rail. That is the whole workflow with the waterfall in front
of you: adaptation to the right, watch the noise drop away, **HOLD**. What stays
in the settings dialog is what you set once — the filter length, and the second
aerial's own gains. The box appears only while a filter is actually running,
so it is also the confirmation that one is.

**What running both tuners costs.** The API puts the ADC at a fixed 6 MHz and
hands back 2 Msps from a low IF, so **2 Msps is the widest span** with both
running (1.536 MHz of it inside the analog filter), and the narrower rates are
that decimated. The sample-rate and bandwidth lists shrink accordingly, and a
wider rate left over from single-tuner operation is clamped rather than
refused. Both tuners get the same span, the same filter and the same notches —
two branches filtered differently are two branches the filter cannot line up —
and both follow the dial together.

> **Nothing here can tell a wanted signal from an unwanted one.** The filter
> only knows what the two aerials have in common, so pointing both at the same
> thing in *Cancel* will dutifully cancel the station. How deep a null it is
> achieving goes to the log every ten seconds — a converged canceller on a real
> noise source reads 15–30 dB, and one reading a fraction of a decibel is one
> whose second aerial cannot hear what it is being asked to subtract.

If the second tuner stops delivering, the first one carries on alone and the
log says so: the receiver keeps working and the filter stops, rather than the
other way round. Asking for both tuners on any other RSP — a setting left
behind by an RSPduo — is reported on screen and ignored.

##### Both tuners as two radios

Set **Used for** to *A second radio, on its own frequency* and the pair is not
combined at all: each tuner is a receiver of its own, tuned where you like.
One RSPduo then serves two radio tabs — HF in one and VHF in the other — from
one board and one connection to the API service.

Both radios have to be set up for it, because whichever one opens the board is
what puts it into dual-tuner mode:

1. On the first radio: pick the RSPduo, tick **Run both tuners**, set **Used
   for** to *A second radio*, and set **This radio's tuner** to the one its
   aerial is on. **Apply**.
2. Add a second radio (**Settings → Radio → +**,
   [§2.17](Section-2-17-running-more-than-one-radio#217-running-more-than-one-radio)), give it the **same receiver**
   (the same serial), the **other** tuner, and the same two settings.
   **Apply**.

It does not matter whether the two radios name the board the same way — one
picked from the list by serial and the other left on *first found* are the same
receiver, and sdroxide resolves them to it before looking for a session to join
(issue #392). A second radio that reports *no SDRplay RSP found* while the first
one is happily receiving is the older behaviour, from before that; if you still
see it, the message now says instead that the board is already open here and
what to set.

Either order works, and either radio may be started first; the second one to
open finds the board already running and takes the tuner that is free. Closing
one leaves the other streaming, and the board is only handed back to the
service when the last radio lets go.

What the two share, because the hardware does:

- **The sample rate.** One ADC clock and one decimator setting serve both, so
  whichever radio opened the board sets the rate and the other adopts it —
  its own rate setting is remembered but not used while it is the second one
  in. The dual-tuner ceiling of 2 Msps applies as always.
- **The reference trim** (*Frequency correction*), which is the board's.
- **The notch filters and bias tee** are *not* shared: those are per tuner, and
  each radio drives its own.

Neither radio transmits — no RSP does — and a tuner belongs to one radio at a
time: a second radio pointed at a tuner that is already running, or at the
second tuner of a board being used for diversity, is told so and does not open.

#### 6.2.9 Airspy HF+ (USB)

> **Help wanted — this backend has not been verified against real hardware.**
> It was written from Airspy's own reference implementation rather than on a
> bench. If it misbehaves, the Radio tab has a **Copy diagnostic report** button;
> that report contains every command exchanged with the receiver, the sample-rate
> and calibration tables it reported, the whole tuning calculation, and the first
> bytes of the sample stream decoded as I/Q pairs. It is what makes a fix
> possible.

The **Airspy HF+ (USB)** interface drives an Airspy HF+ **Dual**, **Discovery**
or **Ranger** directly, using sdroxide's own USB driver. There is no SoapySDR, no
libusb and no libairspyhf involved, so this works in every build — including the
standard Windows `.msi` and macOS `.dmg` — with nothing to install beyond access
to the device itself (see the README's *Airspy HF+ permissions*).

Coverage is 0.5 kHz–31 MHz and 60–260 MHz on a Discovery or Ranger, from 9 kHz on
a Dual, at up to 912 kSPS of complex baseband. Receive only — there is no
transmit path in this hardware.

All three models share one USB id, so the device list cannot tell them apart;
sdroxide asks the receiver which it is once the device is open, and the model
appears in the interface label at the top of the window.

- **Receiver** — which one to open, by the serial in its USB descriptor.
  **Rescan** re-lists the bus; it opens nothing, so it is safe to press while
  receiving. Leaving this at *first one found* is fine with a single receiver.
- **Sample rate** — which rates exist depends on the model **and** the firmware,
  so once a receiver is connected the list shows that receiver's own rates. Before
  one is connected it shows every rate any HF+ is known to offer, annotated with
  who each belongs to. Takes effect on **Apply**. If the configured rate is not
  one the hardware has, sdroxide uses the nearest one it does and says so on
  screen rather than refusing to open.
- **AGC** and **AGC threshold** — the receiver's own gain control. Leave it on
  for general listening. *High* threshold trades a little sensitivity for
  headroom against strong neighbours, which is the right setting on a crowded
  band at night. Turn the AGC off to set the attenuator by hand for measurement.
- **Attenuator** — front-end attenuation expressed as a gain, so 0 dB is none and
  the slider goes down from there. The step comes from the receiver's own table
  (six dB on every firmware seen so far). Only obeyed with the AGC off.
- **Preamp (LNA)** — the HF low-noise amplifier. It buys sensitivity at the cost
  of intermodulation, so it is off by default, which is usually right on a real
  antenna.
- **Frequency calibration** — in parts per **billion**, this receiver's own unit
  and a thousand times finer than the ppm an RTL-SDR uses. Leave *Use the
  receiver's stored value* ticked and the figure Airspy's own tool wrote into the
  receiver's flash is used. Untick it to override for the session. **Nothing here
  is ever written to the receiver's flash** — that page also holds the oscillator
  trim, and a wrong write would cost the receiver its factory calibration.
- **Bias tee** — DC up the antenna coax. Not every HF+ has one; on a receiver
  without, this does nothing.
- **Host DSP** — the image balancer, the zero-IF offset and the fine-tuning
  oscillator, all three together. See below.

> **The bias tee puts DC on the feedline.** The same standing warning as the
> RTL-SDR applies: never enable it with a transceiver, a DC-grounded antenna, or
> a preamplifier powered from somewhere else on the other end of the cable.

**What the host does.** The receiver's firmware does the filtering; sdroxide does
what the vendor library does, and for the same reasons:

- An **adaptive IQ image balancer** on the zero-IF rates (768 and 912 kSPS),
  where quadrature imbalance in the hardware would otherwise leave a mirror image
  of every signal reflected about the centre of the passband. It converges over
  several seconds of real signal and re-converges after a retune, because the
  imbalance is frequency-dependent. The low-IF rates do not need it and do not
  run it.
- **DC cancellation**, so the converter's own offset does not sit as a spike in
  the middle of the panadapter.
- A **fine-tuning oscillator**. This one is not a nicety. The synthesiser is
  programmed in whole kilohertz, so the oscillator carries the rest of the dial;
  on a zero-IF rate the synthesiser is deliberately parked 5 kHz off so its own
  leakage stays clear of your signal, and the oscillator brings the signal back;
  and below the synthesiser's floor — 180 kHz on a zero-IF rate, 84 kHz on a
  low-IF one — the oscillator does *all* the tuning. That last part is how this
  receiver reaches VLF at all.

Untick **Host DSP** to see raw hardware output. With it off, the mirror image
appears on the zero-IF rates, DC is no longer removed, and the dial is accurate
only to the nearest kilohertz. It is also the quickest way to tell a driver
problem from a DSP one: if something looks wrong and turning this off changes it,
the DSP is where to look.

If the receiver is unplugged, sdroxide notices within a few seconds and
reconnects by itself when you plug it back in — no need to press Apply.

#### 6.2.10 Icom LAN (network radios)

The **Icom LAN (network)** interface drives an Icom over the Ethernet or WiFi
port on the radio itself, using the same IP-remote protocol Icom's own RS-BA1
software speaks. No licence for RS-BA1 is needed, and no computer at the radio
end: sdroxide talks to the transceiver directly.

It covers every Icom with a network port — the **IC-7300MK2**, **IC-705**,
**IC-7610**, **IC-7760**, **IC-7851/IC-7850**, **IC-9700**, **IC-905** and
**IC-R8600** — because the
protocol is the same on all of them and the radio reports its own CI-V address
when the session opens. There is nothing to choose from a model list. On the
two-box **IC-7760** it is the **[LAN] port on the RF deck** that speaks this
protocol, not the one on the controller.

One connection carries three things:

- **Control** — the whole CI-V command set, tunnelled over the network. Dial,
  mode, PTT, the S-meter, SWR, the antenna selector (`ANT1`/`ANT2`, on a radio
  that has one), the radio's own CW keyer, and its **power switch** — the radio
  can be switched off and on again from here, since its network module stays
  awake while the set is off.
- **Audio**, both ways, at up to 48 kHz.
- **The radio's spectrum scope** — its own sweep, 475 points on most models and
  689 on an IC-7610 or IC-7760, up to ±500 kHz wide. On the AF path this is the *main*
  panadapter; on the 12 kHz IF it is the full-band waterfall above it.

##### On the radio, first

Three settings, all under **MENU » SET**:

1. **Network > Network Control** — ON. Without it the radio never answers.
2. **Network > Network User1 (or User2)** — set a **network user name** and
   **password**, and enter the same pair in sdroxide.
3. **Connectors > MOD Input > DATA OFF MOD** and **DATA MOD** — **LAN** (on an
   IC-705, **WLAN**), or transmit audio is not heard. An **IC-7610**, **IC-7760**
   or **IC-7851** has three data slots rather than one, **DATA1 MOD** through
   **DATA3 MOD**, and all of them want LAN. sdroxide writes this for you on a
   model whose menu numbering it knows — every transceiver in the list above —
   and on any other it says so in the status line and leaves the menu alone. Not
   on a receiver: an **IC-R8600** has no modulation input to set, so neither the
   write nor the warning appears.

   It is a loan, not a keep: sdroxide reads what these items hold before it
   writes anything, and puts them back the way it found them when the session
   ends — the radio switched off in sdroxide, its tab closed, the interface
   changed, or the program quit. A rig left on LAN is deaf to its own
   microphone and its own key the next time it is used on its own in the shack,
   with nothing on the radio saying why (issue #252). The same goes for the
   **LAN AF/IF Output > Output Select** item sdroxide sets for the 12 kHz IF.
   Two things it cannot put back: an item the radio never answered a read for,
   and a session that ends because the link *died* — a radio unplugged or a
   WiFi that went away keeps whatever it had at that moment.

   On an **IC-7851/IC-7850** the first two live under **SET » OTHERS** rather
   than a **Network** submenu, and the third is **CONNECTORS » DATA OFF MOD**
   with `LAN` at the end of a nine-entry list. Same three settings, different
   signposting.

   The numbering is what sdroxide has to know, and it is not the menu path: it
   is a flat index the manufacturer renumbers between models, with the radio's
   calibration marker a few places away from the modulation block. That is why
   an unrecognised model is asked to set the item by hand rather than guessed
   at. A radio whose CI-V address you have changed in **Connectors > CI-V** is
   still recognised: the name it reports is matched too, and either piece of
   evidence on its own is enough. Only when the two name *different* Icoms —
   a network radio name typed over the model's — does sdroxide fall back to the
   address alone.

A receiver in the **IC-R** line gets no PTT, drive, tune or SWR controls at all,
whatever its capability block says — at least one of them advertises a transmit
stream over this protocol on a set with no transmitter in it.

Note the radio's IP address from its **Network** screen — an Icom does not
announce itself on the network, so there is no Discover button.

##### A tune over a network

A frequency sent over this link is a UDP datagram, and the radio never says it
acted on one. So sdroxide watches for the radio to report the new frequency
back, and if it has not within a fraction of a second it sends the tune again —
up to a second, after which the radio has the last word. Over the same second
the one frequency it will *not* accept from the radio is the one you just tuned
away from: the answer to a question asked before the tune can arrive late, and
out of order, and adopting it puts you back on the band you just left. That was
a band change in FT8 taking three to five clicks (issues #285 and #297).

None of this overrules the radio. Turn its own dial and sdroxide follows at
once, and a frequency the radio will not go to — outside its range, or a lock
switch — wins after that second rather than being argued with.

##### How wide the waterfall gets

**No Icom outputs I/Q over the network.** One outputs it at all: the IC-7760's
RF deck has a USB 3.0 socket that streams 1.92 Msps I/Q, but only through a
manufacturer-supplied FTDI driver on Windows, and nothing of it reaches the
[LAN] port beside it. So over the network the ceiling is the same on every model,
for sdroxide and RS-BA1 alike:

- On **AF** the radio has already demodulated, so the audio stream is not a
  picture of the band at all — it is a picture of what came through the rig's
  filter, one-sided and never wider than that filter. The **panadapter is
  therefore the radio's own scope**: centred on the dial, as wide as **Scope
  span**, and the same view SDR-Control and RS-BA1 give. It is a picture the
  radio draws and sends as finished magnitude bins — 475 of them, or 689 on an
  IC-7610 or IC-7760 — so clicking it tunes but nothing can be demodulated, notched or
  skimmed *inside* it without moving the dial.
- On the **12 kHz IF** the panadapter is real spectrum — about **±12 kHz** around
  the dial at 48000 Hz — which can be demodulated, notched, decoded and skimmed.
  The scope then lives in the strip above it instead.
- **Zoom in past the rig's filter and the audio takes over.** The scope is 475
  points across whatever **Scope span** is set to — 1053 Hz per point at ±250 kHz,
  105 Hz at ±25 kHz, and about a third finer than that on an IC-7610's or
  IC-7760's 689 —
  and it arrives about four times a second whatever the span,
  so past a point zooming magnifies rather than resolves and a signal stays one
  block wide. Once the visible window fits inside the rig's passband the
  panadapter is drawn from the demodulated audio instead: 48 kHz through the
  panadapter's own transform is a few hertz per bin, arriving twenty times a
  second, and the waterfall gets a proper row for every one of them. Zooming back
  out hands the picture to the scope again — the frequency axis stays the scope's
  either way, so nothing jumps.
- The **digital modes** always get the audio band, on either path. FT8 and the
  keyboard modes place stations by their offset inside the rig's passband, and a
  band-wide sweep at a few hundred Hz per bin cannot show one, so the panadapter
  switches back to the audio spectrum for as long as such a mode is selected.
- The **full-band waterfall** — the strip above the panadapter, switched on with
  the **WIDE** button in the Display module — carries the scope on both paths, up
  to **1 MHz** across. On AF that is worth leaving on once you zoom the
  panadapter into part of the sweep, since the strip keeps the whole of it.

Because the scope is uncalibrated — Icom publishes a 0..160 amplitude scale
(0..200 on an IC-7610 or IC-7760) with no dB per step — its levels are ranged
automatically rather than from the
**FIT** / floor-and-ceiling controls, which govern the audio-band panadapter and
every other front end as before.

The strip appears on its own once the first sweep arrives, and the **WIDE** button
appears with it. If neither ever shows up, the radio is not sending its scope:
**Copy diagnostic report** and look at the `scope sweeps` counter — zero against
a healthy `CI-V frames in` count means the `27 10`/`27 11` writes did not take.

A scope that stops in the middle of a session **restarts itself**. Nothing on
this link reports that the sweeps have stopped, and several ordinary things stop
them — an enable lost on the way (these are single UDP datagrams that nothing
re-sends), the radio's own scope screen being closed and reopened, or the CI-V
stream reconnecting under a session that otherwise carries on. sdroxide notices
the silence after about three seconds and sends the enables again, backing off
while the scope stays quiet, so the strip comes back without a reconnect. The
watchdog holds off while you transmit, since a radio that stops sweeping for the
length of an over is behaving normally. The log and the wire trace record each
stall and recovery.

The flip side is that switching the scope off *on the radio* will not stick while
the strip is on — the watchdog reads it as a fault and turns it back on. Clear
**Show the radio's spectrum scope** in the connection settings instead.

If the strip is there but barely wider than the panadapter, the span is the reason:
the radio sweeps whatever span was last chosen on its own screen, and that is
often a few kHz. **Scope span** sets it from here.

- **As set on the radio** leaves it alone — for an operator who is also watching
  the radio's own display.
- Any other value is commanded when the session opens, and also puts the scope
  into **centre mode** so it follows the dial. It changes the radio's own screen
  too, which is the price of the wider view.

The default is **200 kHz (±100k)**, about 400 Hz per bin — a whole HF sub-band at
once. ±500k gives a megahertz at 2 kHz a bin. A radio that does not offer a
particular span refuses it and keeps the one it had.

##### Receive from: AF or the 12 kHz IF

**Receive from** is the one setting worth thinking about. It selects what the
radio puts in the audio stream (`SET > Connectors > LAN AF/IF Output > Output
Select`), which decides who does the demodulating:

- **AF — the radio demodulates.** The radio's filters, AGC and detector do the
  work, and the panadapter is the radio's own scope — see above. This is the safe
  default and works on every model at every sample rate.
- **12 kHz IF — sdroxide demodulates.** The radio sends its DRM intermediate
  frequency instead of audio. sdroxide mixes it down to baseband and treats it
  as an ordinary receiver front end, so its own filters, noise reduction,
  notches, digital-mode decoders and skimmer all apply — over roughly ±12 kHz
  around the dial.

  This needs the **48000 Hz** audio rate; at anything lower there is no room for
  a 12 kHz IF and sdroxide falls back to AF and says so. How much of that
  ±12 kHz is genuinely usable is not documented by Icom and has not been
  measured here, so treat the width as approximate.

Transmit is unaffected by the choice: it is always audio the radio modulates.

##### IF spectrum: which way round the IF runs

Only on the 12 kHz IF, and only worth touching if something is wrong.

A 12 kHz IF is a *real* signal, so it carries the band you want and a mirror of
it, and sdroxide has to pick one. Pick the wrong one and everything still sounds
like a radio — it is just mirrored, which on SSB means the audio comes out on the
opposite sideband to the one it was sent on. The giveaway is having to select
**USB** on 40 m and **LSB** on 20 m to make anybody intelligible, with the
radio's own mode display agreeing with sdroxide the whole time.

- **Automatic** (the default) uses what the model is known to do: mirrored on an
  **IC-7760**, normal on every other Icom.
- **Normal** and **Mirrored** set it by hand.

Icom documents this nowhere — not in the CI-V reference guides, not in the
IC-7760's I/Q supplement — so the automatic answer is built from what radios have
actually been reported to do, and the IC-7760's comes from a single operator's
session. If your radio needs the opposite of what it is given, set it by hand and
please say so, so the default can be corrected. The **IC-7610** is the one to
watch: it shares the IC-7760's scope shape and may well share this too, but
nobody has reported it, so it is left alone.

##### The dial and the mode belong to the radio

Both travel in both directions, on either receive path. Turn the radio's dial or
change its mode and sdroxide follows within a fifth of a second; change VFO or
mode in sdroxide and the radio follows. On the 12 kHz IF the mode still matters
even though sdroxide is the one demodulating — it is the mode the radio will
transmit in, and the radio's own display should not disagree with yours. What it
will *not* fix is a mirrored IF: the sideband you hear on that path is sdroxide's
to choose, not the radio's, which is why a swap there is the **IF spectrum**
setting above and not this one.

What sdroxide will *not* do is impose the session's dial or mode when the
connection opens: it adopts whatever the transceiver is already sitting on.
Starting a session by retuning somebody's radio out of a config file is not what
a transceiver operator expects — unlike an SDR dongle, this radio was somewhere
deliberate before you connected.

If the radio refuses a mode it does not have, it keeps the one it was in and
sdroxide follows it back after about a second.

##### The rest of the tab

- **Radio address** and **Control port** — the address from the radio's Network
  screen; the port is 50001 unless it has been changed there.
- **Network user** and **Password** — as set on the radio. The password is
  stored in the clear in `radio.json`; the protocol obfuscates it reversibly on
  the wire, so keeping it secret here would protect nothing.
- **Audio sample rate** — 8000, 16000, 24000 or 48000 Hz.
- **Displayed bandwidth** (AF only) — the width of the audio-band panadapter.
- **CW keying** — as for a CAT rig. A radio *in* CW ignores the audio it is
  sent and keys its own transmitter, so **Rig keyer (CAT)** is what puts CW on
  the air at the dial frequency; **Sound card (MCW)** sends the keyed tone as
  audio instead and keeps the radio in plain USB — the same mode the digital
  modes ride here ([§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)).
- **Transmit buffer** — how much audio the radio holds before modulating. More
  survives a worse network, at the cost of transmit latency.
- **Show the radio's spectrum scope** — stream the sweep into the full-band
  waterfall.
- **Scope span** — how wide to sweep it; see above.
- **Switch modulation input to LAN** — do step 3 above automatically, where the
  model is known, and put the radio's own setting back when the session ends.
- **Test connection** — connect, report what the radio said it is, and
  disconnect.
- **Copy diagnostic report** — the last session's handshake and CI-V trace, as
  text. It is *this* radio's session: with two Icoms on the LAN, each tab's
  button answers about the address that tab is configured for, and a radio
  nothing has connected to yet says so rather than handing over the other
  one's conversation.


#### 6.2.11 RTL-SDR over rtl_tcp (network dongles)

The **RTL-SDR over rtl_tcp (network)** interface is the dongle from
[§6.2.5](Section-6-2-radio-choosing-and-configuring-the-rig#625-rtl-sdr-usb-dongles) on a *different machine* — typically a
Raspberry Pi at the foot of the mast, so the coax run is a metre instead of
thirty. The far end runs `rtl_tcp`, which owns the dongle and performs every
register write on sdroxide's behalf; this end sends five-byte commands and
receives the same 8-bit I/Q the USB endpoint would have produced.

On the remote machine:

```sh
rtl_tcp -a 0.0.0.0
```

The `-a 0.0.0.0` matters. With no `-a`, `rtl_tcp` binds to localhost and only
accepts connections from the machine it is running on. Add `-p` if you want a
port other than 1234, and `-d` to pick between several dongles. Any server that
speaks the protocol works — osmocom's `rtl_tcp`, the rtl-sdr-blog fork's, or one
of the several re-implementations.

The settings are deliberately the same ones as the USB tab, in the same order,
because it is the same radio; only these differ:

- **Server address** — `host` or `host:port`. The port defaults to 1234. A
  hostname, an IPv4 address or a bracketed IPv6 literal all work. Takes effect
  on Apply.
- **Sample rate** — shown with what it costs on the link, because that is the
  number that decides here. The samples are sent uncompressed at two bytes per
  complex sample: 1.024 Msps is 16 Mbit/s, 2.4 Msps is 38 Mbit/s. The default is
  1.024 Msps rather than the USB tab's 2.4, since it has to fit down a network.
  **A rate the link cannot carry does not degrade gracefully** — `rtl_tcp` drops
  a client that stops keeping up, and sdroxide then reconnects, so the symptom
  is a stream that restarts every few seconds rather than one that gets choppy.
  Wired Ethernet carries any rate on the list; a single WiFi hop is usually good
  for 1.8 Msps and reliable at 1.024.
- **Frequency correction** — the crystal error of the *remote* dongle. It is a
  property of that hardware, so it is set here and not in the USB tab.

  The measured clock-error line that the USB interface prints
  ([§6.2.5](Section-6-2-radio-choosing-and-configuring-the-rig#625-rtl-sdr-usb-dongles)) is **not** available over `rtl_tcp`, and
  the log says so instead of printing a figure. That measurement counts samples
  against elapsed time, which works because the dongle itself paces them; over a
  network it measures the buffering in between. Against a real `rtl_tcp` on
  loopback — the best case there is — successive readings 25 seconds in ranged
  from -770 to +2600 ppm for a dongle whose real error is a few. Calibrate the
  dongle on USB once and carry the number across, or tune a broadcast station of
  known frequency and adjust until it sits on the dial.
- **HF reception** — with one wrinkle the USB tab does not have. The protocol
  reports the tuner chip and nothing else, and a Blog V4 is an R828D like any
  other R828D, so sdroxide cannot tell them apart over the wire. *Automatic*
  therefore leaves an R828D alone — right for a V4, which upconverts inside the
  server's own tuning call — and switches anything else to direct sampling below
  24 MHz. If your remote dongle is a *plain* R828D that hears nothing on HF,
  choose **Direct sampling (Q branch)** explicitly; that is always obeyed. The
  second-Nyquist note above applies at the far end just the same.
- **Bias tee** — feeds the coax at the far end, which may be out of sight and up
  a mast. sdroxide turns it off when the connection closes cleanly, and warns
  while it is on. Older servers do not implement the command at all; because the
  protocol has no replies, a bias tee that fails to come on cannot be
  distinguished from one that did.

Everything else — AGC, tuner gain, IQ correction — behaves as on the USB tab and
applies as you change it, without reconnecting.

Two consequences of the protocol are worth knowing, because they look like bugs
and are not:

- **Nothing is ever reported back.** There are no replies in either direction:
  the gain slider shows what was asked for, not what the far end's tuner snapped
  it to, and the sample rate is the requested one. Over USB sdroxide reads both
  back from the hardware.
- **The dongle is not selectable from here.** `rtl_tcp` chose its dongle when it
  started, with `-d`. There is no serial, no product string and no device list in
  the protocol, so there is nothing to rescan.

A dropped connection is retried on its own: a server that is restarted, a Pi that
reboots, or a client dropped for falling behind all come back without touching
anything on the Radio tab.

##### SDRplay servers (rsp_tcp)

`rsp_tcp` publishes an SDRplay RSP over the same protocol, and sdroxide connects
to one through this interface — not the SDRplay one, which drives an RSP on
*this* machine through the vendor API.

There is a wrinkle worth knowing, because it is not what anyone expects. An
`rsp_tcp` server greets **exactly like a dongle**: magic `"RTL0"`, tuner type
`R820T`. It poses as an RTL-SDR so that every existing rtl_tcp client keeps
working. The `"RSP0"` marker that looks like it ought to be the greeting belongs
instead to a 45-byte capability block that the server sends *after* the
greeting, and only when it was started with **`-E`**.

So run the server with `-E` if you can. With it:

- sdroxide names the radio properly on the Device tab — hardware version,
  antenna inputs, tuner count, IF gain-reduction range and which filters it has —
  instead of repeating the R820T the server is pretending to be;
- **16-bit samples work.** A server started with `-b 16` streams signed 16-bit
  instead of 8-bit, and there is no way to discover that outside extended mode:
  the protocol carries no such field. Without `-E`, a `-b 16` server's stream is
  read as 8-bit and looks like noise. This is a real trap and the reason to
  prefer `-E`; an RSP's ADC is 14-bit, so 8-bit throws away most of what makes
  the receiver worth having.

The **SDRplay server** group on this tab sends the RSP-specific commands —
antenna input, LNA state, IF gain reduction, the RSP's own AGC and set point,
the notch filters, and the reference clock output. They are shown always rather
than when a server is detected, because there is nothing to detect against a
server without `-E`. An ordinary `rtl_tcp` server ignores them: this protocol
has no replies and silently discards commands it does not recognise, which is
the same reason a bias tee that does not come on is not necessarily this end's
fault.

The gain controls above the group are the *dongle* ones and do nothing on an
RSP. Use LNA state and IF gain reduction instead — and note that IF gain
reduction is a **reduction**, so a bigger number is less signal.

> **rtl_tcp has no authentication and no encryption.** Anyone who can reach the
> port gets the dongle and can retune it — including turning its bias tee on.
> Keep it on a network you trust, or reach it through a VPN or an SSH tunnel
> (`ssh -L 1234:localhost:1234 pi@host`, then connect to `127.0.0.1:1234` here,
> leaving `rtl_tcp` bound to localhost on the far end).

#### 6.2.12 HackRF One / Pro (USB)

A HackRF One or HackRF Pro — or a Jawbreaker or a rad1o — driven directly over
USB by sdroxide's own pure-Rust driver. No SoapySDR, no libusb and no libhackrf,
so this interface is in every build variant on every platform. DC to 7.25 GHz,
2 to 20 Msps, wideband IQ in both directions; a Pro takes narrower rates, down
to 250 ksps.

This is the only USB interface here that transmits, and the only one that is
**half duplex**: receive stops for the length of every over, because the
hardware has one signal path and switches it. Nothing you can configure changes
that.

**Permissions.** Linux needs the packaged udev rule — see "HackRF permissions"
in the README. Windows normally needs nothing: a HackRF carries the Microsoft OS
descriptors that ask for WinUSB by itself. macOS needs nothing.

**Radio.** Rescan lists what is on the bus. The serial is matched on its
**suffix**, which is why the list shows only the last eight digits: a HackRF
serial is 32 hex characters of which the leading half is zeroes on every unit,
and nobody types the whole thing. Leave it empty for "the first one found".

A **HackRF Pro** appears in this list as "HackRF Pro" and is otherwise the same
radio to drive: it carries the HackRF One's USB id, answers the same vendor
requests, and streams the same 8-bit I/Q. Three things about it are different
and sdroxide reads all three off the board rather than assuming — see the notes
on sample rate, tuning range and baseband filter below. Its half-precision
(4-bit, 40 Msps) and extended-precision (16-bit) gateware modes are **not**
driven here; if some other program has loaded one with `hackrf_debug -P`, the
radio stays in it until you unplug it and sdroxide will show noise.

**Sample rate.** 2 Msps is the default and the gentlest on the host. Everything
below 8 Msps is outside the MAX5864's specified range — it is what everyone
uses regardless, and it is the rate the LO-offset behaviour was measured at, so
it is offered with a note rather than hidden. 20 Msps is 40 MB/s, which is what
the High-Speed USB 2.0 link every HackRF has is rated for; there is no
SuperSpeed HackRF to move it to, and sdroxide only says something about the
link if the board has enumerated *below* high speed — a cable or hub problem,
and one no sample rate will survive. Changing the rate reopens the radio.

A **HackRF Pro** is offered four extra rates below that — 250 and 500 ksps, 1
and 1.5 Msps — and only a Pro, because only a Pro can use them. On the other
boards a low rate just runs the converter slowly while the narrowest analog
filter is still 1.75 MHz wide, so most of what you get back is the rest of the
band folded in. The Pro runs its front end fast and decimates in its FPGA, so
its narrow rates are narrow all the way through — and at 500 ksps it is sending
1 MB/s over USB instead of 4, with the whole panadapter-and-decoder chain
running on a fortieth of the samples.

**Gains.** The radio's own model, three stages and a switch:

| Control | Range | Note |
| --- | --- | --- |
| LNA | 0–40 dB, 8 dB steps | Front end. The stage that changes sensitivity, and the stage that overloads first on a real antenna. |
| VGA | 0–62 dB, 2 dB steps | Baseband, after the mixer. Reach for this before the LNA on a weak signal. |
| TX VGA | 0–47 dB, 1 dB steps | Transmit driver. Only shown once transmit is enabled. |
| RF amp | 14 dB, on/off | One switch, offered as two settings — see below. |

The hardware **truncates** rather than rounds: ask the LNA for 15 dB and you get
8. The slider shows back what the radio really did, so it will move under your
hand at the boundaries. That is the radio being honest, not the UI fighting you.

**The RF amplifier is one switch with two settings.** There is a single 14 dB
amplifier in the signal path, and it sits in *both* directions. sdroxide gives
you a receive setting and a transmit setting for it and applies whichever
belongs to the direction the radio is entering — so you can run the preamp
bypassed on receive, where a HackRF front end overloads easily on a real
antenna, and in circuit on transmit for the extra output. This works because
sdroxide reprograms the entire front end on every change of direction. Reaching
the same radio through SoapySDR cannot express it at all: there the receive amp
goes dead after the first over and the transmit amp never engages.

**Baseband filter.** Leave it on Automatic. The filter is coupled to something
invisible: sdroxide parks the local oscillator a quarter of the span above your
dial so the radio's own DC spike lands clear of the signal, and it *withdraws*
that offset when the filter is too narrow to reach where the signal was moved
to. So a filter chosen by hand and set too low does not merely soften the band
edges — it silently turns off the DC-spike avoidance, which looks exactly like
the offset being broken. Automatic picks 0.75 × the sample rate, which always
leaves room.

On a **HackRF Pro** this control is greyed out, because that board chooses the
filter itself and discards what the host asks for. Its analog chain is nothing
like a HackRF One's — the narrowest setting its transceiver offers is around
10 MHz wide, and everything below that is a switched filter plus decimation
that only the radio's own firmware knows how to combine — so it derives the
same 0.75 × sample rate itself and applies it across the whole chain. sdroxide
does not send the request at all on that board rather than send one that would
be accepted and ignored; if you have a filter pinned from another radio, the
status line at open says so.

**Tuning range.** **DC to 7.25 GHz**, the same on every board, because that is
what the firmware accepts — it clamps a tuning request into 0–7250 MHz and has
no per-board table. libhackrf documents the same span and SoapySDR publishes it,
which is why a HackRF driven through SoapySDR has always tuned wider here than
one driven natively.

That is a wider span than any of these boards is *specified* for. A HackRF One
is a 1 MHz – 6 GHz radio, a Pro is 100 kHz – 6 GHz, and outside those the
receiver is heavily attenuated and the transmitter makes little or no power.
But attenuated is not the same as absent: people listen to shortwave below
1 MHz on a HackRF, and 5 GHz Wi-Fi is visible above 6, so sdroxide lets the dial
go there and lets you judge what you hear rather than deciding in advance that
you cannot. Expect a deaf radio at the edges, and do not expect to transmit
usefully there.

**IQ correction.** On by default. This is a zero-IF radio: its own oscillator
leakage sits at the centre of the span, and the mixer's quadrature error puts a
mirror image across it. The correction removes both, adaptively. Turning it off
shows raw hardware output, which is the quick way to tell a driver problem from
a DSP one.

**Bias tee.** About 3 V at 50 mA on the antenna port, for an active antenna or a
preamp. A HackRF One or Pro only — the Jawbreaker and the rad1o have no such
circuit, and on those sdroxide does not send the command at all and says so
rather than leaving a switch that quietly does nothing. A board that refuses the
command anyway — the firmware answers it with a stall on anything that is not a
One, an r9 or a Pro, and some boards do not identify themselves as any of those
— is a radio with no antenna-port power, not a radio that will not open.

##### Transmit

Off by default, behind an **Enable transmit** switch, and the default is
deliberate. A HackRF is a wideband transmitter with poor harmonic suppression:
it wants an external low-pass filter for whatever band you are on, and it will
happily radiate outside it. Somebody who plugged one in to listen should not be
one PTT away from that. While the switch is off, sdroxide publishes no transmit
channel at all, so nothing anywhere in the program can key the radio.

With it on:

- **Into a dummy load until you have measured it.** Check the harmonics and the
  carrier leakage on a second receiver or an analyser before connecting an
  antenna.
- **Drive is applied digitally**, before the transmit VGA. Leave the drive high
  and set your output level with the TX VGA slider — turning drive down instead
  runs the DAC at a fraction of full scale, which raises intermodulation and
  the carrier leakage relative to your signal by the same amount you turned it
  down.
- **The carrier sits on your signal.** sdroxide's transmit chain centres the
  signal at DC and tunes the radio straight to it, so the oscillator's own
  leakage lands on the carrier frequency rather than off to one side. This is
  inherent to the current transmit path, not a setting.
- **Receive stops.** Half duplex. The panadapter freezes for the length of the
  over and resumes afterwards, and sdroxide throws away what was buffered when
  the receiver stopped — those samples are from before you keyed up.

> **Transmit has not yet been measured against hardware.** Receive has. If
> anything about an over looks wrong, the Radio tab's **Copy diagnostic report**
> button records every command exchanged with the radio in order, including the
> exact sequence around each key-down — which is the part a bug report needs and
> the part nobody can reconstruct from a spectrum.

#### 6.2.13 Airspy R2 / Mini (USB)

An Airspy R2 or Airspy Mini, driven directly over USB by sdroxide's own
pure-Rust driver. No SoapySDR, no libusb and no libairspy, so this interface is
in every build variant on every platform. 24 MHz to 1800 MHz, receive only.

**This is not the Airspy HF+.** Same vendor, different receiver: different
silicon, a different USB id, a different protocol and a different tuning range.
They have separate interfaces, separate drivers and separate udev rules, and
neither substitutes for the other.

**Permissions.** Linux needs the packaged udev rule — see "Airspy R2 / Mini
permissions" in the README, and note it is a different file from the HF+'s.
Windows wants WinUSB via Zadig or Airspy's own package. macOS needs nothing.

**Receiver.** Rescan lists what is on the bus. An R2 and a Mini share the USB
id `1d50:60a1` *and* the same product string, so the list cannot say which is
which — only the sample rates separate them, and those need the device open.
The serial is matched on its suffix, so the last eight digits are enough.

**Sample rate.** The rate you pick is the rate you get: an R2 offers 10 and
2.5 Msps, a Mini 6 and 3. Once a receiver is connected the combo shows *its*
rates; before that it shows both models' and says which is which.

Underneath, the receiver runs at **twice** the rate shown. Its ADC is real
rather than complex — it digitises a real signal at the full rate — and sdroxide
makes complex baseband from it on the host with a quarter-rate translate and a
half-band decimator. Two consequences are worth knowing:

- The receiver's own DC offset lands at the **edge** of the span rather than at
  its centre, which is the opposite of every zero-IF receiver here. That is why
  the DC-removal switch below exists and why it is on by default.
- Image rejection is not uniform across the span. A half-band cannot brick-wall,
  so the inner 80 % of the span gets the full rejection and the outer edges
  progressively less — at 10 Msps that is the middle ±4 MHz of ±5 MHz. Every
  receiver built this way makes the same trade, Airspy's own software included.

Changing the rate reopens the receiver: the rate moves the tuner's IF and the
clock dividers together, so it cannot be changed under a running stream.

**Gain is a step along a curve, not three sliders.** The R820T2 has an LNA, a
mixer and a VGA, and setting them independently is a good way to build a
receiver that either overloads or hisses. Airspy publishes two curated curves
through the three stages and sdroxide offers the same choice, because that is
what the numbers were tuned for and what every other Airspy program does:

| Curve | Use |
| --- | --- |
| **Linearity** | Least intermodulation for a given sensitivity. The right default on an antenna with broadcast stations nearby. |
| **Sensitivity** | More gain for weak signals, less overload margin. |

The **Gain** slider is a step from 0 (quiet) to 21 along whichever curve is
selected. It is not a dB figure — how much a step is worth depends on the curve
and the band.

**Tuner AGC.** The tuner has its own loops for the LNA and the mixer. They are
off by default, and for a reason: with one running, the gain slider no longer
sets the stage that loop owns — the loop overwrites it a moment later. Use one
or the other, not both.

**12-bit packing.** On by default, and worth leaving on. The receiver can pack
its 12-bit samples three-to-a-word instead of padding each to 16 bits, which is
a third less USB traffic — and this is a USB 2.0 device carrying up to 30 MB/s
packed against 40 unpacked. Firmware too old to have the request streams
unpacked and sdroxide says so. Applies on reconnect, because it changes how
every transfer is decoded.

**Bias tee.** DC on the antenna port for an active antenna or preamp. Off by
default.

**DC removal.** On by default. Turn it off to see raw hardware output, which is
the quick way to tell a driver problem from a DSP one — but see above for where
the spur goes when you do.

> **Not yet verified against real hardware.** If it misbehaves, the Radio tab's
> **Copy diagnostic report** button records every command exchanged with the
> receiver, the sample-rate arithmetic (which is where a span that is half or
> double what it should be would show), and the first samples both as raw 12-bit
> values and decoded as I/Q pairs.

#### 6.2.14 SpyServer (network receivers)

**SpyServer** is Airspy's own network server. It works with Airspy R2/Mini, 
Airspy HF+, or RTL-SDR. Receive only.

There are **two interfaces** in the picker, and the choice between them is
about the link rather than about the radio:

- **SpyServer (network)** asks for wideband I/Q, exactly as a local SDR
  delivers it. This is designed for use via LAN.
- **SpyServer VFO+FFT, low bandwidth (network)** asks for a *narrow* I/Q window
  that follows the dial, plus the server's own FFT of the whole band. Designed for 
  use on slower WiFi, on a cellular modem, or other bandwidth-limited links.

They are separate entries with separate settings, because an operator with both
usually has two different servers — one at the mast and one far away — and
because a decimation stage that suits a wideband stream is nowhere near one
that suits a narrow one.

Everything below applies to both unless it says otherwise.

**Server address** — `host` or `host:port`. The port defaults to 5555, which is
what `spyserver` listens on unless its config file says otherwise. A hostname,
an IPv4 address or a bracketed IPv6 literal all work. Takes effect on Apply.

On the far end, check that `spyserver.config` binds an address other machines
can reach. Bound to `127.0.0.1` it accepts connections only from the machine it
is running on.

Two other keys in that file are worth knowing about before you start it:

- **`list_in_directory` defaults to `1`**, which publishes your receiver — with
  the owner name, antenna description and *antenna location* you filled in — to
  Airspy's public directory for anyone to connect to. Set it to `0` unless
  being listed is what you want.
- **`allow_control`** decides whether a client may retune the receiver and
  change its gain. With it off, or with another client already holding control,
  sdroxide is limited to the slice that client is receiving — see below.

**Test connection** connects, reads what the server says about itself, and
disconnects again *without starting a stream*, so it is safe to press against a
server somebody else is using. This is worth doing before Apply, because unlike
`rtl_tcp` this protocol answers: the reply names the receiver on the far end,
the range of rates it offers, and whether this end would be allowed to tune it.

**I/Q bandwidth** is a **decimation stage**, not a figure in hertz. Every
receiver has a different ladder — its maximum rate halved stage by stage from
whatever floor the server sets — and none of it is known until a connection is
open, which may be from a machine on the other side of the world from this
screen. Storing the stage means the same setting still means something sensible
when it is pointed at a different server, and it is what the protocol carries.

**Automatic** is the default and is usually right. It aims at about 1 Msps on
the wideband interface, and about 96 kHz on the VFO one — enough for every mode
here including wide FM, at roughly 1.5 Mbit/s at 8 bits. Press Test connection
to see what the stages come to on the server you are pointed at. Takes effect on
Apply.

Measured against `spyserver` on an RTL-SDR at 2.048 Msps, the two interfaces
came out at 8.4 Mbit/s and 1.3 Mbit/s for the same band coverage — the wideband
one carrying 512 kHz of I/Q, the VFO one carrying 64 kHz of I/Q plus the whole
1.7 MHz as an FFT. On an Airspy at 10 Msps the gap is far wider.

**Sample format** decides what a rate costs on the link: 16-bit is twice 8-bit,
and 32-bit float is four times it for no more information than the receiver's
ADC had. **8-bit is what makes a remote receiver work over a domestic uplink**
and is right for almost everything; 16-bit is worth it on an Airspy HF+ over a
wired link, where there is real dynamic range to keep. A server configured to
insist on one format overrides this and says so in the log. Takes effect on
Apply.

**Gain** is the server's gain stage, as an **index** — not a number of decibels.
What each index is worth belongs to the receiver on the far end and changes with
the band, and the protocol never says, so nothing here can turn it into dB
without inventing a figure. The real range is the server's; an index past it is
clamped. Applies immediately.

**Digital gain** is how far the server scales its samples up before quantising
them for the wire. **Automatic** computes it the way every other client does —
from the receiver type, the gain index and the decimation stage — and is almost
always right. It matters most at 8 bits: a signal sitting far below full scale
loses its lower bits to the quantiser, and this is what puts them back. An
Airspy HF+ behind an 8-bit server gets 32 dB of it before anything else, because
its analog dynamic range leaves its I/Q a long way down the scale.

**Full-band strip** asks the server for a low-rate FFT of the whole band as well
as the I/Q, and draws it in the strip above the panadapter (the **WIDE** button in
the Display module shows and hides it). It costs almost nothing — a couple of
kilobytes a frame, a dozen or so times a second — and it shows the whole
receiver rather than the slice being demodulated. Clicking anywhere in it tunes
there.

**In the VFO interface this is the only band view there is**, because the
panadapter itself is only as wide as the I/Q being received. Switching it off
leaves a receiver with no way to see anything it is not already tuned to.

The band view **holds still** while the dial roams inside it, and re-centres
only when you reach its outer third. That is deliberate: a band picture that
slid on every retune would be one nobody could steer by.

The dropdown beside it is how much of the receiver the strip covers. *Whole
band* is the widest view there is; narrowing it puts the same number of bins
across less spectrum, which is finer detail over a smaller stretch.

Note that "whole band" is the receiver's **analog bandwidth**, which is not its
sample rate and is often noticeably less: an RTL-SDR running at 2.048 Msps
reports 1.7 MHz here. The strip is labelled with what actually arrives.

**Strip dB window** is the range the server quantises its FFT into before
sending it, one byte a bin — so it decides how finely the strip is *measured*,
not how it is drawn. The floor and ceiling the strip is displayed with are the
engine's own auto-levelling and are a separate thing. The default 150 dB is the
whole protocol range and needs no attention.

**I/Q correction** removes the DC spike and the mirror image in DSP, on this
side. Whether the receiver on the far end needs it depends on what it is — an
Airspy HF+ does not, an RTL-SDR does — and the protocol does not say which it
is talking to, so it is left to you, on by default.

##### When somebody else owns the receiver

A SpyServer can serve several clients, and only one of them owns the tuning.
When another client has it:

- Tuning is limited to the slice that client is already receiving — the
  receiver's full bandwidth minus your own window. A dial move outside it is
  refused with the reachable range named, rather than quietly landing somewhere
  the samples are not.
- The gain is theirs. No gain control is offered at all, because one that was
  silently ignored would be worse than none.
- When they retune, your span moves with it and sdroxide follows rather than
  fighting back.
- A line on screen says all of this, so a dial that will not move is never a
  mystery.

Which of these applies is decided by the server and can change while you are
connected.

##### What is not implemented

Two encodings in this protocol are documented nowhere and thus not implemented:

- **24-bit I/Q** is refused by name. A server that *forces* it fails the connect
  with that as the reason, rather than being fed to a decoder that would misread
  it as noise.
- **4-bit differential FFT** is never requested. A server that sends one anyway
  is ignored — the strip stays empty and the receiver carries on.

The protocol's demodulated-audio streams are not used either: sdroxide
demodulates its own.

> **Security.** SpyServer has no authentication and no encryption. A server you
> run is reachable by anyone who can reach the port, and a public one sees your
> address. Keep a private server on a trusted network or behind an SSH tunnel.

#### 6.2.15 Panadapter: borrowing another radio's receiver

A great many stations have a transceiver with no wideband output — CAT on a
serial port, demodulated audio on a USB sound card — and an SDR sitting on the
desk beside it. On its own the transceiver can only show a slice of its audio
band mapped to RF ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)). Give it
the SDR's receiver and the same tab gets the real thing: a wideband panadapter
and waterfall you can click to tune, a sub receiver, the digital modes, the CW
skimmer and the band-plan and spot overlays — while the dial, the mode, the
filter, the transmitter and the keyer all stay with the transceiver.

Both radios are configured exactly as they are on their own. Add the SDR as a
radio ([2.17](Section-2-17-running-more-than-one-radio#217-running-more-than-one-radio)), set its interface up until it
works, and then, on the **transceiver's** Radio page, pick it under
**Panadapter → Receiver**. Press **Apply / reconnect**.

**The receiver leaves the tab strip while it is lent.** Its front end now
belongs to the transceiver's engine, so there is nothing left for a tab of its
own to show — a station with one transceiver and one borrowed receiver reads as
the one radio it is. It stays in the roster at the top of Settings → Radio,
marked 🔗, which is where its own interface settings are and where you set
**Receiver** back to **None** to have it as a radio again. It comes back by
itself within a few seconds of being released; nothing needs restarting.

Switching the *transceiver* off ([2.17](Section-2-17-running-more-than-one-radio#217-running-more-than-one-radio)) does
the same thing: a radio that is off opens nothing, so it borrows nothing, and
the receiver goes back to being a radio of its own for as long as the pairing's
owner is off. The lent receiver has no switch of its own while it is lent —
whether its device is open is the borrower's business.

**How the receiver is connected** — the choice under **Connected to** decides
what the offset below it means:

- **Antenna (shared with the radio)** — a splitter, or the transceiver's RX-out
  loop. The receiver simply tunes to the dial and the offset stays `0`.
- **The radio's I.F. output** — the receiver watches the transceiver's
  intermediate frequency and never really tunes at all: the rig's own first
  oscillator moves the band underneath it. The **Offset** is that intermediate
  frequency — `9000000` for a 9 MHz I.F., `70455000` for a 70.455 MHz one.

The offset is **in hertz** and its sign follows the same rule as the converter's
above: the receiver is tuned to `dial + offset`. Nothing you type here is ever
sent to either radio.

**This is a third offset field, and the three do different things.** The
**Converter** offset above retunes the radio itself, for hardware in the antenna
line ([6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig)). **I/Q centre offset**
on the CAT tab says where a rig's *own* sound-card output sits relative to its
dial ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)). This one says where a
*different radio* is listening. Putting an I.F. in either of the other two puts
the whole display out by that much instead of correcting it.

**Per-mode offsets** appear under an I.F. tap, because on many transceivers the
carrier — and with it the I.F. — sits in a different place in each mode. Tick a
mode to give it an offset of its own; leave it clear and it uses the plain
offset above. The classes are the rig's, not sdroxide's: every digital and
keyboard mode counts as **DATA**, because that is the one setting the rig is in
for all of them.

These follow the mode the **radio reports**, not the mode named in sdroxide, so
they stay right even when the two differ — which they routinely do, since
**Digimode mode** ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)) may leave
the rig in plain USB for a digital mode. Changing mode retunes the receiver by
the difference, so the band does not move on screen.

**Invert spectrum** mirrors the receiver's span about its own centre, for a tap
whose oscillator sits above the signal and hands the band over the wrong way
round. The symptom is the one described in
[6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio): a waterfall full of
convincing signals that are all on the wrong side of the dial. Leave it off
until you see that.

**Follow the dial** is what makes the two one radio, and it works both ways.
Click a signal on the panadapter and the transceiver's dial goes there; turn the
transceiver's own VFO knob and the marker follows within one poll. The waterfall
itself only moves when the dial leaves what the receiver is covering — inside
that span the picture stays still and the passband marker slides, which is the
whole point of having it. Turn this off to park the receiver on one segment and
let the radio go elsewhere.

**Audio from** — which of the two you actually listen to:

- **The attached receiver** — sdroxide demodulates its I/Q, so the filter, AGC,
  noise reduction, notch and squelch in the panel are the ones doing the work.
- **The transceiver** — its own demodulated audio, over its sound card. Then the
  rig is the receiver in every sense that can be heard: the digital-mode
  decoders, the CW skimmer's keyboard decoder and the recorder all work on that
  audio rather than on the receiver's, because what gets decoded should be what
  you are listening to. The S-meter follows it too, and the **width** control
  and the mode are handed to the radio the way they are for a plain CAT rig. The
  attached receiver goes on supplying the picture and the sub receiver.

**Mute on transmit** and **Blank on transmit**, both on by default, are for the
obvious hazard: a receiver on the same antenna — or on the transceiver's own
I.F. — hears your transmitter, loudly, and paints it across the whole span.
Blanking stops the receiver being read for the length of the over, so the
waterfall pauses and picks up on unkey. Turn *both* off only with the receiver
on a separate antenna, where watching the band through an over is worth having;
turn off blanking alone to watch your own signal while still not hearing it.

Mute on transmit also covers an over you key **at the radio** — the microphone's
own PTT, a foot switch, or MOX — as long as the CAT link reports the rig's
transmit state, which every dialect here does (including flrig and Hamlib's
`rigctld`). Blanking does not: nothing on this side is driving that over, so the
receiver is read right through it, and the picture goes on showing the band —
which is the panadapter doing what it was paired for while you talk. So an over
from the microphone sounds like one keyed on screen and looks like one you asked
to watch.

**Things worth knowing.**

- The receiver must be a radio on this machine — the transceiver's engine opens
  its device. A station reached over the network cannot lend its receiver to a
  radio here, though a server can pair two of *its* radios and a client dialling
  in sees the result as one ordinary wideband radio
  ([8.2](Section-8-2-connect-a-native-remote-client#82-connect-a-native-remote-client)).
- One receiver, one borrower. A radio already lent out is not offered to a
  second, and a radio that is itself borrowing one cannot be borrowed.
- Transmit belongs entirely to the transceiver, including the transmit range,
  the SWR and power meters and CW keying. The receiver's own gains, antenna and
  sample rate are still its own, and are set on its page.
- **In CW the transceiver's own VFO sits a sidetone pitch above the dial**, and
  is put there for you. sdroxide's CW dial is a zero-beat — the note you copy is
  a pitch above it, which is where the passband is centred and what the QRG
  readout shows ([2.14](Section-2-14-cw-decoding-and-keyboard-sending#214-cw-decoding-and-keyboard-sending)) — but a
  transceiver put in CW makes its own carrier on its own VFO, whether the key is
  a paddle in its socket or text handed to its keyer. Left on our dial it would
  call a whole sidetone below the station being answered, which is what was
  reported with a QMX keying and an Airspy HF+ listening (issue #364). So the
  rig goes where the contact is and the receiver stays on the dial; nothing on
  screen moves, and turning the rig's own knob still reads back as the dial.
  MCW is the exception — there the rig is deliberately held on a sideband and
  the keyed tone already lands a pitch above its VFO.
- Closing the receiver from the roster leaves the transceiver on the air: the
  pairing is dropped, with a line in the log saying so.

#### 6.2.16 ELAD FDM-DUO / FDM-S (USB)

An ELAD FDM-DUO, FDM-DUOr, FDM-S2 or FDM-S1, driven directly over USB by
sdroxide's own pure-Rust driver. No SoapySDR, no libusb and no gr-elad, so this
interface is in every build variant on every platform.

All three are direct-sampling receivers: a 122.88 MHz ADC (61.44 MHz on the
FDM-S1) behind a switchable low-pass bank and a 12 dB pad, with an FPGA
down-converter delivering one wideband I/Q channel. The FDM-S2 covers
10 kHz–54 MHz and the FDM-S1 10 kHz–30 MHz, both receive only. The FDM-DUO is a
5 W transceiver wrapped around the same receiver.

**One radio, three USB devices.** An FDM-DUO's rear panel has three USB sockets
and they are three separate devices to the computer:

| Socket | What it is | What sdroxide does with it |
|---|---|---|
| **RX** | ELAD's own vendor interface | The wideband I/Q — the panadapter, the demodulators, the skimmers |
| **CAT** | An FTDI serial bridge | The dial, the mode, PTT, the S-meter, the SWR, the transmit power |
| **USB Audio** | A USB sound card | Transmit audio out of sdroxide and into the radio |

This one interface drives all three, so there is nothing to pair up and no
second radio tab. An FDM-S1 or FDM-S2 has only the first of them.

**Permissions.** Linux needs the packaged udev rule for the receive interface —
see "ELAD permissions" in the README. The CAT port needs nothing installed; it
is an ordinary `/dev/ttyUSB*`, so if that is what is refused the answer is the
`dialout` group rather than the rule file. Windows needs the receive interface
bound to WinUSB with [Zadig](https://zadig.akeo.ie/), which stops ELAD's own
FDM-SW2 from seeing it until the driver is put back. macOS needs nothing.

**Device.** Rescan lists what is on the bus, by model and by where it is plugged
in. There is no serial number in the list: ELAD keeps the serial in the device's
EEPROM rather than in its USB descriptor, so reading one would mean claiming
every ELAD on the bus — including one that is streaming.

**An FDM-S1 or FDM-S2 will not send a single sample until its FPGA is loaded.**
The two halves of a sampler come up very differently. The USB bridge runs from an
EEPROM, so the moment you plug one in it enumerates, reports its serial and its
hardware version, and acknowledges the start of the stream — everything looks
perfect. The FPGA behind it is loaded from the host and comes up **empty**, so
there is no down-converter in there to start and the spectrum sits on "waiting
for spectrum…" for ever, with nothing wrong anywhere to point at.

ELAD ship the loader separately, and it has to run after every power-up.
Download `elad-firmware` from ELAD's Linux area (eladit.com → Download →
SDR/Linux), copy it to `/usr/local/bin/elad-firmware` and make it executable:

```sh
sudo install -m 755 elad-firmware-2.0-intel /usr/local/bin/elad-firmware
```

> ⚠️ **Take the "intel" build, not the newer "ubuntu-32" one.** The 2019
> `ubuntu-32` file is a 32-bit binary; on a 64-bit machine it opens the receiver,
> sends it nothing and exits without an error, so it looks exactly like a
> successful load. The older 2016 "intel" file is the 64-bit build. A working run
> prints `XYLINX programming correct` and takes about six seconds — check that
> once by hand before blaming anything else.

sdroxide then runs it for you every time it opens the receiver, loading the
image for the sample rate you picked. It takes about six seconds, once per
session. If you keep the loader somewhere else, point `SDROXIDE_ELAD_FIRMWARE`
at it. If sdroxide cannot find it at all, it says so on screen rather than
retrying in silence.

**Sample rate.** The down-converter delivers 192, 384, 768, 1536, 3072 or
6144 kHz, and the six rates are six different FPGA images — which is why nothing
in ELAD's vendor protocol selects between them, and why their own GNU Radio
module takes the rate as a parameter without ever sending it. On an FDM-S1 or
FDM-S2 this setting therefore *is* a command: it chooses the image loaded above.

**On an FDM-DUO it is not.** The radio boots its own FPGA and has no front-panel
menu for the rate, so it arrives at whatever it powered up in — 192 kHz on a
fresh one — or whatever FDM-SW2 last left it in, and this setting says which one
that is. Set it wrong and you still get samples: the panadapter is simply the
wrong width, with every frequency inside it scaled to match. sdroxide measures
the real throughput a couple of seconds after the stream starts and tells you on
screen when the two disagree, naming the rate to pick. The one exception is
6144 kHz, where the samples themselves are half as wide — a wrong guess there is
noise rather than a mis-scaled spectrum.

**Attenuator and pre-selection filters.** The pad is the same control as the main
window's Gain slider. The filters are the low-pass bank in front of the ADC:
bypassing them gives the widest view and the worst behaviour near strong
out-of-band signals, so leave them in unless you are deliberately listening
outside the filtered range.

**Antenna (FDM-DUO only).** The radio has two M-type sockets on the back and
this chooses which one the receiver listens on — the rig's `AN` command, which
is menu 31 `ANTENNAS` at the front panel and the `ANT 1 2` indicator on its
display:

| Setting | The radio's menu | What is where |
|---|---|---|
| **RTX** | ANTENNAS = 1 | One antenna doing both jobs, on the socket that also carries transmit |
| **RX only** | ANTENNAS = 2 | Receive on the second socket, transmit still out of RTX |

"RX only" is the arrangement for a receiving antenna — a loop, a beverage, a
low-band wire — with the beam left on the transmitter. It moves the *whole*
receiver: the panadapter, the demodulators, the skimmers and the radio's own
audio all come from the socket selected here, because they are all fed from the
one ADC behind it.

The choice applies immediately and is remembered, and every start re-asserts it
on the radio — the antenna belongs to the station's coax rather than to the
radio's memory. Until you have picked one, what is shown is the rig's own
setting, read when the control port opens: a socket chosen at the front panel
with sdroxide not running is adopted rather than overridden. On an FDM-DUO
reached through its receive cable alone the command still goes out, but nothing
can be read back, so the setting shown is the one you last picked rather than one
the radio confirmed.

The same control is on the **CAT radios** tab for an FDM-DUO driven over CAT
alone ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)) — it is a rig
command, so it works wherever the rig is reached.

**Rig control (FDM-DUO only).** Set the serial port and the baud rate to match
menu 70 `CAT BAUD` on the radio, which ships at **38400**. With the port set you
get everything a CAT radio gives: frequency and mode in **both** directions (see
below), PTT, the radio's own S-meter and SWR, and its transmit power on the Drive
slider (nine fixed steps from 0.3 W to 5 W, which is what the radio has rather
than a continuous control).

> **Check the baud rate first if nothing you do reaches the radio.** The
> FDM-DUO's CAT port has four rates and no others — 9600, 38400, 57600 and
> 115200, always 8N1 — and a port opened at any other one is silent in both
> directions: no command lands, no answer comes back, and what you see is a
> radio that ignores the dial and will not key, on every serial port you try.
> This setting is shared with the CAT / Audio interface ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)),
> whose own default is 19200, so a configuration in which you have never touched
> **Baud** starts out at a rate the radio has no setting for. sdroxide falls back
> to 38400 in that case and says so on screen, but the honest fix is to set this
> to whatever menu 70 says.

Leave the port **empty** and an FDM-DUO is still usable on its receive cable
alone: the driver tunes, changes mode and keys through the CAT gateway on the
same USB interface, and the radio's own dial is followed — the receive cable
carries a read-back of the frequency the radio is tuned to, which sdroxide asks
for four times a second, so turning the knob moves the panadapter with it. What
you give up is the rest of what needs an *answer*: the S-meter, the SWR, the
power readback, and any notice of a mode changed at the front panel. That is
also the setting for an FDM-S1 or FDM-S2, which have no CAT port at all.

**A and B are the radio's own two VFOs on that cable.** The FDM-DUO has the
pair a transceiver has, and its receive window follows whichever is selected, so
taking up sdroxide's VFO B takes up the radio's: its display, its knob and its
A/B button are all on the dial you are working, and each VFO keeps its own mode
at both ends. What it cannot see is that button being pressed *at the radio* —
the read-back reports a frequency, not which VFO produced it, so sdroxide reads
a press of A/B as the dial having moved and follows it onto the VFO it already
thinks you are on. To put the two back in step, click sdroxide's **A** or **B**
for the VFO you want, even the one already lit: that selects it at the radio
too. With a CAT serial port set instead, the radio is kept on its
VFO A and sdroxide drives that one dial, because the dial is read there by
asking `FA;`, which answers VFO A whichever VFO is selected.

**Transmit input** is the radio's `TI` command, menu 32 `TX IN` at the front
panel, asserted when the port opens. **USB audio** is what makes transmit work
here — the radio sends what sdroxide puts into its sound card. A radio left on
**Microphone** transmits the room instead, with nothing on screen to say so,
which is why this is a visible setting rather than an assumption. Pick the
radio's own USB Audio device beside it, or under Settings → Radio → Radio
audio.

**The panadapter centre is the dial, because on this radio they are one knob.**
This front end hands over a whole down-converter window, but that window is
centred on the transceiver's own VFO: the receiver being streamed is the one the
radio tunes for itself, so moving the VFO moves the window with it, hertz for
hertz. There is no arrangement in which the radio's display and sdroxide's
readout are different numbers and both are true — except in CW, where they are
*supposed* to differ by your sidetone pitch, and the paragraph on CW below says
why.

So with the CAT port set, the two agree in both directions. Tuning here — the
digits, the mouse wheel, a click on the waterfall, a memory, a band button —
moves the radio's VFO, and the panadapter re-centres on the dial as it goes.
Turning the **front-panel knob** moves the readout here. Nothing is commanded
back at a frequency the radio itself reported, so your hand on the knob and
sdroxide cannot fight over it.

With no CAT port — or one the radio does not answer on — there is no VFO to
command, and sdroxide tunes inside the window the radio is already sending, the
way it does on any other SDR. The frequency axis is then only as right as the
number you have typed into it, so set the band on the radio and type its dial
frequency here to line the two up. That is also how an FDM-S1 or FDM-S2 works,
having no VFO at all.

**CW is keyed by the radio's own key or paddle.** The FDM-DUO has no command
that accepts text — its `SW` command plays one of the ten messages stored *in
the radio* — so the CW panel cannot key it over CAT. Menu 37 `CW IN` set to
`Key+DTR` is the other route, using the CAT cable's DTR line as a straight key.

Which is why, in CW and only in CW, **the radio's VFO sits a sidetone pitch
above sdroxide's readout**. The down-converter comes out on the VFO whatever
mode the radio is in, so the station you are copying at 700 Hz is 700 Hz above
the number in the big readout — and the VFO is what the radio keys its own
transmitter on. sdroxide therefore leaves the VFO on the station and tunes its
own receiver the 700 Hz down, so the radio's display reads the frequency you are
working (the same figure the CW panel shows beside the pitch, and the one to
log) while sdroxide's readout stays the zero-beat it has always been — unless
**QRG** is on ([2.14](Section-2-14-cw-decoding-and-keyboard-sending#214-cw-decoding-and-keyboard-sending)), which reads the
worked frequency on this side too, so the two displays then agree. Nothing on
the waterfall moves. Without it the paddle answered every station a whole
sidetone low and nobody came back.

> **Mostly not verified against hardware.** This backend — the USB protocol,
> the tuning arithmetic, the calibration map and the CAT dialect — is written
> from ELAD's own [gr-elad](https://github.com/ELADIT/gr-elad) GNU Radio module
> and from the FDM-DUO manual's CAT chapter. Receiving on an FDM-DUO over the
> USB interface alone has since been run on one (hardware 2.9, firmware 4.9, at
> 192 kHz): the I/Q order, the tuning word, following the radio's own dial and
> its VFO A/B all checked out. Transmit, the serial CAT port on a bench, the
> higher sample rates and the FDM-S1/S2 have not been. If it misbehaves, **Copy diagnostic report** on the Radio tab puts
> every command exchanged with the device on the clipboard; `cargo run -p
> sdroxide-elad --example probe` does the same from a terminal and also settles
> what rate the device is really in.
>
> One of the two things that wanted checking has now been answered on a real
> FDM-DUO, and the answer was no: the down-converter feeding this USB interface
> is *not* independent of the receiver the transceiver uses for its own audio —
> they are one receiver, and the paragraph on the panadapter centre above is
> what sdroxide now does about it. The other still stands: whether the stream
> survives a transmit cycle. It is assumed *not* to — receive stops for the
> length of an over — which is the safe way to be wrong.

#### 6.2.17 LimeSDR family + LimeRFE (LimeSuite)

Drives a LimeSDR-USB, LimeSDR Mini (v1 or v2), LimeNET-Micro or LimeSDR-PCIe
through **LimeSuite**, and the **LimeRFE** front end in front of it. Wideband
I/Q both ways, and genuinely full duplex — the receiver keeps running through
your own transmission, which is how a QO-100 station listens to its own
downlink.

A LimeSDR has always been reachable through the SoapySDR interface, and
SoapyLMS7 is itself a thin wrapper over this same library, so the I/Q path is
not what this interface adds. The **LimeRFE** is: SoapySDR exposes none of it.
So is the board's **second receive chain**, which can carry a second aerial for
diversity reception or for nulling a local noise source, or a directional
coupler for linearising an amplifier — see *The second chain* below.

**Why a library rather than a driver.** Every other USB interface here speaks
its radio's wire protocol directly. This one does not, because driving the
LMS7002M means its register map, its synthesisers, its signal-processing chain
and — the part no amount of desk-checking settles — its DC-offset and
IQ-imbalance calibration. LimeSuite is Apache-2.0 and already has all of it.
The library is found with **dlopen at runtime**, so nothing is linked at build
time: this interface is in every build variant and simply says what to install
where the library is absent.

##### The board

- **Board** — which LimeSDR to open, or *First one found*. **Rescan** asks
  LimeSuite again. Unlike the USB scans on the other tabs this one is not free:
  LimeSuite opens each candidate to read its identity, so it can disturb a board
  another program is using.
- **Receive chain** — which of the board's front ends to use, on a board that
  has two (the LimeSDR-USB and the PCIe boards; a Mini has one, and then this
  picker is not shown). *Chain 1* is the `RX1_H` / `RX1_L` / `RX1_W` sockets and
  *Chain 2* is `RX2_H` / `RX2_L` / `RX2_W`. The two share the LMS7002M's receive
  synthesiser, so they cannot be tuned apart — but they are otherwise separate
  front ends on separate connectors, which is what makes the choice worth
  having: if you have done the HF matching modification to one chain's low-band
  input and left the other stock, this is where you say which one your aerial
  is on. Takes effect on **Apply**: a LimeSuite stream is bound to its channel
  when it is created.
- **Sample rate** — 1 to 40 Msps. The board's real limits are read from it when
  it opens; this list is the useful subset. A **LimeSDR Mini** is offered its own
  lower list, down to 100 ksps, because its USB link cannot sustain 1 Msps on
  *transmit* — it underruns, and the lower rates are what clear it. Receive is
  unaffected at any rate.
- **Receive gain** — one combined figure, 0–73 dB, which LimeSuite distributes
  across the LNA, the TIA and the PGA itself. It takes whole decibels, so a
  slider left between two of them is a radio at the lower one, and the panel
  shows what the chip actually got rather than what it was asked for.
- **Receive port** — `LNAL` (low band), `LNAH` (high band), `LNAW` (both, at the
  cost of a couple of dB), or **Automatic**. Each is shown with the socket it
  reaches on the chain you picked above — `LNAL — RX2_L` — because the chip's
  three port names are the same words on both chains and the connector is the
  end an aerial goes into. Automatic follows the frequency on a
  bare board — `LNAL` low, `LNAH` high — and **stops following it as soon as a
  LimeRFE is connected**, because the front end is one coaxial cable into one
  socket and no amount of retuning moves it. With one attached, Automatic is
  `LNAW` at every frequency: that is the wideband input, the one the LimeRFE is
  normally cabled to, and the only one that spans everything the board's filters
  present. If yours is wired to `LNAL` or `LNAH` instead, name it here — a port
  named by hand is never overridden. The choice takes effect at once, so you can
  try one and listen.
- **Analog filter** — `0` follows the sample rate, which is what you want.
  Worth leaving there: a filter narrower than a quarter of the span silently
  withdraws the zero-IF LO offset, which puts the LO leakage back on top of what
  you are listening to rather than merely softening the band edges.
  **Below 30 MHz the filter opens far wider than either figure**, on purpose:
  the LMS7002M's synthesisers stop at 30 MHz, so on HF the chip parks its LO
  there and an internal NCO makes up the difference — the signal then rides at
  up to 30 MHz *inside* the analog chain, and a filter that ignored this would
  receive half-deaf and transmit at milliwatts. The digital filters keep the
  selectivity either way.
- **Corrections** — host-side IQ/DC correction on top of the chip's own
  calibration, **Calibrate automatically**, and **Calibrate now**. Turning the
  host correction off is the one-click way to tell a driver problem from a DSP
  one. *Calibrate automatically* runs LimeSuite's own DC-offset and
  image-rejection calibration when the radio opens **and again once the dial has
  settled on a new band or a different socket** — those numbers are measured at
  one LO frequency and are simply wrong at another, which is what a carrier
  sitting in the middle of the span usually is. Each run costs about a second
  and stops the receiver for it, so it deliberately waits for you to stop
  moving: dragging the panadapter across a band never triggers one. If the
  calibration will not run, the radio says so when it opens rather than leaving
  you to work out why the centre of the span has a carrier in it.

##### The second chain: diversity, QRM suppression and PureSignal

On a board with two receive chains, the one you are not listening on can be put
to work — and because both chains share one synthesiser and one sample clock,
the two streams are *coherent*: the same span, at the same instant, with a
relative phase set by the cabling rather than by chance. That is what makes it
possible to combine them. **Used for** picks the job: a second aerial, or a
sample of your own transmitter. Either takes effect on **Apply**, because the
chain's stream is bound to its channel when it is created.

**Its socket** and **Its gain** apply to both jobs; the rest of the controls
depend on which one you picked.

There are two things worth doing with it, and **What to do with it** picks:

- **Cancel — null a noise source.** The DSP form of a noise-cancelling phaser.
  What the second aerial hears is subtracted from what the first one hears, in
  the gain, phase and delay that make the two versions of the noise line up, and
  what is left is the band without it. This is the answer to a local switched-
  mode supply, a plasma television, or a neighbour's solar inverter. The second
  aerial wants to hear **the noise and as little of the band as possible** — a
  short whip next to the offender, a loop pointed at it, or simply the noisier
  of two aerials.
- **Combine — diversity reception.** Two aerials on the same signal, added in
  the phase that makes them reinforce and weighted so the one with the better
  signal counts for more. On HF the two fade independently, so this fills in the
  fades: 3 dB on two equal aerials, and much more when one of them is
  momentarily in a null.

The rest of the controls:

- **Its socket** — which port on the second chain, named by its connector
  (`LNAL — RX2_L`). *Same as the first* follows the same automatic rule the main
  chain does. Takes effect at once, so you can move the aerial and listen.
- **Its gain** — set so **both aerials show about the same noise floor**. This
  is the adjustment everything else rests on: combining weights the two branches
  by their noise, and a second chain driven into compression hands the filter a
  distorted copy of the interference, which cannot be subtracted from an
  undistorted one.
- **Filter length** — one tap is a gain and a phase, which is a null at one
  frequency that gets worse either side of it (all an analogue phaser can do).
  Each further tap buys one sample period of the path difference between the two
  aerials that the filter can equalise, which is what turns that notch into a
  band quiet all the way across. They cost arithmetic on the sample path at the
  full device rate — the panel says how much — because the point is to make the
  interference disappear from the whole panadapter, not only from the channel
  being demodulated.
- **Adaptation**, **Hold** and **Restart** — how fast the filter chases,
  whether it chases at all, and starting it again. The workflow is: adaptation
  well to the right, watch the waterfall until the noise drops away, then
  **Hold**. A filter left adapting will re-aim itself at whatever becomes
  loudest, which on a quiet band is the station you are listening to.

> **Nothing here can tell a wanted signal from an unwanted one.** The filter
> only knows what the two aerials have in common, so pointing both at the same
> thing in *Cancel* will dutifully cancel the station. How deep a null it is
> achieving goes to the log every ten seconds — a converged canceller on a real
> noise source reads 15–30 dB, and one reading a fraction of a decibel is one
> whose second aerial cannot hear what it is being asked to subtract.

##### PureSignal: linearising the amplifier

Set **Used for** to *Transmit feedback* and the second chain listens to a
**directional coupler on your amplifier's output** instead of to an aerial. The
transmitter then compares what came back with what it meant to send, and sends
the inverse of the difference — so what leaves the amplifier is straight. This
is the technique openHPSDR calls PureSignal, and the payoff is the usual one:
around twenty decibels less intermodulation, landing on other people's QSOs
either side of you, with the amplifier keeping its power instead of being backed
off.

Every amplifier compresses near its ceiling, and compression on a multi-tone
signal — which SSB and every digital mode are — *is* intermodulation. What is
learned is a complex gain against drive level: how the gain sags as drive rises,
and the phase shift that comes with it. It is applied to each outgoing sample
before the converter sees it.

- **Its gain** — set this **low**. The coupled sample of your own transmitter is
  a strong signal, and a feedback chain driven into compression measures the
  amplifier's curve wrongly: it teaches the correction its own distortion. Start
  at the bottom of the slider and use the coupler's attenuator.
- **Table steps** — how finely the correction follows the curve. More steps
  track a sharper knee, but each has to be learned from the samples that landed
  in it, and the top of a speech amplitude histogram is thin. Thirty-two suits
  the smooth curve an HF amplifier actually has. Changing it starts the
  correction again.
- **Adaptation**, **Hold** and **Restart** — how hard each block of feedback
  moves the correction, whether it moves at all, and forgetting it. An
  amplifier's curve does not change, so there is no need to hurry: the middle of
  the slider averages several overs' worth of feedback noise out of it, and
  **Hold** keeps a curve learned on a clean over.

Two things hold whatever the feedback says, because a correction loop fed
rubbish must not become an over-driven amplifier. **The correction stays at
unity until the feedback lines up with the transmission**, so a coupler that is
not connected, a chain that is deaf, or an alignment that never locks all leave
the transmitter exactly as it would have been. And the table is normalised at
the top and clamped, so **it can never ask the converter for more than full
scale** — a compressing amplifier is linearised by pulling the small-signal gain
*down*, not by asking for more peak.

The loop finds the delay between what was written to the transmit FIFO and what
came back through the amplifier by correlating the two envelopes, once per over.
It reports itself to the log every ten seconds while you are transmitting: how
much compression it is correcting, and how well the feedback matched. A run of
"has not found the transmission in the coupler's chain" is the coupler, the
cabling or that gain setting — not the correction.

> **Split and cross-band transmission are outside this.** The feedback arrives
> at the *receiver's* centre frequency, and the receiver is where your dial is.
> Transmit far enough away from it and the coupled signal falls outside the
> captured span, where there is nothing to hear; the log says so once and the
> over goes out uncorrected.

> **Not tried on an amplifier.** The correction converges against a simulated
> compressing amplifier with a delay, an oscillator offset and noise in the
> feedback path — which says the arithmetic is right, not that a real coupler
> and a real PA behave the way this expects. It is safe to try: with the
> feedback disconnected, nothing changes.

**Transmit** is off until armed, and with it off the interface publishes no
transmit channel at all — so nothing can key the radio, not merely the paths
that remembered to check. A LimeSDR transmits from about 100 kHz to 3.8 GHz with
no filtering of its own; use a low-pass filter, an appropriate LimeRFE channel,
or a dummy load.

**Transmit gain starts at 0 dB**, the bottom of the board's 0–73 dB range, and
that is the same decision as the arming box: a transmitter that has just been
armed should not be able to radiate anything anybody has to explain. It does
mean the first over after arming produces microwatts — which downstream of an
amplifier and a power meter is indistinguishable from a radio that does not
transmit at all — so the panel says so under the slider while it is down there,
and the log says so at every key-down. Raise it into a dummy load first and
measure; the useful setting is a property of your board, your band and whatever
is in front of it, not a number this program can pick.

**Transmit port** — `BAND1`, `BAND2`, or **Automatic**. The two are **different
matching networks on the board, not two jacks onto the same one**: LimeSuite's
own table gives `BAND1` (`TX1_1`) as 30 MHz–1.9 GHz and `BAND2` (`TX1_2`) as
2–2.6 GHz. So every band below 23 cm goes out of `BAND1`, and keying one of them
out of `BAND2` puts the over into a 13 cm filter that passes almost none of it —
the synthesiser is on frequency, the drive is at whatever you set, the stream
runs, every setting reads correct, and the power meter reads zero. Leave this on
*Automatic*, which follows the dial and moves the port when you cross into 13 cm.
If you do pick one by hand and it does not cover the band you are on, the panel
says so under the interface and the log says so at every key-down.

Every over prints one line naming what it went out through — the frequency, the
socket, the drive and the analog filter — and prints it again whenever any of
those changes; at unkey it prints what the transmitter was actually given, so a
key-down that put nothing on the air says whether the modulator sent no samples,
sent nothing but silence, or sent samples the board would not take. That line,
and the LimeRFE's own beside it, is what to read first when a transmission does
not appear where it should.

##### The LimeRFE

Two cables decide whether any of this works, and only one of them is a setting.
The LimeRFE's **receive output goes to one of the LimeSDR's receive sockets** —
`RX1_W`, the wideband input LimeSuite calls `LNAW`, unless you have chosen
otherwise — and its transmit input comes from `TX1_1`. Whichever socket you used
is the one **Receive port** above has to be on: the radio listens to one input at
a time, and a LimeSDR listening on `LNAL` with the front end on `LNAW` is deaf
rather than merely quieter. Leaving it on *Automatic* does the right thing for
the usual cabling.

**Connected by** is *Not connected* until you say otherwise. That default is
deliberate: this board switches a power amplifier, and an accessory that could
be wired to anything comes up inert and gets declared, the same rule the HPSDR
open-collector outputs follow.

Two links, and the choice is worth making deliberately:

- **Its own USB cable (serial)** — pick the port below it. Needs no LimeSuite at
  all, so this link works whatever is driving the radio, and a transaction costs
  a few tens of milliseconds.
- **Through the LimeSDR (GPIO / I²C)** — one cable fewer, but the control signal
  is bit-banged on the radio's own GPIO pins, so every transaction is hundreds of
  USB round trips and takes the better part of a second. It also only exists
  while the LimeSDR itself is open, and needs LimeSuite 20.01 or newer (older
  builds have no LimeRFE support at all; the interface says so rather than
  failing obscurely).

If you change band often, use the cable.

> **If the LimeRFE will not answer**, there is a standalone check that talks to
> it directly and prints what happened at each step, without the rest of the
> program in the way:
>
> ```sh
> cargo run -p sdroxide-limerfe --example rfe -- /dev/ttyUSB0
> ```
>
> With no port named it lists the ports it can see. It only says hello and reads
> the board's identity; add `--configure` to also set a receive-only wideband
> configuration, which is the gentlest thing the board can be asked to do.
> Nothing it does keys an amplifier.

**Band** — with *Follow the dial* on, the operating frequency picks the channel
and the filters are switched **before any RF appears**. Tuning within one band
puts nothing on the control link at all; changing band always does. The mapping
is LimeSuite's own, so a LimeRFE configured here and one configured in
LimeSuiteGUI put the same filters in circuit.

**Relays** decides what the board is doing between overs. On *Automatic* — the
default — it **receives**, is switched to transmit at key-down, and switched
back at key-up. That is true on either cabling, and the reason is the hardware:
the LimeRFE's amateur channels have one filter with a transmit/receive switch
either side of it, so a board asked for both directions at once puts that switch
on the transmitter and stops passing anything to the receiver. It answers the
command and goes deaf. LimeSuite's own GUI and SDRangel both leave a receiving
board in receive for the same reason, and reach for *both at once* only on the
cellular bands, which have duplexers.

So an over costs one short transaction either side of it, and sdroxide waits for
the relay before letting drive out. On the GPIO/I²C link that transaction is the
better part of a second — another reason to use the LimeRFE's own USB cable if
you transmit.

The other three settings are pins rather than automation:

| Relays | What it does |
| --- | --- |
| *Always receive* | Transmit is refused outright rather than driven into a closed relay. The panel says so, in yellow, as soon as it is selected. |
| *Always transmit* | Bench use: the board stays keyed. |
| *Always both* | For a cellular band, which has the duplexer for it. On an amateur channel it stops receive — the panel warns. Not reachable at all when one connector serves both directions; the board refuses that combination. |

Which connector is which still matters, and for two separate reasons.

The first is simply **which jack the antenna is in**. Receive comes in on J3 and
transmit goes out of J4 by default, which is the board doing what it is for —
one aerial or amplifier chain per direction — and is wrong for the very common
station with a single antenna: everything transmitted goes into an open
connector while receive carries on perfectly. Nothing warns you in hardware, so
the panel states the pair under the connector combos. With one antenna, put
**Transmit connector** on the same jack it is in.

The second is what each connector can reach: J5 is one jack for both directions
and the only path to the HF and 6 m amplifiers, so every HF contact shares a
connector with a live amplifier. Above 30 MHz, transmitting from J4 keeps the
receive path off it — which is why it is the default, and why it is worth a
look before the first over.

If a band you use falls back to the unfiltered wideband path on your chosen
connectors, the panel names it: J5 receives only up to 70 cm, and HF and 6 m
transmit only through J5.

**Receive attenuator** is 0–14 dB in 2 dB steps. **Notch** and **Fan** are the
board's own; the fan is worth having on for any sustained transmitting.

Every control in this section — the connectors, the band, the relays, the
attenuator, the notch and the fan — applies to the board **immediately**, with
no Apply and no restart. Only *Connected by* and the serial port rebuild the
session, because which cable the board is on is settled when it is opened. Each
accepted transaction is logged in full (what the board was told, and that it
agreed), which is what to look at first if the front end answers but nothing
comes through.

> **Not verified against hardware.** No LimeSDR has been attached to this code.
> The wire-level facts come from LimeSuite's headers and source and from a
> measured struct-layout check against the installed library; what cannot be
> checked without a board is whether the streams behave as documented, how long
> a LimeRFE band change really takes, and whether the LimeRFE's port rules match
> its datasheet in every case. **Copy diagnostic report** on this tab is the
> thing to send: it dumps every library call this session made — what was asked
> for and what LimeSuite said — with the LimeRFE's own transactions beside it,
> on either of its cables. `cargo run -p sdroxide-lime --example probe` does the
> radio half from a terminal.
>
> The **console log** is the other half, and it is where an over is described:
> start sdroxide from a terminal to see it. `RUST_LOG=info sdroxide` is enough
> for the transmit and LimeRFE lines; `RUST_LOG=sdroxide_lime=debug,sdroxide_limerfe=debug,info`
> adds every retune. On Windows, run `sdroxide.exe` from `cmd` or PowerShell
> rather than from Explorer, or the console goes nowhere.
>
> See "LimeSDR and LimeRFE permissions" in the README for the Linux udev rule —
> the LimeSDR itself needs nothing from this project, because LimeSuite ships
> its own rules.

#### 6.2.18 HydraSDR RFOne (USB)

A HydraSDR RFOne, driven directly over USB by sdroxide's own pure-Rust driver.
No SoapySDR, no libusb and no libhydrasdr, so this interface is in every build
variant on every platform. 24 MHz to 1800 MHz, receive only.

**A fork of the Airspy R2, not a relative of it.** libhydrasdr still carries
libairspy's 2014 copyright header: vendor requests 0–26 line up number for
number, the gain curves are byte-for-byte identical, and the receiver is built
the same way — a real ADC whose wanted signal sits at a quarter of the sample
rate, with the host doing the downconversion.

It has its own interface all the same, because **the two drivers cannot drive
each other's hardware**. The RFOne takes an eight-byte tuning command where the
Airspy takes four, and a receiver programmed by the wrong one tunes somewhere
nobody asked for without saying so. sdroxide checks: pick the wrong interface
for either radio and you are told the name of the right one.

**Permissions.** Linux needs the packaged udev rule — see "HydraSDR RFOne
permissions" in the README. Windows wants WinUSB via Zadig or HydraSDR's own
package. macOS needs nothing.

**Receiver, and the shared USB id.** Rescan lists what is on the bus. Production
boards enumerate as `38af:0001`; the prototypes came up on `1d50:60a1`, which is
the **Airspy R2 and Mini's own pair**. sdroxide separates them twice — by the
USB descriptors during the scan, which opens nothing, and by the firmware
version string after opening, which is the check HydraSDR's own library makes.
A board on the legacy id is marked as such in the list. The serial is matched on
its suffix, so the last eight digits are enough; the `HYDRASDR SN:` prefix the
descriptor carries may be left on or taken off.

**Sample rate, and the four the receiver will not admit to.** Seven rates: 12,
10, 8, 6, 5, 4.096 and 2.5 Msps. The receiver *reports* three of them — 10, 5
and 2.5 — and says nothing about the other four, which live in a second table in
its firmware and are reached by naming the ADC rate directly. The menu marks
which is which. If a particular firmware turns out not to carry an alternate it
answers with a refusal, and sdroxide falls back to the nearest listed rate and
says so on the status line rather than leaving the span quietly wrong.

Underneath, the receiver runs at **twice** the rate shown, for the same reason
as the Airspy R2 above: its ADC is real rather than complex, and sdroxide makes
complex baseband from it on the host with a quarter-rate translate and a
half-band decimator. The same two consequences follow — the receiver's own DC
offset lands at the **edge** of the span rather than its centre, and image
rejection is full across the inner 80 % of the span and progressively less at
the edges.

Changing the rate reopens the receiver: the rate moves the tuner's IF and the
clock dividers together, so it cannot be changed under a running stream.

**RF input.** The RFOne brings out three sockets, and this is where you pick
between them:

| Socket | Notes |
| --- | --- |
| **ANT** | The antenna SMA. The only one with a bias tee behind it. |
| **CABLE1** | A plain input. |
| **CABLE2** | A plain input. |

The bias-tee switch is greyed out on the two cable ports, and moving to one
turns it off. That is the hardware's arrangement, not a caution: the DC is on
the antenna port alone, so a switch that stayed on elsewhere would be claiming
power that is not there.

**Gain is a step along a curve, not three sliders.** The R828D has an LNA, a
mixer and a VGA, and setting them independently is a good way to build a
receiver that either overloads or hisses. Two curated curves run all three
together — the same two the Airspy R2 publishes, and the same numbers:

| Curve | Use |
| --- | --- |
| **Linearity** | Least intermodulation for a given sensitivity. The right default on an antenna with broadcast stations nearby. |
| **Sensitivity** | More gain for weak signals, less overload margin. |

The **Gain** slider is a step from 0 (quiet) to 21 along whichever curve is
selected. It is not a dB figure — how much a step is worth depends on the curve
and the band.

**Tuner AGC.** The tuner has its own loops for the LNA and the mixer. They are
off by default, and for a reason: with one running, the gain slider no longer
sets the stage that loop owns — the loop overwrites it a moment later. Use one
or the other, not both.

**12-bit packing.** On by default, and worth leaving on. The receiver can pack
its 12-bit samples three-to-a-word instead of padding each to 16 bits, which is
a third less USB traffic — and this is a USB 2.0 device carrying up to 36 MB/s
packed against 48 unpacked at the top rate. Firmware too old to have the request
streams unpacked and sdroxide says so. Applies on reconnect, because it changes
how every transfer is decoded.

**Bias tee.** DC on the antenna port for an active antenna or preamp. Off by
default, and only available on **ANT**.

**DC removal.** On by default. Turn it off to see raw hardware output, which is
the quick way to tell a driver problem from a DSP one — but see above for where
the spur goes when you do.

> **Not yet verified against real hardware.** If it misbehaves, the Radio tab's
> **Copy diagnostic report** button records every command exchanged with the
> receiver, which firmware and which board answered, the sample-rate arithmetic
> (which is where a span that is half or double what it should be would show, and
> which of the two rate tables a rate came from), and the first samples both as
> raw 12-bit values and decoded as I/Q pairs.
> `cargo run -p sdroxide-hydrasdr --example probe` does the same from a terminal.

#### 6.2.19 KiwiSDR / Web-888 (network receivers)

A **KiwiSDR**, or the Web-888 board its listing calls a KiwiSDR 2 — the ~870
0–30 MHz receivers published on `rx.kiwisdr.com`, and any private one running
the same firmware. Receive only.

Give it an address and press **Apply / reconnect**. The port defaults to 8073,
but a receiver reached through the project's own proxy — at a
`something.proxy.kiwisdr.com` address, which is nearly half the public ones —
answers on **80** instead, so give the port explicitly.

- **Password** is the receiver's *user* password where its operator set one.
  Blank on almost every public receiver, and not the admin password.
- **Announce as** is the name the receiver's owner and its other listeners see.
  Blank means your station callsign; identifying is what the network expects.
- **Band view** asks for the receiver's own waterfall as well as its I/Q, for
  the full-band strip. Worth having — without it the only band view is the
  ~12 kHz the I/Q covers, which is not enough to tune by — and it costs about
  20 kB/s against the I/Q's 44.
- **Band view speed** is how often the receiver sends a row, 1 to 4. The only
  setting here that changes what the link costs while it is running.
- **Band view span** is how much band that waterfall covers: the whole 0–30 MHz
  at the left of the slider, halving with each step to the right. It is really a
  *resolution* control, because the receiver sends 1024 bins however wide the
  window is — the whole band is 29 kHz to a bin, which is a band map rather than
  a picture of anything, while 469 kHz is 458 Hz to a bin and shows the
  individual stations in a broadcast band. Zoomed in, the window follows your
  dial, and the panadapter below may be zoomed out to fill it. It costs nothing
  extra on the link: the same 1024 numbers either way.

  The whole band is the default and is what makes the strip a thing to *tune*
  by — you can see where the signals are before you go there. Narrow it when you
  are working one band and want to watch it properly.
- **Receiver AGC** is the receiver's own, on the far side of the link and ahead
  of the I/Q. On by default, which is unlike every other interface here; see
  [15.21](Section-15-21-public-sdrs-on-the-internet-kiwisdr-web-888-spyserver#1521-public-sdrs-on-the-internet-kiwisdr--web-888-spyserver) for the
  measurement behind that and for what it means for the S-meter.

**Test connection** reads the receiver's status page over HTTP — it does not
open a session, so it takes none of the receiver's channels — and says what it
is, what it covers, how many channels are free, and whether its operator allows
connections from apps other than a browser at all.

To find a receiver rather than type one in, use **PUBLIC SDR** in the System box:
[15.21](Section-15-21-public-sdrs-on-the-internet-kiwisdr-web-888-spyserver#1521-public-sdrs-on-the-internet-kiwisdr--web-888-spyserver).

#### 6.2.20 RigExpert Fobos SDR (USB)

A **Fobos SDR**, driven through RigExpert's own **libfobos**. Receive only.

**The library is found at runtime, not linked.** libfobos is LGPL-2.1 and open
source ([github.com/rigexpert/libfobos](https://github.com/rigexpert/libfobos)),
but sdroxide loads it the same way it loads the SDRplay API and LimeSuite —
by name, when you open the interface. The reason is build portability rather
than licensing: this interface is in every build variant on every platform,
nobody needs libfobos installed to compile sdroxide, and a machine without it
simply lists no receivers and says what to install. Build and install it from
that repository, then press **Rescan**.

**Receiver.** Rescan lists what is on the bus; the list is built from
`fobos_rx_list_devices`, which opens nothing, so it is safe to press while
receiving. Receivers are named by serial, and leaving the picker on *first one
found* is right for a one-radio shack.

**Input: three genuinely different radios in one box.** The **RF** port goes
through the tuner — a mixer, an LNA and a VGA — and covers roughly
25 MHz–5.4 GHz. **HF1** and **HF2** bypass the tuner entirely for direct
sampling. **HF1 + HF2** runs both at once and combines them.

That split matters more than a socket choice usually does, because the HF ports
have **no local oscillator at all**. The receiver hands back two independent
*real* ADC channels — HF1 in one, HF2 in the other — and sdroxide makes complex
baseband from them itself, with the same wideband channelizer the RX-888 uses
for the identical problem. Two consequences follow:

- **Tuning on HF1/HF2 is pure software.** Nothing is commanded at the radio when
  you move the dial; the downconverter moves instead.
- **The LNA and VGA sliders do nothing there.** The front end they belong to is
  powered down while direct sampling runs. The panel greys them out and the
  status line says so, rather than leaving two controls that look live and are
  not.

Changing the input reopens the receiver: RF and the HF ports are different
hardware paths, and the HF ports build their downconverter at open time.

**Sample rate, and why it decides how low you can tune.** On **RF** this is the
ADC's own I/Q rate, picked from the list the receiver reports. Below about
8 Msps the hardware snaps the request up to 8 Msps whatever you asked for; the
rate it actually landed on is what sdroxide reports and works from, so the span
on screen stays honest.

On the **HF** ports the figure is a *target* for the software downconverter,
which lands on the nearest power-of-two bin count — so the achieved rate can
differ from the one you picked, and again the achieved one is what is reported.
The number matters for a second reason: the downconverter selects a band out of
a real spectrum, so **it can never centre closer to DC than half its own output
rate**. At 2.5 Msps that floor is 1.25 MHz, which puts the entire AM/mediumwave
broadcast band out of reach. The default is **625 kHz** for exactly that reason
— a floor of 312.5 kHz, below every mediumwave channel.

Ask for a dial below the current floor and sdroxide does *not* quietly receive
something else and label it with the frequency you asked for: the log says the
request was below the floor, and the frequency the receiver really landed on is
reported back so the panadapter's own scale agrees with the spectrum under it.
A wider view means a higher floor, so if you want both, change the rate rather
than fighting the dial.

Changing the rate reopens the receiver, like the input.

**HF1 + HF2: cancelling a noise source, or combining two aerials.** Selecting
this input runs both real channels and puts them through the same adaptive
filter the RSPduo's second tuner and the LimeSDR's second receive chain use.
*Cancel* is the DSP form of a noise-cancelling phaser: it finds the gain, phase
and delay that make a local noise source line up on both aerials and subtracts
it. *Combine* is diversity reception: it adds the two in the phase that
reinforces and weights each by how well it hears, which fills in HF fades. The
filter is multi-tap, so a null holds across the span rather than at one
frequency.

Mode, adaptation rate and **HOLD** are on the main window's DIV strip, where you
can reach them while listening; **Diversity taps** is on this tab, with a note
of what the length costs. **RESTART** zeroes the filter and lets it find the
null again — it also releases HOLD, because a filter zeroed and left held is
parked at zero and stops cancelling anything, which looks exactly like Combine
mode and says nothing about why.

Both channels come off **one ADC on one clock**, so unlike two independent
tuners the phase between them is reproducible across a restart.

**Clock source.** *External reference* switches the receiver to an external
clock; it applies immediately, without a reopen.

**What has been verified.** All three inputs were checked against a real Fobos
SDR by the contributor who wrote the backend, including 38.6 dB of measured
cancellation on real aerials. Two ADC rates turned out to be unusable for
*streaming* on that unit even though the receiver accepts them — 40 Msps never
streams at all, and 50 Msps streams but distorts audibly — and the rate
selection steers around both. The cost is a practical ceiling around 10 MHz for
the widest HF views; wider targets need a faster ADC than the safe rates
provide.

#### 6.2.21 USB audio radio (sound card only)

For a radio sdroxide cannot control at all — a handheld, a walkie, a USB
dongle rig — but can hear and talk through. Nothing is commanded: no
frequency, no mode, no PTT. There are two sound cards and the radio's own VOX.

**Receive (radio → PC)** is the card the radio's headphone or speaker socket
feeds, and **Transmit (PC → radio mic)** is the card whose output goes into
the radio's mic socket. Pick both by name; the lists are the cards on the
machine the radio is plugged into and appear once that machine has answered.
Left on the system default, either one is almost never the radio — it is the
computer's own headset or speakers — and the log says so when the radio opens.
**Apply / reconnect** reopens the radio on the cards chosen, handing the old
ones back first, so the same card can be picked again or moved to a CAT rig
without a restart.

**The dial is a label.** The radio sits wherever its own knob is, and sdroxide
has no way to read or move it. Type the frequency the radio is on into the dial
anyway: it is what the log, the spots and the transmit lockout go by. Received
audio is already demodulated by the radio, so the panadapter shows a few
kilohertz of audio around the dial rather than a view of the band, and the
digital modes decode from it as they do on a CAT rig's demod audio.

**Transmit is audio into the mic socket, and VOX does the keying.** Turn VOX on
at the radio, and set its mic gain so the audio arriving from the computer
does not overdrive it. Speech, digital-mode tones and CW (sent as keyed audio
tones, MCW) all go out the same way. Two consequences of a radio that keys on
whatever it hears:

- **Anything else played to the transmit card keys the radio too** — a system
  notification sound, a browser tab, another program's audio. Give the radio a
  card of its own, and keep it out of the operating system's choice of default
  output.
- **The transmit lockout still applies, to the frequency typed in the dial.**
  With `tx_ham_only` set (the default) sdroxide refuses to key outside the
  amateur bands, and a licence-free radio — PMR446, FRS, CB — is outside them.
  See [§12](Section-12-command-line-reference#12-command-line-reference) for `--oob-tx`, which lifts the lockout
  for one run, and check that you are licensed for what you are about to do.

There is no S-meter reading, SWR or power readback: the radio has nothing to
report them on. If the capture card drops audio because the machine is not
emptying it fast enough, the log says how much was lost.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

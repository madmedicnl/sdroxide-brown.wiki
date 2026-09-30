# 6.11 T/R switch: protecting the receiver on transmit

An SDR sharing an antenna system with a transmitter has to be disconnected 
before the transmit RF appears. A receiver that is fine on a microvolt does not survive
a hundred watts of it.

The usual answer is a relay: a coax relay that disconnects the SDR and grounds
its input, an outboard T/R switch, or the receive-antenna port on an amplifier.
This tab drives one — and sequences an amplifier or a second relay with it — so
the contacts always close *before* your transmitter comes up and open *after* it
has stopped.

Read [6.11.5](Section-6-11-tr-switch-protecting-the-receiver-on-transmit#6115-what-this-cannot-do) before relying on this feature.

#### 6.11.1 What it can drive

| Hardware | What it is |
| --- | --- |
| **USB relay board (serial)** | The cheap boards sold everywhere: **LCUS-1/2/4/8** (a CH340 in front of a microcontroller), **KMtronic**, and **Numato Lab**. They appear as a serial port; pick the port and the make. |
| **Serial RTS/DTR line** | A contact closure on any USB-serial adapter, a DigiRig, or a home-made opto-isolator. What every outboard sequencer with a PTT input wants — W6PQL, DX Engineering, Array Solutions. Contact 1 is RTS, contact 2 is DTR. |
| **USB relay board (HID)** | The "free-driver USB control switch" family, sold under MagiDeal and a dozen other names, 1 to 8 channels. No driver on any platform. |
| **CM108/CM119 sound-card GPIO** | The pins on a cheap USB "rig interface" — DRA boards, the RB-USB RIM, the AIOC. Pin 3, the one every design brings out. The audio the card is carrying for your radio is on a different interface and is not disturbed. |
| **Linux GPIO line** | A Raspberry Pi header, or any board with a `/dev/gpiochip*`. |
| **External command** | Runs a program on key-down and another on key-up. For everything with a command-line tool and no protocol worth building in: Denkovi's boards, microHAM, `usbrelay`, a script of your own. |

On Linux the two USB kinds need permissions the distribution does not grant.
Install the packaged rule and replug:

```
sudo cp packaging/linux/60-sdroxide-relay.rules /usr/lib/udev/rules.d/
sudo udevadm control --reload
```

Serial relay boards need nothing from that file — they are serial ports, so add
yourself to `dialout` as you would for a CAT cable.

Every packaged rule — this one and every receiver's — grants access two ways: an
ACL for whoever is logged in at the seat (`TAG+="uaccess"`), and a group for
everyone else. The ACL grants nothing where there is no seat to be logged in at
— WSL2, a headless machine over ssh, a container, or sdroxide running as a
systemd service — and the device stays root-owned with nothing on screen saying
why. In that case join the group the rule names (`plugdev` for USB receivers and
HID relay boards, `gpio` for GPIO lines, `dialout` for serial), then log out and
back in:

```
sudo groupadd -f plugdev && sudo usermod -aG plugdev $USER
```


#### 6.11.2 Contacts and the sequencer

Each row in the **Contacts** table is one switched contact:

- **No.** — which contact on the board, numbered as its silkscreen numbers them,
  from 1.
- **GPIO** — shown only for a Linux GPIO line: the line's offset on the chip,
  which on a Raspberry Pi is the BCM number and not the physical pin number.
- **Name** — yours. It appears in the status line and the log, so "IC-7300
  antenna" beats "channel 1".
- **Job** — grounding the SDR antenna, keying an amplifier or T/R relay,
  auxiliary, or a band decoder ([6.11.7](Section-6-11-tr-switch-protecting-the-receiver-on-transmit#6117-band-decoder-outputs)). For the
  first three it only chooses the default timings and what the log calls it; a
  band decoder follows the band table as well as the over.
- **TX closes** — whether *transmitting* energises the coil. This is a wiring
  decision, not a preference; see [6.11.4](Section-6-11-tr-switch-protecting-the-receiver-on-transmit#6114-wire-it-so-that-a-dead-relay-is-the-safe-one).
- **Lead** — how long before RF the contact closes.
- **Hold** — how long after RF stops it opens. Zero is a real answer, and the
  right one for an amplifier's key line.
- **TEST** — closes that contact for half a second so you can hear the relay and
  check the wiring with the transmitter cold. Refused while anything is on the
  air.

**The order is the timings.** There is no ordering column because there does not
need to be one: at key-down every contact closes at *its own lead before the RF*,
so the longest lead goes first; at key-up every contact opens at its own hold
after the RF, so the shortest hold goes first. Give the antenna relay the longer
lead and the longer hold and the amplifier the shorter of each, and you have a
sequencer:

```
  antenna relay   ────────█████████████████████████████──────
  amplifier key   ─────────────█████████████████──────────────
  RF              ──────────────████████████████─────────────
                        ↑     ↑                ↑     ↑
                   antenna  amp key         amp off  antenna
                   throws                            returns
```

The panel spells the resulting sequence out in one line under the table, so you
can see what you have bought without working it out.

Choosing a **Job** fills both in with numbers that sequence correctly: 10 ms and
20 ms for the antenna, 5 ms and 0 for an amplifier. A small coax relay throws in
5 to 15 ms. Longer than it needs to be costs you something real: transmit
*waits* for the longest lead, so a large value is an audible gap at the end of
the receive audio and a delay between your thumb and your own transmitter.
Anything over 250 ms is ignored. The hold is free by comparison — letting the
antenna back a moment late costs nothing, and letting it back early costs a
front end — so when in doubt, lengthen the hold rather than the lead.

**If it will not answer** decides what happens when the hardware stops
responding. *Refuse to transmit* is the default, and it behaves like the SWR
guard: the over is refused with a notice rather than sent into an unprotected
receiver. *Transmit anyway, warn* is for a station running a few watts into a
preamp bypass, where a loose USB cable ending a contest is the worse outcome.

#### 6.11.3 The transmit sense input

When you key a transceiver *at the radio* — its own microphone button, a foot
switch, VOX, or its keyer — sdroxide does not know until it next asks over CAT.
That question rides the meter poll, so the answer arrives a few hundred
milliseconds into the over, and the relay throws then.

The fix is a wire. Bring the rig's SEND / PTT / accessory key line, through an
opto-isolator, into a handshake input on the same serial port that drives the
relay, and set **Line** to CTS, DSR or DCD. sdroxide watches it every five
milliseconds, so the over is seen almost at once — and not only by the relay:
the meter switches to transmit, and the interlock that stops sdroxide keying on
top of you starts working, at the same speed.

Most opto-isolated interfaces pull the line *down* when the rig keys, so leave
**Transmitting is a high line** off unless yours does the opposite. On a station
with more than one radio, **Belongs to radio** says which tab the sensed
transceiver is.

#### 6.11.4 Wire it so that a dead relay is the safe one

This is the only fail-safe that survives sdroxide not running, the USB cable
being pulled, or the computer being off — and no setting can substitute for it.

Choose **TX closes** so that the **de-energised** contact is the state you want
when nothing is running:

- **De-energised = SDR grounded.** Protective. The coil is held energised the
  whole time you are receiving, and a dead relay leaves the SDR deaf — annoying,
  and safe.
- **De-energised = SDR connected.** Convenient. A dead relay plus one
  transmission is a dead front end.

With a real amplifier behind it, take the first.

#### 6.11.5 What this cannot do

It cannot protect from transmissions initiated at the radio itself.

Keying from sdroxide is the arrangement this was designed for: the contacts lead
the RF by construction, because the transmit path waits for them. Set your rig's
PTT method on the **Radio** tab and press PTT here rather than on the microphone,
and the guarantee holds every time.

A transmission initiated at the radio is different. Without the sense input above,
sdroxide learns of it a few hundred milliseconds late; with the sense input, in a
few milliseconds — but even then the relay itself still has to throw, *after* the
RF has started. No program on a computer can make that zero.

For a receiver genuinely worth protecting, use an **RF-sensed hardware T/R
switch** as well. It costs a fraction of the SDR and it does not depend on a
computer being awake. What this tab gives you is sequencing, an amplifier
interlock, and protection on every over sdroxide keys — which on a digital-modes
or remote station is all of them.

An HPSDR operator already has a hardware-timed version of the same thing in the
J16 open-collector outputs; see [6.2.3](Section-6-2-radio-choosing-and-configuring-the-rig#623-hpsdr-network-radios).

#### 6.11.6 If it does not click

- **The device is not in the list.** On Linux, install the udev rule above and
  replug. `cargo run -p sdroxide-relay --example relay -- --list --all` prints
  every HID device the machine can see, which separates "not permitted" from
  "not recognised".
- **A CM108 card that is listed and does nothing.** Several clones carry a
  genuine C-Media id and ignore the GPIO report entirely. Nothing but listening
  for the click tells them apart.
- **The relay clicks and nothing switches.** The board's contacts are the other
  way round: change **TX closes**, and re-read
  [6.11.4](Section-6-11-tr-switch-protecting-the-receiver-on-transmit#6114-wire-it-so-that-a-dead-relay-is-the-safe-one) before you settle
  on which way.
- **A Numato board operating the wrong relay.** It numbers relays from zero on
  the wire; sdroxide converts, so use the number on the silkscreen.
- **Reporting a fault.** Settings → Radio → the diagnostic report includes what
  the switch was told and what it answered. On these boards there is no other
  record of anything, anywhere.

#### 6.11.7 Band decoder outputs

A contact's **Job** can be **Band decoder (filter / transverter)** instead of
grounding the antenna or keying an amplifier — for a station with per-band
external hardware in front of the radio: a bank of band-pass filters on
receive, low-pass filters on transmit, or a transverter selector, on a
PlutoSDR, a LibreSDR, or anything else that has no band-aware output of its
own (issue #442). The same idea as an HPSDR board's open-collector band code
([6.2.3](Section-6-2-radio-choosing-and-configuring-the-rig#623-hpsdr-network-radios)), generalised to whatever this relay
hardware actually is — a USB relay board (serial or HID), a GPIO header, or the
two RTS/DTR lines. Not a CM108 pin or an external command: each of those is a
single on/off for every contact, so a band's RX word would key it for as long
as you were receiving there, and the settings refuse the combination.

A retune moves a band-decoder contact the instant the band changes. Keying
is different: going from a band's RX word to its TX word is an on-air edge
like any other, so a band-decoder contact has a **Lead** and a **Hold** of
its own and is sequenced exactly like the antenna relay and the amplifier —
a transmit-only low-pass filter is in circuit its lead before RF, and out
only its hold after. Its lead counts toward how long transmit waits. That is
true even of a contact whose RX and TX bits agree, because a split across
bands changes every one of them at key-down. It shares the same board as any
ordinary on-air-driven contact without disturbing them.

Once at least one contact has the role, a **Band decoder outputs** table
appears below the sequencer. One row per band, two control words each — RX
and TX — read the same way the HPSDR OC table is: bit 0 is contact 1, bit 1
contact 2, and so on up to contact 32. Give RX and TX the same value for a
filter that does not care which way the RF is going; give them different ones
for a receive-only preamp bypass or a transmit-only LPF bank that must not be
in circuit on receive. A band left at `0x00` asserts nothing. The **Outputs
asserted** column names the contacts a word actually closes, so you never have
to work the bit pattern out by hand.

The RX word is the receive dial's band, on the primary radio — the bank
belongs to the station. The TX word is the transmit dial's band of whichever
radio keyed, so on a multi-radio station the filters follow the radio that is
actually transmitting, and a split operator's follow where the RF is going.
Retuning the transmitter *during* an over does not move a filter that is
carrying RF: the new band is taken after that over's hold, or at the next
key-down. Behind a
[transverter table](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig) that is the
true dial, the same one the HPSDR OC decoder follows: the filters, relays
and transverter this switches belong to the band on the air, not to the
intermediate frequency underneath it.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

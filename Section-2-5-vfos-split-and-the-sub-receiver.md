# 2.5 VFOs, split, and the sub-receiver

The **VFO** module has:

- **A / B** select buttons in the Frequency module (the active VFO is highlighted).
- Above them, the **⛓ link button**: the same **LINK** switch the radio's tab on
  the strip carries (see [§2.17](Section-2-17-running-more-than-one-radio#217-running-more-than-one-radio)), lit while
  sdroxide's link to the radio is open. It is on the main window so that a
  *single*-radio session — which has no tab strip — can still put its radio down
  and pick it back up. On the compact layouts, where the frequency box has no
  room to stack it, it is the first thing in the **VFO** menu instead, labelled
  in words. It is not the radio's power switch: that is **PWR**
  ([§2.7](Section-2-7-receiver-controls#27-receiver-controls)).
- **Swap VFOs** — exchange A and B.
- **Copy A to B** — copy the active VFO to the other.
- **SPLIT** — transmit on one VFO and receive on the other.
- **SUB** — enable a second receiver, routed to the right ear.

**Each VFO keeps its own mode**, its own filter width, and its own antenna. A
VFO is a whole listening position rather than just a number — CW on A while B
sits on an SSB net is what the pair is for — so switching between them puts the
receiver into the mode that VFO was left in and back on the socket it was heard
on, exactly as the A/B button on a transceiver does. Swap and Copy A to B move
all of it along with the frequency: after a swap each VFO holds what the other
one had, and after a copy B is A in every respect.

The antenna is remembered per band as well
([6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig)), and the two memories divide
the work by what you have just done. **An A/B press that stays inside one band
keeps each VFO's socket** — Antenna A on a broadcast station and Antenna B on
the amateur allocation below it is one band and two sockets, which the band
memory alone cannot express. **Crossing a band edge recalls the band's socket
instead**, whether you got there by the dial or by pressing A/B onto a VFO
parked on another band: which aerial hears 2 m is a fact about the station
rather than about a VFO. Choosing a socket by hand is what writes the band's
entry, so the band always holds your last explicit choice on it.

Both VFOs, the mode and socket each was left in, and which of the two was
selected are remembered per radio in `session.json`, so a station left listening
on B — or set up for split, with the other VFO on the DX's transmit frequency —
comes back the same way at the next start rather than with B collapsed onto A.
`--freq` and `--mode` still override the dial and the mode for a run, and they
apply to whichever VFO was active.

The sub-receiver tunes **independently of A/B**: swapping VFOs or turning the
dial leaves it where you parked it. Switching it on reveals a **SUB module** in
the top bar with everything it has of its own:

- **Frequency** — type it in MHz, or drag the field to tune in 10 Hz steps.
- **←DIAL** / **DIAL←** — send the sub to the main dial, or bring the main dial
  to whatever the sub has found.
- **Mode** and **Filter** — the sub demodulates independently of the main
  receiver, so you can listen to CW on one and SSB on the other. (Audio modes
  only: the digital modes decode on the main receiver.)
- **Vol** / **MUTE** — the sub's own level in the right ear.

On the panadapter the sub is drawn in **violet**, with the same passband wash,
draggable filter edges and tuning line the main receiver has, labelled `SUB`.
**Drag inside its passband** (or on its tuning line) to tune it — that drag moves
the sub instead of panning the view, so each receiver is tuned by dragging its
own filter area. Released mid-motion it coasts on like the main dial, stopping at
the edge of the receiver's span. **Shift+click** anywhere sends the sub straight
there.

Both receivers are tuned by DDCs on the same IQ stream, so the sub can reach
anything inside the receiver's span and nothing outside it. A band change that
moves the hardware out from under the sub re-parks it on the inactive VFO.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 2.18 Repeater operation (DUPLEX and TONE)

A repeater listens on one frequency and answers on another, so working one
means transmitting where you are *not* listening — and usually proving who you
are on the way in, with a sub-audible tone under the voice or a whistle at the
start of the over. Both live in the **DUPLEX** and **TONE** buttons in the
VFO/RIT module, beside split, RIT and XIT: the other three things that decide
where this station transmits relative to where it listens.

Everything here is per radio and is remembered across a restart, and a memory
channel stores the whole set-up with the frequency ([2.12](Section-2-12-memory-channels#212-memory-channels)).

#### The shift — DUPLEX

Press **DUPLEX** for the shift controls.

- **SIMPLEX / − / +** — which side of the dial to transmit on. The offset
  magnitude is kept when you go back to simplex, so switching a repeater off
  and on again does not cost the figure you set for it.
- **Offset** — how far, in kHz. Whole kilohertz for anything published; the
  field takes a shift to the hertz for a machine that needs one.
- **AUTO** — take the shift from the band plan as you tune. It only speaks
  inside a repeater *output* sub-band: everywhere else it leaves the radio
  simplex, so the calling channels stay simplex. Touching the direction or the
  offset by hand switches AUTO off, because otherwise the next turn of the dial
  would put it straight back.

Underneath, the popup shows the receive and transmit frequencies as they now
stand. The **DUPLEX** button lights amber whenever the two differ, and the
panadapter draws the transmit frequency the way it draws XIT — a marker line
and a labelled bracket when it is on screen, and just the label when it is
not, which on 70 cm (a 7.6 MHz shift in Region 1) it never is.

> **NOTE:** The built-in shifts are transcribed from published band plans and
> have not been checked against a repeater. They cover the sub-bands whose
> shift is settled across a whole region — 10 m, 6 m and 4 m in Region 1, 2 m
> and 70 cm in all three (in Regions 2 and 3 alike, outputs above 147 MHz take
> their inputs 600 kHz *up*), 1.25 m and 33 cm in Region 2, 23 cm — and say nothing
> anywhere else, deliberately: a missing entry leaves you simplex, which is
> obvious the moment nobody comes back, while a wrong one transmits confidently
> onto somebody else's channel. Set the region under
> **Settings → General** ([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)),
> and set the shift by hand wherever your local plan differs.

**On a CAT-controlled rig, sdroxide owns the shift.** These controls work by
moving the radio's dial for the length of the over — the same way RIT, XIT and
split do on a rig whose VFO is its whole frequency control — so the radio's own
duplex setting has to be off, or the two would be added together and the over
would go out a shift away from where you asked for it. sdroxide therefore puts
an Icom back to simplex whenever the dial moves — on HF once per band, and on
VHF and up every time the dial moves at all, including into the transmit
frequency at the start of an over.

That matters on a radio that puts a duplex setting back by itself. An IC-9700
remembers one per band, so switching to 70 cm or 23 cm recalls whatever that
band was last left on, normally DUP−; and the auto-repeater function fitted to
several regional versions arms on the *frequency*, so simply tuning from one
2 m channel to the next puts a shift back without ever crossing a band edge.
Set the shift here rather than on the radio; the radio's own DUP button will be
overridden the next time the dial moves.

#### The tone — TONE

Press **TONE** for what goes out under the voice, the 1750 Hz burst, and the
receive tone squelch — the three things a repeater directory's one line about
tones actually asks for.

- **OFF / CTCSS / DCS**, then the tone or the code. CTCSS is the 50-entry
  standard table; DCS is the 104 standard codes in either polarity
  (**NORMAL** / **INVERT**).
- **1750 Hz burst** — **EVERY OVER** opens each transmission with it, and
  **SEND** sends one now. Pressed while you are transmitting it plays over the
  microphone; pressed on receive it keys the transmitter, sends the burst and
  lets go again, which is what the burst button on a European mobile does. The
  length is next to it (100–2000 ms; 500 is a good default). It is also an
  action — **1750 Hz tone burst** — so it can go on a key, a mouse button, a
  MIDI pad or a footswitch ([6.4](Section-6-4-controls-keyboard-mouse-and-midi#64-controls-keyboard-mouse-and-midi)).
- **Receive tone squelch** — the same control as the tone button in the receiver
  module ([2.7](Section-2-7-receiver-controls#27-receiver-controls)), with a **MATCH TX** shortcut that arms
  on receive whatever this station transmits.

The sub-audible tone is sent on **NFM** only — it is a slice of an FM channel's
deviation budget and means nothing on a sideband — and the transmitted voice is
high-passed and trimmed while it is on, so an over with a tone under it occupies
the same channel width as one without. The settings can be arranged in any mode;
they simply take effect when you are in FM.

> **NOTE:** On a radio that modulates its own audio — a CAT rig fed through its
> microphone or data input, or a TCI rig — a sub-audible tone has to survive
> that input's own high-pass filter, and most microphone inputs are built to
> keep exactly this sort of thing out. sdroxide sends it regardless, because
> where the input passes it (a data or line input, or a rig fed at baseband) it
> works. If the repeater will not open, use the rig's own CTCSS encoder, set at
> the radio. The 1750 Hz burst is in-band and passes either way.

> **NOTE:** DCS is a data stream rather than a tone, and the bit order it is
> encoded with here is transcribed from the standard rather than measured
> against a repeater — the same ambiguity that stops the *decoder* naming which
> of the 104 codes a signal carries ([2.7](Section-2-7-receiver-controls#27-receiver-controls)). If a machine
> will not open on DCS, try the other polarity, and then CTCSS, which has no
> such ambiguity.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

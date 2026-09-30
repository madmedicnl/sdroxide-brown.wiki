# 2.14 CW: decoding and keyboard sending

Choose **CW** from the Band/Mode popup and the panadapter gains a **cursor** and
a panel underneath it. CW is not a digital mode — the tone stays audible, the
waterfall stays on the whole band, and nothing about the way you tune changes —
but a decoder reads what you are listening to, and a keyboard sends.

![The CW panel: decoded text above, what you are sending below](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/cw.jpg)

**The cursor is the frequency.** The cyan line on the waterfall marks the tone
being copied. It is also the tone you transmit on, because in CW those are the
same frequency: you answer a station where you heard it. Everything follows the
cursor together — the passband moves with it, so what is decoded is always what
is audible.

- **Click a signal on the waterfall** to bring it to the cursor. This tunes the
  dial so the signal lands at your pitch, which is what you want and what a bare
  click-to-tune does not do: the dial in CW sits a sidetone-pitch *below* what
  you hear, so tuning a signal onto the dial itself is the one place it is
  guaranteed to be inaudible.
- **−/+** in the panel header move the cursor 10 Hz at a time. This is your
  sidetone pitch, a personal preference; you will set it once.
- Clicking a **CW skimmer box** ([4](Section-4-skimmers#4-skimmers)) does the same thing, so a
  station spotted across the band is one click from being copied.
- **The MHz figure after the pitch is the frequency you are working** — the
  dial plus that pitch — and it is what to log and what to give on the air. The
  logbook's **+ NEW ENTRY** ([3.2.7](Section-3-2-ft8-ft4-and-ft2#327-logging-and-the-logbook)) fills itself
  in from the same figure, not from the dial.
- **QRG** in the panel header puts the big readout on that figure too. Left off
  — which is what every other radio does, and the default — the big readout at
  the top of the window is the dial, a sidetone-pitch *below* the signal, so
  with a 700 Hz pitch it reads 700 Hz low against the station you are copying;
  and the red tuning line sits at the *edge* of its own passband rather than in
  it. Switched on, the readout is the frequency being worked, the tuning line
  moves onto the signal where the passband is already centred, and the two
  numbers on screen agree. The Q-code is the one you would use to ask another
  operator the same question.

  Only the numbers move. The dial is still the dial: tuning, memories,
  band-edge checks and the frequency `rigctld` publishes
  ([6.9](Section-6-9-servers-letting-other-programs-drive-the-radio#69-servers-letting-other-programs-drive-the-radio)) all go on using
  it, so synchronising another radio over Hamlib still lands a sidetone away.
  And a click on the waterfall rounds to **Click-tune rounding**
  ([6.4.2](Section-6-4-controls-keyboard-mouse-and-midi#642-panadapter-mouse-and-mouse-buttons), 10 Hz by default) *before*
  the pitch is taken off, so a coarse step leaves the signal off the cursor by
  up to half of it — which was always true, and only shows now that the readout
  is claiming an exact number. The setting belongs to this screen and is
  remembered.
- **On a transceiver that keys its own transmitter, that same figure is what
  the radio's VFO reads.** It has to be: the rig makes the carrier itself, on
  its VFO, so leaving the VFO on sdroxide's zero-beat would answer every station
  a sidetone low. sdroxide puts the VFO on the contact and tunes the pitch out
  on its own side, so the two readouts differ by exactly your pitch and both are
  right. Radios that shift their own I.F. in CW instead — a K3 on
  `CONFIG:CW WGHT: VFO OFS`, a QMX sending I/Q — have already done that
  themselves and are left alone.

**What the header tells you.** A CW decoder cannot fail quietly the way a
framed digital mode does — fed noise, a naive one produces confident nonsense —
so the panel says how sure it is:

- The **lamp** is lit while the decoder is actually copying: its timing fit is
  good and holding steady from one look at the signal to the next. Unlit, it
  says "listening" and prints nothing at all, which is the correct output for an
  empty frequency.
- **WPM** is the speed read off the signal, not a setting. It is worth watching:
  a decoder locked at the right speed is a decoder you can trust.
- **dB** is the signal-to-noise in 500 Hz — the same bandwidth a signal report
  is quoted in, so it is directly comparable with what another operator would
  tell you.
- A **±Hz** figure appears when the signal is more than a few hertz off your
  cursor. The decoder tracks it (and keeps copying), but the passband does not
  follow, so nudge the cursor if it grows.
- **CLEAR RX** empties the copy window without disturbing anything else — the
  decoder carries on, and an over already going out is untouched.

**Sending.** Type in the lower box. Characters go out **as you type** rather
than a line at a time, and the ones already on the air turn **green** — so when
you pause you can watch the sending catch up.

- Typing keys the transmitter by itself; you do not have to press **TX** first.
- **TX** holds the key down between characters so nothing you type waits. It
  releases itself once there has been nothing left to send for as long as
  **IDLE** says — five seconds out of the box — so a transmitter is never left
  holding the frequency.
- **CALL CQ** loads and sends a CQ built from your callsign; **CLEAR** stops and
  drops whatever has not gone out.

**SEND ON RETURN** changes that bargain: nothing leaves the box until you press
**Return**, and then the whole line goes out in one piece. Type at your own
pace, correct what you like, and commit it when it reads right. The line break
is keyed as a word space; Shift+Return breaks a line without sending it; and
**TX** commits the box the same way if you would rather press it than reach for
Return. Transmit then releases **as soon as the line has gone out**, rather than
after the **IDLE** hang above — that hang is there to bridge the gaps between
typed characters, and there are none to bridge when the line was composed before
it was sent. The setting is shared with the keyboard modes
([3.3](Section-3-3-psk31-and-rtty#33-psk31-and-rtty)).

**Message buttons — your own text, one press.** Under the sending controls is a
row of buttons you write yourself: a contest exchange, a reply with your name
and QTH, `TNX 73 GL`, the standard calls — whatever the session needs. Press
**MSG** to open the editor window and fill in as many as ten rows; each has a short
**button** label (what the chip says) and the **sends** text (what goes on the
air). Leave the label empty and the chip names itself from the first few
characters of the text.

- One press sends the whole message in one piece, exactly as **SEND ON RETURN**
  does for a typed line — which is the point of them on a transceiver that keys
  itself from text: one hand-off to the rig's keyer instead of one per word.
- **F1–F9** press the first nine, so long as nothing on screen has the keyboard
  — no caret in the transmit box, no field being typed into anywhere else. That
  exclusion is deliberate: an operator part-way through a callsign has a key down
  in a text field, and a function key firing a message from under them would put
  the wrong thing on the air. Click somewhere outside the box first, or use the
  buttons.
- `{MYCALL}` and `{MYGRID}` are filled in as the message goes out — the same
  placeholders the FT8 message templates take — so one row keeps working when
  the callsign in use changes. `{DX}` is not among them: CW here is a free-text
  keyboard mode with no sequencer holding the other station's callsign, so there
  would be nothing true to put in its place.
- The panel's **WPM** and Farnsworth settings apply to what a button sends,
  because it goes out through the same keyer as everything else.
- The buttons belong to the station rather than to the screen: they are saved
  with the rest of the digital-mode configuration, so they survive a restart,
  they reach a remote client with everything else, and Settings → General
  **EXPORT** carries them to another machine.
- The keyboard modes — PSK, RTTY, Olivia, THOR — have the same **MSG** row and
  editor, on a list of their own, so a CW abbreviation and a PSK sentence each
  stay where they belong ([3.3](Section-3-3-psk31-and-rtty#33-psk31-and-rtty)).

It is off by default, because sending as you type is how a CW operator sends:
the first letter of a callsign is on the air while the rest is still being
typed. Turn it on if you are keying a **transceiver's own keyer** — the usual
case for a CAT radio in CW ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)).
There, every hand-off to the rig is a transmit-receive cycle of its own, so a
line committed whole switches the relay once where typing it live switches it
once per word. Set the rig's **break-in delay** long enough to bridge the
characters as well, or it will drop out between them however the text arrives.

**Speed and spacing** are set from the buttons at the right of the header:

- **WPM** — your keying speed.
- **FW** — Farnsworth: send the characters at full speed and stretch only the
  gaps between them, so they are heard at the right rhythm but arrive slowly
  enough to write down. Choose the overall speed to stretch to, or Off.
- **LOCK** — decode at your own speed instead of reading the speed off the
  signal. Worth turning on for a signal too weak for the speed search to settle
  when you already know how fast the other station sends.
- **IDLE** — how long transmit is held after the last character, or after the
  straight key comes up, before the carrier drops: **Off** (drop at once)
  through 10 s, five seconds out of the box. The hang is what makes typing feel
  like sending and what a hand key rests on between elements, but five seconds
  is a long time to sit on a frequency that is otherwise quiet, so it is yours
  to set.
- **SIDETONE** — play the keyed tone through your own speakers as well as
  sending it. On out of the box. It matters most on **Sound card (MCW)**
  ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)), where the tone goes to
  the rig's sound card and nowhere else and you would otherwise send in
  silence. Turn it off where the rig's own monitor already does the job, or the
  two will double.
- **NEURAL / TIMING** — which decoder copies the receive window. **NEURAL** is
  DeepCW, the default: it reads several dB further down and copes with hand
  sending that a timing fit will not accept. **TIMING** reads the keying
  envelope and looks the elements up in the Morse table, which costs almost
  nothing — and is the only one that copies the **accented letters** ITU‑R
  M.1677‑1 lists (Ä, Å, Ç, È, É, Ñ, Ö, Ü). The neural model has no output class
  for them, so on **NEURAL** they simply do not appear. Sending them works
  either way: type `ä`, `ö`, `å` (or `æ`, `ø`, `à`, and the Polish and
  Esperanto letters that share their codes) and the keyer sends the code.

**The keyboard as a straight key.** **KEY**, beside **TX** in the sending row,
turns a key on your keyboard into a hand key: the carrier is on while you hold
it and off when you let go, and the timing is entirely yours — **WPM** and
Farnsworth do not apply. Switching it on drops whatever the keyer still had
queued, so a half-sent message never surfaces between your elements, and locks
the transmit box so a space cannot type into it.

**Which key.** The space bar, unless you say otherwise: it is the **CW straight
key** action in Settings → Controls ([6.4.1](Section-6-4-controls-keyboard-mouse-and-midi#641-keyboard)), so you can put it
on any key you like. A space bar's travel is long for keying, and a key with a
shorter throw is easier to send a decent fist on.

- The first press keys the transmitter; there is no need to press **TX**. Between
  elements the transmitter holds the frequency the way **TX** does, and releases
  itself once the key has been up for as long as **IDLE** says.
- **What you send is read back to you.** The characters your hand produces are
  decoded from the keying itself and printed where a typist sees their typed
  text, so the straight key is not sent blind. It is a separate decoder from the
  one copying the band — it follows *your* fist rather than the speed the
  receive decoder is tracking — and it prints a character as soon as the gap
  after it says the character has ended, rather than waiting to be sure. An
  element run with no letter in the Morse table prints as `�`. **CLEAR RX**
  empties it along with the receive window, and **CLEAR** in the sending row
  does the same while the key is on.
- The bound key is only the key while nothing on screen has the keyboard — a
  caret in any text field means you are typing — and only on the radio that
  holds the keyboard, so in a split view the key never reaches the radio beside
  it. While **KEY** is on, that key is also taken from the key bindings: a
  hold-to-talk bound to the same key ([6.4.1](Section-6-4-controls-keyboard-mouse-and-midi#641-keyboard)) does not key a
  carrier under your hand as well.
- **A key held down for 30 seconds is taken as a lost key-up** — a stuck key, a
  client that went away — rather than a hand: the carrier drops, transmit
  switches off, and a yellow **WATCHDOG** chip says why. Press the key again to
  carry on.
- Switching to another radio tab or another window lifts the key, and so does a
  remote client disconnecting. **KEY** itself stays on.
- A key-down the station refuses — outside a band you may transmit in, another
  radio already on the air — lifts the key and leaves **KEY** on, so the next
  press tries again.
- Changing mode switches **KEY** off.

It works wherever sdroxide makes the CW signal itself: an IQ radio, or a CAT
radio keyed as MCW audio. A CAT radio sending text through its own keyer has
nothing a hand key can drive: **KEY** is greyed out there, and says so on hover
along with the setting that changes it.

> **Transmitting** on an IQ radio (SoapySDR, HPSDR, TCI, SmartSDR) is the
> keyer building its own sideband signal. On a CAT radio the keyer transmits by
> the route the **CW keying** setting picks: text handed to the rig's own keyer
> with the rig in CW, or the keyed tone as audio (MCW) with the rig held on a
> sideband ([§6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)).

**A paddle on the radio.** Settings → **CW** chooses where the key comes from:
the keyboard's `CW straight key` binding, or a **USB paddle** — a keyer box that
reports its two contacts, with the app making the iambic timing. Pick the
device, the key type (**Straight**, **Iambic A** or **Iambic B**), the
**REVERSE** switch the paddle carries, and the keyer speed. With **KEY THE
TRANSMITTER** on, the CW panel's **KEY** arms the key and the paddle sends: it is
the same manual-key path the keyboard straight key uses, so the band lockout and
the 30 s watchdog apply unchanged. A rig that keys itself from text refuses
hand-keying by design — set Settings → Radio → **CW keying** to **Sound card
(MCW)** for a rig keyed by audio or VOX. With the transmitter off, the paddle
drives only the trainer's SEND drill and never keys anything. A **USB paddle**
pane is desktop Linux only.

**Learning Morse (the trainer).** The **TRAINER** chip in the CW panel opens a
learning tool, not a sending one: it plays Morse through
this computer's speakers only and **never keys the radio**, so it works on a
receive-only set and in SWL mode. **TRANSLATE** converts text to Morse and back
with the same ITU alphabet the decoder and keyer use — letters, digits,
punctuation and the common prosigns. **PRACTICE** plays a message at your own
pace, with the tone, the character speed and **Farnsworth** spacing: the letters
go out at full speed and the gaps are stretched, so a beginner hears the letter
as a whole before they can send it that fast. **LEARN** is the Koch drill — it
starts with two characters, plays each three times, and a run of ten correct
answers adds the next; the score and how far the set has unlocked are remembered
between sessions.

**Sending with a real paddle (SEND).** The fourth pane reads a paddle that is
plugged into the computer's USB — a keyer box that reports its two contacts
(often, to the computer, as the buttons of a mouse that does nothing else). Pick
it from the list, press **START KEY**, and key the character on the target:
**NEW** asks for another, **REVERSE** swaps dit and dah for the switch on the
paddle, and the tone and speed controls are the practice pane's. The keyer makes
clean dits and dahs from your two contacts — you choose the paddles and the
pauses — so a beginner's rhythm cannot turn a dah into a dit; this is where you
learn the characters before the timing.

While **START KEY** is on the paddle is taken exclusively, so its contacts
cannot also click in other windows; it is released when you stop, leave the
pane, or close the window. This pane is desktop Linux only: it reads the kernel
input layer directly, and the browser and the other systems have no equivalent.
It plays through this computer's speakers and **never keys the radio**.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

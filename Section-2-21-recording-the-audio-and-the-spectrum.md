# 2.21 Recording the audio and the spectrum

**REC**, in the receiver box beside MUTE, opens a small picker with the two
things that can be recorded — and they are different things, so either or both
may run:

- **MP3** — what you hear and what you send, described in the rest of this
  section.
- **I/Q WAV** — the raw spectrum the receiver is delivering, described under
  [Recording the spectrum](Section-2-21-recording-the-audio-and-the-spectrum#recording-the-spectrum) below.

The button lights while either is running and hovering it names the files. On a
narrow window the whole receiver box folds into the **RX** menu chip, and there
the same two rows are at the bottom of that menu, under **Record audio** and
**Record spectrum**, rather than behind a button of their own. It has
no keyboard shortcut by default, but
**Record on/off** is in the bindable action list, so it can be put on a key, a
mouse button or a MIDI pad ([6.4](Section-6-4-controls-keyboard-mouse-and-midi#64-controls-keyboard-mouse-and-midi)).

**What goes into it.** On receive, the audio at the end of the receive chain —
past the AGC, the noise blanker, the auto-notch and noise reduction — but taken
*before* the volume control and MUTE. Turning the AF down, muting the receiver,
or a spoken announcement ducking the speakers changes what you hear and nothing
about the file, and the sub receiver's own volume and mute are equally invisible
to it. What you were listening to is what gets archived, at the level the
receiver delivered it. The squelch is the one control that does reach the
recording: what a closed squelch silences is recorded as silence. Where a mode
replaces what you hear rather than filtering it — decoded FreeDV/RADE speech, or
a voice-keyer message you are monitoring — the recording follows the speaker.

On transmit, it takes the audio sdroxide sends: the microphone after mic gain
and the transmit EQ, with any CTCSS tone or 1750 Hz burst that goes under it; a
digital mode's burst; the CW keyer's sidetone; and, for a tune-up, a 1 kHz tone
at the tune level standing in for the unmodulated carrier — without which the
file would go quiet for the tune and drift out of step with real time, a little
further with every one. Receive is held out of the recording for the length of
the over, so a full-duplex radio hearing its own signal cannot land on top of
your voice. One kind of over leaves no trace: CW handed to the radio's own keyer
travels as text over the CAT link
([6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig)), and text has no audio to
record.

**The two channels.** The recording is stereo unless you ask otherwise, and
what is in the two channels depends on whether anything is running that needs
them apart:

- **A second receiver** (SUB), or a stereo broadcast (WFM or DRM), is using the
  right channel. The recording is then genuinely split — the main receiver in
  the left channel, the sub or the stereo difference in the right — and your own
  transmitted audio goes to the right channel alone, so the two ends of the QSO
  can be separated afterwards.
- **Nothing is using it** — the ordinary case, and always the case on a CAT radio with
  its audio on a sound card, which has one receiver and no sub. There is then
  nothing to keep apart, so both what you receive and what you send are written
  to both channels and the file plays centred instead of out of one ear.

**MONO**, beside MP3 in the picker, writes a single channel instead, with
receive and transmit taking turns on it: a smaller file, and the honest format
for a recording that is going to be played back in mono anyway.

Either way the layout is settled when the recording starts — which is why MONO
is greyed out while a recording runs. A file already being written keeps the channel
count it began with, so switching the sub receiver on, or a broadcast's stereo
pilot coming and going, cannot change it halfway through.

**Where it goes.** Recordings land in `<Music>/sdroxide/` (or
`~/.config/sdroxide-brown/recordings` on a platform with no music folder) — or wherever
**Settings → General → Recordings → CHOOSE…** points; **DEFAULT** puts it back.
The setting is a path on the machine the radio is attached to, so a remote client
sets it on the station rather than on its own laptop. Files are named for when
they started and what the radio was doing:

```
sdroxide_2026-08-23_14-32-05Z_14.074000MHz_USB.mp3
```

— the UTC date and time, then the dial frequency and mode at the moment you
pressed REC. Tuning or changing mode later does not rename the file. All radios
share the one folder, so the second and later radios of a multi-radio session
put their number in the name (`sdroxide_radio1_…`); recording is per radio, and
each tab has its own REC writing its own file.

The file is 48 kHz MP3 at 192 kbps, encoded on a thread of its own so that
neither the encoder nor the disk can interrupt the audio. If the disk does stall
for longer than the few seconds of slack in front of it, the recording takes a
clean gap rather than a stutter stitched out of whatever fitted.

Started from a remote or browser client, a recording is written on the machine
the radio is on — the server's music folder, not yours
([8](Section-8-remote-operation#8-remote-operation)). REC needs an audio output to tap: with none
configured it says so rather than recording silence. It stops by itself if the
audio output device is changed under it, and one still running when you quit is
closed properly, so there is never a half-written file to repair.

**Auto-record.** The **Auto-record** row of the picker follows the receiver's
squelch and gives each transmission its own file: a recording starts when the
squelch opens, and closes after the number of seconds of silence you pick —
**2 s**, **3 s**, **5 s**, **10 s**, or **off**. A monitoring session then
becomes one stamped file per transmission rather than a single file that grows
all afternoon through the gaps. It follows its own radio, so a monitor left on
a tab behind another keeps splitting its files while you are watching something
else. The squelch is what defines silence here, so
the chips are only offered when one is set; with the squelch wide open there is
nothing to follow and the row says so. It is a session setting like **Stop
after**, not a stored preference, and arming one clears the other — they are two
answers to when a recording ends. Turning **Auto-record** **off**, though, clears
neither: a **Stop after** timer you set and can watch counting down is left to
run, and a quick clip already asked for is left to finish. Choosing none of them
is not choosing the other. It needs a front end whose squelch the program
itself applies (an SDR); a CAT radio's squelch belongs to the radio and its
meters carry no passband level to follow, so the row says that rather than
arming a recorder that would never close. The REC chip shows the difference:
armed but waiting is a steady red outline, while a file actually being written
fills the chip red and the fill breathes.

**Quick clip.** The **Quick clip** row is for a short sample rather than a
session: press **30 s** or **1 min** and the recording starts by itself and
stops at the end of that span — small enough to attach to a reception report,
with no second press to stop it. Pressing the lit clip again starts the span
over. The **Stop after** row below is the other way to end a recording — **15**
through **90 min**, or **no stop**, with a countdown beside the chips — and a
clip, a timer and the **Auto-record** row are three answers to when a recording
ends, so arming any one clears the others. All are session settings, not stored
preferences.

#### Recording the spectrum

**I/Q WAV**, the second row of the REC picker, records the whole span the
receiver is delivering rather than the audio of one signal in it: a band you can
replay afterwards and tune around inside, decode differently, or hand to someone
else. Beside the button is what it costs at the current sample rate before you
start it, and the megabytes and minutes written once it is running.

The file is a stereo 32-bit float WAV — I in the left channel, Q in the right —
at the receiver's own sample rate, which is what **SDR#**, **SDRuno**,
**HDSDR**, **SDRangel** and GNU Radio all read. The centre frequency travels
both in the name and in the file's `auxi` chunk, because those are the two
places those programs look, so a capture opens tuned to where it was made:

```
SDRoxide_20260829_134507Z_14074000Hz_2400000sps_IQ.wav
```

It also plays back here, with nothing to type — `sdroxide --file <capture>`
takes the rate and the frequency out of the header. `--rate` and `--freq` still
win if you give them.

**It is large: eight bytes a sample.** At 2.4 Msps that is 19 MB a second, a
gigabyte a minute. A WAV's sizes are 32-bit and so stop at 4 GB — three and a
half minutes at that rate — so a capture that outgrows one is written as
**RF64** instead, which every program above opens. Nothing to choose: the file
is an ordinary WAV until it needs not to be.

A radio that hands over demodulated audio rather than I/Q — a transceiver on a
sound card — has no spectrum to record. Started from a remote or browser client
the capture is written on the machine the receiver is plugged into, for the
same reason the MP3 is, and rather more urgently: a gigabyte a minute is not
something to send over a link.

This is the same data `--record-iq` ([12](Section-12-command-line-reference#12-command-line-reference)) writes,
in a container other programs can open — `--record-iq` writes the bare samples
and starts with the program, which is what a headless capture wants.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

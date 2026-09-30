# 9.5 Phones and tablets

The control strip is eight boxes of a fixed width. On a desktop they sit in a
row; on a narrow screen they cannot shrink, only wrap, so the strip would eat
the screen and the widest boxes would still run off the side of it. Below about
1100 points wide the strip is replaced by menus, and below about 600 — or on
anything shorter than 440 points, which is a phone held sideways — by a compact
strip. **Settings → UI → Layout** ([6.3](Section-6-3-ui-display-preferences-and-voice-announcements#63-ui-display-preferences-and-voice-announcements)) forces a
particular one; **Auto** is the default and picks from the window.

The same rule applies to the native app, so dragging a desktop window narrow
gets the same treatment.

**On a tablet**, the frequency readout and the S-meter stay as they are — the
digits shrink a little in portrait so both fit one row — and the rest becomes a
row of menu buttons:

| Button | What it holds |
| --- | --- |
| **PTT** | Keys the transmitter. Hold it down to talk, or click it with a mouse to latch it on. |
| **RX** | Volume, front-end gain, AGC, squelch, the filter width and edges, NB, ANC, NR, BIN |
| **VFO** | A↔B, A→B, SPLIT, SUB, and the RIT/XIT offsets |
| **SUB** | The second receiver's frequency, mode, filter and level (only while it is running) |
| **TX** | TUNE, the voice keyer, and the drive, tune and mic levels |
| **DISP** | ☀ 3D, WIDE, FIT, CTR, the panadapter boxes (the spectrum and waterfall switches, peak hold, their speeds and the detail), the skimmers, and the VIEW options (waterfall floor/ceiling, FFT size and scroll direction) |
| **SYS** | LOG, SPOTS, AWARDS, BANDS, SAT, ISM, PUBLIC SDR, MAIL, MEM, SCAN, SETTINGS, HELP |

A menu stays open until you tap outside it or tap its button again — the top-bar
popups do not fade away on a touch screen the way they do under a mouse, because
there is no hovering pointer to hold them open.

**Tuning buttons.** Under the menu row is a full-width row of three:
**−**, the step, and **+**. Each press moves the dial by the step shown, and
tapping the step itself takes the next one — 10 Hz, 100 Hz, 500 Hz, 1, 2.5, 5,
9, 10 and 25 kHz, then round again. It is remembered between sessions.

**Settings → UI → First press snaps to the step** (off by default) tidies a dial
left anywhere: a press goes to the next multiple of the step *in the direction
pressed* — from 7 074 300 at a 1 kHz step, **+** goes to 7 075 000 and **−** to
7 074 000 — and every press after that moves by exactly the step. At a 9 kHz
step that is the medium-wave channel raster; at 1 kHz, the zeroes on a printed
channel list (issue #422).

This is the one thing a touched screen had no way to do (issue #380). A desktop
tunes three ways and a phone has none of them: there is no wheel, so scrolling a
digit on the readout is unreachable; tapping the panadapter lands where you
tapped, which is a gesture nobody makes twice when the next station is 3 kHz
away; and typing the whole frequency in to move one channel is data entry rather
than tuning. Stepping in round amounts is what working down a band actually is.

The row costs one button's height of waterfall, so it can be switched off:
**Settings → UI → Tuning buttons**. It is never drawn on a desktop, which has
the wheel and the readout's own per-digit scrolling.

**On a phone** the readout shrinks too, and the A/B selector and the other VFO's
frequency move into the **VFO** menu; a small `A` or `B` before the digits says
which one you are tuning. 

**PTT is press-and-hold on both**, and **a finger never latches it**: a latching
control an inch from a waterfall you pan with your thumb is one mis-tap away
from a transmitter left on. Lifting your finger always drops it, including when
the browser takes the touch away because you switched tabs.

A **mouse** gets the latch back, because a mouse is not the thing that rule
guards against — and these layouts are not only touch screens, since **Auto**
picks the tablet strip for any window under 1400 points wide and you can force
either one outright. Press and hold to talk, exactly as a finger does, or click
the button to leave it keyed; the next press lets go. Dragging off the button
before releasing cancels the latch, so an accidental press ends the over rather
than leaving it on the air.

#### The digital-mode panels

Every operating panel ([3](Section-3-digital-modes#3-digital-modes)) is two columns side by side — an
activity list and a working area, or a picture and a gallery. A tablet keeps
them that way. A phone cannot: the two want 180 and 220 points before either has
drawn anything, which is more than the screen, so it shows one at a time with a
row of buttons above them.

The panes, by mode:

| Mode | Buttons |
| --- | --- |
| FT8, FT4, FT2 | **DECODES** · **QSO** · WFALL |
| JS8 | **HEARD** · **CHAT** · WFALL |
| FSQ | **HEARD** · **TRAFFIC** · WFALL |
| SSTV, SSTV-FM, RIFP | **RECEIVE** · **SEND** · WFALL |
| Weather fax | **CHART** · **SAVED** · WFALL |
| RF Paint | **TEXT** · **IMAGE** · WFALL |
| PSK, RTTY, Olivia, THOR, Contestia, Hell, RADE | **PANEL** · WFALL |

**WFALL** is the waterfall, zoomed to the mode's sub-band and filling the
screen. It is a view of its own rather than a strip above the panel because a
third of a phone's height is not enough to work a mode *and* watch a band —
split that way, both were too small to use.

In FT8 and FT4 the count of stations decoded in the last slot sits at the right
of the button row, so it reads from all three views, and answering somebody from
the decode list switches to **QSO** by itself — you started an exchange, so the
panel shows you the exchange. In SSTV the live picture and the received gallery
stack one above the other instead of sharing the width.

**The FT8/FT4/FT2 world map** is gone on both compact layouts. It is the largest
thing in that column and the only part of it that is neither the state of the
contact nor a control that changes it, and on a tablet it was taking the room
the transmit buttons needed. The same stations are still on the panadapter and
in the [3D view](Section-7-solar-system-3d-view#7-solar-system-3d-view).

Touch gestures on the waterfall:

| Gesture | What it does |
| --- | --- |
| Drag | Pans the view and takes the dial with it, with the same flywheel coast as a mouse |
| Two-finger pinch | Zooms the span about the point between your fingers — there is no scroll wheel to do it with |
| Tap | Tunes to that frequency |
| Drag a passband edge | Sets the filter. The grab zone is wider than under a mouse, but never more than a third of the passband, so tapping inside a narrow CW filter still tunes. There is no Ctrl to hold on a touch screen, so the AM and FM modes always pair their edges here |

Buttons, sliders and entry fields are all drawn larger on a touched layout, so a
row of controls is a row of finger-sized targets rather than 22-point ones.

Remember that **audio needs a secure context**
([9.3](Section-9-3-audio-needs-a-secure-context#93-audio-needs-a-secure-context)): a phone opening the server over plain
HTTP on the LAN gets the waterfall and the controls but no sound at all.

#### Installing it to the home screen

In a browser tab, a third of a tablet's screen is address bar and toolbars, and
they never go away: the page deliberately does not scroll — a drag pans the
waterfall instead — so the browser never hides its own chrome the way it does on
an ordinary site.

Install it instead, and it launches with none of that:

| Browser | How |
| --- | --- |
| Samsung Internet, Chrome, Edge (Android) | menu → **Add page to Home screen** |
| Safari (iOS, iPadOS) | Share → **Add to Home Screen** |

Then **launch it from the new icon**, not from the browser — opening the same
address in a tab still shows the tab. On Android it is installed as a web app
and runs genuinely full screen, with no address bar and no status bar; on
Samsung DeX it behaves as an ordinary desktop window.

This needs the same **secure context** as audio
([9.3](Section-9-3-audio-needs-a-secure-context#93-audio-needs-a-secure-context)). Over plain HTTP on the LAN a browser
will offer a plain bookmark at best, so the two reasons to put the server behind
HTTPS — or to reach it over a tunnel, a VPN or Tailscale — are the same reason.

**The screen stays awake** while the client is in front. A receiver is watched
rather than read, and a tablet left alone blanks after half a minute; installed
full screen that takes the whole application away and puts a lock screen in
front of it. The client asks the browser to hold the screen on, gives that up
whenever you switch away — a client in the background has no business keeping
your screen lit — and asks again when you come back. A browser that does not
support it, or one told not to by battery saver or a device policy, simply
sleeps as it always did: this is a comfort, not a requirement, and nothing warns
you about it.

The home-screen icon is sdroxide's own, the same artwork the desktop
application and the packaged builds use.

---

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

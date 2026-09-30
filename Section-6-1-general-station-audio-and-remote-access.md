# 6.1 General: station, audio and remote access

![The General tab: callsign, grid square, the reception-report identity, and your own speakers and microphone](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-general.jpg)

At the top is **SDR Oxide Brown** and the version number this copy was built
from — the one to quote in a bug report, so there is no need to go looking for
the binary to ask it. **Brown** names which build this is: this fork's variant,
told apart at a glance from the upstream program, since the two install happily
side by side and read the same settings. It is a *variant* name, the way SDR++
Brown names that program's second build — it says "this build, not upstream"
without saying what is in it. It is also the window and taskbar title, and
`--version` on the command line prints it (with the `_brown` release suffix, e.g.
`SDR Oxide Brown 1.9.2_brown`).

The release **tags** carry the same suffix: `v1.9.2_brown` rather than upstream's
`v1.9.2`. The version the program *reports to other software* — the SSTV id, the
WSPR/PSK Reporter fields, the ADIF program id — is left as plain `1.9.2`, because
the suffix is for a person and a tag, not for anything a machine parses.

**Station** — your **Callsign** and **Grid square**. This is the identity the
whole program uses: FT8/FT4/FT2 exchanges, the SSTV image header, the logbook, the
DX cluster login, and FreeDV Reporter. The same pair is editable from the FT8 /
SSTV setup dialog; there is only one copy of it.

**IARU region** — which of the three ITU regions your station is in:

| | Where |
| --- | --- |
| **Region 1** | Europe, Africa, the Middle East, northern Asia |
| **Region 2** | The Americas |
| **Region 3** | Southern and eastern Asia, Australasia, the Pacific |

The amateur allocations are not the same in all three, so this one setting
decides every band plan sdroxide draws and enforces:

- **Band edges** — 70 cm is 430–440 MHz in Region 1, 420–450 in Region 2 and
  430–450 in Region 3, so 446 MHz is out of band in Europe and in band in the
  Americas. 40 m runs to 7.200 outside Region 2 and to 7.300 inside it; 80 m
  ends at 3.800, 4.000 or 3.900; 160 m starts at 1.810 in Region 1 and 1.800
  elsewhere; 6 m and 2 m are 2 MHz wider outside Region 1. **9 cm** is
  3400–3475 in Region 1 and 3300–3500 in the other two; **6 cm** starts at 5650
  everywhere and stops at 5850 in Region 1 against 5925 elsewhere. Three bands a
  region can simply not have, so where they are absent they get no band button
  and band stepping passes them by: **4 m** (70.000–70.500) is Region 1's alone,
  and **1.25 m** (220–225) and **33 cm** (902–928) are Region 2's. These
  edges are what the band buttons jump to, what `Band` a frequency reports as,
  and — with `tx_ham_only` set, which is the default — where transmit is
  refused.
- **11 m** (`M11`) is on the bar and is **not an amateur band.** 26.965–27.860
  covers the forty citizens'-band channels (the same grid under CEPT, the FCC
  and the ACMA) and reaches up into the UK's second 27.6 MHz block — widened
  so the 27.700 SSTV channel sits inside the band — and it is here because it
  is a band people work, busy in Europe and with its own digimode conventions on
  the ordinary channel grid: FT8 on
  **27.265** (ch 26), JS8 on **27.245** (ch 25), SSTV on **27.255** and
  **27.375** (ch 23 and 37), SSTV's wider calling channel on **27.700**, 1200-baud
  packet on **27.235** and **27.365**
  (ch 24 and 36). Those appear in the ⇵ frequency picker like any other
  convention, and pressing **11M** in a digital mode lands on the mode's
  channel. The exchange itself follows WSJT-CB — grid-less, one call at a time,
  with country flags on every decode; see
  [§3.2.8](Section-3-2-ft8-ft4-and-ft2#328-11-m-and-the-citizens-band-wsjt-cb). What does not follow is
  permission to transmit: with `tx_ham_only`
  set (the default) sdroxide refuses to key up there, because an amateur
  licence does not grant the citizens' band and this end cannot check what
  else you hold — the refusal names the band and says how to lift it. A
  contact there logs with an **empty ADIF band**, because ADIF's enumeration
  runs 12 m, 10 m, 8 m with nothing in between (issue #396).

  The frequencies **above the forty-channel grid** that circulate on the same
  lists — 27.500, 27.585, 27.635, 27.710 — are the freeband, which no
  administration grants, and sdroxide does not offer them as channels (the
  27.700 SSTV calling channel aside). They tune by hand like anything else —
  the widened band edges reach them — and a licence that does cover part of
  that range (the UK's second CB block starts at 27.60125) goes in
  `bandplan.json` and in your own saved frequencies.

  **11M/CB** — which channel plan the dial reads in, set on the General tab
  beside the IARU region and in the band/mode menu. Two licence-free services
  are carried: the **11 m citizens' band** and **PMR446** at 446 MHz. The world
  shares the 40-channel CEPT/FCC table (**EU**); Germany adds a high band for
  80 (**DE**); the UK's 27/81 channels sit at their own frequencies (**UK**);
  the US and Australia work the shared 40 in AM and SSB; **WORLD** (the
  default) is the 40 plus the high band, permissive about mode. **PMR** is the
  16 narrow-FM PMR446 channels of 446.0–446.2 MHz, **dPMR** the 32 dPMR446 FDMA
  channels of the same band. The plan picks the channels, the channel the band
  opens on, and the **`CH nn`** tag on the tuning line — it does **not** move
  the band's edges, so switching plans never changes what receives or
  transmits. It is a station setting (`cb_plan` in `config.toml`), so every
  radio and every client at the station agrees.

  > **The channel tag follows the dial, not the band.** Tune to any frequency
  > on one of the selected plan's channels — 27.245 on 11 m, 446.09375 in the
  > PMR plan — and the tuning line names it. PMR446 is a licence-free service
  > beside 11 m, not an amateur band, so it has no button of its own on the
  > band bar: reach it by tuning (or a memory), and it carries **no transmit
  > permission** here, exactly as 11 m does not.

  **Allow transmit on 11 m (CB)** — sits under the CB plan, and is off by
  default only because the amateur-band lockout is generic and refuses every
  band that is not an amateur allocation; 11 m is a separate service. It is the
  deliberate way to open CB — a band made for two-way use — without dropping the
  lockout for the broadcast bands too. Switching it on shows a one-time note (CB
  is its own service, and its channels, modes, power and equipment are your
  country's rules) and the permission stands once that is confirmed, remembered
  per screen. It opens 11 m and nothing else. A station setting
  (`cb_tx_allowed` in `config.toml`), so it travels to every client along with
  the CB plan.
- **Longwave, medium wave, shortwave and FM broadcast** — `LW`, `MW`, `SW` and
  `FM` are on the bar for the listener the way 11 m is for the CB operator.
  None is an amateur allocation, so with `tx_ham_only` set (the default) the
  transmit lockout holds there exactly as it does on 11 m; and none has an ADIF
  band, so a broadcast contact logs with an empty band like a CB one. The
  spans are longwave **148.5–283.5 kHz**, medium wave **526.5–1606.5 kHz** (the
  Americas' expanded band runs to 1700, and those regions' edges follow),
  the whole shortwave broadcast span **2.3–26.1 MHz**, and VHF FM broadcast
  **87.5–108 MHz**. The dial buttons land on **198 kHz AM**, **1 MHz AM**,
  **6.175 MHz AM** (the 49 m band) and **100 MHz WFM**, and band stepping walks
  through them like any other band. **Shortwave deliberately overlaps the
  amateur HF bands** — the broadcast allocations thread between them and in
  places sit inside them, and no one span can hold them without touching what
  is already on the bar. The amateur band always wins the name: a frequency
  that is in both reports as the amateur band, and `SW` owns only the
  broadcast-only ground between them — 6.175 MHz is `SW`, 14.200 MHz is 20 m.
  The waterfall labels that make these bands worth listening to are in
  [§10.6](Section-10-6-broadcast-stations-on-longwave-and-shortwave#106-broadcast-stations-on-longwave-and-shortwave).
- **What a band is called** — the 5650 MHz band is **6 cm** to the IARU
  Region 1 VHF handbook, the RSGB, the WIA and the NRRL, and **5 cm** to plans
  across the other two regions, so the band button, the band-plan strip and the
  voice announcements all say whichever your own region says. The log does not
  follow it: ADIF defines `6cm` for 5.65–5.925 GHz and nothing called `5cm`, so
  that is the band a contact there is filed under wherever you are.
- **Sub-segments** — the CW / data / SSB / beacon blocks on the waterfall's
  band strip ([§ 2.8](Section-2-8-the-display-and-fft-controls#28-the-display-and-fft-controls)). Region 1 splits the top of each
  band into a phone sub-band; Regions 2 and 3 hand it to all modes, and their
  40 m data segment starts 5 kHz lower.
- **Skimmer windows** — where the PSK and RTTY skimmers listen. 40 m PSK is
  around 7.040 in Region 1 and 7.070 in the other two; RTTY, 7.040 against
  7.080.
- **Calling frequencies** — the ⇵ frequency button and the digital band buttons
  offer your region's convention: PSK31 and RTTY on 40 m, and SSTV on 80 m and
  40 m (3.730 / 7.165 in Region 1, 3.845 / 7.171 elsewhere — and 3.845 is
  outside the Region 1 allocation altogether, so it is never offered there).
  FT8's 4 m dial, **70.174**, goes the same way: it is offered in Region 1 and
  in neither of the others, which have no 70 MHz band to put it in. On **13 cm**
  both **2320.174** and **2304.174** are offered everywhere — the narrow-band
  segment of that band is at 2320 under the Region 1 plan and at 2304 in the
  Americas, and stations work both — but the band button lands on the one your
  own region's plan puts narrow-band modes on, and the other is annotated in the
  picker.

The default is **Region 1**, which is the band plan every sdroxide before this
setting had; an existing installation is not moved by upgrading. It is a
property of the *station*, stored as `region` in `config.toml` on the machine
the radio is attached to and announced to every client, so a remote operator
sees the band plan of the radio they are driving rather than of wherever they
happen to be sitting. It takes effect immediately — no APPLY, no restart.

#### The band plan file

The numbers behind all of that live in **`bandplan.json`** in the config
directory ([§13](Section-13-configuration-files#13-configuration-files)), and they are yours to change. On
first start sdroxide writes the built-in IARU tables there; from then on that
file is the authority for every band edge, sub-segment and skimmer window in the
program.

The General tab shows the path and a **RELOAD BAND PLAN** button, which re-reads
the file on the machine the radio is attached to and applies it without a
restart — so the loop is: edit, save, click, done.

The file is one row per line, in **megahertz**, and it explains itself in a
`readme` field at the top (JSON has no comments). Each region has four lists:

| List | What it sets |
| --- | --- |
| `bands` | The allocations. `band` is one of `Lw` `Mw` `M160` `M80` `M60` `M40` `M30` `M20` `M17` `M15` `M12` `M10` `M11` `M6` `M4` `Fm` `M2` `M125` `M70` `Cm33` `Cm23` `Cm13` `Cm9` `Cm6` `Cm3` — metres up to 2 m, then the band's own name, `Cm` from 33 cm up because `M6` was already 6 m, and `Lw`, `Mw`, `Sw`, `Fm` for the broadcast services (see the bullet above for what `Sw` deliberately overlapping the amateur bands does). Leave a band out and the region does not have it — with one exception, below. |
| `segments` | The CW / data / phone / beacon / all-modes blocks on the waterfall strip. `kind` is `Cw`, `Digi`, `Phone`, `Beacon` or `All`. |
| `psk_windows` | Where the PSK31 skimmer listens. |
| `rtty_windows` | Where the RTTY skimmer listens. |

```json
"region1": {
  "bands": [
    {"band": "M2", "lo_mhz": 144.0, "hi_mhz": 144.4},
    ...
```

That edit is the common one: **narrow a band to your own licence**, and with
`tx_ham_only` set (the default) sdroxide refuses to transmit outside it. The
band buttons, the waterfall strip and the frequency displays all follow.

**On a slotted digital mode the lockout vets what actually radiates**, not the
dial. FT8, FT4, FT2, JS8 and WSPR transmit at the dial *plus* an audio offset,
so the check is dial + offset + the mode's occupied bandwidth, and it is made
against the **sub-segments** rather than the band edges — `bandplan.json` holds
one range per band, and a licence like the UK's 60 m needs eleven. Narrow the
segments there and the lockout narrows with them; nothing about this is
UK-specific. An emission may cross from one sub-segment into a touching one — a
signal reaching out of the digital segment into the phone one is poor manners,
not out of band — but it may not cross a **gap**. Where the table says nothing
about your dial, no opinion is offered, so a band plan with a hole in it never
becomes a lockout for someone legitimately in it. Auto TX FRQ obeys the same
limit when it hunts for a slot, so it stops choosing frequencies the lockout
would then refuse.

**A band sdroxide adds later** — 4 m (`M4`) was the first, and 1.25 m (`M125`),
33 cm (`Cm33`), 23 cm (`Cm23`), 13 cm (`Cm13`), 9 cm (`Cm9`), 6 cm (`Cm6`),
3 cm (`Cm3`), 11 m (`M11`) and the broadcast services
`Lw`, `Mw`, `Sw`, `Fm` since — is not in a file
written before it existed, and a file that has never heard of a band is not
saying you have not got it. So a band on that short list is filled in from the
built-in tables when your file names it in **no** region at all, exactly as a
fresh file would have it. Give it a row anywhere and your file decides it
everywhere again, in all three regions, like every other band.

If a row says something impossible — edges the wrong way round, a band listed
twice, `GEN` where a real band belongs — that row is dropped, the rest of the
file is used, and the notice bar says which one and why. If the file will not
parse as JSON at all, sdroxide runs on the built-in tables for that session and
tells you so; **your file is left exactly as it is**, unlike the files sdroxide
writes for itself, because a half-finished edit should survive the start that
could not read it. Delete the file to get a fresh copy of the defaults — one is
written on the next reload or start.

> This is the *regional* allocation, which is the widest set of edges the
> region's amateurs share. Your own licence may grant less (and occasionally
> more), and national band plans differ inside a region. Nothing here is a
> substitute for your licence conditions — which is exactly why the file is
> editable.

**SWR guard** — **Stop transmitting on high SWR**, and the ratio it trips at.
Armed by default at **2.5:1**. When the radio reports an SWR at or above the
figure, sdroxide stops the transmission and *keeps transmit locked out* until
you acknowledge it — the point being that a fault which clears itself when you
release PTT teaches you nothing and lets you carry on transmitting into it. See
[§ 2.10 Transmit](Section-2-10-transmit#210-transmit) for what it does on the air and how to clear a
trip; in `config.toml` the pair are `swr_guard` and `swr_limit`.

It needs a rig that measures SWR and reports it over CAT or TCI — the Icom CI-V
dialect, the Yaesu/Kenwood/Elecraft/ELAD/QRP Labs dialects, `rigctld`, flrig, and
TCI. On anything
that never sends a figure (any IQ radio: HackRF, Pluto, RTL-SDR, an HPSDR
board) the setting is simply inert, which is why it costs nothing to leave on.

**Your audio (speakers / microphone)** — the devices sdroxide uses for *you*,
separate from any sound card wired to a radio:

- **Output** — where receive audio is played.
- **Input** — your microphone for voice transmit.

Both default to **System default** and can be changed live. In `config.toml`
they are `audio_output` and `audio_input`.

The microphone is opened in the background — at startup and whenever you change
the selection. A capture device the system's sound server cannot deliver can take
half a minute to say so (the classic case is a default input that is a *monitor*
of the very sound card sdroxide has just claimed for a radio), and neither
startup nor the window waits that out: the radio comes up, and the microphone
joins it when its open finishes. If the open fails, transmit carries silence and
the log says which device refused.

> **The radio's own sound card is not here.** *Radio audio (sound card)* and
> *Receive audio gain* used to sit on this page and moved to the **Radio** tab
> in 1.6.9, beside the rest of the interface's settings
> ([6.2.2](Section-6-2-radio-choosing-and-configuring-the-rig#622-cat-radios-serial-control--usb-audio)). They belong to a radio,
> not to the station: with two rigs running at once there are two sound cards in
> use at once, and one pair of pickers on a shared page could only ever describe
> one of them (issue #474). Nothing in `radio.json` changed — they were always
> stored per radio, and only the page they were edited on was wrong.

**Recordings** — the folder the MP3 recordings, the scheduled recordings and the
raw I/Q captures are written to, with **CHOOSE…** to pick another and **DEFAULT**
to go back to the music folder (`<Music>/sdroxide`, or the config directory's
`recordings` where the system exposes no music folder). It is a path on the
machine the radio is attached to, so it is shown only where the engine is in this
process — a remote client sets it at the shack, not on its own laptop. In
`config.toml` it is `recordings_dir`.

**Remote access** — the **Username** and **Password** a remote client has to
give before this station will let it operate: the browser page, another sdroxide
started with `--connect`, and the 3D view's tab. See
[§ 7.3 Sign-in](Section-8-3-sign-in-who-may-operate-the-station#83-sign-in-who-may-operate-the-station).

- Both boxes empty leaves the server **open** — anyone who can reach the port
  can operate the radio, transmit included. The tab says so in yellow.
- A password with an empty username is a complete setting; clients are then
  asked only for the password. Most single-operator stations want this.
- Typing here writes `config.toml` straight away, and the server re-reads it for
  every sign-in — so a password change holds without restarting the server or
  dropping whoever is already connected. There is no **APPLY**.
- The section only appears when the engine is running in *this* process. These
  credentials are a file on the machine the radio is attached to, so a remote
  client is not shown them: a box there would edit its own machine's file and
  look as though the station's password had changed when it had not. Set them at
  the shack machine, or edit `[remote_access]` in `config.toml` by hand.

Like every other password sdroxide stores — the cluster login, QRZ, eQSL — it is
kept in the clear, so `config.toml` is worth the same file permissions as the
rest of your config directory.

**Connect to a server** — the same thing `--connect` does without the command
line. The machine this screen runs on can drive an sdroxide somewhere else —
the shack, a remote site — as a radio tab of its own. Enter the server's
**Address** and **Port** and press **CONNECT**; a pasted `ws://` or `wss://`
URL is used exactly as typed and leaves those two boxes greyed out. See
[§ 8.2 Connect a native remote client](Section-8-2-connect-a-native-remote-client#82-connect-a-native-remote-client).

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 6. Settings

Everything that configures sdroxide lives in one window, opened with the
**⚙ SETTINGS** button in the System module (the **⚙ SETUP** button in the SPOTS
window opens the same dialog on its Spots tab). Fourteen tabs run across the top:

| Tab | What it holds |
| --- | --- |
| **General** | Which version this is, your callsign, grid, IARU region and channel plan (11M/CB), the sound devices, and who may connect remotely. [6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access) |
| **Radio** | Which rig sdroxide talks to, and how. [6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig) |
| **UI** | Frame rate, waterfall palette, spectrum background, spot label colours, 3D cloud rendering, and the spoken announcements. [6.3](Section-6-3-ui-display-preferences-and-voice-announcements#63-ui-display-preferences-and-voice-announcements) |
| **Alerts** | Sounds that ring when a decode matters: a station calling you, a new DXCC entity or grid. [Audible alerts](Section-6-3-ui-display-preferences-and-voice-announcements#audible-alerts) |
| **Controls** | Keyboard, mouse and MIDI bindings. [6.4](Section-6-4-controls-keyboard-mouse-and-midi#64-controls-keyboard-mouse-and-midi) |
| **Spots** | DX cluster, POTA, SOTA and PSK Reporter feeds, and the broadcast station list. [6.5](Section-6-5-spots-spot-feeds#65-spots-spot-feeds) |
| **FreeDV** | FreeDV Reporter (qso.freedv.org). [6.6](Section-6-6-freedv-freedv-reporter#66-freedv-freedv-reporter) |
| **Uploads** | Callsign lookup, QSL upload, confirmation download. [6.7](Section-6-7-uploads-callsign-lookup-and-qsl-services#67-uploads-callsign-lookup-and-qsl-services) |
| **Winlink** | The radio-email account, and whether it forwards over the internet or on the air. [6.8](Section-6-8-winlink-radio-email-account#68-winlink-radio-email-account) |
| **Servers** | Hamlib rigctld, the built-in TCI server, and the WSJT-X UDP broadcast. [6.9](Section-6-9-servers-letting-other-programs-drive-the-radio#69-servers-letting-other-programs-drive-the-radio) |
| **T/R switch** | The relay that grounds the SDR's antenna while the station transmits, and the sequencer around it. [6.11](Section-6-11-tr-switch-protecting-the-receiver-on-transmit#611-tr-switch-protecting-the-receiver-on-transmit) |
| **TLE** | Satellites to track beyond the amateur set, and their frequencies. [6.10](Section-6-10-tle-satellites-and-their-frequencies#610-tle-satellites-and-their-frequencies) |
| **Profiles** | Named snapshots of how the station is set up, put back on in one click. [6.12](Section-6-12-profiles-saved-station-setups#612-profiles-saved-station-setups) |

Most settings take effect the moment you change them. The ones that open or
rebind a connection — the radio itself, the spot feeds, FreeDV Reporter, and the
two servers — have their own **APPLY** or **Apply / reconnect** button, noted in
each section below, and so does **Winlink**, whose account is read by the next
forwarding session rather than the moment you type it. Nothing here needs a restart.

Settings are written to the per-user config directory ([§13](Section-13-configuration-files#13-configuration-files)):
display preferences to `config.toml`, the radio to `radio.json`, key/mouse/MIDI
bindings to `input.json`, feeds and credentials to `net.json`, the two servers
to `rigctld.json`, `tciserver.json` and `wsjtx.json`, the satellite
additions to `satellites.json`, the transmit/receive switch to `relay.json`,
and the saved setups to `profiles.json`.

Most of those files describe the *station*, not the screen: the feeds it
connects to, the servers it offers, the satellites it tracks, the radio it has.
They live on the machine the radio engine runs on, and the engine tells every
client what they say — so the **Radio**, **Spots**, **FreeDV**, **Uploads**,
**Winlink**, **Servers**, **TLE** and **Profiles** tabs show, and change, the real thing
whether you are at the shack machine, on a native remote client or in a browser tab. The **T/R switch**
tab is the same kind of thing — the relay is bolted to the antenna, not to your
desk — with one difference worth knowing before you use it from away: its
**TEST** buttons operate real hardware in a room you are not in. (The Radio tab
keeps back the parts that are about a *machine* rather than about the radio:
which interface to open, and the buttons that scan a bus or test an address. See
[8.4](Section-8-4-what-to-know#84-what-to-know).) `input.json` and the `[ui]`, `[speech]` and `[alerts]`
tables of `config.toml` are the exception, and belong to the screen in front of you: a
display preference and a knob on your desk have nothing to do with the radio in
the other room — and so does the `[remote_server]` address on the **General**
tab, which is where *this* screen goes rather than anything about the station it
arrives at. The rest of `config.toml` — including the `[remote_access]`
sign-in — belongs to the engine's machine, which is why the **Remote access**
section of the General tab is only shown there.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

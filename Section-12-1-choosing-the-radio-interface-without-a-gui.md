# 12.1 Choosing the radio interface without a GUI

Settings → Radio is the normal way to configure an interface, and a remote or
browser client can use all of it — including *which* interface to open, because
the device lists it is chosen from are enumerated on the machine the radio is
plugged into and sent to the client ([8.4](Section-8-4-what-to-know#84-what-to-know)). What follows is
for the times there is no client either: a first boot with nothing configured, a
container image, a machine being provisioned. Picking the interface by hand
means writing `radio.json`, so here is what it contains.

Only the keys you want to change need to be present. Everything else falls back
to its default, and a partial file is normal rather than a special case.

```jsonc
{
  "backend": "Pluto",          // which interface to open — see the list below
  "converter_offset_hz": 0.0,  // external up/down-converter in the antenna line
  "freq_ranges_rx": [],        // tuning ranges you state yourself, in Hz
  "freq_ranges_tx": [],        //   e.g. [[144000000.0, 146000000.0]]
  "radio_audio_in": null,      // sound-card names, for the CAT interface only
  "radio_audio_out": null,
  "rx_audio_gain_db": 0.0,     // fixed trim on this radio's receive audio, dB
  "pluto": { "address": "192.168.2.1", "sample_rate_hz": 2500000.0 }
}
```

`backend` is one of:

| Value | Interface | Its settings live in |
| --- | --- | --- |
| `"Soapy"` | SoapySDR device | `device_args` in `config.toml` |
| `"Cat"` | CAT control + sound card | `"cat"` |
| `"Hpsdr"` | OpenHPSDR network radio | `"hpsdr"` |
| `"Tci"` | TCI over WebSocket | `"tci"` |
| `"IcomNet"` | Icom over its LAN/WiFi port | `"icomnet"` |
| `"SmartSdr"` | FlexRadio SmartSDR | `"smartsdr"` |
| `"Pluto"` | ADALM-Pluto over IIOD | `"pluto"` |
| `"RtlSdr"` | RTL-SDR dongle | `"rtlsdr"` |
| `"RtlTcp"` | RTL-SDR published by `rtl_tcp` | `"rtltcp"` |
| `"SpyServer"` | A receiver published by a SpyServer | `"spyserver"` |
| `"SpyServerVfo"` | The same, narrow I/Q + the server's FFT | `"spyserver_vfo"` |
| `"Rx888"` | RX-888 Mk1 / Mk2 | `"rx888"` |
| `"AirspyHf"` | Airspy HF+ | `"airspyhf"` |
| `"Airspy"` | Airspy R2 / Mini | `"airspy"` |
| `"HackRf"` | HackRF One / Pro / Jawbreaker / rad1o | `"hackrf"` |
| `"SdrPlay"` | SDRplay RSP | `"sdrplay"` |
| `"Elad"` | ELAD FDM-DUO / FDM-S1 / FDM-S2 | `"elad"` |
| `"Lime"` | LimeSDR family + LimeRFE, via LimeSuite | `"lime"` |
| `"HydraSdr"` | HydraSDR RFOne | `"hydrasdr"` |

The per-interface object is only read when `backend` names it, so leaving the
others out — or leaving them configured for a radio you have unplugged — changes
nothing. The keys of each are the settings on that interface's tab in
[§6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig), and the defaults are what the
tab shows before you touch it. `"pluto"`, for example, takes `address`,
`sample_rate_hz`, `rf_bandwidth_hz`, `rx_gain_db`, `agc` (`"Manual"`,
`"SlowAttack"`, `"FastAttack"` or `"Hybrid"`), `tx_gain_db`, `rx_port`,
`tx_port`, `ppm`, `buffer_samples` and `rx` (which receive chain, for a 2R2T
board — like `"tci"`'s `rx` and `"hpsdr"`'s `ddc`, it counts from 0 where the
dialog counts from 1).

To see the whole file with every default filled in, start sdroxide once and read
what it wrote: it saves a complete `radio.json` on exit, and that file is the
authoritative list of keys for the version you are running.

A worked example — a Pluto on a headless server, reached over its USB gadget
link:

```json
{
  "backend": "Pluto",
  "pluto": {
    "address": "192.168.2.1",
    "sample_rate_hz": 2500000.0,
    "agc": "SlowAttack",
    "rx_gain_db": 40.0
  }
}
```

```ini
# /etc/systemd/system/sdroxide.service
[Service]
ExecStart=/opt/sdroxide/sdroxide --server --port 4950
```

No `--device`, `--freq` or `--rate` is needed once the file is in place;
`--device` configures SoapySDR only, and `--rate` reaches the SoapySDR and
PlutoSDR interfaces but not the rest — where it does not apply, sdroxide says so
in the log rather than ignoring it silently.

One trap worth knowing if you clone a working install: `session.json` remembers
the dial frequency, and a frequency that was valid on the previous radio may be
outside the new one's range. The engine says so on connect rather than sitting
there silently — but if a freshly cloned server comes up receiving nothing, the
remembered frequency is the first thing to check.

Two things are kept outside the config directory, because they are things you
will want to open in an ordinary file manager rather than program state:
audio recordings go to `<Music>/sdroxide/` ([2.21](Section-2-21-recording-the-audio-and-the-spectrum#221-recording-the-audio-and-the-spectrum)),
and received weather-fax charts to
`<Pictures>/sdroxide/wefax/`. Where the platform exposes no such folder, both
fall back to the config directory. The recordings folder can be pointed anywhere
else from **Settings → General → Recordings**
([2.21](Section-2-21-recording-the-audio-and-the-spectrum#221-recording-the-audio-and-the-spectrum)).

---

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

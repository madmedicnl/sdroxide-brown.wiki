# 8.4 What to know

- **The radio's own settings travel.** **Settings → Radio** on a remote client
  shows the *server's* interface panel, read from the `radio.json` on the
  machine the radio is attached to: an RTL-SDR's tuner gain, AGC mode,
  frequency correction, HF path, IQ correction and bias tee; a Pluto's gain and
  filter; an RSP's LNA state and antenna port; a CAT rig's PTT and keying. What
  you change is applied to the running device and saved on that machine, so it
  survives a restart there. Most settings take effect as you move them; the ones
  that are fixed when a device is opened — a sample rate, an address — wait for
  **Apply / reconnect**, which reopens the server's radio without restarting it.
- **The device questions are asked over there too.** **Rescan**, **Discover**,
  **Test connection**, the diagnostic-report buttons, the serial-port list and
  the CAT sound-card pickers all ask about a *machine* — its USB bus, its serial
  ports, its network — and every one of them is put to the machine the radio is
  attached to, not to the computer you are sitting at. So a remote or browser
  client lists the dongles on the *server's* bus, the sound cards the *rig* is
  wired to, and gets a connection test made from where the radio is. Choosing
  the **interface** itself travels with them: pick another one, press **Apply /
  reconnect**, and the server switches radios without a restart. If the new one
  cannot be opened — nobody is at the far end to plug it in — the old one keeps
  running and the error comes back to you.

  The buttons grey out briefly while an earlier question is still out; the far
  end answers one at a time, so a bus scan cannot interrupt the radio.
- **One client at a time.** A second connection is refused with a "server busy"
  message.
- **If the link drops**, the client dials again by itself. It shows what went
  wrong in place of the panadapter and says how long until the next attempt —
  a second at first, doubling to at most half a minute while the far end stays
  down, and back to a second as soon as a session is accepted. **Reconnect now**
  under it skips the wait. The radio keeps running meanwhile, so nothing is lost
  by a client that was away, and a station's other radios come back on their own
  even though nobody is looking at their tabs. This applies to the browser
  client as well; reloading the page does the same thing.
- **A "server busy" message right after a reconnect** means the server has not
  finished letting go of the old session yet. The next automatic attempt gets
  in.
- **A sign-in is asked for again after a reconnect.** Each socket is challenged
  on its own; *remember* is what makes that invisible.
- **Where your screen settings live.** A remote client's own screen — the theme,
  layout, waterfall and spectrum look, fonts, Simple UI, Retro Radio, the map
  layers — is kept **in this browser** by default, private to the browser and
  forgotten when its storage is cleared. **Settings → UI → Screen settings on**
  can instead keep it **on the server**, against the profile you signed in as
  (or the station default when that profile has none), so the screen follows the
  login back from any machine and a new session does not come up stale.
  Only the look travels: your **control bindings** stay with the browser, so one
  login cannot rebind another's keys on a shared station. Nothing here affects a
  local radio, which always keeps its settings in its own file. The per-profile
  set and the station default are `clientsettings.json` in the server's config
  directory.
- **No encryption.** The server speaks plain `ws://` and binds to all interfaces
  by default. The sign-in ([8.3](Section-8-3-sign-in-who-may-operate-the-station#83-sign-in-who-may-operate-the-station))
  decides who may operate the radio, but nothing here is confidential in
  transit. Put the server behind a VPN or an HTTPS reverse proxy if it is
  reachable from an untrusted network.

---

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

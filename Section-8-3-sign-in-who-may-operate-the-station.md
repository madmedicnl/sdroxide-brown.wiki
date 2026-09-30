# 8.3 Sign-in: who may operate the station

The server can ask every remote client for a username and password. Set them on
the machine the radio is attached to, either in **Settings → General → Remote
access** ([6.1](Section-6-1-general-station-audio-and-remote-access#61-general-station-audio-and-remote-access)) or by hand in
`config.toml`:

```toml
[remote_access]
username = "oe1test"
password = "a long passphrase"
```

Leave `username` empty to be asked only for the password. Leave **both** empty —
which is the default, and what every version before this one did — and the
server is open to anyone who can reach it.

Nothing crosses before the sign-in is accepted, and — the part that matters most
— an unauthenticated connection does **not** take the single-client slot. A
stranger cannot lock you out of your own radio by opening a socket to it.

**One sign-in per station, not per radio.** A station serves each of its radios
on a connection of its own and asks each one for the password, but you answer
only the first: an answer the station has accepted is kept for as long as the
program runs and offered by every other tab of *that* station — its other
radios, and the 3D solar view. Another station is another door and asks for
itself. Ticking **Remember me** is the separate decision to keep the sign-in on
this device between runs (in `config.toml`, or the browser's local storage —
in plain text either way).

A station compares one answer at a time, so its radios' tabs take turns signing
in and the card says **CHECKING…** while a tab waits for its own. That wait is
not a verdict on the password and is never shown as one: only "username or
password not accepted", in red, means the station actually looked at what you
typed and said no.

> **Sign-in is not encryption.** It stops the wrong people operating the radio;
> it does not hide what you are doing from anyone watching the network, and the
> password itself crosses in the clear over plain `ws://`. On anything but a
> trusted LAN, run the server behind a VPN or an HTTPS reverse proxy — which is
> also what the browser client needs before it will give you audio
> ([9.3](Section-9-3-audio-needs-a-secure-context#93-audio-needs-a-secure-context)).

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

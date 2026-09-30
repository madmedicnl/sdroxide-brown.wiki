# 6.8 Winlink: radio email account

Everything the Winlink mailbox needs to identify itself and decide where to
forward. What the feature *does* — the MAIL window, composing, the packet
panel — is [§11](Section-11-winlink-radio-email#11-winlink-radio-email); this is the tab.

All of it is stored in plaintext in `net.json`, **the account password
included**, exactly as the QRZ, HamQTH, Club Log and LoTW credentials on the
Uploads tab are.

![The Winlink tab: account, route, gateway list and automatic connection](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/settings-winlink.jpg)

#### Winlink account

- **Callsign** — the Winlink account callsign. Upper-cased when it is used, so
  the case you type does not matter here.
- **Password** — the **account** password, not the `CMSTelnet` gateway password.
  It is **case-sensitive**: the login challenge is computed from it, and
  `FOOBAR` and `FooBar` produce different answers, so it has to be entered
  exactly as it was issued. sdroxide does not silently upper-case it, because a
  guess that is wrong fails at the server with nothing but a rejected login to
  explain it.
- **Locator** — reported in the session greeting. Cosmetic; nothing depends on
  it.

An account is created the first time a callsign connects to the CMS, and its
password arrives as a service message. Winlink validates amateur licences
automatically for many countries.

#### How to connect

**Route** picks the lane the **CONNECT** button uses:

- **Internet** — forward with the CMS over the internet. Needs no radio, and is
  how a large share of Winlink traffic actually moves.
- **Radio (packet)** — call an RMS gateway on the air. The radio has to be in
  **PACKET** or **PACKET-HF** and your station call (with an SSID) has to be set
  in the packet setup dialog; nothing transmits until it is. See
  [§11](Section-11-winlink-radio-email#11-winlink-radio-email).

Choosing **Radio (packet)** reveals the gateway fields:

- **Gateway** — the RMS gateway's callsign including SSID, e.g. `OE1XAR-10`.
- **Via** — digipeaters, in order, separated by spaces. Usually empty: a gateway
  you can hear directly is a gateway you should call directly.
- **Speed** — the speed *that gateway* runs, which is a fact about the gateway
  rather than about the band: a 2 m RMS may be 1200 or 9600, and nothing but its
  owner's published details tells you which. Most answer at 1200. Set it from
  what is published rather than guessing, because calling a 1200 gateway at 9600
  sounds exactly like calling one that is off the air — no error, just silence.
  9600 additionally needs the radio's data port at both ends; a microphone and
  speaker path destroys it. 300 is HF.
- **Frequency** — where the gateway listens. Zero leaves the dial alone, which is
  what you want when you park on one channel; anything else tunes the radio when
  the session starts.

Both Speed and Frequency are applied when the session starts, not when you set
them, so nothing moves the dial or the modem out from under you while you are
still listening. When a connect does change either one it says so in the status
line, and the session transcript names the speed it called at.

#### My gateways

Winlink publishes its gateway list through an API that refuses every request
without an access key sdroxide does not have, so you keep your own list. That is
what a packet operator does anyway — the two or three gateways reachable from
one location are learned by trying, and they rarely change.

**+ ADD GATEWAY** saves whatever is in the Gateway, Via, Speed and Frequency
fields. Each saved entry shows its digipeater path, frequency and speed; **USE**
loads all four back into those fields, making it the one the next connect calls,
and **FORGET** removes it. A typed callsign works exactly as well as a fetched
one would, and if an API key ever arrives the fetched entries land in this same
list.

Because each entry carries its own speed and channel, a list holding a 1200
gateway and a 9600 one needs no further setting-up: **USE** on either puts the
modem and the dial where that gateway wants them.

#### Internet gateway

- **CMS address** — which server to dial, `server.winlink.org:8772` unless you
  have a reason. Mostly here for testing.
- **Client name** — the name announced to the CMS in our station identifier.

> **Client name, and why it is a field you may have to change.** Winlink's
> production servers accept only client names that have been registered with
> them, and answer anything else with `*** Unknown client types are not allowed
> on production servers`. sdroxide is not registered yet, so out of the box a
> connection to the production CMS is refused. Until that is resolved this field
> is how an operator gets in. It is deliberately visible here rather than
> quietly defaulted to another project's name.

#### Automatic connection

**Connect on a timer** polls for mail on its own, **Every** *n* minutes (5 to
1440). Off by default: a forwarding session keys the transmitter when the route
is Radio, and nothing here should start doing that unasked.

#### APPLY

**APPLY** persists the account and hands it to the mailbox. Like every other
network tab, the fields above are edited in a scratch copy until it is pressed —
*so an account typed in and left unapplied will look saved and still fail with
"set a Winlink callsign and password" when you press CONNECT.*

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

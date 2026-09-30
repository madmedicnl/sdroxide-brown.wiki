# 6.7 Uploads: callsign lookup and QSL services

![The Uploads tab: callsign lookup, a tab per logging service, and LoTW confirmations](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/16-settings-uploads.jpg)

The **Uploads** tab holds every online account the logbook uses. All of it is
stored in plaintext in `net.json`. How the features behave is
[§10.2](Section-10-2-callsign-lookup#102-callsign-lookup) and
[§10.3](Section-10-3-uploading-qsos-eqsl-qrz-hamqth-club-log-lotw#103-uploading-qsos-eqsl-qrz-hamqth-club-log-lotw); the fields are:

- **Callsign lookup → Provider** — `QRZ.com` (needs a QRZ username and password
  with an active XML-data subscription) or `HamQTH` (free). **Only the chosen
  provider's login is shown**, because lookups go to exactly one service — pick
  the provider first and its username and password appear under it.
  **Auto-fill name/QTH/grid on spot click & QSO** looks a call up by itself
  instead of only on the **LOOKUP** button.
- **Upload** — **Auto-upload each new QSO** is the master switch, and under it
  is **a tab per logging service**: **QRZ**, **eQSL**, **HamQTH**,
  **Club Log**, **WRL** and **LOG11DX**. Each tab holds everything about that
  one service — whether a new QSO is pushed to it, its login, and the button
  that checks that login. So setting up a service means opening its tab and
  filling in what is on it, rather than picking your fields out of all four
  services' at once.
  - **QRZ** — the **QRZ log key**, your QRZ *logbook* API key. Not the
    XML-lookup login above; the two are unrelated.
  - **eQSL** — **eQSL user** and **pass**.
  - **HamQTH** — **HamQTH user** and **pass**, which are the *same two boxes* as
    the ones under *Callsign lookup*. HamQTH issues one login per operator and
    its logbook authenticates with it, so type them into whichever pair you
    reach first and the other fills in with it. Nothing extra is needed: a
    HamQTH callsign lookup that works is already a HamQTH logbook that works.
    (This is also why the boxes are repeated here at all — an operator who looks
    calls up on QRZ but uploads to HamQTH would otherwise have nowhere to type
    them.)
  - **Club Log** — **Club Log email**, **pass** and **key**.
  - **WRL** — the **WRL API key** for
    [World Radio League](https://worldradioleague.com/), generated under
    *Integrations → Developer API*. It is a key rather than a login, and WRL
    shows it once when you generate it and stores only a hash, so copy it then.
    Contacts go to your **default logbook**: if you keep more than one and have
    not set a default, WRL refuses them and says so — set one there and it
    works. **Test WRL** says both whether the key is good and whether that
    default is set, which is the one thing you would otherwise find out a
    contact at a time.
  - **LOG11DX** — the **API URL** and **API token** for
    [LOG11DX](https://log11dx.com/), the 11 m logbook. Both are on your LOG11DX
    profile page; the URL defaults to the one its own WSJT-X bridge posts to,
    and the token is masked there, so copy it when you generate it. **The site's
    bridge program is not needed** — sdroxide is the program that logs the QSO,
    so it posts each one straight to the same API, with no UDP listener and no
    second program to keep running. Only your `station_callsign` and the QSO's
    own fields are sent. **Test LOG11DX** checks the token against the site.

  A service's own tickbox only takes effect while the master **Auto-upload each
  new QSO** is on; with it off the tab says so, and the per-QSO **UP** button in
  the logbook still uploads by hand.

  When a QSO completes, the panel says where it went: beside **✓ QSO COMPLETE**
  appears **↑ logged to LOG11DX** (naming each service it reached), or a red
  **⚠ LOG11DX not uploaded** if the upload failed. The local log is written the
  instant the contact ends — the confirmation is about the online logbooks, which
  answer a second or two later. Nothing is drawn when no auto-upload is set, so a
  station that keeps a purely local log never sees it. A failed upload is also
  still in the network log, and the record can be re-sent from the logbook's
  **UP** button.
- **Confirmations (download)** — **LoTW user** and **pass**. LoTW *upload* stays
  manual, by design; only the download is automated.

At the bottom of the tab, **APPLY** saves everything above, and
**SYNC CONFIRMATIONS** pulls your LoTW/eQSL confirmations into the log.

#### Testing the credentials

Each upload service's tab carries its own **Test** button — **Test QRZ Logbook /
Test eQSL / Test HamQTH / Test Club Log / Test World Radio League / Test
LOG11DX** — and there
is a **Test LoTW** beside
the confirmation login. It asks that service, there and then, whether the login
you have typed works, and prints what came back — a green tick with the account
the service recognised, or a red cross with its own words for the refusal.

Without it the first sign that a password is wrong is a QSO that failed to
upload, hours after the contact, which is both too late and the wrong place to
find out.

- **Nothing is logged.** Each button uses the cheapest *read* endpoint the
  service publishes; none of them can write. A credential check that inserted a
  dummy QSO to see whether the login worked would leave a fictional contact in
  your permanent log, and for the services that forward to LoTW or an award
  programme, somewhere you cannot withdraw it from.
- **Pressing Test also applies the settings above it**, since it is the applied
  credentials that get checked — otherwise a freshly pasted key would be tested
  against the old one and reported wrong when it was merely unsaved.
- **Club Log's API key cannot be checked**, only the account: the documented key
  endpoint refuses these requests. A pass there says `account accepted (API key
  not checked)` rather than pretending otherwise, and an upload can still fail
  on the key alone.
- **Test HamQTH goes through the callbook login**, not the logbook: HamQTH's
  real-time logbook endpoint has no read-only mode — its only commands are
  insert, update and delete — so asking *it* would mean logging a QSO to find
  out whether the password works. The callbook login reads nothing, writes
  nothing, and answers about the same account the upload uses. So a pass proves
  the account, as it does for eQSL and LoTW.
- Results are not remembered between sessions — a green tick from an hour ago
  says nothing about the password typed since.
- The buttons appear only when the radio is attached to *this* machine. The
  credentials, and the answer naming the account they belong to, live on the
  station computer; a remote client is not shown either.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

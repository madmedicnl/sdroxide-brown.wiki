# 10.3 Uploading QSOs (eQSL, QRZ, HamQTH, Club Log, LoTW)

Enter your QRZ Logbook, eQSL, HamQTH and Club Log accounts on the **Uploads**
tab ([§6.7](Section-6-7-uploads-callsign-lookup-and-qsl-services#67-uploads-callsign-lookup-and-qsl-services)) — one tab per
service, each with a **Test** button that checks the login against that service
before a QSO depends on it, worth doing once, since otherwise the first sign of
a wrong password is an upload that failed hours after the contact. Then either
tick **Auto-upload each new QSO** and, on each service's tab, the service itself,
to push every QSO as it is logged; or upload individual QSOs from the logbook
with the per-row **UP** button. Each upload sets that QSO's status flag (the
**↑** in the logbook), and failures are reported in the SPOTS window's status
line.

**HamQTH** needs no separate account from the callsign lookup — the same
username and password do both, and if you already look calls up on HamQTH there
is nothing more to enter. Its logbook wants a date, time, callsign, mode, band
and **both signal reports** on every contact; a QSO missing one is refused
before it is sent, naming the field, rather than coming back as HamQTH's
unexplained *QSO Rejected* (which is also what it says for a duplicate). Upload
one contact at a time, as sdroxide does — HamQTH asks specifically that this
route not be used to push a whole log, and offers a file upload on the website
for that.

**LoTW** upload is deliberately not automated — LoTW requires a signed upload via
ARRL's TQSL. Export your log to **ADIF** from the logbook and sign/upload it with
TQSL as usual.

**Confirmations** — enter your **LoTW** login (and/or use your eQSL credentials)
and press **SYNC CONFIRMATIONS**. sdroxide downloads your LoTW/eQSL confirmations
and matches them against the log to set the **✓** (confirmed) status, which drives
worked-vs-confirmed in the awards view. (LoTW upload stays manual; only the
confirmation download is automated.)

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

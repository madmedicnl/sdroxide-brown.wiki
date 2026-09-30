# 6.5 Spots: spot feeds

![The Spots tab: DX cluster login, the POTA / SOTA / PSK Reporter feeds, and the Report as (SWL) identity](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/15-settings-spots.jpg)

The **Spots** tab turns on the feeds that put other stations on your panadapter
and in the SPOTS window. What the spots then do — clicking one to work it, the
filters, the world map — is [§10.1](Section-10-1-spot-feeds-dx-cluster-pota-sota-psk-reporter#101-spot-feeds-dx-cluster-pota-sota-psk-reporter).

- **Operator** — shown for reference only; your callsign and grid are set once
  on the **General** tab and used everywhere, including to log in to the DX
  cluster.
- **DX cluster (telnet)** — tick **Enabled**, then enter the node **Host** and
  **Port** (commonly 7300/7373/8000). **Login call** overrides the operator
  callsign if needed, and **Commands** (one per line, e.g. `SET/FT8`) are sent
  after login to set node-side filters.
- **Reverse Beacon Network** — the worldwide network of CW/RTTY skimmers,
  **on by default**. It puts nothing on the air, needs no account, and logs in
  with the callsign from the General tab — nothing to set up, and nothing
  happens until that callsign exists. Port `7000` is the CW and RTTY feed,
  `7001` the FT8/FT4 one. **Login call** overrides the operator callsign, and
  **Commands** narrows the feed (`set/filter cont=eu` and the like).

  RBN is not a spot feed and its spots do not appear in the SPOTS window: there
  are thousands a minute and they are measurements rather than invitations. They
  go to the [propagation heat map](Section-7-8-the-propagation-heat-map#78-the-propagation-heat-map), which is what
  lets it show bands this radio is not listening to. Read that section for the
  one real caveat — RBN lines carry no locators, so paths are placed from
  country centres.
- **POTA / SOTA / PSK Reporter** — tick each feed to poll it. **POTA activator
  spots** and **SOTA spots** show current activators; **PSK Reporter (current
  band)** shows who is being heard on the band you are on. **Max age (s)** drops
  spots older than that many seconds.
- **APPLY** connects or disconnects the feeds and saves the settings.
- **Broadcast stations** — which broadcasting season's schedule is in use and
  whether it was downloaded, where your own station file lives, **Reload** to
  re-read it after an edit, and **Download schedule now** to refetch the season
  immediately. See
  [§10.6](Section-10-6-broadcast-stations-on-longwave-and-shortwave#106-broadcast-stations-on-longwave-and-shortwave).

FreeDV Reporter is a spot source too, but has its own tab —
[6.6](Section-6-6-freedv-freedv-reporter#66-freedv-freedv-reporter).

**Where your reports say you heard it.** Every network above that you *upload*
to — PSK Reporter, WSPRnet, FreeDV Reporter, the WSJT-CB spot server — is told a
locator, and that locator is your own only while the antenna is yours. A radio
pointed at an
online receiver reports from **the receiver's** square instead, and one whose
receiver publishes no position reports nothing at all. That is the **Antenna
is** row on Settings → Radio
([6.2](Section-6-2-radio-choosing-and-configuring-the-rig#62-radio-choosing-and-configuring-the-rig)); it is filled in for you
when you take a receiver under **PUBLIC SDR**.


**WSPRnet.** Two independent halves, both using the callsign and grid from the
General tab:

- **Upload my WSPR decodes** — on by default. Every reception goes to
  wsprnet.org, and so does a slot that decoded nothing, which is how the network
  distinguishes a shut band from a receiver that was switched off. This puts
  nothing on the air.
- **Download who heard me** — off by default, because it is a poll of somebody
  else's server on a timer. Turn it on and reports of your own callsign appear in
  the WSPR panel with a `→`, and their reporters go on the map. See
  [§3.11](Section-3-11-wspr-weak-signal-propagation-reporter#311-wspr-weak-signal-propagation-reporter).

**WSJT-CB spot server.** One switch, **off by default**:

- **Report my 11 m decodes to the WSJT-CB spot server** — posts each spot decoded
  on the 11 m band to the CB community's spotting service (`xzgroup.net`), the
  same server WSJT-CB's own client can feed. Your callsign is the spotter, and
  your grid goes with it when you have one. It is a third-party service and
  nothing leaves the station until you tick it; PSK Reporter above is a separate
  switch and the two are independent. Reporting is receive-side only, so it needs
  no transmit permission, and only spots on the 11 m band are sent.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

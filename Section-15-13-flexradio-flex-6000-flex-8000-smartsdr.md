# 15.13 FlexRadio (FLEX-6000 / FLEX-8000, SmartSDR)

All in [§6.2.6](Section-6-2-radio-choosing-and-configuring-the-rig#626-smartsdr-flexradio-network-radios):

- sdroxide registers as a **GUI client** and takes a DAX IQ stream — a radio
  already claimed by another GUI client shows greyed out unless multiFLEX is
  enabled on it. Behind a router or VPN the broadcast never arrives: enter
  the address by hand.
- **192 kHz is the radio's DAX IQ maximum**, so that is the widest span.
- The radio remembers a client by its **Station name** — renaming makes it
  treat sdroxide as a brand-new client.
- Two sdroxide installations that both kept the default station name arrive at
  the radio holding the same identity, and a FLEX settles that by disconnecting
  the first one. sdroxide detects it and takes a one-session identity instead,
  which works but loses the radio's slice restore. Give each a **GUI client ID**
  of its own to keep it.
- **A connection that tests fine but shows no spectrum is a UDP problem**, not
  a control one: check a host firewall, a VPN, or the **Network MTU** setting.
  The diagnostic report's `--- streams ---` section says whether any packet
  arrived at all.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

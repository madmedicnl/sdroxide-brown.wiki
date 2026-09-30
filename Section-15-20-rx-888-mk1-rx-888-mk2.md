# 15.20 RX-888 Mk1 / RX-888 Mk2

- Firmware is bundled and uploaded automatically. On a Mk2 the built-in
  R828D tuner is driven too, so it covers VHF/UHF as well as HF and switches
  between its two antenna ports on its own. The [ISM decoder](Section-5-ism-band-decoder#5-ism-band-decoder)
  reaches 868 MHz through that tuner, where the downconverter width — 2.025 Msps
  at the default settings — is exactly why the 868.880 MHz centre matters.
- **A Mk1 receives.** Open it as **RX-888 (USB)** like any other: the firmware
  upload, the ADC clock, the panadapter width and the whole HF spectrum work
  exactly as they do on a Mk2, because the ADC, the clock synthesiser and the
  FX3 are the same parts. What a Mk1 has not got is the Mk2's front end — no
  PE4312 attenuator, no AD8370 VGA, no VHF tuner — so the bias tee, dither, ADC
  range and both gain sliders do nothing on one, and there is no VHF to reach.
  sdroxide says so once, by name, when the receiver opens; the gain in front of
  the converter is whatever the board itself sets. No SoapySDR module is needed
  or wanted, on Windows or anywhere else (issue #342).
- The **ADC clock** decides how much spectrum is digitised (half the clock)
  and how much USB bandwidth it takes (two bytes per sample). The list offers
  the common clocks from 8.1 to 129.6 Msps, and the **or, in Msps** field
  takes any value from 4 to 130 — the receiver's clock synthesiser is freely
  programmable, so 80 MHz is as valid a choice as 64.8. 129.6 Msps needs a
  SuperSpeed (USB 3) link and a fast host; on a slower link the rate is
  reduced automatically and a notice says so.
- The **panadapter width** chooses how much of the digitised band the main
  waterfall carries at once, as a fraction of the ADC clock: from 1/32 — the
  classic 2.025 MHz at the default clock — up to 1/2, which is the *entire*
  digitised spectrum in the panadapter, 64.8 MHz of it at the top clock. The
  whole receive DSP chain runs at the width you pick, so every step doubles
  the CPU cost; the full-band strip (**WIDE**) shows everything at any
  setting, so the widths beyond 1/8 are for machines with cycles to spare.
  Near the edges of the band a wide window can no longer centre itself on the
  dial — the window stops where the spectrum ends and the tuned frequency
  sits off-centre in it, exactly as it looks on screen.
- On VHF the tuner's IF filter is 8 MHz wide. Panadapter widths beyond that
  show the filter's own skirts at the edges, and one past about 9 MHz can no
  longer centre itself on the IF — the window parks as close as it can and
  the tuned frequency simply rides off-centre in it, the same way it does at
  the edges of HF. Every width keeps the full VHF/UHF range.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

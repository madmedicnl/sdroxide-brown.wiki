# 5.7 Checking it without waiting for a sensor

Two tools ship with the decoder. The first writes a synthetic 868 MHz band with
four sensors whose readings are known, as an IQ file the radio can tune:

```bash
cargo run --release -p sdroxide-ism --example ism_iq -- band.iq 10
cargo run --release -- --file band.iq --rate 2025000 --freq 868880000 --mode NFM
```

Switch the ISM window on and the four sensors should appear with the readings the
generator printed.

The second replays a real capture and reports **every** burst it finds, decoded
or not — which is how you find out what your own neighbourhood is transmitting.
Capture one with `--record-iq` (see [5.6](Section-5-6-nothing-is-being-decoded#56-nothing-is-being-decoded)), then:

```bash
cargo run --release -p sdroxide-ism --example ism_replay -- band.iq 868880000 2025000
cargo run --release -p sdroxide-ism --example ism_replay -- band.iq 868880000 2025000 --survey
```

The first listens on the channel plan, as the radio does. The second tiles the
whole window instead and reports traffic anywhere in it.

The `cand` column is the useful one on an undecoded burst. Candidate frames mean
the right modulation and a frame format this build does not know; no candidates
at all means a modulation this chain does not handle, which is what LoRa's chirps
look like.

---

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

# 5.6 Nothing is being decoded

Work down this list; each step distinguishes two causes that look identical from
the outside.

1. **Is anything live?** The channel list needs at least one green lamp — the
   rtl_433 row counts. All grey with "outside the receiver's window" means the
   dial is wrong: press the band button for the band you want, which tunes there.
   A band reading `too wide for the receiver's window` is the other one: the
   width under **bw** is more than this receiver can give, so set it back to
   **AUTO** or narrower ([§5.4](Section-5-4-the-rtl_433-decoders#54-the-rtl_433-decoders)). A native channel
   reading `handled by rtl_433` is not a fault; it means the other set of
   decoders has that one ([§5.4](Section-5-4-the-rtl_433-decoders#54-the-rtl_433-decoders)).
2. **Is the gate opening?** The **bursts / decoded** line says. `0 bursts` means
   nothing is reaching the threshold: lower **sql** towards 6 dB. A healthy count
   with `0 decoded` means the band is busy with devices this build cannot read —
   go to step 4.
3. **Are your sensors even on these channels?** This is the common answer and the
   one the panel cannot give you. The 868 MHz band is wide, and a great deal of
   what fills it — the RFID readers at 865.6–867.6 MHz especially — is nowhere
   near the four channels the sensor protocols use. Record and survey:

   ```bash
   sdroxide --record-iq band.iq            # 8 bytes a sample: 16 MB/s at 2 Msps
   cargo run --release -p sdroxide-ism --example ism_replay -- band.iq 868880000 2025000 --survey
   ```

   `--survey` ignores the channel plan and tiles the *whole* window, finishing with
   a histogram of where the bursts actually were. If the traffic is all at
   866.5 MHz, no amount of tuning the sensor channels will help — and now you know.
4. **What are they?** For each undecoded burst the survey prints the measured
   deviation, symbol rate and envelope swing. Candidate frames (`cand`) above zero
   means the right modulation and a frame format this build does not know;
   `cand 0` means a modulation this chain does not handle at all, which is what
   LoRa's chirps look like. Those columns are what a new protocol module gets
   written from.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

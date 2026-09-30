# 5.5 Adding your own decoders (flex specs)

If you have a device nothing decodes, you can describe it yourself — no code, no
rebuild. A **flex spec** is a few lines of text saying how a device modulates
and frames its data, and SDRoxide turns it into a working decoder.

They live in one file:

| Platform | Location |
| --- | --- |
| Linux | `~/.config/sdroxide-brown/rtl433_flex.conf` |
| macOS | `~/Library/Application Support/org.sdroxide.sdroxide-brown/rtl433_flex.conf` |
| Windows | `%APPDATA%\sdroxide\sdroxide\config-brown\rtl433_flex.conf` |

The file is created for you, with a worked example commented out, the first time
the ISM decoder runs. **SDRoxide never rewrites it**, so what you put there stays
exactly as you wrote it — including your comments and spacing.

#### The syntax

It is rtl_433's own flex syntax, unchanged. That is the point: a spec published
on a forum, in a blog post, or in rtl_433's own
[`conf/` directory](https://github.com/merbanan/rtl_433/tree/master/conf) can be
pasted in as-is. Both shapes work — a `decoder { ... }` block:

```
decoder {
    name=doorbell,
    modulation=OOK_PWM,
    short=400,
    long=800,
    gap=1000,
    reset=7000,
    match={24}0xa9878c,
    get=@0:{24}:id,
    unique
}
```

or the single-line form, which is what rtl_433's `-X` option takes:

```
decoder n=doorbell,m=OOK_PWM,s=400,l=800,g=1000,r=7000,match={24}0xa9878c
```

Put as many as you like in the file, one block each. `#` starts a comment.

The keys you will use most:

| Key | Means |
|---|---|
| `name` / `n` | What the device is called in the list. Required. |
| `modulation` / `m` | How it keys the carrier. Required — `OOK_PWM`, `OOK_PPM`, `OOK_PCM`, `OOK_MC_ZEROBIT`, `FSK_PCM`, `FSK_PWM` and a few more. |
| `short` / `s`, `long` / `l` | The two pulse widths, in microseconds. Required (except for the Manchester modulations, which have one). |
| `gap` / `g` | Longest gap still inside one message, in microseconds. |
| `reset` / `r` | Quiet time that ends a message, in microseconds. Required. |
| `bits`, `rows`, `repeats` | How much data to insist on before believing it. Also `bits>`, `bits<` and so on for a range. |
| `match`, `preamble` | A fixed bit pattern the message must contain or start with, as `{count}hex` — the main defence against decoding noise. |
| `get` | Pull a named field out of the bits: `get=@0:{8}:temperature_C`. Repeat for each field. |
| `unique` | Report one line per message rather than one per repeat. Worth adding. |

`short`, `long`, `gap` and `reset` are timings you measure from the device
itself — the `ism_replay --survey` tool in
[§5.7](Section-5-7-checking-it-without-waiting-for-a-sensor#57-checking-it-without-waiting-for-a-sensor) prints them from a recording.

**Name your `get=` fields well.** Call one `temperature_C`, `humidity`,
`pressure_hPa`, `power_W`, `battery_ok`, `wind_avg_km_h` and so on, and it shows
up as a proper reading with units, converted to the same units as every other row
in the list. Any other name still appears, just as plain text.

#### Loading changes

Press **RELOAD DECODERS** in the ISM window after editing the file. The devices
already in the list stay there, and the notice bar says how many decoders loaded
and how many were refused.

Deleting the file and reloading gets you a fresh one with the commented example
back.

#### When a spec is wrong

Every spec is checked before it is used. One that does not pass is listed in the
ISM window with its line number and the reason, and skipped — **the others still
load**, so one typo costs you one decoder rather than all of them.

The check is deliberately stricter than rtl_433's own command line. rtl_433
reports a bad spec by printing a message and stopping the program, which is fine
for a command-line tool and not fine for a receiver you are operating; so
anything SDRoxide cannot confirm is safe gets refused with an explanation
instead. If a spec is rejected that you believe is valid, the message says which
part was not understood.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*

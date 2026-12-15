Using libmirisdr receivers with SoapySDR
========================================

The `mirisdr` SoapySDR module lets programs that use SoapySDR work with libmirisdr receivers. Examples are SDR++, CubicSDR, GQRX, GNU Radio and your own programs. It supports boards with the MSi2500 and MSi001 chips, such as the SDRplay RSP1, RSP1A, RSP1B, RSP2, RSPdx(-R2), nRSP-ST and RSPduo. The nRSP-ST works as an RSPdx(-R2).

This guide explains how to install the module, how to pick it, and what each setting does.


<h3>Quick start</h3>

Check that SoapySDR finds the receiver:

    SoapySDRUtil --find="driver=mirisdr"
    SoapySDRUtil --probe="driver=mirisdr"

In a program, choose the device with the string `driver=mirisdr`. Then set a frequency, a sample rate and a gain as for any other receiver. The defaults work for most uses. The frequency you set is always at the centre of the samples you get.

To check that your computer keeps up at a rate:

    SoapySDRUtil --args="driver=mirisdr" --rate=8e6 --direction=RX


<h3>Installing</h3>

The module is built with the library when the SoapySDR development files are installed. On Debian and Raspberry Pi OS that is the package `libsoapysdr-dev`. Turn it off with `cmake -DENABLE_SOAPY=OFF`.

`make install` puts it in SoapySDR's module folder, for example `/usr/local/lib/SoapySDR/modules0.7`. A module only loads in the SoapySDR version it was built for, which is the version in the folder name. After a SoapySDR upgrade, build the module again. It builds and works with SoapySDR 0.7.2 and with the development version of October 2026.

Other modules can also drive these receivers. These are the Debian package `soapysdr0.7-module-mirisdr` (driver `miri`) and SoapyMiri (driver `soapyMiri`). If one of them is installed too, programs list the receiver once for each module. Pick this one with `driver=mirisdr`, or remove the others.


<h3>Choosing the device</h3>

The device string can hold these keys:

  - `driver=mirisdr`: this module.
  - `serial=...`: a receiver by its serial, when more than one is plugged in. `SoapySDRUtil --find` lists the serials.
  - `usb_port=...`: a receiver by the USB port it is in, such as `1:3`. `SoapySDRUtil --find` lists the port of every receiver.
  - Any setting from the table under Settings below, such as `if_freq`, `transfer` or `biastee`. They are here for programs that only let you type a device string, and are applied when the receiver is opened. An example is `driver=mirisdr,if_freq=450000,biastee=true`. A setting the receiver does not have, such as `biastee` on a board without a bias-T, logs a warning and is ignored. The notches given here are channel 0's.
  - `bandwidth`: the tuner filter in Hz, for programs such as GQRX that have no field for it. See Bandwidth below.
  - `gain_ranges`: `max`, the default, or `band`. See Gain below.
  - `report`: `true` logs what the receiver runs, each time it changes. See Seeing what the receiver runs below.
  - `probe_serial`: `true` or `false`, `true` by default. Whether the serial of a receiver running from its ROM is read from its EEPROM. See Receivers without firmware in their EEPROM below.
  - `rom_on_close`: `true` or `false`, `false` by default. `true` puts the receiver back on its ROM when the program closes it, as after a power cycle, instead of leaving the firmware running. On Linux this also happens when the program ends without closing it. Closing then takes about a second, and the next open loads the firmware again. The receiver is then listed without a serial, so use it together with `probe_serial=true` to open by serial. The build option `-DSOAPY_ROM_ON_CLOSE=ON` makes it the module's default, which `rom_on_close=false` in the device string then switches off.

When opened, the receiver is at 100 MHz with a total gain of 40 dB and a rate of 2.048 Msps.

Found by `serial=` or `usb_port=`, a receiver is listed under those same keys, and it is opened by them too. A receiver plugged in or out in between does not take its place.

<h4>Receivers in use</h4>

Listing receivers and finding one does not open a receiver that runs a firmware, so one another program is using is listed with its serial too, and that program is not disturbed. Apart from the receiver it is asked to open, the module opens only receivers still on their ROM, for a moment, to read their serial (see Reading the serial from the EEPROM below). The serial of the others is the copy the system keeps from when the receiver was plugged in. libusb 1.0.30 and later give it on Linux, Windows and macOS. With an older libusb it is read from `/sys/bus/usb/devices` on Linux. Elsewhere the module still opens each receiver for a moment to read its serial: one in use may then not open and is listed without one, and a program opening it at that same moment may fail. With `usb_port=` no receiver that runs a firmware is opened anywhere.

<h4>Receivers without firmware in their EEPROM</h4>

Most receivers start from the ROM in the chip. libmirisdr loads its own firmware into them when it opens them. The ROM does not report a serial. An SDRplay or a Mirics TV stick has its serial in its EEPROM all the same, and the module reads it from there while listing. So `SoapySDRUtil --find` lists such a receiver with its serial before the first open:

    serial = 2405278B60
    usb_port = 1:3

It is the same serial the receiver reports after the first open. A device string with only `serial=...` also opens a receiver that is still on its ROM.

`usb_port` is the receiver's place on the USB, here bus 1, port 3. Behind a hub more ports follow, for example `1:2.4`. `usb_port=1:3` picks the receiver for as long as it stays in that port. A receiver on its ROM whose serial cannot be read is listed with only its port. That is one with no serial in its EEPROM, one another program holds, or any of them when the reading is turned off.

After the first open the firmware keeps running until the receiver loses power, unless `rom_on_close` is set. From then on the receiver reports its serial itself, whichever program opened it. A program that saved the device string with both keys, `serial=...,usb_port=1:3`, finds the receiver either way:

  - by its serial, in whatever port
  - when no receiver has that serial, as the receiver in that port, if it is on its ROM and no serial could be read from it. A receiver there with another serial is not taken in its place.

Older versions listed the port as `serial=1:3`. That still finds the receiver, also once it reports its serial.

To have the receiver report its serial itself from the moment it is plugged in, write the firmware into its EEPROM. [Firmware in the EEPROM](eeprom.md) explains how, and how to back up what is there first.

<h4>Reading the serial from the EEPROM</h4>

The module has to open a receiver on its ROM for a moment to read its serial. That takes about 10 ms for each such receiver and drives its GPIO pins. Receivers in use are kept out of it:

  - Only a receiver that reports no manufacturer, product or serial is opened, which only the ROM does. One running a firmware is left alone.
  - A receiver that another program holds is not read. It is listed with its port, after a wait of 300 ms. This covers a program using an older libmirisdr on the ROM. A receiver the Linux kernel's `msi2500` driver holds is not read either.
  - A program that opens the receiver in the moment it is being read finds it busy. libmirisdr-6 waits for that. Other software may fail once.

The reading is on by default. There are three ways to turn it off or on. The first one set decides:

  - `probe_serial=true` or `probe_serial=false` in the device string, for listing as well as for opening. `SoapySDRUtil --find="driver=mirisdr,probe_serial=false"` is an example.
  - The environment variable `MIRISDR_PROBE_SERIAL`, set to `1` or `0`. This also reaches programs that list receivers without a device string.
  - The build option `-DSOAPY_PROBE_SERIAL=OFF`, which makes off the module's default.


<h3>Frequency</h3>

The module reports a range of 1 kHz to 2400 MHz, which is what the library accepts. TV sticks on the Mirics TV reference design, such as the Hauppauge WinTV 133559LF, report 45 to 1100 MHz, as they have no input outside it. The frequency you set is at 0 Hz in the samples, at every IF. You never need to add or subtract an IF yourself.

There is one tuning element, called `RF`, and one antenna, called `RX`. The RSPdx(-R2) has three antennas instead, `A`, `B` and `C`, with `A` the default. The RSP2 has `A`, `B`, `Hi-Z` (below 30 MHz) and `TEST`, the board's own test signal: an oscillator near 9.35 MHz with harmonics up to 2 GHz. The RSP1A has `RX` and `TEST`, its test oscillator at 1.59 MHz added to the antenna's signal. The RSPduo's channel 0 also has `Hi-Z`, its Hi-Z input, below 30 MHz.


<h3>Sample rates</h3>

How a rate is made depends on whether it is above or below 1.3 Msps. A rate of 0 is taken as 2 Msps, as some programs ask for 0 before a rate is chosen.

<h4>From 1.3 Msps up</h4>

The receiver samples directly, at zero IF. Any rate in the range works. A rate past its top gives the highest the receiver has, and the module logs it, except that an isochronous `transfer` refuses a rate it cannot carry.

  - The isochronous USB transfer, the default on Linux, reaches 12.096 Msps.
  - The bulk transfer reaches about 27.5 Msps. Above 15.75 Msps the samples cross the USB with 8 bits, and the computer has to take in up to 55 MB/s. If it cannot, samples go missing.
  - Above 14.5 Msps the receiver's own filter is bypassed, so the program gets the full width and has to filter itself.

<h4>Below 1.3 Msps</h4>

The receiver tunes to a low IF, and the library shifts the band back to the centre and filters it down in software. Any rate from about 3.5 ksps works, and you get exactly the rate you ask for.

These rates cost the least CPU, because the filters reach them by halving alone:

| IF | Rates |
|---|---|
| 450 kHz | 900000, 450000, 225000, 112500, 56250, 28125 |
| 1620 kHz | 810000, 405000, 202500, 101250, 50625 |

Any other rate adds a resampler in software. The module then logs a warning that names the nearest rates that need neither. The 2048 kHz IF always adds a frequency shift (an NCO) as well, because 4 times it would clock the receiver past its best, so it runs at 6.7584 Msps rather than 8.192. For a low rate `auto` never picks it: the 1620 kHz IF has the same filters at a lower rate. It picks the IF like this:

  - A rate from the table gets its IF.
  - Up to 750 ksps, any other rate gets the 450 kHz IF, whose widest filter (600 kHz) still passes most of it.
  - Above that, it gets the 1620 kHz IF, with its 1536 kHz filter.

The module lists the table's rates, a few round ones (48k, 96k, 128k, 192k, 250k, 256k, 500k, 512k, 1M and 1.024M) and the usual zero IF rates. The rate range it reports runs from the lowest low IF rate to the top of the zero IF range.

With a fixed IF (see the `if_freq` setting) that IF takes any rate in its span:

| IF | Both converters | One converter |
|---|---|---|
| 450 kHz | 3516 to 1800000 | 3516 to 900000 |
| 1620 kHz | 12657 to 6480000 | 12657 to 3240000 |
| 2048 kHz | 13201 to 8192000 | 13201 to 4096000 |

The span stops at 4 times the IF, or 2 times with one converter, because above that the tuner's filter leaves nothing to see. A rate outside the span gives its nearest end, and the module logs which.

With `if_freq` fixed at `0` there is no low IF: the module lists and takes only the zero IF rates, from 1.3 Msps up.

The module logs a warning when a rate clocks the receiver's converters past 15 MHz, which is above 7.5 Msps (15 Msps with the decimation bypass). Their effective resolution drops there, gradually. It also notes when the USB format keeps fewer than 14 bits a sample, and suggests the 1620 kHz IF when 2048 kHz is set.

<h4>False signals below 5.5 MHz</h4>

At zero IF the tuner also receives at 3 times the frequency it is tuned to, and more weakly at 5 times. Only the filter in front of the tuner can stop that, and the 2 to 12 MHz filter of the newer SDRplay boards passes those frequencies while the tuner is below about 5 MHz. So does the 12 MHz low pass of the RSP1, the RSP2 and the plain Mirics boards. A broadcast station at 9.5 MHz then shows up at 3.3 MHz when you tune to 3.2 MHz, about 23 dB weaker than it really is. Such a false signal sits at 4 times the centre frequency minus its real frequency. It moves when you retune, and its spectrum is mirrored.

With a low IF the tuner takes its 3 times from higher up: 8.2 MHz higher with the 2048 kHz IF, where the filter stops it. `auto` therefore uses the 2048 kHz IF when all of these hold:

  - The frequency is from 2 MHz up to 5.5 MHz.
  - The rate is at most 2.048 Msps.
  - One channel is streamed and `baseband` is on.

Measured on an nRSP-ST at 3.5 MHz and 2 Msps, the false signal goes from 23 dB down to nothing measurable. What remains is the image of the low IF: a signal 4.1 MHz above the frequency leaks in 46 to 48 dB down. The other boards have the same tuner and take the same rule, but how much it gains with their filters is not measured.

This has a cost:

  - Tuning into or out of the range changes the IF, which restarts the stream. That takes about 13 ms going in and 8 ms going out.
  - The widest filter of this IF is 1.536 MHz, so a wider filter asked for does not apply inside the range. It is the filter zero IF also takes by itself at these rates, so the level and the stream's edges stay the same across the range (see Bandwidth below).
  - The receiver's converters run at 6.7584 Msps, with 12 bits a sample over USB, and the computer does more work (see How much CPU below).

Set `if_freq=0` to keep zero IF everywhere. Above 2.048 Msps nothing changes, so the false signals stay there.


<h3>Bandwidth</h3>

The bandwidths are the tuner's filters. A request picks the narrowest filter that is at least as wide as asked, or the widest if none is. The module remembers what you asked for, for each channel, so a change of IF takes the nearest filter the new IF has.

Asking for 0, the default, lets the library choose:

  - At zero IF it takes 1.536 MHz up to 2.048 Msps. Above that it takes the narrowest filter that is at least as wide as the sample rate, up to 8 MHz. It changes when the rate changes. For example 2.5 Msps gets 5 MHz, 6 Msps gets 6 MHz and 10 Msps gets 8 MHz. This keeps strong signals outside the stream away from the receiver's converters.
  - With a low IF it takes the narrowest filter that passes the whole stream: at 450 kHz the 200 kHz filter up to 200 ksps, the 300 kHz filter up to 300 ksps and the 600 kHz filter above, and at 1620 and 2048 kHz the 600 kHz filter up to 400 ksps and the 1.536 MHz filter above. The software filters do the rest. With `baseband` off it takes the widest filter the IF has, as the stream's rate then says nothing about the band wanted.

Some programs, have no field for the filter. For those, put it in the device string, for example `driver=mirisdr,bandwidth=1536000`. A program that asks for 0 then gets this filter.

| IF | Filters |
|---|---|
| Zero IF | 1.536, 5, 6, 7 and 8 MHz, and 14 MHz (no filter) |
| 450 kHz | 200, 300 and 600 kHz |
| 1620 kHz and 2048 kHz | 600 kHz and 1.536 MHz |

The wide filters have less gain, and the gain the module reports does not count that. Against the 1.536 MHz filter, measured on an nRSP-ST at 3.5 and at 100 MHz with the same gain settings:

| Filter | Level |
|---|---|
| 200 kHz to 1.536 MHz, at every IF | the same within 0.3 dB |
| 5 MHz | 8 dB lower |
| 6 MHz | 9.7 dB lower |
| 7 MHz | 11 dB lower |
| 8 MHz, and no filter | 12.2 dB lower |

The loss is in the tuner, before the converters, so a signal that clips with the 1.536 MHz filter has 8 dB of room with the 5 MHz one. When the library chooses the filter, the level therefore steps when the sample rate crosses 2.048 Msps, and again at 5, 6 and 7 Msps.

From 1.536 to 2.048 Msps the 1.536 MHz filter is narrower than the stream. It is flat to 700 kHz from the centre, 2.4 dB down at 800 kHz, 9.7 dB at 900 kHz and 16.5 dB at 1 MHz. In return a signal next to the stream stays away from the converters: it is 27 dB down at 1.2 MHz from the centre, 39 dB at 1.5 MHz and 52 dB at 2 MHz, where the 5 MHz filter passes all three in full. On a crowded band such as FM broadcast that leaves room for more gain before the receiver overloads. SDRplay's own driver makes the same choice. Ask for a bandwidth of 5 MHz, or put `bandwidth=5000000` in the device string, to have the whole stream flat.

With a low IF the library filters the stream down to its rate in software, and only the inner 80% of it is free of aliases. In the outer 10% on each side a signal from just outside the stream shows up mirrored around the stream's edge: 36 dB down at 0.42 of the sample rate from the centre, 14 dB down at 0.46 and at full strength at the edge. The wanted signals there drop by up to 6 dB. This shows most from 400 ksps to about 1.4 Msps at the 1620 and 2048 kHz IF, where the 1.536 MHz filter is wider than the stream. The C API document has the full table.


<h3>Gain</h3>

Set the gain as one total, from 0 to 102 dB on most bands, plus the board's amplifier on the RSP1B, RSPdx(-R2) and RSPduo. The library splits it over the stages in the way that works best, with the front end first so the noise stays low. It does this again when you tune to another band.

The stages can also be set one by one:

  - `ATT`: RSP1B, RSPdx(-R2), RSPduo, RSP2 and RSP1A. The pads before the tuner, against strong signals, as a negative gain: 0, -6, -13 or -19 dB on the RSP1B, RSPduo and RSP1A, 0 to -36 dB in steps of 3 on the RSPdx(-R2), and 0, -5, -11, -15 or -20 dB on the RSP2. Another value takes the nearest pad. In L band they attenuate less, and `ATT` reads back what they give there. A Hi-Z input has none. `ATT` is not part of the total: the total is the gain of the receiver's own chain, and setting it leaves the pads as they are. So with pads in, the stages add up to more than the total.
  - `AMP`: RSP1B, RSPdx(-R2), RSPduo and RSP1A. 0 or the full gain of the amplifier before the tuner in the band tuned, up to about 25 dB: from 30 MHz on the RSP1B and RSPdx(-R2), from 55 MHz on the RSPduo (not on its Hi-Z) and the RSP1A. A total turns it on first, and bypasses it only below its own gain.
  - `LNA`: 0 or its full gain, which is 24 dB on most bands, 7 dB in band IV/V and about 4 dB in L band. The AM inputs have none.
  - `MIX`: 0 or 19 dB.
  - `MIXBUF`: only where the receiver uses an AM input: below 55 MHz, and from 255 to 420 MHz through the up-converter (on the SDRplay plan, board 1, below 50 MHz only). 0 or 24 dB on AM input 2, which the 50 ohm ports use, and 0, 6, 12 or 18 dB on AM input 1, which only the Hi-Z inputs (the RSPduo's and the RSP2's) use.
  - `BB`: 0 to 59 dB.

The ranges the module reports are the most each stage has in any band, because programs such as GQRX read them only once, when the device opens. A value the band you are tuned to cannot take gives the nearest one it can, and a stage the band does not have stays at 0. For ranges that follow the band, add `gain_ranges=band` to the device string. On a channel with a Hi-Z input (the RSPduo's channel 0, the RSP2) `MIXBUF` steps by 6: the Hi-Z takes 0, 6, 12 and 18, the 50 ohm ports 0 and 24. The RSPdx(-R2)'s `LNA` reaches 37 dB with its direct sampling amplifier (32 dB on the original RSPdx), and 24 dB on the tuner. There is no automatic gain control.


<h3>Sample formats</h3>

  - `CF32`: the native format, complex float with full scale 1.0.
  - `CS16`: complex int16 with full scale 32768.
  - `CS8`: complex int8 with full scale 128.

With `baseband` off and one converter at a low IF, the samples are real instead, as `S16` or `F32`. The same goes for direct sampling on the RSPdx(-R2) with `baseband` off, which uses converter I alone. The stream follows the tune there, so tuning into or out of direct sampling switches between real and complex samples. Read `getStreamFormats()` after tuning. A stream set up in the other kind gets the real samples as I with Q at 0, or only the I part of complex ones.


<h3>Settings</h3>

Programs show these as device settings. With SoapySDR's API they are `writeSetting()` and `readSetting()`.

| Setting | Values | Default | What it does |
|---|---|---|---|
| `if_freq` | `auto`, `0`, `450000`, `1620000`, `2048000` | `auto` | The tuner IF. `auto` uses zero IF from 1.3 Msps up and a low IF below. It also uses the 2048 kHz IF from 2 to 5.5 MHz, see False signals below 5.5 MHz. The others fix the IF. |
| `if_in_use` | read only | | The IF in force, in Hz, 0 for zero IF: what `auto` picked. |
| `converters` | `both`, `I`, `Q` | `both` | With a low IF, use both converters or only one. Two channels always use both. |
| `baseband` | `true`, `false` | `true` | Put the frequency you set at the centre of the stream, at any IF. |
| `format` | `AUTO`, `252_S16`, `336_S16`, `384_S16`, `504_S16`, `504_S8` | `AUTO` | How samples cross the USB. `AUTO` picks the most bits that fit. |
| `transfer` | `ISOC`, `ISOC1`, `ISOC2`, `BULK` | `ISOC` on Linux, `BULK` on Windows | The USB transfer type. |
| `decimation_bypass` | `AUTO`, `ON`, `OFF` | `AUTO` | Skip the receiver's own filter. `AUTO` does this above 14.5 Msps. |
| `gap_fill` | `true`, `false` | `false` | Put zeros where samples were lost, for gaps of up to 16 USB packets. Always on with `baseband`, and then read back as `true`. |
| `biastee` | `true`, `false` | `false` | RSP1B, RSPdx(-R2), RSPduo, RSP2 and RSP1A only. Power on the antenna input: port B on the RSPdx(-R2) and RSP2, the port marked tuner 2 (channel 1) on the RSPduo. `biasT_ctrl`, the name SoapySDRPlay3 has for it, is taken as the same setting. |
| `fm_notch` | `true`, `false` | `false` | RSP1B, RSPdx(-R2), RSPduo, RSP2 and RSP1A only. Notch for FM broadcast (85 to 100 MHz). This is channel 0's. Each channel also has the notches as channel settings. |
| `mw_notch` | `true`, `false` | `false` | RSP1B, RSPdx(-R2), RSPduo, RSP2 and RSP1A only. Notch for medium wave (0.4 to 1.6 MHz). |
| `dab_notch` | `true`, `false` | `false` | RSP1B, RSPdx(-R2), RSPduo and RSP1A only. Notch for DAB (165 to 230 MHz). |
| `ref_out` | `true`, `false` | `false` | RSPduo and RSP2 only. The board's 24 MHz clock out of its reference connector, for another receiver. |
| `port_tie` | `true`, `false` | `false` | RSPduo only. Ties the two 50 ohm ports together, so both channels hear both, as from one antenna. It works at HF, 50 to 200 MHz and 600 to 900 MHz, and much less at 300 to 433 MHz and in L band. Noise from the USB supply can reach both channels through it, strongest at HF. |
| `direct_sampling` | `OFF`, `ON`, `AUTO` | `AUTO` | RSPdx(-R2) only. Sample the antenna directly instead of through the tuner: `ON` whenever the frequency is 2 MHz or below, `AUTO` only where the whole band (the frequency plus half the rate) fits under 2 MHz. Otherwise the tuner is used as usual. `true` and `false` work as `ON` and `OFF`. The gain is then the LNA, about 37 dB (32 dB on the original RSPdx), and `BB` as a digital gain on the samples. An overall gain switches the LNA on from 37 dB and makes up the rest with `BB`. With `baseband` off there is no digital gain, and the LNA is on from a total of 19 dB. |

A setting the receiver cannot do is refused and logged. The receiver keeps what it had, and the setting reads back as before. That includes a `format`, `transfer` or `decimation_bypass` that the current rate does not fit, for example the bypass at 2 Msps (it starts at 2.6) or `ISOC1` at 8 Msps: the module does not move the rate for a setting.

Values are not case sensitive: `True`, `ON`, `yes` and `1` all turn a setting on, anything else turns it off, and `i` picks converter I. An `if_freq`, `converters` or `direct_sampling` value that is not listed is refused.

<h4>DC offset</h4>

With `baseband` on, the library takes the DC offset off in software: by default at a low IF and under direct sampling, where it lies outside the band, and not at zero IF, where it sits at the band's centre. `setDCOffsetMode()` turns it on or off at every IF, and `getDCOffsetMode()` says whether it is on now. At zero IF it also removes a signal right at the centre frequency. Programs such as GQRX can do their own DC removal instead.

<h4>More about the IF settings</h4>

  - **Zero IF** needs no processing on the computer. The LO and its DC offset sit in the middle of the band.
  - **A low IF** keeps the LO and DC away from the band and has the narrow filters. The tuner rejects the other side of its LO by about 37 dB. A strong signal at the other side can leak into the stream that much weaker.
  - **Both converters** cost very little CPU. This is the best choice in most cases.
  - **One converter** (`I` or `Q`) halves the USB data and keeps 14 bits at the highest low IF rates. It needs more CPU and halves the rates on offer. The image rejection stays the same, because it comes from the tuner.
  - **`baseband` off** gives the samples as they come from the receiver, as older versions did. The tuner's LO is then at the centre, and with a low IF the band you want lies one IF below it. Under direct sampling there is no LO: the frequency reads as you set it, and it lies that far above 0 Hz in the samples. Use this only if your program does its own IF handling.

<h4>How much CPU</h4>

Measured on a Raspberry Pi Compute Module 0 (one core at 1 GHz), the 450 kHz IF needs little processing. A rate that is not in the table above adds the resampler: 250 ksps at 450 kHz still runs at 10 times real time, 1 Msps at 1620 kHz at 2.9 times and 3 Msps at 2 times. The 2048 kHz IF also runs the NCO, at about 1.9 times real time, so use 1620 kHz there on such a computer. Zero IF needs no processing.


<h4>Seeing what the receiver runs</h4>

The rules above decide a lot on their own. A rate below 1.3 Msps takes a low IF, the RSPdx(-R2) switches to direct sampling below 2 MHz, a rate up to 2.048 Msps takes the 2048 kHz IF from 2 to 5.5 MHz, and a rate a low IF cannot reach is taken to the nearest one it can. To see where they took the receiver, add `report=true` to the device string, for example `driver=mirisdr,report=true`. The module then logs what runs when the device opens, and again after every call that changed it. Only the lines that changed are logged, so a new gain logs one line and the same value set again logs nothing. The values come from the library, so they are what the hardware runs and not what was asked.

For example, an RSPdx(-R2) set to 1 Msps at 100 MHz, and then tuned to 1 MHz:

    [INFO] mirisdr: stream: 1000000 S/s, complex float from a low IF on both converters
    [INFO] mirisdr: converters: 6480000 S/s at a 12.960 MHz clock, decimation bypass off, format 336_S16 with 12 bits, transfer ISOC, 19748571 B/s over USB
    [INFO] mirisdr: baseband: decimation 6.48 with the resampler, no NCO: the converters at 4 x IF, shifted by a quarter of their rate
    [INFO] mirisdr: tuner 0: 100.000000 MHz, LO 101.620000 MHz, low IF 1620 kHz, both outputs, filter 1.536 MHz, band VHF, in the stream at 0 Hz, DC removal on

    [INFO] mirisdr: stream: 1000000 S/s, complex float from converter I alone
    [INFO] mirisdr: converters: 4800000 S/s at a 9.600 MHz clock, decimation bypass off, format 504_REAL_S16 with 14 bits, transfer ISOC, 9752380 B/s over USB
    [INFO] mirisdr: baseband: decimation 4.8 with the resampler, NCO in use
    [INFO] mirisdr: tuner 0: 1.000000 MHz by direct sampling: the antenna through the 2 MHz low pass to converter I, no LO, in the stream at 0 Hz, DC removal on
    [INFO] mirisdr: tuner 0 gain: 40 dB, the direct sampling amplifier on, 3 dB on the samples

The rate below 1.3 Msps took the 1620 kHz IF. Below 2 MHz the receiver switched to direct sampling, which always needs the NCO.

The lines are:

  - `stream`: the rate the program gets and what kind of samples they are.
  - `converters`: the rate and clock of the converters, the decimation bypass, and the USB format and transfer.
  - `baseband`: with `baseband` on, how the samples are brought to 0 Hz. It gives the decimation and whether the resampler and the NCO run. At a low IF without the NCO it says why none is needed.
  - `tuner 0` (and `tuner 1` with two channels): the frequency, the LO, the IF, the outputs and the filter, or direct sampling, and where the frequency lands in the stream.
  - `tuner 0 gain`: the total and each stage.
  - `tuner 0 front end`: the antenna, the pads, the notches, the bias-T and the RSPduo's switches, on boards that have them.

These are SoapySDR log messages at the info level. `SoapySDRUtil` and most programs print them in the terminal they run in.


<h3>Stream options</h3>

These go in the arguments of `setupStream()`:

  - `buffers`: how many USB buffers the module holds for the program, from 4 to 65536. The default is 256. More buffers ride out longer pauses in the consumer.
  - `transfers`: USB transfers in flight, from 0 to 1024. 0, the default, uses the library's choice.

A value that is not a whole number in its range makes `setupStream()` throw, as do channels or a format the module does not have. The receiver then keeps what it had. There is one stream at a time: close it with `closeStream()` before setting up another.


<h3>Time stamps and lost samples</h3>

Every read carries a time stamp. It counts samples from the start of the stream and turns them into nanoseconds. A stream activated again carries on from where the last one ended. `setHardwareTime()` moves the time stamps to a time you choose.

Samples can go missing in two places.

  - **On the USB**, when the computer does not take the data fast enough. With `baseband` on, the default, or with `gap_fill` on, short gaps are replaced with zeros. The stream keeps its timing and no overflow is reported. Gap fill covers up to 16 USB packets per gap, which is 2 ms at 2 Msps and less at higher rates. Where more is missing, and always with both settings off, the read stops at the gap and returns an overflow. The next read's time stamp shows how many samples are missing.
  - **In the module**, when the program reads too slowly and all its buffers are full. The read returns an overflow and SoapySDR prints `O`. The time stamp of the next read shows the jump.

If you see overflows, try a lower rate, more `buffers`, or the isochronous transfer. Bulk transfers at high rates depend most on the computer.


<h3>A short example in C++</h3>

```cpp
#include <SoapySDR/Device.hpp>
#include <SoapySDR/Formats.hpp>
#include <SoapySDR/Errors.hpp>
#include <complex>
#include <cstdio>
#include <vector>

int main()
{
    SoapySDR::Device *sdr = SoapySDR::Device::make("driver=mirisdr");

    sdr->setSampleRate(SOAPY_SDR_RX, 0, 256000);
    sdr->setFrequency(SOAPY_SDR_RX, 0, 433.5e6);
    sdr->setGain(SOAPY_SDR_RX, 0, 10);

    SoapySDR::Stream *rx = sdr->setupStream(SOAPY_SDR_RX, SOAPY_SDR_CF32);
    sdr->activateStream(rx);

    std::vector<std::complex<float>> buf(4096);
    void *buffs[] = { buf.data() };
    long long total = 0;
    while (total < 256000) {
        int flags;
        long long timeNs;
        int r = sdr->readStream(rx, buffs, buf.size(), flags, timeNs, 1000000);
        if (r == SOAPY_SDR_OVERFLOW) printf("samples lost\n");
        else if (r < 0) break;
        else total += r;
    }

    sdr->deactivateStream(rx);
    sdr->closeStream(rx);
    SoapySDR::Device::unmake(sdr);
    return 0;
}
```

Build it with `g++ example.cpp -lSoapySDR`. At 256000 samples a second the module picks the 450 kHz IF by itself, and 433.5 MHz is at 0 Hz in `buf`.


<h3>Two channels</h3>

The RSPduo reports two channels, one for each tuner. Channel 0 is the tuner on the 50 ohm input marked tuner 1, channel 1 the one marked tuner 2. Frequency, gain, bandwidth and the other per channel calls act on their own tuner. Of the device settings, `if_freq`, `converters` and `baseband` act on each tuner streamed, and the USB ones (`format`, `transfer`, `decimation_bypass`, `gap_fill`) on the stream. The device notches are channel 0's. `biastee` powers channel 1's port, and `port_tie` and `ref_out` are the board's. Each channel has its own pads, the `ATT` gain (`setGain(SOAPY_SDR_RX, 1, "ATT", -13)`), and its own notches, the channel settings `fm_notch`, `mw_notch` and `dab_notch`.

A channel not streamed gets no filter path, so an antenna on its port leaks less into the other, and its tuner rests in standby until it is streamed. With both streamed, the ports are 44 to 63 dB apart up to 250 MHz and at 600 MHz, but only 23 to 30 dB at 300 to 433 MHz and 14 to 24 dB at 1.5 to 1.8 GHz.

`setupStream()` takes the channels to stream:

  - `{0}` or `{1}`: one tuner, as on any receiver, at the full rates.
  - `{0, 1}`: both. Each tuner runs a low IF into its own converter, and `readStream()` fills one buffer for each channel, in the order given, with the same number of samples and one time stamp. The rate is shared. `auto` picks a low IF for both: 450 kHz up to 750 ksps and 1620 kHz above, which reaches 3.24 Msps.

With both, the rate the module reports and takes is the one rate of both channels.

<h3>What it does not do</h3>

  - Transmit.
  - More than one channel, except on the RSPduo (see Two channels).
  - Automatic gain control.
  - Frequency correction.
  - Time from a PPS input. The library can do this, but it is not exposed in this module as you need custom hardware.

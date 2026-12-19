# A field guide to Audio Bypass on onn 4K

**Audio Bypass keeps the HDMI output mode you chose.** The 2024 onn 4K Pro already has a Passthrough mode in its Amlogic firmware. The Magisk module makes it accessible from the sound menu and prevents ordinary firmware requests from silently returning the audio hardware abstraction layer (HAL) to Automatic.

The [v1.0.6 release](https://github.com/mihir-io/Onn4K-AudioBypass/releases/tag/v1.0.6) supports the **2024 onn 4K Pro**, device code `SNA`, on the verified Android 14 build `URO4.260304.092` (`16202347`). The **onn 4K Streaming Box**, device code `YOC`, has a [separate development port](https://github.com/mihir-io/Onn4K-AudioBypass/tree/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc). Its code is outside the released ZIP.

## Where to start

- **First installation** · Follow [Installation and removal](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Installation-and-removal) before opening the picker. Check the device code and grant the included picker permission once.
- **Unexpected PCM, DD+, or core DTS** · Start with [Audio formats and the lossless module](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Audio-formats-and-the-lossless-module) to identify which component supplied the audio.
- **A setting appears to have changed on its own** · Compare the saved choice, live mode, and active image in [Diagnostics](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Diagnostics) before enabling a timer.
- **Reviewing the implementation** · Read [Menu and firmware files](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Menu-and-firmware-files), [Boot and HAL loading](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Boot-and-HAL-loading), and [How Passthrough stays selected](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/How-Passthrough-stays-selected) in order.

## Select a mode

After installation and the one-time settings permission grant, open **Amlogic additional settings → Sound → Advanced sound settings → Select formats**.

- Choose **Passthrough** to keep the vendor output in Bypass. Leave the optional watchdog **Off** for normal use. The native hook handles mode changes directly.
- Choose **Automatic** in the same dialog to release the preference and return to normal HDMI negotiation. **None**, **Always**, and **Manual** also release it.
- Use Android's surround format switches to manage individual codec choices. Those switches and the Amlogic output mode control different parts of playback.

## Three questions to ask about a playing track

| Question | Where to look | What the answer means |
| --- | --- | --- |
| What did I choose? | The radio button in **Select formats** | The saved preference the module will try to honor |
| What is the audio system doing? | The HAL's `digital_output_format` reply | The live transport mode, such as `bypass` or `auto` |
| What reached HDMI? | The input to the HAL, the active HDMI writer, and the destination's input format | The signal for this particular stream, such as Dolby Digital, multichannel PCM, or another supported format |

These answers can all be correct at once. Suppose the menu says Passthrough, Android reports Automatic, and HDMI carries 7.1 PCM. Passthrough deliberately leaves Android's surround policy at Automatic. If the player decoded the track before handing it to Android, the HAL received PCM and can pass those samples along. The original compressed track is no longer available at that point.

## What Audio Bypass adds

| Component | Purpose |
| --- | --- |
| Amlogic settings resource overlay and format picker | Present five explicit choices and a separate watchdog control |
| Vendor audio configuration overlay | Enable the firmware's Passthrough option while retaining the device's HDMI source selectors |
| Systemless HAL overlay | Honor an explicit Passthrough selection at mode changes and after audio service recreation |
| Startup script and parameter helper | Establish the first route after boot, restore the saved selection, and provide a way to query the live mode |
| Optional watchdog | Recheck the reported mode at a chosen interval if the user enables it |

Audio Bypass works independently on the supported stock firmware. It does not add lossless codecs, package raw DTS-HD frames, or make an HDMI destination accept a missing format. For those routing and packaging changes, see the [TrueHD and DTS-HD MA field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki).

## Guide to the chapters

| Chapter | What you can do |
| --- | --- |
| [Installation and removal](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Installation-and-removal) | Verify the device and ZIP, grant the picker permission, upgrade, and restore the original behavior. |
| [Choosing an output mode](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Choosing-an-output-mode) | Compare the five choices and see exactly which Android and Amlogic settings each one changes. |
| [Menu and firmware files](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Menu-and-firmware-files) | Identify the original Amlogic controls, the resource overlay, the format picker, and its permissions. |
| [Boot and HAL loading](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Boot-and-HAL-loading) | Follow the startup checks, audio restart, first HDMI transition, and failure recovery. |
| [How Passthrough stays selected](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/How-Passthrough-stays-selected) | Follow the saved choice through three native decision points and an audio service restart. |
| [Optional watchdog](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Optional-watchdog) | Choose an interval, interpret Off, Standby, and On, and read the in-memory counters. |
| [Audio formats and the lossless module](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Audio-formats-and-the-lossless-module) | Predict PCM and bitstream outcomes and combine Audio Bypass with the separate lossless module. |
| [Diagnostics](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Diagnostics) | Compare the menu, hook, service, and HDMI signal with read-only checks. |
| [Building and verifying](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Building-and-verifying) | Recreate the package, verify its firmware inputs, and understand the regression checks. |
| [YOC development](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/YOC-development) | Identify the unreleased port for the onn 4K Streaming Box and its remaining validation work. |

## Terms used in the guide

| Term | Meaning in this project |
| --- | --- |
| Passthrough | The user's choice in the Amlogic format picker |
| Bypass | The vendor transport mode requested by that choice |
| Hook | A small change at a particular decision point in the audio HAL |
| Overlay | A resource or file supplied in place of an underlying resource or file while the module is active |
| Bind mount | The mechanism that makes a generated HAL file visible at the original vendor path during this boot |
| PCM | Decoded audio samples with a channel layout, rate, and bit depth |
| Bitstream | Compressed audio delivered for decoding at the destination |
| Watchdog | An optional service that periodically checks the reported mode and corrects a mismatch |

## Reference version

The reference implementation is [Audio Bypass v1.0.6](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6), Magisk ID `onn-stock-passthrough`. The module appears in Magisk as **onn. 4K Pro Stock Passthrough Menu**. The optional companion version supported by this release is TrueHD/DTS-HD MA **v2.6.0**.

# YOC development · Audio Bypass for the onn 4K Streaming Box

> **Unreleased port.** This chapter documents `v1.0.7-yoc.1` from the [YOC development snapshot](https://github.com/mihir-io/Onn4K-AudioBypass/tree/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc). The public v1.0.6 ZIP targets SNA only. The YOC package is built from the `yoc/` directory on the testing branch.

The port preserves the same user workflow. Choose Passthrough in the Amlogic picker to protect the live HDMI mode. Choose Automatic, None, Always, or Manual in that picker to release it. Individual codec choices belong to Android. The optional watchdog defaults to Off.

## Identify the correct package

| Detail | 2024 onn 4K Pro | onn 4K Streaming Box |
| --- | --- | --- |
| Android device | `SNA` | `YOC` |
| Audio Bypass | Public `v1.0.6` | Development `v1.0.7-yoc.1` |
| Supported optional lossless base | SNA `v2.6.0` | YOC native Auto `v2.6.1-yoc.3` |
| Magisk module ID | `onn-stock-passthrough` | Same |
| Magisk version code | `7` | `8` |
| Picker package | `io.mihir.onn.formatpicker` | Same |
| HDMI source selector | `3` | `4` |
| Multichannel HDMI source selector | `4` | `3` |

The YOC installer checks for device `YOC`, SoC `AMLS905Y4`, and matching Android and vendor fingerprints.

```text
onn/onn_4k_gtv/YOC:14/URO4.260304.092/16202347:user/release-keys
```

The two products share a build number and module ID. Their configuration files and HAL inputs differ. Verify the device identity before interpreting a module directory or package name.

## Shared behavior and device-specific inputs

The two source snapshots have identical implementations of the picker, watchdog, parameter helper, native mode routines, and image-loading functions. The behavior described in [Choosing an output mode](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Choosing-an-output-mode), [How Passthrough stays selected](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/How-Passthrough-stays-selected), and [Optional watchdog](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Optional-watchdog) therefore applies to the port's design.

The [YOC audio configuration](https://github.com/mihir-io/Onn4K-AudioBypass/blob/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc/module/system/vendor/etc/aml_audio_config.json) preserves that device's own source assignments.

```json
{
    "HDMITX_Src_Select": 4,
    "HDMITX_Multi_CH_Src_Select": 3,
    "Passthrough_Audio_Config": 1
}
```

These values are firmware routing selectors. The port leaves out the SNA-specific MS12 field. Copying the Pro configuration would reverse the selector assignments on YOC.

The [YOC installer](https://github.com/mihir-io/Onn4K-AudioBypass/blob/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc/module/customize.sh) verifies its own settings APK and vendor configuration. The [YOC delta script](https://github.com/mihir-io/Onn4K-AudioBypass/blob/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc/module/mode_delta.sh) recognizes two YOC HAL inputs and generates a distinct result for each.

| YOC file or stage | SHA-256 |
| --- | --- |
| Original settings APK | `899183e330f23e79fcb6ab4845817c36a030b1c482263ff03d14d74bbeb9029a` |
| Original vendor configuration | `47529bddf83e24b79821ce529181a318aeaa6776aeee223bbc7ab1e137dc7ebd` |
| Stock HAL | `44c8743e0883a08fe154fed0b61f05e7b6f66c106e08a2338afbc520a65cc68b` |
| Derived stock HAL | `99017a60209594709802fe2d56ca5611fe846a8da07e06a194943f1429570e67` |
| Native Auto lossless HAL | `d4d086c6b98bc45c9088bb253e2136fa9cb3d183d4648f0d5ddbb65bd0ad4422` |
| Derived combined HAL | `29ee5d6e9e3448d6bd4bc386a5d8d4233c98720158ce22bd2dc61adad8acae59` |

## How the YOC modules fit together

The released combined lossless v2.6.0 package includes a YOC helper that asks for Bypass at startup. The later [YOC native Auto implementation](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/YOC-development) separates those responsibilities. Audio Bypass now owns the Passthrough preference, dialog, parameter helper, and optional watchdog. The development lossless module owns the codec and transport changes.

If the lossless module is enabled, this Audio Bypass installer requires the specific `v2.6.1-yoc.3` version. Its [boot script](https://github.com/mihir-io/Onn4K-AudioBypass/blob/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc/module/service.sh) waits for that HAL to be mapped and checks its digest before layering the mode hook. An enabled legacy YOC lossless installation is incompatible with the new pairing.

For development work, keep Bypass disabled while updating the underlying module. Reboot between the two stages. Verify the YOC identity and the picker's product path before granting the same user-0 settings permission described in [Installation and removal](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Installation-and-removal). The [YOC package builder](https://github.com/mihir-io/Onn4K-AudioBypass/blob/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc/build.py) uses the matching YOC firmware resources and the development tree's own module files. Follow the toolchain instructions in [Building and verifying](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Building-and-verifying) from the `yoc/` directory of the development snapshot, with YOC inputs. Running the builder at the repository root produces the SNA package.

## What has been established

- The combined development pair booted together. Automatic cleared the saved and live Bypass preferences. Passthrough held through an ordinary Auto request and Android policy changes with the watchdog off.
- Initial combined playback checks reached TrueHD 7.1 and DTS-HD MA 5.1 at 48 kHz in both modes. These results concern the pair. They cannot establish that standalone Audio Bypass supplies lossless transport.
- The native mode suite exercised 322 cases on each YOC input image. Both installers rejected simulated SNA identifiers.

## What still needs verification

The stock YOC path still needs standalone hardware coverage. Before treating the port as release-equivalent, check each module separately and together across fresh installation, upgrade, removal, and reboot. Exercise all five picker choices and verify that the grant, Manual codec switches, and optional watchdog state behave as intended.

Repeat the checks with changing HDMI capabilities, including PCM-only and no-DTS conditions. Compare Manual with no selected codecs against None. Check channel mapping, audible fallback, extended playback, seeks, sleep and wake, physical reconnection, and service restart recovery. An observed timing difference common to both modes does not establish a Bypass-specific delay. No fixed synchronization correction is part of Audio Bypass.

**Source references** · [YOC identity](https://github.com/mihir-io/Onn4K-AudioBypass/blob/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc/module/module.prop) · [YOC mode code](https://github.com/mihir-io/Onn4K-AudioBypass/blob/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc/src/hal/mode.S) · [YOC emulation](https://github.com/mihir-io/Onn4K-AudioBypass/blob/38fcd5526daa9a5b4d23a1c5c9c2d54bb3f30f83/yoc/src/hal/test_mode.py) · [Diagnostics](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Diagnostics)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

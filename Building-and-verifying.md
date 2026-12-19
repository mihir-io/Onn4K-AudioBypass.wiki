# Building and verifying Audio Bypass

This guide uses [v1.0.6](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6) at commit `59eec219fc64b38e44a9f861204442bb492a1532`. The release builds for SNA. The YOC development snapshot has a separate build directory, input hashes, and output package.

The normal package build compiles the Android components and includes the existing HAL transformation script. Rebuilding the native hook is a separate operation for maintainers changing the mode logic.

## Verify the firmware inputs

These SHA-256 values come from the [installer](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/customize.sh) and [generated delta script](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/mode_delta.sh). They describe specific SNA files. The release archive and APK certificate digests appear in [Installation and removal](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Installation-and-removal).

| File or stage | SHA-256 |
| --- | --- |
| Original `DroidTvSettingsTwoPanel.apk` | `a3dc24a3c9aeb1f1a63f6640c96ebbd4938a62e3965c767e1e31f7bf565a3142` |
| Original `aml_audio_config.json` | `e4f5bc692c98ff80178a91487673d136e5528c7a1245311f40a84c5289a719ca` |
| Stock SNA HAL | `478ae2a86d1a224f4ae3652f72fd3f0fc15ac6b1a62f8ea32c63e79114e7b44d` |
| Derived Audio Bypass HAL from stock | `6ce9432f6db80109cbad9e2973c743dca18575ebcf4d9f0d0b5dc6a7511c2400` |
| TrueHD/DTS-HD MA v2.6.0 HAL | `175f0d7c681af551f138f1f24bd3264a361809d987b8bb6854e87bf459890ad7` |
| Derived Audio Bypass HAL from v2.6.0 | `6ecdbfac3c101efd64ad5c560764559ea7091c031875ab37c6698d7fcbc62483` |

The installer recognizes the two base images and the two derived images so an upgrade can encounter an already active hook. At boot the generator accepts only a verified base. That distinction prevents applying a second copy of the same patch to a derived image.

## Build the Magisk ZIP

Use Python 3.9 or later, a JDK, a D8 or R8 JAR, Android SDK Build Tools 34.0.0, and the API 34 platform. Use a private directory for the firmware inputs and signing material. Preserve LF line endings in the module scripts.

```sh
git clone --branch v1.0.6 --single-branch https://github.com/mihir-io/Onn4K-AudioBypass.git
cd Onn4K-AudioBypass
adb pull /system/framework/framework-res.apk /path/to/private/framework-res.apk
adb pull /system_ext/priv-app/DroidTvSettingsTwoPanel/DroidTvSettingsTwoPanel.apk /path/to/private/settings.apk
```

Use a dedicated signing keystore containing a single signing entry with matching key and store passwords. The builder reads the password from `ONN_MENU_STOREPASS` in the build environment. Keep the key and password out of the checkout, command history, and build logs. Retain the signing identity for subsequent local upgrades. An independently signed picker has a different identity from the public release.

Run the following in a POSIX shell after substituting the local paths and setting up the signing environment.

```sh
python build.py --d8-jar /path/to/r8.jar \
  --build-tools /path/to/android-sdk/build-tools/34.0.0 \
  --android-jar /path/to/android-sdk/platforms/android-34/android.jar \
  --framework-res /path/to/private/framework-res.apk \
  --settings-apk /path/to/private/settings.apk \
  --keystore /path/to/private/menu.p12
```

Use `--java-bin` for the JDK's binary directory if needed. The output is `build/onn-stock-passthrough-v1.0.6.zip`. The package has ten entries.

| Group | ZIP entries |
| --- | --- |
| Metadata and scripts | `module.prop`, `customize.sh`, `service.sh`, `event.sh`, `mode_delta.sh`, `uninstall.sh` |
| Vendor configuration | `system/vendor/etc/aml_audio_config.json` |
| Command helper | `setparam.dex` |
| Resource overlay | `system/product/overlay/OnnManualFormats.apk` |
| Picker and optional watchdog | `system/product/app/OnnFormatPicker/OnnFormatPicker.apk` |

[build.py](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/build.py) compiles the standalone helper with the Java 8 target and D8 minimum API 26. [build_menu.py](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/build_menu.py) verifies the settings APK, extracts the resources, reconstructs the sound screen, and builds the overlay. The picker and watchdog compile against API 34. The builder aligns, signs, and verifies both APKs.

An independently built ZIP can have a different digest because of timestamps or signing. Compare the module scripts, configuration, and DEX contents, then inspect both APKs' manifests, resources, code, and signing identities separately. Use `apksigner verify --print-certs` on each extracted APK to inspect its certificate.

## Regenerate or test the native hook

Use this workflow when changing [mode.S](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/hal/mode.S) or reviewing the packaged delta. The regular ZIP build never assembles this file. Place the verified base images outside the checkout as `stock.so` and `truehd.so`, using the two **input** digests above. The visible vendor path on a running hooked device can point at an output image.

The native tools use Python, Capstone 5, keystone-engine 0.9.2, and Unicorn 2.1. The test command builds the candidate in memory. The generator command rewrites the local `module/mode_delta.sh` file, so review the diff afterward.

```sh
python src/hal/test_mode.py /path/to/private-inputs
python src/hal/build_mode.py /path/to/private-inputs
git diff -- module/mode_delta.sh
```

The [generator](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/hal/build_mode.py) checks the full input digest, program header layout, existing load segments, original instructions, and branch destinations. It appends a page-aligned read/execute segment at virtual address `0x128000` with the entry table at `0x128200`. The original segment addresses remain in place. The script records the changes and expected output digests for each input. Complete vendor libraries stay outside the ZIP.

## What the tests establish

The [Thumb emulation suite](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/hal/test_mode.py) exercises the actual modified paths with Android library calls simulated. Per input it checks two construction cases and 320 request combinations. The latter span two initial preference states, four previous modes, ten incoming mode values, and four command marker cases. That gives **322 checks per input and 644 across both SNA bases**.

The release checks also covered package contents, loaded image identity, standalone and combined boots, switching modes, an ordinary Auto request, and the optional watchdog. HDMI reconnection, a power-state change, and a short device sleep/wake are distinct events and were checked separately.

A good regression pass distinguishes the following outcomes.

| Scenario | Evidence to collect |
| --- | --- |
| Boot with Passthrough saved and polling off | Saved choice and live preference agree. Audio is audible on the correct HDMI source without a watcher |
| Ordinary Auto request while protected | Bypass holds without a watchdog correction |
| Actual loss of the live preference while the watcher is armed | The service sees another mode, confirms recovery, and increments its correction counter |
| Manual policy change | The selected formats are retained and the requested transport follows the explicit preference |
| Audio service recreation | The mode returns. Check separately whether the player opened a replacement audio track |
| Disable and reboot | The underlying HAL and original menu are visible again |

The emulation suite verifies control flow. It cannot establish an audible signal, a correct hardware source, or recovery of a closed player track. Verify these on the intended device.

**Related reading** · [Boot and HAL loading](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Boot-and-HAL-loading) · [How Passthrough stays selected](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/How-Passthrough-stays-selected) · [Diagnostics](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Diagnostics)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

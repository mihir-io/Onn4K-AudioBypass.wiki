# Install, upgrade, or remove Audio Bypass

Use this procedure for the **2024 onn 4K Pro (SNA)** running the supported Android 14 firmware. The v1.0.6 ZIP is device-specific. The YOC development port has a different installer and different firmware inputs.

## 1. Verify the device

Start with a running, rooted system with Magisk and an authorized ADB connection. The installer requires Android boot mode and root. Recovery installation is unsupported.

```sh
adb devices -l
adb shell getprop ro.product.device
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
```

If multiple devices are visible, use `adb -s SERIAL` in place of `adb` throughout. Check for device code `SNA`. Both fingerprint commands should return this complete value.

```text
onn/jarvis/SNA:14/URO4.260304.092/16202347:user/release-keys
```

The [installer](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/customize.sh) checks both fingerprints, the original Amlogic settings APK, the vendor configuration, and the visible audio HAL. An edited file can fail verification even when the build number matches.

## 2. Choose the installation order

| Starting point | Procedure |
| --- | --- |
| Stock audio on the supported build | Install Audio Bypass directly |
| Adding both audio modules | Install TrueHD/DTS-HD MA v2.6.0 first. Reboot with HDMI connected and let its audio service finish. Then install Audio Bypass and reboot again |
| TrueHD/DTS-HD MA v2.6.0 already active | Install Audio Bypass over that verified HAL |
| Upgrading Audio Bypass v1.0.1 | Install v1.0.6 over the existing module, reboot, and perform the one-time picker grant below |
| Changing the underlying lossless module later | Disable Audio Bypass and reboot first. Update the underlying module and let it finish booting. Only re-enable Audio Bypass if it recognizes that version and HAL, then reboot |

If the installer reports an unfamiliar HAL, identify the active overlay. A different lossless module version can change the exact binary even on an otherwise supported firmware. Do not substitute another file's checksum to make the installer accept it.

## 3. Install the release ZIP

Download [onn-stock-passthrough-v1.0.6.zip](https://github.com/mihir-io/Onn4K-AudioBypass/releases/download/v1.0.6/onn-stock-passthrough-v1.0.6.zip) from the [published release](https://github.com/mihir-io/Onn4K-AudioBypass/releases/tag/v1.0.6). The downloadable source archives lack the compiled picker, overlay, and helper.

| Release identity | Expected value |
| --- | --- |
| ZIP size | 62,828 bytes |
| ZIP SHA-256 | `bfc4e16b41310b8512585982d55371143971362bbb44cf1c8316663830ada4a4` |
| Signing certificate SHA-256 for both APKs | `08991e45c09d4d6911cc8fae7ecaafd65c0c695d58df4111e04c3eb6207caed1` |
| Magisk ID and version code | `onn-stock-passthrough`, code `7` |

Verify the archive with `sha256sum onn-stock-passthrough-v1.0.6.zip` or, in PowerShell, `Get-FileHash .\onn-stock-passthrough-v1.0.6.zip -Algorithm SHA256`. The ZIP digest covers the entire published download. The certificate fingerprint identifies the signing key used for the included Android packages.

1. Copy the unchanged archive to the device. For example, run `adb push onn-stock-passthrough-v1.0.6.zip /sdcard/Download/`.
2. Open **Magisk → Modules → Install from storage** and select the ZIP.
3. Review the installer result. Reboot with the intended HDMI path active. Leave playback idle while the audio services initialize. With both modules enabled you can hear two brief interruptions during startup.
4. Leave Zygisk as it is. Audio Bypass does not depend on Zygisk or require sideloading a separate APK.

## 4. Authorize the included picker once

First verify the package location.

```sh
adb shell pm path io.mihir.onn.formatpicker
```

The expected reply is `package:/product/app/OnnFormatPicker/OnnFormatPicker.apk`. If it is missing or points elsewhere, resolve the installation or package conflict before granting permission.

**`WRITE_SECURE_SETTINGS` grants broad settings access.** The picker needs it to persist global audio choices. Install from a trusted release or a build whose signing key you control. The boot script does not grant it automatically.

```sh
adb shell pm grant --user 0 io.mihir.onn.formatpicker android.permission.WRITE_SECURE_SETTINGS
```

This grants the permission to the primary user's picker. The root installation of Magisk and the Android permissions of the picker are separate. The watchdog needs no additional ADB grant.

## 5. Make the first selection

Open **Amlogic additional settings → Sound → Advanced sound settings → Select formats**. The following command opens the Amlogic Sound screen directly.

```sh
adb shell am start -a android.settings.SOUND_SETTINGS -p com.droidlogic.tv.settings
```

Select **Passthrough**. Leave **Watchdog** off. Reopen the dialog and check that the choice persisted, then open a fresh audio stream. Verify the live mode as well as the arriving format. A visible dialog alone confirms only that the menu resources loaded.

## Release the preference or restore the original software

**To return to normal automatic routing**, choose **Automatic** in this same picker. This releases the live preference without uninstalling the module. Changing Android's surround policy elsewhere can leave the Passthrough preference active.

**To remove the module**, perform the following steps in order.

1. Turn the watchdog off and select Automatic while the picker still has permission.
2. Revoke the grant while the package is still present.

   ```sh
   adb shell pm revoke --user 0 io.mihir.onn.formatpicker android.permission.WRITE_SECURE_SETTINGS
   ```

3. Disable or remove Audio Bypass in Magisk and reboot. The underlying menu, vendor configuration, and audio HAL become visible again. If the lossless module remains enabled, its own changes remain active.

Disabling retains module state for possible reuse. [Uninstall](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/uninstall.sh) removes the three Audio Bypass preferences. Android can retain its own surround policy, saved codec list, and vendor mode. Check these separately if you need a particular baseline.

**Source references** · [Installer checks](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/customize.sh) · [Picker permissions](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/picker/AndroidManifest.xml) · [Uninstall script](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/uninstall.sh)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

# What changes in the menu and firmware files

The module brings together four changes with different jobs. A vendor configuration selects firmware features. A resource overlay changes one sound screen. A small Android activity saves the user's choice. A modified copy of the audio HAL keeps that choice effective when the firmware handles later requests.

This separation helps explain a common symptom. The new menu can open even when the late-start HAL hook skipped activation. Each part has its own checks.

## What came with the device?

| Feature | Origin |
| --- | --- |
| Amlogic additional settings, Sound, and Advanced sound settings | The device's original settings application |
| The ability to route audio using Bypass | Amlogic firmware |
| Dolby Audio Processing and unrelated output controls | Original firmware controls. This module leaves their implementations alone |
| The five-choice **Select formats** dialog, its Manual summary, and Watchdog panel | Audio Bypass picker |
| Remembering an explicit Passthrough choice independently of vendor rewrites | Audio Bypass preference and HAL hook |
| Lossless format advertisement and DTS-HD packetization | Outside this module's scope |

## What appears where?

Magisk exposes the static files from the module's `system/` directory during boot. The audio library gets a separate late bind mount. These paths describe the active release on SNA.

| Location | Purpose |
| --- | --- |
| `/system_ext/priv-app/DroidTvSettingsTwoPanel/DroidTvSettingsTwoPanel.apk` | Original settings APK. Its hash is checked at installation. It stays in place |
| `/product/overlay/OnnManualFormats.apk` | Code-free runtime resource overlay targeting `com.droidlogic.tv.settings` |
| `/product/app/OnnFormatPicker/OnnFormatPicker.apk` | Signed Android package `io.mihir.onn.formatpicker` containing the picker and optional service |
| `/vendor/etc/aml_audio_config.json` | Magisk overlay of the vendor audio configuration |
| `/data/adb/modules/onn-stock-passthrough/` | Module scripts, DEX helper, packaged resources, and generated HAL image |
| `/vendor/lib/hw/audio.primary.amlogic.so` | Vendor path through which the running service loads the verified derived HAL |

## The vendor audio configuration

The [SNA JSON overlay](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/system/vendor/etc/aml_audio_config.json) is a complete small configuration file. The installer accepts the expected stock digest or a byte-identical copy of this overlay. It rejects an unfamiliar configuration to avoid silently combining different routing assumptions.

```json
{
    "HDMITX_Src_Select": 3,
    "HDMITX_Multi_CH_Src_Select": 4,
    "Dolby_MS12_Audio_Config": "X",
    "Passthrough_Audio_Config": 1
}
```

The two source selectors belong to this firmware's HDMI output wiring. They are independent of the menu's numeric modes. The Passthrough flag enables the vendor capability. The MS12 field is a vendor configuration value. It does not represent the on-screen Dolby Audio Processing switch. Copying these SNA selectors to a different device risks choosing an incorrect audio source.

## How one settings screen is changed

The [overlay manifest](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/overlay/AndroidManifest.xml) declares a static resource overlay with priority 10 and no executable code. Its [resource map](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/overlay/res/xml/overlays.xml) targets only `xml/advanced_sound`. The original settings application continues to host the surrounding screens.

During packaging, [build_menu.py](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/build_menu.py) reconstructs the advanced sound preference tree from the verified settings APK. It checks the expected structure, including a 15-row screen and a `ListPreference` named `surround_passthrough`. It preserves the original preference inside a nested screen so the vendor settings fragment can still find it by key.

The visible entry, `onn_select_formats`, uses an explicit Android intent to open `io.mihir.onn.formatpicker.Picker`. Referenced strings and arrays are packaged locally so the overlay can resolve the original labels. The new picker supplies its own English choices and explanatory text.

**Why use a separate dialog?** Exposing the original Manual handler could save the mode and then crash while updating two uninitialized categories. The replacement handles selection itself. Entering or leaving Manual reopens the vendor Sound activity because that screen builds its codec controls at creation. If the automatic refresh fails, reopening Sound manually refreshes those rows.

## What the picker can do

The [picker manifest](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/picker/AndroidManifest.xml) and [selection code](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/picker/Picker.java) define the permission boundary.

- The picker runs as an Android application without root. It has no launcher entry or network permission, is excluded from Recents, and disables application backup.
- Its exported activity requires the caller to hold `WRITE_SECURE_SETTINGS`. The activity ignores incoming option values. Only an on-screen selection enters the save routine.
- The picker also needs its **own** `WRITE_SECURE_SETTINGS` grant to save global values. These are separate requirements. Being able to open the dialog does not prove it can save.
- `MODIFY_AUDIO_SETTINGS` supports ordinary audio controls. The foreground service permissions cover the optional watchdog. The service is private to the package.
- The picker verifies its settings writes. It reads the existing Manual format list and leaves that list under Android's control.

## Which changes survive a reboot?

| State | Lifetime |
| --- | --- |
| Saved mode, surround policy, and codec choices | Android settings. These can outlive module removal |
| Explicit Passthrough preference, watchdog enable flag, and interval | Persist across reboots. The uninstall script removes these three keys |
| `mode-hal.so` | Cached in the module directory and checked against the expected digest before reuse |
| HAL bind mount and live preference property | Current boot. Startup reconstructs them |
| Watchdog counters | Current service lifetime only |

The systemless replacements leave the original partition files in place. Disabling the module and rebooting removes its active overlays. No ROM flash, Zygisk hook, or SELinux policy change is part of this release.

**Related reading** · [Installation and removal](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Installation-and-removal) · [Choosing an output mode](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Choosing-an-output-mode) · [Installation checks](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/customize.sh) · [Module cleanup](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/uninstall.sh)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

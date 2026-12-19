# From power-on to a working HDMI route

Audio Bypass has two startup phases. Magisk exposes the menu and vendor configuration as ordinary module files. Later, a bounded script prepares the active audio hardware abstraction layer (HAL), restarts audio, and restores the saved mode. **The appearance of the menu and the activation of the HAL hook are separate events.**

## Startup sequence on SNA

```text
Magisk exposes the configuration and menu packages
    ↓
Check both firmware fingerprints and wait for Android boot
    ↓
Import a previous Passthrough choice if the new preference is missing
    ↓
If enabled, wait for the supported lossless module to finish first
    ↓
Verify the visible HAL and prepare the matching mode-hal.so
    ↓
Clear the live preference temporarily and bind the derived image
    ↓
Restart audio and verify the replacement is mapped
    ↓
Let the normal route settle, then honor the current saved choice
    ↓
Refresh Manual profiles if needed, restore an armed watchdog, exit
```

## 1. Wait for Android and import the preference

[service.sh](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/service.sh) enters the global mount namespace with `su -M`. This lets the platform audio service see the bind mount. It checks the Android and vendor fingerprints before proceeding. It waits for `sys.boot_completed=1` in two-second steps for up to 120 seconds. A missing module directory or a `disable` or `remove` marker stops activation at the relevant checkpoints.

During installation, [customize.sh](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/customize.sh) creates `import-bypass` if the vendor mode is `3`. At boot, if `onn_audio_bypass_preference` is absent, the script initializes it to `1` when that marker exists or `0` otherwise. Subsequent boots use the saved preference. A later firmware rewrite of the vendor setting cannot rerun the import while the separate preference exists.

## 2. Identify the HAL underneath Audio Bypass

| Starting state | Action |
| --- | --- |
| No enabled lossless module | Verify the visible HAL against the accepted input digests |
| Enabled `onn-truehd-sna` at v2.6.0 | Wait up to 90 seconds for its HAL to be mapped into the vendor audio process. Allow ten more seconds for stabilization, then verify the active digest |
| Enabled lossless module at another version | Log `Hook inactive: untested TrueHD release` and stop |
| Required module never becomes ready | Log `Hook inactive: TrueHD layer not ready` and stop |

The standalone path has no separate loop waiting for HDMI capability rows. In the combined setup, the underlying lossless module has its own HDMI and playback-readiness requirements. If it waits longer than the Bypass startup window, it can load afterward while the Bypass hook remains inactive. Start with HDMI connected and playback idle, then inspect both startup logs.

## 3. Prepare the systemless image

[event.sh](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/event.sh) hashes `/vendor/lib/hw/audio.primary.amlogic.so`. The digest chooses either the stock SNA transformation or the one for the v2.6.0 lossless HAL. The expected output digest differs for each base.

The script reuses `/data/adb/modules/onn-stock-passthrough/mode-hal.so` if it already has that output digest. Otherwise it copies the verified input to a temporary file, applies the selected byte changes from [mode_delta.sh](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/mode_delta.sh), and checks the result. Only a matching result receives mode `0644`, SELinux type `vendor_file`, and the final filename. The finished image is checked again.

This cache avoids recreating the library on each normal boot. Switching the underlying HAL changes the expected output digest and requires rebuilding the cache. The script writes neither the vendor partition nor the other module's library.

## 4. Bind, restart, and verify

Before applying the new layer, startup verifies that the saved preference is `0` or `1`. It initializes `vendor.media.audiohal.onn_bypass` to `0` for this first audio startup. The saved preference remains intact.

When stacking over the lossless module, the script verifies that the HAL path is already a mount point and marks that exact mount private. This prevents the second bind mount from propagating back to its source. It then bind-mounts the derived image at the vendor HAL path and requests an `audioserver` restart.

A successful restart requires several independent observations.

1. The `audioserver` process ID changes.
2. The vendor audio process maps the expected inode at the vendor HAL path. The script checks `/proc/<pid>/maps` for `android.hardware.audio.service-droidlogic`.
3. The Android `media.audio_policy` service is registered.
4. After a further two seconds, the audio server still has the same new process ID and the expected image remains mapped.

The loop allows up to 14 one-second checks plus the stability check. If restart verification fails, the script compares the visible file's device number and inode with its own derived image. Only when they match does it attempt to unmount that layer and restart audio on the underlying file.

## 5. Restore Passthrough through a real transition

**Why start with the live preference cleared?** During development, entering Bypass too early could leave HDMI connected to the previous compressed-audio source. A stereo PCM stream could then be silent even while the HAL reported Bypass.

The release lets the firmware acquire its normal source first. After verification it waits six seconds, reads the saved choice again, and requests an explicit transition into Bypass when selected. This runs the vendor's normal source-switching logic. A later audio service recreation during the same boot uses the already established live preference.

The script checks the choice again after requesting Bypass. If it is still active, the vendor setting is brought back to `3` if necessary. If the user changed their mind while the helper was starting, the script sends the release request instead.

## 6. Refresh Manual formats and exit

When Android policy is Manual, [SetParam](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/SetParam.java) checks Android's live force-use state and reapplies the saved format list, including an empty list. It briefly toggles the in-memory E-AC-3 flag and restores its original value in a `finally` block. This refreshes stale HDMI profiles after the audio restart without rewriting the saved list.

The script logs the loaded base. If Passthrough and the watchdog are both selected, it requests the private foreground service for user 0. The script then exits. Ordinary mode enforcement requires no persistent shell loop.

## How to read a partial startup

| Observation | What it establishes |
| --- | --- |
| Picker opens | Menu packages are visible |
| `mode-hal.so` exists | A derived file exists, possibly from an earlier boot |
| `Loaded stock HDMI mode hook` or `Loaded truehd HDMI mode hook` | The startup sequence reached the loaded state. Check for separate Manual or watchdog warnings |
| `Hook inactive` | The reported step did not complete. Inspect mappings and live state to determine how far startup got |
| `Manual HDMI refresh unavailable` | Manual refresh failed after the native restart. The script can still report the hook loaded |

An early check can stop the script before mounting. A later preference-application failure can occur after the library has already been verified and mounted. The automatic unmount recovery specifically covers restart verification failures.

**Related reading** · [Menu and firmware files](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Menu-and-firmware-files) · [Startup order](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/service.sh) · [Mount and recovery checks](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/event.sh)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

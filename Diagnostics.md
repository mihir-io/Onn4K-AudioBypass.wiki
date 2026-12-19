# Diagnosing a mode reset or silent output

Begin with the symptom. A checked radio button, a live Bypass mode, and an audible bitstream each answer a different question. Establish which one is missing before changing settings or enabling the watchdog.

These checks read state. They do not change the output mode, restart services, or clear logs. Run `adb shell` on an authorized connection first. Run the remaining commands in that Android shell. If several devices are connected, choose the intended one with `adb -s SERIAL shell`.

## 1. Did the menu and permission load?

```sh
getprop ro.product.device
getprop ro.build.fingerprint
getprop ro.vendor.build.fingerprint
pm path io.mihir.onn.formatpicker
cmd overlay list --user 0 com.droidlogic.tv.settings
dumpsys package io.mihir.onn.formatpicker | grep WRITE_SECURE_SETTINGS
```

On the SNA release, look for `/product/app/OnnFormatPicker/OnnFormatPicker.apk` and an enabled overlay named `io.mihir.onn.audiobypass.formats`. In the package dump, distinguish a requested permission from a granted permission. Look for `granted=true` on the relevant permission entry.

- **No Select formats dialog** · Check both APKs, the active overlay, and whether the exact firmware is supported.
- **Dialog opens but cannot save** · Verify the permission for user 0 and check the picker log. Follow [Installation and removal](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Installation-and-removal) if the grant is missing.
- **Manual codec controls appear stale** · Back out and reopen the Amlogic Sound screen. Its rows are built when that activity starts.

## 2. What is saved?

```sh
settings get global onn_audio_bypass_preference
settings get global db_id_droidlogic_audio_digital_mode
settings get global encoded_surround_output
settings get global encoded_surround_output_enabled_formats
settings get global onn_audio_watchdog_enabled
settings get global onn_audio_watchdog_seconds
```

A normal fresh Passthrough selection gives `1`, `3`, and `0` for the first three queries. The vendor value can subsequently change. Android's policy can also change when editing codecs elsewhere. The first key records the explicit choice. See [Choosing an output mode](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Choosing-an-output-mode) for the other combinations.

## 3. Was the hook loaded?

```sh
getprop sys.boot_completed
logcat -d -s onn-audio-bypass:I OnnFormats:W
```

Look at the current boot and the order of messages. The absence of a line can also mean the log buffer rotated. On the combined release, `logcat -d -s onn-truehd-sna:I` shows the earlier initialization of the underlying lossless module.

| Log text | What to check |
| --- | --- |
| `Loaded stock HDMI mode hook` | The standalone startup reached the loaded state |
| `Loaded truehd HDMI mode hook` | The combined startup reached the loaded state |
| `firmware changed` or `boot timeout` | Compare both fingerprints and check Android boot completion |
| `untested TrueHD release` | Verify the enabled companion version. SNA v1.0.6 expects v2.6.0 |
| `TrueHD layer not ready` | Check whether the lower module was waiting for HDMI or an idle playback window |
| `unexpected TrueHD image` or `unrecognized HAL or failed integrity check` | Compare the active image, any competing overlays, and the verified input hashes |
| `audio startup failed` | Check whether the new audio process mapped the derived file and whether the service rolled back |
| `Manual HDMI refresh unavailable` | Reopen the Manual settings and check the active profiles. The native layer can still be loaded |
| `Optional watchdog did not start` | Check the saved preferences, permission, and actual service state separately |

## 4. What is live right now?

Enter the root shell in Magisk's global mount namespace with `su -M`. Keep the same shell for the following two blocks.

```sh
M=/data/adb/modules/onn-stock-passthrough
cat "$M/module.prop"
getprop vendor.media.audiohal.onn_bypass
CLASSPATH="$M/setparam.dex" app_process / SetParam
```

Calling [SetParam](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/SetParam.java) **without arguments** only queries `digital_output_format`. Supplying a parameter can change audio state, so leave the command exactly as shown for inspection. The property normally reads `1` for protection and `0` when released. An empty result merits checking root access and startup status.

| Saved preference | Live property | HAL reply | Interpretation |
| --- | --- | --- | --- |
| `1` | `1` | `bypass` | The saved and live controls agree. Continue to stream checks if audio is wrong |
| `1` | `0` or absent | `auto` | The choice exists but protection may still be initializing, inactive, or released by another action |
| `1` | `1` | Other mode | Capture the timing and inspect the active HAL. If persistent, this is the kind of drift a watchdog can detect |
| `0` | `0` | `auto` | Normal unlocked result for Automatic. Manual and Always can also report Auto |
| `0` | `0` | `bypass` | The transport is currently Bypass without a saved lock. A future ordinary request can change it |

### Verify the active file and running process

```sh
LIB=/vendor/lib/hw/audio.primary.amlogic.so
sha256sum "$M/mode-hal.so" "$LIB"
stat -c '%d:%i %n' "$M/mode-hal.so" "$LIB"
grep -F " $LIB " /proc/self/mountinfo
pid=$(pidof android.hardware.audio.service-droidlogic)
if [ -n "$pid" ]; then
    grep -F "$LIB" /proc/"$pid"/maps
fi
```

With Audio Bypass active, the derived image and the visible HAL should match. Compare the inode from `stat` with field five of the process mappings. Several segments for one file are normal. A cache file on disk alone does not prove that a running process uses it.

On a combined installation, the stored library at `/data/adb/modules/onn-truehd-sna/audio.primary.amlogic.so` should retain its own underlying digest. It is expected to differ from the upper Bypass image.

## 5. Does HDMI carry the intended audio?

While a fresh stream is playing, use the root shell to compare the reported sink capabilities and transmitter configuration.

```sh
cat /sys/class/amhdmitx/amhdmitx0/aud_cap
cat /sys/class/amhdmitx/amhdmitx0/hdmitx_basic_config | grep -iE 'audio|samrate'
cat /sys/class/amhdmitx/amhdmitx0/hdmitx_pkt_dump | grep -iE 'AUDI.channel_count|AUDI.channel_allocation'
exit
```

Back in the ordinary Android shell, inspect the audio stream and the most recent routing decisions.

```sh
dumpsys media.audio_flinger | grep -iE 'digital_audio_mode|HAL format|Last write|Frames written|Underruns|spdif_b format'
logcat -d -t 2000 -v time | grep -iE 'get_sink_format|hal_internal_format|digital_mode|hdmitx_audio_notify_callback' | tail -40
dumpsys activity service io.mihir.onn.formatpicker/.Watchdog
```

Look for an active track with a frame counter that advances across readings. An idle configuration or an old event can describe the previous track. Compare the HAL input with the internal format, output mode, and currently received signal. A carrier's channel count can describe transport slots rather than decoded program channels.

## A short example of a healthy standalone session

The following values can all occur together after selecting Passthrough. They illustrate why enabling the watchdog or changing codecs is often unnecessary.

```text
onn_audio_bypass_preference             1
db_id_droidlogic_audio_digital_mode      3
encoded_surround_output                 0
vendor.media.audiohal.onn_bypass        1
digital_output_format                   bypass
onn_audio_watchdog_enabled              0
```

Here Android is detecting formats automatically, the vendor transport is protected, and no timer is running. To determine whether the track is PCM or a bitstream, continue with the active output checks. None of these six values identifies the payload.

## Troubleshoot by symptom

| Symptom | Next step |
| --- | --- |
| Android shows Automatic after choosing Passthrough | Check the explicit preference and live mode. Android Automatic is the normal initial policy for Passthrough |
| An external mode change will not stick | Choose another mode **in the Amlogic picker** to release protection first |
| Bypass holds but the destination reports PCM | Determine whether the player already decoded the source. Check [Audio formats and the lossless module](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Audio-formats-and-the-lossless-module) |
| Sound disappears after an audio restart | Check whether a new audio track actually opened. If pause and play do not recreate it, exit playback and reopen the title |
| Mode says Bypass but PCM is silent after startup | Verify the transmitter source and active writer. A controlled Automatic-to-Passthrough transition through the menu can distinguish a stale source from a lost preference |
| The watchdog shows On but no service is found | Verify the grant and startup status. Check again once the route settles. Off and Standby normally have no service |
| Corrections remain at zero | A working native hook can handle ordinary resets before the watchdog sees them. Compare successive `checks` values |

For a useful report include the firmware, active module versions, saved values, live property, mode reply, image digests, input format, output format, and the event that preceded the problem. Share only the relevant log excerpt and remove personal identifiers, network addresses, and media paths.

**Related reading** · [Boot and HAL loading](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Boot-and-HAL-loading) · [How Passthrough stays selected](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/How-Passthrough-stays-selected) · [Optional watchdog](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Optional-watchdog)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

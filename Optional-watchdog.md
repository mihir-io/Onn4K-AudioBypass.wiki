# Optional Passthrough watchdog

**Leave the watchdog off for normal use.** The native HAL hook handles mode changes when they occur. The optional watchdog adds a second check for cases where the reported transport escapes Bypass after an explicit Passthrough selection.

The distinction is practical. If the live mode changes to Auto on its own, the watchdog can request Bypass again. If the mode still reads Bypass but the stream is silent, shortening the interval will not repair it.

## Set the interval

1. Open **Amlogic additional settings → Sound → Advanced sound settings → Select formats → Watchdog**.
2. Choose a check interval of **2, 5, 10, 30, or 60 seconds**. The default is **10 seconds**. An absent or unrecognized interval also resolves to 10.
3. Switch **Enable watchdog** on if needed. The two controls save independently and take effect immediately.
4. Press Back or Left to return to the format list. The focus returns to the Watchdog row. No reboot is needed.

You can change the interval while the service is off. Selecting another audio mode stops the checks and retains the interval. Selecting Passthrough again starts them if the watchdog remains enabled and the picker has permission.

| Row in the picker | Saved settings | Expected behavior |
| --- | --- | --- |
| Off | Watchdog disabled | No polling service in any mode. The native hook can still protect Passthrough |
| Standby | Watchdog enabled, Passthrough released | No polling service. The saved interval is ready for the next Passthrough selection |
| On | Watchdog enabled, Passthrough selected | A single foreground service should run if the required permission is present |

The row is computed from saved values. Confirm that a service is running before treating **On** as evidence of actual checks.

## What happens on each check

The [service](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/picker/Watchdog.java) requires three conditions to stay armed. Both `onn_audio_watchdog_enabled` and `onn_audio_bypass_preference` must be `1`, and the picker must hold `WRITE_SECURE_SETTINGS`. If a condition no longer holds, the service stops.

1. After the selected delay, the service reads `digital_output_format` through Android's AudioManager.
2. A valid `bypass` response ends the check without a mode write. An absent, malformed, or unavailable response is treated as a failed read. The service avoids guessing at a mode when there is no usable reply.
3. A nonempty mode other than Bypass causes another check of the arming conditions. If still armed, the service sends the same paired Bypass request used by the picker.
4. It reads the mode back immediately. A confirmed `digital_output_format=bypass` increments the correction counter. An unsuccessful confirmation increments the failure counter.
5. It schedules the next delay. Android sleep, scheduling load, or a busy audio service can extend the interval. A two-second setting cannot guarantee recovery within two seconds.

The picker and watchdog run on the same main looper. Restarting the service for an interval change cancels the existing pending callback before scheduling another. A low-importance ongoing notification identifies the service and interval. After a successful module startup, the boot script requests the service again only when both saved preferences are active.

## Inspect the counters

Run from the host with ADB connected. These commands only read state.

```sh
adb shell settings get global onn_audio_bypass_preference
adb shell settings get global onn_audio_watchdog_enabled
adb shell settings get global onn_audio_watchdog_seconds
adb shell dumpsys activity service io.mihir.onn.formatpicker/.Watchdog
```

On a fresh installation a missing watchdog setting means Off and a missing interval means 10 seconds. A stopped service normally has no matching entry in the service dump.

| Field | How to interpret it |
| --- | --- |
| `interval` | Effective delay in seconds for this service instance |
| `checks` | Number of attempted checks while armed |
| `corrections` | Reapplication attempts followed by a confirmed Bypass reply |
| `failures` | Failed queries, exceptions, or failed correction confirmations. A service restart can temporarily raise this value |
| `lastMode` | Mode read at the beginning of the latest check. It can still show the previous mode immediately after a successful correction |
| `lastCheckMs` | Elapsed time since device boot at the last check, in milliseconds. Use it as a timestamp when comparing successive dumps |

**Example.** If `checks` rises while `corrections` and `failures` stay at zero, the watchdog has not needed to intervene. That is consistent with the native hook already protecting the route. If corrections keep rising, check the active HAL image and mode transitions before reducing the interval.

## CPU, storage, and limitations

The watchdog uses an in-process Android timer without a wake lock. Each check uses the existing audio API. It launches no shell command and produces no module file write or log message per tick. The counters are held in memory and disappear when the service instance ends. Changing a saved preference does write a setting.

The service can observe the reported transport mode. It cannot identify the source codec, detect an incorrect HDMI payload, measure lip sync, determine whether audio is audible, or recreate an audio track discarded by a player. If those are the symptoms, leave the interval alone and investigate the stream itself.

### Measurements from the SNA release checks

The figures below cover the **entire picker process** during two observation windows, including diagnostic calls. CPU time came from the process's user and system ticks at 100 ticks per second. The figures exclude the audio HAL, audio server, and playback process.

| Configuration | Observed intervals | Picker CPU time | Approximate share of one core |
| --- | --- | --- | --- |
| Standalone, 30-second setting | 30.021–30.026 seconds over four intervals | 0.01 seconds in 122.22 seconds | 0.008% |
| Combined, 60-second setting | 60.033–60.045 seconds over nine intervals | 0.07 seconds in 605.88 seconds | 0.012% |

Neither observation window recorded a correction or failure. These very small samples have limited clock resolution. They cannot establish a difference in efficiency between the intervals or predict consumption at two seconds.

Separate recovery checks deliberately cleared the live preference while the saved Passthrough choice remained active. The service restored Bypass at both the two-second and five-second settings. In contrast, an ordinary Auto request with a working hook left Bypass active without a correction. The longer-interval measurements covered timing during playback and did not inject a fault.

**Source references** · [Watchdog service](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/picker/Watchdog.java) · [Picker controls](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/picker/Picker.java) · [Boot restoration](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/module/service.sh) · [How Passthrough stays selected](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/How-Passthrough-stays-selected)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

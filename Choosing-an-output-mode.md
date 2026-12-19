# Choosing an output mode

Open **Amlogic additional settings → Sound → Advanced sound settings → Select formats**. The selected radio button shows the preference the picker recognizes. Moving the highlight changes focus. Selecting a row applies that choice and returns to Sound. Back or Left leaves the list without saving a new mode.

## Pick the outcome you want

| Choice | Use it when… | What to expect |
| --- | --- | --- |
| **Automatic** | You want the firmware to negotiate the output | Releases the Passthrough preference. The firmware can forward, decode, or convert audio according to its normal rules |
| **None** | You want Android to avoid encoded surround | Requests Android's Never policy and PCM output. The available PCM channel layouts still depend on audio policy |
| **Passthrough** | You want the firmware to keep an eligible incoming format | Protects the Bypass transport against ordinary mode resets. Android initially uses Automatic for its codec policy |
| **Always** | You have a specific reason to assume all surround formats are usable | Requests the firmware's full surround format list. An unsupported stream can produce silence. This choice cannot add decoding capabilities |
| **Manual** | You want to choose which encoded formats Android offers | Releases the protected Bypass preference, then uses the saved format switches. The live transport can report Auto with those restrictions |

**Always** and **Passthrough** answer different questions. Always changes the assumptions Android makes about format support. Passthrough changes how the vendor audio system handles the stream that reaches it.

## Translate the numbers

Three settings and a live report describe different parts of the same decision. The table gives the initial state requested by the picker and the expected live result after the route settles.

| Picker choice | Vendor mode | Android policy | Passthrough preference | Typical HAL report |
| --- | --- | --- | --- | --- |
| Automatic | `1` | `0` Auto | `0` | Auto |
| None | `0` | `1` Never | `0` | PCM |
| Passthrough | `3` | `0` Auto | `1` | Bypass |
| Always | `4` | `2` Always | `0` | Auto with full list |
| Manual | `2` | `3` Manual | `0` | Auto with saved list |

| Meaning | Name |
| --- | --- |
| Vendor's saved menu value | `db_id_droidlogic_audio_digital_mode` |
| Android's surround policy | `encoded_surround_output` |
| Explicit Passthrough preference | `onn_audio_bypass_preference` |
| Android's saved codec IDs | `encoded_surround_output_enabled_formats` |
| Live HAL mode query | `digital_output_format` |

A value of `3` means Passthrough in the vendor setting and Manual in Android's policy. The HAL uses yet another numbering system for requests. For example, `hdmi_format=6` requests Bypass.

## How the picker decides which row to check

On opening, the picker first reads the explicit Passthrough preference. If that preference is missing, it uses the vendor's saved Passthrough choice as a fallback. When the preference is active it checks Passthrough even if firmware has rewritten the vendor value.

Otherwise it translates Android's policy to None, Always, Manual, or Automatic. This gives the dialog a defined selection for a Manual policy set elsewhere. It also explains how a stale vendor value can disagree with the checked row.

### What happens when you select a row

1. The picker checks its permission, remembers the previous selection and policy, and reads the existing format list.
2. It saves the new explicit preference and vendor mode. Each saved integer is read back to check persistence.
3. Selecting Passthrough sends a paired request that sets the live preference and selects Bypass. Leaving Passthrough sends a paired release and Auto request. This ordering lets the HAL see the user's choice before Android reacts to a policy change.
4. If the Android policy changes, the picker saves it so the normal observer can act. Reselecting an already active Manual policy explicitly reapplies the saved list. Reselecting None can send the PCM request directly.
5. The picker updates the optional watchdog. Entering or leaving Manual also recreates the Sound screen so the codec rows can appear or disappear.

A failed settings write triggers an attempt to restore the previous selection and policy. The picker reports the failure. Recheck both the saved choice and live mode afterward because a failed rollback can leave them different.

## Manual choices and Passthrough together

The picker reads Android's existing format list. It never rewrites that list. The **Saved manual formats** line summarizes recognized IDs even when another policy is active.

| ID | Picker label | Meaning |
| --- | --- | --- |
| `5` | AC-3 | Dolby Digital |
| `6` | DD+ | Dolby Digital Plus |
| `18` | Atmos | E-AC-3 JOC in this summary. This label does not prove that every Atmos transport is supported |
| `14` | TrueHD | Dolby TrueHD |
| `7` | DTS | DTS core |
| `8` | DTS-HD | DTS-HD |

The summary only recognizes the IDs above. Check the underlying list if a value appears to be missing. A saved ID cannot prove that the current HDMI path supports it.

**To use Manual with normal vendor routing**, choose Manual in the Amlogic picker, then edit the switches on the Sound screen.

**To keep Bypass while restricting individual formats**, select Passthrough in the picker first. Then use Android's separate surround controls to apply Manual restrictions. The native hook allows the firmware to parse that list while retaining the selected transport. Selecting Manual in the Amlogic picker itself releases Bypass.

**To return to fully automatic behavior**, select Automatic in the Amlogic picker. Changing only Android's format policy elsewhere can leave the explicit Bypass preference active.

**Related reading** · [Installation and removal](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Installation-and-removal) · [Picker selection logic](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/picker/Picker.java) · [HAL handling of Manual requests](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/hal/mode.S)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

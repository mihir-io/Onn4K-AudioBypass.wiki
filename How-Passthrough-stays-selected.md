# How Passthrough stays selected

An ordinary Auto request can come from the firmware while it rebuilds an audio route. The request alone gives no indication that the user opened the menu and chose Automatic. Audio Bypass records that decision separately, then consults it when the HAL is about to change modes.

## Two copies of one decision

| State | Storage | Purpose |
| --- | --- | --- |
| Saved intent | Android global setting `onn_audio_bypass_preference` | Remembers whether the user explicitly selected Passthrough. Survives a reboot |
| Live preference | Vendor property `vendor.media.audiohal.onn_bypass` | Lets the HAL check the decision synchronously. Survives audio service recreation within the same boot |

Both use `1` for protected Passthrough and `0` to allow normal mode selection. The live value is separate from the HAL's current mode. The firmware can be in Bypass with the preference released, or in a transient startup state before the saved choice has been applied.

This distinction matters after reboot. Android retains the saved setting. The late-start script deliberately starts the first route with the live preference cleared and then applies the saved selection. See [Boot and HAL loading](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Boot-and-HAL-loading) for the reason.

## What counts as an explicit choice?

The picker sends two parameters in a single audio request. The HAL recognizes an exact pair before processing the ordinary mode change.

| Incoming request | Effect on the live preference | Effect on the requested transport |
| --- | --- | --- |
| `onn_menu_bypass=1;hdmi_format=6` | Set to `1` | Select Bypass |
| `onn_menu_bypass=0;hdmi_format=5` | Set to `0` | Release protection and ask for Auto |
| `hdmi_format=5` alone | No preference change | With protection active, keep Bypass |
| `hdmi_format=6` alone | No preference change | Can select Bypass without protecting it against the next request |
| Mismatched or unrecognized pair | No preference change | Apply ordinary handling for the requested value, including any active protection |

This table describes the internal interface. Use the picker for a lasting change. An audio parameter can affect the live state without updating the Android preference. The paired values distinguish the module's normal requests from incidental mode changes. Another caller with equivalent audio control access could send the same values.

## Three points in the native audio library

[mode.S](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/hal/mode.S) supplies three small Thumb routines. The [generator](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/hal/build_mode.py) verifies the original instructions and adds branches to those routines on each supported SNA input image. The addresses below identify code in the verified build and are useful when reviewing the source.

| Entry | SNA virtual address | What it does |
| --- | --- | --- |
| `init` | `0x7992c` | When the audio device is created, retain the original initial value unless the live preference is active. In that case initialize the transport to Bypass |
| `request` | `0x7a950` | Parse the optional paired command and apply the live preference to ordinary HDMI mode requests before the firmware processes them |
| `manual` | `0x7a97c` | Preserve the firmware's Manual list handling while choosing which transport value it stores |

### Ordinary requests

With the live preference clear, the stock decision proceeds. With protection active, the handler substitutes Bypass for these specific incoming mode values.

| HAL request | Normal meaning | Protected result |
| --- | --- | --- |
| `0` | PCM | `6` Bypass |
| `4` | Dolby Digital output mode | `6` Bypass |
| `5` | Automatic | `6` Bypass |
| `6` | Bypass | Remains Bypass |
| `7` | Apply Manual formats | Continues into the Manual path described below |

Other values pass on to the firmware's own handling. The hook does not convert every integer into a valid mode. The table concerns **mode requests**. It does not turn a PCM audio buffer into a compressed bitstream.

### The Manual request requires special handling

The firmware uses a separate route to parse `hal_param_digital_audio_subformat`. Its normal completion can store Auto even when Bypass was selected. Simply blocking every Manual request would discard legitimate codec edits.

The added `manual` routine leaves list processing available. It substitutes Bypass at the transport store when the preference is active. With the preference released, the firmware retains its normal behavior. This is why editing Android's codec switches can have an effect while the live transport remains Bypass.

## Worked sequence

1. Select **Passthrough**. The picker records the choice, and the paired request changes the live value to `1` and the mode to Bypass.
2. A route update requests Auto. The request handler sees `1` and passes Bypass into the existing mode logic. It never has to wait for playback to start.
3. Android reapplies a Manual list. The vendor still processes the list. The separate Manual hook preserves Bypass at the final store.
4. The audio service is recreated. The constructor sees the retained live value and selects Bypass. Any player that lost its audio track may still have to reopen it.
5. Choose **Automatic** in the picker. The release pair clears the live value before Auto is processed. The next ordinary firmware request follows the normal path.

## Why this has little work to do during playback

These hooks run on initialization and mode changes. There is no new callback on each audio frame, no stream-open polling loop, and no timer inside the HAL. The transport decision reads a runtime property. It does not query Android's settings database on every write.

This design covers the three identified paths in the verified library. A changed firmware implementation, an unexpected path around those stores, or an inactive overlay would need separate diagnosis. The optional watchdog can only help if the reported mode actually changes.

**Source references** · [Native routines](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/hal/mode.S) · [Picker commands](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/picker/Picker.java) · [Mode emulation](https://github.com/mihir-io/Onn4K-AudioBypass/blob/v1.0.6/src/hal/test_mode.py) · [Choosing an output mode](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Choosing-an-output-mode)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

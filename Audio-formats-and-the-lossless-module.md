# Audio formats and the lossless module

**Audio Bypass controls the transport mode.** The source still determines what data enters Android. The active audio policy and firmware determine which formats can travel over HDMI. Preserving the chosen mode helps keep these decisions stable, but it cannot turn decoded samples back into the original compressed stream.

## Predict the output from the input

Start by identifying the audio handed to the HAL. A label in the source file only tells you what was available before selection, decoding, or conversion.

| Audio handed to Android | What Bypass can preserve | What could change the outcome |
| --- | --- | --- |
| Dolby Digital (AC-3) | An eligible AC-3 stream can arrive as Dolby Digital | Upstream conversion or a player that decodes it before output |
| Dolby Digital Plus (E-AC-3) | A supported E-AC-3 stream can arrive as DD+ | Android format restrictions, destination capabilities, or a different selected track |
| Core DTS | A compatible DTS stream can stay DTS | A missing DTS capability may require decoding to PCM |
| Decoded stereo or multichannel PCM | The delivered PCM layout when the route accepts it | Channel limits, downmixing, audio policy, or processing that occurred before the HAL |
| Raw TrueHD or DTS-HD | A lossless bitstream when the necessary device path and destination support are present | The stock raw path may lack the required routing or packaging. Audio Bypass alone does not add them |
| A player-built IEC 61937 stream | The compressed payload already prepared by the player | The player must construct valid bursts and Android must accept the carrier. The output writer still needs to select the correct format |

The earlier standalone implementation demonstrated AC-3, E-AC-3, core DTS, and PCM layouts up to 7.1 on suitable input. These are examples of possible outputs. An identical codec label at both ends establishes format continuity. Proving byte-for-byte identity would require comparing the compressed payloads.

### Example 1 · Why an AC-3 track might become DD+

The firmware's normal processing can decode or encode audio when it chooses a route. If Android receives AC-3 and the destination reports DD+, the format changed downstream of the Android input. Bypass can help preserve the original AC-3 when that stream is eligible. If Android already received DD+, find the conversion upstream.

### Example 2 · Why PCM can be the correct answer

A player can decode 7.1 audio itself and submit eight PCM channels. A Bypass route can carry those samples over HDMI. The destination then identifies PCM. Check the original channel layout, sample rate, bit depth, and any downmix before drawing conclusions about fidelity. The presence of eight channel positions alone cannot establish the source codec or sample accuracy.

### Example 3 · Why a high-definition DTS track can arrive as ordinary DTS

Many DTS-HD MA tracks contain a backward-compatible DTS core. If only that core reaches the HAL, passing it through correctly produces DTS. A separate possibility is that Android opened a raw DTS-HD output and the downstream transport discarded the HD extension. Distinguish the two cases by comparing the player's chosen output, the HAL's internal format, and the arriving decoder format.

## Which module owns each part?

| Function | Audio Bypass v1.0.6 | TrueHD/DTS-HD MA v2.6.0 on SNA |
| --- | --- | --- |
| Five-choice Amlogic picker | Provides it | Leaves the picker to Audio Bypass |
| Persistent Passthrough selection and optional watchdog | Owns both | Runs independently in native Auto |
| HDMI encoded profiles and Manual capability filtering | Preserves Manual list processing through its own restart | Changes the policy and HAL checks for the connected HDMI path |
| TrueHD in native Auto | Leaves the codec decision to the underlying HAL | Enables use of the existing eligible TrueHD path |
| Packaging raw DTS-HD frames | Leaves the compressed data path to the underlying firmware | Can package eligible raw DTS-HD as IEC 61937 type IV |
| Multichannel PCM | Can carry suitable PCM in Bypass | Adjusts the native Auto route and conditional Dolby decoder channel limit |

You can use either module alone. If the goal is native lossless routing on SNA while leaving the firmware in Automatic, start with the [lossless module](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki). If the goal is retaining Passthrough across ordinary firmware mode changes, Audio Bypass supplies that behavior.

## How the two overlays coexist

```text
Stock SNA audio.primary.amlogic.so
    ├── Audio Bypass alone → derived stock HAL
    └── TrueHD/DTS-HD v2.6.0 → lossless HAL
                                └── Audio Bypass → derived combined HAL
```

Only one HAL file is visible at the vendor library path at any moment. With both modules active, the upper image is built **from** the verified lossless HAL. It includes the earlier code changes as well as the mode hook. The lower module retains ownership of its own stored HAL, audio policy XML, and decoder overlay.

The underlying module initializes first. Audio Bypass waits for its mapping, verifies the digest, creates or reuses the combined image, and restarts audio. Both modules can refresh Manual profiles because each can trigger a separate restart. Neither helper needs to rewrite the user's saved codec list.

For updates, follow the order in [Installation and removal](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Installation-and-removal). A future lossless version with different HAL bytes needs a separately verified Audio Bypass transformation. The package version and actual input digest both matter.

## Verify a change without losing the baseline

Keep the selected track and HDMI route fixed. Start with the watchdog off, open a fresh stream in Automatic, and record the input and output. Repeat through the picker in Passthrough. If Android's input changed between runs, the comparison includes an upstream change. If the input stayed the same and the output changed, investigate the firmware routing and processing.

After a service restart, a retained Bypass preference can coexist with a closed audio track. Reopen playback before assuming that the mode reset. Confirm continuous sound, channel placement, and synchronization separately from the format label.

**Related reading** · [Choosing an output mode](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Choosing-an-output-mode) · [Boot and HAL loading](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Boot-and-HAL-loading) · [Lossless HDMI signal path](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/HDMI-signal-path) · [DTS-HD framing](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/DTS-HD-packetization)

---

[Audio Bypass field guide](https://github.com/mihir-io/Onn4K-AudioBypass/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-AudioBypass/tree/v1.0.6)

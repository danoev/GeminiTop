# 03 · Can the factory Panasonic accept RoadTop stereo audio?

**Active research · 31 December 2026 · Hardware, coding and measured delay**

The first question is whether the original radio can select and play the RoadTop’s physical stereo output as an independent AUX source. The wider goal is responsive audio through the original Harman Kardon system with factory DAB still on RADIO. Keep MEDIA selection, controls, camera, microphone, prompts and warning priority usable.

## Match the radio first

| Item | Reference installation |
|---|---|
| Vehicle | 2016 UK W176 facelift A45, 176.052 |
| Radio | Panasonic Audio 20 CD NTG5\*1, ECE, code 522, HU5S1 |
| Assembly and hardware | A246 900 38 18 /001 and A246 901 11 06 /001 |
| Application and diagnostic variant | A176 902 85 01, 160410, `Entry_CY15_8_R2`, `027207` |
| Audio chain | External 10-channel Harman Kardon, MOST150, factory DAB and wired CarPlay |
| Screen | RoadTop S7-QA 12.3-inch v2.0.61, MCU Z-2.01-250521 |

## What has actually happened

- **CONFIRMED by owner report** — The earlier rear Quadlock attempt yielded no usable factory AUX playback. Selecting RoadTop’s “Activate AUX” also produced no usable result. No diagnostic acknowledgement or before-and-after coding comparison is available. Bluetooth and USB conversion have produced objectionable delay.
- **CONFIRMED by installed static analysis** — The [captured .61 library](https://github.com/danoev/GeminiTop/blob/1d0b97e3584b45b0f44b79a3abdee49ebb4528b1/docs/platform/w176-installed-mcu-static-trace.md) has an internal `Setting::sendAuxActivation(bool)` request (static address `0x426952d8`, library SHA-256 `a45b1b92e8e5fcc224758dac1f6c57b2ab82a468db5bc15dcd53103a382f55b4`). The project’s follow-up analysis distinguishes it from automatic source selection and the Bluetooth routing setting. It cannot show what the decoder sent to this car or what the radio accepted.
- **REFERENCE ONLY** — [MBito lists AUX Enable for W176](https://mbito.app/pages/car-models/w176). [KUFATEC excludes code 522 from kit 45944](https://kufatec.com/en/kufatec-complete-set-aux-in-icon-activator-for-mercedes-benz-ntg5/45944). Their claims cover different products. Neither settles this radio. Treat other head units, including W205 HU5 examples, separately.
- **UNKNOWN** — Exact coding support, a populated line-level input, independent stereo playback and the share of the delay caused by each stage. Current decision **hold further wiring and coding**.

## Focused hardware and software investigation

| Question | Evidence that would advance the decision |
|---|---|
| Can this variant expose AUX? | Connected-app availability and restrictions, matching diagnostic definition or supplier confirmation. Record separately any accepted change, persisted readback and selectable factory MEDIA entry. RoadTop’s own menu is insufficient. |
| Does an electrical input exist? | Check Mercedes PE82.60-P-2000-97IAC and GF82.60-P-3122KNM for applicability. Compare with the earlier 510/523 drawing only as a control. Require connector identity, viewing direction, left, right, signal return and evidence of a populated path on this revision. An isolated AUX label near video is ambiguous. |
| Does it play? | Seek a matching demonstration of separate left and right signals on factory AUX with Bluetooth audio and USB conversion excluded. Verify silence on pause, stock volume, DAB reselection and return to MEDIA. |
| Would it improve responsiveness? | Compare the same trigger across factory wired CarPlay, existing Bluetooth, USB conversion and the isolated RoadTop output where available. Separate media, navigation, Siri and calls. Log repeats, spread, dropouts, ducking, microphone and resume. |

**Decision rule.** An activation listing alone leaves AUX unproven. Matching radio support and a verified electrical path justify designing a reversible trial. Reserve “working” for isolated stereo playback. Reserve “unsupported” for positive evidence of an applicable exclusion or missing path, scoped to the exact product and revision. Do not infer either result from silence.

## If AUX cannot be established

Rank alternatives in parallel. For each give the exact part or interface, supported variant, audio direction, independent source selection, retention or losses, delay evidence, UK fitted cost with date, coding and recovery needs. Mark unverified items and disqualifiers explicitly.

- Factory wired CarPlay is an existing comparison and fallback. It runs a different projection session.
- Check whether a separate MOST150 source can be discovered and selected on this Audio 20 while DAB remains intact. An optical amplifier output converter does not establish an input. Connector colour alone does not identify S/PDIF.
- Evaluate an OEM alternative radio or COMAND retrofit and a genuinely integrated aftermarket replacement. Document harness, amplifier interface, controls, camera, microphone, warning handling, display compatibility and whether the RoadTop would stay.
- Keep the received Fuba tuner as a deferred bench option. Substituting its programme on RADIO would fail the separate-source requirement. Do not purchase or modify hardware on this basis.

**Deliver** a source-by-source verdict, diagram references, an isolated latency comparison or measurement plan, a ranked alternative table and one next action. Leave CE Adapter Box, current coding, USB media and the optical ring unchanged. No unverified pin assignment, coding operation or disassembly is requested.

## Contribute a result

For positive and negative results, report the exact head unit and software, evidence source, tool and version, which menu changed, how stereo or delay was checked, what still worked and whether the original setup was restored. A redacted account of a single verified prerequisite is useful.

[How to contribute](../../CONTRIBUTING.md#current-project-priorities) · [Platform evidence](w176-platform.md) · [Separate illumination investigation](w176-illumination.md)

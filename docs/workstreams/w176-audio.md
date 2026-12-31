# 03 · Which audio route is playing and how long does it take?

**31 December 2026 · Round 3 offline verification complete · Vehicle measurements pending**

Pause the conventional Quadlock AUX retrofit. The code 522 drawing gives us a reason to stop using the earlier pin assignments. The priority is to identify the current media sender and measure playback delay against factory wired CarPlay. Keep the two sources selectable, with Harman Kardon, DAB on RADIO, controls, camera, microphone, prompts and warning priority intact.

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

## Round 3 verification

The local analyser can save a route observation without a recording. It also supports manual tap review, sweep and tone detection, separate Play, Pause and Resume measurements and workbook export. The kit and personal recordings stay outside this documentation branch. A contributor can use the procedure below with an independently identified cue and recorder.

The packaged sources reproduced the supplied HTML byte for byte. The four offline suites passed on Node.js 24.22.3. All 25 damaged, absent or ambiguous sweep fixtures were excluded from numeric results. **There are no in-car timings yet.**

| Synthetic checks | Passed |
|---|---:|
| Sweep recognition and rejection | 33/33 |
| Pause and Resume | 66/66 |
| Route classification and statistics | 12/12 |
| Workbook export | 5/5 |

**Detector limit.** In an extra 48 kHz synthetic check with a 500 ms tap, 381.4 ms delay and no added noise, muting the first 1 or 3 ms of the cue still gave a valid match. Muting the first 5 or 15 ms gave a clipped result. These examples establish no universal cutoff. A valid match can coexist with a brief loss. Keep audible truncation, Siri and navigation prompts as independent observations.

## Identify the sender during normal playback

**Start with one session, even if timing has to wait.** While parked, play a long local track through the regular setup. Give the session an ID. Record the exact wording of the iPhone playback destination, the active Mercedes MEDIA source and playing device, and the RoadTop **Use Car’s BT Channel** setting. Identify which unit hosts CarPlay, where the phone data lead ends and whether a USB converter is actually playing. Keep names private. A TEL pairing list cannot identify the active media sender.

If viewing a menu would interrupt playback, mark that observation unknown. A generic CarPlay label may leave the host uncertain. Never select another source to make the evidence fit. Keep separate sessions separate. The analyser retains unresolved attempts in JSON and CSV and excludes them from route statistics and workbook comparisons.

**REFERENCE ONLY** — The [Road Top family guide, sections 3.21 and 3.22](https://manuals.plus/m/45fe8484366bb793a2c1f7394d0cb25557eab2b61ba8b0b171e76a65974d99c2) describes these modes. Confirm the actual route on .61. If playback switches, observations conflict or only the switch is visible, mark the sender **UNKNOWN**. Leave pairings and settings alone.

| Observations during playback | What that would mean for this test |
|---|---|
| Mercedes plays the iPhone, the phone routes to Mercedes and the switch is on | The phone sends media directly to Mercedes. The RoadTop can display CarPlay while its line output is bypassed. |
| Mercedes plays the RoadTop transmitter, the phone projects to RoadTop and the switch is off | The display sends Bluetooth audio. The relationship between its transmitter and its analogue jack remains unknown. |
| The phone is connected to factory wired CarPlay and the factory session is active | This is the comparison route. Changing the projection endpoint changes more than the Bluetooth link. |
| An existing converter feeds the active USB media source and RoadTop hosts projection | Only a verified analogue feed into that converter puts the RoadTop jack in this path. |

## Measure one event at a time

1. **Check one pilot first.** After confirming the route, use a local cue paused at zero. Start quietly. Use a fixed microphone to record at least half a second of lead-in, one physical iPhone Play tap and the complete cue from the speakers in one take. Confirm the route is unchanged with that player. Preserve the original recording. Reject an indistinct contact or ambiguous first onset. A screen update is a separate event. A synchronised video can help if the contact is inaudible, provided its alignment uncertainty is included.
2. **Match the conditions.** Use the same phone, player, file, control, gain, microphone position and wait. Check that the file plays through both routes. Let connections settle and reconfirm the sender after each switch. Record the actual wait. Use separate comparisons for warm (5 seconds), idle (60 seconds) and post-sleep starts.
3. **Only after the pilot passes, collect ten attempts per route for one condition.** Run five current, five factory wired, five factory wired and five current. Keep the block order. Record each trial's route, control, tap time, onset time, uncertainty and outcome. Keep missed, clipped and unusable trials in the attempt count and exclude them from numeric delay statistics.
4. **Measure tap to sound.** Subtract the physical tap time from the first intact onset on the same recording. For sample counts, use the rate of the analysed waveform. The local tool decodes to 48 kHz. For video, use original timestamps and verify synchronisation. Allow for ambiguous onsets, frame timing, audio/video offset and microphone distance. Report valid and total counts, median, interquartile range, min–max, uncertainty and failures per condition.
5. **Separate the controls.** If the same session supports both controls, compare iPhone and RoadTop taps in separate blocks with the same sender and event. Time Pause during a steady passage separately from Play or Resume. Record prompt loss, Siri, calls, ducking and recovery separately.

The project timing cue has sweeps at 0, 300 and 700 ms followed by a steady tone from 1 to 8 seconds. Both channels are identical. Confirm the first rising sweep against the falling and rising sweeps that follow. Record a missing first sweep as clipped if the later pair confirms it. Keep uncertain starts out of the statistics. Using the next sweep as the first would inflate the delay. For an independent manual comparison, identify the track and its onset and keep it constant. The automated detector expects this specific cue.

**Interpretation.** A faster factory session identifies a practical fallback. The comparison alone cannot assign the difference to Bluetooth, the screen, the radio or the amplifier. A control-specific difference with an unchanged sender justifies examining command handling. To isolate downstream time, first prove that the measured line output actually feeds that route and capture line and speaker simultaneously on one calibrated clock. That interval includes acoustic travel. Leave inaccessible or parallel outputs unmeasured.

## Why conventional AUX is paused

**CONFIRMED in the drawings** — The [applicability index](https://emdi.app/en/documents/pe8260p2000iac) for Mercedes PE82.60-P-2000-97IAC covers W176 code 522. The Round 2 review covered all eight sheets. These references describe drawing positions only.

| Drawing | Evidence |
|---|---|
| [IAC sheet 8, PDF p. 11](https://www.forum-mercedes.com/img/members/384/Schema-electrique-autoradio-NTG5-.pdf#page=11) | At radio A2, AUX and VID each have a separate NC marking across positions 1–4. Neither has outgoing conductors. The reversing camera branch uses F. |
| [IAC sheet 3, PDF p. 6](https://www.forum-mercedes.com/img/members/384/Schema-electrique-autoradio-NTG5-.pdf#page=6) | B4 and B10 carry MF+ and MF− in an optional microphone circuit. B5 and B11 are NC. |
| [Earlier 510/523 drawing, IAA sheet 1](https://emdi.app/en/documents/pe8260p2000iaa) | A socket branch assigns stereo audio to B4 and B10. Transferring that pinout to 522 would conflict with the microphone assignment. |

**UNKNOWN** — The drawings leave the internal use of AUX and the cause of the previous failed attempt unresolved. A [related repair board](https://oematic.pl/blog/ntg51-audio20-nie-wlacza-sie-w-ogole/) cannot establish which input components Panasonic populated on this /001 revision.

The .61 request passes through a conditional dispatch. The local send routine can return zero without calling its transmitter. The receive side can pass a status byte to `auxActivationStateSig(int)`. We have no captured reply from the previous attempt or verified undo operation. There is no evidence that CE Adapter Box enables stereo AUX. Leave it off.

## What would reopen AUX research?

- **Software.** [MBito qualifies features by equipment](https://mbito.app/en-gb/pages/features/aux-enable). Independently record the connected read-only result, variant, restrictions and any restore information. Stop before spending credits or applying changes. A locked or incomplete scan is inconclusive. A valid exclusion closes only that app route. An offer still needs evidence for `027207`, dependencies, persistence and restoration.
- **Hardware.** Require a matching schematic or populated trace, connector orientation, signal direction, left and right channels, returns, shielding, detection and accepted levels. Both software and electrical evidence are prerequisites for proposing a reversible test.
- **Playback.** To call AUX working, require persistent independent factory MEDIA selection and separate left and right playback with Bluetooth audio and USB conversion excluded. Check volume, mute, pause, sleep, DAB return, controls, prompts, calls, microphone, camera and warning priority.

## Alternatives held pending measurements

No independent MOST150 MEDIA input alongside DAB or compatible replacement with every required function has been demonstrated for this setup. A downstream change cannot recover a late or clipped start already present at its input. If a measured problem justifies reconsidering hardware, document the exact variant, signal direction, independent selection, retained functions, measured delay, dated UK fitted cost, coding and recovery needs.

- Factory wired CarPlay is an existing comparison and fallback. It runs a different projection session.
- Check whether a separate MOST150 source can be discovered and selected on this Audio 20 while DAB remains intact. An optical amplifier output converter does not establish an input. Connector colour alone does not identify S/PDIF.
- Evaluate an OEM alternative radio or COMAND retrofit and a genuinely integrated aftermarket replacement. Document harness, amplifier interface, controls, camera, microphone, warning handling, display compatibility and whether the RoadTop would stay.
- Keep the received Fuba tuner as a deferred bench option. Substituting its programme on RADIO would fail the separate-source requirement. Do not purchase or modify hardware on this basis.

Leave current coding, pairings, USB media and the optical ring unchanged. No disassembly, activation or repinning is requested.

## Contribute a result

For positive and negative results, report the exact head unit and software, evidence source, tool and version, which menu changed, how stereo or delay was checked, what still worked and whether the original setup was restored. A redacted account of a single verified prerequisite is useful.

[How to contribute](../../CONTRIBUTING.md#current-project-priorities) · [Platform evidence](w176-platform.md) · [Separate illumination investigation](w176-illumination.md)

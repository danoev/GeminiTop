# 02 · Can RoadTop match the W176 cluster brightness?

**Active research · 31 December 2026 · Software and vehicle evidence**

The target is the **effective bright or dim state of the instrument cluster’s centre LCD**. RoadTop should use its saved day and night brightness levels accordingly. A car can have rear daytime running lights or dipped beams on in daylight and still need a bright screen. Keep the driver’s manual adjustment, automatic night dimming and reverse camera behaviour intact.

## Evidence on this installation

- **CONFIRMED by observation** — W176 facelift, 12.3-inch S7-QA, system `2025.09.11-S7-qa-v2.0.61`, MCU `Z-2.01-250521`. RoadTop can dim while the cluster remains bright. Disabling Headlamp Detection can restore day brightness. The mismatch has already been demonstrated.
- **CONFIRMED by documentation** — The [Mercedes A-Class handbook, March 2016, printed page 198](https://static.oneweb.mercedes-benz.com/css-oom-assets/en-jo/pdf/mercedes-a-class-hatchback-2016-march-w176-owners-manual-1.pdf#page=201) locates a light sensor in the cluster and links it to multifunction display brightness. The handbook does not establish the aperture on this dial face, a network signal, or its availability to the RoadTop.
- **REFERENCE ONLY** — Benz .65 supplies comparison material. Do not assume its display consumers, board layout or update procedure match .61.
- **UNKNOWN** — What the decoder uses to generate its illumination indication, whether a better signal reaches Linux and whether an installed consumer mishandles a correct input.

## Installed software evidence

The [Stage 4A static trace](https://github.com/danoev/GeminiTop/blob/1d0b97e3584b45b0f44b79a3abdee49ebb4528b1/docs/platform/w176-installed-mcu-static-trace.md) identifies the captured library. The following table summarises subsequent offline analysis of that same .61 binary. Static behaviour is distinct from live signal meaning.

| Stage | What was found | Consequence |
|---|---|---|
| Worker | For queued record selector `0x24`, the test is byte +4, mask `0x02`. Changes to `illStatus` can generate HcCar type 8, `0x17` (true) or `0x18` (false). | These are internal values. No Mercedes CAN ID is established. Repeated states can be silent. |
| Basic information | Type `0x11` carries the same flag in its second byte. The inner length is **2**. The outer kind is **3**. The receiver signals before caching the new pair. | A second copy provides no independent measurement. A synchronous cache read can return the preceding value. |
| Decision | The settings handler remembers true even when detection suppresses the night signal. False emits day. Manual selection and replay can change what a consumer sees. | A startup default, cached value or replay cannot identify a fresh sample. |
| Output | The physical backlight, native theme and projection appearance are separately observable. | A phone theme change alone cannot validate a brightness correction. |

## Review result · unresolved

The installed .61 worker has a useful observation point. Assuming normal returns, all 1,024 structural paths enumerated through selector `0x24` reach the type `0x11` callback site once, including paths without a type 8 change. This count describes branches in the code. We have no measurement of how often the decoder sends the record, whether a receiver accepts it or how old its contents are. The type 8 debug call precedes the detection decision and covers changes only.

The [Mercedes interior lighting reference GF82.20-P-2100KN](https://emdi.app/en-us/documents/gf8220p2100kn) identifies circuit **58d** as a lead for switch and symbol illumination. Its relationship to the LCD is unknown. Keep three questions separate. Does a value on the relevant vehicle network track the LCD? Does the fitted decoder receive and forward it? Does Linux see the current value? A passive vehicle trace alone can address only the first. The circuit designation supplies no CAN arbitration ID.

## What to observe next

**Two questions remain open.** Does the RoadTop visibly brighten again when the cluster does? Does Linux receive a corresponding change? Each can be investigated independently. No manufacturer response is needed to start.

### Locate the final link

Use existing installation records to follow the loom from the radio to the display. Identify the part and revision of each intervening box. Then look for a matched assembly drawing or existing board image tracing the microcontroller (MCU), Linux processor and any signal converter between them. The key question is whether **both directions of the final MCU–Linux exchange** are independently observable. A visible decoder cable may be upstream of that exchange. A product name, wire colour or serial port setting cannot identify its endpoints.

- If both directions are documented and externally accessible, submit the evidence for a separate electrical and safety review.
- If the final link is demonstrably enclosed and inaccessible, review whether Linux can expose consistent queue entries without stopping the application or missing a queue wrap.
- If the evidence runs out, identify the single missing view or drawing. Keep accessibility unknown. No new disassembly, probing or purchase is needed for this review.

### What a reply could establish

Round 3 found that the installed .61 reader publishes the queue index for a valid record, attempts a one-byte `0xFF` reply and then signals the worker. On an integrity failure it attempts `0xF0` without publishing. The code does not check whether the write succeeds. Both replies are shared by all selectors and carry no sequence number.

For example, suppose a valid illumination record and an unrelated valid record arrive before a single success reply. Either write could have been lost or delayed. Unless independent evidence rules out one explanation, **both publication outcomes remain unknown**. Test this case offline with synthetic events. Include prior replies, retries, other writers, embedded bytes, incomplete writes and gaps. Never assign a reply by proximity alone.

Only use a reply if the final link is verified, the recorder can distinguish both directions and every plausible explanation attributes that reply to the same record. A unique success can then bound queue publication between the start of the last inbound integrity symbol and the start of the outgoing reply. Expand that interval for clock, sampling and transport uncertainty. Leave timing unknown if the uncertainty is unbounded. A unique failure identifies one rejected attempt. Silence is inconclusive. Neither reply proves that the worker acted on the record or that the display changed.

### Visible behaviour while parked

Use one uninterrupted shot of the cluster centre LCD and RoadTop. Keep the phone still with focus and exposure locked. Keep an unchanged area of the same native screen visible. Record both saved brightness levels, rear DRL coding and the dimmer position. For the automatic comparison, Headlamp Detection must already be enabled with no manual override. Leave these settings alone.

| Window | Cluster LCD | Actual exterior lamps | Observation |
|---|---|---|---|
| F0 | Bright | Usual daylight configuration | Record baseline brightness and colours |
| F1 | Still bright | Lamp change only, if observed | Does the RoadTop dim while the LCD stays bright? |
| F2 and F3 | Dim, then bright | Hold F1 | Does the RoadTop dim and recover? Record the relative times |
| F4 and F5 | Dim, then bright again | Hold F1 | Does the response repeat? |

Have an observer note front DRLs, rear running lights, position lamps, dipped beams and any other active lamps or intensity changes on the same timeline. Mark unseen states unknown. A switch position alone cannot verify them. End the comparison if the unit wakes, an override occurs, the lamps change during a cycle or the view changes. Keep partial observations and label the missing windows. Do not combine different runs.

A single recovery can document a visible response. If the RoadTop stays dim, report how long the LCD was bright before recording ended. If only colours change, leave panel brightness unknown. Neither outcome identifies the input or proves a backlight command. Keep the video private and share a redacted timeline.

### Evidence at the Linux receiver

The installed .61 code checks a record before publishing it to the queue. For selector `0x24`, the second payload byte carries the ILL bit. The most useful observation would preserve the accepted bytes before the worker filters changes. **Access remains unverified.** The archived Qt call can report a handled change before Headlamp Detection. We found no retained example or verified export. Silence cannot establish a steady value.

- Evidence for a positive change can be useful on its own. Establish the event's origin, timing and session. Exclude initialisation, manual selection and replay. A handler timestamp may be later than receipt.
- For repeated values, require the actual length of the incoming payload, two validated bytes from a 2–50 byte payload, timing bounds and independent sequence or coverage evidence. The fixed two-byte callback length alone cannot establish the incoming length. Two independently accepted records with the same ILL bit demonstrate local repetition. Qualifying the extraction also requires an independently accepted opposite bit in the same uninterrupted session. The decoder could still be repeating old information.
- To count missed transitions, cover the intervals between stable windows, check losses and resets, bound the clock error and report producer age separately. A locally constant bit over F1–F5 misses four LCD changes in that record. If it was also constant from F0 to F1, the lamp control supplies no evidence that the bit follows the lamps.
- Keep missing, stale or replayed records distinct from constant values. Host tests exercise these cases with synthetic data. No synchronised input and display comparison has been captured.

A vehicle-side trace can identify a candidate on the observed network. Establish the fitted decoder, signal path and Linux receipt independently. A connector photograph or a nominal listen-only setting cannot establish electrical compatibility or silence.

## Decision and stop conditions

- If fresh input tracks the cluster, identify the first downstream disagreement. Check the initial sample, detection gate, manual state, replay, preset choice and panel command in order. Test startup, wake, detection re-enable, projection reconnect and camera return separately.
- If the existing bit tracks lamps, require a separately validated value available to Linux before designing a new automatic selector. Preserve manual mode, configured levels and stock fallback for stale or missing data.
- If only one bit stays constant, check for other available inputs. Ruling out a deterministic correction requires identical complete input histories, timing and initial state that demand different outputs. Missing freshness evidence leaves the result **UNKNOWN**.

Preserve manual choice, both saved levels, genuine night dimming, projection and camera return. Matching board, panel, stock release and recovery evidence remain open requirements for deployment. Leave the separate A4 USB diagnostic package unarmed. It targets downstream settings libraries and log configuration and cannot directly observe the incoming bit. A proposed revision would identify the running application's logging destination, loaded libraries and relevant kernel capabilities. That metadata alone cannot establish repeat reception. No live UART reader, vehicle commands, flashed file, service or target experiment belongs in this task.

## Contribute a result

Report the system and MCU versions, decoder, relative time, cluster state, front and rear DRLs, position and dipped lamps, detection setting, input and freshness proof, event or replay, panel level and phone theme. Use “unknown” for missing fields. A source identifying the actual cluster sensor aperture on a matching part is also useful.

[How to contribute](../../CONTRIBUTING.md#current-project-priorities) · [Platform evidence](w176-platform.md) · [Separate audio investigation](w176-audio.md)

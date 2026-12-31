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

**Next evidence needed from Road Top or a matching installation.** Identify the decoder profile, source, field, polarity, refresh policy, source age and loss behaviour. A useful read-only example would show two equal, newly received values before Headlamp Detection, with receipt times or a sequence counter. Identify any separately delivered LCD state. Matching .61 board, panel, release and recovery evidence is still outstanding.

### Six observations that would separate the explanations

Use a single continuous, time-aligned record. Keep rear DRL coding, the dimmer, saved levels and automatic detection fixed. Record actual lamps separately, including front DRLs, rear running lights, position lamps and dipped beams.

| Window | Cluster LCD | Exterior lighting |
|---|---|---|
| F0 | Bright | Existing daylight configuration |
| F1 | Still bright | Lamp change only. Record which circuits changed |
| F2, F3 | Dim, bright | Same as F1 |
| F4, F5 | Dim, bright | Same as F1 |

Record a valid new reading in every stable window and cover the transitions without gaps. Keep source freshness separate from receipt time. If valid ILL stays high or low throughout F1–F5, it missed four LCD transitions. Report that even if ILL also stayed unchanged across F0–F1. In that case the lamp control did not identify the source. Missing receipts or uncertain validity leave the comparison inconclusive. No such synchronised run has been captured.

## Remaining software questions

1. Reuse the installed trace. Seek an existing supported read-only view, log or decoder specification showing the input before Headlamp Detection and how to recognise a newly received value even when unchanged. Check other already delivered inputs only where they could distinguish the same-lamp cases. Identify missing installed modules and the matching stock release and recovery procedure.
2. Establish what existing evidence covers in the comparison below. For each gap, specify the smallest passive stationary observation that would distinguish competing explanations. Use the real cluster as the reference. A timestamp on an old cache read is insufficient.
3. Trace input, first sample, detection gate, replay, manual override, saved preset, backlight and projection separately. Design the smallest correction to the existing software at the first demonstrated divergence. Use synthetic data for host regression tests and label it as such.

| Comparison to document | What it distinguishes |
|---|---|
| Bright → dim → bright with exterior lamps and settings fixed | Whether the input contains the desired information in both directions |
| Lamp change with the cluster still bright | False night selection triggered solely by exterior lighting |
| Start, wake, manual override, disable and re-enable detection | Missed initialisation, stale replay or a policy error |
| OEM view, native view, projection reconnect and reverse camera return | Backlight selection versus a theme or mode restoration error |

## Decision and stop conditions

- If fresh input tracks the cluster, identify the first downstream disagreement. Test the implicated gate, replay or display consumer in isolation.
- If the existing bit tracks lamps, require a separately validated value available to Linux before designing a new automatic selector. Preserve manual mode, configured levels and stock fallback for stale or missing data.
- If observed histories are indistinguishable, record the missing decoder information. If observations lack freshness, keep the result **UNKNOWN**. Inversion, a clock or a fixed delay cannot recover missing state.

**Deliver** a source map, timestamped comparison or gap table, decision, host tests and the smallest next evidence request. Leave the separate A4 USB diagnostic package unarmed. It targets downstream settings libraries and log configuration and cannot directly observe the incoming bit. No live UART reader, vehicle commands, flashed file, service or target experiment belongs in this task.

## Contribute a result

Report the system and MCU versions, decoder, relative time, cluster state, front and rear DRLs, position and dipped lamps, detection setting, input and freshness proof, event or replay, panel level and phone theme. Use “unknown” for missing fields. A source identifying the actual cluster sensor aperture on a matching part is also useful.

[How to contribute](../../CONTRIBUTING.md#current-project-priorities) · [Platform evidence](w176-platform.md) · [Separate audio investigation](w176-audio.md)

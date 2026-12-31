# GeminiTop — Mercedes-Benz RoadTop Fork

> A Mercedes-Benz-focused fork of [martexas/GeminiTop](https://github.com/martexas/GeminiTop) for understanding and extending RoadTop Linux display units in Mercedes-Benz vehicles.

## Project status

**31 December 2026 · Two research tracks are open for contributions.** This is an engineering fork. There is no supported Mercedes install yet.

| Track | What we know | Evidence we need next |
|---|---|---|
| [02 · Illumination](docs/workstreams/w176-illumination.md) | **Unresolved.** Static review found a possible way to confirm when .61 accepts a record. No live trace exists. | Evidence showing where the MCU connects to Linux on the fitted assembly. Separately, compare display recovery with actual lamps held steady. |
| [03 · Audio](docs/workstreams/w176-audio.md) | **Offline timing tool tested on synthetic signals.** The sender and in-car delay are unknown. Quadlock AUX remains paused. | Record the active source during one uninterrupted session. Once confirmed, check one iPhone Play tap and the speaker response on a single recording. |

[01 · Platform](docs/workstreams/w176-platform.md) is parked. Stages 1–3 and the Stage 4A physical capture are complete within their original scopes. Stage 4B stopped before the controller ran. The two research tracks can proceed independently using existing evidence. Any vehicle change requires separate review.

**Contributors** can [share a redacted result](CONTRIBUTING.md#current-project-priorities), including a failed attempt. Each brief lists the observations that make a report useful.

The initial reference implementation and current primary development target is
a RoadTop S7-QA Linux display installed in a Mercedes-Benz W176 A45 AMG using
the factory NTG5*1 system. Other Mercedes-Benz targets may be considered only
after their compatibility is established independently.

Installed RoadTop software currently reports:

```text
System Software:
2025.09.11-S7-qa-v2.0.61

MCU:
Z-2.01-250521
```

A newer Mercedes/Benz S7-QA v2.0.65 firmware package is also being studied as **static reference material only**.

It is not currently considered safe or appropriate to flash that firmware onto the development unit.

---

## Why this fork exists

GeminiTop demonstrated that these RoadTop Linux displays can run software from USB through the stock `gemn_auto.sh` mechanism without permanently replacing the original firmware.

The original project was developed against an Audi-oriented RoadTop target.

That legacy Audi-targeted material is retained as reference-only for the
Mercedes work. It must not be treated as compatible with, or deployed to, the
W176 target without independent target identification and review.

This fork is intended to take that work in a different direction:

- identify and document Mercedes RoadTop hardware accurately;
- separate generic Gemini/S7-QA behaviour from vehicle-specific assumptions;
- create Mercedes-specific target profiles;
- develop safe inspection and diagnostic tools;
- investigate RoadTop audio routing and CarPlay behaviour;
- investigate Mercedes CAN/MCU integration;
- improve day/night and illumination behaviour;
- ultimately provide a Mercedes-focused GeminiTop runtime once the hardware is properly understood.

The project currently prioritises **evidence and compatibility detection before runtime modification**.

---

## Primary target

Current development vehicle:

```text
Vehicle:
Mercedes-Benz W176 A45 AMG

OEM infotainment:
NTG5*1

RoadTop:
12.3-inch Linux display for Mercedes A-Class / CLA / GLA NTG5 generation

RoadTop software:
2025.09.11-S7-qa-v2.0.61

RoadTop MCU:
Z-2.01-250521
```

The repository should not assume that every Mercedes RoadTop screen shares the same:

- SoC or board revision;
- flash partition layout;
- touchscreen controller;
- display timing;
- framebuffer format;
- MCU firmware;
- CAN decoder;
- audio hardware;
- software build;
- or update compatibility.

Those characteristics are treated as target evidence rather than universal constants.

---

## Current engineering workstreams

### 01 · RoadTop platform identification and patchability

Before enabling the GeminiTop runtime on the Mercedes target, the installed
unit was characterised through three independently reviewed steps:

- Stage 1 established the hardware/runtime baseline with a minimal shell probe;
- Stage 2 captured selected installed platform and ABI evidence;
- Stage 3 proved that the exact project-built inert ARMHF ELF can execute
  natively from removable USB and return normally.

The probe is intended to establish things such as:

- CPU / platform identity;
- Linux kernel;
- flash partition metadata;
- NVM partition size;
- touchscreen hardware;
- framebuffer configuration;
- stock USB autorun behaviour;
- running services and application structure.

The first two probes were deliberately observation-only. Stage 3 added only a
one-shot inert native execution proof and wrote results to validated USB.

It does **not**:

- flash firmware;
- write NVM;
- write raw MTD storage;
- transmit CAN;
- issue MCU commands;
- replace the stock Launcher;
- start SSH;
- alter networking;
- or persist anything onto the RoadTop unit.

Probe output is written to USB.

Both the autorun entry point and the probe independently require the script
directory to be the exact mount point of the single mounted removable
`/dev/sd...` partition and require an approved FAT/vfat filesystem. The probe
fails closed on missing, ambiguous, or invalid media. Each run writes explicit
status, error, and optional-operation manifests; a `COMPLETE` marker is created
only after every mandatory collection and write succeeds.

See:

```text
tools/w176-probe/
tools/w176-stage2/
tools/w176-stage3-arm-probe/
docs/platform/w176-stage3-physical-evidence.md
```

---

#### Mercedes firmware analysis

A Mercedes S7-QA firmware archive is being analysed offline:

```text
QD507-Benz-QA-2026.02.05-v2.0.65
```

This firmware is treated as **REFERENCE ONLY**.

The repository contains tooling capable of inspecting firmware structure without relying on the fixed offsets used by the original Audi-specific tooling.

The read-only inspector can identify and record:

- archive and component hashes;
- Gemini container information;
- uImage structures;
- SquashFS filesystems;
- filesystem inventories;
- ELF path / size / hash metadata;
- partition-layout evidence.

It does not execute or emulate target ARM binaries and does not create flashable firmware.

See:

```text
firmware_tools/scripts/inspect_firmware.py
docs/platform/benz-reference.md
reports/firmware/
```

Proprietary firmware archives and extracted firmware files are intentionally excluded from Git.

---

### 02 · Instrument cluster and display brightness

The goal is to select the RoadTop’s saved day or night brightness automatically with the centre LCD of the W176 cluster, including in daylight with rear DRLs or dipped beams on. The [illumination brief](docs/workstreams/w176-illumination.md) separates input, software decision, panel brightness and projection theme.

### 03 · Audio, CarPlay and MOST

The goal is responsive RoadTop audio with factory Harman Kardon, controls and independently selectable DAB. The [audio brief](docs/workstreams/w176-audio.md) explains how to distinguish phone Bluetooth from the RoadTop transmitter, compare playback delay and report clipped starts. It also records the wiring evidence needed to reopen Panasonic AUX. Optical interface development and donor modification are deferred.

---

## Target profiles

This fork introduces target profiles so that reference information does not silently become hardware fact.

Current structure:

```text
targets/
├── audi-reference/
├── mercedes-reference/
└── w176-ntg5/
```

The distinction is intentional.

### Audi reference

Documents assumptions and behaviour inherited from the original GeminiTop development target.

### Mercedes reference

Contains information established from static analysis of the available Mercedes firmware.

### W176 NTG5 target

Represents the actual development vehicle.

Unknown characteristics remain explicitly **UNKNOWN** until confirmed from the installed unit.

A partial match against a reference profile does not mean:

```text
QD507 confirmed
firmware compatible
safe to flash
```

Target comparison uses conservative results such as:

```text
MATCH
DIFFERENT
UNKNOWN
```

---

## Evidence states

Project documentation should distinguish between:

### CONFIRMED

Observed directly on the development unit or established directly from the relevant code/data.

### REFERENCE ONLY

Established from another known firmware or hardware target but not yet confirmed on the development unit.

### INFERENCE

A conclusion supported by available evidence but not directly demonstrated.

### UNKNOWN

Not yet established.

This distinction is important because RoadTop appears to reuse similar software across multiple vehicle and hardware variants.

---

## Safety principles

Until the Mercedes target is sufficiently characterised, this project follows several rules:

- do not flash reference firmware merely because version numbers look compatible;
- do not assume Audi firmware offsets apply to Mercedes;
- do not treat marketing identifiers such as `QD507` as hardware proof;
- do not execute extracted target firmware during analysis;
- do not transmit vehicle CAN or MCU commands during discovery;
- do not replace the stock RoadTop launcher on an unverified target;
- do not enable network services or SSH merely for convenience;
- prefer passive and reversible investigation techniques.

The currently analysed Benz v2.0.65 firmware is **not an approved update for the installed development unit**.

---

## Repository layout

Some of the most relevant areas are:

```text
targets/
    Target/reference profiles

tools/w176-probe/
    Minimal read-only Stage-1 hardware probe

tools/target-identify/
    Host-side probe/profile comparison

firmware_tools/
    Firmware inspection and legacy firmware utilities

docs/platform/
    RoadTop platform and target research

docs/workstreams/
    Mercedes-Benz platform workstreams, beginning with W176

reports/firmware/
    Commit-safe firmware metadata reports

libgemini/
    Original GeminiTop hardware compatibility layer

launcher/
orchestrator/
apps/
    Original GeminiTop runtime and applications
```

The original launcher/runtime remains part of the repository, but active
Mercedes runtime support and persistent installation are not yet considered
established.

---

## Development

The original GeminiTop project already provides an ARM build environment and application framework.

Docker remains available for reproducible builds:

```bash
./docker_build.sh
```

The native build system can also be used:

```bash
./build.sh
```

Before building or deploying applications to a Mercedes target, confirm that the relevant target profile has been established.

Firmware-analysis tooling is host-side Python and can be used independently of the ARM runtime.

For example:

```bash
python3 firmware_tools/scripts/inspect_firmware.py \
    /path/to/reference-firmware.zip \
    --output reports/firmware/reference.json
```

For complete SquashFS filesystem inventories, `unsquashfs` from `squashfs-tools` is used in read-only mode.

On macOS with Homebrew:

```bash
brew install squashfs
```

---

## Current roadmap

See the [roadmap](ROADMAP.md#high-level-roadmap) for completed milestones, live questions and stop conditions. Historical probe instructions describe individual experiments. They do not approve repeat runs, installation or firmware changes.

---

## Upstream GeminiTop

This repository is a fork of:

**GeminiTop by martexas**

https://github.com/martexas/GeminiTop

The original project demonstrated the USB runtime approach, developed `libgemini`, the launcher/orchestrator architecture and multiple applications against an Audi-oriented RoadTop unit.

This fork retains that work while developing a different vehicle target and a more explicit target-detection architecture.

Please refer to the upstream project for its original documentation, history and releases.

---

## Disclaimer

This is an experimental reverse-engineering and development project.

RoadTop units differ between vehicle families and hardware revisions, and incorrect firmware or low-level changes may render a unit unusable.

Do not assume that firmware, offsets, binaries, MCU software or configuration from one RoadTop unit are compatible with another.

Until a target is explicitly documented as supported, treat all deployment work as experimental.

---

## Licence

This fork retains the licence and attribution of the upstream GeminiTop project.

See:

```text
LICENSE
```

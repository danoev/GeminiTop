# GeminiTop Mercedes-Benz RoadTop Fork — Roadmap

This roadmap describes the current engineering direction of the Mercedes-Benz-focused GeminiTop fork.

The W176 + NTG5*1 unit is the initial reference implementation and primary
development target. Future Mercedes-Benz targets require separate evidence of
hardware and software compatibility.

The project is intentionally evidence-led. Milestones should only move forward when the preceding target assumptions have been established well enough to make the next step safe and useful.

## Status key

- **COMPLETE** — milestone completed and documented
- **IN PROGRESS** — active work
- **BLOCKED** — waiting for evidence, physical testing, or another dependency
- **PLANNED** — agreed future work
- **EXPLORATORY** — useful research direction, not yet an implementation commitment

---

# Current development target

```text
Vehicle:
Mercedes-Benz W176 A45 AMG

OEM infotainment:
NTG5*1

RoadTop system software:
2025.09.11-S7-qa-v2.0.61

RoadTop MCU:
Z-2.01-250521
```

The project must not assume that other Mercedes RoadTop installations share the same hardware, firmware layout, touchscreen, display, MCU, CAN behaviour, or audio architecture.

---

# High-level roadmap

**31 December 2026 · W176 facelift, NTG5\*1, S7-QA v2.0.61**

| Work | State | What it establishes |
|---|---|---|
| Stages 1–2 | COMPLETE | Target baseline and selected installed platform and ABI evidence |
| Stage 3 | COMPLETE | One specific inert ARMHF probe executed once |
| Stage 4A v5 | COMPLETE | Installed topology capture and 22 verified checksums |
| Stage 4B | BLOCKED | The wrapper stopped before the controller ran. No residency result. |
| [02 · Illumination](docs/workstreams/w176-illumination.md) | IN PROGRESS | Round 3 static review complete. Locate the final MCU–Linux link from existing assembly evidence and test reply attribution offline. The parked display comparison can proceed separately |
| [03 · Audio](docs/workstreams/w176-audio.md) | IN PROGRESS | Round 3 offline analyser checked. Confirm the live source, then qualify one tap-to-sound recording before comparing routes. No vehicle measurements yet. Conventional AUX paused. |
| Compatibility layer and deployment | PLANNED | Separate decisions after review, recovery planning and validation |

The two investigations share an installed baseline. Neither waits for the other or for Stage 4B. Keep physical experiments separate so one change cannot mask another. The [platform record](docs/workstreams/w176-platform.md) distinguishes reports from files available on this branch.

---

# Phase 0 — Reference research

**Status: COMPLETE**

Goals:

- establish the upstream GeminiTop architecture;
- separate Audi-specific assumptions from generic Gemini/S7-QA behaviour;
- perform static analysis of the available Mercedes reference firmware;
- create conservative target profiles;
- create read-only firmware inspection tooling;
- establish evidence terminology;
- create the first W176 discovery tooling.

Completed work includes:

- Audi reference target profile;
- Mercedes reference target profile;
- W176/NTG5 target profile with unknowns preserved;
- static Benz v2.0.65 firmware inspection;
- SquashFS inventories and ELF metadata;
- host-side target comparison tooling;
- initial Stage-1 USB probe;
- firmware/probe safety documentation;
- hardened repository ignore rules;
- Mercedes-Benz-focused project documentation grounded in the W176 development target.

The Mercedes v2.0.65 firmware remains **REFERENCE ONLY** and does not prove compatibility with the installed v2.0.61 unit.

---

# Phase 1 — Safe Stage-1 target probe

**Status: COMPLETE**

Goal:

Obtain a minimal, read-only description of the actual installed RoadTop unit without modifying the target.

The Stage-1 probe is intended to establish:

- kernel identity;
- CPU/platform information;
- MTD partition metadata;
- NVM partition size;
- framebuffer geometry and properties;
- touchscreen/input devices;
- relevant application paths;
- stock USB autorun behaviour;
- mounted storage behaviour;
- availability of required userspace tools.

Safety requirements:

- output only to a positively validated removable USB filesystem;
- no firmware flashing;
- no NVM writes;
- no raw MTD writes;
- no CAN transmission;
- no MCU commands;
- no Launcher replacement;
- no SSH/network changes;
- no persistent installation;
- fail closed when assumptions are not satisfied.

Exit criterion:

A physical Stage-1 run must complete with a valid `COMPLETE` marker and produce a reviewable capture from the installed unit.

The successful physical capture and sanitised derived evidence are recorded in
`docs/platform/w176-stage1-evidence.md`.

---

# Phase 2 — Installed v2.0.61 target capture

**Status: COMPLETE**

Goal:

Collect only the additional files required to compare the installed v2.0.61 software against the Mercedes v2.0.65 reference.

This phase should remain selective and allowlisted.

Likely areas of interest include:

- Launcher and setup modules;
- MCU communication libraries;
- CarPlay-related libraries;
- audio-service components;
- illumination/day-night handling;
- system configuration relevant to target identity.

This phase must not become a general filesystem dump.

Expected output:

- exact hashes;
- metadata;
- selected static files required for offline comparison;
- no arbitrary userdata or private NVM collection.

The selected physical capture completed successfully and is recorded in
`docs/platform/w176-stage2-evidence.md`.

---

# Phase 3 — Native ARMHF USB execution

**Status: COMPLETE**

Goal:

Prove that the installed kernel, loader, and libc can load one exact,
independently reviewed project-built ARMHF ELF from removable USB and return
normally.

On 2026-09-27 the exact 5,556-byte Stage-3 probe from reviewed commit
`ee6ea0f7d0ef028c406c324e9f43f078d5f8de3f`, SHA-256
`662a2457a818624c63428c9bab0a62ff3c90f9941c3b92761c4f646ee0477789`,
executed once and returned zero. This proves the narrow native-execution
boundary, not arbitrary compatibility or persistence.

See `docs/platform/w176-stage3-physical-evidence.md`.

---

# Phase 4A — CAN / MCU topology capture

**COMPLETE within scope.** The archived physical v5 result has zero mandatory failures and one optional finding. All 22 checksums verified. It supports static analysis of the installed MCU communication library. It does not establish a live vehicle signal or an arbitration ID.

# Phase 4B — Residency

**BLOCKED.** The sealed run returned `swap_gate_failed` and `controller_exit=none`. Subsequent host, swap and kernel evidence has not established backing-store safety and executable stability for a new run. Leave this work parked. Application research needs no residency experiment.

# Parallel research

- [02 · Illumination](docs/workstreams/w176-illumination.md) seeks a time-aligned input and the first point where automatic selection diverges. A software design is conditional on observable state.
- [03 · Audio](docs/workstreams/w176-audio.md) needs matched playback timings and a separate read-only MBito check. Reopen AUX only with evidence of both software support and a populated input on the exact revision. Defer MOST150 development and radio replacement decisions pending measurements.

---

# Phase 5 — Mercedes compatibility layer

**Status: PLANNED**

Goal:

Separate truly generic Gemini/S7-QA functionality from Mercedes-specific behaviour so the runtime can make target-aware decisions.

The W176 + NTG5*1 unit is the initial reference implementation; this phase does
not establish support for other Mercedes-Benz installations.

Expected areas:

- display;
- input;
- audio;
- MCU communication;
- vehicle events;
- lifecycle;
- target capabilities;
- safe feature gating.

The compatibility layer should prefer explicit capability detection over assumptions derived from product names.

---

# Phase 6 — Safe GeminiTop runtime

**Status: PLANNED**

Goal:

Enable a Mercedes-targeted GeminiTop runtime only after the relevant physical target has been identified and validated.

Requirements before runtime deployment:

- known display configuration;
- known touchscreen/input behaviour;
- understood stock Launcher lifecycle;
- safe USB behaviour;
- explicit target profile;
- no unresolved HIGH or CRITICAL safety findings affecting deployment.

Initial Mercedes runtime work should remain reversible and USB-based wherever practical.

Persistent installation is not an initial goal.

---

# Phase 7 — Additional Mercedes targets

**Status: EXPLORATORY**

Potential future targets may include related Mercedes installations such as:

- other W176 variants;
- W117 CLA;
- X156 GLA;
- W205 and related NTG-generation RoadTop units.

Support must be evidence-driven.

A visually similar RoadTop screen or similar firmware filename does not establish hardware compatibility.

Each target should have its own evidence profile.

---

# Cross-cutting project goals

## Evidence quality

Continue using:

```text
CONFIRMED
REFERENCE ONLY
INFERENCE
UNKNOWN
```

Unknowns should remain unknown until evidence exists.

## Safety

Prefer:

```text
observe
record
compare
exit
```

over:

```text
modify
force
recover
```

## Testing

Continue expanding host-side tests for:

- malformed firmware;
- target-profile conflicts;
- probe failure modes;
- path validation;
- timeout behaviour;
- false-success prevention.

## Documentation

Keep:

- `README.md` focused on what the project is;
- `AGENTS.md` focused on agent behaviour;
- `CONTRIBUTING.md` focused on human contributors;
- workstream documentation focused on engineering evidence;
- target profiles focused on what is actually known.

---

# Immediate next milestone

Return one decision for each track. For illumination, name the supported input and the first failing stage, or specify the missing observation. For audio, report the evidence for each AUX prerequisite and the best supported alternative. A well-supported negative result is useful. No USB preparation, target code, coding or hardware modification is scheduled by this roadmap.

---

# Guiding principle

The project does not need to appear complete before the hardware is understood.

A reliable `UNKNOWN` is more useful than an unsupported assumption.

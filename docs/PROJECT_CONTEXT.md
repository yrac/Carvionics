# Carvionics — Project context, decisions and implementation roadmap
Updated: 2026-12-29 (Asia/Jakarta). Consolidated owner discussion, not a verbatim chat transcript. This document is the current planning baseline and supersedes conflicting earlier priority proposals in issues #1 and #2; it does not certify existing implementation.

## 0. Handover instructions for every agent / IDE
Read this document, repository instructions, README, issues #1 and #2, and current source/build/test state before making changes. Record evidence and discrepancies. Keep the existing repository and history; audit first (retain/refactor/replace/archive/adopt), not rewrite first. Treat owner decisions, proposed designs and unverified facts separately. Planning documentation is authorized; implementation remains pending explicit owner instruction to commence M0 or a scoped task. Do not silently expand scope, change hardware, claim compatibility or mark untested work complete. Update this document/ADRs and task status when decisions change. Every agent must leave a handover containing branch/commit, task ID, changes, checks/results, limitations and next action. No agent-specific memory is required.

## 1. Owner-confirmed product direction
- Physical dashboard FIRST; independent operation without laptop or smartphone. Initially aftermarket standalone ECUs, with Speeduino via USB as main/only MVP compatibility target. Other aftermarket ECUs follow; OEM/legacy compatibility is future, not an MVP dependency.
- Smartphone companion initially for convenient device firmware update (OTA-like UX). Investigate Android update feasibility early in parallel with dashboard; Android quick diagnosis is a later capability. Do not turn this into an Android-first product. Starter/Lite (phone + wired/wireless adapter) and Pro branding are exploratory, not approved release variants.
- Read-only monitoring and diagnostics. Read requests may be transmitted to ECU; no mapping changes, ECU flashing, actuator control, DTC clearing or active tests. "Quick tuning" means monitoring to assist adjustments by a technician, not ECU writing.
- Local-first data; no mandatory cloud or automatic user telemetry. Community feedback via voluntary sharing of sanitized logs, version/hardware/ECU profile and reproduction details.
- Adopt, adapt, extend: benchmark useful existing features, align with our intent, consolidate overlap, extend where justified. Never copy proprietary UI/assets/source; reuse open source only after license and maintenance review.
- Maintainability, sustainability, reliability, extensibility and resource efficiency are mandatory. Separation-ready modular monorepo in yrac/Carvionics; no fresh repository or heavy monorepo tooling required.

## 2. Hardware baseline — selected, not yet bench-validated
| Component | Decision | Verification |
|---|---|---|
| Controller | Arduino Mega 2560 (engineering prototype) | Actual board, RAM/flash budget, available pins |
| Display | Existing Uno-format TFT shield, preserve unchanged | Exact controller, revision, pinout, touchscreen, SD interface |
| ECU interface | Full-size MAX3421E USB Host Shield 2.0 | Actual clone revision, onboard LLC, rails/jumpers, USB chipset driver |
| Storage | microSD slot on TFT shield | CS, SPI pin routing, level translation, write latency |
| RTC | DS3231 mandatory | I2C pins, pullups, battery circuit/oscillator-stop flag |
| Supply | MINI560 PRO fixed 5 V, advertised 5 A, qty 1; owner-selected for bench prototype | Actual input range, continuous rating, thermal performance, protection and vehicle suitability pending |
| Packaging | Host shield preferably beside Mega+TFT, not stacked | Physical dimensions, connectors, mounting/cable strain |
| Wireless | Not selected | Only after phone-update feasibility; no extra purchase assumed |

Full-size selected over mini r1.1 (Circuits@Home, Oct 2010) to reduce external level shifting complexity; observed seller markings suggest 74HCT125/74AHC125 buffers, but verify actual board. MAX3421E core uses 3.3 V; USB VBUS standard target 5 V. Do not bridge incompatible supply rails. SS/INT defaults often D10/D9; do not assume clone mapping. Verify conflicts with parallel TFT and SD; use hardware SPI/ICSP on Mega where applicable, distinct CS, correct MISO release, and validate SD wiring even if shield is Uno-format. Do not bend/cut TFT pins or approve final wiring before continuity/pin audit. RTC I2C is separate from SPI; DS3231 battery must match module charger design (never charge nonrechargeable CR2032).

Power: dashboard is USB host; ECU is USB device. MSDroid on Android via OTG already reads ECU; with ignition off, phone powers ECU Arduino via USB (not proof all ECU sensors/actuators powered). Dashboard cannot rely on ECU USB as power source. Use one protected regulated supply for dashboard loads; avoid relying on Mega onboard regulator for all loads. Verify both ECU and host VBUS/backfeed and shutdown behavior. Estimate currents only until measured; no final fuse/DC-DC selection. Design, bench validation and qualified vehicle integration required. No distracting in-motion interaction. Existing GA16DE supply history includes ignition corrosion and relay transient issues; dashboard failure must not compromise ECU power/operation.

Reference vehicle: Nissan Sentra B13 GA16DE, Speeduino v0.4.3d THT project context, CKP 18-1 Hall / CMP one tooth, narrowband O2, intermittent sync loss during speed transition around 1800 RPM. Intended use is capture/review of event evidence, distinguish engine synchronization from USB loss or ECU/dashboard reset. Hardware/firmware version and actual current configuration must be verified rather than assumed.

### Prototype BOM update — 2026-12-29
| Item | Qty | Status |
|---|---:|---|
| Arduino Mega 2560 | 1 | Selected |
| Existing Uno-format TFT shield | 1 | Selected |
| MAX3421E full-size USB host shield | 1 | Selected |
| microSD card | 1 | Selected |
| DS3231 RTC | 1 | Selected |
| MINI560 PRO fixed 5 V buck module | 1 | Selected for bench evaluation; observed listing Rp17,500 |
| Supply protection components | TBD | Pending qualified design review |

MINI560 PRO seller claims: 5 A maximum, synchronous rectification, 500 kHz, 33 x 18 mm, enable pin, non-isolated. Listing title says 7–20 V input while illustration says 7–32 V; actual rating and continuous output capability unverified. Estimated dashboard allocation 1.255 A including USB device budget, not measured. No vehicle installation approval or automotive transient qualification. Controlled shutdown via enable is exploratory, not a confirmed feature. M0-05 must record actual module identity, verified specifications and bench evaluation results before final BOM approval. Purchase/delivery status not verified.

## 3. Architecture and data contracts
Platform/HAL -> transport -> ECU protocol adapter -> normalized data model -> application services/UI. Physical transport (MAX3421E USB today, UART/RS232 or CAN controller/transceiver later) is reusable; protocol interpreter is software, no mandatory processor per ECU. Managers: USB/transport, ECU protocol, display, storage, RTC/time, diagnostics, recovery. Bounded buffers, nonblocking cooperative scheduling, explicit peripheral/bus ownership and measured resource budgets on AVR; prefer static allocation and simple abstractions. Prefer compile-time adapters on Mega until runtime feasibility measured. ESP32-S3 only an exploratory later candidate (verify USB OTG, CAN/TWAI + transceiver, display, memory and update recovery); no committed migration.
- Normalize RPM, MAP kPa, TPS %, CLT/IAT Celsius, ignition advance degrees, injector pulse ms, battery V, O2/lambda/AFR only when actually available, sync counter/status and native error data. Narrowband O2 voltage is not wideband lambda/AFR measurement. Do not invent data.
- Each channel: identity, unit, value, timestamp/freshness, capability and states valid/stale/unsupported/unavailable/invalid. Unsupported is N/A, stale is --/clearly marked, never zero by default.
- Distinguish transport connected, valid ECU responses, ECU synchronization, ECU reset, warning thresholds, and storage/system status. Never infer engine synced from RPM or packet arrival alone.
- Verify exact Speeduino signature, firmware INI, USB bridge (CDC/FTDI/CH340 or other) and supported read-only request/response protocol. Legacy secondary UART/CSV is not the USB MVP; retain it only if useful and validated, not as substitute for primary USB tests.
- Native candidate TunerStudio fields errors/errorNum/currentError, syncLossCounter, status flags, engineProtectStatus, secl, freeRAM, loopsPerSecond and sd_status are version-dependent; verify meanings/offsets/availability in actual firmware. Preserve raw codes and vendor provenance. No assumed fixed 128-byte frame, offset or CRC. Tooth/composite logger exploratory pending protocol/resource validation.
- Proposed stale timeout 500 ms initially; measure actual polling. Separate display rendering cadence from polling and SD writes. Reconnect bounded and nonblocking.

## 4. Self-diagnostics (core requirement)
Health page: system status, active/recovered faults, severity, source, first/last occurrence, count, primary/secondary dependency and observed evidence. Distinguish confirmed cause from suspected cause.
| Namespace | Candidate faults |
|---|---|
| USB | host init, oscillator/response, enumeration, unsupported device, disconnect, transfer timeout |
| COM | response timeout, invalid length, CRC if applicable, mismatched firmware |
| SD | init, open/write failure, full, buffer overflow |
| SYS | RAM headroom, watchdog/reset cause where observable, loop latency |
| RTC | absent, invalid clock, oscillator stop, I2C failure, discontinuity |
| PWR | low rail/VBUS/host supply only where measured |
| ECU | raw/native error, sync-loss counter, protection/status, uptime/reset |
Proposed codes USB-001..006, COM-001..004, SD-001..005, SYS-001..004, RTC-001..005, PWR-001..002 are Carvionics registry proposals, not native library codes. USB host nonresponse cannot prove power loss without sensing. If USB fails, data is unavailable, not an independently confirmed engine fault. SD failure must not unnecessarily stop live display; RTC failure must not stop uptime-based logging. Queue diagnostic events in bounded RAM on SD failure, count dropped events, disclose that reboot may lose queue. Watchdog/recovery must not conceal fault history or repeatedly reset without bounds.

## 5. RTC and logger
DS3231 mandatory for standalone hardware. Store calendar timestamp (validity flag), monotonic uptime ms, session ID and optional ECU uptime. Calendar granularity alone insufficient for rapid sync-loss events. Handle millis rollover, invalid RTC/oscillator stop, clock adjustment and unexpected time jumps; fall back to uptime and flag invalid calendar. Configurable time/calendar handling; date-based filenames only for valid clock; unique sessions across reboot. Separate telemetry CSV and diagnostic event CSV with versioned schema, missing data semantics, native fault provenance, safe boundaries/flush and loss counters. Log disconnect/reconnect, boot/reset, sync change, storage fail/recover, clock issues. Optional engine-hours and touch clock settings. Validate SD failure and power interruption behavior; do not promise zero loss.

## 6. Smartphone firmware update — parallel research
Android companion is initially an update delivery tool, not a required operating component. HP downloads Carvionics firmware package (GitHub Releases candidate; no own backend needed for initial releases), then transfers it locally; offline cached updates desirable. Evaluate USB OTG flashing Mega bootloader via actual USB bridge/reset sequence first, including phone compatibility, dedicated programming interface and power interactions with shield/ECU. Avoid assuming Mega supports Wi-Fi OTA/A-B rollback. Compare SD custom bootloader and future BLE/Wi-Fi only if justified; no extra wireless module or custom bootloader committed. Update must target Carvionics, never ECU. Verify hardware/profile compatibility, version, integrity and authenticity (signed manifest/package where feasible, with trust verification appropriate to threat model), preserve settings/logs or migrate explicitly, stable power, parked vehicle, progress/status, interruption/recovery and documented manual fallback. Research rollback limitations; do not claim rollback until proven. Stable/beta/dev channels proposed. Profile/diagnostic database/layout/language package updates separately from core firmware are future options subject to storage/interpreter limits. Android quick inspection later may use direct Speeduino USB OTG or compatible CONSULT/OBD adapter; separate workflow.

## 7. Future ecosystem — not MVP
Additional aftermarket candidates: MegaSquirt, rusEFI, Haltech, Link, MaxxECU, ECUMaster, FuelTech, MoTeC; validate each model/firmware/transport. CAN is a communication layer, not automatic OBD-II compatibility. OBD-II/ISO-TP/UDS/OEM protocols distinct; OEM generic data/DTC/freeze frame where supported; K-line, J1850 and proprietary legacy protocols exploratory.
Nissan CONSULT I/DDL (early GA16DE B13, often called OBD-I) is a promising community-driven OEM use case; later GA16DE variants differ. Confirm ECU part number/model/year/market and service docs. CONSULT needs specific electrical interface/clock/USB bridge, not passive connector conversion or CAN. Existing aftermarket CONSULT USB cable may suffice for Android; validate chipset, OTG, electrical interface. OBD-I is not universal across Nissan/Toyota/Honda/Mitsubishi/etc.; universal adapter with swappable harnesses is exploratory, not required. Workshop Mode concept: raw TPS/MAF voltage, closed throttle status, RPM, coolant, O2, injector pulse, timing, idle control, graphs/min-max/snapshot and read-only codes where supported; validated model-specific reference values only. Assist technician monitoring, no write/active tests. Earlier CONSULT-first suggestion is superseded: M7 additional aftermarket before M8 quick diagnostics/M9 OEM; reassess priority with owner later.

## 8. Benchmarking and adoption research
Initial public-information candidates (not hands-on verified; no claims of feature parity):
| Candidate | Adopt / adapt |
|---|---|
| MSDroid | Speeduino/standalone connectivity, configurable dashboard, log viewer |
| Nissan DataScan I | CONSULT I live data, connection management, diagnostics |
| NisScan Consult 1 | Legacy community UX/workshop workflow |
| MotorData OBD | Modular vehicle profiles and multi-brand support |
| Torque Pro | Gauge configurability and onboarding |
| OBD Fusion | Diagnostic reports, graphs, custom parameters, CSV export |
Prioritize MSDroid for MVP; legacy/OEM benchmarks inform future expansion. Adopt monitoring, read-only codes, dashboard, logs/playback; adapt multi-protocol/profile definitions, extend self-diagnostics, device update and workshop mode. Exclude required cloud, tuning/flashing ECU and actuator control. Inventory behaviors, evidence/source, applicability, decision (adopt/adapt/extend/defer/exclude), acceptance tests. Protocol research leads: K11Consult, OpenConsult, cansult, consult-scan (verify repositories/license/details before reuse); official service manuals, supported open-source docs, legitimate black-box testing, emulator/fixtures; proprietary APK static analysis only if authorized and necessary, never copy code/assets or bypass protections. Build independent implementation/tests. Candidate paths docs/research/FEATURE_ADOPTION_MATRIX.md, REUSABLE_COMPONENTS.md, protocols/ and simulator fixtures; not mandated empty folder scaffolding.

## 9. Separation-ready monorepo (ADR proposal)
Keep yrac/Carvionics and Git history. Target independent firmware, Android, optional protocol libraries, versioned shared specifications, hardware docs, simulator/tests, governance. Audit existing layout first; do not move everything for cosmetic reasons. No heavy Nx/Bazel/Turborepo required. Each component has own native build/test configuration, README, explicit pinned dependencies and independent release when needed. No cross-module private relative imports, absolute workspace paths or circular dependencies. Share versioned schema, diagnostic definitions, firmware update contract, test vectors and compatibility metadata; no forced C++/Kotlin source sharing. Path-based CI only impacted components plus contract/integration checks. Extraction test: component builds/tests in isolation using declared dependencies, so future split requires Git-history extraction and dependency/CI references rather than business logic rewrite. Do not create new repos until independently justified.

## 10. Engineering standards and patch policy
Mandatory maintainability, sustainability, reliability, extensibility, resource efficiency. Apply SOLID proportionally, KISS, DRY, YAGNI, cohesion/loose coupling, clean interfaces without excessive AVR overhead. Clear names, small focused functions, named constants, explicit units and error handling; no speculative abstractions. Avoid unrelated refactors. Test domain/protocol independent of hardware; simulator/fixtures with deterministic timeout, invalid payload, disconnect, storage and RTC faults. Pin/review dependencies and licenses; reproducible build goal, versioned contracts/schema, compatibility or migration. Define numeric RAM/flash/latency/coverage budgets after M0 measurement rather than invent thresholds. Review changes, static checks and no new unjustified warnings. Every patch: issue with versions/evidence -> reproduce -> root cause -> regression test -> minimal scoped fix -> affected and integration regression -> reviewed release/changelog/recovery. UI should not need changes for transport/parser fixes unless contract explicitly changes. Preserve native diagnostic provenance; don't hide errors.
Governance candidates AGENTS.md (agent entry), CONTRIBUTING, testing/patch/dependency/release standards, ADRs, PR/issue templates, CI; add after checking existing files. Definition of done: scoped acceptance met, tests/evidence, build and resource results, documented contract change/migration, no unverified claims, safe fallback, handover; blocked tasks explicitly record missing evidence. No merges/releases without review/owner policy.

## 11. Milestones, dependencies, release targets
| ID | Deliverable | Depends | Proposed release |
|---|---|---|---|
| M0 | Foundation: repo/hardware audit, standards, benchmark, scope/contracts | None | v0.1 |
| M1 | Read-only Speeduino USB and normalized data | M0 | v0.1 |
| M2 | Physical TFT/dashboard | M1 contract | v0.2 |
| M3 | RTC + persistent logger | M1 contract | v0.3 |
| M4 | Health monitor, recovery and reliability | M1–M3 | v0.4 |
| M5 | Smartphone-assisted firmware update | Research starts M0; release integration after M4 | v0.5 |
| M6 | Community beta, safe bench testing and qualified integration | M1–M5 | v1.0-beta |
| M7 | Additional aftermarket ECU | M6 or owner reprioritization | Future |
| M8 | Android quick diagnostics | M6; shared contracts | Future |
| M9 | OEM/legacy, CAN/OBD-II/CONSULT | Validated hardware/protocol research | Future |
Release labels are planning identifiers, not promise or replacement of existing release numbering; reconcile existing versions first. M2/M3 can proceed in parallel after interface contracts stabilize. Dashboard is critical path; Android is parallel research, then independent companion implementation and joint update integration. First sprint: source/hardware audit, governance, adapter contract, Speeduino USB validation and Android update feasibility; benchmark and companion skeleton secondary. No new wireless purchase until feasibility.
 
## 12. Task backlog (52 proposed tasks, M0–M6; not individual GitHub issues yet)
All tasks pending audit/owner start; each row includes deliverable and minimum acceptance evidence. In GitHub use milestones/labels/issue links after deduplication with #1/#2; future M7–M9 epics not detailed yet.
### M0 — Foundation (7)
- [ ] M0-01 Audit repository: inventory source/branches/build/tests and classify retain/refactor/replace/archive/adopt.
- [ ] M0-02 Competitor feature inventory: source/version/evidence and MVP relevance.
- [ ] M0-03 Adoption matrix: owner alignment and acceptance criteria, defer unrelated work.
- [ ] M0-04 Dependency/license review: component inventory and pinned/versioned candidates.
- [ ] M0-05 Hardware/resource audit: actual modules, verified pin/power map, SPI/I2C/USB constraints and measured budget.
- [ ] M0-06 Architecture and governance ADRs: module contracts, quality gates, standalone build/extraction and test strategy.
- [ ] M0-07 Freeze MVP: reconcile issues/docs, evidence and explicit owner approval; include M5 feasibility checkpoint.
### M1 — ECU connectivity (8)
- [ ] M1-01 Transport interface: independent USB transport contract and error/status semantics.
- [ ] M1-02 ECU adapter contract: capability discovery/configuration and mock second adapter.
- [ ] M1-03 USB host bench: identify bridge, supported driver, enumeration and disconnect.
- [ ] M1-04 Firmware/INI compatibility: exact signature and validated channel/protocol mapping.
- [ ] M1-05 Read-only parser: test valid/invalid/partial responses, no ECU writes.
- [ ] M1-06 Unified model: explicit units, validity, capabilities and native provenance.
- [ ] M1-07 Freshness/connection: timeout, stale UI feed and bounded reconnect distinct from engine sync.
- [ ] M1-08 Mock ECU/fixtures: repeatable protocol tests and measured throughput/latency.
### M2 — Dashboard (7)
- [ ] M2-01 TFT compatibility: actual screen/touch and pin tests without TFT modification.
- [ ] M2-02 UI design: readable original layouts and alert hierarchy, minimal distraction.
- [ ] M2-03 Gauge rendering: correct units and values; avoid flicker.
- [ ] M2-04 Navigation: dashboard/logger/health/settings behavior on actual display.
- [ ] M2-05 Live binding: normalized data only, no ECU offsets in UI.
- [ ] M2-06 Missing/stale display: N/A or --, never presented as live.
- [ ] M2-07 Display tests: refresh/latency/RAM under concurrent USB/SD load.
### M3 — Persistent logger (8)
- [ ] M3-01 Storage abstraction: SD mount and bus sharing tests.
- [ ] M3-02 RTC: detect DS3231, battery/clock persistence and setting.
- [ ] M3-03 Timestamp validity: rollover, clock discontinuity and uptime fallback.
- [ ] M3-04 Sessions: unique IDs, reboot/power-cycle file handling.
- [ ] M3-05 Telemetry CSV: versioned schema, units, sample gaps and validity.
- [ ] M3-06 Diagnostic event format: native codes, calendar+uptime, provenance.
- [ ] M3-07 Storage failures: full/write/disconnect/recovery, bounded queue and drops.
- [ ] M3-08 Export/validation: readable files, interrupted writes and comparison to reference data.
### M4 — Self-diagnostics (8)
- [ ] M4-01 Registry: stable IDs/severity and observed-vs-inferred status.
- [ ] M4-02 Native ECU errors: verify INI/code semantics, preserve raw values.
- [ ] M4-03 USB/protocol: init/enumeration/timeouts and downstream dependency.
- [ ] M4-04 SD/RTC: independent fault status and degraded operation.
- [ ] M4-05 Health monitor: active/recovered/occurrences, readable UI.
- [ ] M4-06 Fault dependency: primary vs secondary; no false sync-loss inference.
- [ ] M4-07 Recovery: bounded retries, watchdog/resets where observable.
- [ ] M4-08 Fault-injection tests: simulate faults; no stale data, graceful degradation, budget evidence.
### M5 — Smartphone update (7)
- [ ] M5-01 Early feasibility: Android USB host/bootloader/bridge/reset/power tests on isolated bench, compare alternatives.
- [ ] M5-02 Firmware package: defined format and versioning; separate ECU identity.
- [ ] M5-03 Manifest: hardware compatibility, release channels and version policy.
- [ ] M5-04 Authenticity/integrity: verify package and reject wrong/corrupt images.
- [ ] M5-05 Android companion: independent build, simple install flow, permission/disconnect handling.
- [ ] M5-06 Recovery: target-specific interruption/manual fallback, settings/log preservation; rollback only if proven.
- [ ] M5-07 Bench regression: interrupted updates, wrong image, repeat updates; ECU never flashed.
### M6 — Community beta (7)
- [ ] M6-01 Hardware compatibility docs: validated BOM, pinout, limitations and safety review.
- [ ] M6-02 User guide: dashboard, logger, health, update, recovery and safe use.
- [ ] M6-03 Packaging: versioned release artifacts and changelog.
- [ ] M6-04 Known limitations: measured budgets and explicit unsupported combinations.
- [ ] M6-05 Feedback: opt-in sanitized logs, issue template, no telemetry by default.
- [ ] M6-06 Community acceptance: bench and qualified vehicle tests, compare against TunerStudio and report sync-loss investigation results without distracting driver.
- [ ] M6-07 Release readiness: review all acceptance evidence; owner decision before beta distribution.

## 13. Existing repository reconciliation (preliminary documentation read only)
Main README currently describes Carvionics EFIS PlatformIO/C++ passive UART/secondary CSV, Mega/Uno, conflicting 2.4-inch parallel versus ST7735 SPI display descriptions, differing version/performance claims, and legacy binary offsets. It also describes treating several valid RPM frames as synced and conflating timeout with SYNC_LOSS. These are documentation-level discrepancies, not verified source defects. M0 must inspect actual code/build, identify reusable display/parser/state components, record baseline and address semantics via scoped changes. Never treat README 'production ready' or previous RAM/flash figures as evidence for the new USB hardware. No source audit/build/bench tests completed by this documentation update.

## 14. Handover status
Existing issues #1 (MVP) and #2 (multi-ECU architecture) remain relevant; this document clarifies updated priorities. Draft PR #3 is the documentation handover vehicle. No hardware procurement beyond prior selections, no source changes, no implementation starts, no compatibility claims. Open decisions: exact module IDs, pin mapping, supply protection, ECU firmware and USB driver, RTC battery design, Android USB update feasibility, measured resource targets, release version migration. Next owner-authorized action: M0 audit and early M5-01 research in parallel.

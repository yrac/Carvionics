# Carvionics — Project context and decision log
Updated: 2026-12-29. Consolidated discussion summary, not a verbatim transcript or audit of current code.

## Start here for coding agents
Read this file, repository instructions and existing code, then issues #1 and #2. Report discrepancies before implementation. Planning only; implementation on hold pending owner approval. Do not silently expand scope, change hardware or claim compatibility. Maintain this document as decisions evolve.

## Product vision
Universal automotive dashboard, local data logger and diagnostic platform, independent of laptop/phone. Speeduino first; future standalone and OEM ECU support. Read-only monitoring, not ECU tuning, actuator control or clearing codes. Three proposed modes: Dashboard, Logger, Workshop.

## MVP decisions
- Mega 2560, existing Uno-format TFT touchscreen shield with microSD, full-size MAX3421E USB host shield, DS3231 RTC mandatory, independent protected regulated dashboard supply.
- Preserve TFT without modification; prefer side-by-side host placement to reduce thickness. Full-size host preferred over mini for potential onboard logic translation; actual clone/jumpers and level compatibility unverified.
- Dashboard is USB host, ECU is device. Phone previously powered ECU Arduino via USB with ignition off; this does not establish that all ECU peripherals were powered. Do not assume ECU USB powers dashboard. Verify backfeed, VBUS, power budget, pin conflicts, SPI/SD/host coexistence and I2C. Bench validation and qualified vehicle integration.
- Reference use case GA16DE Speeduino: investigate intermittent sync loss near 1800 RPM, distinguish ECU sync loss from communication loss or resets. No live driving interaction.
- Exact ECU firmware/INI, USB bridge, TFT revision and pin map pending validation. No final wiring approved.

## Firmware
Platform/HAL -> transport abstraction -> ECU adapter -> unified data model -> UI/logger/diagnostics. Managers for USB, ECU protocol, display, storage, RTC, diagnostics and recovery. Nonblocking scheduling, bounded buffers, measured RAM/latency, explicit resource ownership. Mega has limited SRAM; prefer compile-time adapters initially. ESP32-S3 future candidate, not committed migration.
- Normalize RPM, MAP, TPS, CLT, IAT, ignition advance, injector pulse width, lambda, voltage, sync count; explicit units and capabilities. Preserve raw/native values when useful.
- Validity states valid/stale/unsupported/unavailable/invalid. Never show stale data as live or unsupported as zero. Proposed freshness timeout 500 ms, tune to measured polling.
- Verify Speeduino firmware signature, protocol, INI and USB driver. Candidate TunerStudio fields errors/errorNum/currentError, syncLossCounter, status flags, freeRAM, loopsPerSecond, secl; names/offsets/semantics version-dependent, not verified for target. Tooth/composite logger feasibility pending.

## Self-diagnostics
Core requirement. Health monitor with subsystem status, primary/secondary dependencies, native codes, severity, occurrence count, active/recovered state. USB initialization/oscillator/enumeration/transfer/disconnect; COM timeout/length/CRC; SD init/open/write/full/buffer overflow; SYS memory/reset/watchdog; RTC absent/invalid/oscillator stop/I2C/time discontinuity; PWR only when observable. Example namespaces USB-001, COM-001, SD-003, SYS-002, RTC-001 are proposed internal codes, not library codes. Host nonresponse cannot prove power failure without sensing. SD failure should not stop live display. Automatic bounded recovery and RAM event queue with dropped-event count; queue can be lost on reboot. Distinguish unavailable downstream subsystems from independent faults.

## RTC and logging
DS3231 mandatory; verify battery circuit (nonrechargeable cells must not be charged). Calendar timestamp + monotonic uptime + session ID + ECU uptime where supported. Calendar validity flag, rollover and time discontinuity handling. Continue uptime logging if RTC fails. Separate telemetry and diagnostic events CSV, date-based filenames, clock setting, session history. Engine running hours optional. RTC calendar resolution alone insufficient for fast events.

## Multi-ECU expansion (issue #2)
Reuse physical interfaces where compatible; protocol interpreter is software. USB/MAX3421E, UART/RS232 appropriate interface, CAN controller/transceiver, future wireless. No dedicated interpreter processor required. Candidate MegaSquirt, rusEFI, Haltech, Link, MaxxECU, ECUMaster, FuelTech, MoTeC; model/firmware-specific compatibility unverified. Mock second adapter must demonstrate reuse of UI/logger/diagnostics. Preserve native error provenance. CAN is not equivalent to OBD-II; ISO-TP, OBD-II, UDS and OEM protocols are separate layers.

## Legacy OEM and Workshop Mode (new proposal)
Early B13 GA16DE may use Nissan CONSULT I (often called OBD-I); later GA16DE variants may use OBD-II. Confirm ECU part number, model/year/market and service documentation; no universal GA16 compatibility claim. CONSULT I needs its own compatible interface, not CAN. Community use case: owners retaining original ECU need laptop-free live data for technician-led sensor checks, especially TPS and MAF. Workshop mode proposal: raw sensor voltage, closed throttle status, RPM, coolant, O2, injector pulse width, ignition timing, idle control where available; graphs, min/max, snapshots, diagnostic codes, model-specific reference data only from verified manuals. No physical adjustment instructions or write/active-test commands. Generic OBD-II future: supported PIDs, DTC read, freeze frame where available. Legacy K-line and other protocols exploratory.

## Roadmap
MVP issue #1: P0 audit/freeze interfaces; P1 bench read-only Speeduino communication; P2 display/SD/freshness; P3 RTC; P4 diagnostics/recovery; P5 simulated fault tests; P6 qualified integration. Expansion issue #2: adapter boundary from day one; second adapter mock, then actual compatibility testing. Proposed post-MVP priority: Nissan CONSULT I and Workshop Mode before broad CAN/OBD-II, based on identified community need; owner to confirm priority. Other standalone/OEM protocols later. No additional hardware purchase required now.

## Acceptance and handover
Validate no stale live values, independent SD/RTC failure handling, fault provenance, timestamp validity, resource budgets, exact firmware compatibility and read-only behavior. Record evidence and open questions. No source implementation in this documentation change. Existing repo conventions and actual implementation have not been audited.

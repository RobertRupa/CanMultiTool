# Implementation plan

All stages NOT STARTED; documentation foundation only. Dependency and hardware evidence gates must precede claims of implementation.

| Stage | Deliverables | Exit criteria |
|---|---|---|
| 0 / v0.1 | P4/C6 IDF projects, pinned dependency manifests/locks, CI, resource manifest/BSP, LVGL boot and hardware status | Clean builds, board probe, panel/touch, SD+Wi-Fi simultaneous read/write/reconnect, audio, USB, UART0, disabled RS485/UART1 capability checks; camera disabled |
| 1 / v0.2 | CAN HAL, silent scan, raw capture, dispatcher, Live Monitor, SD binary sessions | Known test frames verified against reference, 11/29-bit/RTR, no analyzer TX/ACK, drop counts, SD recovery and bitrate confidence |
| 2 / v0.3 | AP/STA/AP+STA captive portal, mDNS, local REST/WS, embedded WebGUI, USB CDC and GVRET TCP/USB | Browser works offline and without SD, simultaneous LCD/SD/Wi-Fi, real SavvyCAN receive tests on both transports, slow clients isolated |
| 3 / v0.4 | Message registry, composable filter engine, tags/groups, timing/bit profiles, DBC | Deterministic fixtures, raw capture unaffected, bounded memory, import and signal plotting |
| 4 / v0.5 | Device registry, passive ISO-TP/OBD-II/UDS/J1939, BLE GATT | Address provenance, no automatic identity, malformed sequences rejected, pairing and coexistence tested |
| 5 / v0.6 | Relationship graph, baseline compare, anomaly detection and session export | Evidence-backed graph, confidence and false-positive caveats, comparison fixtures, file compatibility tests |
| 6 / v0.7 | P4 signed OTA A/B, C6 staged OTA, settings/recovery, up to 3 channels after pin validation | Rollback and radio recovery, no capture interruption by unexpected OTA; independent channel traffic tests |
| 7 / v1.0 | Feature completion, performance and release hardening | 24 h soak, documented max supported load, measured loss/error/latency, security and dependency audit, reproducible release artifacts |

## First sprint
Resolve IDF v6.1.1 components and C6 match; inspect Multi-HUB actual P4 hardware init and upstream combined SDMMC example; reproduce owner-confirmed SD+Wi-Fi behavior; consume the owner-approved modified-board manifest (CAN0 TX26/RX27; UART1/RS485 disabled; CAN1/2 unset); board self-test UI; synthetic host tests; document actual commands and results. Then add silent CAN bench capture and logging. Do not implement all services as hollow stubs.

## Acceptance matrix
Test per-channel and aggregate at documented bitrates/load with independent generator/receiver (1 Mbit/s Classic upper target); report measured frame counts, sequence gaps and queue watermarks. LCD+SD+Wi-Fi+USB streaming under load; BLE later. Simulate card removal, full disk, power interruption, Wi-Fi drop, C6 unavailable, malformed clients, no traffic, time sync changes and OTA failure. 24 h soak, no unbounded memory growth; recover complete records. Actual SavvyCAN versions and captures recorded; no claim of full compatibility from protocol parser unit tests alone. Feature status tracked by evidence, not estimated percentages.

## Extension workstream (after core capture and registry)
| Milestone | Dependencies | Exit criteria |
|---|---|---|
| E1 Runtime + SDK | Stage 3 | QuickJS component resolves and builds; versioned read-only SDK; loop interruption, memory and event quotas, invalid import and cleanup tested |
| E2 App/package manager | E1 | SD/WebGUI install, manifest validation, trust/grant review, start/stop, staged update/rollback, crash recovery |
| E3 Vehicle Packs | Stage 4 + E2 | Generic OBD pack and synthetic vendor fixture; offline import, decoder provenance, passive fingerprint ambiguity test, no automatic active diagnostics |
| E4 Dashboards/workflows | E2/E3 | Shared declarative schema for LVGL/web, controlled workflow cancellation and reports, virtual CAN test inputs |
| E5 Advanced analysis | Stage 5 | Trigger/flight recorder, differential views, timeline, DBC edit, report/export, virtual replay isolation, multi-bus correlation |
| E6 Extension hardening | E1–E5 | Concurrent script/SD/Wi-Fi/SavvyCAN stress, signed package rollback, API compatibility, negative tests and memory/CPU measurements |

P0 core capture/WebGUI/SavvyCAN remains first. Extensions are planned before stable v1.0; exact release numbering follows measured progress. Additional protocol adapters P2 are optional after core stabilization.

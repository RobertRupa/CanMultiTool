# CanMultiTool

Local-first standalone CAN/OBD diagnostic workstation for Guition JC4880P443C_I_W (ESP32-P4 + ESP32-C6), using the M5Stack Unit CAN U085 (CA-IS3050G), TWAI TX GPIO26 / RX GPIO27 on the owner-modified board with physically disconnected RS485.

**Status:** documentation and design foundation only; no firmware implementation or hardware acceptance is claimed.

## Product scope

- Passive multi-channel Classical CAN capture, bitrate discovery, frame inspection and SD recording.
- Message/device/signal registries, filters, tags, groups, traffic profiles, statistical relationships and session comparisons.
- ISO-TP, OBD-II, UDS, J1939 and CANopen diagnostic decoding; authorized read-only diagnostics.
- Native LVGL touchscreen UI and independent, device-hosted WebGUI, REST and WebSocket API.
- SavvyCAN compatibility through GVRET over USB CDC and TCP/IP.
- Wi-Fi AP/STA/AP+STA, captive setup portal, mDNS, BLE GATT, independent USB serial.
- Full board peripheral service layer except camera; signed Wi-Fi OTA for P4 and compatible C6 updates.
- Owner confirms microSD and Wi-Fi work simultaneously; reproduce and benchmark under CAN load.

## Documentation

| Document | Scope |
|---|---|
| [PRODUCT](docs/PRODUCT.md) | Assumptions, requirements, priorities |
| [HARDWARE](docs/HARDWARE.md) | Board, pins, resources, bring-up |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Components, concurrency, contracts |
| [DATA_MODEL](docs/DATA_MODEL.md) | Capture, profiles, graphs, storage |
| [PROTOCOLS](docs/PROTOCOLS.md) | CAN and diagnostics, SavvyCAN |
| [UI_UX](docs/UI_UX.md) | LVGL and embedded WebGUI |
| [API](docs/API.md) | Local API and transports |
| [SOFTWARE_STACK](docs/SOFTWARE_STACK.md) | Current SDK and dependency policy |
| [ENGINEERING](docs/ENGINEERING.md) | Development methodology, verification |
| [SECURITY](docs/SECURITY.md) | Safety, auth, OTA |
| [ROADMAP](docs/ROADMAP.md) | Implementation stages and acceptance |
| [KNOWLEDGE](docs/KNOWLEDGE.md) | Evidence ledger and durable project memory |
| [AGENTS](AGENTS.md) | Mandatory agent workflow and skills index |

Start with AGENTS.md before modifying code. Board reference: [ESP32-P4-Multi-HUB](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/tree/docs/architecture-llm-foundation).

## Design baseline

ESP-IDF 6.1.1, C++20, FreeRTOS, LVGL 9.6, ESP-Hosted 3.1.0. Exact resolved dependencies must be compiled and tested before promotion. No cloud dependency. No automatic CAN transmission, actuator control or replay on operational networks. All unknown hardware capabilities must be reported honestly.

## Extension platform
Installable JavaScript applications, vehicle/vendor packs, declarative dashboards and diagnostic workflows without rebuilding firmware. See [EXTENSIONS](docs/EXTENSIONS.md), [SCRIPT_SDK](docs/SCRIPT_SDK.md), [VEHICLE_PACKS](docs/VEHICLE_PACKS.md), [ADVANCED_ANALYSIS](docs/ADVANCED_ANALYSIS.md) and [ADR 0002](docs/adr/0002-app-runtime.md). These are planned capabilities, not implemented. Board profile: [manifest](boards/jc4880p443c_i_w/board.json).

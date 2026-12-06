# Project knowledge and evidence ledger

Last updated: 2026-12-06. Durable agent memory; read at start of every task. Evidence labels: OWNER (explicit user report), PRIOR-HW (previous project hardware audit), UPSTREAM (official docs/release), PROPOSED (decision not validated), NEW-HW (new measured evidence). Never silently upgrade evidence.

| ID | Fact | Evidence / source |
|---|---|---|
| K01 | Repository RobertRupa/CanMultiTool, branch main, separate new firmware project | OWNER / repository |
| K02 | Board JC4880P443C_I_W, ESP32-P4 + ESP32-C6; IS3050G initial transceiver | OWNER |
| K03 | microSD and Wi-Fi work simultaneously | OWNER 2026-12-06; supersedes prior concern, no new load log supplied |
| K04 | SavvyCAN compatibility required; device must host its own independent WebGUI | OWNER 2026-12-06 |
| K05 | LVGL large readable UI, full board peripheral backend except camera, SD logging, BT, AP/client, captive portal, mDNS, USB serial and Wi-Fi OTA | OWNER |
| K06 | Prior P4 probe rev 3.2, 16 MB flash, 32 MB PSRAM; ST7701S/GT911, Wi-Fi STA, encrypted NVS and HTTP demonstrated | PRIOR-HW [audit](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/blob/docs/architecture-llm-foundation/docs/audits/2026-11-07-p4-hmi-wifi.md) |
| K07 | Prior C6 OTA over SDIO tested; host/radio 3.1.0 in audit; no CanMultiTool build | PRIOR-HW [audit](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/blob/docs/architecture-llm-foundation/docs/audits/2026-11-07-c6-host-ota.md) |
| K08 | P4 has three Classic TWAI nodes; no native FD; C6 BLE not Classic SPP | UPSTREAM official IDF docs |
| K09 | Latest stable target IDF 6.1.1, LVGL 9.6.0~1, Hosted 3.1.0; see SOFTWARE_STACK | UPSTREAM checked 2026-12-06; combined build unverified |
| K10 | Superseded: prior GPIO30/31 candidate and RS485-preservation assumption replaced by K12 | PROPOSED (historical) |
| K11 | Local-first C++20/DI/MVC, landscape LCD, GVRET CDC/TCP, independent bounded capture fanout | PROPOSED design |

## Open questions
Confirm physical Grove adapter pin order, logic levels/termination and disconnected MAX485 topology; PCB revision and CAN bench acceptance; working microSD/Wi-Fi slot/init details from owner or source; USB port roles and BLE HCI config; power telemetry availability; IDF 6.1.1 dependency resolution; software license choice (owner decision). No firmware compiled or flashed as of foundation commit.

## Source index
[Multi-HUB branch](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/tree/docs/architecture-llm-foundation), [hardware](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/blob/docs/architecture-llm-foundation/docs/HARDWARE.md), [vendor reference](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/blob/docs/architecture-llm-foundation/docs/BOARD_VENDOR_REFERENCE.md), official ESP-IDF and registry links in SOFTWARE_STACK, SavvyCAN sources in PROTOCOLS. Inspect actual source before reuse; verify license; no secrets or restricted datasheets copied.

## Update format
Date | evidence label | claim | exact source/commit/test command | result | limitation | next action. Append concise durable observations; move long command outputs into sanitized audit files. Preserve superseded claims with explanation when relevant. Never record private network credentials, VINs, keys or raw personal captures.

## Owner corrections and extensions (2026-12-06)
| ID | Fact | Evidence |
|---|---|---|
| K12 | M5Stack Unit CAN U085 (CA-IS3050G); GPIO26 TX, GPIO27 RX approved; RS485 physically disconnected. Use native TWAI not UART. UART1 and RS485 disabled in modified-board profile. | OWNER; [manufacturer pin map](https://docs.m5stack.com/en/unit/Unit_CAN); not measured in CanMultiTool |
| K13 | Extend project with installable scripts/apps and vendor packs, plus previously proposed extensions. | OWNER request |
| K14 | QuickJS-NG 0.14.0 available as espressif/quickjs-ng, target candidate; runtime integration untested. | UPSTREAM [registry](https://components.espressif.com/components/espressif/quickjs-ng), checked 2026-12-06 |
| K15 | Runtime, SDK, package manifests, fingerprint engine, dashboards, workflows, virtual CAN and advanced analytics are design proposals only. | PROPOSED |

No new firmware or hardware validation performed. Prior requirement to leave CAN pins unset is superseded for CAN0 in the explicitly modified board profile only.

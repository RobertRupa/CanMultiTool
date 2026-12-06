# Product requirements

## Purpose
CanMultiTool is a standalone, local-first diagnostic workstation for authorized automotive and industrial CAN networks. It must remain useful without a PC, Internet or radio connection. SavvyCAN is an optional interoperable desktop client, not the product UI or backend. First hardware is JC4880P443C_I_W plus IS3050G-family transceiver.

## Functional requirements
| ID | Priority | Requirement / acceptance |
|---|---|---|
| HW-01 | P0 | BSP for all available board peripherals except camera; capability registry exposes actual state and failure reason. |
| HW-02 | P0 | Preserve concurrent SD and Wi-Fi (owner-confirmed); reproduce with load and measure drops. |
| CAN-01 | P0 | Capture Classic CAN 11/29-bit data and RTR frames with channel, monotonic timestamp, flags, DLC and payload. |
| CAN-02 | P0 | Passive bitrate scan, manual timing override, frames/s, observed errors, bus status and estimated utilization. No traffic is unknown, not proof of no nodes. |
| CAN-03 | P0 | Model up to three independent TWAI controllers; initial channel only until pin/resource validation. |
| LOG-01 | P0 | Start/stop/rotate sessions to SD, raw append-only log, indexes, metadata, recover after interruption, explicit dropped-record counters. |
| UI-01 | P0 | Large readable landscape LVGL, local operation and configuration, Polish/English. |
| NET-01 | P0 | AP, STA, AP+STA; captive portal, DHCP, reconnect, mDNS hostname, credential protection. |
| WEB-01 | P0 | ESP32-P4-hosted WebGUI, offline assets, responsive browser UI, REST and WS; no external server/CDN. |
| USB-01 | P0 | USB CDC app communication, separate debug/console; binary data never mixed with log text. |
| GV-01 | P0 | SavvyCAN GVRET mode over USB and TCP/IP, receive frames, discover supported buses and settings; test actual unmodified SavvyCAN. |
| BLE-01 | P1 | C6 BLE GATT status, configuration and bounded filtered capture; no Classic SPP assumption. |
| ANA-01 | P1 | Per-channel ID/IDE/RTR registry, rates, timing/jitter, unique payload estimates and bit activity. |
| ANA-02 | P1 | Composable filters (ID/mask, DLC, bytes, changes, time, tags, device, protocol, errors), per-consumer scope, saved presets. |
| ANA-03 | P1 | Editable device, message and signal names, tags, notes, groups, assignments; evidence/confidence tracked. |
| ANA-04 | P1 | Baseline profiles, comparison across sessions, new/missing IDs, timing and payload changes, graph of statistical relationships. |
| ANA-05 | P1 | Import DBC, decode signals, plots and export with units/endianness; unknown messages remain raw. |
| DIAG-01 | P1 | Passive ISO-TP, OBD-II, UDS, J1939; authorized read-only diagnostics in controlled context. |
| OTA-01 | P1 | Wi-Fi signed OTA P4 A/B rollback; C6 compatible staging and verified health. |
| EXT-01 | P2 | CANopen, external CAN FD controller abstraction, optional RS485/Modbus monitoring and LIN via separate physical interface. |

## Non-functional requirements
No dependencies on cloud, GUI or network for capture. Separate acquisition/analysis/storage/transport queues. Bounded memory and parser lengths. No silent data loss; expose per-channel and per-sink counters. Settings survive reset; defaults safe; unsupported capabilities disabled explicitly. Maintain 24 h recording target, independent client disconnect, SD failure recovery and upgrade rollback. Performance targets are measured, not promises.

## Out of scope
Camera/CSI, automatic vehicle control, unauthorized access, arbitrary replay/injection on operational networks, ECU programming and security bypass. CAN FD is not native to ESP32-P4. Do not claim physical ECU identity from an arbitrary CAN ID. No production automotive safety certification.

## Priorities
P0 foundational MVP; P1 analysis and complete connectivity/diagnostics; P2 expansion. All listed P0/P1 requirements are product scope, not implemented status.

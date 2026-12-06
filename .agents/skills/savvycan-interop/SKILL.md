---
name: savvycan-interop
description: Implement and verify GVRET compatibility with unmodified SavvyCAN via dedicated USB CDC and opt-in TCP.
---
# SavvyCAN interoperability
Read PROTOCOLS, API and SECURITY. Pin upstream SavvyCAN and ESP32RET references and check licenses. Derive wire contract from actual source, create golden vectors and incremental parser tests, cap malformed input and unsupported commands. Implement device/bus discovery and passive frame streaming, timestamp wrap and reconnect. Keep binary CDC separate from logs, TCP port configurable and off by default; local permission gates cannot be bypassed by remote commands. Keep independent LCD, WebGUI and SD sinks. Verify actual SavvyCAN connection on USB and TCP, known reference frames, channel mapping and slow client; independently verify silent bus. Report supported command subset, tested version and failures; no full-compatibility claim without evidence.

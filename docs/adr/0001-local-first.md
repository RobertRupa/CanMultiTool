# ADR 0001 — Local-first, native ESP-IDF workstation

Status: proposed design, 2026-12-06.

Use independent P4 application and C6 coprocessor targets; native ESP-IDF 6.1.1 baseline, modern TWAI API, C++20 domain, LVGL and device-hosted web UI with a shared service layer. Implement GVRET adapter rather than fork ESP32RET or require SavvyCAN for operation. Raw capture fanout isolated from all UIs. Start with one silent Classic CAN channel, support multiple channels in model. Alternatives: Arduino port (less direct lifecycle control); SavvyCAN-only adapter (fails standalone requirement); mandatory desktop service (fails local-first). Consequences: more initial architecture and validation work, better peripheral ownership and interoperability; current dependency combination and actual electrical validation remain pending. Owner subsequently approved CAN0 TX26/RX27 on physically disconnected RS485 profile; see ADR 0002 and HARDWARE.

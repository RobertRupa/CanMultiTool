---
name: esp-idf-development
description: Implement and build native ESP-IDF P4/C6 firmware with current stable components, reproducible locks and tests.
---
# Firmware development
Read SOFTWARE_STACK, ARCHITECTURE, ENGINEERING and AGENTS. Confirm latest stable official release and registry versions when changing SDK/dependencies; use pinned IDF and compatible P4/C6 versions, resolve component manifests and locks; never use floating master. Inspect current source and build environment; use modern ESP-IDF APIs and migration notes, C++20 RAII, explicit ownership and bounded queues. Build separate targets with idf.py, run host and target unit tests where available. Record exact commands, sizes/partition limits, failures and hashes. No flash/eFuse writes without authorization. Add CI and dependency checks as implementation arrives; no fabricated build results. If a dependency conflict occurs, record evidence and propose smallest stable fallback ADR.

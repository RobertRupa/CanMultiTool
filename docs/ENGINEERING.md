# Engineering methodology

Use requirements-driven incremental development, OOP and dependency inversion, MVC/presenter separation for UI, explicit service contracts and composition root. Keep board definitions outside business logic. ADR for SDK/version, resource assignments, persistence and protocol compatibility. Use typed status/error propagation and RAII; document task ownership, timeouts, buffer caps, allocation and shutdown paths. Prefer official Espressif examples over ad hoc ports; reuse only reviewed compatible code with attribution and license. No copy of unrelated Zigbee/Matter or confidential vendor docs. Use clang-format and static analysis on touched code, no committed managed_components/build cache, binaries, secrets or capture logs.

## Workflow
1. Read AGENTS and relevant knowledge/requirements; inspect repository and hardware evidence.
2. Select smallest acceptance-backed vertical slice; record explicit assumptions and affected requirement IDs.
3. Design interfaces/data format and tests before integration; write host tests with synthetic CAN traces, malformed data, timestamp wrap, queue overflow and state transitions.
4. Implement and build P4/C6 separately with pinned dependencies; run unit/integration tests; review resource ownership.
5. On available hardware use read-only probes and isolated bench tests, verify side effects and independent references. Do not mark hardware acceptance from build success.
6. Record exact commands, SDK versions, firmware hash, board revision, observed results and unresolved issues in docs/audits/; update KNOWLEDGE and ROADMAP status.
7. Small focused commits, CI build matrix and release artifacts with checksums. No fake green status.

## Quality gates
Host tests, P4 build, C6 build, reproducible clean build, dependency/license audit, parser negative tests, throughput/drop metrics, SD+Wi-Fi soak, GUI usability, USB/TCP SavvyCAN actual interoperability, BLE coexistence, signed OTA recovery. 24 h test target at documented frame rates, report p95/p99 latency, queue watermark, heap/PSRAM trends, storage gaps and watchdog resets. Synthetic test fixtures labelled. Safe default even after corrupt config/restart.

## Extension engineering gates
Version package/schema/SDK separately from firmware; golden fixtures, compatibility matrix, deterministic virtual CAN source and mock native bindings for host tests. Test untrusted manifest inputs, SDK permission denial, quota exhaustion, cleanup, staged updates and UI parity. Benchmark capture while apps run; keep extension feature flag off until resource limits and failure isolation pass. Do not copy proprietary vendor diagnostics or unlicensed DBC data.

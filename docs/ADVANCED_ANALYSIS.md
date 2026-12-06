# Advanced analysis and tools
Planned, build in bounded vertical slices after capture and message registry.

- Differential Analyzer: compare time-aligned windows or baseline/current sessions; normalize duration/conditions, show new/missing IDs, rate/period/bit changes and event markers.
- Device/vehicle fingerprinting: evidence-based candidates, unknown allowed; no automatic physical identity or causal claim.
- Signal Discovery: bit transitions, byte ranges, periodicity, candidate fields/counters/checksums; require manual verification and source provenance before promoting signal definitions.
- Flight Recorder: bounded pre-trigger ring, configurable post-trigger window, copy to SD in chunks, explicitly report truncation/drops; independent raw recording.
- Trigger Engine: validated predicates on messages/signals/events/statistics with cooldown/debounce; permitted actions mark event, save flight recorder, local notification or report. No physical transmission.
- Diagnostic Workflow Engine: versioned declarative bounded steps, conditions, timeout, cancellation, read-only service permissions, result provenance; validate graph cycles/iteration bounds.
- Virtual CAN: replay recorded/synthetic sessions into isolated analysis pipeline with independent virtual source ID, time scaling and pause/step, never connect to physical bus TX or mix unlabeled sources.
- Session Timeline: time-aligned events, changes and anomalies, indexed range queries; traceable source records.
- Report Generator: offline HTML/JSON/CSV with session metadata, method, findings, confidence, losses and limits; escape untrusted content, redact sensitive metadata.
- DBC Editor: schema/bit layout/endian/scale/units validation, revision history and export; edits never mutate raw capture.
- Multi-Bus Analyzer: independently timestamped channels, known clock uncertainty, top-K bounded cross-channel correlations, no inferred gateway forwarding proof without corroboration.
- Dashboard Designer: shared declarative schema (gauge, label, progress, chart, table, indicator, hex/bitmap, graph, forms), source bindings, units/ranges, missing state, LVGL/web parity. No arbitrary native widget access.

Acceptance: deterministic synthetic fixtures, bounded memory/storage, explicit provenance and loss, virtual replay isolation, performance during live recording and slow clients. No feature marked implemented until tests pass.
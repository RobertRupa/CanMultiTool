---
name: can-diagnostics
description: Implement passive CAN acquisition, protocol decoding, filtering, registries and evidence-based analytics.
---
# CAN diagnostics
Read PRODUCT, DATA_MODEL, PROTOCOLS, SECURITY. Start from known synthetic frame fixtures and official TWAI APIs; verify 11/29-bit flags, RTR, DLC, timestamp origin/wrap, channel and sequence. Default silent; no automatic transmission. Preallocate ISR-safe buffers, independent sink queues, count all overruns. Add unit tests for invalid frames, ISO-TP timeout/length and malformed DBC; passive decoding never emits flow control. Implement bounded timing/bit statistics and confidence-labelled relation hypotheses; do not map ID to physical ECU without evidence. Test filtering independently of raw SD logging and compare sessions with normalized duration. For active diagnostic read tests require explicit approved bench context; no programming, actuation or bypass. Record reference comparison and limitations.

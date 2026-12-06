# CanMultiTool agent instructions

## Mandatory context
Before editing, read README.md, docs/KNOWLEDGE.md, docs/PRODUCT.md, docs/HARDWARE.md, docs/ARCHITECTURE.md, docs/SOFTWARE_STACK.md and the relevant domain document. Read ROADMAP.md and inspect git status, existing code and tests. Consult the relevant skill below. User corrections supersede earlier assumptions; persist durable evidence with provenance. Do not treat an unverified claim or an illustrative screenshot as hardware proof.

## Operating rules
- Documentation, identifiers, comments, commits and tests in English; user-facing reports in Polish, concise terminal/TUI style.
- Use current stable official Espressif SDK/components where supported; pin exact versions and dependency locks. Do not silently downgrade, use master or mix incompatible P4/C6 versions.
- Prefer ESP-IDF, modern C++20 with RAII and explicit dependency injection, typed contracts, host-testable domain code. No Arduino compatibility layer by default.
- Implement small vertical slices, not empty feature placeholders advertised as working. Keep UI, network, storage and hardware access separated.
- Own hardware resources centrally; verify pin conflicts, board revision, rails, DMA and SDMMC slot ownership before activation. Camera excluded. Preserve microSD+Wi-Fi coexistence.
- CAN starts in silent/listen-only mode. Diagnostics require explicit local authorization and appropriate test context; never silently enable TX from GVRET, USB or network commands. No autonomous vehicle actuation or unsafe tests on operational networks.
- Treat all external CAN, USB, BLE, DBC, SD and HTTP input as untrusted. Bound memory, queues, parsers, rates and timeouts. Never log secrets.
- Run safe read-only inspection, builds and tests autonomously when available. Do not erase flash, burn eFuses, overwrite radio firmware, alter wiring or perform active vehicle tests without explicit approval.
- Never claim compilation, flashing, interoperability or hardware validation without evidence. Distinguish proposed, implemented, build-tested, simulated, hardware-tested and owner-reported.
- Preserve existing user changes; no force pushes, unrelated cleanup, build outputs, credentials or private capture data in git.
- On completion record commands, versions, results, errors, remaining risks and next step. Update knowledge only with durable facts, not guesses.

## Skills
Repository-local agent skills use .agents/skills/<name>/SKILL.md. Read applicable instructions before working, even if your agent does not auto-discover skills.

| Skill | When |
|---|---|
| [hardware-bringup](.agents/skills/hardware-bringup/SKILL.md) | board, wiring, peripheral changes |
| [esp-idf-development](.agents/skills/esp-idf-development/SKILL.md) | firmware, SDK, CI |
| [can-diagnostics](.agents/skills/can-diagnostics/SKILL.md) | capture, decoding, profiles |
| [savvycan-interop](.agents/skills/savvycan-interop/SKILL.md) | GVRET and host interoperability |
| [ui-webgui](.agents/skills/ui-webgui/SKILL.md) | LVGL, web, API |
| [verification-memory](.agents/skills/verification-memory/SKILL.md) | testing, release, knowledge updates |

Definition of done: requirements traced, tests executed where possible, failure modes exercised, documentation and evidence updated; otherwise report incomplete acceptance.

## Extension platform rules
Read EXTENSIONS, SCRIPT_SDK, VEHICLE_PACKS, ADVANCED_ANALYSIS before extension changes. Respect owner-approved CAN0 GPIO26/27 on modified hardware only; never initialize UART1 or RS485 there. Treat scripts as trusted/reviewed extensions, not sandboxed arbitrary native code; enforce permission scopes, budgets, cancellation, lifecycle cleanup and no direct physical CAN TX, protected GPIO or unrestricted filesystem/network. Keep virtual replay strictly separate. New vendor packs require provenance, licensing and fixtures, no inferred vehicle identity presented as confirmed. No new firmware acceptance is implied by manifest or example.

| Skill | When |
|---|---|
| [script-runtime](.agents/skills/script-runtime/SKILL.md) | QuickJS integration and limits |
| [vehicle-pack-development](.agents/skills/vehicle-pack-development/SKILL.md) | vendor packages and fingerprints |
| [diagnostic-protocols](.agents/skills/diagnostic-protocols/SKILL.md) | diagnostic decoders/metadata/workflows |
| [signal-analysis](.agents/skills/signal-analysis/SKILL.md) | profiles, flight recorder and correlations |
| [dashboard-development](.agents/skills/dashboard-development/SKILL.md) | declarative LVGL/web views |
| [sdk-development](.agents/skills/sdk-development/SKILL.md) | typed native bindings and versioning |
| [package-management](.agents/skills/package-management/SKILL.md) | import, trust, permissions, rollback |

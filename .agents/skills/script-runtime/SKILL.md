---
name: script-runtime
description: Integrate QuickJS-NG and enforce runtime lifecycle, quotas and safe bindings.
---
# script-runtime
Read EXTENSIONS, SCRIPT_SDK, SECURITY and SOFTWARE_STACK. Resolve and pin current compatible QuickJS component. Use isolated runtime contexts, bounded allocator/stack/time/event quotas and interrupt handler; no direct native blocking calls. Test loops, OOM, flood, cleanup and concurrent capture. Trusted scripts only; no physical TX or protected resources. Report build/test evidence.

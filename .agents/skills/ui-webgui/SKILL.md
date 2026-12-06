---
name: ui-webgui
description: Develop accessible LVGL touchscreen and ESP32-hosted offline WebGUI on the shared service API.
---
# UI and WebGUI
Read UI_UX, API, ARCHITECTURE and PRODUCT. Use large readable layout, 800x480 logical landscape, no dense sidebar, PL/EN and high contrast. LVGL widgets on owner task; render snapshots, not direct driver calls. Web assets bundled locally, no CDN, function without SD, same versioned backend, responsive and virtualized live table, batched updates, bounded browser history. Build real empty/degraded/error states; samples only marked fixtures. Verify rotation/touch, screen clipping, filters, settings, auth/CSRF, reconnect and that capture/SD continue under UI load. Record screenshots only if real and test provenance. Never report fake hardware or capture values.

# Native LVGL and device-hosted WebGUI

## UX
Landscape logical 800x480 (physical panel 480x800); validate rotation and touch coordinates. Industrial/TUI theme, IBM Plex Mono or appropriately licensed high-legibility font, optional green/amber/dark/high-contrast themes, Polish/English, large controls. Body 18–22 px, headers 26–32 px, key metrics 36–48 px, targets >=48x48 px; verify actual physical readability. No dense permanent sidebar; five primary tabs HOME/LIVE/DEVICES/ANALYZE/SETUP; contextual back navigation and session browser. Persistent small status strip: CAN mode, bitrate, record, drops, SD, Wi-Fi, BLE. State cannot rely on color alone. Show real empty/error states, not invented sample data.

## Views
Dashboard; bus scan and channel config; virtualized live frame table with freeze/search/filter; message inspector and bit heatmap; signal plotter; device registry; tag/group editor; profile baseline/compare; communication graph with evidence drill-down; diagnostics with read-only scope; session browser/export; DBC manager; filters; hardware/self-test; Wi-Fi wizard/AP/STA/captive portal; BLE pairing; USB/GVRET; SD/storage; audio/backlight/display/language; system information; OTA/recovery. Destructive operations explicitly confirm. Capture continues while viewing history or navigating.

## WebGUI (first-class)
Hosted directly on ESP32-P4 via ESP HTTP(S) server, assets built offline and embedded in firmware or dedicated asset partition; no SD required for UI and no external CDN. TypeScript + minimal HTML/CSS and bundled dependencies; progressive responsive design, desktop dense mode optional, accessible mobile layout. Same API/domain snapshots as LVGL; live table virtualization, bounded frame batches, plots, graph, filters/tags, session download, DBC imports, settings, hardware status, update page. No browser code directly accesses CAN hardware. No secrets in URL, logs or assets. Authentication and CSRF controls for changes; TLS where supported; isolated setup AP restricted to provisioning. API errors show actionable status. Browser reconnect with bounded buffer, no uncontrolled history. Web UI does not depend on SavvyCAN or a PC daemon.

## Performance
Render updates batched; LVGL task owns widgets; double RGB565 framebuffer target 1,536,000 bytes plus overhead; validate DMA/cache constraints. Stats 5–10 Hz, display target 30 FPS or better under measured load, prioritize capture and SD. Web and LVGL read immutable snapshots, not lock the RX path. Test screen clipping and large fonts, touch accuracy and accessibility.

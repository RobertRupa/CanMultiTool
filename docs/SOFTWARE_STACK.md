# Software stack and dependency policy

Checked 2026-12-06 against official releases and ESP Component Registry. Target baseline, NOT a resolved or tested dependency lock.

| Package | Target candidate | Source |
|---|---|---|
| ESP-IDF | v6.1.1 | https://github.com/espressif/esp-idf/releases/tag/v6.1.1 |
| espressif/esp_hosted | 3.1.0 | https://components.espressif.com/components/espressif/esp_hosted |
| espressif/esp_wifi_remote | 1.6.5 | https://components.espressif.com/components/espressif/esp_wifi_remote |
| espressif/esp_lvgl_port | 2.9.2 | https://components.espressif.com/components/espressif/esp_lvgl_port |
| lvgl/lvgl | 9.6.0~1 | https://components.espressif.com/components/lvgl/lvgl |
| espressif/esp_lcd_st7701 | 2.0.3 | https://components.espressif.com/components/espressif/esp_lcd_st7701 |
| espressif/esp_lcd_touch_gt911 | 1.2.2 | https://components.espressif.com/components/espressif/esp_lcd_touch_gt911 |
| espressif/esp_tinyusb | 3.0.1 | https://components.espressif.com/components/espressif/esp_tinyusb |
| espressif/esp_codec_dev | 1.6.2 | https://components.espressif.com/components/espressif/esp_codec_dev |
| espressif/mdns | 1.15.1 | https://components.espressif.com/components/espressif/mdns |

Use current official C++ toolchain C++20, FreeRTOS, esp_twai/esp_driver_twai modern API, esp_lcd MIPI DSI, esp_driver_i2c/i2s/uart/ledc/gpio, SDMMC/FatFS, NVS, esp_netif/lwIP, esp_http_server/esp_https_server, esp_event, esp_timer, esp_https_ota, mbedTLS and NimBLE with hosted HCI. Check IDF 6.x migration guide and component names/availability before adding dependencies. ESP32-P4 TWAI docs: https://docs.espressif.com/projects/esp-idf/en/v6.1.1/esp32p4/api-reference/peripherals/twai.html . P4 has no radio. C6 host and co-processor versions/config/features must match; build separate image.

Web: TypeScript, HTML/CSS, minimal offline bundler; select current stable Node LTS/tool versions at implementation and pin package lock. Host tools Python with python-can/cantools; test requirements pinned. CMake/Ninja, VS Code ESP-IDF extension, Unity/CTest, GitHub Actions. No Arduino layer by default.

## Policy
Prefer newest supported stable release, not beta/master. Before coding resolve exact manifest dependencies using IDF Component Manager on both targets, commit dependency locks (separate target-specific files if needed), record toolchain and hashes. Validate incremental updates in CI and hardware smoke; check security advisories, licenses, ESP32-P4 silicon errata. No silent downgrade. If incompatibility blocks current stable, document solver/build evidence and ADR for smallest supported fallback; retain historical Multi-HUB 5.5.5/Hosted 3.1.0/LVGL 9.5 only as reference/diagnostic baseline. No claim that latest components compose until tested. Recheck upstream on each release/migration, not on each ordinary build.

Install reference (requires local EIM or official SDK setup): eim install -i v6.1.1. After creating firmware project: idf.py set-target esp32p4; idf.py reconfigure; idf.py build. Separate build directory/project for C6. These commands are planned, not executed.

## Extension runtime
Candidate: [espressif/quickjs-ng v0.14.0](https://components.espressif.com/components/espressif/quickjs-ng) (registry checked 2026-12-06). Resolve and pin in Component Manager when E1 begins; verify target and SDK compatibility, allocator/PSRAM behavior, interrupt hooks and native API build. JavaScript ES modules, versioned TypeScript declarations for host-side SDK tooling. JSON Schema validation for declarative data and package manifests; choose pinned lightweight parser after measurement. Lua/MicroQuickJS, MicroPython and WAMR remain future alternatives behind IScriptRuntime, not simultaneous dependencies. No native dynamically loaded binaries in initial release.

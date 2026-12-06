# Hardware reference and resource ownership

Board: Guition JC4880P443C_I_W; related enclosure variant W_Y. Sources: [Multi-HUB hardware](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/blob/docs/architecture-llm-foundation/docs/HARDWARE.md), [vendor connector reference](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/blob/docs/architecture-llm-foundation/docs/BOARD_VENDOR_REFERENCE.md), [HMI/Wi-Fi audit](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/blob/docs/architecture-llm-foundation/docs/audits/2026-11-07-p4-hmi-wifi.md), [C6 OTA audit](https://github.com/RobertRupa/ESP32-P4-Multi-HUB/blob/docs/architecture-llm-foundation/docs/audits/2026-11-07-c6-host-ota.md). Vendor archive: https://pan.jczn1688.com/directlink/1/HMI%20display/JC4880P443C_I_W.zip

Evidence states: PRIOR-HW (recorded on Multi-HUB board), OWNER (user report), DOC (documentary, verify revision), CANDIDATE (not approved), NEW-HW (future CanMultiTool measured evidence). Prior board revision/flash/PSRAM does not prove a new unit is identical.

| Block | Assignment | Evidence |
|---|---|---|
| Host | ESP32-P4 rev 3.2, 16 MB flash, 32 MB HEX PSRAM | PRIOR-HW |
| LCD | ST7701S 480x800, MIPI DSI 2 lanes, RGB565, 34 MHz; PHY LDO3 2.5 V; reset GPIO5, backlight GPIO23 | PRIOR-HW |
| Touch | GT911 I2C SDA7 SCL8, address 0x5D; reset/IRQ unassigned; GPIO3 reset candidate only | PRIOR-HW/DOC |
| C6 SDIO | CLK18 CMD19 D0..3=14,15,16,17; reset54 | PRIOR-HW |
| microSD | CLK43 CMD44 D0..3=39,40,41,42; LDO4 3.3 V | DOC |
| Concurrent SD/Wi-Fi | Owner explicitly reports working on board; no CanMultiTool test log yet | OWNER |
| ES8311 | shared I2C 7/8; I2S MCLK13 BCLK12 LRCK10 DOUT9 DIN48; NS4150 PA GPIO11 | DOC |
| UART0 | TX37 RX38 | DOC |
| UART1/RS485 | TX26 RX27 shared MAX485 nets; DE topology unresolved | DOC |
| USB | FS and HS Type-C; determine USB Serial/JTAG and OTG port roles physically | DOC |
| Power | 5 V USB input, IP5306 Li-ion circuit; verify battery polarity/telemetry and power margin | DOC |
| Button | GPIO35 BOOT reported; preserve boot function | DOC |
| Camera | CSI, disabled; no sensor or camera init | REQUIREMENT |
| CAN | 3 native Classical CAN TWAI instances; first external IS3050G-family module | DOC/OWNER |

## JP1 expansion header (documentary, not verified free)
Odd/even pairs: 1=3V3/2=5V; 3/4 unresolved; 5/6=GND; 7=52/8=33; 9=51/10=31; 11=50/12=30; 13=49/14=29; 15=35/16=GND; 17=34/18=3V3; 19=32/20=C6_U0RXD; 21=28/22=C6_U0TXD; 23=ES_I2C_SDA/24=C6_IO9; 25=ES_I2C_SCL/26=C6_CHIP_PU. GPIO49–52 may conflict with optional RMII; GPIO35 boot. Do not use C6 nets as P4 GPIO.

## CAN physical layer
Exact module part number and schematic remain unresolved. M5Stack U085 CA-IS3050G is a candidate, not confirmed. If confirmed, follow [vendor documentation](https://docs.m5stack.com/en/unit/Unit_CAN) for supply and termination. Controller TX -> transceiver TXD, transceiver RXD -> controller RX; match logic levels, isolation, power and bus-side reference. GPIO30/31 are candidates only; keep TX/RX unassigned until continuity, voltage, resource and strap review. Preserve UART1/RS485. Never attach CANH/L to logic pins. Verify termination (typically no extra 120 ohm on an already terminated bus), isolated-side wiring, transient protection and regulated automotive supply; never feed OBD 12 V to 5 V input. Bench validate first.

## BSP contract
Board manifest is the single source of pin/slot ownership; ResourceManager rejects conflicts at boot and configuration time. Expose lifecycle init/start/stop/status/selfTest and capability state (available, disabled, degraded, failed, unverified). Shared I2C and SDMMC host lifecycle need single owners; target separate SDMMC slots for SD and C6, confirm actual working owner setup and [Espressif combined example](https://components.espressif.com/components/espressif/esp_hosted). Drivers for display, touch, backlight, audio/mic/speaker, storage, USB, UART, RS485, I2C, SPI, GPIO, power, button, time, NVS, OTA, radio, Wi-Fi, BLE, TWAI. Unsupported battery telemetry reports unavailable. No camera driver.

## Bring-up
Record PCB markings, esptool chip/flash, PSRAM test, port mapping, idle/peak power; use known panel-specific init table, test rotation/touch mapping; SD mount/write/read and Wi-Fi AP/STA stress together; verify audio, UART/RS485 and GPIO ownership; check BLE coexistence and USB CDC; validate CAN on isolated bench with known frames and independent reference receiver; record firmware hash, test duration/rate/errors. Do not assume Multi-HUB eFuse/partition layout is portable.

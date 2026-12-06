---
name: hardware-bringup
description: Validate JC4880P443C_I_W board pins, resource ownership, peripherals and safe bench CAN bring-up.
---
# Hardware bring-up
Read docs/HARDWARE.md and KNOWLEDGE.md. Check exact PCB/revision and source, reserve all existing pins, do not infer free pins from header. Inspect actual Multi-HUB init code; reuse panel table and shared bus lifecycle only after license and revision review. Keep camera disabled. Verify CAN transceiver model, supply, logic, isolation and termination before any wiring. CAN pin defaults unset. Probe chip/flash/PSRAM read-only, map USB ports, confirm LCD/touch, SD+Wi-Fi together, audio, UART/RS485, I2C/SPI/GPIO and power capabilities. Record observed and unavailable features; never fake battery data. Use isolated known CAN test fixture in silent mode; verify no TX/ACK independently. Output pin/resource diff, exact test commands, evidence and remaining blockers. Update knowledge with source and date.

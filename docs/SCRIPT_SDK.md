# JavaScript SDK v1 design
Draft API, not executable firmware. Use ES modules import from "canmultitool"; native bindings mediated by PermissionManager and services, versioned TypeScript declarations, stable error codes, promises/events with bounded subscriptions and cancellation. No direct driver handles. Default deny, no physical raw CAN TX.

| Namespace | Scope |
|---|---|
| can | filtered read-only frame subscriptions, source/channel metadata, statistics |
| obd, uds, isotp | passive decoded events; authorized read-only diagnostic services via explicit local permission gate |
| dbc, signals, messages, devices, relations | read snapshots/definitions; scoped annotations if granted |
| events, timers | bounded subscription and timer handles, explicit dispose |
| storage, settings | quota-limited app-private data and schema-validated settings |
| logger, audio | rate-limited logging and notification |
| ui, charts | validated dashboard/view models; no raw LVGL pointer |
| system | sanitized capability status |
| network | explicitly approved restricted local service access, off by default |
| gpio, i2c, spi, uart | future capability leases for approved noncritical external test peripherals only; deny reserved pins including 26/27, protected buses and vehicle TX paths |

No firmware/OTA, unrestricted shell, arbitrary memory access, protected resource or generic native calls. All subscriptions return disposables; stop cancels jobs and timers. Events are immutable snapshots with sequence, time and source identity; virtual input visibly separate.

## Illustrative app
```js
import { signals, ui, logger, audio } from "canmultitool";
const screen = ui.createScreen("Engine Monitor");
const gauge = screen.gauge({title:"Coolant",min:0,max:130,unit:"°C"});
const sub = signals.subscribe("engine.coolant_temp", value => {
  gauge.setValue(value);
  if (value > 105) logger.warning("High coolant temperature");
});
export function stop() { sub.dispose(); }
```
Threshold is demonstration only, not a vehicle diagnosis. SDK syntax proposed. Rate-limit repeated alerts; signal metadata must come from verified definitions.

## Manifest example
```json
{"id":"generic.engine.monitor","kind":"app","name":"Engine Monitor","version":"1.0.0","sdk_version":"1.0","runtime":"quickjs-ng","entry":"main.js","permissions":["signals.read","ui.create","logger.write"],"resources":{"memory_kb":2048,"cpu_budget_ms":10},"autostart":false}
```
Budget illustrative. Production manifest adds hashes/signature; requested permissions are not grants. SDK semantic versioning: additive minor, breaking major, deprecation window and compatibility tests. Host mocks and synthetic traces; no arbitrary physical transmission.
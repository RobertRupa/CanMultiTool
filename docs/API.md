# Local API and transports

Versioned /api/v1 and /ws/v1. Proposed contract, not implemented. JSON metadata/control; binary batched live frames with explicit schema/version/sequence. Standard error {code,message,details,request_id}; pagination/cursor and caps. Immutable snapshot revision or ETag; config writes validated and conflict-aware. Authentication and role checks shared across transports.

| Method/path | Purpose |
|---|---|
| GET /api/v1/system, /hardware | versions, capabilities, health, errors |
| GET /api/v1/buses, /statistics | channel status/rates/drop counters |
| PUT /api/v1/buses/{id}/config | validated settings; no remote silent-mode bypass |
| GET /api/v1/messages, /devices, /signals, /relations, /profiles | paged registries |
| PUT /api/v1/tags, /groups, /filters | metadata/rule updates |
| GET /api/v1/sessions | list and summary |
| POST /api/v1/capture/start, /stop | recording lifecycle |
| GET /api/v1/sessions/{id}/download | bounded streaming export |
| POST /api/v1/databases/import | size-limited validated DBC |
| GET/PUT /api/v1/config | sanitized config |
| POST /api/v1/ota | signed upload/job |
| GET /api/v1/jobs/{id} | progress/error |
| WS /ws/v1/frames, /events | batched frame and status subscriptions |

No arbitrary path access; IDs resolved against session registry. Client-specific filters and rate limits; report sequence gaps. Slow consumer drops own subscription or disconnects, not raw capture. WebSocket auth and Origin checks; HTTP local setup may be limited to isolated AP; admin credentials never default to public static values.

Wi-Fi AP/STA/AP+STA via C6 hosted; captive DNS only on setup AP, captive HTTP landing page, secure credential storage; mDNS proposed canmultitool.local with unique suffix on conflict. Advertise HTTP/HTTPS and custom service only when active; mDNS is discovery not auth. USB CDC dedicated protocol select (native binary/JSON CLI or GVRET, explicit mode); console separate endpoint or USB Serial/JTAG. BLE GATT service definitions versioned: status, config, filtered stream, control with authenticated pairing; negotiate MTU, chunk, sequence, notify credit; no Classic Bluetooth SPP. GVRET TCP separate compatibility port 23, trusted network opt-in, read-only default. Do not bridge guest Wi-Fi or expose API to WAN.

## Extension API (planned)
GET /api/v1/apps, /packages, /vehicle-packs, /dashboards, /workflows, /triggers; POST /api/v1/packages/import; POST /api/v1/apps/{id}/start, /stop; PUT /api/v1/apps/{id}/permissions; POST /api/v1/vehicle-packs/{id}/select; GET /api/v1/vehicle-fingerprints; POST /api/v1/workflows/{id}/run, /cancel; GET /api/v1/reports; POST /api/v1/virtual-sessions/{id}/play, /pause, /stop. All paths use bounded validated IDs, authentication and explicit grants; package activation and permission escalation require local approval. SDK is separately versioned; no raw script-to-driver or physical TX endpoints.

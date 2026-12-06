# Architecture and service contracts

## Layers
```mermaid
flowchart TD
  TWAI[CAN HAL / TWAI 0..2] --> RX[Capture Engine]
  RX --> Q[Bounded frame pool / dispatcher]
  Q --> SD[Session / SD writer]
  Q --> A[Decoders / Profiler / Registries]
  Q --> G[GVRET / CDC / TCP]
  A --> R[Immutable read models / relations]
  R --> L[LVGL]
  R --> W[WebGUI / REST / WS]
  R --> B[BLE GATT]
  M[Resource and capability manager] --> TWAI
  M --> P[Board peripheral services]
```

Dependency direction: platform/HAL implements interfaces defined by application/domain; UI and transports invoke use cases, not drivers. Composition root injects services. Pure domain code runs in host tests. Use C++20 RAII handles, explicit ownership, error enums/results, no unchecked dynamic allocation in real-time path. Avoid global mutable state.

## Proposed tree
main/ (composition root), boards/jc4880p443c_i_w/ (manifest/pins), components/{bsp,hal,resource_manager,platform_services,can_driver,capture_engine,protocol_engine,filter_engine,device_registry,message_registry,signal_registry,traffic_profiler,correlation_engine,anomaly_detector,database_manager,session_manager,storage_engine,diagnostic_service,transport_usb,transport_wifi,transport_ble,transport_gvret,api_local,webgui,ui_lvgl,update_manager}; firmware/c6/ separate IDF project; host_tools/ Python SDK/converter; tests/{unit,integration,simulated_bus,hardware}; docs/adr/; .github/workflows/. Create directories as implementation arrives, not fake scaffolding.

## Service contracts
- ICanBus: configure validated channel, startListenOnly, stop, receive events, status. Internal diagnostic transmit interface is separately permission-gated; no generic remote bypass.
- IFrameSource/FrameDispatcher: immutable frame records with sequence/time, fanout to independent bounded sinks, per-sink overrun counters; no consumer can block RX.
- ISessionStore: begin/appendBatch/checkpoint/finish/recover/export. SD writer exclusively owns file handles; persistent metadata atomic via temp+rename where supported, crash recovery validates records.
- IProtocolDecoder: bounded state, ingest frame/timeout, emit normalized decoded event with provenance; no decoder owns driver.
- IRegistry/IProfiler: update in analysis task; versioned snapshots for readers, eviction/cap limits explicit.
- ICorrelationEngine: windowed candidate relations, confidence/sample size and evidence; background compute quota, no causal assertion.
- IFilter: compiled predicate over frames or metadata; view/stream/log scope independent, raw capture unfiltered by default.
- IConfigService: validate schema and resource lease, atomic revision, staged apply/rollback; NVS secrets separate from SD profiles.
- ITransport: bounded read/write, auth context, connection lifecycle and drop metrics.
- IHardwareService: init/start/stop/status/selfTest; expose valid values or unsupported.
- IUpdateService: verify package, stage, commit, rollback/health; reject during capture.

## Runtime
High-priority ISR callback copies minimal frame into preallocated internal SRAM queue/pool; use ISR-safe calls, no logging or filesystem. Timestamp source and uncertainty documented; use hardware timestamp where supported. RX task drains, sequence numbers and counts losses; dispatch to raw logger, analysis and clients. SD writer batches with bounded latency. PSRAM for larger histories, metadata, framebuffer where supported; internal DMA-capable buffers as required. LVGL single owner task/port lock, update snapshots 5–10 Hz; WS batches and slow-client policy. Correlation/import/export low-priority cancellable jobs. Core affinity only after measurement, avoid starving hosted SDIO or GUI. Reserve heap and watchdog margins; no unbounded per-ID cardinality.

Lifecycle BOOT -> SELF_TEST -> READY/DEGRADED -> CAPTURING -> STOPPING -> READY; UPDATE exclusive of capture. Missing SD/C6/LCD must not crash otherwise available services. Independent channel states UNCONFIGURED/SILENT/ERROR/STOPPED; default silent, no implicit active mode. Capability state and last error shared by all frontends.

## Extension architecture
AppManager owns app lifecycle and a bounded runtime worker; PackageManager owns validation and atomic staging; PermissionManager mediates all native bindings and ResourceManager leases. IScriptRuntime abstracts QuickJS-NG. ScriptApi exposes versioned domain services, never direct drivers. VehiclePackManager registers definitions and fingerprint evidence; DashboardEngine produces validated view models for LVGL and web; WorkflowEngine and TriggerEngine execute bounded declarative actions. VirtualCan is a distinct source with source identity and no physical transmit route. FlightRecorder and ReportEngine consume existing dispatcher/session snapshots. New proposed components: app_manager, app_package_manager, script_runtime, script_quickjs, script_api, permission_manager, vehicle_registry, vehicle_pack_manager, vehicle_fingerprint, dashboard_engine, workflow_engine, trigger_engine, flight_recorder, virtual_can, report_engine, dbc_editor, optional protocol_elm327/protocol_doip; sdk/javascript, sdk/types, sdk/examples, sdk/templates, sdk/documentation. See EXTENSIONS and SCRIPT_SDK. No script runs in ISR or LVGL task; no unbounded native blocking calls. On modified board CAN0 owns GPIO26/27 exclusively, UART1 and RS485 unavailable.

---
title: Runtime Environment
---

## Interfaces
AstroBox v2's plugin runtime enables support for the [wasi-p2](https://wasi.dev/interfaces#wasi-02) specification, covering all currently implemented stable WASI p2 features, including standard filesystem access, date/time, and system-level random number generation (RNG).

In addition, we integrate the `wasmtime-wasi-http` module, allowing developers to use the [waki](https://docs.rs/waki) crate in plugins to send HTTP requests in a style similar to `reqwest`.

At the same time, the AstroBox Host exposes a wide range of interfaces for plugins to call, and plugins must implement certain interfaces for the Host to invoke.
For detailed interface definitions and implementation specifications, refer to the **AstroBox API Documentation**.

---

## Engine Configuration
AstroBox v2's plugin execution engine has the following characteristics:

- **Execution Mode**
  - Windows / macOS / Linux / Android: Runs in **JIT mode** using the **Cranelift engine**.
  - iOS: Runs in **Interpreter mode** using the **Pulley64 engine**.

- **Resource & Feature Limits**
  - Maximum memory usage per plugin: **128 MiB**
  - Enabled features:
    - `memory_may_move`
    - `wasm_component_model`
    - `wasm_component_model_async`
    - `async_support`
  - Disabled features:
    - `wasm_memory64`

- **Filesystem Security Policy**

  Standard filesystem interfaces can access the plugin installation directory `.` and mounted plugin-specific directories. Because the installation directory is replaced on updates, files that need to persist should be stored in `/data`, and regenerable caches should be written to `/cache`. See [Persistent Storage](../host-api/storage) for mounting details.

  To access files in other locations, use the [File Dialog](../host-api/dialog) so the user can select files and grant read access.

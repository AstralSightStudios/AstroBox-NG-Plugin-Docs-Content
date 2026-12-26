---
title: WASI Version
---

## What Is WASI

**WASI (WebAssembly System Interface)** is a standardized set of system interfaces for WebAssembly, designed to provide secure access to system capabilities such as the filesystem, clocks, random number generation, and networking without depending on a specific host operating system.

In the AstroBox plugin architecture:

- Plugins run as **WebAssembly (WASM)** modules/components
- WASI defines the system call boundary between the plugin and the host environment
- `wasi_version` declares which WASI interface version the plugin depends on

---

## Why WASI Version Matters

As the WASI standard evolves:

- New system interfaces are introduced
- Older interfaces may be deprecated or change behavior
- Toolchain support for WASI in Rust, LLVM, and others evolves accordingly

Therefore, AstroBox uses `wasi_version` to clarify a plugin's runtime expectations so that:

- Plugins run inside the appropriate WASI runtime environment
- Unexpected behavioral differences across WASI versions are avoided

---

## Representation in Manifest

In the plugin's `manifest.json`:

```json
"wasi_version": 2
```

This indicates:

- The plugin is built against **WASI Preview 2** (or an equivalent stable subset)
- AstroBox will load the plugin using the corresponding WASI runtime environment

> AstroBox currently only supports **WASI Preview 2** (or an equivalent stable subset).

---

## Relationship Between WASI Version and Rust Target

In Rust, the WASI version is typically reflected in the **compilation target**.

Common WASI Rust targets include:

| Rust Target | Corresponding WASI Version | Notes |
|------------|---------------|----|
| `wasm32-wasip2` | WASI Preview 2 | Current stable WASI Component Model target |
| `wasm32-wasip3` | WASI Preview 3 | Next-generation WASI Component Model target, not yet stable |

---

## Difference Between WASI and AstroBox API

Be sure to distinguish between the two:

| Item | Purpose |
|----|----|
| WASI | Provides foundational system interfaces (files, time, I/O, etc.) |
| AstroBox API | Provides host platform capabilities (plugin communication, UI, device management, etc.) |

- WASI is a **universal standard**
- AstroBox API consists of **platform-specific capabilities**
- `wasi_version` and `api_level` are **independent of each other, but together determine the plugin runtime environment**

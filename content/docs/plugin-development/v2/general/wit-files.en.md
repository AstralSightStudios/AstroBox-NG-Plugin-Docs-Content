---
title: WIT Files
---

## What Are WIT Files

**WIT (WebAssembly Interface Types)** files describe **interface definitions for WebAssembly components**, including:

- Function signatures
- Data structures
- Module / `world` definitions
- Calling contracts between components

In the AstroBox plugin architecture, WIT files define:

- The AstroBox interfaces a plugin can call
- The capability boundaries for callbacks from AstroBox into the plugin

We host all WIT files centrally in the [AstroBox-Plugin-WIT](https://github.com/AstralSightStudios/AstroBox-Plugin-WIT) repository, and include them as an on-demand updatable Git submodule across our language-specific plugin templates. **Always make sure you are using the latest WIT files during plugin development.**

---

## Key Distinctions

- WIT is the **interface specification**
- WASM is the **implementation**
- API Level, component imports, and Host version together determine which interfaces are available

Through WIT files, plugins obtain type-safe interface bindings at compile time.

---

## Update Policy

### Core Principle

> **WIT files will continue to be updated with new interfaces, without removing or breaking existing ones.**

Therefore:

- ✅ **Both low-API-Level and high-API-Level plugin projects** **can use the latest WIT files**
- ❌ **There is no need to pin to an older version of the WIT files**

---

## Relationship Between WIT and API Level

### 1. Compile-Time Behavior

The binding generator produces interfaces based on the selected `world`. After updating the WIT files, a plugin still needs to include any optional interfaces it requires in its own `world`.

### 2. Runtime Behavior

The Host must support both the `api_level` declared by the plugin and every interface actually imported by the compiled component. If any required import is missing, the plugin cannot be instantiated.

---

## Optional Interface Example

Plugins targeting API Level 2 and 3 can add `include psys-storage;` to their existing `world` to use `astrobox:psys-host/storage` for saving settings. Existing lifecycle and event exports remain intact; see [Persistent Storage](../host-api/storage) for exact usage.

---

## FAQ

#### Q: Why allow plugins that "compile but cannot run"?
This design is intended to:

- Maintain a **single, continuously evolving set of WIT interface files**
- Avoid WIT file fragmentation and version lock-in
- Centralize compatibility checks in the **runtime + Manifest**

API Level is a **capability declaration**, not part of the type system.

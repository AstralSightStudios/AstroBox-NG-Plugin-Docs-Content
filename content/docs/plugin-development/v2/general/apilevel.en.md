---
title: API Level
---

## What Is API Level

**API Level** describes the **AstroBox Plugin API level** used by a plugin.

A plugin declares the API level it depends on via the `api_level` field in `manifest.json`:

```json
"api_level": 2
```

When AstroBox loads a plugin, it checks the API levels supported by the current runtime environment to determine whether the plugin can run properly.

---

## Compatibility Principles

AstroBox's API Level design follows these principles:

### 1. Backward Compatibility

- **Newer AstroBox versions are compatible with plugins targeting lower API Levels**
- Both the `api_level` declared by the plugin must be within the range supported by the Host, and the interfaces imported by the component must be provided by the Host.
- For example, plugins targeting API Level 2 and 3 can both use [Persistent Storage](../host-api/storage). However, a component that imports `astrobox:psys-host/storage` cannot load on an older Host that lacks that interface.

---

### 2. No Forward Compatibility Guarantee

- Plugins **must not assume** that an older version of AstroBox supports a higher API Level
- If a plugin declares an API Level higher than what the current AstroBox version supports, the plugin will be rejected from loading

---

## API Level to AstroBox Version Mapping

The table below lists all currently defined API Levels and their corresponding AstroBox versions:

| API Level | Minimum AstroBox Version | Notes |
|---------|------------------|----|
| 2 | CBT 1 / 2 | v2 Closed Beta 1 / 2 |
| 3 | CBT 3 / 2.0.0 | v2 Closed Beta 3 / Official Release |
| 4 | 2.2.0 | WASI p3, `async func` interfaces, HTTP server, in-app browser, device notifications & live activities, host identity & account profile |
| 5 | 2.3.0 | [Single-file web pages, Web SDK, built-in JavaScript and Python interpreters, and Wasm component backend](/en/docs/plugin-development/v5) |

> Level 4/5 and Level 2/3 use different versions of wasmtime. For older components, see [V4 Plugin Development](/en/docs/plugin-development/v4); to upgrade to Level 5, refer to the [Migration Guide](/en/docs/plugin-development/v5/migration).

> ⚠️ Note: AstroBox only guarantees support for a given API Level on its **minimum version and above**.

## API Level Upgrade Notes

When AstroBox introduces a new API Level:

- To use interfaces exclusive to a higher level, you must update the WIT files and bump `api_level`.
- To use optional interfaces available across levels, you can keep your existing `api_level` and select the appropriate WIT world as described in the interface documentation.

Upgrading the API Level may mean:

- Adjusting your plugin code
- Re-evaluating required permissions
- Raising the minimum AstroBox version required to run your plugin

---
title: JavaScript and Python Backends
description: Implement callbacks with built-in interpreters, call host methods, and handle WIT records, variants, bytes, and large integers.
---

AstroBox selects the built-in QuickJS-ng or CPython runtime based on `runtime`. Web JavaScript runs inside an iframe, while backend scripts run in an isolated interpreter; the two exchange JSON via [web requests and events](/en/docs/plugin-development/v5/web).

## Entry Points and Lifecycle

| When Invoked | JavaScript Named Export | Python Top-Level Function |
| --- | --- | --- |
| Plugin loaded | `onLoad(host)` | `on_load(host)` |
| Host event received | `onEvent(kind, payload, host)` | `on_event(kind, payload, host)` |
| Web request sent | `onWebRequest(method, payload, host)` | `on_web_request(method, payload, host)` |

Implement only the callbacks you need. Background plugins can implement just initialization and event handling. Calling an unimplemented request callback from the web UI returns an error. Register any required listeners during load, and have the web UI actively restore state when reopened. `host` is passed by the host as the last argument.

### JavaScript

Set `runtime` to `javascript`, `entry` to `backend/main.mjs`, and `wasi_version` to `0`. The entry file uses ES modules. You can add the methods below to the entry file from the [Quickstart example](/en/docs/plugin-development/v5/quickstart).

```js
export function onLoad(host) {
  console.log("Plugin loaded", host.os.platform());
}

export function onEvent(kind, payload, host) {
  if (kind === "device-action") {
    host.emit("devices.changed", null);
  }
}
```

The interpreter provides `qjs:std` and `qjs:os`. Use relative imports such as `import { format } from "./format.mjs"` and list `backend/format.mjs` in `additional_files`. If you rely on npm packages, bundle compatible pure-JS code into an ES module beforehand. The backend has no DOM, Node.js built-in modules, or Node.js package resolution.

### Python

You can keep the web page from the Quickstart example and change `runtime` to `python` and `entry` to `backend/main.py` while keeping `wasi_version` at `0`. Save the following code as `backend/main.py` and rerun the original packaging command.

```python
def on_load(host):
    print("Plugin loaded", host.os.platform())


def on_web_request(method, payload, host):
    if method != "echo":
        raise ValueError("Unknown method")
    if not isinstance(payload, str) or len(payload.encode("utf-16-le")) > 400:
        raise ValueError("Please enter text of at most 200 characters")
    host.emit("echo.received", payload)
    return {"echo": payload}
```

The length check above uses the same UTF-16 counting method as `maxlength="200"` on the web page. You can import explicitly bundled pure-Python modules from the entry directory, such as `from formatter import format_name`. Local `site-packages` and native extensions are not bundled with the package.

## Calling Host Methods

Scripts call WIT interfaces directly through namespaces on `host`. Methods take positional arguments matching the WIT count and order. JavaScript uses camelCase, while Python uses snake_case for both interface and method names. **Field names inside records use camelCase in both languages**.

| WIT Method | JavaScript | Python |
| --- | --- | --- |
| `os.platform` | `host.os.platform()` | `host.os.platform()` |
| `device.get-connected-device-list` | `host.device.getConnectedDeviceList()` | `host.device.get_connected_device_list()` |
| `http-server.list-servers` | `host.httpServer.listServers()` | `host.http_server.list_servers()` |

Methods return synchronously. When a top-level `result` succeeds, the inner value is returned; on failure, a JS `Error` or Python `RuntimeError` is thrown. No return value maps to `null` or `None`. For example, querying devices requires declaring the `device` permission in the manifest, and your code should handle call failures when permission is missing.

You can also use `host.call("os.platform", [])` with the original WIT name and a positional argument array. Legacy script compatibility aliases `host.call("os.info")` returns an object containing `platform` and `arch`. `host.call("device.list")` and `host.call("device.connected")` return all devices and connected devices respectively, and also require the `device` permission. Web pages cannot call these methods directly.

### How Values Are Converted

| WIT Type | JavaScript | Python |
| --- | --- | --- |
| record | Object, e.g. `{ bindAllInterfaces: false }` | Dict, e.g. `{"bindAllInterfaces": False}` |
| option | Value or `null` | Value or `None` |
| enum | Hyphen-separated lowercase string | Same as left |
| variant, nested result | `{ tag: "text", val: "hello" }`, omitting `val` when there is no payload | Dict with the same keys |
| `list<u8>` | `Uint8Array` | `bytes` |
| `u64`, `s64` | `BigInt` | `int` |

These conversions apply to WIT host methods and the typed callbacks below. Regular web requests, `host.emit`, and host events use JSON values. Before sending to the web UI, convert large integers to decimal strings and bytes to an encoding agreed upon by both sides. `$bytes` and `$int` fields in plain JSON are not automatically restored into special types.

## Optional Typed Callbacks

After loading the entry point, the interpreter checks for the following callbacks before running `onLoad` or `on_load`. Implement the required callbacks before starting the corresponding services.

| Purpose | JavaScript | Python | Return Value |
| --- | --- | --- | --- |
| [HTTP Server](/en/docs/plugin-development/v5/host-api/network) | `onHttpRequest(serverId, request, host)` | `on_http_request(server_id, request, host)` | HTTP response record |
| [CanopusConnect](/en/docs/plugin-development/v5/host-api/device) | `onCanopusMessage(addr, module, payload, host)` | `on_canopus_message(addr, module, payload, host)` | None |
| [Resource Installation](/en/docs/plugin-development/v5/host-api/resources) | `onResourceInstall(request, host)` | `on_resource_install(request, host)` | Install result variant |

## Execution and File Access

A single script instance processes callbacks serially. JS callbacks may return a Promise; in Python, regular `def` is recommended. `async def` can only await objects that complete immediately, as the interpreter does not run an `asyncio` event loop for plugins. Do not block inside a web request waiting for another event callback; instead, acknowledge that the task was submitted and emit progress later from the event callback via `host.emit`.

Scripts access bundled files from the read-only `/plugin` directory. Saving files requires explicitly enabling `storage_dirs`; see [Persistent Storage](/en/docs/plugin-development/v5/storage). Use `console.log` or `print` for debug logging, and avoid reading or writing the underlying standard input/output streams used for host communication.

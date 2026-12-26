---
title: "What's New in Level 4"
---

## 1. Async Interfaces Use `async func`

In Level 2/3, host interfaces looked like this:

```wit
arch: func() -> future<string>;
```

On the plugin side, you had to pair this with a full set of `wit_future::new()` + `wit_bindgen::spawn` boilerplate and watch out for pitfalls such as spawned tasks never being drained.

In Level 4, it is simply:

```wit
arch: async func() -> string;
```

On the Rust side, that becomes a regular `.await`:

```rust
let arch = os::arch().await;
```

`on-load` is also an `async func`, so you **can await host interfaces directly** without `block_on`.

[Persistent Storage](./host-api/storage) is a synchronous interface shared across multiple API Levels, so reading settings inside `on-load` does not require `await`.

### Why This Change Was Necessary

The Component Model records `async` on the **function type**, which the host runtime uses to decide whether a task is allowed to block (wasmtime's rule is `may_block = function_type_is_async || already_returned`). If an export is declared as a plain `func`, awaiting any host call inside it causes an immediate trap (`CannotBlockSyncTask`).

Conversely, as long as the type is `async`, even toolchains for languages that only perform synchronous lift/lower are **still permitted to block while waiting for the host to return**—which is the prerequisite for supporting more languages.

## 2. WASI Preview 3

Level 4 plugins run in a WASI p3 environment. The host also provides p2 interfaces because most language runtimes (such as wasi-libc and CPython) currently still link their standard libraries against p2, so both must be present to avoid missing imports.

Declare this in your manifest:

```json
"wasi_version": 3,
"api_level": 4
```

## 3. Dual-Runtime Coexistence

Level 2/3 plugins continue running on the original wasmtime, while Level 4 runs on the newer version—both coexist in the same process.
Upgrading to Level 4 **does not** affect the behavior of existing plugins.

## 4. Error Messages Are No Longer Lost

In Level 2/3, failures were bare `result`s (`Result<(), ()>` in Rust) with no reason attached. Level 4 standardizes on `result<_, string>`:

```rust
match transport::send(&addr, &data).await {
    Ok(()) => {}
    Err(reason) => tracing::warn!("send failed: {reason}"),
}
```

## 5. New Capabilities

- [HTTP Server](./host-api/http-server): Spin up a local port, commonly used to receive OAuth callbacks
- [WebSocket](./host-api/websocket): Connect as a client to `ws://` / `wss://` servers, receiving messages via push or pull
- [In-App Browser](./host-api/browser): Intercept navigation, read cookies, and inject JS

- [Device Notifications & Live Activities](./host-api/notification): Send, update, and dismiss notifications and Super Island live activities on wearable devices
- [Host Identity & Account Profile](./host-api/identity): Read the host identifier and masked binding profile of the signed-in account
- [MASS Data Transfer](./host-api/mass): Send raw payloads for watchfaces, quick apps, and firmware directly to the device
- [Install Queue](./host-api/queue): Create and cancel install tasks from a plugin and receive status callbacks
- [Plugin-Handled Resource Installation](./resource-install): Allow a resource manifest to designate a plugin to take over the Download/Install button for redemption or custom distribution

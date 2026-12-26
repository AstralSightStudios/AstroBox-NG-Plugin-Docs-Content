---
title: Rust Component Backend
description: Generate Rust bindings with psys-world-v5, compile a Wasm component, and wire it into the same Echo web page.
---

If you use the [official Rust template](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Rust), follow the template's binding generation workflow. The example below continues from the [Quickstart project](/en/docs/plugin-development/v5/quickstart), keeping `web/` and the installed packaging tools while generating bindings directly inside the Rust source file. Choose one of the two approaches.

## Prepare WIT and the Project

Install a stable Rust toolchain that supports Rust 2024, then run the commands below under `hello-v5`. If you already have `wit/`, check its version first to ensure it includes `main.wit` and its `deps/` directory.

```sh
rustup target add wasm32-wasip2
git clone --depth 1 https://github.com/AstralSightStudios/AstroBox-Plugin-WIT.git wit
mkdir src
```

Create `Cargo.toml`. `cdylib` produces a build artifact suitable as the backend entry point.

```toml
[package]
name = "hello-v5"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[dependencies]
wit-bindgen = "=0.63.0"
serde_json = "1"
```

## Implement Backend Exports

Save the following code to `src/lib.rs`. `psys-world-v5` defines the host interfaces the component can import, along with the required `astrobox:psys-web-v5/backend` export. Even if you do not handle events yet, you still need to implement `on_event`.

```rust
wit_bindgen::generate!({
    path: "wit",
    world: "psys-world-v5",
    generate_all,
});

use exports::astrobox::psys_web_v5::backend::{EventType, Guest};

struct Plugin;
export!(Plugin);

impl Guest for Plugin {
    async fn on_load() -> Result<(), String> {
        Ok(())
    }

    async fn on_event(_kind: EventType, _payload: String) {}

    async fn on_web_request(method: String, payload: String) -> Result<String, String> {
        if method != "echo" {
            return Err("Unknown method".into());
        }
        let text: String = serde_json::from_str(&payload)
            .map_err(|_| "Please enter text".to_owned())?;
        if text.encode_utf16().count() > 200 {
            return Err("Please enter text of up to 200 characters".into());
        }
        astrobox::psys_web_v5::host::emit("echo.received", &payload)?;
        Ok(serde_json::json!({ "echo": text }).to_string())
    }
}
```

| Export | When Called | Notes |
| --- | --- | --- |
| `on_load` | When the backend loads | Perform initialization and required registrations; returning `Err` fails the load |
| `on_event` | When receiving [host events](/en/docs/plugin-development/v5/host-api/events) such as devices or timers | Select payload format based on `EventType`; `payload` is raw text |
| `on_web_request` | When the web page initiates a request | Both input and success values are JSON text; an `Err` string becomes the web request error |

Here `payload` is already valid JSON text, so it can be passed straight to `emit`. If the web page expects the string `"ok"`, return `Ok(serde_json::json!("ok").to_string())`. Returning bare text `ok` will fail JSON validation. When no return value is needed, return `Ok("null".into())`.

## Compile and Package

Update the following three fields in the Quickstart manifest while keeping `api_level: 5`, `web_entry`, and all other required fields.

```json
{
  "runtime": "component",
  "entry": "hello_v5.wasm",
  "wasi_version": 2
}
```

Run the commands below in the project root. This targets Rust's `wasm32-wasip2`, and Cargo converts hyphens in the package name to underscores.

```sh
cargo build --lib --release --target wasm32-wasip2
cp target/wasm32-wasip2/release/hello_v5.wasm .
npx astrobox-pack pack . --web web/index.html --out dist/hello-v5-rust.abp
```

Verify that `entry` in the manifest points to the compiled component. If `CARGO_TARGET_DIR` is configured, adjust the copy command to match your output directory. After importing, test the response and event again with "Send". For releases, keep `Cargo.lock` and the exact WIT commit hash used.

## Extend Component Capabilities

- **General host calls**: Shared interfaces such as devices and timers live under `astrobox::psys_host_v4`. V5 registrations and web pushes live under `astrobox::psys_web_v5`. WIT `async func` methods require `.await` in Rust, whereas synchronous `host::emit` is called directly.
- **Persistence**: Follow the [storage guide](/en/docs/plugin-development/v5/storage) to create a world combining `psys-world-v5` and `psys-storage`, then switch the macro above to the new world name. If you only need files, declaring `storage_dirs` directly is sufficient.
- **HTTP server, CanopusConnect, resource install**: Each has its own callback export. Include the [corresponding export world](/en/docs/plugin-development/v5/host-api) in your world as needed and implement the newly generated `Guest` trait.
- **Raw networking**: Switch to `psys-world-v5-sockets` when needed and check [WASI 0.3 network permissions](/en/docs/plugin-development/v5/host-api/network). The compile target name, plugin API level, and Socket interface version are three independent concepts.

Always treat your project's imported [world definition](https://github.com/AstralSightStudios/AstroBox-Plugin-WIT/blob/main/main.wit) and [V5 export definition](https://github.com/AstralSightStudios/AstroBox-Plugin-WIT/blob/main/deps/astrobox-psys-web-v5.wit) as the source of truth for signatures.

---
title: HTTP Server
---

`astrobox:psys-host-v4/http-server`, **available since Level 4**.

Starts an HTTP port on the local device. The most common use case is receiving OAuth callbacks (using `http://127.0.0.1:<port>/callback` as the `redirect_uri`), or exposing lightweight endpoints to external tools.

## Permissions

| Permission | Purpose |
|----|----|
| `http-server` | Start a server (loopback address only) |
| `http-server.lan` | Also allow binding to all network interfaces, making it visible on the LAN |

## Implementing the Handler in Your Plugin

Your target world must be `psys-world-v4-http`, which adds one export on top of the base world:

```wit
world psys-world-v4-http {
  include psys-world-v4;
  export astrobox:psys-plugin-v4/http;
}
```

Calling `start` without implementing this export immediately returns an error.

```rust
wit_bindgen::generate!({ path: "wit", world: "psys-world-v4-http", generate_all });

use crate::exports::astrobox::psys_plugin_v4::http;
use crate::astrobox::psys_host_v4::http_server;

impl http::Guest for Plugin {
    async fn handle(server_id: u32, request: http_server::Request) -> http_server::Response {
        http_server::Response {
            status: 200,
            headers: vec![http_server::Header {
                name: "content-type".into(),
                value: "text/plain; charset=utf-8".into(),
            }],
            body: format!("{} {}", request.method, request.path).into_bytes(),
        }
    }
}
```

## Interfaces

```wit
start: async func(options: server-options) -> result<server-info, string>;
stop: async func(id: u32) -> result<_, string>;
list-servers: func() -> list<server-info>;
```

Setting `server-options.port` to `0` lets the OS assign an available port; check the returned `server-info` for the actual port:

```rust
let info = http_server::start(http_server::ServerOptions {
    port: 0,
    bind_all_interfaces: false,
}).await?;

// info.url looks like http://127.0.0.1:53124
```

## Behavior & Limits

- **Binds to `127.0.0.1` by default.** Binding to all interfaces additionally requires requesting `http-server.lan`.
- **16 MiB request body limit.** The handler receives the full body (`list<u8>` in WIT) without streaming.
- Listening runs on the host side, and **its lifecycle is tied to the plugin instance**: the port is guaranteed to be released when the plugin stops or hot-reloads.
- Multiple servers can run concurrently; distinguish them using the `server-id` argument passed to `handle`.

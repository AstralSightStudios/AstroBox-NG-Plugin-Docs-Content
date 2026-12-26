---
title: "Networking & In-App Browser"
description: Distinguish between the web sandbox, backend outbound HTTP, local HTTP server, WebSocket, and component WASI Socket capabilities.
---

Decide first which side initiates the connection. V5 web pages run inside a sandbox, so business networking belongs in the backend. Communication between the web page and its own backend goes directly through the [Web SDK](/en/docs/plugin-development/v5/web) without starting a local server.

| Need | Interface to Use | Backend |
| --- | --- | --- |
| Proactively fetch HTTP resources | `wasi:http`, such as Rust's `waki` client | Component |
| Receive HTTP requests from external tools | `http-server` and HTTP callback | Component, JavaScript, Python |
| Establish a WebSocket with a server | `websocket` | Component, JavaScript, Python |
| Open an interactive web page | `browser` | Component, JavaScript, Python |
| Raw TCP, UDP, or DNS | `wasi:sockets@0.3.0` | Component |

## Outbound HTTP Requests

The current component runtime provides both Preview 2 and Preview 3 WASI HTTP interfaces. Rust components targeting `wasm32-wasip2` can use any client compatible with `wasi:http/outgoing-handler`. Validate status codes, content types, and actual bytes read; stream large downloads in chunks into a [backend directory](/en/docs/plugin-development/v5/storage).

The built-in script `host.httpServer` is for **receiving** requests, and V5's script API surface has no general-purpose `host.fetch`. Web page `fetch` is also restricted by Content Security Policy even against loopback addresses. When designing a plugin, verify backend HTTP client availability early if core features depend on active downloads.

## Local HTTP Server

Declare `http-server` in the manifest. The example below binds an OS-assigned port on loopback only. Check the actual address in the plugin logs after startup; a GET request to `/health` at that address returns `ok`.

```js
export function onLoad(host) {
  const server = host.httpServer.start({ port: 0, bindAllInterfaces: false });
  console.log("Server URL", server.url);
}

export function onHttpRequest(serverId, request, host) {
  if (request.method !== "GET" || request.path !== "/health") {
    return { status: 404, headers: [], body: new Uint8Array() };
  }
  return {
    status: 200,
    headers: [{ name: "Content-Type", value: "text/plain; charset=utf-8" }],
    body: new Uint8Array([111, 107])
  };
}
```

- `start` returns `{ id, host, port, url }`. `listServers()` lists servers owned by this plugin, and `stop(id)` stops a given instance. Setting `bindAllInterfaces: true` widens accessibility and also requires the `http-server.lan` permission.
- Requests contain `method`, `path`, `query`, `headers`, and `body`. Both request and response headers are `{ name, value }` arrays, and bodies are byte buffers. Python uses `bytes`, such as `b"ok"`.
- Scripts implement `onHttpRequest` or `on_http_request`. Components must additionally [export the HTTP callback](/en/docs/plugin-development/v5/host-api). A single script instance runs serially, so avoid waiting for your own HTTP handler inside the callback that starts the server.

## WebSocket Client

`host.websocket.connect(options)` returns the connection `id`, negotiated `protocol`, and response `headers`. Choose push or pull when connecting. The helper below can be called by your backend as needed, using a URL served by your own plugin or service.

```js
export function openFeed(host, url) {
  const connection = host.websocket.connect({
    url,
    headers: [],
    protocols: [],
    eventName: "feed.incoming",
    timeoutMs: 5000,
    pingIntervalMs: null
  });
  return connection.id;
}

export function onEvent(kind, event, host) {
  if (kind !== "plugin-message" || event?.host !== true ||
      event.eventName !== "feed.incoming") return;
  const frame = JSON.parse(event.payload);
  if (frame.type === "text") {
    host.emit("feed.text", { id: frame.id, text: frame.data });
  }
}
```

| Operation | Usage |
| --- | --- |
| Send | `host.websocket.send(id, { tag: "text", val: "hello" })`; for binary data, use `binary` with a byte array |
| Push | Set `eventName`. As shown above, the host delivers frames to the backend via `plugin-message`. Inner `type` is `"text"`, `"binary"`, or `"closed"`, and binary `data` is Base64-encoded |
| Pull | Set `eventName: null` when connecting, then call `host.websocket.receive(id, 3000n)`. Returns `null` on timeout, or a `text`, `binary`, or `closed` variant when a message arrives |
| Close | `host.websocket.close(id, 1000, "done")`. Clean up stored IDs afterward |

Use only one receive mode per connection. The connection option `timeoutMs` is `u32`, while pull timeout is `option<u64>`, which is why the examples pass `5000` and `3000n` respectively. When a script must stay responsive to web requests, prefer push mode or bounded waits.

## In-App Browser

When you need to display an interactive web page, declare `browser` and call `host.browser.open(options)` after a user action. The configuration below opens a documentation page and returns the browser instance ID.

```js
function openHelp(host) {
  return host.browser.open({
    url: "https://example.org/",
    title: "User Guide",
    userAgent: null,
    interceptPrefixes: [],
    closeOnIntercept: false,
    ephemeral: true,
    width: null,
    height: null
  });
}
```

Use `navigate(id, url)` to navigate within that instance, `currentUrl(id)` to query the current location, and `close(id)` to close it. If you only need to open a link in the system default browser, use `host.dialog.openUrl(url)`. Platform support varies by OS; handle user cancellation, window closure, and platform unavailability.

## Raw Component Networking

Select `psys-world-v5-sockets` in your WIT bindings, or import `wasi:sockets/types@0.3.0` and `wasi:sockets/ip-name-lookup@0.3.0` into your own V5 world. Declare permissions according to actual usage.

| Operation | Permission |
| --- | --- |
| Outbound TCP connections | `socket.tcp` |
| TCP listening | `socket.tcp.listen` |
| UDP | `socket.udp` |
| Accessing local/non-public addresses or binding non-loopback listeners | `socket.lan` in addition to the corresponding operation permission |
| DNS lookup | Requires `socket.tcp` or `socket.udp`. Without `socket.lan`, non-public results are filtered out |

V5 does not provide the legacy `astrobox:psys-host-v4/socket` or Preview 2 raw sockets. Built-in scripts also cannot directly import WASI 0.3 sockets. When migrating existing plugins, check first whether WebSocket or HTTP can meet your needs, and choose a component if raw networking is truly required.

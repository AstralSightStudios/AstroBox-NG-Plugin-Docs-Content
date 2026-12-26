---
title: WebSocket
---

`astrobox:psys-host-v4/websocket`, **added in Level 4**.

Allows a plugin to connect as a client to external `ws://` / `wss://` servers. The connection is established and held by the host, and the plugin receives a connection ID; `wss://` connections are verified using the host's built-in root certificates.

Plugins that use this interface require a host version that includes it; loading on an older host will fail with a missing import error.

## Permissions

None required. Just like making HTTP requests, connecting via WebSocket does not grant any extra capabilities beyond issuing requests.

## Interface

```wit
record connect-options {
    url: string,                      // ws:// or wss://
    headers: list<header>,            // Additional handshake request headers
    protocols: list<string>,          // Desired subprotocols, in priority order
    event-name: option<string>,       // If set, receive messages via push; if omitted, pull with receive
    timeout-ms: option<u32>,          // Connection timeout; defaults to 15s, max 120s
    ping-interval-ms: option<u32>,    // Keepalive ping interval, min 5s; omit to disable active pings
}

record connection-info {
    id: u32,
    protocol: option<string>,         // Subprotocol selected by the server
    headers: list<header>,            // Handshake response headers
}

variant message { text(string), binary(list<u8>) }

variant incoming {
    text(string),
    binary(list<u8>),
    closed(close-info),
}

record close-info {
    code: u16,                        // 1005 if peer sent no code; 1006 on abnormal disconnect
    reason: string,
    error: option<string>,            // Reason for abnormal disconnect; none on clean close
}

connect: async func(options: connect-options) -> result<connection-info, string>;
send: async func(id: u32, message: message) -> result<_, string>;
receive: async func(id: u32, timeout-ms: option<u64>) -> result<option<incoming>, string>;
close: async func(id: u32, code: option<u16>, reason: option<string>) -> result<_, string>;
```

## Two Ways to Receive Messages

Choose one when calling `connect`; it cannot be changed afterward.

### Pull: `receive`

Leave `event-name` unset. Fetch messages one by one using `receive`; if no new message arrives within `timeout-ms`, it returns `none` (omit to wait indefinitely).
Best suited for "send one message, wait for a reply" patterns:

```rust
use crate::astrobox::psys_host_v4::websocket;

let conn = websocket::connect(websocket::ConnectOptions {
    url: "wss://example.com/ws".into(),
    headers: vec![websocket::Header {
        name: "Authorization".into(),
        value: format!("Bearer {token}"),
    }],
    protocols: vec![],
    event_name: None,
    timeout_ms: None,
    ping_interval_ms: Some(20_000),
})
.await?;

websocket::send(conn.id, websocket::Message::Text(r#"{"op":"hello"}"#.into())).await?;

match websocket::receive(conn.id, Some(5_000)).await? {
    Some(websocket::Incoming::Text(reply)) => { /* handle reply */ }
    Some(websocket::Incoming::Binary(data)) => { /* ... */ }
    Some(websocket::Incoming::Closed(info)) => { /* closed by peer; id is now invalid */ }
    None => { /* no reply within 5 seconds */ }
}

websocket::close(conn.id, None, None).await?;
```

The host buffers up to 16 MiB of unread messages for you. Once full, it pauses reading so backpressure stays on the network without losing data.

> **Do not use pull mode in JavaScript plugins.** Host calls in JS are synchronous, so waiting on `receive` blocks the entire plugin and prevents any other events from arriving. Use push mode instead.

### Push: `event-name`

Provide an event name. Each time a message arrives, the host delivers it as a **plugin message** into `on-event` (`plugin-message`):

```json
{ "eventName": "chat.ws", "payload": "{\"id\":1,\"type\":\"text\",\"data\":\"hi\"}", "host": true }
```

The inner `payload` is one of the following three shapes:

| `type` | Other Fields |
|---|---|
| `text` | `id`, `data` (string) |
| `binary` | `id`, `data` (base64) |
| `closed` | `id`, `code`, `reason`, `error` (`null` on clean close) |

**On a given connection, the next message is not delivered until the current one finishes processing (`on-event` returns)**, guaranteeing ordering and preventing concurrent processing.
If processing is slow, the host pauses reading, so avoid long waits inside `on-event` (such as showing a dialog and waiting for user input).

Plugin messages sent by the host always include `"host": true`, whereas messages broadcast by other plugins via `event.send-event` do not.
Check this field first when handling push events so other plugins cannot spoof your event name:

```js
import { connect, send } from 'astrobox:psys-host-v4/websocket';

export const lifecycle = {
  async onLoad() {
    // Host APIs are synchronous in JS, no await needed; errors throw exceptions
    const conn = connect({
      url: 'wss://example.com/ws',
      headers: [],
      protocols: [],
      eventName: 'chat.ws',
      timeoutMs: undefined,
      pingIntervalMs: 20000,
    });
    send(conn.id, { tag: 'text', val: JSON.stringify({ op: 'hello' }) });
  },
};

export const event = {
  async onEvent(eventType, payload) {
    if (eventType !== 'plugin-message') return '';
    const outer = JSON.parse(payload);
    if (outer.host !== true || outer.eventName !== 'chat.ws') return '';
    const msg = JSON.parse(outer.payload);
    if (msg.type === 'text') {
      // handle msg.data
    } else if (msg.type === 'closed') {
      // closed or disconnected by peer: reconnect as needed
    }
    return '';
  },
  // ...
};
```

When receiving large volumes of binary messages, push mode incurs base64 encoding overhead, so pull mode is more efficient.

## Connecting and Closing

- `connect` returns only after the handshake succeeds; if rejected (for example, the server returns 401), the error includes the status code and a short snippet of the response.
- When a connection is **closed by the peer or disconnected abnormally**, the plugin receives `closed` **once** (`type: "closed"` in push mode, or `receive` returning `closed` in pull mode), after which the `id` becomes invalid.
- When the plugin calls **`close` itself**, the `id` becomes invalid immediately upon return and no further messages or `closed` notifications will arrive; the host finishes the close handshake in the background (force-closing if the peer does not respond within 5 seconds).
- Any pending `receive` call returns an error when the connection is `close`d rather than hanging indefinitely.
- A connection already closed by the peer whose `closed` event has not yet been consumed can also be passed to `close` to discard it.
- When a plugin stops or hot-reloads, the host closes all of its connections (with close code `1001`).

`close` only accepts close codes in `1000–1003`, `1007–1013`, or `3000–4999` (`1005`, `1006`, etc. are reserved for "no close code received" and "abnormal closure"), defaulting to `1000`; `reason` is limited to 123 bytes.

## Keepalive

The host always replies with a pong automatically whenever the peer sends a ping.

If `ping-interval-ms` is specified, the host sends a ping at that interval; **if nothing is received for two consecutive intervals**, it treats the connection as lost and closes it abnormally (`code` `1006`, `error` set to `keepalive timed out`). On scenarios like mobile network switches or expired NAT mappings, TCP itself often takes several minutes to report an error, so enabling keepalive is recommended for long-lived connections. Time spent paused while the plugin is processing a message does not count toward this timeout.

## Limits

| Item | Limit |
|---|---|
| Concurrent open connections | 16 per plugin (including peer-closed connections whose `closed` event has not been consumed) |
| Single message | 16 MiB for both send and receive; receiving an oversized message triggers an abnormal disconnect |
| Pull buffer | 16 MiB |
| `send` | Fails if unable to write within 30 seconds |
| Handshake request headers | Up to 64 headers, 16 KiB total; `Host`, `Upgrade`, `Connection`, and `Sec-WebSocket-*` are managed by the host and cannot be set; use `protocols` for subprotocols |
| URL | Only `ws://` / `wss://` supported; embedded credentials in the URL are not supported—use the `Authorization` header instead |

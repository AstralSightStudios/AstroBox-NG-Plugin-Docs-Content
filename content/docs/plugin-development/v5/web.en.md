---
title: Web SDK and Bidirectional Communication
description: Establish connections in a sandboxed web page, send JSON requests, subscribe to events, and handle timeouts and window teardown.
---

`@astrobox/plugin-v5/web` is the module used by the plugin's **web page**. It passes messages to AstroBox, and the host then invokes the current plugin's backend. The web page cannot directly access the script's `host` object or a component's WIT imports.

## Create One Connection per Web Page

Call `connectAstroboxWeb` once in your web entry point to create the client, and pass it to the router, pages, and components. The snippet below can serve as `web/client.js`, with all pages importing `web` from this single module.

```js
import { connectAstroboxWeb } from "@astrobox/plugin-v5/web";

export const web = connectAstroboxWeb({ timeoutMs: 30000 });
window.addEventListener("pagehide", () => web.close(), { once: true });
```

The client must run inside the iframe created by AstroBox. On connection, the SDK reads the session info injected by the host and, after completing the handshake, exchanges requests, responses, events, navigation, and safe-area messages over a `MessagePort`. Using the SDK removes any need to listen to `window.message` or store session fields yourself.

| API | Purpose |
| --- | --- |
| `web.ready` | Promise that resolves when the handshake completes, or rejects on handshake failure, timeout, or early close |
| `web.request(method, payload?)` | Automatically awaits the handshake and returns the parsed JSON value. Sends `null` when payload is omitted |
| `web.on(topic, listener)` | Synchronously registers an event listener and returns an unsubscribe function. Listeners receive the parsed value directly |
| `web.getSafeArea()` | Reads a copy of the current four-edge safe-area insets |
| `web.onSafeAreaChange(listener)` | Subscribes to [safe-area changes](/en/docs/plugin-development/v5/appearance) and returns an unsubscribe function |
| `web.bindNavigation(router)` | Synchronizes [route titles and back state](/en/docs/plugin-development/v5/navigation) and returns an unbind function |
| `web.close()` | Closes the connection, removes listeners, unbinds navigation, and rejects pending requests |

When closing a subpage, only cancel that page's subscriptions. Close the shared client only when the entire iframe is destroyed. Once closed, a client cannot be reused.

## Coordinating Requests and Events

Use requests to query current values or submit actions, and use events to notify open pages. The module below works with `web/client.js` above and the backend from the [Quickstart example](/en/docs/plugin-development/v5/quickstart).

```js
import { web } from "./client.js";

const off = web.on("echo.received", value => console.log("Event received", value));
window.addEventListener("pagehide", off, { once: true });

export async function testEcho() {
  try {
    const reply = await web.request("echo", "Hello");
    console.log("Backend returned", reply.echo);
  } catch (error) {
    console.error("Request failed", error.message);
  }
}
```

This example registers the listener at module load, sends the request only when `testEcho()` is called, and unsubscribes when the page exits. **Events and responses are independent**—do not assume arrival order, and do not substitute a push event for a request's return value. Pages that need up-to-date state should subscribe to changes first and then actively request initial data once.

| Same Interaction | Web Page Code | Script Backend | Component Backend |
| --- | --- | --- | --- |
| Request | `web.request("echo", "Hello")` | `payload` is the string `"Hello"` | `payload` is the quoted JSON text `"\"Hello\""` |
| Success | `reply.echo` yields `"Hello"` | Returns an object or dict | Returns JSON text `{"echo":"Hello"}` |
| Error | Reads `error.message` in `catch` | Throws an exception | Returns `Err(error_text)` |
| Push event | `web.on("echo.received", listener)` | `host.emit(topic, value)` | `host::emit(topic, json_text)` |

Business methods such as `echo` are implemented by the plugin itself. The web page cannot automatically call host interfaces of the same name via `web.request("os.platform")`. The backend should validate every method, parameter type, and permitted operation. Render text coming from devices or the network with `textContent`.

## Message Limits and Long-Running Tasks

The table below lists the limits currently enforced by the SDK, WebUI, and plugin runtime respectively. Rely on the target host version when publishing.

| Scope | Limit |
| --- | --- |
| Method and topic names | 1 to 96 ASCII characters; only letters, digits, `.`, `_`, `:`, and `-` are allowed |
| JSON text for requests, success responses, and events | Up to 256 KiB per message, measured in UTF-8 bytes |
| Web page connection | Up to 8 concurrent in-flight requests; up to 60 requests per second |
| Backend instance | Up to 8 concurrent in-flight web requests; up to 15 seconds wait time for a response once queued |
| SDK `timeoutMs` | Defaults to 30000 ms, timed separately for the handshake and each request. Can be set to an integer between 1 and 2147483647 |

You can estimate message size with `new TextEncoder().encode(JSON.stringify(value)).byteLength`. When sending images, both Base64 and the outer JSON count toward the limit. Paginate large lists, chunk files by offset, or return thumbnails only instead of sending entire asset sets in one message.

Increasing `timeoutMs` does not extend the backend wait limit. Long-running operations can follow this flow instead:

1. The web page sends `sync.start`; the backend validates inputs, registers the task, and quickly returns a task ID.
2. The backend advances the task in subsequent events or timers and emits `sync.progress` as needed with the task ID attached.
3. If the web page reopens or times out, it calls `sync.status` to query progress. For write operations that may have already succeeded, check the outcome before retrying.

These method names are illustrative patterns that your plugin implements itself. Background tasks must not block a script callback waiting for the next message.

## Sandbox and Resources

The current WebUI loads self-contained HTML using `sandbox="allow-scripts"`. Pages can use inline scripts and styles, as well as `data:` or `blob:` URLs for images, fonts, and media. External scripts, remote fonts, direct `fetch` calls from the web page, and direct WebSocket connections are restricted by the Content Security Policy.

Inline static assets according to the [Packaging Guide](/en/docs/plugin-development/v5/manifest). When network access is needed, let the backend call the appropriate [network interface](/en/docs/plugin-development/v5/host-api/network). Hand off data that must persist across windows to [backend storage](/en/docs/plugin-development/v5/storage). Perform page transitions within the current document and avoid replacing the entire iframe via `location.href`.

For further reference, see the [Web SDK type declarations](https://github.com/AstralSightStudios/AstroBox-NG-Module-PluginSystem/blob/main/sdk/v5/src/web.d.ts) and the [WebUI iframe implementation](https://github.com/AstralSightStudios/AstroBox-NG-WebUI/blob/main/src/components/plugin/PluginWebFrame.tsx).

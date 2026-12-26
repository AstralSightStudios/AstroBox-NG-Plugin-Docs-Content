---
title: "Events, Timers & Deep Links"
description: Distinguish web pushes, plugin broadcasts, and host events; parse payloads across seven event types and register timers, deep links, and resource providers.
---

Within a single plugin, the web page calls the backend with `web.request`, and the backend pushes updates to the web page with `host.emit`. Messages from devices, timers, and other plugins arrive at the backend event callback instead. Separating these two paths prevents the web page from waiting forever on an event only sent to the backend.

## Event Types

`onEvent(kind, payload, host)` in JavaScript and `on_event(kind, payload, host)` in Python receive the string event types below. The script runtime attempts to parse the outer payload as JSON and falls back to the raw string if parsing fails. In Rust, `on_event(kind, payload)` receives the corresponding `EventType` enum and raw text.

| `kind` | Source & Content |
| --- | --- |
| `device-action` | Device connection state changes. `action` is `"connected"` or `"disconnected"`, along with `addr` and an optional `name` |
| `interconnect-message` | [Quick app messages](/en/docs/plugin-development/v5/host-api/device) registered by address and package name, containing `addr`, `pkgName`, `payloadText`, and `payloadHex` |
| `transport-packet` | Packets matching a transport filter. Current hosts deliver raw bytes encoded as Base64 text |
| `timer` | Timer expiration, containing `timerId`, `kind`, and the originally passed `payload` string |
| `plugin-message` | Plugin broadcasts or host pushes. The outer object includes `eventName` and `payload`; messages from the host also carry `host: true` |
| `deeplink-action` | Payload delivered via a link to a plugin that registered for deep links |
| `provider-action` | Action request received by a resource provider, containing `version`, `provider`, `action`, `requestId`, and `params` |

HTTP requests, CanopusConnect, and resource installations each have [dedicated callbacks](/en/docs/plugin-development/v5/host-api) and do not appear in the seven event types above.

## Timers

The backend registers timers with `host.timer` using milliseconds. `setTimeout` and `setInterval` return a 64-bit timer ID that can be passed to `clearTimer` to cancel. WIT `u64` parameters take `BigInt` in JavaScript and `int` in Python. The example below notifies the web page one second after a refresh request, replacing any pending reminder when requested again.

```js
let pending = null;

export function onWebRequest(method, payload, host) {
  if (method !== "refresh.schedule") throw new Error("Unknown method");
  if (pending !== null) host.timer.clearTimer(pending);
  pending = host.timer.setTimeout(1000n, "refresh");
  return { scheduled: true };
}

export function onEvent(kind, event, host) {
  if (kind !== "timer" || event.payload !== "refresh" ||
      String(event.timerId) !== String(pending)) return;
  pending = null;
  host.emit("refresh.due", null);
}
```

The `kind` field inside the event distinguishes `"timeout"` from `"interval"`. Timer IDs are passed as 64-bit integers in WIT methods and appear as numbers in standard event JSON; convert them to decimal strings if you return them externally. Schedules that need to survive reopening should persist their target timestamp and restore themselves when the backend reloads.

## Plugin Broadcasts & Host Messages

`host.event.sendEvent("library.changed", JSON.stringify({ count: 3 }))` broadcasts a message to other loaded and enabled plugins. The sender does not receive its own broadcast. Broadcasts are not suitable for passing data intended solely for your own plugin's web page.

Current hosts also deliver queue statuses, WebSocket pushes, and similar notifications through `plugin-message`. Before consuming these, check the outer `host` and `eventName` fields. The outer `payload` is still a string, so parse it according to the specific protocol. Below is a snippet for handling queue events.

```js
export function onEvent(kind, event, host) {
  if (kind !== "plugin-message" || event?.host !== true ||
      event.eventName !== "queue.task") return;
  let task;
  try {
    task = JSON.parse(event.payload);
  } catch {
    return;
  }
  if (typeof task?.taskId !== "string") return;
  host.emit("install.changed", {
    id: task.taskId, status: task.status, progress: task.progress
  });
}
```

Keep a single `onEvent` per entry point and combine any branches you need inside it. Have your web page listen for the `install.changed` event pushed here.

## Deep Links

Declare `register_deeplink_action` in the manifest, then call `host.register.registerDeeplinkAction()` once inside `onLoad`. Calling it repeatedly may report `deeplink already registered`. For example, for a plugin named `my_tool`, the link below passes URL-encoded text.

```text
astrobox://plugin/my_tool?payload=hello%20world
```

The host opens the target plugin and delivers `deeplink-action` to its enabled, loaded, and registered backend. In this example, the payload is `hello world`. External links can arrive before the web page finishes connecting, so store pending data and let the web page read it when ready. Validate parameters before operating on devices, and require user confirmation for write operations.

## Resource Providers

Declare `register_provider` and register the provider name and type with `host.register.registerProvider(name, type)`. `type` is `"url"` or `"custom"`. Use a distinctive name to avoid colliding with other plugins.

After receiving `provider-action`, handle `params` based on `provider` and `action`, and keep the request's `requestId`. Use `host.providerCallback.reportProviderActionProgress(requestId, progress, status)` to report progress and `host.providerCallback.resolveProviderAction(requestId, response)` to submit the final response text. Both return a boolean; if `false` is returned, verify whether the request is still valid. Do not try to use the return value of `onEvent` in place of these action callbacks.

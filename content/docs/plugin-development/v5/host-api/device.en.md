---
title: Device & Band Communication
description: Query devices, register quick app interconnect messages by address, send test requests, and distinguish send success, device replies, and disconnects.
---

Before sending messages to a quick app on a band, let the user choose a **connected** device, then register a receiver by device address and quick app package name. Paired devices may be offline, and devices with the same name can have different addresses.

## Device APIs

| JavaScript Backend Method | Return Value or Purpose |
| --- | --- |
| `host.device.getDeviceList()` | List of devices; each entry contains `addr` and `name` |
| `host.device.getConnectedDeviceList()` | List of currently connected devices with the same fields |
| `host.device.disconnectDevice(addr)` | Requests disconnection from the specified device; throws on failure |

All three methods require the `device` permission. Current hosts may also return an empty array when permission is denied. An empty list state should prompt the user to check both the connection and device authorization rather than assuming the device was never paired.

## Test Quick App Interconnect

The example below uses plugin-defined `ping` and `pong` messages. Replace `org.example.band` with the actual package name of your band quick app, and have the quick app reply with `{"type":"pong"}` when it receives `{"type":"ping"}`. Both sides must implement these two message names.

### 1. Declare Three Permissions in the Manifest

```json
{
  "permissions": ["device", "register_interconnect_recv", "interconnect"]
}
```

`register_interconnect_recv` allows registering a receiver, and `interconnect` allows sending. If you only need to receive messages, omit the send permission and the sending logic below.

### 2. Register and Send in the Backend

Use the JavaScript below as your new `backend/main.mjs`. The web page queries online devices with `devices.list` and triggers a test with `devices.ping`. After verifying that the device is online, the backend calls `registerInterconnectRecv` first and then `sendQaicMessage`. Both the quick app package name and message types are enforced by the backend.

```js
const packageName = "org.example.band";
let target = null;

export function onWebRequest(method, payload, host) {
  if (method === "devices.list") {
    return host.device.getConnectedDeviceList();
  }
  if (method !== "devices.ping") throw new Error("Unknown method");
  const addr = payload?.addr;
  const online = host.device.getConnectedDeviceList();
  if (!online.some(device => device.addr === addr)) {
    throw new Error("Device unavailable; please check connection and authorization");
  }

  host.register.registerInterconnectRecv(addr, packageName);
  target = addr;
  host.interconnect.sendQaicMessage(addr, packageName, JSON.stringify({ type: "ping" }));
  return { sent: true };
}

export function onEvent(kind, event, host) {
  if (kind === "device-action") {
    if (event.action === "disconnected" && event.addr === target) target = null;
    host.emit("devices.changed", null);
    return;
  }
  if (kind !== "interconnect-message" ||
      event.addr !== target || event.pkgName !== packageName) return;
  let message;
  try {
    message = JSON.parse(event.payloadText);
  } catch {
    return;
  }
  if (message?.type === "pong") host.emit("devices.pong", { addr: event.addr });
}
```

The host wraps quick app messages as `{ addr, pkgName, payloadHex, payloadText }`. `payloadText` is the inner text; only parse it as JSON when both sides agree the payload is JSON. For binary payloads, decode `payloadHex` according to your protocol. In Rust, `on_event` parses the outer JSON text first, whereas script callbacks receive the parsed outer object directly.

### 3. Distinguish Send Outcome from Reply on the Web Page

The function below uses the [shared client](/en/docs/plugin-development/v5/web). First fetch the list via `await web.request("devices.list")`, then pass the user-selected `addr` to `ping`. This example tests one device at a time.

```js
export async function ping(web, addr) {
  let off;
  let timer;
  const reply = new Promise(resolve => {
    off = web.on("devices.pong", event => {
      if (event.addr === addr) resolve(true);
    });
    timer = setTimeout(() => resolve(false), 10000);
  });
  try {
    await web.request("devices.ping", { addr });
    return (await reply) ? "Reply received from band" : "Sent, timed out waiting for reply";
  } finally {
    off();
    clearTimeout(timer);
  }
}
```

A successful send call only means the send step finished. Only receiving a matching `pong` confirms the quick app responded. For concurrent workflows, include a shared request ID on both sides and match replies by both device address and ID. Re-register listeners when the plugin reloads, and re-query the device list on `devices.changed` to avoid using a disconnected address.

## Other Device APIs

| Capability | Methods & Notes |
| --- | --- |
| Quick app management | `host.thirdpartyapp.getThirdpartyAppList(addr)` returns `packageName`, `appName`, `fingerprint`, `versionCode`, and `canRemove`. Pass the full selected record to `launchQa(addr, appInfo, pageName)` |
| Watchfaces | `host.watchface.getWatchfaceList(addr)` returns records containing `id`, `name`, and `isCurrent`. Switch with `setCurrentWatchface(addr, watchfaceId)` |
| Transport layer | `host.transport.send(addr, bytes)` sends data; `request(addr, bytes)` waits for a response. Both check the `request` permission. Use `toJson` and `fromJson` for protocol encoding/decoding |
| Transport listener | `host.register.registerTransportRecv(addr, filter)` filters by two unsigned 32-bit integers, `xiaomiVelaV5ChannelId` and `xiaomiVelaV5ProtobufTypeid`, and delivers `transport-packet` events |

### CanopusConnect

Devices that support CanopusConnect send and receive messages by module name. After calling `host.canopusconnect.listen(addr, moduleName)`, messages arrive at a dedicated callback. Listening and sending require `canopusconnect.listen` and `canopusconnect.send` respectively.

```js
export function onCanopusMessage(addr, moduleName, payload, host) {
  if (payload.tag === "text") {
    host.emit("module.message", { addr, moduleName, text: payload.val });
  }
}
```

Call `send(addr, moduleName, { tag: "text", val: "hello" })` to send text. For binary data, use the `binary` variant with a byte array. Call `unlisten(addr, moduleName)` to stop listening. Registering the same module repeatedly does not stack listeners; the host re-subscribes after reconnection and cleans up automatically when the plugin stops.

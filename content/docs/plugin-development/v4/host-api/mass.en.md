---
title: MASS Data Transfer
---

`astrobox:psys-host-v4/mass`, **available since Level 4**.

Sends a block of data directly as a MASS payload to a Xiaomi wearable device and waits for the device to confirm installation. Watchface, quick app, and firmware installations all use this underlying channel—this interface exposes it to plugins for scenarios where you maintain your own distribution channel and obtain packages yourself.

> If you need queuing, progress bars, disconnect retries, or archive extraction, use [`queue.enqueue-install`](./queue) instead.
> `mass.send` is a raw passthrough pipe with no wrappers.

## Permissions

| Permission | Purpose |
|----|----|
| `mass` | Send watchfaces, quick apps, and notification icons to a device. Prompts for user authorization on first call; can be revoked in plugin permission settings |
| `mass.firmware` | Send firmware. **Prompts for confirmation on every single call; authorization is never remembered** |

Firmware modifies the device's OS, so the host separates it out and disallows "Always allow". The prompt also makes the user wait several seconds before confirming.

## Interfaces

```wit
enum data-type { watchface, quickapp, firmware, notification-icon }

record send-options {
    watchface-id: option<string>,
    package-name: option<string>,
    progress-event: option<string>,
}

send: async func(device-addr: string, data-type: data-type,
                 data: list<u8>, options: send-options) -> result<_, string>;
```

| Field | Description |
|---|---|
| `device-addr` | Address of a connected device; see `device.get-connected-device-list` |
| `data` | **Raw payload**, neither unpacked nor modified by the host: `.bin` recognized by the device for watchfaces, `.rpk` for quick apps, OTA file for firmware |
| `watchface-id` | Watchface only: overrides the watchface ID |
| `package-name` | Package name for quick apps / notification icons. Defaults to placeholder `a.b.c` if omitted for quick apps; **required for notification icons**. Only letters, digits, `.`, `_`, and `-` are allowed, up to 128 characters |
| `progress-event` | Set an event name here to receive transfer progress updates; see below |

Archives such as `.mwz` must be unpacked by your plugin before sending. To let the host handle that, use `queue.enqueue-install`.

## Progress

When `progress-event` is set, the host delivers **plugin messages** (`plugin-message` via `on-event`) during transfer:

```json
{ "eventName": "<your event name>", "payload": "{\"progress\": 0.42}", "host": true }
```

All host-sent plugin messages carry `"host": true`, whereas messages broadcast by other plugins via `event.send-event` do not, allowing you to tell them apart.

`progress` ranges from 0 to 1, is emitted at most once every 250 ms, and always ends with a `1.0` message on success.

## JavaScript Example

```js
import { send } from 'astrobox:psys-host-v4/mass';

const result = await send(deviceAddr, 'watchface', binBytes, {
  watchfaceId: undefined,
  packageName: undefined,
  progressEvent: 'my-plugin.progress',
});
```

On failure, it returns `Err(reason)` (thrown as an exception in JS), where `reason` is a human-readable English message—do not branch logic on it.

## Behavior & Limits

- Supports **Xiaomi protocol** devices only; other devices explicitly return an unsupported error.
- Only one installation can run per device at a time; calling while an installation is active immediately returns an error. Tasks created by `queue.enqueue-install` and user-initiated tasks both count as active installations.
- Single-payload limit is 1 GiB; plugins themselves have a 256 MiB memory cap, so `data` cannot reach that size. For larger packages, use the `file` source in `queue.enqueue-install`, which does not consume plugin memory.
- Before sending, the host writes the data to its own staging directory and deletes it afterward; plugins do not need to and should not care about that path.
- **The host does not validate payload contents.** Sending a corrupted or wrong `.bin` is handled by the plugin and device firmware—validate payloads yourself beforehand.

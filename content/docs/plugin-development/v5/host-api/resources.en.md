---
title: "Install Queue & Resource Takeover"
description: Choose between the install queue and Xiaomi MASS transfer, track task progress, and implement plugin install callbacks specified by resource manifests.
---

When installing a complete resource package, prefer handing it to AstroBox's install queue. When sending an already-processed payload directly to a Xiaomi device, consider `mass`. Resource authors can also specify in a resource manifest that a particular plugin should handle install requests.

## Enqueue a Resource

Declare `queue` in the plugin manifest. `host.queue.enqueuePackage(task)` returns a task ID on success; when execution starts depends on host settings and device state. In the example below, `bytes` is a `Uint8Array` obtained by the backend, and `addr` is a connected device address.

```js
function enqueueQuickApp(host, addr, bytes) {
  return host.queue.enqueuePackage({
    name: "Sample Quick App",
    description: null,
    icon: null,
    deviceAddr: addr,
    resType: "quickapp",
    source: { tag: "bytes", val: bytes },
    watchfaceId: null
  });
}
```

| Parameter | Convention |
| --- | --- |
| `name`, `deviceAddr` | Must provide a non-empty task name and device address |
| `description`, `icon` | Nullable. `icon` may be an HTTPS URL or an image data URL |
| `resType` | `quickapp`, `watchface`, `firmware`, `canopus`, or `res-pack` |
| `source` | `bytes` variant carries byte data; `file` variant carries a plugin file path permitted by the host |
| `watchfaceId` | Watchfaces only. When set, use 1 to 16 alphanumeric characters; otherwise pass `null` |

`enqueueInstall` supports `quickapp`, `watchface`, and `firmware`. `addResourceToQueue` is a legacy entry point that does not return a task ID. Whenever you need cancellation or progress tracking, use a method that returns an ID.

### Tracking & Cancellation

Associate the task ID with the active operation. The host pushes `queue.task` via `plugin-message`; verify `host === true` on the outer event before parsing the inner `payload`. See the [queue event handling example](/en/docs/plugin-development/v5/host-api/events).

| Field | Content |
| --- | --- |
| `taskId` | The task ID returned at submission |
| `status` | `pending`, `running`, `waiting_device`, `succeeded`, `failed`, or `canceled` |
| `progress` | Progress from `0` to `1` |
| `errorCode`, `errorDetail` | Error details useful for user prompts and troubleshooting on failure |

`host.queue.cancelTask(taskId)` can only cancel tasks submitted by the current plugin. Display "queued" and "installed" as distinct states, and stop updating progress once a terminal state is reached.

## Xiaomi MASS Transfer

`host.mass.send(addr, dataType, bytes, options)` targets raw payloads that the device can process directly. Regular types (`watchface`, `quickapp`, `notification-icon`) use the `mass` permission, while `firmware` uses the separate `mass.firmware` permission. A new transfer may fail if another installation is already running on the same device.

- Pass the device-recognized `.bin` for watchfaces and `.rpk` for quick apps. Compressed archives must be unpacked by the plugin first, or handled via the install queue instead.
- `options` includes optional `watchfaceId`, `packageName`, and `progressEvent`. After specifying a progress event name, listen for host `plugin-message` events with that name; the inner payload contains `progress`.
- Send compact status objects between transfer progress and the web progress bar via `host.emit`. Avoid bouncing entire raw files back and forth across the web bridge.

## Plugin Takeover of Resource Installs

The configuration below goes inside `ext` in a **resource manifest**. `plugin` matches the `name` in the plugin manifest. `data` is serialized as JSON text and passed to the backend, up to 16 KiB. Because resource manifests are publicly readable, only place public resource identifiers there.

```json
{
  "ext": {
    "pluginInstall": {
      "plugin": "Device Assistant",
      "data": { "edition": "standard" },
      "fallback": "download"
    }
  }
}
```

`fallback` only decides what happens if the plugin is missing, disabled, not yet loaded, or lacks the corresponding capability. The default `"block"` stops and prompts the user, while `"download"` falls back to a standard download.

### Implement the Install Callback

Scripts implement `onResourceInstall(request, host)` or `on_resource_install(request, host)`. Rust components additionally export `astrobox:psys-plugin-v4/resource-install`; see [Optional Callbacks](/en/docs/plugin-development/v5/host-api). The example below validates the resource edition field and then hands control back to the host for a normal download.

```js
export function onResourceInstall(request, host) {
  let data;
  try {
    data = JSON.parse(request.data);
  } catch {
    return { tag: "failed", val: "Unable to parse resource configuration" };
  }
  if (data?.edition !== "standard") {
    return { tag: "failed", val: "Unsupported resource edition" };
  }
  return { tag: "pass" };
}
```

The request includes `requestId`, `provider`, `resourceId`, `resourceName`, `resourceType`, `downloadKey`, `version`, `versionCode`, `deviceAddr`, `isUpdate`, and `data`. Validate the resource type, target device, and business fields. The host only validates the JSON syntax and size of `data`; never let `data` directly dictate arbitrary file paths or operations.

| Return Variant | Subsequent Host Behavior |
| --- | --- |
| `{ tag: "queued" }` | The plugin has already completed installation or enqueued it; the host skips downloading |
| `{ tag: "pass" }` | Voluntarily hands control back to the normal download flow |
| `{ tag: "redeem", val: "Please redeem first" }` | Prompts the user to complete redemption |
| `{ tag: "failed", val: "Failure reason" }` | Displays the failure reason returned by the plugin |

When actually taking over installation, return `queued` only after `enqueuePackage` or another install call succeeds. The resource install callback has its own timeout, currently 180 seconds. For long-running tasks, return as soon as the task is enqueued and track subsequent progress via queue events.

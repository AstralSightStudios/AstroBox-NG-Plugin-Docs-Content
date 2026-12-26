---
title: Install Queue
---

`astrobox:psys-host-v4/queue`. `add-resource-to-queue` is the legacy interface; `enqueue-install` and `cancel-task` are **new in Level 4**, letting plugins create and cancel installation tasks themselves.

## Permissions

`queue`. The first call to `enqueue-install` prompts the user for authorization, which is remembered (users can revoke it in plugin permission settings; an error is returned if denied). `cancel-task` only requires declaring `queue`—it can only act on tasks created by **this plugin itself**.

## Why Use the Queue Instead of `mass.send`

Tasks created by a plugin behave like regular queue tasks: queuing, progress, pausing, retries, and reconnect recovery work identically to user-added tasks, and users can view or cancel them on the queue page. The host also handles archive extraction (such as `.mwz`) and pre-install checks for you.
By contrast, `mass.send` is a raw passthrough pipe without any of that; see [MASS Data Transfer](./mass).

## Interfaces

```wit
variant install-source {
    file(string),       // Path relative to the install directory, or under mounted /data or /cache
    bytes(list<u8>),    // Pass raw bytes directly
}

record install-task {
    name: string,                   // Name displayed in the queue
    description: option<string>,    // Subtitle; defaults to a description based on resource type if omitted
    icon: option<string>,           // https URL or data:image/ URL
    device-addr: string,
    res-type: resource-type,        // quickapp / watchface / firmware
    source: install-source,
    watchface-id: option<string>,   // Watchface only: override the watchface ID
}

enqueue-install: async func(task: install-task) -> result<string, string>;
cancel-task: async func(task-id: string) -> result<_, string>;
```

`enqueue-install` returns a task ID. **Success only means the task was enqueued, not that it has been installed.**
Whether it starts automatically follows the user's "Auto-install local resources" setting.

### Package Sources

Both sources are **taken over by the host**; do not read or write them after enqueuing:

- `file` accepts a path relative to the install directory. When [Storage Directory Mounting](./storage) is enabled, you can also pass a path under `/data` or `/cache`, such as `/cache/downloads/face.bin`. Other absolute paths, `..`, and symlinks escaping the selected directory are rejected.
  The host **moves** the file away and deletes it after the task finishes. If you need to keep the original, copy it to `/cache` first and pass the copy to the queue.
  If `enqueue-install` returns an error (for instance, if the device just disconnected), the file is **moved back** so you can retry later without re-downloading; if a new file already exists at the original path, this copy is discarded.
- `bytes`: pass raw contents directly; the host writes them to its staging directory and deletes them after the task finishes. Constrained by the plugin's 256 MiB memory cap—use `file` for large packages.

Maximum size per installation package is 1 GiB.

### Field Limits

The host sanitizes text displayed verbatim in the queue so a single plugin cannot break the queue layout:

| Field | Limit |
|---|---|
| `name` | Required; up to 120 characters after stripping control characters |
| `description` | Up to 240 characters |
| `icon` | `https://` URL (≤ 2048 characters, no whitespace) or `data:image/…` (≤ 256 KiB); anything else is rejected |
| `watchface-id` | Watchface only; 1–16 alphanumeric characters |
| `device-addr` | Required; device must be connected, otherwise returns an error |

## Task Status Reporting

When task status changes, the host sends a plugin message (`plugin-message` via `on-event`) to the **plugin that created it**, with event name `queue.task`:

```json
{ "eventName": "queue.task",
  "payload": "{\"taskId\":\"plugin-…\",\"status\":\"running\",\"progress\":0.42}",
  "host": true }
```

All host-sent plugin messages carry `"host": true`, whereas messages of the same event name broadcast by other plugins via `event.send-event` do not, allowing you to tell them apart.

| Field | Meaning |
|---|---|
| `taskId` | The ID returned by `enqueue-install` |
| `status` | `pending` / `running` / `waiting_device` / `succeeded` / `failed` / `canceled` |
| `progress` | 0 to 1 |
| `errorCode` / `errorDetail` | Present only on failure |

Status transitions are sent immediately; **progress-only** updates are throttled to at most once per second and omitted if the change is less than 1%. Messages are dropped if the plugin has stopped, without affecting the queue itself.

## Cancellation

`cancel-task(task-id)` can only cancel tasks created by this plugin that **have not started installing yet** (pending, waiting for device, or waiting to retry). On success, you receive a `queue.task` message with `status` set to `canceled`.

| Scenario | Result |
|---|---|
| Pending / waiting for device / waiting to retry | Canceled successfully |
| Installation has already started | Returns error: mid-install cancellation is not supported |
| Already finished (succeeded, failed, canceled) | Returns error; does not delete the history entry from the user's queue |
| Task does not exist, or was not created by this plugin | Returns error `no such task` |

## JavaScript Example

```js
import { enqueueInstall } from 'astrobox:psys-host-v4/queue';

const taskId = await enqueueInstall({
  name: 'Some Watchface',
  description: 'From my-plugin',
  icon: undefined,
  deviceAddr,
  resType: 'watchface',
  source: { tag: 'file', val: 'downloads/face.bin' },
  watchfaceId: undefined,
});
```

## Integration with Resource Manifests

Resource authors can delegate the download button to a plugin: by calling `enqueue-install` inside `on-install` of [`resource-install`](../resource-install), clicking Download turns directly into a queue task.

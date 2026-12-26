---
title: Queue Interface
---

Adds tasks to the AstroBox resource queue.

## Interface Definition

```wit
interface queue {
    enum resource-type {
        quickapp,
        watchface,
        firmware
    }

    add-resource-to-queue: func(res-type: resource-type, file-path: string);
}
```

## Types

### resource-type

- `quickapp`: Quick app resource.
- `watchface`: Watchface resource.
- `firmware`: Firmware resource.

## Functions

### add-resource-to-queue

- Parameters:
  - `res-type: resource-type` Resource type.
  - `file-path: string` Local file path.
- Returns: `()`.
- Description: A synchronous interface that only enqueues the local file path into the AstroBox resource queue; subsequent installation or flashing steps are managed by the host.

## Permissions

- Calling this interface triggers a `queue` permission check.
- If the plugin has not declared `queue`, or if the user denies permission, the host silently ignores the call.

## Notes

When [storage directories](./storage) are enabled, `file-path` also supports files under `/data` or `/cache`, such as `/cache/downloads/clock.rpk`. The file must exist, and the path must not contain `..` or resolve via symlinks outside the mounted directories.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub fn add_firmware(path: &str) {
    psys_host::queue::add_resource_to_queue(
        psys_host::queue::ResourceType::Firmware,
        path,
    );
}
```

```go tab="Go"
package plugin

import queue "astroboxplugin/bindings/astrobox_psys_host_queue"

func enqueueWatchface(path string) {
	queue.AddResourceToQueue(queue.ResourceTypeWatchface, path)
}
```

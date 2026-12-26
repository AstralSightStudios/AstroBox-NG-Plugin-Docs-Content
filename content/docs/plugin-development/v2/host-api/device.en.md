---
title: Device API
---

Used to retrieve the list of devices currently recognized by the Host and actively disconnect a specified device.

## Interface Definition

```wit
interface device {
    record device-info {
        name: string,
        addr: string
    }

    get-device-list: func() -> future<list<device-info>>;
    get-connected-device-list: func() -> future<list<device-info>>;
    disconnect-device: func(addr: string) -> future<result>;
}
```

## Types

### device-info

- `name`: Device name.
- `addr`: Device address. Used in subsequent calls to `transport`, `interconnect`, `thirdpartyapp`, `watchface`, and other interfaces.

## Functions

### get-device-list

- Returns: `future<list<device-info>>`.
- Description: Returns all devices currently enumerable by the Host; devices do not need to be connected.

### get-connected-device-list

- Returns: `future<list<device-info>>`.
- Description: Returns only currently connected devices.

### disconnect-device

- Parameters: `addr: string` — the device address.
- Returns: `future<result>`.
- Description: Returns `Ok(())` on success, or `Err(())` on failure.

## Permission Requirements

- All functions in this interface trigger a `device` permission check.
- If the plugin's `manifest.json` does not declare `device`, or if the user denies permission:
  - `get-device-list` / `get-connected-device-list` return an empty list.
  - `disconnect-device` returns `Err(())`.

## Notes

- `get-device-list` currently reads the device record history saved by the Host frontend rather than performing a live Bluetooth scan.
- `get-connected-device-list` reads the `XiaomiDevice` instances currently online in the Host runtime.
- `disconnect-device` currently invokes the frontend `miwear_disconnect` call via the main window; if the main window does not exist or the frontend script fails, it returns `Err(())`.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub async fn disconnect_all_connected() {
    let devices = psys_host::device::get_connected_device_list().await;

    for device in devices {
        match psys_host::device::disconnect_device(&device.addr).await {
            Ok(()) => tracing::info!("disconnected {}", device.addr),
            Err(()) => tracing::warn!("disconnect failed: {}", device.addr),
        }
    }
}
```

```go tab="Go"
package plugin

import (
	device "astroboxplugin/bindings/astrobox_psys_host_device"
	"fmt"
)

func listConnectedDevices() {
	devices := device.GetConnectedDeviceList().Read()
	for _, d := range devices {
		fmt.Printf("%s (%s)\n", d.Name, d.Addr)
	}
}
```

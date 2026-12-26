---
title: Interconnect Interface
---

Exchanges string messages with quick apps running on wearable devices.

## Interface Definition

```wit
interface interconnect {
    send-qaic-message: func(device-addr: string, pkg-name: string, data: string) -> future<result>;
}
```

## Functions

### send-qaic-message

- Parameters:
  - `device-addr: string` Device address.
  - `pkg-name: string` Quick app package name.
  - `data: string` String payload to send, typically JSON or JSON-RPC text.
- Returns: `future<result>`.
- Description: If you also need to receive responses or proactive messages from the quick app, usually call `register::register-interconnect-recv` first, then handle `interconnect-message` in plugin events.

## Permissions

- Calling this interface triggers a `interconnect` permission check.
- If the plugin has not declared `interconnect`, or if the user denies permission, `Err(())` is returned.

## Notes

- The host currently converts `data: string` into UTF-8 bytes before sending it to the quick app. This is required by the transport packet format, though the device side still receives it as a string.
- Before sending, the host performs an exact match on `pkg-name` in the device's resource component to locate the target quick app.
- If the device does not exist, the quick app does not exist, or sending the underlying message fails, `Err(())` is returned.
- Once registered via `register-interconnect-recv`, the host currently matches by exact "device address + package name" and dispatches the received string verbatim as the `event-payload` of `interconnect-message` to the plugin.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub async fn send_rpc_ping(addr: &str, pkg_name: &str) -> Result<(), ()> {
    psys_host::interconnect::send_qaic_message(
        addr,
        pkg_name,
        r#"{"id":"req_1","method":"hello"}"#,
    )
    .await
}
```

```go tab="Go"
package plugin

import (
	"errors"
	interconnect "astroboxplugin/bindings/astrobox_psys_host_interconnect"
)

func sendRpcRequest(addr string, pkgName string, payload string) error {
	ret := interconnect.SendQaicMessage(addr, pkgName, payload).Read()
	if ret.IsErr() {
		return errors.New("send-qaic-message failed")
	}
	return nil
}
```

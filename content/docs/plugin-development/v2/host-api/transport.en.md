---
title: Transport Interface
---

Used for low-level binary transport with wearable devices and converting between protocol data and JSON.

## Interface Definition

```wit
interface transport {
    enum protocol {
        XIAOMI-VELA-V5-PROTOBUF,
    }

    send: func(device-addr: string, data: list<u8>) -> future;
    request: func(device-addr: string, data: list<u8>)
        -> future<result<list<u8>>>;
    to-json: func(protocol: protocol, data: list<u8>) -> string;
    from-json: func(protocol: protocol, data: string) -> result<list<u8>>;
}
```

## Types

### protocol

- `XIAOMI-VELA-V5-PROTOBUF`: Protobuf transport protocol based on Xiaomi Vela 5.

## Functions

### send

- Parameters:
  - `device-addr: string` — Device address.
  - `data: list<u8>` — Binary data to send.
- Returns: `future<()>`.
- Description: Sends data only without waiting for a response.

### request

- Parameters:
  - `device-addr: string` — Device address.
  - `data: list<u8>` — Binary data to send.
- Returns: `future<result<list<u8>>>`, returning the response data on success.
- Description: Request-response mode.

### to-json

- Parameters:
  - `protocol: protocol` — Protocol type.
  - `data: list<u8>` — Binary data.
- Returns: `string`.
- Description: Converts protocol data into a JSON string for logging and debugging.

### from-json

- Parameters:
  - `protocol: protocol` — Protocol type.
  - `data: string` — JSON string.
- Returns: `result<list<u8>>`.
- Description: Deserializes JSON into protocol binary data.

## Current Status

> Although the `transport` interface is present in WIT, the current host implementation is still close to a placeholder.
>
> Do not rely on `send` / `request` as stable data channels yet;
> `to-json` / `from-json` also do not yet have a production-ready protocol conversion implementation.
>
> If you need application-layer communication with a quick app on the device, prefer using [Interconnect](./interconnect).

## Notes

None

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub async fn request_packet(addr: &str, data: Vec<u8>) -> Result<Option<Vec<u8>>, ()> {
    psys_host::transport::send(addr, &data).await;
    match psys_host::transport::request(addr, &data).await {
        Ok(resp) => Ok(Some(resp)),
        Err(()) => Ok(None),
    }
}
```

```go tab="Go"
package plugin

import (
	transport "astroboxplugin/bindings/astrobox_psys_host_transport"
)

func requestPacket(addr string, data []byte) ([]byte, bool) {
	_ = transport.ToJson(transport.ProtocolXiaomiVelaV5Protobuf, data)

	ret := transport.Request(addr, data).Read()
	if ret.IsErr() {
		return nil, false
	}
	return ret.Ok(), true
}
```

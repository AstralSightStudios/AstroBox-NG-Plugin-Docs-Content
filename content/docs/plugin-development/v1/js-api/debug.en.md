---
title: Debug
---
## Availability Notice

⚠️ This API only takes effect when AstroBox is compiled in Debug mode, so it is unavailable in all release builds.

## Permissions

Using this API requires adding the `debug` permission to `permissions` in the manifest.

## Overview

Provides a low-level raw data channel to help developers debug device Bluetooth protocols.

## API

### sendRaw

- **Signature**: `sendRaw(data: Uint8Array): Promise<void>`
- **Parameters**
  - `data: Uint8Array` – The complete raw byte stream to send.
- **Returns**: `Promise<void>` – Resolves when sending completes; rejects if an error occurs.

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

const raw = new Uint8Array([0x01, 0x02, 0x03]);
await AstroBox.debug.sendRaw(raw);
console.log("Raw data sent");
```

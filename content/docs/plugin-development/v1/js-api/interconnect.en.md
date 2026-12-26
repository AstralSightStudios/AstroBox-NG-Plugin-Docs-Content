---
title: Interconnect
---
## Overview

Implements Interconnect communication with quick apps.

## Permissions

Using this API requires adding the `interconnect` permission to `permissions` in the manifest.

## API

### Receiving Messages

To receive messages from a quick app, use the [Event](event) API and register a listener named `onQAICMessage_<packageName>`.

### sendQAICMessage

- **Signature**: `sendQAICMessage(pkgName: string, data: string): Promise<void>`
- **Parameters**
  - `pkgName` – Package name of the target third-party app
  - `data` – JSON string or Base64-encoded business data
- **Returns**: `Promise<void>`

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

await AstroBox.interconnect.sendQAICMessage(
  "com.example.app",
  JSON.stringify({ cmd: "ping" })
);
```

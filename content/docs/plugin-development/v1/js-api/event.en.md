---
title: Event
---
## Overview

Provides a lightweight cross-plugin event bus.

## Permissions

Using this API requires adding the `event` permission to `permissions` in the manifest.

## API

### addEventListener

- **Signature**: `addEventListener<T>(eventName: string, callback: (payload: T) => void): void`
- **Description**: Registers a callback for the specified event.
- **Note**: ⚠️ A listener for the same `eventName` cannot be registered twice.

### removeEventListener

- **Signature**: `removeEventListener(eventName: string): void`
- **Description**: Removes a previously added listener.

### sendEvent

- **Signature**: `sendEvent(eventName: string, payload: any): void`
- **Description**: Broadcasts an event with custom payload data.

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

// "battery" is a custom event, not a built-in AstroBox event
AstroBox.event.addEventListener<number>("battery", lvl => {
  console.log("Battery level changed:", lvl);
});

AstroBox.event.sendEvent("battery", 85);
```

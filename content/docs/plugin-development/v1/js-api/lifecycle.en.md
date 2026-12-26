---
title: Lifecycle
---
## Overview

Used to run initialization logic after AstroBox finishes loading the plugin.

## Permission Declaration

To use this API, add the `lifecycle` permission to `permissions` in `manifest.json`.

## API

### onLoad

- **Signature**: `onLoad(callback: () => void): void`
- **Description**: Triggered after the host finishes injecting all dependencies.

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

AstroBox.lifecycle.onLoad(() => {
  console.log("Plugin loaded");
});
```

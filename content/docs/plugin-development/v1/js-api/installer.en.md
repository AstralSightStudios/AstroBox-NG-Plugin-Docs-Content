---
title: Installer
---
## Overview

Adds third-party resources to the unified installation queue so AstroBox can execute the installation process.

## Permissions

Using this API requires adding the `installer` permission to `permissions` in the manifest.

## API

- **addThirdPartyAppToQueue(filePath: string): void** – Queues an app installation package.
- **addWatchFaceToQueue(filePath: string): void** – Queues a watchface file.
- **addFirmwareToQueue(filePath: string): void** – Queues a firmware package.

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

AstroBox.installer.addThirdPartyAppToQueue(`${PLUGIN_PATH}/test.rpk`);
```

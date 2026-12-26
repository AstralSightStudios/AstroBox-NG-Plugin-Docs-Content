---
title: Config
---
## Overview

Handles reading and writing the plugin's local configuration file, commonly used to store user settings, runtime parameters, and other serializable data.

Configuration data is written into AstroBox's `config.json`, so avoid storing large amounts of data here, as doing so will slow down application startup.

## Permissions

Using this API requires adding the `config` permission to `permissions` in the manifest.

## API List

- **readConfig(): Object** – Reads the configuration file and returns a JSON object.
- **writeConfig(content: Object): void** – Writes an object to the configuration file (overwriting existing contents).

### readConfig

- **Signature**: `readConfig(): Object`
- **Returns**: `Object` – The complete persisted configuration; returns an empty object `{}` if the file does not exist.

### writeConfig

- **Signature**: `writeConfig(content: Object): void`
- **Parameters**
  - `content: Object` – The new configuration object to write. Immediately overwrites the previous configuration upon writing.
- **Returns**: `void`

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

// Read existing configuration
const cfg = AstroBox.config.readConfig();
console.log("Current config", cfg);

// Write new configuration
AstroBox.config.writeConfig({
  endpoint: "https://api.example.com",
  enableLog: true,
});
```

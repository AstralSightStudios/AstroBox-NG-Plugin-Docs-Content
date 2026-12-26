---
title: Device
---
## Overview

Handles discovery, state synchronization, and control of Xiaomi wearable devices.

## Permissions

Using this API requires adding the `device` permission to `permissions` in the manifest.

## Related Types

| Type | Fields | Description |
| ---- | ------ | ----------- |
| **MiWearDeviceInfo** | `name: string`<br />`addr: string` | Device Bluetooth name and MAC address |
| **MiWearBleCharaUuid** | `recv: string`<br />`sent: string` | BLE characteristic UUIDs (receive/send) (macOS / iOS only) |
| **SecurityKeys** | `enc_key: number[]`<br />`dec_key: number[]`<br />`enc_nonce: number[]`<br />`dec_nonce: number[]` | One-time session keys (not practically useful for plugins) |
| **MiWearDeviceState** | `name: string`<br />`addr: string`<br />`authkey: string`<br />`bleservice: MiWearBleCharaUuid`<br />`max_frame_size: number`<br />`sec_keys?: SecurityKeys \| null`<br />`network_mtu: number`<br />`codename: string` | Device runtime state and session context |

## API

### getDeviceList

- **Signature**: `getDeviceList(): MiWearDeviceInfo[]`
- **Description**: Returns the list of currently paired devices.

### getDeviceState

- **Signature**: `getDeviceState(addr: string): MiWearDeviceState`
- **Parameters**
  - `addr: string` – Target device MAC address
- **Returns**: The complete state object for the device.

### modifyDeviceState

- **Signature**: `modifyDeviceState(addr: string, state: MiWearDeviceState): void`
- **Description**: Replaces the entire device state (overwrites the previous state; high-risk operation).

### disconnectDevice

- **Signature**: `disconnectDevice(): Promise<void>`
- **Description**: Actively disconnects from the current device.

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

// Get the device list
const devices = AstroBox.device.getDeviceList();
devices.forEach(d => console.log(`${d.name} @ ${d.addr}`));

// Read and modify device state
const st = AstroBox.device.getDeviceState(devices[0].addr);
st.max_frame_size = 1024;
AstroBox.device.modifyDeviceState(st.addr, st);

// Disconnect
await AstroBox.device.disconnectDevice();
```

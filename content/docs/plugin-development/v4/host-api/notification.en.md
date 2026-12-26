---
title: Device Notifications & Live Activities
---

`astrobox:psys-host-v4/notification`, **available since Level 4**.

Sends notifications to a connected wearable device, or sends and updates Live Activities (Super Island) via Xiaomi protocol's `NotifyData.focus` / `focus_v2`. This is not a local OS notification on the phone/desktop, nor is it iOS ActivityKit.

## Permissions

Add `notification` to `permissions` in your manifest. The first call prompts the user for authorization, which can be revoked in plugin permission settings. Both sending and removing check this permission.

## Interfaces

```wit
send: async func(addr: string, message: message) -> result<_, string>;
remove: async func(addr: string, id: u32) -> result<_, string>;
```

`message` fields:

| Field | Type | Meaning |
|---|---|---|
| `id` | `u32` | Plugin-assigned notification ID; use the same ID to update or remove |
| `app-name` | `string` | Display name of the notification source |
| `title` | `string` | Title |
| `sub-title` | `string` | Subtitle; empty string if none |
| `body` | `string` | Body text |
| `timestamp-ms` | `option<u64>` | Unix timestamp in milliseconds; uses host current time if omitted |
| `live-activity` | `option<live-activity>` | Sends a standard notification if omitted; otherwise chooses `focus` or `focus-v2` |

JavaScript example for a standard notification:

```js
import { send, remove } from 'astrobox:psys-host-v4/notification';

await send(deviceAddr, {
  id: 1,
  appName: 'Task Reminder',
  title: 'Task Completed',
  subTitle: '',
  body: 'Results are ready to view.',
  timestampMs: undefined,
  liveActivity: undefined,
});

// Remove the notification just sent by this plugin.
await remove(deviceAddr, 1);
```

## Live Activities

`live-activity` is a variant, represented in JS as `{ tag: 'focus', val: {...} }` or `{ tag: 'focus-v2', val: {...} }`.

- `focus` includes `style`, `title`, `content`, `desc`, and optional `progress`, `updatable`, and `sequence`.
- `focus-v2` includes `scene`, `ticker`, `basic-info`, and optional `hint-info`, `progress`, `updatable`, and `sequence`.
- `text` is `{ chars: string, color: option<list<u8>> }`.
- `progress` is `{ section-count: u32, progress: u32, color: option<list<u8>> }`.
- `info` includes required `title: text`, plus optional `sub-title`, `content`, `sub-content`, `special-title` (all `text`), and `special-title-bg: list<u8>`.

To update, keep `id` unchanged, set `updatable: true` with an incremented `sequence`, and call `send` again. Use `remove` to end it. A single message cannot carry both versions of Live Activity at once.

`style`, `scene`, progress values, and color bytes are raw protocol values; the current proto does not provide enums or color encoding specifications guaranteed to work across all models. Use values verified on your target device and do not treat arbitrary numbers as universal styles.

## Behavior & Limits

- Currently implements the **Xiaomi notification protocol**. Other device protocols explicitly return an unsupported error rather than falsely reporting success.
- The device must exist in the currently connected ECS instance and be authenticated.
- The host derives the protocol notification identifier from the plugin identity and `id`; plugins cannot specify another app's package name, notification key, or uid. Reloading the same plugin still allows updating/removing with the same `id`, while changing the plugin name changes the namespace.
- `send` is also used to update standard notifications. Final update and display behavior is determined by the device firmware.
- Returning success only means the notification was **added to the transport queue**; this interface does not wait for device display confirmation.
- Maximum serialized notification packet size is 16 KiB.
- Notification tap or quick-reply callbacks are not currently provided, so `support-open` and `support-reply` are always disabled.
- Display appearance, styling, and firmware compatibility of Live Activities must still be verified on physical hardware. Do not assume all Xiaomi devices support Super Island.

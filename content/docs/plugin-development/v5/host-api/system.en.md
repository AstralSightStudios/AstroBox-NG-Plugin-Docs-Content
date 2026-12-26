---
title: "System, Files & Notifications"
description: Read host environment and account profile data, handle clipboard, dialogs, file picking and export, and send notifications to connected devices.
---

The examples below use JavaScript backend method names. Python uses the corresponding snake_case names, and Rust components import from `astrobox::psys_host_v4`. Methods requiring authorization should only be called when the corresponding feature is actively used.

## System Info & UI Language

| Method | Returned Value |
| --- | --- |
| `host.os.platform()`, `host.os.version()` | Operating system name and version |
| `host.os.arch()`, `host.os.hostname()` | Host architecture and hostname |
| `host.os.locale()` | System locale and language settings |
| `host.os.astroboxLanguage()` | Current language used by AstroBox |
| `host.os.appearance()` | Currently active appearance; for continuous theme tracking on web pages, use [appearance events](/en/docs/plugin-development/v5/appearance) |
| `host.os.timezoneOffsetMinutes()` | Local time offset from UTC in minutes |
| `host.os.deviceId()` | Identifier for the current AstroBox installation; requires `os.device-id` |

The installation ID may change if app data is cleared. To identify a connected band, use `addr` returned by the [device APIs](/en/docs/plugin-development/v5/host-api/device). `host.i18n.loadJson(content)` accepts language resource JSON text sent to the host. DOM text in the plugin's web page is rendered by the web page itself, so you can return `astroboxLanguage()` in your initialization request and choose bundled copy accordingly.

## Account Profile

After declaring `account.profile`, call `host.account.getCurrent()`. It returns `null` when no account is signed in, and fails if authorization is denied. When signed in, the returned profile includes `id`, `name`, `username`, `avatar`, `source`, and `bindings`.

Each binding's `status` may be `"linked"`, `"unlinked"`, or `"unavailable"`. Allow retrying later when queries are temporarily unavailable. Optional fields such as `username` and `avatar` may be empty. If the UI only displays a nickname, return only the nickname from the backend.

## Clipboard & Dialogs

`host.clipboard.readText()` requires `clipboard.read`, and `host.clipboard.writeText(text)` requires `clipboard.write`. For example, a "Copy All" button only needs write permission.

```js
export function onWebRequest(method, payload, host) {
  if (method !== "copy.summary" || typeof payload !== "string") {
    throw new Error("Invalid clipboard content");
  }
  host.clipboard.writeText(payload);
  return { copied: true };
}
```

`host.dialog.showDialog(type, style, info)` returns an object containing `clickedBtnId` and `inputResult`. In current implementations, `website` supports `"alert"` and `"input"`, while `system` supports `"alert"`. Check which button the user clicked before reading the input.

```js
function askName(host) {
  const result = host.dialog.showDialog("input", "website", {
    title: "Resource Package Name",
    content: "Please enter a name",
    buttons: [
      { id: "cancel", primary: false, content: "Cancel" },
      { id: "save", primary: true, content: "Save" }
    ]
  });
  return result.clickedBtnId === "save" ? result.inputResult.trim() : null;
}
```

## Picking & Exporting Files

File selection is presented via the host's native system UI. The first argument to `pickFile` controls whether to read the file and whether to copy it into a plugin directory; the second configures filters. It currently returns a single `{ name, data }` record—even when multi-select is enabled, only the first item is returned. When the user cancels, `name` is empty; an empty file has a non-empty `name` with zero-length `data`.

```js
function pickText(host) {
  const file = host.dialog.pickFile(
    { read: true, copyTo: null },
    { multiple: false, extensions: ["txt"], defaultDirectory: "", defaultFileName: "" }
  );
  if (!file.name) return null;
  return { name: file.name, size: file.data.byteLength };
}
```

Exporting files consists of three phases: start, write chunks, and finish. If an error occurs while writing after starting, call `saveFileAbort` to release the session. `sessionId` is a `u64`, so keep it in the backend rather than sending it to the web page where precision could be lost.

```js
function exportData(host, bytes) {
  const session = host.dialog.saveFileStart({
    multiple: false,
    extensions: ["bin"],
    defaultDirectory: "",
    defaultFileName: "export.bin"
  });
  try {
    for (let offset = 0; offset < bytes.length; offset += 65536) {
      host.dialog.saveFileWriteChunk(session.sessionId, bytes.subarray(offset, offset + 65536));
    }
    host.dialog.saveFileFinish(session.sessionId);
    return session.name;
  } catch (error) {
    host.dialog.saveFileAbort(session.sessionId);
    throw error;
  }
}
```

Users may spend significant time choosing a file. When triggered from a web page, keep the [backend response timeout](/en/docs/plugin-development/v5/web) in mind. Internal plugin files that need long-term persistence can use [persistent directories](/en/docs/plugin-development/v5/storage) directly.

## Device Notifications

Sending notifications to a connected device requires the `notification` permission. Below, `addr` comes from the user-selected device. `timestampMs: null` uses the host's current time, and `liveActivity: null` sends a standard notification.

```js
function notifyComplete(host, addr) {
  host.notification.send(addr, {
    id: 42,
    appName: "Device Assistant",
    title: "Sync Complete",
    subTitle: "",
    body: "All resources have been sent",
    timestampMs: null,
    liveActivity: null
  });
}
```

Use `host.notification.remove(addr, 42)` to remove the notification. Assign distinct IDs to different notifications within the same plugin. To display live progress updates, see the [notifications and live activity data structure](/en/docs/plugin-development/v4/host-api/notification).

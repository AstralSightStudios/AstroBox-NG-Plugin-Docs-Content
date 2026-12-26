---
title: Migrating from V2, V3, or V4
description: Keep your backend logic while migrating legacy rendering, interactions, and cards to a web UI, and update the manifest, component bindings, messaging, and persistence.
---

Before migrating, list your legacy plugin's entry points, rendering callbacks, device listeners, file locations, and minimum host requirements. It is best to migrate one verifiable feature first—such as "View Connected Devices"—and move the remaining pages and long-running tasks once that works end-to-end.

## 1. Decide What to Keep

| Legacy Plugin Approach | V5 Equivalent |
| --- | --- |
| Rust component handling device protocols and logic | Keep the business logic modules, update WIT and its bindings, and implement `astrobox:psys-web-v5/backend` |
| `lifecycle.on-load` | `backend.on-load` returns `result<_, string>`, explaining the reason if initialization fails |
| Return string from `event.on-event` or `event-v3.on-event` | `backend.on-event` has no return value. Web requests return results in `on-web-request`, and provider actions use dedicated callbacks |
| `on-ui-render`, `ui`, or `ui-v3` element trees | Point `web_entry` to a single-file web page and render the DOM in the web UI |
| `on-ui-event` dispatching control IDs | Listen to DOM events in the web page and call `web.request` by business method name |
| Backend actively requesting a re-render | Emit state changes via `host.emit`, and let the web page update the relevant region or re-query |
| `register-card` and `on-card-render` | V5 has no legacy host card interface. Move card content into the plugin's web page; users relying on legacy cards can continue using older packages |
| `astrobox:psys-host/register` or V4 `register` | Use `astrobox:psys-web-v5/register` to retain transport, interconnect, deep link, and provider registration |
| Legacy raw sockets | Switch components to [WASI 0.3 Sockets](/en/docs/plugin-development/v5/host-api/network) and verify permissions one by one |
| Saving user settings in the install directory | Plan data migration before updating, and use [key-value storage or mounted directories](/en/docs/plugin-development/v5/storage) |

V5 continues to support JavaScript and Python. Components that bundle their own interpreter must regenerate exports for V5. If switching to a built-in script runtime, update the entry point to [script callbacks](/en/docs/plugin-development/v5/scripts) and verify that your dependencies run under QuickJS-ng or the built-in CPython.

## 2. Update Component Interfaces and Manifest

1. Obtain the WIT files matching your target host and select `psys-world-v5`. Compose additional capabilities you still use—such as storage, HTTP servers, or resource installation—via [world composition](/en/docs/plugin-development/v5/host-api).
2. Migrate shared device, queue, and related calls to the corresponding interfaces under `astrobox:psys-host-v4`. Check every function signature: V2/3 `future<T>`, V5 component `async func`, and script host methods have different calling conventions. Synchronous `timer`, `emit`, and key-value storage are called directly.
3. Set numeric `api_level: 5` in your [manifest](/en/docs/plugin-development/v5/manifest), and choose `runtime`, `entry`, and the matching `wasi_version`. Declare `web_entry` if your plugin has a UI. List extra script modules individually in `additional_files`.
4. Preserve the exact spelling and casing of your existing `id`. If an older plugin without an `id` needs to be renamed, first ship a release that keeps the old name and adds `id`, verify that upgraded settings can still be read back, and only then change the display name.

## 3. Replace One-Shot Re-renders with Data Requests

Suppose the legacy page only had a "Refresh Devices" button and a device list. Turn "query current state" into a repeatable request method, and have device events simply notify the web page that the list is stale. The backend below requires the `device` permission.

```js
export function onWebRequest(method, payload, host) {
  if (method !== "devices.list") throw new Error("Unknown method");
  return host.device.getConnectedDeviceList();
}

export function onEvent(kind, payload, host) {
  if (kind === "device-action") host.emit("devices.changed", null);
}
```

In your web page, provide `<button id="refresh">Refresh Devices</button>` and `<ul id="devices"></ul>`. Pass in the [shared client](/en/docs/plugin-development/v5/web), subscribe to events, and load immediately. Use an incrementing revision counter so an earlier request arriving late cannot overwrite newer results.

```js
export function mountDevices(web) {
  const list = document.getElementById("devices");
  const button = document.getElementById("refresh");
  let revision = 0;

  async function refresh() {
    const current = ++revision;
    try {
      const devices = await web.request("devices.list");
      if (current !== revision) return;
      list.replaceChildren();
      const names = devices.map(item => item.name);
      if (!names.length) names.push("No online devices. Please check connection and permissions.");
      for (const name of names) {
        const item = document.createElement("li");
        item.textContent = name;
        list.append(item);
      }
    } catch (error) {
      if (current === revision) list.textContent = error.message;
    }
  }

  const off = web.on("devices.changed", refresh);
  button.addEventListener("click", refresh);
  refresh();
  return () => {
    ++revision;
    off();
    button.removeEventListener("click", refresh);
  };
}
```

Call the cleanup function returned by `mountDevices` when the page unloads. To add sending and listening for quick app messages, continue reading [Device & Band Communication](/en/docs/plugin-development/v5/host-api/device).

## 4. Pre-Release Checklist

- Import the new package into the target host and test initial load, manual refresh, denied permissions, and device disconnection. Legacy UI render callbacks should no longer act as initialization entry points.
- Close and reopen the web page, and confirm state is restored via requests. Navigate to a detail page and back, and verify the shared client can still send messages.
- Test first-paint rendering, live theme switching, window resizing, and [safe areas](/en/docs/plugin-development/v5/appearance) when the OS and AstroBox appearances are opposite.
- Run an upgrade test over existing data. Ensure defaults only fill genuinely missing settings, and confirm caches can be regenerated after deletion. Keep a working legacy package available when testing older hosts.

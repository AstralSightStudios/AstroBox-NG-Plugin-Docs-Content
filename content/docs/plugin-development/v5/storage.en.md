---
title: Persistent Storage
description: Read and write plugin settings in a V5 web UI, store files in /data, and place regenerable content in /cache.
---

Plugin updates replace the installation directory. Settings and files that need to persist across versions should be written by the plugin backend into host-managed storage. Each time the web page opens, it reads current values from the backend and updates the UI after saving succeeds.

> Supported since AstroBox 2.3.0. Rust components can import `astrobox:psys-host/storage` for key-value storage. Built-in JavaScript and Python backends can explicitly enable file directories, as shown in the script example below.

## Where Data Lives

| Content | Location | After Plugin Update |
| --- | --- | --- |
| Reminder toggle, theme, last selected device | `storage` key-value store | Preserved |
| User-imported files, offline records | `/data` | Preserved |
| Thumbnails, re-downloadable assets | `/cache` | May be cleared; handle missing files on read |
| Web pages, icons, bundled default configs | `.` (install dir) for components, or `/plugin` for scripts | Replaced by the new version |

Each plugin has an isolated storage space. Because the web page runs in a sandbox and cannot directly access the backend's WASI directories, data that must survive updates should be saved via the plugin backend rather than relying on `localStorage` in the web page.

## Saving a Reminder Toggle

The example below stores a boolean under `reminders.enabled`. It defaults to enabled on first launch and reflects the saved value thereafter. If reading fails, return an error to the page rather than overwriting existing settings with a default.

### Adding the Storage Interface

In the WIT directory of the [Rust template](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Rust), add `reminders.wit` to pull in both the V5 backend interface and the storage interface.

```wit
package astrobox:main;

world reminders-plugin {
    include psys-world-v5;
    include psys-storage;
}
```

If you are using the [component quickstart example](/en/docs/plugin-development/v5/component), change the `world` in `wit_bindgen::generate!` to `"reminders-plugin"`. If the template generates bindings in `build.rs`, update it to `reminders-plugin` there. Keep the existing `on_load` and `on_event` implementations. The storage interface lives at `astrobox::psys_host::storage` and is called without `.await`.

### Reading and Writing Settings in the Backend

Implement `on_web_request` inside `impl Guest` in `src/lib.rs`. `reminders.get` and `reminders.set` are custom request names defined by this plugin. The web page only passes the toggle value; the storage key is determined by the backend.

```rust
async fn on_web_request(method: String, payload: String) -> Result<String, String> {
    use astrobox::psys_host::storage;

    const KEY: &str = "reminders.enabled";

    match method.as_str() {
        "reminders.get" => match storage::get(KEY)? {
            None => Ok("true".into()),
            Some(value) if matches!(value.as_str(), "true" | "false") => Ok(value),
            Some(_) => Err("Invalid saved reminder setting format".into()),
        },
        "reminders.set" => {
            if !matches!(payload.as_str(), "true" | "false") {
                return Err("Reminder toggle must be a boolean".into());
            }
            storage::set(KEY, &payload)?;
            Ok(payload)
        }
        _ => Err("Unknown request".into()),
    }
}
```

### Reading and Saving in the Web Page

`web.request` from the [Web SDK](/en/docs/plugin-development/v5/web) serializes request arguments as JSON text and parses the backend's returned JSON text into a JavaScript value. Pass the boolean `false` directly when saving the toggle; passing the string `"false"` will be rejected by the backend.

```html
<label>
  <input id="reminders" type="checkbox" disabled />
  Enable reminders
</label>
<output id="status" aria-live="polite"></output>

<script type="module">
  import { connectAstroboxWeb } from "@astrobox/plugin-v5/web";

  const web = connectAstroboxWeb();
  const toggle = document.querySelector("#reminders");
  const status = document.querySelector("#status");

  async function load() {
    toggle.disabled = true;
    try {
      toggle.checked = await web.request("reminders.get");
      toggle.disabled = false;
      status.textContent = "";
    } catch (error) {
      status.textContent = error.message;
    }
  }

  toggle.addEventListener("change", async () => {
    toggle.disabled = true;
    try {
      toggle.checked = await web.request("reminders.set", toggle.checked);
      status.textContent = "Saved";
      toggle.disabled = false;
    } catch (error) {
      await load();
      status.textContent = error.message;
    }
  });

  window.addEventListener("pagehide", () => web.close(), { once: true });
  load();
</script>
```

If your project already has a shared `web` client, reuse that instance and manage closing the connection from your web entry point.

## Key-Value Interface

Keys are strings, and values must be valid JSON text. Objects, arrays, numbers, booleans, strings, and `null` can all be stored. To save the string `dark`, the JSON text passed to `set` must include double quotes—for example, `r#""dark""#` in Rust.

| Method | Behavior on Success |
| --- | --- |
| `get(key)` | Returns optional JSON text. Missing keys return `none`; a saved JSON null returns `some("null")` |
| `set(key, value)` | Creates or overwrites a key |
| `has(key)` | Returns whether the key exists; keys whose value is `null` also return `true` |
| `keys()` | Returns all keys for the current plugin |
| `remove(key)` | Deletes a key; succeeds even if the key does not exist |
| `clear()` | Clears all keys for the current plugin while preserving files in `/data` and `/cache` |

Measured in UTF-8 bytes, a single key may be up to **256 bytes**, and a single value up to **128 KiB**. Each plugin's key-value file is capped at **1 MiB**, including key names, escape characters, and JSON structural overhead. Writing invalid JSON or exceeding the quota causes `set` to return an error while leaving the previous value unchanged.

## Storing Files and Cache

Both components and built-in scripts can use host-mounted directories. If you only need file storage, add the following fields to `manifest.json` without importing the key-value interface:

```json
{
  "id": "org.example.reminders",
  "storage_dirs": true
}
```

| `storage_dirs` | Mount Condition for `/data` and `/cache` |
| --- | --- |
| Omitted | Mounted when the final compiled component actually imports `astrobox:psys-host/storage`. Not mounted by default for built-in scripts |
| `true` | Always mounted |
| `false` | Disables directory mounting while still allowing an imported key-value interface to be used |

Use explicit paths to separate user files from cache data. For example, store raw ringtones in `/data` and regenerable waveform previews in `/cache`.

```rust
use std::fs;

fn save_ringtone(audio: &[u8], waveform: &[u8]) -> std::io::Result<()> {
    fs::create_dir_all("/data/ringtones")?;
    fs::write("/data/ringtones/custom.wav", audio)?;
    fs::write("/cache/waveform.bin", waveform)
}
```

> When mounted, some WASI standard libraries also resolve `./data/` and `./cache/` to the corresponding mounted directories. Bundled assets can be placed under `./assets/`. If an existing plugin relies on directories with those names inside its install directory, set `"storage_dirs": false`.

### Saving Settings in a Script Backend

The `host` object for built-in scripts is generated from `psys-world-v5` and does not include the `host.storage` key-value interface by default. After setting `"storage_dirs": true` in the manifest, you can persist data directly with files. The Python entry below uses the same request names as the reminder toggle web page above.

```python
import json
import os

PATH = "/data/reminders.json"


def on_web_request(method, payload, host):
    if method == "reminders.get":
        try:
            with open(PATH, "r", encoding="utf-8") as stream:
                value = json.load(stream)
        except FileNotFoundError:
            if not os.path.isdir("/data"):
                raise RuntimeError("Please check storage_dirs and the host version")
            return True
        if type(value) is not bool:
            raise ValueError("Invalid saved reminder setting format")
        return value

    if method == "reminders.set":
        if type(payload) is not bool:
            raise ValueError("Reminder toggle must be a boolean")
        with open(PATH + ".tmp", "w", encoding="utf-8") as stream:
            json.dump(payload, stream)
        os.replace(PATH + ".tmp", PATH)
        return payload

    raise ValueError("Unknown request")
```

JavaScript backends can read files using QuickJS's `qjs:std` module, such as `std.loadFile("/plugin/assets/defaults.json")`. Import it via `import * as std from "qjs:std"` and list the default config in `additional_files`. Write script outputs to `/data` or `/cache`. Fall back to default values only when the file genuinely does not exist; report parse failures as errors.

## Updates, Cleanup, and Uninstallation

A plugin's `id` identifies the same plugin across versions. Use a stable identifier such as `org.example.reminders`, up to 128 ASCII characters long, segmented by dots, where each non-empty segment contains only ASCII letters, digits, underscores, and hyphens.

- Plugins with a registered `id` may change their display name; keep the original `id` (including casing) when updating.
- Legacy plugins without an `id` are matched by name. To rename one, first publish a version with the old name unchanged that adds `id`, and rename it in a subsequent release. Historical files in the installation directory are not migrated automatically into the new storage.
- During an update or reinstallation, if existing data or cache is present and the host cannot verify that the package comes from the same source as the prior version, user confirmation is required before access is granted.

| User Action | Key-Value & `/data` | `/cache` |
| --- | --- | --- |
| Clear cache | Preserved | Deleted |
| Clear plugin data | Deleted | Deleted |
| Uninstall with "Keep persistent data" checked | Preserved | Deleted |
| Default uninstall | Deleted | Deleted |

Cleanup actions restart any running plugin. Uninstallation always deletes the installation directory.

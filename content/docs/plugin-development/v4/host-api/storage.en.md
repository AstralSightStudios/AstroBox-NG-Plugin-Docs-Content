---
title: Persistent Storage
description: Save settings in API Level 4 plugins using Rust, JavaScript, or Python, and manage persistent files and caches with WASI.
---

Plugin updates replace the installation directory. Settings and files that must persist across updates should be written to the plugin's own key-value storage and the `/data` directory, respectively.

| Content | Storage Location | Handling on Read |
| --- | --- | --- |
| Reminder toggle, theme, last selected device | `storage` key-value store | Use default value when the key does not exist |
| User-imported ringtones, offline records | `/data` | Create subdirectories on demand; handle file read/write errors |
| Thumbnails, re-downloadable packages | `/cache` | Regenerate or re-download when cache is missing |
| Bundled icons, built-in ringtones | Installation directory `.` | Read assets bundled with the new version after an update |

> Persistent storage is an optional host capability. When using the key-value interface, your WIT must include `psys-storage`, and the host must provide `astrobox:psys-host/storage`. Older hosts that only support API Level 4 may lack this interface and will fail to load a component that imports it.

## Enabling Key-Value Storage

Create `wit/reminders.wit` in your project directory to combine the storage interface with your existing plugin world.

```wit
package astrobox:main;

world reminders-v4 {
    include psys-world-v4;
    include psys-storage;
}
```

Change the target world used for binding generation and component builds to `reminders-v4`, while keeping your existing lifecycle and event implementations. Plugins already using an extended world can replace `psys-world-v4` above with their current world—for example, `psys-world-v4-http` as used by [HTTP Server](./http-server).

The storage interface is shared across multiple API Levels and is imported as **`astrobox:psys-host/storage`**. All six methods are synchronous `func`s, so they can also be called directly inside async callbacks without `await`. Reading from or writing to the plugin's own storage does not require adding entries to `permissions`.

## Saving a Reminder Toggle

All examples below use `reminders.enabled` to store a JSON boolean. The setting is read when the UI opens, and the new value is written when the user toggles the switch. It defaults to enabled only when the key does not exist; a saved `false` stays disabled.

### Rust

Select the new world in your existing `wit_bindgen::generate!` macro. Both reads and writes return a `Result`, allowing callers to handle read and save failures separately.

```rust
wit_bindgen::generate!({
    path: "wit",
    world: "reminders-v4",
    generate_all,
});

use crate::astrobox::psys_host::storage;

const KEY: &str = "reminders.enabled";

fn load_reminders() -> Result<bool, String> {
    match storage::get(KEY)?.as_deref() {
        None => Ok(true),
        Some("true") => Ok(true),
        Some("false") => Ok(false),
        Some(_) => Err("Reminder setting must be a boolean".into()),
    }
}

fn save_reminders(enabled: bool) -> Result<(), String> {
    storage::set(KEY, if enabled { "true" } else { "false" })
}
```

### JavaScript

[JavaScript components](../getstarted/javascript) import storage methods via the WIT module. The text returned by `get` must be parsed—using the string `"false"` directly in a conditional evaluates to truthy.

```js
import { get, set } from "astrobox:psys-host/storage";

const key = "reminders.enabled";

export function loadReminders() {
  const raw = get(key);
  if (raw === undefined) return true;
  const value = JSON.parse(raw);
  if (typeof value !== "boolean") throw new TypeError("Reminder setting must be a boolean");
  return value;
}

export function saveReminders(enabled) {
  if (typeof enabled !== "boolean") throw new TypeError("Reminder setting must be a boolean");
  set(key, JSON.stringify(enabled));
}
```

### Python

When using `componentize-py` for [Python components](../getstarted/python), set the `-w` argument to `reminders-v4` and import `storage` at the top level of your entry module.

```python
import json
from wit_world.imports import storage

KEY = "reminders.enabled"

def load_reminders() -> bool:
    raw = storage.get(KEY)
    if raw is None:
        return True
    value = json.loads(raw)
    if not isinstance(value, bool):
        raise ValueError("Reminder setting must be a boolean")
    return value

def save_reminders(enabled: bool) -> None:
    storage.set(KEY, json.dumps(enabled))
```

## Key-Value Interface

Keys are strings and values are valid JSON text. When storing a string, include JSON double quotes—for example, `storage::set("theme", r#""dark""#)?` in Rust. Objects and arrays are likewise read and written as JSON text.

| Method | Behavior on Success |
| --- | --- |
| `get(key)` | Returns optional JSON text. Returns `none` if the key does not exist, or `some("null")` if a JSON `null` was saved |
| `set(key, value)` | Creates or overwrites the specified key |
| `has(key)` | Checks whether the key exists; still returns `true` when the value is `null` |
| `keys()` | Lists all keys for the current plugin |
| `remove(key)` | Deletes the specified key; also succeeds if the key does not exist |
| `clear()` | Clears all key-value entries for the current plugin while preserving files in `/data` and `/cache` |

Measured in UTF-8 bytes, a single key can be at most **256 bytes** and a single value at most **128 KiB**. Each plugin's key-value file is capped at **1 MiB**, including key names, escape characters, and JSON structure. If the JSON is invalid or the quota is exceeded, the write fails and the previous value remains unchanged.

For example, to restore the default reminder toggle setting, simply call `remove("reminders.enabled")`. The next read will fall back to the default value, while other settings remain unaffected.

## Files and Cache

Plugins that only use file storage can add the following field directly in [manifest.json](/en/docs/plugin-development/v2/general/manifest) while keeping their existing world.

```json
{
  "storage_dirs": true
}
```

| `storage_dirs` | WASI Directories |
| --- | --- |
| Omitted | Mounts `/data` and `/cache` when the compiled component actually imports `astrobox:psys-host/storage` |
| `true` | Always mounts both directories |
| `false` | Disables mounting both directories; the imported key-value interface can still be called |

For example, user-selected ringtones can be saved under `/data/ringtones/`. When reading, only fall back to the bundled ringtone if the file is missing; propagate all other errors as-is.

```rust
use std::{fs, io};

fn save_ringtone(audio: &[u8]) -> io::Result<()> {
    fs::create_dir_all("/data/ringtones")?;
    fs::write("/data/ringtones/custom.wav", audio)
}

fn load_ringtone() -> io::Result<Vec<u8>> {
    match fs::read("/data/ringtones/custom.wav") {
        Err(e) if e.kind() == io::ErrorKind::NotFound => fs::read("./assets/default.wav"),
        result => result,
    }
}
```

- When using `dialog.pick-file`, `copy-to` can point directly to `/data/ringtones/custom.wav`.
- The `file` source in the [install queue](./queue) moves the file. If you need to keep the original, write a copy to `/cache` first and pass the copy's path to the queue.
- When mounting is enabled, some WASI standard libraries resolve `./data/` and `./cache/` to the mounted directories. Bundled assets can be placed in `./assets/`. Plugins that still need to access directories with those names inside the installation directory can set `"storage_dirs": false`.

## Updates and Cleanup

When upgrading from [Level 2 or 3](/en/docs/plugin-development/v2/host-api/storage) to Level 4, existing key-value entries and `/data` files are preserved as long as the host identifies it as the same plugin. Continue using the same key names and data types to keep reading them. Legacy files inside the installation directory are not automatically migrated into the new storage.

When renaming a plugin, keep the original `id`, including its letter casing. Plugins that do not yet declare an `id` should first release a version under the original name with a fixed `id`, and then rename in a subsequent version. If data or cache already exists and the host cannot verify that the installation source matches the original version, it will prompt the user for authorization during update or reinstallation.

| User Action | Key-Value Store and `/data` | `/cache` |
| --- | --- | --- |
| Clear cache | Preserved | Deleted |
| Clear plugin data | Deleted | Deleted |
| Uninstall with "Keep persistent data" checked | Preserved | Deleted |
| Default uninstall | Deleted | Deleted |

Cleanup operations restart a running plugin. The installation directory is always deleted on uninstall.

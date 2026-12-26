---
title: Persistent Storage
description: API Level 2 and 3 plugins use the Storage interface to save settings and manage persistent files and caches via WASI directories.
---

Both API Level 2 and 3 plugins can use isolated storage provided by the host. Updating a plugin replaces its installation directory, so settings and files that need to survive updates should be written to `storage` or `/data`.

| Content | Location | Example |
| --- | --- | --- |
| Small settings and state | `astrobox:psys-host/storage` | Display mode, last selected device |
| Files to keep | `/data` | User-imported images, exported records |
| Re-fetchable files | `/cache` | Downloaded covers, temporary install packages |
| Release-bundled assets | Install directory `.` | Default config, icons |

## Enabling Key-Value Storage

Use [WIT files](../general/wit-files) that include `psys-storage`. Create `settings.wit` alongside `wit/main.wit` and pick the definition matching your plugin's API Level.

### API Level 2

```wit
package astrobox:main;

world settings-plugin {
    include psys-world-v2;
    include psys-storage;
}
```

Level 2 projects that use `psys-world` can also keep their existing world name and write the first `include` line as `include psys-world;`.

### API Level 3

```wit
package astrobox:main;

world settings-plugin {
    include psys-world-v3;
    include psys-storage;
}
```

Keeping `psys-world-v3` lets you continue using the Level 3 UI event interfaces.

### Rust Example

Change the `world` in `wit_bindgen::generate!` to `settings-plugin` while keeping your plugin's lifecycle and event exports. The example below saves a reminder toggle: reminders default to enabled only when the key does not exist yet, and a saved `false` value persists across updates.

```rust
wit_bindgen::generate!({
    path: "wit",
    world: "settings-plugin",
    generate_all,
});

use crate::astrobox::psys_host::storage;

const REMINDERS: &str = "reminders.enabled";

pub fn set_reminders(enabled: bool) -> Result<(), String> {
    storage::set(REMINDERS, if enabled { "true" } else { "false" })
}

pub fn reminders_enabled() -> Result<bool, String> {
    match storage::get(REMINDERS)?.as_deref() {
        None => Ok(true),
        Some("true") => Ok(true),
        Some("false") => Ok(false),
        Some(_) => Err("reminder toggle must be a boolean".into()),
    }
}

pub fn reset_reminders() -> Result<(), String> {
    storage::remove(REMINDERS)
}
```

Functions in `storage` return synchronously and do not require `.await`. Key-value storage does not need any entry in `permissions`.

## Interface and Quotas

| Function | Behavior on Success |
| --- | --- |
| `get(key)` | Returns the saved JSON text, or `none` if the key does not exist |
| `set(key, value)` | Inserts or overwrites a key; the value must be valid JSON text |
| `has(key)` | Returns whether the key exists (a key whose value is JSON `null` still counts as existing) |
| `keys()` | Returns all key names of the current plugin |
| `remove(key)` | Deletes a key; succeeds even if the key does not exist |
| `clear()` | Clears all keys and values for the current plugin while keeping files and cache |

String values must include JSON quotes when written. For example, `storage::set("theme", r#""dark""#)?` in Rust stores the string `dark`. After writing `"null"`, `get` returns `Ok(Some("null".to_owned()))`; after removing the key, it returns `Ok(None)`.

- Key names may be up to **256 UTF-8 bytes**.
- Each value's JSON text may be up to **128 KiB**.
- Each plugin's key-value file may be up to **1 MiB**, including key names, escape characters, and JSON structural overhead.

On malformed JSON, quota exceeded, or I/O failure, the interface returns an error string. On read failure, preserve the existing data and avoid writing default values back over it.

## Using File Storage Only

If you only need to store files without importing `storage`, add the following field to [manifest.json](../general/manifest):

```json
{
  "storage_dirs": true
}
```

```rust
use std::fs;
use std::io;

pub fn save_cover(bytes: &[u8]) -> io::Result<()> {
    fs::create_dir_all("/data/covers")?;
    fs::write("/data/covers/current.png", bytes)
}
```

`/data` and `/cache` are WASI paths inside the plugin. The cache may be cleared at any time, so your code should handle missing files when reading from `/cache`.

| `storage_dirs` | Mount Behavior |
| --- | --- |
| Omitted | Mounts both directories only when the compiled component actually imports `astrobox:psys-host/storage` |
| `true` | Always mounts both directories |
| `false` | Disables mounting both directories; imported key-value APIs remain available |

> When mounted, Rust's WASI standard library may also resolve `./data/` and `./cache/` to the mounted directories. Older plugins that need to continue reading same-named directories inside the installation package alongside key-value storage can set `"storage_dirs": false`.

## Updates, Clearing, and Uninstallation

- **Updating a plugin** preserves key-value entries and persistent files. Legacy files in the installation directory are not automatically migrated into `/data`. If you need to rename a plugin, first publish a release under the old name with a fixed [`id`](../general/manifest), then continue using that same `id` in the renamed release.
- **Clearing cache** deletes only contents inside `/cache`. Clicking **Clear Plugin Data** on the plugin detail page deletes key-value entries, `/data` files, and the cache together. If the plugin is running when cleared, it will be restarted.
- **Uninstalling a plugin** removes the installation directory, key-value entries, persistent files, and cache by default. If "Keep persistent data" is checked, key-value entries and `/data` files are preserved while `/cache` is still deleted.

## Host Compatibility

Older AstroBox versions that support API Level 2 or 3 may not yet provide the storage interface. If a component imports `astrobox:psys-host/storage`, a host lacking that interface will fail to instantiate the component. If you need to support those hosts, ship a compatible build that does not import this interface or rely on the new directory mounts.

When upgrading to API Level 4, you can continue using the same key names and file paths; see [Level 4 Persistent Storage](/en/docs/plugin-development/v4/host-api/storage).

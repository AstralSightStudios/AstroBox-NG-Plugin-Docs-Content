---
title: Manifest File
---

## What Is a Manifest File

The **Manifest file** is the **core descriptor** of an AstroBox plugin. It declares the plugin's basic metadata, loading configuration, runtime environment requirements, and required permissions.

When AstroBox loads a plugin, it parses the Manifest file first and uses its configuration to determine:

- How the plugin is identified and displayed
- The plugin's entry point file
- Which WASI / AstroBox API capabilities the plugin can access

If the Manifest file is missing or malformed, the plugin cannot be loaded.

---

## Manifest Schema Definition (Rust)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PluginManifest {
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub id: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub storage_dirs: Option<bool>,
    pub name: String,             // Plugin name
    pub icon: String,             // Plugin icon (path)
    pub version: String,          // Plugin version
    pub description: String,      // Plugin description
    pub author: String,           // Plugin author
    pub website: String,          // Plugin website (e.g. GitHub repo URL)
    pub entry: String,            // Plugin entry wasm file
    pub wasi_version: u32,        // WASI interface version
    pub api_level: u32,           // Plugin API level
    pub permissions: Vec<String>, // Plugin permission list
    #[serde(default)]
    pub additional_files: Vec<String>, // Additional files required by the plugin
}
```

---

## Field Reference

| Field | Type | Required | Description |
|------|----|--------|----|
| id | String | No | Persistent plugin identifier across versions |
| storage_dirs | bool | No | Controls mounting of WASI `/data` and `/cache` directories |
| name | String | Yes | Plugin name |
| icon | String | Yes | Path to plugin icon (relative to plugin root directory) |
| version | String | Yes | Plugin version number |
| description | String | Yes | Brief description of the plugin |
| author | String | Yes | Plugin author |
| website | String | Yes | Plugin homepage or source repository URL |
| entry | String | Yes | Entry WASM file for the plugin |
| wasi_version | u32 | Yes | WASI interface version |
| api_level | u32 | Yes | AstroBox API level |
| permissions | Vec<String> | Yes | List of permissions required by the plugin |
| additional_files | Vec<String> | No | Extra files required at runtime (only list files uploaded alongside the plugin package) |

---

## Detailed Field Descriptions

### id (Optional)

We recommend using a stable, unique identifier such as `org.example.reminders`. Identifiers are case-sensitive and up to 128 ASCII characters long. They can be dot-separated segments, with at least one character per segment, allowing only English letters, digits, hyphens, and underscores.

Plugins that do not yet declare `id` rely on `name` to match updates. If you need to rename a plugin, first release a version with `id` while keeping the original `name` so the Host registers the identifier. Subsequent versions can then change `name` while retaining existing data. Once registered, an `id` cannot be removed or changed in future updates.

### storage_dirs (Optional)

- `true`: Mounts the persistent `/data` directory and cache `/cache` directory, suitable for plugins that only need file-based storage.
- `false`: Disables both directory mounts; imported key-value interfaces can still be used.
- When omitted: The Host enables these mounts only if the final component actually imports `astrobox:psys-host/storage`.

If your package already contains a `data` or `cache` directory, be sure to check the [relative path resolution rules for matching names](../host-api/storage) before enabling these mounts.

### name
Display name of the plugin; keep it short and clear.

### icon
Path to the plugin icon, relative to the plugin root directory. PNG is recommended; SVG is not recommended.

### version
Plugin version number; Semantic Versioning (e.g., `1.0.0`) is recommended.

### description
A brief summary of what the plugin does, helping users quickly understand its purpose.

### author
Name of the plugin author.

### website
Homepage URL for the plugin, such as a GitHub repository or official project site.

### entry
Path to the plugin's entry WASM file, from which AstroBox starts loading the plugin.

### wasi_version
The WASI interface version the plugin depends on, used for runtime compatibility checks (for example, `2` corresponds to `wasi-p2`).

### api_level
The AstroBox API level used by the plugin (backward compatible). See [here](./apilevel#api-level-to-astrobox-version-mapping) for the AstroBox version corresponding to each API Level.

### permissions
List of permissions required by the plugin to run. Access to undeclared permissions will be denied.

Example:

```json
"permissions": [
    "device",
    "interconnect"
]
```

### additional_files (Optional)
List of additional files required by the plugin at runtime. You only need to list files uploaded alongside the plugin package so they can be downloaded together and included in package size calculation. If you only distribute your plugin via `.abp` files without publishing to the official AstroBox plugin source, you can omit this.

---

## Complete Example

```json
{
  "id": "org.example.hello",
  "storage_dirs": true,
  "name": "Hello AstroBox",
  "icon": "icon.png",
  "version": "1.0.0",
  "description": "An example AstroBox plugin",
  "author": "AstroBox Team",
  "website": "https://github.com/example/astrobox-plugin",
  "entry": "plugin.wasm",
  "wasi_version": 2,
  "api_level": 2,
  "permissions": [],
  "additional_files": [
    "extra_tools.rpk"
  ]
}
```

---

## Notes

- The Manifest file must be valid JSON
- Missing any required field will cause plugin loading to fail
- Follow the principle of least privilege when declaring permissions

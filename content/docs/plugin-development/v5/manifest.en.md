---
title: Manifest and Packaging
description: Configure backend entry points, web pages, assets, permissions, and storage in manifest.json, and inspect files and size limits inside .abp packages.
---

`.abp` is a ZIP-format plugin package. During installation, the host reads `manifest.json` from the package root. Choose your backend first, then decide whether a web UI is needed. For a minimal runnable manifest, see the [Quickstart example](/en/docs/plugin-development/v5/quickstart).

## Manifest Fields

The table below applies to plugins where `api_level` is the number `5`. The first two columns list the exact JSON keys and types.

| Field | Type | Rules |
| --- | --- | --- |
| `name` | string | Required. Display name of the plugin; cannot be empty or have leading/trailing whitespace, and must follow the path rules below |
| `version` | string | Required. Version string such as `1.0.0` is recommended |
| `description`, `author`, `website` | string | Summary, author, and project URL respectively. Keep `"website": ""` if there is no website |
| `icon` | string | Required. Relative path to the icon inside the package, or an empty string if there is no icon |
| `api_level` | number | Required. Use `5` for this guide |
| `runtime` | string | Optional. `javascript`, `python`, or `component`; defaults to `component` when omitted |
| `entry` | string | Required. Corresponds to `.mjs` or `.js`, `.py`, or `.wasm` respectively |
| `wasi_version` | non-negative integer | Required. Use `0` for built-in scripts; for components, match the compilation target (for example, `2` for `wasm32-wasip2` examples) |
| `permissions` | string array | Required. Use `[]` if no permissions are needed; add required entries per [Host API](/en/docs/plugin-development/v5/host-api) |
| `web_entry` | string | Optional. Web entry path inside the package with a `.html` extension, separate from `entry` and `icon` |
| `additional_files` | string array | Optional. List each backend module, data file, and license file to bundle with the package |
| `id` | string | Optional. Identifier preserved across versions, recommended from the first release, such as `org.example.hello` |
| `enableSettingsButton` | boolean | Optional. When `true`, the host header displays a [Settings button](/en/docs/plugin-development/v5/navigation) whose click event is handled by the plugin |
| `storage_dirs` | boolean | Optional. Explicitly controls mounting of `/data` and `/cache`; see [Storage Rules](/en/docs/plugin-development/v5/storage) |

`api_level`, `runtime`, and `wasi_version` each serve a distinct purpose. Setting `wasi_version` to `5` does not select V5, nor does it change the compiled file format. V5 web pages control their own layout; the legacy `disable_default_padding` option has no effect on web page padding.

## Example with Additional Files

The plugin below imports `./format.mjs` from `backend/main.mjs`, reads `/plugin/assets/defaults.json`, and writes user settings to `/data`. Prepare the corresponding files before packaging.

```json
{
  "id": "org.example.devices",
  "name": "Device Helper",
  "version": "1.0.0",
  "description": "Displays connected devices",
  "author": "Example",
  "website": "",
  "icon": "assets/icon.png",
  "api_level": 5,
  "wasi_version": 0,
  "runtime": "javascript",
  "entry": "backend/main.mjs",
  "web_entry": "ui/index.html",
  "permissions": ["device"],
  "storage_dirs": true,
  "additional_files": ["backend/format.mjs", "assets/defaults.json"]
}
```

## Choosing a Packaging Mode

After installing the [V5 SDK](/en/docs/plugin-development/v5/quickstart), run `astrobox-pack` in your plugin directory. `.` in the command represents the project root directory. `--web` is resolved relative to the project root, while `--out` is resolved relative to the current working directory. If `--out` is omitted, `<name>.abp` is generated in the project root by default.

### Building the Web Page via CLI

```sh
npx astrobox-pack pack . --web web/index.html --out dist/devices.abp
```

With the manifest above, the CLI reads the source `web/index.html` and writes the build output directly to `ui/index.html` inside the package. The source path and `web_entry` can differ. The CLI does not overwrite your source files and does not require `ui/` to exist beforehand.

- Use `<script type="module" src="./main.js"></script>` to include scripts. Reference images and fonts via module imports or CSS so Vite processes those assets at build time.
- The default build uses the Vite and single-file plugins bundled with the SDK, disables project Vite config, env files, and `public/` copying, and uses the built-in PostCSS configuration. If your project depends on framework plugins or custom processors, build it yourself first.
- The build output must be a single HTML file. Relative paths concatenated at runtime are not automatically inlined. Placing an image in `additional_files` does not make it accessible to the web page by URL either.

### Bundling Prebuilt Web Pages or Backend-Only Plugins

```sh
npx astrobox-pack pack . --out dist/devices.abp
```

- **Prebuilt web output**: Keep `web_entry` and ensure the file already exists as self-contained HTML. The CLI bundles it as-is without inlining dependencies for you.
- **Headless (no web UI) plugin**: Omit both `web_entry` and `--web`. The backend still requires a valid `entry` and manifest.

## Inspecting Package Contents

Use a ZIP viewer or run `unzip -l dist/devices.abp`. Based on the manifest above, the package should contain the following files:

```text
manifest.json
assets/icon.png
assets/defaults.json
backend/main.mjs
backend/format.mjs
ui/index.html
```

The CLI automatically includes the backend entry and non-empty icon, and adds `web_entry` to `additional_files` in the **packaged manifest** while deduplicating entries. Relative imports in the backend are not collected recursively, and directory names or wildcards are not expanded automatically. Run `unzip -p dist/devices.abp manifest.json` to inspect the final manifest.

| Item | Packaging Limit |
| --- | --- |
| Web entry | Non-empty UTF-8 HTML, up to 8 MiB after inlining and before compression |
| Entire package | Up to 128 MiB compressed, up to 512 MiB total uncompressed |
| File count | Up to 2048 files, including `manifest.json` at the root |
| Paths | Relative paths separated by `/`, with real directories at each level and a regular file at the end. Symlinks, empty path segments, `.`, `..`, and absolute paths are forbidden |

Avoid Windows reserved filenames, path segments ending with a space or period, and paths that differ only in case or Unicode normalization form. `manifest.json` is written to the root by the packager; do not list it in `additional_files`.

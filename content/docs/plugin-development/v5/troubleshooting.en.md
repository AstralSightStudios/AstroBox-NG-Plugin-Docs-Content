---
title: Debugging and Troubleshooting
description: Diagnose common V5 plugin issues by symptom, from package output and backend loading to web handshake and device responses.
---

First use the [Quickstart example](/en/docs/plugin-development/v5/quickstart) to verify that the target AstroBox build can load API Level 5, then integrate your business logic step by step. Every edit to backend or web source files requires repackaging and importing the updated package. The reload action in plugin details only stops and re-enables the already-installed plugin; it does not rebuild local source files automatically.

## Package Fails to Import or Backend Fails to Start

Run the commands below first. Replace the path with your actual output file, or inspect it with any ZIP tool.

```sh
unzip -t dist/hello-v5.abp
unzip -l dist/hello-v5.abp
unzip -p dist/hello-v5.abp manifest.json
```

| Symptom or Error Fragment | What to Check First |
| --- | --- |
| `unsupported api_level` | Check whether the host supports numeric `5`, and inspect the packaged manifest to ensure the version number wasn't written as a string |
| `entry does not match runtime` | For scripts, verify `javascript` or `python` is explicitly declared; omitting `runtime` treats it as `component` |
| `Cannot read project file` | Verify relative paths, casing, and actual files match. Make sure no directory or symlink was listed in the manifest |
| `Web build must emit only one HTML file` | Check the build output. Inline static assets, or use your project's own build tool to produce a single-file HTML output first |
| `exceeds the 8 MiB HTML limit` | Check the inlined HTML size. Compress images and subset fonts first; larger media can be loaded in chunks from the backend |
| Missing module, import, or export | For scripts, check `additional_files` and entry export names. For components, check WIT version, world, optional callbacks, and that `.wasm` is a freshly compiled component |

Use `console.log` in JS backends and `print` in Python backends. You can add brief logs at four checkpoints: load, request entry, host call, and return. Keep logs to method names, stages, durations, and sizes—avoid logging user files, account profiles, or full device messages.

## Blank Web Page or Handshake Failure

Start by placing static text in the HTML, then display three status checkpoints: "Module executed", "Connected", and "Data received". Even without DevTools, this shows where the page stopped.

| Symptom or Error Fragment | Resolution |
| --- | --- |
| No web page at all | Check `web_entry` and the path inside the package. Specifying only `entry` produces a backend-only plugin |
| Missing styles, images, or fonts | Open the final HTML from inside the package to see if external references remain. The default CLI does not copy `public/`, and the web page cannot read sibling package files by path |
| `requires an embedded plugin page`, `Missing AstroBox web session` | Previewing directly in a regular browser lacks the host session. Mock business data when previewing layout, and verify actual communication inside the plugin window |
| `AstroBox web handshake timed out` | Ensure the page creates only one client and no full-page iframe navigation occurred. Check that SDK and host versions match |
| `plugin web frontend is stale` | The plugin was reloaded and the old session is invalid. Re-query current state from the new page's client and discard stale pending results |
| Light flash before switching to dark on first paint | Prefer the host's initial appearance and `astrobox.appearance`, and check whether a system theme listener or delayed query is overwriting it; see [Color Preferences](/en/docs/plugin-development/v5/appearance) |
| Top or bottom controls are obscured | Use all four safe-area variables. When using the default navigation CSS, check that outer containers aren't applying the same insets a second time |

## Request Failures, Slow Responses, or Missing Events

| Symptom or Error Fragment | Resolution |
| --- | --- |
| `plugin does not handle web requests` | Export `onWebRequest` in a JS entry or define `on_web_request` in Python. Do not implement backend entry points inside web modules |
| `Invalid AstroBox response JSON` or JSON validation failure | Components must return valid JSON text, and scripts must return serializable values. Convert `BigInt`, bytes, and circular references first |
| `payload exceeds 256 KiB` | Measure serialized size in UTF-8 bytes, reduce per-page item counts, and chunk large resources |
| `Plugin web request limit exceeded`, `plugin web IPC queue is full` | Coalesce duplicate refreshes and limit concurrency. Current hosts allow 8 in-flight requests, and WebUI accepts up to 60 requests per second |
| `plugin web IPC timed out` | Check whether the same script is waiting on another callback, or if a single request exceeded the host's 15-second wait limit. Return a task ID immediately and execute in steps |
| Only partial push events received | Events emitted before the page is ready are not replayed. Check subscription timing, topic spelling, unsubscribe timing, and whether the plugin reloaded |
| Device is online but no response arrives | Verify the `device`, `register_interconnect_recv`, and `interconnect` permissions, as well as the target address, quick app package name, and protocol on both ends. Register the receiver before sending |

## Settings Disappear After Updating

First check the plugin's `id` and name before and after installation, directory mounting, and read/write paths. Bundled files are replaced on update. Scripts writing to `/data` must explicitly enable `storage_dirs` in the manifest. `/cache` may be cleared. Never overwrite an existing file with defaults immediately when reading fails; see [Persistent Storage](/en/docs/plugin-development/v5/storage).

If the issue persists, provide the host version, OS platform, plugin version, redacted manifest, failing stage, and minimal reproduction steps, noting whether it occurred after initial install, update, or reload.

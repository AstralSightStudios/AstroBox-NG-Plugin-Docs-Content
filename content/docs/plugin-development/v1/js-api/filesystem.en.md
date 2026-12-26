---
title: FileSystem
---
## Overview

Provides file selection and reading capabilities, supporting both binary and plain-text files.

## Permissions

Using this API requires adding the `filesystem` permission to `permissions` in the manifest.

## Related Types

- **pickFileOptions**
  - `decode_text?: boolean` - Whether to decode as text (optional)
  - `encoding?: string` - Character encoding format (optional, e.g., `'utf-8'`, `'base64'`, etc.)
- **PickFileReturn**
  - `path: string` – System path
  - `size: number` – Size in bytes
  - `text_len: number` – Text length
- **StatFileReturn**
  - `size: number` - File size
- **ReadFileOptions**
  - `offset?: number` - Read offset (optional)
  - `len: number` - Number of bytes/characters to read (required)
  - `decode_text?: boolean` - Whether to decode as text (optional, default: `true`)

## API

### pickFile

- **Signature**: `pickFile(options: pickFileOptions): Promise<PickFileReturn>`
- **Description**: Opens the system file picker and returns information about the selected file.
- **Parameters**:
  - `options: pickFileOptions` - File picker options

### unloadFile

- **Signature**: `unloadFile(path: string): Promise<void>`
- **Description**: Unloads the file at the specified path and releases resources.
- **Parameters**:
  - `path: string` - File path (must be a path returned by `pickFile`)
- **Note**: ⚠️ Only files selected by the user can be unloaded; otherwise an error is thrown.

### readFile

- **Signature**: `readFile(path: string, options?: ReadFileOptions): Promise<Uint8Array | string>;`
- **Description**: Reads a file. Returns a string when `options.decode_text` is `true`, or a `Uint8Array` otherwise.
- **Note**: ⚠️ Only files selected by the user can be read, and the `path` parameter must be a path returned by `pickFile`; otherwise an error is thrown.

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

const pickRet = await AstroBox.filesystem.pickFile({ decode_text: true, encoding: 'utf-8' });
const data = await AstroBox.filesystem.readFile(pickRet.path, { len: pickRet.text_len })
console.log(`File contents: ${data}`)
```

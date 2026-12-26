---
title: Network
---
## Overview

Used to send network requests.

## Permission Declaration

To use this API, add the `network` permission to `permissions` in `manifest.json`.

## Types

- **FetchOptions**
  - `method?: string` — Defaults to `GET`
  - `headers?: Record<string, string>`
  - `body?: Uint8Array | string`
  - `raw?: boolean` — When `true`, the response `body` is a `Uint8Array`; otherwise a string (defaults to `false`)
- **FetchResponse**
  - `status: number`
  - `headers: Record<string, string>`
  - `contentType: string`
  - `body: Uint8Array|string` — String bodies only support UTF-8 encoding

## API

### fetch

- **Signature**: `fetch(url: string, options: FetchOptions): Promise<FetchResponse>`
- **Description**: Similar to the browser `fetch` API.

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

const res = await AstroBox.network.fetch("https://example.com/api", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ id: 1 }),
});

console.log(res.status, res.contentType);
```

---
title: UI
---
## Overview

Renders the UI for the plugin settings page.

## Permission Declaration

To use this API, add the `ui` permission to `permissions` in `manifest.json`.

## Types

- **PluginUIButton** – `{ primary: boolean; text: string; callback_fun_id: string }`
- **PluginUIDropdown** – `{ options: string[]; callback_fun_id: string }`
- **PluginUIInput** – `{ text: string; callback_fun_id: string }`
- **PluginUINodeContent** – Union type (`Text` / `Button` / `Dropdown` / `Input` / `HtmlDocument`)
- **PluginUINode** – `{ node_id: string; visibility: boolean; disabled: boolean; content: PluginUINodeContent }`

## API

### updatePluginSettingsUI

`updatePluginSettingsUI(ui: PluginUINode[]): void`

> Refreshes the plugin settings page. Only affects an already opened settings page.

### openPageWithNodes

`openPageWithNodes(ui: PluginUINode[]): void`

> Opens a new page from a node array.
> (Not implemented)

### openPageWithUrl

`openPageWithUrl(url: string): void`

> Opens a remote web page in the built-in browser.
> (Available since v1.1.0)

## Example

```typescript
import AstroBox from "astrobox-plugin-sdk";

const ui = [
  {
    node_id: "btn1",
    visibility: true,
    disabled: false,
    content: {
      type: "Button",
      value: { primary: true, text: "Sync", callback_fun_id: "syncFun" },
    },
  },
];

AstroBox.ui.updatePluginSettingsUI(ui)
```

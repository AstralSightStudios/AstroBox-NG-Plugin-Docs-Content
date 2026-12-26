---
title: Getting Started with JavaScript
---

## Prerequisites

JavaScript plugins require **our patched version of ComponentizeJS** (see [Language Selection](./language) for details).
The template already configures this for you; you only need Node and Rust installed locally:

```bash
rustup target add wasm32-wasip1   # splicer needs to be built on the fly when npm installs git dependencies
```

```bash
git clone --recurse-submodules https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-JS
cd AstroBox-NG-Plugin-Template-JS
npm install
```

## Writing a Plugin

The exported object names correspond to the interface names in WIT (`lifecycle` / `event`):

```js
import { arch, platform } from 'astrobox:psys-host-v4/os';
import { render, getRenderSize, Element } from 'astrobox:psys-host-v4/ui';

export const lifecycle = {
  async onLoad() {
    console.log(`hello from ${platform()}/${arch()}`);
  },
};

export const event = {
  async onEvent(eventType, payload) { return ''; },
  async onUiEvent(eventId, uiEvent, payload) { return ''; },
  async onUiRender(elementId) {
    const size = getRenderSize();
    const root = new Element('div', null).flex();
    render(elementId, root.child(new Element('p', `${size.width}px`)));
  },
  async onCardRender(cardId) {},
};
```

## Two Common Pitfalls

**WIT `enum` values are strings in JS.** There is no `ElementType.DIV` object:

```js
new Element('div', 'text')        // ✅
new Element(ElementType.DIV, ...)  // ❌ Throws "doesn't provide an export named 'ElementType'"
```

**Host interfaces are called synchronously.** Although they are declared as `async func` in WIT, they are lowered synchronously.
Call them like regular functions on the JS side—the thread blocks until the host returns:

```js
const size = getRenderSize();   // No await needed
```

Exported functions can still be `async`; the engine settles the Promise before returning.

## Building

```bash
npm run build      # -> dist/plugin.wasm
npm run package    # Also package .abp
```

The build artifact is around 14 MB (with SpiderMonkey embedded). The host precompiles and caches it on first load.

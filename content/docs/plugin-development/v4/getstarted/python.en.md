---
title: Getting Started with Python
---

## Prerequisites

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install componentize-py==0.25.1
```

Start from the template:

```bash
git clone --recurse-submodules https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Python
cd AstroBox-NG-Plugin-Template-Python
```

## Writing a Plugin

`componentize-py` looks up implementation classes in the entry module by the **exported interface names** in WIT, so the class names must be `Lifecycle` and `Event`:

```python
import wit_world.exports as exports
from wit_world.imports import os as host_os, ui


class Lifecycle(exports.Lifecycle):
    async def on_load(self) -> None:
        # on-load is an async func, so await the host interface directly
        arch = await host_os.arch()
        print(f"hello from {arch}")


class Event(exports.Event):
    async def on_event(self, event_type, event_payload: str) -> str:
        return ""

    async def on_ui_event(self, event_id: str, event, event_payload: str) -> str:
        return ""

    async def on_ui_render(self, element_id: str) -> None:
        size = await ui.get_render_size()
        root = ui.Element(ui.ElementType.DIV, None).flex()
        ui.render(element_id, root.child(ui.Element(ui.ElementType.P, f"{size.width}px")))

    async def on_card_render(self, card_id: str) -> None:
        ui.render_to_text_card(card_id, "hello")
```

Getting a class name wrong throws:

```
TypeError: Can't instantiate abstract class Lifecycle without an implementation for abstract method 'on_load'
```

## Building

```bash
python scripts/build_dist.py --package
```

You can also invoke `componentize-py` directly:

```bash
componentize-py -d wit -w psys-world-v4 componentize app -p src -o plugin.wasm
```

## Good to Know

- **The build artifact is around 20 MB** (with CPython embedded). The host precompiles and caches it on first load so subsequent startups are fast, though the plugin package is indeed an order of magnitude larger than Rust.
- **Runtime imports must resolve at module top level.** `componentize-py` only resolves dependencies at build time; doing `import x` and later calling `x.y.foo()` may fail to find `y`. Write `from x import y` instead.
- Generate bindings (for IDE support): `componentize-py -d wit -w psys-world-v4 bindings gen`

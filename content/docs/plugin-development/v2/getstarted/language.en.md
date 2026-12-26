---
title: Language Selection
---

## Supported Languages
In theory, any language that supports [wit-bindgen](https://github.com/bytecodealliance/wit-bindgen) can be used to develop AstroBox v2 plugins.
However, we **officially recommend and primarily support** the following three languages:

- [**Rust**](./rust) (Strongly Recommended)
- **Go**
- **JavaScript** (Currently unavailable; waiting on upstream async support)

These languages have been thoroughly adapted and tested with AstroBox across ecosystem tooling, build chains, and runtime performance.

---

## Other Compatible Languages
In addition to the languages above, the following languages also have some degree of compatibility and can be used to develop plugins via `wit-bindgen` (though official support and testing guarantees are not yet provided):

- Java
- C / C++
- MoonBit
- Zig
- Python
- Ruby
- C#

---

> For developers who prioritize performance, safety, and long-term maintainability, we recommend choosing **Rust** first.
> It has the most complete support for WASI and the Component Model, along with optimal execution efficiency and error checking.

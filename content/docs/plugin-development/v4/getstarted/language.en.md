---
title: Language Selection
---

Level 4 interfaces use `async func`, so **whether you can use a language depends on whether its toolchain implements Component Model async**. Below are verified test results, not assumptions.

| Language | Status | Notes |
|----|----|----|
| **Rust** | ✅ Officially supported | `wit-bindgen` has the most complete async support, with the best performance and binary size |
| **Python** | ✅ Officially supported | `componentize-py` 0.25+ natively supports async |
| **JavaScript** | ✅ Officially supported | Requires our patched ComponentizeJS, see below |
| Others | ⚠️ Verify yourself | Depends on how well that language's binding generator supports async |

## The Special Case of JavaScript

As of 0.22, upstream ComponentizeJS (the SpiderMonkey embedding solution used by jco) **does not implement `async func`**: whenever one appears in WIT, splicer panics immediately:

```
thread '<unnamed>' panicked at crates/spidermonkey-embedding-splicer/src/bindgen.rs:719:
not yet implemented
```

We maintain a fork that fills this gap:
[`AstralSightStudios/ComponentizeJS@astrobox/async-func-support`](https://github.com/AstralSightStudios/ComponentizeJS/tree/astrobox/async-func-support)

The approach handles async functions via **synchronous lower / synchronous lift**. This is valid in the Component Model—`async` describes a **type property** indicating that "the callee may block", and does not require the caller to use the async ABI as well. Meanwhile, the runtime checks the type rather than the lift mode to decide whether blocking is allowed (wasmtime's rule is `may_block = type is async || already returned`), so synchronously lifted exports can still block while waiting on the host.

The JS plugin template already points to this branch, so a standard `npm install` works out of the box. We will switch back to the official package once upstream merges support.

### Impact on Your Code

Although host interfaces are declared as `async func` in WIT, they are **synchronous calls** on the JS side:

```js
import { arch } from 'astrobox:psys-host-v4/os';

// No await needed; the JS thread blocks until the host returns
const a = arch();
```

Exported functions can still be written as `async` as usual, and the engine settles the Promise before returning.

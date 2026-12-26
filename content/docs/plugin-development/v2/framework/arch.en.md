---
title: How It Works
---

## Introduction
AstroBox v2's plugin system is built on the [WebAssembly System Interface (WASI)](https://wasi.dev/) and uses [WIT Component](https://github.com/WebAssembly/component-model) to implement the **interoperability interface between the Host and Plugins**.
Both technologies are emerging standards that have only matured in recent years. We are proud to be among the first to integrate them into AstroBox, bringing **excellent cross-platform compatibility** to the plugin ecosystem.

On December 22, 2025, the openvela WeChat Official Account [published an article](https://mp.weixin.qq.com/s/CV9iAkGPuqcLf_jhkXSUFQ) announcing the use of LWAC to bring native performance to JS apps—a WebAssembly-based technology closely aligned with AstroBox v2's plugin stack.

AstroBox uses [wasmtime](https://github.com/bytecodealliance/wasmtime) to run WASI plugins, achieving near-native execution performance (on iOS, performance may be slightly lower due to the lack of JIT support).

⚠️ Note: This is the plugin documentation for AstroBox v2. If you are looking for AstroBox v1 plugin documentation, please visit [here](/en/docs/plugin-development/v1), though we do not recommend continuing to develop plugins for v1.

---

## Execution Flow

1. **Plugin Development & Compilation**
   Developers can write AstroBox plugins in any language that supports [wit-bindgen](https://github.com/bytecodealliance/wit-bindgen).
   Compiling the project produces a `.wasm` file, which serves as the plugin's main executable artifact.

2. **Plugin Loading**
   The plugin's manifest file must specify this `.wasm` file as the entry point.
   When AstroBox starts the plugin, it loads and executes it via [wasmtime](https://github.com/bytecodealliance/wasmtime).

3. **AOT Precompilation & Caching**
   During loading, AstroBox first ahead-of-time (AOT) compiles the WebAssembly plugin into a `.cwasm` file.
   This step significantly improves execution efficiency and reduces startup time on subsequent plugin loads.

4. **Indexing & Version Management**
   After precompilation completes, the system records the plugin's **wasm hash** and **engine ID** in `precompiled_index` (located at `<APP_DATA_DIR>/plugins/precompiled-index.json`).
   Whenever a change is detected in the original `.wasm` file, AstroBox automatically triggers recompilation to ensure the plugin always runs the latest version.

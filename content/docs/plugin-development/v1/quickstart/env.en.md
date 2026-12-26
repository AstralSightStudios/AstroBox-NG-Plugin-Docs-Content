---
title: Runtime Environment
---
AstroBox builds an isolated JavaScript runtime for each plugin using the [Boa JS](https://boajs.dev/) engine. Each plugin runtime is independent, and plugins can communicate with each other through the [Event](../js-api/event) API.

## Syntax Support

The [Boa JS](https://boajs.dev/) engine provides near-complete support for the [ECMAScript specification](https://ecma-international.org/publications-and-standards/standards/ecma-262/), achieving a 90% pass rate on `test-262`. In our template, TypeScript compiles targeting ES2020. The AstroBox JavaScript runtime also supports the following extensions:

1. [console](https://developer.mozilla.org/en-US/docs/Web/API/console) (`log`, `warn`, `error`, `debug` only)
2. [setTimeout](https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout)
3. [setInterval](https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval)

## Global Variables

The AstroBox JavaScript runtime provides the following additional global variables:

| Variable | Description | Example |
| --- | --- | --- |
| RUNTIME | Runtime environment identifier | AstroBox |
| RUNTIME_VERSION | Runtime environment version (AstroBox version) | 1.0 |
| PLUGIN_NAME | Plugin name | ExamplePlugin |
| PLUGIN_PATH | Plugin path | /Users/searchstars/Library/Application Support/moe.astralsight.astrobox/plugins/ExamplePlugin |
| PLUGIN_VERSION | Plugin version | 1.0 |

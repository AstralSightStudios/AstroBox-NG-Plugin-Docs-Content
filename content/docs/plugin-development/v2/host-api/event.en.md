---
title: Event Interface
---

Broadcasts `plugin-message` events to other loaded plugins.

## Interface Definition

```wit
interface event {
    send-event: func(event-name: string, payload: string);
}
```

## Functions

### send-event

- Parameters:
  - `event-name: string` Event name.
  - `payload: string` Event payload string (typically JSON).
- Returns: `()`.
- Description: The sender itself does not receive this broadcast. Other active plugins receive a JSON string as a `plugin-message` event in `on_event`, typically structured as `{"eventName":"...","payload":"..."}`.

## Notes

- This is an asynchronous broadcast, though the Host API itself returns synchronously; the host dispatches the event on a background task internally.
- Only other plugins that are "loaded and enabled" receive the broadcast.
- The host wraps `event-name` and `payload` into a JSON object before sending it as `plugin-message`, rather than broadcasting `payload` directly as `event-payload`.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub fn notify_ready() {
    psys_host::event::send_event("plugin-ready", r#"{"ok":true}"#);
}
```
```go tab="Go"
package plugin

import event "astroboxplugin/bindings/astrobox_psys_host_event"

func notifyReady() {
	event.SendEvent("plugin-ready", `{"ok":true}`)
}
```

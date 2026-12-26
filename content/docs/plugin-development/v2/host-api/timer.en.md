---
title: Timer Interface
---

Used to register timeout and interval timers on the host side and invoke the plugin's event callback when they fire.

## Interface Definition

```wit
interface timer {
    set-timeout: func(delay-ms: u64, payload: string) -> future<u64>;
    set-interval: func(interval-ms: u64, payload: string) -> future<u64>;
    clear-timer: func(timer-id: u64) -> future;
}
```

## Functions

### set-timeout

- Parameters:
  - `delay-ms: u64` — Delay in milliseconds.
  - `payload: string` — Custom payload for the timer.
- Returns: `future<u64>`, returning `timer-id` on success.

### set-interval

- Parameters:
  - `interval-ms: u64` — Interval in milliseconds.
  - `payload: string` — Custom payload for the timer.
- Returns: `future<u64>`, returning `timer-id` on success.

### clear-timer

- Parameters: `timer-id: u64`
- Returns: `future<()>`.

## Notes

- The host enforces a minimum `delay-ms` / `interval-ms` of `1ms` to prevent zero-interval timers.
- `set-timeout` is automatically removed from the host side after firing once.
- `set-interval` continues firing until you call `clear-timer` or the plugin instance is destroyed.
- Calling `clear-timer` with a non-existent `timer-id` currently does not return an error and instead returns silently.

## Event Callback

When a timer fires, the plugin receives `event::EventType::Timer` in `on_event`. `event-payload` is currently a JSON string in the following format:

```json
{
  "timerId": 1,
  "kind": "timeout",
  "payload": "refresh-devices"
}
```

- `timerId`: The timer ID assigned by the host.
- `kind`: `timeout` or `interval`.
- `payload`: The exact string you passed to `set-timeout` / `set-interval`.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host::timer;

pub async fn arm_refresh_timeout() -> u64 {
    timer::set_timeout(3_000, "refresh-devices").await
}

pub async fn stop_timer(timer_id: u64) {
    timer::clear_timer(timer_id).await;
}
```

```go tab="Go"
package plugin

import timer "astroboxplugin/bindings/astrobox_psys_host_timer"

func armRefreshTimeout() uint64 {
	return timer.SetTimeout(3000, "refresh-devices").Read()
}

func stopTimer(timerID uint64) {
	timer.ClearTimer(timerID).Read()
}
```

---
title: Watchface Interface (API Level 3+)
---

Used to read the watchface list on a device and switch the current watchface.

## Interface Definition

```wit
interface watchface {
    record watchface-info {
        id: string,
        name: string,
        is-current: bool,
    }

    get-watchface-list: func(addr: string) -> future<result<list<watchface-info>>>;
    set-current-watchface: func(addr: string, watchface-id: string) -> future<result>;
}
```

## Types

### watchface-info

- `id`: Watchface ID.
- `name`: Watchface name.
- `is-current`: Whether it is the current watchface.

## Functions

### get-watchface-list

- Parameters: `addr: string` — Device address.
- Returns: `future<result<list<watchface-info>>>`.

### set-current-watchface

- Parameters:
  - `addr: string` — Device address.
  - `watchface-id: string` — Target watchface ID.
- Returns: `future<result>`.

## Permission Requirements

- Both functions trigger a `watchface` permission check.
- If the plugin has not declared `watchface` or the user denies authorization, they return `Err(())`.

## Notes

- `get-watchface-list` currently queries the watchface list via the device-side `ResourceSystem` and waits for the device response packet.
- It returns `Err(())` if the device does not exist, the resource system is unavailable, or the device does not return a watchface list.
- `set-current-watchface` checks that `watchface-id` is non-empty first; an empty string immediately returns `Err(())`.
- When actually switching the watchface, the host invokes the device-side `WatchfaceSystem::set_watchface`.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub async fn switch_to_first_non_current(addr: &str) -> Result<(), ()> {
    let list = psys_host::watchface::get_watchface_list(addr).await?;
    let Some(target) = list.into_iter().find(|item| !item.is_current) else {
        return Ok(());
    };

    psys_host::watchface::set_current_watchface(addr, &target.id).await
}
```

```go tab="Go"
package plugin

import (
	"errors"
	watchface "astroboxplugin/bindings/astrobox_psys_host_watchface"
)

func switchToFirstNonCurrent(addr string) error {
	ret := watchface.GetWatchfaceList(addr).Read()
	if ret.IsErr() {
		return errors.New("get-watchface-list failed")
	}

	for _, item := range ret.Ok() {
		if item.IsCurrent {
			continue
		}
		setRet := watchface.SetCurrentWatchface(addr, item.Id).Read()
		if setRet.IsErr() {
			return errors.New("set-current-watchface failed")
		}
		return nil
	}

	return nil
}
```

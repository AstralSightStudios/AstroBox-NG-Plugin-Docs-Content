---
title: OS Interface
---

Provides asynchronous queries for basic host system information.

## Interface Definition

```wit
interface os {
    arch: func() -> future<string>;
    hostname: func() -> future<string>;
    locale: func() -> future<string>;
    platform: func() -> future<string>;
    version: func() -> future<string>;
    astrobox-language: func() -> future<string>;
    appearance: func() -> future<string>;
    timezone-offset-minutes: func() -> future<s32>;
}
```

## Functions

### arch

- Returns: `future<string>`, CPU architecture string.

### hostname

- Returns: `future<string>`, host device name.

### locale

- Returns: `future<string>`, system locale string.

### platform

- Returns: `future<string>`, host platform identifier.

### version

- Returns: `future<string>`, host OS version string.

### astrobox-language

- Returns: `future<string>`, AstroBox language setting.

### appearance

- Returns: `future<string>`, current host appearance mode.
- Description: Typically a value like `light` or `dark`, depending on the host implementation.

### timezone-offset-minutes

- Returns: `future<s32>`, host's current timezone offset from UTC in minutes.

## Notes

- `arch` comes directly from the host process's `std::env::consts::ARCH`.
- `hostname` uses `whoami::fallible::hostname()` and falls back to `"unknown-host"` on failure.
- `locale` uses the system locale and falls back to `"en-US"` if unavailable.
- `platform` and `version` come from `os_info`.
- `astrobox-language` and `appearance` are currently queried through the host frontend.
- This group of interfaces currently requires no additional permissions.

## Rust & Go Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub async fn print_os_info() {
    let arch = psys_host::os::arch().await;
    let platform = psys_host::os::platform().await;
    let version = psys_host::os::version().await;
    let locale = psys_host::os::locale().await;
    let hostname = psys_host::os::hostname().await;
    let language = psys_host::os::astrobox_language().await;
    let appearance = psys_host::os::appearance().await;
    let timezone_offset_minutes = psys_host::os::timezone_offset_minutes().await;

    tracing::info!("arch={}", arch);
    tracing::info!("platform={}", platform);
    tracing::info!("version={}", version);
    tracing::info!("locale={}", locale);
    tracing::info!("hostname={}", hostname);
    tracing::info!("astrobox_language={}", language);
    tracing::info!("appearance={}", appearance);
    tracing::info!("timezone_offset_minutes={}", timezone_offset_minutes);
}
```

```go tab="Go"
package plugin

import (
	"fmt"
	oshost "astroboxplugin/bindings/astrobox_psys_host_os"
)

func printOSInfo() {
	fmt.Println("arch =", oshost.Arch().Read())
	fmt.Println("platform =", oshost.Platform().Read())
	fmt.Println("version =", oshost.Version().Read())
	fmt.Println("locale =", oshost.Locale().Read())
	fmt.Println("hostname =", oshost.Hostname().Read())
	fmt.Println("astroboxLanguage =", oshost.AstroboxLanguage().Read())
	fmt.Println("appearance =", oshost.Appearance().Read())
	fmt.Println("timezoneOffsetMinutes =", oshost.TimezoneOffsetMinutes().Read())
}
```

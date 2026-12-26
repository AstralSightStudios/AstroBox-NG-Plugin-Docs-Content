---
title: In-App Browser
---

`astrobox:psys-host-v4/browser`, **available since Level 4**.

Opens a **controllable** WebView capable of intercepting navigation, reading cookies, and injecting JS. Its primary use case is replicating third-party app login flows—open the provider's OAuth authorization page, register the callback URL as an intercept prefix, and when the callback triggers, the host **cancels the navigation** and returns the full URL to the plugin instead of letting the OS launch the external app.

## Permissions

Requires `browser`. Because this capability can observe everything the user enters on the page (including third-party credentials), **every `open` call prompts for authorization**.

## Intercepting OAuth Callbacks

```rust
use crate::astrobox::psys_host_v4::browser;

let id = browser::open(browser::OpenOptions {
    url: "https://example.com/oauth/authorize?client_id=demo".into(),
    title: Some("Sign in".into()),
    user_agent: None,
    // The third-party app's custom callback scheme; matching cancels navigation
    intercept_prefixes: vec!["demoapp://oauth".into()],
    close_on_intercept: true,
    ephemeral: true,
    width: None,
    height: None,
}).await?;

// Block until the callback is intercepted and return the full URL with code/state
let callback_url = browser::wait_for_intercept(id, Some(120_000)).await?;
```

`intercept-prefixes` matches by **string prefix**, so for a custom scheme you can simply pass `demoapp://`. Once matched, the OS will not launch the real app, keeping the parameters in your plugin's hands.

## Other Interfaces

```wit
navigate: async func(id: u32, url: string) -> result<_, string>;
current-url: async func(id: u32) -> result<string, string>;
eval: async func(id: u32, script: string) -> result<string, string>;
get-cookies: async func(id: u32, url: string) -> result<list<cookie>, string>;
close: async func(id: u32) -> result<_, string>;
```

`eval` returns the JSON-serialized result.

## Platform Differences

| Capability | Desktop | iOS | Android |
|----|----|----|----|
| Navigation interception | ✅ | ✅ | ✅ |
| Read cookies | ✅ | ✅ | ⚠️ `name`/`value` only |
| `eval` | ✅ | ✅ | ✅ |
| `ephemeral` isolation | ✅ incognito | ✅ non-persistent data store | ⚠️ best-effort |

- Desktop uses a Tauri child webview window, iOS uses `WKWebView`, and Android uses a `WebView` inside a `Dialog`.
- Android's `CookieManager` is shared process-wide: `get-cookies` only retrieves `name`/`value` (with `domain`/`path` backfilled from the request URL), and `ephemeral` cannot provide true isolation.
- On iOS, there is a separate `SFSafariViewController` integration (used for the app's own login), which **cannot intercept navigation or read cookies** and is unrelated to this interface.

## Notes

- `wait-for-intercept` returns an error if the browser is closed; however, if an intercept **was already hit before closing**, it still returns that URL (`close-on-intercept` is a success path, not a failure).
- If the user manually closes the window, any pending call wakes up immediately instead of hanging indefinitely.

---
title: Host Identity & Account Profile
---

**Available since Level 4.** Both interfaces display an authorization prompt, which users can revoke at any time in the plugin permission settings.

## Host Device Identifier

`device-id` in `astrobox:psys-host-v4/os`, requiring permission `os.device-id`.

```wit
device-id: async func() -> result<string, string>;
```

Returns a string formatted like `ab-install-<32 hex characters>`, identifying **this specific installation of AstroBox**:

- Randomly generated on first call and stored in the app's local data directory; persists across restarts and upgrades.
- **Not** a hardware serial number, nor derived from MAC, IMEI, etc. Uninstalling/reinstalling or clearing app data generates a new value.
- All plugins on the same device receive the same value, allowing plugins to correlate the same user—which is why authorization is required.
- To identify a smart band or watch, use the `addr` returned by the `device` interface instead of this value.

## Signed-In Account Profile

`astrobox:psys-host-v4/account`, requiring permission `account.profile`.

```wit
get-current: async func() -> result<option<profile>, string>;
```

- Returns `ok(none)` when no AstroBox account is signed in.
- `profile.id` is the AstroBox account ID, `name`/`username`/`avatar` are display fields, and `source` is the current account source (`casAstralsight` or `waterFlames`).
- `bindings` always returns one entry each in the fixed order: `bandbbs` (BandBBS), `afdian` (Afdian), and `github`.

Each `binding` entry:

| Field | Meaning |
|---|---|
| `provider` | `bandbbs` / `afdian` / `github` |
| `status` | `linked`, `unlinked`, or `unavailable` (could not be verified with the server in this call) |
| `id` | Third-party account ID; only populated when `linked` |
| `username` / `display-name` / `avatar` | Display profile; may be empty |

```rust
use crate::astrobox::psys_host_v4::account::{self, BindingStatus};

if let Some(profile) = account::get_current().await? {
    for binding in &profile.bindings {
        if binding.provider == "github" && binding.status == BindingStatus::Linked {
            // binding.id is the GitHub user ID
        }
    }
}
```

### Behavior & Limits

- **No credentials are ever returned**: AstroBox and third-party access tokens, refresh tokens, and cookies never appear in the result. If your plugin needs to call third-party APIs, have the user authorize directly inside the plugin (e.g., via the [In-App Browser](./browser)).
- Binding statuses are queried live from the server on every call, with up to a 10-second timeout per provider. If a query fails, that entry is marked `unavailable` while the rest return normally; local cache is never used to guess "linked".
- `username`, `display-name`, and `avatar` for Afdian and GitHub come from the profile cache synced at login and are only populated when the cached ID matches the binding ID returned by the server; otherwise only `id` is provided.
- If the user switches or signs out of their account mid-query, the call returns an error; simply retry.

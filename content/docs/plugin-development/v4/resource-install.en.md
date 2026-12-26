---
title: Plugin-Handled Resource Installation
---

Resource authors can specify a plugin in their resource's `manifest_v2.json` to take over the **Download/Install** button on the resource page:
when a user clicks it, AstroBox skips the standard download and instead invokes that plugin, passing the resource, target device, and author-defined data to it.

Typical use cases:

- The resource requires **redemption** (redeem code, license key, activation code) before providing the package—the plugin guides the user through redemption and then enqueues the package for installation.
- Packages are distributed from the author's own server rather than through AstroBox resource sources.
- Additional checks or preparation are needed prior to installation.

Requires a **Level 4** plugin whose target world exports `resource-install`.

## Writing the Resource Manifest

Add `pluginInstall` inside `ext`:

```json
{
  "ext": {
    "pluginInstall": {
      "plugin": "my-plugin",
      "data": { "sku": "abc" },
      "fallback": "block"
    }
  }
}
```

| Field | Description |
|---|---|
| `plugin` | Required. Plugin name, matching `name` in the plugin manifest. Must be a valid plugin directory name (cannot contain `/`, `\`, `:`, or control characters; cannot be `.` or `..`; cannot end with a dot; max length 128) |
| `data` | Optional. Arbitrary JSON passed verbatim to the plugin; **cannot exceed 16 KiB** once serialized (in UTF-8 bytes). Not interpreted by the host |
| `fallback` | Optional, `block` (default) or `download`. Behavior when the plugin is unavailable (not installed, disabled, failed to start, or client too old): `block` prompts the user and stops; `download` falls back to standard download |

An invalid declaration (invalid plugin name, `data` exceeding the size limit, etc.) is **ignored entirely by the client**, as if omitted—clicking the button falls back to standard download.
When publishing via [AstroBox CreatorConsole](/en/docs/creator-tools), the form includes a "Plugin-Handled Installation" section: you can pick a plugin directly from the plugin marketplace, invalid declarations are blocked before publishing, and the form warns immediately if the specified plugin is not in the marketplace or its marketplace version is below API Level 4. Reviewers also verify this during review (resources configured to block will be rejected if the plugin is unavailable).

> **The resource manifest is public**—anyone can read `data`. Do not put secrets or private tokens in it.

Takeover applies to the Download/Install button on the resource page, **and also when the resource is installed together with another resource as a bundled dependency**: the host hands it over to the plugin first as well.
If the plugin returns `redeem`, or the user has not installed the plugin yet, the entire bundled installation stops (none of the other dependencies or the main resource are enqueued) so the user can complete the action and click again;
if the plugin returns `failed` or is unavailable, the bundled installation dialog displays the reason so the user can adjust their selection and retry.

**Batch updates, silent forced updates, and collection "Enqueue All" actions are never taken over**: resources using takeover always require the user to click the button on the resource page directly (collection "Enqueue All" skips them), and the host will not bypass the plugin to download them for you.

## Implementing the Handler in Your Plugin

Switch the target world to `psys-world-v4-resource-install`, which adds one export on top of the base world:

```wit
world psys-world-v4-resource-install {
  include psys-world-v4;
  export astrobox:psys-plugin-v4/resource-install;
}
```

```wit
record install-request {
    request-id: string,        // Unique ID for this click, for log correlation only
    provider: string,          // Source hosting the resource
    resource-id: string,
    resource-name: string,
    resource-type: string,     // quick_app / watchface / firmware / canopus / res_pack / abp / music
    download-key: string,      // Currently selected download item key (device codename)
    version: string,
    version-code: option<u32>,
    device-addr: string,       // Target device address
    is-update: bool,           // Whether updating an already-installed version
    data: string,              // JSON text from ext.pluginInstall.data, or "null" if omitted
}

variant install-outcome {
    queued,
    redeem(string),
    pass,
    failed(string),
}

on-install: async func(request: install-request) -> install-outcome;
```

### Choosing a Return Value

| Return Value | Host Behavior |
|---|---|
| `queued` | The plugin has enqueued the task (`queue.enqueue-install`) or finished transferring on its own. The host shows "Started" and skips the standard download |
| `redeem(msg)` | The user must redeem on the plugin page first. The host displays `msg` (can be empty, in which case default copy is used) and **navigates to the plugin page**. Save the request context before returning so the page can continue the flow when rendered |
| `pass` | This request does not need plugin handling; the host proceeds with the standard download |
| `failed(msg)` | Failed; `msg` is shown to the user as the reason |

The timeout is **3 minutes**, after which it is treated as failed—since the user is waiting on the UI, avoid long-running work inside the handler; for long transfers, enqueue the task and return `queued`.

### Example (Rust)

```rust
wit_bindgen::generate!({ path: "wit", world: "psys-world-v4-resource-install", generate_all });

use crate::exports::astrobox::psys_plugin_v4::resource_install::{Guest, InstallOutcome, InstallRequest};

impl Guest for Plugin {
    async fn on_install(request: InstallRequest) -> InstallOutcome {
        // `data` comes from the resource manifest: treat it as untrusted input—parse as data only, never build paths or commands from it.
        let Ok(data) = serde_json::from_str::<serde_json::Value>(&request.data) else {
            return InstallOutcome::Failed("Invalid resource configuration".into());
        };
        let Some(sku) = data.get("sku").and_then(|v| v.as_str()) else {
            return InstallOutcome::Pass;
        };

        if !my_store::is_redeemed(sku).await {
            remember_pending(&request); // Save context so the plugin page can resume the flow on render
            return InstallOutcome::Redeem("Please enter your redemption code on the plugin page first".into());
        }

        match download_package(sku).await {
            Ok(path) => match queue::enqueue_install(queue::InstallTask {
                name: request.resource_name,
                description: None,
                icon: None,
                device_addr: request.device_addr,
                res_type: queue::ResourceType::Watchface,
                source: queue::InstallSource::File(path),
                watchface_id: None,
            })
            .await
            {
                Ok(_) => InstallOutcome::Queued,
                Err(reason) => InstallOutcome::Failed(reason),
            },
            Err(reason) => InstallOutcome::Failed(reason),
        }
    }
}
```

## What Happens If the User Hasn't Installed the Plugin

When `fallback` is `block`, the host looks up the plugin in the plugin marketplace and asks whether the user wants to install it in one click; once installed, it prompts the user to click the button again.
If the plugin cannot be found, is disabled, or fails to start, the host only shows a prompt and does not download the resource.

## Compatibility

This is a new native-shell interface and **does not exist in older clients**: clicking the button on an older client will show "Not supported in the current version" (or fall back directly to standard download if `fallback` is `download`). Authors who want older clients to still work should set `fallback` to `download` and ensure the standard package itself is usable.

## Security

- The host only guarantees that `data` is valid JSON under 16 KiB and never interprets its contents—treat it as untrusted input from the internet.
- Resource review specifically verifies that the target plugin is available in the plugin marketplace, that `data` is reasonable, and that the standard download package complies with guidelines.
- Tasks created by the plugin via `queue.enqueue-install` and data sent via `mass.send` still go through their own permission prompts; **taking over installation does not grant any permissions on the user's behalf**.

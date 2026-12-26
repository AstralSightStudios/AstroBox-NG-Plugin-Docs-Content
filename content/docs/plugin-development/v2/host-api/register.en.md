---
title: Register Interface
---

Registers plugin capabilities with the host, such as message reception, deeplinks, providers, and device detail page cards.

## Interface Definition

```wit
interface register {
    record transport-recv-filer {
        xiaomi-vela-v5-channel-id: u32,
        xiaomi-vela-v5-protobuf-typeid: u32,
    }

    enum provider-type {
        URL,
        CUSTOM
    }

    enum card-type {
        ELEMENT,
        TEXT
    }

    register-transport-recv: func(addr: string, filter: transport-recv-filer) -> future<result>;
    register-interconnect-recv: func(addr: string, pkg-name: string) -> future<result>;
    register-deeplink-action: func() -> future<result>;
    register-provider: func(name: string, provider-type: provider-type) -> future<result>;
    register-card: func(card-type: card-type, id: string, name: string) -> future<result>;
}
```

## Types

### transport-recv-filer

- This is the exact name in the WIT definition. Although it looks like a typo, the current interface name is indeed `transport-recv-filer`, and generated bindings will typically name it `TransportRecvFiler`.
- `xiaomi-vela-v5-channel-id`: Vela V5 channel ID.
- `xiaomi-vela-v5-protobuf-typeid`: Vela V5 Protobuf type ID.

### provider-type

- `URL`: URL-based provider.
- `CUSTOM`: Custom provider.

### card-type

- `ELEMENT`: Element card, used with `ui::render(id, el)` or `ui-v3::render(id, el)`.
- `TEXT`: Plain-text card, used with `ui::render-to-text-card`.

## Functions

### register-transport-recv

Subscribes to messages sent from the device according to the specified filter. Once registered, the plugin receives `transport-packet` events in `on_event`.

- Parameters:
  - `addr: string` Device address.
  - `filter: transport-recv-filer` Reception filter criteria.
- Returns: `future<result>`.

### register-interconnect-recv

Subscribes to Interconnect messages sent from a quick app on the device according to the specified filter. Once registered, the plugin receives `interconnect-message` events in `on_event`.

- Parameters:
  - `addr: string` Device address.
  - `pkg-name: string` Quick app package name.
- Returns: `future<result>`.

### register-deeplink-action

Subscribes to plugin deeplink events. Once registered, when a browser opens `astrobox://open?source=openPlugin&pluginName=<plugin_name>&data=<plugin_data>` and launches AstroBox, the plugin receives a `deeplink-action` event in `on_event`, with the `data` string passed as `event-payload`. Can only be subscribed once.

- Returns: `future<result>`.
- Description: Registers the plugin as the deeplink action handler.

### register-provider

Registers a community source provider. When the type is `URL`, the host treats it directly as a remote source; when the type is `CUSTOM`, the host calls back into the plugin with a `provider-action` event on community source operations so you can return data yourself. Multiple providers can be registered.

- Parameters:
  - `name: string` Provider name.
  - `provider-type: provider-type` Provider type.
- Returns: `future<result>`.

### register-card

Registers a device detail page card. When the type is `TEXT`, only plain text can be rendered; when the type is `ELEMENT`, you can call UI interfaces during `on_card_render` or `on_ui_render` to render an element card. Multiple detail page cards can be registered.

- Parameters:
  - `card-type: card-type` Card type.
  - `id: string` Card identifier.
  - `name: string` Card display name.
- Returns: `future<result>`.

In addition to being added to the device page, registered cards can also be placed by users on the home page (the one or two rows of compact cards below the greeting) via the **Custom Quick Area** on the Explore page:

- `ELEMENT` cards are rendered by the plugin itself, spanning two columns wide and one or two rows tall (one row is roughly 69px high). Space is tight, so include only the most essential information and one or two actions without relying on scrolling.
- `TEXT` cards display the card name and the single line of text provided by the plugin, making them ideal for at-a-glance status such as "Today's Steps" or "Next Class".
- The home page does not require a device to be online, so cards are still shown when no device is connected. If a card needs a device to produce content, render a clear placeholder instead of leaving it blank.

Users can also place the **plugin itself** into the Quick Area to open the plugin with a single tap—this requires no extra work from the plugin.

## Permissions

- `register-transport-recv` requires declaring `register_transport_recv`
- `register-interconnect-recv` requires declaring `register_interconnect_recv`
- `register-deeplink-action` requires declaring `register_deeplink_action`
- `register-provider` requires declaring `register_provider`
- `register-card` currently requires no additional permissions

If the required permission is not declared or the user denies authorization, the first four functions above all return `Err(())`.

## Notes

- Currently, these functions mainly write registration entries into `register_state` in the plugin runtime's memory.
- `register-interconnect-recv` currently performs exact matching on "device address + package name" and does not support wildcards.
- `register-deeplink-action` can only be registered successfully once; a second call returns `Err(())`.

## Examples

```rust tab="Rust"
use crate::astrobox::psys_host;

pub async fn register_plugin_capabilities(addr: &str) -> Result<(), ()> {
    psys_host::register::register_interconnect_recv(addr, "com.example.remote").await?;
    psys_host::register::register_card(
        psys_host::register::CardType::Element,
        "status-card",
        "Status Panel",
    )
    .await?;
    Ok(())
}
```

```go tab="Go"
package plugin

import (
	"errors"
	register "astroboxplugin/bindings/astrobox_psys_host_register"
)

func registerPluginCapabilities(addr string) error {
	ret := register.RegisterInterconnectRecv(addr, "com.example.remote").Read()
	if ret.IsErr() {
		return errors.New("register-interconnect-recv failed")
	}

	ret = register.RegisterCard(
		register.CardTypeElement,
		"status-card",
		"Status Panel",
	).Read()
	if ret.IsErr() {
		return errors.New("register-card failed")
	}

	return nil
}
```

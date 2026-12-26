---
title: Appearance Preference & Safe Area
description: Follow AstroBox's light or dark appearance on initial render, subscribe to theme changes, and reserve space for the floating top bar and system safe areas.
---

A user may set their OS to dark mode while choosing light mode inside AstroBox. Hosts that support appearance synchronization pass the final resolved `"light"` or `"dark"` mode to the plugin. Even when the user chooses "Follow System", the web page receives the resolved color mode.

## Initial Render & Subsequent Switches

| Timing | How to Read | Purpose |
| --- | --- | --- |
| When the web page starts parsing | `window.__ASTROBOX_WEB_APPEARANCE__` | Initial value injected by the host; suitable for selecting a theme before first paint |
| Connection ready & subsequent changes | `web.on("astrobox.appearance", listener)` | Listener argument is directly `"light"` or `"dark"` |
| Legacy hosts without a valid appearance value | `matchMedia("(prefers-color-scheme: dark)")` | Falls back to the WebView color preference, which may differ from the mode manually selected in AstroBox |

Appearance synchronization depends on the host build. Check the actual value rather than relying solely on `api_level`. Do not assume the injected initial variable updates when settings change, and do not overwrite a received host appearance every time the OS theme changes.

### 1. Set Colors Before First Paint

Place the following script and styles in `<head>` of `web/index.html` before your web modules. Background gradients, text, cards, and native controls all share the active theme.

```html
<script>
  (() => {
    const initial = window.__ASTROBOX_WEB_APPEARANCE__;
    const fallback = matchMedia("(prefers-color-scheme: dark)").matches
      ? "dark" : "light";
    document.documentElement.dataset.appearance =
      initial === "light" || initial === "dark" ? initial : fallback;
  })();
</script>
<style>
  :root {
    color-scheme: light;
    --canvas: #f7f8fa;
    --tint: #e1edf9;
    --surface: #ffffff;
    --text: #1c2331;
    --ab-v5-nav-background: var(--canvas);
    --ab-v5-nav-text: var(--text);
    --ab-v5-nav-surface: var(--surface);
  }
  :root[data-appearance="dark"] {
    color-scheme: dark;
    --canvas: #14171d;
    --tint: #202f44;
    --surface: #272c36;
    --text: #f1f4fa;
  }
  body {
    margin: 0;
    min-height: 100vh;
    color: var(--text);
    background-color: var(--canvas);
    background-image: linear-gradient(135deg, var(--tint), transparent 65%);
  }
  .card { background-color: var(--surface); }
</style>
```

When using a custom gradient, setting `background-color` separately in subsequent rules preserves `background-image`. Writing `background: var(--canvas)` on the same element would use the shorthand and clear the gradient.

### 2. Listen for Changes with the Existing Client

Place the following helper in your web module and invoke it immediately after creating `web`. This registers the listener before the handshake completes so you do not miss the initial ready event.

```js
export function bindAppearance(web) {
  const root = document.documentElement;
  const media = window.matchMedia("(prefers-color-scheme: dark)");
  const valid = value => value === "light" || value === "dark";
  let hostMode = window.__ASTROBOX_WEB_APPEARANCE__;

  function update() {
    const mode = valid(hostMode) ? hostMode : (media.matches ? "dark" : "light");
    if (root.dataset.appearance !== mode) root.dataset.appearance = mode;
  }

  const off = web.on("astrobox.appearance", value => {
    if (!valid(value)) return;
    hostMode = value;
    update();
  });
  media.addEventListener("change", update);
  update();

  return () => {
    off();
    media.removeEventListener("change", update);
  };
}
```

```js
const unbindAppearance = bindAppearance(web);
window.addEventListener("pagehide", unbindAppearance, { once: true });
```

The backend can also read the current appearance via `host.os.appearance()` or `astrobox::psys_host_v4::os::appearance().await` in Rust. If your plugin also has a custom appearance query request, a delayed response might reflect an older setting than the user's latest choice. Once you receive a valid host event, ignore stale query results. `web.request("appearance")` only works if your plugin implements that method itself.

## Reserve Safe Areas for Controls

Current hosts measure the plugin container's position relative to the top bar and calculate any system safe area not yet consumed by outer layouts. All four values are in CSS pixels. The top inset already accounts for the floating top bar, so do not add another fixed title-bar height.

Let backgrounds extend to the window edges and apply safe-area padding to your content container. When using `navigation.css`, the default navigation container already handles padding on all four sides; for custom layouts, refer to the styles below.

```css
.content {
  box-sizing: border-box;
  min-height: 100vh;
  padding:
    calc(var(--astrobox-safe-area-top, 0px) + 12px)
    calc(var(--astrobox-safe-area-right, 0px) + 16px)
    calc(var(--astrobox-safe-area-bottom, 0px) + 12px)
    calc(var(--astrobox-safe-area-left, 0px) + 16px);
}
```

Initial CSS variables are injected by the host. After the Web client is created, the SDK updates those variables on the root element whenever safe areas change. Fixed-position bottom bars are outside normal content padding, so they must account for `--astrobox-safe-area-bottom` separately and leave enough bottom clearance for scrollable content.

Canvas or custom-drawn layouts can synchronize safe areas in JavaScript. `onSafeAreaChange` only notifies on subsequent changes, so read the initial snapshot first.

```js
function observeLayout(web, layout) {
  layout(web.getSafeArea());
  return web.onSafeAreaChange(({ top, right, bottom, left }) => {
    layout({ top, right, bottom, left });
  });
}
```

Call the function returned by `observeLayout` on teardown. During debugging, set the OS and AstroBox to opposite color modes and check initial launch, toggling while the window stays open, "Follow System", rotation, and zoom. If the page briefly flashes light and then turns dark, look first for duplicate theme listeners, stale async state responses, and hardcoded card background colors.

See [WebUI injection and push logic](https://github.com/AstralSightStudios/AstroBox-NG-WebUI/blob/main/src/components/plugin/PluginWebFrame.tsx) and [safe-area measurement](https://github.com/AstralSightStudios/AstroBox-NG-WebUI/blob/main/src/pages/plugin/features.tsx).

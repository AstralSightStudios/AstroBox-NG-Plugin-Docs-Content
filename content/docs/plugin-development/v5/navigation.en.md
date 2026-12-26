---
title: Page Navigation and Back Button
description: Manage tabs, detail pages, and page lifecycles with an in-memory router so the AstroBox header displays titles and handles back navigation.
---

Multi-page interactions in a V5 web UI can take place inside a single iframe. `createRouter` manages the page stack, and `mountNavigation` provides an optional DOM renderer. When you pass in the shared Web client, hosts that support navigation synchronize the title and back-button state.

## Two Tabs and One Detail Page

Continuing from the [Quickstart project](/en/docs/plugin-development/v5/quickstart), replace the `body` of `web/index.html` with the following markup. Replace the quickstart page styles with `html, body, #app { height: 100%; margin: 0; }` so the navigation container gets full height and handles safe areas itself.

```html
<body>
  <div id="app"></div>
  <script type="module" src="./main.js"></script>
</body>
```

Save the following code as `web/main.js`. If the page only uses routing, you can skip creating the Web client during regular browser previews. Previews require a bundler to resolve module imports first.

```js
import { createRouter } from "@astrobox/plugin-v5/navigation";
import { mountNavigation } from "@astrobox/plugin-v5/navigation/dom";
import { connectAstroboxWeb } from "@astrobox/plugin-v5/web";
import "@astrobox/plugin-v5/navigation.css";

const web = window.__ASTROBOX_WEB_SESSION__ ? connectAstroboxWeb() : undefined;
const router = createRouter({
  initialRoute: "home",
  routes: {
    home: { title: "Device List", tab: "Devices" },
    detail: { title: "Device Details" },
    settings: { title: "Settings", tab: "Settings" }
  }
});

const unmount = mountNavigation(document.getElementById("app"), router, {
  web,
  backLabel: "Back",
  tabBarLabel: "Main Navigation",
  pages: {
    home({ container, router }) {
      const button = document.createElement("button");
      button.className = "ab-v5-nav__button";
      button.textContent = "View Device A";
      button.onclick = () => router.navigateTo("detail", { id: "A" });
      container.append(button);
    },
    detail({ container, route }) {
      container.textContent = "Current device " + route.params.id;
    },
    settings({ container }) {
      container.textContent = "Plugin Settings";
    }
  }
});

window.addEventListener("pagehide", () => {
  unmount();
  web?.close();
}, { once: true });
```

After clicking "View Device A", the header title changes to "Device Details". Clicking the host back button returns to the list. Switching to "Settings" makes the settings page the new stack root. Reopening the plugin after closing starts from `initialRoute`.

## Routing Rules

Route names may only contain ASCII letters, digits, underscores, and hyphens. `title` defaults to the route name. Declaring a non-empty `tab` label registers the route as a tab page. `params` must be an object whose keys and values are all strings, and it is copied into a read-only snapshot when pushed onto the stack.

| Method | Effect on the Page Stack |
| --- | --- |
| `navigateTo(name, params?)` | Pushes a regular page; multiple instances of the same route are allowed |
| `redirectTo(name, params?)` | Replaces the top of the stack with a new regular page |
| `navigateBack(delta = 1)` | Pops the specified number of pages, keeping at least the root page. `delta` must be a positive safe integer |
| `switchTab(name)` | Accepts only tab route names. If the target is already the stack root, preserves that instance and clears pages above it; switching to another tab creates a new stack root |
| `reLaunch(name, params?)` | Clears the page stack and creates a new regular or tab page as the root, recreating it even if it has the same name |

These methods execute synchronously and return `true` when the stack changes. Calling `navigateBack` at the stack root or switching to the current tab's home page returns `false`. Unknown routes, invalid parameters, or opening a tab page with `navigateTo` throws an error.

## Integrating the Host Settings Button

Add `"enableSettingsButton": true` to the plugin manifest. When the user clicks the settings button in the header, the host notifies the backend via `plugin-message`. Merge the following branch into your backend's `onEvent`:

```js
export function onEvent(kind, event, host) {
  if (kind === "plugin-message" && event?.host === true &&
      event.eventName === "settings-btn-clicked") {
    host.emit("settings.open", null);
  }
}
```

Subscribe to `settings.open` after creating `router` in the web example above. Since the settings page here is a tab, call `switchTab`; if your settings page is a regular detail page, use `navigateTo` instead.

```js
const offSettings = web?.on("settings.open", () => router.switchTab("settings"));
window.addEventListener("pagehide", () => offSettings?.(), { once: true });
```

## Lifecycle and Custom Renderers

A page factory runs the first time a route instance is shown. A list page covered by a detail page keeps its DOM alive. The factory can return an object like the one below, or directly return an unmount function.

```js
function activityPage({ container }) {
  let timer;
  const update = () => { container.textContent = new Date().toLocaleTimeString(); };
  const stop = () => clearInterval(timer);
  return {
    onShow() { update(); timer = setInterval(update, 1000); },
    onHide: stop,
    onUnload: stop
  };
}
```

- **Default renderer**: `showHeader` controls the preview header and action bar, and `showTabBar` controls the tab bar. `tabIcons` configures `src` and `selectedSrc` per route name. `animatePages: false` disables transitions; by default, the system's reduced-motion preference is respected.
- **Custom renderer**: Use `router.getSnapshot()` to read `current`, `stack`, and `canGoBack`. `router.subscribe(listener)` only notifies on subsequent changes, so read the snapshot actively on initial render. Call `web.bindNavigation(router)` to bind with the host, and call the cleanup functions returned by both `subscribe` and `bindNavigation` on unmount.
- **Avoid duplicate binding**: When using `mountNavigation` with `web`, the renderer already handles navigation binding. Reuse the same client across page transitions. When running on older hosts that do not support header synchronization, keep an in-page back button available.

`@astrobox/plugin-v5/navigation.css` already handles [all four safe-area edges](/en/docs/plugin-development/v5/appearance). To customize colors, override CSS variables such as `--ab-v5-nav-background`, `--ab-v5-nav-text`, `--ab-v5-nav-surface`, and `--ab-v5-nav-accent` on the container.

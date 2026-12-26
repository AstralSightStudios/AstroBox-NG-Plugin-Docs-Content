---
title: Package Your First Plugin
description: Start from an empty directory and package an importable Echo plugin using a JavaScript backend and the Web SDK.
---

This plugin requests no permissions. Clicking "Send" once causes the page to display both the backend's **return value** and its **pushed event**. Seeing your input appear in both places confirms bidirectional communication is working.

## Set Up the Environment

Prepare Git and Node.js (20.19+ in the 20.x line, or 22.12+). Run the following commands in the same terminal. The SDK is distributed with the plugin system source code and installed from a local directory.

```sh
git clone --depth 1 https://github.com/AstralSightStudios/AstroBox-NG-Module-PluginSystem.git
mkdir hello-v5
cd hello-v5
npm init -y
npm install --save-dev --install-links ../AstroBox-NG-Module-PluginSystem/sdk/v5
mkdir backend web
```

If you already have the plugin system source, skip cloning and replace the install path with your own `sdk/v5` path. You can also start from the official [JavaScript](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-JS), [Python](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Python), or [Rust](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Rust) templates.

Create the following four files under `hello-v5`:

```text
hello-v5/
├── manifest.json
├── backend/
│   └── main.mjs
└── web/
    ├── index.html
    └── main.js
```

## 1. Declare Entry Points

Save the following as `manifest.json`. The example leaves `icon` empty; before publishing, replace it with the relative path to an actual icon file.

```json
{
  "name": "Hello V5",
  "version": "0.1.0",
  "description": "Demonstrates web requests and backend events",
  "author": "Example",
  "website": "",
  "icon": "",
  "api_level": 5,
  "wasi_version": 0,
  "runtime": "javascript",
  "entry": "backend/main.mjs",
  "web_entry": "web/index.html",
  "permissions": []
}
```

## 2. Write the Backend

Export the request handler from `backend/main.mjs`. The method name `echo` and event topic `echo.received` are defined by this plugin. Throwing an error rejects the web page's request.

```js
export function onWebRequest(method, payload, host) {
  if (method !== "echo") throw new Error("Unknown method");
  if (typeof payload !== "string" || payload.length > 200) {
    throw new Error("Please enter text of at most 200 characters");
  }
  host.emit("echo.received", payload);
  return { echo: payload };
}
```

## 3. Write the Web Page

Save the page as `web/index.html`. Module scripts are inlined during packaging. The `--astrobox-safe-area-*` variables reserve space for the host header and [system safe areas](/en/docs/plugin-development/v5/appearance).

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Hello V5</title>
  <style>
    :root { color-scheme: light dark; font: 16px system-ui; }
    body {
      margin: 0;
      overflow-wrap: anywhere;
      padding:
        calc(var(--astrobox-safe-area-top, 0px) + 1rem)
        calc(var(--astrobox-safe-area-right, 0px) + 1rem)
        calc(var(--astrobox-safe-area-bottom, 0px) + 1rem)
        calc(var(--astrobox-safe-area-left, 0px) + 1rem);
    }
    input, button { font: inherit; padding: .5rem; max-width: 100%; box-sizing: border-box; }
  </style>
</head>
<body>
  <label>Message <input id="message" maxlength="200" value="Hello, AstroBox"></label>
  <button id="send" disabled>Send</button>
  <p>Reply <output id="reply">Waiting to send</output></p>
  <p>Event <output id="event">Waiting for push</output></p>
  <p id="status" role="status">Connecting...</p>
  <script type="module" src="./main.js"></script>
</body>
</html>
```

Save the following code as `web/main.js`. Subscribe to events before enabling the button so the page still receives events pushed by the backend before the response returns.

```js
import { connectAstroboxWeb } from "@astrobox/plugin-v5/web";

const byId = id => document.getElementById(id);
const send = byId("send");
const status = byId("status");

async function start() {
  const web = connectAstroboxWeb();
  const off = web.on("echo.received", value => {
    byId("event").textContent = value;
  });
  window.addEventListener("pagehide", () => {
    off();
    web.close();
  }, { once: true });

  await web.ready;
  status.textContent = "Connected";
  send.disabled = false;
  send.addEventListener("click", async () => {
    send.disabled = true;
    try {
      const result = await web.request("echo", byId("message").value);
      byId("reply").textContent = result.echo;
      status.textContent = "Sent successfully";
    } catch (error) {
      status.textContent = error.message;
    } finally {
      send.disabled = false;
    }
  });
}

start().catch(error => {
  status.textContent = "Connection failed: " + error.message;
});
```

## 4. Package and Import

Run the following command in the `hello-v5` directory:

```sh
npx astrobox-pack pack . --web web/index.html --out dist/hello-v5.abp
```

1. Import `dist/hello-v5.abp` into an AstroBox build that supports API Level 5, enable it, and open **Hello V5**.
2. Wait until the status shows "Connected", then click "Send". Both the reply and event lines will display "Hello, AstroBox".
3. Edit the input and send again; both lines should show the new text. Closing and reopening the window resets both lines to waiting, as events have no historical replay.

Opening the HTML directly in a browser lacks the host session and cannot test the connection. If you run into a blank screen or a permanently disabled button, see [Debugging & Troubleshooting](/en/docs/plugin-development/v5/troubleshooting).

Next, you can keep the web page and swap the backend to [Python](/en/docs/plugin-development/v5/scripts) or [Rust](/en/docs/plugin-development/v5/component), or replace `echo` with [device queries](/en/docs/plugin-development/v5/host-api/device).

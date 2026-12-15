---
title: 打包第一个插件
description: 从空目录开始，用 JavaScript 后端和 Web SDK 打包可导入的 Echo 插件。
---

这个插件不申请权限。点击一次“发送”，页面会分别显示后端的**返回值**和**推送事件**。两处都显示输入内容，就跑通了双向通信。

## 准备环境

准备 Git 和 Node.js（20.19 及以上的 20.x，或 22.12 及以上）。以下命令在同一个终端执行。SDK 随插件系统源码提供，从本地目录安装。

```sh
git clone --depth 1 https://github.com/AstralSightStudios/AstroBox-NG-Module-PluginSystem.git
mkdir hello-v5
cd hello-v5
npm init -y
npm install --save-dev --install-links ../AstroBox-NG-Module-PluginSystem/sdk/v5
mkdir backend web
```

如果已有插件系统源码，可以跳过克隆，将安装路径换成自己的 `sdk/v5`。也可以从官方的 [JavaScript](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-JS)、[Python](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Python) 或 [Rust](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Rust) 模板开始。

在 `hello-v5` 下创建以下四个文件。

```text
hello-v5/
├── manifest.json
├── backend/
│   └── main.mjs
└── web/
    ├── index.html
    └── main.js
```

## 1. 声明入口

将下面的内容保存为 `manifest.json`。示例将 `icon` 留空，发布前可换成真实图标文件的相对路径。

```json
{
  "name": "Hello V5",
  "version": "0.1.0",
  "description": "演示网页请求和后端事件",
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

## 2. 编写后端

在 `backend/main.mjs` 中导出请求处理函数。方法名 `echo` 和事件主题 `echo.received` 由这个插件约定。抛出异常时，网页的请求会被拒绝。

```js
export function onWebRequest(method, payload, host) {
  if (method !== "echo") throw new Error("未知方法");
  if (typeof payload !== "string" || payload.length > 200) {
    throw new Error("请输入不超过 200 个字符的文本");
  }
  host.emit("echo.received", payload);
  return { echo: payload };
}
```

## 3. 编写网页

把页面保存为 `web/index.html`。模块脚本会在打包时内联。`--astrobox-safe-area-*` 变量给宿主顶栏和[系统安全区](/docs/plugin-development/v5/appearance)留出空间。

```html
<!doctype html>
<html lang="zh-CN">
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
  <label>内容 <input id="message" maxlength="200" value="你好，AstroBox"></label>
  <button id="send" disabled>发送</button>
  <p>返回值　<output id="reply">等待发送</output></p>
  <p>事件　<output id="event">等待推送</output></p>
  <p id="status" role="status">正在连接…</p>
  <script type="module" src="./main.js"></script>
</body>
</html>
```

将下面的代码保存为 `web/main.js`。先监听事件，再启用按钮。这样即使后端在返回结果前推送事件，页面也能收到。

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
  status.textContent = "已连接";
  send.disabled = false;
  send.addEventListener("click", async () => {
    send.disabled = true;
    try {
      const result = await web.request("echo", byId("message").value);
      byId("reply").textContent = result.echo;
      status.textContent = "发送成功";
    } catch (error) {
      status.textContent = error.message;
    } finally {
      send.disabled = false;
    }
  });
}

start().catch(error => {
  status.textContent = "连接失败，" + error.message;
});
```

## 4. 打包并导入

在 `hello-v5` 目录执行以下命令。

```sh
npx astrobox-pack pack . --web web/index.html --out dist/hello-v5.abp
```

1. 在支持 API Level 5 的 AstroBox 中导入 `dist/hello-v5.abp`，启用并打开 **Hello V5**。
2. 等到状态显示“已连接”，点击“发送”。返回值和事件都会显示“你好，AstroBox”。
3. 修改输入再发送一次。两行应显示新内容。关闭再打开窗口时，两行会回到等待状态，事件没有历史回放。

直接在浏览器打开 HTML 缺少宿主会话，无法测试连接。遇到白屏或按钮一直不可用，参见[调试与排错](/docs/plugin-development/v5/troubleshooting)。

接下来可以保留网页，把后端换成 [Python](/docs/plugin-development/v5/scripts) 或 [Rust](/docs/plugin-development/v5/component)，也可以将 `echo` 换成[设备查询](/docs/plugin-development/v5/host-api/device)。

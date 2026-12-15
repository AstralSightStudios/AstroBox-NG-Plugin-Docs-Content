---
title: 网络与应用内浏览器
description: 区分网页沙箱、后端出站 HTTP、本地 HTTP 服务、WebSocket 与组件的 WASI Socket 能力。
---

先决定由哪一端发起连接。V5 网页运行在沙箱内，业务网络操作放在后端。网页与自身后端的通信直接用 [Web SDK](/docs/plugin-development/v5/web)，无需启动本地服务器。

| 需求 | 使用的接口 | 后端 |
| --- | --- | --- |
| 主动读取 HTTP 资源 | `wasi:http`，例如 Rust 的 `waki` 客户端 | 组件 |
| 接收外部工具的 HTTP 请求 | `http-server` 和 HTTP 回调 | 组件、JavaScript、Python |
| 与服务端建立 WebSocket | `websocket` | 组件、JavaScript、Python |
| 打开可交互的网页 | `browser` | 组件、JavaScript、Python |
| 原始 TCP、UDP 或 DNS | `wasi:sockets@0.3.0` | 组件 |

## 向外发起 HTTP 请求

当前组件运行时提供 WASI HTTP 的 Preview 2 和 Preview 3 接口。以 `wasm32-wasip2` 为目标的 Rust 组件可用兼容 `wasi:http/outgoing-handler` 的客户端。检查状态码、内容类型和实际读取的字节数，下载大文件时按块处理并写入[后端目录](/docs/plugin-development/v5/storage)。

内置脚本的 `host.httpServer` 用来**接收**请求，V5 的脚本接口目录没有通用 `host.fetch`。网页的 `fetch` 即便指向本机回环地址也受内容安全策略限制。设计插件时，若核心功能依赖主动 HTTP 下载，应先确定后端可用的客户端。

## 本地 HTTP 服务

在清单中声明 `http-server`。下例使用操作系统分配的端口，仅监听回环地址。启动后在插件日志中查看实际地址，向该地址的 `/health` 发出 GET 请求可得到 `ok`。

```js
export function onLoad(host) {
  const server = host.httpServer.start({ port: 0, bindAllInterfaces: false });
  console.log("服务地址", server.url);
}

export function onHttpRequest(serverId, request, host) {
  if (request.method !== "GET" || request.path !== "/health") {
    return { status: 404, headers: [], body: new Uint8Array() };
  }
  return {
    status: 200,
    headers: [{ name: "Content-Type", value: "text/plain; charset=utf-8" }],
    body: new Uint8Array([111, 107])
  };
}
```

- `start` 返回 `{ id, host, port, url }`。`listServers()` 列出本插件的服务，`stop(id)` 停止对应实例。`bindAllInterfaces: true` 会扩大可访问范围，同时需要 `http-server.lan` 权限。
- 请求包含 `method`、`path`、`query`、`headers`、`body`。请求和响应的头字段是 `{ name, value }` 数组，正文是字节。Python 使用 `bytes`，例如 `b"ok"`。
- 脚本实现 `onHttpRequest` 或 `on_http_request`。组件需额外[导出 HTTP 回调](/docs/plugin-development/v5/host-api)。同一脚本实例串行执行，避免在启动服务的回调内等待自己的 HTTP 处理函数。

## WebSocket 客户端

`host.websocket.connect(options)` 返回连接 `id`、协商的 `protocol` 和响应 `headers`。调用时选择推送或拉取。以下函数供后端在需要时调用，`url` 使用插件自己的服务地址。

```js
export function openFeed(host, url) {
  const connection = host.websocket.connect({
    url,
    headers: [],
    protocols: [],
    eventName: "feed.incoming",
    timeoutMs: 5000,
    pingIntervalMs: null
  });
  return connection.id;
}

export function onEvent(kind, event, host) {
  if (kind !== "plugin-message" || event?.host !== true ||
      event.eventName !== "feed.incoming") return;
  const frame = JSON.parse(event.payload);
  if (frame.type === "text") {
    host.emit("feed.text", { id: frame.id, text: frame.data });
  }
}
```

| 操作 | 用法 |
| --- | --- |
| 发送 | `host.websocket.send(id, { tag: "text", val: "hello" })`，二进制使用 `binary` 和字节数组 |
| 推送 | 指定 `eventName`。如上例，宿主通过 `plugin-message` 送入后端。内层 `type` 为 `text`、`binary` 或 `closed`，二进制 `data` 使用 Base64 |
| 拉取 | 连接时设置 `eventName: null`，再调用 `host.websocket.receive(id, 3000n)`。超时返回 `null`，有消息时返回 `text`、`binary` 或 `closed` 变体 |
| 关闭 | `host.websocket.close(id, 1000, "done")`。关闭后清理保存的 ID |

同一个连接只使用一种接收方式。连接选项 `timeoutMs` 是 `u32`，拉取超时是 `option<u64>`，因此示例中分别使用 `5000` 和 `3000n`。脚本要继续处理网页请求时，优先使用推送或有界等待。

## 应用内浏览器

需要展示交互网页时，声明 `browser` 并在用户操作后调用 `host.browser.open(options)`。下面的配置打开指定说明页，返回值为浏览器实例 ID。

```js
function openHelp(host) {
  return host.browser.open({
    url: "https://example.org/",
    title: "使用说明",
    userAgent: null,
    interceptPrefixes: [],
    closeOnIntercept: false,
    ephemeral: true,
    width: null,
    height: null
  });
}
```

`navigate(id, url)` 在该实例中切换网页，`currentUrl(id)` 查询当前位置，`close(id)` 关闭。仅需使用系统默认浏览器打开链接时，可使用 `host.dialog.openUrl(url)`。系统支持情况取决于目标平台，调用时处理用户取消、窗口关闭和平台不可用。

## 组件的原始网络

在 WIT 绑定中选择 `psys-world-v5-sockets`，或把 `wasi:sockets/types@0.3.0` 与 `wasi:sockets/ip-name-lookup@0.3.0` 导入自己的 V5 world。按实际用途声明权限。

| 操作 | 权限 |
| --- | --- |
| TCP 出站连接 | `socket.tcp` |
| TCP 监听 | `socket.tcp.listen` |
| UDP | `socket.udp` |
| 访问本地或非公网地址、绑定非回环监听 | 对应操作权限之外还需 `socket.lan` |
| DNS 查询 | 需要 `socket.tcp` 或 `socket.udp`。没有 `socket.lan` 授权时会过滤非公网结果 |

V5 不提供旧的 `astrobox:psys-host-v4/socket` 和 Preview 2 原始 Socket。内置脚本也无法直接导入 WASI 0.3 Socket。迁移已有插件时，先确认业务能否使用 WebSocket 或 HTTP，确需原始网络时再选择组件方案。

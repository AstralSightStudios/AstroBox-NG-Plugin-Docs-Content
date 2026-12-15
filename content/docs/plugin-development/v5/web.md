---
title: Web SDK 与双向通信
description: 在沙箱网页中建立连接，发送 JSON 请求、订阅事件，处理超时和窗口销毁。
---

`@astrobox/plugin-v5/web` 是插件**网页**使用的模块。它将消息交给 AstroBox，宿主再调用当前插件的后端。网页不能直接访问脚本的 `host` 对象或组件的 WIT 导入。

## 每个网页创建一次连接

在网页入口调用一次 `connectAstroboxWeb` 创建客户端，并将它传给路由、页面和控件。以下代码可以用作 `web/client.js`。所有页面从同一个模块导入 `web`。

```js
import { connectAstroboxWeb } from "@astrobox/plugin-v5/web";

export const web = connectAstroboxWeb({ timeoutMs: 30000 });
window.addEventListener("pagehide", () => web.close(), { once: true });
```

客户端需要运行在 AstroBox 创建的 iframe 中。连接时 SDK 读取宿主注入的会话信息，完成握手后通过 `MessagePort` 传递请求、响应、事件、导航和安全区消息。使用 SDK 时无需自己监听 `window.message` 或保存会话字段。

| API | 作用 |
| --- | --- |
| `web.ready` | 握手完成时兑现的 Promise。握手失败、超时或连接提前关闭时拒绝 |
| `web.request(method, payload?)` | 自动等待握手，返回解析后的 JSON 值。省略载荷时发送 `null` |
| `web.on(topic, listener)` | 同步登记事件监听器，返回取消订阅函数。监听器直接收到解析后的值 |
| `web.getSafeArea()` | 读取当前四边安全区的副本 |
| `web.onSafeAreaChange(listener)` | 订阅[安全区变化](/docs/plugin-development/v5/appearance)，返回取消订阅函数 |
| `web.bindNavigation(router)` | 同步[路由标题与返回状态](/docs/plugin-development/v5/navigation)，返回解绑函数 |
| `web.close()` | 关闭连接、移除监听、解除导航绑定并拒绝未完成的请求 |

关闭某个子页面时只取消它的订阅。整个 iframe 销毁时再关闭共享客户端。一个已关闭的客户端无法重新使用。

## 请求和事件如何配合

用请求查询当前值或提交操作，用事件通知已打开的页面。以下模块配合上方的 `web/client.js` 和[入门示例](/docs/plugin-development/v5/quickstart)的后端使用。

```js
import { web } from "./client.js";

const off = web.on("echo.received", value => console.log("收到事件", value));
window.addEventListener("pagehide", off, { once: true });

export async function testEcho() {
  try {
    const reply = await web.request("echo", "你好");
    console.log("后端返回", reply.echo);
  } catch (error) {
    console.error("请求失败", error.message);
  }
}
```

上例在模块加载时登记监听，调用 `testEcho()` 才发送请求，网页退出时取消订阅。**事件和响应相互独立**，不要假定到达顺序，也不要用一次推送替代请求的返回值。需要最新状态的页面应先订阅变化，再主动请求一次初始数据。

| 同一次交互 | 网页代码 | 脚本后端 | 组件后端 |
| --- | --- | --- | --- |
| 请求 | `web.request("echo", "你好")` | `payload` 是字符串 `你好` | `payload` 是包含引号的 JSON 文本 `"你好"` |
| 成功 | `reply.echo` 得到 `你好` | 返回对象或字典 | 返回 JSON 文本 `{"echo":"你好"}` |
| 错误 | `catch` 中读取 `error.message` | 抛出异常 | 返回 `Err(错误文本)` |
| 推送 | `web.on("echo.received", listener)` | `host.emit(topic, value)` | `host::emit(topic, json_text)` |

`echo` 等业务方法由插件实现。网页无法用 `web.request("os.platform")` 自动调用同名宿主接口。后端应逐项检查方法、参数类型和允许的操作。来自设备和网络的文本建议用 `textContent` 渲染。

## 消息边界与耗时任务

下表列出当前 SDK、WebUI 和插件运行时分别实施的限制。发布时应以目标宿主版本为准。

| 范围 | 限制 |
| --- | --- |
| 方法名、主题名 | 1 至 96 个 ASCII 字符，只能用英文字母、数字、`.`、`_`、`:`、`-` |
| 请求、成功响应、事件的 JSON 文本 | 每条最多 256 KiB，按 UTF-8 字节数计算 |
| 网页连接 | 同时最多 8 个未完成请求，每秒最多 60 次请求 |
| 后端实例 | 最多 8 个未完成的网页请求，排入后端后等待响应最多 15 秒 |
| SDK 的 `timeoutMs` | 默认 30000 毫秒，握手和每次请求分别计时。可设为 1 至 2147483647 之间的整数 |

可以用 `new TextEncoder().encode(JSON.stringify(value)).byteLength` 估算大小。传输图片时，Base64 和外层 JSON 都会计入额度。大列表建议分页，文件可按偏移分块或只返回缩略图，避免在一条消息中发送整套资源。

调大 `timeoutMs` 无法延长后端的等待时间。耗时操作可以采用以下流程。

1. 网页发送 `sync.start`，后端校验输入、登记任务并尽快返回任务 ID。
2. 后端在后续事件或定时器中推进任务，按需推送 `sync.progress`，附带任务 ID。
3. 网页重新打开或超时时，调用 `sync.status` 查询状态。对于可能已经提交成功的写操作，先核对结果再重试。

这些方法名只是设计示例，需要插件自行实现。后台任务不要阻塞脚本回调等待下一条消息。

## 沙箱与资源

当前 WebUI 使用 `sandbox="allow-scripts"` 加载自包含 HTML。页面可以使用内联脚本和样式，图片、字体和媒体使用 `data:` 或 `blob:`。外部脚本、远程字体、网页直接 `fetch` 和直接建立 WebSocket 连接会被内容安全策略限制。

将静态资源按[打包指南](/docs/plugin-development/v5/manifest)内联。需要联网时，由后端调用适合的[网络接口](/docs/plugin-development/v5/host-api/network)。需跨窗口保留的数据交给[后端存储](/docs/plugin-development/v5/storage)。在当前文档内完成页面切换，避免用 `location.href` 替换整个 iframe。

可查阅 [Web SDK 类型声明](https://github.com/AstralSightStudios/AstroBox-NG-Module-PluginSystem/blob/main/sdk/v5/src/web.d.ts) 和 [WebUI 的 iframe 实现](https://github.com/AstralSightStudios/AstroBox-NG-WebUI/blob/main/src/components/plugin/PluginWebFrame.tsx)。

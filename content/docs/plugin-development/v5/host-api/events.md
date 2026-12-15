---
title: 事件、定时器与深链
description: 区分网页推送、插件广播和宿主事件，按七种事件类型解析载荷并登记定时器、深链和资源提供方。
---

同一个插件内，网页用 `web.request` 请求后端，后端用 `host.emit` 推送给网页。设备、定时器以及其他插件发来的消息则进入后端事件回调。区分这两条路径，可以避免在网页里一直等一个只发给后端的事件。

## 事件类型

JavaScript 的 `onEvent(kind, payload, host)` 和 Python 的 `on_event(kind, payload, host)` 接收下列字符串类型。脚本运行时尝试将外层载荷解析为 JSON，解析失败时保留字符串。Rust 的 `on_event(kind, payload)` 接收对应的 `EventType` 枚举和原始文本。

| `kind` | 来源和内容 |
| --- | --- |
| `device-action` | 设备连接状态变化。`action` 为 `connected` 或 `disconnected`，同时包含 `addr` 和可能为空的 `name` |
| `interconnect-message` | 按地址和包名注册的[快应用消息](/docs/plugin-development/v5/host-api/device)，包含 `addr`、`pkgName`、`payloadText`、`payloadHex` |
| `transport-packet` | 匹配传输过滤器的数据包。当前宿主传递原始字节的 Base64 文本 |
| `timer` | 定时器到期，包含 `timerId`、`kind` 和原先传入的 `payload` 字符串 |
| `plugin-message` | 插件广播或宿主推送。外层含 `eventName`、`payload`，宿主发出的消息还带 `host: true` |
| `deeplink-action` | 已登记深链的插件收到链接中传入的内容 |
| `provider-action` | 资源提供方收到动作请求，包含 `version`、`provider`、`action`、`requestId`、`params` |

HTTP 请求、CanopusConnect 和资源安装各有[专用回调](/docs/plugin-development/v5/host-api)，无需在上述七种事件里寻找。

## 定时器

后端使用 `host.timer` 登记定时器，单位为毫秒。`setTimeout` 和 `setInterval` 返回 64 位计时器 ID，传回 `clearTimer` 即可取消。JS 的 WIT `u64` 参数用 `BigInt`，Python 使用 `int`。下例在收到刷新请求后延迟一秒提醒网页，重复请求会替换待执行的提醒。

```js
let pending = null;

export function onWebRequest(method, payload, host) {
  if (method !== "refresh.schedule") throw new Error("未知方法");
  if (pending !== null) host.timer.clearTimer(pending);
  pending = host.timer.setTimeout(1000n, "refresh");
  return { scheduled: true };
}

export function onEvent(kind, event, host) {
  if (kind !== "timer" || event.payload !== "refresh" ||
      String(event.timerId) !== String(pending)) return;
  pending = null;
  host.emit("refresh.due", null);
}
```

事件中的 `kind` 字段区分 `timeout` 和 `interval`。计时器 ID 在 WIT 方法中按 64 位整数传递，在普通事件的 JSON 中是数字。对外返回时可自行转成十进制字符串。需要重新打开后恢复的计划应保存目标时间，并在后端重新加载时恢复。

## 插件广播和宿主消息

`host.event.sendEvent("library.changed", JSON.stringify({ count: 3 }))` 将消息广播给其他已加载且启用的插件。发送者不会收到自己的广播。广播不适合传递仅供本插件网页使用的数据。

当前宿主把队列状态、WebSocket 推送等也交给 `plugin-message`。消费这些消息时先检查外层 `host` 和 `eventName`。外层 `payload` 仍是字符串，按具体协议决定是否解析。以下是队列事件的处理片段。

```js
export function onEvent(kind, event, host) {
  if (kind !== "plugin-message" || event?.host !== true ||
      event.eventName !== "queue.task") return;
  let task;
  try {
    task = JSON.parse(event.payload);
  } catch {
    return;
  }
  if (typeof task?.taskId !== "string") return;
  host.emit("install.changed", {
    id: task.taskId, status: task.status, progress: task.progress
  });
}
```

同一个入口只保留一个 `onEvent`，把需要的分支合并到其中。设置网页监听时使用这里推送的 `install.changed`。

## 深链

在清单中声明 `register_deeplink_action`，然后在 `onLoad` 中调用一次 `host.register.registerDeeplinkAction()`。重复登记可能报告 `deeplink already registered`。例如，插件名为 `my_tool` 时，以下链接携带一段经过 URL 编码的文本。

```text
astrobox://plugin/my_tool?payload=hello%20world
```

宿主打开对应插件，并向已启用、已加载且完成登记的后端投递 `deeplink-action`。此例的内容为 `hello world`。外部链接可能在网页连接完成前到达，建议先保存待展示的内容，等页面主动读取。验证参数后再操作设备，涉及写入时让用户确认。

## 资源提供方

声明 `register_provider`，通过 `host.register.registerProvider(name, type)` 登记名称与类型。`type` 为 `url` 或 `custom`。使用有辨识度的名称，避免与其他插件重复。

收到 `provider-action` 后，根据 `provider` 和 `action` 处理 `params`，保留该请求的 `requestId`。`host.providerCallback.reportProviderActionProgress(requestId, progress, status)` 可报告进度，`host.providerCallback.resolveProviderAction(requestId, response)` 提交最终响应文本。两者返回布尔值，返回 `false` 时应检查请求是否仍有效。不能用 `onEvent` 的返回值代替动作回调。

---
title: 安装队列与资源接管
description: 选择安装队列或小米 MASS 传输，跟踪任务进度，并实现资源清单指定的插件安装回调。
---

如果用户要安装一个完整资源包，优先将它交给 AstroBox 的安装队列。需要直接向小米设备发送已经处理好的载荷时，考虑 `mass`。资源作者还可以通过资源清单指定由某个插件处理安装请求。

## 把资源加入队列

在插件清单中声明 `queue`。`host.queue.enqueuePackage(task)` 成功时返回任务 ID，实际开始时间取决于宿主设置和设备状态。下例的 `bytes` 是后端取得的 `Uint8Array`，`addr` 是已连接设备地址。

```js
function enqueueQuickApp(host, addr, bytes) {
  return host.queue.enqueuePackage({
    name: "示例快应用",
    description: null,
    icon: null,
    deviceAddr: addr,
    resType: "quickapp",
    source: { tag: "bytes", val: bytes },
    watchfaceId: null
  });
}
```

| 参数 | 约定 |
| --- | --- |
| `name`、`deviceAddr` | 必须提供非空的任务名称和设备地址 |
| `description`、`icon` | 可为空。图标可以是 HTTPS 地址或图片 data URL |
| `resType` | `quickapp`、`watchface`、`firmware`、`canopus`、`res-pack` |
| `source` | `bytes` 变体携带字节，`file` 变体携带宿主允许的插件文件路径 |
| `watchfaceId` | 仅适用于表盘。设置时用 1 至 16 个英文字母或数字，其他情况填 `null` |

`enqueueInstall` 支持 `quickapp`、`watchface` 和 `firmware`。`addResourceToQueue` 是不返回任务 ID 的旧入口。有取消或进度需求时使用能够返回 ID 的方法。

### 跟踪和取消

把任务 ID 与本次操作关联。宿主用 `plugin-message` 推送 `queue.task`，检查外层 `host === true` 后再解析内层 `payload`。参见[队列事件处理示例](/docs/plugin-development/v5/host-api/events)。

| 字段 | 内容 |
| --- | --- |
| `taskId` | 提交时返回的任务 ID |
| `status` | `pending` 等待、`running` 运行、`waiting_device` 等待设备、`succeeded` 成功、`failed` 失败、`canceled` 已取消 |
| `progress` | 0 至 1 的进度 |
| `errorCode`、`errorDetail` | 失败时可用于提示和排查的错误信息 |

`host.queue.cancelTask(taskId)` 只能取消本插件提交的任务。将“已加入队列”和“安装成功”分开显示，收到终态后停止更新进度。

## 小米 MASS 传输

`host.mass.send(addr, dataType, bytes, options)` 面向设备能直接处理的原始数据。普通类型 `watchface`、`quickapp`、`notification-icon` 使用 `mass` 权限，`firmware` 使用单独的 `mass.firmware` 权限。同一台设备已有安装在进行时，新的传输可能失败。

- 表盘传入设备识别的 `.bin`，快应用传入 `.rpk`。压缩容器须由插件先处理，或改用安装队列。
- `options` 包含可选的 `watchfaceId`、`packageName` 和 `progressEvent`。指定进度事件名后，监听该名称的宿主 `plugin-message`，内层数据含 `progress`。
- 传输进度与网页进度条之间可通过 `host.emit` 传递小型状态对象。避免把整个原始文件经过网页桥来回传输。

## 由插件接管资源安装

下面的配置写在**资源清单**的 `ext` 内。`plugin` 匹配插件清单的 `name`。`data` 会序列化为 JSON 文本交给后端，最多 16 KiB。资源清单可公开读取，适合存放公开的资源编号。

```json
{
  "ext": {
    "pluginInstall": {
      "plugin": "设备助手",
      "data": { "edition": "standard" },
      "fallback": "download"
    }
  }
}
```

`fallback` 仅在插件缺失、被禁用、尚未加载或缺少相应能力时决定如何处理。默认 `block` 会停止并提示，`download` 允许退回普通下载。

### 实现安装回调

脚本实现 `onResourceInstall(request, host)` 或 `on_resource_install(request, host)`。Rust 组件额外导出 `astrobox:psys-plugin-v4/resource-install`，见[可选回调](/docs/plugin-development/v5/host-api)。以下示例验证资源版本字段，再交给宿主执行普通下载。

```js
export function onResourceInstall(request, host) {
  let data;
  try {
    data = JSON.parse(request.data);
  } catch {
    return { tag: "failed", val: "资源配置无法解析" };
  }
  if (data?.edition !== "standard") {
    return { tag: "failed", val: "不支持的资源版本" };
  }
  return { tag: "pass" };
}
```

请求包括 `requestId`、`provider`、`resourceId`、`resourceName`、`resourceType`、`downloadKey`、`version`、`versionCode`、`deviceAddr`、`isUpdate` 和 `data`。检查资源类型、目标设备和业务字段。宿主只校验 `data` 的 JSON 格式和大小，不能从中直接决定任意文件路径或操作。

| 返回变体 | 宿主后续行为 |
| --- | --- |
| `{ tag: "queued" }` | 插件已经完成安装或成功入队，宿主无需再次下载 |
| `{ tag: "pass" }` | 主动交回普通下载流程 |
| `{ tag: "redeem", val: "请先核销" }` | 提示用户完成核销 |
| `{ tag: "failed", val: "失败原因" }` | 显示插件返回的失败原因 |

实际接管安装时，等 `enqueuePackage` 或其他安装操作成功后再返回 `queued`。资源安装回调有独立的等待时限，当前为 180 秒。对于长任务，入队成功后即可返回，后续状态由队列事件跟踪。

---
title: JavaScript 与 Python 后端
description: 使用内置解释器实现回调，调用宿主方法，处理 WIT 记录、变体、字节和大整数。
---

AstroBox 按 `runtime` 选择内置 QuickJS-ng 或 CPython。网页 JavaScript 在 iframe 中运行，后端脚本在独立解释器中运行，两者通过[网页请求与事件](/docs/plugin-development/v5/web)交换 JSON。

## 入口与生命周期

| 调用时机 | JavaScript 命名导出 | Python 顶层函数 |
| --- | --- | --- |
| 加载插件 | `onLoad(host)` | `on_load(host)` |
| 收到宿主事件 | `onEvent(kind, payload, host)` | `on_event(kind, payload, host)` |
| 网页发出请求 | `onWebRequest(method, payload, host)` | `on_web_request(method, payload, host)` |

按需实现回调。后台插件可以只实现初始化和事件处理。网页调用未实现的请求回调会收到错误。加载时注册必要的监听，窗口重新打开时由网页主动恢复状态。`host` 由宿主作为最后一个参数传入。

### JavaScript

将 `runtime` 设为 `javascript`、`entry` 设为 `backend/main.mjs`，`wasi_version` 设为 `0`。入口使用 ES module。下面的方法可以添加到[入门示例](/docs/plugin-development/v5/quickstart)的入口中。

```js
export function onLoad(host) {
  console.log("插件已加载", host.os.platform());
}

export function onEvent(kind, payload, host) {
  if (kind === "device-action") {
    host.emit("devices.changed", null);
  }
}
```

解释器提供 `qjs:std` 和 `qjs:os`。使用 `import { format } from "./format.mjs"` 这类相对导入，并在 `additional_files` 中列出 `backend/format.mjs`。依赖 npm 包时可以先将兼容的纯 JS 代码打包成 ES module。后端没有 DOM、Node.js 内置模块或 Node.js 的包解析机制。

### Python

可以保留入门示例的网页，将 `runtime` 改为 `python`、`entry` 改为 `backend/main.py`，`wasi_version` 仍填 `0`。将以下代码保存到 `backend/main.py`，重新运行原打包命令。

```python
def on_load(host):
    print("插件已加载", host.os.platform())


def on_web_request(method, payload, host):
    if method != "echo":
        raise ValueError("未知方法")
    if not isinstance(payload, str) or len(payload.encode("utf-16-le")) > 400:
        raise ValueError("请输入不超过 200 个字符的文本")
    host.emit("echo.received", payload)
    return {"echo": payload}
```

上面的长度检查与网页 `maxlength="200"` 使用相同的 UTF-16 计数方式。可以从入口目录导入显式打包的纯 Python 模块，如 `from formatter import format_name`。本机的 `site-packages` 和原生扩展不会随包提供。

## 调用宿主方法

脚本通过 `host` 的命名空间直接调用 WIT 接口。方法使用位置参数，数量和顺序与 WIT 一致。JavaScript 使用小驼峰，Python 的接口名和方法名使用下划线。**记录中的字段名在两种语言中都用小驼峰**。

| WIT 方法 | JavaScript | Python |
| --- | --- | --- |
| `os.platform` | `host.os.platform()` | `host.os.platform()` |
| `device.get-connected-device-list` | `host.device.getConnectedDeviceList()` | `host.device.get_connected_device_list()` |
| `http-server.list-servers` | `host.httpServer.listServers()` | `host.http_server.list_servers()` |

方法同步返回。顶层 `result` 成功时获得内部值，失败时抛出 JS `Error` 或 Python `RuntimeError`。无返回值对应 `null` 或 `None`。例如查询设备需要先在清单中声明 `device` 权限，权限不足时要处理调用失败。

也可以使用 `host.call("os.platform", [])` 传入 WIT 原名和位置参数数组。旧脚本兼容别名 `host.call("os.info")` 返回含 `platform`、`arch` 的对象。`host.call("device.list")` 和 `host.call("device.connected")` 分别返回设备列表和已连接列表，也需要 `device` 权限。网页无法直接调用这些方法。

### 值如何转换

| WIT 类型 | JavaScript | Python |
| --- | --- | --- |
| record | 对象，如 `{ bindAllInterfaces: false }` | 字典，如 `{"bindAllInterfaces": False}` |
| option | 值或 `null` | 值或 `None` |
| enum | 连字符分隔的小写字符串 | 同左 |
| variant、嵌套的 result | `{ tag: "text", val: "hello" }`，无载荷时省略 `val` | 同名键的字典 |
| `list<u8>` | `Uint8Array` | `bytes` |
| `u64`、`s64` | `BigInt` | `int` |

这些转换用于 WIT 宿主方法和下方的类型化回调。普通网页请求、`host.emit` 和宿主事件使用 JSON 值。传给网页前，把大整数转成十进制字符串，字节转成双方约定的编码。普通 JSON 中的 `$bytes`、`$int` 字段不会自动还原成特殊类型。

## 可选的类型化回调

解释器加载入口后会先检查下列回调，再运行 `onLoad` 或 `on_load`。先实现所需回调，再启动对应服务。

| 用途 | JavaScript | Python | 返回值 |
| --- | --- | --- | --- |
| [HTTP 服务](/docs/plugin-development/v5/host-api/network) | `onHttpRequest(serverId, request, host)` | `on_http_request(server_id, request, host)` | HTTP 响应记录 |
| [CanopusConnect](/docs/plugin-development/v5/host-api/device) | `onCanopusMessage(addr, module, payload, host)` | `on_canopus_message(addr, module, payload, host)` | 无 |
| [资源安装](/docs/plugin-development/v5/host-api/resources) | `onResourceInstall(request, host)` | `on_resource_install(request, host)` | 安装结果变体 |

## 执行与文件访问

同一脚本实例串行处理回调。JS 可以返回 Promise，Python 推荐使用普通 `def`。`async def` 只能等待能立即完成的对象，解释器不会为插件运行 `asyncio` 事件循环。不要在网页请求里一直等待另一个事件回调。可以先确认任务已提交，稍后在事件回调中用 `host.emit` 发送进度。

脚本从只读的 `/plugin` 访问随包文件。保存文件需要显式启用 `storage_dirs`，见[持久化存储](/docs/plugin-development/v5/storage)。用 `console.log` 或 `print` 记录调试信息，避免直接读写承载宿主通信的底层标准输入输出。

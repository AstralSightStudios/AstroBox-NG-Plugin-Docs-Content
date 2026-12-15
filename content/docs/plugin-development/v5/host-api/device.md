---
title: 设备与手环通信
description: 查询设备，按地址注册快应用互联消息，发送测试请求并区分发送成功、设备回包与断开。
---

向手环快应用发送消息前，先让用户选择一个**已连接**的设备，再按设备地址和快应用包名注册接收。已配对设备可能离线，同名设备也可能有不同的地址。

## 设备接口

| JavaScript 后端方法 | 返回值或作用 |
| --- | --- |
| `host.device.getDeviceList()` | 设备列表，每项包含 `addr` 和 `name` |
| `host.device.getConnectedDeviceList()` | 当前已连接设备的列表，字段同上 |
| `host.device.disconnectDevice(addr)` | 请求断开指定设备，失败会抛出异常 |

这三个方法都需要 `device`。当前宿主在查询权限被拒绝时也可能返回空数组。空列表页面可以同时提示用户检查连接和设备授权，避免直接判断“从未配对”。

## 测试快应用互联

以下示例使用插件自行约定的 `ping` 和 `pong` 消息。将 `org.example.band` 换成手环快应用的真实包名，并让快应用收到 `{"type":"ping"}` 后回复 `{"type":"pong"}`。这两个消息名需要两端共同实现。

### 1. 在清单中声明三个权限

```json
{
  "permissions": ["device", "register_interconnect_recv", "interconnect"]
}
```

`register_interconnect_recv` 允许登记接收，`interconnect` 允许发送。只需要接收时，可省略发送权限和示例中的发送逻辑。

### 2. 在后端完成注册和发送

以下 JavaScript 可作为新的 `backend/main.mjs`。网页用 `devices.list` 查询在线设备，用 `devices.ping` 请求测试。后端校验设备在线后，先调用 `registerInterconnectRecv` 登记接收，再调用 `sendQaicMessage` 发送消息。快应用包名和消息类型都由后端限定。

```js
const packageName = "org.example.band";
let target = null;

export function onWebRequest(method, payload, host) {
  if (method === "devices.list") {
    return host.device.getConnectedDeviceList();
  }
  if (method !== "devices.ping") throw new Error("未知方法");
  const addr = payload?.addr;
  const online = host.device.getConnectedDeviceList();
  if (!online.some(device => device.addr === addr)) {
    throw new Error("设备不可用，请检查连接和授权");
  }

  host.register.registerInterconnectRecv(addr, packageName);
  target = addr;
  host.interconnect.sendQaicMessage(addr, packageName, JSON.stringify({ type: "ping" }));
  return { sent: true };
}

export function onEvent(kind, event, host) {
  if (kind === "device-action") {
    if (event.action === "disconnected" && event.addr === target) target = null;
    host.emit("devices.changed", null);
    return;
  }
  if (kind !== "interconnect-message" ||
      event.addr !== target || event.pkgName !== packageName) return;
  let message;
  try {
    message = JSON.parse(event.payloadText);
  } catch {
    return;
  }
  if (message?.type === "pong") host.emit("devices.pong", { addr: event.addr });
}
```

宿主会把快应用消息封装为 `{ addr, pkgName, payloadHex, payloadText }`。`payloadText` 是内层文本，只有在双方约定内容是 JSON 时才再次解析。传输二进制时应按协议处理 `payloadHex`。Rust 的 `on_event` 先解析外层 JSON 文本，脚本回调已拿到外层对象。

### 3. 在网页区分发送结果和回包

下面的函数使用[共享客户端](/docs/plugin-development/v5/web)。先通过 `await web.request("devices.list")` 获取列表，将用户选中的 `addr` 传给 `ping`。示例同一时间只测试一个设备。

```js
export async function ping(web, addr) {
  let off;
  let timer;
  const reply = new Promise(resolve => {
    off = web.on("devices.pong", event => {
      if (event.addr === addr) resolve(true);
    });
    timer = setTimeout(() => resolve(false), 10000);
  });
  try {
    await web.request("devices.ping", { addr });
    return (await reply) ? "已收到手环回复" : "已发送，等待回复超时";
  } finally {
    off();
    clearTimeout(timer);
  }
}
```

发送调用成功只说明发送步骤完成。只有收到匹配的 `pong` 才能确认快应用响应。多任务场景建议让双方携带相同的请求 ID，按设备地址和 ID 匹配回复。插件重新加载后应重新登记监听。收到 `devices.changed` 后重新查询设备列表，避免继续使用离线地址。

## 其他设备接口

| 能力 | 调用方法与注意事项 |
| --- | --- |
| 快应用管理 | `host.thirdpartyapp.getThirdpartyAppList(addr)` 返回 `packageName`、`appName`、`fingerprint`、`versionCode`、`canRemove`。将选中的完整记录传给 `launchQa(addr, appInfo, pageName)` |
| 表盘 | `host.watchface.getWatchfaceList(addr)` 返回含 `id`、`name`、`isCurrent` 的记录。通过 `setCurrentWatchface(addr, watchfaceId)` 切换 |
| 传输层 | `host.transport.send(addr, bytes)` 发送，`request(addr, bytes)` 等待响应。两者都检查 `request` 权限。`toJson`、`fromJson` 用于协议编解码 |
| 传输监听 | `host.register.registerTransportRecv(addr, filter)` 的过滤条件为 `xiaomiVelaV5ChannelId` 和 `xiaomiVelaV5ProtobufTypeid` 两个无符号 32 位整数，接收 `transport-packet` 事件 |

### CanopusConnect

支持 CanopusConnect 的设备使用模块名收发消息。调用 `host.canopusconnect.listen(addr, moduleName)` 后由专用回调接收。监听和发送分别需要 `canopusconnect.listen`、`canopusconnect.send`。

```js
export function onCanopusMessage(addr, moduleName, payload, host) {
  if (payload.tag === "text") {
    host.emit("module.message", { addr, moduleName, text: payload.val });
  }
}
```

`send(addr, moduleName, { tag: "text", val: "hello" })` 发送文本。二进制使用 `binary` 变体和字节数组。调用 `unlisten(addr, moduleName)` 停止监听。相同模块重复登记不会叠加监听，宿主在重连后会补发订阅，插件停止时自动清理。

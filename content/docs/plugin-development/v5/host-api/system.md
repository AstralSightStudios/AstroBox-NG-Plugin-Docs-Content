---
title: 系统、文件与通知
description: 读取宿主环境和账号资料，处理剪贴板、对话框、文件选择与导出，向已连接的设备发送通知。
---

下面使用 JavaScript 后端的调用名。Python 使用对应的下划线命名，Rust 组件从 `astrobox::psys_host_v4` 导入。需要授权的方法应只在对应功能用到时调用。

## 系统信息和界面语言

| 方法 | 返回内容 |
| --- | --- |
| `host.os.platform()`、`host.os.version()` | 操作系统名称和系统版本 |
| `host.os.arch()`、`host.os.hostname()` | 宿主架构和主机名 |
| `host.os.locale()` | 系统区域和语言设置 |
| `host.os.astroboxLanguage()` | AstroBox 当前使用的语言 |
| `host.os.appearance()` | 当前生效的外观，网页持续跟随主题用[颜色偏好事件](/docs/plugin-development/v5/appearance) |
| `host.os.timezoneOffsetMinutes()` | 本地时间相对于 UTC 的偏移分钟数 |
| `host.os.deviceId()` | 当前 AstroBox 安装实例的标识，需 `os.device-id` 权限 |

安装标识可能在清除应用数据后改变。识别连接中的手环使用[设备接口](/docs/plugin-development/v5/host-api/device)返回的 `addr`。`host.i18n.loadJson(content)` 接受传给宿主的语言资源 JSON 文本。插件网页的 DOM 文本由网页自己渲染，可以在初始化请求中返回 `astroboxLanguage()` 并按语言选择随包文案。

## 账号资料

申请 `account.profile` 后调用 `host.account.getCurrent()`。没有登录时成功返回 `null`，授权被拒绝时调用失败。已登录时返回的资料包含 `id`、`name`、`username`、`avatar`、`source` 和 `bindings`。

每个绑定记录的 `status` 可能是 `linked`、`unlinked` 或 `unavailable`。查询暂时不可用时应允许稍后重试。`username`、`avatar` 等可选字段可能为空。若页面只展示昵称，后端只需返回昵称。

## 剪贴板和对话框

`host.clipboard.readText()` 需要 `clipboard.read`，`host.clipboard.writeText(text)` 需要 `clipboard.write`。例如“复制全部”按钮只用写权限。

```js
export function onWebRequest(method, payload, host) {
  if (method !== "copy.summary" || typeof payload !== "string") {
    throw new Error("复制内容无效");
  }
  host.clipboard.writeText(payload);
  return { copied: true };
}
```

`host.dialog.showDialog(type, style, info)` 返回含 `clickedBtnId`、`inputResult` 的对象。当前实现中 `website` 支持 `alert`、`input`，`system` 支持 `alert`。读取输入前先检查用户点击了哪个按钮。

```js
function askName(host) {
  const result = host.dialog.showDialog("input", "website", {
    title: "资源包名称",
    content: "请输入名称",
    buttons: [
      { id: "cancel", primary: false, content: "取消" },
      { id: "save", primary: true, content: "保存" }
    ]
  });
  return result.clickedBtnId === "save" ? result.inputResult.trim() : null;
}
```

## 选择与导出文件

文件选择由宿主展示系统界面。`pickFile` 的第一个参数决定是否读取文件、是否复制到插件目录，第二个参数配置筛选条件。当前返回单个 `{ name, data }` 记录，即使启用多选也只返回第一项。用户取消选择时文件名为空，空文件则有文件名但数据长度为零。

```js
function pickText(host) {
  const file = host.dialog.pickFile(
    { read: true, copyTo: null },
    { multiple: false, extensions: ["txt"], defaultDirectory: "", defaultFileName: "" }
  );
  if (!file.name) return null;
  return { name: file.name, size: file.data.byteLength };
}
```

导出文件分为开始、写块、完成三个阶段。开始后若写入出错，调用 `saveFileAbort` 释放会话。`sessionId` 是 `u64`，直接在后端保留，避免传给网页时损失精度。

```js
function exportData(host, bytes) {
  const session = host.dialog.saveFileStart({
    multiple: false,
    extensions: ["bin"],
    defaultDirectory: "",
    defaultFileName: "export.bin"
  });
  try {
    for (let offset = 0; offset < bytes.length; offset += 65536) {
      host.dialog.saveFileWriteChunk(session.sessionId, bytes.subarray(offset, offset + 65536));
    }
    host.dialog.saveFileFinish(session.sessionId);
    return session.name;
  } catch (error) {
    host.dialog.saveFileAbort(session.sessionId);
    throw error;
  }
}
```

用户可能花较长时间选择文件。若操作由网页发起，注意[后端响应时限](/docs/plugin-development/v5/web)。需要长期保存的插件内部文件可以直接使用[持久化目录](/docs/plugin-development/v5/storage)。

## 设备通知

向已连接的设备发通知需要 `notification` 权限。下面的 `addr` 来自用户选中的设备。`timestampMs: null` 使用宿主当前时间，`liveActivity: null` 表示普通通知。

```js
function notifyComplete(host, addr) {
  host.notification.send(addr, {
    id: 42,
    appName: "设备助手",
    title: "同步完成",
    subTitle: "",
    body: "所有资源已发送",
    timestampMs: null,
    liveActivity: null
  });
}
```

使用 `host.notification.remove(addr, 42)` 移除对应通知。同一插件为不同通知分配不同 ID。需要展示实时进度时，可进一步查看[通知与实时活动的数据结构](/docs/plugin-development/v4/host-api/notification)。

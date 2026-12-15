---
title: 从 V2、V3 或 V4 迁移
description: 保留后端业务，将旧版渲染、交互和卡片迁移到网页，更新清单、组件绑定、通信与持久化。
---

迁移前先列出旧插件的入口、渲染回调、设备监听、文件位置和最低宿主要求。建议先迁移一项可验证的功能，例如“查看已连接设备”。跑通这项功能后，再迁移其余页面和耗时任务。

## 1. 选择要保留的部分

| 旧插件的做法 | V5 对应方式 |
| --- | --- |
| Rust 组件处理设备协议和业务 | 保留业务模块，更新 WIT 及其绑定，实现 `astrobox:psys-web-v5/backend` |
| `lifecycle.on-load` | `backend.on-load` 返回 `result<_, string>`，初始化失败时说明原因 |
| `event.on-event` 或 `event-v3.on-event` 的返回字符串 | `backend.on-event` 无返回值。网页请求在 `on-web-request` 返回结果，提供方动作走专用回调 |
| `on-ui-render`、`ui` 或 `ui-v3` 元素树 | 用 `web_entry` 指向单文件网页，在网页中渲染 DOM |
| `on-ui-event` 分发控件 ID | 网页监听 DOM 事件，按业务方法名调用 `web.request` |
| 后端主动请求重绘 | `host.emit` 发送状态变化，网页更新对应区域或重新查询 |
| `register-card` 和 `on-card-render` | V5 没有旧版宿主卡片接口。将内容放入插件网页，依赖旧卡片的用户可继续使用旧版包 |
| `astrobox:psys-host/register` 或 V4 的 `register` | 使用 `astrobox:psys-web-v5/register`，保留传输、互联、深链和提供方注册 |
| 旧版原始 Socket | 组件改用 [WASI 0.3 Socket](/docs/plugin-development/v5/host-api/network)，逐项核对权限 |
| 在安装目录中保存用户设置 | 更新前规划数据迁移，使用[键值存储或挂载目录](/docs/plugin-development/v5/storage) |

V5 可以继续使用 JavaScript 和 Python。已有自带解释器的组件要按 V5 重新生成导出。若选内置脚本运行时，把入口调整为[脚本回调](/docs/plugin-development/v5/scripts)，检查依赖是否能在 QuickJS-ng 或内置 CPython 运行。

## 2. 更新组件接口和清单

1. 获取与目标宿主配套的 WIT，选择 `psys-world-v5`。继续使用的存储、HTTP 服务、资源安装等能力按需[组合 world](/docs/plugin-development/v5/host-api)。
2. 将共享设备、队列等调用迁到 `astrobox:psys-host-v4` 的相应接口。检查每个函数的签名。V2/3 使用的 `future<T>`、V5 组件的 `async func` 和脚本宿主方法有不同的调用方式。同步的 `timer`、`emit` 和键值存储直接调用。
3. 在[清单](/docs/plugin-development/v5/manifest)中设置数字 `api_level: 5`，选择 `runtime`、`entry` 和适合该运行时的 `wasi_version`。有界面时声明 `web_entry`。脚本额外模块逐个列入 `additional_files`。
4. 保留原有 `id` 的拼写和大小写。未登记 `id` 的旧插件如要改名，先发布一个保留原名且补齐 `id` 的版本。先验证更新后的设置能读回，再调整显示名。

## 3. 把一次重绘改为数据请求

假设旧页面只有“刷新设备”按钮和设备列表。将“查询当前状态”变成可重复调用的方法，让设备事件只通知网页列表已失效。下面的后端需要 `device` 权限。

```js
export function onWebRequest(method, payload, host) {
  if (method !== "devices.list") throw new Error("未知方法");
  return host.device.getConnectedDeviceList();
}

export function onEvent(kind, payload, host) {
  if (kind === "device-action") host.emit("devices.changed", null);
}
```

在网页中准备 `<button id="refresh">刷新设备</button>` 和 `<ul id="devices"></ul>`。传入[共享客户端](/docs/plugin-development/v5/web)，订阅后立即加载。使用递增序号，避免较早发出的请求在晚到时覆盖新结果。

```js
export function mountDevices(web) {
  const list = document.getElementById("devices");
  const button = document.getElementById("refresh");
  let revision = 0;

  async function refresh() {
    const current = ++revision;
    try {
      const devices = await web.request("devices.list");
      if (current !== revision) return;
      list.replaceChildren();
      const names = devices.map(item => item.name);
      if (!names.length) names.push("暂无在线设备，请检查连接和授权");
      for (const name of names) {
        const item = document.createElement("li");
        item.textContent = name;
        list.append(item);
      }
    } catch (error) {
      if (current === revision) list.textContent = error.message;
    }
  }

  const off = web.on("devices.changed", refresh);
  button.addEventListener("click", refresh);
  refresh();
  return () => {
    ++revision;
    off();
    button.removeEventListener("click", refresh);
  };
}
```

页面卸载时调用 `mountDevices` 返回的清理函数。要补充发送和监听快应用消息，可以继续阅读[设备与手环通信](/docs/plugin-development/v5/host-api/device)。

## 4. 发布前检查

- 在目标宿主导入新包，检查首次加载、主动刷新、权限被拒绝和设备断开。旧插件的 UI 渲染回调不应再是初始化入口。
- 关闭后重开网页，用请求恢复状态。打开详情页再返回，确认共享客户端仍能发送消息。
- 检查系统和 AstroBox 外观相反时的首屏、运行中切换、窗口缩放及[安全区](/docs/plugin-development/v5/appearance)。
- 用已有数据执行一次升级。确认默认值只用于确实缺失的配置，删除缓存后能重新生成。测试旧宿主时保留可用的旧版安装包。

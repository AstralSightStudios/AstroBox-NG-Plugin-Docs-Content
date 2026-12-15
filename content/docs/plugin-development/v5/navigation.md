---
title: 页面导航与返回键
description: 用内存路由管理标签页、详情页和页面生命周期，让 AstroBox 顶栏显示标题并响应返回。
---

V5 网页的多页交互可以在同一个 iframe 内完成。`createRouter` 管理页面栈，`mountNavigation` 提供可选的 DOM 渲染器。传入共享的 Web 客户端后，支持导航的宿主会同步标题和返回状态。

## 两个标签页和一个详情页

沿用[入门项目](/docs/plugin-development/v5/quickstart)，将 `web/index.html` 的 `body` 替换为以下内容。把入门页的样式替换为 `html, body, #app { height: 100%; margin: 0; }`，让导航容器获得完整高度并自行处理安全区。

```html
<body>
  <div id="app"></div>
  <script type="module" src="./main.js"></script>
</body>
```

将以下代码保存为 `web/main.js`。页面只使用路由功能，普通浏览器预览时可以不创建 Web 客户端。预览需要先由构建工具解析模块导入。

```js
import { createRouter } from "@astrobox/plugin-v5/navigation";
import { mountNavigation } from "@astrobox/plugin-v5/navigation/dom";
import { connectAstroboxWeb } from "@astrobox/plugin-v5/web";
import "@astrobox/plugin-v5/navigation.css";

const web = window.__ASTROBOX_WEB_SESSION__ ? connectAstroboxWeb() : undefined;
const router = createRouter({
  initialRoute: "home",
  routes: {
    home: { title: "设备列表", tab: "设备" },
    detail: { title: "设备详情" },
    settings: { title: "设置", tab: "设置" }
  }
});

const unmount = mountNavigation(document.getElementById("app"), router, {
  web,
  backLabel: "返回",
  tabBarLabel: "主导航",
  pages: {
    home({ container, router }) {
      const button = document.createElement("button");
      button.className = "ab-v5-nav__button";
      button.textContent = "查看设备 A";
      button.onclick = () => router.navigateTo("detail", { id: "A" });
      container.append(button);
    },
    detail({ container, route }) {
      container.textContent = "当前设备 " + route.params.id;
    },
    settings({ container }) {
      container.textContent = "插件设置";
    }
  }
});

window.addEventListener("pagehide", () => {
  unmount();
  web?.close();
}, { once: true });
```

打开“查看设备 A”后，顶栏标题变为“设备详情”。点击宿主返回键回到列表。切换到“设置”时，设置页成为新的栈底。关闭后重新打开插件，从 `initialRoute` 开始。

## 路由规则

路由名只允许 ASCII 英文字母、数字、下划线和短横线。`title` 默认使用路由名。声明非空 `tab` 文字即注册为标签页。`params` 只能是键值均为字符串的对象，入栈时会复制为只读快照。

| 方法 | 对页面栈的影响 |
| --- | --- |
| `navigateTo(name, params?)` | 压入普通页，允许同名页面的多个实例 |
| `redirectTo(name, params?)` | 用新的普通页替换栈顶 |
| `navigateBack(delta = 1)` | 弹出指定数量的页面，至少保留栈底。`delta` 必须是正的安全整数 |
| `switchTab(name)` | 只接受标签页名。若目标是当前栈底，保留该实例并清除其上的页面。换到其他标签时创建新栈底 |
| `reLaunch(name, params?)` | 清空页面栈，创建新的普通页或标签页作为栈底，同名也会重建 |

这些方法同步执行。栈发生变化时返回 `true`。已在栈底时再返回，或重复切换到当前标签首页，返回 `false`。未知路由、错误参数和用 `navigateTo` 打开标签页会抛出异常。

## 接入宿主设置按钮

在插件清单中加入 `"enableSettingsButton": true`。点击顶栏的设置按钮后，宿主通过 `plugin-message` 通知后端。将以下分支合入后端现有的 `onEvent`。

```js
export function onEvent(kind, event, host) {
  if (kind === "plugin-message" && event?.host === true &&
      event.eventName === "settings-btn-clicked") {
    host.emit("settings.open", null);
  }
}
```

在上方网页例子创建 `router` 后订阅 `settings.open`。这里的设置页是标签页，所以调用 `switchTab`。若设置页是普通详情页，改用 `navigateTo`。

```js
const offSettings = web?.on("settings.open", () => router.switchTab("settings"));
window.addEventListener("pagehide", () => offSettings?.(), { once: true });
```

## 生命周期和自绘界面

页面工厂首次显示一个路由实例时执行。被详情页覆盖的列表会保留 DOM。工厂可返回以下对象，也可以直接返回一个卸载函数。

```js
function activityPage({ container }) {
  let timer;
  const update = () => { container.textContent = new Date().toLocaleTimeString(); };
  const stop = () => clearInterval(timer);
  return {
    onShow() { update(); timer = setInterval(update, 1000); },
    onHide: stop,
    onUnload: stop
  };
}
```

- **默认渲染器**　`showHeader` 控制预览顶栏和操作行，`showTabBar` 控制标签栏。`tabIcons` 可按路由名配置 `src` 与 `selectedSrc`。`animatePages: false` 可禁用转场，默认会尊重系统的减少动态效果偏好。
- **自绘渲染器**　用 `router.getSnapshot()` 获取 `current`、`stack`、`canGoBack`。`router.subscribe(listener)` 仅通知后续变化，首次渲染要主动读取快照。调用 `web.bindNavigation(router)` 与宿主绑定，卸载时调用订阅和绑定分别返回的清理函数。
- **避免重复绑定**　使用 `mountNavigation` 并传入 `web` 后，渲染器已经负责导航绑定。页面跳转时沿用同一个客户端。旧宿主不支持顶栏同步时，应保留页面内的返回入口。

`@astrobox/plugin-v5/navigation.css` 已处理[四边安全区](/docs/plugin-development/v5/appearance)。自定义颜色可覆盖容器上的 `--ab-v5-nav-background`、`--ab-v5-nav-text`、`--ab-v5-nav-surface`、`--ab-v5-nav-accent` 等变量。

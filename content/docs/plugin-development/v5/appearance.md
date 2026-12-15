---
title: 颜色偏好与安全区
description: 首屏跟随 AstroBox 的浅色或深色外观，订阅主题变化，并为悬浮顶栏和系统安全区留出空间。
---

用户可能将系统设为深色，同时在 AstroBox 内选择浅色。支持颜色偏好同步的宿主会把最终生效的 `light` 或 `dark` 传给插件。即便用户选择“跟随系统”，网页收到的也是解析后的颜色模式。

## 首次绘制与后续切换

| 时机 | 读取方式 | 用途 |
| --- | --- | --- |
| 网页开始解析 | `window.__ASTROBOX_WEB_APPEARANCE__` | 宿主注入的初始值，适合在首屏绘制前选定主题 |
| 连接就绪及后续外观变化 | `web.on("astrobox.appearance", listener)` | 监听器参数直接是 `"light"` 或 `"dark"` |
| 旧版宿主没有提供有效的外观值 | `matchMedia("(prefers-color-scheme: dark)")` | 退回 WebView 的颜色偏好，可能与 AstroBox 内手动选择的外观不同 |

颜色同步取决于宿主构建。应检查实际值，不能只看 `api_level`。不要依赖注入的初始变量会随设置变化，也不要在每次系统主题变化时覆盖已经收到的宿主外观。

### 1. 在首屏绘制前设置颜色

将下面的脚本和样式放进 `web/index.html` 的 `head`，排在网页模块之前。背景渐变、文字、卡片和原生控件共同使用当前主题。

```html
<script>
  (() => {
    const initial = window.__ASTROBOX_WEB_APPEARANCE__;
    const fallback = matchMedia("(prefers-color-scheme: dark)").matches
      ? "dark" : "light";
    document.documentElement.dataset.appearance =
      initial === "light" || initial === "dark" ? initial : fallback;
  })();
</script>
<style>
  :root {
    color-scheme: light;
    --canvas: #f7f8fa;
    --tint: #e1edf9;
    --surface: #ffffff;
    --text: #1c2331;
    --ab-v5-nav-background: var(--canvas);
    --ab-v5-nav-text: var(--text);
    --ab-v5-nav-surface: var(--surface);
  }
  :root[data-appearance="dark"] {
    color-scheme: dark;
    --canvas: #14171d;
    --tint: #202f44;
    --surface: #272c36;
    --text: #f1f4fa;
  }
  body {
    margin: 0;
    min-height: 100vh;
    color: var(--text);
    background-color: var(--canvas);
    background-image: linear-gradient(135deg, var(--tint), transparent 65%);
  }
  .card { background-color: var(--surface); }
</style>
```

使用自定义渐变时，后续规则里单独设置 `background-color` 能保留 `background-image`。如果给同一元素写了 `background: var(--canvas)`，这个简写会同时清空原有渐变。

### 2. 用已有客户端监听变化

将以下函数放在网页模块中，创建 `web` 后立即调用。这样可以在握手完成前登记监听，避免漏掉就绪时的首次事件。

```js
export function bindAppearance(web) {
  const root = document.documentElement;
  const media = window.matchMedia("(prefers-color-scheme: dark)");
  const valid = value => value === "light" || value === "dark";
  let hostMode = window.__ASTROBOX_WEB_APPEARANCE__;

  function update() {
    const mode = valid(hostMode) ? hostMode : (media.matches ? "dark" : "light");
    if (root.dataset.appearance !== mode) root.dataset.appearance = mode;
  }

  const off = web.on("astrobox.appearance", value => {
    if (!valid(value)) return;
    hostMode = value;
    update();
  });
  media.addEventListener("change", update);
  update();

  return () => {
    off();
    media.removeEventListener("change", update);
  };
}
```

```js
const unbindAppearance = bindAppearance(web);
window.addEventListener("pagehide", unbindAppearance, { once: true });
```

后端也可以通过 `host.os.appearance()` 或 Rust 的 `astrobox::psys_host_v4::os::appearance().await` 读取当时的外观。若插件另有一个自定义的外观查询请求，其延迟返回的结果可能早于用户最近一次设置。收到有效的宿主事件后应当忽略旧查询结果。`web.request("appearance")` 只有在插件自己实现该方法时才有效。

## 为控件预留安全区

当前宿主测量插件容器与顶栏的相对位置，并计算尚未被外层布局消化的系统安全区。四个值均为 CSS 像素。顶部的值已考虑悬浮顶栏，不需要再加一个固定标题栏高度。

允许背景延伸到窗口边缘，把安全边距放在内容容器上。使用 `navigation.css` 时默认导航容器已经处理四边间距，自绘页面可参考以下样式。

```css
.content {
  box-sizing: border-box;
  min-height: 100vh;
  padding:
    calc(var(--astrobox-safe-area-top, 0px) + 12px)
    calc(var(--astrobox-safe-area-right, 0px) + 16px)
    calc(var(--astrobox-safe-area-bottom, 0px) + 12px)
    calc(var(--astrobox-safe-area-left, 0px) + 16px);
}
```

初始 CSS 变量由宿主注入。创建 Web 客户端后，SDK 会在安全区改变时更新根元素上的变量。固定定位的底栏不受普通内容内边距约束，需要单独考虑 `--astrobox-safe-area-bottom`，并为滚动内容留出底栏高度。

Canvas 或自绘布局可用 JS 同步安全区。`onSafeAreaChange` 只通知后续变化，首次布局先读取快照。

```js
function observeLayout(web, layout) {
  layout(web.getSafeArea());
  return web.onSafeAreaChange(({ top, right, bottom, left }) => {
    layout({ top, right, bottom, left });
  });
}
```

卸载时调用 `observeLayout` 返回的函数。调试时可以让系统与 AstroBox 使用相反的颜色模式，检查首次打开、窗口保持打开时切换、跟随系统、旋转和缩放。若页面短暂变浅随后又变深，优先排查重复主题监听、异步返回的旧状态和写死的卡片背景色。

参见 [WebUI 注入与推送逻辑](https://github.com/AstralSightStudios/AstroBox-NG-WebUI/blob/main/src/components/plugin/PluginWebFrame.tsx) 和[安全区测量](https://github.com/AstralSightStudios/AstroBox-NG-WebUI/blob/main/src/pages/plugin/features.tsx)。

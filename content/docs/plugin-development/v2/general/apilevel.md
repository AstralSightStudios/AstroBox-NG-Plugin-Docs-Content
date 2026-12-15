---
title: API Level
---

## 什么是 API Level

**API Level** 用于描述插件所使用的 **AstroBox 插件 API 等级**。  

插件在 `manifest.json` 中通过 `api_level` 字段声明自己所依赖的 API 等级：

```json
"api_level": 2
```

AstroBox 在加载插件时，会根据当前运行环境所支持的 API Level 决定插件是否可以正常运行。

---

## 兼容性原则

AstroBox 的 API Level 设计遵循以下原则：

### 1. 向下兼容

- **高版本 AstroBox 兼容低 API Level 的插件**
- 插件声明的 `api_level` 必须在宿主支持的范围内，组件导入的接口也必须由宿主提供。
- 例如，API Level 2 和 3 的插件都可以接入[持久化存储](../host-api/storage)。导入了 `astrobox:psys-host/storage` 的组件在缺少该接口的旧版宿主中无法加载。

---

### 2. 不保证向上兼容

- 插件 **不能假定** 更低版本的 AstroBox 支持更高的 API Level
- 如果插件声明的 API Level 高于当前 AstroBox 所支持的等级，插件将被拒绝加载

---

## API Level 与 AstroBox 版本对应关系

下表列出了目前已定义的 API Level 及其对应的 AstroBox 版本：

| API Level | 最低 AstroBox 版本 | 说明 |
|---------|------------------|----|
| 2 | CBT 1 / 2 | v2 第一次/第二次内测 |
| 3 | CBT 3 / 2.0.0 | v2 第三次内测/正式版 |
| 4 | 2.2.0 | WASI p3、接口改 `async func`、新增 HTTP 服务器、应用内浏览器、设备通知与实时活动、宿主标识与账号资料 |
| 5 | 2.3.0 | [单文件网页、Web SDK、内置 JavaScript 和 Python 解释器及 Wasm 组件后端](/docs/plugin-development/v5) |

> Level 4/5 与 Level 2/3 分别使用不同版本的 wasmtime。旧版组件可查阅 [V4 插件开发](/docs/plugin-development/v4)，升级到 Level 5 可参考[迁移指南](/docs/plugin-development/v5/migration)。

> ⚠️ 注意：AstroBox 只保证在**最低版本及以上**的版本中支持对应 API Level。

## API Level 升级说明

当 AstroBox 引入新的 API Level 时：

- 使用更高等级专属的接口时，需要更新 WIT 文件并调整 `api_level`。
- 使用跨等级的可选接口时，可以保留原来的 `api_level`，按接口文档选择相应的 WIT world。

升级 API Level 可能意味着：

- 需要调整插件代码
- 需要重新评估所需权限
- 可能影响插件可运行的 AstroBox 最低版本

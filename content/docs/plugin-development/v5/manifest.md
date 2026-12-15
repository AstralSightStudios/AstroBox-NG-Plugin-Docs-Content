---
title: 清单与打包
description: 对照 manifest.json 配置后端入口、网页、资源、权限与存储，检查 .abp 包内文件和大小。
---

`.abp` 是 ZIP 格式的插件包。安装时宿主从包根目录读取 `manifest.json`。先选定后端，再决定是否需要网页。最小的可运行清单见[入门示例](/docs/plugin-development/v5/quickstart)。

## 清单字段

下表适用于 `api_level` 为数字 `5` 的插件。前两列给出实际 JSON 键和类型。

| 字段 | 类型 | 填写规则 |
| --- | --- | --- |
| `name` | 字符串 | 必填。插件显示名称，不能为空或带首尾空白，需符合下方路径规则 |
| `version` | 字符串 | 必填。建议使用如 `1.0.0` 的版本号 |
| `description`、`author`、`website` | 字符串 | 分别填写简介、作者和项目地址。没有网址时保留 `"website": ""` |
| `icon` | 字符串 | 必填。填写包内图标相对路径，无图标时填空字符串 |
| `api_level` | 数字 | 必填。本文使用 `5` |
| `runtime` | 字符串 | 可选。`javascript`、`python` 或 `component`，省略时使用 `component` |
| `entry` | 字符串 | 必填。依次对应 `.mjs` 或 `.js`、`.py`、`.wasm` |
| `wasi_version` | 非负整数 | 必填。内置脚本填 `0`，组件按编译目标填写，例如 `wasm32-wasip2` 示例填 `2` |
| `permissions` | 字符串数组 | 必填。无权限填 `[]`，按[宿主接口](/docs/plugin-development/v5/host-api)添加所需项 |
| `web_entry` | 字符串 | 可选。包内网页入口，扩展名为 `.html`，与 `entry`、`icon` 分开 |
| `additional_files` | 字符串数组 | 可选。逐个列出需要随包分发的后端模块、数据和许可证文件 |
| `id` | 字符串 | 可选。跨版本保持不变的标识，推荐首次发布就声明，如 `org.example.hello` |
| `enableSettingsButton` | 布尔值 | 可选。设为 `true` 后宿主顶栏显示[设置入口](/docs/plugin-development/v5/navigation)，点击事件由插件处理 |
| `storage_dirs` | 布尔值 | 可选。显式控制 `/data` 和 `/cache` 的挂载，详见[存储规则](/docs/plugin-development/v5/storage) |

`api_level`、`runtime`、`wasi_version` 各有用途。将 `wasi_version` 写成 `5` 无法选择 V5，也无法改变文件的编译格式。V5 网页自行控制布局，旧版 `disable_default_padding` 对网页内边距无效。

## 带依赖文件的示例

以下插件会从 `backend/main.mjs` 导入 `./format.mjs`，读取 `/plugin/assets/defaults.json`，将用户设置写入 `/data`。发布前需准备对应文件。

```json
{
  "id": "org.example.devices",
  "name": "设备助手",
  "version": "1.0.0",
  "description": "显示已连接设备",
  "author": "Example",
  "website": "",
  "icon": "assets/icon.png",
  "api_level": 5,
  "wasi_version": 0,
  "runtime": "javascript",
  "entry": "backend/main.mjs",
  "web_entry": "ui/index.html",
  "permissions": ["device"],
  "storage_dirs": true,
  "additional_files": ["backend/format.mjs", "assets/defaults.json"]
}
```

## 选择打包方式

安装 [V5 SDK](/docs/plugin-development/v5/quickstart) 后，在插件目录中使用 `astrobox-pack`。命令中的 `.` 表示项目根目录。`--web` 相对于项目根目录解析，`--out` 相对于执行命令的工作目录解析。省略 `--out` 时默认生成项目根目录下的 `<name>.abp`。

### 由 CLI 构建网页

```sh
npx astrobox-pack pack . --web web/index.html --out dist/devices.abp
```

使用上方清单时，CLI 读取源码 `web/index.html`，将构建结果直接写入包内 `ui/index.html`。源码地址和 `web_entry` 可以不同。CLI 不会改写源码，也不要求预先创建 `ui/`。

- 使用 `<script type="module" src="./main.js"></script>` 引入脚本。用模块导入或 CSS 引用图片和字体，让 Vite 在构建时处理资源。
- 默认构建采用 SDK 自带的 Vite 和单文件插件，关闭项目 Vite 配置、环境文件和 `public/` 复制，使用内置 PostCSS 配置。若项目依赖框架插件或自定义处理器，可以先自行构建。
- 构建结果只能有一个 HTML 文件。运行时拼接的相对路径不会自动变成内联资源。把图片放进 `additional_files` 也不会让网页能够通过 URL 访问它。

### 收录已构建网页或仅打包后端

```sh
npx astrobox-pack pack . --out dist/devices.abp
```

- **已有网页产物**　保留 `web_entry`，确保该路径已经存在且 HTML 自包含。CLI 直接收录，不会替你内联依赖。
- **无网页插件**　省略 `web_entry`，同时省略 `--web`。后端仍需有效的 `entry` 和清单。

## 检查包内文件

使用 ZIP 查看工具或执行 `unzip -l dist/devices.abp`。对照上方清单，包内应有以下文件。

```text
manifest.json
assets/icon.png
assets/defaults.json
backend/main.mjs
backend/format.mjs
ui/index.html
```

CLI 自动收录后端入口和非空图标，并在**包内清单**的 `additional_files` 中补入 `web_entry`、去除重复项。后端的相对导入不会被递归收集，目录名和通配符也不会自动展开。用 `unzip -p dist/devices.abp manifest.json` 可以检查最终清单。

| 项目 | 打包限制 |
| --- | --- |
| 网页入口 | 非空 UTF-8 HTML，内联后、压缩前最多 8 MiB |
| 整个包 | 压缩后最多 128 MiB，解压后合计最多 512 MiB |
| 文件数 | 最多 2048 个，包含根目录的 `manifest.json` |
| 路径 | 使用 `/` 分隔的相对路径，逐级为真实目录，末尾为普通文件。禁止符号链接、空路径段、`.`、`..` 和绝对路径 |

避免使用 Windows 保留文件名、以空格或点结尾的路径段，以及仅大小写或 Unicode 规范化形式不同的路径。`manifest.json` 已由打包器写入根目录，不要把它再列为附加文件。

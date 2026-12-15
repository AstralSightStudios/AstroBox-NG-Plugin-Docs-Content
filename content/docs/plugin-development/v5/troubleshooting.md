---
title: 调试与排错
description: 从打包产物、后端加载、网页握手到设备回包，按现象定位 V5 插件常见问题。
---

先用[入门示例](/docs/plugin-development/v5/quickstart)确认目标 AstroBox 能加载 API Level 5，再将业务代码分步接回。每次修改后端或网页源码都要重新打包并导入更新。插件详情中的重新加载操作会停止并重新启用已安装的插件，无法自动构建本地源码。

## 包无法导入或后端没有启动

先执行以下命令。将路径换成实际产物，也可用支持 ZIP 的工具查看。

```sh
unzip -t dist/hello-v5.abp
unzip -l dist/hello-v5.abp
unzip -p dist/hello-v5.abp manifest.json
```

| 现象或错误片段 | 优先检查 |
| --- | --- |
| `unsupported api_level` | 宿主是否支持数字 `5`。检查包内清单，避免把版本号写成字符串 |
| `entry does not match runtime` | 脚本是否显式声明 `javascript` 或 `python`。省略运行时会按 `component` 处理 |
| `Cannot read project file` | 相对路径、大小写和实际文件是否一致。检查是否把目录或符号链接写进了清单 |
| `Web build must emit only one HTML file` | 检查构建输出。静态资源改为内联，或先用项目自己的构建工具生成单文件 HTML |
| `exceeds the 8 MiB HTML limit` | 查看内联后的 HTML 大小。优先压缩图片、精简字体，较大的媒体可以从后端分块加载 |
| 找不到模块、导入或导出 | 脚本检查 `additional_files` 和入口导出名。组件检查 WIT 版本、world、可选回调和 `.wasm` 是否为新编译的组件 |

JS 后端使用 `console.log`，Python 后端使用 `print`。可以在加载、进入请求、调用宿主、返回结果四处记录简短日志。日志只需包含方法名、阶段、耗时和大小，避免输出用户文件、账号资料或完整设备消息。

## 网页白屏或握手失败

先在 HTML 放一段静态文字，再显示“模块已执行”“已连接”“已收到数据”三个状态。这样即使没有开发者工具，也能知道页面停在哪一步。

| 现象或错误片段 | 处理方法 |
| --- | --- |
| 完全没有网页 | 检查 `web_entry` 和包内路径。只写了 `entry` 会得到无网页插件 |
| 样式、图片或字体缺失 | 从包内打开最终 HTML 检查是否仍有外部引用。默认 CLI 不复制 `public/`，网页也不能按路径读取同包文件 |
| `requires an embedded plugin page`、`Missing AstroBox web session` | 直接在普通浏览器预览时缺少宿主环境。预览布局可以模拟业务数据，实际通信在插件窗口内验证 |
| `AstroBox web handshake timed out` | 确认页面只建立了一个客户端，未发生 iframe 整页导航。检查 SDK 和宿主版本是否匹配 |
| `plugin web frontend is stale` | 插件已重新加载，旧会话失效。通过新页面的客户端重新请求当前状态，丢弃旧的未完成结果 |
| 首屏短暂变浅又切回深色 | 优先使用宿主初始外观和 `astrobox.appearance`，检查是否还有系统主题监听或延迟查询覆盖结果，见[颜色偏好](/docs/plugin-development/v5/appearance) |
| 顶部或底部控件被遮挡 | 使用四边安全区变量。采用默认导航 CSS 时，检查外层有没有再次叠加相同边距 |

## 请求失败、响应过慢或收不到事件

| 现象或错误片段 | 处理方法 |
| --- | --- |
| `plugin does not handle web requests` | JS 入口导出 `onWebRequest`，Python 定义 `on_web_request`。不要在网页模块中实现后端入口 |
| `Invalid AstroBox response JSON` 或 JSON 校验失败 | 组件返回合法 JSON 文本，普通脚本返回可序列化的值。`BigInt`、字节和循环引用需要先转换 |
| `payload exceeds 256 KiB` | 按 UTF-8 计算序列化后的大小，减少单页条数，给大资源分块 |
| `Plugin web request limit exceeded`、`plugin web IPC queue is full` | 合并重复刷新，限制并发。当前宿主允许 8 个未完成请求，WebUI 每秒最多接收 60 次 |
| `plugin web IPC timed out` | 检查同一脚本是否在等待其他回调，或一次请求耗时超过宿主的 15 秒等待上限。先返回任务 ID，再分步执行 |
| 只能收到部分推送 | 页面就绪前的事件没有回放。检查订阅时机、主题拼写、取消订阅时机和插件是否重载 |
| 设备在线但没有回包 | 检查 `device`、`register_interconnect_recv`、`interconnect` 三项授权，核对目标地址、快应用包名和两端协议。先登记接收，再发送 |

## 更新后设置消失

优先检查安装前后插件的 `id` 与名称、目录挂载和读写路径。随包文件会被替换。脚本要写入 `/data` 需在清单中显式开启 `storage_dirs`。`/cache` 可被清理。不要在读取失败时立即用默认值覆盖原文件，详见[持久化存储](/docs/plugin-development/v5/storage)。

仍无法定位时，可提供宿主版本、运行平台、插件版本、脱敏后的清单、出错阶段和最小复现步骤。注明问题发生在首次安装、更新还是重新加载后。

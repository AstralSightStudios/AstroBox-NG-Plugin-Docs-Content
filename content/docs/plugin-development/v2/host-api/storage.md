---
title: 持久化存储
description: API Level 2 和 3 插件使用 Storage 接口保存设置，通过 WASI 目录管理持久化文件与缓存。
---

API Level 2 和 3 插件都能使用宿主提供的独立存储。更新插件会替换安装目录。需要在更新后保留的设置和文件，应写入 `storage` 或 `/data`。

| 内容 | 存放位置 | 示例 |
| --- | --- | --- |
| 小型设置和状态 | `astrobox:psys-host/storage` | 显示模式、上次选中的设备 |
| 需要保留的文件 | `/data` | 用户导入的图片、导出的记录 |
| 可以重新获取的文件 | `/cache` | 下载的封面、临时安装包 |
| 随版本发布的资源 | 安装目录 `.` | 默认配置、图标 |

## 接入键值存储

使用包含 `psys-storage` 的 [WIT 文件](../general/wit-files)。在 `wit/main.wit` 同级新建 `settings.wit`，按插件的 API Level 选择一段定义。

### API Level 2

```wit
package astrobox:main;

world settings-plugin {
    include psys-world-v2;
    include psys-storage;
}
```

使用 `psys-world` 的 Level 2 项目也可以保留原来的 world 名称，将第一行 `include` 写为 `include psys-world;`。

### API Level 3

```wit
package astrobox:main;

world settings-plugin {
    include psys-world-v3;
    include psys-storage;
}
```

保留 `psys-world-v3` 可继续使用 Level 3 的 UI 事件接口。

### Rust 示例

将原有 `wit_bindgen::generate!` 的 `world` 改为 `settings-plugin`，保留插件的生命周期和事件导出。以下示例保存提醒开关。仅在键不存在时默认开启提醒，已保存的 `false` 会在更新后继续生效。

```rust
wit_bindgen::generate!({
    path: "wit",
    world: "settings-plugin",
    generate_all,
});

use crate::astrobox::psys_host::storage;

const REMINDERS: &str = "reminders.enabled";

pub fn set_reminders(enabled: bool) -> Result<(), String> {
    storage::set(REMINDERS, if enabled { "true" } else { "false" })
}

pub fn reminders_enabled() -> Result<bool, String> {
    match storage::get(REMINDERS)?.as_deref() {
        None => Ok(true),
        Some("true") => Ok(true),
        Some("false") => Ok(false),
        Some(_) => Err("提醒开关必须是布尔值".into()),
    }
}

pub fn reset_reminders() -> Result<(), String> {
    storage::remove(REMINDERS)
}
```

`storage` 的函数同步返回结果，不需要 `.await`。键值存储无需在 `permissions` 中添加权限。

## 接口与配额

| 函数 | 成功时的行为 |
| --- | --- |
| `get(key)` | 返回保存的 JSON 文本。键不存在时返回 `none` |
| `set(key, value)` | 新增或覆盖一个键，值必须是合法的 JSON 文本 |
| `has(key)` | 返回键是否存在，值为 JSON `null` 的键也算存在 |
| `keys()` | 返回当前插件的全部键名 |
| `remove(key)` | 删除一个键。键不存在时也成功 |
| `clear()` | 清空当前插件的全部键值，保留文件和缓存 |

写入字符串时需要包含 JSON 引号。例如，Rust 中的 `storage::set("theme", r#""dark""#)?` 保存字符串 `dark`。写入 `"null"` 后，`get` 返回 `Ok(Some("null".to_owned()))`，删除键后返回 `Ok(None)`。

- 键名最多 **256 个 UTF-8 字节**。
- 单个值的 JSON 文本最多 **128 KiB**。
- 每个插件的键值文件最多 **1 MiB**，包含键名、转义字符和 JSON 结构开销。

格式错误、超出配额或读写失败时，接口返回错误字符串。读取失败时应保留原数据，避免把默认值写回。

## 仅使用文件存储

只需要保存文件时，在 [manifest.json](../general/manifest) 中加入以下字段即可，无需导入 `storage`。

```json
{
  "storage_dirs": true
}
```

```rust
use std::fs;
use std::io;

pub fn save_cover(bytes: &[u8]) -> io::Result<()> {
    fs::create_dir_all("/data/covers")?;
    fs::write("/data/covers/current.png", bytes)
}
```

`/data` 和 `/cache` 是插件内的 WASI 路径。缓存可能随时被清理，读取时应处理文件缺失的情况。

| `storage_dirs` | 挂载行为 |
| --- | --- |
| 省略 | 仅当编译后的组件实际导入 `astrobox:psys-host/storage` 时挂载两个目录 |
| `true` | 始终挂载两个目录 |
| `false` | 关闭两个目录的挂载，已导入的键值接口仍可用 |

> 启用挂载后，Rust 的 WASI 标准库也可能把 `./data/` 和 `./cache/` 解析到挂载目录。旧插件若需要继续读取安装包内的同名目录，同时使用键值存储，可设置 `"storage_dirs": false`。

## 更新、清理与卸载

- **更新插件**时保留键值和持久化文件。安装目录中的旧文件不会自动迁入 `/data`。如需更改插件名称，先以原名称发布带有固定 [`id`](../general/manifest) 的版本，改名版本继续使用同一个 `id`。
- **清理缓存**只删除 `/cache` 中的内容。插件详情页的**清除插件数据**会一并删除键值、`/data` 文件和缓存。清理时，运行中的插件会重启。
- **卸载插件**默认删除安装目录、键值、持久化文件和缓存。勾选“保留持久化数据”后，键值与 `/data` 文件会保留，缓存仍会删除。

## 宿主兼容性

支持 API Level 2 或 3 的旧版 AstroBox 可能尚未提供存储接口。组件一旦导入 `astrobox:psys-host/storage`，缺少该接口的宿主将无法实例化组件。若需支持这类宿主，应提供未导入该接口、也不依赖新挂载的兼容版本。

升级到 API Level 4 时可继续使用相同的键名和文件路径，详见 [Level 4 持久化存储](/docs/plugin-development/v4/host-api/storage)。

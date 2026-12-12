---
title: 持久化存储
description: 在 API Level 4 插件中使用 Rust、JavaScript 或 Python 保存设置，用 WASI 管理持久化文件与缓存。
---

插件更新会替换安装目录。需要在更新后继续使用的设置和文件，分别写入插件自己的键值存储和 `/data` 目录。

| 内容 | 存放位置 | 读取时的处理 |
| --- | --- | --- |
| 提醒开关、主题、上次选中的设备 | `storage` 键值存储 | 键不存在时使用默认值 |
| 用户导入的铃声、离线记录 | `/data` | 按需创建子目录，处理文件读写错误 |
| 缩略图、可重新下载的安装包 | `/cache` | 缓存缺失时重新生成或下载 |
| 随包图标、内置铃声 | 安装目录 `.` | 更新后读取新版本附带的资源 |

> 持久化存储是可选的宿主能力。使用键值接口时，WIT 需包含 `psys-storage`，宿主也需提供 `astrobox:psys-host/storage`。仅支持 API Level 4 的旧宿主可能缺少此接口，无法加载导入它的组件。

## 接入键值存储

在项目的 `wit/` 目录下新建 `reminders.wit`，将存储接口和已有的插件 world 组合起来。

```wit
package astrobox:main;

world reminders-v4 {
    include psys-world-v4;
    include psys-storage;
}
```

将生成绑定和构建组件时的目标 world 改为 `reminders-v4`，保留原来的生命周期和事件实现。已使用扩展 world 的插件可将上面的 `psys-world-v4` 换成原有 world，例如 [HTTP 服务器](./http-server) 使用的 `psys-world-v4-http`。

存储接口由多个 API Level 共用，导入名为 **`astrobox:psys-host/storage`**。六个方法均为同步 `func`，在异步回调中也可直接调用，无需 `await`。读写插件自己的存储无需在 `permissions` 中新增权限。

## 保存提醒开关

以下示例都用 `reminders.enabled` 保存 JSON 布尔值。界面打开时读取设置，用户切换开关时写入新值。只有键不存在时才默认开启，已保存的 `false` 会保持关闭。

### Rust

在原有的 `wit_bindgen::generate!` 中选择新的 world。读取和写入都返回 `Result`，调用方可分别处理读取失败和保存失败。

```rust
wit_bindgen::generate!({
    path: "wit",
    world: "reminders-v4",
    generate_all,
});

use crate::astrobox::psys_host::storage;

const KEY: &str = "reminders.enabled";

fn load_reminders() -> Result<bool, String> {
    match storage::get(KEY)?.as_deref() {
        None => Ok(true),
        Some("true") => Ok(true),
        Some("false") => Ok(false),
        Some(_) => Err("提醒设置应为布尔值".into()),
    }
}

fn save_reminders(enabled: bool) -> Result<(), String> {
    storage::set(KEY, if enabled { "true" } else { "false" })
}
```

### JavaScript

[JavaScript 组件](../getstarted/javascript)通过 WIT 模块导入存储方法。`get` 返回的文本需要解析一次，直接将字符串 `"false"` 用于条件判断会得到真值。

```js
import { get, set } from "astrobox:psys-host/storage";

const key = "reminders.enabled";

export function loadReminders() {
  const raw = get(key);
  if (raw === undefined) return true;
  const value = JSON.parse(raw);
  if (typeof value !== "boolean") throw new TypeError("提醒设置应为布尔值");
  return value;
}

export function saveReminders(enabled) {
  if (typeof enabled !== "boolean") throw new TypeError("提醒设置应为布尔值");
  set(key, JSON.stringify(enabled));
}
```

### Python

[Python 组件](../getstarted/python)使用 `componentize-py` 时，将 `-w` 参数设为 `reminders-v4`。在入口模块顶层导入 `storage`。

```python
import json
from wit_world.imports import storage

KEY = "reminders.enabled"

def load_reminders() -> bool:
    raw = storage.get(KEY)
    if raw is None:
        return True
    value = json.loads(raw)
    if not isinstance(value, bool):
        raise ValueError("提醒设置应为布尔值")
    return value

def save_reminders(enabled: bool) -> None:
    storage.set(KEY, json.dumps(enabled))
```

## 键值接口

键为字符串，值为一段合法的 JSON 文本。保存字符串时需包含 JSON 的双引号，例如 Rust 中使用 `storage::set("theme", r#""dark""#)?`。对象和数组也按 JSON 文本读写。

| 方法 | 成功时的行为 |
| --- | --- |
| `get(key)` | 返回可选的 JSON 文本。键不存在时返回 `none`，已保存的 JSON 空值返回 `some("null")` |
| `set(key, value)` | 新建或覆盖指定键 |
| `has(key)` | 判断键是否存在，值为 `null` 时仍返回 `true` |
| `keys()` | 列出当前插件的所有键 |
| `remove(key)` | 删除指定键，键不存在时也成功 |
| `clear()` | 清空当前插件的全部键值，保留 `/data` 和 `/cache` 中的文件 |

按 UTF-8 编码计算，单个键最多 **256 字节**，单个值最多 **128 KiB**。每个插件的键值文件最多 **1 MiB**，包括键名、转义字符和 JSON 结构。JSON 格式无效或超出配额时，写入失败，原值保持不变。

例如，恢复提醒开关的默认设置只需调用 `remove("reminders.enabled")`。下次读取时会使用默认值，其他设置不受影响。

## 文件与缓存

只使用文件存储的插件可直接在 [manifest.json](/docs/plugin-development/v2/general/manifest) 中加入以下字段，保留原有的 world。

```json
{
  "storage_dirs": true
}
```

| `storage_dirs` | WASI 目录 |
| --- | --- |
| 省略 | 最终组件实际导入 `astrobox:psys-host/storage` 时挂载 `/data` 和 `/cache` |
| `true` | 始终挂载两个目录 |
| `false` | 关闭两个目录的挂载，仍可调用已导入的键值接口 |

例如，用户选择的铃声保存在 `/data/ringtones/`。读取时只有文件缺失才回退到随包铃声，其他错误原样返回。

```rust
use std::{fs, io};

fn save_ringtone(audio: &[u8]) -> io::Result<()> {
    fs::create_dir_all("/data/ringtones")?;
    fs::write("/data/ringtones/custom.wav", audio)
}

fn load_ringtone() -> io::Result<Vec<u8>> {
    match fs::read("/data/ringtones/custom.wav") {
        Err(e) if e.kind() == io::ErrorKind::NotFound => fs::read("./assets/default.wav"),
        result => result,
    }
}
```

- 使用 `dialog.pick-file` 时，`copy-to` 可以直接指定 `/data/ringtones/custom.wav`。
- [安装队列](./queue)的 `file` 来源会移走文件。若需保留原件，先把待安装的副本写入 `/cache`，再将副本路径交给队列。
- 开启挂载后，部分 WASI 标准库会将 `./data/` 和 `./cache/` 解析到对应挂载目录。随包资源可放在 `./assets/`。需要继续访问安装目录中同名文件夹的插件，可使用 `"storage_dirs": false`。

## 更新与清理

从 [Level 2 或 3](/docs/plugin-development/v2/host-api/storage) 升级到 Level 4 时，只要宿主识别为同一插件，原有键值和 `/data` 文件就会保留。沿用相同的键名和数据类型即可继续读取。安装目录中的历史文件不会自动迁入新存储。

插件改名时需保留原有的 `id`，包括大小写。尚未声明 `id` 的插件先以原名称发布带固定 `id` 的版本，后续版本再改名。如果已有数据或缓存且宿主无法确认安装来源与原版本一致，更新或重装时会请求用户授权。

| 用户操作 | 键值和 `/data` | `/cache` |
| --- | --- | --- |
| 清理缓存 | 保留 | 删除 |
| 清除插件数据 | 删除 | 删除 |
| 卸载并勾选「保留持久化数据」 | 保留 | 删除 |
| 默认卸载 | 删除 | 删除 |

清理操作会重启正在运行的插件。卸载时安装目录始终会被删除。

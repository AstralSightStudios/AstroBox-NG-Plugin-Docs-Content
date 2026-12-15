---
title: 持久化存储
description: 在 V5 网页界面中读写插件设置，使用 /data 保存文件，使用 /cache 存放可重新生成的内容。
---

插件更新会替换安装目录。需要跨版本保留的设置和文件，应由插件后端写入宿主管理的存储。网页每次打开时向后端读取当前值，保存成功后再更新界面。

> 自AstroBox2.3.0起开始支持。Rust 组件可导入 `astrobox:psys-host/storage` 使用键值存储。内置 JavaScript 和 Python 后端可以显式开启文件目录，见下方的脚本示例。

## 数据放在哪里

| 内容 | 存放位置 | 插件更新后 |
| --- | --- | --- |
| 提醒开关、主题、上次选中的设备 | `storage` 键值存储 | 保留 |
| 用户导入的文件、离线记录 | `/data` | 保留 |
| 缩略图、可重新下载的资源 | `/cache` | 可能被清理，读取时需处理文件缺失 |
| 网页、图标、随包发布的默认配置 | 组件的安装目录 `.` 或脚本的 `/plugin` | 由新版本替换 |

每个插件有独立的存储空间。网页运行在沙箱中，无法直接访问后端的 WASI 目录。需要跨版本保留的数据应通过插件后端保存，不能依赖网页的 `localStorage`。

## 保存提醒开关

以下示例使用 `reminders.enabled` 保存布尔值。首次打开时默认开启，此后按已保存的值显示。读取失败时向页面返回错误，避免用默认值覆盖已有设置。

### 接入存储接口

在 [Rust 模板](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Rust) 的 WIT 目录下新增 `reminders.wit`，同时引入 V5 的后端接口和存储接口。

```wit
package astrobox:main;

world reminders-plugin {
    include psys-world-v5;
    include psys-storage;
}
```

使用[组件入门示例](/docs/plugin-development/v5/component)时，将 `wit_bindgen::generate!` 的 `world` 改为 `"reminders-plugin"`。若模板在 `build.rs` 中生成绑定，在那里改用 `reminders-plugin` 即可。保留原有的 `on_load` 和 `on_event` 实现。存储接口使用 `astrobox::psys_host::storage`，调用时无需 `.await`。

### 后端读写设置

在 `src/lib.rs` 的 `impl Guest` 中实现 `on_web_request`。`reminders.get` 和 `reminders.set` 是此插件自定义的请求名。网页只传递开关值，存储键由后端确定。

```rust
async fn on_web_request(method: String, payload: String) -> Result<String, String> {
    use astrobox::psys_host::storage;

    const KEY: &str = "reminders.enabled";

    match method.as_str() {
        "reminders.get" => match storage::get(KEY)? {
            None => Ok("true".into()),
            Some(value) if matches!(value.as_str(), "true" | "false") => Ok(value),
            Some(_) => Err("已保存的提醒设置格式无效".into()),
        },
        "reminders.set" => {
            if !matches!(payload.as_str(), "true" | "false") {
                return Err("提醒开关必须是布尔值".into());
            }
            storage::set(KEY, &payload)?;
            Ok(payload)
        }
        _ => Err("未知请求".into()),
    }
}
```

### 网页读取和保存

[Web SDK](/docs/plugin-development/v5/web) 的 `web.request` 会把请求参数编码为 JSON 文本，并将后端返回的 JSON 文本解析为 JavaScript 值。保存开关时直接传入布尔值 `false`，传入字符串 `"false"` 会被后端拒绝。

```html
<label>
  <input id="reminders" type="checkbox" disabled />
  启用提醒
</label>
<output id="status" aria-live="polite"></output>

<script type="module">
  import { connectAstroboxWeb } from "@astrobox/plugin-v5/web";

  const web = connectAstroboxWeb();
  const toggle = document.querySelector("#reminders");
  const status = document.querySelector("#status");

  async function load() {
    toggle.disabled = true;
    try {
      toggle.checked = await web.request("reminders.get");
      toggle.disabled = false;
      status.textContent = "";
    } catch (error) {
      status.textContent = error.message;
    }
  }

  toggle.addEventListener("change", async () => {
    toggle.disabled = true;
    try {
      toggle.checked = await web.request("reminders.set", toggle.checked);
      status.textContent = "已保存";
      toggle.disabled = false;
    } catch (error) {
      await load();
      status.textContent = error.message;
    }
  });

  window.addEventListener("pagehide", () => web.close(), { once: true });
  load();
</script>
```

如果项目已有共享的 `web` 客户端，复用现有实例，并由网页入口统一管理连接的关闭。

## 键值接口

键是字符串，值是合法的 JSON 文本。对象、数组、数字、布尔值、字符串和 `null` 都可以保存。保存字符串 `dark` 时，传给 `set` 的 JSON 文本需包含双引号，例如 Rust 的 `r#""dark""#`。

| 方法 | 成功时的行为 |
| --- | --- |
| `get(key)` | 返回可选的 JSON 文本。键不存在时返回 `none`，已保存的 JSON 空值返回 `some("null")` |
| `set(key, value)` | 新建或覆盖一个键 |
| `has(key)` | 返回键是否存在，值为 `null` 的键也返回 `true` |
| `keys()` | 返回当前插件的所有键 |
| `remove(key)` | 删除一个键，键不存在时也成功 |
| `clear()` | 清空当前插件的全部键值，保留 `/data` 和 `/cache` 中的文件 |

按 UTF-8 编码计算，单个键最多 **256 字节**，单个值最多 **128 KiB**。每个插件的键值文件最多 **1 MiB**，包含键名、转义字符和 JSON 结构占用的空间。写入无效 JSON 或超出配额时，`set` 返回错误，原值保持不变。

## 保存文件与缓存

组件和内置脚本都可以使用宿主挂载的目录。只需文件存储时，在 `manifest.json` 中合并以下字段即可，无需引入键值接口。

```json
{
  "id": "org.example.reminders",
  "storage_dirs": true
}
```

| `storage_dirs` | `/data` 和 `/cache` 的挂载条件 |
| --- | --- |
| 省略 | 最终编译出的组件实际导入 `astrobox:psys-host/storage` 时挂载。内置脚本默认不挂载 |
| `true` | 始终挂载 |
| `false` | 关闭目录挂载，仍可使用已导入的键值接口 |

使用明确的路径区分用户文件和缓存。例如，原始铃声保存在 `/data`，可重新生成的波形预览保存在 `/cache`。

```rust
use std::fs;

fn save_ringtone(audio: &[u8], waveform: &[u8]) -> std::io::Result<()> {
    fs::create_dir_all("/data/ringtones")?;
    fs::write("/data/ringtones/custom.wav", audio)?;
    fs::write("/cache/waveform.bin", waveform)
}
```

> 启用挂载后，部分 WASI 标准库也会将 `./data/` 和 `./cache/` 解析到对应的挂载目录。随包资源可使用 `./assets/`。已有插件如果依赖安装目录中的同名文件夹，可设置 `"storage_dirs": false`。

### 脚本后端保存设置

内置脚本的 `host` 由 `psys-world-v5` 生成，默认不含 `host.storage` 键值接口。清单中设置 `"storage_dirs": true` 后，可以直接用文件保存数据。下面的 Python 入口与上面的提醒开关网页使用相同的请求名。

```python
import json
import os

PATH = "/data/reminders.json"


def on_web_request(method, payload, host):
    if method == "reminders.get":
        try:
            with open(PATH, "r", encoding="utf-8") as stream:
                value = json.load(stream)
        except FileNotFoundError:
            if not os.path.isdir("/data"):
                raise RuntimeError("请检查 storage_dirs 和宿主版本")
            return True
        if type(value) is not bool:
            raise ValueError("已保存的提醒设置格式无效")
        return value

    if method == "reminders.set":
        if type(payload) is not bool:
            raise ValueError("提醒开关必须是布尔值")
        with open(PATH + ".tmp", "w", encoding="utf-8") as stream:
            json.dump(payload, stream)
        os.replace(PATH + ".tmp", PATH)
        return payload

    raise ValueError("未知请求")
```

JavaScript 后端可以使用 QuickJS 的 `qjs:std` 模块读取文件，例如 `std.loadFile("/plugin/assets/defaults.json")`。先用 `import * as std from "qjs:std"` 引入模块，并在 `additional_files` 中列出默认配置。脚本写入时使用 `/data` 或 `/cache`。只在文件确实不存在时回退到默认值，解析失败应报告错误。

## 更新、清理与卸载

插件的 `id` 用于跨版本识别同一插件。建议采用 `org.example.reminders` 这样的固定标识，最长 128 个 ASCII 字符，按点分段，每段只能包含英文字母、数字、下划线和连字符，且不能为空。

- 已登记 `id` 的插件可以更改显示名称，更新时需保留原 `id`，包括大小写。
- 未声明 `id` 的旧插件按名称匹配。如需改名，先发布一个名称不变、补齐 `id` 的版本，之后再改名。安装目录中的历史文件不会自动迁入新存储。
- 更新或重装时，若已有数据或缓存且宿主无法确认安装包与原版本来源一致，需经用户确认后才能访问。

| 用户操作 | 键值和 `/data` | `/cache` |
| --- | --- | --- |
| 清理缓存 | 保留 | 删除 |
| 清除插件数据 | 删除 | 删除 |
| 卸载并勾选「保留持久化数据」 | 保留 | 删除 |
| 默认卸载 | 删除 | 删除 |

清理操作会重启正在运行的插件。卸载时安装目录始终会被删除。

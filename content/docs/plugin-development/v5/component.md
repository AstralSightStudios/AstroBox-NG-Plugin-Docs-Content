---
title: Rust 组件后端
description: 使用 psys-world-v5 生成 Rust 绑定，编译 Wasm 组件并接入同一个 Echo 网页。
---

如果使用[官方 Rust 模板](https://github.com/AstralSightStudios/AstroBox-NG-Plugin-Template-Rust)，沿用模板生成绑定的方式即可。以下示例从[入门项目](/docs/plugin-development/v5/quickstart)继续，保留 `web/` 和已安装的打包工具，直接在 Rust 源文件中生成绑定。两种生成方式选一种。

## 准备 WIT 和项目

安装支持 Rust 2024 的稳定版工具链，在 `hello-v5` 下执行以下命令。已有 `wit/` 时先核对版本，确保包含 `main.wit` 及其依赖目录 `deps/`。

```sh
rustup target add wasm32-wasip2
git clone --depth 1 https://github.com/AstralSightStudios/AstroBox-Plugin-WIT.git wit
mkdir src
```

创建 `Cargo.toml`。`cdylib` 会生成可作为后端入口的构建产物。

```toml
[package]
name = "hello-v5"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[dependencies]
wit-bindgen = "=0.63.0"
serde_json = "1"
```

## 实现后端导出

将以下代码保存到 `src/lib.rs`。`psys-world-v5` 定义组件可导入的宿主接口，以及必须实现的 `astrobox:psys-web-v5/backend`。即使暂时不处理事件，也要实现 `on_event`。

```rust
wit_bindgen::generate!({
    path: "wit",
    world: "psys-world-v5",
    generate_all,
});

use exports::astrobox::psys_web_v5::backend::{EventType, Guest};

struct Plugin;
export!(Plugin);

impl Guest for Plugin {
    async fn on_load() -> Result<(), String> {
        Ok(())
    }

    async fn on_event(_kind: EventType, _payload: String) {}

    async fn on_web_request(method: String, payload: String) -> Result<String, String> {
        if method != "echo" {
            return Err("未知方法".into());
        }
        let text: String = serde_json::from_str(&payload)
            .map_err(|_| "请输入文本".to_owned())?;
        if text.encode_utf16().count() > 200 {
            return Err("请输入不超过 200 个字符的文本".into());
        }
        astrobox::psys_web_v5::host::emit("echo.received", &payload)?;
        Ok(serde_json::json!({ "echo": text }).to_string())
    }
}
```

| 导出 | 何时调用 | 注意事项 |
| --- | --- | --- |
| `on_load` | 后端加载时 | 进行初始化和必要的注册，返回 `Err` 会导致加载失败 |
| `on_event` | 收到设备、定时器等[宿主事件](/docs/plugin-development/v5/host-api/events)时 | 按 `EventType` 选择载荷格式，`payload` 是原始文本 |
| `on_web_request` | 网页发起业务请求时 | 入参和成功值都是 JSON 文本，`Err` 的字符串会成为网页请求的错误 |

这里 `payload` 已经是合法的 JSON 文本，所以可以原样传给 `emit`。若网页要收到字符串 `ok`，应返回 `Ok(serde_json::json!("ok").to_string())`。直接返回裸文本 `ok` 会导致 JSON 校验失败。无需返回数据时可以返回 `Ok("null".into())`。

## 编译并打包

将入门清单中的以下三个字段改为对应值。保留 `api_level: 5`、`web_entry` 以及其他必填字段。

```json
{
  "runtime": "component",
  "entry": "hello_v5.wasm",
  "wasi_version": 2
}
```

在项目根目录执行以下命令。这里使用 Rust 的 `wasm32-wasip2` 编译目标，Cargo 会将包名中的短横线转换为下划线。

```sh
cargo build --lib --release --target wasm32-wasip2
cp target/wasm32-wasip2/release/hello_v5.wasm .
npx astrobox-pack pack . --web web/index.html --out dist/hello-v5-rust.abp
```

检查包内 `entry` 指向编译出的组件。若配置了 `CARGO_TARGET_DIR`，按实际输出目录修改复制命令。导入后仍用“发送”测试返回值和事件。建议为发布版本保存 `Cargo.lock` 和实际使用的 WIT 提交号。

## 扩展组件能力

- **普通宿主调用**　设备、定时器等共享接口在 `astrobox::psys_host_v4` 下。V5 的注册和网页推送在 `astrobox::psys_web_v5` 下。WIT 的 `async func` 在 Rust 中需要 `.await`，同步的 `host::emit` 直接调用。
- **持久化**　按[存储指南](/docs/plugin-development/v5/storage)创建包含 `psys-world-v5` 和 `psys-storage` 的 world，在上面的宏里改用新名称。只使用文件时可以直接声明 `storage_dirs`。
- **HTTP 服务、CanopusConnect、资源安装**　这些能力各有独立的回调导出。按需把[相应的导出 world](/docs/plugin-development/v5/host-api) 加入自己的 world，并实现新生成的 `Guest` trait。
- **原始网络**　有需要时改用 `psys-world-v5-sockets`，查看 [WASI 0.3 网络权限](/docs/plugin-development/v5/host-api/network)。编译目标名、插件 API 等级和 Socket 接口版本是三个独立概念。

接口签名以项目引入的 [world 定义](https://github.com/AstralSightStudios/AstroBox-Plugin-WIT/blob/main/main.wit) 和 [V5 导出定义](https://github.com/AstralSightStudios/AstroBox-Plugin-WIT/blob/main/deps/astrobox-psys-web-v5.wit) 为准。

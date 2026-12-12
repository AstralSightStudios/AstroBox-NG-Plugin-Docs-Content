---
title: WIT 文件
---

## 什么是 WIT 文件

**WIT（WebAssembly Interface Types）** 文件用于描述 **WebAssembly 组件的接口定义**，包括：

- 函数签名
- 数据结构
- 模块 / 世界（world）定义
- 组件之间的调用契约

在 AstroBox 插件体系中，WIT 文件用于定义：

- 插件可以调用的 AstroBox 接口
- AstroBox 可以回调插件的能力边界

我们将 WIT 文件统一放置在 [AstroBox-Plugin-WIT](https://github.com/AstralSightStudios/AstroBox-Plugin-WIT) 仓库中，并在不同语言的插件模板中作为按需更新的git submodule存在。**请确保在插件开发过程中始终使用最新的 WIT 文件。**

---

## 概念区分

- WIT 是 **接口规范**
- WASM 是 **实现**
- API Level、组件导入和宿主版本共同决定可用接口

插件通过 WIT 文件在编译期获得类型安全的接口绑定。

---

## 更新策略

### 核心原则

> **WIT 文件将持续更新以新增接口，但不会移除或破坏已有接口。**

因此：

- ✅ **低 API Level 和高 API Level 的插件项目** **都可以使用最新的 WIT 文件**
- ❌ **无需停留在某个旧版本的 WIT**

---

## WIT 与 API Level 的关系

### 1. 编译期行为

绑定生成器根据所选的 world 生成接口。更新 WIT 文件后，插件仍需在自己的 world 中引入所需的可选接口。

### 2. 运行期行为

宿主必须同时支持插件声明的 `api_level` 和编译后组件实际导入的接口。缺少必需的导入时，插件无法实例化。

---

## 可选接口示例

API Level 2 和 3 的插件可以在原有 world 基础上加入 `include psys-storage;`，使用 `astrobox:psys-host/storage` 保存设置。原有的生命周期与事件导出继续保留，具体写法见[持久化存储](../host-api/storage)。

---

## 常见问题

#### Q: 为什么允许“能编译但不能用”
这种设计的目的在于：

- 保证 **单一、持续演进的 WIT 接口文件**
- 避免 WIT 文件碎片化、版本锁死
- 将兼容性判断集中到 **运行时 + Manifest**

API Level 是**能力声明**，而不是类型系统的一部分。

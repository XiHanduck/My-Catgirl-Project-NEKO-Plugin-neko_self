# neko_self — 自述、边界与角色卡（N.E.K.O. 插件 0.5.2）

## 想法来源

- B 站视频：[「如何让一条大肥鱼产生自我和意愿」](https://www.bilibili.com/video/BV1qJ1pzoEzq)
- GitHub：[dmmjniang-creator/dsh-river-dialogue-data](https://github.com/dmmjniang-creator/dsh-river-dialogue-data)（河流）

借“自述、边界、可修改、可回滚”的设计思路；实现与代码为原创，不包含上述项目代码。

## 插件如何安装、使用

### 安装

在 N.E.K.O. 插件管理「导入插件包」选择 `neko_self-0.5.2.neko-plugin`。
这是官方 `.neko-plugin` 格式；不需要改后缀，也不需要 `.neko-bundle`。
从源码使用或开发时，把 `neko_self/`（含 `plugin.toml`）放到 N.E.K.O. 插件目录，
或用开发模式关联该目录。

### 使用

1. 启动插件，当前本地全部角色卡会被一次性处理。
2. 在卡面 UI 可直接查看/修改 `自述` / `边界`；所有卡都已有这两个字段。
3. 工具：主对话 `neko_self_read` / `neko_self_edit` / `neko_self_remember` /
   `neko_self_search`；插件入口 `tool_specs` / `tool_call`，按当前卡工作。
   **工具不会自动改自述**：需要模型主动调用。人格提示里已加入“自我维护”引导，
   但也可以直接明确要求她：“先读自述，再用 neko_self_edit 把……写进去。”
4. 用 `edit_self` 或恢复快照会即时同步镜像和提示。在卡面 UI 手动改 `自述`/`边界` 不会实时同步；
   关闭插件时写入保存块，下次开启恢复并刷新镜像。
5. 关闭插件：可见字段/旧人格恢复，卡内保存块保留；再开启直接读取保存块。
6. 彻底回到旧人格：关闭插件后删除各卡 `_reserved.neko_self`，再开启重新合并。

## 插件说明

开启插件时处理本地**全部角色卡**：把原卡人格字段与 `persona_override.profile` 并入
`自述`，清空 `profile`，用 `自述 + 边界` 生成人格提示，并把最新自述/边界保存到卡内
`_reserved.neko_self`。关闭时回滚可见卡面与旧人格提示，但保存块保留；下次开启直接读取。
不修改其它插件。

字段关系：

| 字段 | 值 | 是否跟随 |
|---|---|---|
| `自述` | 唯一的自述来源 | — |
| `边界` | 唯一的边界来源 | — |
| `核心特质` | 自述全文（兼容镜像） | 跟随 `自述` |
| `行为特点` | 边界全文（兼容镜像） | 跟随 `边界` |
| `背景` | 自述全文（兼容镜像） | 跟随 `自述` |
| `自称` / `昵称` | 身份字段 | 不跟随 |

`核心特质`、`行为特点`、`背景` 是给未修改读取方用的兼容镜像，会与自述/边界显示重复。
请改 `自述` / `边界`，不要直接改镜像。`喜好 / 厌恶 / 一句话台词` 没有镜像。

## 插件如何工作

1. 开启：备份每张卡的原普通字段与 `_reserved`；优先读取卡内保存块，没有保存块才从旧人格字段和
   旧 `profile` 生成自述。
2. 覆盖：每卡写入 `自述`、`边界`、兼容镜像，并替换 `persona_override`
   （`preset_id=""`、`source=neko_self`、`profile={}`）。
3. 保存：每卡最新 `self` / `boundaries` / `nickname` 写入 `_reserved.neko_self`。
4. 关闭：回滚每张卡的可见原字段与旧 `_reserved`，只保留 `_reserved.neko_self`。
5. 下次开启：读取保存块；运行中手动编辑的可见自述/边界会在关闭时被写入保存块。

数据位置：`%LOCALAPPDATA%\N.E.K.O\plugins\neko_self\data`（`overlay_state.json`、
`snapshots/`、`notes/`、`audit.jsonl`、`policy.json`）。卡内保存块为
`_reserved.neko_self = {self, boundaries, nickname, saved_at}`。

## 已知限制

- 全局开启/关闭会触及所有卡，可能刷新近期会话。
- 插件运行期间新导入的卡需要重启/重载后才纳入全局叠加。
- 自述上限 6000 字；未镜像 `喜好/厌恶/一句话台词`。
- 本插件不附带也不依赖 `neko_qq` 补丁；QQ 端直接调用工具需要另做模型侧适配。
- 崩溃/卸载未正常关闭时，卡可能停在上次叠加状态；重新启用再停用可恢复。

## 许可

MIT，见 `LICENSE`。


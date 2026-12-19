# neko_self

让 N.E.K.O. 的角色卡拥有可自我维护的 **自述** 和只读的 **边界**；开启时作用于全部本地角色卡，关闭时回滚可见卡面，但把自述/边界保存在卡片内部供下次读取。

当前版本：`0.5.2` · 许可：MIT

## 想法来源

- B 站视频：[「如何让一条大肥鱼产生自我和意愿」](https://www.bilibili.com/video/BV1qJ1pzoEzq)
- GitHub：[dmmjniang-creator/dsh-river-dialogue-data](https://github.com/dmmjniang-creator/dsh-river-dialogue-data)（河流）

借的是“自述、边界、可修改、可回滚”这套设计思路；本项目的代码、文案和实现为原创，没有复制上述项目的代码。

## 插件如何安装、使用

### 安装

在 N.E.K.O. 插件管理里选择「导入插件包」，选中：

```text
dist/neko_self-0.5.2.neko-plugin
```

这是官方 `.neko-plugin` 格式。本仓库只有一个插件，所以没有 `.neko-bundle`。

从源码加载时，把 `neko_self/`（包含 `plugin.toml` 的目录）复制到：

```text
%LOCALAPPDATA%\N.E.K.O\.neko-plugin-installations\plugins\neko_self\
```

重启/刷新插件后启动；也可以直接用 N.E.K.O. 插件开发模式关联 `neko_self/` 源码目录。

> 安装前建议备份 `%LOCALAPPDATA%\N.E.K.O\config\characters.json`。
> 开发、打包、发布到 GitHub 的说明见 [DEVELOPMENT.md](DEVELOPMENT.md)。

### 使用

1. 启动 `neko_self`。插件会一次性处理当前本地所有角色卡。
2. 在卡面 UI 里查看或修改 `自述` / `边界`；所有卡都已有这两个字段，不需要为了叠加而切换当前卡。
3. 也可以让 N.E.K.O. 主对话调用工具修改当前卡的 `自述`，或者从插件入口
   `tool_specs` / `tool_call` 调用。**工具不会自动触发**：需要模型选择调用；
   人格提示已加入“自我维护”引导，但最直接的方式是明确说：
   “先读你的自述，再用 neko_self_edit 把……写进去”。
4. 关闭插件：可见字段与旧人格提示恢复；最新 `自述` / `边界` 留在卡内
   `_reserved.neko_self`。
5. 再次开启：直接读取卡内保存块，不重新合并旧人格。
6. 想彻底回到旧人格：关闭插件后删除各卡的 `_reserved.neko_self`，再开启会重新合并旧人格。

### 同步时机

- 用 `edit_self` 或恢复快照：即时同步自述、兼容镜像和 `persona_override`。
- 在卡面 UI 直接修改 `自述` / `边界`：插件关闭时写入保存块，下次开启恢复并刷新镜像；
  **不是输入时实时同步**。
- `自称`、`昵称` 是身份字段，不随自述/边界自动变化；要改身份字段，建议先关闭插件再改原卡。

### 工具

- N.E.K.O. 主对话：`neko_self_read`、`neko_self_edit`、`neko_self_remember`、
  `neko_self_search`。
- 插件入口：`tool_specs` / `tool_call`。
- 工具按当前卡工作。`边界` 面向 AI 只读；主人可在卡面维护。

## 插件说明

这是一个 N.E.K.O. 角色卡插件：

- 给每张角色卡增加 `自述` 与 `边界`。
- 把原卡人格字段和 `persona_override.profile` 合并进 `自述`，清空独立的 `profile`。
- 把 `persona_override` 换成由 `自述 + 边界` 生成的提示词。
- 给主对话模型提供自我/日记工具；所有本地卡一起处理。
- 卡面读取兼容层放在插件内部，不修改 `neko_qq` 等其它插件。
- 最新自述/边界保存到卡内 `_reserved.neko_self`，下次开启直接读取。
- 关闭插件回滚可见卡面，但不丢卡内保存的编辑结果。

### 字段与兼容镜像

| 字段 | 内容 | 是否跟随 |
|---|---|---|
| `自述` | 唯一的自述来源 | — |
| `边界` | 唯一的边界来源 | — |
| `核心特质` | 自述全文（兼容镜像） | 跟随 `自述` |
| `行为特点` | 边界全文（兼容镜像） | 跟随 `边界` |
| `背景` | 自述全文（兼容镜像） | 跟随 `自述` |
| `自称` / `昵称` | 身份字段 | 不跟随 |

界面里会看到多份自述/边界，是因为 `核心特质`、`行为特点`、`背景` 是给未修改的读取方用的标准字段镜像，不是额外的人格来源。请只编辑 `自述` / `边界`；直接改镜像会在插件同步时被覆盖。

`喜好 / 厌恶 / 一句话台词` 没有做镜像；硬编码读取它们的旧插件会读空。

## 插件如何工作

### 开启：遍历所有卡

1. 读取 `characters.json`，对每张卡备份原普通字段和 `_reserved`，写入插件数据目录的
   `overlay_state.json`。
2. 优先读取该卡已有的 `_reserved.neko_self` 保存块：
   - 有：直接使用其中的自述、边界、昵称；
   - 没有：把该卡旧的 `核心特质/行为特点/喜好/厌恶/一句话台词/背景` 和
     `persona_override.profile` 合并进该卡的 `自述`。
3. 写回普通字段：身份字段 + `自述` + `边界` + 兼容镜像。
4. 替换该卡的 `persona_override`：`preset_id=""`、`source=neko_self`、`profile={}`，
   `prompt_guidance` 只由该卡自述/边界生成。
5. 把最新自述/边界/昵称写入卡内 `_reserved.neko_self`，刷新角色配置。

### 编辑：自述、边界与镜像

- `自述` 和 `边界` 是唯一可编辑的源头。
- 兼容镜像由这两个字段生成，不是独立人格设置。
- `edit_self` 修改当前卡的自述时，会同时更新卡面字段、`persona_override` 和保存块。
- 手动改卡面字段不会触发插件事件；插件只能在关闭或重新开启时捕获并同步。

### 关闭：回滚但保留保存块

- 关闭/停用时，恢复每张卡原始普通字段和旧 `_reserved`（包括旧 `persona_override` 与旧
  `profile`）。
- 只保留 `_reserved.neko_self` 保存块。
- 因此“关闭回滚”和“下次自动读回”同时成立：可见卡面回滚，编辑结果留在卡内保存块。

### 兼容层

未修改的插件仍按标准字段读卡，所以开启期间：

- `核心特质` = `自述`
- `行为特点` = `边界`
- `背景` = `自述`

这会让界面出现重复内容，但不需要改其它插件。`自称`、`昵称` 仍来自身份字段。

### 数据位置

- 插件状态/原卡备份：`%LOCALAPPDATA%\N.E.K.O\plugins\neko_self\data\overlay_state.json`
- 快照：`%LOCALAPPDATA%\N.E.K.O\plugins\neko_self\data\snapshots\`
- 日记：`%LOCALAPPDATA%\N.E.K.O\plugins\neko_self\data\notes\`
- 审计：`%LOCALAPPDATA%\N.E.K.O\plugins\neko_self\data\audit.jsonl`
- 卡内保存块：`_reserved.neko_self = {self, boundaries, nickname, saved_at}`

### 已知限制

- 全局开启/关闭会触及所有卡，可能刷新各卡近期会话。
- 运行期间新导入的卡，需要重启/重载插件后才纳入全局叠加。
- 自述上限 6000 字；原卡旧字段较长时合并后的自述也较长。
- 未镜像 `喜好 / 厌恶 / 一句话台词`。
- 插件崩溃或卸载未正常关闭时，卡可能停在上次叠加状态；重新启用再停用，或用状态备份恢复。
- 本插件不附带、也不依赖 `neko_qq` 补丁；QQ 端若要直接调用 self 工具，需要另做模型侧适配。
- 本仓库不含用户数据、账号、密钥、日记或 N.E.K.O. 官方美术资源。

## 许可

MIT，见 [LICENSE](LICENSE)。灵感来源与第三方说明见 [NOTICE.md](NOTICE.md)。


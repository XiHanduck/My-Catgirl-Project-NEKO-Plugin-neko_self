# 开发与发布

## 仓库结构

```text
README.md                 项目说明（想法来源、插件说明、安装使用、工作原理）
RELEASE_NOTES.md          当前版本发布说明
DEVELOPMENT.md            本文件：开发、打包、GitHub 发布
CHANGELOG.md              版本历史
LICENSE                   MIT
NOTICE.md                 灵感来源与其它说明
VERSION                   当前版本号
.gitignore
neko_self/                插件源码
  plugin.toml
  __init__.py
  README.md
  LICENSE
  CHANGELOG.md
dist/
  neko_self-0.5.2.neko-plugin   官方可导入包
```

## 本地开发

把 `neko_self/` 复制到 N.E.K.O. 插件目录，或用 N.E.K.O. 插件开发模式关联包含 `plugin.toml` 的 `neko_self/` 目录。修改后重载插件，测试通过再打包。

## 构建 `.neko-plugin`

在 N.E.K.O. 插件开发模式中对 `neko_self` 点“打包”，或调用插件服务：

```http
POST /plugin-cli/build
Content-Type: application/json

{"mode":"single","plugin":"neko_self","out":"...\\neko_self-0.5.2.neko-plugin"}
```

`out` 必须位于运行后端的机器上的 `.neko-plugin-packages` 目录内。构建后可以校验：

```http
POST /plugin-cli/inspect
{"package":"neko_self-0.5.2.neko-plugin"}

POST /plugin-cli/verify
{"package":"neko_self-0.5.2.neko-plugin"}
```

## 发布到 GitHub

仓库根目录就是本目录（`README.md` 在上层，`neko_self/` 在下面）。

```bash
git init
git add .
git commit -m "neko_self v0.5.2"
git branch -M main
git remote add origin <你的 GitHub 仓库地址>
git push -u origin main
```

创建 GitHub Release：

- Tag：`v0.5.2`
- 正文：使用 `RELEASE_NOTES.md`
- 附件：上传 `dist/neko_self-0.5.2.neko-plugin`

不要把本机 `%LOCALAPPDATA%\N.E.K.O\plugins\neko_self\data` 下的数据、`characters.json`、
API Key 或账号信息加进仓库；本源码目录已经隔离了这些内容。

## 版本说明

- 版本号同时出现在 `VERSION`、`neko_self/plugin.toml`、发布说明和包文件名中，发布前保持一致。
- `.neko-plugin` 是给 N.E.K.O. 导入的文件；`source.zip` 只用于 GitHub 源码分发。


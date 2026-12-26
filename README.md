# XTools.Store

XTools 插件分发仓库。打开 XTools 的「设置 → 扩展商店 → 插件源」，填入本仓库根目录的绝对路径，保存并刷新。可在下方的 PowerShell 命令中查看当前路径。

```powershell
(Get-Location).Path
```

发布到 GitHub 后，也可以使用仓库主页地址。使用静态 HTTPS 服务时，请填写指向根目录 `index.json` 的完整地址。

## 插件目录

- [网页快开与书签](plugins/bookmarks/0.1.0/README.zh.md) · bookmarks
- [取色器](plugins/color/0.1.0/README.zh.md) · color
- [编码转换工具](plugins/encode/0.1.0/README.zh.md) · encode
- [文件搜索](plugins/file-index/0.1.0/README.zh.md) · file-index
- [图标库画廊](plugins/iconpacks-gallery/0.1.0/README.zh.md) · iconpacks-gallery
- [JSON 编辑器](plugins/json-editor/0.1.0/README.zh.md) · json-editor
- [PowerDisplay 屏幕亮度](plugins/power-display/0.1.0/README.zh.md) · power-display
- [截图工具](plugins/screenshot/0.1.0/README.zh.md) · screenshot
- [系统工具](plugins/systemtools/0.1.0/README.zh.md) · systemtools
- [时间戳工具](plugins/timestamp/0.1.0/README.zh.md) · timestamp
- [待办事项与提醒](plugins/todo/0.1.0/README.zh.md) · todo

## 发布新版本

使用 PowerShell 7.5 或更高版本。在本仓库根目录执行以下示例，假设旁边有 XTools 源码和已编译的插件目录。将路径与更新说明换成实际内容。

```powershell
& ..\XTools\tools\publish-plugin.ps1 -PackagePath ..\output\my-plugin -StoreRoot $PWD.Path -Changelog '新增快捷键'
git status --short
```

已有插件应保留 ID 并提高 `plugin.json` 中的语义版本号。发布脚本会生成以下文件，请将它们和插件原始文件一起提交。

- [index.json](index.json) 列出每个插件的最新版本和版本索引的 SHA-256。
- `plugins/<id>/versions.json` 记录版本历史和各版本文件清单的 SHA-256。
- `plugins/<id>/<version>/files.json` 记录包内文件的相对路径、大小和 SHA-256。

请保留已发布的版本目录及原始字节，避免改写换行符或手工修改索引。提交前从本地插件源刷新，检查图标与说明，测试全新安装和旧版本升级。详见 [XTools 插件开发与提交指南](https://github.com/yiszza/XTools/blob/HEAD/xtools-plugins-dev.md#submit-a-plugin-to-the-official-store)。

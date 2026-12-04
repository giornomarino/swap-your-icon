# Swap Your Icon

[English](README.md) · 中文

给 Mac 和 Windows 上的应用换图标：选应用 → 拖入图片 → 点「应用」。

## 下载使用

在 [Releases](../../releases) 下载对应的安装包：

| 系统 | 文件 |
|---|---|
| Mac（Intel 和 Apple 芯片通用） | `Swap.Your.Icon_版本号_universal.dmg` |
| Windows | `Swap.Your.Icon_版本号_x64-setup.exe` |

Mac：打开 `.dmg`，把「Swap Your Icon」拖进「应用程序」。应用没有苹果开发者签名，第一次打开会被系统拦截：

- 提示“无法验证开发者”：到「系统设置 → 隐私与安全性」点「仍要打开」
- 提示“已损坏”：在终端执行 `xattr -dr com.apple.quarantine "/Applications/Swap Your Icon.app"`

Windows：运行安装程序即可；如出现 SmartScreen 提示，点「更多信息 → 仍要运行」。

## 功能

- **拖入图片即换**：支持 PNG / JPG / WebP / BMP / GIF / ICO / TIFF。可选「原样 / 圆角方形 / 圆形」，圆角方形按 Apple 图标网格自动裁切留边。
- **一键还原**：修改前的状态会被记录下来（原本就有自定义图标的也会备份），随时恢复。
- **更新后自动重套**：应用更新会把图标冲掉，Swap Your Icon 在后台定时检查并重新套上（默认每 10 分钟，可开机自启、关窗口后留在菜单栏/托盘）。
- **批量 / 主题**：选一个文件夹，图片按应用名命名（`微信.png`、`Google Chrome.png`），自动匹配后一次换完。当前所有自定义图标可以存成一个主题，主题就是同样格式的文件夹，可以直接拷给别人或另一台电脑。
- 界面语言可选：跟随系统 / English / 中文（设置 → 语言）。
- macOS 上无法修改的系统应用统一收进可折叠的「系统应用」分组。
- 一键更新：启动时自动检查 GitHub Releases 上的新版本，在设置里一键下载（SHA-256 校验）、安装并重启。
- 多选：⌘/Ctrl 点击、Shift 连选、⌘/Ctrl+A 全选，可以把同一张图片套到多个应用上。

## 各平台说明

| | 改的是什么 | 限制 |
|---|---|---|
| macOS | 给 `.app` 设置自定义图标（和 Finder「显示简介」里粘贴图标同一机制） | 系统自带应用（Safari、`/System/Applications` 下的）受系统保护改不了；root 拥有的应用（如 App Store 应用）会弹管理员密码框；首次可能需要在「隐私与安全性 → App 管理」里允许 Swap Your Icon |
| Windows | 开始菜单、桌面、任务栏固定项里指向该程序的所有快捷方式（`.lnk`）以及 Steam 游戏等用的 `.url` 图标 | 不改原程序（不破坏签名）；所有用户共用的快捷方式会弹管理员授权；任务栏图标偶尔要「重启资源管理器」才更新 |

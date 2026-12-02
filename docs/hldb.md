# hldb 迁移到 Loom

独立 hldb CLI 已停止维护。HeimLink App 日志、设备串口日志和设备操作由 Loom 的 HLDB 插件提供。hldb 核心随插件安装和更新。

## 迁移步骤

1. 停止运行中的旧版 hldb。若在终端前台运行，按 `Ctrl+C`。
2. 联系工位管理员在 Loom 安装 HLDB 插件。在插件的「连接设置」中点击「启动 hldb」。
3. 将手机和电脑连到同一局域网。在 HeimLink App 的「设置」中连点版本号 7 次，进入「开发者选项 → 调试桥」，扫描插件「手机接入」页的二维码。
4. 需要 Agent 操作设备或查询日志时，在插件的「Agent 技能」页安装或更新技能，再使用技能随附的命令工具。

插件沿用原有的配置和日志数据库，默认目录为 `~/.hl-debug-bridge`。曾通过 `HLDB_HOME` 指定目录的工位可为 Loom 设置相同的环境变量。

使用 Homebrew 安装的旧 CLI 可用 `brew uninstall hldb` 卸载。使用 Scoop 安装的旧 CLI 可用 `scoop uninstall hldb` 卸载。卸载程序会保留原数据目录。

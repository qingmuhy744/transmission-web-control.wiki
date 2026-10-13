# 中文使用说明

当前源码包版本 **1.6.2（20261014）**，维护仓库是 [qingmuhy744/transmission-web-control](https://github.com/qingmuhy744/transmission-web-control)。原作及原贡献者的署名、许可保留。

已验证的服务端：**Transmission 4.0.5 (a6fe2a64aa)、RPC 17**。本项目是 WebUI，需要先运行 Transmission daemon。GitHub 是否已有可下载的正式版本，以 [Releases](https://github.com/qingmuhy744/transmission-web-control/releases) 页面为准。

## 常用功能

- 搜索本地种子、按站点分组、批量替换 Tracker。
- 文件上传使用 `torrent-add`，支持选择下载目录和保存默认目录。
- “扩展功能/插件 → 分析失效任务”用于检查勾选的错误或警告任务。
- “删除 → 删除并清理无人共用的文件”用于删除手动勾选的任务，并检查是否还有辅种共用文件。
- 顶部“原版 UI”打开随包附带的官方 4.0.5 界面。

清理功能目前在桌面版提供。移动版保留原有功能，使用同一源码包版本号。

## 说明页

- [安装、更新和回滚](https://github.com/qingmuhy744/transmission-web-control/wiki/Installation)
- [失效任务与辅种文件清理](https://github.com/qingmuhy744/transmission-web-control/wiki/Invalid-Torrent-Cleanup)
- [原版 UI](https://github.com/qingmuhy744/transmission-web-control/wiki/Original-UI)
- [下载完成脚本](https://github.com/qingmuhy744/transmission-web-control/wiki/About-script-torrent-done-filename)
- [更新日志](https://github.com/qingmuhy744/transmission-web-control/blob/master/CHANGELOG.md)

反馈问题时，请描述操作、服务端版本和页面显示。Tracker URL 里的 passkey、账号密码等信息应隐藏。

# 下载完成脚本

在系统参数中启用“下载完成时运行脚本”，填写 `script-torrent-done-filename`，再保存。该路径必须在 **Transmission daemon 所在环境**中可访问；Docker 使用容器内路径。

脚本由 daemon 的运行用户执行，需有读取和执行权限。WebUI 只保存设置，不在浏览器或本机执行脚本。

Transmission 4.0.5 提供的环境变量包括：

| 变量 | 内容 |
| --- | --- |
| `TR_APP_VERSION` | daemon 版本 |
| `TR_TIME_LOCALTIME` | 本地时间 |
| `TR_TORRENT_ID` | 任务 ID |
| `TR_TORRENT_HASH` | 任务 hash |
| `TR_TORRENT_NAME` | 任务名称 |
| `TR_TORRENT_DIR` | 下载目录 |
| `TR_TORRENT_BYTES_DOWNLOADED` | 已下载字节数 |
| `TR_TORRENT_LABELS` | 任务标签 |
| `TR_TORRENT_TRACKERS` | Tracker 信息 |

可先使用只记录任务名称的脚本验证路径和权限，再加入实际处理。路径及文件名应加引号。修改目录、移动数据或删除文件的脚本可能影响辅种，应自行核对。

对应实现见 [Transmission 4.0.5 torrent.cc](https://github.com/transmission/transmission/blob/4.0.5/libtransmission/torrent.cc)。

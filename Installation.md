# 安装、更新和回滚

先运行 Transmission daemon，再部署本项目的 WebUI。1.6.2 已验证 Transmission 4.0.5、RPC 17。

## 手动部署

1. 下载本仓库源码或 [Release](https://github.com/qingmuhy744/transmission-web-control/releases)。没有 Release 时，可从仓库下载 `master` 源码。
2. 确定 daemon 实际使用的 WebUI 目录。Transmission 4.0 常见目录名为 `public_html`，旧版本常见 `web`；若设置了 `TRANSMISSION_WEB_HOME`，以指定目录为准。
3. 完整备份这个目录，把备份放到目录之外。
4. 将源码包 `src/` 里面的全部内容复制进去，包括 `index.original.html` 和 `tr-web-control/`。不要再套一层 `src`。
5. 刷新浏览器。桌面页脚及“关于”显示当前源码包的版本和构建日期。

Docker 可将独立的主机目录挂载为 `/webui`，并设置 `TRANSMISSION_WEB_HOME=/webui`。具体环境变量配置取决于使用的镜像。同步文件时保留挂载根目录，不要直接替换正在挂载的目录本身。

## 安装脚本

脚本需要 **Bash**，不要用 `sh` 执行。

```bash
curl -fL https://raw.githubusercontent.com/qingmuhy744/transmission-web-control/master/release/install-tr-control-cn.sh -o install-tr-control-cn.sh
bash install-tr-control-cn.sh /实际的WebUI目录
```

英文脚本为 `install-tr-control.sh`。保留的 `install-tr-control-gitee.sh` 是兼容旧文件名的入口，目前也读取本 GitHub 仓库；没有本分支的 Gitee 镜像。

脚本读取本仓库最新 Release；尚未发布 Release 时使用 `master` 源码包。菜单也支持指定版本和安装最新源码。脚本可识别 `public_html`、旧 `web` 和直接给出的 WebUI 目录，并优先使用 `TRANSMISSION_WEB_HOME`。

## 回滚

将完整备份恢复到实际 WebUI 目录，再刷新浏览器。容器仍挂载该目录时，恢复目录内的文件即可。原版界面入口只切换页面，不会切换 daemon 版本。

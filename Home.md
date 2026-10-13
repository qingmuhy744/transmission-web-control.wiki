# Transmission Web Control

This is the qingmuhy744 maintained fork of Transmission Web Control, originally created by culturist and its contributors. Package version: **1.6.2 (20261014)**. Tested daemon: **Transmission 4.0.5 (a6fe2a64aa), RPC 17**.

[中文说明](https://github.com/qingmuhy744/transmission-web-control/wiki/Home-CN) · [Source repository](https://github.com/qingmuhy744/transmission-web-control) · [Releases](https://github.com/qingmuhy744/transmission-web-control/releases)

This application is a WebUI and requires a running Transmission daemon. Release availability is shown on the Releases page; changing the package version does not automatically create a GitHub release.

- [Install, update and roll back](https://github.com/qingmuhy744/transmission-web-control/wiki/Installation)
- [Invalid torrents and shared-file cleanup](https://github.com/qingmuhy744/transmission-web-control/wiki/Invalid-Torrent-Cleanup)
- [Official UI](https://github.com/qingmuhy744/transmission-web-control/wiki/Original-UI)
- [Download completion script](https://github.com/qingmuhy744/transmission-web-control/wiki/About-script-torrent-done-filename)
- [Changelog](https://github.com/qingmuhy744/transmission-web-control/blob/master/CHANGELOG-EN.md)

The desktop UI includes invalid torrent analysis and an option to remove selected torrents while cleaning only files with no remaining owners. Authentication failures are informational in invalid-error analysis, but manually selected removal can include them. Paused or errored remaining torrents still protect shared files. Review the proposed actions before execution.

The mobile UI keeps its existing features and shares the source package version. Shared-file cleanup is a desktop feature.

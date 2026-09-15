# MetaTube Plex Plug-Ins

**[English](./README.md) | 简体中文**

![Plugin Banner](https://metatube-community.github.io/images/banner-dark.png)

[![GitHub issues](https://img.shields.io/github/issues/metatube-community/metatube-plex-plugins?logo=github)](https://github.com/metatube-community/metatube-plex-plugins/issues)
[![GitHub top language](https://img.shields.io/github/languages/top/metatube-community/metatube-plex-plugins?color=%23FFD43B&label=Python&logo=python)](https://github.com/metatube-community/metatube-plex-plugins/search?l=python)
[![License](https://img.shields.io/github/license/metatube-community/metatube-plex-plugins)](https://github.com/metatube-community/metatube-plex-plugins/blob/main/LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/metatube-community/jellyfin-plugin-metatube?style=flat)](https://github.com/metatube-community/jellyfin-plugin-metatube)
[![GitHub all releases](https://img.shields.io/github/downloads/metatube-community/metatube-plex-plugins/total)](https://github.com/metatube-community/metatube-plex-plugins)
[![Releases](https://img.shields.io/github/v/release/metatube-community/metatube-plex-plugins?display_name=release&logo=smartthings)](https://github.com/metatube-community/metatube-plex-plugins/releases)

## 特性

- 完整数据：包括标题、**简介**、演员、标签、**评分**等内容。
- 完整搜索：支持通过众多的刮削源搜索影片的相关信息。
- 预告功能：无需下载完整预告视频即可**在线观看预告片**。
- 人脸识别：内置的人脸识别以人脸为中心裁剪海报图像。
- 自动翻译：支持将特定的元数据内容翻译成需要的语言。

## 平台

[![Plex](https://img.shields.io/static/v1?color=%23E5A00D&style=for-the-badge&label=Plex&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MTIgNTEyIj48cmVjdCB3aWR0aD0iNTEyIiBoZWlnaHQ9IjUxMiIgcng9IjE1JSIgZmlsbD0iIzI4MmEyZCIvPjxwYXRoIGQ9Ik0yNTYgNzBIMTQ4bDEwOCAxODYtMTA4IDE4NmgxMDhsMTA4LTE4NnoiIGZpbGw9IiNlNWEwMGQiLz48L3N2Zz4=&message=stable)](https://www.plex.tv/)

_注意：本项目仅支持 Plex 最新的稳定版本。_

## Plex Web 中的插件位置

MetaTube 是**元数据代理（Agent）**，不是 Channel / Plug-in。所以即便已
将 `MetaTube.bundle` 放入插件目录并重启了 Plex，它**也不会**出现在
`设置 → 插件`（该侧边栏只显示 Webhooks、IP 摄像头、Trakt.tv 等
Channel / Plug-in）。请到以下位置之一查找：

- **`设置 → 代理`** —— 当前 Plex Web 的代理列表；或
- **`设置 → 代理（旧）`** —— 旧版代理侧边栏（部分版本 / 主题下，
  Plex Web 只会把它列在这一栏里）。

找到后，请在 MetaTube 的首选项中配置 `API server` 与 `API token`，
然后在每个*电影*媒体库中把 `MetaTube` 勾选为元数据下载器和图片
获取器（`媒体库 → 编辑 → 高级 → 代理`）。

若重启 Plex 后两处侧边栏都看不到 `MetaTube`，请参阅 issue
[#44](https://github.com/metatube-community/metatube-plex-plugins/issues/44)
和
[#37](https://github.com/metatube-community/metatube-plex-plugins/issues/37)——
绝大多数情况是 `MetaTube.bundle` 没有真正放进插件目录，或者
Plex 还没读取到新目录就已启动。

## 文档

- [插件安装](https://metatube-community.github.io/wiki/plugin-installation/)
- [后端部署](https://metatube-community.github.io/wiki/server-deployment/)
- [命名规范](https://metatube-community.github.io/wiki/naming-rules/)
- [自动翻译](https://metatube-community.github.io/wiki/auto-translation/)
- [数据来源](https://metatube-community.github.io/wiki/metadata-providers/)

完整的文档以及使用方法，请参阅 [Wiki](https://metatube-community.github.io/wiki/)。

## 社区

有任何问题欢迎来 [Discussions](https://github.com/metatube-community/metatube-plex-plugins/discussions) 提问讨论。

## 许可

本插件项目在 [MIT](https://github.com/metatube-community/metatube-plex-plugins/blob/main/LICENSE) 许可授权下发行。此外，如果使用本项目表明还额外接受以下条款：

- 本插件仅供学习以及技术交流使用
- 请勿在公共社交平台上宣传此项目
- 使用本软件时请遵守当地法律法规
- 法律及使用后果由使用者自己承担
- 禁止将本软件用于任何的商业用途

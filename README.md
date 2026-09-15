# MetaTube Plex Plug-Ins

**English | [简体中文](./README_ZH.md)**

![Plugin Banner](https://metatube-community.github.io/images/banner-dark.png)

[![GitHub issues](https://img.shields.io/github/issues/metatube-community/metatube-plex-plugins?logo=github)](https://github.com/metatube-community/metatube-plex-plugins/issues)
[![GitHub top language](https://img.shields.io/github/languages/top/metatube-community/metatube-plex-plugins?color=%23FFD43B&label=Python&logo=python)](https://github.com/metatube-community/metatube-plex-plugins/search?l=python)
[![License](https://img.shields.io/github/license/metatube-community/metatube-plex-plugins)](https://github.com/metatube-community/metatube-plex-plugins/blob/main/LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/metatube-community/jellyfin-plugin-metatube?style=flat)](https://github.com/metatube-community/jellyfin-plugin-metatube)
[![GitHub all releases](https://img.shields.io/github/downloads/metatube-community/metatube-plex-plugins/total)](https://github.com/metatube-community/metatube-plex-plugins)
[![Releases](https://img.shields.io/github/v/release/metatube-community/metatube-plex-plugins?display_name=release&logo=smartthings)](https://github.com/metatube-community/metatube-plex-plugins/releases)

## Features

- Full Metadata: Including title, summary, genres, director, actors.
- Full Search: Support movie searching between various providers.
- Trailer Video: Support online movie trailers and preview videos.
- Face Detection: Cut poster image with automatically face centered.
- Auto Translation: Support translate metadata to preferred language.

## Platform

[![Plex](https://img.shields.io/static/v1?color=%23E5A00D&style=for-the-badge&label=Plex&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MTIgNTEyIj48cmVjdCB3aWR0aD0iNTEyIiBoZWlnaHQ9IjUxMiIgcng9IjE1JSIgZmlsbD0iIzI4MmEyZCIvPjxwYXRoIGQ9Ik0yNTYgNzBIMTQ4bDEwOCAxODYtMTA4IDE4NmgxMDhsMTA4LTE4NnoiIGZpbGw9IiNlNWEwMGQiLz48L3N2Zz4=&message=stable)](https://www.plex.tv/)

NOTE: This project will only support the latest stable version of Plex.

## Where to find it in Plex Web

MetaTube is a **Metadata Agent**, not a Channel/Plug-in. After copying the
bundle and restarting Plex, it will **not** appear under
`Settings → Plugins` (that sidebar is reserved for Channels/Plug-ins such as
Webhooks, IP cameras, Trakt.tv, etc.). Instead, look for it in one of these
two places:

- **`Settings → Agents`** — the current Plex Web agent list, or
- **`Settings → 代理（旧）`** — the legacy agent sidebar (the only place
  Plex Web lists it on some versions / skins).

Once found, configure the agent's `API server` and `API token` preferences,
then enable `MetaTube` as the metadata & artwork agent on each of your
*Movies* libraries (`Library → Edit → Advanced → Agent`).

If `MetaTube` is missing from both sidebars even after a Plex restart,
see issues
[#44](https://github.com/metatube-community/metatube-plex-plugins/issues/44)
and
[#37](https://github.com/metatube-community/metatube-plex-plugins/issues/37)
— in most cases the bundle folder ended up under the wrong path or Plex
had not actually been restarted with the new directory in place.

## Documentation

- [Plugin installation](https://metatube-community.github.io/wiki/plugin-installation/)
- [Server deployment](https://metatube-community.github.io/wiki/server-deployment/)
- [File naming rules](https://metatube-community.github.io/wiki/naming-rules/)
- [Auto translation](https://metatube-community.github.io/wiki/auto-translation/)
- [Metadata providers](https://metatube-community.github.io/wiki/metadata-providers/)

Full documentation and examples can be found at [Wiki](https://metatube-community.github.io/wiki/).

## Community

Welcome and feel free to ask any questions at [Discussions](https://github.com/metatube-community/metatube-plex-plugins/discussions).

## Licence

This plugin is released under the [MIT](https://github.com/metatube-community/metatube-plex-plugins/blob/main/LICENSE) License.

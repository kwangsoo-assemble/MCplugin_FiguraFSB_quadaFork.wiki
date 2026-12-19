# MCplugin_FiguraFSB_quadaFork

A Figura Server Backend (FSB) plugin for Paper and Purpur servers.
The FSB server code from the official [Figura](https://github.com/FiguraMC/Figura) repository (the `server-common` and `spigot` modules of the 1.20.6 branch) is split out into a standalone plugin, ported and extended.
The server you are connected to relays Figura avatar uploads, downloads and pings instead of the official cloud.

This is an unofficial fork and is not affiliated with FiguraMC.
Most changes were written with an AI coding assistant (Claude Code) and checked by the maintainer in real use.
The companion client is [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork).
The protocol changed, so the plugin is not wire-compatible with the official Figura client.

## Pages

- [Changes from upstream](Changes-from-upstream): every change against upstream FSB, with the code paths.
- [Commands](Commands): `/fsb reload` and `/fsb cleanup`.
- [Saving user data](Saving-user-data): periodic and atomic saves of equipped avatars and badges.
- [Plugin API](Plugin-API): the public API for other plugins, and the companion plugin MCplugin_FiguraController.
- [Settings](Settings): the keys of `plugins/FiguraFSB/config.json`.
- [Builds](Builds): the 26.4.1 build on `main`, the 1.21.8 build on the `1.21.8` branch, and how to build each.
- [History](History): the version number rule and the releases.

The short overview lives in the [README](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork#readme).

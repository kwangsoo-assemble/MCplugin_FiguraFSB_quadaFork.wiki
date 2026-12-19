# Plugin API

Other plugins can use the package `org.figuramc.figura.server.api`.

- `FiguraFSBApi` offers these calls:
  - `sendPing` and `broadcastPing`
  - `sendServerPacket(receiver[, avatarOwner], name, data)`
  - `onServerPacket(name, listener)`, with one listener per name.
    Registering again replaces it.
  - `isConnected`
  - `reloadConfig`
- `FSBPingEvent` is a Bukkit event fired when a ping is received.
  It can be cancelled.
- `PingReceivedEvent` is an internal `server-common` event.

Usage and examples are in [`API.md`](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/blob/main/API.md) in the repository (Korean).

Code (short forms from [Changes from upstream](Changes-from-upstream)): `spigot/…/api/FiguraFSBApi.java` (new), `spigot/…/api/FSBPingEvent.java` (new), `server-common/…/events/pings/PingReceivedEvent.java` (new), `spigot/…/FiguraSpigot.java`

## Companion plugin: MCplugin_FiguraController

[MCplugin_FiguraController](https://github.com/kwangsoo-assemble/MCplugin_FiguraController) keeps player, mob and global "states" on the server.
It sends only what changed to avatars.
It is built on the public API of this plugin.

- It uses `FiguraFSBApi.onServerPacket("figuracontroller:v1", …)`, `sendServerPacket(receiver, avatarOwner, "figuracontroller:v1", …)` and `isConnected(uuid)`.
- It owns that packet name.
  Other plugins must not register a listener for it.
  There is one listener per name, and a later one replaces it.
- For persistent states and signals between the server and avatars, prefer FiguraController over hand-made server packets.
  Late joiners, reloaded avatars and Flashback rewinds all see the right state.
  This works because the client fork writes the store into every recording snapshot.
- For one-shot messages in your own format, keep using server packets (`server_packets`).

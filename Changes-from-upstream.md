# Changes from upstream

Compared against the `server-common` and `spigot` modules of upstream branch `1.20.6` at [`eff5f43`](https://github.com/FiguraMC/Figura/commit/eff5f43cd3c542bc58641ae2d43d3e8f73d22043).

In the code paths below, `server-common/…/` is short for `server-common/src/main/java/org/figuramc/figura/server/`.
`spigot/…/` is short for `spigot/src/main/java/org/figuramc/figura/server/`.
"(new)" marks files that upstream does not have.

## 1. Standalone plugin, ported to 1.21.8

Upstream, these were modules inside the Figura client repository.
`server-common` holds the protocol and logic with no Minecraft dependency.
`spigot` is the Bukkit plugin.
They are split out into a separately built project and adapted to Paper / Purpur 1.21.8.

This repository holds the original of `server-common/`.
The client fork copies it.
If the two differ, communication breaks.

Code: the root build files (`settings.gradle`, `build.gradle`, `gradle.properties`) are written from scratch, `server-common/build.gradle`, `spigot/build.gradle`, `spigot/src/main/resources/plugin.yml` (name `FiguraFSB`, `api-version`)

## 2. Server packets for other players' avatars (protocol change)

`CustomFSBPacket` becomes `(avatarOwner UUID, id, data)`.
Avatars other than the host's can now exchange packets with the server.
The packet id is the Java `String.hashCode()` of the packet name.

This breaks wire compatibility with the official FSB.

Code: `server-common/…/packets/CustomFSBPacket.java`, `server-common/…/FiguraCustomPackets.java`

## 3. Setting `allowNonHostPackets` (default `false`)

When it is `false`, the server drops client-to-server packets whose `avatarOwner` differs from the sender.
Server-to-client packets are always delivered, whatever this value is.

Code: `server-common/…/FiguraServerConfig.java`, `server-common/…/packets/handlers/c2s/C2SCustomFSBPacketHandler.java`

## 4. `/fsb reload`

See [Commands](Commands).

## 5. Ping rate limit bug fixed

Upstream only sent an error packet for pings over the limit.
It did not block them.
They are blocked now.

Code: `server-common/…/packets/handlers/c2s/C2SPingPacketHandler.java`

## 6. Public API for other plugins

See [Plugin API](Plugin-API).

## 7. Newer Paper compatibility

Some versions no longer have `CraftPlayer.addChannel` and `removeChannel`.
There the plugin falls back to changing the `channels()` set directly.

Code: `spigot/…/SpigotUtils.java`

## 8. Players who are already online survive a plugin reload

Upstream, after the plugin was enabled again (server `/reload`, a plugin manager), it no longer knew the players who were already online.
Server-to-client packets for them were silently dropped until they reconnected.

Now the plugin registers online players again when it is enabled.
It also sends them a fresh handshake.
Clients that accept it carry on without reconnecting.
Older clients ignore it.

Code: `spigot/…/FiguraSpigot.java`

## 9. Periodic saving of user data

See [Saving user data](Saving-user-data).

## 10. `/fsb cleanup`

See [Commands](Commands).

## 11. Version number

See [History](History).

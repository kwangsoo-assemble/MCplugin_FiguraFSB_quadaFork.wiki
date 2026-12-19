# Commands

The plugin command is `/fsb`.
Code paths use the short forms from [Changes from upstream](Changes-from-upstream).

## `/fsb reload`

Reloads the settings in `plugins/FiguraFSB/config.json`.
Permission: `figura.reload` (operators by default).
From code, call `FiguraFSBApi.reloadConfig()`.

Values sent on join (the ping and avatar limits) apply to players who join after the reload.

Code: `server-common/…/commands/FiguraServerCommands.java`, `server-common/…/FiguraServer.java`, `server-common/…/FiguraPermissionNodes.java`

## `/fsb cleanup`

Removes unused avatars and player records.
Upstream never deleted avatar files or player records, so they piled up.
Permission: `figura.cleanup` (operators by default).

- `/fsb cleanup` only reports what would be deleted.
  It changes nothing.
- `/fsb cleanup confirm` deletes avatars nobody uses, metadata whose avatar file is gone, and empty player records.
- `/fsb cleanup purge`, then `purge confirm`, also deletes the record of every player who is not online.
  Warning: the avatars those players uploaded go with them, and this cannot be undone.
- Who uses an avatar is recomputed from the user files, not taken from the avatar metadata.
- Protected avatars, avatars loaded in memory, and records of online players are skipped.

Code: `server-common/…/commands/FiguraCleanupCommand.java` (new), `server-common/…/FiguraCacheCleanup.java` (new), `server-common/…/avatars/FiguraServerAvatarManager.java`

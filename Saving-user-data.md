# Saving user data

User data is the equipped avatars and badges of each player.
Upstream saved it only on quit and on a clean shutdown.
If the server was killed, the uploads of that session were lost.

- The setting `autosaveIntervalSeconds` (default 300 seconds) saves user data on a timer.
  `0` turns it off and behaves like upstream.
- Saves are atomic.
  The file is written to a temporary file, fsynced, then swapped in.
  The result is either the old content or the new content, never a truncated file.
- Only users whose content changed are written.
- Users with nothing to save do not get a file.
- Save errors are isolated per user.
  If one user fails, the others are still saved.
- A user file that cannot be read is moved aside as `*.corrupt`.
  Before, it was read as an empty user and overwritten by the next save.

Code (short forms from [Changes from upstream](Changes-from-upstream)): `server-common/…/FiguraUser.java`, `server-common/…/FiguraUserManager.java`, `server-common/…/FiguraServerConfig.java`

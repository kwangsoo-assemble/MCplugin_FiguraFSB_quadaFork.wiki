# Settings

The settings live in `plugins/FiguraFSB/config.json`.
Reload them with [`/fsb reload`](Commands).

| Key | Default | Meaning |
|---|---|---|
| `pingsRateLimit` | `32` | Pings per second per player |
| `pingsSizeLimit` | `1024` | Ping bytes per second per player |
| `avatarSizeLimit` | `102400` | Avatar size limit (bytes) |
| `avatarCountLimit` | `1` | Avatars per player |
| `allowNonHostPackets` | `false` | Allow packets from avatars other than the host's (added by this fork) |
| `autosaveIntervalSeconds` | `300` | Periodic save interval, `0` turns it off (added by this fork) |

See [Changes from upstream](Changes-from-upstream) for `allowNonHostPackets`.
See [Saving user data](Saving-user-data) for `autosaveIntervalSeconds`.

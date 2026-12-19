# Builds

Since 2026-12-18, `main` is the Paper / Purpur 26.4.1 build.
The 1.21.8 build moved to the [`1.21.8`](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork/tree/1.21.8) branch.
26.3 is not supported.
The old `+26.3` releases are still there.

| | 26.4.1 (`main`) | 1.21.8 (`1.21.8` branch) |
|---|---|---|
| Version | `0.1.6.2+26.4.1` | `0.1.6.2` |
| Jar | `figura-fsb-0.1.6.2+26.4.1.jar` | `figura-fsb-0.1.6.2.jar` |
| Java | 25 | 21 |
| Server | Paper / Purpur 26.4.1 (`paper-api 26.4.1.build.72-alpha`) | Paper / Purpur 1.21.8 |
| `api-version` | `1.21` | `1.21` |
| Companion client | MCmod_Figura_quadaFork `main` (26.4.1) | MCmod_Figura_quadaFork `1.21.8` branch |
| Release tags | `v<version>+26.4.1`, "Latest" on `main` | `v<version>`, no suffix |

## What differs on 26.4.1

The code is the same as in the 1.21.8 build.
Only the build setup was moved to 26.4.1.

## Building

26.4.1 (`main`) needs JDK 25.
1.21.8 (`1.21.8` branch) needs JDK 21.

```
./gradlew build
```

The output is `spigot/build/libs/figura-fsb-<version>.jar`.
It is a jar with `server-common` bundled inside.
The `*-unshaded.jar` is an intermediate file.
Do not put it on a server.

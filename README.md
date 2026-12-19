# Alacrity

[![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![Minecraft](https://img.shields.io/badge/Minecraft-Bedrock%20Edition-62B47A?logo=minecraft&logoColor=white)](https://www.minecraft.net/)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-olovink%2FAlacrity-181717?logo=github)](https://github.com/olovink/Alacrity)

**Alacrity** is a feature-rich server software for *Minecraft: Bedrock Edition* (Pocket Edition / Windows 10), built on the [PocketMine-MP](https://github.com/pmmp/PocketMine-MP) codebase.

It is written in PHP and runs a fully multithreaded server core, so it can handle many players on modest hardware.

## Features

- Multithreaded, high-performance server core
- Extensive plugin API (PocketMine API `3.0.1`)
- Multiple worlds: Overworld, Nether and End
- Resource pack support
- SQLite, YAML and JSON configuration
- UPnP port forwarding, RCON and GameSpy4 query
- Localization: English, Russian, Ukrainian

## Requirements

- **PHP 8.0 or newer**, 64-bit, with the `pthreads`, `leveldb`, `yaml` and `sodium` extensions
  (or use the bundled `bin/php` on Windows)
- A **Minecraft: Bedrock Edition** client matching the supported game version (`1.1.x`)

## Quick start

1. Download or clone this repository.
2. Run the server launcher for your platform:

   | Platform | Command |
   | --- | --- |
   | Windows (double-click) | `start.cmd` |
   | Windows PowerShell | `.\start.ps1` |
   | Linux / macOS | `./start.sh` |

3. The first run creates `server.properties`, `alacrity.yml` and the default worlds.
4. Connect from the game to `127.0.0.1:19132` (LAN) or your server IP.

## Configuration

| File | Purpose |
| --- | --- |
| `server.properties` | Port, game mode, player limit, MOTD |
| `alacrity.yml` | Extended core settings (generated from `src/pocketmine/resources/alacrity_*.yml`) |
| `pocketmine.yml` | World, network and performance settings |
| `plugins/` | Drop-in plugins |

## Project layout

```
src/
  pocketmine/   server core, blocks, entities, network, plugins API
  raklib/       RakNet transport layer
  spl/          PHP standard library extensions
scripts/        maintenance and generation scripts
```

## Contributing

Pull requests and issue reports are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

Alacrity is released under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for the full text.

Alacrity is derived from PocketMine-MP, which is also licensed under the GPL. Thanks to the PocketMine-MP team and all contributors.

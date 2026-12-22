# localexile-mods
Community mods for LocalExile (Top Tier Only, Vaal Gem Max, and future releases).

Standalone collection of server mods for [LocalExile](https://github.com/LocalExile), discoverable via **Waypoint** (`localexile-mod`).

## Included Mods - FBecalli

Click a mod's name to open its full documentation, chat commands, and configuration details:

| Mod | Version | Client Compatibility | Description | Links |
|---|---|---|---|---|
| **[Top Tier Only](mods/toptieronly/README.md)** (`toptieronly`) | `1.5.5` | `0.7.3-beta` – `0.9.1-beta` | Forces currency-crafted and/or ground-dropped modifiers to roll the highest tier allowed by Item Level, grants independent perfect numeric rolls (Currency, Ground Loot, Crafting Bench, Uniques, Implicits, Sacred Orb / Base Percentile), and excludes Maps. | [Docs](mods/toptieronly/README.md) · [Code](mods/toptieronly/Server/TopTierOnly.cs) |
| **[Vaal Gem Max](mods/vaalgemmax/README.md)** (`vaalgemmax`) | `1.0.4` | `0.7.3-beta` – `0.9.1-beta` | Applies customizable guaranteed outcomes (Max Level +1, 23% Quality, Vaal variant) when corrupting a Skill Gem with a Vaal Orb. | [Docs](mods/vaalgemmax/README.md) · [Code](mods/vaalgemmax/Server/vaalgemmax.cs) |

## Installation

### Via Waypoint (Recommended)
1. Open **Waypoint** and go to **Browse Mods** (Archives).
2. Search for **Top Tier Only** or **Vaal Gem Max** and click **Install**.

### Manual Installation
1. Download the desired release archive (`toptieronly-1.5.5.zip` or `vaalgemmax-1.0.4.zip`) from the [Releases](https://github.com/FeLiXp90/localexile-mods-felixp90/releases) page.
2. Extract its contents into `Mods/Binaries/<id>/` inside your LocalExile directory (so `mod.json` sits directly at `Mods/Binaries/<id>/mod.json`).
3. Start the server normally — a running Gateway automatically loads the mod within a second (or use `/mod` to check status and `/mod_enable <id>` / `/mod_disable <id>` to toggle).

# localexile-mods
Community mods for LocalExile (Top Tier Only, Vaal Gem Max, and future releases).

Standalone collection of server mods for [LocalExile](https://github.com/LocalExile), discoverable via **Waypoint** (`localexile-mod`).

## Included Mods - FBecalli

Click a mod's name to open its full documentation, chat commands, and configuration details:

| Mod | Version | Client Compatibility | Description | Links |
|---|---|---|---|---|
| **[Top Tier Only](mods/toptieronly/README.md)** (`toptieronly`) | `1.6.0` | `0.7.3-beta` – `0.10.0-beta` | Forces currency-crafted and/or ground-dropped modifiers to roll the highest tier allowed by Item Level, grants independent perfect numeric rolls (Currency, Ground Loot, Crafting Bench, Uniques, Implicits, Sacred Orb / Base Percentile), and excludes Maps. | [Docs](mods/toptieronly/README.md) · [Code](mods/toptieronly/Server/toptieronly.cs) |
| **[Vaal Gem Max](mods/vaalgemmax/README.md)** (`vaalgemmax`) | `2.0.0` | `0.7.3-beta` – `0.10.0-beta` | Applies customizable guaranteed incremental outcomes (+1 Level, +3% Quality, Vaal variant) when corrupting a Skill Gem with a Vaal Orb. | [Docs](mods/vaalgemmax/README.md) · [Code](mods/vaalgemmax/Server/vaalgemmax.cs) |

## Installation

### Via Waypoint (Recommended)
1. Open **Waypoint** and go to **Browse Mods** (Archives).
2. Search for **Top Tier Only** or **Vaal Gem Max** and click **Install**.

### Manual Installation
1. Download the desired release archive (`toptieronly-1.6.0.zip` or `vaalgemmax-2.0.0.zip`) from the [Releases](https://github.com/FeLiXp90/localexile-mods-felixp90/releases) page.
2. Extract its contents into `mods/<id>/` inside your LocalExile server directory (so `mod.json` sits directly at `mods/<id>/mod.json`).
3. Restart the server or run `/mod_reload <id>`.
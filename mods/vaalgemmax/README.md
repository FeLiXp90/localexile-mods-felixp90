# Vaal Gem Max

Applies customizable guaranteed incremental outcomes when corrupting an uncorrupted, non-mirrored, non-vestigial Skill Gem with a **Vaal Orb** (including **Hinekora's Lock** foresight previews).

## What Changed in v2.0.0

Starting in **v2.0.0**, Vaal Gem Max shifts from forcing absolute `21 / 23%` values to applying **incremental corruption upgrades** on top of the gem's current state:
- **Level** increases by `+1` up to `MaxLevel + 1` (e.g., Level 20 -> 21, Level 15 -> 16, Empower Level 3 -> 4).
- **Quality** increases by `+3%` up to `23%` (e.g., 20% -> 23%, 0% -> 3%).
- Settings keys (`forceLevel21` and `forceQuality23`) remain unchanged for backward compatibility with existing `data/mods/vaalgemmax.json` configurations.

## Features

- **Guarantee +1 Level (`forceLevel21`):** Increases the corrupted gem's level by `+1` up to `MaxLevel + 1` (such as Level 21 for standard skill gems).
- **Guarantee +3% Quality (`forceQuality23`):** Increases the corrupted gem's quality by `+3%` up to `23%` on gems that support quality.
- **Convert to Vaal Variant (`forceVaalVariant`):** Converts supported gems into their matching creatable Vaal variant while preserving transfigured variant matching and gem level scaling when `forceLevel21` is disabled. Gems without a Vaal variant keep their base gem type.

While any override is active, unchecked options keep the original gem's corresponding properties. Turning off all three overrides or the master switch leaves the ordinary Vaal Orb roll intact. Changes only affect future rolls. Completed corruptions remain on the item.

## Chat Commands

Anyone can check status. Only a loopback connection on the server machine can change the shared settings in chat.

| Command | Description |
| --- | --- |
| `/vgm` | Displays current mod status and toggle states. |
| `/vgm_toggle` | Enables or disables the mod's corruption overrides. |
| `/vgm_lvl` | Toggles guaranteed `+1` level (up to `MaxLevel + 1`). |
| `/vgm_qual` | Toggles guaranteed `+3%` quality (up to `23%`). |
| `/vgm_vaal` | Toggles forced conversion to the Vaal variant. |

## Settings

Configured via Waypoint or `data/mods/vaalgemmax.json`:

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `true` | Master toggle for custom Vaal Orb gem corruption. |
| `forceLevel21` | `bool` | `true` | Increases corrupted gem level by `+1` up to `MaxLevel + 1` (e.g., Level 21). |
| `forceQuality23` | `bool` | `true` | Increases corrupted gem quality by `+3%` up to `23%`. |
| `forceVaalVariant` | `bool` | `true` | Converts supported gems to their Vaal variant. |

## Compatibility

- Tested with LocalExile `0.7.3-beta` - `0.10.0-beta`
- **language** (choice, default: en): Language of /vgm and /vgm_* replies, usage and loopback errors: en or zh-Hans. The /commands help lines are always bilingual English/Chinese and do not follow this setting.

## Language

Server chat replies, usage and loopback errors default to English. Set the language setting to zh-Hans for Simplified Chinese, or en for English. The settings schema offers exactly those two values; any other tag (for example zh-CN, zh-SG, zh-Hans-CN or zh-hans) is logged and falls back to en when the settings are read. Saving a toggle normalizes language to en or zh-Hans; because en is the default, ModSettings.Saved omits it from the saved file. The /commands help lines are unconditionally bilingual: /vgm and each /vgm_* entry contain English and Chinese, with an ASCII  ( before the explanation so ShortUsage trims it. This is a server-only mod: only its server chat replies and errors are localized; logs and item data stay in English, and the mod metadata in mod.json and settings.json stays English.
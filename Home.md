# Replication-AE2-Bridge Virtual Items Documentation

This document explains how to create virtual items in AE2 that represent matter types from the Replication mod using the Replication-AE2-Bridge mod.

## Overview

The Replication-AE2-Bridge mod creates virtual items in Applied Energistics 2 (AE2) that represent matter from the Replication mod. This allows you to store, craft, and manage matter using AE2's advanced inventory system.

**Important**: This mod does NOT create matter types. Matter types must already exist in your modpack (either from the Replication mod itself or defined by other mods). The bridge only creates virtual AE2 items that represent existing matter types.

## Prerequisites

- **Replication mod** must be installed
- **Applied Energistics 2 (AE2)** must be installed
- **Matter types** you want to bridge must already be defined elsewhere

## Creating Virtual Items

Create JSON files in `kubejs/startup_scripts/` to declare which virtual items should represent which matter types:

```json
{
    "type": "replication_bridges",
    "overwritable": false,
    "entries": [
        {
            "itemId": "crystal_matter",
            "matterId": "kubejs:crystal"
        },
        {
            "itemId": "plasma_energy",
            "matterId": "kubejs:plasma"
        },
        {
            "itemId": "bio_energy",
            "matterId": "kubejs:bio_energy"
        }
    ]
}
```

**JSON Structure:**
- `type`: Must be `"replication_bridges"`
- `overwritable`: Set to `false` to prevent overwriting by other files
- `entries`: Array of item-to-matter mappings
  - `itemId`: Registry name for the virtual item (underscores allowed, will be converted)
  - `matterId`: Full matter type ID (namespace:path format) - **must already exist**

## File Naming Convention

- Use descriptive names for your JSON files
- Example: `replication_bridges_mymod.json`
- Files are loaded in alphabetical order
- Use `overwritable: false` to prevent conflicts

## Item Names and Localization

The mod automatically generates display names for virtual items. For example:
- `crystal_matter` becomes "Crystal Matter"
- `plasma_energy` becomes "Plasma Energy Matter"

To customize names, add entries to your language files:
```json
// en_us.json or similar
{
  "item.rep_ae2_bridge.crystal_matter": "Crystal Essence",
  "item.rep_ae2_bridge.plasma_energy": "Plasma Energy",
  "item.rep_ae2_bridge.bio_energy": "Bio Energy Matter"
}
```

## Usage

Once configured:

1. **Virtual Items**: Matter types appear as virtual items in AE2 terminals
2. **Crafting**: Use these items in AE2 autocrafting recipes
3. **Matter Storage**: Items represent matter storage in Replication networks
4. **Integration**: Works seamlessly with existing Replication mechanics

## Example Setup

### Files Structure
```
kubejs/startup_scripts/
├── replication_bridges.json  # Declare virtual items
└── README.md                 # This documentation
```

### Complete Example

**replication_bridges.json:**
```json
{
    "type": "replication_bridges",
    "overwritable": false,
    "entries": [
        {
            "itemId": "crystal_matter",
            "matterId": "kubejs:crystal"
        },
        {
            "itemId": "plasma_energy",
            "matterId": "kubejs:plasma"
        },
        {
            "itemId": "bio_energy",
            "matterId": "kubejs:bio_energy"
        }
    ]
}
```

**Note**: The matter types `kubejs:crystal`, `kubejs:plasma`, and `kubejs:bio_energy` must already be defined by another mod before the bridge loads.

## Troubleshooting

- **Items not appearing**: Check that matter types exist and are registered before bridge initialization
- **Wrong colors**: Colors are generated from item IDs, not matter types
- **Missing matter**: Ensure Replication network is connected to the bridge
- **"Matter type not found"**: The matter type specified in `matterId` doesn't exist - check spelling and ensure it's defined elsewhere
- **Conflicts**: Use unique `itemId` values to avoid registry conflicts

## Technical Details

- Virtual items are created dynamically during mod startup
- Matter associations are cached for performance
- Colors are deterministically generated from item registry names
- Items automatically disappear from player inventories
- Bridge shows all registered matter types that have virtual item mappings

## Compatibility

- Requires: Replication mod, Applied Energistics 2
- Compatible with: All AE2 addons, other Replication integrations
- Works with matter types from: Replication mod (built-in) or any other mod
- Tested with: NeoForge 21.1.x

---

For more information, visit the [Replication-AE2-Bridge GitHub repository](https://github.com/unfamily/Replication-AE2-Bridge).

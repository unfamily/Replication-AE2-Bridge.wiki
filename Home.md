# If I can, I will try to automate it as much as possible, so it will become obsolete.
# Replication-AE2-Bridge Virtual Items Documentation

This document explains how to create virtual items in AE2 that represent matter types from the Replication mod using the Replication-AE2-Bridge mod.

**System Requirements**: Available from Replication-AE2-Bridge version 1.5.0.0.0 for Minecraft 1.21.1 on NeoForge.

## Overview

The Replication-AE2-Bridge mod creates virtual items in Applied Energistics 2 (AE2) that represent matter from the Replication mod. This allows you to store, craft, and manage matter using AE2's advanced inventory system.

**Important**: This mod does NOT create matter types. Matter types must already exist in your modpack (either from the Replication mod itself or defined by other mods). The bridge only creates virtual AE2 items that represent existing matter types.

## Prerequisites

- **Replication mod** must be installed (version 1.21.1-1.2.3+)
- **Applied Energistics 2 (AE2)** must be installed
- **Matter types** you want to bridge must be defined first using Replication's KubeJS integration

## Creating Matter Types

First, you need to create your custom matter types using the Replication mod's KubeJS integration. This is done in a separate KubeJS startup script:

```javascript
// Example: startup_scripts/custom_matter.js
StartupEvents.registry('replication:matter_types', event => {
    // Create custom matter types
    event.create('crystal')
        .color(0.8, 0.4, 1.0, 0.8)
        .max(5000)

    event.create('plasma')
        .color(0.2, 0.7, 1.0, 1.0)
        .max(10000)

    event.create('bio_energy')
        .color(0.1, 0.9, 0.3, 1.0)
        .max(8000)
})
```

**Note**: Matter type creation is handled entirely by the Replication mod's KubeJS integration. The Replication-AE2-Bridge mod only creates virtual items to represent these existing matter types.

## Creating Virtual Items

Create JSON files in `kubejs/startup_scripts/` (default path, can be changed via config) to declare which virtual items should represent which matter types:

```json
{
    "type": "replication_bridges",
    "overwritable": false,
    "entries": [
        {
            "itemId": "kjs-crystal",
            "matterId": "kubejs:crystal"
        },
        {
            "itemId": "kjs-plasma",
            "matterId": "kubejs:plasma"
        },
        {
            "itemId": "kjs-bio_energy",
            "matterId": "kubejs:bio_energy"
        }
    ]
}
```

**JSON Structure:**
- `type`: Must be `"replication_bridges"`
- `overwritable`: Set to `false` to prevent overwriting by other mods
- `entries`: Array of item-to-matter mappings
  - `itemId`: Registry name for the virtual item (underscores allowed, will be converted)
  - `matterId`: Full matter type ID (namespace:path format) - **must already exist**

## File Naming Convention

- Use descriptive names for your JSON files
- Example: `replication_bridges_mymod.json`
- Files are loaded in alphabetical order
- Use `overwritable: false` to prevent conflicts with other mods

## Item Names and Localization

The mod automatically generates display names for virtual items. For example:
- `kjs-crystal` becomes "Crystal Matter"
- `kjs-plasma` becomes "Plasma Matter"

To customize names, add entries to your language files:
```json
// en_us.json or similar
{
  "item.rep_ae2_bridge.kjs_crystal": "Crystal Essence",
  "item.rep_ae2_bridge.kjs_plasma": "Plasma Energy",
  "item.rep_ae2_bridge.kjs_bio_energy": "Bio Energy Matter"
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
├── custom_matter.js         # Define matter types (Replication mod)
├── replication_bridges.json # Declare virtual items (Replication-AE2-Bridge mod)
└── README.md                # This documentation
```

### Complete Example

**Step 1: custom_matter.js** (Replication mod's KubeJS integration)
```javascript
StartupEvents.registry('replication:matter_types', event => {
    event.create('crystal')
        .color(0.8, 0.4, 1.0, 0.8)
        .max(5000)

    event.create('plasma')
        .color(0.2, 0.7, 1.0, 1.0)
        .max(10000)

    event.create('bio_energy')
        .color(0.1, 0.9, 0.3, 1.0)
        .max(8000)
})
```

**Step 2: replication_bridges.json** (Replication-AE2-Bridge mod)
```json
{
    "type": "replication_bridges",
    "overwritable": false,
    "entries": [
        {
            "itemId": "kjs-crystal",
            "matterId": "kubejs:crystal"
        },
        {
            "itemId": "kjs-plasma",
            "matterId": "kubejs:plasma"
        },
        {
            "itemId": "kjs-bio_energy",
            "matterId": "kubejs:bio_energy"
        }
    ]
}
```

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

- Requires: Replication mod (1.21.1-1.2.3+), Applied Energistics 2, Replication-AE2-Bridge (1.5.0.0.0+)
- Optional: KubeJS (only needed for creating custom matter types)
- Compatible with: All AE2 addons, other Replication integrations
- Works with matter types from: Replication mod (built-in) or any mod that registers matter types
- Tested with: NeoForge 21.1.x

---

For more information, visit the [Replication-AE2-Bridge GitHub repository](https://github.com/unfamily/Replication-AE2-Bridge).

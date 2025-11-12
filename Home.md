# Replication-AE2-Bridge Custom Matter Documentation

This document explains how to create and use custom matter types with the Replication-AE2-Bridge mod.

## Overview

The Replication-AE2-Bridge mod allows you to create virtual items in Applied Energistics 2 (AE2) that represent matter from the Replication mod. This includes both built-in matter types and custom matter types you define.

## Creating Custom Matter Types

### Step 1: Define Matter Types in KubeJS

First, create a KubeJS startup script to define your custom matter types:

```javascript
// File: startup_scripts/custom_matter.js
StartupEvents.registry('replication:matter_types', event => {
    // Create a new matter type
    event.create('crystal')           // ID: kubejs:crystal
        .color(0.8, 0.4, 1.0, 0.8)  // RGBA (red, green, blue, alpha)
        .max(5000)                   // Maximum capacity

    // Another example
    event.create('plasma')
        .color(0.2, 0.7, 1.0, 1.0)
        .max(10000)

    // Bio energy matter
    event.create('bio_energy')
        .color(0.1, 0.9, 0.3, 1.0)
        .max(8000)
})
```

**Parameters:**
- `color(r, g, b, a)`: RGBA color values (0.0 to 1.0)
- `max(capacity)`: Maximum matter storage capacity

### Step 2: Create Bridge Declaration File

Create a JSON file in `kubejs/startup_scripts/` to declare the virtual items that will represent your custom matter:

```json
{
    "type": "replication_bridges",
    "overwritable": false,
    "entries": [
        {
            "itemId": "kjs_crystal",
            "matterId": "kubejs:crystal"
        },
        {
            "itemId": "kjs_plasma",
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
  - `matterId`: Full matter type ID (namespace:path format)

### Step 3: Item Names and Localization

The mod automatically generates display names for virtual items. For example:
- `kjs_crystal` becomes "Crystal Matter"
- `bio_energy` becomes "Bio Energy Matter"

To customize names, add entries to your language files:
```json
// en_us.json or similar
{
  "item.rep_ae2_bridge.kjs_crystal": "Crystal Essence",
  "item.rep_ae2_bridge.kjs_plasma": "Plasma Energy",
  "item.rep_ae2_bridge.bio_energy": "Bio Energy Matter"
}
```

## File Naming Convention

- Use descriptive names for your JSON files
- Example: `replication_bridges_mymod.json`
- Files are loaded in alphabetical order
- Use `overwritable: false` to prevent conflicts

## Usage

Once configured:

1. **Virtual Items**: Custom matter appears as virtual items in AE2 terminals
2. **Crafting**: Use these items in AE2 autocrafting recipes
3. **Matter Storage**: Items represent matter storage in Replication networks
4. **Integration**: Works seamlessly with existing Replication mechanics

## Example Setup

### Files Structure
```
kubejs/startup_scripts/
├── custom_matter.js          # Define matter types
├── replication_bridges.json  # Declare virtual items
└── README.md                 # This documentation
```

### Complete Example

**custom_matter.js:**
```javascript
StartupEvents.registry('replication:matter_types', event => {
    event.create('ether')
        .color(0.9, 0.1, 0.9, 0.7)
        .max(7500)

    event.create('void_essence')
        .color(0.0, 0.0, 0.0, 1.0)
        .max(10000)
})
```

**replication_bridges.json:**
```json
{
    "type": "replication_bridges",
    "overwritable": false,
    "entries": [
        {
            "itemId": "ether_matter",
            "matterId": "kubejs:ether"
        },
        {
            "itemId": "void_essence",
            "matterId": "kubejs:void_essence"
        }
    ]
}
```

## Troubleshooting

- **Items not appearing**: Check that matter types are registered before bridge initialization
- **Wrong colors**: Colors are generated from item IDs, not matter types
- **Missing matter**: Ensure Replication network is connected to the bridge
- **Conflicts**: Use unique `itemId` values to avoid registry conflicts

## Technical Details

- Virtual items are created dynamically during mod startup
- Matter associations are cached for performance
- Colors are deterministically generated from item registry names
- Items automatically disappear from player inventories
- Bridge shows all registered matter types, including custom ones

## Compatibility

- Requires: Replication mod, Applied Energistics 2, KubeJS
- Compatible with: All AE2 addons, other Replication integrations
- Tested with: NeoForge 21.1.x

---

For more information, visit the [Replication-AE2-Bridge GitHub repository](https://github.com/unfamily/Replication-AE2-Bridge).

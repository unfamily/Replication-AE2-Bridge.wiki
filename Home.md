# Replication-AE2-Bridge Virtual Items Documentation

This document explains the automated system for creating virtual items in AE2 that represent matter types from the Replication mod using the Replication-AE2-Bridge mod.

**System Requirements**: Available from Replication-AE2-Bridge version 1.6.0.0.0 for Minecraft 1.21.1 on NeoForge.

## Overview

The Replication-AE2-Bridge mod **automatically** creates virtual items in Applied Energistics 2 (AE2) that represent matter from the Replication mod. This allows you to store, craft, and manage matter using AE2's advanced inventory system.

**Important**: This mod does NOT create matter types. Matter types must already exist in your modpack (either from the Replication mod itself or defined by other mods). The bridge automatically creates virtual AE2 items that represent existing matter types, with the exception of built-in Replication matter types (earth, nether, organic, etc.) which have dedicated items.

**How it works**: The system scans all registered matter types and automatically creates corresponding virtual items in AE2. For custom matter types, you'll need to provide models, textures, and translations.

## Prerequisites

- **Replication mod** must be installed (version 1.21.1-1.2.3+)
- **Applied Energistics 2 (AE2)** must be installed
- **Matter types** you want to bridge must be defined first using Replication's KubeJS integration
- **Resource packs** required for custom matter types (models, textures, translations)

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

## Automated Virtual Item Creation

The system **automatically** creates virtual items for all registered matter types (except built-in Replication matter types). No manual configuration required!

**What happens automatically:**
1. The system scans all registered matter types at server startup
2. Creates virtual items for custom matter types (excluding earth, nether, organic, ender, metallic, precious, living, quantum)
3. Generates item registry names automatically (e.g., `kubejs:crystal` → `kubejs-crystal`)
4. Creates the configuration file `config/rep_ae2_bridge_matters.json` if it doesn't exist

**Configuration File:**
The system creates `config/rep_ae2_bridge_matters.json` automatically:

```json
{
    "type": "rep_ae2_bridge",
    "overwritable": true,
    "entries": [
        {
            "itemId": "kubejs-crystal",
            "matterId": "kubejs:crystal"
        },
        {
            "itemId": "kubejs-plasma",
            "matterId": "kubejs:plasma"
        }
    ]
}
```

**Manual Customization:**
You can manually edit `config/rep_ae2_bridge_matters.json` to:
- Set `"overwritable": false` to prevent automatic updates
- Add custom item mappings
- Modify existing entries

## Custom Item Resources

**Important**: For custom matter types, you must provide models, textures, and translations in your resource pack:

### Model Files
Create `assets/rep_ae2_bridge/models/item/[itemRegistryName].json`:
```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "rep_ae2_bridge:item/[itemRegistryName]"
  }
}
```

### Texture Files
Create `assets/rep_ae2_bridge/textures/item/[itemRegistryName].png`

### Translation Files
Add entries to language files (e.g., `en_us.json`):
```json
{
  "item.rep_ae2_bridge.[itemId]": "Custom Matter Name"
}
```

**Example for `kubejs-crystal`:**
- JSON itemId: `"kubejs-crystal"`
- Registry name: `kubejs_crystal` (dashes converted to underscores)
- Model: `assets/rep_ae2_bridge/models/item/kubejs_crystal.json`
- Texture: `assets/rep_ae2_bridge/textures/item/kubejs_crystal.png`
- Translation: `"item.rep_ae2_bridge.kubejs_crystal": "Crystal Matter"`

## Item Names and Localization

The mod automatically generates display names for virtual items. For example:
- `kubejs-crystal` becomes "Crystal Matter"
- `kubejs-plasma` becomes "Plasma Matter"

To customize names, add entries to your language files:
```json
// en_us.json or similar
{
  "item.rep_ae2_bridge.kubejs_crystal": "Crystal Essence",
  "item.rep_ae2_bridge.kubejs_plasma": "Plasma Energy",
  "item.rep_ae2_bridge.kubejs_bio_energy": "Bio Energy Matter"
}
```

## Usage

The system works automatically once matter types are defined:

1. **Automatic Detection**: The system detects all matter types at server startup
2. **Virtual Items**: Matter types appear as virtual items in AE2 terminals
3. **Crafting**: Use these items in AE2 autocrafting recipes
4. **Matter Storage**: Items represent matter storage in Replication networks
5. **Integration**: Works seamlessly with existing Replication mechanics

## Example Setup

### Files Structure
```
kubejs/startup_scripts/
├── custom_matter.js         # Define matter types (Replication mod)
└── README.md                # This documentation

config/
└── rep_ae2_bridge_matters.json  # Auto-generated configuration

resource_pack/
├── assets/rep_ae2_bridge/
│   ├── models/item/         # Item models for custom matter
│   ├── textures/item/       # Item textures for custom matter
│   └── lang/                # Translations for custom matter
```

### Complete Example

**Step 1: Define matter types** (Replication mod's KubeJS integration)
```javascript
// kubejs/startup_scripts/custom_matter.js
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

**Step 2: Add resources** (for custom matter types only)
Create model: `assets/rep_ae2_bridge/models/item/kubejs_crystal.json`
```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "rep_ae2_bridge:item/kubejs_crystal"
  }
}
```

Add texture: `assets/rep_ae2_bridge/textures/item/kubejs_crystal.png`

Add translation: `assets/rep_ae2_bridge/lang/en_us.json`
```json
{
  "item.rep_ae2_bridge.kubejs_crystal": "Crystal Matter"
}
```

**Step 3: Auto-generated configuration**
The system automatically creates `config/rep_ae2_bridge_matters.json`:
```json
{
    "type": "rep_ae2_bridge",
    "overwritable": true,
    "entries": [
        {
            "itemId": "kubejs-crystal",
            "matterId": "kubejs:crystal"
        },
        {
            "itemId": "kubejs-plasma",
            "matterId": "kubejs:plasma"
        },
        {
            "itemId": "kubejs-bio_energy",
            "matterId": "kubejs:bio_energy"
        }
    ]
}
```

## Troubleshooting

- **Items not appearing**: Check that matter types exist and are registered before bridge initialization
- **Wrong colors**: Colors are generated from item IDs, not matter types
- **Missing textures/models**: Ensure resource pack provides models, textures, and translations for custom matter types
- **Missing matter**: Ensure Replication network is connected to the bridge
- **"Matter type not found"**: The matter type doesn't exist - check that it's properly defined in KubeJS
- **Configuration not updating**: Set `"overwritable": true` in `config/rep_ae2_bridge_matters.json` to allow automatic updates

## Technical Details

- Virtual items are created **automatically** for all registered matter types at server startup
- Configuration file `config/rep_ae2_bridge_matters.json` is auto-generated if missing
- Matter associations are cached for performance
- Colors are deterministically generated from item registry names
- Items automatically disappear from player inventories
- Bridge shows all registered matter types that have virtual item mappings
- Built-in Replication matter types (earth, nether, etc.) are excluded from auto-generation

## Compatibility

- Requires: Replication mod (1.21.1-1.2.3+), Applied Energistics 2, Replication-AE2-Bridge (1.6.0.0.0+)
- Optional: KubeJS (only needed for creating custom matter types)
- Resource Pack: Required for custom matter types (models, textures, translations)
- Compatible with: All AE2 addons, other Replication integrations
- Works with matter types from: Replication mod (built-in) or any mod that registers matter types
- Tested with: NeoForge 21.1.x

---

For more information, visit the [Replication-AE2-Bridge GitHub repository](https://github.com/unfamily/Replication-AE2-Bridge).

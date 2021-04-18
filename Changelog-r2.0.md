# Overview
This version is a breaking-change version that abandons MCreator. The full code has been reworked and is now hand-coded.
This version also adds custom events that are useful for modmakers that use Electrona for dependency.

# Changes

### IMPROVEMENTS
- Modified Compressor's and Purificator's recipes (it is now possible for modmakers and datapack makers to make their own compression and purification recipes thanks to the new json system)

### ADVANCEMENTS
- Added "A New Mechanic!"
- Added "Leader!"
- Added "Master Engineer!"
- Added "SkyHigh!"
- Added "Unlocked Potential!"
- Added "We Have Work To Do!"
- Added "Your First Compression!"
- Modified global tree and background

### BLOCKS
- Added Nuclear Bomb
- Added Radioactive Dirt
- Added Water Cable
- Modified Cable and Blue Cable (custom model)
- Modified the list of warm biomes the Heat Generator auto-generates energy in.
- Technical changes for the Cooler, the Empty Cell, the Heat Generator, the Nuclear Generator Controller, the Singularity and the Water Turbine.

### ENCHANTMENTS
- Modified Thundering and Smelting. They now make the tool loose durability depending on the Unbreaking enchantment.

### EVENTS
- Added custom `CompressionEvent`
- Added custom `NuclearExplosionEvent`
- Added custom `PurificationEvent`
- Added custom `TeleporterUseEvent`

### GAMERULES
- Added doNuclearBombsExplode

### GUIs
- Modified Purificator's GUI
- Modified Teleporter's GUI

### ITEMS
- Added Portable Teleporter

### STRUCTURES
- Added new Engineer house for Snowy biome
- Modified all Engineer houses's wood by log.

### TAGS
- Added forge:electrona/generators
- Added forge:electrona/steel_tools
- Added forge:electrona/water_cable
- Modified forge:electrona/has_water_tank

### FIXES
- Bugfix [ER08] : Missing translations
- Bugfix [ER09] : Engineer houses did not spawn
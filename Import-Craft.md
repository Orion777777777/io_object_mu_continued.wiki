# Importing a KSP Ship (.craft)

> ## DISCLAIMER
> ⚠️ This plugin is **pre-alpha and unstable**. Always back up your work before use.

---

## Introduction

The plugin allows importing `.craft` files (saved ships from KSP) directly into Blender. Each part of the ship is imported individually by loading its `.mu` file from your KSP installation.

---

## Requirements

The path to the **GameData** folder of your KSP installation must be set in the plugin preferences.

**Edit → Preferences → Add-ons → Mu model format (KSP) → GameData**

Enter the absolute path to your `GameData` folder, for example:  
> C:/Program Files (x86)/Steam/steamapps/common/Kerbal Space Program/GameData

Without this setting, craft import will not work.

---

## Usage

**File → Import → KSP Craft (.craft)**

Select your `.craft` file in the dialog. The plugin will:

1. Read the `.craft` file (KSP ConfigNode format)
2. Identify each part (`PART`) of the ship
3. Load the corresponding `.mu` file from `GameData`
4. Import each part into Blender with its relative position and rotation to the rest of the ship

All imported parts are organized in a **dedicated collection** named after the ship.

---

## Limitations

- Only parts with `.mu` files found in `GameData` will be imported.
- Missing parts (uninstalled mods) are silently ignored.
- Animations and part states (deployed, retracted, etc.) are not imported.
- The ship is imported in its "neutral" construction state.

---

## Recommended Tutorials

- [YouTube — KSP Blender Part Modelling](https://www.youtube.com/watch?v=VJy5cXd04uk)
- [YouTube — KSP Mu Addon Overview](https://www.youtube.com/watch?v=HvMD0rxTifo)
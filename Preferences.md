# Preferences

The addon preferences are accessible via **Edit > Preferences > Add-ons**, searching for **Mu**, and expanding the addon entry.

---

## Settings

| Setting | Description |
|--------|------------|
| GameData Path | Path to your KSP GameData folder. Required for [[Importing#importing-a-full-craft]] |
| Auto-hide Colliders | When enabled, colliders added via the "Make Mesh Collider" batch operator are automatically hidden in the viewport, keeping the scene uncluttered. |

---

## Installing Presets

The addon ships with shader presets and config templates that need to be installed into Blender's scripts directory before they become available.

### Install KSP Shader Presets

Click **Install KSP Shader Presets** to copy the built-in [[Shaders-and-Materials|KSP shader]] presets to Blender's presets folder.  
After installation, these will appear in the **Shader Presets** dropdown in the **Mu Shader** material panel.

### Install KSP Config Templates

Click **Install KSP Config Templates** to copy the `.cfg` part file templates to Blender's presets folder.  
These are used when exporting part config files.

### Create Community Color Palettes

Click **Create Community Color Palettes** to install KSP community color palettes into Blender's palette system, useful for matching KSP part colors.

---

## Notes

- Presets only need to be installed once per Blender installation.
- If you reinstall the addon or update to a new version, it is recommended to reinstall the presets to get any updates.
- The GameData path is only required if you intend to use the **Import Craft** feature.
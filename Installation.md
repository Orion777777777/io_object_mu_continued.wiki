# Installation

> ## DISCLAIMER
> ⚠️ This plugin is **pre-alpha and unstable**. Always back up your work before use.

---

## Requirements

- **Blender 5.1 or higher** (the plugin uses the Blender 5.1+ API)
- A **Kerbal Space Program** installation (optional, required for importing crafts)

---

## Manual Installation

1. Download the latest release of the plugin.
2. Open Blender.
3. Go to **Edit → Preferences → Add-ons**.
4. Click **Install from disk** at the top right.
5. Select the downloaded `.zip` file.
6. Enable the plugin by checking the box next to **"Mu model format (KSP)"**.
7. (**Optionnal** look into the plugin settings and import ksp shaders)

> **Note:** Do not unzip the `.zip` before installing. Blender handles the archive directly.

---

## Verifying the Installation

Once enabled, you should see:

- In **File → Import**: the entry *"KSP Mu (.mu)"*
- In **File → Export**: the entries *"KSP Mu (.mu)"* and *"KSP Mu Quick (.mu)"*
- In the **N → Tool** panel of the 3D View: the panels *"Add Mu Collider"* and *"Mu Hierarchy"*
- In **Properties → Object**: the *"Mu Collider"* panel (if a collider is selected)
- In **Properties → Material**: the *"Mu Shader"* panel

---

## Preferences

After enabling, you can configure the plugin preferences to set the path to the **GameData** folder of your KSP installation. This path is required for the `.craft` import feature.

**Edit → Preferences → Add-ons → Mu model format (KSP) → Preferences**

Fill in the `GameData` field with the absolute path to your GameData folder (e.g., `C:/Program Files (x86)/Steam/steamapps/common/Kerbal Space Program/GameData`).
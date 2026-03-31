# Installation

## Requirements

- **Blender 5.1 or newer**
- Kerbal Space Program (for `.mu` files)

---

## Installing the Addon

### Method 1 — Install from ZIP (recommended)

1. Download the latest release ZIP from the [[repository](https://github.com/Orion777777777/io_object_mu_continued)](https://github.com/Orion777777777/io_object_mu_continued)
2. Open Blender
3. Go to **Edit > Preferences > Add-ons**
4. Click **Install...** (top right)
5. Select the downloaded `.zip` file
6. Enable the addon by checking the box next to **Import-Export: Mu model format (KSP)**

### Method 2 — Manual install

1. Clone or download the repository
2. Copy the `io_object_mu_continued` folder into your Blender addons directory:
   - **Windows:** `%APPDATA%\Blender Foundation\Blender\<version>\scripts\addons\`
   - **macOS:** `~/Library/Application Support/Blender/<version>/scripts/addons/`
   - **Linux:** `~/.config/blender/<version>/scripts/addons/`
3. Open Blender, go to **Edit > Preferences > Add-ons**
4. Search for **Mu** and enable **Import-Export: Mu model format (KSP)**

---

## Post-Install Setup

After enabling the addon, it is recommended to install the shader presets and config templates via the [[Preferences]] panel.

---

## Verifying the Installation

Once installed correctly, you should see:

- **File > Import > KSP Mu (.mu)**
- **File > Export > KSP Mu (.mu)**
- A **Tool** tab in the 3D Viewport sidebar (N panel) with **Add Mu Collider** and **Mu Hierarchy** sections
- A **Mu Shader** panel in the Material Properties
- A **Mu Collider** panel in the Object Properties (when a collider is selected)

---

## Troubleshooting

- Make sure you are using **Blender 5.1+**. Older versions are not supported.
- If the menus do not appear after enabling the addon, try restarting Blender.
- If you get import errors on `.mu` files, check [[Known-Issues]].
# Installation

## Requirements

- **Blender 5.1 or later** (the addon uses APIs not available in earlier versions)
- KSP installed on your machine (optional — only required for `.craft` file import)

---

## Recommended Method — Install from ZIP

1. Download the latest release from the GitHub [[Releases](https://github.com/Orion777777777/io_object_mu_continued/releases)](https://github.com/Orion777777777/io_object_mu_continued/releases) page as a `.zip` file.
2. Open Blender.
3. Go to **Edit → Preferences → Add-ons**.
4. Click **Install…** (top-right button).
5. Browse to the downloaded `.zip` file and select it.
6. Once installed, search for **"Mu model format (KSP)"** in the add-on list and check the box to enable it.

---

## Developer Method — Clone the Repository

If you want to work directly from the source:

1. Clone the repository into Blender's `addons` folder:
   ```
   cd <blender_user_config>/scripts/addons/
   git clone https://github.com/Orion777777777/io_object_mu_continued io_object_mu
   ```
2. In Blender, go to **Edit → Preferences → Add-ons** and enable **"Mu model format (KSP)"**.

> 💡 To reload the addon after a code change without restarting Blender, disable then re-enable it in the preferences, or use `importlib` from the Blender Python console.

---

## Optional Setup — GameData Path

To use the **`.craft` file import** feature, you need to tell the addon where your KSP installation is located.

1. In **Edit → Preferences → Add-ons**, find the addon and expand its preferences.
2. Set the path to the `GameData` folder of your KSP installation.

---

## Verification

After enabling the addon, you should see:

- In **File → Import**: the entries **"Mu (.mu)"** and **"KSP Craft (.craft)"**
- In **File → Export**: the entry **"Mu (.mu)"**
- In the **Tool** side panel of the 3D viewport (press `N`): the **"Add Mu Collider"** and **"Mu Hierarchy"** sections
- In **Material Properties**: the **"Mu Shader"** panel
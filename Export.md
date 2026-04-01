# Exporting a .mu File

> ## DISCLAIMER ⚠️
> This plugin is **pre-alpha and unstable**. Always back up your work before use.

---

## Requirements Before Export

- Select the **root object** of your hierarchy in the 3D view (the highest object in the parent tree).
- The active object must be a **Mesh**, **Armature**, or an **Empty** object.

---

## Accessing the Export

Two methods are available:

### Standard Export
**File → Export → KSP Mu (.mu)**

Opens the standard file dialog. You manually choose the output file name and location.

### Quick Export
**File → Export → KSP Mu Quick (.mu)**

Same as standard export, but **automatically pre-fills the file name** with the name of the selected active object. Useful for quickly exporting with the same name.

---

## .cfg File Generation

During export, if a Blender text file named `<model_name>.cfg.in` exists in the **Text Data** of your Blender project, the plugin will attempt to generate a corresponding KSP `.cfg` file alongside the exported `.mu`.

This `.cfg` file is the KSP part configuration file, required for the part to be recognized by the game.

---

## Utility Tools Related to Export

These tools are available in the **Properties → Object** panel when an object is selected:

### Mu Volume
**Object Properties → Mu Volume**

Calculates the volume of the selected geometry. Useful for setting the `crashTolerance` parameter or other physical properties in the `.cfg`. Three modes are available:

| Mode | Description |
|---|---|
| **Active** | Calculates the volume of the active object only |
| **Selected** | Calculates the volume of all selected objects (meshes only) |
| **Hierarchy** | Calculates the volume of all selected objects and their children |

### Mu Center of Mass
**Object Properties → Mu Center of Mass**

Moves the **3D cursor** to the estimated center of mass of the model or selection.

### Mu Show Transform
**Object Properties → Mu Show Transform**

Displays in the **Info panel** the transformation values (location, Euler rotation, quaternion rotation, scale) in the format expected by KSP `.cfg` files (Y↔Z axes swapped).

---

## Recommended Tutorials

- [YouTube — KSP Blender Part Modelling](https://www.youtube.com/watch?v=VJy5cXd04uk)
- [YouTube — KSP Mu Addon Overview](https://www.youtube.com/watch?v=HvMD0rxTifo)
# Importing a .mu File

> ## DISCLAIMER ⚠️
> This plugin is **pre-alpha and unstable**. Always back up your work before use.

---

## Accessing the Import

**File → Import → KSP Mu (.mu)**

A dialog box will open to select your `.mu` file.

---

## Import Options

| Option | Description | Default Value |
|---|---|---|
| **Create Colliders** | Imports colliders in addition to visual meshes. Uncheck to import only geometry and hierarchy. | Enabled |
| **Force Armature** | Forces the use of an armature to represent the model hierarchy, even if the file does not contain one. | Disabled |
| **Force Invisible Mesh** | Forces creation of mesh objects for items that do not have a renderer in the `.mu`. | Disabled |

---

## Import Behavior

- The imported model is placed at the **3D cursor location**.
- It is imported into the **active collection** of your scene.
- The root object of the model becomes the **active and selected object**.
- Rotation and scale are reset to neutral values (identity rotation, scale 1).

---

## What Works

- Import of **static meshes** (basic geometry)
- Import of **object hierarchy** (parent/child)
- Import of **textures** (auto-search in the `.mu` file folder)
- Import of **colliders** (mesh, sphere, capsule, box)
- Import of **lights** and **cameras**
- Import of **animations** (partial)
- Import of **armatures** (skeletons)

---

## Known Limitations

- **Normals and tangents** may be missing or incorrect after import.
- **Complex UV offsets** may occur.
- Some `.mu` files with **complex animations** may fail to import (see [[Known-Bugs]] for the affected parts list).
- The plugin may generate unexpected errors.

---

## Recommended Tutorials

- [YouTube — KSP Blender Part Modelling](https://www.youtube.com/watch?v=VJy5cXd04uk)
- [YouTube — KSP Mu Addon Overview](https://www.youtube.com/watch?v=HvMD0rxTifo)
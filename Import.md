# Importing .mu Files

The `.mu` format is KSP's native binary model format. The addon lets you load these files directly into Blender.

---

## Accessing the Importer

**File → Import → Mu (.mu)**

---

## Import Options

A file browser dialog opens with the following options:

| Option | Description |
|--------|-------------|
| **Create Colliders** | Also imports the physics colliders from the model. Disable to import only visual elements and the object hierarchy. Enabled by default. |
| **Force Armature** | Forces the use of an armature to represent the model hierarchy, even if the file doesn't contain one. |
| **Force Invisible Mesh** | Forces the creation of mesh objects for sub-objects that have no renderer (normally skipped). |

---

## What Gets Imported

The addon attempts to import:

- **Meshes** with UV maps and vertex groups  
- **Textures** and **materials** (converted to Blender shader nodes) — see [Shaders & Materials](Shaders.md)  
- **Armatures** and **skinning** (bone-based deformation)  
- **Animations** (converted to Blender actions)  
- **Cameras** and **lights**  
- **Colliders** (if the option is enabled) — see [Colliders](Colliders.md)  
- **Particles** (converted to Blender particle systems)  
- KSP **tags and layers** (stored in each object's `muproperties`)  
- **Attach nodes** (`node_*` objects) — represented as empties with a single arrow display type, oriented along the Z axis

---

## Behavior After Import

- The imported object is placed at the **3D cursor** position  
- The object is **selected and active** after import  
- Objects are imported into the **currently active collection**  
- Object names ending with `∧` are an internal naming convention to prevent Blender's duplicate name extension — this is expected behavior

---

## Known Limitations

- **Normals and tangents** may be missing or incorrect  
- **UV mismatches** can occur on complex models  
- Some animations are imported incompletely (see [Known Issues](Known-Issues.md))  
- Import is considered **reliable for static meshes**, but remains experimental for complex animated models

---

## Video Tutorials

These tutorials (made for the original addon) are still largely applicable:

- [Tutorial 1](https://www.youtube.com/watch?v=VJy5cXd04uk)  
- [Tutorial 2](https://www.youtube.com/watch?v=HvMD0rxTifo)
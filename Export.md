# Exporting to .mu

The addon can export a Blender object (and its children) to KSP's binary `.mu` format.

---

## Accessing the Exporter

Two methods are available:

- **File → Export → Mu (.mu)** — standard export  
- **File → Export → Mu (quick)** — automatically suggests the active object's name as the filename

> The active object must be a **Mesh**, **Armature**, or **Empty** for the export option to be available.

---

## What Gets Exported

The exporter traverses the active object and its entire **child hierarchy**:

- **Meshes** with UV maps, vertex groups and materials  
- **Armatures** and skinning weights  
- **Animations** (Blender actions converted to `.mu` clips)  
- **Colliders** (mesh, sphere, capsule, box, wheel)  
- **Cameras** and **lights**  
- KSP **tags and layers** (read from each object's `muproperties`)  
- **Attach nodes** (`node_*` empties)  
- **Volumes** (used by KSP for physics calculations)  
- A partial **`.cfg` file** (automatically generated alongside the `.mu`)

---

## Preparing Your Model for Export

A few important points before exporting:

### Object Naming

Numeric suffixes automatically added by Blender (e.g. `Engine.001`) are stripped at export time. Avoid duplicate names within your hierarchy.

### Scale

Use the **Apply Scale** tool (Tool panel → Mu Hierarchy) before exporting to avoid unexpected results. KSP does not interpret non-unit scales the same way Blender does.

### Attach Nodes

Empties whose name starts with `node_` are recognized as KSP attach nodes. Their orientation should be along the **+Y axis** in Blender (which corresponds to the +Z Unity/KSP axis).

### Materials

Each material should have a KSP shader configured via the **Mu Shader** panel in material properties. Without this, the material may not render correctly in-game.

> For more on shaders, see [Shaders & Materials](Shaders.md).

### Colliders

Colliders must be created using the dedicated tools (Tool panel → Add Mu Collider).  
A plain mesh will not be recognized as a collider without the appropriate `muproperties.collider` property set.

> For more on colliders, see [Colliders](Colliders.md).

---

## Generated .cfg File

The addon automatically generates a partial `.cfg` file alongside the exported `.mu`.  
This file contains basic part information (volume, attach nodes…) and is intended to be completed manually.

---

## Known Limitations

- Some complex animations may be exported incorrectly (see [Known Issues](Known-Issues.md)).  
- Particle systems are not exported to the KSP format.
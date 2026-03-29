# Craft File Import

The addon can import a `.craft` file (a KSP vessel save) to reconstruct the full vessel in Blender, part by part.

---

## Accessing the Craft Importer

**File → Import → KSP Craft (.craft)**

---

## Requirements

For craft import to work, the addon must be able to locate the individual part `.mu` files. You must have configured the path to your **GameData** folder in the addon preferences.

See: [[Installation — GameData Path Setup](https://github.com/Orion777777777/io_object_mu_continued/wiki/Installation#optional-setup--gamedata-path)](https://github.com/Orion777777777/io_object_mu_continued/wiki/Installation#optional-setup--gamedata-path)

---

## How It Works

1. The addon reads the `.craft` file (a text format based on KSP's `ConfigNode` system).
2. It parses each part (`PART`) in the vessel.
3. For each part, it locates the corresponding `.mu` file in GameData.
4. It imports each `.mu` and positions/orients it according to the craft file data.
5. Imported parts are placed in a dedicated `craft_collection` collection.

---

## Result

- Each vessel part is imported as a separate Blender object.
- The relative positions and rotations of parts are preserved.
- All imported objects are selected after the import completes.

---

## Limitations

- Only **stock parts** and parts whose `.mu` is accessible in GameData can be imported.
- **KSP modules** (fuel tanks, engines, etc.) are not simulated — only the geometry is imported.
- **Animations** triggered by KSP events are not replayed automatically.
- **Visual effects** (exhaust flames, particles) are not imported.
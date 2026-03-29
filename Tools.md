<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tools</h1>
<p>The addon includes several utility tools accessible in the <strong>Tool</strong> side panel (press <code>N</code> in the 3D viewport), under the <strong>"Mu Hierarchy"</strong> section.</p>
<hr>
<h2>Mu Hierarchy Panel</h2>
<h3>Apply Scale</h3>
<p><strong>Operator:</strong> <code>object.mu_apply_scale</code></p>
<p>Applies the scale of selected objects in a way that is compatible with the KSP hierarchy.</p>
<blockquote>
<p>⚠️ Use this before exporting. KSP does not handle non-unit scales the same way Blender does. This tool normalizes the scale while preserving the visual dimensions.</p>
</blockquote>
<h3>Clear Inverse</h3>
<p><strong>Operator:</strong> <code>object.mu_clearinverse</code></p>
<p>Clears the parent inverse transform on selected objects. Useful when objects have been re-parented and have an incorrect inverse matrix, which can cause positional offsets at export time.</p>
<h3>Measure Wing</h3>
<p><strong>Operator:</strong> <code>object.mu_calc_ping_props</code></p>
<p>Calculates and displays the aerodynamic properties of a selected wing surface (span, area, chord…). Handy for calibrating the <code>PART</code> parameters in the <code>.cfg</code> file of a wing part.</p>
<hr>
<h2>QuickHull (Internal)</h2>
<p>The addon includes a Python implementation of the <strong>QuickHull algorithm</strong> for computing convex hulls. It is used internally by the collider generator ("From Mesh"), but can also be invoked directly from the Collider panel.</p>
<p>See: <a href="https://github.com/Orion777777777/io_object_mu_continued/wiki/Colliders#multiple-colliders-object-mode-only">Colliders — From Mesh</a></p>
<hr>
<h2>Utility Scripts (Advanced)</h2>
<p>The repository also contains Python scripts usable outside of Blender for batch tasks:</p>

Script | Usage
-- | --
mass-export.py | Batch export of multiple objects to .mu
test-export.py | Test script to validate an export
test-import.py | Test script to validate an import
dump.py | Dumps the content of a .mu file as human-readable text


<p>These scripts require Python and the addon's dependencies installed separately.</p></body></html><!--EndFragment-->
</body>
</html># Tools

The addon includes several utility tools accessible in the **Tool** side panel (press `N` in the 3D viewport), under the **"Mu Hierarchy"** section.

---

## Mu Hierarchy Panel

### Apply Scale

**Operator:** `object.mu_apply_scale`

Applies the scale of selected objects in a way that is compatible with the KSP hierarchy.

> ⚠️ Use this before exporting. KSP does not handle non-unit scales the same way Blender does. This tool normalizes the scale while preserving the visual dimensions.

### Clear Inverse

**Operator:** `object.mu_clearinverse`

Clears the parent inverse transform on selected objects. Useful when objects have been re-parented and have an incorrect inverse matrix, which can cause positional offsets at export time.

### Measure Wing

**Operator:** `object.mu_calc_ping_props`

Calculates and displays the aerodynamic properties of a selected wing surface (span, area, chord…). Handy for calibrating the `PART` parameters in the `.cfg` file of a wing part.

---

## QuickHull (Internal)

The addon includes a Python implementation of the **QuickHull algorithm** for computing convex hulls. It is used internally by the collider generator ("From Mesh"), but can also be invoked directly from the Collider panel.

See: [[Colliders — From Mesh](https://github.com/Orion777777777/io_object_mu_continued/wiki/Colliders#multiple-colliders-object-mode-only)](https://github.com/Orion777777777/io_object_mu_continued/wiki/Colliders#multiple-colliders-object-mode-only)

---

## Utility Scripts (Advanced)

The repository also contains Python scripts usable outside of Blender for batch tasks:

| Script | Usage |
|--------|-------|
| `mass-export.py` | Batch export of multiple objects to `.mu` |
| `test-export.py` | Test script to validate an export |
| `test-import.py` | Test script to validate an import |
| `dump.py` | Dumps the content of a `.mu` file as human-readable text |

These scripts require Python and the addon's dependencies installed separately.
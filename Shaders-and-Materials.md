<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Shaders and Materials</h2><p>KSP uses its own set of shaders that differ from standard Blender materials. The addon provides a <strong>Mu Shader</strong> panel in the <strong>Material Properties</strong> that lets you assign KSP shaders to your materials. These shader assignments are what get written into the <code inline="">.mu</code> file on export.</p><hr><p>Found in <strong>Material Properties &gt; Mu Shader</strong> (visible when a material is selected).</p>
Field | Description
-- | --
Shader Presets menu | Apply a built-in KSP shader preset to quickly configure all properties
Name | Internal material name written to the .mu file
Shader Name | The KSP shader string (e.g. KSP/Bumped Specular)
Rebuild button | Reconstructs the Blender node tree to match the selected KSP shader

<hr><ol><li><p>Select your mesh object and go to <strong>Material Properties</strong></p></li><li><p>Create or select a material</p></li><li><p>Open the <strong>Mu Shader</strong> panel</p></li><li><p>Select a preset from the <strong>Shader Presets</strong> dropdown (requires preset installation)</p></li><li><p>Adjust shader name, textures, and colors as needed</p></li><li><p>Export the part with <strong>Export Mu</strong></p></li></ol><blockquote><p><strong>Note:</strong><br>The Blender material node tree is rebuilt automatically when you apply a preset or click the <strong>Rebuild</strong> button.<br>The node tree is for preview only — what actually gets written to the <code inline="">.mu</code> is the KSP shader configuration in the Mu Shader panel.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>
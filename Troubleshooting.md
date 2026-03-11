# Troubleshooting ❓

### Common Issues

**Q: My object turned invisible or pink.**
* **A:** Ensure you are using **Blender 5.0.0**. This plugin uses new Geometry Node features and "EEVEE Next" shaders that are not backward compatible.

**Q: The Brush Preview grid is empty.**
* **A:** The script cannot find the `assets` folder. Make sure the `.py` file and the `assets` folder are in the same directory within your Blender addons folder.

**Q: The strokes look "flat" or don't react to light.**
* **A:** Make sure you have at least one **Light Source** (Point, Sun, or Area) in your scene. Check that "Scene Lights" is enabled in your Viewport Shading settings.

**Q: Performance is slow.**
* **A:** High **Density** values can create millions of polygons. Reduce the density during your creative process and only increase it for the final render.
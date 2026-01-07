# LUX Shader Wiki.  
A quick reference for LUX Source Engine shaders descriptions and their parameters. To generate the wiki type in the console "**lux_generate_github_wiki**".  

---  
## Shader Input data types:  
| Data Type | Description | Example |  
|------------|--------------|----------|  
| **[Texture]** | Expects a relative path to the compiled texture. | "shadertest/lux/default_color" |  
| **[Boolean]** | Expects a true (1) or false (0). | "0" |  
| **[Integer]** | Expects a negative, positive, and whole number. | "1" |  
| **[Float]** | Expects a negative or positive number with decimals. | "1.1" | 
| **[String]** | Expects a sequence of characters. | "_rt_WaterReflection" | 
| **[Material]** | Expects a string containing the path to the `.vmt` file. | "shadertest/lux/default_color.vmt" | 
| **[Vector (Color type)]** | Expects a vector where the first value is **R**, second **G**, and third **B**.(e.g., `[0-1, 0-1, 0-1]` *(Float)* or `{0-255, 0-255, 0-255}` *(Integer)*) | `[0-1, 0-1, 0-1]` | 
| **[Vector (Vec2 type, float)]** | Expects a vector where there are only two values. | "[x, y]" | 
| **[Vector (Vec3 type, float)]** | Expects a vector where there are only three values. | "[x, y, z]" | 
| **[Vector (Vec4 type, float)]** | Expects a vector where there are only four values. | "[x, y, z, w]" | 
| **[Matrix]** | Expects a complete string in the following format:<br>  - **Format string**: "center **[0-1] [0-1]** scale **[int] [int]** rotate **[0-360]** translate **[int] [int]**"<br> - **center**: Defines the point of rotation (only useful if rotate is being used).<br> - **scale**: Fits the texture into the material the given number of times. For example, `2 1` is a 50 percent scale on X, keeping Y unchanged.<br> - **rotate**: Rotates the texture counter-clockwise in degrees. Accepts any number, including negatives.<br> - **translate**: Shifts the texture by the given numbers. `.5` shifts halfway; `1` shifts once completely over (same as no shift).<br> | "center .5 .5 scale 1 1 rotate 0 translate 0 0" |  
| **[Matrix4x2]** | Legacy data input. | - |  
| **[FourCC]** | Legacy data input. | - |  

---  
## LUX Shader List:  
- [LUX_Cloud](LUX_Cloud)  
- [LUX_DecalModulate](LUX_DecalModulate)  
- [LUX_EyeGlint](LUX_EyeGlint)  
- [LUX_EyeRefract](LUX_EyeRefract)  
- [LUX_Eyes](LUX_Eyes)  
- [LUX_LightmappedGeneric](LUX_LightmappedGeneric)  
- [LUX_LightmappedGeneric_Decal](LUX_LightmappedGeneric_Decal)  
- [LUX_LightmappedReflective](LUX_LightmappedReflective)  
- [LUX_ParallaxTest](LUX_ParallaxTest)  
- [LUX_Refract](LUX_Refract)  
- [LUX_Teeth](LUX_Teeth)  
- [LUX_UnlitGeneric](LUX_UnlitGeneric)  
- [LUX_UnlitTwoTexture](LUX_UnlitTwoTexture)  
- [LUX_UnlitCombineTextures](LUX_UnlitCombineTextures)  
- [LUX_VertexLitGeneric](LUX_VertexLitGeneric)  
- [LUX_VolumeClouds](LUX_VolumeClouds)  
- [LUX_Water](LUX_Water)  
- [LUX_WindowImposter](LUX_WindowImposter)  
- [LUX_WorldTwoTextureBlend](LUX_WorldTwoTextureBlend)  
- [LUX_WorldVertexAlpha](LUX_WorldVertexAlpha)  
- [LUX_WorldVertexTransition](LUX_WorldVertexTransition)  
- [LUX_Cable_DX6](LUX_Cable_DX6)  
- [LUX_Cable_DX8](LUX_Cable_DX8)  
- [LUX_Cable_DX9](LUX_Cable_DX9)  
- [LUX_Rope_Router](LUX_Rope_Router)  
- [LUX_Cable](LUX_Cable)  
- [LUX_Cable_Spline](LUX_Cable_Spline)  
- [LUX_Core](LUX_Core)  
- [LUX_Custom](LUX_Custom)  
- [LUX_DISTANCEALPHA_BRUSH](LUX_DISTANCEALPHA_BRUSH)  
- [LUX_DISTANCEALPHA_MODEL](LUX_DISTANCEALPHA_MODEL)  
- [LUX_DISTANCEALPHA_UNLIT](LUX_DISTANCEALPHA_UNLIT)  
- [LUX_Modulate](LUX_Modulate)  
- [LUX_ShadowModel](LUX_ShadowModel)  
- [LUX_ShatteredGlass](LUX_ShatteredGlass)  
- [LUX_Sky_Complex](LUX_Sky_Complex)  
- [LUX_Sky_Equirectangular](LUX_Sky_Equirectangular)  
- [LUX_Sky](LUX_Sky)  
- [LUX_Sky_Simple](LUX_Sky_Simple)  
- [LUX_Sprite](LUX_Sprite)  
- [LUX_Spritecard](LUX_Spritecard)  
- [LUX_Black](LUX_Black)  
- [LUX_Infected](LUX_Infected)  
- [LUX_Bloom](LUX_Bloom)  
- [LUX_BlurFilterX](LUX_BlurFilterX)  
- [LUX_BlurFilterY](LUX_BlurFilterY)  
- [LUX_DepthWrite](LUX_DepthWrite)  
- [LUX_Engine_Post](LUX_Engine_Post)  
- [LUX_Screenspace_General](LUX_Screenspace_General)  
- [LUX_Triplanar_Brush](LUX_Triplanar_Brush)  
- [LUX_Triplanar_Displacement](LUX_Triplanar_Displacement)  
- [LUX_Triplanar_Model](LUX_Triplanar_Model)  

---  

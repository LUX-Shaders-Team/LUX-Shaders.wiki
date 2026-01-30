## Shader -> LUX_DistanceAlpha_Unlit  
**Description:**  
A Shader for the 'Signed Distance Fields' Alpha Effect.  
  

**Supported Geometry:**  
Displacements.  

**Usage:**   
Have a SDF in the Alpha Channel of your BaseTexture.  

**Limitations:**  
Doesn't support a lot of the more complicated Shader Effects offered by the Original that routes here.  
A lot of Effects based on the Alpha Channel of the BaseTexture are a bit limited on this Shader.  

**Performance:**  
Decently fast.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC DistanceAlpha Page: https://developer.valvesoftware.com/wiki/$distancealpha   
Valves siggraph about SDF's https://steamcdn-a.akamaihd.net/apps/valve/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf  

**D3D Information:**  
Shader uses SM3.0, DXLevel >= 95  
  

**Parameters:**  
- **`$Color`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
First Color-Tint, Multiplier for (usually) the BaseTexture.

- **`$Alpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Alpha Modulation Var. Usually not setable by VMT's. Entities can write to this using their Alpha Value.

- **`$BaseTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Albedo / Diffuse Texture of the Surface.  
[A] Mask for $BaseAlphaEnvMapMask, $SelfIllum, $BaseMapAlphaPhongMask, etc.

- **`$Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $BaseTexture.

- **`$BaseTextureTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms for $BaseTexture. Must include all Values!

- **`$Color2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Second Color-Tint, Multiplier for (usually) the BaseTexture. Entities (Prop_Dynamic for Example) set this Parameter with the RenderColor Keyvalue.

- **`$sRGBTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Secret third Color-Tint, Multiplier for (usually) the BaseTexture. Only allowed when UsesSRGBCorrectBlending() is true.

- **`$Alpha2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Compared to $Alpha ( Sometimes used by the System or Proxies ), $Alpha2 can be used to modify Alpha.

- **`$AlphaTestReference`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Specifies the threshold Alpha Value at which the Surface should be transparent instead of opaque.  
Most Shaders use the GEQUAl AlphaFunc.. Where Alpha Values smaller than the AlphaTestReference make the Surface transparent.

- **`$ReceiveProjectedTextures`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether or not the Material should be able to receive/render projected Textures.  
Some Shaders will force this, usually when they are incapable of receiving them.

- **`$ProjectedTextureNoLambert`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Material using this Parameter will not have a N.L Term for Projected Textures. Allows Shadows to render onto the backfaces. This is only really useful for flat Geometry with $NoCull.

- **`$AllowDiffuseModulation`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether or not $Color2 (And thus RenderColor) should affect the Material.

- **`$NoTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether or not $Color2 (And thus RenderColor) should affect the Material. Same as $AllowDiffuseModulation, exists for CS:GO Material Support.

- **`$DynamicNoDraw`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether the Material *shouldn't* render. This is an alternate Version to the $No_Draw Parameter.

- **`$Debug_True`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether or not the Keyword from the lux_debug_material ConVar matched with the MaterialName. Debugging Parameter.

- **`$Detail`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Detail Texture (See VDC for more Information).

- **`$DetailBlendMode`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Modes: 0 to 11. (See VDC for more Information).

- **`$DetailBlendFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Controls the Amount that $Detail affects the $BaseTexture. Or itself.. In case of some Blendmodes..

- **`$DetailScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Scale of the Detail Texture.

- **`$DetailTextureTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Detail. Must include all Values!

- **`$DetailTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tints $Detail. Note: expect a RGB Value, like [1 0 0] (See VDC for more Information)

- **`$DetailFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Detail.

- **`$Lightmap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Lightmap Texture. Manually specifying might not work, handled by the Engine in MP Branches.

- **`$DistanceAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Cheap edge filtering technique for raster images, great for UI elements, foliage, chain link fences, grates, and more.

- **`$DistanceAlphaFromDetail`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Take the distance-coded alpha mask from the Detail Texture.

- **`$SoftEdges`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enable soft edges to distance coded Textures.

- **`$ScaleEdgeSoftnessBasedOnScreenRes`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Scale the size of the soft edges based upon resolution. 1024x768 = nominal.

- **`$EdgeSoftnessStart`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Start Value for soft edges for distancealpha.

- **`$EdgeSoftnessEnd`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
End Value for soft edges for distancealpha.

- **`$Glow`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enable glow/shadow for distance coded Textures.

- **`$GlowColor`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Color of outter glow for distance coded line art.

- **`$GlowAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Base glow alpha Amount for glows/shadows with distance alpha.

- **`$GlowStart`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Start Value for glow/shadow.

- **`$GlowEnd`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
End Value for glow/shadow.

- **`$GlowX`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Texture offset x for glow mask.

- **`$GlowY`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Texture offset y for glow mask.

- **`$Outline`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enable outline for distance coded Textures.

- **`$OutlineColor`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Color of outline for distance coded images.

- **`$OutlineAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Alpha Value for outline.

- **`$OutlineStart0`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Outer start Value for outline.

- **`$OutlineStart1`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Inner start Value for outline.

- **`$OutlineEnd0`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Inner end Value for outline.

- **`$OutlineEnd1`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Outer end Value for outline.

- **`$ScaleOutlineSoftnessBasedOnScreenRes`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Scale the size of the soft part of the outline based upon resolution. 1024x768 = nominal.

- **`$BlendTintByBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use the BaseTextures Alpha Channel to blend in Tint Parameters.

- **`$BlendTintColorOverBase`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Blend between Tint acting as a Multiplier versus a Replacement, requires $BlendTintByBaseAlpha.

**Internal Parameters:**  
- **`$Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used for things like $BaseAlphaEnvMapMask, $HalfLambert. etc.

- **`$Flags_Defined`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag is defined, used for IS_FLAG_DEFINED, which is different from IS_FLAG_SET.

- **`$Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used by the Shader to indicate certain requirements, like Bumped Lightmaps or Tangent Data.

- **`$Flags_Defined2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag2 is defined, used for IS_FLAG_DEFINED2, which is different from IS_FLAG_SET2.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

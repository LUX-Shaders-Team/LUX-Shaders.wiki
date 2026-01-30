## Shader -> LUX_ShatteredGlass  
**Description:**  
A shader used to simulate realtime breaking glass.  

**Supported Geometry:**  
func_breakable_surf.  

**Usage:**   
https://developer.valvesoftware.com/wiki/Making_a_custom_breakable_surface  

**Limitations:**  
Can only be applied to a func_breakable_surf.  

**Performance:**  
Cheap.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
  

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

- **`$EnvMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Set the cubemap for this Material.

- **`$EnvMapFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
The frame to start an animated envmap on.

- **`$EnvMapMaskFlip`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Flips the EnvMapMask. This is done automatically when using $basealphaenvmapmask but can be overriden using this parameter!

- **`$EnvMapTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Envmap tint. Works like vector3 scale where each Number scales the specific color by that much.

- **`$EnvMapContrast`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Expected range: 0 to 1, where 1 is full contrast and 0 is pure cubemap.

- **`$EnvMapSaturation`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Expected range: 0 to 1, where 1 is default pure cubemap and 0 is b/w.

- **`$EnvMapLightScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Value of 0 will disable the behavior and is set by default.

- **`$FresnelReflection`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
1.0 == mirror, 0.0 == water.

- **`$EnvMapFresnel`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Degree to which Fresnel should be applied to env map

- **`$EnvMapFresnelMinMaxExp`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Min/max fresnel range and exponent for VertexLitGeneric.

- **`$EnvMapMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Per-Texel Mask Texture for Reflections, can be used as a Per-Texel Tint too!  
[A] SelfIllumMask when using $SelfIllum_EnvMapMask_Alpha

- **`$EnvMapMaskFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $EnvMapMask.

- **`$EnvMapMaskTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the $EnvMapMask Texture. Must include all Values!

- **`$UnlitFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
0.0 == Use Lightmap, 1.0 == Unlit

**Internal Parameters:**  
- **`$Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used for things like $BaseAlphaEnvMapMask, $HalfLambert. etc.

- **`$Flags_Defined`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag is defined, used for IS_FLAG_DEFINED, which is different from IS_FLAG_SET.

- **`$Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used by the Shader to indicate certain requirements, like Bumped Lightmaps or Tangent Data.

- **`$Flags_Defined2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag2 is defined, used for IS_FLAG_DEFINED2, which is different from IS_FLAG_SET2.

- **`$EnvMapParallax`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(INTERNAL PARAMETER) Enables Parallax Mapping

- **`$EnvMapParallaxOBB1`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
(INTERNAL PARAMETER) The first line of the parallax correction OBB matrix

- **`$EnvMapParallaxOBB2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
(INTERNAL PARAMETER) The second line of the parallax correction OBB matrix

- **`$EnvMapParallaxOBB3`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
(INTERNAL PARAMETER) The third line of the parallax correction OBB matrix

- **`$EnvMapOrigin`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
(INTERNAL PARAMETER) The world space position of the env_cubemap being corrected

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

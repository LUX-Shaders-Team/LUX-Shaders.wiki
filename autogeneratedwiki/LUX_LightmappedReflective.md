## Shader -> LUX_LightmappedReflective  
**Description:**  
A shader used to produce perfectly reflective glass that renders world + entities.  

**Supported Geometry:**  
func_reflective_glass.  

**Usage:**   
Create a Brush, turn it into a func_reflective_glass and apply the Material.  

**Limitations:**  
Only Planar Reflections are suppored.  
Does not support $Phong.  
Does not support $BlendTintByBaseAlpha or $DesaturateWithBaseAlpha.  
Does not support   

**Performance:**  
Expensive to render.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC LightmappedReflective Shader Page: https://developer.valvesoftware.com/wiki/LightmappedReflectivehttps://developer.valvesoftware.com/wiki/LightmappedReflective  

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

- **`$RefractTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Texture to use for refraction. For real-time refractions, use _rt_WaterRefraction.

- **`$ReflectTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Texture to use for reflection. For real-time reflections, use _rt_WaterReflection.

- **`$RefractAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amount of 'warp' for the Refraction. Higher values produce more Refraction.

- **`$RefractTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tints the Diffuse Part of the Result ( Refracted Background ) Does not Tint Reflections!

- **`$ReflectAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amount of 'warp' for the reflection. Higher values 'reflect more'. Also controls the strength of the $BumpMap.

- **`$ReflectTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tints the Specular Part of the Result ( Reflected Foreground ) Does not Tint Refractions!

- **`$Reflectance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Controls how Reflective the Material is ( Opacity of Reflection ) works similar to $Alpha.

- **`$ReflectLightModulation`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
$EnvMapLightScale but for LightmappedReflective, Tint the Surfaces Indirect Specular Component with the Lightmap.

- **`$BumpMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Bump Map or Normal Map.  
[A] $NormalMapAlphaEnvMapMask, Default Mask for $Phong, etc.

- **`$BumpFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $BumpMap.

- **`$BumpTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the $BumpMap Texture. Must include all Values!

- **`$SSBump`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
If 1, $BumpMap is Self-Shadowing. Note that if you enable this, both BumpMaps for BlendTextures will be SS-Bumps!

- **`$SSBumpMathFix`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Fixes Brightness of uncorrected SSBump's (See VDC for more Information).

- **`$LightWarpTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Tints texels depending on their brightness (See VDC for more Information).  
[A] Unused.

- **`$LightWarpTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $LightWarpTexture

- **`$LightWarpNoBump`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Allows lightwarp to be used with a forced $BumpMap (See VDC for more Information).

- **`$NormalMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Same as $BumpMap.  
[A] Per-Texel Normal Mapping Scale for Reflections and Refractions.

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

- **`$SelfIllumMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Acts as a seperate mask instead of using an alpha channel.

- **`$SelfIllumMaskScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Range from 0.01 to 9.99, trying any other Values might affect other effects.

- **`$SelfIllumMaskFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $SelfIllumMask.

- **`$SelfIllum_EnvMapMask_Alpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use the Envmapmask Alpha as the Selfillum Mask.

- **`$SelfIllumFresnel`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Allows the Material to use Fresnel Ranges for Selfillum.

- **`$SelfIllumFresnelMinMaxExp`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Vector format: Minimum Illumination, Maximum Illumination, Fresnel Exponent.  Note: Range 0 to 1.

- **`$SelfIllumTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tint the entire Selfillum.

- **`$SelfIllumTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Emission/Additive Selfillum.  
[A] Unused.

- **`$SelfIllumTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $SelfIllumTexture.

- **`$EnvMapMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Per-Texel Mask Texture for Reflections, can be used as a Per-Texel Tint too!  
[A] SelfIllumMask when using $SelfIllum_EnvMapMask_Alpha

- **`$EnvMapMaskFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $EnvMapMask.

- **`$EnvMapMaskTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the $EnvMapMask Texture. Must include all Values!

- **`$NoDiffuseBumpLighting`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stops $BumpMap from affecting Diffuse Lighting.  
Useful for for distorted Reflections on flat Surfaces.  
Does NOT improve Performance!!!

**Internal Parameters:**  
- **`$Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used for things like $BaseAlphaEnvMapMask, $HalfLambert. etc.

- **`$Flags_Defined`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag is defined, used for IS_FLAG_DEFINED, which is different from IS_FLAG_SET.

- **`$Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used by the Shader to indicate certain requirements, like Bumped Lightmaps or Tangent Data.

- **`$Flags_Defined2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag2 is defined, used for IS_FLAG_DEFINED2, which is different from IS_FLAG_SET2.

- **`$NormalTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(INTERNAL PARAMETER) Carrier Parameter to avoid some Issues.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

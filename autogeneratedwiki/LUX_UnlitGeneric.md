## Shader -> LUX_UnlitGeneric  
**Description:**  
Unlit Shader, Diffuse with no Lighting.  

**Supported Geometry:**  
Brushes, Models and Displacements.  

**Usage:**   
Apply to Geometry.  

**Limitations:**  
No Lighting. Use VertexLitGeneric instead for Models with Lighting.  

**Performance:**  
Very Cheap.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC UnlitGeneric Shader Page: https://developer.valvesoftware.com/wiki/UnlitGeneric  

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

- **`$DesaturateWithBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
If used, the $BaseTexture's Alpha Channel will be used as a Mask to desaturate the $BaseTexture's Color. 1.0 will result in 0% Saturation.

- **`$BlendTintByBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use the BaseTextures Alpha Channel to blend in Tint Parameters.

- **`$BlendTintColorOverBase`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Blend between Tint acting as a Multiplier versus a Replacement, requires $BlendTintByBaseAlpha.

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

- **`$TreeSway`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Modes: (0 =  No Sway, 1 =  Classic tree sway, 2 = Radial tree sway effect, intended for use on rectangular sheets of plastic/tarp attached at four corners) (See VDC for more Information).

- **`$TreeSwayHeight`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The starting height in Hammer units where the effect should start being fully applied. Default 1000.

- **`$TreeSwayStartHeight`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The height from the model's origin in which the effect starts blending in. Default 0.2.

- **`$TreeSwayRadius`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The radius from the model's origin in Hammer units in where the effect should start being fully applied. Default 300.

- **`$TreeSwayStartRadius`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The radius from the model's origin in which the effect starts blending in. Default 0.1.

- **`$TreeSwaySpeed`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The speed multiplier of large movement such as the trunk. Default 1.

- **`$TreeSwaySpeedHighWindMultiplier`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Speed multiplier when env_wind triggers a gust. Default 2

- **`$TreeSwayStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The distance multiplier of large movement such as the trunk. Default 10.

- **`$TreeSwayScrumbleSpeed`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The falloff of the effect on large movement such as the trunk. Higher means a more stable center. Default 0.1.

- **`$TreeSwayScrumbleStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The speed multiplier of the small movement such as the leaves. Default 0.1.

- **`$TreeSwayScrumbleFrequency`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The distance multiplier of the small movement such as the leaves. Default 0.1.

- **`$TreeSwayFalloffExp`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The frequency of the rippling of a sine wave in small movement such as the leaves. Default 1.5.

- **`$TreeSwayScrumbleFalloffExp`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The falloff of the effect on small movement such as the leaves. Higher means a more stable center. Default 1.

- **`$TreeSwaySpeedLerpStart`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Minimum wind speed in which a gust triggered by env_wind will start affecting the Material. Default 3.

- **`$TreeSwaySpeedLerpEnd`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Minimum wind speed in which a gust triggered by env_wind will fully affect the Material. Default 6.

- **`$TreeSwayStatic`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use a static wind Value instead of the Values from env_wind. If enabled, env_wind is not required.

- **`$TreeSwayStaticValues`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec2 | Float]  
Sets the static wind Values used by $treeswaystatic

- **`$HDRColorScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Linear Tint Multiplier specific to HDR.

- **`$GammaColorRead`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables SRGB Conversions of the $BaseTexture when reading.

- **`$LinearWrite`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables SRGB Conversions when writing Results.

- **`$SeparateDetailUVs`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Make $Detail use TexCoord1. Only works with MeshBuilder Meshes.

- **`$DepthBlend`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(FALLBACK) This Parameter will cause the Shader to fallback to LUX_DepthBlendGeneric.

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

## Shader -> LUX_Refract  
**Description:**  
Transparent Surface Shader with $Bumpmap based distortion.  

**Supported Geometry:**  
Brushes and Models.  

**Usage:**   
A Material applied to a Model, that also has other Materials,  
must specify the $MostlyPpaque Parameter in the QC File & $NoWritez 1 & $Model 1 in the VMT.  
If the Model has a single Material, only $Model 1 is required.  

**Limitations:**  
The Shader is affected by the Order in which the Scene is rendered.  
Depending on how it's used, z-sorting Issues *can* occur.  
There are two Issues relating to this.  
The Shader will use a Framebuffer Texture for Rendering, and that Texture contains only what's in View.  
Due to this, it doesn't render Particles that are behind the Surface.  
Only Opaque Materials are rendered in the Refract View.  
Refractions near the Border of the Texture may be incorrect.  
Refract Scales that are too large will more easily reach over the Texture Border.  
  

**Performance:**  
Expensive, especially with Blur and/or lots of Overdraw.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC Refract Shader Page: https://developer.valvesoftware.com/wiki/Refract  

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

- **`$NormalMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Normal Map.  
[A] Mask for Refraction.

- **`$BumpFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number to be used with $NormalMap

- **`$BumpTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the $NormalMap. Must include all Values!

- **`$NormalMap2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Normal Map.  
[A] Mask for Refraction.  
Modulated with the $NormalMap.

- **`$BumpFrame2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number to be used with $NormalMap2

- **`$BumpTransform2`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the $NormalMap2. Must include all Values!

- **`$RefractAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The Strength of the Refraction Effect.

- **`$RefractTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tint for the Refraction Results. Note this does not apply to unrefracted Portions.

- **`$BlurAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Blur.  
0 = None  
1 = Blur

- **`$FadeOutOnSilhouette`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Fresnel based Fade of the Refraction.

- **`$RefractTintTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Tints the Refraction on a per-Texel basis.

- **`$RefractTintTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number to be used with $RefractTintTexture.

- **`$NoWriteZ`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
0 = Write Depth.  
1 = Don't write Depth.

- **`$Masked`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Mask the Result using Destination Alpha.

- **`$VertexColorModulate`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use the Vertex Color to influence the Color of Refraction.  
Alpha will adjust the amount of Refraction.

- **`$ForceAlphaWrite`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Force the Material to write Alpha into the the Result.

- **`$MagnifyEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enable the magnification of the refracted $BaseTexture.

- **`$MagnifyCenter`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec2 | Float]  
The refracted $BaseTexture is magnified around this Coordinate. 0..1

- **`$MagnifyScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Magnification Factor.

- **`$LocalRefract`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Applies a Parallax Mapping Effect to $BaseTexture.

- **`$LocalRefractDepth`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The Distance away from the Surface that the $BaseTexture should be at.

- **`$FlipNormal`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Flips the Normal Maps Z Direction. Useful for Weapon Scopes that need $EnvMap.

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

- **`$BumpMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Same as $NormalMap for this Shader.

- **`$BumpMap2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Same as $NormalMap2 for this Shader.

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

## Shader -> LUX_Triplanar_Displacement  
**Description:**  
Pretty much LightmappedGeneric but with Triplanar Mapping.  

**Supported Geometry:**  
Displacements  

**Usage:**   
Use at least one Triplanar Method.  

**Limitations:**  
Does not support Phong.  
Does not support $LightWarpTexture.  
Does not support $SelfIllum. Does support $DetailBlendMode 5.  
Does not support a bunch of other Things compared to LightmappedGeneric.  
However a lot more Features than Stock.  

**Performance:**  
Supremely Expensive. It does many many Texture Samples for each Triplanar Texture.  
The more Triplanar Methods are applied the more expensive it becomes.  
Since this blends two Textures together it's 2x as expensive as Triplanar Brush.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
Reference $Seamless related Parameters.  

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

- **`$BaseTexture2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Second BaseTexture.

- **`$Frame2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $baseTexture2

- **`$BaseTextureTransform2`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the baseTexture2 Texture. Must include all Values!

- **`$BlendTintColorOverBase2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Blend between tint acting as a multiplication versus a replace, requires $blendtintbybasealpha.

- **`$DesaturateWithBaseAlpha2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Same as $DesaturateWithBaseAlpha, which is the one you need to use to enable the Feature. This one sets the Amount of desaturation for the second BaseTexture.

- **`$BlendModulateTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Modulates Blending.  
[R] Controls Sharpness, Black is Sharpest.  
[G] Bias Factor. Black biases towards 2nd Material, White towards 1st.  
[BA] Opacity for Material 1 and Material 2 when using $BlendModulateTransparency.

- **`$BlendMaskFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Drame Number for $blendmodulateTexture.

- **`$BlendMaskTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the blendmodulateTexture Texture. Must include all Values!

- **`$FlipBlendFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Automatically flips the blend factor in editor mode (e.g., when Hammer is running).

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

- **`$BumpMap2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Bump Map or Normal Map.

- **`$BumpFrame2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $BumpMap2.

- **`$BumpTransform2`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the bump map Texture. Must include all Values!

- **`$NoDiffuseBumpLighting`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stops $BumpMap from affecting Diffuse Lighting.  
Useful for for distorted Reflections on flat Surfaces.  
Does NOT improve Performance!!!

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

- **`$Detail2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Second Detail Texture. Note: Does not support $Detailblendmode2.

- **`$DetailScale2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Scale of the Detail Texture.

- **`$DetailTint2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tints $Detail. Note: expect a RGB Value, like [1 0 0] (See VDC for more Information)

- **`$DetailFrame2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Detail.

- **`$DetailTextureTransform2`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Detail2. Must include all Values!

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

- **`$EnvMapMask2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Per-Texel Mask Texture for Reflections, can be used as a Per-Texel Tint too!  
[A] SelfIllumMask when using $SelfIllum_EnvMapMask_Alpha

- **`$EnvMapMaskFrame2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $EnvMapMask2.

- **`$EnvMapMaskTransform2`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the $EnvMapMask2 Texture. Must include all Values!

- **`$TriPlanar_Base`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Triplanar Mapping for $BaseTexture.

- **`$TriPlanar_Bump`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Triplanar Mapping for $BumpMap.

- **`$TriPlanar_Detail`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Triplanar Mapping for $Detail.

- **`$TriPlanar_EnvMapMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Triplanar Mapping for $EnvMapMask.

- **`$TriPlanar_Scale_Base`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Scale of Triplanar Mapping for $BaseTexture.

- **`$TriPlanar_Scale_Bump`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Scale of Triplanar Mapping for $BumpMap.

- **`$TriPlanar_Scale_Detail`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Scale of Triplanar Mapping for $Detail.

- **`$TriPlanar_Scale_EnvMapMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Scale of Triplanar Mapping for $EnvMapMask.

- **`$TriPlanar_Offset_Base`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Offset of Triplanar Mapping for $BaseTexture.

- **`$TriPlanar_Offset_Bump`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Offset of Triplanar Mapping for $BumpMap.

- **`$TriPlanar_Offset_Detail`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Offset of Triplanar Mapping for $Detail.

- **`$TriPlanar_Offset_EnvMapMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Offset of Triplanar Mapping for $EnvMapMask.

- **`$TriPlanar_BlendModulate`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Triplanar Mapping for $BlendModulateTexture.

- **`$TriPlanar_Scale_BlendModulate`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Scale of Triplanar Mapping for $BlendModulateTexture.

- **`$TriPlanar_Offset_BlendModulate`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Offset of Triplanar Mapping for $BlendModulateTexture.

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

- **`$TriPlanar_Count`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER), dont use!

- **`$Seamless_Base`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(INTERNAL PARAMETER), dont use!

- **`$Seamless_Detail`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(INTERNAL PARAMETER), dont use!

- **`$Seamless_Scale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
(INTERNAL PARAMETER), dont use!

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

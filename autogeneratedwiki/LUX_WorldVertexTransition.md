## Shader -> LUX_WorldVertexTransition  
**Description:**  
A Shader functionally similar to LightmappedGeneric, primarily used to perform blending Operations between two Textures on a Displacement.  

**Supported Geometry:**  
Displacements.  

**Usage:**   
In order to use the blending Feature, Materials must be used on a Displacement Surface with Painted Alpha.  

**Limitations:**  
SelfIllumMask may not work correctly due to the limited Sampler count of DX9.  
  
Due to the Alpha Channel being used by too many Things a new Parameter called $BlendModulateTransparency was introduced,  
It allows using the remaining two Channels on a $BlendModulateTexture for two separate (blended) Opacity Maps.  
  
The Stock Variant of this Shader ( or what is effectively this Shader ) came with a lot of baked in Limitations that had to be reproduced.  
This means that there are various quirks that can't all be listed here.  
For Example, specifying $BumpMap but not $BumpMap2 will cause the Shader to use $BumpMap for both Sides.  
However using $BumpMap2 without a $BumpMap will give you the logical Behaviour of only $BumpMap2 on the second Side.  

**Performance:**  
VERY Performance intense. This Shader has 2x the Amount of Texture Samples compared to other Shaders.  
Especially Phong should be used *very* sparingly. There is a LOT of Code that needs to be run.  
  
Due to how projected Textures render ( Multipass ), this becomes significantly more draining in Scenes with Projected Textures.  
The Flashlight is a projected Texture, so try to avoid dark scenes with additional Projected Textures.  
The most expensive Feature Combinations should be: Parallax Corrected Cubemaps, $EnvMapMask, $Phong, $Detail and $BlendModulateTexture.  

**Fallbacks:**  
Using $Seamless_Scale fallbacks to LUX_Triplanar_Displacement.  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC WorldVertexTransition Shader Page: https://developer.valvesoftware.com/wiki/WorldVertexTransition  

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

- **`$DesaturateWithBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
If used, the $BaseTexture's Alpha Channel will be used as a Mask to desaturate the $BaseTexture's Color. 1.0 will result in 0% Saturation.

- **`$BlendTintByBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use the BaseTextures Alpha Channel to blend in Tint Parameters.

- **`$BlendTintColorOverBase`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Blend between Tint acting as a Multiplier versus a Replacement, requires $BlendTintByBaseAlpha.

- **`$BaseTexture2Tint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tints $BaseTexture2 specifically.  
When used, $BaseTexture2 will not be affected by $Color.  
 However it will be affected by $Color2 unless $AllowDiffuseModulation or $NoTint is used.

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

- **`$BlendModulateTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Modulates Blending.  
[R] Controls Sharpness, Black is Sharpest.  
[G] Bias Factor. Black biases towards 2nd Material, White towards 1st.  
[BA] Opacity for Material 1 and Material 2 when using $BlendModulateTransparency.

- **`$BlendMaskFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Drame Number for $blendmodulateTexture.

- **`$BlendMaskTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the blendmodulateTexture Texture. Must include all Values!

- **`$BlendModulateTransparency`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use Blue and Alpha Channel of the Blendmodulate Texture for Opacity Results.

- **`$FlipBlendFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
BlendFactor is automatically flipped when using Hammer, this allows you to flip it whenever you want, even at runtime.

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

- **`$BaseTextureNoEnvMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stops the first Texture from receiving EnvMaps. ( Sets the tint to 0 )

- **`$BaseTexture2NoEnvMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stops the first Texture from receiving EnvMaps. ( Sets the tint to 0 )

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

- **`$SelfIllumMask2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Acts as a second seperate Mask instead of using an Alpha Channel.

- **`$SelfIllumMaskFrame2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $SelfIllumMask2.

- **`$SelfIllumTint2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tint for the second Selfillum Texture.

- **`$SelfIllumTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Emission/Additive Selfillum.  
[A] Unused.

- **`$SelfIllumTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $SelfIllumTexture.

- **`$Phong`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Phong Reflections.

- **`$PhongExponent`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Phong Exponent for Specular Lighting.

- **`$PhongTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tints the Specular Highlights.

- **`$PhongAlbedoTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Apply Albedo as Tint ( Controlled by $PhongExponentTexture )

- **`$PhongWarpTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Used to create an iridescence Effect. U is the Strength of the Highlight, V is Fresnel. (See VDC for more Information).

- **`$PhongWarpTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $PhongWarpTexture.

- **`$PhongFresnelRanges`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Factors for remapping Fresnel (See VDC for more Information).

- **`$PhongBoost`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Phong overbrightening Factor. Does not apply to $RimLight.

- **`$PhongExponentTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Defines a Texture which on a per texel bases defines the exponent Value for a surface.

- **`$PhongExponentTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $PhongExponentTexture.

- **`$PhongExponentFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The Exponent will be multiplied by this, useful for $PhongExponentTexture.

- **`$BaseMapAlphaPhongMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Indicates that there is no normal map and that the phong mask is in base alpha.

- **`$InvertPhongMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Invert the phong mask (0 = full phong, 1 = no phong).

- **`$PhongDisableHalfLambert`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disable half lambert for phong.

- **`$PhongAlbedoBoost`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Phong albedo overbrightening factor. Ranges 0 to 255. Will multiply $PhongAlbedoTint by this Value.

- **`$BaseMapLuminancePhongMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Mask Phong using the perceptual Luminance of the $BaseTexture.

- **`$PhongNewBehaviour`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use new masking behaviour. Aka what truly is in your vmt and not weird logic.

- **`$PhongExponentTextureMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
The blue channel of the exponentTexture is used for masking Phong.

- **`$PhongMinimumLight`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Minimum Light Level for Phong'd Models. Intended for Character Models that are too dark in Shadows.

- **`$PhongFlatNormal`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stock Shaders use flat Normals for $BaseMapAlphaPhongMask Materials.  
On LUX_VLG this Caveat can be controlled using this Parameter.  
Set to 1 when using $BaseMapAlphaPhongMask without $PhongNewBehaviour.

- **`$PhongExponent2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Phong Exponent for Specular Lighting.

- **`$PhongExponentTexture2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Defines a Texture which on a per texel bases defines the exponent Value for a surface.

- **`$PhongExponentTextureFrame2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $PhongExponentTexture.

- **`$PhongExponentFactor2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The Exponent will be multiplied by this, useful for $PhongExponentTexture.

- **`$BaseTextureNoPhong`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stops the first Texture from receiving Phong. ( Sets the Tint to 0 )

- **`$BaseTexture2NoPhong`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stops the second Texture from receiving Phong. ( Sets the Tint to 0 )

- **`$PhongFresnelRanges2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Factors for remapping Fresnel (See VDC for more Information).

- **`$LinearWrite`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables SRGB conversion of Shader Results.

- **`$Seamless_Base`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables triplanar mapping.

- **`$Seamless_Scale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Prevents Texture stretching issues on displacement surfaces.

- **`$Seamless_Detail`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the effect on Detail Textures with the VertexLitGeneric shader. Requires $seamless_scale to set the scale of the effect and only applies to the Detail Texture.

- **`$Seamless_DetailScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Prevents Detail Texture stretching issues on displacement surfaces.

- **`$DistanceAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Cheap edge filtering technique for raster images, great for UI elements, foliage, chain link fences, grates, and more. (Note: $DistanceAlpha is not implemented in WVT, using this Parameter a causes fallback to the DistanAlpha shader).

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

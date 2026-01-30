## Shader -> LUX_Teeth  
**Description:**  
A shader for teeth that is used to dynamically adjust the brightness of the teeth based on how open the mouth is.  

**Supported Geometry:**  
Models.  

**Usage:**   
Create a model and apply the Material to the model.  

**Limitations:**  
$SelfIllum is not supported.-No glowing Teeth.  

**Performance:**  
Cheap to render.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC Teeth Shader Page: https://developer.valvesoftware.com/wiki/Teeth  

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

- **`$RimLight`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Adds a constant rim light to the model that appears to come indirectly from the environment.

- **`$RimLightExponent`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Exponent for phong component of rim lighting. The rim exponent defines the tightness of the highlight. A higher exponent results in a smaller, tighter highlight while a lower exponent results in a broader flatter one.

- **`$RimLightBoost`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Additive boost for ambient cube component of rim lighting.

- **`$RimMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Indicates whether or not to use alpha channel of exponent Texture to mask the rim term.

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

- **`$DesaturateWithBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
If used, the $BaseTexture's Alpha Channel will be used as a Mask to desaturate the $BaseTexture's Color. 1.0 will result in 0% Saturation.

- **`$BlendTintByBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use the BaseTextures Alpha Channel to blend in Tint Parameters.

- **`$BlendTintColorOverBase`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Blend between Tint acting as a Multiplier versus a Replacement, requires $BlendTintByBaseAlpha.

- **`$IllumFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Modulates the Amount that the Teeth are brightened or darkened by.  
Default 1. ( Usually set by Proxies ).

- **`$Forward`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Forward Direction for Teeth Lighting. ( Usually set by Proxies ).

- **`$Intro`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Activates a special Variant used for the Episode 1 Intro. Adds another Shader Pass.

- **`$EntityOrigin`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Requires $Intro 1. World-space location of the entity, required to correctly animate the Warp.

- **`$WarpParam`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Requires $Intro 1. How far into the Warp Animation we are.  
Animation Parameter with a Range of 0 to 1.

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

## Shader -> LUX_VertexLitGeneric  
**Description:**  
A shader used to render models with support of variety of effects.  

**Supported Geometry:**  
Models. ( Static Props, Dynamic Props, Physics Props )  

**Usage:**   
Apply to a Model. Use the Developer CVar and mat_reloadallMaterials to spew helpful Information about Caveats.  

**Limitations:**  
Models using $BumpMap or $Phong dynamically compute Lighting.  
To be specific, this means Per-Vertex and Per-Texel ( Lightmaps ) Lighting will automatically be disabled.  
Dynamically lit Models only receive *4 Lightsources* at any given Time. We've seen some Games force a Limit of 3 ( L4D2 ).  
  
Dynamic Lighting ( with the exception of projected Textures ) cannot produce adequate Shadows.  
Surface that face a Lightsource are illuminated, those facing away will be shadowed.  
The Transition between lit and shadowed can be adjusted using Parameters like $HalfLambert and $LightWarpTexture.  
$HalfLambert increases the Angle at which Surfaces count as illuminated.  
$LightWarpTexture makes use of a Gradient Texture that remaps the Computed Lighting. For best Results use without $HalfLambert  
Half-Lambertian Lighting is forced on with $Phong due to Stock-Consistency Reasons.  
It can be disabled however, using $PhongDisableHalfLambert or the lux_phong_defaulthalflambert ConVar.  
  
Physics Props that don't use $BumpMap or $Phong, rely heavily on Ambient Lighting ( Ambient Cubes ).  
This can become problematic and lead to weird shadowing Situations, Ambient Cubes have a limited Density and Resolution.  
The larger the Model the worse this Limitation, the whole model has to use a single Set of interpolated Values.  
Applying $BumpMap can slightly alleviate this Problem, but it comes with it's own Share of Problems.  
  
Dynamic Models with no $BumpMap or $Phong will be lit dynamically, but per-Vertex.  
Named Lights will cause something similar on Static Props that don't use Lightmaps.  
  
$DetailBlendMode 10 does not work on this Shader, as that requires Bumped Lightmaps.  
  
Parameters using the same Alpha Channel are usually incompatible, but there are some Exceptions.  
Exceptions include, but are not limited to:  
$BaseAlphaEnvMapMask + $BlendTintByBaseAlpha  
$AlphaTest or $Translucent + DetailBlendmode 3, 8 or 9  
$BaseAlphaEnvMapMask + $BaseMapAlphaPhongMask  
$Phong ( without any other Masking Parameters ) + $NormalMapAlphaEnvMapMask  

**Performance:**  
Performance varies on the Parameter Combinations used.  
Materials that are lit Per-Vertex are the cheapest.  
Those with $BumpMap are a bit more expensive, and $Phong is above that.  
Modern Hardware can handle this easily however.  
  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC VertexLitGeneric Shader Page: https://developer.valvesoftware.com/wiki/VertexLitGeneric  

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

- **`$SelfIllumTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Emission/Additive Selfillum.  
[A] Unused.

- **`$SelfIllumTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $SelfIllumTexture.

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

- **`$EnvMapLerp`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
When the local Cubemap changes it traditionally snaps, enabling this causes them to interpolate based on Time instead.

- **`$BaseAlphaEnvMapMaskMinMaxExp`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
ASW+ Feature, only allowed on Materials without BumpMaps and Phong. Applies Scale, Bias, Exponent to BaseAlphaEnvMapMask.

- **`$Lightmap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Lightmap Texture. Manually specifying might not work, handled by the Engine in MP Branches.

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

- **`$Seamless_Base`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables triplanar mapping.

- **`$Seamless_Scale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Prevents Texture stretching issues on displacement surfaces.

- **`$Seamless_Detail`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the effect on Detail Textures with the VertexLitGeneric shader. Requires $seamless_scale to set the scale of the effect and only applies to the Detail Texture.

- **`$Seamless_DetailScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Prevents Detail Texture stretching issues on displacement surfaces.

- **`$Compress`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Wrinklemapping, used with Face-Flexes, must be used with $Stretch. See VDC for more Information.

- **`$Stretch`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Wrinklemapping, used with Face-Flexes, must be used with $Compress. See VDC for more Information.

- **`$BumpCompress`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Wrinklemapping, used with Face-Flexes, must be used with $BumpStretch & $Compress & $Stretch. See VDC for more Information.

- **`$BumpStretch`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Wrinklemapping, used with Face-Flexes, must be used with $BumpStretch & $Compress & $Stretch. See VDC for more Information.

- **`$EmissiveBlendEnabled`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enable emissive blend pass.

- **`$EmissiveBlendBaseTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] The Texture used for the self-illumination. Can be colored or grayscale. Does not adopt the $baseTexture's color.

- **`$EmissiveBlendTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms the $emissiveblendbaseTexture Texture. Must include all Values!

- **`$EmissiveBlendScrollVector`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec2 | Float]  
A matrix that controls the direction and speed the $emissiveblendTexture scrolls in. X (horizontal) and Y (vertical) respectively. A setting of 1 results in the Texture tiling every 1 second, 0.1 every 10 seconds. 0 is no scroll.

- **`$EmissiveBlendStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Controls the opacity of the effect. Ranges from 0 to 1; at 0, the effect is invisible, at 1, it is at full strength.

- **`$EmissiveBlendTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] The Texture that scrolls by based on the flowmap and the scrolling speed parameter. Not mapped to a UV.

- **`$EmissiveBlendTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Color tint of the effect.

- **`$EmissiveBlendFlowTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Flowmap used for the $emissiveblendTexture.

- **`$EmissiveBlend_NoFlowTransform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Only usable without flowTexture. Uses actual UV for Emission Texture.

- **`$Time`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Allows you to hook a custom time based variable to the shader.

- **`$MinimumLightAdditivePass`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Minimum Light Additive Pass.

- **`$MinimumLightTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Tint for the Pass. By Default 0

- **`$FleshInteriorEnabled`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables or disables the flesh effect for the Material.

- **`$FleshInteriorTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Flesh color Texture.

- **`$FleshInteriorNoiseTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Used on the border of the flesh effect, adding a distortion effect on the transition between exterior and interior. Scrolls based on the Value of $fleshscrollspeed

- **`$FleshBorderTexture1D`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Determines the colors used by the border between the flesh interior and exterior model.

- **`$FleshNormalTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Flesh normal Texture.

- **`$FleshSubSurfaceTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] A Texture which is multiplied with the $fleshinteriorTexture Texture.

- **`$FleshCubeTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] The cubemap Texture to use for reflections on the flesh interior. Accepts Values similar to $envmap (including env_cubemap).

- **`$FleshBorderNoiseScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Changes the scale of the $fleshinteriornoiseTexture.

- **`$FleshDebugForceFleshOn`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
If set to 1, shows the flesh rendering pass on the entire model, regardless of the mask specified on the $fleshinteriorTexture or the effect targets.

- **`$FleshSubSurfaceTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Allows tinting the $fleshsubsurfaceTexture.

- **`$FleshBorderWidth`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Determines the width of the border transition between interior and exterior. May change from which camera angles the effect is visible, as well. Must be greater than 0 for the effect to work at all.

- **`$FleshBorderSoftness`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Changes how soft the transition between interior and exterior is. Values must be greater than 0 but no higher than 0.5.

- **`$FleshBorderTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Allows tinting the effect border.

- **`$FleshEffectCenterRadius1`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
This is how the position of point_flesh_effect_targets is communicated to the shader. The flesh effect target functionality is applied at the specified world location using the specified radius.

- **`$FleshEffectCenterRadius2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
This is how the position of point_flesh_effect_targets is communicated to the shader. The flesh effect target functionality is applied at the specified world location using the specified radius.

- **`$FleshEffectCenterRadius3`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
This is how the position of point_flesh_effect_targets is communicated to the shader. The flesh effect target functionality is applied at the specified world location using the specified radius.

- **`$FLESHEFFECTCENTERRADIUS4`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
This is how the position of point_flesh_effect_targets is communicated to the shader. The flesh effect target functionality is applied at the specified world location using the specified radius.

- **`$FleshGlobalOpacity`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Opacity of the entire flesh effect. Essentially a $alpha for the entire effect. Note: Range 0 to 1.

- **`$FleshGlobalBrightness`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Changes the strength or brightness of the cubemap reflection (if $fleshcubeTexture is specified).

- **`$FleshScrollSpeed`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Determines how fast the $fleshinteriornoiseTexture should scroll.

- **`$CloakPassEnabled`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables cloak render in a second pass

- **`$CloakFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Range: 0.00 = fully visible, 1.00 = fully invisible.

- **`$CloakColorTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Colors the refraction effect.

- **`$RefractAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How strong the refraction effect should be when the Material is partially cloaked.

- **`$SheenPassEnabled`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Weapon Sheen Pass.

- **`$SheenMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Texture for the Sheen Effect ( Expects a Cubemap )

- **`$SheenMapMask`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Mask Texture for the $SheenMap. Red affects Opacity.

- **`$SheenMapMaskFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $SheenMapMask

- **`$SheenMapTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tint for $SheenMap

- **`$SheenMapMaskOffsetX`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
X Offset of the $SheenMapMask, relative to Position Coordinate in Model Space.

- **`$SheenMapMaskOffsetY`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Y Offset of the $SheenMapMask, relative to Position Coordinate in Model Space.

- **`$SheenMapMaskScaleX`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
X Scale for the $SheenMapMask.

- **`$SheenMapMaskScaleY`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Y Scale for the $SheenMapMask.

- **`$SheenMapMaskDirection`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Direction in which the $SheenMapMask should move.  
0 = ZY  
1 = ZX  
2 = YX

- **`$SheenIndex`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Not Functional.

- **`$MeshOutline_Enable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables an Unlit Mesh Outline.

- **`$MeshOutline_Enable_Fog`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Allow the Outline to be affected by Fog.

- **`$MeshOutline_Enable_Cutoff`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Cutoff of the Outline at $MeshOutline_CutoffHeight.  
This is better for Static Props..

- **`$MeshOutline_Distance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The Size of the Outline. ( Offset from the Original Surface )

- **`$MeshOutline_CutoffHeight`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Anything below this Value will not be rendered when $MeshOutline_Enable_Cutoff is set.

- **`$MeshOutline_Color`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Color of the Outline.

- **`$MeshOutline_EnableAlphaWrites`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables DepthToDestAlpha for the Outline, makes it so Particles can blend with it.

- **`$MeshOutline_Additive`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Renders the Outline additively instead of opaque.

- **`$MeshOutline_EnableDepthWrites`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Allow DepthWrites. The Outline will occlude all Geometry rendered behind it.

- **`$MeshOutline_DepthBias`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Biases Depth Values away from the Camera. Causing the main Geometry to not be occluded by it's own Outline.

- **`$MeshOutline_CullPower`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
NdotL^CullPower. Bright Pixels will get discarded.

- **`$MeshOutline_CullFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
When NdotL is greated or equal to this Value, the Outline will get Culled.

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

- **`$DesaturateWithBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
If used, the $BaseTexture's Alpha Channel will be used as a Mask to desaturate the $BaseTexture's Color. 1.0 will result in 0% Saturation.

- **`$BlendTintByBaseAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use the BaseTextures Alpha Channel to blend in Tint Parameters.

- **`$BlendTintColorOverBase`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Blend between Tint acting as a Multiplier versus a Replacement, requires $BlendTintByBaseAlpha.

- **`$DistanceAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(FALLBACK) This Parameter will cause the Shader to fallback to LUX_DistanceAlpha_Model.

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

- **`$UsesBumpMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(INTERNAL PARAMETER) keeps track of whether or not $BumpMap is VMT Defined or not.

- **`$ShinyBlood`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(INTERNAL PARAMETER) Disables Phong to unbreak some L4D1 Materials.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

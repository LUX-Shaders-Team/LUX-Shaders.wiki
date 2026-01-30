## Shader -> LUX_Infected  
**Description:**  
A Recreation of Left 4 Dead 2's Infected Shader.  

**Supported Geometry:**  
Models. ( Static Props, Dynamic Props )  

**Usage:**   
Use with existing Left 4 Dead 2 Models, or create new ones using publicly available guides.  

**Limitations:**  
Due to missing Model Instancing, Materials with identical Names will share the same randomly selected Variation.  

**Performance:**  
Pretty cheap but *could* get expensive when many many pile models are used in the same Scene.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
Sources used to create this Shader:  
VDC Infected Shader Page - Documents the Randomisation Mechanic:  
https://developer.valvesoftware.com/wiki/Infected_(shader)  
Bronwen Grimes, Valve Presentation - Shines some light on Pixel Shader Mathematics:  
https://steamcdn-a.akamaihd.net/apps/valve/2010/GDC10_ShaderTechniquesL4D2.pdf  
Alex Vlachos, Valve Presentation - Includes Ellipsoid Culling Code:  
https://alex.vlachos.com/graphics/Vlachos-GDC10-Left4Dead2Wounds.pdf  
MrFunreal's Guide - The best Documentation for how Infected Shader Textures work:  
https://steamcommunity.com/sharedfiles/filedetails/?id=1567031703  
Zappy's Source Filmmaker Guide - Default Values for Shader Parameters  
https://steamcommunity.com/sharedfiles/filedetails/?id=2162570606  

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

- **`$StaticProp`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables HW Skinning, nothing else, at the Moment

- **`$DebugEllipsoids`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Enables Debug Viewing for Ellipsoid Culling. ( Disables culling and tints 'culled areas' ).  
1 = Show Factor.  
2 = Show Vertex Culling Factor.  


- **`$EllipsoidCenter`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Center of the Ellipsoid ( Ellipsoid Origin ).

- **`$EllipsoidUp`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Up Vector for the Ellipsoid. Should be 

- **`$EllipsoidLookAt`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Position that the Ellipsoid ends on ( Apoapsis of the Equator )

- **`$EllipsoidScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
3D Scale of the Ellipsoid. ( Determines Size )

- **`$EllipsoidCenter2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
See first Ellipsoid Parameters.

- **`$EllipsoidUp2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
See first Ellipsoid Parameters.

- **`$EllipsoidLookAt2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
See first Ellipsoid Parameters.

- **`$EllipsoidScale2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
See first Ellipsoid Parameters.

- **`$Wounded`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Ellipsoid Wound Culling.

- **`$WoundCutOutTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[Greyscale] Factor for Wound Culling. Bright Values will be culled.  
$CutOutTextureBias can be used to influence when the culling takes Place.

- **`$CutOutTextureBias`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Leveling Operation, determines when to cull Pixels from $WoundCutOutTexture

- **`$CutOutDecalFalloff`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Unknown Purpose. Does Nothing.

- **`$CutOutDecalMappingScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Scale for the CutOutTexture.

- **`$WoundComboTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Set to 1 when $WoundCutOutTexture contains Bullet and Slash Wound Types.  
This allows $EllipsoidWoundType and Ellipsoid2WoundType to be used to determine which Type of Wound to apply.

- **`$EllipsoidWoundType`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
0 = Bullet Wound, 1 = Slash Wound.

- **`$Ellipsoid2WoundType`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
0 = Bullet Wound, 1 = Slash Wound.

- **`$GradientTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Two-Dimensional Color Palette for Skin and Cloth Color.  
Upper half contains Skin Color, lower half contains Cloth Color.  
This Texture cannot be higher than 16 Pixels.

- **`$BloodColor`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Color of the Blood. Please, have some self-restraint; Do not use white Blood.

- **`$BloodSpecBoost`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
$PhongBoost for Blood.

- **`$BloodMaskRange`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec2 | Float]  
Min and Max for Blood Smoothstep.

- **`$Burning`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Burning Texture.

- **`$BurnDetailTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Textur to apply over the Model when burning. Works like DetailBlendMode 5 on other Shaders.

- **`$BurnStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How much Burn to apply. Lower Values mean less Burning.

- **`$BurnDetailTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $BurnDetailTexture.

- **`$EyeGlow`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Causes lower half of the Red Channel in the $BaseTexture to be used for Retroreflectivity.

- **`$EyeGlowColor`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
$EyeGlow Tint.

- **`$EyeGlowFlashlightBoost`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amplifies $EyeGlow for projected Textures. ( Flashlight is a projected Texture )

- **`$DefaultPhongExponent`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
$PhongExponent for unmasked Parts.

- **`$SkinPhongExponent`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
$PhongExponent for Skin. ( Blue Channel )

- **`$BloodPhongExponent`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
$PhongExponent for Blood. ( Green Channel )

- **`$DetailPhongExponent`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
$PhongExponent for $Detail.

- **`$SheetIndex`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Debugging Parameter - Forces a specific Index for the $BaseTexture.

- **`$ColorTintGradient`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Debugging Parameter - Forces a specific horizontal Gradient-Slice for Color ( lower Gradient Texture ) to be used.

- **`$SkinTintGradient`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Debugging Parameter - Forces a specific horizontal Gradient-Slice for Skin ( upper Gradient Texture ) to be used.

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

- **`$Random1`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
(INTERNAL PARAMETER) Used to store current Randomisation

- **`$Random2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
(INTERNAL PARAMETER) Used to store current Randomisation

- **`$Random3`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
(INTERNAL PARAMETER) Used to store current Randomisation

- **`$Random4`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
(INTERNAL PARAMETER) Used to store current Randomisation

- **`$UsesBumpMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(INTERNAL PARAMETER) keeps track of whether or not $BumpMap is VMT Defined or not.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

## Shader -> LUX_EyeRefract  
**Description:**  
A Shader that makes 'life-like' Eyes.  

**Supported Geometry:**  
Models.  

**Usage:**   
..  

**Limitations:**  
..  

**Performance:**  
..  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC EyeRefract Shader Page: https://developer.valvesoftware.com/wiki/EyeRefract  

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

- **`$Iris`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Iris Color.  
[A] Cornea Noise on EyeRefract.  
[A] Lerp Factor for $BaseTexture on Eyes.

- **`$IrisFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Iris

- **`$EyeOrigin`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Center of the Eye Ball that this Material controls.  
 Probably set automatically!

- **`$IrisU`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
WorldSpace-Position TexCoord U Matrix

- **`$IrisV`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
WorldSpace-Position TexCoord V Matrix

- **`$Dilation`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How far Pupils are dilated.  
0 = None.  
1 = Fully dilated  


- **`$Intro`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables an Effect made for the Half-Life 2 Episode 1 Intro.

- **`$EntityOrigin`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Requires $Intro. Should be the Center of the Model in World Space.

- **`$WarpParam`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Intended to use CurTime.

- **`$Glossiness`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Brightness Factor for $EnvMap. Works exactly the same as $EnvMapTint on other Shaders.

- **`$RayTraceSphere`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Used for Eye Balls that are NOT spherical. Reduces Artifacts on Pixels outside the actual Sphere made from $EyeBallRadius.

- **`$SphereTexKillCombo`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Requires $RayTraceSphere, causes Pixels outside the Sphere to be discarded.

- **`$ParallaxStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Modulation Factor for the Parallax Effect on the Iris. Should be >= 0

- **`$CorneaTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Normal Map.  
[A] 'Highlight Mask' ( Intensity Factor for Lighting ).

- **`$CorneaBumpStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Strength Factor for the Normal Map contained in $CorneaTexture. Should be >= 0

- **`$AmbientOcclTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[Grey or RGB] Ambient Occlusion Factor ( Only for **Diffuse** Lighting, Specular Lighting is unaffected by this Texture! )

- **`$AmbientOcclColor`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
The Color that occluded Areas in the $AmbientOcclTexture will have.

- **`$EyeBallRadius`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The desired Radius of the EyeBall Sphere, as measured from $EyeOrigin.

- **`$LightWarpTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Tints texels depending on their brightness (See VDC for more Information).  
[A] Unused.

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

- **`$CloakPassEnabled`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables cloak render in a second pass

- **`$CloakFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Range: 0.00 = fully visible, 1.00 = fully invisible.

- **`$CloakColorTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Colors the refraction effect.

- **`$RefractAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How strong the refraction effect should be when the Material is partially cloaked.

- **`$Iris`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Iris Color.  
[A] Cornea Noise.

- **`$IrisFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Iris

- **`$EyeOrigin`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Center of the Eye Ball that this Material controls.  
 Probably set automatically!

- **`$IrisU`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
WorldSpace-Position TexCoord U Matrix

- **`$IrisV`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
WorldSpace-Position TexCoord V Matrix

- **`$Dilation`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How far Pupils are dilated.  
0 = None.  
1 = Fully dilated  


- **`$Intro`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables an Effect made for the Half-Life 2 Episode 1 Intro.

- **`$EntityOrigin`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Requires $Intro. Should be the Center of the Model in World Space.

- **`$WarpParam`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Intended to use CurTime.

**Internal Parameters:**  
- **`$Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used for things like $BaseAlphaEnvMapMask, $HalfLambert. etc.

- **`$Flags_Defined`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag is defined, used for IS_FLAG_DEFINED, which is different from IS_FLAG_SET.

- **`$Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used by the Shader to indicate certain requirements, like Bumped Lightmaps or Tangent Data.

- **`$Flags_Defined2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag2 is defined, used for IS_FLAG_DEFINED2, which is different from IS_FLAG_SET2.

- **`$BumpMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(INTERNAL PARAMETER) This Parameter is not used on this Shader, it's just here for some wizardry Reasons.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

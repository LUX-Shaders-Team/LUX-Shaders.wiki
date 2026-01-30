## Shader -> LUX_Modulate  
**Description:**  
A Shader that modulates Areas behind it.  

**Supported Geometry:**  
Brushes, Models and Displacements.  

**Usage:**   
By Default only $BaseTexture is used but the Shader has support for Vertex Lighting and Model Lightmaps.  
By using $Mod2X the Shader can also brighten Areas instead of just darkening them.  
The Alpha Channel of the BaseTexture masks the Effect.  

**Limitations:**  
Cannot do Per-Pixel Lighting. Only Per-Texel and Per-Vertex.  
Output of the Shader used for Modulation is in Gamma Space. This might alter Lighting a little bit..  

**Performance:**  
Decently fast.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC Modulate Shader Page: https://developer.valvesoftware.com/wiki/Modulate  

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

- **`$CloakPassEnabled`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables cloak render in a second pass

- **`$CloakFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Range: 0.00 = fully visible, 1.00 = fully invisible.

- **`$CloakColorTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Colors the refraction effect.

- **`$RefractAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How strong the refraction effect should be when the Material is partially cloaked.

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

- **`$Lightmap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB or RGBA] Lightmap Texture. Manually specifying might not work, handled by the Engine in MP Branches.

- **`$EnableVertexLighting`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Vertex Lighting on the BaseTexture.

- **`$WriteZ`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Depth Writes.

- **`$Mod2X`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Output is treated as 0..2 Range. So Values below 0.5f will darken and above 0.5f will brighten the Background.

**Internal Parameters:**  
- **`$Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used for things like $BaseAlphaEnvMapMask, $HalfLambert. etc.

- **`$Flags_Defined`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag is defined, used for IS_FLAG_DEFINED, which is different from IS_FLAG_SET.

- **`$Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used by the Shader to indicate certain requirements, like Bumped Lightmaps or Tangent Data.

- **`$Flags_Defined2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag2 is defined, used for IS_FLAG_DEFINED2, which is different from IS_FLAG_SET2.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

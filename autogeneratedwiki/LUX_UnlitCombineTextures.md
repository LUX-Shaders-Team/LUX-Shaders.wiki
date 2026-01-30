## Shader -> LUX_UnlitCombineTextures  
**Description:**  
Unlit Shader for multiplying independently transformed Textures together.  
VDC: https://developer.valvesoftware.com/wiki/Category:Shaders  
  

**Supported Geometry:**  
Brushes, Displacements, Overlays, Models. Pretty much all Geometry Types.  
  

**Usage:**   
Two or more Textures must be defined in the VMT. $BaseTexture and $Texture1 to $Texture14.  

**Limitations:**  
This Shader doesn't really support much else, it's a very simple Shader.  
The most complicated Feature here is probably Translucency, since it can combine many Textures together through multiplication  

**Performance:**  
Very very cheap.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  
  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
  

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

- **`$Texture2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture3`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture4`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture5`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture6`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture7`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture8`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture9`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture10`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture11`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture12`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Texture13`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Defines an Albedo Texture.

- **`$Frame2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture2

- **`$Frame3`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture3

- **`$Frame4`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture4

- **`$Frame5`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture5

- **`$Frame6`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture6

- **`$Frame7`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture7

- **`$Frame8`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture8

- **`$Frame9`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture9

- **`$Frame10`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture10

- **`$Frame11`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture11

- **`$Frame12`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture12

- **`$Frame13`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $Texture13

- **`$Texture2Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture2. Must include all Values!

- **`$Texture3Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture3. Must include all Values!

- **`$Texture4Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture4. Must include all Values!

- **`$Texture5Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture5. Must include all Values!

- **`$Texture6Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture6. Must include all Values!

- **`$Texture7Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture7. Must include all Values!

- **`$Texture8Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture8. Must include all Values!

- **`$Texture9Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture9. Must include all Values!

- **`$Texture10Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture10. Must include all Values!

- **`$Texture11Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture11. Must include all Values!

- **`$Texture12Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture12. Must include all Values!

- **`$Texture13Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transforms $Texture13. Must include all Values!

- **`$LinearWrite`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables SRGB Conversions of Shader Results.

- **`$CloakPassEnabled`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables cloak render in a second pass

- **`$CloakFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Range: 0.00 = fully visible, 1.00 = fully invisible.

- **`$CloakColorTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Colors the refraction effect.

- **`$RefractAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How strong the refraction effect should be when the Material is partially cloaked.

**Internal Parameters:**  
- **`$Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used for things like $BaseAlphaEnvMapMask, $HalfLambert. etc.

- **`$Flags_Defined`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag is defined, used for IS_FLAG_DEFINED, which is different from IS_FLAG_SET.

- **`$Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used by the Shader to indicate certain requirements, like Bumped Lightmaps or Tangent Data.

- **`$Flags_Defined2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag2 is defined, used for IS_FLAG_DEFINED2, which is different from IS_FLAG_SET2.

- **`$TextureCount`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) How many textures are actually used by the shader.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

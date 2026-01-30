## Shader -> LUX_Screenspace_General  
**Description:**  
A shader used for loading custom Screenspace Shaders.  
VDC: https://developer.valvesoftware.com/wiki/Category:Shaders  
  

**Supported Geometry:**  
Intended for Screenspace Materials.  

**Usage:**   
Make a Shader and call the .vcs file inside the Material using the "$PixShader" Parameter.  

**Limitations:**  
NOT intended for other Geometry!! Use LUX_Custom instead!  

**Performance:**  
Variable.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC Screenspace_General Shader Page : https://developer.valvesoftware.com/wiki/Screenspace_General  

**D3D Information:**  
VS should always be SM3.0, but the PS could be either SM2.0 or SM3.0 depending on what is used as the $PixShader.  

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

- **`$PixShader`** &nbsp;&nbsp;&nbsp;&nbsp;[String]  
Set a specific Pixel Shader .vcs File, do not insert the Filetype.

- **`$Disable_Color_Writes`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stops the Shader from writing Color Data.

- **`$LinearRead_BaseTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables sRGB Conversions for s0.

- **`$LinearRead_Texture1`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables sRGB Conversions for s1.

- **`$LinearRead_Texture2`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables sRGB Conversions for s2.

- **`$LinearRead_Texture3`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables sRGB Conversions for s3.

- **`$LinearWrite`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Setting this disables Gamma Conversions.

- **`$C0_X`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c0's x Component.

- **`$C0_Y`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c0's y Component.

- **`$C0_Z`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c0's z Component.

- **`$C0_W`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c0's w Component.

- **`$C1_X`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c1's x Component.

- **`$C1_Y`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c1's y Component.

- **`$C1_Z`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c1's z Component.

- **`$C1_W`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c1's w Component.

- **`$C2_X`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c2's x Component.

- **`$C2_Y`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c2's y Component.

- **`$C2_Z`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c2's z Component.

- **`$C2_W`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c2's w Component.

- **`$C3_X`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c3's x Component.

- **`$C3_Y`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c3's y Component.

- **`$C3_Z`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c3's z Component.

- **`$C3_W`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Sets PixelShader Constant c3's w Component.

- **`$Texture1`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture that will be on s1.

- **`$Texture2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture that will be on s2.

- **`$Texture3`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture that will be on s3.

- **`$Alpha_Blend`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether or not to use Alpha Blending ( $Translucent but different Name ).

- **`$X360AppChooser`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Ancient Parameter only kept for backwards compatibility.  
Enables Vertex Colors and MVP Matrix.

- **`$CopyAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables Blending Modes so Src Alpha reaches Dest Alpha. ( allows Alpha Output )

- **`$Alpha_Blend_Color_Overlay`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  


**Internal Parameters:**  
- **`$Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used for things like $BaseAlphaEnvMapMask, $HalfLambert. etc.

- **`$Flags_Defined`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag is defined, used for IS_FLAG_DEFINED, which is different from IS_FLAG_SET.

- **`$Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used by the Shader to indicate certain requirements, like Bumped Lightmaps or Tangent Data.

- **`$Flags_Defined2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag2 is defined, used for IS_FLAG_DEFINED2, which is different from IS_FLAG_SET2.

- **`$PixelShaderName`** &nbsp;&nbsp;&nbsp;&nbsp;[String]  
(INTERNAL PARAMETER), dont use, carries the real Name used by the Shader.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

## Shader -> LUX_Sky_Equirectangular  
**Description:**  
A Sky Shader with support for so called HDRI Textures.  

**Supported Geometry:**  
Can be applied via Map Properties, Brushes and Models.  
Although a bit unconventional, may be used on animated Models as well.  

**Usage:**   
$BaseTexture for simple Equirectangular Projection.  
Textures cut in half to reduce Filesize may use $HalfHDRI.If there is a Resolution Limit to the VTFs, $SkyTextureX1Y1 etc can be used to use cut up versions of a larger Texture.  
If the Equirectangular Projection appears flipped, use $FlipX.  
The sRGBness of the Textures and Write Output can be modified using $WriteSRGB and $TextureSRGB.  
For proper Depthtesting use $NoIgnoreZ.  
The Texture(s) may be tinted with $HDRITint.  

**Limitations:**  
Does not support compressed HDR Formats like RGBM or RGBE.  
Assuming a maximum VTF Resolution of 4k, the theoratical limit of this Shader is 16384x8192.  

**Performance:**  
Fast.  

**Fallbacks:**  
A DXLevel below 90 will cause a Fallback to the Wireframe Shader.  

**See Also:**  
Valve Developer Community: https://developer.valvesoftware.com/wiki/Category:Shaders  
VDC Sky Shader Page: https://developer.valvesoftware.com/wiki/Sky_(Source_1_shader)  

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

- **`$SkyTextureX1Y1`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
The entire Equirectangular Projection Texture or part of it.

- **`$SkyTextureX2Y1`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Part of an Equirectangular Projection Texture ( HDRI )

- **`$SkyTextureX3Y1`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Part of an Equirectangular Projection Texture ( HDRI )

- **`$SkyTextureX4Y1`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Part of an Equirectangular Projection Texture ( HDRI )

- **`$SkyTextureX1Y2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Part of an Equirectangular Projection Texture ( HDRI )

- **`$SkyTextureX2Y2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Part of an Equirectangular Projection Texture ( HDRI )

- **`$SkyTextureX3Y2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Part of an Equirectangular Projection Texture ( HDRI )

- **`$SkyTextureX4Y2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Part of an Equirectangular Projection Texture ( HDRI )

- **`$HalfHDRI`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Cuts the Projcetion's in Half, useful for reducing Filesize by removing the lower half of the Projection.  


- **`$Stretch`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
When using Half-HDRI's: Stretches the bottom end of the HDRI's across the missing lower half ( Similar to Clamp Flags on a regular Sky Shader )

- **`$HDR`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Set to 1 if your Texture(s) are HDR and need to be multiplied by 16.0f.

- **`$WritesRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Determines how Shader Output is being used. If set to 1 it will convert from Linear to sRGB.

- **`$TexturesRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Load Textures as sRGB.

- **`$Rotation`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Rotation in degrees.

- **`$HDRITint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Multiplied with the HDR Factor, it changes the Color of your HDRI's.

- **`$FlipX`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Flips the X Axis, if for some reason some the HDRI is flipped.

- **`$NoIgnoreZ`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Originally intended for building Cubemaps. Removes NoFog and IgnoreZ Rules.

- **`$AllowFog`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Fogging Behaviours.

**Internal Parameters:**  
- **`$Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used for things like $BaseAlphaEnvMapMask, $HalfLambert. etc.

- **`$Flags_Defined`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag is defined, used for IS_FLAG_DEFINED, which is different from IS_FLAG_SET.

- **`$Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Used by the Shader to indicate certain requirements, like Bumped Lightmaps or Tangent Data.

- **`$Flags_Defined2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER) Stores whether a Flag2 is defined, used for IS_FLAG_DEFINED2, which is different from IS_FLAG_SET2.

- **`$Mode`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(INTERNAL PARAMETER), don't use.

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).


---  

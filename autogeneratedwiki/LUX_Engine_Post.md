## Shader -> LUX_Engine_Post  
**Description:**  
Post-Process Shader that handles Effects like Color Correction, Bloom, Desaturation, etc.  

**Supported Geometry:**  
Screenspace.  

**Usage:**   
Only used Internally.  

**Limitations:**  
None known.  

**Performance:**  
~Ok.  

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

- **`$FBTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Full Framebuffer Texture without Post-Processing applied. ( Source Texture for this Shader )

- **`$VomitEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Vomit Overlay Effect. ( Also used for some Paint Effect apparently )

- **`$ScreenEffectTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RG] TexCoord Refraction Offsets  
[B] Mask

- **`$VomitColor1`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Lower End Color for the Vomit Effect.

- **`$VomitColor2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Upper End Color for the Vomit Effect

- **`$VomitRefractScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Strength of the [rg] Refraction Offset

- **`$AllowLocalContrast`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Local Contrast Effect. Default 1

- **`$LocalContrastEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Local Contrast Effect. Default 0

- **`$LocalContrastScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Intensity of the Contrast Effect.

- **`$LocalContrastVignetteStart`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Vignette Starting Point relative to Screen Center ( 0..1 )

- **`$LocalContrastVignetteEnd`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Vignette End Point relative to Screen Center ( 0..1 ).

- **`$LocalContrastEdgeScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Local Contrast Midtone Mask.

- **`$BlurredVignetteEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables blurred Vignette. Requires $LocalContrastEnable.

- **`$BlurredVignetteScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Blurred Vignette Strength for LocalContrast.

- **`$DepthBlurEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Inexpensive Depth-of-Field Substitute.

- **`$ScreenBlurStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Minimum Blur Factor for DepthBlur

- **`$DepthBlurFocalDistance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Distance in Dest-Alpha Space for the Focal Plane.

- **`$DepthBlurStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Strength of the Depth-Blur Effect.

- **`$BloomEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Bloom

- **`$BloomAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How much Bloom should be applied.

- **`$FadeColor`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
ViewFade Color. ( Used with $Fade ). Not the same as Fade to Black! .w controls Fade Amount!

- **`$Fade`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
ViewFade Type.  
0 = Off  
1 = Lerp  
2 = Modulate

- **`$ToolMode`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Makes the Shader use $ToolTime instead of ShaderAPI Time. That's all.

- **`$ToolColorCorrection`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Causes Color Correction Weights to be overriden with Parameters.

- **`$Weight_Default`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
ToolMode Color Correction Default Weight.

- **`$Weight0`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
ToolMode Color Correction Weight0.

- **`$Weight1`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
ToolMode Color Correction Weight1.

- **`$Weight2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
ToolMode Color Correction Weight2.

- **`$Weight3`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
ToolMode Color Correction Weight3.

- **`$Num_LookUps`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Amount of Lookups to make for Color Correction.-Maximum you can have is 3.

- **`$ToolTime`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Time Variable used for Noise when $ToolMode is 1.

- **`$DesaturateEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Desaturation of the FrameBuffer.

- **`$Desaturation`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Desaturation Factor ( 0..1 )

- **`$AllowVignette`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Vignette Texture ($Internal_VignetteTexture). Default 1

- **`$VignetteEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Vignette Texture ($Internal_VignetteTexture). Default 0

- **`$Internal_VignetteTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Defaults to dev/vignette  
**NOT** an internal Parameter. ( The Name is wrong! )  


- **`$AllowNoise`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Filmnoise Effect. Default 1

- **`$NoiseEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables the Filmnoise Effect. Default 0

- **`$NoiseScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Noise Scale

- **`$NoiseTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[R] Nothing?  
[G] Noise.

- **`$FadeToBlackScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Fade Strength. ( 0..1 )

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

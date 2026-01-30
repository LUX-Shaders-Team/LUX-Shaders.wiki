## Shader -> LUX_Spritecard  
**Description:**  
[Supported: Particles] -> A Shader used for sprite cards that are used with Source's particle system.  
VDC: https://developer.valvesoftware.com/wiki/Category:Shaders  
  

**Supported Geometry:**  
No Info.  

**Usage:**   
No Info.  

**Limitations:**  
No Info.  

**Performance:**  
No Info.  

**Fallbacks:**  
No Info.  

**See Also:**  
No Info.  

**D3D Information:**  
No Info.  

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

- **`$DepthBlend`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Fade at Intersection with Geometry.

- **`$DepthBlendScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amplify or reduce DepthBlend fading. Lower Values cause more abrupt Transitions.

- **`$Orientation`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
0 = Always face Camera.  
1 = Rotate around Z-Axis.  
2 = Parallel to Ground.

- **`$AddBaseTexture2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amount to blend second Texture into Frame by.

- **`$OverbrightFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Overbright factor for Texture. For HDR effects.

- **`$DualSequence`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Blend two separate animated Sequences.

- **`$Sequence_Blend_Mode`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Defines the blend mode between the images un dual sequence particles. Modes: (0 = avg, 1 = alpha from first, rgb from 2nd, 2 = first over second).

- **`$MaxLumFrameBlend1`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Instead of blending between Animationframes for the 1st Sequence, select Pixels based upon max. Luminance.

- **`$MaxLumFrameBlend2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Instead of blending between Animationframes for the 2nd Sequence, select Pixels based upon max. Luminance.

- **`$RampTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] If specified, the Red Values of the Image is used to Index this Ramp, to produce the Output Color.  
[A] Unused.

- **`$ZoomAnimateSeq2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amount of gradual Zoom between Frames, on the Second sequence. 2.0 will *double* the Size of a Frame over its Lifetime.

- **`$ExtractGreenAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use Factors to blend Green/Alpha Channels.

- **`$AddOverBlend`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables 'Over Operator' Blending also referred to as 'Standard Transparency', Does Result.rgb + (1.0 - Result.a) * Background

- **`$AddSelf`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amount of BaseTexture to additively blend in.

- **`$BlendFrames`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether or not to smoothly blend between animated Frames.

- **`$MinSize`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Minimum fractional Screensize of the Particle.

- **`$StartFadeSize`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Fractional Screensize to start fading the Particle out.

- **`$EndFadeSize`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Fractional Screensize to finish fading the Particle out.

- **`$MaxSize`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Maximum fractional Screensize of the Particle.

- **`$SplineType`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
0 = Not using Splines,  1 = Catmull-Rom.

- **`$MaxDistance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Maximum Distance the Particle will draw at.

- **`$FarFadeInterval`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Interval over which to fade out far away Particles.

- **`$Opaque`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether or not we should disable Transparency for good.

- **`$InverseDepthBlend`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Flip DepthBlend so that Particles appear when they are NEAR Geometry instead of disappearing.

- **`$Mod2X`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Modulates the Background. Colors above Grey will brighten the Background, below they will darken them.

- **`$AlphaFuncValue`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Overrides the default AlphaFunc Value for AlphaTesting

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

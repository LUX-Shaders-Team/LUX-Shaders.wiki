## Shader -> LUX_Custom  
**Description:**  
A Shader of the LUX Project  

**Supported Geometry:**  
Brushes, Overlays, Models, MeshBuilder Meshes, Particles, and more.  

**Usage:**   
Expand upon the Template .fxc Files from the LUX Project and use the compiled .vcs in a VMT File.  

**Limitations:**  
Limited Set of Features. Supports stock Lighting Methods for Models and Brushes, including Model Lightmaps.  

**Performance:**  
Variable, depends on the Shaders used.  

**Fallbacks:**  
No Fallbacks.  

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

- **`$Shader_VS`** &nbsp;&nbsp;&nbsp;&nbsp;[String]  
The Vertex Shader .vcs Filename for regular Geometry.

- **`$Shader_ProjTex_VS`** &nbsp;&nbsp;&nbsp;&nbsp;[String]  
The Vertex Shader .vcs Filename for additive projected Textures.

- **`$Shader_PS`** &nbsp;&nbsp;&nbsp;&nbsp;[String]  
The Pixel Shader .vcs Filename for regular Geometry.

- **`$Shader_ProjTex_PS`** &nbsp;&nbsp;&nbsp;&nbsp;[String]  
The Pixel Shader .vcs Filename for additive projected Textures.

- **`$BumpMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] BumpMap. Uses special Loading Function. bound to s1, overrides $Texture1

- **`$BumpMap2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] BumpMap. Uses special Loading Function. bound to s2, overrides $Texture2

- **`$Texture1`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 1. Using $BumpMap overrides this Texture.

- **`$Texture2`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 2. Using $BumpMap2 overrides this Texture.

- **`$Texture3`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 3.

- **`$Texture4`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 4.

- **`$Texture5`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 5.

- **`$Texture6`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 6.

- **`$Texture7`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 7.

- **`$Texture8`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 8.

- **`$Texture9`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 9.

- **`$Texture10`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 10.

- **`$Texture11`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 11.

- **`$Texture12`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGBA] Texture bound to Sampler 12.

- **`$Lightmap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Model Lightmaps. For Custom Lightmaps use Lightmap_Custom. Bound to Sampler 13.

- **`$Lightmap_Custom`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
For Custom $Lightmap's. Bound to Sampler 13. Use this over $Lightmap for Custom Lightmaps

- **`$EnvMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
Set the Cubemap for the Material. Bound to Sampler 14

- **`$BaseTexture_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $BaseTexture is sRGB or Linear

- **`$Texture1_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture1 is sRGB or Linear

- **`$Texture2_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture2 is sRGB or Linear

- **`$Texture3_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture3 is sRGB or Linear

- **`$Texture4_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture4 is sRGB or Linear

- **`$Texture5_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture5 is sRGB or Linear

- **`$Texture6_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture6 is sRGB or Linear

- **`$Texture7_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture7 is sRGB or Linear

- **`$Texture8_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture8 is sRGB or Linear

- **`$Texture9_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture9 is sRGB or Linear

- **`$Texture10_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture10 is sRGB or Linear

- **`$Texture11_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture11 is sRGB or Linear

- **`$Texture12_sRGB`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether $Texture12 is sRGB or Linear

- **`$Texture1_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture1

- **`$Texture2_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture2

- **`$Texture3_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture3

- **`$Texture4_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture4

- **`$Texture5_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture5

- **`$Texture6_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture6

- **`$Texture7_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture7

- **`$Texture8_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture8

- **`$Texture9_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture9

- **`$Texture10_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture10

- **`$Texture11_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture11

- **`$Texture12_Frame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $Texture12

- **`$EnvMapFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Var for $EnvMap

- **`$vsreg_c15`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c15

- **`$vsreg_c48`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c48

- **`$vsreg_c49`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c49

- **`$vsreg_c50`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c50

- **`$vsreg_c51`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c51

- **`$vsreg_c52`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c52

- **`$vsreg_c53`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c53

- **`$vsreg_c54`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c54

- **`$vsreg_c55`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c55

- **`$vsreg_c56`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c56

- **`$vsreg_c57`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c57

- **`$Texture_Transform0`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transform Parameter 0, set to c223 and c224

- **`$Texture_Transform1`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transform Parameter 1, set to c225 and c226

- **`$Texture_Transform2`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transform Parameter 2, set to c227 and c228

- **`$Texture_Transform3`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Transform Parameter 3, set to c229 and c230

- **`$psreg_c0`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c0

- **`$psreg_c1`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c1

- **`$psreg_c2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c2, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c3`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c3, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c4`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c4, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c5`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c5, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c6`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c6, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c7`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c7, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c8`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c8, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c9`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c9, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c10`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c10, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c11`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c11, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c12`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c12, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c13`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c13, only when not using $Shader_Matrices and $Shader_Particle

- **`$psreg_c14`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c14, only when not using $Shader_WorldLightData

- **`$psreg_c15`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c15, only when not using $Shader_WorldLightData

- **`$psreg_c16`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c16, only when not using $Shader_WorldLightData and PCC

- **`$psreg_c17`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c17, only when not using $Shader_WorldLightData and PCC

- **`$psreg_c18`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c18, only when not using $Shader_WorldLightData and PCC

- **`$psreg_c19`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c19, only when not using $Shader_WorldLightData and PCC

- **`$psreg_c32`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c32

- **`$psreg_c33`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c33

- **`$psreg_c34`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c34

- **`$psreg_c35`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c35

- **`$psreg_c36`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c36

- **`$psreg_c37`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c37

- **`$psreg_c38`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c38

- **`$psreg_c39`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c39

- **`$psreg_c40`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c40

- **`$psreg_c41`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c41

- **`$psreg_c42`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c42

- **`$psreg_c43`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c43

- **`$psreg_c44`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c44

- **`$psreg_c45`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c45

- **`$psreg_c46`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c46

- **`$psreg_c47`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c47

- **`$psreg_c48`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c48

- **`$psreg_c49`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c49

- **`$psreg_c50`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c50

- **`$psreg_c51`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c51

- **`$psreg_c52`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c52

- **`$psreg_c53`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c53

- **`$psreg_c54`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c54

- **`$psreg_c55`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c55

- **`$psreg_c56`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c56

- **`$psreg_c57`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c57

- **`$psreg_c58`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c58

- **`$psreg_c59`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c59

- **`$psreg_c60`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c60

- **`$psreg_c61`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c61

- **`$psreg_c62`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c62

- **`$psreg_c63`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
[x y z w] for c63

- **`$psreg_b0`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b0

- **`$psreg_b1`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b1

- **`$psreg_b2`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b2

- **`$psreg_b3`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b3

- **`$psreg_b4`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b4

- **`$psreg_b5`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b5

- **`$psreg_b6`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b6

- **`$psreg_b7`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b7

- **`$psreg_b8`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b8

- **`$psreg_b9`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b9

- **`$psreg_b10`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b10

- **`$psreg_b11`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
false/true for b11

- **`$Shader_WorldLightData`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables LightData for Models. c14 to c19. Only when not in the ProjTex Pass!

- **`$Shader_AmbientData`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Ambient Cubes for Models. c20 to c25. Only when not in the ProjTex Pass!

- **`$Shader_EyePos`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables EyePos. c27.

- **`$Shader_FogData`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables FogData. c28.

- **`$Shader_Matrices`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Matrices, replaces c2 to c13 with Model, View and Proj Matrices (4x4). Sets VS c223 to View and VS c227 to Proj Matrix.

- **`$Shader_FogMode`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
FogMode Override.  
0 = DefaultFog.  
1 = FogToBlack.  
2 = FogToGrey  
3 = FogToWhite  
4 = FogToOOOverbright  
5 = DisableFog

- **`$Shader_FogMode_ProjTex`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
FogMode Override. See $Shader_FogMode for possible modes.

- **`$Shader_Disable_sRGBWrites`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
sRGBWrite means conversion to sRGB. Disabling it means you write as is to the rt, useful for HDR Texture.

- **`$Shader_Disable_DepthWrites`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disable DepthWrites.

- **`$Shader_Disable_AlphaWrites`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
By Default Shaders will write Alpha to the rt, this disables that. AlphaBlending_Enable overwrites this.

- **`$Shader_Disable_DepthTests`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables DepthTesting, this forces the rendered Mesh to always draw in Front of everything else.

- **`$Shader_Disable_ColorWrites`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disables ColorWrites.

- **`$Shader_Normals`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Indicate that the Shader requires Vertex Normals.

- **`$Shader_Tangents`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Indicate that the Shader requires Vertex Tangents.

- **`$Shader_WrinkleWeights`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Set the Vertex Shader Static Combo for WrinkleMapping.

- **`$Shader_UncompressedModel`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Stops the Vertex Format from being marked as being Compressed.

- **`$Shader_ProjTexAllowed`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Internal Parameter. Set to 0 when not defining ProjTex Shaders.

- **`$Shader_Model_SecondTexCoord`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Sets 2 TexCoords for the Vertex Shader Vertex Format. Your Mesh must support this to be able to use it.

- **`$Shader_Particle`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Sets Vertex Format specific to Particles. Without this Custom Particles won't really be possible.

- **`$Shader_Particle_VS_Mode`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Alternative VS Static for a Particle Vertex Shader. Must range between 0 and 5.

- **`$Shader_Particle_PS_Mode`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Alternative PS Static for a Particle Pixel Shader. Must range between 0 and 5.

- **`$Shader_Particle_Spline`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Sets Vertex Format specific to Spline Particles.

- **`$Shader_Particle_SecondSequence`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
overrides Particle TexCoord count for Second Sequence. 'The whole Shebang'

- **`$Shader_Particle_DepthBlend`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Sets Static Combo, Binds RT to s0 and sets DepthFeathering Constant ( c0 )

- **`$Shader_Particle_DepthBlendScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amplify or reduce DepthBlend fading. Lower Values cause more abrupt Transitions.

- **`$Shader_Particle_MaxDistance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Default is 10000, maximum Distance of the Particle.

- **`$Shader_Particle_FarFadeInterval`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Default is 400, fade factor. MaxDistance - This clamped to minimum of 1.0f

- **`$Shader_Particle_MinSize`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Default is 0. Forces a minimum Size in Units.

- **`$Shader_Particle_MaxSize`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Default is 20. Forces a maximum Size in Units.

- **`$Shader_Particle_StartFadeSize`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Default is 10.

- **`$Shader_Particle_EndFadeSize`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Default is 0.

- **`$Shader_Particle_ZoomAnimateSeq2`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Amount of gradual Zoom between Frames, on the Second sequence. 2.0 will *double* the Size of a Frame over its Lifetime.

- **`$Shader_Particle_ExtractGreenAlpha`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Use Factors to blend Green/Alpha Channels.

- **`$Shader_Particle_AddBaseTexture2`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables second Texture blend Path. Float must be set manually to a Register.

- **`$Orientation`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
For Particles only.  
0 = Always face Camera.  
1 = Rotate around Z-Axis.  
2 = Parallel to Ground.  
3 = Custom.

- **`$Shader_AlphaBlending_Enable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables AlphaBlending Modes, disables AlphaWrites and DepthWrites. When not used, $AlphaTest / $Translucent / $Additive are handled automatically.

- **`$Shader_AlphaBlending_Src`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
AlphaBlend Src Mode. Reference public ShaderBlendFactor_t struct for what to input here. Too complicated to explain.

- **`$Shader_AlphaBlending_Dst`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
AlphaBlend Dst Mode. Reference public ShaderBlendFactor_t struct for what to input here. Too complicated to explain.

- **`$Shader_DepthFunc_Enable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Custom DepthFuncs

- **`$Shader_DepthFunc`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Depth Fund Enumeration to be used with $Shader_DepthFunc_Enable.

- **`$Shader_AlphaTestReference`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Reference for AlphaTesting. Used only when defined.

- **`$Shader_AlphaTestFunc`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
AlphaTesting Function. By Default Greater Than.

- **`$Shader_Flags`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Adds Flags to $Flags.

- **`$Shader_Flags2`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Adds Flags to $Flags2.

- **`$EnvMapParallax`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables Parallax Correction correction for Cubemaps. Set by vbsp via Patch VMT.

- **`$EnvMapParallaxOBB1`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
Matrix Row. Set by vbsp via Patch VMT.

- **`$EnvMapParallaxOBB2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
Matrix Row. Set by vbsp via Patch VMT.

- **`$EnvMapParallaxOBB3`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
Matrix Row. Set by vbsp via Patch VMT.

- **`$EnvMapOrigin`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
World Space Position of the env_cubemap. Set by vbsp via Patch VMT.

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

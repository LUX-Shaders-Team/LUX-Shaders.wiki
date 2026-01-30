## Shader -> LUX_Water  
**Description:**  
Water Surface Rendering.  
VDC: https://developer.valvesoftware.com/wiki/Category:Shaders  
  

**Supported Geometry:**  
Brush Top-Faces  

**Usage:**   
Materials using Cheap and/or Expensive Water may only be applied to a Brush's Top-Surface.  
For Water on Models see LUX_Water_Model.  
Materials require an Above Water and a Below Water Material. Specified using $AboveWater and $BottomMaterial  
When not using $EnvMap and $RefractTexture, ( 'Cheap' Water ), the Shader renders the expensive Pass for the Background ( Refract )  
then Alphablends the Cheap Water Pass (Cubemap) onto the rendered Background.  

**Limitations:**  
Brushes with Water must be Axis-Aligned, meaning the Brushes shouldn't be at an Angle or rotated.  
Multiple Water Materials at different Heights in the same Vis are NOT allowed.  
When using cheap Water: Background ( see through Water ) ALWAYS requires a $RefractTexture  

**Performance:**  
Expensive Water might not be as expensive you think.  
Cheap Water with Background requires a Refract Texture. The Background is displayed in the expensive Shader.  
This causes the Shader to draw two separate Vertex and Pixel Shaders.  
Its cheaper to just use Expensive Water and then not use a ReflectTexture or Cubemaps.  
Aside from that..  
Geometry below the Water Surface has to be rendered separately for Refraction.  
Anything above the Water has to be rendered *AGAIN* for Reflections via $ReflectTexture.  
In other words, the more expensive your Scene, the more expensive using $ReflectTexture will be.  
$BlurRefract is VERY expensive!! It Samples a 5x5 Grid of Pixels to achieve the Blur.  

**Fallbacks:**  
DXLEVEL < 90 -> Wireframe  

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

- **`$ForceCheap`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Force the water to render the cheap Path.  
Regardless of the map's water_lod_control entity settings or the user's settings.  
This will replace real-time Reflection with $EnvMap if it is defined.

- **`$ForceExpensive`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Force the water to render the expensive Path.  
regardless of the map's water_lod_control entity settings or the user's settings.

- **`$UnderWaterOverlay`** &nbsp;&nbsp;&nbsp;&nbsp;[String]  
Material Overlay that will be applied to the Players entire Screen when submerged in the Water Volume.

- **`$BottomMaterial`** &nbsp;&nbsp;&nbsp;&nbsp;[String]  
Material that will be rendered when submerged beneath the Water, needs $AboveWater to be 0.

- **`$FogEnable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enables 'Volumetric Fog' ( Height Fog ) for the Water. If this is set to 0, regular Fog (Range/Radial) will be applied instead.

- **`$WaterDepth`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Some BSP Files come with Patch VMT's for Water Surfaces, with this as a Parameter.  
According to the VDC, it's present in CS:GO+ but I feel like I've seen it before.  
Either way... Unused by the Shader.

- **`$ReflectTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
{Expensive Only} [RGB] Surfaces visible in Reflection of the Material. For real-time Reflection, use _rt_WaterReflection.

- **`$ReflectTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
Tints the Specular Part of the Result ( Reflected Foreground ) Does not Tint Refractions!

- **`$ReflectAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
{Expensive Only} Amount of 'warp' for the reflection. Higher values 'reflect more'. Also controls the strength of the $BumpMap.

- **`$AboveWater`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Whether this Material is used for Above or Below the Water Surface, this impacts how it will be rendered.

- **`$FlashlightTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
{Expensive Only} Boosts the Results of Projected Textures on Water Fog.  
By default the Flashlight might be very dark without this.

- **`$RefractTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Surfaces visible from behind the Material. For real-time Refraction, use _rt_WaterRefraction.  
[A] Height-Fog Mask 

- **`$RefractTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
{Expensive Only} Tints the Diffuse Part of the Result ( Refracted Background ) Does not Tint Reflections!

- **`$RefractAmount`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
{Expensive Only} Amount of 'warp' for the Refraction. Higher values produce more Refraction.

- **`$BlurRefract`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
{Expensive Only} Blurs the Refraction. Very expensive! Samples a 5x5 Field around the selected Pixel.

- **`$FogColor`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
Color of the Water's Volumetric Fog. Generally this Value should match the Color used in the $BottomMaterial

- **`$FogStart`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Distance in units/inches from the eye at which water fog starts.

- **`$FogEnd`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Distance in units/inches from the eye at which water fog ends.

- **`$LightmapWaterFog`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Allows the fog to receive Lightmaps, so that static objects can cast shadows onto the Waterfog. This must be enabled when the Map is compiled!

- **`$HeightFogFactorType`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Forces a specific Height Fog Factor.  
0 = Automatically detects based on ASW Shader Features.  
1 = SDK FogFactor.  
2 = ASW FogFactor.  


- **`$NormalMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB] Normal Map.  
[A] Scaling Factor for Refract and Reflect Intensity.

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

- **`$Time`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Custom Time Variable for the Shader. This is optional. Used when > 0.000

- **`$Scroll1`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec2 | Float]  
Scrolling Values for MultiTexture Water, must be defined in the VMT not just in a Proxy if you use this.

- **`$Scroll2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec2 | Float]  
Scrolling Values for MultiTexture Water

- **`$FlowMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RG] BumpMap XY Directions. Defines Flow Velocity by skewing and scrolling the $NormalMap.  
[BA] Alternative XY Directions when $Flow_Stop > 0. Will set .xy to .zw when $Flow_Stop == 1.0f.

- **`$FlowMapFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
Frame Number for $FlowMap.

- **`$FlowMapScrollRate`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec2 | Float]  
2D Scroll Rate/Scalar for $Flowmap.

- **`$Flow_BumpStrength`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How rough the surface of the water is.

- **`$Flow_WorldUVScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The number of times the $FlowMap fits into the Material. Texture Scale affects this.

- **`$Flow_NormalUVScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
The number of Inches/Units covered by the Normal Map before it repeats. Typically in the 100s.

- **`$Flow_UVScrollDistance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How far along the flow map the normal map should be distorted. Higher values lead to more Distortion.

- **`$Flow_TimeIntervalInSeconds`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Time needed for the normal map to cross the $flow_uvscrolldistance.

- **`$Flow_TimeScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Modifies flow speed without affecting the amount of distortion.

- **`$Flow_Noise_Texture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[G] Noise Values used to break repetition of the Normal Map.  
[G] is not a typo.. This should really be using [R], but it isn't!

- **`$Flow_Noise_Scale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How many times to fit the noise Texture into the normal map. Typically around 0.01.

- **`$Flow_Debug`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Allows you to display the current $FlowMap. See also the ConVar: LUX_Water_DebugFlowmaps

- **`$Flow_Stop_Enable`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Enable $Flow_Stop Feature. This is a Parameter for Performance Reasons and so you can set $Flow_Stop to 0.

- **`$Flow_Stop`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Linear [0..1] Factor for Lerping the Flowmaps [RG] and [BA],  
intended for stopping Flowing Water ( Black BA Values ) or increasing/decreasing Flow Speed using Proxies

- **`$NoFresnel`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Disable the Fresnel on the Water's Reflection.

- **`$ForceFresnel`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
{Expensive Only} Force this Amount of Fresnel on the water.  
Higher Values usually cause the Water to appear brighter.

- **`$Surface_BumpMap`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
[RGB]Separate BumpMap for the Surface Layer that Scrolls with the Surface Layer.  
[A]Reflection Mask. For Cheap Water use $NormalMapAlphaEnvMapMask.

- **`$Surface_SecondTexCoord`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
Make use of a second Texture Coordinate Transform for the Surface Layer ($Surface_Transform).  
 This gives you more control over Surface movement.

- **`$Surface_Transform`** &nbsp;&nbsp;&nbsp;&nbsp;[Matrix]  
Only used when $Surface_SecondTexCoord is set, transforms the Textexture Coordinate of the Surface Layer.

- **`$Color_Flow_UVScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Number of world Units/Inches covered by the BaseTexture before it repeats. Typically in the 100s.

- **`$Color_Flow_TimeScale`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Modifies the Flowspeed without affecting the Amount of Distortion.

- **`$Color_Flow_TimeIntervalInSeconds`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
Time needed for the BaseTexture to cross the $Color_Flow_UVScrollDistance.

- **`$Color_Flow_UVScrollDistance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How far along the FlowMap the BaseTexture should be distorted. Higher Values lead to more Distortion.

- **`$Color_Flow_LerpExp`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
How sharp the Transition should be between Repeats, should be >= 1.0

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

- **`$ReflectBlendFactor`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
{Cheap Only} Adds to the Fresnel Factor ( up to a maximum of 1.0f)

- **`$CheapWaterStartDistance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
{Cheap Only} Distance from the Camera, in Units/Inches to start transitioning to cheap water.  
Expensive Water will still render!! This just fades in Cheap Water.

- **`$CheapWaterEndDistance`** &nbsp;&nbsp;&nbsp;&nbsp;[Float]  
{Cheap Only} Distance from the Camera, in Units/Inches to finish transitioning to cheap water.  
Expensive Water will still render!! This just fades in Cheap Water.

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

- **`$EnvMapParallax`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(INTERNAL PARAMETER) Enables Parallax Mapping

- **`$EnvMapParallaxOBB1`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
(INTERNAL PARAMETER) The first line of the parallax correction OBB matrix

- **`$EnvMapParallaxOBB2`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
(INTERNAL PARAMETER) The second line of the parallax correction OBB matrix

- **`$EnvMapParallaxOBB3`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec4 | Float]  
(INTERNAL PARAMETER) The third line of the parallax correction OBB matrix

- **`$EnvMapOrigin`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Color]  
(INTERNAL PARAMETER) The world space position of the env_cubemap being corrected

- **`$InternalVar_MultiTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(INTERNAL PARAMETER) Used internally as more or less static boolean.

- **`$InternalVar_LinearReflectTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
(INTERNAL PARAMETER) Used as storage, this should really be a command buffer instruction!!

- **`$InternalVar_LinearRefractTint`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
(INTERNAL PARAMETER) Used as storage, this should really be a command buffer instruction!!

- **`$InternalVar_LinearFogColor`** &nbsp;&nbsp;&nbsp;&nbsp;[Vector | Vec3 | Float]  
(INTERNAL PARAMETER) Used as storage, this should really be a command buffer instruction!!

**Deprecated Parameters:**  
- **`$FlashlightTexture`** &nbsp;&nbsp;&nbsp;&nbsp;[Texture]  
(DEPRECATED).

- **`$FlashlightTextureFrame`** &nbsp;&nbsp;&nbsp;&nbsp;[Integer]  
(DEPRECATED).

- **`$NoLowEndLightmap`** &nbsp;&nbsp;&nbsp;&nbsp;[Boolean]  
(DEPRECATED) Used to disable Lightmaps on very bad Hardware, no longer used.


---  

LUX_LightmappedGeneric is the replacement for the SDK_LightmappedGeneric Shader.<br>
For easy writing we will refer to LightmappedGeneric as LMG.<br>
It is primarily for the use on Brushes, although it can be applied to Displacements as well.

***
## Disclaimer
### __Difference to Stock LightmappedGeneric__
LUX LMG serves a different purpose than the original LMG Shader.<br>
We've got to cover a little bit of the original History here, to get a more clear image about how things operate(d).<br>

Before Source used the System we all know today, materials would define a very specific file for rendering.<br>
Usually the specific Combination of Features required would be present in the Name of the Shader itself.<br>
This is why often when you look at old HL2 VMT Files, you see something along the lines of `// Original shader: BaseTimesLightmapSelfIllum`
It's what was _originally_ used to render the Material..<br>
Somewhere around Dx6 - Dx8 the System we know came around,<br>
where a Shader is named in the VMT and that Shader would then handle the puzzle of combining features together.<br>

In DirectX 6 and DirectX 8, the WorldVertexTransition Shader is its own separate Shader.<br>
But in Dx9, it just calls the LightmappedGeneric Functions instead..<br>
So in reality, in DX9, there is no true WorldVertexTransition Shader anymore, its all handled in LightmappedGeneric.<br>
"It's all LightmappedGeneric❓"👨‍🚀 🔫👨‍🚀 "Always has been".

This is not the case on LUX. LUX_LightmappedGeneric is specifically meant to only handle Brushes.<br>
Although it can be applied to Displacements, it doesn't support any Displacement specific functionality.<br>
> [!IMPORTANT]
> Stock Consistency:<br>
> Using $BaseTexture2 or $BumpMap2, causes the Shader to automatically route to LUX_WorldVertexTransition instead!<br>
> Some Stock and Custom VMT's use the LightmappedGeneric Shader for Displacement Features instead of WorldVertexTransition<br>
> This accounts for that, so no existing Material should be broken because of this change.<br>

### Previously supported Features are now handled elsewhere
Valves LightmappedGeneric Shader handles the [$DistanceAlpha](https://developer.valvesoftware.com/wiki/$distancealpha) Feature [See Valves Paper about it!](https://steamcdn-a.akamaihd.net/apps/valve/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf)<br>
And the [$BumpMask](https://developer.valvesoftware.com/wiki/$bumpmap) Feature as well which is only really used on the Hazardous Soup in the Canals Chapter..<br>

The Features above are _a few_ of the Reasons why the Stock LightmappedGeneric Shader is so severly limited in Functionality<br>
its because the range of features it is forced to support is too big. Often for one-off applications<br>

**This changes on LUX!**<br>
No longer is WorldVertexTransition the same Shader as LightmappedGeneric and the carrier for $DistanceAlpha / $BumpMask.<br>
Instead, if you use $BaseTexture2, $BumpMap2 it will route to LUX_WorldVertexTransition.<br>
If you use $DistanceAlpha you get to the DistanceAlpha Shader and if you use $BumpMask also its own special Shader.<br>
Stop putting Special Effects on Shaders, designed to be extremely broad in purpose!<br>
This is an extremely important Distinction to be made when documenting the available Parameters for these Shaders.<br>
There is no need to list WVT Parameters here, you will find them on the WVT Page instead. Same for Distance Alpha and BumpMask, you will find the Documentation on __their__ respective Shader pages instead!<br>

# Caveats
All known/documented Caveats
* $DesaturateWithBaseAlpha cannot be used at the same time as $BlendTintByBaseAlpha. The later will take priority.

Not exactly Caveats.. These are technically intended Behaviours you should know:<br> 
* If the $BumpMap has the SSBump Flag, $SSBump is set to 1
* If the $Detail Texture has the SSBump Flag and there is a $BumpMap, $DetailBlendMode is set to 10
* If the $Detail Texture has the SSBump Flag and there ISN'T a $BumpMap, $DetailBlendMode is set to 11
* EnvMapMask priority order is: $EnvMapMask > $NormalMapAlphaEnvMapMask > $BaseAlphaEnvMapMask
* SelfIllum priority order is:  $SelfIllumTexture > $SelfIllum_EnvMapMask_Alpha > ($SelfIllum, $SelfIllumMask)

# Fallbacks
When using any of these Parameters the Shader will _fall back_ ( Route to ) another Shader to handle the feature of that Parameter.<br>
Fallbacks happen in the Order they are listed here.<br>

* mat_oldshaders ConVar - Routes to Stock LightmappedGeneric. By reloading the material(s), this will grant a before/after View
* $Decal - Routes to LUX_LightmappedGeneric_Decal<br>
This is important because Decals don't receive Bumped Lightmaps (only the regular one) or Tangent Data<br>
Drastically altering the way they have to be approached.
* $BaseTexture2 or $BumpMap2 - Routes to LUX_WorldVertexTransition
* $Model - Routes to WireFrame and spews a Warning into the Console to notify the developer that something is wrong.


# Global Parameters
Like all other LUX Shaders, LUX_LightmappedGeneric supports a default set of Parameters.<br>
* $ReceiveFlashlight<br>
* $AllowDiffuseModulation<br>
* $NoTint<br>
**TODO:** Have a dedicated Page for these later and just embed or link that. Also elaborate on what they do and Link VDC Articles.

# Parameters

## [$BaseTexture](https://developer.valvesoftware.com/wiki/$basetexture)
`Texture Parameter`<br>
Defines the Surface Color, that gets Shadowed by a Lightmap.<br>
The Reflectivity Values of the defined $BaseTexture play a key role in Radiosity calculations, in VRAD.<br>

> [!IMPORTANT]
> This Texture is read as sRGB.<br>
> Meaning it has to be stored in sRGB-Colorspace, else it might look incorrect.<br>

> [!NOTE]
> `mat_fullbright 2` will force-bind a grey texture, given that the `MATERIAL_VAR_NO_DEBUG_OVERRIDE` Flag is not set.<br>

> [!NOTE]
> In case no $BaseTexture Parameter is in your VMT, a white default Texture will be bound instead.<br>

RGB = Color<br>
Alpha = Mask for any of:
* $AlphaTest
* $Translucent
* $BlendTintByBaseAlpha
* $DesaturateWithBaseAlpha
* $BaseAlphaEnvMapMask
* $SelfIllum

### [$Frame](https://developer.valvesoftware.com/wiki/$basetexture)
`Integer Parameter`<br>
Frame Parameter for the $BaseTexture. Range is dependent on the Texture itself.<br>
Usually the Parameter is used in combination with the **AnimatedTexture** Proxy.<br>

### [$BaseTextureTransform](https://developer.valvesoftware.com/wiki/$basetexture)
`Matrix Parameter`<br>
UV Modifying Parameter for $BaseTexture.<br>
Usually this Parameter is used in Combination with the TextureScroll and TextureTransform Proxy<br>
If any Texture doesn't use its own specific Transform Parameter, the $BaseTextureTransform will apply to it too!<br>

### [$BlendTintByBaseAlpha](https://developer.valvesoftware.com/wiki/$blendtintbybasealpha)
`Boolean Parameter`<br>
Masks the Tint by the $BaseTexture's Alpha Channel. Causing Black Areas to not be Tinted.<br>
> [!WARNING]
> Incompatible with $DesaturateWithBaseAlpha<br>

### [$BlendTintColorOverBase](https://developer.valvesoftware.com/wiki/$blendtintbybasealpha#.24blendtintcoloroverbase)
`Float Parameter`<br>
Requires $BlendTintByBaseAlpha<br>
Causes Color to be replaced instead of tinted<br>
Range is 0 to 1<br>

### [$DesaturateWithBaseAlpha](https://developer.valvesoftware.com/wiki/$desaturatewithbasealpha)
`Float Parameter`<br>
Makes it so White Areas in the $BaseTexture's Alpha desaturate the BaseTexture.<br>
> [!WARNING]
> Incompatible with $BlendTintByBaseAlpha<br>

> [!TIP]
> Just permanently apply the desaturation to your Texture using your Mask
> This will free up your Alpha Channel for other things

### [$Seamless_Base and $Seamless_Scale](https://developer.valvesoftware.com/wiki/$seamless_scale)
`Boolean Parameter`<br>
Causes $BaseTexture, $BumpMap, $EnvMapMask and $Detail to use Seamless Texture Coordinates.<br>
$Seamless_Base enables the behaviour<br>
$Detail may use its own Seamless Coordinates by setting $Seamless_Detail and $Seamless_DetailScale
> [!NOTE]
> Setting a $Seamless_Scale other than 0.0, automatically enables $Seamless_Base.<br>

### [$LightWarpTexture](https://developer.valvesoftware.com/wiki/$lightwarptexture)
`Texture Parameter`<br>
This Texture is read as sRGB.<br>
Meaning it has to be stored in sRGB-Colorspace, else it might look incorrect.<br>
Runs the Lighting Results through this (Gradient) Texture. Changing its Color based on the Light Level.<br>
Preferably you should look at the VDC Example.<br>
> [!NOTE]
> $LightWarpTexture's store their gradient on the Width of the Texture. It doesn't need more than 1-2 Pixels in Height.<br>

## [$BumpMap](https://developer.valvesoftware.com/wiki/$bumpmap)
`Texture Parameter`<br>
A Normal Map, primarily used to make use of [Radiosity Normal Mapping](https://advances.realtimerendering.com/s2006/Mitchell-ShadingInValvesSourceEngine.pdf).<br>
Also known as [Directional Lightmaps](http://www.decew.net/OSS/References/sem_ss06_07-Independant%20Explanation.pdf)<br>
And internally in the API referred to as `TEXTURE_LIGHTMAP_BUMPED`.<br>
If the name Directional Lightmap or Bumped Lightmap pops up, that's what its referring to.<br>

RGB = Normal Direction compressed to [0..1] range<br>
Alpha = Mask for any of:
* $NormalMapAlphaEnvMapMask
* $EnvMapAnisotropy
* $Phong

> [!IMPORTANT]
> This Texture is read as Linear.<br>
> Meaning it has to be stored in Linear-Colorspace, else it might look incorrect.<br>

> [!IMPORTANT]
> In order for Bumped Lightmaps to work, the map has to be compiled with the $BumpMap Parameter present in the VMT.<br>
> Without, VRAD only compiles the regular Lightmap on the Surface, making it as if $NoDiffuseBumpLighting was applied.<br>

> [!NOTE]
> This should be Normal Maps in the DirectX Format!
> OpenGL Normal Maps will look incorrect!

> [!NOTE]
> If the VTF has the SSBump Flag, the Shader will automatically set $SSBump to 1.<br>

### [$BumpFrame](https://developer.valvesoftware.com/wiki/$bumpmap#Additional_parameters)
`Integer Parameter`<br>
Frame Parameter for $BumpMap. Range is dependent on the Texture itself.<br>
Usually the Parameter is used in combination with the **AnimatedTexture** Proxy.<br>

### [$BumpTransform](https://developer.valvesoftware.com/wiki/$bumpmap#Additional_parameters)
`Matrix Parameter`<br>
UV Modifying Parameter for $BumpMap.<br>
Usually this Parameter is used in Combination with the TextureScroll and TextureTransform Proxy<br>
If not set, the $BumpMap will use the $BaseTexture UV ( and thus $BaseTextureTransform ) instead!<br>

### [$SSBump](https://developer.valvesoftware.com/wiki/$ssbump)
`Boolean Parameter`<br>
Indicates that the $BumpMap should be handled as a [Self-Shadowing BumpMap](https://steamcdn-a.akamaihd.net/apps/valve/2007/SIGGRAPH2007_EfficientSelfShadowedRadiosityNormalMapping.pdf)<br>

> [!NOTE]
> When testing SSBumps, I used xNormal for $SSBump Creation.
> As xNormal does not appear to suffer from the SSBump Math Issue.<br>
> However I had to set the axis to `x-, y+, z+` in order for Self-Shadows to be cast in the correct direction.<br>
> Valve's tools ( The ones that come shipped with the bin folder ) appear to use `x+, y+, z+` however.<br>
> Use this information as you wish.<br>

### [$SSBumpMathFix](https://developer.valvesoftware.com/wiki/$ssbump)
`Boolean Parameter`<br>
Indicates that the $SSBump was created with a tool that suffers under the _SSBump Math Issue_, requiring a fixup in the Shader.<br>

> [!NOTE]
> xNormal (A software that can create SSBump Textures) does not appear to suffer from this issue.<br>

> [!NOTE]
> Having the issue might prove advantagous!<br>
> Applying the 'fix' to the texture will effectively half its precision range.<br>

> [!IMPORTANT]
> The fix is applied to the `LightmapScaleFactor` NOT the Tints ( $Color, Color2 and $sRGBTint )<br>
> $BlendTintByBaseAlpha would otherwise negatively affect the Results.

### [$NoDiffuseBumpLighting](https://developer.valvesoftware.com/wiki/$bumpmap#Additional_parameters)
`Boolean Parameter`<br>
Makes the Shader use the regular Lightmap instead of the Bumped Lightmap.<br>
In case of LUX, this will not help combat Overdraw.<br>
To save on compile time, instead of disabling Bumped Lightmapping, the Shader just binds the regular Lightmap.<br>
This makes the Parameter function, but it does not reduce the performance impact in any way whatsoever.<br>
All other $BumpMap related functionality is preserved.<br>

> [!WARNING]
> Using this with $SSBump's might lead to unexpected Behaviours.<br>
> For example, it cannot not undo pre-baked Ambient Occlusion from the SSBump.<br>

## [$EnvMap](https://developer.valvesoftware.com/wiki/$envmap)
`Texture Parameter`<br>
Applies a Cubemap Reflection to the Material. If you want a more detailed break down, look at the VDC (linked above)<br>
Usually this will be set to `"env_cubemap"`. But a env_cubemap entity might force override a Brushes used Cubemap via a Patch VMT.<br>
Which is what the Face Assign Field is used for, forcing that specific Cubemap onto a Brush at all times..

> [!IMPORTANT]
> This Texture is read as Linear in HDR, but sRGB in LDR.<br>

On VTF Version 7.4 : <br>
6x RGB = Color for each Direction<br>
6x Alpha = Nothing. Which is a heavy filesize impact on HDR.<br>
+<br>
RGB = Color for SphereMap. VTF of version 7.4 stores an additional 7th Face for Spheremapping.<br>
Alpha = Also Nothing. Good Bye another 16 Bits per Pixel.<br>

### [$EnvMapFrame](https://developer.valvesoftware.com/wiki/$envmap)
`Integer Parameter`<br>
Frame Parameter for $EnvMap. Range is dependent on the Texture itself.<br>
Usually the Parameter is used in combination with the **AnimatedTexture** Proxy.<br>

### [$EnvMapTint](https://developer.valvesoftware.com/wiki/$envmap)
`Color Parameter`<br>
Tints the EnvMap, happens before Contrast and Saturation

### [$EnvMapContrast](https://developer.valvesoftware.com/wiki/$envmap)
`Float Parameter`<br>
Contrasts the EnvMap, happens after Tint and before Saturation<br>
Range is 0 to 1<br>

### [$EnvMapSaturation](https://developer.valvesoftware.com/wiki/$envmap)
`3 component Vector Parameter`<br>
Controls the saturation of the EnvMap, happens after Tint and Saturation<br>
This is commonly used as a Float Parameter. However it's actually a 3 Component Vector.<br>
The only example I'm aware of, where this is used, is the City Scanner Material.<br>

### [$EnvMapLightScale](https://developer.valvesoftware.com/wiki/$envmap)
`Float Parameter`<br>
Controls how much influence the Lightmapping Result should have on the EnvMap.<br>
The EnvMap Result is multiplied with the Lightmap and then lerped with the original Result using this Factor.<br>
Range is 0 to 1<br>

### [$EnvMapAnisotropy](https://developer.valvesoftware.com/wiki/$envmap#.24envmapanisotropy)
`Boolean Parameter`<br>
Requires a $BumpMap, uses its Alpha Channel for Masking.<br>
Uses Anisotropic calculations to warp the Reflection Vector.<br>
This is based on Code from [Stephen McAuley](https://archive.org/details/GDC2015McAuley) and [Filament](https://google.github.io/filament/Filament.md.html)<br>

### [$EnvMapAnisotropyScale](https://developer.valvesoftware.com/wiki/$envmap#.24envmapanisotropyscale)
`Float Parameter`<br>
Scale Parameter for the Strength of the Reflection Warping.<br>

### Masking Parameters
### [$EnvMapMask](https://developer.valvesoftware.com/wiki/$envmapmask)
`Texture Parameter`<br>

> [!IMPORTANT]
> This Texture is read as Linear.<br>
> Meaning it has to be stored in Linear-Colorspace, else it might look incorrect.<br>

RGB = EnvMapMask<br>
Alpha = [$SelfIllum_EnvMapMask_Alpha](https://developer.valvesoftware.com/wiki/$selfillum_envmapmask_alpha)<br>

If this Parameter is defined, it automatically takes priority over $BaseAlphaEnvMapMask and $NormalMapAlphaEnvMapMask

### [$EnvMapMaskFrame](https://developer.valvesoftware.com/wiki/$envmapmask)
`Integer Parameter`<br>
Frame Parameter for $EnvMapMask. Range is dependent on the Texture itself.<br>
Usually the Parameter is used in combination with the **AnimatedTexture** Proxy.<br>

### [$EnvMapMaskTransform](https://developer.valvesoftware.com/wiki/$envmapmasktransform)
`Matrix Parameter`<br>
UV Modifying Parameter for $EnvMapMask.<br>
Usually this Parameter is used in Combination with the TextureScroll and TextureTransform Proxy<br>
If not set, the $EnvMapMask will use the $BaseTexture UV ( and thus $BaseTextureTransform ) instead!<br>

### [$BaseAlphaEnvMapMask](https://developer.valvesoftware.com/wiki/$basealphaenvmapmask)
`Boolean Parameter`<br>
Makes use of the BaseTexture's Alpha channel for masking the $EnvMap<br>
By default the Mask is flipped. So Black Areas make the EnvMap fully visible, White Areas remove the EnvMap.<br>
You might consider this rather annoying. However, it is actually, very smart.<br>
This was done for $Translucent Brush Materials, and it makes LightmappedGeneric, incredibly physically based.<br>
Anyways, for every other purpose this is pointless. Set $EnvMapMaskFlip to 0 to disable this Behaviour.<br>

### [$NormalMapAlphaEnvMapMask](https://developer.valvesoftware.com/wiki/$normalmapalphaenvmapmask)
`Boolean Parameter`<br>
Makes use of the BumpMap's Alpha channel for masking the `$EnvMap`.<br>

### $EnvMapMaskFlip
`Boolean Parameter`<br>
Flips the EnvMapMask.<br>
Works for `$EnvmapMask, $BaseAlphaEnvMapMask and $NormalMapAlphaEnvMapMask`.
Set to 1 by default, due to Stock-Consistency, when using $BaseAlphaEnvMapMask. Manually define as 0 to override this behaviour.

### Parallax Correction Parameters
This is mainly used internally. Uses the same Implementation as Mapbase so LUX can be compatible.<br>
There is actually a different implementation on SourcePlusPlus that uses a Matrix Parameter for the OBB. Which is MUCH smarter!<br>
**You should never set these manually unless you REALLY know what you are doing.**<br>
* $EnvMapParallax - Boolean Parameter
* $EnvMapParallaxOBB1 - Vec4 Parameter
* $EnvMapParallaxOBB2 - Vec4 Parameter
* $EnvMapParallaxOBB3 - Vec4 Parameter
* $EnvMapOrigin - Vec3 Parameter

**TODO:** Document Fresnel Parameters

## [$SelfIllum](https://developer.valvesoftware.com/wiki/Glowing_textures_(Source)#.24selfillum)
`Boolean Parameter`<br>
Lerps between the unmodified BaseTexture and the Shadowed Result, causing a glowing effect to occur.<br>
By default this activates the $SelfIllumMask Behaviour.<br>
A $SelfIllumMask is sampled and used in combination with $SelfIllumMaskScale.<br>
If no $SelfIllumMask was defined, a black Default one is bound instead to not cause any Problems.<br>

### [$SelfIllumTint](https://developer.valvesoftware.com/wiki/Glowing_textures_(Source)#.24selfillum_textures)
`Color Parameter`<br>
Tints the unmodified $BaseTexture or $SelfIllumTexture before being applied.<br>

### [$SelfIllumMask](https://developer.valvesoftware.com/wiki/Glowing_textures_(Source)#.24selfillum_textures)
`Texture Parameter`<br>
RGB Mask for Self-Illumination instead of Greyscale one in the Alpha.<br>

> [!IMPORTANT]
> This Texture is read as Linear.<br>
> Meaning it has to be stored in Linear-Colorspace, else it might look incorrect.<br>

RGB = Color Mask<br>
Alpha = Nothing<br>

### $SelfIllumMaskFrame
`Integer Parameter`<br>
Frame Parameter for $SelfIllumMask. Range is dependent on the Texture itself.<br>
Usually the Parameter is used in combination with the **AnimatedTexture** Proxy.<br>

### [$SelfIllumMaskScale](https://developer.valvesoftware.com/wiki/Glowing_textures_(Source)#.24selfillum_textures)
`Float Parameter`<br>
Linear interpolation Factor for how much the $SelfIllumMask should be applied instead of the $BaseTexture Alpha<br>

### [$SelfIllum_EnvMapMask_Alpha](https://developer.valvesoftware.com/wiki/$selfillum_envmapmask_alpha)
`Boolean Parameter`<br>
Instead of $BaseTexture's Alpha and $SelfIllumMask, the $EnvMapMask's Alpha Channel is used to Mask Self-Illumination instead.<br>
Requires `$SelfIllum` to be set to 1, and a $EnvMapMask has to be present.<br>

**TODO:** Document SelfIllumFresnel Parameters

### [$SelfIllumTexture](https://developer.valvesoftware.com/wiki/Glowing_textures_(Source)#.24selfillum_textures)
`Texture Parameter`<br>
Works identical to $DetailBlendMode 5<br>
This used to be a dead Parameter, however it was brought back.<br>
$DetailBlendMode 5 is commonly used as an alternative to $SelfIllum due to its limitations.<br>
This intends to make $Detail usable for something else.<br>

RGB = Color to be added to the Result.<br>
Alpha = Nothing.<br>

### [$SelfIllumTextureFrame](https://developer.valvesoftware.com/wiki/Glowing_textures_(Source)#.24selfillum_textures)
`Integer Parameter`<br>
Frame Parameter for $SelfIllumTexture. Range is dependent on the Texture itself.<br>
Usually the Parameter is used in combination with the **AnimatedTexture** Proxy.<br>

> [!IMPORTANT]
> This Texture is read as sRGB.<br>
> Meaning it has to be stored in sRGB-Colorspace, else it might look incorrect.<br>

## [$Detail](https://developer.valvesoftware.com/wiki/$detail)
`Texture Parameter`<br>
I'm not going to explain Detail Textures.<br>
Please turn your attention to the linked VDC Article, they work the same way.<br>

> [!IMPORTANT]
> Texture is read as sRGB for Blendmodes 5 and 6. Otherwise Linear.<br>
> Not gonna lie, whatever the Stock Shader is doing, is really complicated and doesn't make much sense to me.<br>
> Its like 3 separate terniary statements and some load flags that shouldn't affect anything..<br>
> This will be revised at some point

> [!NOTE]
> On LUX_LightmappedGeneric, all 12 Blendmodes(0 + 1 to 11) are functional.<br>
> No caveats whatsoever.<br>

RGBA = Depends on the Blendmode. Please Reference the VDC.

### [$DetailFrame](https://developer.valvesoftware.com/wiki/$detail)
`Integer Parameter`<br>
Frame Parameter for $Detail. Range is dependent on the Texture itself.<br>
Usually the Parameter is used in combination with the **AnimatedTexture** Proxy.<br>

### [$DetailTextureTransform](https://developer.valvesoftware.com/wiki/$detail)
`Matrix Parameter`<br>
UV Modifying Parameter for $Detail.<br>
Usually this Parameter is used in Combination with the TextureScroll and TextureTransform Proxy<br>
If not set, the $Detail Texture will use the $BaseTexture UV ( and thus $BaseTextureTransform ) instead!<br>
$DetailScale will still applied even then! Stock-Consistency reasons.<br>

### [$DetailScale](https://developer.valvesoftware.com/wiki/$detail)
`Float Parameter`<br>
Default is 4.0f<br>
Multiplies the Scale used the $DetailTextureTransform.<br>

### $DetailTint
`Color Parameter`<br>
Tints the $Detail Texture.<br>
I would go into more Details, but to cut down on Shader Instructions, this has become super complicated.<br>

### [$DetailBlendFactor](https://developer.valvesoftware.com/wiki/$detail)
`Float Parameter`<br>
Factor for how much the Detail Effect should be applied.<br>
Usually 0 to 1<br>

### [$DetailBlendMode](https://developer.valvesoftware.com/wiki/$detail)
`Integer Parameter`<br>
Indicates to the Shader which DetailBlendMode should be applied.<br>
The range is 0 to 11, making 12 unique Blendmodes possible.<br>
To see which one does what, please reference the VDC.<br>

### [$Seamless_Detail](https://developer.valvesoftware.com/wiki/$seamless_scale)
`Boolean Parameter`<br>
Enables Seamless Mapping Behaviour for the $Detail Texture.<br>

### [$Seamless_DetailScale](https://developer.valvesoftware.com/wiki/$seamless_scale)
`Float Parameter`<br>
Scales the Seamless UV.<br>

**TODO:** Phong Parameters
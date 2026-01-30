## Features

---
### DecalModulate Underwater Fix

The Stock Shader outputs the Waterfogfactor to DestAlpha when beneath Water.<br>
This would be correct on other Shaders. But not for this one.<br>
DestAlpha should be the Opacity Value of the BaseTexture, used for Alphatesting.<br>
By accounting for this, LUX solves the Issue of Decals underwater not looking correct.<br>

![Stock](Images/DecalModulateWaterFog_Stock.jpg)
![LUX](Images/DecalModulateWaterFog_LUX.jpg)

---
### Cubemaps

#### $EnvMapLightScale

A Feature introduced on LightmappedGeneric in Alien Swarm.<br>
It causes Cubemaps to become dimmer based on diffuse Lighting.<br>
Very useful, as by Default Objects with EnvMaps appear to "glow" in the Dark.<br>

LUX allows this Feature to be used on other Shaders too!<br>

![LUX](Images/EnvMapLightScale1.jpg)
![LUX](Images/EnvMapLightScale2.jpg)

---
### Water

#### $LightmapWaterFog Support

An Alien Swarm Feature.<br>
It causes the Fog Intensity to be modulated by the Lightmap of the Watersurface.<br>
This Effect was used for the Swamp Water in Left 4 Dead 2.<br>

![LUX](Images/LightmapWaterFog1.jpg)
![LUX](Images/LightmapWaterFog2.jpg)
	
#### $FlowMap Support

An Alien Swarm Feature.<br>
Flowmaps are heavily used in Left 4 Dead 2 and Portal 2.<br>
Traditionally the Water Surface only has one way it can go,<br>
making it hard to have complex Water Systems on a Map.<br>
Usually it will flow in a general Direction or doesn't flow at all.<br>

( No Images for this right now )<br>

#### SDK and ASW FogFactor

Alien Swarm has a different ( more simplistic ) Equation for the HeightFog-Factor.
With this Change, Water Materials made for the SDK will look wrong.<br>
LUX solves this Issue by evaluating which FogFactor is actually required.<br>
( It does this by looking for $FlowMap / $LightmapWaterFog on the Water Shader ).<br>
This causes most Materials to use the SDK FogFactor.<br>
If for some Reason you *want* the ASW one ( or the Logic isn't sound ),<br>
you can force a Factor using $HeightFogFactorType.<br>
They way this is implemented is admittedly a bit cursed,<br>
( LUX introduces no Client Code, there are better Ways to do this with Client Code ).<br>
and due to that all Water Materials in a Scene must have the same FogFactorType.<br>

The FogFactors visualised.<br>
![LUX](Images/WaterFogType1.jpg)
![LUX](Images/WaterFogType2.jpg)

Here's why this is Important.<br>
![SDK FogFactor](Images/WaterFogType_SDK.jpg)
![ASW FogFactor](Images/WaterFogType_ASW.jpg)

#### Expensive Water Hammer Preview

Traditionally, Water Materials only use Cheap Water in Hammer.<br>
This makes it very hard to actually judge what your Water will look like.<br>
LUX can't make Hammer provide Refract/Reflect Textures,<br>
which would be required to make Water look identical to the Game Variant.<br>
However, the Cheap Water Shader can still be adjusted to make the Preview more accurate.<br>
Due to this LUX Water has most of the Code required to make Flow Maps and LightmapWaterFog look somewhat more correct in Hammer.<br>
It also modifies the way Fresnel is done so it's more accurate to the In-Game Variant.<br>
<br>
This Feature is best used with Water Materials that don't have a Refraction Component.<br>

![LUX](Images/ExpensiveWaterHammerPreview.png)

---
### Left 4 Dead related

#### Left 4 Dead 2 Infected Shader

LUX provides a functional Reacreation of the Infected Shader seen in Left 4 Dead 2.<br>
It has been a common Painpoint for Mappers that want to use the L4D2 Bodypile Models that this Shader simply is not available in other Branches.<br>
( It's so bad not even Garry's Mod has it. Check it out lol load a L4D2 Map in gmod )<br>
<br>
This was based off:
- Public Documentation from Valve ( GDC Presentation )<br>
- Public Documentation from the Source Community.<br>
- Help by notorious Source Community Members that used this Shader in L4D2.<br>
- Weeks of cross-referencing, back&forth with LUX-Testers.<br>

I want to give a BIG Shoutout for the People and Projects that made this Possible.<br>
They deserve all the Recognition here.<br>
<br>
Without Valves GDC Presentation that explains how this Shader is put together,<br>
it would have been a cold start on many of its Features.<br>
They explained small Details that in the End made the Difference.<br>
<br>
Without Documentation from MrFunreal, it would have been a Nightmare to figure out Texture usage in the Shader.<br>
The Guide about making new Textures was specifically eye-opening.<br>
<br>
Zappy's Source Filmmaker Guide documents default Values for Shader Parameters.<br>
<br>
Big thank you to Fortress Connected, and Zeldaboy14 for testing the Shader on their Mod Projects respectively!<br>

![LUX](Images/InfectedShader1.jpg)

#### Black Shader

The "Black" Shader is a Shader found in Left 4 Dead.<br>
Since Alien Swarm doesn't have it, it had to be written from Scratch.<br>
Luckily all it does is.. darkness with Fog over it, so very simple.<br>
There aren't any Images for this, just imagine a black Rectangle.<br>

#### UnlitTwoTexture Translucency

The UnlitTwoTexture Shader was upgraded with Transluceny Options.<br>
$Translucent and $Additive are now properly considered.<br>
This turns out to be specifically important for L4D2 Maps.<br>
c11m1_greenhouse is a good Example of this.<br>

#### General Compatability

All the Features above culminate in massive Differences when using actual L4D Materials.<br>
![LUX](Images/c11m1_greenhouse_stock.png)
![LUX](Images/c11m1_greenhouse_lux.png)

---
### LightmappedGeneric

#### Brush Phong

Some Projects have previously done Phong on Brushes,<br>
but Phong like this was always constrained to DLights and projected Textures.<br>

![LUX](Images/BrushPhong1.jpg)
![LUX](Images/BrushPhong2.jpg)

LUX extracts the dominant Light Direction from the existing directional Lightmaps.<br>
( I don't know actually if what I'm doing has ever been explored to this Level.. )<br>
Yes, the same Lightmaps that have been available since Half-Life 2.<br>
Now there are some Limitations with this, and well.. it's quite the Hack.<br>
But this is the Nr.1 Thing that People complained about with existing Brush Phong Implementations, like those in Mapbase or Garrys Mod.<br>

![LUX](Images/BrushPhong3.jpg)
![LUX](Images/BrushPhong4.jpg)

All of us ( multiple Mod Projects ) agreed that this looks better than it is allowed to be.<br>
This previously used the same Method for Phong as Valve,<br>
late into TF2C Development this was replaced with Blinn-Phong.<br>
This was done because the $Phong as we know it doesn't play nicely with wider Area Lighting.<br>

![LUX](Images/BrushPhong5.jpg)
![LUX](Images/BrushPhong6.jpg)

Note that these Images use the force-ConVars.<br>
Artists can make proper Texture Maps for them, similar to VertexLitGeneric.<br>
( I didn't have the Time to do that )<br>

![LUX](Images/BrushPhong7.jpg)
![LUX](Images/BrushPhong8.jpg)

All of these Images are from the Aquarius Map in Team Fortress 2.<br>

---
### Modulate Shader Lighting Support

Something people always tried to do with the Modulate Shader, is apply Lighting.<br>
They would do this by using a Lightmap as the $BaseTexture.<br>
Why do that when there is a better way?<br>
The LUX Modulate Shader allows for Vertex Lighting and Lightmaps.<br>
( I forgot about Per-Pixel Lighting, oops )<br>

( No Images for this right now )<br>

---
### Parallax Corrected Cubemaps (PCC) Support

In order to properly support Mapbase, this was a must have.<br>
Considering this has been widespread I won't describe what it is.<br>
Cubemaps get aligned using a bounding box.<br>

![LUX](Images/ParallaxCorrectedCubemaps1.jpg)
![LUX](Images/ParallaxCorrectedCubemaps2.jpg)

---
### Core Shader Position Fix

The Stock Core Shader hardcodes a very specific Position for it's Normal.<br>
Mapbase solved this Problem by adding a Parameter for the Location instead.<br>
That Position is then set using a Proxy ( so it modifies the VMT ).<br>
What LUX does instead is calculate the Center of the Sphere from the Normal of the Mesh and the Radius of the Sphere.<br>
This is technically incorrect as the Core scales on separate Axis..<br>
But it's close enough that no one will notice.<br>
This means no VMT Mods are required and this Fix will just work out of the Box.<br>
There is a better Solution for this, which is getting the Origin from the Model Matrix.<br>  
Didn't have time to do it, consider it a todo or something.<br>

![LUX](Images/CoreShader.jpg)

---
### Cable Shader

#### Proper Translucency Options

Stock Cable Shader always applies a Vertex Alpha Factor.<br>
What is that used for? I don't know.<br>
But I made it an Option to disable this, because..<br>
A lot of people ran into the Issue where if you tried to use $Translucent,<br>
Cables would always be slightly translucent.<br>
Alphatesting would just make them invisible entirely,<br>
AlphaTestReference wasn't exposed so there was nothing you could about it.<br>
( It is now exposed )<br>
This allows for actual transparency and translucency for the Cable Shader.<br>

( No Images for this right now )<br>

#### SplineRope Support

In order to be compatible with Mapbase, SplineRopes are supported.<br>
There is also a fallback for a L4D2 Shader so that one will work now.<br>
In Hammer it will fallback to the reg. Cables in order for Previews to work.<br>

#### Exposed Lighting Vector

For some Reason the Lighting Vector was forced to 0, 0, 1 ( up ).<br>
This makes sense for Powerlines as they will always be somewhat lit from above.<br>
I made it a Parameter. As it should always have been.<br>
You can also just disable Lighting altogether with $NoLightDirInfluence.<br>

---
### Bumpmapped Overlays

Turns out Overlays always had Lightmap Coordinates and the bumped Lightmap Offsets.<br>
For some Reason it is treated as a float1 though not a float2.<br>
LightmappedGeneric_Decal can now account for this if you indicate it is a Overlay.<br>
That being said, you can now bumpmap Overlays.<br>
The Map must be compiled with the Material beneath it using a $BumpMap.<br>

Stock without BumpMaps<br>
![Stock](Images/BumpedOverlaysStock.jpg)

LUX with BumpMaps<br>
![LUX](Images/BumpedOverlaysLUX.jpg)

---
### Radial Fog

Radial Fog is by default supported now, because the TF2SDK has it.<br>
Mapbase Mods running on SDK2013SP previously relied on Shaders to allow for this.<br>
It's a ConVar now for both ( lux_radialfog ).<br>
What's more you can dynamically switch between them using said ConVar.<br>

( No Images for this right now )<br>

---
### $ReceiveProjectedTexture

For some Reason some Shaders on the VDC have $Translucent documented as,<br>
"Disables projected Textures", or something like that.<br>
People use this now to well, disable the Flashlight.<br>
This causes various unintended Side-Effects.<br>
To alleviate this and because it should always have been a default Option,<br>
$ReceiveProjectedTexture has been introduced.<br>
I don't think I have to explain what it does..(?)<br>

---
### Triplanar Shaders as a replacement for $Seamless

Shaders previously using $Seamless now fall back to the Triplanar Variant.<br>
Now the Seamless Stuff will still work ( Remapped to Triplanar ),<br>
but you also get the legendary 3d-xforms stock Code was talking about.<br>

---
### .vcs Debug Reloads

By setting mat_queue_mode 0 and running lux_vcshotreloads_toggle,<br>
Bat Files from LUX Repo will find the Game Process and run it with<br>
-hijack +lux_vcshotreloads_pulse<br>

.vcs Files which's FileTimes have changed will be reloaded by making a copy under a new Name.<br>
( There wasn't a better way to do this )<br>
To make Materials not horrendously broken on Level Changes,<br>
the temporary Copies will be kept until the Game does it's first proper shutdown.<br>
( Aka if you nuke the Process there is no cleanup until the next proper shutdown. )<br>

This allows rapidly fast Shader Development.<br>
Previously you wouldn't have to restart the Game much,<br>
Shaders took forever to compile.. Until LUX!<br>
The biggest Influence on development Time had become Load Times.<br>
.vcs Reloads solve this Problem.<br>

---
### Equirectangular (HDRI) Sky Shader

Unfortunately the Game renders with six separate Materials for the Skybox.<br>
So you still need six separate VMT's..<br>
BUT you can now if you choose to do so, have a single Texture for it instead.<br>
This also allows for some crazy Resolutions if used correctly<br>
Under other Things.<br>
It can be applied to in-Level Geometry as well, Models or whatever.<br>

( No Images for this right now )<br>

---
### Refract Shader

#### Inverted Normals

Something on the Left 4 Dead 2 Workshop is intriguing..<br>
( This is probably done in Garrys Mod and others as well )
Scope Materials use the Refract Shader with Cubemaps for the Reflections.<br>
The refracted Part of the Shader then handles what's seen through the Scope.<br>
However the Reflections will appear inverted with a regular Mesh.<br>
So what Artists do is invert the Normals, which also inverts the Reflections.<br>
I just made this a Parameter so they don't need to do this anymore..<br>

#### Portal 2 Style Parallax

Alien Swarm Reactive Drop is open-source and has a Version of $LocalRefract.<br>
This is a Feature Portal 2 has for it's Refract Shader, used by some Lamp Model.<br>
It doesn't look quite 1:1, so I added a N.L Term.<br>
It looks much closer now to Portal 2, still not perfect though. Usable enough.<br>

![LUX](Images/Portal2Refract.jpg)

---
### Engine_Post Changes

Alien Swarm has a bunch of Engine_Post Changes necessary for Mapbase.<br>
The Vomit Effect it has for L4D2 has also been ported.<br>
LUX doesn't ship any Textures, bla bla Policy and Stuff.<br>
It will still automatically load the Texture if you have it though.<br>

![LUX](Images/EnginePostVomit.jpg)

Aside from that, all the ConVars have been renamed because their Names didn't make any sense.<br>
You can find them under lux_enginepost_ now, together with some new Stuff.<br>
Here's hoping no one tried to modify these with a ConCommand Entity..<br>

![LUX](Images/EnginePostDesaturated.jpg)

---
### Custom-Shader Shader (CSS)

Something very useful for Multiplayer Mods or Mapping Competitions.<br>
Can't modify the Source Code to add a new Shader?<br>
Screenspace_General is a horrible Shader to do custom Stuff?<br>
This is the Answer.<br>  
Custom .vcs Shader Files for complex Geometry Types can be applied.<br>
It supports Brushes, Overlays, Models, Displacements, Particles, and more.<br>
<br>
LUX comes with Template .fxc Files for this Shader, that predefine a Combo Layout.<br>

"CSS" in TF2C during Testing
![LUX](Images/CustomShaderShader.jpg)

Works in Multiplayer when .vcs Files are packed into the Map.<br>
Thanks for testing this with me, Azzy!
![LUX](Images/CustomShaderShaderMultiplayer.jpg)

---
### Console-based Constant Register Debugging

Running Framecapture Software to check Constant Buffers is a bit tedious.<br>
So a Way was introduced to look at what the C++ is trying to send to the Shader.<br>
This will spew some Warnings when Samplers are enabled but nothing was sent there,<br>
and when Samplers don't get enabled but something does get sent there!<br>

![LUX](Images/DebugDynamicState.png)

---
### Alternative Luminance Weights

Traditionally Source uses the 'NTSC Analog Television Standard' Luminance Weights.<br>
LUX gives you the Option to use the Rec. 709 HDTV ones instead.<br>
This is mostly used for making an Image appear greyscale, so a very minor Difference.<br>

---
### $DynamicNoDraw

Turns out that $No_Draw causes unintended Side-Effects..<br>
It can't be used to dynamically make a Model disappear too,<br>
we ran into this Issue on Team Fortress 2 Classified specifically.<br>
In order for decap. to work the Head Part of the Character Models needs to go poof.<br>
Now you could just slap $AlphaTest or something onto the .vmt but this will cause other Issues.<br>
( Like not having DestAlpha )<br>
So $DynamicNoDraw was introduced.<br>
A Solution to the Problem was already figured out by the Time it was implemented.<br>
Maybe it will be useful for someone else.<br>

---
### VertexLitGeneric

#### $EnvMapLerp (Time based Cubemap Interpolation)

Traditionally when the Local Cubemap changes it will instantly switch to the new one.<br>
( I refer to this as Cubemap snapping )<br>
LUX now allows you to use a new Parameter called $EnvMapLerp.<br>
( Note that this is for VertexLitGeneric only as it's rather complicated to setup. )<br>
<br>
When enabled, a Time-based interpolation Effect will take place when the local Cubemap changes.<br>
This makes the $EnvMap Experience much less jarring.<br>
It has been the Nr.1 Reason for why no one wants to use $EnvMap's on anything.<br>
And when they do, they usually tune down the intensity a LOT to make it less obvious.<br>
<br>
This should somewhat address that Problem ( for VertexLitGeneric anyways )<br>
Note that more complicated Effects like Position-based lerps isn't really feasible from just Shader Code.<br>

( No Video for this right now )<br>

#### $EnvMapSphere

This Parameter doesn't really make a Comeback...<br>
It is rather limited, so it's not possible to use it with BumpMaps or Phong.<br>
And due to how Source wants to load Cubemaps, it can't be used it with env_cubemap.<br>
A specific Cubemap has to be specified instead for the Game to load it as an EnvMapSphere.<br>
It is also possible to just define an EnvMapSphere as the $EnvMap as well.<br>
<br>
This was mainly added to solve some Issues that Half-Life:Source has with Barneys Helmet.<br>
Specifically in Half-Life Source his Helmet was a bit broken.<br>

Original Half-Life<br>
![LUX](Images/Barney_HalfLife.png)
![LUX](Images/Barney_HL1.png)

Half-Life:Source<br>
![LUX](Images/Barney_HalfLifeSource.png)

In LUX<br>
![LUX](Images/Barney_LUX.png)
![LUX](Images/Barney_LUX2.jpg)

Not sure what caused the discoloration.<br>
But at least the Reflection looks correct now.<br>

#### $PhongDisableHalfLambert

Alien-Swarm / Mapbase Feature.
By Default VertexLitGeneric $Phong uses Half-Lambert,<br>
which warps the Lighting around the Model.<br>

This Parameter disables that Behaviour and some People really like this.<br>
lux_phong_defaulthalflambert can also be used to apply this on a Global Level.<br>
If defaulthalflambert it will check $PhongDisableHalfLambert
Otherwise it will use $HalfLambert instead.<br>

![LUX](Images/PhongHalfLambert1.jpg)
![LUX](Images/PhongHalfLambert2.jpg)

#### Parameter Debugger

VertexLitGeneric has such an incredible Amount of Issues,<br> 
that Warning Messages have been implemented for many of them.<br>
<br>
They tell Artists via the Console about Issues that Materials have.<br>
Ironically there is so many Stock Materials Issuess that no one was ever aware of,<br>
that the Console kinda gets blasted from the getgo. Have fun fixing that!<br>

This will be hidden when not under Developer > 0<br>
![LUX](Images/VLGParameterDebugger.png)

---
### 'Eyes' Shader Cloak Support

( Not EyeRefract )
Eyes Shader basically just has Cloak Support, that's really it.<br>
We used Eyes in TF2C because EyeRefract always has some funky Issues with expensive Water.<br>
So far I wasn't able to resolve that so we are using Eyes in the meantime.<br>
An Issue that this presented is the Spy's Cloak.<br>
Since the original Shader didn't support cloak, they wouldn't fade out.<br>
They just went poof and disappeared after the Rest already faded.<br>

![LUX](Images/EyesShader2.png)
![LUX](Images/EyesShader1.png)

---
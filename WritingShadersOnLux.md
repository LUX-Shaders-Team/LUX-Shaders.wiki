## Writing new Shaders in LUX

---
### Custom-Shader Shader

LUX provides a new Shader called LUX_Custom.<br>
This Shader allows for custom .vcs Files to be used.<br>
It comes with several Template .fxc Files that provide a basic Structure to a generic Shader.<br>
It also supports a Variety of different Geometry Types and has everything needed for regular Source Lighting.<br>
Be it per-Vertex or per-Pixel.<br>

It was 'recently discovered',<br>
( Aka this was commonly known, but no one managed to realise you could use it like this )<br> that Screenspace_General can be used to load .vcs Pixel Shaders by Name!!<br>
( The whole Point of the Shader, yes apparently no one realised this. )<br>

It was designed for Screenspace Effects, and thus it is too limited to accomplish complicated Effects.<br>
That didn't stop Gmodders though!<br>
There is an entire deferred Rendering Pipeline waiting with the coolest hacks you can imagine.<br>
Shoutouts to **[Akabenko](https://github.com/Akabenko)** for accomplishing incredible Things with [GShaders](https://steamcommunity.com/sharedfiles/filedetails/?id=3542644649) ([GitHub](https://github.com/Akabenko/GShader-library)).<br>

LUX_Custom is a Solution to the inherent Limitations of Screenspace_General.<br>
You can find a Standalone Setup to be used on Games/Mods using LUX [here](https://github.com/LUX-Shaders-Team/LUX-Shaders-Custom).<br>

Blue Marble
![LUX](Images/CustomShaderShader.jpg)

---

### Using LUX as a Base

#### Disclaimer

I'm assuming you mostly know what you doing.<br>

#### Important(s)

You should always use
- ``SetModulationConstant(..)``<br>
- ``SetPixelShaderFogParams(LUX_PS_FLOAT_FOGPARAMETERS)``<br>
- ``SetPixelShaderCameraPosition(LUX_PS_FLOAT_CAMERAPOSITION)``<br>
in the C++ Part of your Shader if you are using lux_common_ps<br>

If you are using Gamma or Luminance Functions from there,<br>
also set ``SetLuminanceGammaConstant(LUX_PS_FLOAT_LUMINANCE_GAMMA)``<br>
( Some LUX Headers use this, so pay Attention to that )<br>

For Fog to work correctly, you must also set Boolean Constants.<br>
This is relatively Simple if you follow the existing LUX Structure.<br>	
```
	BBools[LUX_PS_BOOL_HEIGHTFOG] = WriteWaterFogToDestAlpha(bIsFullyOpaque);
	BBools[LUX_PS_BOOL_RADIALFOG] = HasRadialFog();
	BBools[LUX_PS_BOOL_DEPTHTODESTALPHA] = WriteDepthToDestAlpha(bIsFullyOpaque);
```

Like usual, just copy-paste from an existing Shader.<br>

#### Basic Shader

The best way to start with this is to copy an existing Shader and modify it.<br>
Best case Scenario you pick the most simple Shader that does something akin to what you want.<br>

A good Example for Unlit Shaders would be UnlitGeneric.<br>
Brushes with Lightmaps would be LightmappedGeneric.<br>
Displacements, WorldVertexTransition.<br>
If you want Triplanar Mapping there is Shaders for that too.<br>
Cable Shaders.. Particles.. Copy Paste whatever fits the Description most.<br>
<br>
Next step would be to nuke everything you don't want for your base.<br>
Start with Parameters, as VS will automatically yell at you.<br>
Things you don't have anymore will be Things you don't need.<br>
This might get a little bit tricky on VertexLitGeneric because it has to account for so many Things.<br>
A very similar Shader you could use as an Alternative would be the Teeth Shader.<br>

Note that not all Shaders use the Context Data.<br>
We had Issues with UnlitGeneric crashing whenever we create it,<br>
an Issue I blame on someone else because that's the responsible Thing to do.<br>

Parameter and Shader Init don't have too much going on.<br>
From here it's straight forward. LUX Draw Functions all follow a specific Pattern.<br>
1. Variables needed by all States below
2. Snapshot
	1. General Rendering Setup
	2. Vertex Shader - Vertex Format
	3. Sampler Setup
	4. Static Shaders
3. Context-Data and Command Buffer
4. Entirely Dynamic State
	1. Texture Binds
	2. Constant Registers
	3. Dynamic Shaders
5. ConVar Overrides

ShaderShadow and ShaderAPI Functions are pretty much unchanged.<br>
So there is nothing new to take note off.<br>
However LUX provides a lot of Helper and Utility Functions,<br>
like for handling translucency Parameters ( $Translucent, $Additive ).<br>
Sampler and Registers on LUX are also relatively standardised.<br>
For projected Textures this means there is Helper Functions that handle everything from Setup to Constant Registers and Texture Binds.<br>

Note that additional Renderpasses ( Cloak, Emissive Pass, Sheen ),<br>
require structs and Functions usable via their respective Headerfiles.<br>

Features like $DetailBlendMode 5 and 6 have been moved to the Emissive Pass.<br>
The Parameters for all of these are now Macros so it's easier to maintain across multiple Shaders.<br>
( Inoptimal, Macros bad but better than not having this in one Place )<br>

---

### From Scratch

#### Using LUX Headers as a Base

If you are using the Headers provided by LUX, start by including common_vs and common_ps Headers.<br>
They will load the Register Map that other Headers rely on.<br>
<br>
From here, Features are mostly isolated to their own Header Files.<br>
( While ensuring they don't overlap too much on Registers and Samplers )<br>
If you want to use a Feature like EnvMaps you can just grab the Header File for it and you are good to go to use the Functions from it.<br>
You do should be setting all the required Constants for each Header File in the C++ Code.<br>
You can mostly copy-paste this from other Shaders unless you want to make Changes.<br>
The way these Features work has been extremely standardised in the HLSL Portion.<br>
<br>
One Thing to mention.<br>
If the Register Layout is not to your liking,<br>
or the Samplers are aligned in a weird way to you,<br>
almost all of the Headers allow you to use a #define to shift them around.<br>
Just make sure you have the resulting Variable Names that the Functions from the Headers need and push the Constants to that.<br>

#### Not using LUX Headers

Follow existing Documentation. And improve it, maybe. It's not that good..<br>
See [the VDC Shader_Authoring Page](https://developer.valvesoftware.com/wiki/Shader_Authoring).

---